# Adding a contract to deployment

To add a contract to the deployment list first add a custom natspec tag to the top of your solidity contract 

`/// @custom:salt Lockup`
`/// @custom:deploy-type deployCreate`
`contract ContractName {}`

Navigate to Alicenet/bridge directory, then run 
 

***

```shell
npx hardhat clean
npx hardhat compile 
npx hardhat compile
```
# Generate new deployment list and deploymentArgsTemplate 
 this is a hardhat cli task located in bridge/scripts/lib/alicenetFactoryTasks.ts
```shell
npx hardhat generate-deployment-configs
```
This will generate a new deploymentlist found in 
Alicenet/scripts/base-files/deploymentList

And a deployment config file for initializer and constructor arguments 
Alicenet/scripts/base-files/deploymentArgsTemplate

# Adding a new deployment type

to deploy all alicenet contracts defined in the deployment list run

```shell
npx hardhat deploy-contracts
```
or

to deploy on a specific network use option --network and specify network name defined in hardhat.config.ts
```shell
npx hardhat deploy-contracts --network name
```
for more detail run in the Alicenet/bridge directory
```shell
npx hardhat deploy-contracts --help
``` 
