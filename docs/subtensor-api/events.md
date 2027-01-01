---
title: Events
description: "The following page contains runtime events emitted by the Subtensor runtime."
---

# Events

The following page contains runtime events emitted by the Subtensor runtime. Accessible via `api.events.<Pallet>.<EventName>`.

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
- **[transactionPayment](#pallet-transactionpayment)**
- **[utility](#pallet-utility)**

## `adminUtils` {#pallet-adminutils}

### `BasketClaimDustSet(u64, u16, u64, u64)`

- **interface**: `api.events.adminUtils.BasketClaimDustSet`
- **summary**: The root-claim dust floors were set (`BasketClaimRowDustCapTao`, `BasketClaimRowDustBps`, `BasketClaimSliceDustTao`, `BasketClaimForfeitCapTao`).

### `BasketConcentrationCapSet(u16)`

- **interface**: `api.events.adminUtils.BasketConcentrationCapSet`
- **summary**: The basket concentration cap (`BasketConcentrationCap`) was set.

### `BasketDailyTurnoverCapSet(u16)`

- **interface**: `api.events.adminUtils.BasketDailyTurnoverCapSet`
- **summary**: The basket daily turnover budget (`BasketDailyTurnoverCap`) was set.

### `BasketLiquidityCapSet(u16)`

- **interface**: `api.events.adminUtils.BasketLiquidityCapSet`
- **summary**: The basket liquidity cap (`BasketLiquidityCap`) was set.

### `BasketMinTradeTaoSet(u64)`

- **interface**: `api.events.adminUtils.BasketMinTradeTaoSet`
- **summary**: The minimum basket trade value was set.

### `BasketTradeMaxSlippageBpsSet(u16)`

- **interface**: `api.events.adminUtils.BasketTradeMaxSlippageBpsSet`
- **summary**: The basket trade band (`BasketTradeMaxSlippageBps`) was set.

### `BasketTradePriceReferenceSet(pallet_subtensor::BasketTradePriceReference)`

- **interface**: `api.events.adminUtils.BasketTradePriceReferenceSet`
- **summary**: The basket trade price reference (`BasketTradePriceReference`) was set.

### `BasketTradeRefillBlocksSet(u64)`

- **interface**: `api.events.adminUtils.BasketTradeRefillBlocksSet`
- **summary**: The basket turnover-bucket refill period (`BasketTradeRefillBlocks`) was set.

### `BasketTradingFrozenSet(AccountId, bool)`

- **interface**: `api.events.adminUtils.BasketTradingFrozenSet`
- **summary**: Basket trading was frozen or unfrozen for one validator hotkey.

### `BasketTradingToggled(bool)`

- **interface**: `api.events.adminUtils.BasketTradingToggled`
- **summary**: Validator basket trading (`swap_basket`) was enabled or disabled network-wide.

### `BondsResetToggled(NetUid, bool)`

- **interface**: `api.events.adminUtils.BondsResetToggled`
- **summary**: Event emitted when Bonds Reset is toggled.

### `BurnHalfLifeSet(NetUid, u16)`

- **interface**: `api.events.adminUtils.BurnHalfLifeSet`
- **summary**: Event emitted when the burn half-life parameter is set for a subnet.

### `BurnIncreaseMultSet(NetUid, U64F64)`

- **interface**: `api.events.adminUtils.BurnIncreaseMultSet`
- **summary**: Event emitted when the burn increase multiplier is set for a subnet.

### `CollateralDrainRatioSet(NetUid, U64F64)`

- **interface**: `api.events.adminUtils.CollateralDrainRatioSet`
- **summary**: Event emitted when the miner collateral drain ratio is set for a subnet.

### `CollateralLockShareSet(NetUid, u16)`

- **interface**: `api.events.adminUtils.CollateralLockShareSet`
- **summary**: Event emitted when the miner collateral lock share is set for a subnet.

### `CommitBurnConfigSet(NetUid, MechId, u8)`

- **interface**: `api.events.adminUtils.CommitBurnConfigSet`
- **summary**: A channel commitment burn setting was changed by its owner or root.

### `FlowBurnBonusBpsSet(u64)`

- **interface**: `api.events.adminUtils.FlowBurnBonusBpsSet`
- **summary**: Changed the bonus for gamma, registration burns, alpha burns and recycling in basis points.

### `FlowCoverCapBpsSet(u64)`

- **interface**: `api.events.adminUtils.FlowCoverCapBpsSet`
- **summary**: Changed the scale of the surviving opening debit eligible for cover.

### `FlowDecayRateSet(u64)`

- **interface**: `api.events.adminUtils.FlowDecayRateSet`
- **summary**: Credited-flow decay time constant changed.

### `FlowGateTemperatureSet(U64F64)`

- **interface**: `api.events.adminUtils.FlowGateTemperatureSet`
- **summary**: Changed the temperature of the flow gate.

### `FlowLockBonusBpsSet(u64)`

- **interface**: `api.events.adminUtils.FlowLockBonusBpsSet`
- **summary**: Changed the atomic add-stake-and-lock flow bonus in basis points.

### `FlowMaturityRateSet(u64)`

- **interface**: `api.events.adminUtils.FlowMaturityRateSet`
- **summary**: Changed the liquid purchase maturity period in blocks.

### `FlowPendingCoverBpsSet(u64)`

- **interface**: `api.events.adminUtils.FlowPendingCoverBpsSet`
- **summary**: Changed the weight of pending short covers against open interest.

### `FlowPriceLiquidityKSet(u64)`

- **interface**: `api.events.adminUtils.FlowPriceLiquidityKSet`
- **summary**: Changed the pool-depth emission ramp half-credit constant K (in rao TAO).

### `FlowPriceMaturityLambdaSet(U64F64)`

- **interface**: `api.events.adminUtils.FlowPriceMaturityLambdaSet`
- **summary**: Changed the maturity discount strength on emission EMA prices.

### `FlowShortMinHoldSet(u64)`

- **interface**: `api.events.adminUtils.FlowShortMinHoldSet`
- **summary**: Changed the minimum interest duration in blocks on voluntary short close.

### `GammaEnabledSet(bool)`

- **interface**: `api.events.adminUtils.GammaEnabledSet`
- **summary**: Gamma minting was enabled or disabled network-wide.

### `HashedAccountRegistrationDepositSet(TaoBalance)`

- **interface**: `api.events.adminUtils.HashedAccountRegistrationDepositSet`
- **summary**: The permanent reserve required for future account registrations was set.

### `HashedAccountsToggled(bool)`

- **interface**: `api.events.adminUtils.HashedAccountsToggled`
- **summary**: Hashed account registration and authorization were toggled.

### `PqAuthorityRegistered(AccountId, AuthorityId, sp_consensus_grandpa::AuthorityId)`

- **interface**: `api.events.adminUtils.PqAuthorityRegistered`
- **summary**: A PQ authority pair was staged with verified proofs of possession.

### `PqAuthorityRegistrationsCleared()`

- **interface**: `api.events.adminUtils.PqAuthorityRegistrationsCleared`
- **summary**: All staged PQ authority registrations were cleared.

### `PqAuthorityRemoved(AuthorityId)`

- **interface**: `api.events.adminUtils.PqAuthorityRemoved`
- **summary**: A single staged PQ authority registration was removed.

### `PqConsensusActivated(Slot, SetId, u32)`

- **interface**: `api.events.adminUtils.PqConsensusActivated`
- **summary**: PQ Aura and GRANDPA activation was scheduled.

### `PqConsensusActivationCancelled()`

- **interface**: `api.events.adminUtils.PqConsensusActivationCancelled`
- **summary**: Pending PQ activation was reversed before enactment or GRANDPA signaling.

### `PqConsensusForceActivated(Slot, SetId, u32, u32)`

- **interface**: `api.events.adminUtils.PqConsensusForceActivated`
- **summary**: Forced PQ Aura and GRANDPA consensus recovery was scheduled.

### `PrecompileUpdated(PrecompileEnum, bool)`

- **interface**: `api.events.adminUtils.PrecompileUpdated`
- **summary**: Event emitted when a precompile operation is updated.

### `PriceGateEnabledSet(bool)`

- **interface**: `api.events.adminUtils.PriceGateEnabledSet`
- **summary**: Toggled the Stage-2 Hill price gate on or off.

### `SubnetEmissionEnabledSet(NetUid, bool)`

- **interface**: `api.events.adminUtils.SubnetEmissionEnabledSet`
- **summary**: Pool-side subnet emission injections and chain buys were enabled or disabled.

### `SubnetEmissionWeightsRateLimitSet(u64)`

- **interface**: `api.events.adminUtils.SubnetEmissionWeightsRateLimitSet`
- **summary**: The subnet emission weight vector owner rate limit was set.

### `SubnetGammaEmissionWhitelistedSet(NetUid, bool)`

- **interface**: `api.events.adminUtils.SubnetGammaEmissionWhitelistedSet`
- **summary**: A subnet was whitelisted for gamma emission or removed from the whitelist.

### `SubnetGammaEnabledSet(NetUid, bool)`

- **interface**: `api.events.adminUtils.SubnetGammaEnabledSet`
- **summary**: Gamma minting was enabled or disabled on a subnet.

### `TaoUsdPriceOracleSet(Option<T::AccountId>)`

- **interface**: `api.events.adminUtils.TaoUsdPriceOracleSet`
- **summary**: The TAO/USD price oracle was set.

### `Yuma3EnableToggled(NetUid, bool)`

- **interface**: `api.events.adminUtils.Yuma3EnableToggled`
- **summary**: Event emitted when the Yuma3 enable is toggled.


## `balances` {#pallet-balances}

### `BalanceSet(AccountId, u128)`

- **interface**: `api.events.balances.BalanceSet`
- **summary**: A balance was set by root.

### `Burned(AccountId, u128)`

- **interface**: `api.events.balances.Burned`
- **summary**: Some amount was burned from an account.

### `Deposit(AccountId, u128)`

- **interface**: `api.events.balances.Deposit`
- **summary**: Some amount was deposited (e.g. for transaction fees).

### `DustLost(AccountId, u128)`

- **interface**: `api.events.balances.DustLost`
- **summary**: An account was removed whose balance was non-zero but below ExistentialDeposit, resulting in an outright loss.

### `Endowed(AccountId, u128)`

- **interface**: `api.events.balances.Endowed`
- **summary**: An account was created with some free balance.

### `Frozen(AccountId, u128)`

- **interface**: `api.events.balances.Frozen`
- **summary**: Some balance was frozen.

### `Issued(u128)`

- **interface**: `api.events.balances.Issued`
- **summary**: Total issuance was increased by `amount`, creating a credit to be balanced.

### `Locked(AccountId, u128)`

- **interface**: `api.events.balances.Locked`
- **summary**: Some balance was locked.

### `Minted(AccountId, u128)`

- **interface**: `api.events.balances.Minted`
- **summary**: Some amount was minted into an account.

### `Rescinded(u128)`

- **interface**: `api.events.balances.Rescinded`
- **summary**: Total issuance was decreased by `amount`, creating a debt to be balanced.

### `Reserved(AccountId, u128)`

- **interface**: `api.events.balances.Reserved`
- **summary**: Some balance was reserved (moved from free to reserved).

### `ReserveRepatriated(AccountId, AccountId, u128, Status)`

- **interface**: `api.events.balances.ReserveRepatriated`
- **summary**: Some balance was moved from the reserve of the first account to the second account. Final argument indicates the destination balance type.

### `Restored(AccountId, u128)`

- **interface**: `api.events.balances.Restored`
- **summary**: Some amount was restored into an account.

### `Slashed(AccountId, u128)`

- **interface**: `api.events.balances.Slashed`
- **summary**: Some amount was removed from the account (e.g. for misbehavior).

### `Suspended(AccountId, u128)`

- **interface**: `api.events.balances.Suspended`
- **summary**: Some amount was suspended from an account (it can be restored later).

### `Thawed(AccountId, u128)`

- **interface**: `api.events.balances.Thawed`
- **summary**: Some balance was thawed.

### `TotalIssuanceForced(u128, u128)`

- **interface**: `api.events.balances.TotalIssuanceForced`
- **summary**: The `TotalIssuance` was forcefully changed.

### `Transfer(AccountId, AccountId, u128)`

- **interface**: `api.events.balances.Transfer`
- **summary**: Transfer succeeded.

### `Unlocked(AccountId, u128)`

- **interface**: `api.events.balances.Unlocked`
- **summary**: Some balance was unlocked.

### `Unreserved(AccountId, u128)`

- **interface**: `api.events.balances.Unreserved`
- **summary**: Some balance was unreserved (moved from reserved to free).

### `Upgraded(AccountId)`

- **interface**: `api.events.balances.Upgraded`
- **summary**: An account was upgraded.

### `Withdraw(AccountId, u128)`

- **interface**: `api.events.balances.Withdraw`
- **summary**: Some amount was withdrawn from the account (e.g. for transaction fees).


## `baseFee` {#pallet-basefee}

### `BaseFeeOverflow()`

- **interface**: `api.events.baseFee.BaseFeeOverflow`

### `NewBaseFeePerGas(U256)`

- **interface**: `api.events.baseFee.NewBaseFeePerGas`

### `NewElasticity(Permill)`

- **interface**: `api.events.baseFee.NewElasticity`


## `commitments` {#pallet-commitments}

### `ChannelCommitmentRevealed(NetUid, MechId, u8, AccountId)`

- **interface**: `api.events.commitments.ChannelCommitmentRevealed`
- **summary**: A channel timelock-encrypted commitment was auto-revealed.

### `Commitment(NetUid, AccountId)`

- **interface**: `api.events.commitments.Commitment`
- **summary**: A commitment was set

### `CommitmentBurned(NetUid, MechId, u8, AccountId, AccountId, TaoBalance, AlphaBalance, TaoBalance, u64, [u8; 32])`

- **interface**: `api.events.commitments.CommitmentBurned`
- **summary**: A coldkey paid to publish a channel commitment.

### `CommitmentRevealed(NetUid, AccountId)`

- **interface**: `api.events.commitments.CommitmentRevealed`
- **summary**: A timelock-encrypted commitment was auto-revealed

### `CommitmentRevealFailed(NetUid, AccountId, u64, RevealFailure)`

- **interface**: `api.events.commitments.CommitmentRevealFailed`
- **summary**: A timelock-encrypted commitment could not be revealed and was left in place

### `TimelockCommitment(NetUid, AccountId, u64)`

- **interface**: `api.events.commitments.TimelockCommitment`
- **summary**: A timelock-encrypted commitment was set


## `contracts` {#pallet-contracts}

### `Called(Origin, AccountId)`

- **interface**: `api.events.contracts.Called`
- **summary**: A contract was called either by a plain account or another contract.

    **Note:**

    Please keep in mind that like all events this is only emitted for successful calls. This is because on failure all storage changes including events are rolled back.

### `CodeRemoved(H256, u128, AccountId)`

- **interface**: `api.events.contracts.CodeRemoved`
- **summary**: A code with the specified hash was removed.

### `CodeStored(H256, u128, AccountId)`

- **interface**: `api.events.contracts.CodeStored`
- **summary**: Code with the specified hash has been stored.

### `ContractCodeUpdated(AccountId, H256, H256)`

- **interface**: `api.events.contracts.ContractCodeUpdated`
- **summary**: A contract's code was updated.

### `ContractEmitted(AccountId, Vec<u8>)`

- **interface**: `api.events.contracts.ContractEmitted`
- **summary**: A custom event emitted by the contract.

### `DelegateCalled(AccountId, CodeHash)`

- **interface**: `api.events.contracts.DelegateCalled`
- **summary**: A contract delegate called a code hash.

    **Note:**

    Please keep in mind that like all events this is only emitted for successful calls. This is because on failure all storage changes including events are rolled back.

### `Instantiated(AccountId, AccountId)`

- **interface**: `api.events.contracts.Instantiated`
- **summary**: Contract deployed by address at the specified address.

### `StorageDepositTransferredAndHeld(AccountId, AccountId, u128)`

- **interface**: `api.events.contracts.StorageDepositTransferredAndHeld`
- **summary**: Some funds have been transferred and held as storage deposit.

### `StorageDepositTransferredAndReleased(AccountId, AccountId, u128)`

- **interface**: `api.events.contracts.StorageDepositTransferredAndReleased`
- **summary**: Some storage deposit funds have been transferred and released.

### `Terminated(AccountId, AccountId)`

- **interface**: `api.events.contracts.Terminated`
- **summary**: Contract has been removed.

    **Note:**

    The only way for a contract to be removed and emitting this event is by calling `seal_terminate`.


## `crowdloan` {#pallet-crowdloan}

### `AllRefunded(CrowdloanId)`

- **interface**: `api.events.crowdloan.AllRefunded`
- **summary**: A refund was fully processed for a failed crowdloan.

### `CapUpdated(CrowdloanId, u128)`

- **interface**: `api.events.crowdloan.CapUpdated`
- **summary**: The cap was updated.

### `Contributed(CrowdloanId, AccountId, u128)`

- **interface**: `api.events.crowdloan.Contributed`
- **summary**: A contribution was made to an active crowdloan.

### `Created(CrowdloanId, AccountId, u32, u128)`

- **interface**: `api.events.crowdloan.Created`
- **summary**: A crowdloan was created.

### `Dissolved(CrowdloanId)`

- **interface**: `api.events.crowdloan.Dissolved`
- **summary**: A crowdloan was dissolved.

### `EndUpdated(CrowdloanId, u32)`

- **interface**: `api.events.crowdloan.EndUpdated`
- **summary**: The end was updated.

### `Finalized(CrowdloanId)`

- **interface**: `api.events.crowdloan.Finalized`
- **summary**: A crowdloan was finalized, funds were transferred and the call was dispatched.

### `MaxContributionUpdated(CrowdloanId, Option<BalanceOf<T>>)`

- **interface**: `api.events.crowdloan.MaxContributionUpdated`
- **summary**: The maximum contribution was updated.

### `MinContributionUpdated(CrowdloanId, u128)`

- **interface**: `api.events.crowdloan.MinContributionUpdated`
- **summary**: The minimum contribution was updated.

### `PartiallyRefunded(CrowdloanId)`

- **interface**: `api.events.crowdloan.PartiallyRefunded`
- **summary**: A refund was partially processed for a failed crowdloan.

### `Withdrew(CrowdloanId, AccountId, u128)`

- **interface**: `api.events.crowdloan.Withdrew`
- **summary**: A contribution was withdrawn from a failed crowdloan.


## `drand` {#pallet-drand}

### `BeaconConfigChanged()`

- **interface**: `api.events.drand.BeaconConfigChanged`
- **summary**: Beacon Configuration has changed.

### `NewPulse(Vec<RoundNumber>)`

- **interface**: `api.events.drand.NewPulse`
- **summary**: Successfully set a new pulse(s).

### `SetOldestStoredRound(u64)`

- **interface**: `api.events.drand.SetOldestStoredRound`
- **summary**: Oldest Stored Round has been set.


## `ethereum` {#pallet-ethereum}

### `Executed(H160, H160, H256, ExitReason, Vec<u8>)`

- **interface**: `api.events.ethereum.Executed`
- **summary**: An ethereum transaction was successfully executed.


## `evm` {#pallet-evm}

### `Created(H160)`

- **interface**: `api.events.evm.Created`
- **summary**: A contract has been created at given address.

### `CreatedFailed(H160)`

- **interface**: `api.events.evm.CreatedFailed`
- **summary**: A contract was attempted to be created, but the execution failed.

### `Executed(H160)`

- **interface**: `api.events.evm.Executed`
- **summary**: A contract has been executed successfully with states applied.

### `ExecutedFailed(H160)`

- **interface**: `api.events.evm.ExecutedFailed`
- **summary**: A contract has been executed with errors. States are reverted with only gas fees applied.

### `Log(Log)`

- **interface**: `api.events.evm.Log`
- **summary**: Ethereum events from contracts.


## `grandpa` {#pallet-grandpa}

### `NewAuthorities(AuthorityList)`

- **interface**: `api.events.grandpa.NewAuthorities`
- **summary**: New authority set has been applied.

### `Paused()`

- **interface**: `api.events.grandpa.Paused`
- **summary**: Current authority set has been paused.

### `Resumed()`

- **interface**: `api.events.grandpa.Resumed`
- **summary**: Current authority set has been resumed.


## `hashedAccounts` {#pallet-hashedaccounts}

### `DerivedProtected(AccountId32, AccountId32, u128)`

- **interface**: `api.events.hashedAccounts.DerivedProtected`

### `Registered(AccountId32, AccountId32, u128)`

- **interface**: `api.events.hashedAccounts.Registered`

### `RegisteredMlDsa(AccountId32, AccountId32, u128)`

- **interface**: `api.events.hashedAccounts.RegisteredMlDsa`


## `lending` {#pallet-lending}

### `BuyLongClosed(AccountId, NetUid, u64, u64, u64, u64)`

- **interface**: `api.events.lending.BuyLongClosed`
- **summary**: A buying long was closed. Collateral was sold to put the lifted TAO back into the pool, and the rest of the alpha went back to the holder's stake.

### `BuyLongDefaulted(AccountId, NetUid, u64, u64, u64, u64, u64)`

- **interface**: `api.events.lending.BuyLongDefaulted`
- **summary**: A buying long defaulted. The pool kept the collateral whose sale would pay the lifted TAO. The rest went back to the holder's stake.

### `BuyLongExpired(AccountId, NetUid, u64, u64, u64, u64, u64)`

- **interface**: `api.events.lending.BuyLongExpired`
- **summary**: A buying long reached its maximum duration and was defaulted.

### `BuyLongOpened(AccountId, NetUid, u64, u64, u64, u64)`

- **interface**: `api.events.lending.BuyLongOpened`
- **summary**: A buying long was opened. `collateral_locked` is the holder's alpha plus the alpha the lifted TAO bought. The holder did not receive the TAO.

### `CollateralReturnedToOwnerHotkey(AccountId, NetUid, AccountId, AccountId, u64)`

- **interface**: `api.events.lending.CollateralReturnedToOwnerHotkey`
- **summary**: A long of either kind ended, and `alpha` of its collateral went back to its holder's stake on `owner_hotkey`, the owner hotkey of the subnet, and not on `hotkey`, the hotkey of the open: that hotkey could not take the stake as a position the holder can unstake.

### `CollateralReturnRefused(AccountId, NetUid, AccountId)`

- **interface**: `api.events.lending.CollateralReturnRefused`
- **summary**: A long of either kind reached its maximum duration, and the chain could not return its collateral to a stake its holder can use: neither `hotkey`, the hotkey of the open, nor the owner hotkey of the subnet can take it. The expiry is refused and the long stays open. It keeps paying interest, and the chain tries again at each of its scheduled charges.

### `InterestCharged(AccountId, NetUid, u64, u32)`

- **interface**: `api.events.lending.InterestCharged`
- **summary**: Interest was charged from a short's collateral: `tao` rao, the interest of the blocks since the short's last accrual, left the collateral and was burned. It left total issuance, and the pool was not touched. `rate_bps` is the short's yearly rate at this block.

### `IsBuyLongingEnabledSet(bool)`

- **interface**: `api.events.lending.IsBuyLongingEnabledSet`
- **summary**: `IsBuyLongingEnabled` was set by root.

### `IsLongingEnabledSet(bool)`

- **interface**: `api.events.lending.IsLongingEnabledSet`
- **summary**: `IsLongingEnabled` was set by root.

### `IsShortingEnabledSet(bool)`

- **interface**: `api.events.lending.IsShortingEnabledSet`
- **summary**: `IsShortingEnabled` was set by root.

### `LendingParamsSet(LendingParams, LendingParams)`

- **interface**: `api.events.lending.LendingParamsSet`
- **summary**: `LendingParams` were replaced.

### `LongClosed(AccountId, NetUid, u64, u64, u64, u64)`

- **interface**: `api.events.lending.LongClosed`
- **summary**: A long was closed by its holder: `lifted_tao` from the holder and `lifted_alpha` went back into the pool, the accrued interest was settled first by a sale of collateral that paid `interest_burned` rao TAO, and `collateral_returned`, what was left of the collateral, went back to the holder's stake.

### `LongDefaulted(AccountId, NetUid, u64, u64, u64, u64, u64)`

- **interface**: `api.events.lending.LongDefaulted`
- **summary**: A long defaulted at a scheduled charge that left it no collateral. The pool got `lifted_alpha` back, and kept `alpha_kept` of the collateral; `alpha_refunded` went back to the holder's stake. `lifted_tao` stays with the holder. `tao_burned` is the interest this charge burned.

### `LongExpired(AccountId, NetUid, u64, u64, u64, u64, u64)`

- **interface**: `api.events.lending.LongExpired`
- **summary**: A long reached its maximum duration and the chain defaulted it: the pool kept the collateral whose sale would pay `lifted_tao`, or all of it. The fields are those of `LongDefaulted`.

### `LongInterestCharged(AccountId, NetUid, u64, u64, u32)`

- **interface**: `api.events.lending.LongInterestCharged`
- **summary**: Interest was charged from a long's collateral: `alpha_sold` of the collateral left the long and went into the pool, in a sale with no swap fee, and the `burned` rao TAO the sale paid left total issuance. `burned` is zero if the pool did not take the sale: the alpha went into the pool all the same. `rate_bps` is the long's yearly rate at this block, before the charge.

### `LongOpened(AccountId, NetUid, u64, u64, u64)`

- **interface**: `api.events.lending.LongOpened`
- **summary**: A long was opened: `lifted_tao` and `lifted_alpha` left the pool, the TAO was paid to the holder and `collateral` alpha left the holder's stake.

### `LongParamsSet(LongParams, LongParams)`

- **interface**: `api.events.lending.LongParamsSet`
- **summary**: `LongParams` were replaced.

### `LongSettledOnDissolution(AccountId, NetUid, Price, u64, u64)`

- **interface**: `api.events.lending.LongSettledOnDissolution`
- **summary**: A long was settled when its subnet was dissolved: its collateral got the share the same alpha gets as stake, of the subnet's pot with the lifted TAO of its longs counted in it. `price` is the TAO one alpha got in that split. Of the share, `paid` (the long's debt, TAO the holder has already) was deducted and `refund` went to the holder out of the pot.

### `LongYieldPerRootProportionSet(u32, u32)`

- **interface**: `api.events.lending.LongYieldPerRootProportionSet`
- **summary**: `LongYieldPerRootProportion` was replaced.

### `MaxPositionsPerHolderSet(u32)`

- **interface**: `api.events.lending.MaxPositionsPerHolderSet`
- **summary**: Root changed the active per-wallet position limit.

### `PositionClosed(AccountId, NetUid, u64, u64, u64)`

- **interface**: `api.events.lending.PositionClosed`
- **summary**: A short was closed by its holder: `alpha` was bought back for `cost` and burned, and `refund` went back to the holder.

### `PositionOpened(AccountId, NetUid, u64, u64, u64)`

- **interface**: `api.events.lending.PositionOpened`
- **summary**: A short was opened: `q` alpha was minted and sold for `proceeds`, and `collateral` was locked with them.

### `PositionRekeyed(AccountId, AccountId, NetUid)`

- **interface**: `api.events.lending.PositionRekeyed`
- **summary**: A coldkey swap moved a position (a short or a long), with its interest schedule, its expiry entry and its custody, from `old` to `new`.

### `ShortDefaulted(AccountId, NetUid, u64, u64, u64, u64, u64)`

- **interface**: `api.events.lending.ShortDefaulted`
- **summary**: A short defaulted: at a scheduled charge that left its collateral at zero with interest still due, or at its end block when the chain could not close it in full. Its proceeds and remaining collateral bought `alpha_bought` back for `tao_spent`, with no swap fee; a minted short burned the bought alpha and then burned what it could of the unbought residual from the subnet's alpha reserve (`residual_burned`), writing only the unburnable remainder to `ResidualAlpha` as `residual_alpha`; a lift-funded short returned the alpha to the pool and burns nothing from the reserve. `tao_to_pool` is locked TAO the buy-back did not spend and that went into the pool with no alpha out. A default refunds nothing to the holder.

### `ShortExpired(AccountId, NetUid, u64, u64, u64)`

- **interface**: `api.events.lending.ShortExpired`
- **summary**: A short reached its maximum duration and the chain closed it in full: `alpha_bought`, all of its `q`, was bought back for `tao_spent` with no swap fee and burned (or returned for a lift-funded short), and `refund` went back to the holder. When the full close cannot fill, the short is force-settled as a [`ShortDefaulted`] in the same block instead.

### `ShortFundingSet(ShortKind)`

- **interface**: `api.events.lending.ShortFundingSet`
- **summary**: `ShortFunding` was set by root: new shorts are funded by `kind`.

### `ShortLifted(AccountId, NetUid, u64, u64)`

- **interface**: `api.events.lending.ShortLifted`
- **summary**: A lift-funded short was opened: `lifted_alpha` (its `q`) and `lifted_tao` left the pool in its ratio. The alpha was sold (`PositionOpened`) and the TAO is locked in custody for the pool.

### `ShortLiftReturned(AccountId, NetUid, u64, u64)`

- **interface**: `api.events.lending.ShortLiftReturned`
- **summary**: A lift-funded short ended (a close, an expiry, a default or a dissolution) and `lifted_tao` went back to the pool, with `alpha_returned` bought-back alpha. At a dissolution the TAO went into the pot and no alpha moved.

### `ShortOverdue(AccountId, NetUid)`

- **interface**: `api.events.lending.ShortOverdue`
- **summary**: Deprecated placeholder kept at its live-spec-507 index (8) so that [`ShortSettledOnDissolution`] and later variants keep stable indexes. Pre-v8 overdue shorts no longer emit this; force-settle at end uses [`ShortDefaulted`] / [`ShortExpired`] instead. Never deposited.

### `ShortParamsSet(ShortParams, ShortParams)`

- **interface**: `api.events.lending.ShortParamsSet`
- **summary**: `ShortParams` were replaced.

### `ShortRootCollateralDrawn(AccountId, NetUid, AccountId, u64)`

- **interface**: `api.events.lending.ShortRootCollateralDrawn`
- **summary**: `drawn` of the locked root stake of a short left the holder's stake: burned as interest, or moved into the short's custody to pay its end.

### `ShortRootCollateralLocked(AccountId, NetUid, AccountId, u64)`

- **interface**: `api.events.lending.ShortRootCollateralLocked`
- **summary**: A short opened with `open_short_with_root_stake` locked `locked` of the holder's root stake on `hotkey` as its collateral. The stake stays staked and keeps earning; `PositionOpened` reports the same amount as `collateral`.

### `ShortRootCollateralReleased(AccountId, NetUid, AccountId, u64)`

- **interface**: `api.events.lending.ShortRootCollateralReleased`
- **summary**: A short ended and `released` of its locked root stake, the part its end did not draw, became free stake of the holder again.

### `ShortSettledOnDissolution(AccountId, NetUid, Price, u64, u64)`

- **interface**: `api.events.lending.ShortSettledOnDissolution`
- **summary**: A short was settled when its subnet was dissolved: it owed its alpha at `price`, the slow buy-back price used by the settlement. `paid` went into the subnet's pot and `refund` back to the holder. The settlement charged no interest. Dissolution does not buy alpha back and does not burn residual from the reserve: the subnet's cleanup retires the pool.

### `ShortSqueezeBurned(AccountId, NetUid, u64)`

- **interface**: `api.events.lending.ShortSqueezeBurned`
- **summary**: A short close burned pool TAO above what the short removed at open. On a holder's voluntary close, `tao` is the measured SubnetTAO excess after fees (buy-back swap fees are not burned). On a chain end that closes in full, `tao` is `cost − P` of the fee-free buy-back (update 39). The holder's cost and refund are unchanged either way. A force settle at end (default) does not burn a squeeze gain.

### `ShortYieldPerRootProportionSet(u32, u32)`

- **interface**: `api.events.lending.ShortYieldPerRootProportionSet`
- **summary**: `ShortYieldPerRootProportion` was replaced.


## `limitOrders` {#pallet-limitorders}

### `GroupExecutionSummary(NetUid, OrderSide, u64, u64, u32)`

- **interface**: `api.events.limitOrders.GroupExecutionSummary`
- **summary**: Summary emitted once per `execute_batched_orders` call.

### `LimitOrdersPalletStatusChanged(bool)`

- **interface**: `api.events.limitOrders.LimitOrdersPalletStatusChanged`
- **summary**: Root has either enabled(true) or disabled(false) the pallet

### `LinkedOutputConsumed(H256, H256, u64, u64)`

- **interface**: `api.events.limitOrders.LinkedOutputConsumed`
- **summary**: A linked order drew against a provider record, consuming it.

### `LinkedOutputPruned(H256, u64)`

- **interface**: `api.events.limitOrders.LinkedOutputPruned`
- **summary**: A provider record was removed without being drawn.

### `LinkedOutputRecorded(H256, AccountId, LinkedAsset<T::AccountId>, u64, u64)`

- **interface**: `api.events.limitOrders.LinkedOutputRecorded`
- **summary**: A provider order recorded its post-fee output for a later linked draw.

### `OrderApproved(H256, AccountId, u64)`

- **interface**: `api.events.limitOrders.OrderApproved`

### `OrderCancelled(H256, AccountId)`

- **interface**: `api.events.limitOrders.OrderCancelled`
- **summary**: A user registered a cancellation intent for their order.

### `OrderExecuted(H256, AccountId, NetUid, OrderType, u64, u64)`

- **interface**: `api.events.limitOrders.OrderExecuted`
- **summary**: A limit order was successfully executed.

### `OrderSkipped(H256, sp_runtime::DispatchError)`

- **interface**: `api.events.limitOrders.OrderSkipped`
- **summary**: An order was skipped during execution.


## `mevShield` {#pallet-mevshield}

### `EncryptedSubmitted(H256, AccountId)`

- **interface**: `api.events.mevShield.EncryptedSubmitted`
- **summary**: Encrypted wrapper accepted.

### `ExtrinsicDecodeFailed(u32)`

- **interface**: `api.events.mevShield.ExtrinsicDecodeFailed`
- **summary**: Extrinsic decode failed during on_initialize.

### `ExtrinsicDispatched(u32)`

- **interface**: `api.events.mevShield.ExtrinsicDispatched`
- **summary**: Extrinsic was successfully dispatched during on_initialize.

### `ExtrinsicDispatchFailed(u32, DispatchError)`

- **interface**: `api.events.mevShield.ExtrinsicDispatchFailed`
- **summary**: Extrinsic dispatch failed during on_initialize.

### `ExtrinsicExpired(u32)`

- **interface**: `api.events.mevShield.ExtrinsicExpired`
- **summary**: Extrinsic expired (exceeded max block lifetime).

### `ExtrinsicLifetimeSet(u32)`

- **interface**: `api.events.mevShield.ExtrinsicLifetimeSet`
- **summary**: Extrinsic lifetime was updated.

### `ExtrinsicPostponed(u32)`

- **interface**: `api.events.mevShield.ExtrinsicPostponed`
- **summary**: Extrinsic postponed due to weight limit.

### `ExtrinsicStored(u32, AccountId)`

- **interface**: `api.events.mevShield.ExtrinsicStored`
- **summary**: Encrypted extrinsic was stored for later execution.

### `ExtrinsicWeightExceeded(u32)`

- **interface**: `api.events.mevShield.ExtrinsicWeightExceeded`
- **summary**: Extrinsic exceeded the per-extrinsic weight limit and was removed.

### `MaxExtrinsicWeightSet(u64)`

- **interface**: `api.events.mevShield.MaxExtrinsicWeightSet`
- **summary**: Maximum per-extrinsic weight was updated.

### `MaxPendingExtrinsicsNumberSet(u32)`

- **interface**: `api.events.mevShield.MaxPendingExtrinsicsNumberSet`
- **summary**: Maximum pending extrinsics limit was updated.

### `OnInitializeWeightSet(u64)`

- **interface**: `api.events.mevShield.OnInitializeWeightSet`
- **summary**: Maximum on_initialize weight was updated.


## `multisig` {#pallet-multisig}

### `DepositPoked(AccountId, CallHash, u128, u128)`

- **interface**: `api.events.multisig.DepositPoked`
- **summary**: The deposit for a multisig operation has been updated/poked.

### `MultisigApproval(AccountId, Timepoint<BlockNumberFor<T>>, AccountId, CallHash)`

- **interface**: `api.events.multisig.MultisigApproval`
- **summary**: A multisig operation has been approved by someone.

### `MultisigCancelled(AccountId, Timepoint<BlockNumberFor<T>>, AccountId, CallHash)`

- **interface**: `api.events.multisig.MultisigCancelled`
- **summary**: A multisig operation has been cancelled.

### `MultisigExecuted(AccountId, Timepoint<BlockNumberFor<T>>, AccountId, CallHash, DispatchResult)`

- **interface**: `api.events.multisig.MultisigExecuted`
- **summary**: A multisig operation has been executed.

### `NewMultisig(AccountId, AccountId, CallHash)`

- **interface**: `api.events.multisig.NewMultisig`
- **summary**: A new multisig operation has begun.


## `pqKeys` {#pallet-pqkeys}

### `AccountMigrated(AccountId, subtensor_hashed::Scheme, [u8; 32])`

- **interface**: `api.events.pqKeys.AccountMigrated`
- **summary**: An existing account migrated in place to a V1 rotating Sr25519/Ed25519 wallet.

### `EcFreezeChanged(bool)`

- **interface**: `api.events.pqKeys.EcFreezeChanged`
- **summary**: The classical-authorization freeze setting changed.

### `H160Migrated(sp_core::H160, AccountId, subtensor_hashed::Scheme, [u8; 32])`

- **interface**: `api.events.pqKeys.H160Migrated`
- **summary**: An existing Ethereum H160 and its mapped account migrated in place to a V1 rotating wallet.

### `PqCommitmentBound(AccountId, KeyCommitment)`

- **interface**: `api.events.pqKeys.PqCommitmentBound`
- **summary**: An algorithm-tagged commitment was bound to a native account.

### `PqH160Bound(sp_core::H160, AccountId, PqScheme)`

- **interface**: `api.events.pqKeys.PqH160Bound`
- **summary**: An Ethereum address and its mapped native account received a PQ binding.

### `PqH160CommitmentBound(sp_core::H160, AccountId, KeyCommitment)`

- **interface**: `api.events.pqKeys.PqH160CommitmentBound`
- **summary**: An Ethereum address and its mapped native account received a commitment binding.

### `PqH160KeyRevealed(sp_core::H160, AccountId, PqScheme)`

- **interface**: `api.events.pqKeys.PqH160KeyRevealed`
- **summary**: A committed PQ public key was revealed and mirrored for an Ethereum address.

### `PqH160Recovered(sp_core::H160, AccountId, PqScheme)`

- **interface**: `api.events.pqKeys.PqH160Recovered`
- **summary**: Root governance bound or replaced an Ethereum H160's PQ key without an owner proof.

### `PqKeyBound(AccountId, PqScheme)`

- **interface**: `api.events.pqKeys.PqKeyBound`
- **summary**: An immutable PQ key was bound to a native account.

### `PqKeyRecovered(AccountId, PqScheme)`

- **interface**: `api.events.pqKeys.PqKeyRecovered`
- **summary**: Root governance bound or replaced a native account's PQ key without an owner proof.

### `PqKeyRevealed(AccountId, PqScheme)`

- **interface**: `api.events.pqKeys.PqKeyRevealed`
- **summary**: A committed PQ public key was revealed and installed on a native account.


## `preimage` {#pallet-preimage}

### `Cleared(H256)`

- **interface**: `api.events.preimage.Cleared`
- **summary**: A preimage has ben cleared.

### `Noted(H256)`

- **interface**: `api.events.preimage.Noted`
- **summary**: A preimage has been noted.

### `Requested(H256)`

- **interface**: `api.events.preimage.Requested`
- **summary**: A preimage has been requested.


## `proxy` {#pallet-proxy}

### `Announced(AccountId, AccountId, CallHashOf)`

- **interface**: `api.events.proxy.Announced`
- **summary**: An announcement was placed to make a call in the future.

### `DepositPoked(AccountId, DepositKind, u128, u128)`

- **interface**: `api.events.proxy.DepositPoked`
- **summary**: A deposit stored for proxies or announcements was poked / updated.

### `ProxyAdded(AccountId, AccountId, T::ProxyType, u32)`

- **interface**: `api.events.proxy.ProxyAdded`
- **summary**: A proxy was added.

### `ProxyExecuted(DispatchResult)`

- **interface**: `api.events.proxy.ProxyExecuted`
- **summary**: A proxy was executed correctly, with the given.

### `ProxyRemoved(AccountId, AccountId, T::ProxyType, u32)`

- **interface**: `api.events.proxy.ProxyRemoved`
- **summary**: A proxy was removed.

### `PureCreated(AccountId, AccountId, T::ProxyType, u16)`

- **interface**: `api.events.proxy.PureCreated`
- **summary**: A pure account has been created by new proxy with given disambiguation index and proxy type.

### `PureKilled(AccountId, AccountId, T::ProxyType, u16)`

- **interface**: `api.events.proxy.PureKilled`
- **summary**: A pure proxy was killed by its spawner.

### `RealPaysFeeSet(AccountId, AccountId, bool)`

- **interface**: `api.events.proxy.RealPaysFeeSet`
- **summary**: The real-pays-fee setting was updated for a proxy relationship.


## `safeMode` {#pallet-safemode}

### `CannotDeposit()`

- **interface**: `api.events.safeMode.CannotDeposit`
- **summary**: Could not hold funds for entering or extending the safe-mode.

    This error comes from the underlying `Currency`.

### `CannotRelease()`

- **interface**: `api.events.safeMode.CannotRelease`
- **summary**: Could not release funds for entering or extending the safe-mode.

    This error comes from the underlying `Currency`.

### `DepositPlaced(AccountId, u128)`

- **interface**: `api.events.safeMode.DepositPlaced`
- **summary**: An account reserved funds for either entering or extending the safe-mode.

### `DepositReleased(AccountId, u128)`

- **interface**: `api.events.safeMode.DepositReleased`
- **summary**: An account had a reserve released that was reserved.

### `DepositSlashed(AccountId, u128)`

- **interface**: `api.events.safeMode.DepositSlashed`
- **summary**: An account had reserve slashed that was reserved.

### `Entered(u32)`

- **interface**: `api.events.safeMode.Entered`
- **summary**: The safe-mode was entered until inclusively this block.

### `Exited(ExitReason)`

- **interface**: `api.events.safeMode.Exited`
- **summary**: Exited the safe-mode for a specific reason.

### `Extended(u32)`

- **interface**: `api.events.safeMode.Extended`
- **summary**: The safe-mode was extended until inclusively this block.


## `scheduler` {#pallet-scheduler}

### `AgendaIncomplete(u32)`

- **interface**: `api.events.scheduler.AgendaIncomplete`
- **summary**: Agenda is incomplete from `when`.

### `CallUnavailable(TaskAddress<BlockNumberFor<T>>, Option<TaskName>)`

- **interface**: `api.events.scheduler.CallUnavailable`
- **summary**: The call for the provided hash was not found so the task has been aborted.

### `Canceled(u32, u32)`

- **interface**: `api.events.scheduler.Canceled`
- **summary**: Canceled some task.

### `Dispatched(TaskAddress<BlockNumberFor<T>>, Option<TaskName>, DispatchResult)`

- **interface**: `api.events.scheduler.Dispatched`
- **summary**: Dispatched some task.

### `PeriodicFailed(TaskAddress<BlockNumberFor<T>>, Option<TaskName>)`

- **interface**: `api.events.scheduler.PeriodicFailed`
- **summary**: The given task was unable to be renewed since the agenda is full at that block.

### `PermanentlyOverweight(TaskAddress<BlockNumberFor<T>>, Option<TaskName>)`

- **interface**: `api.events.scheduler.PermanentlyOverweight`
- **summary**: The given task can never be executed since it is overweight.

### `RetryCancelled(TaskAddress<BlockNumberFor<T>>, Option<TaskName>)`

- **interface**: `api.events.scheduler.RetryCancelled`
- **summary**: Cancel a retry configuration for some task.

### `RetryFailed(TaskAddress<BlockNumberFor<T>>, Option<TaskName>)`

- **interface**: `api.events.scheduler.RetryFailed`
- **summary**: The given task was unable to be retried since the agenda is full at that block or there was not enough weight to reschedule it.

### `RetrySet(TaskAddress<BlockNumberFor<T>>, Option<TaskName>, u32, u8)`

- **interface**: `api.events.scheduler.RetrySet`
- **summary**: Set a retry configuration for some task.

### `Scheduled(u32, u32)`

- **interface**: `api.events.scheduler.Scheduled`
- **summary**: Scheduled some task.


## `subtensorModule` {#pallet-subtensormodule}

### `ActivityCutoffFactorMilliSet(NetUid, u32)`

- **interface**: `api.events.subtensorModule.ActivityCutoffFactorMilliSet`
- **summary**: Activity-cutoff factor (per-mille) set on a subnet by its owner.

### `ActivityCutoffSet(NetUid, u16)`

- **interface**: `api.events.subtensorModule.ActivityCutoffSet`
- **summary**: an activity cutoff is set for a subnet.

### `AddStakeBurn(NetUid, AccountId, TaoBalance, AlphaBalance)`

- **interface**: `api.events.subtensorModule.AddStakeBurn`
- **summary**: "Add stake and burn" event: alpha token was purchased and burned.

### `AdjustmentAlphaSet(NetUid, u64)`

- **interface**: `api.events.subtensorModule.AdjustmentAlphaSet`
- **summary**: setting the adjustment alpha on a subnet.

### `AdjustmentIntervalSet(NetUid, u16)`

- **interface**: `api.events.subtensorModule.AdjustmentIntervalSet`
- **summary**: the adjustment interval is set for a subnet.

### `AdminFreezeWindowSet(u16)`

- **interface**: `api.events.subtensorModule.AdminFreezeWindowSet`
- **summary**: setting the admin freeze window length (last N blocks of tempo)

### `AllBalanceUnstakedAndTransferredToNewColdkey(AccountId, AccountId, AccountId,>>::Balance)`

- **interface**: `api.events.subtensorModule.AllBalanceUnstakedAndTransferredToNewColdkey`
- **summary**: All balance of a hotkey has been unstaked and transferred to a new coldkey

### `AlphaBurned(AccountId, AccountId, AlphaBalance, NetUid)`

- **interface**: `api.events.subtensorModule.AlphaBurned`
- **summary**: Alpha have been burned without reducing AlphaOut.

    **Parameters:**

    (coldkey, hotkey, amount, subnet_id)

### `AlphaRecycled(AccountId, AccountId, AlphaBalance, NetUid)`

- **interface**: `api.events.subtensorModule.AlphaRecycled`
- **summary**: Alpha has been recycled, reducing AlphaOut on a subnet.

    **Parameters:**

    (coldkey, hotkey, amount, subnet_id)

### `AlphaSigmoidSteepnessSet(NetUid, i16)`

- **interface**: `api.events.subtensorModule.AlphaSigmoidSteepnessSet`
- **summary**: steepness of the sigmoid used to compute alpha values.

### `ArbitrationPeriodExtended(AccountId)`

- **interface**: `api.events.subtensorModule.ArbitrationPeriodExtended`
- **summary**: The arbitration period has been extended

### `AutoParentDelegationEnabledSet(AccountId, bool)`

- **interface**: `api.events.subtensorModule.AutoParentDelegationEnabledSet`
- **summary**: A root validator toggled the "auto parent delegation" flag.

### `AutoStakeAdded(NetUid, AccountId, AccountId, AccountId, AlphaBalance)`

- **interface**: `api.events.subtensorModule.AutoStakeAdded`
- **summary**: Auto-staking hotkey received stake

### `AutoStakeDestinationSet(AccountId, NetUid, AccountId)`

- **interface**: `api.events.subtensorModule.AutoStakeDestinationSet`
- **summary**: The auto stake destination has been set.

    - **coldkey**: The account ID of the coldkey.
    - **netuid**: The network identifier.
    - **hotkey**: The account ID of the hotkey.

### `AxonServed(NetUid, AccountId)`

- **interface**: `api.events.subtensorModule.AxonServed`
- **summary**: the axon server information is added to the network.

### `BasketAlphaWrittenOff(AccountId, NetUid, AlphaBalance)`

- **interface**: `api.events.subtensorModule.BasketAlphaWrittenOff`
- **summary**: A terminally untradeable basket alpha slice was explicitly written off. This is distinct from a swap/transfer failure: only a pool too shallow to execute any sale is eligible, and removing the exact slice preserves every holder's fund proportion. Appended to preserve existing SCALE event indices.

### `BasketClaimDustSkipped(AccountId, AccountId, u32, TaoBalance)`

- **interface**: `api.events.subtensorModule.BasketClaimDustSkipped`
- **summary**: A root claim skipped `rows` dust rows of the fund: rows whose whole holding was worth less than `min(BasketClaimRowDustCapTao, BasketClaimRowDustBps × anchored NAV)`, or whose slice for this claimant was worth less than `BasketClaimSliceDustTao`, each worth at most `BasketClaimForfeitCapTao` for this claimant, all at the anchored (fast-EMA-capped) mark. Those rows were neither sold nor paid. The claim burned the whole entitlement, so the claimant's slices of those rows — about `forfeited_tao_est` at the pre-sale realizable quote — stay in the fund for the remaining holders.

### `BasketClaimed(AccountId, AccountId, TaoBalance)`

- **interface**: `api.events.subtensorModule.BasketClaimed`
- **summary**: A staker redeemed (claimed) their owed share of a validator's beta basket: their pro-rata fraction of every holding was realized as `tao` and staked onto their root position.

### `BasketDeposited(AccountId, TaoBalance, u64)`

- **interface**: `api.events.subtensorModule.BasketDeposited`
- **summary**: A validator's beta basket (fund) received a dividend deposit: the dividend alpha was credited in place to the fund's holding on the subnet it was earned on, adding `tao` of realizable NAV to the fund and minting `shares` fund shares at the pre-deposit NAV.

### `BasketHoldingConverted(AccountId, NetUid, TaoBalance)`

- **interface**: `api.events.subtensorModule.BasketHoldingConverted`
- **summary**: A validator's basket holding on a dissolving subnet was converted into the fund's root (TAO) slot. Fund shares and staker entitlements are unaffected.

### `BasketRedeemed(AccountId, AccountId, u64, TaoBalance, u64)`

- **interface**: `api.events.subtensorModule.BasketRedeemed`
- **summary**: A holder redeemed `shares` of a validator's beta basket directly to their free TAO balance.

### `BasketStakedIn(AccountId, AccountId, TaoBalance, TaoBalance, u64)`

- **interface**: `api.events.subtensorModule.BasketStakedIn`
- **summary**: A staker deposited TAO from their balance directly into a validator's beta basket: the TAO was split across the fund's current holdings by value (or held as the root cash slot of an empty fund) and `shares` fund shares were credited to the staker via their claimed watermark.

### `BasketSwapped(AccountId, NetUid, NetUid, AlphaBalance, TaoBalance, AlphaBalance)`

- **interface**: `api.events.subtensorModule.BasketSwapped`
- **summary**: A validator rebalanced its beta basket: `alpha_sold` of `origin_netuid` was sold for `tao_mid` TAO, which bought `alpha_bought` of `destination_netuid`. Fund shares and staker entitlements are unaffected; only the fund's composition changed.

### `BatchCompletedWithErrors()`

- **interface**: `api.events.subtensorModule.BatchCompletedWithErrors`
- **summary**: A batch extrinsic completed but with some errors.

### `BatchWeightItemFailed(NetUid, sp_runtime::DispatchError)`

- **interface**: `api.events.subtensorModule.BatchWeightItemFailed`
- **summary**: A weight set among a batch of weights failed.

    - **netuid**: The netuid of the batch item that failed.
    - **error**: The dispatch error emitted by the failed item.

### `BatchWeightsCompleted(Vec<Compact<NetUid>>, AccountId)`

- **interface**: `api.events.subtensorModule.BatchWeightsCompleted`
- **summary**: A batch of weights (or commits) have been force-set.

    - **netuids**: The netuids these weights were successfully set/committed for.
    - **who**: The hotkey that set this batch.

### `BetaBaselineStamped(AccountId)`

- **interface**: `api.events.subtensorModule.BetaBaselineStamped`
- **summary**: A fund's frozen display baseline was stamped at its first share mint: its index-spliced display and total-return stake prices start at the current index levels from this block on (see `BetaBaseline` storage). Appended to preserve existing SCALE event indices.

### `BondsMovingAverageSet(NetUid, u64)`

- **interface**: `api.events.subtensorModule.BondsMovingAverageSet`
- **summary**: bonds moving average is set for a subnet.

### `BondsPenaltySet(NetUid, u16)`

- **interface**: `api.events.subtensorModule.BondsPenaltySet`
- **summary**: bonds penalty is set for a subnet.

### `BondsResetOnSet(NetUid, bool)`

- **interface**: `api.events.subtensorModule.BondsResetOnSet`
- **summary**: bonds reset is set for a subnet.

### `BulkBalancesSet(u16, u16)`

- **interface**: `api.events.subtensorModule.BulkBalancesSet`
- **summary**: bulk balances have been set (placeholder: this event is currently unused).

### `BulkNeuronsRegistered(u16, u16)`

- **interface**: `api.events.subtensorModule.BulkNeuronsRegistered`
- **summary**: multiple uids have been concurrently registered.

### `BurnHalfLifeSet(NetUid, u16)`

- **interface**: `api.events.subtensorModule.BurnHalfLifeSet`
- **summary**: Burn half-life set for neuron registration.

### `BurnIncreaseMultSet(NetUid, U64F64)`

- **interface**: `api.events.subtensorModule.BurnIncreaseMultSet`
- **summary**: Burn increase multiplier set for neuron registration.

### `BurnSet(NetUid, TaoBalance)`

- **interface**: `api.events.subtensorModule.BurnSet`
- **summary**: setting burn on a network.

### `ChainIdentitySet(AccountId)`

- **interface**: `api.events.subtensorModule.ChainIdentitySet`
- **summary**: The identity of a coldkey has been set

### `ChildKeyTakeSet(AccountId, PerU16)`

- **interface**: `api.events.subtensorModule.ChildKeyTakeSet`
- **summary**: childkey take set

### `ColdkeySwapAllowedFromSet(AccountId, Option<T::AccountId>)`

- **interface**: `api.events.subtensorModule.ColdkeySwapAllowedFromSet`
- **summary**: A destination coldkey updated which source coldkey is permitted to swap into it.

### `ColdkeySwapAnnounced(AccountId, H256)`

- **interface**: `api.events.subtensorModule.ColdkeySwapAnnounced`
- **summary**: A coldkey swap announcement has been made.

### `ColdkeySwapAnnouncementDelaySet(u32)`

- **interface**: `api.events.subtensorModule.ColdkeySwapAnnouncementDelaySet`
- **summary**: The coldkey swap announcement delay has been set.

### `ColdkeySwapCleared(AccountId)`

- **interface**: `api.events.subtensorModule.ColdkeySwapCleared`
- **summary**: A coldkey swap announcement has been cleared.

### `ColdkeySwapDisputed(AccountId)`

- **interface**: `api.events.subtensorModule.ColdkeySwapDisputed`
- **summary**: A coldkey swap has been disputed.

### `ColdkeySwapped(AccountId, AccountId)`

- **interface**: `api.events.subtensorModule.ColdkeySwapped`
- **summary**: A coldkey has been swapped.

### `ColdkeySwapReannouncementDelaySet(u32)`

- **interface**: `api.events.subtensorModule.ColdkeySwapReannouncementDelaySet`
- **summary**: The coldkey swap reannouncement delay has been set.

### `ColdkeySwapReset(AccountId)`

- **interface**: `api.events.subtensorModule.ColdkeySwapReset`
- **summary**: A coldkey swap has been reset.

### `CollateralLocked(NetUid, AccountId, AlphaBalance, AlphaBalance)`

- **interface**: `api.events.subtensorModule.CollateralLocked`
- **summary**: Miner collateral was staked and locked (at registration or via `add_collateral`). Appended at the end of the enum to avoid shifting existing event indices.

### `CommitRevealEnabled(NetUid, bool)`

- **interface**: `api.events.subtensorModule.CommitRevealEnabled`
- **summary**: Commit-Reveal has been successfully toggled.

    - **netuid**: The network identifier.
    - **Enabled**: Is Commit-Reveal enabled.

### `CommitRevealPeriodsSet(NetUid, u64)`

- **interface**: `api.events.subtensorModule.CommitRevealPeriodsSet`
- **summary**: Commit-Reveal periods has been successfully set.

    - **netuid**: The network identifier.
    - **periods**: The number of epochs before the reveal.

### `CommitRevealVersionSet(u16)`

- **interface**: `api.events.subtensorModule.CommitRevealVersionSet`
- **summary**: Commit Reveal Weights version has been updated.

    - **version**: The required version.

### `CRV3WeightsCommitted(AccountId, NetUidStorageIndex, H256)`

- **interface**: `api.events.subtensorModule.CRV3WeightsCommitted`
- **summary**: Commit-reveal v3 weights have been successfully committed.

    - **who**: The account ID of the user committing the weights.
    - **netuid**: The network identifier.
    - **commit_hash**: The hash representing the committed weights.

### `CRV3WeightsRevealed(NetUid, AccountId)`

- **interface**: `api.events.subtensorModule.CRV3WeightsRevealed`
- **summary**: CRV3 Weights have been successfully revealed.

    - **netuid**: The network identifier.
    - **who**: The account ID of the user revealing the weights.

### `DefaultTakeSet(PerU16)`

- **interface**: `api.events.subtensorModule.DefaultTakeSet`
- **summary**: the default take is set.

### `DelegateAdded(AccountId, AccountId, PerU16)`

- **interface**: `api.events.subtensorModule.DelegateAdded`
- **summary**: a hotkey has become a delegate.

### `DifficultySet(NetUid, u64)`

- **interface**: `api.events.subtensorModule.DifficultySet`
- **summary**: the difficulty has been set for a subnet.

### `DissolveNetworkScheduled(AccountId, NetUid, u32)`

- **interface**: `api.events.subtensorModule.DissolveNetworkScheduled`
- **summary**: A dissolve network extrinsic scheduled.

### `DissolveNetworkScheduleDurationSet(u32)`

- **interface**: `api.events.subtensorModule.DissolveNetworkScheduleDurationSet`
- **summary**: The duration of dissolve network has been set

### `EpochConsensusSet(NetUid, EpochConsensus)`

- **interface**: `api.events.subtensorModule.EpochConsensusSet`
- **summary**: The subnet owner or root selected a new epoch reward algorithm.

### `EpochDeferred(NetUid, u64, u64)`

- **interface**: `api.events.subtensorModule.EpochDeferred`
- **summary**: An epoch slot was deferred to the next block due to the per-block epoch cap.

### `EpochSkipped(NetUid, u64)`

- **interface**: `api.events.subtensorModule.EpochSkipped`
- **summary**: Epoch execution skipped by `is_epoch_input_state_consistent` returned false or other errors.

### `EpochTriggered(NetUid, AccountId, u64)`

- **interface**: `api.events.subtensorModule.EpochTriggered`
- **summary**: Owner manually triggered an epoch for their subnet.

### `EvmKeyAssociated(NetUid, AccountId, H160, u64)`

- **interface**: `api.events.subtensorModule.EvmKeyAssociated`
- **summary**: An EVM key has been associated with a hotkey.

### `Faucet(AccountId, u64)`

- **interface**: `api.events.subtensorModule.Faucet`
- **summary**: the faucet it called on the test net.

### `FirstEmissionBlockNumberSet(NetUid, u64)`

- **interface**: `api.events.subtensorModule.FirstEmissionBlockNumberSet`
- **summary**: FirstEmissionBlockNumber is set via start call extrinsic

    **Parameters:**

    netuid block number

### `GammaDepositClosed(NetUid, AccountId, AccountId)`

- **interface**: `api.events.subtensorModule.GammaDepositClosed`
- **summary**: A gamma deposit was closed, releasing its hotkey.

### `GammaDepositDailySpendCapSet(NetUid, AccountId, AccountId, Option<GammaBalance>)`

- **interface**: `api.events.subtensorModule.GammaDepositDailySpendCapSet`
- **summary**: A gamma deposit's daily spend cap was set.

### `GammaDeposited(NetUid, AccountId, AccountId, Option<GammaBalance>, GammaBalance)`

- **interface**: `api.events.subtensorModule.GammaDeposited`
- **summary**: Gamma moved from a coldkey's balance to its deposit at a hotkey.

### `GammaDepositSpenderSet(NetUid, AccountId, AccountId, AccountId)`

- **interface**: `api.events.subtensorModule.GammaDepositSpenderSet`
- **summary**: A gamma deposit's spender was set (deprecated: deposits have no spender).

### `GammaEmissionMinted(NetUid, NetUid, AccountId, AccountId, AlphaBalance, TaoBalance, AlphaBalance, TaoBalance, GammaBalance)`

- **interface**: `api.events.subtensorModule.GammaEmissionMinted`
- **summary**: A subnet's gamma share minted gamma on its target.

### `GammaMinted(NetUid, AccountId, AccountId, Option<GammaBalance>, TaoBalance, AlphaBalance, TaoBalance, GammaBalance)`

- **interface**: `api.events.subtensorModule.GammaMinted`
- **summary**: Gamma was minted for burned alpha.

### `GammaMoved(NetUid, AccountId, AccountId, AccountId, GammaBalance)`

- **interface**: `api.events.subtensorModule.GammaMoved`
- **summary**: Gamma moved between two of a coldkey's deposits.

### `GammaSpendSkipped(NetUid, AccountId, AccountId, GammaBalance, [u8; 32], sp_runtime::DispatchError)`

- **interface**: `api.events.subtensorModule.GammaSpendSkipped`
- **summary**: A spend entry was skipped, and spent nothing (deprecated: spends are not batched).

### `GammaSpent(NetUid, AccountId, AccountId, GammaBalance)`

- **interface**: `api.events.subtensorModule.GammaSpent`
- **summary**: A hotkey spent gamma from its deposit at a service; the gamma is burned.

### `GammaTransferred(NetUid, AccountId, AccountId, Option<T::AccountId>, Option<T::AccountId>, GammaBalance)`

- **interface**: `api.events.subtensorModule.GammaTransferred`
- **summary**: Gamma sent from one coldkey to another.

### `GammaWithdrawn(NetUid, AccountId, AccountId, GammaBalance)`

- **interface**: `api.events.subtensorModule.GammaWithdrawn`
- **summary**: Gamma moved from a coldkey's deposit at a hotkey to its balance.

### `HotkeyDisassociated(AccountId, AccountId)`

- **interface**: `api.events.subtensorModule.HotkeyDisassociated`
- **summary**: A coldkey released a hotkey it owned.

### `HotkeySwapped(AccountId, AccountId, AccountId)`

- **interface**: `api.events.subtensorModule.HotkeySwapped`
- **summary**: the hotkey is swapped

### `HotkeySwappedOnSubnet(AccountId, AccountId, AccountId, NetUid)`

- **interface**: `api.events.subtensorModule.HotkeySwappedOnSubnet`
- **summary**: the hotkey is swapped

### `HotkeySwapStakeRetained(AccountId, AccountId, AccountId, NetUid)`

- **interface**: `api.events.subtensorModule.HotkeySwapStakeRetained`
- **summary**: The validator swapped, but this delegator's stake could not follow without growing its staking list. On root, basket credits follow the new hotkey.

### `ImmunityPeriodSet(NetUid, u16)`

- **interface**: `api.events.subtensorModule.ImmunityPeriodSet`
- **summary**: immunity period is set for a subnet.

### `IncentiveAlphaEmittedToMiners(NetUidStorageIndex, Vec<AlphaBalance>)`

- **interface**: `api.events.subtensorModule.IncentiveAlphaEmittedToMiners`
- **summary**: End-of-epoch miner incentive alpha by UID

### `KappaSet(NetUid, u16)`

- **interface**: `api.events.subtensorModule.KappaSet`
- **summary**: Kappa is set for a subnet.

### `LendingBuyLongLockReduced(AccountId, AccountId, NetUid, AlphaBalance)`

- **interface**: `api.events.subtensorModule.LendingBuyLongLockReduced`
- **summary**: A buying long's collateral sale reduced its conviction lock.

### `LiquidAlphaConsensusModeSet(NetUid, ConsensusMode)`

- **interface**: `api.events.subtensorModule.LiquidAlphaConsensusModeSet`
- **summary**: A subnet's liquid-alpha consensus mode was updated. Appended to preserve existing SCALE event indices.

### `LockMoved(AccountId, AccountId, AccountId, NetUid)`

- **interface**: `api.events.subtensorModule.LockMoved`
- **summary**: Stake has been unlocked from a hotkey on a subnet.

### `MaxAllowedUidsSet(NetUid, u16)`

- **interface**: `api.events.subtensorModule.MaxAllowedUidsSet`
- **summary**: max allowed uids has been set for a subnetwork.

### `MaxAllowedValidatorsSet(NetUid, u16)`

- **interface**: `api.events.subtensorModule.MaxAllowedValidatorsSet`
- **summary**: setting the max number of allowed validators on a subnet.

### `MaxBurnSet(NetUid, TaoBalance)`

- **interface**: `api.events.subtensorModule.MaxBurnSet`
- **summary**: setting max burn on a network.

### `MaxChildKeyTakeSet(PerU16)`

- **interface**: `api.events.subtensorModule.MaxChildKeyTakeSet`
- **summary**: maximum childkey take set

### `MaxDelegateTakeSet(PerU16)`

- **interface**: `api.events.subtensorModule.MaxDelegateTakeSet`
- **summary**: maximum delegate take is set by sudo/admin transaction

### `MaxDifficultySet(NetUid, u64)`

- **interface**: `api.events.subtensorModule.MaxDifficultySet`
- **summary**: setting max difficulty on a network.

### `MaxEpochsPerBlockSet(u8)`

- **interface**: `api.events.subtensorModule.MaxEpochsPerBlockSet`
- **summary**: setting the per-block epoch cap (dynamic tempo throttle).

### `MaxRegistrationsPerBlockSet(NetUid, u16)`

- **interface**: `api.events.subtensorModule.MaxRegistrationsPerBlockSet`
- **summary**: we set max registrations per block.

### `MaxTimelockedCommitsPerHotkeySet(NetUid, u8)`

- **interface**: `api.events.subtensorModule.MaxTimelockedCommitsPerHotkeySet`
- **summary**: Maximum Yuma timelocked commits per hotkey and queue epoch was set.

### `MaxWeightLimitSet(NetUid, u16)`

- **interface**: `api.events.subtensorModule.MaxWeightLimitSet`
- **summary**: max weight limit has been set for a subnet (deprecated: this event is unused).

### `MechWeightDelegateSet(NetUid, MechId, AccountId, Option<T::AccountId>)`

- **interface**: `api.events.subtensorModule.MechWeightDelegateSet`
- **summary**: A validator changed its weight delegate on one mechanism.

### `MinAllowedUidsSet(NetUid, u16)`

- **interface**: `api.events.subtensorModule.MinAllowedUidsSet`
- **summary**: The minimum allowed UIDs for a subnet have been set.

### `MinAllowedWeightSet(NetUid, u16)`

- **interface**: `api.events.subtensorModule.MinAllowedWeightSet`
- **summary**: minimum allowed weight is set for a subnet.

### `MinBurnSet(NetUid, TaoBalance)`

- **interface**: `api.events.subtensorModule.MinBurnSet`
- **summary**: setting min burn on a network.

### `MinChildKeyTakePerSubnetSet(NetUid, PerU16)`

- **interface**: `api.events.subtensorModule.MinChildKeyTakePerSubnetSet`
- **summary**: subnet-specific minimum childkey take set

### `MinChildKeyTakeSet(PerU16)`

- **interface**: `api.events.subtensorModule.MinChildKeyTakeSet`
- **summary**: minimum childkey take set

### `MinCollateralSet(NetUid, AccountId, AlphaBalance)`

- **interface**: `api.events.subtensorModule.MinCollateralSet`
- **summary**: A miner set the self-maintaining collateral floor for a hotkey.

### `MinDelegateTakeSet(PerU16)`

- **interface**: `api.events.subtensorModule.MinDelegateTakeSet`
- **summary**: minimum delegate take is set by sudo/admin transaction

### `MinDifficultySet(NetUid, u64)`

- **interface**: `api.events.subtensorModule.MinDifficultySet`
- **summary**: setting min difficulty on a network.

### `MinNonImmuneUidsSet(NetUid, u16)`

- **interface**: `api.events.subtensorModule.MinNonImmuneUidsSet`
- **summary**: The minimum allowed non-Immune UIDs has been set.

### `NetworkAdded(NetUid, u16)`

- **interface**: `api.events.subtensorModule.NetworkAdded`
- **summary**: a new network is added.

### `NetworkDissolveCleanupCompleted(NetUid)`

- **interface**: `api.events.subtensorModule.NetworkDissolveCleanupCompleted`
- **summary**: data for a dissolved network has been cleaned up.

### `NetworkImmunityPeriodSet(u64)`

- **interface**: `api.events.subtensorModule.NetworkImmunityPeriodSet`
- **summary**: the network immunity period is set.

### `NetworkLockCostReductionIntervalSet(u64)`

- **interface**: `api.events.subtensorModule.NetworkLockCostReductionIntervalSet`
- **summary**: the lock cost reduction is set

### `NetworkMinLockCostSet(TaoBalance)`

- **interface**: `api.events.subtensorModule.NetworkMinLockCostSet`
- **summary**: the network minimum locking cost is set.

### `NetworkRateLimitSet(u64)`

- **interface**: `api.events.subtensorModule.NetworkRateLimitSet`
- **summary**: the network creation rate limit is set.

### `NetworkRegistrationCancelled(AccountId, AccountId, u32, DispatchError)`

- **interface**: `api.events.subtensorModule.NetworkRegistrationCancelled`
- **summary**: A queued registration failed terminally; its escrow was refunded or its pre-upgrade balance lock was released. No subnet was created.

### `NetworkRegistrationQueued(AccountId, AccountId, u16, Option<SubnetIdentityOfV3>, TaoBalance, U64F64, u64)`

- **interface**: `api.events.subtensorModule.NetworkRegistrationQueued`
- **summary**: A network registration cost has been queued.

### `NetworkRemoved(NetUid)`

- **interface**: `api.events.subtensorModule.NetworkRemoved`
- **summary**: a network is removed.

### `NeuronRegistered(NetUid, u16, AccountId)`

- **interface**: `api.events.subtensorModule.NeuronRegistered`
- **summary**: a new neuron account has been registered to the chain.

### `NullUidsPruningProgress(NetUid, u16, u16, u16, u32)`

- **interface**: `api.events.subtensorModule.NullUidsPruningProgress`
- **summary**: A bounded explicit pruning step either cancelled queued weights or removed UIDs.

### `OwnerHyperparamRateLimitSet(u16)`

- **interface**: `api.events.subtensorModule.OwnerHyperparamRateLimitSet`
- **summary**: setting the owner hyperparameter rate limit in epochs

### `PerpetualLockUpdated(AccountId, NetUid, bool)`

- **interface**: `api.events.subtensorModule.PerpetualLockUpdated`
- **summary**: A coldkey's perpetual lock flag was updated.

### `PoolLiquidityTaxBpsSet(u16)`

- **interface**: `api.events.subtensorModule.PoolLiquidityTaxBpsSet`
- **summary**: Root set the annual pool liquidity tax rate in basis points.

### `PoolLiquidityTaxed(NetUid, u64, u64, TaoBalance, AlphaBalance)`

- **interface**: `api.events.subtensorModule.PoolLiquidityTaxed`
- **summary**: Aggregated pool liquidity tax summary emitted at subnet epoch or dissolution.

### `PowRegistrationAllowed(NetUid, bool)`

- **interface**: `api.events.subtensorModule.PowRegistrationAllowed`
- **summary**: POW registration is allowed/disallowed for a subnet.

### `PrometheusServed(NetUid, AccountId)`

- **interface**: `api.events.subtensorModule.PrometheusServed`
- **summary**: the prometheus server information is added to the network.

### `RAORecycledForRegistrationSet(NetUid, TaoBalance)`

- **interface**: `api.events.subtensorModule.RAORecycledForRegistrationSet`
- **summary**: setting the RAO recycled for registration.

### `RegistrationAllowed(NetUid, bool)`

- **interface**: `api.events.subtensorModule.RegistrationAllowed`
- **summary**: registration is allowed/disallowed for a subnet.

### `RegistrationPerIntervalSet(NetUid, u16)`

- **interface**: `api.events.subtensorModule.RegistrationPerIntervalSet`
- **summary**: registration per interval is set for a subnet.

### `RejectLockedAlphaUpdated(AccountId, bool)`

- **interface**: `api.events.subtensorModule.RejectLockedAlphaUpdated`
- **summary**: A coldkey's reject locked alpha account flag was updated.

### `RejectStakingHotkeyGrowthUpdated(AccountId, bool)`

- **interface**: `api.events.subtensorModule.RejectStakingHotkeyGrowthUpdated`
- **summary**: The coldkey changed its third-party staking-list growth preference.

### `RhoSet(NetUid, u16)`

- **interface**: `api.events.subtensorModule.RhoSet`
- **summary**: Rho value is set.

### `RootClaimed(AccountId, TaoBalance)`

- **interface**: `api.events.subtensorModule.RootClaimed`
- **summary**: Root emissions have been claimed for a coldkey on all subnets and hotkeys.

### `RootWeightsSet(u16)`

- **interface**: `api.events.subtensorModule.RootWeightsSet`
- **summary**: Retired (kept for SCALE index stability): emitted by the removed `set_root_weights` extrinsic. Never emitted on current runtimes.

### `ScalingLawPowerSet(NetUid, u16)`

- **interface**: `api.events.subtensorModule.ScalingLawPowerSet`
- **summary**: the scaling law power has been set for a subnet.

### `ServiceRemoved(NetUid, AccountId)`

- **interface**: `api.events.subtensorModule.ServiceRemoved`
- **summary**: A hotkey's service was removed from a subnet.

### `ServiceSet(NetUid, AccountId, BoundedVec<u8, ConstU32<MAX_SERVICE_URL_LEN>>)`

- **interface**: `api.events.subtensorModule.ServiceSet`
- **summary**: A hotkey's service was set on a subnet.

### `ServingRateLimitSet(NetUid, u64)`

- **interface**: `api.events.subtensorModule.ServingRateLimitSet`
- **summary**: setting the prometheus serving rate limit.

### `SetChildren(AccountId, NetUid, Vec<(u64, T::AccountId)>)`

- **interface**: `api.events.subtensorModule.SetChildren`
- **summary**: The children of a hotkey have been set

### `SetChildrenScheduled(AccountId, NetUid, u64, Vec<(u64, T::AccountId)>)`

- **interface**: `api.events.subtensorModule.SetChildrenScheduled`
- **summary**: Setting of children of a hotkey have been scheduled

### `SharePoolDenominatorReconciled(AccountId, NetUid)`

- **interface**: `api.events.subtensorModule.SharePoolDenominatorReconciled`
- **summary**: A share pool's denominator was rewritten to the sum of its live shares, so every member is quoted exactly its fraction of the pool value.

### `StakeAdded(AccountId, AccountId, TaoBalance, AlphaBalance, NetUid, u64)`

- **interface**: `api.events.subtensorModule.StakeAdded`
- **summary**: stake has been transferred from the a coldkey account onto the hotkey staking account.

### `StakeAndHotkeyTransferred(AccountId, AccountId, AccountId, AccountId, NetUid, NetUid, TaoBalance)`

- **interface**: `api.events.subtensorModule.StakeAndHotkeyTransferred`
- **summary**: Stake has been transferred from one coldkey to another, landing on a different hotkey (and optionally a different subnet).

### `StakeLocked(AccountId, AccountId, NetUid, AlphaBalance)`

- **interface**: `api.events.subtensorModule.StakeLocked`
- **summary**: Stake has been locked to a hotkey on a subnet.

### `StakeMoved(AccountId, AccountId, NetUid, AccountId, NetUid, TaoBalance)`

- **interface**: `api.events.subtensorModule.StakeMoved`
- **summary**: stake has been moved from origin (hotkey, subnet ID) to destination (hotkey, subnet ID) of this amount (in TAO).

### `StakeRemoved(AccountId, AccountId, TaoBalance, AlphaBalance, NetUid, u64)`

- **interface**: `api.events.subtensorModule.StakeRemoved`
- **summary**: stake has been removed from the hotkey staking account onto the coldkey account.

### `StakerYieldHalfLifeBlocksSet(u64)`

- **interface**: `api.events.subtensorModule.StakerYieldHalfLifeBlocksSet`
- **summary**: Root changed the EMA half-life of the measured alpha-staker yield.

### `StakerYieldSample(NetUid, AlphaBalance, AlphaBalance, u32, u32)`

- **interface**: `api.events.subtensorModule.StakerYieldSample`
- **summary**: One epoch sample of measured alpha-staker yield was recorded and EMA'd.

### `StakeSwapped(AccountId, AccountId, NetUid, NetUid, TaoBalance)`

- **interface**: `api.events.subtensorModule.StakeSwapped`
- **summary**: Stake has been swapped from one subnet to another for the same coldkey-hotkey pair.

    **Parameters:**

    (coldkey, hotkey, origin_netuid, destination_netuid, amount)

### `StakeThresholdSet(u64)`

- **interface**: `api.events.subtensorModule.StakeThresholdSet`
- **summary**: min stake is set for validators to set weights.

### `StakeTransferred(AccountId, AccountId, AccountId, NetUid, NetUid, TaoBalance)`

- **interface**: `api.events.subtensorModule.StakeTransferred`
- **summary**: Stake has been transferred from one coldkey to another on the same subnet.

    **Parameters:**

    (origin_coldkey, destination_coldkey, hotkey, origin_netuid, destination_netuid, amount)

### `StakeUnlocked(AccountId, AccountId, NetUid, AlphaBalance)`

- **interface**: `api.events.subtensorModule.StakeUnlocked`
- **summary**: Stake has been unlocked from a hotkey on a subnet.

### `StartCallDelaySet(u64)`

- **interface**: `api.events.subtensorModule.StartCallDelaySet`
- **summary**: the start call delay is set.

### `SubnetEmissionWeightsSet(NetUid, Vec<u64>)`

- **interface**: `api.events.subtensorModule.SubnetEmissionWeightsSet`
- **summary**: The subnet owner or root set the subnet's emission weight vector.

### `SubnetGammaEmissionSet(NetUid, Vec<(NetUid, u64)>)`

- **interface**: `api.events.subtensorModule.SubnetGammaEmissionSet`
- **summary**: A subnet's gamma shares were set.

### `SubnetIdentityRemoved(NetUid)`

- **interface**: `api.events.subtensorModule.SubnetIdentityRemoved`
- **summary**: The identity of a subnet has been removed

### `SubnetIdentitySet(NetUid)`

- **interface**: `api.events.subtensorModule.SubnetIdentitySet`
- **summary**: The identity of a subnet has been set

### `SubnetLeaseCreated(AccountId, LeaseId, NetUid, Option<BlockNumberFor<T>>)`

- **interface**: `api.events.subtensorModule.SubnetLeaseCreated`
- **summary**: A subnet lease has been created.

### `SubnetLeaseDividendsDistributed(LeaseId, AccountId, AlphaBalance)`

- **interface**: `api.events.subtensorModule.SubnetLeaseDividendsDistributed`
- **summary**: Subnet lease dividends have been distributed.

### `SubnetLeaseDividendSkipped(LeaseId, AccountId, AlphaBalance)`

- **interface**: `api.events.subtensorModule.SubnetLeaseDividendSkipped`
- **summary**: A contributor's lease dividends could not be transferred this interval. The amount is recorded against that contributor and retried at the next distribution.

### `SubnetLeaseTerminated(AccountId, NetUid)`

- **interface**: `api.events.subtensorModule.SubnetLeaseTerminated`
- **summary**: A subnet lease has been terminated.

### `SubnetLimitSet(u16)`

- **interface**: `api.events.subtensorModule.SubnetLimitSet`
- **summary**: the maximum number of subnets is set

### `SubnetOwnerChanged(NetUid, AccountId, AccountId)`

- **interface**: `api.events.subtensorModule.SubnetOwnerChanged`
- **summary**: Subnet ownership was reassigned by lock conviction.

### `SubnetOwnerCutSet(u16)`

- **interface**: `api.events.subtensorModule.SubnetOwnerCutSet`
- **summary**: the subnet owner cut is set.

### `SubnetOwnerHotkeySet(NetUid, AccountId)`

- **interface**: `api.events.subtensorModule.SubnetOwnerHotkeySet`
- **summary**: The owner hotkey for a subnet has been set.

    **Parameters:**

    (netuid, new_hotkey)

### `SubnetOwnerRemark(NetUid, AccountId, Vec<u8>)`

- **interface**: `api.events.subtensorModule.SubnetOwnerRemark`
- **summary**: A subnet owner published a bounded, per-subnet rate-limited remark.

### `Sudid(DispatchResult)`

- **interface**: `api.events.subtensorModule.Sudid`
- **summary**: a sudo call is done.

### `SymbolUpdated(NetUid, Vec<u8>)`

- **interface**: `api.events.subtensorModule.SymbolUpdated`
- **summary**: The symbol for a subnet has been updated.

### `TakeDecreased(AccountId, AccountId, PerU16)`

- **interface**: `api.events.subtensorModule.TakeDecreased`
- **summary**: the take for a delegate is decreased.

### `TakeIncreased(AccountId, AccountId, PerU16)`

- **interface**: `api.events.subtensorModule.TakeIncreased`
- **summary**: the take for a delegate is increased.

### `TaoRemovalModeSet(TaoRemovalMode)`

- **interface**: `api.events.subtensorModule.TaoRemovalModeSet`
- **summary**: Root set the global TAO removal mode (burn vs recycle) for fees, dust, swaps, lending custody, pool-tax TAO, and other recycle_or_burn sites.

### `TaoUsdPriceFed(u64)`

- **interface**: `api.events.subtensorModule.TaoUsdPriceFed`
- **summary**: The oracle fed the TAO/USD price.

### `TempoSet(NetUid, u16)`

- **interface**: `api.events.subtensorModule.TempoSet`
- **summary**: setting tempo on a network

### `TimelockedWeightsCommitted(AccountId, NetUidStorageIndex, H256, u64)`

- **interface**: `api.events.subtensorModule.TimelockedWeightsCommitted`
- **summary**: Timelocked weights have been successfully committed.

    - **who**: The account ID of the user committing the weights.
    - **netuid**: The network identifier.
    - **commit_hash**: The hash representing the committed weights.
    - **reveal_round**: The round at which weights can be revealed.

### `TimelockedWeightsRevealed(NetUidStorageIndex, AccountId)`

- **interface**: `api.events.subtensorModule.TimelockedWeightsRevealed`
- **summary**: Timelocked Weights have been successfully revealed.

    - **netuid**: The network identifier.
    - **who**: The account ID of the user revealing the weights.

### `TransactionFeePaidWithAlpha(AccountId, NetUid, AlphaBalance, TaoBalance)`

- **interface**: `api.events.subtensorModule.TransactionFeePaidWithAlpha`
- **summary**: Transaction fee was paid in Alpha.

    Emitted in addition to `TransactionFeePaid` when the fee payment path is Alpha. `alpha_fee` is the exact Alpha amount sold; `tao_amount` is the TAO the call was finally charged. Since spec 469 the TAO the call did not use is refunded to the payer's free balance, so `tao_amount` can be below what the sale realised.

### `TransferToggle(NetUid, bool)`

- **interface**: `api.events.subtensorModule.TransferToggle`
- **summary**: Event called when transfer is toggled on a subnet.

    **Parameters:**

    (netuid, bool)

### `TxChildKeyTakeRateLimitSet(u64)`

- **interface**: `api.events.subtensorModule.TxChildKeyTakeRateLimitSet`
- **summary**: setting the childkey take transaction rate limit.

### `TxDelegateTakeRateLimitSet(u64)`

- **interface**: `api.events.subtensorModule.TxDelegateTakeRateLimitSet`
- **summary**: setting the delegate take transaction rate limit.

### `TxRateLimitSet(u64)`

- **interface**: `api.events.subtensorModule.TxRateLimitSet`
- **summary**: setting the transaction rate limit.

### `ValidatorPruneLenSet(NetUid, u64)`

- **interface**: `api.events.subtensorModule.ValidatorPruneLenSet`
- **summary**: the validator pruning length has been set.

### `VotingPowerEmaAlphaSet(NetUid, u64)`

- **interface**: `api.events.subtensorModule.VotingPowerEmaAlphaSet`
- **summary**: Voting power EMA alpha has been set for a subnet.

### `VotingPowerTrackingDisabled(NetUid)`

- **interface**: `api.events.subtensorModule.VotingPowerTrackingDisabled`
- **summary**: Voting power tracking has been fully disabled and entries cleared.

### `VotingPowerTrackingDisableScheduled(NetUid, u64)`

- **interface**: `api.events.subtensorModule.VotingPowerTrackingDisableScheduled`
- **summary**: Voting power tracking has been scheduled for disabling. Tracking will continue until disable_at_block, then stop and clear entries.

### `VotingPowerTrackingEnabled(NetUid)`

- **interface**: `api.events.subtensorModule.VotingPowerTrackingEnabled`
- **summary**: Voting power tracking has been enabled for a subnet.

### `WeightsBatchRevealed(AccountId, NetUid, Vec<H256>)`

- **interface**: `api.events.subtensorModule.WeightsBatchRevealed`
- **summary**: Weights have been successfully batch revealed.

    - **who**: The account ID of the user revealing the weights.
    - **netuid**: The network identifier.
    - **revealed_hashes**: A vector of hashes representing each revealed weight set.

### `WeightsCommitted(AccountId, NetUidStorageIndex, H256)`

- **interface**: `api.events.subtensorModule.WeightsCommitted`
- **summary**: Weights have been successfully committed.

    - **who**: The account ID of the user committing the weights.
    - **netuid**: The network identifier.
    - **commit_hash**: The hash representing the committed weights.

### `WeightsRevealed(AccountId, NetUidStorageIndex, H256)`

- **interface**: `api.events.subtensorModule.WeightsRevealed`
- **summary**: Weights have been successfully revealed.

    - **who**: The account ID of the user revealing the weights.
    - **netuid**: The network identifier.
    - **commit_hash**: The hash of the revealed weights.

### `WeightsSet(NetUidStorageIndex, u16)`

- **interface**: `api.events.subtensorModule.WeightsSet`
- **summary**: a caller successfully sets their weights on a subnetwork.

### `WeightsSetRateLimitSet(NetUid, u64)`

- **interface**: `api.events.subtensorModule.WeightsSetRateLimitSet`
- **summary**: weights set rate limit has been set for a subnet.

### `WeightsVersionKeySet(NetUid, u64)`

- **interface**: `api.events.subtensorModule.WeightsVersionKeySet`
- **summary**: weights version key is set for a network.


## `sudo` {#pallet-sudo}

### `KeyChanged(Option<T::AccountId>, AccountId)`

- **interface**: `api.events.sudo.KeyChanged`
- **summary**: The sudo key has been updated.

### `KeyRemoved()`

- **interface**: `api.events.sudo.KeyRemoved`
- **summary**: The key was permanently removed.

### `Sudid(DispatchResult)`

- **interface**: `api.events.sudo.Sudid`
- **summary**: A sudo call just took place.

### `SudoAsDone(DispatchResult)`

- **interface**: `api.events.sudo.SudoAsDone`
- **summary**: A sudo_as call just took place.


## `swap` {#pallet-swap}

### `DefaultFeeRateSet(u16)`

- **interface**: `api.events.swap.DefaultFeeRateSet`
- **summary**: The global fallback fee rate changed.

### `FeeRateSet(NetUid, u16)`

- **interface**: `api.events.swap.FeeRateSet`
- **summary**: Event emitted when the fee rate has been updated for a subnet


## `system` {#pallet-system}

### `CodeUpdated()`

- **interface**: `api.events.system.CodeUpdated`
- **summary**: `:code` was updated.

### `ExtrinsicFailed(DispatchError, DispatchEventInfo)`

- **interface**: `api.events.system.ExtrinsicFailed`
- **summary**: An extrinsic failed.

### `ExtrinsicSuccess(DispatchEventInfo)`

- **interface**: `api.events.system.ExtrinsicSuccess`
- **summary**: An extrinsic completed successfully.

### `KilledAccount(AccountId)`

- **interface**: `api.events.system.KilledAccount`
- **summary**: An account was reaped.

### `NewAccount(AccountId)`

- **interface**: `api.events.system.NewAccount`
- **summary**: A new account was created.

### `RejectedInvalidAuthorizedUpgrade(H256, DispatchError)`

- **interface**: `api.events.system.RejectedInvalidAuthorizedUpgrade`
- **summary**: An invalid authorized upgrade was rejected while trying to apply it.

### `Remarked(AccountId, H256)`

- **interface**: `api.events.system.Remarked`
- **summary**: On on-chain remark happened.

### `UpgradeAuthorized(H256, bool)`

- **interface**: `api.events.system.UpgradeAuthorized`
- **summary**: An upgrade was authorized.


## `transactionPayment` {#pallet-transactionpayment}

### `TransactionFeePaid(AccountId, u128, u128)`

- **interface**: `api.events.transactionPayment.TransactionFeePaid`
- **summary**: A transaction fee `actual_fee`, of which `tip` was added to the minimum inclusion fee, has been paid by `who`.


## `utility` {#pallet-utility}

### `BatchCompleted()`

- **interface**: `api.events.utility.BatchCompleted`
- **summary**: Batch of dispatches completed fully with no error.

### `BatchCompletedWithErrors()`

- **interface**: `api.events.utility.BatchCompletedWithErrors`
- **summary**: Batch of dispatches completed but has errors.

### `BatchInterrupted(u32, DispatchError)`

- **interface**: `api.events.utility.BatchInterrupted`
- **summary**: Batch of dispatches did not complete fully. Index of first failing dispatch given, as well as the error.

### `DispatchedAs(DispatchResult)`

- **interface**: `api.events.utility.DispatchedAs`
- **summary**: A call was dispatched.

### `IfElseFallbackCalled(DispatchError)`

- **interface**: `api.events.utility.IfElseFallbackCalled`
- **summary**: The fallback call was dispatched.

### `IfElseMainSuccess()`

- **interface**: `api.events.utility.IfElseMainSuccess`
- **summary**: Main call was dispatched.

### `ItemCompleted()`

- **interface**: `api.events.utility.ItemCompleted`
- **summary**: A single item within a Batch of dispatches has completed with no error.

### `ItemFailed(DispatchError)`

- **interface**: `api.events.utility.ItemFailed`
- **summary**: A single item within a Batch of dispatches has completed with error.
