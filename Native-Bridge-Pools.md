#### Context

Bridge Pools allow transfers of assets between chains, Alicenet Native Bridge Pools allow transfers between Ethereum mainnet and Alicenet both ways.
The main reasons for bridging assets into Alicenet is that transactions in Alicenet are:
* Cheaper than Ethereum
* Faster than Ethereum
* As safe as in Ethereum

At high level Bridge Pool contracts operate as following:
* Upon token depositing -> Transfer the tokens from the owner to the Bridge Pool contract and after validation trigger the minting of corresponding tokens on L2 chain.
* Upon token withdrawing -> Trigger the burning of the L2 chain corresponding tokens and after validation transfer the tokens from the Bridge Pool Contract to the owner.

#### Overview

##### Deploying

To enable bridging for a specific ERC token, a particular **Native Bridge Pool Implementation** contract must be deployed for the specific ERC contract.

These implementations will inherit from **Native Bridge Pool Base** contract hence exposing the following operations:
* Initialize -> Restricted only from BridgePoolFactory
* Deposit -> Restricted only from BridgeRouter
* Withdraw -> Restricted only from BridgeRouter

##### Routing


These implementations will be deployed by BridgePoolFactory.sol contract through the selection of a specific Bridge Pool Implementation version and will be initialized for the specified ERC contract address.
A central Bridge Router contract will route calls for depositing/withdrawing to the correct implementation. 