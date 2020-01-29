# Resolution engine disablement

In the event that a resolution engine malfunctions, or is suspected of such, the engine may be disabled. The disablement is a two step process.

First, a disablement timer is started whose timeout is at least 30 days. The start of the timer disables any further stakes into the resolution engine and effectively temporarily freezes funds staked.

During the timer span of 30 days it is possible that the malfunction is resolved by means that suggests reenablement of the engine. Then if the timer is stopped and the engine is reenabled staking resumes where it left off when the timer started.

If, however, the resolution engine may not be saved by other means the engine may be disabled after the expiration of the disablement timer. Upon a subsequent disablement of the resolution engine wallets may claim their staked tokens in a manner similar to the claiming of payout.

# Claim stake workflow

## General considerations

In order to invoke state changing functions you need to be able to sign transactions. Please see [[How to sign with MetaMask at Etherscan|How-to-sign-with-metamask-at-etherscan]] for details including a.o. the important selection of appropriate gas price for your transaction. The steps below, some of which involve signing transactions to _write_ to the contract, are depicted with Etherscan's interface.

## Stage the stake

Invoke `Oracle.stageStake(address _resolutionEngine)` with the resolution engine's address as argument.

[[images/oracle-stage-stake.png]]

## View your staged amount

Call `Oracle.stagedAmountByWallet(address _resolutionEngine, address _wallet)` with the resolution engine's as well as your own wallet's addresses as arguments. Note that the staged amount may have contributions from both staged payouts and staged stakes.

[[images/oracle-staged-amount-by-wallet.png]]

## Withdraw

Invoke `Oracle.withdraw(address _resolutionEngine, uint256 _amount)` with the resolution engine's address and withdrawal amount as arguments. Naturally the value of `_amount` can not be greater than the staged amount obtained above.

[[images/oracle-withdraw.png]]