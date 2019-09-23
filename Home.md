# Tests

## Suites of contracts on Ropsten
* [v1.0.0-ropsten.1](https://github.com/hubiinetwork/lottery-oracle-contracts/releases/tag/v1.0.0-ropsten.1)
* [v1.0.0-ropsten.2](https://github.com/hubiinetwork/lottery-oracle-contracts/releases/tag/v1.0.0-ropsten.2)
* [v1.0.0-ropsten.3](https://github.com/hubiinetwork/lottery-oracle-contracts/releases/tag/v1.0.0-ropsten.3)

## Configuration

* NaiveTotalResolutionEngine 
  * v1.0.0-ropsten.1 - v1.0.0-ropsten.3
    * `amount = 1000` (I.e. the market will resolve if there is 1000 tokens staked in either direction)
* AlphaBetaGammaResolutionEngine
  * v1.0.0-ropsten.2 - v1.0.0-ropsten.3
    * `alpha = 2` ("The total number of tokens staked on the market is more than alpha times the number of tokens posted for the Bounty")
    * `beta = 60%` ("The percentage of tokens staked on either option across the market exceeds beta %") 
    * `gamma = 3` ("The total number of addresses staking tokens exceeds gamma")

## Howto

* Assure you own stake tokens by calling [StakeToken's `balanceOf()` function](https://ropsten.etherscan.io/address/0x28811814228F19b0026D3A6B643dC66E5db8a6a4#readContract).
  * If you don't have stake tokens we'll mint for you. Current minters are Mark and Jens Ivar.
* Assign allowance to Oracle by calling [StakeToken's `approve(address spender, uint256 amount)` function](https://ropsten.etherscan.io/address/0x28811814228F19b0026D3A6B643dC66E5db8a6a4#writeContract) with amount greater than or equal to the amount you want to stake. If you want to stake multiple times you can approve of allowance equal to the total amount to be staked.
* Stake tokens by calling [Oracle's `stake(address _resolutionEngine, uint256 _verificationPhaseNumber, bool _status, uint256 _amount)` function](https://ropsten.etherscan.io/address/0xdc6cc91DD9353F583194060FAebCf5904E9b9d62#writeContract).
* Call the metrics functions of the respective resolution engine ([NaiveTotalResolutionEngine](https://ropsten.etherscan.io/address/0xA80D3709A2DfeABb0Ff30B41Fad857630aD61E85#readContract) or [AlphaBetaGammaResolutionEngine](https://ropsten.etherscan.io/address/0x9eE4a10514Fb6441c40dae0E9219dab95e061373#readContract)). Also here you may check whether resolution criteria are met (`resolutionCriteriaMet`) and the amount needed to be staked in any of the two directions in order to meet the resolution criteria (`resolutionDeltaAmount()`).
* When a phase/market is resolved this may be verified by a bump in the resolution engine's `verificationPhaseNumber`.
* You may also inspect the state of both open and closed verification phases by the resolution engine's function `verificationPhaseByPhaseNumber()`
  * Values of `state`: `0` = unopened, `1` = opened (i.e. active, accepting stakes), `2` = closed
  * Values of `result`: `0`= null (no result), `1` = true, `2` = false
* You may stage payout with [Oracle's function `stagePayout(address _resolutionEngine, uint256 _firstVerificationPhaseNumber, uint256 _lastVerificationPhaseNumber)`].(https://ropsten.etherscan.io/address/0xdc6cc91DD9353F583194060FAebCf5904E9b9d62#writeContract)
* Finally you may withdraw with [Oracle's function `withdraw(address _resolutionEngine, uint256 _amount)`](https://ropsten.etherscan.io/address/0xdc6cc91DD9353F583194060FAebCf5904E9b9d62#writeContract).