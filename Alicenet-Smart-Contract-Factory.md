Most of the Smart contracts used by the AliceNet Protocol are deployed via a [[Smart Contract factory]]. The AliceNet factory contract implements some novel solutions to deploy any smart contract at a deterministic location by leveraging [[Metamorphic Contracts]] and how the [[Smart Contract Compilation and Deployment]] happens.

The deployment of the contract via the AliceNet factory at a deterministic address is basically composed of 2 steps:
- Deployment of a template contract which contains as `runtime Bytecode` the `creation Bytecode` of the contract that we want to deploy at a deterministic location.
- Deployment of the metamorphic contract with static `creation byteCode` that at deployment time will call the template contract and execute any logic in there as if it was its own constructor.


### Deployment 

Upon deployment, the metamorphic contract static calls back into a deploying contract with an empty car to get an address for the location to `delegateCall` to.

Metamorphic contracts are currently used with template Contracts described in the next section to maintain similarity in initialization code hash for the purpose of implementing a deterministic address contract environment.

A point to consider is that during deployment the metamorphic contract calls back into the deployer with 0 call data and lands in the fallback function of the deploying contract. Since the fallback function returns the address in _implementation variable the metamorphic contract essentially becomes whatever is in the _implementation variable contract location.

```javascript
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

Template contracts are contracts with contain a `creation byteCode of another smart contract` in its runtime code portion. This is done by appending an 8-byte universal code copy (`38585839386009F3`) to the beginning of any smart contract deployment code. During deployment, in the constructor phase, this appended bytecode will execute first and return all values after its last opcode (`F3`) in the contract runtime code location. In other words, the deployed contract is basically a blob o data (creation bytecode of another contract) with an address.

The code copy bytecode can be decoded as:

```
0x00  38 CODESIZE
0x01  58 PC
0x02  58 PC
0x03  39 CODECOPY
0x04  38 CODESIZE
0x05  60 PUSH1
0x06  09 0x09
0x07  F3 RETURN
```

The resultant creation code `38585839386009F3` is denominated `UNIVERSAL_DEPLOY_CODE` and basically returns whatever comes after the `return` opcode (F3) as runtime code.

When a metamorphic contract `delegateCall` into a template contract, it is essentially running the constructor with arguments already deployed at the template location and returning the contract byte code to the runtime section of the metamorphic contract.

The following Alicenet Factory code does the following:

- Takes the deployment bytecode specified as a parameter
- Appends the universal deploy code at the beginning
- Creates a contract with the resultant bytecode
- Updates the `_implementation` state variable with the deployed address

```javascript
 function  _deployTemplate(bytes calldata deployCode_) internal returns (address contractAddr) {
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


In the case we are deploying an upgradable contract (i.e that will be behind a proxy), we don't need to send the creationByteCode nor deploy the template since we already deployed a `proxy template` it at the factory constructor.

### Metamorphic deployment

This procedure deploys the metamorphic code `0x6020363636335afa1536363636515af43d36363e3d36f3`, which will at construction:
1. Get the current _implementationAddress in the factory `msg.sender/caller` via a staticCall.
2. Perform a delegateCall to the _implementationAddress to execute that runtime Bytecode of the template (which is actually a creationByteCode of another contract) as its own creation ByteCode. This will yield any contract that we want to deploy at a deterministic location using the same creation ByteCode.

This is the mnemonic of metamorphic bytecode:
```
                00 60 PUSH1     20
                02 36 CALLDATASIZE          20
                03 36 CALLDATASIZE          0 | 20
                04 36 CALLDATASIZE          0 | 0 | 20
                05 33 CALLER                0 | 0 | 0 | 20
                06 5a GAS                   CALLER | 0 | 0 | 0 | 20
                07 fa STATICCALL            GAS | CALLER | 0 | 0 | 0 | 20
                08 15 ISZERO                tmeplateaddress
                09 36 CALLDATASIZE          0
                0a 36 CALLDATASIZE          0 | 0
                0b 36 CALLDATASIZE          0 | 0 | 0
                0c 36 CALLDATASIZE          0 | 0 | 0 | 0
                0d 51 MLOAD                 0 | 0 | 0 | 0 | 0
                0e 5a GAS                   address | 0 | 0 | 0 | 0
                0f f4 DELEGATECALL          GAS | address | 0 | 0 | 0 | 0
                10 3d RETURNDATASIZE
                11 36 CALLDATASIZE          RETURNDATASIZE
                12 36 CALLDATASIZE
                13 3e RETURNDATACOPY
                14 3d RETURNDATASIZE
                15 36 CALLDATASIZE
                16 f3 RETURN
```