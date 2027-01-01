---
title: Extrinsics
description: "The following sections contain Extrinsic methods that are part of the Subtensor runtime."
---

# Extrinsics

The following sections contain Extrinsic methods that are part of the Subtensor runtime. On the API, these are exposed via `api.tx.<Pallet>.<call_name>`.

:::info
Generated from Subtensor runtime spec version **608**. Connected to: `wss://entrypoint-finney.opentensor.ai:443`
:::

- **[adminUtils](#pallet-adminutils)**
- **[balances](#pallet-balances)**
- **[baseFee](#pallet-basefee)**
- **[commitments](#pallet-commitments)**
- **[contracts](#pallet-contracts)**
- **[crowdloan](#pallet-crowdloan)**
- **[drand](#pallet-drand)**
- **[ethereum](#pallet-ethereum)**
- **[evm](#pallet-evm)**
- **[grandpa](#pallet-grandpa)**
- **[hashedAccounts](#pallet-hashedaccounts)**
- **[lending](#pallet-lending)**
- **[limitOrders](#pallet-limitorders)**
- **[mevShield](#pallet-mevshield)**
- **[multisig](#pallet-multisig)**
- **[pqKeys](#pallet-pqkeys)**
- **[preimage](#pallet-preimage)**
- **[proxy](#pallet-proxy)**
- **[safeMode](#pallet-safemode)**
- **[scheduler](#pallet-scheduler)**
- **[subtensorModule](#pallet-subtensormodule)**
- **[sudo](#pallet-sudo)**
- **[swap](#pallet-swap)**
- **[system](#pallet-system)**
- **[timestamp](#pallet-timestamp)**
- **[utility](#pallet-utility)**

## `adminUtils` {#pallet-adminutils}

### `activatePqConsensus(aura_from_slot: Slot, grandpa_change_delay: u32, expected_authorities: BoundedVec)`

- **interface**: `api.tx.adminUtils.activatePqConsensus`
- **summary**: Schedule the staged PQ authority set for delayed Aura and GRANDPA enactment, verifying an exact match against `expected_authorities` so neither a missing registration nor a leftover registration from an earlier rotation can slip in.

### `cancelPqConsensusActivation()`

- **interface**: `api.tx.adminUtils.cancelPqConsensusActivation`
- **summary**: Cancel a pending non-forced PQ activation before Aura enacts or GRANDPA signals.

### `clearPqAuthorityRegistrations()`

- **interface**: `api.tx.adminUtils.clearPqAuthorityRegistrations`
- **summary**: Clear all staged PQ authority registrations without touching live authorities or accounts.

### `forceActivatePqConsensus(aura_from_slot: Slot, grandpa_change_delay: u32, median_last_finalized: u32, expected_authorities: BoundedVec)`

- **interface**: `api.tx.adminUtils.forceActivatePqConsensus`
- **summary**: Schedule a forced PQ GRANDPA recovery alongside a coordinated Aura authority update, verifying an exact match against `expected_authorities`.

### `registerPqAuthority(account: AccountId, aura: AuthorityId, aura_pop: BoundedVec<u8, ConstU32<PQ_POP_SIGNATURE_LEN>>, grandpa: sp_consensus_grandpa::AuthorityId, grandpa_pop: BoundedVec<u8, ConstU32<PQ_POP_SIGNATURE_LEN>>)`

- **interface**: `api.tx.adminUtils.registerPqAuthority`
- **summary**: Stage a PQ authority pair and its economic account after real PoP checks.

### `removePqAuthority(aura: AuthorityId)`

- **interface**: `api.tx.adminUtils.removePqAuthority`
- **summary**: Remove a single staged PQ authority registration by Aura key without touching live accounts.

### `scheduleGrandpaChange(next_authorities: AuthorityList, in_blocks: u32, forced: Option<BlockNumberFor<T>>)`

- **interface**: `api.tx.adminUtils.scheduleGrandpaChange`
- **summary**: A public interface for `pallet_grandpa::Pallet::schedule_grandpa_change`.

    Schedule a change in the authorities.

    The change is applied at the end of the current block, so `in_blocks` must be 0. This keeps the authority set and its set ID consistent in every persisted block state.

    If the `forced` parameter is defined, this indicates that the current set has been synchronously determined to be offline. The given block number indicates the median last finalized block number and it should be used as the canon block when starting the new grandpa voter.

    No change should be signaled while any change is pending. Returns an error if a change is already pending.

### `scheduleLegacyGrandpaChange(next_authorities: sp_consensus_grandpa::LegacyAuthorityList, in_blocks: u32, forced: Option<BlockNumberFor<T>>)`

- **interface**: `api.tx.adminUtils.scheduleLegacyGrandpaChange`
- **summary**: Execute a GRANDPA rotation encoded with the original Ed25519 authority list.

### `sudoEnableFlowGate()`

- **interface**: `api.tx.adminUtils.sudoEnableFlowGate`
- **summary**: Cut over to credited flow, preserving the history collected since upgrade. Clear the cached price bar. Flow ranking uses K directly.

### `sudoSetActivityCutoff(netuid: NetUid, activity_cutoff: u16)`

- **interface**: `api.tx.adminUtils.sudoSetActivityCutoff`
- **summary**: The extrinsic sets the activity cutoff for a subnet. It is only callable by the root account or subnet owner. The extrinsic will call the Subtensor pallet to set the activity cutoff.

### `sudoSetActivityCutoffFactor(netuid: NetUid, factor_milli: u32)`

- **interface**: `api.tx.adminUtils.sudoSetActivityCutoffFactor`
- **summary**: The extrinsic sets the activity-cutoff factor for a subnet, in per-mille (1/1000) of the tempo: the effective cutoff in blocks is `(factor × tempo) / 1000`. Bounded to `[MinActivityCutoffFactorMilli, MaxActivityCutoffFactorMilli]`. It is callable by the subnet owner (rate-limited via `OwnerHyperparamUpdate`, respects the admin freeze window) or the root account (bypasses both). This supersedes the absolute-blocks `sudo_set_activity_cutoff`.

### `sudoSetAdjustmentAlpha(netuid: NetUid, adjustment_alpha: u64)`

- **interface**: `api.tx.adminUtils.sudoSetAdjustmentAlpha`
- **summary**: The extrinsic sets the adjustment alpha for a subnet. It is only callable by the root account or subnet owner. The extrinsic will call the Subtensor pallet to set the adjustment alpha.

### `sudoSetAdjustmentInterval(netuid: NetUid, adjustment_interval: u16)`

- **interface**: `api.tx.adminUtils.sudoSetAdjustmentInterval`
- **summary**: The extrinsic sets the adjustment interval for a subnet. It is only callable by the root account, not changeable by the subnet owner. The extrinsic will call the Subtensor pallet to set the adjustment interval.

### `sudoSetAdminFreezeWindow(window: u16)`

- **interface**: `api.tx.adminUtils.sudoSetAdminFreezeWindow`
- **summary**: Sets the admin freeze window length (in blocks) at the end of a tempo. Only callable by root.

### `sudoSetAlphaSigmoidSteepness(netuid: NetUid, steepness: i16)`

- **interface**: `api.tx.adminUtils.sudoSetAlphaSigmoidSteepness`
- **summary**:     **Arguments:**

    - `origin`: The origin of the call, which must be the root account.
    - `netuid`: The unique identifier for the subnet.
    - `steepness`: The Steepness for the alpha sigmoid function. (range is 0-int16::MAX,
    negative values are reserved for future use)

    **Errors:**

    - `BadOrigin`: If the caller is not the root account.
    - `SubnetDoesNotExist`: If the specified subnet does not exist.
    - `NegativeSigmoidSteepness`: If the steepness is negative and the caller is
    root.

    **Weight:**

    Weight is handled by the `#[pallet::weight]` attribute.

### `sudoSetAlphaValues(netuid: NetUid, alpha_low: u16, alpha_high: u16)`

- **interface**: `api.tx.adminUtils.sudoSetAlphaValues`
- **summary**: Sets values for liquid alpha

### `sudoSetBasketClaimDust(row_cap_rao: u64, row_bps: u16, slice_rao: u64, forfeit_cap_rao: u64)`

- **interface**: `api.tx.adminUtils.sudoSetBasketClaimDust`
- **summary**: Sets the four root-claim dust knobs at once. A claim does not sell a fund row whose whole holding is worth less than `min(row_cap_rao, row_bps × anchored NAV)` ([`pallet_subtensor::BasketClaimRowDustCapTao`], [`pallet_subtensor::BasketClaimRowDustBps`]), nor a row where the claimant's own slice is worth less than `slice_rao` ([`pallet_subtensor::BasketClaimSliceDustTao`]), provided that slice is worth at most `forfeit_cap_rao` ([`pallet_subtensor::BasketClaimForfeitCapTao`]) — all at the anchored mark; the skipped slices stay in the fund for the other holders. Zero turns the respective skip off (a zero cap turns every skip off). `row_bps` is at most 10_000 (100%). Declared at four times the sibling one-write basket setter's weight (four writes; a dedicated benchmark exists for CI to measure). Root-only.

### `sudoSetBasketConcentrationCap(cap: u16)`

- **interface**: `api.tx.adminUtils.sudoSetBasketConcentrationCap`
- **summary**: Sets the basket concentration cap ([`pallet_subtensor::BasketConcentrationCap`]): the largest u16-normalized share (`u16::MAX` = 100%) of fund NAV any single holding may reach through a `swap_basket` buy. A cap of `u16::MAX / 16 + 1` forces traded funds to spread across at least 16 holdings. The check is skipped while fewer subnets exist on chain than the cap demands. Root-only.

### `sudoSetBasketDailyTurnoverCap(cap: u16)`

- **interface**: `api.tx.adminUtils.sudoSetBasketDailyTurnoverCap`
- **summary**: Sets the basket daily turnover budget ([`pallet_subtensor::BasketDailyTurnoverCap`]): the capacity of each fund's `swap_basket` turnover bucket as a u16-normalized share of fund NAV (`u16::MAX` = 100%). The bucket refills over [`pallet_subtensor::BasketTradeRefillBlocks`], so at most one capacity can be traded at any instant. Root-only.

### `sudoSetBasketLiquidityCap(cap: u16)`

- **interface**: `api.tx.adminUtils.sudoSetBasketLiquidityCap`
- **summary**: Sets the basket liquidity cap ([`pallet_subtensor::BasketLiquidityCap`]): the largest u16-normalized share of a subnet's alpha reserve (`u16::MAX` = 100%) a fund may hold on that subnet after a `swap_basket` buy. Bounds the fund's exposure to any one pool's liquidity: with cap `L` the value at risk on a pool with TAO reserve `R` is about `R × L² / (1 + L)`. Root-only.

### `sudoSetBasketMinTradeTao(min_trade_rao: u64)`

- **interface**: `api.tx.adminUtils.sudoSetBasketMinTradeTao`
- **summary**: Sets the minimum TAO value through each basket trade leg, in rao. Root-only. Zero disables this additional floor; the general staking minimum still applies.

### `sudoSetBasketTradeMaxSlippageBps(bps: u16)`

- **interface**: `api.tx.adminUtils.sudoSetBasketTradeMaxSlippageBps`
- **summary**: Sets the maximum deviation of a `swap_basket` leg from its configured price reference, in basis points. Must be greater than zero and at most 10_000 (100%). Defaults to 200 (2%). Root-only.

### `sudoSetBasketTradePriceReference(reference: pallet_subtensor::BasketTradePriceReference)`

- **interface**: `api.tx.adminUtils.sudoSetBasketTradePriceReference`
- **summary**: Selects the price reference for `swap_basket` leg bounds: the legacy strictest of the slow EMA, fast EMA, and spot (default), or current spot only. Root-only.

### `sudoSetBasketTradeRefillBlocks(blocks: u64)`

- **interface**: `api.tx.adminUtils.sudoSetBasketTradeRefillBlocks`
- **summary**: Sets the number of blocks over which a `swap_basket` turnover bucket fully refills and destination-pool flow usage decays to zero. Defaults to 7200 blocks; zero is rejected. Root-only.

### `sudoSetBasketTradingEnabled(enabled: bool)`

- **interface**: `api.tx.adminUtils.sudoSetBasketTradingEnabled`
- **summary**: Enables or disables validator basket trading (`swap_basket`) network-wide. Defaults OFF. Gates only the trade path: deposits, claims, dividend accrual, and reads are unaffected. Root-only.

### `sudoSetBasketTradingFrozen(hotkey: AccountId, frozen: bool)`

- **interface**: `api.tx.adminUtils.sudoSetBasketTradingFrozen`
- **summary**: Freezes or unfreezes basket trading for one validator hotkey ([`pallet_subtensor::BasketTradingFrozen`]), e.g. after a suspected key compromise. A frozen fund still accepts deposits and pays claims. Root-only.

### `sudoSetBondsMovingAverage(netuid: NetUid, bonds_moving_average: u64)`

- **interface**: `api.tx.adminUtils.sudoSetBondsMovingAverage`
- **summary**: The extrinsic sets the bonds moving average for a subnet. It is only callable by the root account or subnet owner. The extrinsic will call the Subtensor pallet to set the bonds moving average.

### `sudoSetBondsPenalty(netuid: NetUid, bonds_penalty: u16)`

- **interface**: `api.tx.adminUtils.sudoSetBondsPenalty`
- **summary**: The extrinsic sets the bonds penalty for a subnet. It is only callable by the root account or subnet owner. The extrinsic will call the Subtensor pallet to set the bonds penalty.

### `sudoSetBondsResetEnabled(netuid: NetUid, enabled: bool)`

- **interface**: `api.tx.adminUtils.sudoSetBondsResetEnabled`
- **summary**: Enables or disables Bonds Reset for a given subnet.

    **Arguments:**

    - `origin`: The origin of the call, which must be the root account or subnet owner.
    - `netuid`: The unique identifier for the subnet.
    - `enabled`: A boolean flag to enable or disable Bonds Reset.

    **Weight:**

    This function has a fixed weight of 0 and is classified as an operational transaction that does not incur any fees.

### `sudoSetBurnHalfLife(netuid: NetUid, burn_half_life: u16)`

- **interface**: `api.tx.adminUtils.sudoSetBurnHalfLife`
- **summary**: Set BurnHalfLife for a subnet. It is only callable by root and subnet owner.

### `sudoSetBurnIncreaseMult(netuid: NetUid, burn_increase_mult: U64F64)`

- **interface**: `api.tx.adminUtils.sudoSetBurnIncreaseMult`
- **summary**: Set BurnIncreaseMult for a subnet. It is only callable by root and subnet owner.

### `sudoSetCkBurn(burn: u64)`

- **interface**: `api.tx.adminUtils.sudoSetCkBurn`
- **summary**: Sets the childkey burn for a subnet. It is only callable by the root account. The extrinsic will call the Subtensor pallet to set the childkey burn.

### `sudoSetColdkeySwapAnnouncementDelay(duration: u32)`

- **interface**: `api.tx.adminUtils.sudoSetColdkeySwapAnnouncementDelay`
- **summary**: Sets the announcement delay for coldkey swap.

### `sudoSetColdkeySwapCost(cost: TaoBalance)`

- **interface**: `api.tx.adminUtils.sudoSetColdkeySwapCost`
- **summary**: Set the coldkey-swap cost. Zero makes future swaps free.

### `sudoSetColdkeySwapReannouncementDelay(duration: u32)`

- **interface**: `api.tx.adminUtils.sudoSetColdkeySwapReannouncementDelay`
- **summary**: Sets the coldkey swap reannouncement delay.

### `sudoSetCollateralDrainRatio(netuid: NetUid, drain_ratio: U64F64)`

- **interface**: `api.tx.adminUtils.sudoSetCollateralDrainRatio`
- **summary**: Sets the miner collateral drain ratio (k) for a subnet: how much locked collateral is released per alpha of hotkey emission earned (miner incentive and validator dividends). Must be positive, at most 10. Callable by root and subnet owner. Snapshot per miner at registration; changing it never affects already-locked collateral.

### `sudoSetCollateralLockShare(netuid: NetUid, lock_share: u16)`

- **interface**: `api.tx.adminUtils.sudoSetCollateralLockShare`
- **summary**: Sets the miner collateral lock share (p) for a subnet: the share of the registration price that is staked to the registering hotkey and locked as collateral instead of burned. Normalized so `u16::MAX` = 100%; capped at 95% so the burned share stays positive. 0 disables collateral. Callable by root and subnet owner. Applies only to future registrations; standing collateral is never re-priced.

### `sudoSetCommitBurnEnabled(netuid: NetUid, mecid: MechId, channel: u8, enabled: bool)`

- **interface**: `api.tx.adminUtils.sudoSetCommitBurnEnabled`
- **summary**: Enable or disable the optional burn for one commitment channel.

### `sudoSetCommitBurnHalfLife(netuid: NetUid, mecid: MechId, channel: u8, value: u16)`

- **interface**: `api.tx.adminUtils.sudoSetCommitBurnHalfLife`
- **summary**: Set the commitment burn half-life in blocks.

### `sudoSetCommitBurnIncreaseMult(netuid: NetUid, mecid: MechId, channel: u8, value: U64F64)`

- **interface**: `api.tx.adminUtils.sudoSetCommitBurnIncreaseMult`
- **summary**: Set the commitment burn multiplier, using registration's `[1, 3]` bounds.

### `sudoSetCommitBurnMax(netuid: NetUid, mecid: MechId, channel: u8, value: TaoBalance)`

- **interface**: `api.tx.adminUtils.sudoSetCommitBurnMax`
- **summary**: Set the commitment burn ceiling.

### `sudoSetCommitBurnMin(netuid: NetUid, mecid: MechId, channel: u8, value: TaoBalance)`

- **interface**: `api.tx.adminUtils.sudoSetCommitBurnMin`
- **summary**: Set the commitment burn floor.

### `sudoSetCommitRevealVersion(version: u16)`

- **interface**: `api.tx.adminUtils.sudoSetCommitRevealVersion`
- **summary**: Sets the commit-reveal weights version for all subnets

### `sudoSetCommitRevealWeightsEnabled(netuid: NetUid, enabled: bool)`

- **interface**: `api.tx.adminUtils.sudoSetCommitRevealWeightsEnabled`
- **summary**: The extrinsic enabled/disables commit/reaveal for a given subnet. It is only callable by the root account or subnet owner. The extrinsic will call the Subtensor pallet to set the value.

### `sudoSetCommitRevealWeightsInterval(netuid: NetUid, interval: u64)`

- **interface**: `api.tx.adminUtils.sudoSetCommitRevealWeightsInterval`
- **summary**: Sets the commit-reveal weights periods for a specific subnet.

    This extrinsic allows the subnet owner or root account to set the duration (in epochs) during which committed weights must be revealed. The commit-reveal mechanism ensures that users commit weights in advance and reveal them only within a specified period.

    **Arguments:**

    - `origin`: The origin of the call, which must be the subnet owner or the root account.
    - `netuid`: The unique identifier of the subnet for which the periods are being set.
    - `periods`: The number of epochs that define the commit-reveal period.

    **Errors:**

    - `BadOrigin`: If the caller is neither the subnet owner nor the root account.
    - `SubnetDoesNotExist`: If the specified subnet does not exist.

    **Weight:**

    Weight is handled by the `#[pallet::weight]` attribute.

### `sudoSetDefaultSwapFeeRate(rate: u16)`

- **interface**: `api.tx.adminUtils.sudoSetDefaultSwapFeeRate`
- **summary**: Set the global fallback swap fee. Explicit per-subnet rates are unchanged.

### `sudoSetDefaultTake(default_take: PerU16)`

- **interface**: `api.tx.adminUtils.sudoSetDefaultTake`
- **summary**: The extrinsic sets the default take for the network. It is only callable by the root account. The extrinsic will call the Subtensor pallet to set the default take.

### `sudoSetDifficulty(netuid: NetUid, difficulty: u64)`

- **interface**: `api.tx.adminUtils.sudoSetDifficulty`
- **summary**: The extrinsic sets the difficulty for a subnet. It is only callable by the root account or subnet owner. The extrinsic will call the Subtensor pallet to set the difficulty.

### `sudoSetDissolveNetworkScheduleDuration(duration: u32)`

- **interface**: `api.tx.adminUtils.sudoSetDissolveNetworkScheduleDuration`
- **summary**: Sets the duration of the dissolve network schedule.

    This extrinsic allows the root account to set the duration for the dissolve network schedule. The dissolve network schedule determines how long it takes for a network dissolution operation to complete.

    **Arguments:**

    - `origin`: The origin of the call, which must be the root account.
    - `duration`: The new duration for the dissolve network schedule, in number of blocks.

    **Errors:**

    - `BadOrigin`: If the caller is not the root account.

    **Weight:**

    Weight is handled by the `#[pallet::weight]` attribute.

### `sudoSetEmaPriceHalvingPeriod(netuid: NetUid, ema_halving: u64)`

- **interface**: `api.tx.adminUtils.sudoSetEmaPriceHalvingPeriod`
- **summary**:     **Arguments:**

    - `origin`: The origin of the call, which must be the root account.
    - `ema_alpha_period`: Number of blocks for EMA price to halve

    **Errors:**

    - `BadOrigin`: If the caller is not the root account.

    **Weight:**

    Weight is handled by the `#[pallet::weight]` attribute.

### `sudoSetEmissionBarQuantile(quantile: U64F64)`

- **interface**: `api.tx.adminUtils.sudoSetEmissionBarQuantile`
- **summary**: Sets the emission bar quantile (q): the fraction of demand carried by subnets above the emission gate bar. Also forces a bar recompute on the next block so the new quantile takes effect immediately.

### `sudoSetEmissionBarRank(rank: u16)`

- **interface**: `api.tx.adminUtils.sudoSetEmissionBarRank`
- **summary**: Sets the emission bar rank (N): when non-zero, the emission gate bar (theta) is pinned to the Nth-largest demand share instead of the q-mass quantile, so the eligible set tracks rank N as the demand distribution shifts. Setting 0 restores quantile mode. Also forces a bar recompute on the next block so the change takes effect immediately.

### `sudoSetEmissionGateExponent(exponent: U64F64)`

- **interface**: `api.tx.adminUtils.sudoSetEmissionGateExponent`
- **summary**: Sets the emission gate Hill exponent (h): cliff sharpness at the bar.

### `sudoSetEpochConsensus(netuid: NetUid, mode: EpochConsensus)`

- **interface**: `api.tx.adminUtils.sudoSetEpochConsensus`
- **summary**: Selects Yuma or Null reward calculation while preserving epoch scheduling.

### `sudoSetEvmChainId(chain_id: u64)`

- **interface**: `api.tx.adminUtils.sudoSetEvmChainId`
- **summary**: Sets the EVM ChainID.

    **Arguments:**

    - `origin`: The origin of the call, which must be the subnet owner or the root account.
    - `chainId`: The u64 chain ID

    **Errors:**

    - `BadOrigin`: If the caller is neither the subnet owner nor the root account.

    **Weight:**

    Weight is handled by the `#[pallet::weight]` attribute.

### `sudoSetFlowBurnBonusBps(value: u64)`

- **interface**: `api.tx.adminUtils.sudoSetFlowBurnBonusBps`
- **summary**: Set the bonus for gamma, registration burns, alpha burns and recycling in basis points.

### `sudoSetFlowCoverCapBps(value: u64)`

- **interface**: `api.tx.adminUtils.sudoSetFlowCoverCapBps`
- **summary**: Set the scale of the surviving opening debit eligible for cover.

### `sudoSetFlowDecayRate(blocks: u64)`

- **interface**: `api.tx.adminUtils.sudoSetFlowDecayRate`
- **summary**: Set the time constant for credited flow forgetting.

### `sudoSetFlowGateTemperature(value: U64F64)`

- **interface**: `api.tx.adminUtils.sudoSetFlowGateTemperature`
- **summary**: Set the flow gate temperature in ranks.

### `sudoSetFlowLockBonusBps(value: u64)`

- **interface**: `api.tx.adminUtils.sudoSetFlowLockBonusBps`
- **summary**: Set the bonus in basis points for TAO atomically bought and locked via `add_stake_and_lock`.

### `sudoSetFlowMaturityRate(value: u64)`

- **interface**: `api.tx.adminUtils.sudoSetFlowMaturityRate`
- **summary**: Set the liquid purchase maturity period in blocks.

### `sudoSetFlowPendingCoverBps(value: u64)`

- **interface**: `api.tx.adminUtils.sudoSetFlowPendingCoverBps`
- **summary**: Set the weight of pending short covers against open interest.

### `sudoSetFlowPriceLiquidityK(value: u64)`

- **interface**: `api.tx.adminUtils.sudoSetFlowPriceLiquidityK`
- **summary**: Set the pool-depth emission ramp half-credit constant `K` in rao TAO (0 disables the ramp).

### `sudoSetFlowPriceMaturityLambda(value: U64F64)`

- **interface**: `api.tx.adminUtils.sudoSetFlowPriceMaturityLambda`
- **summary**: Set the maturity discount strength on emission EMA prices (0 disables it).

### `sudoSetFlowShortMinHold(value: u64)`

- **interface**: `api.tx.adminUtils.sudoSetFlowShortMinHold`
- **summary**: Set the minimum interest duration in blocks on voluntary short close.

### `sudoSetGammaEnabled(enabled: bool)`

- **interface**: `api.tx.adminUtils.sudoSetGammaEnabled`
- **summary**: Enables or disables gamma minting network-wide; a subnet also needs its own flag. Root-only.

### `sudoSetHashedAccountRegistrationDeposit(value: TaoBalance)`

- **interface**: `api.tx.adminUtils.sudoSetHashedAccountRegistrationDeposit`
- **summary**: Sets the permanent reserve for future classical, PQ, and protected derived account registrations. Existing reserves remain unchanged. Root-only; zero permits registration without a reserve.

### `sudoSetHashedAccountsEnabled(enabled: bool)`

- **interface**: `api.tx.adminUtils.sudoSetHashedAccountsEnabled`
- **summary**: Enables or disables registration and signing for all hashed SR/ED and fixed/rotating ML-DSA accounts. Ordinary SR/ED signing is unaffected. Root-only. Defaults off. Disabling pauses existing accounts too; their records, generations, EVM aliases and restrictions on alternate authority remain.

### `sudoSetHotkeySwapCost(cost: TaoBalance)`

- **interface**: `api.tx.adminUtils.sudoSetHotkeySwapCost`
- **summary**: Set the per-subnet hotkey-swap cost. Zero makes future swaps free.

### `sudoSetImmunityPeriod(netuid: NetUid, immunity_period: u16)`

- **interface**: `api.tx.adminUtils.sudoSetImmunityPeriod`
- **summary**: The extrinsic sets the immunity period for a subnet. It is only callable by the root account or subnet owner. The extrinsic will call the Subtensor pallet to set the immunity period.

### `sudoSetKappa(netuid: NetUid, kappa: u16)`

- **interface**: `api.tx.adminUtils.sudoSetKappa`
- **summary**: The extrinsic sets the kappa for a subnet. It is only callable by the root account or subnet owner. The extrinsic will call the Subtensor pallet to set the kappa.

### `sudoSetLengthFee(parts: u32)`

- **interface**: `api.tx.adminUtils.sudoSetLengthFee`
- **summary**: Set native length fee in Perbill parts. Zero disables this component.

### `sudoSetLiquidAlphaConsensusMode(netuid: NetUid, mode: ConsensusMode)`

- **interface**: `api.tx.adminUtils.sudoSetLiquidAlphaConsensusMode`
- **summary**: Sets which consensus values liquid alpha uses for a subnet.

### `sudoSetLiquidAlphaEnabled(netuid: NetUid, enabled: bool)`

- **interface**: `api.tx.adminUtils.sudoSetLiquidAlphaEnabled`
- **summary**: Enables or disables Liquid Alpha for a given subnet.

    **Arguments:**

    - `origin`: The origin of the call, which must be the root account or subnet owner.
    - `netuid`: The unique identifier for the subnet.
    - `enabled`: A boolean flag to enable or disable Liquid Alpha.

    **Weight:**

    This function has a fixed weight of 0 and is classified as an operational transaction that does not incur any fees.

### `sudoSetLockReductionInterval(interval: u64)`

- **interface**: `api.tx.adminUtils.sudoSetLockReductionInterval`
- **summary**: The extrinsic sets the lock reduction interval for the network. It is only callable by the root account. The extrinsic will call the Subtensor pallet to set the lock reduction interval.

### `sudoSetMaxAllowedUids(netuid: NetUid, max_allowed_uids: u16)`

- **interface**: `api.tx.adminUtils.sudoSetMaxAllowedUids`
- **summary**: The extrinsic sets the maximum allowed UIDs for a subnet. It is only callable by the root account and subnet owner. The extrinsic will call the Subtensor pallet to set the maximum allowed UIDs for a subnet.

### `sudoSetMaxAllowedValidators(netuid: NetUid, max_allowed_validators: u16)`

- **interface**: `api.tx.adminUtils.sudoSetMaxAllowedValidators`
- **summary**: The extrinsic sets the maximum allowed validators for a subnet. It is only callable by the root account. The extrinsic will call the Subtensor pallet to set the maximum allowed validators.

### `sudoSetMaxBurn(netuid: NetUid, max_burn: TaoBalance)`

- **interface**: `api.tx.adminUtils.sudoSetMaxBurn`
- **summary**: The extrinsic sets the maximum burn for a subnet. It is only callable by root and subnet owner. The extrinsic will call the Subtensor pallet to set the maximum burn.

### `sudoSetMaxDifficulty(netuid: NetUid, max_difficulty: u64)`

- **interface**: `api.tx.adminUtils.sudoSetMaxDifficulty`
- **summary**: The extrinsic sets the maximum difficulty for a subnet. It is only callable by the root account or subnet owner. The extrinsic will call the Subtensor pallet to set the maximum difficulty.

### `sudoSetMaxEpochsPerBlock(max_epochs_per_block: u8)`

- **interface**: `api.tx.adminUtils.sudoSetMaxEpochsPerBlock`
- **summary**: Sets the per-block cap on subnet epochs (dynamic tempo throttle).

### `sudoSetMaxMechanismCount(max_mechanism_count: MechId)`

- **interface**: `api.tx.adminUtils.sudoSetMaxMechanismCount`
- **summary**: Sets the global maximum number of mechanisms in a subnet

### `sudoSetMaxRegistrationsPerBlock(netuid: NetUid, max_registrations_per_block: u16)`

- **interface**: `api.tx.adminUtils.sudoSetMaxRegistrationsPerBlock`
- **summary**: The extrinsic sets the maximum registrations per block for a subnet. It is only callable by the root account. The extrinsic will call the Subtensor pallet to set the maximum registrations per block.

### `sudoSetMaxTimelockedCommitsPerHotkey(netuid: NetUid, max_commits: u8)`

- **interface**: `api.tx.adminUtils.sudoSetMaxTimelockedCommitsPerHotkey`
- **summary**: Sets the maximum number of timelocked commitments a hotkey may queue in one Yuma subnet mechanism and commit epoch. Zero pauses new admissions; already queued commitments remain eligible to reveal. Root-only.

### `sudoSetMechanismCount(netuid: NetUid, mechanism_count: MechId)`

- **interface**: `api.tx.adminUtils.sudoSetMechanismCount`
- **summary**: Sets the desired number of mechanisms in a subnet

### `sudoSetMechanismEmissionSplit(netuid: NetUid, maybe_split: Option<Vec<u16>>)`

- **interface**: `api.tx.adminUtils.sudoSetMechanismEmissionSplit`
- **summary**: Sets the emission split between mechanisms in a subnet

### `sudoSetMinAllowedUids(netuid: NetUid, min_allowed_uids: u16)`

- **interface**: `api.tx.adminUtils.sudoSetMinAllowedUids`
- **summary**: The extrinsic sets the minimum allowed UIDs for a subnet. It is only callable by the root account.

### `sudoSetMinAllowedWeights(netuid: NetUid, min_allowed_weights: u16)`

- **interface**: `api.tx.adminUtils.sudoSetMinAllowedWeights`
- **summary**: The extrinsic sets the minimum allowed weights for a subnet. It is only callable by the root account or subnet owner. The extrinsic will call the Subtensor pallet to set the minimum allowed weights.

### `sudoSetMinBurn(netuid: NetUid, min_burn: TaoBalance)`

- **interface**: `api.tx.adminUtils.sudoSetMinBurn`
- **summary**: The extrinsic sets the minimum burn for a subnet. It is only callable by root and subnet owner. The extrinsic will call the Subtensor pallet to set the minimum burn.

### `sudoSetMinChildkeyTakePerSubnet(netuid: NetUid, take: PerU16)`

- **interface**: `api.tx.adminUtils.sudoSetMinChildkeyTakePerSubnet`
- **summary**: The extrinsic sets the minimum childkey take for a subnet. It is callable by root or the subnet owner. The subnet minimum can only make the global minimum stricter.

### `sudoSetMinDelegateTake(take: PerU16)`

- **interface**: `api.tx.adminUtils.sudoSetMinDelegateTake`
- **summary**: The extrinsic sets the minimum delegate take. It is only callable by the root account. The extrinsic will call the Subtensor pallet to set the minimum delegate take.

### `sudoSetMinDifficulty(netuid: NetUid, min_difficulty: u64)`

- **interface**: `api.tx.adminUtils.sudoSetMinDifficulty`
- **summary**: The extrinsic sets the minimum difficulty for a subnet. It is only callable by the root account or subnet owner. The extrinsic will call the Subtensor pallet to set the minimum difficulty.

### `sudoSetMinimumFeeMultiplier(multiplier: sp_runtime::FixedU128)`

- **interface**: `api.tx.adminUtils.sudoSetMinimumFeeMultiplier`
- **summary**: Set the native fee multiplier and update the active multiplier immediately.

### `sudoSetMinNonImmuneUids(netuid: NetUid, min: u16)`

- **interface**: `api.tx.adminUtils.sudoSetMinNonImmuneUids`
- **summary**: Sets the minimum number of non-immortal & non-immune UIDs that must remain in a subnet

### `sudoSetNetTaoFlowEnabled(enabled: bool)`

- **interface**: `api.tx.adminUtils.sudoSetNetTaoFlowEnabled`
- **summary**: Enables or disables net TAO flow (protocol cost deduction from emission shares). When enabled, emission shares use net flow = user flow - protocol cost. When disabled, emission shares use gross user flow only (current behavior).

### `sudoSetNetworkImmunityPeriod(immunity_period: u64)`

- **interface**: `api.tx.adminUtils.sudoSetNetworkImmunityPeriod`
- **summary**: The extrinsic sets the immunity period for the network. It is only callable by the root account. The extrinsic will call the Subtensor pallet to set the immunity period for the network.

### `sudoSetNetworkMinLockCost(lock_cost: TaoBalance)`

- **interface**: `api.tx.adminUtils.sudoSetNetworkMinLockCost`
- **summary**: The extrinsic sets the min lock cost for the network. It is only callable by the root account. The extrinsic will call the Subtensor pallet to set the min lock cost for the network.

### `sudoSetNetworkPowRegistrationAllowed(netuid: NetUid, registration_allowed: bool)`

- **interface**: `api.tx.adminUtils.sudoSetNetworkPowRegistrationAllowed`
- **summary**: The extrinsic sets the network PoW registration allowed for a subnet. It is only callable by the root account or subnet owner. The extrinsic will call the Subtensor pallet to set the network PoW registration allowed.

### `sudoSetNetworkRateLimit(rate_limit: u64)`

- **interface**: `api.tx.adminUtils.sudoSetNetworkRateLimit`
- **summary**: The extrinsic sets the network rate limit for the network. It is only callable by the root account. The extrinsic will call the Subtensor pallet to set the network rate limit.

### `sudoSetNetworkRegistrationAllowed(netuid: NetUid, registration_allowed: bool)`

- **interface**: `api.tx.adminUtils.sudoSetNetworkRegistrationAllowed`
- **summary**: Enable or disable burned registration independently of PoW. It is only callable by the root account or subnet owner. The extrinsic will call the Subtensor pallet to set the network registration allowed.

### `sudoSetNominatorMinRequiredStake(min_stake: u64)`

- **interface**: `api.tx.adminUtils.sudoSetNominatorMinRequiredStake`
- **summary**: The extrinsic sets the minimum stake required for nominators. It is only callable by the root account. The extrinsic will call the Subtensor pallet to set the minimum stake required for nominators.

### `sudoSetOwnerCutAutoLockEnabled(netuid: NetUid, enabled: bool)`

- **interface**: `api.tx.adminUtils.sudoSetOwnerCutAutoLockEnabled`
- **summary**: Set whether subnet owner cut is auto-locked for a subnet. It is only callable by root and subnet owner.

### `sudoSetOwnerCutEnabled(netuid: NetUid, enabled: bool)`

- **interface**: `api.tx.adminUtils.sudoSetOwnerCutEnabled`
- **summary**: Deprecated. Owner cut on/off is now expressed by slot 2 (owner) of the per-subnet emission weight vector: set it to zero to disable the owner cut through [`Call::sudo_set_subnet_emission_weights`]. Always returns `Error::Deprecated`.

### `sudoSetOwnerHparamRateLimit(epochs: u16)`

- **interface**: `api.tx.adminUtils.sudoSetOwnerHparamRateLimit`
- **summary**: Sets the owner hyperparameter rate limit in epochs (global multiplier). Only callable by root.

### `sudoSetOwnerImmuneNeuronLimit(netuid: NetUid, immune_neurons: u16)`

- **interface**: `api.tx.adminUtils.sudoSetOwnerImmuneNeuronLimit`
- **summary**: Sets the number of immune owner neurons

### `sudoSetPoolLiquidityTaxBps(bps: u16)`

- **interface**: `api.tx.adminUtils.sudoSetPoolLiquidityTaxBps`
- **summary**: Sets the annual pool liquidity tax in basis points (default 0 = off). Applied each block to every non-root subnet's TAO and alpha reserves at a matched fraction so the pool price does not change. Root only. `bps` must be at most 5_000.

### `sudoSetPriceGateEnabled(enabled: bool)`

- **interface**: `api.tx.adminUtils.sudoSetPriceGateEnabled`
- **summary**: Enable or disable the Stage-2 Hill price gate independently of the flow gate.

### `sudoSetRaoRecycled(netuid: NetUid, rao_recycled: TaoBalance)`

- **interface**: `api.tx.adminUtils.sudoSetRaoRecycled`
- **summary**: The extrinsic sets the recycled RAO for a subnet. It is only callable by the root account. The extrinsic will call the Subtensor pallet to set the recycled RAO.

### `sudoSetRecycleOrBurn(netuid: NetUid, recycle_or_burn: pallet_subtensor::RecycleOrBurnEnum)`

- **interface**: `api.tx.adminUtils.sudoSetRecycleOrBurn`
- **summary**: Set the behaviour of the "burn" UID(s) for a given subnet. If set to `Burn`, the miner emission sent to the burn UID(s) will be burned. If set to `Recycle`, the miner emission sent to the burn UID(s) will be recycled.

    **Arguments:**

    - `origin`: The origin of the call, which must be the root account or subnet owner.
    - `netuid`: The unique identifier for the subnet.
    - `recycle_or_burn`: The desired behaviour of the "burn" UID(s) for the subnet.

### `sudoSetRho(netuid: NetUid, rho: u16)`

- **interface**: `api.tx.adminUtils.sudoSetRho`
- **summary**: The extrinsic sets the rho for a subnet. It is only callable by the root account or subnet owner. The extrinsic will call the Subtensor pallet to set the rho.

### `sudoSetServingRateLimit(netuid: NetUid, serving_rate_limit: u64)`

- **interface**: `api.tx.adminUtils.sudoSetServingRateLimit`
- **summary**: The extrinsic sets the serving rate limit for a subnet. It is only callable by the root account or subnet owner. The extrinsic will call the Subtensor pallet to set the serving rate limit.

### `sudoSetSnOwnerHotkey(netuid: NetUid, hotkey: AccountId)`

- **interface**: `api.tx.adminUtils.sudoSetSnOwnerHotkey`
- **summary**: Sets or updates the hotkey account associated with the owner of a specific subnet.

    This function allows either the root origin or the current subnet owner to set or update the hotkey for a given subnet. The subnet must already exist. To prevent abuse, the call is rate-limited to once per configured interval (default: one week) per subnet.

    **Arguments:**

    - `origin`: The dispatch origin of the call. Must be either root or the current owner of the subnet.
    - `netuid`: The unique identifier of the subnet whose owner hotkey is being set.
    - `hotkey`: The new hotkey account to associate with the subnet owner.

    **Returns:**

    - `DispatchResult`: Returns `Ok(())` if the hotkey was successfully set, or an appropriate error otherwise.

    **Errors:**

    - `Error::SubnetNotExists`: If the specified subnet does not exist.
    - `Error::TxRateLimitExceeded`: If the function is called more frequently than the allowed rate limit.

    **Access Control:**

    Only callable by:
    - Root origin, or
    - The coldkey account that owns the subnet.

    **Storage:**

    - Updates [`SubnetOwnerHotkey`] for the given `netuid`.
    - Reads and updates [`LastRateLimitedBlock`] for rate-limiting.
    - Reads [`DefaultSetSNOwnerHotkeyRateLimit`] to determine the interval between allowed updates.

    **Rate Limiting:**

    This function is rate-limited to one call per subnet per interval (e.g., one week).

### `sudoSetStakerYieldHalfLifeBlocks(blocks: u64)`

- **interface**: `api.tx.adminUtils.sudoSetStakerYieldHalfLifeBlocks`
- **summary**: Sets the exact EMA half-life (blocks) of the measured alpha-staker yield used by lending shorts (`a = 1 − 2^(−tempo/H)`). Default 50_400 = 7 days. Must be at least 1.

### `sudoSetStakeThreshold(min_stake: u64)`

- **interface**: `api.tx.adminUtils.sudoSetStakeThreshold`
- **summary**: The extrinsic sets the weights min stake. It is only callable by the root account. The extrinsic will call the Subtensor pallet to set the weights min stake.

### `sudoSetStartCallDelay(delay: u64)`

- **interface**: `api.tx.adminUtils.sudoSetStartCallDelay`
- **summary**: Sets the delay before a subnet can call start

### `sudoSetSubnetEmissionEnabled(netuid: NetUid, enabled: bool)`

- **interface**: `api.tx.adminUtils.sudoSetSubnetEmissionEnabled`
- **summary**: Enables or disables subnet pool-side emission for a subnet.

    This does not remove the subnet from emission share calculation and does not change `alpha_out`, owner cut, root proportion, pending server emission, or pending validator emission. It only zeros the pool-side `alpha_in`, `tao_in`, and `excess_tao` chain-buy paths.

### `sudoSetSubnetEmissionWeights(netuid: NetUid, uids: Vec<u16>, values: Vec<u64>)`

- **interface**: `api.tx.adminUtils.sudoSetSubnetEmissionWeights`
- **summary**: Sets entries of a subnet's emission weight vector `[burn, recycle, owner, validator, miner]`, each a `u64` share of `u64::MAX`.

    `uids` names the slots to write and `values` their new shares; slots that are not named keep their current value, and so do the subnet's gamma shares. The merged vector must satisfy every rule, each of which has its own error: `burn + recycle ≤ 33%`, `0 ≤ owner ≤ 33%` (lease-created subnets `≥ 18%`), `validator ≤ 50%`, `miner ≥ 33%`, and the five slots and the gamma shares must sum to exactly `u64::MAX`.

    Root is paid its baseline share of the subnet's emission (what root earns with the default validator share and the global `TaoWeight`) off the top of the validator slot every block, capped at the slot; alpha validators get the rest. The call fails if the new validator share is at or below that baseline right now. Callable by the subnet owner under the configured per-subnet rate limit (the first call is never rate-limited) or root (no rate limit). Both respect the admin freeze window.

### `sudoSetSubnetEmissionWeightsRateLimit(rate_limit: u64)`

- **interface**: `api.tx.adminUtils.sudoSetSubnetEmissionWeightsRateLimit`
- **summary**: Sets the global per-subnet rate limit for owner updates to the emission weight vector, in blocks. Defaults to 360 (one default tempo). Zero disables the limit. Root remains exempt and each subnet's first owner call is always allowed.

### `sudoSetSubnetEmissionWeightsV2(netuid: NetUid, split: pallet_subtensor::EmissionSplit)`

- **interface**: `api.tx.adminUtils.sudoSetSubnetEmissionWeightsV2`
- **summary**: Replaces a subnet's whole emission split: the burn, recycle, owner, validator and miner shares and the shares of whitelisted subnets' gamma, each a `u64` share of `u64::MAX`, slots in strictly ascending order. A slot left out is zero.

    Every rule of [`Call::sudo_set_subnet_emission_weights`] applies, with the gamma shares counted in the sum. There are at most 16 gamma shares, each at most 10% to a whitelisted subnet with gamma enabled, other than this one. A gamma share that leaves the split moves its unconverted alpha to the subnet's miners. Callable by the subnet owner, under the same rate limit as [`Call::sudo_set_subnet_emission_weights`], or root; both respect the admin freeze window.

### `sudoSetSubnetGammaEmissionWhitelisted(netuid: NetUid, whitelisted: bool)`

- **interface**: `api.tx.adminUtils.sudoSetSubnetGammaEmissionWhitelisted`
- **summary**: Whitelists a subnet for gamma emission, so subnets may give it gamma shares, or removes it, which moves every share of it to its subnet's miner slot. Root-only.

### `sudoSetSubnetGammaEnabled(netuid: NetUid, enabled: bool)`

- **interface**: `api.tx.adminUtils.sudoSetSubnetGammaEnabled`
- **summary**: Enables or disables gamma minting on a subnet. Callable by the subnet owner or root; the root subnet is refused.

### `sudoSetSubnetLimit(max_subnets: u16)`

- **interface**: `api.tx.adminUtils.sudoSetSubnetLimit`
- **summary**: The extrinsic sets the subnet limit for the network. It is only callable by the root account. The extrinsic will call the Subtensor pallet to set the subnet limit.

### `sudoSetSubnetMovingAlpha(alpha: I96F32)`

- **interface**: `api.tx.adminUtils.sudoSetSubnetMovingAlpha`
- **summary**:     **Arguments:**

    - `origin`: The origin of the call, which must be the root account.
    - `alpha`: The new moving alpha value for the SubnetMovingAlpha.

    **Errors:**

    - `BadOrigin`: If the caller is not the root account.

    **Weight:**

    Weight is handled by the `#[pallet::weight]` attribute.

### `sudoSetSubnetOwnerCut(subnet_owner_cut: u16)`

- **interface**: `api.tx.adminUtils.sudoSetSubnetOwnerCut`
- **summary**: Deprecated. The global owner cut was replaced by the per-subnet emission weight vector; set slot 2 (owner) through [`Call::sudo_set_subnet_emission_weights`]. Always returns `Error::Deprecated`.

### `sudoSetSubtokenEnabled(netuid: NetUid, subtoken_enabled: bool)`

- **interface**: `api.tx.adminUtils.sudoSetSubtokenEnabled`
- **summary**: Enables or disables subtoken trading for a given subnet.

    **Arguments:**

    - `origin`: The origin of the call, which must be the root account.
    - `netuid`: The unique identifier of the subnet.
    - `subtoken_enabled`: A boolean indicating whether subtoken trading should be enabled or disabled.

    **Errors:**

    - `BadOrigin`: If the caller is not the root account.

    **Weight:**

    Weight is handled by the `#[pallet::weight]` attribute.

### `sudoSetTaoFlowCutoff(flow_cutoff: I64F64)`

- **interface**: `api.tx.adminUtils.sudoSetTaoFlowCutoff`
- **summary**: Sets TAO flow cutoff value (A)

### `sudoSetTaoFlowNormalizationExponent(exponent: U64F64)`

- **interface**: `api.tx.adminUtils.sudoSetTaoFlowNormalizationExponent`
- **summary**: Sets TAO flow normalization exponent (p)

### `sudoSetTaoFlowSmoothingFactor(smoothing_factor: u64)`

- **interface**: `api.tx.adminUtils.sudoSetTaoFlowSmoothingFactor`
- **summary**: Sets TAO flow smoothing factor (alpha)

### `sudoSetTaoRemovalMode(mode: pallet_subtensor::TaoRemovalMode)`

- **interface**: `api.tx.adminUtils.sudoSetTaoRemovalMode`
- **summary**: Sets the global TAO removal mode for every recycle_or_burn site (fees, dust, swaps, lending custody, pool-tax TAO, root registration, leftover emission).
    - `Burn` (default): Balances issuance falls; Subtensor `TotalIssuance` does not.
    - `Recycle`: both fall (legacy re-mintable behaviour).
    Root only.

### `sudoSetTaoUsdPriceOracle(oracle: Option<T::AccountId>)`

- **interface**: `api.tx.adminUtils.sudoSetTaoUsdPriceOracle`
- **summary**: Sets the account that feeds the TAO/USD price; `None` removes it. The stored price is cleared, so the next feed is accepted as it is. Root-only.

### `sudoSetTargetRegistrationsPerInterval(netuid: NetUid, target_registrations_per_interval: u16)`

- **interface**: `api.tx.adminUtils.sudoSetTargetRegistrationsPerInterval`
- **summary**: The extrinsic sets the target registrations per interval for a subnet. It is only callable by the root account. The extrinsic will call the Subtensor pallet to set the target registrations per interval.

### `sudoSetTempo(netuid: NetUid, tempo: u16)`

- **interface**: `api.tx.adminUtils.sudoSetTempo`
- **summary**: The extrinsic sets the tempo for a subnet. It is callable by the subnet owner (bounded to `[MinTempo, MaxTempo]` and rate-limited to one change per `MinTempo` blocks) or the root account (any u16, no rate limit). Both respect the admin freeze window. A successful change resets the epoch cycle (`LastEpochBlock = current_block`).

### `sudoSetToggleTransfer(netuid: NetUid, toggle: bool)`

- **interface**: `api.tx.adminUtils.sudoSetToggleTransfer`
- **summary**: Enable or disable atomic alpha transfers for a given subnet.

    **Arguments:**

    - `origin`: The origin of the call, which must be the root account or subnet owner.
    - `netuid`: The unique identifier for the subnet.
    - `enabled`: A boolean flag to enable or disable Liquid Alpha.

    **Weight:**

    This function has a fixed weight of 0 and is classified as an operational transaction that does not incur any fees.

### `sudoSetTotalIssuance(total_issuance: TaoBalance)`

- **interface**: `api.tx.adminUtils.sudoSetTotalIssuance`
- **summary**: Deprecated. This extrinsic is no longer supported and always returns `Error::Deprecated`.

### `sudoSetTxDelegateTakeRateLimit(tx_rate_limit: u64)`

- **interface**: `api.tx.adminUtils.sudoSetTxDelegateTakeRateLimit`
- **summary**: The extrinsic sets the rate limit for delegate take transactions. It is only callable by the root account. The extrinsic will call the Subtensor pallet to set the rate limit for delegate take transactions.

### `sudoSetTxRateLimit(tx_rate_limit: u64)`

- **interface**: `api.tx.adminUtils.sudoSetTxRateLimit`
- **summary**: The extrinsic sets the transaction rate limit for the network. It is only callable by the root account. The extrinsic will call the Subtensor pallet to set the transaction rate limit.

### `sudoSetWeightFee(parts: u32)`

- **interface**: `api.tx.adminUtils.sudoSetWeightFee`
- **summary**: Set native weight fee in Perbill parts. Zero disables this component.

### `sudoSetWeightsSetRateLimit(netuid: NetUid, weights_set_rate_limit: u64)`

- **interface**: `api.tx.adminUtils.sudoSetWeightsSetRateLimit`
- **summary**: The extrinsic sets the weights set rate limit for a subnet. It is only callable by the root account. The extrinsic will call the Subtensor pallet to set the weights set rate limit.

### `sudoSetWeightsVersionKey(netuid: NetUid, weights_version_key: u64)`

- **interface**: `api.tx.adminUtils.sudoSetWeightsVersionKey`
- **summary**: The extrinsic sets the weights version key for a subnet. It is only callable by the root account or subnet owner. The extrinsic will call the Subtensor pallet to set the weights version key.

### `sudoSetYuma3Enabled(netuid: NetUid, enabled: bool)`

- **interface**: `api.tx.adminUtils.sudoSetYuma3Enabled`
- **summary**: Enables or disables Yuma3 for a given subnet.

    **Arguments:**

    - `origin`: The origin of the call, which must be the root account or subnet owner.
    - `netuid`: The unique identifier for the subnet.
    - `enabled`: A boolean flag to enable or disable Yuma3.

    **Weight:**

    This function has a fixed weight of 0 and is classified as an operational transaction that does not incur any fees.

### `sudoToggleEvmPrecompile(precompile_id: PrecompileEnum, enabled: bool)`

- **interface**: `api.tx.adminUtils.sudoToggleEvmPrecompile`
- **summary**: Toggles the enablement of an EVM precompile.

    **Arguments:**

    - `origin`: The origin of the call, which must be the root account.
    - `precompile_id`: The identifier of the EVM precompile to toggle.
    - `enabled`: The new enablement state of the precompile.

    **Errors:**

    - `BadOrigin`: If the caller is not the root account.

    **Weight:**

    Weight is handled by the `#[pallet::weight]` attribute.

### `sudoTrimNullUidsBatch(netuid: NetUid, target: u16)`

- **interface**: `api.tx.adminUtils.sudoTrimNullUidsBatch`
- **summary**: Continue explicit Null pruning by at most 64 UID deletions. Every batch leaves the subnet usable. Only the same final target may continue the original operation without restarting its cooldown.

### `sudoTrimToMaxAllowedUids(netuid: NetUid, max_n: u16)`

- **interface**: `api.tx.adminUtils.sudoTrimToMaxAllowedUids`
- **summary**: Trims the maximum number of UIDs for a subnet.

    The trimming is done by sorting the UIDs by emission descending and then trimming the lowest emitters while preserving temporally and owner immune UIDs. The UIDs are then compressed to the left and storage is migrated to the new compressed UIDs.

### `swapAuthorities(new_authorities: BoundedVec<AuthorityId, T::MaxAuthorities>)`

- **interface**: `api.tx.adminUtils.swapAuthorities`
- **summary**: The extrinsic sets the new authorities for Aura consensus. It is only callable by the root account. The extrinsic will call the Aura pallet to change the authorities.

### `swapLegacyAuthorities(new_authorities: BoundedVec<[u8; 32], T::MaxAuthorities>)`

- **interface**: `api.tx.adminUtils.swapLegacyAuthorities`
- **summary**: Execute an Aura rotation encoded before tagged consensus keys were introduced.


## `balances` {#pallet-balances}

### `burn(value: u128, keep_alive: bool)`

- **interface**: `api.tx.balances.burn`
- **summary**: Burn the specified liquid free balance from the origin account.

    If the origin's account ends up below the existential deposit as a result of the burn and `keep_alive` is false, the account will be reaped.

    Unlike sending funds to a _burn_ address, which merely makes the funds inaccessible, this `burn` operation will reduce total issuance by the amount _burned_.

### `forceAdjustTotalIssuance(direction: AdjustmentDirection, delta: u128)`

- **interface**: `api.tx.balances.forceAdjustTotalIssuance`
- **summary**: Adjust the total issuance in a saturating way.

    Can only be called by root and always needs a positive `delta`.

    **Example:**

### `forceSetBalance(who: MultiAddress, new_free: u128)`

- **interface**: `api.tx.balances.forceSetBalance`
- **summary**: Set the regular balance of a given account.

    The dispatch origin for this call is `root`.

### `forceTransfer(source: MultiAddress, dest: MultiAddress, value: u128)`

- **interface**: `api.tx.balances.forceTransfer`
- **summary**: Exactly as `transfer_allow_death`, except the origin must be root and the source account may be specified.

### `forceUnreserve(who: MultiAddress, amount: u128)`

- **interface**: `api.tx.balances.forceUnreserve`
- **summary**: Unreserve some balance from a user by force.

    Can only be called by ROOT.

### `transferAll(dest: MultiAddress, keep_alive: bool)`

- **interface**: `api.tx.balances.transferAll`
- **summary**: Transfer the entire transferable balance from the caller account.

    NOTE: This function only attempts to transfer _transferable_ balances. This means that any locked, reserved, or existential deposits (when `keep_alive` is `true`), will not be transferred by this function. To ensure that this function results in a killed account, you might need to prepare the account by removing any reference counters, storage deposits, etc...

    The dispatch origin of this call must be Signed.

    - `dest`: The recipient of the transfer.
    - `keep_alive`: A boolean to determine if the `transfer_all` operation should send all
    of the funds the account has, causing the sender account to be killed (false), or transfer everything except at least the existential deposit, which will guarantee to keep the sender account alive (true).

### `transferAllowDeath(dest: MultiAddress, value: u128)`

- **interface**: `api.tx.balances.transferAllowDeath`
- **summary**: Transfer some liquid free balance to another account.

    `transfer_allow_death` will set the `FreeBalance` of the sender and receiver. If the sender's account is below the existential deposit as a result of the transfer, the account will be reaped.

    The dispatch origin for this call must be `Signed` by the transactor.

### `transferKeepAlive(dest: MultiAddress, value: u128)`

- **interface**: `api.tx.balances.transferKeepAlive`
- **summary**: Same as the [`transfer_allow_death`] call, but with a check that the transfer will not kill the origin account.

    99% of the time you want [`transfer_allow_death`] instead.

### `upgradeAccounts(who: Vec<T::AccountId>)`

- **interface**: `api.tx.balances.upgradeAccounts`
- **summary**: Upgrade a specified account.

    - `origin`: Must be `Signed`.
    - `who`: The account to be upgraded.

    This will waive the transaction fee if at least all but 10% of the accounts needed to be upgraded. (We let some not have to be upgraded just in order to allow for the possibility of churn).


## `baseFee` {#pallet-basefee}

### `setBaseFeePerGas(fee: U256)`

- **interface**: `api.tx.baseFee.setBaseFeePerGas`

### `setElasticity(elasticity: Permill)`

- **interface**: `api.tx.baseFee.setElasticity`


## `commitments` {#pallet-commitments}

### `setCommitment(netuid: NetUid, info: Box<CommitmentInfo<T::MaxFields>>)`

- **interface**: `api.tx.commitments.setCommitment`
- **summary**: Set the commitment for a given netuid

### `setCommitmentTo(netuid: NetUid, mecid: MechId, channel: u8, hotkey: AccountId, info: Box<CommitmentInfo<T::MaxFields>>, max_burn: TaoBalance)`

- **interface**: `api.tx.commitments.setCommitmentTo`
- **summary**: Publish a channel commitment, with the coldkey paying the optional burn.

### `setMaxSpace(new_limit: u32)`

- **interface**: `api.tx.commitments.setMaxSpace`
- **summary**: Sudo-set MaxSpace


## `contracts` {#pallet-contracts}

### `call(dest: MultiAddress, value: u128, gas_limit: Weight, storage_deposit_limit: Option<<BalanceOf<T> as codec::HasCompact>::Type>, data: Vec<u8>)`

- **interface**: `api.tx.contracts.call`
- **summary**: Makes a call to an account, optionally transferring some balance.

    **Parameters:**

    - `dest`: Address of the contract to call.
    - `value`: The balance to transfer from the `origin` to `dest`.
    - `gas_limit`: The gas limit enforced when executing the constructor.
    - `storage_deposit_limit`: The maximum amount of balance that can be charged from the
    caller to pay for the storage consumed.
    - `data`: The input data to pass to the contract.

    - If the account is a smart-contract account, the associated code will be
    executed and any value will be transferred.
    - If the account is a regular account, any value will be transferred.
    - If no account exists and the call value is not less than `existential_deposit`,
    a regular account will be created and any value will be transferred.

### `callOldWeight(dest: MultiAddress, value: u128, gas_limit: OldWeight, storage_deposit_limit: Option<<BalanceOf<T> as codec::HasCompact>::Type>, data: Vec<u8>)`

- **interface**: `api.tx.contracts.callOldWeight`
- **summary**: Deprecated version if [`Self::call`] for use in an in-storage `Call`.

### `instantiate(value: u128, gas_limit: Weight, storage_deposit_limit: Option<<BalanceOf<T> as codec::HasCompact>::Type>, code_hash: CodeHash, data: Vec<u8>, salt: Vec<u8>)`

- **interface**: `api.tx.contracts.instantiate`
- **summary**: Instantiates a contract from a previously deployed wasm binary.

    This function is identical to [`Self::instantiate_with_code`] but without the code deployment step. Instead, the `code_hash` of an on-chain deployed wasm binary must be supplied.

### `instantiateOldWeight(value: u128, gas_limit: OldWeight, storage_deposit_limit: Option<<BalanceOf<T> as codec::HasCompact>::Type>, code_hash: CodeHash, data: Vec<u8>, salt: Vec<u8>)`

- **interface**: `api.tx.contracts.instantiateOldWeight`
- **summary**: Deprecated version if [`Self::instantiate`] for use in an in-storage `Call`.

### `instantiateWithCode(value: u128, gas_limit: Weight, storage_deposit_limit: Option<<BalanceOf<T> as codec::HasCompact>::Type>, code: Vec<u8>, data: Vec<u8>, salt: Vec<u8>)`

- **interface**: `api.tx.contracts.instantiateWithCode`
- **summary**: Instantiates a new contract from the supplied `code` optionally transferring some balance.

    This dispatchable has the same effect as calling [`Self::upload_code`] + [`Self::instantiate`]. Bundling them together provides efficiency gains. Please also check the documentation of [`Self::upload_code`].

    **Parameters:**

    - `value`: The balance to transfer from the `origin` to the newly created contract.
    - `gas_limit`: The gas limit enforced when executing the constructor.
    - `storage_deposit_limit`: The maximum amount of balance that can be charged/reserved
    from the caller to pay for the storage consumed.
    - `code`: The contract code to deploy in raw bytes.
    - `data`: The input data to pass to the contract constructor.
    - `salt`: Used for the address derivation. See [`Pallet::contract_address`].

    Instantiation is executed as follows:

    - The supplied `code` is deployed, and a `code_hash` is created for that code.
    - If the `code_hash` already exists on the chain the underlying `code` will be shared.
    - The destination address is computed based on the sender, code_hash and the salt.
    - The smart-contract account is created at the computed address.
    - The `value` is transferred to the new account.
    - The `deploy` function is executed in the context of the newly-created account.

### `instantiateWithCodeOldWeight(value: u128, gas_limit: OldWeight, storage_deposit_limit: Option<<BalanceOf<T> as codec::HasCompact>::Type>, code: Vec<u8>, data: Vec<u8>, salt: Vec<u8>)`

- **interface**: `api.tx.contracts.instantiateWithCodeOldWeight`
- **summary**: Deprecated version if [`Self::instantiate_with_code`] for use in an in-storage `Call`.

### `migrate(weight_limit: Weight)`

- **interface**: `api.tx.contracts.migrate`
- **summary**: When a migration is in progress, this dispatchable can be used to run migration steps. Calls that contribute to advancing the migration have their fees waived, as it's helpful for the chain. Note that while the migration is in progress, the pallet will also leverage the `on_idle` hooks to run migration steps.

### `removeCode(code_hash: CodeHash)`

- **interface**: `api.tx.contracts.removeCode`
- **summary**: Remove the code stored under `code_hash` and refund the deposit to its owner.

    A code can only be removed by its original uploader (its owner) and only if it is not used by any contract.

### `setCode(dest: MultiAddress, code_hash: CodeHash)`

- **interface**: `api.tx.contracts.setCode`
- **summary**: Privileged function that changes the code of an existing contract.

    This takes care of updating refcounts and all other necessary operations. Returns an error if either the `code_hash` or `dest` do not exist.

    **Note:**

    This does **not** change the address of the contract in question. This means that the contract address is no longer derived from its code hash after calling this dispatchable.

### `uploadCode(code: Vec<u8>, storage_deposit_limit: Option<<BalanceOf<T> as codec::HasCompact>::Type>, determinism: Determinism)`

- **interface**: `api.tx.contracts.uploadCode`
- **summary**: Upload new `code` without instantiating a contract from it.

    If the code does not already exist a deposit is reserved from the caller and unreserved only when [`Self::remove_code`] is called. The size of the reserve depends on the size of the supplied `code`.

    If the code already exists in storage it will still return `Ok` and upgrades the in storage version to the current `InstructionWeights::version`.

    - `determinism`: If this is set to any other value but [`Determinism::Enforced`] then
    the only way to use this code is to delegate call into it from an offchain execution. Set to [`Determinism::Enforced`] if in doubt.

    **Note:**

    Anyone can instantiate a contract from any uploaded code and thus prevent its removal. To avoid this situation a constructor could employ access control so that it can only be instantiated by permissioned entities. The same is true when uploading through [`Self::instantiate_with_code`].

    Use [`Determinism::Relaxed`] exclusively for non-deterministic code. If the uploaded code is deterministic, specifying [`Determinism::Relaxed`] will be disregarded and result in higher gas costs.


## `crowdloan` {#pallet-crowdloan}

### `contribute(crowdloan_id: CrowdloanId, amount: u128)`

- **interface**: `api.tx.crowdloan.contribute`
- **summary**: Contribute to an active crowdloan.

    The contribution will be transferred to the crowdloan account and will be refunded if the crowdloan fails to raise the cap. If the contribution would raise the amount above the cap, the contribution will be set to the amount that is left to be raised.

    The dispatch origin for this call must be _Signed_.

    **Parameters:**

    - `crowdloan_id`: The id of the crowdloan to contribute to.
    - `amount`: The amount to contribute.

### `create(deposit: u128, min_contribution: u128, cap: u128, end: u32, call: Option<Box<RuntimeCall>>, target_address: Option<T::AccountId>)`

- **interface**: `api.tx.crowdloan.create`
- **summary**: Create a crowdloan that will raise funds up to a maximum cap and if successful, will either transfer funds to the target address or dispatch the call (using creator origin). Exactly one of call or target address must be provided. Providing both, or providing neither, is rejected.

    The initial deposit will be transferred to the crowdloan account and will be refunded in case the crowdloan fails to raise the cap. Additionally, the creator will pay for the execution of the call.

    The dispatch origin for this call must be _Signed_.

    **Parameters:**

    - `deposit`: The initial deposit from the creator.
    - `min_contribution`: The minimum contribution required to contribute to the crowdloan.
    - `cap`: The maximum amount of funds that can be raised.
    - `end`: The block number at which the crowdloan will end.
    - `call`: The call to dispatch when the crowdloan is finalized.
    - `target_address`: The address to transfer the raised funds to.

### `dissolve(crowdloan_id: CrowdloanId)`

- **interface**: `api.tx.crowdloan.dissolve`
- **summary**: Dissolve a crowdloan.

    The crowdloan will be removed from the storage. All contributions must have been refunded before the crowdloan can be dissolved (except the creator's one).

    The dispatch origin for this call must be _Signed_ and must be the creator of the crowdloan.

    **Parameters:**

    - `crowdloan_id`: The id of the crowdloan to dissolve.

### `finalize(crowdloan_id: CrowdloanId)`

- **interface**: `api.tx.crowdloan.finalize`
- **summary**: Finalize crowdloan that has reached the cap.

    The call will either transfer the raised amount to the configured target address or dispatch the configured call using the creator origin. The stored crowdloan must contain exactly one of target address or call; if both or neither are set, finalization fails before transfer or dispatch.

    When dispatching a call, the CurrentCrowdloanId will be set to the crowdloan id being finalized so the dispatched call can access it temporarily by accessing the `CurrentCrowdloanId` storage item. The call must spend the full raised amount from the funds account; otherwise finalization and any partial effects are rolled back.

    The dispatch origin for this call must be _Signed_ and must be the creator of the crowdloan.

    **Parameters:**

    - `crowdloan_id`: The id of the crowdloan to finalize.

### `refund(crowdloan_id: CrowdloanId)`

- **interface**: `api.tx.crowdloan.refund`
- **summary**: Refund contributors of a non-finalized crowdloan.

    The call will try to refund all contributors (excluding the creator) up to the limit defined by the `RefundContributorsLimit`. If the limit is reached, the call will stop and the crowdloan will be marked as partially refunded. It may be needed to dispatch this call multiple times to refund all contributors.

    The dispatch origin for this call must be _Signed_ and doesn't need to be the creator of the crowdloan.

    **Parameters:**

    - `crowdloan_id`: The id of the crowdloan to refund.

### `setMaxContribution(crowdloan_id: CrowdloanId, new_max_contribution: Option<BalanceOf<T>>)`

- **interface**: `api.tx.crowdloan.setMaxContribution`
- **summary**: Set or clear the maximum cumulative contribution allowed per contributor for a non-finalized crowdloan.

    The dispatch origin for this call must be _Signed_ and must be the creator of the crowdloan.

    **Parameters:**

    - `crowdloan_id`: The id of the crowdloan to update the maximum contribution of.
    - `new_max_contribution`: The new optional maximum contribution.

### `updateCap(crowdloan_id: CrowdloanId, new_cap: u128)`

- **interface**: `api.tx.crowdloan.updateCap`
- **summary**: Update the cap of a non-finalized crowdloan.

    The dispatch origin for this call must be _Signed_ and must be the creator of the crowdloan.

    **Parameters:**

    - `crowdloan_id`: The id of the crowdloan to update the cap of.
    - `new_cap`: The new cap.

### `updateEnd(crowdloan_id: CrowdloanId, new_end: u32)`

- **interface**: `api.tx.crowdloan.updateEnd`
- **summary**: Update the end block of a non-finalized crowdloan.

    The dispatch origin for this call must be _Signed_ and must be the creator of the crowdloan.

    **Parameters:**

    - `crowdloan_id`: The id of the crowdloan to update the end block of.
    - `new_end`: The new end block.

### `updateMinContribution(crowdloan_id: CrowdloanId, new_min_contribution: u128)`

- **interface**: `api.tx.crowdloan.updateMinContribution`
- **summary**: Update the minimum contribution of a non-finalized crowdloan.

    If a maximum contribution is configured, the new minimum contribution must not exceed it.

    The dispatch origin for this call must be _Signed_ and must be the creator of the crowdloan.

    **Parameters:**

    - `crowdloan_id`: The id of the crowdloan to update the minimum contribution of.
    - `new_min_contribution`: The new minimum contribution.

### `withdraw(crowdloan_id: CrowdloanId)`

- **interface**: `api.tx.crowdloan.withdraw`
- **summary**: Withdraw a contribution from an active (not yet finalized or dissolved) crowdloan.

    Only contributions over the deposit can be withdrawn by the creator.

    The dispatch origin for this call must be _Signed_.

    **Parameters:**

    - `crowdloan_id`: The id of the crowdloan to withdraw from.


## `drand` {#pallet-drand}

### `setBeaconConfig(config_payload: BeaconConfigurationPayload<T::Public, BlockNumberFor<T>>, signature: Option<T::Signature>)`

- **interface**: `api.tx.drand.setBeaconConfig`
- **summary**: allows the root user to set the beacon configuration generally this would be called from an offchain worker context. there is no verification of configurations, so be careful with this.

    - `origin`: the root user
    - `config`: the beacon configuration

### `setOldestStoredRound(oldest_round: u64)`

- **interface**: `api.tx.drand.setOldestStoredRound`
- **summary**: allows the root user to set the oldest stored round

### `writePulse(pulses_payload: PulsesPayload<T::Public, BlockNumberFor<T>>, signature: Option<T::Signature>)`

- **interface**: `api.tx.drand.writePulse`
- **summary**: Verify and write a pulse from the beacon into the runtime


## `ethereum` {#pallet-ethereum}

### `transact(transaction: Transaction)`

- **interface**: `api.tx.ethereum.transact`
- **summary**: Transact an Ethereum transaction.


## `evm` {#pallet-evm}

### `call(source: H160, target: H160, input: Vec<u8>, value: U256, gas_limit: u64, max_fee_per_gas: U256, max_priority_fee_per_gas: Option<U256>, nonce: Option<U256>, access_list: Vec<(H160, Vec<H256>)>, authorization_list: AuthorizationList)`

- **interface**: `api.tx.evm.call`
- **summary**: Issue an EVM call operation. This is similar to a message call transaction in Ethereum. The native origin lookup precedes gas admission, so charge it independently of gas on call/create/create2, including every error and weight refund.

### `create(source: H160, init: Vec<u8>, value: U256, gas_limit: u64, max_fee_per_gas: U256, max_priority_fee_per_gas: Option<U256>, nonce: Option<U256>, access_list: Vec<(H160, Vec<H256>)>, authorization_list: AuthorizationList)`

- **interface**: `api.tx.evm.create`
- **summary**: Issue an EVM create operation. This is similar to a contract creation transaction in Ethereum.

### `create2(source: H160, init: Vec<u8>, salt: H256, value: U256, gas_limit: u64, max_fee_per_gas: U256, max_priority_fee_per_gas: Option<U256>, nonce: Option<U256>, access_list: Vec<(H160, Vec<H256>)>, authorization_list: AuthorizationList)`

- **interface**: `api.tx.evm.create2`
- **summary**: Issue an EVM create2 operation.

### `deposit(address: H160, value: Option<BalanceOf<T>>)`

- **interface**: `api.tx.evm.deposit`
- **summary**: Transfer native currency to an EVM address using its mapping at execution. A missing value transfers all spendable currency while keeping the account alive. Resolving the address here avoids funding an obsolete backing account if a protected alias is established after transaction construction.

### `disableWhitelist(disabled: bool)`

- **interface**: `api.tx.evm.disableWhitelist`

### `setWhitelist(new: Vec<H160>)`

- **interface**: `api.tx.evm.setWhitelist`

### `withdraw(address: H160, value: u128)`

- **interface**: `api.tx.evm.withdraw`
- **summary**: Withdraw balance from EVM into currency/balances pallet.


## `grandpa` {#pallet-grandpa}

### `noteStalled(delay: u32, best_finalized_block_number: u32)`

- **interface**: `api.tx.grandpa.noteStalled`
- **summary**: Note that the current authority set of the GRANDPA finality gadget has stalled.

    This will trigger a forced authority set change at the beginning of the next session, to be enacted `delay` blocks after that. The `delay` should be high enough to safely assume that the block signalling the forced change will not be re-orged e.g. 1000 blocks. The block production rate (which may be slowed down because of finality lagging) should be taken into account when choosing the `delay`. The GRANDPA voters based on the new authority will start voting on top of `best_finalized_block_number` for new finalized blocks. `best_finalized_block_number` should be the highest of the latest finalized block of all validators of the new authority set.

    Only callable by root.

### `reportEquivocation(equivocation_proof: Box<EquivocationProof<T::Hash, BlockNumberFor<T>>>, key_owner_proof: T::KeyOwnerProof)`

- **interface**: `api.tx.grandpa.reportEquivocation`
- **summary**: Report voter equivocation/misbehavior. This method will verify the equivocation proof and validate the given key ownership proof against the extracted offender. If both are valid, the offence will be reported.

### `reportEquivocationUnsigned(equivocation_proof: Box<EquivocationProof<T::Hash, BlockNumberFor<T>>>, key_owner_proof: T::KeyOwnerProof)`

- **interface**: `api.tx.grandpa.reportEquivocationUnsigned`
- **summary**: Report voter equivocation/misbehavior. This method will verify the equivocation proof and validate the given key ownership proof against the extracted offender. If both are valid, the offence will be reported.

    This extrinsic must be called unsigned and it is expected that only block authors will call it (validated in `ValidateUnsigned`), as such if the block author is defined it will be defined as the equivocation reporter.


## `hashedAccounts` {#pallet-hashedaccounts}

### `checkDerived(descriptor: DerivedDescriptor)`

- **interface**: `api.tx.hashedAccounts.checkDerived`

### `checkRegistered(descriptor: RegistrationDescriptor)`

- **interface**: `api.tx.hashedAccounts.checkRegistered`
- **summary**: Check a recipient's registration without reserving funds or creating an account. An atomic payment must fail if a reorg removed its setup.

### `checkRegistrationDeposit(max_deposit: u128)`

- **interface**: `api.tx.hashedAccounts.checkRegistrationDeposit`
- **summary**: Reject an atomic registration batch if its approved reserve is stale. This read-only guard remains available while registration is disabled.

### `register(descriptor: RegistrationDescriptor)`

- **interface**: `api.tx.hashedAccounts.register`
- **summary**: Bind an account to its hidden initial key for the selected scheme. Anyone may sponsor the permanent deposit without gaining authority. Idempotent registration never changes an existing authorization.

### `registerDerived(descriptor: DerivedDescriptor)`

- **interface**: `api.tx.hashedAccounts.registerDerived`

### `registerDerivedSponsored(descriptor: DerivedDescriptor, deposit_payer: AccountId32)`

- **interface**: `api.tx.hashedAccounts.registerDerivedSponsored`
- **summary**: Register through the derived account's own authority while an explicitly consenting outer signer pays the permanent deposit.


## `lending` {#pallet-lending}

### `closeBuyLong(netuid: NetUid)`

- **interface**: `api.tx.lending.closeBuyLong`
- **summary**: Closes the caller's buying long: sells locked alpha to put the lifted TAO back into the pool and returns the rest to the caller's stake. No TAO is taken from the caller's free balance.

### `closeBuyLongV2(netuid: NetUid, max_tao_in: u64)`

- **interface**: `api.tx.lending.closeBuyLongV2`
- **summary**: Closes the caller's buying long with an opt-in free-TAO top-up cap (`max_tao_in`) to cover any interest or principal shortfall when unlocked/sellable alpha is insufficient to repay `lifted_tao` + accrued interest without burning conviction-locked collateral.

### `closeLong(netuid: NetUid)`

- **interface**: `api.tx.lending.closeLong`
- **summary**: Closes the caller's whole long on `netuid`: settles the accrued interest from the collateral, takes the lifted TAO from the caller, puts it and the lifted alpha back into the pool and returns what is left of the collateral to the caller's stake.

### `closeShort(netuid: NetUid, max_tao_in: u64)`

- **interface**: `api.tx.lending.closeShort`
- **summary**: Closes the caller's whole short on `netuid`: settles the accrued interest, buys the minted alpha back for at most `max_tao_in`, burns it and refunds the rest of the custody.

### `openBuyLong(netuid: NetUid, lifted_tao: u64, collateral_alpha: u64, hotkey: AccountId, min_alpha_out: u64)`

- **interface**: `api.tx.lending.openBuyLong`
- **summary**: Opens a buying long: locks `collateral_alpha` of the caller's stake, lifts `lifted_tao` out of the pool and spends it buying alpha. The bought alpha is locked with the collateral. The caller does not receive the TAO. Refused if the buy returns less than `min_alpha_out`.

### `openLong(netuid: NetUid, lifted_tao: u64, collateral_alpha: u64, hotkey: AccountId)`

- **interface**: `api.tx.lending.openLong`
- **summary**: Opens a long on `netuid`: locks `collateral_alpha` of the caller's stake on `hotkey`, lifts `lifted_tao` and the matching alpha out of the pool and pays the TAO to the caller. The collateral is fixed here: it is never topped up.

### `openShort(netuid: NetUid, q: u64, collateral: u64, min_tao_out: u64)`

- **interface**: `api.tx.lending.openShort`
- **summary**: Opens a short on `netuid`: mints `q` alpha, sells it into the pool for at least `min_tao_out` and locks the proceeds with `collateral` in the position's custody.

### `openShortWithRootStake(netuid: NetUid, q: u64, collateral: u64, min_tao_out: u64, hotkey: AccountId)`

- **interface**: `api.tx.lending.openShortWithRootStake`
- **summary**: Opens a short on `netuid` as `open_short` does, with `collateral` locked out of the caller's root stake on `hotkey` instead of paid from its free balance. The stake stays staked and keeps earning root dividends; only `collateral` of it is locked. Custody holds the proceeds (and a lift-funded short's lifted TAO) alone.

### `setIsBuyLongingEnabled(enabled: bool)`

- **interface**: `api.tx.lending.setIsBuyLongingEnabled`
- **summary**: Turns buying longs on or off. Open buying longs keep closing, paying interest, defaulting, expiring and settling at dissolution while it is off.

### `setIsLongingEnabled(enabled: bool)`

- **interface**: `api.tx.lending.setIsLongingEnabled`
- **summary**: Turns longing on or off: the one switch of `open_long`. Open longs keep closing, paying interest, defaulting, expiring and settling at dissolution while it is off.

### `setIsShortingEnabled(enabled: bool)`

- **interface**: `api.tx.lending.setIsShortingEnabled`
- **summary**: Turns shorting on or off: the one switch of `open_short`. Open shorts keep closing, paying interest, defaulting, expiring and settling at dissolution while it is off.

### `setLendingParams(params: LendingParams)`

- **interface**: `api.tx.lending.setLendingParams`
- **summary**: Replaces `LendingParams` at once.

### `setLongParams(params: LongParams)`

- **interface**: `api.tx.lending.setLongParams`
- **summary**: Replaces `LongParams` at once.

### `setLongYieldPerRootProportion(multiplier: u32)`

- **interface**: `api.tx.lending.setLongYieldPerRootProportion`
- **summary**: Sets the long-side multiplier on root proportion for the long staker yield: `y_long = multiplier × root_proportion`. Default 2.

### `setMaxPositionsPerHolder(limit: u32)`

- **interface**: `api.tx.lending.setMaxPositionsPerHolder`
- **summary**: Sets the active per-wallet position limit, within the encoded vector's bound.

### `setShortFunding(kind: ShortKind)`

- **interface**: `api.tx.lending.setShortFunding`
- **summary**: Sets how new shorts are funded: lifted out of the pool or minted. Open shorts keep the kind they opened with.

### `setShortParams(params: ShortParams)`

- **interface**: `api.tx.lending.setShortParams`
- **summary**: Replaces `ShortParams` at once.

### `setShortYieldPerRootProportion(multiplier: u32)`

- **interface**: `api.tx.lending.setShortYieldPerRootProportion`
- **summary**: Sets the short-side multiplier on root proportion for the short staker yield: `y_short = multiplier × root_proportion`. Default 2.


## `limitOrders` {#pallet-limitorders}

### `authorizeOrder(order: VersionedOrder<AccountId32>)`

- **interface**: `api.tx.limitOrders.authorizeOrder`
- **summary**: Approve every economic term through the owner's normal origin. The owner must have a live System account and may hold eight live approvals. New nonces must increase. Terminal/expired slots are reclaimed here; account reaping removes all approvals without retaining any balance. The explicit Authorized order includes its replay-protection nonce.

### `cancelOrder(order: VersionedOrder<T::AccountId>)`

- **interface**: `api.tx.limitOrders.cancelOrder`
- **summary**: Register a cancellation intent for an order.

    Must be called by the order's signer. The full `Order` payload is provided so the pallet can derive the `OrderId`. Once marked Cancelled, the order can never be executed.

### `executeBatchedOrders(netuid: NetUid, orders: BoundedVec<SignedOrder<T::AccountId>, T::MaxOrdersPerBatch>)`

- **interface**: `api.tx.limitOrders.executeBatchedOrders`
- **summary**: Execute a batch of signed limit orders for a single subnet using aggregated (netted) pool interaction.

    Unlike `execute_orders`, which hits the pool once per order, this extrinsic:

    1. Validates every order's authorization, expiry, status and price;
    any failure aborts the entire batch.
    2. Fetches the current price once.
    3. Aggregates all valid buy inputs (TAO) and sell inputs (alpha).
    4. Nets the two sides: only the residual amount touches the pool in
    a single swap, minimising price impact.
    5. Distributes outputs pro-rata:
    Dominant-side orders split the pool output proportionally to their individual net amounts. Offset-side orders are filled internally at the current price (no pool interaction for them).
    6. Collects protocol fees (TAO for buy orders, alpha → TAO for sell
    orders) and routes them to `FeeCollector`.

    All orders must target `netuid`; a mismatch aborts the batch. Classical and account-approved entries may be mixed, with at most eight entries using account approval.

### `executeOrders(orders: BoundedVec<SignedOrder<T::AccountId>, T::MaxOrdersPerBatch>, should_fail: bool)`

- **interface**: `api.tx.limitOrders.executeOrders`
- **summary**: Execute classical and account-approved orders in one batch. Each order independently authenticates its owner and permitted relayer; at most eight entries may use account approval.

    The `should_fail` flag controls how individual order failures are handled:

    - When `false` (best-effort): orders whose price condition is not yet
    met are silently skipped so that a single stale order cannot block the rest of the batch. Orders that fail for any other reason (expired, bad signature, etc.) are also skipped; the admin is expected to filter these off-chain.
    - When `true` (all-or-nothing): the first order failure aborts the
    whole batch by returning the underlying error, reverting any orders already executed in this call.

### `pruneLinkedOutput(order_id: H256)`

- **interface**: `api.tx.limitOrders.pruneLinkedOutput`
- **summary**: Remove a provider record. The signer may prune at any time; anyone may prune after `expires_at`. Moves no funds.

### `setPalletStatus(enabled: bool)`

- **interface**: `api.tx.limitOrders.setPalletStatus`
- **summary**: Set a status for the limit orders pallet

    Must be called by root It allows disabling or enabling the pallet true means enabling, false means disabling


## `mevShield` {#pallet-mevshield}

### `announceNextKey(enc_key: Option<ShieldEncKey>)`

- **interface**: `api.tx.mevShield.announceNextKey`
- **summary**: Rotate the key chain and announce the current author's ML-KEM encapsulation key.

    Called as an inherent every block. `enc_key` is `None` on node failure, which removes the author from future shielded tx eligibility.

    Key rotation order (using pre-update AuthorKeys):
    1. CurrentKey  ← PendingKey
    2. PendingKey  ← NextKey
    3. NextKey     ← next-next author's key  (user-facing)
    4. AuthorKeys[current] ← announced key

### `setMaxExtrinsicWeight(value: u64)`

- **interface**: `api.tx.mevShield.setMaxExtrinsicWeight`
- **summary**: Set the maximum weight allowed for a single extrinsic during on_initialize processing. Extrinsics exceeding this limit are removed from the queue. Rejects values exceeding the absolute limit.

### `setMaxPendingExtrinsicsNumber(value: u32)`

- **interface**: `api.tx.mevShield.setMaxPendingExtrinsicsNumber`
- **summary**: Set the maximum number of pending extrinsics allowed in the queue.

### `setOnInitializeWeight(value: u64)`

- **interface**: `api.tx.mevShield.setOnInitializeWeight`
- **summary**: Set the maximum weight allowed for on_initialize processing. Rejects values exceeding the absolute limit (half of total block weight).

### `setStoredExtrinsicLifetime(value: u32)`

- **interface**: `api.tx.mevShield.setStoredExtrinsicLifetime`
- **summary**: Set the extrinsic lifetime (max blocks between submission and execution).

### `storeEncrypted(encrypted_call: BoundedVec<u8, MaxEncryptedCallSize>)`

- **interface**: `api.tx.mevShield.storeEncrypted`
- **summary**: Store an encrypted extrinsic for later execution in on_initialize.

### `submitEncrypted(ciphertext: BoundedVec<u8, MaxEncryptedCarrier>)`

- **interface**: `api.tx.mevShield.submitEncrypted`
- **summary**: Users submit an encrypted wrapper.

    Client‑side:

    1. Read `NextKey` (ML‑KEM encapsulation key bytes) from storage.
    2. Sign your extrinsic so that it can be executed when added to the pool,
    i.e. you may need to increment the nonce if you submit using the same account.
    3. Encrypt:

    plaintext = signed_extrinsic key_hash = xxhash128(NextKey) kem_len = Length of kem_ct in bytes (u16) kem_ct = Ciphertext from ML‑KEM‑768 nonce = Random 24 bytes used for XChaCha20‑Poly1305 aead_ct = Ciphertext from XChaCha20‑Poly1305

    with ML‑KEM‑768 + XChaCha20‑Poly1305, producing

    ciphertext = key_hash || kem_len || kem_ct || nonce || aead_ct


## `multisig` {#pallet-multisig}

### `approveAsMulti(threshold: u16, other_signatories: Vec<T::AccountId>, maybe_timepoint: Option<Timepoint<BlockNumberFor<T>>>, call_hash: [u8; 32], max_weight: Weight)`

- **interface**: `api.tx.multisig.approveAsMulti`
- **summary**: Register approval for a dispatch to be made from a deterministic composite account if approved by a total of `threshold - 1` of `other_signatories`.

    Payment: `DepositBase` will be reserved if this is the first approval, plus `threshold` times `DepositFactor`. It is returned once this dispatch happens or is cancelled.

    The dispatch origin for this call must be _Signed_.

    - `threshold`: The total number of approvals for this dispatch before it is executed.
    - `other_signatories`: The accounts (other than the sender) who can approve this
    dispatch. May not be empty.
    - `maybe_timepoint`: If this is the first approval, then this must be `None`. If it is
    not the first approval, then it must be `Some`, with the timepoint (block number and transaction index) of the first approval transaction.
    - `call_hash`: The hash of the call to be executed.

    NOTE: If this is the final approval, you will want to use `as_multi` instead.

    **Complexity:**

    - ``O(S)``.
    - Up to one balance-reserve or unreserve operation.
    - One passthrough operation, one insert, both ``O(S)`` where `S` is the number of
    signatories. `S` is capped by `MaxSignatories`, with weight being proportional.
    - One encode & hash, both of complexity ``O(S)``.
    - Up to one binary search and insert (``O(logS + S)``).
    - I/O: 1 read ``O(S)``, up to 1 mutate ``O(S)``. Up to one remove.
    - One event.
    - Storage: inserts one item, value size bounded by `MaxSignatories`, with a deposit
    taken for its lifetime of `DepositBase + threshold * DepositFactor`.

### `approveAsMultiSafe(threshold: u16, other_signatories: Vec<T::AccountId>, maybe_timepoint: Option<Timepoint<BlockNumberFor<T>>>, call_hash: [u8; 32], max_weight: Weight)`

- **interface**: `api.tx.multisig.approveAsMultiSafe`
- **summary**: Approve a call hash for the same off-curve composite used by `as_multi_safe`.

### `asMulti(threshold: u16, other_signatories: Vec<T::AccountId>, maybe_timepoint: Option<Timepoint<BlockNumberFor<T>>>, call: Box<RuntimeCall>, max_weight: Weight)`

- **interface**: `api.tx.multisig.asMulti`
- **summary**: Register approval for a dispatch to be made from a deterministic composite account if approved by a total of `threshold - 1` of `other_signatories`.

    If there are enough, then dispatch the call.

    Payment: `DepositBase` will be reserved if this is the first approval, plus `threshold` times `DepositFactor`. It is returned once this dispatch happens or is cancelled.

    The dispatch origin for this call must be _Signed_.

    - `threshold`: The total number of approvals for this dispatch before it is executed.
    - `other_signatories`: The accounts (other than the sender) who can approve this
    dispatch. May not be empty.
    - `maybe_timepoint`: If this is the first approval, then this must be `None`. If it is
    not the first approval, then it must be `Some`, with the timepoint (block number and transaction index) of the first approval transaction.
    - `call`: The call to be executed.

    NOTE: Unless this is the final approval, you will generally want to use `approve_as_multi` instead, since it only requires a hash of the call.

    Result is equivalent to the dispatched result if `threshold` is exactly `1`. Otherwise on success, result is `Ok` and the result from the interior call, if it was executed, may be found in the deposited `MultisigExecuted` event.

    **Complexity:**

    - ``O(S + Z + Call)``.
    - Up to one balance-reserve or unreserve operation.
    - One passthrough operation, one insert, both ``O(S)`` where `S` is the number of
    signatories. `S` is capped by `MaxSignatories`, with weight being proportional.
    - One call encode & hash, both of complexity ``O(Z)`` where `Z` is tx-len.
    - One encode & hash, both of complexity ``O(S)``.
    - Up to one binary search and insert (``O(logS + S)``).
    - I/O: 1 read ``O(S)``, up to 1 mutate ``O(S)``. Up to one remove.
    - One event.
    - The weight of the `call`.
    - Storage: inserts one item, value size bounded by `MaxSignatories`, with a deposit
    taken for its lifetime of `DepositBase + threshold * DepositFactor`.

### `asMultiSafe(threshold: u16, other_signatories: Vec<T::AccountId>, maybe_timepoint: Option<Timepoint<BlockNumberFor<T>>>, call: Box<RuntimeCall>, max_weight: Weight)`

- **interface**: `api.tx.multisig.asMultiSafe`
- **summary**: Approve or execute a call using the registration-free off-curve derivation.

### `asMultiThreshold1(other_signatories: Vec<T::AccountId>, call: Box<RuntimeCall>)`

- **interface**: `api.tx.multisig.asMultiThreshold1`
- **summary**: Immediately dispatch a multi-signature call using a single approval from the caller.

    The dispatch origin for this call must be _Signed_.

    - `other_signatories`: The accounts (other than the sender) who are part of the
    multi-signature, but do not participate in the approval process.
    - `call`: The call to be executed.

    Result is equivalent to the dispatched result.

    **Complexity:**

    `O(Z + C)` where Z is the length of the call and C its execution weight.

### `asMultiThreshold1Safe(other_signatories: Vec<T::AccountId>, call: Box<RuntimeCall>)`

- **interface**: `api.tx.multisig.asMultiThreshold1Safe`
- **summary**: Dispatch from a full-width off-curve composite. Delegation remains ordinary.

### `cancelAsMulti(threshold: u16, other_signatories: Vec<T::AccountId>, timepoint: Timepoint<BlockNumberFor<T>>, call_hash: [u8; 32])`

- **interface**: `api.tx.multisig.cancelAsMulti`
- **summary**: Cancel a pre-existing, on-going multisig transaction. Any deposit reserved previously for this operation will be unreserved on success.

    The dispatch origin for this call must be _Signed_.

    - `threshold`: The total number of approvals for this dispatch before it is executed.
    - `other_signatories`: The accounts (other than the sender) who can approve this
    dispatch. May not be empty.
    - `timepoint`: The timepoint (block number and transaction index) of the first approval
    transaction for this dispatch.
    - `call_hash`: The hash of the call to be executed.

    **Complexity:**

    - ``O(S)``.
    - Up to one balance-reserve or unreserve operation.
    - One passthrough operation, one insert, both ``O(S)`` where `S` is the number of
    signatories. `S` is capped by `MaxSignatories`, with weight being proportional.
    - One encode & hash, both of complexity ``O(S)``.
    - One event.
    - I/O: 1 read ``O(S)``, one remove.
    - Storage: removes one item.

### `cancelAsMultiSafe(threshold: u16, other_signatories: Vec<T::AccountId>, timepoint: Timepoint<BlockNumberFor<T>>, call_hash: [u8; 32])`

- **interface**: `api.tx.multisig.cancelAsMultiSafe`
- **summary**: Cancel only an operation created with the off-curve derivation.

### `pokeDeposit(threshold: u16, other_signatories: Vec<T::AccountId>, call_hash: [u8; 32])`

- **interface**: `api.tx.multisig.pokeDeposit`
- **summary**: Poke the deposit reserved for an existing multisig operation.

    The dispatch origin for this call must be _Signed_ and must be the original depositor of the multisig operation.

    The transaction fee is waived if the deposit amount has changed.

    - `threshold`: The total number of approvals needed for this multisig.
    - `other_signatories`: The accounts (other than the sender) who are part of the
    multisig.
    - `call_hash`: The hash of the call this deposit is reserved for.

    Emits `DepositPoked` if successful.

### `pokeDepositSafe(threshold: u16, other_signatories: Vec<T::AccountId>, call_hash: [u8; 32])`

- **interface**: `api.tx.multisig.pokeDepositSafe`
- **summary**: Adjust an existing off-curve operation's ordinary multisig deposit.


## `pqKeys` {#pallet-pqkeys}

### `bindH160WithCommitment(address: sp_core::H160, commitment: KeyCommitment, eth_signature: [u8; 65])`

- **interface**: `api.tx.pqKeys.bindH160WithCommitment`

### `bindH160WithEcSignature(address: sp_core::H160, scheme: PqScheme, pq_public: BoundedVec<u8, T::MaxPqPublicKeyLen>, eth_signature: [u8; 65], pq_signature: BoundedVec<u8, ConstU32<ML_DSA_65_SIGNATURE_LEN>>)`

- **interface**: `api.tx.pqKeys.bindH160WithEcSignature`
- **summary**: Authorize an H160 using its Ethereum ECDSA key and the new ML-DSA key. Both signatures are checked in unsigned validation and again in dispatch.

### `bindSudoPqKey(scheme: PqScheme, pq_public: BoundedVec<u8, T::MaxPqPublicKeyLen>, pq_signature: BoundedVec<u8, ConstU32<SLH_DSA_SHAKE_128S_SIGNATURE_LEN>>)`

- **interface**: `api.tx.pqKeys.bindSudoPqKey`
- **summary**: Root-only binding of a PQ key (`MlDsa44`, `MlDsa65`, or `SlhDsaShake128s`) to the active `Sudo::Key` account, requiring a PQ possession signature.

### `bindWithCommitment(commitment: KeyCommitment)`

- **interface**: `api.tx.pqKeys.bindWithCommitment`
- **summary**: Bind to an algorithm-tagged commitment before the EC freeze. The signed origin authorizes this account; no separate key-possession proof is required.

### `bindWithEcSignature(scheme: PqScheme, pq_public: BoundedVec<u8, T::MaxPqPublicKeyLen>, pq_signature: BoundedVec<u8, ConstU32<SLH_DSA_SHAKE_128S_SIGNATURE_LEN>>)`

- **interface**: `api.tx.pqKeys.bindWithEcSignature`
- **summary**: Pre-freeze opt-in PQ key binding for custody and derived keys; unavailable after a freeze.

### `evmCall(source: sp_core::H160, target: sp_core::H160, input: Vec<u8>, value: sp_core::U256, gas_limit: u64, max_fee_per_gas: sp_core::U256, max_priority_fee_per_gas: Option<sp_core::U256>, access_list: Vec<(sp_core::H160, Vec<sp_core::H256>)>)`

- **interface**: `api.tx.pqKeys.evmCall`
- **summary**: Execute as the bound H160. The outer PQ signature, nonce and ordinary transaction fees are checked by Executive; EVM gas is charged by the runner.

### `evmCreate(source: sp_core::H160, init: Vec<u8>, value: sp_core::U256, gas_limit: u64, max_fee_per_gas: sp_core::U256, max_priority_fee_per_gas: Option<sp_core::U256>, access_list: Vec<(sp_core::H160, Vec<sp_core::H256>)>)`

- **interface**: `api.tx.pqKeys.evmCreate`
- **summary**: Deploy a contract via CREATE as the bound H160. The outer PQ signature, nonce and ordinary transaction fees are checked by Executive; EVM gas is charged by the runner.

### `evmCreate2(source: sp_core::H160, init: Vec<u8>, salt: sp_core::H256, value: sp_core::U256, gas_limit: u64, max_fee_per_gas: sp_core::U256, max_priority_fee_per_gas: Option<sp_core::U256>, access_list: Vec<(sp_core::H160, Vec<sp_core::H256>)>)`

- **interface**: `api.tx.pqKeys.evmCreate2`
- **summary**: Deploy a contract via CREATE2 as the bound H160. The outer PQ signature, nonce and ordinary transaction fees are checked by Executive; EVM gas is charged by the runner.

### `governanceRecover(target: RecoveryTarget, scheme: PqScheme, pq_public: BoundedVec<u8, T::MaxPqPublicKeyLen>)`

- **interface**: `api.tx.pqKeys.governanceRecover`
- **summary**: Root-only emergency recovery that binds or replaces a PQ key without an owner proof.

    Supports accounts that lost their seed after an EC freeze, Safes / EVM smart contracts (preserving non-EIP-7702 contract bytecode while clearing any EIP-7702 delegation), and `EvmAliases` / `HashedAccounts` accounts. Available regardless of `EcFrozen`.

### `migrateH160WithCommitment(address: sp_core::H160, commitment: KeyCommitment, proof: BoundedVec<u8, T::MaxMigrationProofLen>)`

- **interface**: `api.tx.pqKeys.migrateH160WithCommitment`

### `migrateH160WithProof(address: sp_core::H160, descriptor: subtensor_hashed::Descriptor, proof: BoundedVec<u8, T::MaxMigrationProofLen>)`

- **interface**: `api.tx.pqKeys.migrateH160WithProof`
- **summary**: Self-authorizing EVM seed proof; active only during `EcFrozen`. Migrates the existing Ethereum H160 and its mapped account in place to a `HashedAccounts` V1 rotating Sr25519 or Ed25519 wallet.

### `migrateWithCommitment(address: AccountId, commitment: KeyCommitment, proof: BoundedVec<u8, T::MaxMigrationProofLen>)`

- **interface**: `api.tx.pqKeys.migrateWithCommitment`
- **summary**: Commit to any supported target through the mini-secret proof. Legacy calls are retained.

### `migrateWithProof(address: AccountId, descriptor: subtensor_hashed::Descriptor, proof: BoundedVec<u8, T::MaxMigrationProofLen>)`

- **interface**: `api.tx.pqKeys.migrateWithProof`
- **summary**: Self-authorizing mini-secret / SURI ownership proof; active only during `EcFrozen`. Migrates the existing permanent `AccountId` in place to a `HashedAccounts` V1 rotating Sr25519 or Ed25519 wallet. Pays no fee; `MaxMigrationsPerBlock` limits spam.

### `migrateWithSeedCommitment(address: AccountId, statement: SeedStatement, commitment: KeyCommitment, proof: BoundedVec<u8, T::MaxMigrationProofLen>)`

- **interface**: `api.tx.pqKeys.migrateWithSeedCommitment`

### `migrateWithSeedProof(address: AccountId, statement: SeedStatement, descriptor: subtensor_hashed::Descriptor, proof: BoundedVec<u8, T::MaxMigrationProofLen>)`

- **interface**: `api.tx.pqKeys.migrateWithSeedProof`
- **summary**: Self-authorizing Ledger seed proof; active only during `EcFrozen`. Migrates the existing permanent `AccountId` in place to a `HashedAccounts` V1 rotating Sr25519 or Ed25519 wallet.

### `setEcFrozen(frozen: bool)`

- **interface**: `api.tx.pqKeys.setEcFrozen`
- **summary**: Enable or disable classical-key account authentication and EC-signed binding. Existing proof-based migrations remain available in either state.


## `preimage` {#pallet-preimage}

### `ensureUpdated(hashes: Vec<T::Hash>)`

- **interface**: `api.tx.preimage.ensureUpdated`
- **summary**: Ensure that the bulk of pre-images is upgraded.

    The caller pays no fee if at least 90% of pre-images were successfully updated.

### `notePreimage(bytes: Vec<u8>)`

- **interface**: `api.tx.preimage.notePreimage`
- **summary**: Register a preimage on-chain.

    If the preimage was previously requested, no fees or deposits are taken for providing the preimage. Otherwise, a deposit is taken proportional to the size of the preimage.

### `requestPreimage(hash: H256)`

- **interface**: `api.tx.preimage.requestPreimage`
- **summary**: Request a preimage be uploaded to the chain without paying any fees or deposits.

    If the preimage requests has already been provided on-chain, we unreserve any deposit a user may have paid, and take the control of the preimage out of their hands.

### `unnotePreimage(hash: H256)`

- **interface**: `api.tx.preimage.unnotePreimage`
- **summary**: Clear an unrequested preimage from the runtime storage.

    If `len` is provided, then it will be a much cheaper operation.

    - `hash`: The hash of the preimage to be removed from the store.
    - `len`: The length of the preimage of `hash`.

### `unrequestPreimage(hash: H256)`

- **interface**: `api.tx.preimage.unrequestPreimage`
- **summary**: Clear a previously made request for a preimage.

    NOTE: THIS MUST NOT BE CALLED ON `hash` MORE TIMES THAN `request_preimage`.


## `proxy` {#pallet-proxy}

### `addProxy(delegate: MultiAddress, proxy_type: T::ProxyType, delay: u32)`

- **interface**: `api.tx.proxy.addProxy`
- **summary**: Register a proxy account for the sender that is able to make calls on its behalf.

    The dispatch origin for this call must be _Signed_.

    **Parameters:**

    - `proxy`: The account that the `caller` would like to make a proxy.
    - `proxy_type`: The permissions allowed for this proxy account.
    - `delay`: The announcement period required of the initial proxy. Will generally be
    zero.

### `announce(real: MultiAddress, call_hash: CallHashOf)`

- **interface**: `api.tx.proxy.announce`
- **summary**: Publish the hash of a proxy-call that will be made in the future.

    This must be called some number of blocks before the corresponding `proxy` is attempted if the delay associated with the proxy relationship is greater than zero.

    No more than `MaxPending` announcements may be made at any one time.

    This will take a deposit of `AnnouncementDepositFactor` as well as `AnnouncementDepositBase` if there are no other pending announcements.

    The dispatch origin for this call must be _Signed_ and a proxy of `real`.

    **Parameters:**

    - `real`: The account that the proxy will make a call on behalf of.
    - `call_hash`: The hash of the call to be made by the `real` account.

### `createProtectedPure(proxy_type: T::ProxyType, delay: u32, index: u16)`

- **interface**: `api.tx.proxy.createProtectedPure`
- **summary**: Create a pure proxy and its permanent protection in one transaction. Its address derivation is identical to `create_pure`.

### `createPure(proxy_type: T::ProxyType, delay: u32, index: u16)`

- **interface**: `api.tx.proxy.createPure`
- **summary**: Spawn a fresh new account that is guaranteed to be otherwise inaccessible, and initialize it with a proxy of `proxy_type` for `origin` sender.

    Requires a `Signed` origin.

    - `proxy_type`: The type of the proxy that the sender will be registered as over the
    new account. This will almost always be the most permissive `ProxyType` possible to allow for maximum flexibility.
    - `index`: A disambiguation index, in case this is called multiple times in the same
    transaction (e.g. with `utility::batch`). Unless you're using `batch` you probably just want to use `0`.
    - `delay`: The announcement period required of the initial proxy. Will generally be
    zero.

    Fails with `Duplicate` if this has already been called in this transaction, from the same sender, with the same parameters.

    Fails if there are insufficient funds to pay for deposit.

### `createSafePure(proxy_type: T::ProxyType, delay: u32, index: u16)`

- **interface**: `api.tx.proxy.createSafePure`
- **summary**: Create a pure proxy with a full-width off-curve account identifier.

    The ordinary proxy deposit applies. No account registration or protection deposit is created, and normal proxy permissions apply.

### `killPure(spawner: MultiAddress, proxy_type: T::ProxyType, index: u16, height: u32, ext_index: u32)`

- **interface**: `api.tx.proxy.killPure`
- **summary**: Removes a previously spawned pure proxy.

    WARNING: **All access to this account will be lost.** Any funds held in it will be inaccessible.

    Requires a `Signed` origin, and the sender account must have been created by a call to `create_pure` with corresponding parameters.

    - `spawner`: The account that originally called `create_pure` to create this account.
    - `index`: The disambiguation index originally passed to `create_pure`. Probably `0`.
    - `proxy_type`: The proxy type originally passed to `create_pure`.
    - `height`: The height of the chain when the call to `create_pure` was processed.
    - `ext_index`: The extrinsic index in which the call to `create_pure` was processed.

    Fails with `NoPermission` in case the caller is not a previously created pure account whose `create_pure` call has corresponding parameters.

### `killSafePure(spawner: MultiAddress, proxy_type: T::ProxyType, index: u16, height: u32, ext_index: u32)`

- **interface**: `api.tx.proxy.killSafePure`
- **summary**: Remove a safe pure proxy and refund its ordinary proxy deposit.

    The supplied creation parameters must reconstruct the signed account. As with `kill_pure`, remaining funds become inaccessible after removal.

### `pokeDeposit()`

- **interface**: `api.tx.proxy.pokeDeposit`
- **summary**: Poke / Adjust deposits made for proxies and announcements based on current values. This can be used by accounts to possibly lower their locked amount.

    The dispatch origin for this call must be _Signed_.

    The transaction fee is waived if the deposit amount has changed.

    Emits `DepositPoked` if successful.

### `proxy(real: MultiAddress, force_proxy_type: Option<T::ProxyType>, call: Box<RuntimeCall>)`

- **interface**: `api.tx.proxy.proxy`
- **summary**: Dispatch the given `call` from an account that the sender is authorised for through `add_proxy`.

    The dispatch origin for this call must be _Signed_.

    **Parameters:**

    - `real`: The account that the proxy will make a call on behalf of.
    - `force_proxy_type`: Specify the exact proxy type to be used and checked for this call.
    - `call`: The call to be made by the `real` account.

### `proxyAnnounced(delegate: MultiAddress, real: MultiAddress, force_proxy_type: Option<T::ProxyType>, call: Box<RuntimeCall>)`

- **interface**: `api.tx.proxy.proxyAnnounced`
- **summary**: Dispatch the given `call` from an account that the sender is authorized for through `add_proxy`.

    Removes any corresponding announcement(s).

    The dispatch origin for this call must be _Signed_.

    **Parameters:**

    - `real`: The account that the proxy will make a call on behalf of.
    - `force_proxy_type`: Specify the exact proxy type to be used and checked for this call.
    - `call`: The call to be made by the `real` account.

### `rejectAnnouncement(delegate: MultiAddress, call_hash: CallHashOf)`

- **interface**: `api.tx.proxy.rejectAnnouncement`
- **summary**: Remove the given announcement of a delegate.

    May be called by a target (proxied) account to remove a call that one of their delegates (`delegate`) has announced they want to execute. The deposit is returned.

    The dispatch origin for this call must be _Signed_.

    **Parameters:**

    - `delegate`: The account that previously announced the call.
    - `call_hash`: The hash of the call to be made.

### `removeAnnouncement(real: MultiAddress, call_hash: CallHashOf)`

- **interface**: `api.tx.proxy.removeAnnouncement`
- **summary**: Remove a given announcement.

    May be called by a proxy account to remove a call they previously announced and return the deposit.

    The dispatch origin for this call must be _Signed_.

    **Parameters:**

    - `real`: The account that the proxy will make a call on behalf of.
    - `call_hash`: The hash of the call to be made by the `real` account.

### `removeProxies()`

- **interface**: `api.tx.proxy.removeProxies`
- **summary**: Unregister all proxy accounts for the sender.

    The dispatch origin for this call must be _Signed_.

    WARNING: This may be called on accounts created by `create_pure`, however if done, then the unreserved fees will be inaccessible. **All access to this account will be lost.**

### `removeProxy(delegate: MultiAddress, proxy_type: T::ProxyType, delay: u32)`

- **interface**: `api.tx.proxy.removeProxy`
- **summary**: Unregister a proxy account for the sender.

    The dispatch origin for this call must be _Signed_.

    **Parameters:**

    - `proxy`: The account that the `caller` would like to remove as a proxy.
    - `proxy_type`: The permissions currently enabled for the removed proxy account.

### `setRealPaysFee(delegate: MultiAddress, pays_fee: bool)`

- **interface**: `api.tx.proxy.setRealPaysFee`
- **summary**: Set whether the real account pays transaction fees for proxy calls made by a specific delegate.

    The dispatch origin for this call must be _Signed_ and must be the real (delegator) account that has an existing proxy relationship with the delegate.

    **Parameters:**

    - `delegate`: The proxy account for which to set the fee payment preference.
    - `pays_fee`: If `true`, the real account will pay fees for proxy calls made by
    this delegate. If `false`, the delegate pays (default behavior).


## `safeMode` {#pallet-safemode}

### `enter()`

- **interface**: `api.tx.safeMode.enter`
- **summary**: Enter safe-mode permissionlessly for [`Config::EnterDuration`] blocks.

    Reserves [`Config::EnterDepositAmount`] from the caller's account. Emits an [`Event::Entered`] event on success. Errors with [`Error::Entered`] if the safe-mode is already entered. Errors with [`Error::NotConfigured`] if the deposit amount is `None`.

### `extend()`

- **interface**: `api.tx.safeMode.extend`
- **summary**: Extend the safe-mode permissionlessly for [`Config::ExtendDuration`] blocks.

    This accumulates on top of the current remaining duration. Reserves [`Config::ExtendDepositAmount`] from the caller's account. Emits an [`Event::Extended`] event on success. Errors with [`Error::Exited`] if the safe-mode is entered. Errors with [`Error::NotConfigured`] if the deposit amount is `None`.

    This may be called by any signed origin with [`Config::ExtendDepositAmount`] free currency to reserve. This call can be disabled for all origins by configuring [`Config::ExtendDepositAmount`] to `None`.

### `forceEnter()`

- **interface**: `api.tx.safeMode.forceEnter`
- **summary**: Enter safe-mode by force for a per-origin configured number of blocks.

    Emits an [`Event::Entered`] event on success. Errors with [`Error::Entered`] if the safe-mode is already entered.

    Can only be called by the [`Config::ForceEnterOrigin`] origin.

### `forceExit()`

- **interface**: `api.tx.safeMode.forceExit`
- **summary**: Exit safe-mode by force.

    Emits an [`Event::Exited`] with [`ExitReason::Force`] event on success. Errors with [`Error::Exited`] if the safe-mode is inactive.

    Note: `safe-mode` will be automatically deactivated by [`Pallet::on_initialize`] hook after the block height is greater than the [`EnteredUntil`] storage item. Emits an [`Event::Exited`] with [`ExitReason::Timeout`] event when deactivated in the hook.

### `forceExtend()`

- **interface**: `api.tx.safeMode.forceExtend`
- **summary**: Extend the safe-mode by force for a per-origin configured number of blocks.

    Emits an [`Event::Extended`] event on success. Errors with [`Error::Exited`] if the safe-mode is inactive.

    Can only be called by the [`Config::ForceExtendOrigin`] origin.

### `forceReleaseDeposit(account: AccountId, block: u32)`

- **interface**: `api.tx.safeMode.forceReleaseDeposit`
- **summary**: Force to release a deposit for an account that entered safe-mode at a given historical block.

    This can be called while safe-mode is still entered.

    Emits a [`Event::DepositReleased`] event on success. Errors with [`Error::Entered`] if safe-mode is entered. Errors with [`Error::NoDeposit`] if the payee has no reserved currency at the specified block.

    Can only be called by the [`Config::ForceDepositOrigin`] origin.

### `forceSlashDeposit(account: AccountId, block: u32)`

- **interface**: `api.tx.safeMode.forceSlashDeposit`
- **summary**: Slash a deposit for an account that entered or extended safe-mode at a given historical block.

    This can only be called while safe-mode is entered.

    Emits a [`Event::DepositSlashed`] event on success. Errors with [`Error::Entered`] if safe-mode is entered.

    Can only be called by the [`Config::ForceDepositOrigin`] origin.

### `releaseDeposit(account: AccountId, block: u32)`

- **interface**: `api.tx.safeMode.releaseDeposit`
- **summary**: Permissionlessly release a deposit for an account that entered safe-mode at a given historical block.

    The call can be completely disabled by setting [`Config::ReleaseDelay`] to `None`. This cannot be called while safe-mode is entered and not until [`Config::ReleaseDelay`] blocks have passed since safe-mode was entered.

    Emits a [`Event::DepositReleased`] event on success. Errors with [`Error::Entered`] if the safe-mode is entered. Errors with [`Error::CannotReleaseYet`] if [`Config::ReleaseDelay`] block have not passed since safe-mode was entered. Errors with [`Error::NoDeposit`] if the payee has no reserved currency at the block specified.


## `scheduler` {#pallet-scheduler}

### `cancel(when: u32, index: u32)`

- **interface**: `api.tx.scheduler.cancel`
- **summary**: Cancel an anonymously scheduled task.

### `cancelNamed(id: TaskName)`

- **interface**: `api.tx.scheduler.cancelNamed`
- **summary**: Cancel a named scheduled task.

### `cancelRetry(task: TaskAddress<BlockNumberFor<T>>)`

- **interface**: `api.tx.scheduler.cancelRetry`
- **summary**: Removes the retry configuration of a task.

### `cancelRetryNamed(id: TaskName)`

- **interface**: `api.tx.scheduler.cancelRetryNamed`
- **summary**: Cancel the retry configuration of a named task.

### `schedule(when: u32, maybe_periodic: Option<schedule::Period<BlockNumberFor<T>>>, priority: schedule::Priority, call: Box<RuntimeCall>)`

- **interface**: `api.tx.scheduler.schedule`
- **summary**: Anonymously schedule a task.

### `scheduleAfter(after: u32, maybe_periodic: Option<schedule::Period<BlockNumberFor<T>>>, priority: schedule::Priority, call: Box<RuntimeCall>)`

- **interface**: `api.tx.scheduler.scheduleAfter`
- **summary**: Anonymously schedule a task after a delay.

### `scheduleNamed(id: TaskName, when: u32, maybe_periodic: Option<schedule::Period<BlockNumberFor<T>>>, priority: schedule::Priority, call: Box<RuntimeCall>)`

- **interface**: `api.tx.scheduler.scheduleNamed`
- **summary**: Schedule a named task.

### `scheduleNamedAfter(id: TaskName, after: u32, maybe_periodic: Option<schedule::Period<BlockNumberFor<T>>>, priority: schedule::Priority, call: Box<RuntimeCall>)`

- **interface**: `api.tx.scheduler.scheduleNamedAfter`
- **summary**: Schedule a named task after a delay.

### `setRetry(task: TaskAddress<BlockNumberFor<T>>, retries: u8, period: u32)`

- **interface**: `api.tx.scheduler.setRetry`
- **summary**: Set a retry configuration for a task so that, in case its scheduled run fails, it will be retried after `period` blocks, for a total amount of `retries` retries or until it succeeds.

    Tasks which need to be scheduled for a retry are still subject to weight metering and agenda space, same as a regular task. If a periodic task fails, it will be scheduled normally while the task is retrying.

    Tasks scheduled as a result of a retry for a periodic task are unnamed, non-periodic clones of the original task. Their retry configuration will be derived from the original task's configuration, but will have a lower value for `remaining` than the original `total_retries`.

### `setRetryNamed(id: TaskName, retries: u8, period: u32)`

- **interface**: `api.tx.scheduler.setRetryNamed`
- **summary**: Set a retry configuration for a named task so that, in case its scheduled run fails, it will be retried after `period` blocks, for a total amount of `retries` retries or until it succeeds.

    Tasks which need to be scheduled for a retry are still subject to weight metering and agenda space, same as a regular task. If a periodic task fails, it will be scheduled normally while the task is retrying.

    Tasks scheduled as a result of a retry for a periodic task are unnamed, non-periodic clones of the original task. Their retry configuration will be derived from the original task's configuration, but will have a lower value for `remaining` than the original `total_retries`.


## `subtensorModule` {#pallet-subtensormodule}

### `addCollateral(netuid: NetUid, hotkey: AccountId, alpha: AlphaBalance, limit_price: TaoBalance)`

- **interface**: `api.tx.subtensorModule.addCollateral`
- **summary**: Locks additional miner collateral (in alpha) on the signer's own hotkey.

    Prefers free alpha already staked on that `(hotkey, coldkey)` position and only buys the shortfall with TAO. Used to top up registration collateral voluntarily — for example to meet a validator-published per-machine requirement on resource subnets. The lock is released back through earned emission exactly like registration collateral (it is the same lock), keeps the existing drain-ratio snapshot, and is credited against the collateral requirement on re-registration.

    **Arguments:**

    - `origin`: Signed by the coldkey that owns `hotkey`.
    - `netuid`: The subnet to lock collateral on.
    - `hotkey`: The miner hotkey the collateral attaches to.
    - `alpha`: Alpha of collateral to add. Fully covered by free
    stake when possible; otherwise the unpaid remainder is bought with TAO (that remainder must meet the staking minimum).
    - `limit_price`: Worst alpha price (RAO per alpha) accepted for any
    TAO→alpha buy of the shortfall. Fill-or-kill: the buy fails with `SlippageTooHigh` instead of executing above this price. Pass the current spot (or spot × (1 + tolerance)) — never the swap max.

    **Errors:**

    - `RegistrationNotPermittedOnRootSubnet`: `netuid` is the root network.
    - `SubnetNotExists`: The subnet does not exist.
    - `HotKeyAccountNotExists`: The hotkey account does not exist.
    - `NonAssociatedColdKey`: The signer does not own `hotkey`.
    - `AmountTooLow`: `alpha` is zero, or the buy remainder is below
    the minimum stake.
    - `NotEnoughBalanceToStake`: The coldkey cannot cover the buy remainder.
    - `SlippageTooHigh`: The shortfall buy would clear above `limit_price`.

    **Events:**

    Emits `CollateralLocked` on success.

### `addStake(hotkey: AccountId, netuid: NetUid, amount_staked: TaoBalance)`

- **interface**: `api.tx.subtensorModule.addStake`
- **summary**: Adds stake to a hotkey. The call is made from a coldkey account. This delegates stake to the hotkey.

    **Note:**

    The coldkey account may own the hotkey, in which case they are delegating to themselves.

    **Arguments:**

    - `origin`: The signature of the caller's coldkey.

    - `hotkey`: The associated hotkey account.

    - `netuid`: Subnetwork UID.

    - `amount_staked`: The amount of stake to be added to the hotkey staking account.

    **Events:**

    - `StakeAdded`: On the successfully adding stake to a global account.

    **Errors:**

    - `NotEnoughBalanceToStake`: Not enough balance on the coldkey to add onto the global account.

    - `NonAssociatedColdKey`: The calling coldkey is not associated with this hotkey.

    - `BalanceWithdrawalError`: Errors stemming from transaction pallet.

### `addStakeAndLock(hotkey: AccountId, netuid: NetUid, amount_staked: TaoBalance, limit_price: Option<TaoBalance>, allow_partial: bool)`

- **interface**: `api.tx.subtensorModule.addStakeAndLock`
- **summary**: Atomically stakes TAO onto `hotkey` on a non-root subnet (with optional price limit and partial fill) and locks 100% of the newly bought alpha under the existing conviction lock system, earning `FlowLockBonusBps` on the actual TAO swapped.

### `addStakeBurn(hotkey: AccountId, netuid: NetUid, amount: TaoBalance, limit: Option<TaoBalance>)`

- **interface**: `api.tx.subtensorModule.addStakeBurn`
- **summary**: The extrinsic is a combination of add_stake(add_stake_limit) and burn_alpha. We buy alpha token first and immediately burn the acquired amount of alpha (aka Subnet buyback).

### `addStakeLimit(hotkey: AccountId, netuid: NetUid, amount_staked: TaoBalance, limit_price: TaoBalance, allow_partial: bool)`

- **interface**: `api.tx.subtensorModule.addStakeLimit`
- **summary**: Adds stake to a hotkey on a subnet with a price limit. This extrinsic allows to specify the limit price for alpha token at which or better (lower) the staking should execute.

    In case if slippage occurs and the price shall move beyond the limit price, the staking order may execute only partially or not execute at all.

    **Arguments:**

    - `origin`: The signature of the caller's coldkey.

    - `hotkey`: The associated hotkey account.

    - `netuid`: Subnetwork UID.

    - `amount_staked`: The amount of stake to be added to the hotkey staking account.

    - `limit_price`: The limit price expressed in units of RAO per one Alpha.

    - `allow_partial`: Allows partial execution of the amount. If set to false, this becomes
    fill or kill type of order.

    **Events:**

    - `StakeAdded`: On the successfully adding stake to a global account.

    **Errors:**

    - `NotEnoughBalanceToStake`: Not enough balance on the coldkey to add onto the global account.

    - `NonAssociatedColdKey`: The calling coldkey is not associated with this hotkey.

    - `BalanceWithdrawalError`: Errors stemming from transaction pallet.

### `allowColdkeySwapFrom(source_coldkey: Option<T::AccountId>)`

- **interface**: `api.tx.subtensorModule.allowColdkeySwapFrom`
- **summary**: Grants or revokes one-shot permission for `source_coldkey` to merge into the caller via `swap_coldkey`. Required only when the destination already exists on chain; fresh unused destinations still accept `swap_coldkey` in a single call.

### `announceColdkeySwap(new_coldkey_hash: H256)`

- **interface**: `api.tx.subtensorModule.announceColdkeySwap`
- **summary**: Announced coldkey swaps are closed to new announcements.

    **Note:**

    This function is deprecated; please migrate to `swap_coldkey`. Announcements made before it closed can still be executed, disputed or cleared.

### `announceColdkeySwapV2(new_coldkey: AccountId)`

- **interface**: `api.tx.subtensorModule.announceColdkeySwapV2`
- **summary**: Announced coldkey swaps are closed to new announcements.

    **Note:**

    This function is deprecated; please migrate to `swap_coldkey`. Announcements made before it closed can still be executed, disputed or cleared.

### `associateEvmKey(netuid: NetUid, evm_key: H160, block_number: u64, signature: Signature)`

- **interface**: `api.tx.subtensorModule.associateEvmKey`
- **summary**: Attempts to associate a hotkey with an EVM key.

    The signature will be checked to see if the recovered public key matches the `evm_key` provided.

    The EVM key is expected to sign the message according to this formula to produce the signature: ```text keccak_256(hotkey ++ keccak_256(block_number)) ```

    **Arguments:**

    - `origin`: The origin of the transaction, which must be signed by the `hotkey`.
    - `netuid`: The netuid that the `hotkey` belongs to.
    - `evm_key`: The EVM key to associate with the `hotkey`.
    - `block_number`: The block number used in the `signature`.
    - `signature`: A signed message by the `evm_key` containing the `hotkey` and the hashed `block_number`.

    **Errors:**

    - `BadOrigin`: The transaction is not signed.
    - `SubnetNotExists`: The subnet identified by `netuid` does not exist.
    - `NonAssociatedColdKey`: The hotkey is not associated with a coldkey.
    - `HotKeyNotRegisteredInSubNet`: The hotkey is not registered on the subnet identified by `netuid`.
    - `EvmKeyAssociateRateLimitExceeded`: The association rate limit has not elapsed since the last association.
    - `InvalidIdentity`: The public key cannot be recovered from the signature.
    - `UnableToRecoverPublicKey`: The recovered public key cannot be parsed.
    - `InvalidRecoveredPublicKey`: The EVM key recovered from the signature does not match the given `evm_key`.
    - `EvmKeyAssociationLimitExceeded`: The EVM key is already associated with the maximum number of UIDs.

    **Events:**

    May emit a `EvmKeyAssociated` event on success

### `associatePqEvmKey(netuid: NetUid, hotkey: AccountId, evm_key: H160)`

- **interface**: `api.tx.subtensorModule.associatePqEvmKey`
- **summary**: Associate a migrated H160 with its registered validator hotkey. The hotkey and the H160's mapped account must approve a two-of-two multisig. A shared hotkey and mapped account may sign directly.

### `batchCommitWeights(netuids: Vec<Compact<NetUid>>, commit_hashes: Vec<H256>)`

- **interface**: `api.tx.subtensorModule.batchCommitWeights`
- **summary**: Allows a hotkey to commit weight hashes for multiple netuids as a batch.

    **Arguments:**

    - `origin`: The caller, a hotkey who wishes to set their weights.

    - `netuids`: The network uids we are setting these weights on.

    - `commit_hashes`: The commit hashes to commit.

    **Events:**

    - `WeightsSet`: On successfully setting the weights on chain.
    - `BatchWeightsCompleted`: On success of the batch.
    - `BatchCompletedWithErrors`: On failure of any of the weights in the batch.
    - `BatchWeightItemFailed`: On failure for each failed item in the batch.

### `batchRevealWeights(netuid: NetUid, uids_list: Vec<Vec<u16>>, values_list: Vec<Vec<u16>>, salts_list: Vec<Vec<u16>>, version_keys: Vec<u64>)`

- **interface**: `api.tx.subtensorModule.batchRevealWeights`
- **summary**: The implementation for batch revealing committed weights.

    **Arguments:**

    - `origin`: The signature of the revealing hotkey.

    - `netuid`: The u16 network identifier.

    - `uids_list`: A list of uids for each set of weights being revealed.

    - `values_list`: A list of values for each set of weights being revealed.

    - `salts_list`: A list of salts used to generate the commit hashes.

    - `version_keys`: A list of network version keys.

    **Errors:**

    - `CommitRevealDisabled`: Attempting to reveal weights when the commit-reveal mechanism is disabled.

    - `NoWeightsCommitFound`: Attempting to reveal weights without an existing commit.

    - `ExpiredWeightCommit`: Attempting to reveal a weight commit that has expired.

    - `RevealTooEarly`: Attempting to reveal weights outside the valid reveal period.

    - `InvalidRevealCommitHashNotMatch`: The revealed hash does not match any committed hash.

    - `InvalidInputLengths`: The input vectors are of mismatched lengths.

### `batchSetWeights(netuids: Vec<Compact<NetUid>>, weights: Vec<Vec<(Compact<u16>, Compact<u16>)>>, version_keys: Vec<Compact<u64>>)`

- **interface**: `api.tx.subtensorModule.batchSetWeights`
- **summary**: Allows a hotkey to set weights for multiple netuids as a batch.

    **Arguments:**

    - `origin`: The caller, a hotkey who wishes to set their weights.

    - `netuids`: The network uids we are setting these weights on.

    - `weights`: The weights to set for each network. [(uid, weight), ...].

    - `version_keys`: The network version keys to check if the validator is up to date.

    **Events:**

    - `WeightsSet`: On successfully setting the weights on chain.
    - `BatchWeightsCompleted`: On success of the batch.
    - `BatchCompletedWithErrors`: On failure of any of the weights in the batch.
    - `BatchWeightItemFailed`: On failure for each failed item in the batch.

### `burnAlpha(hotkey: AccountId, amount: AlphaBalance, netuid: NetUid)`

- **interface**: `api.tx.subtensorModule.burnAlpha`
- **summary**: Burns alpha from a cold/hot key pair without reducing `AlphaOut`

    **Arguments:**

    - `origin`: The origin of the call (must be signed by the coldkey)
    - `hotkey`: The hotkey account
    - `amount`: The amount of alpha to burn
    - `netuid`: The subnet ID

    **Events:**

    Emits a `TokensBurned` event on success.

### `burnedRegister(netuid: NetUid, hotkey: AccountId)`

- **interface**: `api.tx.subtensorModule.burnedRegister`
- **summary**: User register a new subnetwork via burning token

### `claimRoot(subnets: BTreeSet<NetUid>)`

- **interface**: `api.tx.subtensorModule.claimRoot`
- **summary**: Claims the root emissions for a coldkey across every validator it root-stakes to.

    Redemption is fund-level: for each validator, the staker's accrued entitlement is paid as their pro-rata fraction of the basket's full-liquidation NAV and staked on root. The corresponding alpha fraction is sold; any concavity surplus over the NAV-priced entitlement remains in the basket as root TAO for the other holders. The `subnets` argument is retained for call-data compatibility with pre-basket clients; it is ignored — baskets have no per-subnet claim selection.

    Prefer [`Pallet::claim_root_with_hotkey`] to claim a single validator.

    Dust rows are not sold (see [`Pallet::claim_root_with_hotkey`]); the claimant's slice of them stays in the fund. A claim that is admitted and then fails is charged the work it did, not the declared envelope; a claim refused at admission keeps the envelope.

    **Arguments:**

    - `origin`: The signature of the caller's coldkey.
    - `subnets`: Ignored. Kept so old clients' encoded call data still decodes.

    **Events:**

    - `RootClaimed`: On successfully claiming the root emissions for a coldkey.
    - `BasketClaimDustSkipped`: Per fund whose dust rows were left unsold.

    **Errors:**

    - `RootClaimTooHeavy`: More hotkeys or fund rows than one claim may walk.

### `claimRootWithHotkey(hotkey: AccountId)`

- **interface**: `api.tx.subtensorModule.claimRootWithHotkey`
- **summary**: Claims the root emissions for a coldkey on one validator hotkey.

    Redemption is fund-level for that validator: the staker's accrued entitlement is paid as their pro-rata fraction of the basket's full-liquidation NAV and staked on root. The corresponding alpha fraction is sold; any concavity surplus over the NAV-priced entitlement remains in the basket as root TAO for the other holders. Other validators' accrued yield is left untouched.

    Dust rows are not sold: a fund row worth less than `min(BasketClaimRowDustCapTao, BasketClaimRowDustBps × anchored NAV)`, or one whose slice for this claimant is worth less than `BasketClaimSliceDustTao`, is skipped when that slice is also worth at most `BasketClaimForfeitCapTao` (all at the anchored mark, which decides dust only). The claim burns the full entitlement, so the claimant's slice of a skipped row — never more than the cap at the anchored mark — is left to the remaining holders (`BasketClaimDustSkipped` reports it). A claim that is admitted and then fails is charged the work it did, not the declared envelope; a claim refused at admission keeps the envelope.

    The declared weight follows the fund: it is sized from the validator's stored basket rows and queued dividend credits ([`Pallet::root_claim_hotkey_declared_weight_for`]), up to a fund of [`crate::MAX_ROOT_CLAIM_HOTKEY_WORK`] claim units. A batch or proxy computes it before any inner call runs, so a claim is refused when a `swap_basket` buy or a hotkey swap gave the same fund a new row earlier in the same transaction. Send that claim in a later transaction.

    **Arguments:**

    - `origin`: The signature of the caller's coldkey.
    - `hotkey`: The validator whose basket entitlement to redeem.

    **Events:**

    - `RootClaimed`: On successfully claiming the root emissions for this coldkey+hotkey.
    - `BasketClaimDustSkipped`: When the claim left dust rows unsold.

    **Errors:**

    - `RootClaimTooHeavy`: The fund has more rows (stored, or to be opened by queued
    credits) than one claim may walk, or it got a new row from a trade or a hotkey swap earlier in the same transaction.

### `clearColdkeySwapAnnouncement()`

- **interface**: `api.tx.subtensorModule.clearColdkeySwapAnnouncement`
- **summary**: Clears a coldkey swap announcement after the reannouncement delay if it has not been disputed.

    The `ColdkeySwapCleared` event is emitted on successful clear.

### `closeGammaDeposit(hotkey: AccountId, netuid: NetUid)`

- **interface**: `api.tx.subtensorModule.closeGammaDeposit`
- **summary**: Closes the signer's empty gamma deposit at `hotkey`, releasing the hotkey.

### `commitCrv3MechanismWeights(netuid: NetUid, mecid: MechId, commit: BoundedVec<u8, ConstU32<MAX_CRV3_COMMIT_SIZE_BYTES>>, reveal_round: u64)`

- **interface**: `api.tx.subtensorModule.commitCrv3MechanismWeights`
- **summary**: Used to commit encrypted commit-reveal v3 weight values to later be revealed for mechanisms.

    **Arguments:**

    - `origin`: The committing hotkey.

    - `netuid`: The u16 network identifier.

    - `mecid`: The u8 mechanism identifier.

    - `commit`: The encrypted compressed commit.
    The steps for this are:
    1. Instantiate [`WeightsTlockPayload`]
    2. Serialize it using the `parity_scale_codec::Encode` trait
    3. Encrypt it following the steps (here)[https://github.com/ideal-lab5/tle/blob/f8e6019f0fb02c380ebfa6b30efb61786dede07b/timelock/src/tlock.rs#L283-L336]
    to produce a [`TLECiphertext<TinyBLS381>`] type.
    4. Serialize and compress using the `ark-serialize` `CanonicalSerialize` trait.

    - `reveal_round`: The drand reveal round which will be avaliable during epoch `n+1` from the current
    epoch.

    **Errors:**

    - `CommitRevealV3Disabled`: Attempting to commit when the commit-reveal mechanism is disabled.

    - `TooManyUnrevealedCommits`: Attempting to commit when the user has more than the allowed limit of unrevealed commits.

### `commitMechanismWeights(netuid: NetUid, mecid: MechId, commit_hash: H256)`

- **interface**: `api.tx.subtensorModule.commitMechanismWeights`
- **summary**: Used to commit a hash of your weight values to later be revealed for mechanisms.

    **Arguments:**

    - `origin`: The signature of the committing hotkey.

    - `netuid`: The u16 network identifier.

    - `mecid`: The u8 mechanism identifier.

    - `commit_hash`: The hash representing the committed weights.

    **Errors:**

    - `CommitRevealDisabled`: Attempting to commit when the commit-reveal mechanism is disabled.

    - `TooManyUnrevealedCommits`: Attempting to commit when the user has more than the allowed limit of unrevealed commits.

### `commitMechanismWeightsFor(netuid: NetUid, mecid: MechId, hotkey: AccountId, commit_hash: H256)`

- **interface**: `api.tx.subtensorModule.commitMechanismWeightsFor`
- **summary**: Commits a weight hash for the validator through its mechanism delegate.

### `commitTimelockedMechanismWeights(netuid: NetUid, mecid: MechId, commit: BoundedVec<u8, ConstU32<MAX_CRV3_COMMIT_SIZE_BYTES>>, reveal_round: u64, commit_reveal_version: u16)`

- **interface**: `api.tx.subtensorModule.commitTimelockedMechanismWeights`
- **summary**: Used to commit timelock encrypted commit-reveal weight values to later be revealed for a mechanism.

    **Arguments:**

    - `origin`: The committing hotkey.

    - `netuid`: The u16 network identifier.

    - `mecid`: The u8 mechanism identifier.

    - `commit`: The encrypted compressed commit.
    The steps for this are:
    1. Instantiate [`WeightsTlockPayload`]
    2. Serialize it using the `parity_scale_codec::Encode` trait
    3. Encrypt it following the steps (here)[https://github.com/ideal-lab5/tle/blob/f8e6019f0fb02c380ebfa6b30efb61786dede07b/timelock/src/tlock.rs#L283-L336]
    to produce a [`TLECiphertext<TinyBLS381>`] type.
    4. Serialize and compress using the `ark-serialize` `CanonicalSerialize` trait.

    - `reveal_round`: The drand reveal round which will be avaliable during epoch `n+1` from the current
    epoch.

    - `commit_reveal_version`: The client (bittensor-drand) version.

### `commitTimelockedMechanismWeightsFor(netuid: NetUid, mecid: MechId, hotkey: AccountId, commit: BoundedVec<u8, ConstU32<MAX_CRV3_COMMIT_SIZE_BYTES>>, reveal_round: u64, commit_reveal_version: u16)`

- **interface**: `api.tx.subtensorModule.commitTimelockedMechanismWeightsFor`
- **summary**: Commits timelocked weights for a validator through its mechanism delegate.

### `commitTimelockedWeights(netuid: NetUid, commit: BoundedVec<u8, ConstU32<MAX_CRV3_COMMIT_SIZE_BYTES>>, reveal_round: u64, commit_reveal_version: u16)`

- **interface**: `api.tx.subtensorModule.commitTimelockedWeights`
- **summary**: Used to commit timelock encrypted commit-reveal weight values to later be revealed.

    **Arguments:**

    - `origin`: The committing hotkey.

    - `netuid`: The u16 network identifier.

    - `commit`: The encrypted compressed commit.
    The steps for this are:
    1. Instantiate [`WeightsTlockPayload`]
    2. Serialize it using the `parity_scale_codec::Encode` trait
    3. Encrypt it following the steps (here)[https://github.com/ideal-lab5/tle/blob/f8e6019f0fb02c380ebfa6b30efb61786dede07b/timelock/src/tlock.rs#L283-L336]
    to produce a [`TLECiphertext<TinyBLS381>`] type.
    4. Serialize and compress using the `ark-serialize` `CanonicalSerialize` trait.

    - `reveal_round`: The drand reveal round which will be avaliable during epoch `n+1` from the current
    epoch.

    - `commit_reveal_version`: The client (bittensor-drand) version.

### `commitWeights(netuid: NetUid, commit_hash: H256)`

- **interface**: `api.tx.subtensorModule.commitWeights`
- **summary**: Used to commit a hash of your weight values to later be revealed.

    **Arguments:**

    - `origin`: The signature of the committing hotkey.

    - `netuid`: The u16 network identifier.

    - `commit_hash`: The hash representing the committed weights.

    **Errors:**

    - `CommitRevealDisabled`: Attempting to commit when the commit-reveal mechanism is disabled.

    - `TooManyUnrevealedCommits`: Attempting to commit when the user has more than the allowed limit of unrevealed commits.

### `decreaseTake(hotkey: AccountId, take: PerU16)`

- **interface**: `api.tx.subtensorModule.decreaseTake`
- **summary**: Allows delegates to decrease its take value.

    **Arguments:**

    - `origin`: The signature of the caller's coldkey.

    - `hotkey`: The hotkey we are delegating (must be owned by the coldkey).

    - `netuid`: Subnet ID to decrease take for.

    - `take`: The new stake proportion that this hotkey takes from delegations.
    The new value can be between 0 and 11_796 parts and should be strictly lower than the previous value. If T is the new value (rational number), the the parameter is calculated as [65535 * T]. For example, 1% would be [0.01 * 65535] = [655.35] = 655

    **Events:**

    - `TakeDecreased`: On successfully setting a decreased take for this hotkey.

    **Errors:**

    - `NotRegistered`: The hotkey we are delegating is not registered on the network.

    - `NonAssociatedColdKey`: The hotkey we are delegating is not owned by the calling coldkey.

    - `DelegateTakeTooLow`: The delegate is setting a take which is not lower than the previous.

### `depositGamma(hotkey: AccountId, netuid: NetUid, amount: GammaBalance, daily_spend_cap: Option<GammaBalance>)`

- **interface**: `api.tx.subtensorModule.depositGamma`
- **summary**: Moves up to `amount` gamma from the signer's balance on `netuid` to its deposit at `hotkey`, which must have `daily_spend_cap` when it is given, or opens with it, `None` being no cap. The amount is the whole balance, or at least 0.1 gamma leaving at least as much.

### `disableVotingPowerTracking(netuid: NetUid)`

- **interface**: `api.tx.subtensorModule.disableVotingPowerTracking`
- **summary**: Schedules disabling of voting power tracking for a subnet.

    This function can be called by the subnet owner or root. Voting power tracking will continue for 14 days (grace period) after this call, then automatically disable and clear all VotingPower entries for the subnet.

    **Arguments:**

    - `origin`: The origin of the call, must be subnet owner or root.
    - `netuid`: The subnet to schedule disabling voting power tracking for.

    **Errors:**

    - `SubnetNotExist`: If the subnet does not exist.
    - `NotSubnetOwner`: If the caller is not the subnet owner or root.
    - `VotingPowerTrackingNotEnabled`: If voting power tracking is not enabled.

### `disassociateHotkey(hotkey: AccountId)`

- **interface**: `api.tx.subtensorModule.disassociateHotkey`
- **summary**: Releases a hotkey the signer owns so any coldkey can associate it. The reverse of `try_associate_hotkey`, refused while anything still refers to the hotkey: stake, a registration, children, take, a root fund or claim, an auto-stake route, swap lineage, voting power, a lease payout, a gamma deposit, a service, collateral or a lock.

### `disputeColdkeySwap()`

- **interface**: `api.tx.subtensorModule.disputeColdkeySwap`
- **summary**: Dispute a coldkey swap.

    This will prevent any further actions on the coldkey swap until triumvirate step in to resolve the issue.

    - `coldkey`: The coldkey to dispute the swap for.

### `dissolveNetwork(coldkey: AccountId, netuid: NetUid)`

- **interface**: `api.tx.subtensorModule.dissolveNetwork`
- **summary**: Remove a user's subnetwork The caller must be the owner of the network

### `enableVotingPowerTracking(netuid: NetUid)`

- **interface**: `api.tx.subtensorModule.enableVotingPowerTracking`
- **summary**: Enables voting power tracking for a subnet.

    This function can be called by the subnet owner or root. When enabled, voting power EMA is updated every epoch for all validators. Voting power starts at 0 and increases over epochs.

    **Arguments:**

    - `origin`: The origin of the call, must be subnet owner or root.
    - `netuid`: The subnet to enable voting power tracking for.

    **Errors:**

    - `SubnetNotExist`: If the subnet does not exist.
    - `NotSubnetOwner`: If the caller is not the subnet owner or root.

### `feedTaoUsdPrice(price: u64)`

- **interface**: `api.tx.subtensorModule.feedTaoUsdPrice`
- **summary**: Feeds the TAO/USD price in gamma units (10^9 per US dollar) per TAO, at most once per block. Signed by the oracle, which pays no fee when the feed succeeds.

### `increaseTake(hotkey: AccountId, take: PerU16)`

- **interface**: `api.tx.subtensorModule.increaseTake`
- **summary**: Allows delegates to increase its take value. This call is rate-limited.

    **Arguments:**

    - `origin`: The signature of the caller's coldkey.

    - `hotkey`: The hotkey we are delegating (must be owned by the coldkey).

    - `take`: The new stake proportion that this hotkey takes from delegations.
    The new value can be between 0 and 11_796 parts and should be strictly greater than the previous value. T is the new value (rational number), the the parameter is calculated as [65535 * T]. For example, 1% would be [0.01 * 65535] = [655.35] = 655

    **Events:**

    - `TakeIncreased`: On successfully setting a increased take for this hotkey.

    **Errors:**

    - `NotRegistered`: The hotkey we are delegating is not registered on the network.

    - `NonAssociatedColdKey`: The hotkey we are delegating is not owned by the calling coldkey.

    - `DelegateTakeTooHigh`: The delegate is setting a take which is not greater than the previous.

### `lockStake(hotkey: AccountId, netuid: NetUid, amount: AlphaBalance)`

- **interface**: `api.tx.subtensorModule.lockStake`
- **summary**: Locks stake on a subnet to a specific hotkey, building conviction over time.

    If no lock exists for (coldkey, subnet), a new one is created. If a lock exists, the destination hotkey must match the existing lock's hotkey. Top-up adds to the locked amount after rolling the lock state forward.

    **Arguments:**

    - `origin`: Must be signed by the coldkey.
    - `hotkey`: The hotkey to lock stake to.
    - `netuid`: The subnet on which to lock.
    - `amount`: The alpha amount to lock.

### `mintGamma(hotkey: AccountId, netuid: NetUid, amount: TaoBalance, min_amount_out: GammaBalance, daily_spend_cap: Option<GammaBalance>)`

- **interface**: `api.tx.subtensorModule.mintGamma`
- **summary**: Buys alpha on `netuid` with `amount` TAO, burns it, and credits its gamma to the signer's deposit at `hotkey`, which must have `daily_spend_cap` when it is given, or opens with it, `None` being no cap. Fails below `min_amount_out` gamma.

### `mintGammaWithStake(origin_hotkey: AccountId, destination_hotkey: AccountId, netuid: NetUid, alpha_amount: AlphaBalance, min_amount_out: GammaBalance, daily_spend_cap: Option<GammaBalance>)`

- **interface**: `api.tx.subtensorModule.mintGammaWithStake`
- **summary**: Burns up to `alpha_amount` of the signer's stake on `origin_hotkey`, as `burn_alpha` does, and credits its gamma to the signer's deposit at `destination_hotkey`, which must have `daily_spend_cap` when it is given, or opens with it, `None` being no cap. Fails below `min_amount_out` gamma.

### `moveGamma(origin_hotkey: AccountId, destination_hotkey: AccountId, netuid: NetUid, amount: GammaBalance)`

- **interface**: `api.tx.subtensorModule.moveGamma`
- **summary**: Moves up to `amount` gamma from the signer's deposit at `origin_hotkey` to `destination_hotkey`: the whole balance, or at least 0.1 gamma leaving at least as much. A move that empties the origin closes it. A destination that has a deposit must have a daily spend cap no looser than the origin's.

### `moveLock(destination_hotkey: AccountId, netuid: NetUid)`

- **interface**: `api.tx.subtensorModule.moveLock`
- **summary**: Moves an existing lock for a coldkey on a subnet from one hotkey to another.

    The lock is rolled forward to the current block before switching the associated hotkey, preserving the decayed locked mass. The conviction is reset to zero.

    **Arguments:**

    - `origin`: Must be signed by the coldkey that owns the lock.
    - `destination_hotkey`: The hotkey the lock should target after the move.
    - `netuid`: The subnet on which the lock exists.

    **Errors:**

    - `Error::<T>::NoExistingLock`: If no lock exists for the given coldkey and subnet.

### `moveStake(origin_hotkey: AccountId, destination_hotkey: AccountId, origin_netuid: NetUid, destination_netuid: NetUid, alpha_amount: AlphaBalance)`

- **interface**: `api.tx.subtensorModule.moveStake`
- **summary**: The implementation for the extrinsic move_stake: Moves specified amount of stake from a hotkey to another across subnets.

    **Arguments:**

    - `origin`: The signature of the caller's coldkey.

    - `origin_hotkey`: The hotkey account to move stake from.

    - `destination_hotkey`: The hotkey account to move stake to.

    - `origin_netuid`: The subnet ID to move stake from.

    - `destination_netuid`: The subnet ID to move stake to.

    - `alpha_amount`: The alpha stake amount to move. `AlphaBalance::MAX`
    means the live origin position at execution (so a preceding `claim_root_with_hotkey` in the same batch is included).

### `moveStakeLimit(origin_hotkey: AccountId, destination_hotkey: AccountId, origin_netuid: NetUid, destination_netuid: NetUid, alpha_amount: AlphaBalance, limit_price: TaoBalance, allow_partial: bool)`

- **interface**: `api.tx.subtensorModule.moveStakeLimit`
- **summary**: Moves stake from one hotkey to another and, when the subnets differ, protects the swap with a relative price limit.

    `limit_price` is the minimum acceptable destination-alpha per origin-alpha ratio, scaled by 1e9. When `allow_partial` is false the call is fill-or-kill; otherwise it moves only the amount executable before the limit is crossed. `alpha_amount` of `AlphaBalance::MAX` means the live origin position at execution.

### `powRegister(netuid: NetUid, work_block: u64, nonce: u64, work: [u8; 32], hotkey: AccountId)`

- **interface**: `api.tx.subtensorModule.powRegister`
- **summary**: Register by owner-enabled PoW, without TAO burn, collateral purchase, or transaction fee. The signing coldkey is bound into the proof. Transaction validation verifies the proof before pool admission.

### `recycleAlpha(hotkey: AccountId, amount: AlphaBalance, netuid: NetUid)`

- **interface**: `api.tx.subtensorModule.recycleAlpha`
- **summary**: Recycles alpha from a cold/hot key pair, reducing AlphaOut on a subnet

    **Arguments:**

    - `origin`: The origin of the call (must be signed by the coldkey)
    - `hotkey`: The hotkey account
    - `amount`: The amount of alpha to recycle
    - `netuid`: The subnet ID

    **Events:**

    Emits a `TokensRecycled` event on success.

### `redeemBasket(hotkey: AccountId, shares: Option<u64>, min_tao_out: TaoBalance)`

- **interface**: `api.tx.subtensorModule.redeemBasket`
- **summary**: Redeems `shares` (or all owed shares when `None`) of a validator's beta basket directly to the caller's free TAO balance, leaving root stake, the root withdrawal hold, and separately owed deferred dividends untouched.

### `register(netuid: NetUid, block_number: u64, nonce: u64, work: Vec<u8>, hotkey: AccountId, coldkey: AccountId)`

- **interface**: `api.tx.subtensorModule.register`
- **summary**: Registers a new neuron to the subnetwork.

    **Arguments:**

    - `origin`: The signature of the calling hotkey.

    - `netuid`: The u16 network identifier.

    - `block_number`: Block hash used to prove work done.

    - `nonce`: Positive integer nonce used in POW.

    - `work`: Vector encoded bytes representing work done.

    - `hotkey`: Hotkey to be registered to the network.

    - `coldkey`: Associated coldkey account.

    **Events:**

    - `NeuronRegistered`: On successfully registering a uid to a neuron slot on a subnetwork.

    **Errors:**

    - `MechanismDoesNotExist`: Attempting to register to a non existent network.

    - `TooManyRegistrationsThisBlock`: This registration exceeds the total allowed on this network this block.

    - `HotKeyAlreadyRegisteredInSubNet`: The hotkey is already registered on this network.

    - `InvalidWorkBlock`: The work has been performed on a stale, future, or non existent block.

    - `InvalidDifficulty`: The work does not match the difficulty.

    - `InvalidSeal`: The seal is incorrect.

### `registerLeasedNetwork(emissions_share: Percent, end_block: Option<BlockNumberFor<T>>)`

- **interface**: `api.tx.subtensorModule.registerLeasedNetwork`
- **summary**: Register a new leased network.

    The crowdloan's contributions are used to compute the share of the emissions that the contributors will receive as dividends.

    The leftover cap is refunded to the contributors and the beneficiary.

    **Arguments:**

    - `origin`: The signature of the caller's coldkey.

    - `emissions_share`: The share of the emissions that the contributors will receive as dividends.

    - `end_block`: The block at which the lease will end. If not defined, the lease is perpetual.

### `registerLimit(netuid: NetUid, hotkey: AccountId, limit_price: u64)`

- **interface**: `api.tx.subtensorModule.registerLimit`
- **summary**: User register a new subnetwork via burning token, but only if the on-chain burn price for this block is \<= `limit_price`.

    `limit_price` is expressed in the same TaoCurrency/u64 units as `Burn`.

### `registerNetwork(hotkey: AccountId)`

- **interface**: `api.tx.subtensorModule.registerNetwork`
- **summary**: User register a new subnetwork

### `registerNetworkWithIdentity(hotkey: AccountId, identity: Option<SubnetIdentityOfV3>)`

- **interface**: `api.tx.subtensorModule.registerNetworkWithIdentity`
- **summary**: User register a new subnetwork

### `releaseOwnColdkeySwapDestinationReservation()`

- **interface**: `api.tx.subtensorModule.releaseOwnColdkeySwapDestinationReservation`
- **summary**: Destination-authorized release of a coldkey-swap destination reservation.

    V2 announce takes the destination in cleartext and exclusively reserves it. The reserved account can free that hold so a third party cannot squat someone else's coldkey indefinitely. Reservations also expire after `when + ColdkeySwapReannouncementDelay`.

### `removeStake(hotkey: AccountId, netuid: NetUid, amount_unstaked: AlphaBalance)`

- **interface**: `api.tx.subtensorModule.removeStake`
- **summary**: Remove stake from the staking account. The call must be made from the coldkey account attached to the neuron metadata. Only this key has permission to make staking and unstaking requests.

    **Arguments:**

    - `origin`: The signature of the caller's coldkey.

    - `hotkey`: The associated hotkey account.

    - `netuid`: Subnetwork UID.

    - `amount_unstaked`: The amount of stake to be added to the hotkey staking account.

    **Events:**

    - `StakeRemoved`: On the successfully removing stake from the hotkey account.

    **Errors:**

    - `NotRegistered`: Thrown if the account we are attempting to unstake from is non existent.

    - `NonAssociatedColdKey`: Thrown if the coldkey does not own the hotkey we are unstaking from.

    - `NotEnoughStakeToWithdraw`: Thrown if there is not enough stake on the hotkey to withdwraw this amount.

### `removeStakeFullLimit(hotkey: AccountId, netuid: NetUid, limit_price: Option<TaoBalance>)`

- **interface**: `api.tx.subtensorModule.removeStakeFullLimit`
- **summary**: Removes all stake from a hotkey on a subnet with a price limit. This extrinsic allows to specify the limit price for alpha token at which or better (higher) the staking should execute. Without limit_price it remove all the stake similar to `remove_stake` extrinsic

### `removeStakeLimit(hotkey: AccountId, netuid: NetUid, amount_unstaked: AlphaBalance, limit_price: TaoBalance, allow_partial: bool)`

- **interface**: `api.tx.subtensorModule.removeStakeLimit`
- **summary**: Removes stake from a hotkey on a subnet with a price limit. This extrinsic allows to specify the limit price for alpha token at which or better (higher) the staking should execute.

    In case if slippage occurs and the price shall move beyond the limit price, the staking order may execute only partially or not execute at all.

    **Arguments:**

    - `origin`: The signature of the caller's coldkey.

    - `hotkey`: The associated hotkey account.

    - `netuid`: Subnetwork UID.

    - `amount_unstaked`: The amount of stake to be added to the hotkey staking account.

    - `limit_price`: The limit price expressed in units of RAO per one Alpha.

    - `allow_partial`: Allows partial execution of the amount. If set to false, this becomes
    fill or kill type of order.

    **Events:**

    - `StakeRemoved`: On the successfully removing stake from the hotkey account.

    **Errors:**

    - `NotRegistered`: Thrown if the account we are attempting to unstake from is non existent.

    - `NonAssociatedColdKey`: Thrown if the coldkey does not own the hotkey we are unstaking from.

    - `NotEnoughStakeToWithdraw`: Thrown if there is not enough stake on the hotkey to withdwraw this amount.

### `resetColdkeySwap(coldkey: AccountId)`

- **interface**: `api.tx.subtensorModule.resetColdkeySwap`
- **summary**: Reset a coldkey swap by clearing the announcement and dispute status.

    The dispatch origin of this call must be root.

    - `coldkey`: The coldkey to reset the swap for.

### `resetColdkeySwapKeepLocked(coldkey: AccountId)`

- **interface**: `api.tx.subtensorModule.resetColdkeySwapKeepLocked`
- **summary**: Reset a coldkey swap while retaining its recovery lock.

    Clears the announcement and active dispute. New announcements are closed, so the coldkey can only submit encrypted transactions and remove its own proxy announcements until a full reset. Uses the existing dispute entry with block zero.

    The dispatch origin of this call must be root.

    - `coldkey`: The coldkey to reset the swap for while keeping it locked.

### `revealMechanismWeights(netuid: NetUid, mecid: MechId, uids: Vec<u16>, values: Vec<u16>, salt: Vec<u16>, version_key: u64)`

- **interface**: `api.tx.subtensorModule.revealMechanismWeights`
- **summary**: Used to reveal the weights for a previously committed hash for mechanisms.

    **Arguments:**

    - `origin`: The signature of the revealing hotkey.

    - `netuid`: The u16 network identifier.

    - `mecid`: The u8 mechanism identifier.

    - `uids`: The uids for the weights being revealed.

    - `values`: The values of the weights being revealed.

    - `salt`: The salt used to generate the commit hash.

    - `version_key`: The network version key.

    **Errors:**

    - `CommitRevealDisabled`: Attempting to reveal weights when the commit-reveal mechanism is disabled.

    - `NoWeightsCommitFound`: Attempting to reveal weights without an existing commit.

    - `ExpiredWeightCommit`: Attempting to reveal a weight commit that has expired.

    - `RevealTooEarly`: Attempting to reveal weights outside the valid reveal period.

    - `InvalidRevealCommitHashNotMatch`: The revealed hash does not match any committed hash.

### `revealMechanismWeightsFor(netuid: NetUid, mecid: MechId, hotkey: AccountId, uids: Vec<u16>, values: Vec<u16>, salt: Vec<u16>, version_key: u64)`

- **interface**: `api.tx.subtensorModule.revealMechanismWeightsFor`
- **summary**: Reveals a validator's hash commit through its mechanism delegate.

### `revealWeights(netuid: NetUid, uids: Vec<u16>, values: Vec<u16>, salt: Vec<u16>, version_key: u64)`

- **interface**: `api.tx.subtensorModule.revealWeights`
- **summary**: Used to reveal the weights for a previously committed hash.

    **Arguments:**

    - `origin`: The signature of the revealing hotkey.

    - `netuid`: The u16 network identifier.

    - `uids`: The uids for the weights being revealed.

    - `values`: The values of the weights being revealed.

    - `salt`: The salt used to generate the commit hash.

    - `version_key`: The network version key.

    **Errors:**

    - `CommitRevealDisabled`: Attempting to reveal weights when the commit-reveal mechanism is disabled.

    - `NoWeightsCommitFound`: Attempting to reveal weights without an existing commit.

    - `ExpiredWeightCommit`: Attempting to reveal a weight commit that has expired.

    - `RevealTooEarly`: Attempting to reveal weights outside the valid reveal period.

    - `InvalidRevealCommitHashNotMatch`: The revealed hash does not match any committed hash.

### `rootDissolveNetwork(netuid: NetUid)`

- **interface**: `api.tx.subtensorModule.rootDissolveNetwork`
- **summary**: Remove a subnetwork The caller must be root

### `rootRegister(hotkey: AccountId)`

- **interface**: `api.tx.subtensorModule.rootRegister`
- **summary**: Register the hotkey to root network.

    Admission is burn-based: the coldkey pays the root burn price (demand-priced like subnet registration), recycled out of issuance. No prior stake is required. When the network is full, the lowest-staked non-immune member is pruned to make room.

    After a successful registration, the hotkey is auto-childkeyed to every existing subnet owner unless the validator opted out of auto parent delegation. Pruning a seat clears that validator's protocol auto-parent edges.

    Declared weight is `WeightInfo::root_register` plus the evicted hotkey's two possible pending-dividend flushes and a `TotalNetworks`-scaled `DbWeight` term for the per-subnet persist (and prune cleanup). Re-benchmark on reference hardware so the base measurement includes that work.

### `scheduleSwapColdkey(new_coldkey: AccountId)`

- **interface**: `api.tx.subtensorModule.scheduleSwapColdkey`
- **summary**: Schedules a coldkey swap operation to be executed at a future block.

    **Note:**

    This function is deprecated; please migrate to `swap_coldkey`.

### `serveAxon(netuid: NetUid, version: u32, ip: u128, port: u16, ip_type: u8, protocol: u8, placeholder1: u8, placeholder2: u8)`

- **interface**: `api.tx.subtensorModule.serveAxon`
- **summary**: Serves or updates axon /prometheus information for the neuron associated with the caller. If the caller is already registered the metadata is updated. If the caller is not registered this call throws NotRegistered.

    **Arguments:**

    - `origin`: The signature of the caller.

    - `netuid`: The u16 network identifier.

    - `version`: The bittensor version identifier.

    - `ip`: The endpoint ip information as a u128 encoded integer.

    - `port`: The endpoint port information as a u16 encoded integer.

    - `ip_type`: The endpoint ip version as a u8, 4 or 6.

    - `protocol`: UDP:1 or TCP:0.

    - `placeholder1`: Placeholder for further extra params.

    - `placeholder2`: Placeholder for further extra params.

    **Events:**

    - `AxonServed`: On successfully serving the axon info.

    **Errors:**

    - `MechanismDoesNotExist`: Attempting to set weights on a non-existent network.

    - `NotRegistered`: Attempting to set weights from a non registered account.

    - `InvalidIpType`: The ip type is not 4 or 6.

    - `InvalidIpAddress`: The numerically encoded ip address does not resolve to a proper ip.

    - `ServingRateLimitExceeded`: Attempting to set prometheus information withing the rate limit min.

### `serveAxonTls(netuid: NetUid, version: u32, ip: u128, port: u16, ip_type: u8, protocol: u8, placeholder1: u8, placeholder2: u8, certificate: Vec<u8>)`

- **interface**: `api.tx.subtensorModule.serveAxonTls`
- **summary**: Same as `serve_axon` but takes a certificate as an extra optional argument. Serves or updates axon /prometheus information for the neuron associated with the caller. If the caller is already registered the metadata is updated. If the caller is not registered this call throws NotRegistered.

    **Arguments:**

    - `origin`: The signature of the caller.

    - `netuid`: The u16 network identifier.

    - `version`: The bittensor version identifier.

    - `ip`: The endpoint ip information as a u128 encoded integer.

    - `port`: The endpoint port information as a u16 encoded integer.

    - `ip_type`: The endpoint ip version as a u8, 4 or 6.

    - `protocol`: UDP:1 or TCP:0.

    - `placeholder1`: Placeholder for further extra params.

    - `placeholder2`: Placeholder for further extra params.

    - `certificate`: TLS certificate for inter neuron communitation.

    **Events:**

    - `AxonServed`: On successfully serving the axon info.

    **Errors:**

    - `MechanismDoesNotExist`: Attempting to set weights on a non-existent network.

    - `NotRegistered`: Attempting to set weights from a non registered account.

    - `InvalidIpType`: The ip type is not 4 or 6.

    - `InvalidIpAddress`: The numerically encoded ip address does not resolve to a proper ip.

    - `ServingRateLimitExceeded`: Attempting to set prometheus information withing the rate limit min.

### `servePrometheus(netuid: NetUid, version: u32, ip: u128, port: u16, ip_type: u8)`

- **interface**: `api.tx.subtensorModule.servePrometheus`
- **summary**: Set prometheus information for the neuron.

    **Arguments:**

    - `origin`: The signature of the calling hotkey.

    - `netuid`: The u16 network identifier.

    - `version`: The bittensor version identifier.

    - `ip`: The prometheus ip information as a u128 encoded integer.

    - `port`: The prometheus port information as a u16 encoded integer.

    - `ip_type`: The ip type v4 or v6.

### `setActivityCutoffFactor(netuid: NetUid, factor_milli: u32)`

- **interface**: `api.tx.subtensorModule.setActivityCutoffFactor`
- **summary**: Deprecated compatibility entry point retained for call-index stability. This call charges a fee, returns success, and does not modify state. Use `AdminUtils::sudo_set_activity_cutoff_factor` to change the factor.

### `setAutoParentDelegationEnabled(hotkey: AccountId, enabled: bool)`

- **interface**: `api.tx.subtensorModule.setAutoParentDelegationEnabled`
- **summary**: Allows a root validator to toggle auto parent delegation. When enabled (the default), the validator is childkeyed to subnet owners on new subnet registration and on this validator's own root registration.

### `setChildkeyTake(hotkey: AccountId, netuid: NetUid, take: PerU16)`

- **interface**: `api.tx.subtensorModule.setChildkeyTake`
- **summary**: Sets the childkey take for a given hotkey.

    This function allows a coldkey to set the childkey take for a given hotkey. The childkey take determines the proportion of stake that the hotkey keeps for itself when distributing stake to its children.

    **Arguments:**

    - `origin`: The signature of the calling coldkey. Setting childkey take can only be done by the coldkey.

    - `hotkey`: The hotkey for which the childkey take will be set.

    - `take`: The new childkey take value. This is a ratio represented in parts per 65535,
    where 65535 represents 100%.

    **Events:**

    - `ChildkeyTakeSet`: On successfully setting the childkey take for a hotkey.

    **Errors:**

    - `NonAssociatedColdKey`: The coldkey does not own the hotkey.
    - `InvalidChildkeyTake`: The provided take value is invalid (greater than the maximum allowed take).
    - `TxChildkeyTakeRateLimitExceeded`: The rate limit for changing childkey take has been exceeded.

### `setChildren(hotkey: AccountId, netuid: NetUid, children: Vec<(u64, T::AccountId)>)`

- **interface**: `api.tx.subtensorModule.setChildren`
- **summary**: Set a single child for a given hotkey on a specified network.

    This function allows a coldkey to set a single child for a given hotkey on a specified network. The proportion of the hotkey's stake to be allocated to the child is also specified.

    **Arguments:**

    - `origin`: The signature of the calling coldkey. Setting a hotkey child can only be done by the coldkey.

    - `hotkey`: The hotkey which will be assigned the child.

    - `child`: The child which will be assigned to the hotkey.

    - `netuid`: The u16 network identifier where the childkey will exist.

    - `proportion`: Proportion of the hotkey's stake to be given to the child, the value must be u64 normalized.

    **Events:**

    - `ChildAddedSingular`: On successfully registering a child to a hotkey.

    **Errors:**

    - `MechanismDoesNotExist`: Attempting to register to a non-existent network.
    - `RegistrationNotPermittedOnRootSubnet`: Attempting to register a child on the root network.
    - `NonAssociatedColdKey`: The coldkey does not own the hotkey or the child is the same as the hotkey.
    - `HotKeyAccountNotExists`: The hotkey account does not exist.

    **Note:**

    1. **Signature Verification**: Ensures that the caller has signed the transaction, verifying the coldkey.
    2. **Root Network Check**: Ensures that the delegation is not on the root network, as child hotkeys are not valid on the root.
    3. **Network Existence Check**: Ensures that the specified network exists.
    4. **Ownership Verification**: Ensures that the coldkey owns the hotkey.
    5. **Hotkey Account Existence Check**: Ensures that the hotkey account already exists.
    6. **Child-Hotkey Distinction**: Ensures that the child is not the same as the hotkey.
    7. **Old Children Cleanup**: Removes the hotkey from the parent list of its old children.
    8. **New Children Assignment**: Assigns the new child to the hotkey and updates the parent list for the new child.

### `setColdkeyAutoStakeHotkey(netuid: NetUid, hotkey: AccountId)`

- **interface**: `api.tx.subtensorModule.setColdkeyAutoStakeHotkey`
- **summary**: Set the autostake destination hotkey for a coldkey.

    The caller selects a hotkey where all future rewards will be automatically staked.

    **Arguments:**

    - `origin`: The signature of the caller's coldkey.

    - `hotkey`: The hotkey account to designate as the autostake destination.

### `setGammaDepositDailySpendCap(hotkey: AccountId, netuid: NetUid, daily_spend_cap: Option<GammaBalance>)`

- **interface**: `api.tx.subtensorModule.setGammaDepositDailySpendCap`
- **summary**: Sets the daily spend cap of the signer's gamma deposit at `hotkey`; `None` removes it. A changed cap keeps what the deposit can spend now, up to the new cap.

### `setIdentity(name: Vec<u8>, url: Vec<u8>, github_repo: Vec<u8>, image: Vec<u8>, discord: Vec<u8>, description: Vec<u8>, additional: Vec<u8>)`

- **interface**: `api.tx.subtensorModule.setIdentity`
- **summary**: Set prometheus information for the neuron.

    **Arguments:**

    - `origin`: The signature of the calling hotkey.

    - `netuid`: The u16 network identifier.

    - `version`: The bittensor version identifier.

    - `ip`: The prometheus ip information as a u128 encoded integer.

    - `port`: The prometheus port information as a u16 encoded integer.

    - `ip_type`: The ip type v4 or v6.

### `setMechanismWeights(netuid: NetUid, mecid: MechId, dests: Vec<u16>, weights: Vec<u16>, version_key: u64)`

- **interface**: `api.tx.subtensorModule.setMechanismWeights`
- **summary**: Sets the caller weights for the incentive mechanism for mechanisms. The call can be made from the hotkey account so is potentially insecure, however, the damage of changing weights is minimal if caught early. This function includes all the checks that the passed weights meet the requirements. Stored weights are u16s max-upscaled by the pallet, so the largest non-zero supplied weight is stored as `u16::MAX`. The weights determine how inflation propagates outward from this peer.

    **Note:**

    Input weights are relative. They do not need to sum to a particular value before submission.

    **Arguments:**

    - `origin`: The caller, a hotkey who wishes to set their weights.

    - `netuid`: The network uid we are setting these weights on.

    - `mecid`: The u8 mechnism identifier.

    - `dests`: The edge endpoint for the weight, i.e. j for w_ij.

    - `weights`: Relative u16-encoded weights, max-upscaled by the pallet before storage.

    - `version_key`: The network version key to check if the validator is up to date.

    **Events:**

    - `WeightsSet`: On successfully setting the weights on chain.

    **Errors:**

    - `MechanismDoesNotExist`: Attempting to set weights on a non-existent network.

    - `NotRegistered`: Attempting to set weights from a non registered account.

    - `WeightVecNotEqualSize`: Attempting to set weights with uids not of same length.

    - `DuplicateUids`: Attempting to set weights with duplicate uids.

    - `UidsLengthExceedUidsInSubNet`: Attempting to set weights above the max allowed uids.

    - `UidVecContainInvalidOne`: Attempting to set weights with invalid uids.

    - `WeightVecLengthIsLow`: Attempting to set weights with fewer weights than min.

    - `MaxWeightExceeded`: Attempting to set weights with max value exceeding limit.

### `setMechanismWeightsFor(netuid: NetUid, mecid: MechId, hotkey: AccountId, dests: Vec<u16>, weights: Vec<u16>, version_key: u64)`

- **interface**: `api.tx.subtensorModule.setMechanismWeightsFor`
- **summary**: Sets weights as the validator's authorized delegate on this mechanism only.

### `setMechWeightDelegate(netuid: NetUid, mecid: MechId, delegate: Option<T::AccountId>)`

- **interface**: `api.tx.subtensorModule.setMechWeightDelegate`
- **summary**: Authorizes an account to set weights for this registered hotkey on one mechanism.

### `setMinCollateral(netuid: NetUid, hotkey: AccountId, min_locked: AlphaBalance)`

- **interface**: `api.tx.subtensorModule.setMinCollateral`
- **summary**: Sets the self-maintaining collateral floor for the signer's hotkey on a subnet.

    The drain never releases the lock below the floor, and while the lock is under it, earned emission is captured into the lock until the floor is met — so a miner tracking a validator-published collateral requirement does not need to keep re-locking drained funds. Zero clears the floor and restores pure drain behavior.

    **Arguments:**

    - `origin`: Signed by the coldkey that owns `hotkey`.
    - `netuid`: The subnet the floor applies to.
    - `hotkey`: The miner hotkey the floor applies to.
    - `min_locked`: The floor, in alpha; zero clears it.

    **Errors:**

    - `RegistrationNotPermittedOnRootSubnet`: `netuid` is the root network.
    - `SubnetNotExists`: The subnet does not exist.
    - `HotKeyAccountNotExists`: The hotkey account does not exist.
    - `NonAssociatedColdKey`: The signer does not own `hotkey`.

    **Events:**

    Emits `MinCollateralSet` on success.

### `setPendingChildkeyCooldown(cooldown: u64)`

- **interface**: `api.tx.subtensorModule.setPendingChildkeyCooldown`
- **summary**: Sets the pending childkey cooldown ceiling (in blocks). Root only.

    Scheduling delay is `min(cooldown, subnet tempo)`. Values at or above tempo (including the default 7_200) yield a one-tempo activation delay; smaller values shorten it (0 disables the delay, used in tests).

### `setPerpetualLock(netuid: NetUid, enabled: bool)`

- **interface**: `api.tx.subtensorModule.setPerpetualLock`
- **summary**: Sets or clears the caller's perpetual lock flag for a subnet.

    Locks decay by default. When enabled, the caller's individual lock does not unlock through locked-mass decay. Passing `false` returns the caller's lock to normal decay.

### `setRejectLockedAlpha(enabled: bool)`

- **interface**: `api.tx.subtensorModule.setRejectLockedAlpha`
- **summary**: Sets or clears whether the caller rejects incoming locked alpha payments.

    Coldkeys reject locked alpha by default. Passing `false` opts the caller into receiving locked alpha through stake transfers.

### `setRejectStakingHotkeyGrowth(enabled: bool)`

- **interface**: `api.tx.subtensorModule.setRejectStakingHotkeyGrowth`
- **summary**: Opt out of staking-hotkey list growth caused by other accounts. Existing destinations and hotkeys owned by the recipient can still receive transfers.

### `setService(netuid: NetUid, hotkey: AccountId, url: BoundedVec<u8, ConstU32<MAX_SERVICE_URL_LEN>>)`

- **interface**: `api.tx.subtensorModule.setService`
- **summary**: Sets the service of the coldkey's hotkey on the subnet: the url where it describes its services. The hotkey must be registered on the subnet with a validator permit, or be the subnet owner's hotkey signed for by the subnet owner. An empty url removes the service.

### `setSubnetIdentity(netuid: NetUid, subnet_name: Vec<u8>, github_repo: Vec<u8>, subnet_contact: Vec<u8>, subnet_url: Vec<u8>, discord: Vec<u8>, description: Vec<u8>, logo_url: Vec<u8>, additional: Vec<u8>)`

- **interface**: `api.tx.subtensorModule.setSubnetIdentity`
- **summary**: Set the identity information for a subnet.

    **Arguments:**

    - `origin`: The signature of the calling coldkey, which must be the owner of the subnet.

    - `netuid`: The unique network identifier of the subnet.

    - `subnet_name`: The name of the subnet.

    - `github_repo`: The GitHub repository associated with the subnet identity.

    - `subnet_contact`: The contact information for the subnet.

### `setTempo(netuid: NetUid, tempo: u16)`

- **interface**: `api.tx.subtensorModule.setTempo`
- **summary**: Deprecated compatibility entry point retained for call-index stability. This call charges a fee, returns success, and does not modify state. Use `AdminUtils::sudo_set_tempo` to change subnet tempo.

### `setWeights(netuid: NetUid, dests: Vec<u16>, weights: Vec<u16>, version_key: u64)`

- **interface**: `api.tx.subtensorModule.setWeights`
- **summary**: Sets the caller weights for the incentive mechanism. The call can be made from the hotkey account so is potentially insecure, however, the damage of changing weights is minimal if caught early. This function includes all the checks that the passed weights meet the requirements. Stored weights are u16s max-upscaled by the pallet, so the largest non-zero supplied weight is stored as `u16::MAX`. The weights determine how inflation propagates outward from this peer.

    **Note:**

    Input weights are relative. They do not need to sum to a particular value before submission.

    **Arguments:**

    - `origin`: The caller, a hotkey who wishes to set their weights.

    - `netuid`: The network uid we are setting these weights on.

    - `dests`: The edge endpoint for the weight, i.e. j for w_ij.

    - `weights`: Relative u16-encoded weights, max-upscaled by the pallet before storage.

    - `version_key`: The network version key to check if the validator is up to date.

    **Events:**

    - `WeightsSet`: On successfully setting the weights on chain.

    **Errors:**

    - `MechanismDoesNotExist`: Attempting to set weights on a non-existent network.

    - `NotRegistered`: Attempting to set weights from a non registered account.

    - `WeightVecNotEqualSize`: Attempting to set weights with uids not of same length.

    - `DuplicateUids`: Attempting to set weights with duplicate uids.

    - `UidsLengthExceedUidsInSubNet`: Attempting to set weights above the max allowed uids.

    - `UidVecContainInvalidOne`: Attempting to set weights with invalid uids.

    - `WeightVecLengthIsLow`: Attempting to set weights with fewer weights than min.

    - `MaxWeightExceeded`: Attempting to set weights with max value exceeding limit.

### `spendGamma(service: AccountId, netuid: NetUid, amount: GammaBalance)`

- **interface**: `api.tx.subtensorModule.spendGamma`
- **summary**: Spends `amount` of the signer's gamma deposit on `netuid` at `service`, a hotkey with a service on the subnet, and adds it to what the signer has spent there. The amount is at least 0.1 gamma unless it empties the deposit, and within the deposit's balance and what its daily spend cap allows. Pays no fee: an invalid spend is refused before it enters a block, and a valid one burns its amount.

### `stakeIntoBasket(hotkey: AccountId, amount_staked: TaoBalance)`

- **interface**: `api.tx.subtensorModule.stakeIntoBasket`
- **summary**: Stakes TAO from the caller's balance directly into a validator's basket.

    The TAO enters by the fund's current holdings: it is split pro-rata across every holding by realizable value and buys each one, so the deposit acquires the exposure the fund already has and stays symmetric with claims (which redeem pro-rata of every holding). A deposit into a fund with no holdings is held as the fund's root (TAO cash) slot. Inflows never change a fund's composition; only the validator's [`Pallet::swap_basket`] trades do. The caller is credited a fund entitlement at the fund's pre-buy realizable NAV, priced against the realizable value the deposit added — the depositor bears their own entry slippage and swap fees. The credited entitlement is redeemable through [`Pallet::claim_root_with_hotkey`] (or coldkey-wide [`Pallet::claim_root`]); it does not require or affect root stake, and it does not change any staker's dividend accrual.

    **Arguments:**

    - `origin`: The signature of the caller's coldkey.
    - `hotkey`: The root-registered validator whose basket to deposit into.
    - `amount_staked`: TAO to take from the caller's balance and deploy.

    **Events:**

    - `BasketStakedIn`: On success, with the TAO taken, the realizable value added,
    and the entitlement credited.

    **Errors:**

    - `HotKeyAccountNotExists`: The hotkey is not a registered account.
    - `HotKeyNotRegisteredInSubNet`: The hotkey is not registered on root.
    - `AmountTooLow`: Below the minimum stake, the deposit's realizable value
    rounds to zero entitlement, or a holding cannot be priced (or would receive a zero-TAO slice) so the deposit cannot buy every position its shares claim.
    - `NotEnoughBalanceToStake`: The caller cannot cover `amount_staked`.

### `startCall(netuid: NetUid)`

- **interface**: `api.tx.subtensorModule.startCall`
- **summary**: Initiates a call on a subnet.

    **Arguments:**

    - `origin`: The origin of the call, which must be signed by the subnet owner.
    - `netuid`: The unique identifier of the subnet on which the call is being initiated.

    **Events:**

    Emits a `FirstEmissionBlockNumberSet` event on success.

### `subnetOwnerRemark(netuid: NetUid, remark: Vec<u8>)`

- **interface**: `api.tx.subtensorModule.subnetOwnerRemark`
- **summary**: Emit a bounded (at most 256 bytes), per-subnet rate-limited remark scoped to `netuid`.

    Signed origin must be the current owner coldkey of `netuid` (including via `ProxyType::Owner`). Enforces a 100-block cooldown per subnet.

### `sudoSetMaxChildkeyTake(take: PerU16)`

- **interface**: `api.tx.subtensorModule.sudoSetMaxChildkeyTake`
- **summary**: Sets the maximum allowed childkey take.

    This function can only be called by the root origin.

    **Arguments:**

    - `origin`: The origin of the call, must be root.
    - `take`: The new maximum childkey take value.

    **Errors:**

    - `BadOrigin`: If the origin is not root.

### `sudoSetMinChildkeyTake(take: PerU16)`

- **interface**: `api.tx.subtensorModule.sudoSetMinChildkeyTake`
- **summary**: Sets the minimum allowed childkey take.

    This function can only be called by the root origin.

    **Arguments:**

    - `origin`: The origin of the call, must be root.
    - `take`: The new minimum childkey take value.

    **Errors:**

    - `BadOrigin`: If the origin is not root.

### `sudoSetRootClaimThreshold(netuid: NetUid, new_value: u64)`

- **interface**: `api.tx.subtensorModule.sudoSetRootClaimThreshold`
- **summary**: Sets the root claim dust threshold (sudo). Basket redemption is fund-level, so only the `NetUid::ROOT` entry is meaningful; other netuids are rejected.

### `sudoSetTxChildkeyTakeRateLimit(tx_rate_limit: u64)`

- **interface**: `api.tx.subtensorModule.sudoSetTxChildkeyTakeRateLimit`
- **summary**: Sets the transaction rate limit for changing childkey take.

    This function can only be called by the root origin.

    **Arguments:**

    - `origin`: The origin of the call, must be root.
    - `tx_rate_limit`: The new rate limit in blocks.

    **Errors:**

    - `BadOrigin`: If the origin is not root.

### `sudoSetVotingPowerEmaAlpha(netuid: NetUid, alpha: u64)`

- **interface**: `api.tx.subtensorModule.sudoSetVotingPowerEmaAlpha`
- **summary**: Sets the EMA alpha value for voting power calculation on a subnet.

    This function can only be called by root (sudo). Higher alpha = faster response to stake changes. Alpha is stored as u64 with 18 decimal precision (1.0 = 10^18).

    **Arguments:**

    - `origin`: The origin of the call, must be root.
    - `netuid`: The subnet to set the alpha for.
    - `alpha`: The new alpha value (u64 with 18 decimal precision).

    **Errors:**

    - `BadOrigin`: If the origin is not root.
    - `SubnetNotExist`: If the subnet does not exist.
    - `InvalidVotingPowerEmaAlpha`: If alpha is greater than 10^18 (1.0).

### `swapBasket(hotkey: AccountId, origin_netuid: NetUid, destination_netuid: NetUid, amount: AlphaBalance, min_amount_out: u64)`

- **interface**: `api.tx.subtensorModule.swapBasket`
- **summary**: Rebalances a root validator's beta basket: sells `amount` of the fund's `origin_netuid` holding for TAO and buys `destination_netuid` with it. Either side may be root (netuid 0), the fund's TAO cash slot. Fund shares and staker entitlements are unchanged; only the fund's composition moves.

    Guardrails: each AMM leg must fill fully within the configured `BasketTradeMaxSlippageBps` of its `BasketTradePriceReference` (5% from spot by default; legacy strictest-of-EMAs-and-spot is available); the TAO through the middle is taken from the fund's turnover bucket (`BasketDailyTurnoverCap` of NAV, refilling over `BasketTradeRefillBlocks`); the destination holding may not end above `BasketLiquidityCap` of the destination pool's alpha reserve, nor above `BasketConcentrationCap` of NAV. Trading must be enabled network-wide and not frozen for the hotkey by governance. On top of the protocol band the caller may set its own floor: the buy leg must credit at least `min_amount_out` or the trade rolls back.

    **Arguments:**

    - `origin`: Signed by the coldkey that owns `hotkey` (or its `BasketTrading` proxy).
    - `hotkey`: The root-registered validator whose basket to rebalance.
    - `origin_netuid`: Subnet to sell out of (root = the TAO slot).
    - `destination_netuid`: Subnet to buy into (root = the TAO slot).
    - `amount`: Alpha of `origin_netuid` to sell (TAO at 1:1 when origin is root).
    - `min_amount_out`: Least amount the buy leg must credit to the destination
    holding, in `destination_netuid` alpha (rao of TAO when the destination is root), after fees. `0` sets no floor; the configured protocol band still applies.

    **Events:**

    - `BasketSwapped`: On success, with the amounts on both legs.

    **Errors:**

    - `BasketTradingDisabled`, `BasketTradingFrozen`: Gated off.
    - `BasketSameSubnet`: Origin equals destination.
    - `NonAssociatedColdKey`: Caller does not own `hotkey`.
    - `HotKeyNotRegisteredInSubNet`: `hotkey` is not on root.
    - `NotEnoughStakeToWithdraw`: The fund holds less than `amount` on origin.
    - `SlippageTooHigh`: A leg could not fill within the configured price band.
    - `BasketMinOutNotMet`: The buy leg credited less than `min_amount_out`.
    - `BasketTurnoverBudgetExceeded`: The trade exceeds what the fund's turnover bucket holds.
    - `BasketLiquidityCapExceeded`: The destination holding would exceed the liquidity cap.
    - `BasketConcentrationCapExceeded`: The destination would exceed the concentration cap.

### `swapBasketMany(hotkey: AccountId, legs: BoundedVec)`

- **interface**: `api.tx.subtensorModule.swapBasketMany`
- **summary**: Rebalance several legs of one validator basket atomically.

    Pending dividend deposits are flushed once and the basket is valued once. Each leg then applies the same ownership, availability, slippage, turnover, liquidity, concentration, and caller-floor checks as [`Pallet::swap_basket`]. A failed leg rolls back every trade leg in this call; the preceding dividend flush remains settled, matching the failure behavior of the single-leg call.

    Each tuple is `(origin_netuid, destination_netuid, amount, min_amount_out)`.

### `swapColdkey(destination_coldkey: AccountId)`

- **interface**: `api.tx.subtensorModule.swapColdkey`
- **summary**: Swaps the signing coldkey to `destination_coldkey` after charging the key swap cost.

    The required field name differs from the former Root-only call so legacy named arguments fail to encode instead of changing which coldkey is swapped.

    Moves the coldkey's balance, stake, locks, subnets and hotkeys in one call.

    The `ColdkeySwapped` event is emitted on successful swap.

### `swapColdkeyAnnounced(new_coldkey: AccountId)`

- **interface**: `api.tx.subtensorModule.swapColdkeyAnnounced`
- **summary**: Performs a coldkey swap if an announcement has been made.

    The dispatch origin of this call must be the original coldkey that made the announcement.

    - `new_coldkey`: The new coldkey to swap to. It must match the legacy
    destination hash or the V2 destination-and-policy commitment.

    The `ColdkeySwapped` event is emitted on successful swap.

### `swapHotkey(hotkey: AccountId, new_hotkey: AccountId, netuid: Option<NetUid>)`

- **interface**: `api.tx.subtensorModule.swapHotkey`
- **summary**: The extrinsic for user to change its hotkey in subnet or all subnets.

    **Arguments:**

    - `origin`: The origin of the transaction (must be signed by the coldkey).
    - `hotkey`: The old hotkey to be swapped.
    - `new_hotkey`: The new hotkey to replace the old one.
    - `netuid`: Optional subnet ID. If `Some`, swap only on that subnet; if `None`, swap on all subnets.

### `swapHotkeyV2(hotkey: AccountId, new_hotkey: AccountId, netuid: Option<NetUid>, keep_stake: bool)`

- **interface**: `api.tx.subtensorModule.swapHotkeyV2`
- **summary**: The extrinsic for user to change its hotkey in subnet or all subnets. This extrinsic is similar to swap_hotkey, but with keep_stake parameter bo be able to keep the stake when swapping a root key to a child key

    **Arguments:**

    - `origin`: The origin of the transaction (must be signed by the coldkey).
    - `hotkey`: The old hotkey to be swapped.
    - `new_hotkey`: The new hotkey to replace the old one.
    - `netuid`: Optional subnet ID. If `Some`, swap only on that subnet; if `None`, swap on all subnets.
    - `keep_stake`: If `true`, stake remains on the old hotkey and the rest metadata
    is transferred to the new hotkey.

### `swapStake(hotkey: AccountId, origin_netuid: NetUid, destination_netuid: NetUid, alpha_amount: AlphaBalance)`

- **interface**: `api.tx.subtensorModule.swapStake`
- **summary**: Swaps a specified amount of stake from one subnet to another, while keeping the same coldkey and hotkey.

    **Arguments:**

    - `origin`: The origin of the transaction, which must be signed by the coldkey that owns the `hotkey`.
    - `hotkey`: The hotkey whose stake is being swapped.
    - `origin_netuid`: The network/subnet ID from which stake is removed.
    - `destination_netuid`: The network/subnet ID to which stake is added.
    - `alpha_amount`: The amount of stake to swap. `AlphaBalance::MAX` means the live
    origin position at execution.

    **Errors:**

    - `BadOrigin`: The transaction is not signed.
    - `SameNetuid`: `origin_netuid` and `destination_netuid` are the same.
    - `SubnetNotExists`: Either `origin_netuid` or `destination_netuid` does not exist.
    - `SubtokenDisabled`: The subtoken is disabled on the origin or destination subnet.
    - `HotKeyAccountNotExists`: The `hotkey` account does not exist.
    - `NotEnoughStakeToWithdraw`: The `(coldkey, hotkey, origin_netuid)` position has less stake than `alpha_amount`.
    - `InsufficientLiquidity`: The swap simulation on the origin subnet fails.
    - `AmountTooLow`: The TAO-equivalent of the swap is below the minimum stake requirement.
    - `StakeUnavailable`: The remaining stake would not cover the locked amount on the origin subnet.

    **Events:**

    May emit a `StakeSwapped` event on success.

### `swapStakeLimit(hotkey: AccountId, origin_netuid: NetUid, destination_netuid: NetUid, alpha_amount: AlphaBalance, limit_price: TaoBalance, allow_partial: bool)`

- **interface**: `api.tx.subtensorModule.swapStakeLimit`
- **summary**: Swaps a specified amount of stake from one subnet to another, while keeping the same coldkey and hotkey.

    **Arguments:**

    - `origin`: The origin of the transaction, which must be signed by the coldkey that owns the `hotkey`.
    - `hotkey`: The hotkey whose stake is being swapped.
    - `origin_netuid`: The network/subnet ID from which stake is removed.
    - `destination_netuid`: The network/subnet ID to which stake is added.
    - `alpha_amount`: The amount of stake to swap. `AlphaBalance::MAX` means the live
    origin position at execution.
    - `limit_price`: The limit price expressed in units of RAO per one Alpha.
    - `allow_partial`: Allows partial execution of the amount. If set to false, this becomes fill or kill type of order.

    **Errors:**

    - `BadOrigin`: The transaction is not signed.
    - `SameNetuid`: `origin_netuid` and `destination_netuid` are the same.
    - `SubnetNotExists`: Either `origin_netuid` or `destination_netuid` does not exist.
    - `SubtokenDisabled`: The subtoken is disabled on the origin or destination subnet.
    - `HotKeyAccountNotExists`: The `hotkey` account does not exist.
    - `NotEnoughStakeToWithdraw`: The `(coldkey, hotkey, origin_netuid)` position has less stake than `alpha_amount`.
    - `InsufficientLiquidity`: The swap simulation on the origin subnet fails.
    - `AmountTooLow`: The TAO-equivalent of the swap is below the minimum stake requirement.
    - `SlippageTooHigh`: `allow_partial` is false and the amount would cross the limit price.
    - `StakeUnavailable`: The remaining stake would not cover the locked amount on the origin subnet.

    **Events:**

    May emit a `StakeSwapped` event on success.

### `terminateLease(lease_id: LeaseId, hotkey: AccountId)`

- **interface**: `api.tx.subtensorModule.terminateLease`
- **summary**: Terminate a lease.

    The beneficiary can terminate the lease after the end block has passed and get the subnet ownership. The subnet is transferred to the beneficiary and the lease is removed from storage.

    **The hotkey must be owned by the beneficiary coldkey.**

    **Arguments:**

    - `origin`: The signature of the caller's coldkey.

    - `lease_id`: The ID of the lease to terminate.

    - `hotkey`: The hotkey of the beneficiary to mark as subnet owner hotkey.

### `transferGamma(destination_coldkey: AccountId, origin_hotkey: Option<T::AccountId>, destination_hotkey: Option<T::AccountId>, netuid: NetUid, amount: GammaBalance)`

- **interface**: `api.tx.subtensorModule.transferGamma`
- **summary**: Sends exactly `amount` gamma on `netuid` from the signer's balance, or its deposit at `origin_hotkey`, to another coldkey's balance, or its deposit at `destination_hotkey`: at least 0.1 gamma, leaving none or at least as much. A deposit that does not exist opens with no daily spend cap, only at a hotkey no other coldkey owns and while `destination_coldkey` holds fewer than 32 across subnets, its own included, and has no coldkey swap underway. A transfer that empties a source deposit closes it.

### `transferStake(destination_coldkey: AccountId, hotkey: AccountId, origin_netuid: NetUid, destination_netuid: NetUid, alpha_amount: AlphaBalance)`

- **interface**: `api.tx.subtensorModule.transferStake`
- **summary**: Transfers a specified amount of stake from one coldkey to another, optionally across subnets, while keeping the same hotkey.

    **Arguments:**

    - `origin`: The origin of the transaction, which must be signed by the `origin_coldkey`.
    - `destination_coldkey`: The coldkey to which the stake is transferred.
    - `hotkey`: The hotkey associated with the stake.
    - `origin_netuid`: The network/subnet ID to move stake from.
    - `destination_netuid`: The network/subnet ID to move stake to (for cross-subnet transfer).
    - `alpha_amount`: The amount of stake to transfer. `AlphaBalance::MAX` means the
    live origin position at execution.

    **Errors:**

    - `BadOrigin`: The transaction is not signed.
    - `SubnetNotExists`: Either `origin_netuid` or `destination_netuid` does not exist.
    - `SubtokenDisabled`: The subtoken is disabled on the origin or destination subnet.
    - `HotKeyAccountNotExists`: The `hotkey` account does not exist.
    - `NotEnoughStakeToWithdraw`: The `(origin_coldkey, hotkey, origin_netuid)` position has less stake than `alpha_amount`.
    - `InsufficientLiquidity`: The swap simulation on the origin subnet fails.
    - `AmountTooLow`: The TAO-equivalent of the transfer is below the minimum stake requirement.
    - `TransferDisallowed`: Transfers are disabled on the origin or destination subnet.
    - `StakeUnavailable`: The remaining stake would not cover the locked amount on the origin subnet.
    - `CannotUseSystemAccount`: The destination coldkey is the protocol-owned basket escrow.

    **Events:**

    May emit a `StakeTransferred` event on success.

### `transferStakeAndHotkey(destination_coldkey: AccountId, origin_hotkey: AccountId, destination_hotkey: AccountId, origin_netuid: NetUid, destination_netuid: NetUid, alpha_amount: AlphaBalance)`

- **interface**: `api.tx.subtensorModule.transferStakeAndHotkey`
- **summary**: Transfers a specified amount of stake from one coldkey to another, landing it on a different hotkey, optionally across subnets.

    This is `transfer_stake` generalized to a destination hotkey: it transfers ownership of the position and re-delegates it in one atomic call. Use `transfer_stake` when the hotkey stays the same, and `move_stake` when only the hotkey changes (ownership stays with the signing coldkey).

    **Arguments:**

    - `origin`: The origin of the transaction, which must be signed by the `origin_coldkey`.
    - `destination_coldkey`: The coldkey to which the stake is transferred.
    - `origin_hotkey`: The hotkey the stake currently sits on.
    - `destination_hotkey`: The hotkey the stake lands on.
    - `origin_netuid`: The network/subnet ID to move stake from.
    - `destination_netuid`: The network/subnet ID to move stake to (for cross-subnet transfer).
    - `alpha_amount`: The amount of stake to transfer. `AlphaBalance::MAX` means the
    live origin position at execution.

    **Errors:**

    - `BadOrigin`: The transaction is not signed.
    - `SubnetNotExists`: Either `origin_netuid` or `destination_netuid` does not exist.
    - `SubtokenDisabled`: The subtoken is disabled on the origin or destination subnet.
    - `HotKeyAccountNotExists`: The `origin_hotkey` or `destination_hotkey` account does not exist.
    - `NotEnoughStakeToWithdraw`: The `(origin_coldkey, origin_hotkey, origin_netuid)` position has less stake than `alpha_amount`.
    - `InsufficientLiquidity`: The swap simulation on the origin subnet fails.
    - `AmountTooLow`: The TAO-equivalent of the transfer is below the minimum stake requirement.
    - `TransferDisallowed`: Transfers are disabled on the origin or destination subnet.
    - `StakeUnavailable`: The remaining stake would not cover the locked amount on the origin subnet.
    - `CannotUseSystemAccount`: The destination coldkey is the protocol-owned basket escrow.

    **Events:**

    May emit a `StakeAndHotkeyTransferred` event on success.

### `triggerEpoch(netuid: NetUid)`

- **interface**: `api.tx.subtensorModule.triggerEpoch`
- **summary**: Owner-side `trigger_epoch`. Schedules an epoch to fire after `AdminFreezeWindow` blocks. Rate-limited via the existing `OwnerHyperparamUpdate` pattern.

### `tryAssociateHotkey(hotkey: AccountId)`

- **interface**: `api.tx.subtensorModule.tryAssociateHotkey`
- **summary**: Attempts to associate a hotkey with a coldkey.

    **Arguments:**

    - `origin`: The origin of the transaction, which must be signed by the coldkey that owns the `hotkey`.
    - `hotkey`: The hotkey to associate with the coldkey.

    **Note:**

    Will charge based on the weight even if the hotkey is already associated with a coldkey.

### `unstakeAll(hotkey: AccountId)`

- **interface**: `api.tx.subtensorModule.unstakeAll`
- **summary**: The implementation for the extrinsic unstake_all: Removes all stake from a hotkey account across all subnets and adds it onto a coldkey.

    **Arguments:**

    - `origin`: The signature of the caller's coldkey.

    - `hotkey`: The associated hotkey account.

    **Events:**

    - `StakeRemoved`: On the successfully removing stake from the hotkey account.

    **Errors:**

    - `NotRegistered`: Thrown if the account we are attempting to unstake from is non existent.

    - `NonAssociatedColdKey`: Thrown if the coldkey does not own the hotkey we are unstaking from.

    - `NotEnoughStakeToWithdraw`: Thrown if there is not enough stake on the hotkey to withdraw this amount.

    - `TxRateLimitExceeded`: Thrown if key has hit transaction rate limit.

    The declared weight covers up to [`crate::MAX_UNSTAKE_ALL_LEGS`] positions (one `remove_stake` plus a `StakingHotkeys` walk each) and is refunded to the subnets actually visited and unstaked. Remaining positions stay for a later call so the envelope fits the normal-class block.

### `unstakeAllAlpha(hotkey: AccountId)`

- **interface**: `api.tx.subtensorModule.unstakeAllAlpha`
- **summary**: The implementation for the extrinsic unstake_all: Removes all stake from a hotkey account across all subnets and adds it onto a coldkey.

    **Arguments:**

    - `origin`: The signature of the caller's coldkey.

    - `hotkey`: The associated hotkey account.

    **Events:**

    - `StakeRemoved`: On the successfully removing stake from the hotkey account.

    **Errors:**

    - `NotRegistered`: Thrown if the account we are attempting to unstake from is non existent.

    - `NonAssociatedColdKey`: Thrown if the coldkey does not own the hotkey we are unstaking from.

    - `NotEnoughStakeToWithdraw`: Thrown if there is not enough stake on the hotkey to withdraw this amount.

    - `TxRateLimitExceeded`: Thrown if key has hit transaction rate limit.

    The declared weight covers up to [`crate::MAX_UNSTAKE_ALL_LEGS`] positions (one `remove_stake` plus a `StakingHotkeys` walk each) and is refunded to the subnets actually visited and unstaked. Remaining positions stay for a later call so the envelope fits the normal-class block.

### `updateSymbol(netuid: NetUid, symbol: Vec<u8>)`

- **interface**: `api.tx.subtensorModule.updateSymbol`
- **summary**: Updates the symbol for a subnet.

    **Arguments:**

    - `origin`: The origin of the call, which must be the subnet owner or root.
    - `netuid`: The unique identifier of the subnet on which the symbol is being set.
    - `symbol`: The symbol to set for the subnet.

    **Errors:**

    - `BadOrigin`: The transaction is not signed by the subnet owner or root.
    - `SubnetNotExists`: The subnet identified by `netuid` does not exist.
    - `SymbolDoesNotExist`: The symbol is not one of the recognized symbols.
    - `SymbolAlreadyInUse`: The symbol is already in use by another subnet.

    **Events:**

    Emits a `SymbolUpdated` event on success.

### `withdrawGamma(hotkey: AccountId, netuid: NetUid, amount: GammaBalance)`

- **interface**: `api.tx.subtensorModule.withdrawGamma`
- **summary**: Moves up to `amount` gamma from the signer's deposit at `hotkey` to its balance on `netuid`: the whole deposit, or at least 0.1 gamma leaving at least as much. A withdrawal that empties the deposit closes it.


## `sudo` {#pallet-sudo}

### `removeKey()`

- **interface**: `api.tx.sudo.removeKey`
- **summary**: Permanently removes the sudo key.

    **This cannot be un-done.**

### `setKey(new: MultiAddress)`

- **interface**: `api.tx.sudo.setKey`
- **summary**: Authenticates the current sudo key and sets the given AccountId (`new`) as the new sudo key.

### `sudo(call: Box<RuntimeCall>)`

- **interface**: `api.tx.sudo.sudo`
- **summary**: Authenticates the sudo key and dispatches a function call with `Root` origin.

### `sudoAs(who: MultiAddress, call: Box<RuntimeCall>)`

- **interface**: `api.tx.sudo.sudoAs`
- **summary**: Authenticates the sudo key and dispatches a function call with `Signed` origin from a given account.

    The dispatch origin for this call must be _Signed_.

### `sudoUncheckedWeight(call: Box<RuntimeCall>, weight: Weight)`

- **interface**: `api.tx.sudo.sudoUncheckedWeight`
- **summary**: Authenticates the sudo key and dispatches a function call with `Root` origin. This function does not check the weight of the call, and instead allows the Sudo user to specify the weight of the call.

    The dispatch origin for this call must be _Signed_.


## `swap` {#pallet-swap}

### `addLiquidity(hotkey: AccountId, netuid: NetUid, tick_low: TickIndex, tick_high: TickIndex, liquidity: u64)`

- **interface**: `api.tx.swap.addLiquidity`
- **summary**: DEPRECATED

### `clearFeeRate(netuid: NetUid)`

- **interface**: `api.tx.swap.clearFeeRate`
- **summary**: Remove a subnet's explicit fee, returning it to the global fallback.

### `disableLp()`

- **interface**: `api.tx.swap.disableLp`
- **summary**: DEPRECATED

### `modifyPosition(hotkey: AccountId, netuid: NetUid, position_id: PositionId, liquidity_delta: i64)`

- **interface**: `api.tx.swap.modifyPosition`
- **summary**: DEPRECATED

### `removeLiquidity(hotkey: AccountId, netuid: NetUid, position_id: PositionId)`

- **interface**: `api.tx.swap.removeLiquidity`
- **summary**: DEPRECATED

### `setDefaultFeeRate(rate: u16)`

- **interface**: `api.tx.swap.setDefaultFeeRate`
- **summary**: Set the global fallback swap fee. Subnets with an explicit `FeeRate` keep it.

### `setFeeRate(netuid: NetUid, rate: u16)`

- **interface**: `api.tx.swap.setFeeRate`
- **summary**: Set the fee rate for swaps on a specific subnet (normalized value). For example, 0.3% is approximately 196.

    Only callable by the admin origin

### `toggleUserLiquidity(netuid: NetUid, enable: bool)`

- **interface**: `api.tx.swap.toggleUserLiquidity`
- **summary**: DEPRECATED


## `system` {#pallet-system}

### `applyAuthorizedUpgrade(code: Vec<u8>)`

- **interface**: `api.tx.system.applyAuthorizedUpgrade`
- **summary**: Provide the preimage (runtime binary) `code` for an upgrade that has been authorized.

    If the authorization required a version check, this call will ensure the spec name remains unchanged and that the spec version has increased.

    Depending on the runtime's `OnSetCode` configuration, this function may directly apply the new `code` in the same block or attempt to schedule the upgrade.

    All origins are allowed.

### `authorizeUpgrade(code_hash: H256)`

- **interface**: `api.tx.system.authorizeUpgrade`
- **summary**: Authorize an upgrade to a given `code_hash` for the runtime. The runtime can be supplied later.

    This call requires Root origin.

### `authorizeUpgradeWithoutChecks(code_hash: H256)`

- **interface**: `api.tx.system.authorizeUpgradeWithoutChecks`
- **summary**: Authorize an upgrade to a given `code_hash` for the runtime. The runtime can be supplied later.

    WARNING: This authorizes an upgrade that will take place without any safety checks, for example that the spec name remains the same and that the version number increases. Not recommended for normal use. Use `authorize_upgrade` instead.

    This call requires Root origin.

### `killPrefix(prefix: Key, subkeys: u32)`

- **interface**: `api.tx.system.killPrefix`
- **summary**: Kill all storage items with a key that starts with the given prefix.

    **NOTE:** We rely on the Root origin to provide us the number of subkeys under
    the prefix we are removing to accurately calculate the weight of this function.

### `killStorage(keys: Vec<Key>)`

- **interface**: `api.tx.system.killStorage`
- **summary**: Kill some items from storage.

### `remark(remark: Vec<u8>)`

- **interface**: `api.tx.system.remark`
- **summary**: Make some on-chain remark.

    Can be executed by every `origin`.

### `remarkWithEvent(remark: Vec<u8>)`

- **interface**: `api.tx.system.remarkWithEvent`
- **summary**: Make some on-chain remark and emit event.

### `setCode(code: Vec<u8>)`

- **interface**: `api.tx.system.setCode`
- **summary**: Set the new runtime code.

### `setCodeWithoutChecks(code: Vec<u8>)`

- **interface**: `api.tx.system.setCodeWithoutChecks`
- **summary**: Set the new runtime code without doing any checks of the given `code`.

    Note that runtime upgrades will not run if this is called with a not-increasing spec version!

### `setHeapPages(pages: u64)`

- **interface**: `api.tx.system.setHeapPages`
- **summary**: Set the number of pages in the WebAssembly environment's heap.

### `setStorage(items: Vec<KeyValue>)`

- **interface**: `api.tx.system.setStorage`
- **summary**: Set some items of storage.


## `timestamp` {#pallet-timestamp}

### `set(now: u64)`

- **interface**: `api.tx.timestamp.set`
- **summary**: Set the current time.

    This call should be invoked exactly once per block. It will panic at the finalization phase, if this call hasn't been invoked by that time.

    The timestamp should be greater than the previous one by the amount specified by [`Config::MinimumPeriod`].

    The dispatch origin for this call must be _None_.

    This dispatch class is _Mandatory_ to ensure it gets executed in the block. Be aware that changing the complexity of this call could result exhausting the resources in a block to execute any other calls.

    **Complexity:**

    - ``O(1)`` (Note that implementations of `OnTimestampSet` must also be ``O(1)``)
    - 1 storage read and 1 storage mutation (codec ``O(1)`` because of `DidUpdate::take` in
    `on_finalize`)
    - 1 event handler `on_timestamp_set`. Must be ``O(1)``.


## `utility` {#pallet-utility}

### `asDerivative(index: u16, call: Box<RuntimeCall>)`

- **interface**: `api.tx.utility.asDerivative`
- **summary**: Send a call through an indexed pseudonym of the sender.

    Filter from origin are passed along. The call will be dispatched with an origin which use the same filter as the origin of this call.

    NOTE: If you need to ensure that any account-based filtering is not honored (i.e. because you expect `proxy` to have been used prior in the call stack and you do not want the call restrictions to apply to any sub-accounts), then use `as_multi_threshold_1` in the Multisig pallet instead.

    NOTE: Prior to version *12, this was called `as_limited_sub`.

    The dispatch origin for this call must be _Signed_.

### `asProtectedDerivative(index: u16, call: Box<RuntimeCall>)`

- **interface**: `api.tx.utility.asProtectedDerivative`
- **summary**: Dispatch from the ordinary derivative address after establishing its permanent protection. A failed inner call rolls back fresh registration and child state, while any previously registered protection remains.

### `asSafeDerivative(index: u16, call: Box<RuntimeCall>)`

- **interface**: `api.tx.utility.asSafeDerivative`
- **summary**: Dispatch from a full-width off-curve derivative account.

    This uses a separate address domain and preserves the incoming origin's call filters. It requires no registration or protection deposit; the parent's authorization and explicit delegations remain authoritative.

### `batch(calls: Vec<RuntimeCall>)`

- **interface**: `api.tx.utility.batch`
- **summary**: Send a batch of dispatch calls.

    May be called from any origin except `None`.

    - `calls`: The calls to be dispatched from the same origin. The number of call must not
    exceed the constant: `batched_calls_limit` (available in constant metadata).

    If origin is root then the calls are dispatched without checking origin filter. (This includes bypassing `frame_system::Config::BaseCallFilter`).

    **Complexity:**

    - `O(C)` where C is the number of calls to be batched.

    This will return `Ok` in all circumstances. To determine the success of the batch, an event is deposited. If a call failed and the batch was interrupted, then the `BatchInterrupted` event is deposited, along with the number of successful calls made and the error of the failed call. If all were successful, then the `BatchCompleted` event is deposited.

### `batchAll(calls: Vec<RuntimeCall>)`

- **interface**: `api.tx.utility.batchAll`
- **summary**: Send a batch of dispatch calls and atomically execute them. The whole transaction will rollback and fail if any of the calls failed.

    May be called from any origin except `None`.

    - `calls`: The calls to be dispatched from the same origin. The number of call must not
    exceed the constant: `batched_calls_limit` (available in constant metadata).

    If origin is root then the calls are dispatched without checking origin filter. (This includes bypassing `frame_system::Config::BaseCallFilter`).

    **Complexity:**

    - `O(C)` where C is the number of calls to be batched.

### `dispatchAs(as_origin: Box<T::PalletsOrigin>, call: Box<RuntimeCall>)`

- **interface**: `api.tx.utility.dispatchAs`
- **summary**: Dispatches a function call with a provided origin.

    The dispatch origin for this call must be _Root_.

    **Complexity:**

    - `O(1)`.

### `dispatchAsFallible(as_origin: Box<T::PalletsOrigin>, call: Box<RuntimeCall>)`

- **interface**: `api.tx.utility.dispatchAsFallible`
- **summary**: Dispatches a function call with a provided origin.

    Almost the same as [`Pallet::dispatch_as`] but forwards any error of the inner call.

    The dispatch origin for this call must be _Root_.

### `forceBatch(calls: Vec<RuntimeCall>)`

- **interface**: `api.tx.utility.forceBatch`
- **summary**: Send a batch of dispatch calls. Unlike `batch`, it allows errors and won't interrupt.

    May be called from any origin except `None`.

    - `calls`: The calls to be dispatched from the same origin. The number of call must not
    exceed the constant: `batched_calls_limit` (available in constant metadata).

    If origin is root then the calls are dispatch without checking origin filter. (This includes bypassing `frame_system::Config::BaseCallFilter`).

    **Complexity:**

    - `O(C)` where C is the number of calls to be batched.

### `ifElse(main: Box<RuntimeCall>, fallback: Box<RuntimeCall>)`

- **interface**: `api.tx.utility.ifElse`
- **summary**: Dispatch a fallback call in the event the main call fails to execute. May be called from any origin except `None`.

    This function first attempts to dispatch the `main` call. If the `main` call fails, the `fallback` is attemted. if the fallback is successfully dispatched, the weights of both calls are accumulated and an event containing the main call error is deposited.

    In the event of a fallback failure the whole call fails with the weights returned.

    - `main`: The main call to be dispatched. This is the primary action to execute.
    - `fallback`: The fallback call to be dispatched in case the `main` call fails.

    **Dispatch Logic:**

    - If the origin is `root`, both the main and fallback calls are executed without
    applying any origin filters.
    - If the origin is not `root`, the origin filter is applied to both the `main` and
    `fallback` calls.

    **Use Case:**

    - Some use cases might involve submitting a `batch` type call in either main, fallback
    or both.

### `withWeight(call: Box<RuntimeCall>, weight: Weight)`

- **interface**: `api.tx.utility.withWeight`
- **summary**: Dispatch a function call with a specified weight.

    This function does not check the weight of the call, and instead allows the Root origin to specify the weight of the call.

    The dispatch origin for this call must be _Root_.
