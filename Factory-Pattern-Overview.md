
Smart Contracts Deployment Overview
===================================

Before we dive into the details of how the AliceNet smart contract factory works, we need to review some concepts about the deployment of the smart contract. If you already know about the differences between the `creation Bytecode` and the `runtime Bytecode` and how a smart contract is deployed, feel free to skip this section.
 
Contract Compilation and Bytecodes
--------------------

Upon a Smart Contract compilation, any code will be compiled into EVM opcodes. These opcodes are low-level instructions that tell the Ethereum nodes how to execute the logic of a smart contract.

From the compilation, two arrays of bytes with the beforementioned EVM opcodes (bytecodes) are generated:

- Runtime Bytecode
- Creation Bytecode

Let now analyze the runtime and creation bytecode for the following smart contract written in solidity:

```javascript
contract Test {
   uint8 a;
   constructor() {
       a = (0xaa);
   }
}
```

### Runtime Bytecode

For the example above the runtime bytecode is:

```
6080604052600080fdfea26469706673582212209a4abe04ec0a018b5dae76c89076a279d96e8930a84eba900e6b4cb494ab638c64736f6c63430008100033
```

The Runtime Bytecode is the code that will be stored on-chain and it holds the logic of the smart contract.

### Creation Bytecode

For the example above the `creation bytecode` is: 

```
6080604052348015600f57600080fd5b5060aa6000806101000a81548160ff021916908360ff160217905550603f8060386000396000f3fe
6080604052600080fdfea26469706673582212209a4abe04ec0a018b5dae76c89076a279d96e8930a84eba900e6b4cb494ab638c64736f6c63430008100033
```
> The code separated in the second line is the included runtime bytecode.

The Creation Bytecode is the code that initializes the logic and state and deploys the previous runtime bytecode to the Ethereum network. I.e, when a creation bytecode is executed by the Ethereum node, it will return the runtime bytecode that will be actually stored by the nodes.

The `creation byteCode` is composed of:

- Constructor logic
- Runtime Bytecode
- Constructor parameters
- Storage variables initialization

Contract Deployment
-------------------

With the generated creation bytecode, we can deploy a smart contract through an Ethereum transaction. This transaction should have:

- No "to" address informed
- Init data field with creation bytecode

The transaction will execute two consecutive operations:

- Contract Initialization
- Contract Creation

### Contract Initialization

Upon the transaction being received, the standard initialization procedure does the following:

- Runs the code in the contract's constructor
- Set storage values
- Set contract value (if the contract has a payable fallback function)
- Copies the code for the rest of the contract into memory and returns it.

### Contract Creation

This procedure stores the returned runtime bytecode by the previous operation in the runtime location of a calculated address. The address for an Ethereum contract is deterministically computed from several parameters depending on the method (opcode) used:

- CREATE
- CREATE2

#### CREATE

With this method the address of the contract is calculated at deployment time based on the following parameters:

- Address of its origin (sender) 
- How many transactions the creator has sent (nonce).

This method can be implemented in Solidity as follows:

```javascript
function getAddress(address _origin, uint _nonce) public pure returns(address) {
   bytes  memory data;
   if (_nonce == 0x00)           data = abi.encodePacked(byte(0xd6), byte(0x94), _origin, byte(0x80));
   else  if (_nonce <= 0x7f)     data = abi.encodePacked(byte(0xd6), byte(0x94), _origin, byte(_nonce));
   else  if (_nonce <= 0xff)     data = abi.encodePacked(byte(0xd7), byte(0x94), _origin, byte(0x81), uint8(_nonce));
   else  if (_nonce <= 0xffff)   data = abi.encodePacked(byte(0xd8), byte(0x94), _origin, byte(0x82), uint16(_nonce));
   else  if (_nonce <= 0xffffff) data = abi.encodePacked(byte(0xd9), byte(0x94), _origin, byte(0x83), uint24(_nonce));
   else data = abi.encodePacked(byte(0xda), byte(0x94), _origin, byte(0x84), uint32(_nonce));
   return  address(keccak256(data));
}
```

To create contracts with this method CREATE EVM opcode must be used.

#### CREATE2

With CREATE2 method, the address of the contract is calculated at deployment time based on the following parameters:

- Fixed string 0xff
- Address of its creator (sender) 
- The salt (a random bytes32)
- Contract's creation code along with initialization parameters

The CREATE2 method is more reliable in pre-computing an address of a smart contract than the normal `CREATE`. CREATE2 has many benefits, including the creation of metamorphic contracts and better access control mechanism.

The following code shows how to compute an address of a contract generated via CREATE2:

```javascript
function getAddress(bytes memory bytecode, uint _salt) public view returns (address) {
    bytes32 hash = keccak256(
        abi.encodePacked(bytes1(0xff), address(this), _salt, keccak256(bytecode))
    );
    // NOTE: cast the last 20 bytes of hash to address
    return address(uint160(uint(hash)));
}
```

The downside of CREATE2, is that we need to keep track of the hash of `creation bytecode`of the deployed contract. This downside is solved by the AliceNet factory as will be explained in the next steps.