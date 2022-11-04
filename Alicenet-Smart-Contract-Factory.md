Most of the Smart contracts used by the AliceNet Protocol are deployed via a [[Smart Contract factory]]. The AliceNet factory contract implements some novel solutions to deploy any smart contract at a deterministic location by leveraging [[Metamorphic Contracts]] and how the [[Smart Contract Compilation and Deployment]] happens.

The deployment of the contract via the AliceNet factory at a deterministic address is basically composed of 2 steps:
- Deployment of a template contract that contains as `runtime bytecode` the `creation bytecode` of the contract that we want to deploy at a deterministic location.
- Deployment of the metamorphic contract with static `creation bytecode` that at construction time will call the template contract and execute any logic in there as if it was its own constructor.

The following sections will cover these 2 steps in detail.

> Tho better understand the EVM opcodes presented in the next sections, we recommend the website: [evm codes](https://www.evm.codes/) and its [playground](https://www.evm.codes/playground).

## Template Contracts

Template contracts are contracts with contain a `creation bytecode of another smart contract` in its runtime code portion. This is done by appending an 8-byte universal code copy (`38585839386009F3`) to the beginning of any smart contract creation bytecode. 

During deployment, in the constructor phase, this appended bytecode will execute first and return all values after its last opcode (`F3`) to be stored in the runtime code location. In other words, the deployed contract is basically a blob o data (creation bytecode of another contract) with an address.

The code copy bytecode can be decoded as:

```
0x00 38 codesize
0x01 58 pc                codesize
0x02 58 pc                01 | codesize
0x03 39 codecopy          02 | 01 | codesize
0x04 38 codesize
0x05 60 push1 09          codesize
0x07 f3 return            09 | codesize
```

> The resultant creation code `38585839386009F3` is denominated `UNIVERSAL_DEPLOY_CODE` and basically returns whatever comes after the `return` opcode (F3) as runtime code.

This is the solidity code responsible for deploying the template:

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

The above code does the following:

- Takes the deployment bytecode specified as a parameter
- Appends the universal deploy code at the beginning
- Creates a contract with the resultant bytecode
- Updates the `_implementation` state variable with the deployed address

## Metamorphic deployment

This procedure always deploys the metamorphic code `0x6020363636335afa1536363636515af43d36363e3d36f3`.

This is the mnemonic of metamorphic bytecode above:
```
0x00 60 PUSH1 20
0x02 36 CALLDATASIZE          20
0x03 36 CALLDATASIZE          0 | 20
0x04 36 CALLDATASIZE          0 | 0 | 20
0x05 33 CALLER                0 | 0 | 0 | 20
0x06 5a GAS                   CALLER | 0 | 0 | 0 | 20
0x07 fa STATICCALL            GAS | CALLER | 0 | 0 | 0 | 20
0x08 15 ISZERO                templateaddress
0x09 36 CALLDATASIZE          0
0x0a 36 CALLDATASIZE          0 | 0
0x0b 36 CALLDATASIZE          0 | 0 | 0
0x0c 36 CALLDATASIZE          0 | 0 | 0 | 0
0x0d 51 MLOAD                 0 | 0 | 0 | 0 | 0
0x0e 5a GAS                   address | 0 | 0 | 0 | 0
0x0f f4 DELEGATECALL          GAS | address | 0 | 0 | 0 | 0
0x10 3d RETURNDATASIZE
0x11 36 CALLDATASIZE          RETURNDATASIZE
0x12 36 CALLDATASIZE
0x13 3e RETURNDATACOPY
0x14 3d RETURNDATASIZE
0x15 36 CALLDATASIZE
0x16 f3 RETURN
```

The above code will at deployment/construction time: 

1. Get the current `_implementation` address in the factory `msg.sender/caller` via a `staticCall`.
2. Perform a `delegateCall` to the `_implementation` address to execute that `runtime bytecode` of the template (which is actually a `creation bytecode` of another contract) as its own `creation bytecode`. This will yield any contract that we want to deploy at a deterministic location using the same `creation bytecode`.

In other words, when a metamorphic contract `delegateCall` into a template contract, it is essentially running the constructor of the contract that we want at a deterministic location (which we deployed the template for) with a `static creation bytecode`. The solidity code that performs this deployment can be seen [here](https://github.com/alicenet/meta-proxy-factory/blob/main/contracts/ProxyFactoryBase.sol#L307).

This whole process allows us to perform checks to see if a contract was deployed via the factory by only knowing its salt. In addition to this, we don't need to store the hashes of `creation bytecodes` of every deployed contract since it's always the same because of the metamorphic contract, making the whole process gas-wise cheaper.

Example of code that computes a deterministic address of a contract deployed via the factory (or that will be deployed) only knowing the factory address and the contract salt:

```javascript
function getMetamorphicContractAddress(bytes32 _salt, address _factory)
    public
    pure
    returns (address)
{
    // bytecode for metamorphic contract
    // 6020363636335afa1536363636515af43d36363e3d36f3
    bytes32 metamorphicContractBytecodeHash_ = 0x1c0bf703a3415cada9785e89e9d70314c3111ae7d8e04f33bb42eb1d264088be;
    return
        address(
            uint160(
                uint256(
                    keccak256(
                        abi.encodePacked(
                            hex"ff",
                            _factory,
                            _salt,
                            metamorphicContractBytecodeHash_
                        )
                    )
                )
            )
        );
}
```

## Upgradable contracts at a deterministic location

To deploy contracts that will be upgradable the AliceNet factory will deploy a [`Proxy` contract](https://github.com/alicenet/alicenet/blob/main/bridge/contracts/Proxy.sol) at a deterministic location using the method specified above. The logic contract, the contract behind the proxy that actually has the logic that we want to execute, is deployed as a normal contract (with CREATE opcode) and the address is set in the Proxy.

### Proxy Contract

The [proxy contract](https://github.com/alicenet/alicenet/blob/main/bridge/contracts/Proxy.sol) has a fallback function that contains an admin function to change the implementation or lock upgradeability of the proxy. The factory has an `_upgradeProxy` function for upgrading proxies by changing their logic contract address. To allow upgrade lock logic contract can implement `ProxyInternalUpgradeLock`.

### Deploying Upgradeable Proxies

By default, a proxy template is deployed in the constructor of the [Alicenet factory](https://github.com/alicenet/alicenet/blob/main/bridge/contracts/libraries/factory/AliceNetFactoryBase.sol#L61). Therefore, we don't need to send the `creation byteCode` nor deploy the template since we already deployed a proxy template it at the factory constructor.

The solidity code that deploys the Proxy:

```javascript
function _deployProxy(bytes32 salt_) internal returns (address contractAddr) {
    address proxyTemplate = _proxyTemplate;
    assembly {
        // store proxy template address as implementation,
        sstore(_implementation.slot, proxyTemplate)
        let ptr := mload(0x40)
        mstore(0x40, add(ptr, 0x20))
        // put metamorphic code as initCode
        // push1 20
        mstore(ptr, shl(72, 0x6020363636335afa1536363636515af43d36363e3d36f3))
        contractAddr := create2(0, ptr, 0x17, salt_)
    }
    _codeSizeZeroRevert((_extCodeSize(contractAddr) != 0));
    // record the contract salt to the contracts array
    _contracts.push(salt_);
    emit DeployedProxy(contractAddr);
    return contractAddr;
}
```

The function above basically sets the `_implementation` variable to the value in `_proxyTemplate` (template that has the Proxy `creation code`) and deploys a metamorphic contract with a salt that identifies that contract.

The logic contract can be deployed using normal deployment methods, e.g [`deployCreate`](https://github.com/alicenet/alicenet/blob/main/bridge/contracts/AliceNetFactory.sol#L74). Then, we can use the [`upgradeProxy`](https://github.com/alicenet/alicenet/blob/main/bridge/contracts/AliceNetFactory.sol#L161) function in the factory to point the proxy to the logic contract location (Init call data can also be passed in as an argument to initialize the proxy). All these calls can also be done with one transaction using `multiCall` function available in the factory.

## AliceNet Factory Full implementation

The full implementation of the AliceNet factory can be found as a standalone javascript library here: [alicenet/meta-proxy-factory](https://github.com/alicenet/meta-proxy-factory).

