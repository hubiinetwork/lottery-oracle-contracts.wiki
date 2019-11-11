# Using MetaMask when writing to contract in Etherscan's interface

## General considerations

With Etherscan it is possible to write to contracts deployed to mainnet or a set of Ethereum test nets.

In order to change state on a contract deployed to an Ethereum network you'll have to sign a transaction. Etherscan has support for this by allowing you to connect its web interface to a [Web3](https://github.com/ethereum/web3.js) provider.

A Web3 provider may be obtained using the MetaMask browser extension, available for at least Chrome, Firefox, Opera and Brave web browsers. MetaMask by its managed Web3 provider caters for the needs of Etherscan. 

This how-to addresses a few aspects of working with MetaMask when signing transactions generated in Etherscan's web interface.

## Set up MetaMask

Instructions for the installation of MetaMask may be found at [metamask.io](https://metamask.io/).

After installation set up a wallet by creating a new wallet, importing software wallet from elsewhere or connecting to hardware wallet. Finally in MetaMask choose the Ethereum network to operate on.

## Connect Etherscan to MetaMask

Etherscan makes use of MetaMask's Web3 provider to sign and send transactions to the Ethereum network that MetaMask is connected to.

Navigate to Etherscan's interface for writing to contracts. The corresponding interface for the mainnet `Oracle` contract is at https://etherscan.io/address/0xe5d6bc2457b23a8e18216bc5b57f2b67b008d0b9#writeContract.

In the _Write Contract_ tab of Etherscans _Contract_ interface click `Connect to Web3`.

[[images/etherscan-connect-to-web3.png]]

## Confirm transaction and choosing gas price with MetaMask

When you hit the `Write` button in Etherscan's `Write Contract` web interface a MetaMask notification pops up asking you to confirm the initiated transaction. A.o. this notification dialog allows you to choose the gas price for your transaction.

Bear in mind that the gas cost on the Ethereum networks may vary. Choosing too low gas price means that the mining of your transaction will be deferred, possibly indefinitely. On the other hand, choosing too high gas price means that you waste some amount of ETH, yet your transaction is rapidly mined. Recent gas prices may be obtained o.a. from [ETH Gas Station](https://ethgasstation.info/).

We advice that you verify your gas price before hitting `Confirm`. The gas price may be customized by hitting `EDIT` in the `GAS FEE` section of the notification dialog.

[[images/metamask-confirm-edit-gas.png]]

Two alternate tabs may then be chosen to select the gas price. The one labelled `Basic` defines three tiers of gas prices along the lines of the output from ETH Gas Station.

[[images/metamask-gas-basic.png]]

The `Advanced` tab allows more control over the gas price as well as gas limit of your transaction.

[[images/metamask-gas-advanced.png]]

Irrespective of your choice of gas customization tab above make sure to hit the `Save` button for your choice to take effect. Now returned to the parent dialog you may hit `Confirm` in order to sign and send your transaction.