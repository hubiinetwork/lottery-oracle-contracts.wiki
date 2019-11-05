# Resolution engine disablement

In the event that a resolution engine malfunctions, or is suspected of such, the engine may be disabled. The disablement is a two step process.

First, a disablement timer is started whose timeout is at least 30 days. The start of the timer disables any further stakes into the resolution engine and effectively temporarily freezes funds staked.

During the timer span of 30 days it is possible that the malfunction is resolved by means that suggests reenablement of the engine. Then if the timer is stopped and the engine is reenabled staking resumes where it left off when the timer started.

If, however, the resolution engine may not be saved by other means the engine may be disabled after the expiration of the disablement timer. Upon a subsequent disablement of the resolution engine wallets may claim their staked tokens in a manner similar to the claiming of payout.

# Claim stake workflow

## Stage the stake

Call `Oracle.stageStake(address _resolutionEngine)` function with the resolution engine's address as argument.
