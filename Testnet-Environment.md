The AliceNet test environment currently consists of layer 1 and layer 2 systems. The Layer 1 is deployed on [Ethereum Goerli tesnet](https://goerli.etherscan.io/) and the Layer 2 is on the AliceNet test network.

# Requirements

Make sure to change your wallet plugin (e.g Metamask) to connect to the Goerli environment. In addition to this, in order to interact with the AliceNet environment and get some of the faucets (Legacy token, ALCA faucet, ALCB faucet), you will need some GoerliETH. You can get some GoerliETH for free at https://goerli-faucet.pk910.de/

# Goerli Smart Contracts

| AliceNet Factory Deployment Block|
|---|
| 8665230 |

| Contract           | Proxy                                                                                                                    | Implementation                                                                                                           |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| AliceNet Factory   | -    | [0x7670D3C27a3D02958388cA81b0874B9772FACD61](https://goerli.etherscan.io/address/0x7670D3C27a3D02958388cA81b0874B9772FACD61#code) |
| Legacy Token/MadToken faucet | - | [0xAbe16Dc8A4698c725e96Bc821d2D31677b0B7459](https://goerli.etherscan.io/address/0xAbe16Dc8A4698c725e96Bc821d2D31677b0B7459)|
| ALCA               | -    | [0xa5b687FeC6612F5fd43DAd517e21b2b069cE1A02](https://goerli.etherscan.io/address/0xa5b687FeC6612F5fd43DAd517e21b2b069cE1A02#code) |
| ALCB               | -    | [0x3Ef3dd59019eAD2D173c259BE9C1b517c82F8BEC](https://goerli.etherscan.io/address/0x3Ef3dd59019eAD2D173c259BE9C1b517c82F8BEC#code) |
| ALCABurner         | [0x0275E7505691392Ee4655cC43ff8EA7965287f2B](https://goerli.etherscan.io/address/0x0275E7505691392Ee4655cC43ff8EA7965287f2B#code) | [0xaFcfA452A342F1475e44890A554590b92b453D65](https://goerli.etherscan.io/address/0xaFcfA452A342F1475e44890A554590b92b453D65#code) |
| ALCAMinter         | [0x0c8b6b8fE325B5bCF5182F4b27Cb2F8A6fc07dc8](https://goerli.etherscan.io/address/0x0c8b6b8fE325B5bCF5182F4b27Cb2F8A6fc07dc8#code) | [0x0A172d387b4f5E7082eb526005AF57e9D7F7d6e6](https://goerli.etherscan.io/address/0x0A172d387b4f5E7082eb526005AF57e9D7F7d6e6#code) |
| Dynamics           | [0xB5A18e4Ea305CeA3dB6f13051620Ef38fe60e60E](https://goerli.etherscan.io/address/0xB5A18e4Ea305CeA3dB6f13051620Ef38fe60e60E#code) | [0xa0D2AA54B566885300a24E22598fF9414aae2cCb](https://goerli.etherscan.io/address/0xa0D2AA54B566885300a24E22598fF9414aae2cCb#code) |
| Public Staking     | [0x35BF21fEd5E66467238091a748acf2e430664e1D](https://goerli.etherscan.io/address/0x35BF21fEd5E66467238091a748acf2e430664e1D#code) | [0x115748dadd1b299390d0b9e22ff4c9c0f83b7f8f](https://goerli.etherscan.io/address/0x115748dadd1b299390d0b9e22ff4c9c0f83b7f8f#code) |
| Snapshots          | [0xF73E189C8c240dE2bdBd50671CEaa708A881B682](https://goerli.etherscan.io/address/0xF73E189C8c240dE2bdBd50671CEaa708A881B682#code) | [0xbACC9629B4aA89FcC1B5D09E097a0F3e8214F5fB](https://goerli.etherscan.io/address/0xbACC9629B4aA89FcC1B5D09E097a0F3e8214F5fB#code) |
| Staking Descriptor | [0x987ca3791A5D5A4B519B1C87a0540255e2aAb1D3](https://goerli.etherscan.io/address/0x987ca3791A5D5A4B519B1C87a0540255e2aAb1D3#code) | [0xE2E0a2A82080c2F62d0be16CD04dA46e7a18870F](https://goerli.etherscan.io/address/0xE2E0a2A82080c2F62d0be16CD04dA46e7a18870F#code) |
| Validator Pool     | [0x168BcD695834862686B71EC85AfD02bcC0271E8F](https://goerli.etherscan.io/address/0x168BcD695834862686B71EC85AfD02bcC0271E8F#code) | [0x9f246a742DB2569aA7722d59Da9CB11a8b892534](https://goerli.etherscan.io/address/0x9f246a742DB2569aA7722d59Da9CB11a8b892534#code) |
| Validator Staking  | [0x2B0F4c23dDAbEADE04F67D4DF0a0DbFB25BFfa86](https://goerli.etherscan.io/address/0x2B0F4c23dDAbEADE04F67D4DF0a0DbFB25BFfa86#code) | [0x1AdDa3054A307B892ef92E74Cc797dd5a1F83455](https://goerli.etherscan.io/address/0x1AdDa3054A307B892ef92E74Cc797dd5a1F83455#code) |
| Distribution  | [0xD5D0457BCf8CE93D4094cC6eb2AB86966a2CD8d2](https://goerli.etherscan.io/address/0xD5D0457BCf8CE93D4094cC6eb2AB86966a2CD8d2#code) | [0x79231ff3F5fb158e6a28C1327284073399CC588C](https://goerli.etherscan.io/address/0x79231ff3F5fb158e6a28C1327284073399CC588C#code) |
| ETHDKG Accusations | [0x2A53A46bd19791f9Af732e1EAdD75b228548FB1A](https://goerli.etherscan.io/address/0x2A53A46bd19791f9Af732e1EAdD75b228548FB1A#code) | [0xF8E2CBCB13Fc19B559cAd8b55c2C6032851765F3](https://goerli.etherscan.io/address/0xF8E2CBCB13Fc19B559cAd8b55c2C6032851765F3#code) |
| ETHDKG Phases      | [0xEb18898261E16B6CC8e6046a3f6d53Acb8CC0dfc](https://goerli.etherscan.io/address/0xEb18898261E16B6CC8e6046a3f6d53Acb8CC0dfc#code) | [0x7D8Ec9D2823886E3C2C48E9eA325d01d482251C3](https://goerli.etherscan.io/address/0x7D8Ec9D2823886E3C2C48E9eA325d01d482251C3#code) |
| ETHDKG             | [0x01ed5054ebb16eB02516eb4f4d429B6173bCD2Df](https://goerli.etherscan.io/address/0x01ed5054ebb16eB02516eb4f4d429B6173bCD2Df#code) | [0xA4FEbA1AAA2BFDD10562De2573b69CCd1C280342](https://goerli.etherscan.io/address/0xA4FEbA1AAA2BFDD10562De2573b69CCd1C280342#code) |



> Some of the AliceNet smart contracts are behind a Proxy for future upgradability. Proxy contracts are a simple wrapper or `proxy` which users interact with directly and is in charge of forwarding transactions to and from the second contract, which contains the `implementation` logic. Therefore, if you need to interact with a smart contract that is behind a Proxy (e.g `Public Staking`), do it using it's proxy address instead of the Implementation address! More general information about proxies can be seen [here](https://docs.openzeppelin.com/upgrades-plugins/1.x/proxies#upgrading-via-the-proxy-pattern).