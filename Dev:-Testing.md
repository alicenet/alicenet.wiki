# Testing

This documentation will guide you through how to run the AliceNet test suite. AliceNet is basically split into two different set of unit tests: solidity unit tests and golang unit tests.

## Requirements

In order to run the test suite, you must have followed and completed the [[Dev: Building]] instructions. In addition to this, you need to install `Forge` in case you want to execute the smart contract fuzzing tests. You can see how to install forge on the [Foundry Official Documentation](https://book.getfoundry.sh/getting-started/installation).

NOTE: You may experience the following error or similar running `forge` tests on your local machine:
```bash
forge: /lib/x86_64-linux-gnu/libc.so.6: version `GLIBC_2.29' not found (required by forge)
forge: /lib/x86_64-linux-gnu/libc.so.6: version `GLIBC_2.28' not found (required by forge)
```
This is due to the GLIBC version on your local machine being lower than the one required by Forge. You can work around this by installing a newer version of GLIBC onto your machine and patching the `forge` executable to use the newer version instead of the built in version on your machine:
1. Install a newer version of GLIBC using something like brew: ```brew install glibc```
2. Install [PatchELF](https://github.com/NixOS/patchelf): ```brew install patchelf```
3. Find the path to the bin folder of your new glibc installation e.g. ```/home/linuxbrew/.linuxbrew/opt/glibc/bin```
4. Find the path to the `forge` installation on your local machine e.g. ```/home/myusername/.foundry/bin/forge```
5. Run the following command (replacing the paths where necessary) to patch `forge` to use your new GLIBC version when executing: 
```bash
patchelf --set-interpreter /home/linuxbrew/.linuxbrew/opt/glibc/bin/ld.so --set-rpath /home/linuxbrew/.linuxbrew/opt/glibc/bin /home/myusername/.foundry/bin/forge
```

## Solidity

To run the hardhat smart contracts tests, you have to be inside the bridge folder. Open a new terminal in the root, and step in the bridge folder with:

```shell
cd bridge
```

Now, you can choose between two different commands to run unit tests.

The two commands are respectively

```bash
npm run test
```

and

```bash
npm run test-parallel
```

We recommend using the `test-parallel` since it will be faster but as trade-off, you won't see the gas cost reporter when the tests are finished.

To run the fuzzing test via forge execute the following command:

```bash
forge test
```

If you wish to see Hardhat's console logs/events etc when running the forge tests, [add `-vv` after the command](https://book.getfoundry.sh/faq#help-i-cant-see-my-logs) to run with a logging verbosity of 2:

```bash
forge test -vv
```

You can add up to 5 v's (`-vvvvv`) depending on the verbosity level of logs you require.

## Golang

The golang tests suite is split into two different sets of unit tests: normal and integration tests.

To run all normal golang unit tests, open a new terminal in the repository root, then run the following command:

```shell
go test -race -v ./...
```

To run the golang integration tests, open a new terminal in the repository root, then run the following command:

```shell
go test -race -tags=integration -timeout=30m -v github.com/alicenet/alicenet/layer1/...
```

During the integration tests, if you want to have even more verbose output, you can set the env variable `ENABLE_SCRIPT_LOG` to `true`.

```shell
ENABLE_SCRIPT_LOG=true go test -race -tags=integration -timeout=30m -v github.com/alicenet/alicenet/layer1/...
```