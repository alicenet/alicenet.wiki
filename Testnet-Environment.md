The AliceNet test environment currently consists of layer 1 and layer 2 systems. The Layer 1 is deployed on [Ethereum Goerli tesnet](https://goerli.etherscan.io/) and the Layer 2 is on the AliceNet test network.

# Requirements

Make sure to change your wallet plugin (e.g Metamask) to connect to the Goerli environment. In addition to this, in order to interact with the AliceNet environment and get some of the faucets (Legacy token, ALCA faucet, ALCB faucet), you will need some GoerliETH to use to exchange for the faucets on the Goerli Uniswap V3 pools. You can get some GoerliETH for free at https://goerli-faucet.pk910.de/

# Goerli Smart Contracts

We have Uniswap V3 Goerli Pools for  the ALCA, and the Legacy Token. Change your metamask plugin to the Goerli network and use the addresses below to in the https://app.uniswap.org/#/swap to aquire the faucets using GoerliETH. You can aquire ALCB faucets directly on the ALCB contract via the `mint` method.

| AliceNet Factory Deployment Block|
|---|
| 8386638 |

| Contract           | Proxy                                                                                                                    | Implementation                                                                                                           |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| AliceNet Factory   | -    | [0xe142baB802B1edA3ED369FC8B8d58ffB912f1105](https://goerli.etherscan.io/address/0xe142baB802B1edA3ED369FC8B8d58ffB912f1105#code) |
| Legacy Token/MadToken faucet | - | [0x6f14CEe6502E0bDdB50FE9727294235655c86517](https://goerli.etherscan.io/token/0x6f14CEe6502E0bDdB50FE9727294235655c86517)|
| ALCA               | -    | [0xe7B2F9fE8E39BD9097344648A5BfC839359D253c](https://goerli.etherscan.io/address/0xe7B2F9fE8E39BD9097344648A5BfC839359D253c#code) |
| ALCB               | -    | [0xf5976D554E6E35ffcE8c45c24a1e3E069e163CE0](https://goerli.etherscan.io/address/0xf5976D554E6E35ffcE8c45c24a1e3E069e163CE0#code) |
| ALCABurner         | [0x961efEF81642381a9B2EedbD35dD312F588f231f](https://goerli.etherscan.io/address/0x961efEF81642381a9B2EedbD35dD312F588f231f#code) | [0xaFcfA452A342F1475e44890A554590b92b453D65](https://goerli.etherscan.io/address/0xaFcfA452A342F1475e44890A554590b92b453D65#code) |
| ALCAMinter         | [0x3376d6153Aad16B478Edb316381A05b72F4E2f7d](https://goerli.etherscan.io/address/0x3376d6153Aad16B478Edb316381A05b72F4E2f7d#code) | [0x0A172d387b4f5E7082eb526005AF57e9D7F7d6e6](https://goerli.etherscan.io/address/0x0A172d387b4f5E7082eb526005AF57e9D7F7d6e6#code) |
| Dynamics           | [0xa022741970d5F18E808F602eE5DCF910AeAFed08](https://goerli.etherscan.io/address/0xa022741970d5F18E808F602eE5DCF910AeAFed08#code) | [0xa0D2AA54B566885300a24E22598fF9414aae2cCb](https://goerli.etherscan.io/address/0xa0D2AA54B566885300a24E22598fF9414aae2cCb#code) |
| Foundation         | [0x0dEF22933cF1E0bf1a1CaD01D51d4cc647Fd629F](https://goerli.etherscan.io/address/0x0dEF22933cF1E0bf1a1CaD01D51d4cc647Fd629F#code) | [0x899165d76b1F34Fbc728ffaCDb00E84F1211ac18](https://goerli.etherscan.io/address/0x899165d76b1F34Fbc728ffaCDb00E84F1211ac18#code) |
| Public Staking     | [0x14030a89ebfe53b3bcca113a66ebb19db60eb264](https://goerli.etherscan.io/address/0x14030a89ebfe53b3bcca113a66ebb19db60eb264#code) | [0x115748dadd1b299390d0b9e22ff4c9c0f83b7f8f](https://goerli.etherscan.io/address/0x115748dadd1b299390d0b9e22ff4c9c0f83b7f8f#code) |
| Snapshots          | [0xf8b064665022Ec3B645D427107ded2D9Ea9DABD9](https://goerli.etherscan.io/address/0xf8b064665022Ec3B645D427107ded2D9Ea9DABD9#code) | [0xbACC9629B4aA89FcC1B5D09E097a0F3e8214F5fB](https://goerli.etherscan.io/address/0xbACC9629B4aA89FcC1B5D09E097a0F3e8214F5fB#code) |
| Staking Descriptor | [0xa38D31897d6cb9ba36b6a24AdC4F21c1Efcd5156](https://goerli.etherscan.io/address/0xa38D31897d6cb9ba36b6a24AdC4F21c1Efcd5156#code) | [0xE2E0a2A82080c2F62d0be16CD04dA46e7a18870F](https://goerli.etherscan.io/address/0xE2E0a2A82080c2F62d0be16CD04dA46e7a18870F#code) |
| Validator Pool     | [0x94D312746da15309eaec694b3DF0ed7ad7F27d40](https://goerli.etherscan.io/address/0x94D312746da15309eaec694b3DF0ed7ad7F27d40#code) | [0x9f246a742DB2569aA7722d59Da9CB11a8b892534](https://goerli.etherscan.io/address/0x9f246a742DB2569aA7722d59Da9CB11a8b892534#code) |
| Validator Staking  | [0xC88dBcD3a9FdCD443c8c2b3047276322d13B2AEf](https://goerli.etherscan.io/address/0xC88dBcD3a9FdCD443c8c2b3047276322d13B2AEf#code) | [0x1AdDa3054A307B892ef92E74Cc797dd5a1F83455](https://goerli.etherscan.io/address/0x1AdDa3054A307B892ef92E74Cc797dd5a1F83455#code) |
| Distribution  | [0x398DA5A8dDf6B7ee612a63EA42F715914Ce24789](https://goerli.etherscan.io/address/0x398DA5A8dDf6B7ee612a63EA42F715914Ce24789#code) | [0x79231ff3F5fb158e6a28C1327284073399CC588C](https://goerli.etherscan.io/address/0x79231ff3F5fb158e6a28C1327284073399CC588C#code) |
| ETHDKG Accusations | [0xf59aAD5Eba946e1aCDCF03e8e0aD4Fb3211Be631](https://goerli.etherscan.io/address/0xf59aAD5Eba946e1aCDCF03e8e0aD4Fb3211Be631#code) | [0xF8E2CBCB13Fc19B559cAd8b55c2C6032851765F3](https://goerli.etherscan.io/address/0xF8E2CBCB13Fc19B559cAd8b55c2C6032851765F3#code) |
| ETHDKG Phases      | [0x3D4575250478B2934A879eC4cA10Ff8Db4253c97](https://goerli.etherscan.io/address/0x3D4575250478B2934A879eC4cA10Ff8Db4253c97#code) | [0x7D8Ec9D2823886E3C2C48E9eA325d01d482251C3](https://goerli.etherscan.io/address/0x7D8Ec9D2823886E3C2C48E9eA325d01d482251C3#code) |
| ETHDKG             | [0x16e6aAb6089023E3cfAD6AF8BF81706d74D37408](https://goerli.etherscan.io/address/0x16e6aAb6089023E3cfAD6AF8BF81706d74D37408#code) | [0xA4FEbA1AAA2BFDD10562De2573b69CCd1C280342](https://goerli.etherscan.io/address/0xA4FEbA1AAA2BFDD10562De2573b69CCd1C280342#code) |
| Lockup             | -    | [0x1c109F0edEc96d5d10cCE90e34b654EEFc218885](https://goerli.etherscan.io/address/0x1c109F0edEc96d5d10cCE90e34b654EEFc218885#code) |
| ValidatorStakingV1 | -    | [0x27E33092ca38CDF60FA4656DF6BBC804511aD21d](https://goerli.etherscan.io/address/0x27E33092ca38CDF60FA4656DF6BBC804511aD21d#code) |



> Some of the AliceNet smart contracts are behind a Proxy for future upgradability. Proxy contracts are a simple wrapper or `proxy` which users interact with directly and is in charge of forwarding transactions to and from the second contract, which contains the `implementation` logic. Therefore, if you need to interact with a smart contract that is behind a Proxy (e.g `Public Staking`), do it using it's proxy address instead of the Implementation address! More general information about proxies can be seen [here](https://docs.openzeppelin.com/upgrades-plugins/1.x/proxies#upgrading-via-the-proxy-pattern).