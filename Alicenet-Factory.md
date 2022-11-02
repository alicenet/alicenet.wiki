Minimal Proxy Contracts (EIP-1167)
----------------------------------

This standard, described in <https://eips.ethereum.org/EIPS/eip-1167> allows multiple contracts to share the same implementation with minimal deployment costs.
To simply and cheaply clone contract functionality in an immutable way, this standard specifies a minimal bytecode implementation that delegates all calls to a known, fixed address.
The exact runtime bytecode of the standard clone contract is this:

```
           0x00000000      36             calldatasize          cds
           0x00000001      3d             returndatasize        0 cds
           0x00000002      3d             returndatasize        0 0 cds
           0x00000003      37             calldatacopy          
           0x00000004      3d             returndatasize        0
           0x00000005      3d             returndatasize        0 0 
           0x00000006      3d             returndatasize        0 0 0
           0x00000007      36             calldatasize          cds 0 0 0
           0x00000008      3d             returndatasize        0 cds 0 0 0
           0x00000009      73bebebebebe.  push20 0xbebebebe     0xbebe 0 cds 0 0 0
           0x0000001e      5a             gas                   gas 0xbebe 0 cds 0 0 0
           0x0000001f      f4             delegatecall          suc 0
           0x00000020      3d             returndatasize        rds suc 0
           0x00000021      82             dup3                  0 rds suc 0
           0x00000022      80             dup1                  0 0 rds suc 0
           0x00000023      3e             returndatacopy        suc 0
           0x00000024      90             swap1                 0 suc
           0x00000025      3d             returndatasize        rds 0 suc
           0x00000026      91             swap2                 suc 0 rds
           0x00000027      602b           push1 0x2b            0x2b suc 0 rds
       ,=< 0x00000029      57             jumpi                 0 rds
       |   0x0000002a      fd             revert
       `-> 0x0000002b      5b             jumpdest              0 rds
           0x0000002c      f3             return
```
Wherein the bytes at indices 10 - 29 (inclusive) are replaced with the 20 byte address of the master functionality contract

On the other hand, this is the disassembly of a minimal proxy creation bytecode:

```
0x00  3d RETURNDATASIZE
0x01  60 PUSH1
0x02  s1 runtime code size
0x03  80 DUP1
0x04  60 PUSH1
0x05  s2 creation code size
0x06  3d RETURNDATASIZE
0x07  39 CODECOPY
0x08  81 DUP2
0x09  f3 RETURN
```
|:exclamation: NOTE: as an effort to reduce gas costs as much as possible, the above bytecode depends on EIP-211 specification: returndatasize returns zero prior to any calls within the call-frame. (returndatasize uses 1 less gas than dup*)|
|---|

Metamorphic Contracts
---------------------

A Metamorphic Contract it's a contract that can be re-deployed while maintaining its immutable original address. This approach allows the establishment of a deterministic address contract environment, which provides important advantages such as:

-   An access control system can be defined based on the contract's immutable addresses.

-   There is no need to store contract addresses, just the salts that generate them.

As mentioned in [[Factory Pattern Overview]] one of the parameters to compute a contract address is the creation code itself, so it'd seem that a contract could not be re-deployed on the same address with different logic.
Alicenet Factory resolves this by always using a fixed creation bytecode that operates as a proxy leaving the salt as the only actual parameter that defines the contract address. This allows the creation of Metamorphic Contracts.

### Deployment 

Upon deployment, the metamorphic contract static calls back into a deploying contract with an empty car to get an address for the location to delegate call to.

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

Template Contracts used by Alicenet are basically an optimized version of EIP1167 minimal proxy standard .

This approach defines the creation bytecode for a minimal proxy as follows:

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


The resultant creation code "38585839386009F3" is denominated UNIVERSAL_DEPLOY_CODE in Alicenet and when compared with EIP1167 is 2 bytes shorter, down from 10.
This code basically returns whatever comes after return opcode (F3) as runtime code, so two subsequent deployments with different runtime bytecode will have the same creation bytecode allowing to calculate for the same deployment address. This universal code does not need to change when the runtime codes have different lengths meaning it requires less computation to handle edge cases.

Template contracts are contracts with initialization code deployed in the runtime code portion of the template contract. This is done by appending an 8 byte universal code copy byte code to the beginning of any smart contract deployment code. During deployment, in the constructor phase, this bytecode will return all values after it to the contract runtime code location. 

When a metamorphic contract delegates call into a template contract, it is essentially running the constructor with arguments already deployed at the template location and returning the contract byte code to the runtime section of the metamorphic contract.

The following Alicenet Factory code does the following:

- Takes the deployment bytecode specified as a parameter
- Appends the universal deploy code at the begining
- Creates a contract with the resultant bytecode
- Updates the implementation variable with the deployed address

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
Contract Deployment
---
The deployment of a contract through Alicenet Factory involves two steps:
### Template Deployment
This procedure deploys a template contract and register its address in the factory in the _implementationAddress. This template will basically copy any creation ByteCode sent and put it as its runtime Bytecode using a universal code copy.
In the case we are deploying an upgradable contract (i.e that will be behind a proxy), we don't need to send the creationByteCode nor deploy the template since we already deployed it at the factory constructor.
### Proxy Deployment
This procedure deploys the metamorphic code (0x6020363636335afa1536363636515af43d36363e3d36f3), which will at construction:
1. Get the current _implementationAddress in the factory (msg.sender/caller) via a staticCall.
2. Perform a delegateCall to the _implementationAddress to execute that runtimeBytecode of the template (which is actually a creationByteCode of another contract) as its own creation ByteCode. This will yield any contract that we want to deploy at a deterministic location using the same creation ByteCode.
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