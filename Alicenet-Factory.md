Alicenet Factory

Deterministic address factory

Metamorphic Contracts
| :exclamation:  This is very important   |
|-----------------------------------------|


| :zap:        Ignore at your own risk!   |
|-----------------------------------------|

[Smart Contracts Deployment Overview](https://docs.google.com/document/d/1hWUMZSQ13NgDOajN1YH20GqTmcSQDBX684xO8kdWrbE/edit#heading=h.y8t6b9hjc5ww)

[Contract Development](https://docs.google.com/document/d/1hWUMZSQ13NgDOajN1YH20GqTmcSQDBX684xO8kdWrbE/edit#heading=h.f7u76lhctg90)

[Runtime Bytecode](https://docs.google.com/document/d/1hWUMZSQ13NgDOajN1YH20GqTmcSQDBX684xO8kdWrbE/edit#heading=h.jflkrxoe4tj1)

[Creation Bytecode](https://docs.google.com/document/d/1hWUMZSQ13NgDOajN1YH20GqTmcSQDBX684xO8kdWrbE/edit#heading=h.z4jyocrkv0j2)

[Contract Deployment](https://docs.google.com/document/d/1hWUMZSQ13NgDOajN1YH20GqTmcSQDBX684xO8kdWrbE/edit#heading=h.gxxfs1iunivi)

[Contract Initialization](https://docs.google.com/document/d/1hWUMZSQ13NgDOajN1YH20GqTmcSQDBX684xO8kdWrbE/edit#heading=h.nfysnhdpai2o)

[Contract Creation](https://docs.google.com/document/d/1hWUMZSQ13NgDOajN1YH20GqTmcSQDBX684xO8kdWrbE/edit#heading=h.ctidw1irdtbs)

[Non Manageable](https://docs.google.com/document/d/1hWUMZSQ13NgDOajN1YH20GqTmcSQDBX684xO8kdWrbE/edit#heading=h.5m9jofg6c6zf)

[Manageable](https://docs.google.com/document/d/1hWUMZSQ13NgDOajN1YH20GqTmcSQDBX684xO8kdWrbE/edit#heading=h.9v0kg3jpuk1q)

[Factory Contracts](https://docs.google.com/document/d/1hWUMZSQ13NgDOajN1YH20GqTmcSQDBX684xO8kdWrbE/edit#heading=h.2jwskpmeghg)

[Alicenet Factory](https://docs.google.com/document/d/1hWUMZSQ13NgDOajN1YH20GqTmcSQDBX684xO8kdWrbE/edit#heading=h.9ng7vkwqryd4)

[Metamorphic Contracts](https://docs.google.com/document/d/1hWUMZSQ13NgDOajN1YH20GqTmcSQDBX684xO8kdWrbE/edit#heading=h.80ybrjbmdxb3)

[Deployment](https://docs.google.com/document/d/1hWUMZSQ13NgDOajN1YH20GqTmcSQDBX684xO8kdWrbE/edit#heading=h.godzwirarisl)

[Template Contracts](https://docs.google.com/document/d/1hWUMZSQ13NgDOajN1YH20GqTmcSQDBX684xO8kdWrbE/edit#heading=h.z0ra2l9gvtwn)

[Upgradeable proxies](https://docs.google.com/document/d/1hWUMZSQ13NgDOajN1YH20GqTmcSQDBX684xO8kdWrbE/edit#heading=h.kow3bwbg9vxo)

[Proxy Contract](https://docs.google.com/document/d/1hWUMZSQ13NgDOajN1YH20GqTmcSQDBX684xO8kdWrbE/edit#heading=h.qf0wy554ytw1)

[Deploying Upgradeable Proxies](https://docs.google.com/document/d/1hWUMZSQ13NgDOajN1YH20GqTmcSQDBX684xO8kdWrbE/edit#heading=h.oeyqwnvlexq)

Smart Contracts Deployment Overview
===================================

Contract Development
--------------------

Take for example a simple Smart Contract like this one:

```
contract Test {

   uint8 a;

   constructor  ()  {

       a=  (0xaa);

   }

}
```

Upon Smart Contract compilation, two arrays of bytes with EVM opcodes (bytecodes) are generated:

-   Runtime Bytecode

-   Creation Bytecode

### Runtime Bytecode

This is the code that will be stored on-chain and it holds the logic of the smart contract. 

For the example above the runtime bytecode is:

```
6080604052600080fdfea26469706673582212209a4abe04ec0a018b5dae76c89076a279d96e8930a84eba900e6b4cb494ab638c64736f6c63430008100033```

### Creation Bytecode

This is the code that generates and deploys the previous runtime bytecode to the Ethereum network.

Apart from the Runtime Bytecode itself, this code includes:

-   Constructor logic

-   Constructor parameters

-   Storage variables initialization

For the example above the creation bytecode is: (in red, the included runtime bytecode)

```6080604052348015600f57600080fd5b5060aa6000806101000a81548160ff021916908360ff160217905550603f8060386000396000f3fe6080604052600080fdfea26469706673582212209a4abe04ec0a018b5dae76c89076a279d96e8930a84eba900e6b4cb494ab638c64736f6c63430008100033
```

Contract Deployment
-------------------

Smart Contracts are deployed through a transaction in two consecutive operations:

-   Contract Initialization

-   Contract Creation

### Contract Initialization

Contract initialization is triggered by a transaction with the following characteristics:

-   No "to" address informed

-   Init data field with creation bytecode

Upon the transaction is received, the standard initialization procedure does the following:

-   Runs the code in the contract's constructor

-   Set storage values

-   Set contract value (if contract has payable fallback function)

-   Copies the code for the rest of the contract into memory and returns it.

### Contract Creation

This procedure stores the returned runtime bytecode by the previous operation in the runtime location of a calculated address.

The address for an Ethereum contract is deterministically computed from several parameters depending on the method used:

-   Non Manageable (CREATE)

-   Manageable (CREATE2)

#### Non Manageable

With this method the address of the contract is calculated at deploy time based on the following parameters:

-   Address of its origin (sender) 

-   How many transactions the creator has sent (nonce).

This method can be implemented in Solidity as follows:

```
function getAddress(address _origin, uint _nonce) public  pure  returns (address) {

   bytes  memory data;

   if (_nonce == 0x00)          data = abi.encodePacked(byte(0xd6), byte(0x94), _origin, byte(0x80));

   else  if (_nonce <= 0x7f)     data = abi.encodePacked(byte(0xd6), byte(0x94), _origin, byte(_nonce));

   else  if (_nonce <= 0xff)     data = abi.encodePacked(byte(0xd7), byte(0x94), _origin, byte(0x81), uint8(_nonce));

   else  if (_nonce <= 0xffff)   data = abi.encodePacked(byte(0xd8), byte(0x94), _origin, byte(0x82), uint16(_nonce));

   else  if (_nonce <= 0xffffff) data = abi.encodePacked(byte(0xd9), byte(0x94), _origin, byte(0x83), uint24(_nonce));

   else data = abi.encodePacked(byte(0xda), byte(0x94), _origin, byte(0x84), uint32(_nonce));

   return  address(keccak256(data));

}
```

To create contracts with this method CREATE EVM opcode must be used.

#### Manageable

With this method the address of the contract is calculated at deploy time based on the following parameters:

-   Fixed string 0xff

-   Address of its creator (sender) 

-   The salt (a random bytes32)

-   Contract's creation code along with initialization parameters

|

NOTE: This operation allows the use of the same values for different deployments which allows a contract to be deployed on the same address (providing the previous version has been self destructed) 

 |

This method can be implemented in Solidity as follows:

```function  getAddress(bytes  memory bytecode, uint _salt)

    public

    view

    returns (address)

{

    bytes32  hash = keccak256(

        abi.encodePacked(bytes1(0xff), address(this), _salt, keccak256(bytecode))

    );

    // NOTE: cast last 20 bytes of hash to address

    return  address(uint160(uint(hash)));

}```

To create contracts with this method CREATE2 EVM opcode must be used.

|

NOTE: Since one of the parameters to compute a contract address is the creation code itself, it'd seem that a contract could not be re-deployed on the same address with different logic. Further on this document will show how to overcome this limitation.

 |

Factory Contracts
-----------------

Factories are contracts that are used to deploy other contracts, this pattern presents many advantages such as:

-   Save gas

-   Access Control fine tune

-   Keep track of deployments

This pattern can be implemented in Solidity as follows:

```

 function  deploy(bytes  memory bytecode, uint _salt) public  payable {

       address addr;

       assembly {

addr := create2(

               callvalue(), // wei sent with current call

               // Actual code starts after skipping the first 32 bytes

               add(bytecode, 0x20),

               mload(bytecode), // Load the size of code contained in the first 32 bytes

_salt // Salt from function arguments

           )

           if  iszero(extcodesize(addr)) { //revert if no code

               revert(0, 0)

           }

       }

       emit  Deployed(addr, _salt);

   }

```

Although the above deploy code is written in assembler the same effect can be achieved using solidity new operator along with salt parameter

```

Contract contract = new Contract{salt: salt}(arg)

```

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