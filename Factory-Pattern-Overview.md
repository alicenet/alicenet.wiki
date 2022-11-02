Alicenet Factory

Deterministic address factory

Metamorphic Contracts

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

| :exclamation:This operation allows the use of the same values for different deployments which allows a contract to be deployed on the same address (providing the previous version has been self destructed)    |
|-----------------------------------------|


This method can be implemented in Solidity as follows:

```
function  getAddress(bytes  memory bytecode, uint _salt)

    public

    view

    returns (address)

{

    bytes32  hash = keccak256(

        abi.encodePacked(bytes1(0xff), address(this), _salt, keccak256(bytecode))

    );

    // NOTE: cast last 20 bytes of hash to address

    return  address(uint160(uint(hash)));

}
```

To create contracts with this method CREATE2 EVM opcode must be used.

| :exclamation: Since one of the parameters to compute a contract address is the creation code itself, it'd seem that a contract could not be re-deployed on the same address with different logic. Further on this document will show how to overcome this limitation.|
|-----------------------------------------|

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