The AliceNet protocols use a smart contract factory to deploy most of its smart contracts. The following section will explain at a high level what is a smart contract factory.

Factory Contracts
-----------------

Factories are contracts that are used to deploy other contracts, this pattern presents many advantages such as:

- Save gas
- Access Control fine-tune
- Keep track of deployments

This pattern can be implemented in Solidity using the CREATE2 method as follows:

```javascript
 function deploy(bytes memory bytecode, uint _salt) public payable {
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

Although the above deploy code is written in assembly (YUL), the same effect can be achieved using the solidity new operator along with the salt parameter

```
Contract contract = new Contract{salt: salt}(arg)
```