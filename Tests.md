# Tests

## Suites of contracts on Ropsten

### Active/testable
* [v1.0.0-ropsten.6](https://github.com/hubiinetwork/lottery-oracle-contracts/releases/tag/v1.0.0-ropsten.6)
* [v1.0.0-ropsten.7](https://github.com/hubiinetwork/lottery-oracle-contracts/releases/tag/v1.0.0-ropsten.7)

### Deprecated
* [v1.0.0-ropsten.1](https://github.com/hubiinetwork/lottery-oracle-contracts/releases/tag/v1.0.0-ropsten.1) 
* [v1.0.0-ropsten.2](https://github.com/hubiinetwork/lottery-oracle-contracts/releases/tag/v1.0.0-ropsten.2)
* [v1.0.0-ropsten.3](https://github.com/hubiinetwork/lottery-oracle-contracts/releases/tag/v1.0.0-ropsten.3)
* [v1.0.0-ropsten.4](https://github.com/hubiinetwork/lottery-oracle-contracts/releases/tag/v1.0.0-ropsten.4)
* [v1.0.0-ropsten.5](https://github.com/hubiinetwork/lottery-oracle-contracts/releases/tag/v1.0.0-ropsten.5)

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

* Assure you own stake tokens by calling StakeToken's `balanceOf(address account)` function.
  * If you don't have stake tokens we'll mint for you. Current minters are Mark and Jens Ivar.
* Assign allowance to _Oracle_ by calling StakeToken's `approve(address spender, uint256 amount)` function Oracle's address and amount greater than or equal to the amount you want to stake.
  * If you want to stake multiple times you can approve of allowance equal to the total amount to be staked. 
  * **Note that all monetary interactions with resolution engines (i.e. stake, stage and withdraw) are triggered by transactions to Oracle. Hence Oracle is the contract that needs approval in StakeToken. Approving of a resolution engine is a waste of gas and will not enable staking.** 
* Stake tokens by calling Oracle's `stake(address _resolutionEngine, uint256 _verificationPhaseNumber, bool _status, uint256 _amount)` function.
* Call the metrics functions of the respective resolution engine:
  * `metricsByWallet(address _wallet)`
  * `metricsByVerificationPhaseNumber(uint256 _verificationPhaseNumber)`
  * `metricsByVerificationPhaseNumberAndWallet(uint256 _verificationPhaseNumber, address _wallet)`
* You may check whether an engine's resolution criteria are met (`resolutionCriteriaMet`) and the amount needed to be staked in any of the two directions in order to meet the resolution criteria (`resolutionDeltaAmount()`).
* When a phase/market is resolved this may be verified by a bump in the resolution engine's `verificationPhaseNumber`.
* You may also inspect the state of both open and closed verification phases by the resolution engine's function `verificationPhaseByPhaseNumber(uint256 _verificationPhaseNumber)`
  * Values of `state`: `0` = unopened, `1` = opened (i.e. active, accepting stakes), `2` = closed
  * Values of `result`: `0`= null (no result), `1` = true, `2` = false
* You may stage payout from closed verification phases with Oracle's function `stagePayout(address _resolutionEngine, uint256 _firstVerificationPhaseNumber, uint256 _lastVerificationPhaseNumber)`.
* You may stage stake overage, i.e. surplus above which the resolution engine needed to resolve its maket, with Oracle's function `stageStake(address _resolutionEngine, uint256 _firstVerificationPhaseNumber, uint256 _lastVerificationPhaseNumber)`.
* Finally you may withdraw with Oracle's function `withdraw(address _resolutionEngine, uint256 _amount)`.