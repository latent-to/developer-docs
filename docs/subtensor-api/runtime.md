---
title: Runtime Calls
description: "This page includes runtime API calls exposed by the Subtensor runtime."
---

# Runtime Calls

This page includes runtime API calls exposed by the Subtensor runtime. Accessible via `api.call.<RuntimeApi>.<method_name>`.

:::info
Generated from Subtensor runtime spec version **602**. Connected to: `wss://entrypoint-finney.opentensor.ai:443`
:::

- **[AccountNonceApi](#pallet-accountnonceapi)**
- **[AuraApi](#pallet-auraapi)**
- **[BabeApi](#pallet-babeapi)**
- **[BetaBasketRuntimeApi](#pallet-betabasketruntimeapi)**
- **[BlockBuilder](#pallet-blockbuilder)**
- **[ContractsApi](#pallet-contractsapi)**
- **[ConvertTransactionRuntimeApi](#pallet-converttransactionruntimeapi)**
- **[Core](#pallet-core)**
- **[DelegateInfoRuntimeApi](#pallet-delegateinforuntimeapi)**
- **[EthereumRuntimeRPCApi](#pallet-ethereumruntimerpcapi)**
- **[GammaRuntimeApi](#pallet-gammaruntimeapi)**
- **[GenesisBuilder](#pallet-genesisbuilder)**
- **[GrandpaApi](#pallet-grandpaapi)**
- **[LendingRuntimeApi](#pallet-lendingruntimeapi)**
- **[Metadata](#pallet-metadata)**
- **[NeuronInfoRuntimeApi](#pallet-neuroninforuntimeapi)**
- **[OffchainWorkerApi](#pallet-offchainworkerapi)**
- **[PqConsensusApi](#pallet-pqconsensusapi)**
- **[PqGrandpaConsensusApi](#pallet-pqgrandpaconsensusapi)**
- **[ProxyFilterRuntimeApi](#pallet-proxyfilterruntimeapi)**
- **[SessionKeys](#pallet-sessionkeys)**
- **[ShieldApi](#pallet-shieldapi)**
- **[StakeInfoRuntimeApi](#pallet-stakeinforuntimeapi)**
- **[SubnetInfoRuntimeApi](#pallet-subnetinforuntimeapi)**
- **[SubnetRegistrationRuntimeApi](#pallet-subnetregistrationruntimeapi)**
- **[SwapRuntimeApi](#pallet-swapruntimeapi)**
- **[TaggedTransactionQueue](#pallet-taggedtransactionqueue)**
- **[TaoRemovalRuntimeApi](#pallet-taoremovalruntimeapi)**
- **[TransactionPaymentApi](#pallet-transactionpaymentapi)**
- **[TransactionPaymentCallApi](#pallet-transactionpaymentcallapi)**

## `AccountNonceApi` {#pallet-accountnonceapi}

### `accountNonce(account: AccountId32)`: `u32`

- **interface**: `api.call.accountNonceApi.accountNonce`
- **summary**: Get current account nonce of given `AccountId`.


## `AuraApi` {#pallet-auraapi}

### `authorities()`: `Vec<Public>`

- **interface**: `api.call.auraApi.authorities`
- **summary**: Return the current set of authorities.

### `slotDuration()`: `SlotDuration`

- **interface**: `api.call.auraApi.slotDuration`
- **summary**: Returns the slot duration for Aura.

    Currently, only the value provided by this type at genesis will be used.


## `BabeApi` {#pallet-babeapi}

### `configuration()`: `BabeConfiguration`

- **interface**: `api.call.babeApi.configuration`
- **summary**: Return the configuration for BABE.

### `currentEpoch()`: `Epoch`

- **interface**: `api.call.babeApi.currentEpoch`
- **summary**: Returns information regarding the current epoch.

### `currentEpochStart()`: `Slot`

- **interface**: `api.call.babeApi.currentEpochStart`
- **summary**: Returns the slot that started the current epoch.

### `generateKeyOwnershipProof(slot: Slot, authority_id: Public)`: `Option<OpaqueKeyOwnershipProof>`

- **interface**: `api.call.babeApi.generateKeyOwnershipProof`
- **summary**: Generates a proof of key ownership for the given authority in the current epoch. An example usage of this module is coupled with the session historical module to prove that a given authority key is tied to a given staking identity during a specific session. Proofs of key ownership are necessary for submitting equivocation reports. NOTE: even though the API takes a `slot` as parameter the current implementations ignores this parameter and instead relies on this method being called at the correct block height, i.e. any point at which the epoch for the given slot is live on-chain. Future implementations will instead use indexed data through an offchain worker, not requiring older states to be available.

### `nextEpoch()`: `Epoch`

- **interface**: `api.call.babeApi.nextEpoch`
- **summary**: Returns information regarding the next epoch (which was already previously announced).

### `submitReportEquivocationUnsignedExtrinsic(equivocation_proof: EquivocationProof, key_owner_proof: OpaqueKeyOwnershipProof)`: `Option<Null>`

- **interface**: `api.call.babeApi.submitReportEquivocationUnsignedExtrinsic`
- **summary**: Submits an unsigned extrinsic to report an equivocation. The caller must provide the equivocation proof and a key ownership proof (should be obtained using `generate_key_ownership_proof`). The extrinsic will be unsigned and should only be accepted for local authorship (not to be broadcast to the network). This method returns `None` when creation of the extrinsic fails, e.g. if equivocation reporting is disabled for the given runtime (i.e. this method is hardcoded to return `None`). Only useful in an offchain context.


## `BetaBasketRuntimeApi` {#pallet-betabasketruntimeapi}

### `getAllBetaPricing(start_after: Option<AccountId32>, limit: u32)`: `BetaPricingPage`

- **interface**: `api.call.betaBasketRuntimeApi.getAllBetaPricing`
- **summary**: One bounded page of pricing snapshots for funds with outstanding shares, all marked against the same published index snapshot. `limit` is clamped to a hard per-call cap (0 = full page); the returned `next` cursor resumes the enumeration (`None` when complete), so the full leaderboard is a short loop of bounded calls instead of one unbounded scan.

### `getAllValidatorBaskets()`: `Vec<BasketSummary>`

- **interface**: `api.call.betaBasketRuntimeApi.getAllValidatorBaskets`
- **summary**: Summaries for every validator with an active basket (network-wide leaderboard).

### `getBasketClaimPreview(hotkey: AccountId32, coldkey: AccountId32)`: `Option<BasketClaimPreview>`

- **interface**: `api.call.betaBasketRuntimeApi.getBasketClaimPreview`
- **summary**: What `claim_root_with_hotkey` would do now for this staker with the dust rules applied: full entitlement, the part a claim pays, rows sold vs skipped. `None` when the staker has no owed shares on the validator.

### `getBasketPayout(hotkey: AccountId32, coldkey: AccountId32)`: `TaoBalance`

- **interface**: `api.call.betaBasketRuntimeApi.getBasketPayout`
- **summary**: TAO a coldkey would realize by redeeming its owed shares on one validator (marked).

### `getBasketPosition(hotkey: AccountId32, coldkey: AccountId32)`: `Option<BasketPosition>`

- **interface**: `api.call.betaBasketRuntimeApi.getBasketPosition`
- **summary**: One staker's share-denominated position on one validator: owed shares, outstanding supply, fund NAV, and the position's realizable and spot TAO values. `None` when the staker has no owed shares there.

### `getBasketRedeemPreview(hotkey: AccountId32, coldkey: AccountId32, shares: Option<u64>)`: `Option<BasketRedeemPreview>`

- **interface**: `api.call.betaBasketRuntimeApi.getBasketRedeemPreview`
- **summary**: What `redeem_basket` would pay to free balance for `shares` (or all owed shares when `None`) with the dust rules applied. `None` when the slice cannot be redeemed or the fund cannot be valued.

### `getBasketTradingStatus(hotkey: AccountId32)`: `BasketTradingStatus`

- **interface**: `api.call.betaBasketRuntimeApi.getBasketTradingStatus`
- **summary**: One fund's `swap_basket` trading status: the network-wide and per-hotkey gates plus the turnover window a trade at the current block would be charged to.

### `getBetaIndex()`: `(FixedU128, FixedU128)`

- **interface**: `api.call.betaBasketRuntimeApi.getBetaIndex`
- **summary**: The published `(bag index, stake index)` levels: the chained NAV-weighted display-price index (mix performance, flow-neutral) and the chained total-return stake index (what τ1 staked in the average fund became), maintained by the background sweep at realizable marks.

### `getBetaPortfolio(coldkey: AccountId32)`: `Vec<BetaPosition>`

- **interface**: `api.call.betaBasketRuntimeApi.getBetaPortfolio`
- **summary**: A coldkey's full display-denominated β portfolio, one position per validator with owed β, all marked against the same published index snapshot.

### `getBetaPosition(hotkey: AccountId32, coldkey: AccountId32)`: `Option<BetaPosition>`

- **interface**: `api.call.betaBasketRuntimeApi.getBetaPosition`
- **summary**: One staker's display-denominated β position on one validator (`display_beta * display_price` = spot value; `value_tao` = what a claim pays), or `None` when the staker has no owed β there.

### `getBetaPricing(hotkey: AccountId32)`: `Option<BetaPricing>`

- **interface**: `api.call.betaBasketRuntimeApi.getBetaPricing`
- **summary**: One fund's standardized pricing snapshot (index-spliced display price, total-return stake price, staker yield, published index levels), or `None` when the hotkey has no outstanding shares. The single source of truth every consumer should display. Reads the published index snapshot in `O(1)` and scans only this fund's holdings.

### `getRootBasketClaimPreviews(coldkey: AccountId32)`: `Vec<BasketClaimPreview>`

- **interface**: `api.call.betaBasketRuntimeApi.getRootBasketClaimPreviews`
- **summary**: The same for every validator a coldkey-wide `claim_root` would touch.

### `getRootBasketOwed(coldkey: AccountId32)`: `TaoBalance`

- **interface**: `api.call.betaBasketRuntimeApi.getRootBasketOwed`
- **summary**: Total TAO a coldkey would realize by redeeming all its root beta baskets (marked).

### `getRootBasketPortfolio(coldkey: AccountId32)`: `Vec<BasketPosition>`

- **interface**: `api.call.betaBasketRuntimeApi.getRootBasketPortfolio`
- **summary**: A coldkey's full basket portfolio: one share-denominated position per validator on which it has owed shares.

### `getRootBasketPositions(coldkey: AccountId32)`: `Vec<(AccountId32, u64, TaoBalance)>`

- **interface**: `api.call.betaBasketRuntimeApi.getRootBasketPositions`
- **summary**: A staker's positions across all its validators: (hotkey, owed shares, payout TAO).

### `getRootBasketTotalNav()`: `TaoBalance`

- **interface**: `api.call.betaBasketRuntimeApi.getRootBasketTotalNav`
- **summary**: Network-wide total beta basket NAV across all validators, in TAO (marked).

### `getValidatorBasket(hotkey: AccountId32)`: `Vec<(NetUid, AlphaBalance, TaoBalance)>`

- **interface**: `api.call.betaBasketRuntimeApi.getValidatorBasket`
- **summary**: A validator's basket breakdown: (subnet, alpha held, TAO value) per subnet.

### `getValidatorBasketNav(hotkey: AccountId32)`: `TaoBalance`

- **interface**: `api.call.betaBasketRuntimeApi.getValidatorBasketNav`
- **summary**: A validator's beta basket net asset value, in TAO (marked).

### `getValidatorBasketSummary(hotkey: AccountId32)`: `BasketSummary`

- **interface**: `api.call.betaBasketRuntimeApi.getValidatorBasketSummary`
- **summary**: Full explorer-facing summary of one validator's basket: NAV (realizable and spot), shares, lifetime deposit/redemption counters, and per-subnet holdings.


## `BlockBuilder` {#pallet-blockbuilder}

### `applyExtrinsic(extrinsic: UncheckedExtrinsic)`: `Result<Result<Null, DispatchError>, TransactionValidityError>`

- **interface**: `api.call.blockBuilder.applyExtrinsic`
- **summary**: Apply the given extrinsic.

    Returns an inclusion outcome which specifies if this extrinsic is included in this block or not.

### `checkInherents(block: Block, data: InherentData)`: `CheckInherentsResult`

- **interface**: `api.call.blockBuilder.checkInherents`
- **summary**: Check that the inherents are valid. The inherent data will vary from chain to chain.

### `finalizeBlock()`: `Header`

- **interface**: `api.call.blockBuilder.finalizeBlock`
- **summary**: Finish the current block.

### `inherentExtrinsics(inherent: InherentData)`: `Vec<UncheckedExtrinsic>`

- **interface**: `api.call.blockBuilder.inherentExtrinsics`
- **summary**: Generate inherent extrinsics. The inherent data will vary from chain to chain.


## `ContractsApi` {#pallet-contractsapi}

### `call(origin: AccountId32, dest: AccountId32, value: TaoBalance, gas_limit: Option<Weight>, storage_deposit_limit: Option<TaoBalance>, input_data: Vec<u8>)`: `ContractResult`

- **interface**: `api.call.contractsApi.call`
- **summary**: Perform a call from a specified account to a given contract.

    See [`crate::Pallet::bare_call`].

### `getStorage(address: AccountId32, key: Vec<u8>)`: `Result<Option<Vec<u8>>, ContractAccessError>`

- **interface**: `api.call.contractsApi.getStorage`
- **summary**: Query a given storage key in a given contract.

    Returns `Ok(Some(Vec<u8>))` if the storage value exists under the given key in the specified account and `Ok(None)` if it doesn't. If the account specified by the address doesn't exist, or doesn't have a contract then `Err` is returned.

### `instantiate(origin: AccountId32, value: TaoBalance, gas_limit: Option<Weight>, storage_deposit_limit: Option<TaoBalance>, code: Code, data: Vec<u8>, salt: Vec<u8>)`: `ContractResult`

- **interface**: `api.call.contractsApi.instantiate`
- **summary**: Instantiate a new contract.

    See `[crate::Pallet::bare_instantiate]`.

### `uploadCode(origin: AccountId32, code: Vec<u8>, storage_deposit_limit: Option<TaoBalance>, determinism: Determinism)`: `Result<CodeUploadReturnValue, DispatchError>`

- **interface**: `api.call.contractsApi.uploadCode`
- **summary**: Upload new code without instantiating a contract from it.

    See [`crate::Pallet::bare_upload_code`].


## `ConvertTransactionRuntimeApi` {#pallet-converttransactionruntimeapi}

### `convertTransaction(transaction: TransactionV3)`: `UncheckedExtrinsic`

- **interface**: `api.call.convertTransactionRuntimeApi.convertTransaction`


## `Core` {#pallet-core}

### `executeBlock(block: Block)`: `Null`

- **interface**: `api.call.core.executeBlock`
- **summary**: Execute the given block.

### `initializeBlock(header: Header)`: `ExtrinsicInclusionMode`

- **interface**: `api.call.core.initializeBlock`
- **summary**: Initialize a block with the given header and return the runtime executive mode.

### `version()`: `RuntimeVersion`

- **interface**: `api.call.core.version`
- **summary**: Returns the version of the runtime.


## `DelegateInfoRuntimeApi` {#pallet-delegateinforuntimeapi}

### `getDelegate(delegate_account: AccountId32)`: `Option<DelegateInfo>`

- **interface**: `api.call.delegateInfoRuntimeApi.getDelegate`

### `getDelegated(delegatee_account: AccountId32)`: `Vec<(DelegateInfo, (NetUid, AlphaBalance))>`

- **interface**: `api.call.delegateInfoRuntimeApi.getDelegated`

### `getDelegates()`: `Vec<DelegateInfo>`

- **interface**: `api.call.delegateInfoRuntimeApi.getDelegates`


## `EthereumRuntimeRPCApi` {#pallet-ethereumruntimerpcapi}

### `accountBasic(address: H160)`: `Basic`

- **interface**: `api.call.ethereumRuntimeRPCApi.accountBasic`
- **summary**: Returns pallet_evm::Accounts by address.

### `accountCodeAt(address: H160)`: `Vec<u8>`

- **interface**: `api.call.ethereumRuntimeRPCApi.accountCodeAt`
- **summary**: For a given account address, returns pallet_evm::AccountCodes.

### `author()`: `H160`

- **interface**: `api.call.ethereumRuntimeRPCApi.author`
- **summary**: Returns the converted FindAuthor::find_author authority id.

### `call(from: H160, to: H160, data: Vec<u8>, value: U256, gas_limit: U256, max_fee_per_gas: Option<U256>, max_priority_fee_per_gas: Option<U256>, nonce: Option<U256>, estimate: bool, access_list: Option<Vec<(H160, Vec<H256>)>>, authorization_list: Option<Vec<AuthorizationListItem>>)`: `Result<ExecutionInfoV2, DispatchError>`

- **interface**: `api.call.ethereumRuntimeRPCApi.call`

### `chainId()`: `u64`

- **interface**: `api.call.ethereumRuntimeRPCApi.chainId`
- **summary**: Returns runtime defined pallet_evm::ChainId.

### `create(from: H160, data: Vec<u8>, value: U256, gas_limit: U256, max_fee_per_gas: Option<U256>, max_priority_fee_per_gas: Option<U256>, nonce: Option<U256>, estimate: bool, access_list: Option<Vec<(H160, Vec<H256>)>>, authorization_list: Option<Vec<AuthorizationListItem>>)`: `Result<ExecutionInfoV2, DispatchError>`

- **interface**: `api.call.ethereumRuntimeRPCApi.create`

### `currentAll()`: `(Option<Block>, Option<Vec<ReceiptV4>>, Option<Vec<TransactionStatus>>)`

- **interface**: `api.call.ethereumRuntimeRPCApi.currentAll`

### `currentBlock()`: `Option<Block>`

- **interface**: `api.call.ethereumRuntimeRPCApi.currentBlock`
- **summary**: Return the current block.

### `currentReceipts()`: `Option<Vec<ReceiptV4>>`

- **interface**: `api.call.ethereumRuntimeRPCApi.currentReceipts`
- **summary**: Return the current receipt.

### `currentTransactionStatuses()`: `Option<Vec<TransactionStatus>>`

- **interface**: `api.call.ethereumRuntimeRPCApi.currentTransactionStatuses`
- **summary**: Return the current transaction status.

### `elasticity()`: `Option<Permill>`

- **interface**: `api.call.ethereumRuntimeRPCApi.elasticity`
- **summary**: Return the elasticity multiplier.

### `extrinsicFilter(xts: Vec<UncheckedExtrinsic>)`: `Vec<TransactionV3>`

- **interface**: `api.call.ethereumRuntimeRPCApi.extrinsicFilter`
- **summary**: Receives a `Vec<OpaqueExtrinsic>` and filters all the ethereum transactions.

### `gasLimitMultiplierSupport()`: `Null`

- **interface**: `api.call.ethereumRuntimeRPCApi.gasLimitMultiplierSupport`
- **summary**: Used to determine if gas limit multiplier for non-transactional calls (eth_call/estimateGas) is supported.

### `gasPrice()`: `U256`

- **interface**: `api.call.ethereumRuntimeRPCApi.gasPrice`
- **summary**: Returns FixedGasPrice::min_gas_price

### `initializePendingBlock(header: Header)`: `Null`

- **interface**: `api.call.ethereumRuntimeRPCApi.initializePendingBlock`
- **summary**: Initialize the pending block. The behavior should be the same as the runtime api Core_initialize_block but for a "pending" block. If your project don't need to have a different behavior to initialize "pending" blocks, you can copy your Core_initialize_block implementation.

### `pendingBlock(xts: Vec<UncheckedExtrinsic>)`: `(Option<Block>, Option<Vec<TransactionStatus>>)`

- **interface**: `api.call.ethereumRuntimeRPCApi.pendingBlock`
- **summary**: Return the pending block.

### `storageAt(address: H160, index: U256)`: `H256`

- **interface**: `api.call.ethereumRuntimeRPCApi.storageAt`
- **summary**: For a given account address and index, returns pallet_evm::AccountStorages.


## `GammaRuntimeApi` {#pallet-gammaruntimeapi}

### `getGammaBalances(coldkey: AccountId32)`: `Vec<(NetUid, GammaBalance)>`

- **interface**: `api.call.gammaRuntimeApi.getGammaBalances`
- **summary**: The gamma a coldkey holds on no hotkey, on every subnet where it holds some.

### `getGammaDeposit(netuid: NetUid, hotkey: AccountId32)`: `Option<GammaDepositInfo>`

- **interface**: `api.call.gammaRuntimeApi.getGammaDeposit`
- **summary**: The deposit at a hotkey on a subnet, and what its hotkey can spend from it now.

### `getGammaDepositsForColdkey(coldkey: AccountId32)`: `Vec<GammaDepositInfo>`

- **interface**: `api.call.gammaRuntimeApi.getGammaDepositsForColdkey`
- **summary**: Every deposit of a coldkey, on every subnet.

### `simMintGamma(netuid: NetUid, amount: TaoBalance)`: `Result<(AlphaBalance, TaoBalance, GammaBalance), DispatchError>`

- **interface**: `api.call.gammaRuntimeApi.simMintGamma`
- **summary**: The alpha burned, TAO value and gamma `mint_gamma` would mint now, or the error that stops it.

### `simMintGammaWithStake(netuid: NetUid, alpha_amount: AlphaBalance)`: `Result<(AlphaBalance, TaoBalance, GammaBalance), DispatchError>`

- **interface**: `api.call.gammaRuntimeApi.simMintGammaWithStake`
- **summary**: `alpha_amount` and the TAO value and gamma of burning it now, or the error that stops it; it reads no stake.


## `GenesisBuilder` {#pallet-genesisbuilder}

### `buildState(json: Vec<u8>)`: `Result<Null, Text>`

- **interface**: `api.call.genesisBuilder.buildState`
- **summary**: Build `RuntimeGenesisConfig` from a JSON blob not using any defaults and store it in the storage.

    In the case of a FRAME-based runtime, this function deserializes the full `RuntimeGenesisConfig` from the given JSON blob and puts it into the storage. If the provided JSON blob is incorrect or incomplete or the deserialization fails, an error is returned.

    Please note that provided JSON blob must contain all `RuntimeGenesisConfig` fields, no defaults will be used.

### `getPreset(id: Option<Text>)`: `Option<Vec<u8>>`

- **interface**: `api.call.genesisBuilder.getPreset`
- **summary**: Returns a JSON blob representation of the built-in `RuntimeGenesisConfig` identified by `id`.

    If `id` is `None` the function should return JSON blob representation of the default `RuntimeGenesisConfig` struct of the runtime. Implementation must provide default `RuntimeGenesisConfig`.

    Otherwise function returns a JSON representation of the built-in, named `RuntimeGenesisConfig` preset identified by `id`, or `None` if such preset does not exist. Returned `Vec<u8>` contains bytes of JSON blob (patch) which comprises a list of (potentially nested) key-value pairs that are intended for customizing the default runtime genesis config. The patch shall be merged (rfc7386) with the JSON representation of the default `RuntimeGenesisConfig` to create a comprehensive genesis config that can be used in `build_state` method.

### `presetNames()`: `Vec<Text>`

- **interface**: `api.call.genesisBuilder.presetNames`
- **summary**: Returns a list of identifiers for available builtin `RuntimeGenesisConfig` presets.

    The presets from the list can be queried with [`GenesisBuilder::get_preset`] method. If no named presets are provided by the runtime the list is empty.


## `GrandpaApi` {#pallet-grandpaapi}

### `currentSetId()`: `u64`

- **interface**: `api.call.grandpaApi.currentSetId`
- **summary**: Get current GRANDPA authority set id.

### `generateKeyOwnershipProof(set_id: u64, authority_id: PqAuthorityId)`: `Option<OpaqueValue>`

- **interface**: `api.call.grandpaApi.generateKeyOwnershipProof`
- **summary**: Generates a proof of key ownership for the given authority in the given set. An example usage of this module is coupled with the session historical module to prove that a given authority key is tied to a given staking identity during a specific session. Proofs of key ownership are necessary for submitting equivocation reports. NOTE: even though the API takes a `set_id` as parameter the current implementations ignore this parameter and instead rely on this method being called at the correct block height, i.e. any point at which the given set id is live on-chain. Future implementations will instead use indexed data through an offchain worker, not requiring older states to be available.

### `grandpaAuthorities()`: `Vec<(Public, u64)>`

- **interface**: `api.call.grandpaApi.grandpaAuthorities`
- **summary**: Get the current GRANDPA authorities and weights in v498-compatible raw 32-byte Ed25519 layout prior to PQ activation (empty once PQ authorities are active). PQ-aware nodes should query `PqGrandpaConsensusApi::pq_grandpa_authorities` instead.

### `submitReportEquivocationUnsignedExtrinsic(equivocation_proof: EquivocationProof, key_owner_proof: OpaqueValue)`: `Option<Null>`

- **interface**: `api.call.grandpaApi.submitReportEquivocationUnsignedExtrinsic`
- **summary**: Submits an unsigned extrinsic to report an equivocation. The caller must provide the equivocation proof and a key ownership proof (should be obtained using `generate_key_ownership_proof`). The extrinsic will be unsigned and should only be accepted for local authorship (not to be broadcast to the network). This method returns `None` when creation of the extrinsic fails, e.g. if equivocation reporting is disabled for the given runtime (i.e. this method is hardcoded to return `None`). Only useful in an offchain context.


## `LendingRuntimeApi` {#pallet-lendingruntimeapi}

### `buyLongPosition(coldkey: AccountId32, netuid: NetUid)`: `Option<LongPositionView>`

- **interface**: `api.call.lendingRuntimeApi.buyLongPosition`
- **summary**: The buying long `coldkey` holds on `netuid`, if it is open.

### `buyLongsOf(coldkey: AccountId32)`: `Vec<LongPositionView>`

- **interface**: `api.call.lendingRuntimeApi.buyLongsOf`
- **summary**: Every buying long `coldkey` holds.

### `longParams()`: `LongParamsView`

- **interface**: `api.call.lendingRuntimeApi.longParams`
- **summary**: The switches of the longs and of the buying longs, and the live long parameters.

### `longPosition(coldkey: AccountId32, netuid: NetUid)`: `Option<LongPositionView>`

- **interface**: `api.call.lendingRuntimeApi.longPosition`
- **summary**: The long `coldkey` holds on `netuid`, if it is open.

### `longsOf(coldkey: AccountId32)`: `Vec<LongPositionView>`

- **interface**: `api.call.lendingRuntimeApi.longsOf`
- **summary**: Every long `coldkey` holds.

### `market(netuid: NetUid)`: `Option<MarketViewV1>`

- **interface**: `api.call.lendingRuntimeApi.market`
- **summary**: The pool, the spot price, the books of the shorts and of the longs, the room under each cap, the short staker yield and the base rates of `netuid`; `None` for a subnet that does not exist. The version 1 shape: `market_v2` adds the long-side staker yield.

### `marketV2(netuid: NetUid)`: `Option<MarketView>`

- **interface**: `api.call.lendingRuntimeApi.marketV2`
- **summary**: `market` with the long-side staker yield `long_staker_yield_bps`.

### `params()`: `ParamsView`

- **interface**: `api.call.lendingRuntimeApi.params`
- **summary**: The shorting switch, the live parameter groups and the work budgets in force.

### `position(coldkey: AccountId32, netuid: NetUid)`: `Option<PositionView>`

- **interface**: `api.call.lendingRuntimeApi.position`
- **summary**: The short `coldkey` holds on `netuid`, if it is open.

### `positionsOf(coldkey: AccountId32)`: `Vec<PositionView>`

- **interface**: `api.call.lendingRuntimeApi.positionsOf`
- **summary**: Every short `coldkey` holds.

### `quoteCloseBuyLong(coldkey: AccountId32, netuid: NetUid)`: `Result<BuyLongCloseQuote, DispatchError>`

- **interface**: `api.call.lendingRuntimeApi.quoteCloseBuyLong`
- **summary**: What `close_buy_long(netuid)` by `coldkey` would do now, or the error it would fail with.

### `quoteCloseLong(coldkey: AccountId32, netuid: NetUid)`: `Result<LongCloseQuote, DispatchError>`

- **interface**: `api.call.lendingRuntimeApi.quoteCloseLong`
- **summary**: What `close_long(netuid)` by `coldkey` would do now, or the error it would fail with.

### `quoteCloseShort(coldkey: AccountId32, netuid: NetUid)`: `Result<CloseQuote, DispatchError>`

- **interface**: `api.call.lendingRuntimeApi.quoteCloseShort`
- **summary**: What `close_short(netuid, ..)` by `coldkey` would do now with no slippage bound, or the error it would fail with.

### `quoteOpenBuyLong(netuid: NetUid, lifted_tao: u64, collateral_alpha: u64)`: `Result<BuyLongOpenQuote, DispatchError>`

- **interface**: `api.call.lendingRuntimeApi.quoteOpenBuyLong`
- **summary**: What `open_buy_long(netuid, lifted_tao, collateral_alpha, ..)` would do now: the alpha the lift takes, the alpha the cover asks for and the alpha the lifted TAO buys, or the error it would fail with before it reads the caller. The cover is reported, not checked.

### `quoteOpenLong(netuid: NetUid, lifted_tao: u64, collateral_alpha: u64)`: `Result<LongOpenQuote, DispatchError>`

- **interface**: `api.call.lendingRuntimeApi.quoteOpenLong`
- **summary**: What `open_long(netuid, lifted_tao, collateral_alpha, ..)` would do now, or the error it would fail with before it reads the caller. The cover is reported, not checked.

### `quoteOpenShort(netuid: NetUid, q: u64)`: `Result<OpenQuote, DispatchError>`

- **interface**: `api.call.lendingRuntimeApi.quoteOpenShort`
- **summary**: What `open_short(netuid, q, ..)` would do now, or the error it would fail with before it reads the caller.


## `Metadata` {#pallet-metadata}

### `metadata()`: `OpaqueMetadata`

- **interface**: `api.call.metadata.metadata`
- **summary**: Returns the metadata of a runtime.

### `metadataAtVersion(version: u32)`: `Option<OpaqueMetadata>`

- **interface**: `api.call.metadata.metadataAtVersion`
- **summary**: Returns the metadata at a given version.

    If the given `version` isn't supported, this will return `None`. Use [`Self::metadata_versions`] to find out about supported metadata version of the runtime.

### `metadataVersions()`: `Vec<u32>`

- **interface**: `api.call.metadata.metadataVersions`
- **summary**: Returns the supported metadata versions.

    This can be used to call `metadata_at_version`.


## `NeuronInfoRuntimeApi` {#pallet-neuroninforuntimeapi}

### `getNeuron(netuid: NetUid, uid: u16)`: `Option<NeuronInfo>`

- **interface**: `api.call.neuronInfoRuntimeApi.getNeuron`

### `getNeuronLite(netuid: NetUid, uid: u16)`: `Option<NeuronInfoLite>`

- **interface**: `api.call.neuronInfoRuntimeApi.getNeuronLite`

### `getNeurons(netuid: NetUid)`: `Vec<NeuronInfo>`

- **interface**: `api.call.neuronInfoRuntimeApi.getNeurons`

### `getNeuronsLite(netuid: NetUid)`: `Vec<NeuronInfoLite>`

- **interface**: `api.call.neuronInfoRuntimeApi.getNeuronsLite`


## `OffchainWorkerApi` {#pallet-offchainworkerapi}

### `offchainWorker(header: Header)`: `Null`

- **interface**: `api.call.offchainWorkerApi.offchainWorker`
- **summary**: Starts the off-chain task for given block header.


## `PqConsensusApi` {#pallet-pqconsensusapi}

### `auraAuthorities()`: `Vec<Vec<u8>>`

- **interface**: `api.call.pqConsensusApi.auraAuthorities`
- **summary**: Current Aura authority set as SCALE-encoded `AuthorityId` bytes.

    Allows `AuraApi::authorities` to remain wire-compatible with 32-byte legacy clients prior to PQ activation while PQ-aware clients always read canonical tagged authorities.

### `pendingAuraAuthorities()`: `Option<(Slot, Vec<Vec<u8>>)>`

- **interface**: `api.call.pqConsensusApi.pendingAuraAuthorities`
- **summary**: Scheduled Aura authority set waiting to activate at or after the returned slot.

    Authorities are SCALE-encoded `AuthorityId` bytes.

### `pqAuraFromSlot()`: `Option<Slot>`

- **interface**: `api.call.pqConsensusApi.pqAuraFromSlot`
- **summary**: Aura seals at or after this slot use the scheme on each PQ authority.


## `PqGrandpaConsensusApi` {#pallet-pqgrandpaconsensusapi}

### `pqAuraFromSlot()`: `Option<u64>`

- **interface**: `api.call.pqGrandpaConsensusApi.pqAuraFromSlot`
- **summary**: First Aura slot that must use SLH-DSA-SHAKE-128s.

### `pqGrandpaAuthorities()`: `Vec<(PqAuthorityId, u64)>`

- **interface**: `api.call.pqGrandpaConsensusApi.pqGrandpaAuthorities`
- **summary**: Current GRANDPA authorities and weights in canonical `PqAuthorityId` form.

### `pqGrandpaFromSetId()`: `Option<u64>`

- **interface**: `api.call.pqGrandpaConsensusApi.pqGrandpaFromSetId`
- **summary**: First GRANDPA authority set ID that must use SLH-DSA-SHAKE-128s. `None` means SLH-DSA is not activated.


## `ProxyFilterRuntimeApi` {#pallet-proxyfilterruntimeapi}

### `getProxyFilters(proxy_types: Option<Vec<u8>>)`: `Vec<ProxyFilterInfo>`

- **interface**: `api.call.proxyFilterRuntimeApi.getProxyFilters`

### `getProxyTypes()`: `Vec<ProxyTypeInfo>`

- **interface**: `api.call.proxyFilterRuntimeApi.getProxyTypes`


## `SessionKeys` {#pallet-sessionkeys}

### `decodeSessionKeys(encoded: Vec<u8>)`: `Option<Vec<(Vec<u8>, KeyTypeId)>>`

- **interface**: `api.call.sessionKeys.decodeSessionKeys`
- **summary**: Decode the given public session keys.

    Returns the list of public raw public keys + key type.

### `generateSessionKeys(seed: Option<Vec<u8>>)`: `Vec<u8>`

- **interface**: `api.call.sessionKeys.generateSessionKeys`
- **summary**: Generate a set of session keys with optionally using the given seed. The keys should be stored within the keystore exposed via runtime externalities.

    The seed needs to be a valid `utf8` string.

    Returns the concatenated SCALE encoded public keys.


## `ShieldApi` {#pallet-shieldapi}

### `carrierDispatched(uxt: UncheckedExtrinsic)`: `bool`

- **interface**: `api.call.shieldApi.carrierDispatched`
- **summary**: Whether the shield carrier in `uxt` actually ran.

    The proposer calls this on the state of the block being built, right after it applied `uxt` and saw a successful dispatch outcome. A wrapper around the carrier can report success while its own wrapped call fails (for example a proxy that filters the carrier out). The proposer decrypts the inner transaction only when this returns `true`.

### `isShieldedUsingCurrentKey(key_hash: [u8; 16])`: `bool`

- **interface**: `api.call.shieldApi.isShieldedUsingCurrentKey`
- **summary**: Check if a transaction is shielded using the current key.

### `tryDecodeShieldedTx(uxt: UncheckedExtrinsic)`: `Option<ShieldedTransaction>`

- **interface**: `api.call.shieldApi.tryDecodeShieldedTx`
- **summary**: Try to decode a shielded transaction from an extrinsic.

### `tryUnshieldTx(dec_key_bytes: Vec<u8>, shielded_tx: ShieldedTransaction)`: `Option<UncheckedExtrinsic>`

- **interface**: `api.call.shieldApi.tryUnshieldTx`
- **summary**: Try to unshield a transaction using a decapsulation key.


## `StakeInfoRuntimeApi` {#pallet-stakeinforuntimeapi}

### `getColdkeyLock(coldkey: AccountId32, netuid: NetUid)`: `Option<LockState>`

- **interface**: `api.call.stakeInfoRuntimeApi.getColdkeyLock`

### `getHotkeyConviction(hotkey: AccountId32, netuid: NetUid)`: `FixedU128`

- **interface**: `api.call.stakeInfoRuntimeApi.getHotkeyConviction`

### `getMostConvictedHotkeyOnSubnet(netuid: NetUid)`: `Option<AccountId32>`

- **interface**: `api.call.stakeInfoRuntimeApi.getMostConvictedHotkeyOnSubnet`

### `getStakeAvailabilityForColdkeys(coldkey_accounts: Vec<AccountId32>, netuids: Option<Vec<NetUid>>)`: `BTreeMap`

- **interface**: `api.call.stakeInfoRuntimeApi.getStakeAvailabilityForColdkeys`

### `getStakeFee(origin: Option<(AccountId32, NetUid)>, origin_coldkey_account: AccountId32, destination: Option<(AccountId32, NetUid)>, destination_coldkey_account: AccountId32, amount: u64)`: `u64`

- **interface**: `api.call.stakeInfoRuntimeApi.getStakeFee`

### `getStakeInfoForColdkey(coldkey_account: AccountId32)`: `Vec<StakeInfo>`

- **interface**: `api.call.stakeInfoRuntimeApi.getStakeInfoForColdkey`

### `getStakeInfoForColdkeys(coldkey_accounts: Vec<AccountId32>)`: `Vec<(AccountId32, Vec<StakeInfo>)>`

- **interface**: `api.call.stakeInfoRuntimeApi.getStakeInfoForColdkeys`

### `getStakeInfoForHotkeyColdkeyNetuid(hotkey_account: AccountId32, coldkey_account: AccountId32, netuid: NetUid)`: `Option<StakeInfo>`

- **interface**: `api.call.stakeInfoRuntimeApi.getStakeInfoForHotkeyColdkeyNetuid`


## `SubnetInfoRuntimeApi` {#pallet-subnetinforuntimeapi}

### `getAllCreditedFlow()`: `Vec<(NetUid, i128, u128, i128, u16)>`

- **interface**: `api.call.subnetInfoRuntimeApi.getAllCreditedFlow`

### `getAllDynamicInfo()`: `Vec<Option<DynamicInfo>>`

- **interface**: `api.call.subnetInfoRuntimeApi.getAllDynamicInfo`

### `getAllEmissionGateInfo()`: `Vec<EmissionGateInfo>`

- **interface**: `api.call.subnetInfoRuntimeApi.getAllEmissionGateInfo`

### `getAllMechagraphs()`: `Vec<Option<Metagraph>>`

- **interface**: `api.call.subnetInfoRuntimeApi.getAllMechagraphs`

### `getAllMetagraphs()`: `Vec<Option<Metagraph>>`

- **interface**: `api.call.subnetInfoRuntimeApi.getAllMetagraphs`

### `getBlockEmission()`: `TaoBalance`

- **interface**: `api.call.subnetInfoRuntimeApi.getBlockEmission`

### `getColdkeyAutoStakeHotkey(coldkey: AccountId32, netuid: NetUid)`: `Option<AccountId32>`

- **interface**: `api.call.subnetInfoRuntimeApi.getColdkeyAutoStakeHotkey`

### `getCreditedFlow(netuid: NetUid)`: `(Option<u64>, bool, i128, u128, i128)`

- **interface**: `api.call.subnetInfoRuntimeApi.getCreditedFlow`

### `getDynamicInfo(netuid: NetUid)`: `Option<DynamicInfo>`

- **interface**: `api.call.subnetInfoRuntimeApi.getDynamicInfo`

### `getEmissionGateInfo(netuid: NetUid)`: `Option<EmissionGateInfo>`

- **interface**: `api.call.subnetInfoRuntimeApi.getEmissionGateInfo`

### `getFlowParams()`: `FlowParams`

- **interface**: `api.call.subnetInfoRuntimeApi.getFlowParams`

### `getMechagraph(netuid: NetUid, mecid: MechId)`: `Option<Metagraph>`

- **interface**: `api.call.subnetInfoRuntimeApi.getMechagraph`

### `getMetagraph(netuid: NetUid)`: `Option<Metagraph>`

- **interface**: `api.call.subnetInfoRuntimeApi.getMetagraph`

### `getNextEpochStartBlock(netuid: NetUid)`: `Option<u64>`

- **interface**: `api.call.subnetInfoRuntimeApi.getNextEpochStartBlock`

### `getSelectiveMechagraph(netuid: NetUid, subid: MechId, metagraph_indexes: Vec<u16>)`: `Option<SelectiveMetagraph>`

- **interface**: `api.call.subnetInfoRuntimeApi.getSelectiveMechagraph`

### `getSelectiveMetagraph(netuid: NetUid, metagraph_indexes: Vec<u16>)`: `Option<SelectiveMetagraph>`

- **interface**: `api.call.subnetInfoRuntimeApi.getSelectiveMetagraph`

### `getSubnetAccountId(netuid: NetUid)`: `Option<AccountId32>`

- **interface**: `api.call.subnetInfoRuntimeApi.getSubnetAccountId`

### `getSubnetEmissionWeights(netuid: NetUid)`: `Option<SubnetEmissionWeightsInfo>`

- **interface**: `api.call.subnetInfoRuntimeApi.getSubnetEmissionWeights`
- **summary**: The subnet's `[burn, recycle, owner, validator, miner]` emission weight vector plus root's baseline share and the share root is paid off the top of the validator slot this block. `None` when the subnet does not exist.

### `getSubnetEmissionWeightsV2(netuid: NetUid)`: `Option<SubnetEmissionWeightsInfoV2>`

- **interface**: `api.call.subnetInfoRuntimeApi.getSubnetEmissionWeightsV2`
- **summary**: `get_subnet_emission_weights` with the subnet's gamma shares: by target subnet, the part of its emission that buys that subnet's gamma. For the root subnet, which has no split, both give the default vector, and this no shares.

### `getSubnetHyperparams(netuid: NetUid)`: `Option<SubnetHyperparams>`

- **interface**: `api.call.subnetInfoRuntimeApi.getSubnetHyperparams`

### `getSubnetHyperparamsV2(netuid: NetUid)`: `Option<SubnetHyperparamsV2>`

- **interface**: `api.call.subnetInfoRuntimeApi.getSubnetHyperparamsV2`

### `getSubnetHyperparamsV3(netuid: NetUid)`: `Option<Vec<HyperparamEntry>>`

- **interface**: `api.call.subnetInfoRuntimeApi.getSubnetHyperparamsV3`

### `getSubnetInfo(netuid: NetUid)`: `Option<SubnetInfo>`

- **interface**: `api.call.subnetInfoRuntimeApi.getSubnetInfo`

### `getSubnetInfoV2(netuid: NetUid)`: `Option<SubnetInfov2>`

- **interface**: `api.call.subnetInfoRuntimeApi.getSubnetInfoV2`

### `getSubnetsInfo()`: `Vec<Option<SubnetInfo>>`

- **interface**: `api.call.subnetInfoRuntimeApi.getSubnetsInfo`

### `getSubnetsInfoV2()`: `Vec<Option<SubnetInfov2>>`

- **interface**: `api.call.subnetInfoRuntimeApi.getSubnetsInfoV2`

### `getSubnetState(netuid: NetUid)`: `Option<SubnetState>`

- **interface**: `api.call.subnetInfoRuntimeApi.getSubnetState`

### `getSubnetToPrune()`: `Option<NetUid>`

- **interface**: `api.call.subnetInfoRuntimeApi.getSubnetToPrune`


## `SubnetRegistrationRuntimeApi` {#pallet-subnetregistrationruntimeapi}

### `getChannelCommitment(netuid: NetUid, mecid: MechId, channel: u8, hotkey: AccountId32)`: `Option<Vec<u8>>`

- **interface**: `api.call.subnetRegistrationRuntimeApi.getChannelCommitment`
- **summary**: Current channel commitment; `None` means absent or disabled target.

### `getCommitBurn(netuid: NetUid, mecid: MechId, channel: u8)`: `Option<CommitBurnParameters>`

- **interface**: `api.call.subnetRegistrationRuntimeApi.getCommitBurn`
- **summary**: Current lazily decayed channel commitment price and its parameters.

### `getMechWeightDelegate(netuid: NetUid, mecid: MechId, hotkey: AccountId32)`: `Option<AccountId32>`

- **interface**: `api.call.subnetRegistrationRuntimeApi.getMechWeightDelegate`
- **summary**: Optional weight delegate query for one validator and mechanism.

### `getNetworkRegistrationCost()`: `TaoBalance`

- **interface**: `api.call.subnetRegistrationRuntimeApi.getNetworkRegistrationCost`


## `SwapRuntimeApi` {#pallet-swapruntimeapi}

### `currentAlphaPrice(netuid: NetUid)`: `u64`

- **interface**: `api.call.swapRuntimeApi.currentAlphaPrice`

### `currentAlphaPriceAll()`: `Vec<SubnetPrice>`

- **interface**: `api.call.swapRuntimeApi.currentAlphaPriceAll`

### `simSwapAlphaForTao(netuid: NetUid, alpha: AlphaBalance)`: `SimSwapResult`

- **interface**: `api.call.swapRuntimeApi.simSwapAlphaForTao`

### `simSwapTaoForAlpha(netuid: NetUid, tao: TaoBalance)`: `SimSwapResult`

- **interface**: `api.call.swapRuntimeApi.simSwapTaoForAlpha`


## `TaggedTransactionQueue` {#pallet-taggedtransactionqueue}

### `validateTransaction(source: TransactionSource, tx: UncheckedExtrinsic, block_hash: H256)`: `Result<ValidTransaction, TransactionValidityError>`

- **interface**: `api.call.taggedTransactionQueue.validateTransaction`
- **summary**: Validate the transaction.

    This method is invoked by the transaction pool to learn details about given transaction. The implementation should make sure to verify the correctness of the transaction against current state. The given `block_hash` corresponds to the hash of the block that is used as current state.

    Note that this call may be performed by the pool multiple times and transactions might be verified in any possible order.


## `TaoRemovalRuntimeApi` {#pallet-taoremovalruntimeapi}

### `getTaoBurnedLastBlock()`: `TaoBalance`

- **interface**: `api.call.taoRemovalRuntimeApi.getTaoBurnedLastBlock`

### `getTaoRecycledLastBlock()`: `TaoBalance`

- **interface**: `api.call.taoRemovalRuntimeApi.getTaoRecycledLastBlock`

### `getTaoRemovalMode()`: `u8`

- **interface**: `api.call.taoRemovalRuntimeApi.getTaoRemovalMode`
- **summary**: `0` = Burn (default), `1` = Recycle.

### `getTotalTaoBurned()`: `TaoBalance`

- **interface**: `api.call.taoRemovalRuntimeApi.getTotalTaoBurned`

### `getTotalTaoRecycled()`: `TaoBalance`

- **interface**: `api.call.taoRemovalRuntimeApi.getTotalTaoRecycled`


## `TransactionPaymentApi` {#pallet-transactionpaymentapi}

### `queryFeeDetails(uxt: UncheckedExtrinsic, len: u32)`: `FeeDetails`

- **interface**: `api.call.transactionPaymentApi.queryFeeDetails`

### `queryInfo(uxt: UncheckedExtrinsic, len: u32)`: `RuntimeDispatchInfo`

- **interface**: `api.call.transactionPaymentApi.queryInfo`

### `queryLengthToFee(length: u32)`: `TaoBalance`

- **interface**: `api.call.transactionPaymentApi.queryLengthToFee`

### `queryWeightToFee(weight: Weight)`: `TaoBalance`

- **interface**: `api.call.transactionPaymentApi.queryWeightToFee`


## `TransactionPaymentCallApi` {#pallet-transactionpaymentcallapi}

### `queryCallFeeDetails(call: RuntimeCall, len: u32)`: `FeeDetails`

- **interface**: `api.call.transactionPaymentCallApi.queryCallFeeDetails`
- **summary**: Query fee details of a given encoded `Call`.

### `queryCallInfo(call: RuntimeCall, len: u32)`: `RuntimeDispatchInfo`

- **interface**: `api.call.transactionPaymentCallApi.queryCallInfo`
- **summary**: Query information of a dispatch class, weight, and fee of a given encoded `Call`.

### `queryLengthToFee(length: u32)`: `TaoBalance`

- **interface**: `api.call.transactionPaymentCallApi.queryLengthToFee`
- **summary**: Query the output of the current `LengthToFee` given some input.

### `queryWeightToFee(weight: Weight)`: `TaoBalance`

- **interface**: `api.call.transactionPaymentCallApi.queryWeightToFee`
- **summary**: Query the output of the current `WeightToFee` given some input.
