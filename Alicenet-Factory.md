Alicenet Factory
================

Since one of the parameters to compute a contract address is the creation bytecode itself, it'd seem that a contract could not be re-deployed on the same address with different logic, but this can be achieved through the implementation of Metamorphic Contracts.

Metamorphic Contracts
---------------------

A Metamorphic Contract it's a contract that can be re-deployed while maintaining its immutable original address. This approach allows the establishment of a deterministic address contract environment, which provides important advantages such as:

-   An access control system can be defined based on the contract's immutable addresses.

-   There is no need to store contract addresses, just the salts that generate them.

Alicenet Factory resolves this by always using a fixed creation bytecode that operates as a proxy so the salt is the actual parameter that defines the contract address. This allows the creation of Metamorphic Contracts.

### Deployment 

Upon deployment, the metamorphic contract static calls back into a deploying contract with an empty car to get an address for the location to delegate call to.

Metamorphic contracts are currently used with template Contracts described in the next section to maintain similarity in initialization code hash for the purpose of implementing a deterministic address contract environment.

A point to consider is that during deployment the metamorphic contract calls back into the deployer with 0 call data and lands in the fallback function of the deploying contract. Since the fallback function returns the address in _implementation variable the metamorphic contract essentially becomes whatever is in the _implementation variable contract location.

```
   /**

* @dev fallback function returns the address of the most recent deployment of a template

    */

   fallback()  external {

       assembly {

           mstore(returndatasize(), sload(_implementation.slot))

           return(returndatasize(), 0x20)

       }

   }

```

Template Contracts
------------------

Template Contracts used by Alicenet are basically an optimized version of EIP1167 minimal proxy standard .

This approach defines the creation bytecode for a minimal proxy as follows:

```

0x00 38 CODESIZE

0x01 58 PC

0x02 58 PC

0x03 39 CODECOPY

0x04 38 CODESIZE

0x05 60 PUSH1

0x06 09 0x09

0x07 F3 RETURN
```

When compared with EIP1167, the creation code above is 2 bytes shorter, down from 10.

It also does not need to change when the runtime code is different meaning it requires less computation to handle edge cases.

Template contracts are contracts with initialization code deployed in the runtime code portion of the template contract. This is done by appending a 8 byte universal code copy byte code to the beginning of any smart contract deployment code. 

During deployment, in the constructor phase, this bytecode will return all values after it to the contract runtime code location. 

When a metamorphic contract delegates call into a template contract, it is essentially running the constructor with argos already deployed at the template location and returning the contract byte code to the runtime section of the metamorphic contract.

The following Alicenet Factory code does the following:

-   Deploys the creation bytecode specified as a parameter

-   Updates the implementation variable with the deployed address

```
 function  _deployTemplate(bytes  calldata deployCode_) internal  returns (address contractAddr) {

       assembly {

           //get the next free pointer

           let basePtr := mload(0x40)

           mstore(0x40, add(basePtr, add(deployCode_.length, 0x28)))

           let ptr := basePtr

           mstore(ptr, hex"38585839386009f3")

ptr := add(ptr, 0x08)

           calldatacopy(ptr, deployCode_.offset, deployCode_.length)

ptr := add(ptr, deployCode_.length)

           mstore(ptr, address())

ptr := add(ptr, 0x20)

contractAddr := create(0, basePtr, sub(ptr, basePtr))

       }

       _codeSizeZeroRevert((_extCodeSize(contractAddr) != 0));

       emit  DeployedTemplate(contractAddr);

       _implementation = contractAddr;

       return contractAddr;

   }

```

Upgradeable proxies
-------------------

### Proxy Contract

Has a fallback function, inside the fallback function there's an admin function to change implementation or lock upgradeability of the proxy.

The factory has a _upgradeProxy function for upgrading proxies by changing their logic contract address. To allow upgrade lock logic, the contract can implement ProxyInternalUpgradeLock. 

### Deploying Upgradeable Proxies

By default a proxy template is deployed in the constructor of alicenet factory. 

The deployProxy function sets the _implementation variable to the value in _proxyTemplate and deploys a metamorphic contract with a salt that identifies that contract. Then deploy the logic for the contract using deployCreate function

Then using the upgradeProxy function to point the proxy to the logic contract location. Init call data can also be passed in as an argument to initialize the proxy.

These calls can also be done with one tx using multiCall function