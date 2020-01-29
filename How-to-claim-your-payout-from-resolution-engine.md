# Claim payout workflow

## General considerations

In order to invoke state changing functions you need to be able to sign transactions. Please see [[How to sign with MetaMask at Etherscan|How-to-sign-with-metamask-at-etherscan]] for details including a.o. the important selection of appropriate gas price for your transaction. The steps below, some of which involve signing transactions to _write_ to the contract, are depicted with Etherscan's interface.

## Estimate your claimable payout

Function `Oracle.calculatePayout(address _resolutionEngine, address _wallet, uint256 _firstVerificationPhaseNumber, uint256 _lastVerificationPhaseNumber)` may be called to obtain a wallet's claimable amount on a resolution engine and for a span of verification phase numbers.

[[images/oracle-calculate-payout.png]]

## Stage the payout

Invoke `Oracle.stagePayout(address _resolutionEngine, uint256 _firstVerificationPhaseNumber, uint256 _lastVerificationPhaseNumber)` with the resolution engine's address as argument and verification phase number (inclusive) boundaries.

[[images/oracle-stage-payout.png]]

## View your staged amount

Call `Oracle.stagedAmountByWallet(address _resolutionEngine, address _wallet)` with the resolution engine's as well as your own wallet's addresses as arguments. Note that the staged amount may have contributions from both staged payouts and staged stakes.

[[images/oracle-staged-amount-by-wallet.png]]

## Withdraw

Invoke `Oracle.withdraw(address _resolutionEngine, uint256 _amount)` with the resolution engine's address and withdrawal amount as arguments. Naturally the value of `_amount` can not be greater than the staged amount obtained above.

[[images/oracle-withdraw.png]]