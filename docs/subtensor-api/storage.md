---
title: Storage
description: "This page contains storage query definitions for the Subtensor runtime."
---

# Storage

This page contains storage query definitions for the Subtensor runtime. Accessible via `api.query.<Pallet>.<storage_item>`.

:::info
Generated from Subtensor runtime spec version **608**. Connected to: `wss://entrypoint-finney.opentensor.ai:443`
:::

- **[adminUtils](#pallet-adminutils)**
- **[alphaAssets](#pallet-alphaassets)**
- **[aura](#pallet-aura)**
- **[balances](#pallet-balances)**
- **[baseFee](#pallet-basefee)**
- **[commitments](#pallet-commitments)**
- **[contracts](#pallet-contracts)**
- **[crowdloan](#pallet-crowdloan)**
- **[drand](#pallet-drand)**
- **[ethereum](#pallet-ethereum)**
- **[evm](#pallet-evm)**
- **[evmChainId](#pallet-evmchainid)**
- **[grandpa](#pallet-grandpa)**
- **[hashedAccounts](#pallet-hashedaccounts)**
- **[lending](#pallet-lending)**
- **[limitOrders](#pallet-limitorders)**
- **[mevShield](#pallet-mevshield)**
- **[multisig](#pallet-multisig)**
- **[pqKeys](#pallet-pqkeys)**
- **[preimage](#pallet-preimage)**
- **[proxy](#pallet-proxy)**
- **[randomnessCollectiveFlip](#pallet-randomnesscollectiveflip)**
- **[safeMode](#pallet-safemode)**
- **[scheduler](#pallet-scheduler)**
- **[substrate](#pallet-substrate)**
- **[subtensorModule](#pallet-subtensormodule)**
- **[sudo](#pallet-sudo)**
- **[swap](#pallet-swap)**
- **[system](#pallet-system)**
- **[timestamp](#pallet-timestamp)**
- **[transactionFeeParameters](#pallet-transactionfeeparameters)**
- **[transactionPayment](#pallet-transactionpayment)**

## `adminUtils` {#pallet-adminutils}

### `authorityAccount(PqAuthorityId)`: `AccountId32`

- **interface**: `api.query.adminUtils.authorityAccount`
- **modifier**: `Optional`
- **summary**: Explicit economic account associated with an Aura authority.

### `hashedAccountsEnabled`: `bool`

- **interface**: `api.query.adminUtils.hashedAccountsEnabled`
- **summary**: Enables hashed account registration and authorization. Existing account records and authority protections survive disabling.

### `palletVersion`: `u16`

- **interface**: `api.query.adminUtils.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage

### `pendingAuraAccounts`: `(u64,Vec<(SubtensorPqConsensusPqAuthorityId,AccountId32)>)`

- **interface**: `api.query.adminUtils.pendingAuraAccounts`
- **modifier**: `Optional`
- **summary**: Staged Aura authority-to-account mappings waiting to commit at `enact_slot`.

### `pendingGrandpaRotation`: `(u32,Vec<(SubtensorPqConsensusPqAuthorityId,u64)>,bool)`

- **interface**: `api.query.adminUtils.pendingGrandpaRotation`
- **modifier**: `Optional`
- **summary**: Pending non-forced PQ GRANDPA rotation waiting to signal with `delay == 0` at `enact_at`. Tuple fields: `(enact_at, next_authorities, is_initial_pq)`.

### `pqAuraFromSlot`: `Slot`

- **interface**: `api.query.adminUtils.pqAuraFromSlot`
- **modifier**: `Optional`
- **summary**: First Aura slot whose seals must be SLH-DSA-SHAKE-128s.

### `pqAuthorityRegistrations`: `Vec<PalletAdminUtilsPqAuthorityRegistration>`

- **interface**: `api.query.adminUtils.pqAuthorityRegistrations`
- **summary**: PQ authority pairs staged by PoP-checked registration.

### `pqGrandpaFromSetId`: `u64`

- **interface**: `api.query.adminUtils.pqGrandpaFromSetId`
- **modifier**: `Optional`
- **summary**: First GRANDPA authority set whose signatures must be SLH-DSA-SHAKE-128s.

### `pqPreviousActivation`: `(Option<u64>,Option<u64>)`

- **interface**: `api.query.adminUtils.pqPreviousActivation`
- **modifier**: `Optional`
- **summary**: Activation boundaries before the pending rotation, restored independently on cancellation.

### `precompileEnable(PrecompileEnum)`: `bool`

- **interface**: `api.query.adminUtils.precompileEnable`
- **summary**: Map PrecompileEnum --> enabled


## `alphaAssets` {#pallet-alphaassets}

### `alphaBurned(NetUid)`: `AlphaBalance`

- **interface**: `api.query.alphaAssets.alphaBurned`
- **summary**: Total alpha burned per subnet through this pallet.

### `alphaRecycled(NetUid)`: `AlphaBalance`

- **interface**: `api.query.alphaAssets.alphaRecycled`
- **summary**: Total alpha recycled per subnet through this pallet.

### `palletVersion`: `u16`

- **interface**: `api.query.alphaAssets.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage

### `totalAlphaIssuance(NetUid)`: `AlphaBalance`

- **interface**: `api.query.alphaAssets.totalAlphaIssuance`
- **summary**: Total alpha issuance tracked by the pallet.


## `aura` {#pallet-aura}

### `authorities`: `Vec<SubtensorPqConsensusPqAuthorityId>`

- **interface**: `api.query.aura.authorities`
- **summary**: The current authority set.

### `currentSlot`: `Slot`

- **interface**: `api.query.aura.currentSlot`
- **summary**: The current slot of this block.

    This will be set in `on_initialize`.

### `palletVersion`: `u16`

- **interface**: `api.query.aura.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage

### `pendingAuthorities`: `(u64,Vec<SubtensorPqConsensusPqAuthorityId>)`

- **interface**: `api.query.aura.pendingAuthorities`
- **modifier**: `Optional`
- **summary**: Scheduled authority set waiting to activate at or after the given slot.


## `balances` {#pallet-balances}

### `account(AccountId32)`: `AccountData`

- **interface**: `api.query.balances.account`
- **summary**: The Balances pallet example of storing the balance of an account.

    **Example:**

    ```nocompile impl pallet_balances::Config for Runtime { type AccountStore = StorageMapShim<Self::Account<Runtime>, frame_system::Provider<Runtime>, AccountId, Self::AccountData<Balance>> } ```

    You can also store the balance of an account in the `System` pallet.

    **Example:**

    ```nocompile impl pallet_balances::Config for Runtime { type AccountStore = System } ```

    But this comes with tradeoffs, storing account balances in the system pallet stores `frame_system` data alongside the account data contrary to storing account balances in the `Balances` pallet, which uses a `StorageMap` to store balances data only. NOTE: This is only used in the case that this pallet is used to store balances.

### `freezes(AccountId32)`: `Vec<FrameSupportTokensMiscIdAmountRuntimeFreezeReason>`

- **interface**: `api.query.balances.freezes`
- **summary**: Freeze locks on account balances.

### `holds(AccountId32)`: `Vec<FrameSupportTokensMiscIdAmountRuntimeHoldReason>`

- **interface**: `api.query.balances.holds`
- **summary**: Holds on account balances.

### `inactiveIssuance`: `TaoBalance`

- **interface**: `api.query.balances.inactiveIssuance`
- **summary**: The total units of outstanding deactivated balance in the system.

### `locks(AccountId32)`: `Vec<PalletBalancesBalanceLock>`

- **interface**: `api.query.balances.locks`
- **summary**: Any liquidity locks on some account balances. NOTE: Should only be accessed when setting, changing and freeing a lock.

    Use of locks is deprecated in favour of freezes. See `https://github.com/paritytech/substrate/pull/12951/`

### `palletVersion`: `u16`

- **interface**: `api.query.balances.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage

### `reserves(AccountId32)`: `Vec<PalletBalancesReserveData>`

- **interface**: `api.query.balances.reserves`
- **summary**: Named reserves on some account balances.

    Use of reserves is deprecated in favour of holds. See `https://github.com/paritytech/substrate/pull/12951/`

### `totalIssuance`: `TaoBalance`

- **interface**: `api.query.balances.totalIssuance`
- **summary**: The total units issued in the system.


## `baseFee` {#pallet-basefee}

### `baseFeePerGas`: `U256`

- **interface**: `api.query.baseFee.baseFeePerGas`

### `elasticity`: `Permill`

- **interface**: `api.query.baseFee.elasticity`

### `palletVersion`: `u16`

- **interface**: `api.query.baseFee.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage


## `commitments` {#pallet-commitments}

### `channelCommitmentOf(u16, AccountId32, u8)`: `Registration`

- **interface**: `api.query.commitments.channelCommitmentOf`
- **modifier**: `Optional`
- **summary**: Independent channel commitment state; never aliases legacy mech-0 commitments.

### `channelLastCommitment(u16, AccountId32, u8)`: `u32`

- **interface**: `api.query.commitments.channelLastCommitment`
- **modifier**: `Optional`
- **summary**: Last write block for a channel target and hotkey.

### `channelMechanismConfigPurgeCursor(u16, u8)`: `u16`

- **interface**: `api.query.commitments.channelMechanismConfigPurgeCursor`
- **modifier**: `Optional`
- **summary**: Next channel whose burn configuration must be purged for a retired mechanism.

### `channelMechanismPurgeQueue(u16, u8)`: `Null`

- **interface**: `api.query.commitments.channelMechanismPurgeQueue`
- **modifier**: `Optional`
- **summary**: Retired mechanisms whose channel state must be drained before another count change. Individual rows avoid reading or rewriting a network-wide set during administration.

### `channelMechanismRowsDrained(u16, u8)`: `bool`

- **interface**: `api.query.commitments.channelMechanismRowsDrained`

### `channelMechanismTargetsOf(u16, u8, AccountId32, u8)`: `Null`

- **interface**: `api.query.commitments.channelMechanismTargetsOf`
- **modifier**: `Optional`
- **summary**: Mechanism-first targets make retirement a bounded prefix operation. The hotkey-first index continues to drive deregistration and deferred renames.

### `channelNetuidPurgeMechanism(NetUid)`: `MechId`

- **interface**: `api.query.commitments.channelNetuidPurgeMechanism`
- **modifier**: `Optional`
- **summary**: Next mechanism whose channel state must be removed during dissolution. Persisted so bounded retries never repeat completed mechanism cleanup.

### `channelNeuronPurgeQueue(u16, AccountId32)`: `Null`

- **interface**: `api.query.commitments.channelNeuronPurgeQueue`
- **modifier**: `Optional`
- **summary**: Hotkeys whose channel state must be removed by bounded idle work. The target index is retained until that work finishes so cancellation also finds migrated rows.

### `channelPurgePending(NetUid)`: `bool`

- **interface**: `api.query.commitments.channelPurgePending`
- **summary**: Channel cleanup has begun and must finish before dissolution can complete.

### `channelReservePayerOf(u16, AccountId32, u8)`: `AccountId32`

- **interface**: `api.query.commitments.channelReservePayerOf`
- **modifier**: `Optional`
- **summary**: Reserve payer for each channel commitment. Ownership swaps do not move reserves, so cleanup must release the original payer rather than the current owner.

### `channelRevealedCommitments(u16, AccountId32, u8)`: `Vec<(Bytes,u64)>`

- **interface**: `api.query.commitments.channelRevealedCommitments`
- **modifier**: `Optional`
- **summary**: Revealed fields retained for channel commitments.

### `channelSwapOrigins(u16, AccountId32, AccountId32)`: `Null`

- **interface**: `api.query.commitments.channelSwapOrigins`
- **modifier**: `Optional`
- **summary**: Reverse rename edges `(netuid, new hotkey, old hotkey)`. One row per edge supports overlapping renames and bounded cancellation without global scans.

### `channelSwapPendingHotkeys(u16, AccountId32)`: `AccountId32`

- **interface**: `api.query.commitments.channelSwapPendingHotkeys`
- **modifier**: `Optional`
- **summary**: Forward rename edges `(netuid, old hotkey) -> new hotkey`.

### `channelTargetsOf(u16, AccountId32, u8, u8)`: `Null`

- **interface**: `api.query.commitments.channelTargetsOf`
- **modifier**: `Optional`
- **summary**: Channel targets indexed by `(netuid, hotkey, mechanism, channel)`. One row per target keeps enqueue, move and cleanup work independent of set size.

### `channelTimelockedIndex(u16, u8, AccountId32)`: `Null`

- **interface**: `api.query.commitments.channelTimelockedIndex`
- **modifier**: `Optional`
- **summary**: Additional timelocked channel targets. Keyed separately from `TimelockedIndex` so its encoding and cursor remain backward compatible, while reveal and lifecycle work can use bounded storage iterators instead of copying a global set.

### `channelTimelockRevealCursor`: `Bytes`

- **interface**: `api.query.commitments.channelTimelockRevealCursor`
- **modifier**: `Optional`
- **summary**: Raw-key cursor for the bounded, round-robin channel reveal pass. An inclusive cursor survives removal of the previously visited row without starving other entries.

### `channelUsedSpaceOf(u16, AccountId32, u8)`: `UsageTracker`

- **interface**: `api.query.commitments.channelUsedSpaceOf`
- **modifier**: `Optional`
- **summary**: Per-target and hotkey tempo usage for free channel commitments.

### `commitBurnConfig(u16, u8)`: `CommitBurnParameters`

- **interface**: `api.query.commitments.commitBurnConfig`
- **modifier**: `Optional`
- **summary**: Optional floating burn price for each commitment channel.

### `commitBurnSequence(u16, u8)`: `u64`

- **interface**: `api.query.commitments.commitBurnSequence`
- **summary**: Per-channel monotonic burn receipt sequence.

### `commitmentOf(u16, AccountId32)`: `Registration`

- **interface**: `api.query.commitments.commitmentOf`
- **modifier**: `Optional`
- **summary**: Identity data by account

### `lastBondsReset(u16, AccountId32)`: `u32`

- **interface**: `api.query.commitments.lastBondsReset`
- **modifier**: `Optional`

### `lastCommitment(u16, AccountId32)`: `u32`

- **interface**: `api.query.commitments.lastCommitment`
- **modifier**: `Optional`

### `maxSpace`: `u32`

- **interface**: `api.query.commitments.maxSpace`

### `palletVersion`: `u16`

- **interface**: `api.query.commitments.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage

### `revealedCommitments(u16, AccountId32)`: `Vec<(Bytes,u64)>`

- **interface**: `api.query.commitments.revealedCommitments`
- **modifier**: `Optional`

### `timelockedIndex`: `BTreeSet`

- **interface**: `api.query.commitments.timelockedIndex`
- **summary**: Tracks all CommitmentOf that have at least one timelocked field.

### `timelockRevealCursor`: `(u16,AccountId32)`

- **interface**: `api.query.commitments.timelockRevealCursor`
- **modifier**: `Optional`
- **summary**: Last `TimelockedIndex` entry visited by a reveal pass that hit the per-block decryption budget. The next pass resumes after it so a burst of matured commitments at the front of the index cannot starve the rest. Absent when the previous pass covered the whole index.

### `usedSpaceOf(u16, AccountId32)`: `UsageTracker`

- **interface**: `api.query.commitments.usedSpaceOf`
- **modifier**: `Optional`
- **summary**: Maps (netuid, who) -> usage (how many “bytes” they've committed) in the RateLimit window


## `contracts` {#pallet-contracts}

### `codeInfoOf(H256)`: `CodeInfo`

- **interface**: `api.query.contracts.codeInfoOf`
- **modifier**: `Optional`
- **summary**: A mapping from a contract's code hash to its code info.

### `contractInfoOf(AccountId32)`: `ContractInfo`

- **interface**: `api.query.contracts.contractInfoOf`
- **modifier**: `Optional`
- **summary**: The code associated with a given account.

    TWOX-NOTE: SAFE since `AccountId` is a secure hash.

### `deletionQueue(u32)`: `Bytes`

- **interface**: `api.query.contracts.deletionQueue`
- **modifier**: `Optional`
- **summary**: Evicted contracts that await child trie deletion.

    Child trie deletion is a heavy operation depending on the amount of storage items stored in said trie. Therefore this operation is performed lazily in `on_idle`.

### `deletionQueueCounter`: `DeletionQueueManager`

- **interface**: `api.query.contracts.deletionQueueCounter`
- **summary**: A pair of monotonic counters used to track the latest contract marked for deletion and the latest deleted contract in queue.

### `migrationInProgress`: `Bytes`

- **interface**: `api.query.contracts.migrationInProgress`
- **modifier**: `Optional`
- **summary**: A migration can span across multiple blocks. This storage defines a cursor to track the progress of the migration, enabling us to resume from the last completed position.

### `nonce`: `u64`

- **interface**: `api.query.contracts.nonce`
- **summary**: This is a **monotonic** counter incremented on contract instantiation.

    This is used in order to generate unique trie ids for contracts. The trie id of a new contract is calculated from hash(account_id, nonce). The nonce is required because otherwise the following sequence would lead to a possible collision of storage:

    1. Create a new contract.
    2. Terminate the contract.
    3. Immediately recreate the contract with the same account_id.

    This is bad because the contents of a trie are deleted lazily and there might be storage of the old instantiation still in it when the new contract is created. Please note that we can't replace the counter by the block number because the sequence above can happen in the same block. We also can't keep the account counter in memory only because storage is the only way to communicate across different extrinsics in the same block.

    **Note:**

    Do not use it to determine the number of contracts. It won't be decremented if a contract is destroyed.

### `palletVersion`: `u16`

- **interface**: `api.query.contracts.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage

### `pristineCode(H256)`: `Bytes`

- **interface**: `api.query.contracts.pristineCode`
- **modifier**: `Optional`
- **summary**: A mapping from a contract's code hash to its code.


## `crowdloan` {#pallet-crowdloan}

### `contributions(u32, AccountId32)`: `TaoBalance`

- **interface**: `api.query.crowdloan.contributions`
- **modifier**: `Optional`
- **summary**: A map of crowdloan ids to their contributors and their contributions.

### `crowdloans(u32)`: `CrowdloanInfo`

- **interface**: `api.query.crowdloan.crowdloans`
- **modifier**: `Optional`
- **summary**: A map of crowdloan ids to their information.

### `currentCrowdloanId`: `u32`

- **interface**: `api.query.crowdloan.currentCrowdloanId`
- **modifier**: `Optional`
- **summary**: The current crowdloan id that will be set during the finalize call, making it temporarily accessible to the dispatched call.

### `hasMigrationRun(Bytes)`: `bool`

- **interface**: `api.query.crowdloan.hasMigrationRun`
- **summary**: Storage for the migration run status.

### `maxContributions(u32)`: `TaoBalance`

- **interface**: `api.query.crowdloan.maxContributions`
- **modifier**: `Optional`
- **summary**: A map of crowdloan ids to their optional maximum cumulative contribution per contributor.

### `nextCrowdloanId`: `u32`

- **interface**: `api.query.crowdloan.nextCrowdloanId`
- **summary**: The next incrementing crowdloan id.

### `palletVersion`: `u16`

- **interface**: `api.query.crowdloan.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage

### `preimageOwned(u32)`: `Null`

- **interface**: `api.query.crowdloan.preimageOwned`
- **modifier**: `Optional`
- **summary**: Marks crowdloans that acquired a per-crowdloan preimage lookup reference at creation.

    New crowdloans created with a non-inline finalization call insert an entry here when `Preimages::pick` is used. Legacy crowdloans (created via `bound` without a per-crowdloan request) have no entry, so `finalize` / `dissolve` must not call `Preimages::drop` for them — doing so could delete a shared preimage still needed by another live crowdloan.


## `drand` {#pallet-drand}

### `beaconConfig`: `BeaconConfiguration`

- **interface**: `api.query.drand.beaconConfig`
- **summary**: the drand beacon configuration

### `hasMigrationRun(Bytes)`: `bool`

- **interface**: `api.query.drand.hasMigrationRun`
- **summary**: Storage for migration run status

### `lastStoredRound`: `u64`

- **interface**: `api.query.drand.lastStoredRound`

### `nextUnsignedAt`: `u32`

- **interface**: `api.query.drand.nextUnsignedAt`
- **summary**: Defines the block when next unsigned transaction will be accepted.

    To prevent spam of unsigned (and unpaid!) transactions on the network, we only allow one transaction per block. This storage entry defines when new transaction is going to be accepted.

### `oldestStoredRound`: `u64`

- **interface**: `api.query.drand.oldestStoredRound`
- **summary**: oldest stored round

### `palletVersion`: `u16`

- **interface**: `api.query.drand.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage

### `pulses(u64)`: `Pulse`

- **interface**: `api.query.drand.pulses`
- **modifier**: `Optional`
- **summary**: map round number to pulse


## `ethereum` {#pallet-ethereum}

### `blockHash(U256)`: `H256`

- **interface**: `api.query.ethereum.blockHash`

### `counterForPending`: `u32`

- **interface**: `api.query.ethereum.counterForPending`
- **summary**: Counter for the related counted storage map

### `currentBlock`: `Block`

- **interface**: `api.query.ethereum.currentBlock`
- **modifier**: `Optional`
- **summary**: The current Ethereum block.

### `currentReceipts`: `Vec<EthereumReceiptReceiptV4>`

- **interface**: `api.query.ethereum.currentReceipts`
- **modifier**: `Optional`
- **summary**: The current Ethereum receipts.

### `currentTransactionStatuses`: `Vec<FpRpcTransactionStatus>`

- **interface**: `api.query.ethereum.currentTransactionStatuses`
- **modifier**: `Optional`
- **summary**: The current transaction statuses.

### `palletVersion`: `u16`

- **interface**: `api.query.ethereum.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage

### `pending(u32)`: `(EthereumTransactionTransactionV3,FpRpcTransactionStatus,EthereumReceiptReceiptV4)`

- **interface**: `api.query.ethereum.pending`
- **modifier**: `Optional`
- **summary**: Mapping from transaction index to transaction in the current building block.


## `evm` {#pallet-evm}

### `accountCodes(H160)`: `Bytes`

- **interface**: `api.query.evm.accountCodes`

### `accountCodesMetadata(H160)`: `CodeMetadata`

- **interface**: `api.query.evm.accountCodesMetadata`
- **modifier**: `Optional`

### `accountNonces(AccountId32)`: `u32`

- **interface**: `api.query.evm.accountNonces`
- **summary**: Nonces retained when a mapped balance account is reaped. Initialized lazily from the existing system nonce by `NoncePreservingAccountProvider`.

### `accountStorages(H160, H256)`: `H256`

- **interface**: `api.query.evm.accountStorages`

### `disableWhitelistCheck`: `bool`

- **interface**: `api.query.evm.disableWhitelistCheck`

### `palletVersion`: `u16`

- **interface**: `api.query.evm.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage

### `whitelistedCreators`: `Vec<H160>`

- **interface**: `api.query.evm.whitelistedCreators`


## `evmChainId` {#pallet-evmchainid}

### `chainId`: `u64`

- **interface**: `api.query.evmChainId.chainId`
- **summary**: The EVM chain ID.

### `palletVersion`: `u16`

- **interface**: `api.query.evmChainId.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage


## `grandpa` {#pallet-grandpa}

### `authorities`: `Vec<(SubtensorPqConsensusPqAuthorityId,u64)>`

- **interface**: `api.query.grandpa.authorities`
- **summary**: The current list of authorities.

### `currentSetId`: `u64`

- **interface**: `api.query.grandpa.currentSetId`
- **summary**: The number of changes (both in terms of keys and underlying economic responsibilities) in the "set" of Grandpa validators from genesis.

### `nextForced`: `u32`

- **interface**: `api.query.grandpa.nextForced`
- **modifier**: `Optional`
- **summary**: next block number where we can force a change.

### `palletVersion`: `u16`

- **interface**: `api.query.grandpa.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage

### `pendingChange`: `StoredPendingChange`

- **interface**: `api.query.grandpa.pendingChange`
- **modifier**: `Optional`
- **summary**: Pending change: (signaled at, scheduled change).

### `setIdSession(u64)`: `u32`

- **interface**: `api.query.grandpa.setIdSession`
- **modifier**: `Optional`
- **summary**: A mapping from grandpa set ID to the index of the *most recent* session for which its members were responsible.

    This is only used for validating equivocation proofs. An equivocation proof must contains a key-ownership proof for a given session, therefore we need a way to tie together sessions and GRANDPA set ids, i.e. we need to validate that a validator was the owner of a given key on a given session, and what the active set ID was during that session.

    TWOX-NOTE: `SetId` is not under user control.

### `stalled`: `(u32,u32)`

- **interface**: `api.query.grandpa.stalled`
- **modifier**: `Optional`
- **summary**: `true` if we are currently stalled.

### `state`: `StoredState`

- **interface**: `api.query.grandpa.state`
- **summary**: State of the current authority set.


## `hashedAccounts` {#pallet-hashedaccounts}

### `accounts(AccountId32)`: `AccountRecord`

- **interface**: `api.query.hashedAccounts.accounts`
- **modifier**: `Optional`
- **summary**: Permanent even when the balance becomes zero; never reset on re-registration.

### `derivedAuthorities(AccountId32)`: `DerivedAuthorityRecord`

- **interface**: `api.query.hashedAccounts.derivedAuthorities`
- **modifier**: `Optional`
- **summary**: Immutable protection, including after a pure proxy is killed.

### `derivedPqVerification`: `(u8,Option<AccountId32>,bool)`

- **interface**: `api.query.hashedAccounts.derivedPqVerification`
- **modifier**: `Optional`
- **summary**: Cursor for upgrading immutable, pre-version-1 derived quorum records. The tuple stores the dependency depth, last visited account and whether a later pass must visit deeper records.

### `evmAliases([u8;20])`: `AccountId32`

- **interface**: `api.query.hashedAccounts.evmAliases`
- **modifier**: `Optional`
- **summary**: Native hashed-account EVM addresses resolve to the permanent account.

### `hashedAccountRegistrationDeposit`: `TaoBalance`

- **interface**: `api.query.hashedAccounts.hashedAccountRegistrationDeposit`
- **summary**: Permanent reserve for each new classical, PQ, or protected derived account. Changes apply only to future registrations; existing reserves are unchanged.

### `mlDsaAccounts(AccountId32)`: `MlDsaAccountRecord`

- **interface**: `api.query.hashedAccounts.mlDsaAccounts`
- **modifier**: `Optional`
- **summary**: Separate storage preserves every v1 record's encoded representation.

### `palletVersion`: `u16`

- **interface**: `api.query.hashedAccounts.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage

### `registrationSponsor(AccountId32)`: `AccountId32`

- **interface**: `api.query.hashedAccounts.registrationSponsor`
- **modifier**: `Optional`
- **summary**: Sponsor that registered a direct hashed or ML-DSA account while unused (`generation == 0`). Removed on the account's first signed transaction.

### `statelessPqAuthorities(AccountId32)`: `Null`

- **interface**: `api.query.hashedAccounts.statelessPqAuthorities`
- **modifier**: `Optional`
- **summary**: Stateless fixed PQ keys (`FixedMlDsa65`, `FixedFalcon512`, `FixedFalcon1024`) that have opted into creating protected derived accounts, recording their PQ security floor on-chain without converting them into registered rotating identities.

### `verifiedDerivedPq(AccountId32)`: `Null`

- **interface**: `api.query.hashedAccounts.verifiedDerivedPq`
- **modifier**: `Optional`
- **summary**: Immutable derived records whose quorum was verified with scheme-aware external authority checks. Older records retain their original encoding.


## `lending` {#pallet-lending}

### `blockStartPools(NetUid)`: `BlockStartPool`

- **interface**: `api.query.lending.blockStartPools`
- **modifier**: `Optional`
- **summary**: The pool of each live subnet at the start of the block of its `at`: the reserves and the spot price the checks of an open read (`pool`). `on_initialize` writes it every block while any switch is on. A record of an earlier block is not read. The entry of a subnet is removed at its dissolution settlement.

### `buyLongLockedCollateral(u16, AccountId32)`: `(AccountId32,PalletSubtensorStakingLockLockState)`

- **interface**: `api.query.lending.buyLongLockedCollateral`
- **modifier**: `Optional`
- **summary**: The exact conviction state at a buying long's open. Kept separately from `LongPosition` so existing mainnet positions need no migration. The lock decays in place while the collateral is off-stake; collateral sales reduce it pro rata.

### `buyLongPositions(u16, AccountId32)`: `LongPosition`

- **interface**: `api.query.lending.buyLongPositions`
- **modifier**: `Optional`
- **summary**: Every open buying long, by subnet and holder. The holder never receives the lifted TAO: it is spent buying alpha, which is locked in `collateral` with the holder's own.

### `coldkeyRootStakeLockedTotal(AccountId32)`: `u64`

- **interface**: `api.query.lending.coldkeyRootStakeLockedTotal`
- **summary**: Total root stake locked across all hotkeys for `coldkey` by its open root-collateral shorts. Maintained `O(1)` alongside `RootStakeLockedTotal` so `total_root_stake_locked` is a single-key lookup instead of a prefix scan.

### `debtIndexes(NetUid)`: `DebtIndex`

- **interface**: `api.query.lending.debtIndexes`
- **modifier**: `Optional`
- **summary**: The debt index of every subnet with open positions: the running sums interest accrues on (`math::DebtSums` for its shorts, `math::RateSums` for its longs). `on_initialize` adds one block to each every block. A subnet gets its entry with its first position and loses it with its last, or at its dissolution settlement, which settles every position of the subnet at once.

### `holderHotkeyUseCount(AccountId32, AccountId32)`: `u32`

- **interface**: `api.query.lending.holderHotkeyUseCount`
- **summary**: Number of live positions of `coldkey` (root-collateral shorts, longs, and buy-longs) that currently reference `hotkey`. Maintained `O(1)` on every open, retire, move, hotkey swap, and coldkey swap so `uses_staking_hotkey` is an `O(1)` single-key lookup instead of scanning all holder positions.

### `holderPositions(AccountId32)`: `Vec<(PalletLendingSide,u16)>`

- **interface**: `api.query.lending.holderPositions`
- **summary**: The positions a coldkey holds, each by its side and its subnet: at most `MaxPositionsPerHolder`, shorts and longs together. An open enforces the cap, so a coldkey swap moves a bounded number of positions. Swap admission has the smaller measured re-key cap in [`crate::MAX_COLDKEY_SWAP_REKEY_POSITIONS`].

### `isBuyLongingEnabled`: `bool`

- **interface**: `api.query.lending.isBuyLongingEnabled`
- **summary**: The one switch of `open_buy_long`. Closing, interest, defaults, expiry and dissolution do not read it. False until root turns it on.

### `isLongingEnabled`: `bool`

- **interface**: `api.query.lending.isLongingEnabled`
- **summary**: The one switch of `open_long`. Closing, interest charges, defaults, expiry and dissolution settlement do not read it. False until root turns it on.

### `isShortingEnabled`: `bool`

- **interface**: `api.query.lending.isShortingEnabled`
- **summary**: The one switch of `open_short`. Closing, interest, defaults, expiry and dissolution settlement do not read it. False until root turns it on.

### `lendingParamsStore`: `LendingParams`

- **interface**: `api.query.lending.lendingParamsStore`
- **summary**: Live interest and size parameters. Written when the pallet is initialised and by `set_lending_params`.

### `longCollateralTotal(NetUid)`: `u64`

- **interface**: `api.query.lending.longCollateralTotal`
- **summary**: The alpha locked as collateral in the open longs of a subnet, in rao: the sum of their stored `A`. A dissolution splits the subnet's pot, with the lifted TAO of the longs counted in it, over this alpha with the alpha the cleanup counts: collateral is on no stake, so that count misses it.

### `longFlowOpened(u16, AccountId32)`: `FixedU128`

- **interface**: `api.query.lending.longFlowOpened`
- **modifier**: `Optional`
- **summary**: Decay clock at a tracked external borrow.

### `longLiftTotal(NetUid)`: `u64`

- **interface**: `api.query.lending.longLiftTotal`
- **summary**: The lifted TAO of the open longs of a subnet, in rao: the sum of their stored `L`. The lift cap reads it.

### `longParamsStore`: `LongParams`

- **interface**: `api.query.lending.longParamsStore`
- **summary**: Live long parameters. Written when the pallet is initialised and by `set_long_params`.

### `longPositions(u16, AccountId32)`: `LongPosition`

- **interface**: `api.query.lending.longPositions`
- **modifier**: `Optional`
- **summary**: Every open long, by subnet and holder: one per coldkey per subnet. Keyed by the subnet first, as `Positions` is.

### `longYieldPerRootProportion`: `u32`

- **interface**: `api.query.lending.longYieldPerRootProportion`
- **summary**: Long-side multiplier `X_long` on root proportion for the long staker yield: `y_long = X_long × root_proportion` (in bps). Default 2. Set by root with `set_long_yield_per_root_proportion`.

### `maxPositionsPerHolderStore`: `u32`

- **interface**: `api.query.lending.maxPositionsPerHolderStore`
- **summary**: Active per-wallet position limit. The encoded vector and default permit the compile-time bound of 256; root may lower it to preserve a smaller active limit.

### `opensInBlock`: `(u32,u32)`

- **interface**: `api.query.lending.opensInBlock`
- **summary**: `(block_number, count)` of new positions opened in the current block, used to bound per-block schedule spam at extrinsic admission so `on_initialize` stays atomic.

### `palletVersion`: `u16`

- **interface**: `api.query.lending.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage

### `positions(u16, AccountId32)`: `Position`

- **interface**: `api.query.lending.positions`
- **modifier**: `Optional`
- **summary**: Every open short, by subnet and holder: one per coldkey per subnet. Keyed by the subnet first, so the settlement of a dissolved subnet reads that subnet's shorts and no other.

### `residualAlpha(NetUid)`: `u64`

- **interface**: `api.query.lending.residualAlpha`
- **summary**: Minted alpha that defaulted minted shorts could not buy back and that the chain could not burn from the subnet's alpha reserve (the reserve floor), in rao. It stays in the subnet's alpha issuance. A lift-funded short adds nothing: it minted nothing. When the reserve can take the residual, that alpha is burned from `SubnetAlphaIn` at settlement and never lands here.

### `rootStakeLockedTotal(AccountId32, AccountId32)`: `u64`

- **interface**: `api.query.lending.rootStakeLockedTotal`
- **summary**: The sum of `ShortRootCollateral.locked` per `(coldkey, hotkey)` over all subnets: what the unstake, move, transfer and lock guards of `pallet_subtensor` read.

### `schedule(PalletLendingScheduleLane, [u8;8], [u8;8], (PalletLendingSide,u16,AccountId32))`: `Null`

- **interface**: `api.query.lending.schedule`
- **modifier**: `Optional`
- **summary**: When the chain acts on a position by itself (`schedule`): the window of its next interest charge and the window of its end. Every open position of a live subnet has one entry of the charge lane, in the window that ends at its `charge_by`, and one entry of the end lane of its side, in the set of its opening block, until the chain has ended it. A long whose end was refused has no end entry, and its charges try its default again.

    The keys are stored as they are, so the map iterates a lane by window and a window by ticket: the place of the position on the circle for that window. The hook reads the positions that fire at a block with one walk of an arc of each window in play.

### `scheduleTicket(PalletLendingScheduleLane, PalletLendingSide, u16, AccountId32)`: `([u8;8],[u8;8])`

- **interface**: `api.query.lending.scheduleTicket`
- **modifier**: `Optional`
- **summary**: Exact `Schedule` ticket of a position in a lane: `(window, ticket)`. The ticket mixes in the parent hash at schedule time, so remove and contains cannot recompute it. This map makes unschedule and "is scheduled" one lookup instead of a scan of the window. Kept apart from `Position` / `LongPosition` so those layouts stay unchanged.

### `shortCapPrincipalTotal(NetUid)`: `u64`

- **interface**: `api.query.lending.shortCapPrincipalTotal`
- **summary**: The protected opening principal of the open shorts of a subnet, in rao TAO: the sum of their `Position::opening_tao` (the frozen `max(P, floor(q * slow price))` of a new short, the stored `P` of one opened before it existed). The open-interest cap reads it with [`ShortLiftTotal`] and [`ShortClosedCountedThisBlock`] (Jacob, 2026-12-14), so a dump in the block of an open cannot shrink what a short counts against the cap. It moves no funds.

### `shortClosedCountedThisBlock(NetUid)`: `u64`

- **interface**: `api.query.lending.shortClosedCountedThisBlock`
- **summary**: The counted amount (`L` plus the protected opening principal) of shorts closed in the current block, in rao TAO. The open-interest cap still counts it until the next block, so a close cannot free room for a reopen in the same block (Igor / Jacob, 2026-12-10). Cleared at the start of every block in the lending hook.

### `shortFlowOpened(u16, AccountId32)`: `FixedU128`

- **interface**: `api.query.lending.shortFlowOpened`
- **modifier**: `Optional`
- **summary**: Flow clock at short open. Absent for shorts predating collection, whose proceeds were never debited. Removed with the position.

### `shortFunding`: `ShortKind`

- **interface**: `api.query.lending.shortFunding`
- **summary**: How new shorts are funded: lifted out of the pool (the default) or minted. Set by root with `set_short_funding`. Only an open reads it: an open short closes, defaults and settles by the kind it opened with.

### `shortLiftTotal(NetUid)`: `u64`

- **interface**: `api.query.lending.shortLiftTotal`
- **summary**: The lifted TAO of the open shorts of a subnet, in rao: the sum of their stored `L`. Zero for every minted short. The open-interest cap counts it with the protected opening principal (Jacob, 2026-12-10 / update 48: `L + B` toward the 1% limit).

### `shortParamsStore`: `ShortParams`

- **interface**: `api.query.lending.shortParamsStore`
- **summary**: Live short parameters. Written when the pallet is initialised and by `set_short_params`.

### `shortProceedsTotal(NetUid)`: `u64`

- **interface**: `api.query.lending.shortProceedsTotal`
- **summary**: The proceeds of the open shorts of a subnet, in rao TAO: the sum of their stored `P`. The TAO the shorts actually hold; the open-interest cap counts [`ShortCapPrincipalTotal`] instead.

### `shortRootCollateral(u16, AccountId32)`: `ShortRootLock`

- **interface**: `api.query.lending.shortRootCollateral`
- **modifier**: `Optional`
- **summary**: The root-stake lock backing the collateral `C` of a short, by subnet and holder. Present exactly while the short, opened with `open_short_with_root_stake`, has locked stake left; its `locked` is the short's `C`, and its custody holds `P + L`.

### `shortSettleAlpha(NetUid)`: `u64`

- **interface**: `api.query.lending.shortSettleAlpha`
- **modifier**: `Optional`
- **summary**: The slow average `SubnetAlphaIn` reserve used with `ShortSettlePrice` to price each short's own buy-back and each long's simulated debt sale at dissolution. Tracks with

    dissolving, cleared at cleanup.

### `shortSettlePrice(NetUid)`: `FixedU128`

- **interface**: `api.query.lending.shortSettlePrice`
- **modifier**: `Optional`
- **summary**: The slow average unclamped spot price used at dissolution for shorts and longs. Seeded at trading start (`start_call`) and by the storage migration for every trading subnet, from `max(ShortSlowPrice, SubnetMovingPrice)` when the slow cover EMA exists, else from the live pool spot. Stepped every block for every trading subnet with the same factor as `SubnetMovingPrice`, even with no open loans; frozen while the subnet is dissolving; cleared at dissolution cleanup.

### `shortSlowPrice(NetUid)`: `FixedU128`

- **interface**: `api.query.lending.shortSlowPrice`
- **modifier**: `Optional`
- **summary**: Slow spot price used only for short cover at open: half-life 25 blocks (~5 minutes). Seeded from the live pool spot the first time the always-on block hook visits a subnet, then stepped every block for every active trading subnet before any extrinsic — independent of the lending switches and of open position counts. Cover uses `max(start-of-block spot, this)`. Not [`ShortSettlePrice`] and not `SubnetMovingPrice`. Decided by Jacob on 2026-12-10; always-on walk approved as auditor finding 6.

### `shortYieldPerRootProportion`: `u32`

- **interface**: `api.query.lending.shortYieldPerRootProportion`
- **summary**: Short-side multiplier `X_short` on root proportion. Default 2. After the measured-yield change (2026-12-16) shorts use the EMA of nominator dividends when stored; when [`pallet_subtensor::SubnetStakerYieldEma`] is absent this value still seeds the short yield as `X_short × root_proportion` (and the first EMA sample blends from `2 × root_proportion`). Set by root with `set_short_yield_per_root_proportion`.

### `syntheticOutstanding(NetUid)`: `u64`

- **interface**: `api.query.lending.syntheticOutstanding`
- **summary**: The alpha the open shorts of a subnet sold and owe, in rao: the sum of their `q`, minted and lift-funded alike.

### `totalPositions`: `u32`

- **interface**: `api.query.lending.totalPositions`
- **summary**: Open positions on all subnets, shorts and longs together.


## `limitOrders` {#pallet-limitorders}

### `approvedOrders(AccountId32)`: `AccountOrderApprovals`

- **interface**: `api.query.limitOrders.approvedOrders`
- **modifier**: `Optional`
- **summary**: Bounded approvals and replay watermark, removed with the System account.

### `hasMigrationRun(Bytes)`: `bool`

- **interface**: `api.query.limitOrders.hasMigrationRun`
- **summary**: Tracks which named migrations have already been applied. Keyed by a short migration name; value is always `true`.

### `limitOrdersEnabled`: `bool`

- **interface**: `api.query.limitOrders.limitOrdersEnabled`
- **summary**: Switch to enable/disable the pallet; genesis enables configured deployments.

### `linkedOutputs(H256)`: `LinkedOutput`

- **interface**: `api.query.limitOrders.linkedOutputs`
- **modifier**: `Optional`
- **summary**: Output recorded by orders that declared `has_linked_order`, keyed by the provider's `OrderId`. Single-use: the first linked draw removes it.

### `orders(H256)`: `OrderStatus`

- **interface**: `api.query.limitOrders.orders`
- **modifier**: `Optional`
- **summary**: Tracks the on-chain status of a known `OrderId`. Absent ⇒ never seen (still executable if valid). Present ⇒ Fulfilled or Cancelled (both are terminal).

### `palletVersion`: `u16`

- **interface**: `api.query.limitOrders.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage


## `mevShield` {#pallet-mevshield}

### `authorKeys(PqAuthorityId)`: `Bytes`

- **interface**: `api.query.mevShield.authorKeys`
- **modifier**: `Optional`
- **summary**: Per-author ML-KEM-768 encapsulation key, updated each time the author produces a block.

### `counterForPendingExtrinsics`: `u32`

- **interface**: `api.query.mevShield.counterForPendingExtrinsics`
- **summary**: Counter for the related counted storage map

### `currentKey`: `Bytes`

- **interface**: `api.query.mevShield.currentKey`
- **modifier**: `Optional`
- **summary**: Current block author's ML-KEM-768 encapsulation key (internal, not for encryption).

### `extrinsicLifetime`: `u32`

- **interface**: `api.query.mevShield.extrinsicLifetime`
- **summary**: Configurable extrinsic lifetime (max block difference between submission and execution). Defaults to 10 blocks if not explicitly set.

### `hasMigrationRun(Bytes)`: `bool`

- **interface**: `api.query.mevShield.hasMigrationRun`
- **summary**: Stores whether some migration has been run.

### `lastAnnouncedBlock`: `u32`

- **interface**: `api.query.mevShield.lastAnnouncedBlock`
- **modifier**: `Optional`
- **summary**: Block number of the last `announce_next_key` inherent to enforce once-per-block execution.

### `maxExtrinsicWeight`: `u64`

- **interface**: `api.query.mevShield.maxExtrinsicWeight`
- **summary**: Configurable maximum weight for a single extrinsic dispatched during on_initialize. Extrinsics exceeding this limit are removed from the queue.

### `maxPendingExtrinsicsLimit`: `u32`

- **interface**: `api.query.mevShield.maxPendingExtrinsicsLimit`
- **summary**: Configurable maximum number of pending extrinsics. Defaults to 100 if not explicitly set via `set_max_pending_extrinsics`.

### `nextKey`: `Bytes`

- **interface**: `api.query.mevShield.nextKey`
- **modifier**: `Optional`
- **summary**: Key users should encrypt with (N+2 author's key).

### `nextKeyExpiresAt`: `u32`

- **interface**: `api.query.mevShield.nextKeyExpiresAt`
- **modifier**: `Optional`
- **summary**: Block number at which `NextKey` is no longer valid (exclusive upper bound). Updated every block during rotation.

### `nextPendingExtrinsicIndex`: `u32`

- **interface**: `api.query.mevShield.nextPendingExtrinsicIndex`
- **summary**: Next index to use when inserting a pending extrinsic (unique auto-increment).

### `onInitializeWeight`: `u64`

- **interface**: `api.query.mevShield.onInitializeWeight`
- **summary**: Configurable maximum weight for on_initialize processing. Defaults to 500_000_000_000 ref_time if not explicitly set.

### `palletVersion`: `u16`

- **interface**: `api.query.mevShield.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage

### `pendingExtrinsics(u32)`: `PendingExtrinsic`

- **interface**: `api.query.mevShield.pendingExtrinsics`
- **modifier**: `Optional`
- **summary**: Storage map for encrypted extrinsics to be executed in on_initialize. Uses u32 index for `O(1)` insertion and removal. Count is maintained automatically.

### `pendingKey`: `Bytes`

- **interface**: `api.query.mevShield.pendingKey`
- **modifier**: `Optional`
- **summary**: Next block author's key, staged here before promoting to `CurrentKey`.

### `pendingKeyExpiresAt`: `u32`

- **interface**: `api.query.mevShield.pendingKeyExpiresAt`
- **modifier**: `Optional`
- **summary**: Block number at which `PendingKey` is no longer valid (exclusive upper bound). Updated every block during rotation.


## `multisig` {#pallet-multisig}

### `multisigs(AccountId32, [u8;32])`: `Multisig`

- **interface**: `api.query.multisig.multisigs`
- **modifier**: `Optional`
- **summary**: The set of open multisig operations.

### `palletVersion`: `u16`

- **interface**: `api.query.multisig.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage


## `pqKeys` {#pallet-pqkeys}

### `bindingH160OfAccount(AccountId32)`: `H160`

- **interface**: `api.query.pqKeys.bindingH160OfAccount`
- **modifier**: `Optional`
- **summary**: Reverse lookup for bound H160 backing accounts whose addresses cannot be derived.

### `bindingIndexProgress`: `H160IndexProgress`

- **interface**: `api.query.pqKeys.bindingIndexProgress`
- **modifier**: `Optional`
- **summary**: Backfill progress for historical revealed and rotating H160 bindings.

### `commitmentIndexRepair`: `Option`

- **interface**: `api.query.pqKeys.commitmentIndexRepair`
- **modifier**: `Optional`
- **summary**: Present while indexing pre-v1 H160 commitments. The stored address is the last processed key, or None before the first page.

### `ecFrozen`: `bool`

- **interface**: `api.query.pqKeys.ecFrozen`
- **summary**: Freezes all sr25519, ed25519 and ECDSA account authentication.

### `migratedAccounts(AccountId32)`: `Null`

- **interface**: `api.query.pqKeys.migratedAccounts`
- **modifier**: `Optional`
- **summary**: Accounts migrated in place to `HashedAccounts` V1 rotating wallets via ZK seed proof.

### `migratedH160(H160)`: `AccountId32`

- **interface**: `api.query.pqKeys.migratedH160`
- **modifier**: `Optional`
- **summary**: Ethereum H160 addresses migrated in place to `HashedAccounts` V1 rotating wallets.

### `migrationsBlockNumber`: `u32`

- **interface**: `api.query.pqKeys.migrationsBlockNumber`
- **summary**: Block number paired with the migration count.

### `migrationsThisBlock`: `u32`

- **interface**: `api.query.pqKeys.migrationsThisBlock`
- **summary**: Number of successful fee-free unsigned migrations in this block.

### `palletVersion`: `u16`

- **interface**: `api.query.pqKeys.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage

### `pqCommitmentAccountOfH160(H160)`: `AccountId32`

- **interface**: `api.query.pqKeys.pqCommitmentAccountOfH160`
- **modifier**: `Optional`

### `pqCommitmentH160OfAccount(AccountId32)`: `H160`

- **interface**: `api.query.pqKeys.pqCommitmentH160OfAccount`
- **modifier**: `Optional`
- **summary**: Both directions are explicit: rotation and reveal never scan the H160 keyspace.

### `pqCommitmentOf(AccountId32)`: `KeyCommitment`

- **interface**: `api.query.pqKeys.pqCommitmentOf`
- **modifier**: `Optional`
- **summary**: Sibling maps preserve the encoding of existing revealed ML-DSA bindings.

### `pqCommitmentOfH160(H160)`: `KeyCommitment`

- **interface**: `api.query.pqKeys.pqCommitmentOfH160`
- **modifier**: `Optional`

### `pqKeyOf(AccountId32)`: `BoundPqKey`

- **interface**: `api.query.pqKeys.pqKeyOf`
- **modifier**: `Optional`

### `pqKeyOfH160(H160)`: `BoundPqKey`

- **interface**: `api.query.pqKeys.pqKeyOfH160`
- **modifier**: `Optional`
- **summary**: The immutable Ethereum address binding. The seed-proof migration must call `do_bind_h160` too, keeping this storage layout and all invariants.


## `preimage` {#pallet-preimage}

### `palletVersion`: `u16`

- **interface**: `api.query.preimage.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage

### `preimageFor(H256, u32)`: `Bytes`

- **interface**: `api.query.preimage.preimageFor`
- **modifier**: `Optional`

### `requestStatusFor(H256)`: `RequestStatus`

- **interface**: `api.query.preimage.requestStatusFor`
- **modifier**: `Optional`
- **summary**: The request status of a given hash.

### `statusFor(H256)`: `OldRequestStatus`

- **interface**: `api.query.preimage.statusFor`
- **modifier**: `Optional`
- **summary**: The request status of a given hash.


## `proxy` {#pallet-proxy}

### `announcements(AccountId32)`: `(Vec<PalletSubtensorProxyAnnouncement>,u64)`

- **interface**: `api.query.proxy.announcements`
- **summary**: The announcements made by the proxy (key).

### `announcementValidFrom`: `u32`

- **interface**: `api.query.proxy.announcementValidFrom`
- **modifier**: `Optional`
- **summary**: The first block whose announcements were created under the restricted-proxy filter. Entries from earlier blocks remain removable (and their deposits recoverable), but can never authorize a call after the runtime upgrade.

### `lastCallResult(AccountId32)`: `Result`

- **interface**: `api.query.proxy.lastCallResult`
- **modifier**: `Optional`
- **summary**: The result of the last call made by the proxy (key).

### `palletVersion`: `u16`

- **interface**: `api.query.proxy.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage

### `proxies(AccountId32)`: `(Vec<PalletSubtensorProxyProxyDefinition>,u64)`

- **interface**: `api.query.proxy.proxies`
- **summary**: The set of account proxies. Maps the account which has delegated to the accounts which are being delegated to, together with the amount held on deposit.

### `realPaysFeeConsentV1(AccountId32, AccountId32)`: `Null`

- **interface**: `api.query.proxy.realPaysFeeConsentV1`
- **modifier**: `Optional`
- **summary**: Tracks which (real, delegate) pairs have opted in to the real account paying transaction fees for proxy calls made by the delegate. Existence of an entry means the real account pays; absence means the delegate pays (default).

    The versioned prefix deliberately requires renewed consent after the authorization fix. Legacy `RealPaysFee` entries cannot distinguish owner consent from restricted-proxy grants, so copying them would preserve unauthorized spending permissions.


## `randomnessCollectiveFlip` {#pallet-randomnesscollectiveflip}

### `palletVersion`: `u16`

- **interface**: `api.query.randomnessCollectiveFlip.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage

### `randomMaterial`: `Vec<H256>`

- **interface**: `api.query.randomnessCollectiveFlip.randomMaterial`
- **summary**: Series of block headers from the last 81 blocks that acts as random seed material. This is arranged as a ring buffer with `block_number % 81` being the index into the `Vec` of the oldest hash.


## `safeMode` {#pallet-safemode}

### `deposits(AccountId32, u32)`: `TaoBalance`

- **interface**: `api.query.safeMode.deposits`
- **modifier**: `Optional`
- **summary**: Holds the reserve that was taken from an account at a specific block number.

    This helps governance to have an overview of outstanding deposits that should be returned or slashed.

### `enteredUntil`: `u32`

- **interface**: `api.query.safeMode.enteredUntil`
- **modifier**: `Optional`
- **summary**: Contains the last block number that the safe-mode will remain entered in.

    Set to `None` when safe-mode is exited.

    Safe-mode is automatically exited when the current block number exceeds this value.

### `palletVersion`: `u16`

- **interface**: `api.query.safeMode.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage


## `scheduler` {#pallet-scheduler}

### `agenda(u32)`: `Vec<Option<PalletSchedulerScheduled>>`

- **interface**: `api.query.scheduler.agenda`
- **summary**: Items to be executed, indexed by the block number that they should be executed on.

### `incompleteSince`: `u32`

- **interface**: `api.query.scheduler.incompleteSince`
- **modifier**: `Optional`
- **summary**: Block number at which the agenda began incomplete execution.

### `lookup([u8;32])`: `(u32,u32)`

- **interface**: `api.query.scheduler.lookup`
- **modifier**: `Optional`
- **summary**: Lookup from a name to the block number and index of the task.

    For v3 -> v4 the previously unbounded identities are Blake2-256 hashed to form the v4 identities.

### `palletVersion`: `u16`

- **interface**: `api.query.scheduler.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage

### `retries(u32, u32)`: `RetryConfig`

- **interface**: `api.query.scheduler.retries`
- **modifier**: `Optional`
- **summary**: Retry configurations for items to be executed, indexed by task address.


## `substrate` {#pallet-substrate}

### `changesTrieConfig`: `u32`

- **interface**: `api.query.substrate.changesTrieConfig`
- **modifier**: `Required`
- **summary**: Changes trie configuration is stored under this key.

### `childStorageKeyPrefix`: `u32`

- **interface**: `api.query.substrate.childStorageKeyPrefix`
- **modifier**: `Required`
- **summary**: Prefix of child storage keys.

### `code`: `Bytes`

- **interface**: `api.query.substrate.code`
- **modifier**: `Required`
- **summary**: Wasm code of the runtime.

### `defaultChildStorageKeyPrefix`: `u32`

- **interface**: `api.query.substrate.defaultChildStorageKeyPrefix`
- **modifier**: `Required`
- **summary**: Prefix of the default child storage keys in the top trie.

### `extrinsicIndex`: `u32`

- **interface**: `api.query.substrate.extrinsicIndex`
- **modifier**: `Required`
- **summary**: Current extrinsic index (u32) is stored under this key.

### `heapPages`: `u64`

- **interface**: `api.query.substrate.heapPages`
- **modifier**: `Required`
- **summary**: Number of wasm linear memory pages required for execution of the runtime.

### `intrablockEntropy`: `[u8;32]`

- **interface**: `api.query.substrate.intrablockEntropy`
- **modifier**: `Required`
- **summary**: Current intra-block entropy (a universally unique `[u8; 32]` value) is stored here.

### `storageVersionStorageKeyPostfix`: `u16`

- **interface**: `api.query.substrate.storageVersionStorageKeyPostfix`
- **modifier**: `Required`
- **summary**: The storage key postfix that is used to store the [`StorageVersion`] per pallet.

### `transactionLevelKey`: `u32`

- **interface**: `api.query.substrate.transactionLevelKey`
- **modifier**: `Required`
- **summary**: The key that holds the current number of active layers.


## `subtensorModule` {#pallet-subtensormodule}

### `accountFlags(AccountId32)`: `u128`

- **interface**: `api.query.subtensorModule.accountFlags`
- **summary**: MAP ( coldkey ) --> flags | Account-level flags. Defaults to zero.

### `accumulatedLeaseDividends(u32)`: `AlphaBalance`

- **interface**: `api.query.subtensorModule.accumulatedLeaseDividends`
- **summary**: MAP ( lease_id ) --> accumulated_dividends | The accumulated dividends for a given lease that needs to be distributed.

### `active(NetUid)`: `Vec<bool>`

- **interface**: `api.query.subtensorModule.active`
- **summary**: MAP ( netuid ) --> active

### `activityCutoff(NetUid)`: `u16`

- **interface**: `api.query.subtensorModule.activityCutoff`
- **summary**: MAP ( netuid ) --> activity_cutoff

### `activityCutoffFactorMilli(NetUid)`: `u32`

- **interface**: `api.query.subtensorModule.activityCutoffFactorMilli`
- **summary**: MAP ( netuid ) --> activity-cutoff factor in per-mille epochs (1/1000 granularity). Effective cutoff in blocks = `(factor × tempo) / 1000`, clamped to ≥ 1.

### `adjustmentAlpha(NetUid)`: `u64`

- **interface**: `api.query.subtensorModule.adjustmentAlpha`
- **summary**: MAP ( netuid ) --> adjustment_alpha

### `adjustmentInterval(NetUid)`: `u16`

- **interface**: `api.query.subtensorModule.adjustmentInterval`
- **summary**: MAP ( netuid ) --> adjustment_interval

### `adminFreezeWindow`: `u16`

- **interface**: `api.query.subtensorModule.adminFreezeWindow`
- **summary**: Global window (in blocks) at the end of each tempo where admin ops are disallowed

### `alphaDividendsPerSubnet(u16, AccountId32)`: `AlphaBalance`

- **interface**: `api.query.subtensorModule.alphaDividendsPerSubnet`
- **summary**: DMAP ( netuid, hotkey ) --> u64 | Last alpha dividend this hotkey got on tempo.

### `alphaShareEpoch(AccountId32, AccountId32, u16)`: `u64`

- **interface**: `api.query.subtensorModule.alphaShareEpoch`
- **summary**: NMAP ( hot, cold, netuid ) --> epoch | Pool epoch in which an `AlphaV2` (or legacy `Alpha`) share row was last written. Absent means epoch 0.

### `alphaSharePoolEpoch(AccountId32, u16)`: `u64`

- **interface**: `api.query.subtensorModule.alphaSharePoolEpoch`
- **summary**: DMAP ( hot, netuid ) --> epoch | Generation of the hotkey's alpha share pool on a subnet. Incremented each time the pool is closed (its share denominator is written to zero because the pool holds no value). Share rows stamped with an older epoch belong to a closed pool and are read as absent, so they can never claim value deposited later.

### `alphaSigmoidSteepness(NetUid)`: `i16`

- **interface**: `api.query.subtensorModule.alphaSigmoidSteepness`
- **summary**: MAP ( netuid ) --> AlphaSigmoidSteepness

### `alphaV2(AccountId32, AccountId32, u16)`: `SafeFloat`

- **interface**: `api.query.subtensorModule.alphaV2`
- **summary**: NMAP ( hot, cold, netuid ) --> alpha | Returns the alpha shares for a hotkey, coldkey, netuid triplet, stores SafeFloat.

### `alphaV2MapLastKey`: `Option`

- **interface**: `api.query.subtensorModule.alphaV2MapLastKey`
- **summary**: Contains last AlphaV2 storage map key to iterate (check first)

### `alphaValues(NetUid)`: `(u16,u16)`

- **interface**: `api.query.subtensorModule.alphaValues`
- **summary**: MAP ( netuid ) --> (alpha_low, alpha_high)

### `associatedEvmAddress(u16, u16)`: `(H160,u64)`

- **interface**: `api.query.subtensorModule.associatedEvmAddress`
- **modifier**: `Optional`
- **summary**: DMAP (netuid, uid) --> (H160, last_block_where_ownership_was_proven)

### `associatedUidsByEvmAddress(u16, H160)`: `Vec<(u16,u64)>`

- **interface**: `api.query.subtensorModule.associatedUidsByEvmAddress`
- **summary**: DMAP (netuid, H160) --> associated UIDs and last block where ownership was proven.

### `autoParentDelegationEnabled(AccountId32)`: `bool`

- **interface**: `api.query.subtensorModule.autoParentDelegationEnabled`
- **summary**: MAP ( hotkey ) --> parent_delegation_enabled

    When `true`, this root validator allows auto parent delegation: new subnets childkey existing root validators to the new owner, and a new root validator childkeys to all current subnet owners. Defaults to `true`; validators can opt out at any time by calling `set_auto_parent_delegation_enabled(false)`.

### `autoStakeDestination(AccountId32, u16)`: `AccountId32`

- **interface**: `api.query.subtensorModule.autoStakeDestination`
- **modifier**: `Optional`
- **summary**: DMAP ( cold, netuid )--> hot | Returns the hotkey a coldkey will autostake to with mining rewards.

### `autoStakeDestinationColdkeys(AccountId32, u16)`: `Vec<AccountId32>`

- **interface**: `api.query.subtensorModule.autoStakeDestinationColdkeys`
- **summary**: DMAP ( hot, netuid )--> Vec\<cold> | Returns a list of coldkeys that are autostaking to a hotkey

### `axons(u16, AccountId32)`: `AxonInfo`

- **interface**: `api.query.subtensorModule.axons`
- **modifier**: `Optional`
- **summary**: MAP ( netuid, hotkey ) --> axon_info

### `basketClaimed(AccountId32, AccountId32)`: `i128`

- **interface**: `api.query.subtensorModule.basketClaimed`
- **summary**: DMAP ( validator_hotkey, staker_coldkey ) --> fund shares already claimed (watermark).

    Signed on purpose, for two reasons. First, stake-change rebasing (`claimed ± rate * delta`) must be exact in both directions: with an unsigned floor, unstaking root before claiming would clip the rebase at zero, silently forfeiting the staker's accrued entitlement and permanently stranding the matching shares (and their escrow value) in the fund. Second, this map doubles as the grant ledger for direct deposits: `stake_into_basket` credits its minted shares by *decrementing* the watermark (`owed = rate * root_stake - claimed`), so a persistent negative value is an intentional unconditional share grant, not a rebasing artifact.

### `basketClaimForfeitCapTao`: `u64`

- **interface**: `api.query.subtensorModule.basketClaimForfeitCapTao`
- **summary**: ITEM --> rao value a claimant's slice of a row may be worth, at the anchored mark, and still be skipped by either dust rule. A row the rules mark as dust whose slice for this claimant is worth more than this is sold as before, so no single skipped slice ever leaves more than this in the fund. `0` turns every skip off (a slice can only be skipped if it is worth nothing). Set via `AdminUtils::sudo_set_basket_claim_dust`.

### `basketClaimRowDustBps`: `u16`

- **interface**: `api.query.subtensorModule.basketClaimRowDustBps`
- **summary**: ITEM --> relative part of the row-dust floor, in basis points of the fund's anchored NAV (see [`BasketClaimRowDustCapTao`]). Keeps the floor proportionate for small funds. `0` disables the row skip. Set via `AdminUtils::sudo_set_basket_claim_dust`.

### `basketClaimRowDustCapTao`: `u64`

- **interface**: `api.query.subtensorModule.basketClaimRowDustCapTao`
- **summary**: ITEM --> cap, in rao, of the row-dust floor of a root claim. A claim skips a fund row entirely when the fund's whole holding on that subnet is worth less than `min(this cap, BasketClaimRowDustBps × anchored NAV)` at the anchored mark: the row is neither sold nor paid, and the claimant's slice of it (below the floor by construction) stays in the fund for the remaining holders. `0` disables the row skip. Set via `AdminUtils::sudo_set_basket_claim_dust`.

### `basketClaimSliceDustTao`: `u64`

- **interface**: `api.query.subtensorModule.basketClaimSliceDustTao`
- **summary**: ITEM --> rao value below which a root claim skips a fund row for this claimant: when the claimant's pro-rata slice of the row is worth less than this at the anchored mark, the row is neither sold nor paid and the slice stays in the fund for the remaining holders. `0` disables the skip. Set via `AdminUtils::sudo_set_basket_claim_dust`.

### `basketConcentrationCap`: `u16`

- **interface**: `api.query.subtensorModule.basketConcentrationCap`
- **summary**: ITEM --> max share of a fund's NAV one holding may reach through a `swap_basket` buy, u16-normalized (`u16::MAX` = 100%). Holdings are marked at realizable value. A cap of 1/16 forces a traded fund to spread across at least 16 holdings, so trading cannot recreate single-subnet concentration. Only buys are checked: a holding that grows past the cap through price appreciation or in-place dividends is left alone (it can be sold down, not topped up). Skipped at check time while fewer subnets exist than the cap demands (young chains, tests). Set via `AdminUtils::sudo_set_basket_concentration_cap`.

### `basketDailyTurnoverCap`: `u16`

- **interface**: `api.query.subtensorModule.basketDailyTurnoverCap`
- **summary**: ITEM --> capacity of a fund's `swap_basket` turnover bucket as a u16-normalized share of the fund's NAV (`u16::MAX` = 100%). The bucket refills continuously over [`BasketTradeRefillBlocks`], so at most one capacity can be pushed through the fund at any instant. Each leg is also bounded by [`BasketTradeMaxSlippageBps`] around the reference selected by [`BasketTradePriceReferenceMode`]. Set via `AdminUtils::sudo_set_basket_daily_turnover_cap`.

### `basketDepositedTao(AccountId32)`: `TaoBalance`

- **interface**: `api.query.subtensorModule.basketDepositedTao`
- **summary**: MAP ( validator_hotkey ) --> lifetime realizable TAO value deposited into the basket.

    Cumulative sum of every deposit's `value_added`: the realizable NAV the deposit actually added (net of buy slippage and fees), deliberately less than the raw TAO deployed. Both dividend deposits and direct `stake_into_basket` deposits accumulate here, and dividend deposits add their full `value_added` even though only the stakers' attribution fraction mints shares. Together with [`BasketRedeemedTao`] this makes lifetime fund performance (`(NAV + redeemed) / deposited`) and deposit-rate metrics computable from two storage reads, with no event indexing. Follows the fund across hotkey swaps.

### `basketLiquidityCap`: `u16`

- **interface**: `api.query.subtensorModule.basketLiquidityCap`
- **summary**: ITEM --> max share of a subnet's alpha reserve (`SubnetAlphaIn`) a fund may hold on that subnet after a `swap_basket` buy (u16-normalized, `u16::MAX` = 100%).

    The concentration cap ([`BasketConcentrationCap`]) marks holdings at realizable value, which is bounded by the pool's TAO reserve, so on a thin pool a fund could keep buying while counterparties sell back into its own price support and the realizable share never grows. This cap bounds the fund's exposure to any one pool's liquidity instead: with cap `L` the value at risk on a pool with TAO reserve `R` is about `R × L² / (1 + L)` (≈ 1% of `R` at 10%). Set via `AdminUtils::sudo_set_basket_liquidity_cap`.

### `basketLiquidityUsed(AccountId32, u16)`: `(u64,u64)`

- **interface**: `api.query.subtensorModule.basketLiquidityUsed`
- **modifier**: `Optional`
- **summary**: MAP ( validator_hotkey, netuid ) --> `(alpha_bought, last_block)` of destination-pool flow used by `swap_basket` in the current refill window.

    The standing-position liquidity cap resets when the fund sells the holding back to zero. This map does not: it accumulates alpha bought into `netuid` and decays to zero over [`BasketTradeRefillBlocks`], so accumulate/unwind cycles cannot spend the turnover budget as band slack. Follows the fund on hotkey swap (higher used, later block).

### `basketLiveAlpha(AccountId32, u16)`: `u64`

- **interface**: `api.query.subtensorModule.basketLiveAlpha`
- **summary**: MAP ( validator_hotkey, netuid ) --> this fund's tracked live alpha (escrow + pending). Mutated only in lockstep with [`SubnetBasketLiveAlpha`]. Settle uses this watermark, never a re-read of escrow+pending, so dividends cannot desync fund holdings from the subnet total.

### `basketMinTradeTao`: `u64`

- **interface**: `api.query.subtensorModule.basketMinTradeTao`
- **summary**: Minimum TAO value, in rao, through the middle of each basket trade leg. Defaults to 0.5 TAO. Set via `AdminUtils::sudo_set_basket_min_trade_tao`. The effective minimum is also bounded below by `DefaultMinStake`.

### `basketRate(AccountId32)`: `FixedI128`

- **interface**: `api.query.subtensorModule.basketRate`
- **summary**: MAP ( validator_hotkey ) --> cumulative fund-shares-per-root-stake accumulator.

    Each dividend deposit increments this by `minted_shares / total_root_stake`. A staker's gross entitlement is `BasketRate * root_stake`; net owed subtracts their [`BasketClaimed`] watermark. Stake additions/removals rebase the watermark by `rate * delta` so changing root stake never retroactively grants or removes accrued claimable.

### `basketRedeemedTao(AccountId32)`: `TaoBalance`

- **interface**: `api.query.subtensorModule.basketRedeemedTao`
- **summary**: MAP ( validator_hotkey ) --> lifetime TAO redeemed (claimed) out of the basket.

    Cumulative sum of every claim's realized payout. See [`BasketDepositedTao`].

### `basketRowsCountedAt(AccountId32)`: `(u64,u32,Option<PalletSubtensorStakingClaimRootRootClaimHotkeyWork>)`

- **interface**: `api.query.subtensorModule.basketRowsCountedAt`
- **modifier**: `Optional`
- **summary**: MAP ( validator_hotkey ) --> `(block, extrinsic_index, count)`: the rows and the queued dividend credits of the fund, as the transaction `(block, extrinsic_index)` counted them for the weight of `claim_root_with_hotkey`. `count` is `None` for a fund above the limit of one claim. The weight of that call is computed several times in one transaction: by the block executive, by the fee logic, and by each batch or proxy that holds the call. The first of them counts the fund and writes this record. The others, and the claim, read it. A record of an earlier transaction has no effect. Only a hotkey whose fund has a row or a queued credit gets a record, and a hotkey swap removes it: at most one entry for each fund.

### `basketRowsOpenedAt(AccountId32)`: `(u64,u32)`

- **interface**: `api.query.subtensorModule.basketRowsOpenedAt`
- **modifier**: `Optional`
- **summary**: MAP ( validator_hotkey ) --> `(block, extrinsic_index)` of the last transaction in which a `swap_basket` buy or a hotkey swap gave the fund a row that its single-hotkey claim weight had not counted. `claim_root_with_hotkey` declares its weight from the fund's rows before the transaction runs, so a claim later in that same transaction is refused (`RootClaimTooHeavy`). A hotkey swap removes the record of the old hotkey.

### `basketSellAllowance(AccountId32, u16)`: `TaoBalance`

- **interface**: `api.query.subtensorModule.basketSellAllowance`
- **summary**: MAP ( validator_hotkey, netuid ) --> banked TAO this fund may still extract by `swap_basket`-selling that subnet's basket alpha. Settled from [`SubnetBasketSellRate`] before holding changes and before sells; decreased by realized extraction (including uncapped staker claims, saturating at 0).

### `basketSellRateLast(AccountId32, u16)`: `FixedU128`

- **interface**: `api.query.subtensorModule.basketSellRateLast`
- **summary**: MAP ( validator_hotkey, netuid ) --> last settled [`SubnetBasketSellRate`] (`R_last`).

### `basketShares(AccountId32)`: `u64`

- **interface**: `api.query.subtensorModule.basketShares`
- **summary**: MAP ( validator_hotkey ) --> total outstanding basket fund shares `P`.

    A validator's beta basket is a single fund: its holdings are the escrow stake positions `(hotkey, escrow, netuid)` across subnets (the root slot is the fund's TAO/cash position), and its net asset value `N` is the realizable (slippage-aware) TAO value of those holdings. Stakers' entitlements are denominated in *fund shares*, never in any particular subnet's alpha: dividend deposits mint `value_added * P / N` shares, where `value_added` is the realizable NAV the deposit actually added, and redemption pays the staker's owed share fraction `owed / P` of every holding, sold pro-rata. Direct `stake_into_basket` deposits additionally cap that NAV-priced mint by the fraction of every existing holding actually acquired, so their proportional redemption cannot sell more units than they bought. Their shares are credited through the signed [`BasketClaimed`] watermark. Because entitlement is decoupled from composition, holdings can be rebalanced (validator-directed trading, dissolution conversions) without touching any staker's claim.

### `basketTradeBucket(AccountId32)`: `(u64,u64)`

- **interface**: `api.query.subtensorModule.basketTradeBucket`
- **modifier**: `Optional`
- **summary**: MAP ( validator_hotkey ) --> `(tao_available, last_refill_block)` of the fund's `swap_basket` turnover bucket. A missing row is a full bucket (a new fund starts full). On each trade the bucket is refilled for the blocks elapsed since `last_refill_block` at `budget / BasketTradeRefillBlocks` per block, clamped to one budget (NAV at that moment), then the TAO through the middle of the swap is taken out. Follows the fund on hotkey swap (lower level, later refill block).

### `basketTradeMaxSlippageBps`: `u16`

- **interface**: `api.query.subtensorModule.basketTradeMaxSlippageBps`
- **summary**: Maximum `swap_basket` leg price deviation from its selected reference, in basis points (`10_000` = 100%). Defaults to 2% around the strictest EMA/spot reference. Set via `AdminUtils::sudo_set_basket_trade_max_slippage_bps`.

### `basketTradePriceReferenceMode`: `BasketTradePriceReference`

- **interface**: `api.query.subtensorModule.basketTradePriceReferenceMode`
- **summary**: Price reference for `swap_basket` leg bounds. Defaults to the strictest of slow EMA, fast EMA, and spot. Governance can select `SpotOnly` through `AdminUtils::sudo_set_basket_trade_price_reference`.

### `basketTradeRefillBlocks`: `u64`

- **interface**: `api.query.subtensorModule.basketTradeRefillBlocks`
- **summary**: Blocks for an empty `swap_basket` turnover bucket to refill completely and for destination-pool flow usage to decay to zero. Defaults to 7200 blocks. Set via `AdminUtils::sudo_set_basket_trade_refill_blocks`; zero is rejected.

### `basketTradingEnabled`: `bool`

- **interface**: `api.query.subtensorModule.basketTradingEnabled`
- **summary**: Master switch for `swap_basket` (validator-directed basket rebalancing). Defaults to OFF. Flipped on via `AdminUtils::sudo_set_basket_trading_enabled`. Gates only the trade path: deposits, claims, dividend accrual, and all read paths are unaffected.

### `basketTradingFrozen(AccountId32)`: `Null`

- **interface**: `api.query.subtensorModule.basketTradingFrozen`
- **modifier**: `Optional`
- **summary**: SET ( validator_hotkey ) --> basket trading frozen for this fund.

    Per-fund kill switch set by governance (`AdminUtils::sudo_set_basket_trading_frozen`), e.g. after a suspected key compromise. A frozen fund still accepts deposits and pays claims; only `swap_basket` is refused. Follows the fund on hotkey swap.

### `basketTwr(AccountId32)`: `FixedU128`

- **interface**: `api.query.subtensorModule.basketTwr`
- **summary**: MAP ( validator_hotkey ) --> the fund's staker total-return accumulator.

    The one canonical root-staker return series. Starts at 1.0 and multiplies by `1 + stakers_value / total_root_stake` on every dividend share mint — the value that deposit actually added per rao of claimant root stake, locked in at the deposit's own (realizable) pricing. Flows never move it; only dividends do. The staker return of τ1 staked over any window (claim-and-restake convention) is `Twr(t1) / Twr(t0) - 1`, so any two archive samples agree for every consumer. Everything staker-facing derives from it: `stake_price` is this accumulator spliced onto the stake index (`tr_splice × Twr`), and the index chains its relatives. The rate-delta figure `(BasketRate - rate0) * price` is *not* an alternative return series — it is the pending-entitlement mark (`staker_yield`), which re-values all accrued β at today's price. Accumulates from the upgrade that introduced it; earlier history lives in the seeded `tr_splice` (see `migrate_stamp_beta_baselines`). Like [`BetaBaseline`], scoped to one fund life: moves on hotkey swap and is retired when the fund drains or a dust revival starts a new life.

### `betaBaseline(AccountId32)`: `BetaBaselineOf`

- **interface**: `api.query.subtensorModule.betaBaseline`
- **modifier**: `Optional`
- **summary**: MAP ( validator_hotkey ) --> the fund's frozen display baseline (see [`BetaBaselineOf`]).

    Stamped once at the fund's first share mint (or seeded from the frozen SDK table by `migrate_stamp_beta_baselines` for funds that predate on-chain stamping) and never rewritten, so the spliced display/stake prices stay continuous for the fund's whole life. Scoped to one fund *life*: follows the fund on hotkey swap, and is retired when the last share is claimed or a dust revival starts a new life (see `retire_beta_display_state`), so an entry exists only while the fund has outstanding shares. Also absent for funds born before this storage existed that have not minted since; such funds price provisionally at the live index level until their next mint stamps them.

### `betaIndexFundSample(AccountId32)`: `BetaIndexFundSampleOf`

- **interface**: `api.query.subtensorModule.betaIndexFundSample`
- **modifier**: `Optional`
- **summary**: MAP ( validator_hotkey ) --> the fund's last completed index-sweep sample (see [`BetaIndexFundSampleOf`]).

    Written by the sweep as it visits each fund (the current pass's sample replaces the previous pass's in the same visit) and consumed as the start-of-period state of the next pass's price relative. Removed when the fund becomes unpriceable, retires, or starts a new life, so no relative ever chains across a gap in the fund's history.

### `betaIndexSnapshot`: `BetaIndexSnapshotOf`

- **interface**: `api.query.subtensorModule.betaIndexSnapshot`
- **modifier**: `Optional`
- **summary**: ITEM --> the latest published beta-index snapshot (see [`BetaIndexSnapshotOf`]).

    Refreshed by the paged background sweep in block processing; read by baseline stamps so no state-changing path ever sweeps every fund inline. Absent until the first pass after genesis (or the runtime upgrade that introduced it) completes; stamps simply wait for the next mint while it is absent.

### `betaIndexSweep`: `BetaIndexSweepOf`

- **interface**: `api.query.subtensorModule.betaIndexSweep`
- **modifier**: `Optional`
- **summary**: ITEM --> in-progress paged beta-index sweep (see [`BetaIndexSweepOf`]).

    Present only mid-pass. `advance_beta_index_sweep` processes one strictly bounded page per block and clears this on completion.

### `blockAtRegistration(u16, u16)`: `u64`

- **interface**: `api.query.subtensorModule.blockAtRegistration`
- **summary**: DMAP ( netuid, uid ) --> block_at_registration

### `blockEmission`: `u64`

- **interface**: `api.query.subtensorModule.blockEmission`
- **summary**: ITEM ( global_block_emission )

### `blocksSinceLastStep(NetUid)`: `u64`

- **interface**: `api.query.subtensorModule.blocksSinceLastStep`
- **summary**: MAP ( netuid ) --> blocks_since_last_step, capped at the subnet's `tempo + 1`

### `bonds(u16, u16)`: `Vec<(u16,u16)>`

- **interface**: `api.query.subtensorModule.bonds`
- **summary**: DMAP ( netuid, uid ) --> bonds

### `bondsMovingAverage(NetUid)`: `u64`

- **interface**: `api.query.subtensorModule.bondsMovingAverage`
- **summary**: MAP ( netuid ) --> bonds_moving_average

### `bondsPenalty(NetUid)`: `u16`

- **interface**: `api.query.subtensorModule.bondsPenalty`
- **summary**: MAP ( netuid ) --> bonds_penalty

### `bondsResetOn(NetUid)`: `bool`

- **interface**: `api.query.subtensorModule.bondsResetOn`
- **summary**: MAP ( netuid ) --> bonds_reset

### `burn(NetUid)`: `TaoBalance`

- **interface**: `api.query.subtensorModule.burn`
- **summary**: MAP ( netuid ) --> Burn

### `burnHalfLife(NetUid)`: `u16`

- **interface**: `api.query.subtensorModule.burnHalfLife`
- **summary**: MAP ( netuid ) --> BurnHalfLife (blocks)

### `burnIncreaseMult(NetUid)`: `FixedU128`

- **interface**: `api.query.subtensorModule.burnIncreaseMult`
- **summary**: MAP ( netuid ) --> BurnIncreaseMult

### `burnRegistrationsThisInterval(NetUid)`: `u16`

- **interface**: `api.query.subtensorModule.burnRegistrationsThisInterval`
- **summary**: MAP ( netuid ) --> burn_registrations_this_interval

### `childKeys(AccountId32, u16)`: `Vec<(u64,AccountId32)>`

- **interface**: `api.query.subtensorModule.childKeys`
- **summary**: DMAP ( parent, netuid ) --> Vec\<(proportion,child)>

### `childkeyTake(AccountId32, u16)`: `PerU16`

- **interface**: `api.query.subtensorModule.childkeyTake`
- **summary**: DMAP ( hot, netuid ) --> take | Returns the hotkey childkey take for a specific subnet

### `childkeyThresholdChecks(AccountId32)`: `Null`

- **interface**: `api.query.subtensorModule.childkeyThresholdChecks`
- **modifier**: `Optional`
- **summary**: MAP ( parent ) --> () | Parents with live child relations whose stake just changed. Drained in `on_idle`, where each parent's total stake is re-checked against `StakeThreshold` and `ChildkeyThresholdSuspended` is set or cleared.

### `childkeyThresholdSuspended(AccountId32)`: `Null`

- **interface**: `api.query.subtensorModule.childkeyThresholdSuspended`
- **modifier**: `Optional`
- **summary**: MAP ( parent ) --> () | Parents whose total stake is below `StakeThreshold`. Their child relations stay stored but are inert (hidden from `get_children` / `get_parents`) except on subnets they own, until they qualify again.

### `ckBurn`: `u64`

- **interface**: `api.query.subtensorModule.ckBurn`
- **summary**: ITEM --> CK burn

### `coldkeyCollateralHotkeys(u16, AccountId32)`: `Vec<AccountId32>`

- **interface**: `api.query.subtensorModule.coldkeyCollateralHotkeys`
- **summary**: DMAP ( netuid, coldkey ) --> BoundedVec of hotkeys

    Hotkeys with a standing [`MinerCollateral`] row for this coldkey on the subnet. Kept in sync by collateral create / remove / swap paths so coldkey swaps migrate bonds with a bounded indexed walk (see [`MAX_COLDKEY_COLLATERAL_HOTKEYS`]) instead of scanning unbounded association vectors.

### `coldkeyGammaHotkeys(u16, AccountId32)`: `Vec<AccountId32>`

- **interface**: `api.query.subtensorModule.coldkeyGammaHotkeys`
- **summary**: DMAP ( netuid, coldkey ) --> hotkeys | The hotkeys holding the coldkey's gamma deposits on the subnet.

### `coldkeyMinerCollateral(u16, AccountId32)`: `AlphaBalance`

- **interface**: `api.query.subtensorModule.coldkeyMinerCollateral`
- **summary**: MAP ( netuid, coldkey ) --> total locked miner collateral

    `O(1)` aggregate of `MinerCollateral.locked` across that coldkey's hotkeys on the subnet. Kept in sync by collateral credit / settle paths so unstake availability checks do not scan `OwnedHotkeys`.

### `coldkeyRoot(AccountId32)`: `AccountId32`

- **interface**: `api.query.subtensorModule.coldkeyRoot`
- **modifier**: `Optional`
- **summary**: MAP ( coldkey ) --> root_coldkey | first coldkey in this swap lineage. Absent means the coldkey is its own root. Prefer root for owner-keyed bans/attribution, not a single SS58.

### `coldkeySuccessor(AccountId32)`: `AccountId32`

- **interface**: `api.query.subtensorModule.coldkeySuccessor`
- **modifier**: `Optional`
- **summary**: MAP ( old_coldkey ) --> new_coldkey | global coldkey swap successor.

    Written on each successful coldkey swap so watchers can follow owner identity without an archive node. Global (not per-netuid) because a coldkey swap moves ownership everywhere at once.

### `coldkeySwapAllowedFrom(AccountId32)`: `AccountId32`

- **interface**: `api.query.subtensorModule.coldkeySwapAllowedFrom`
- **modifier**: `Optional`
- **summary**: Single-slot destination consent for merging an incoming `swap_coldkey` into an already-existing account: `destination_coldkey -> allowed source_coldkey`. Consumed on commit; fresh unused destinations do not need an entry.

### `coldkeySwapAnnouncementDelay`: `u32`

- **interface**: `api.query.subtensorModule.coldkeySwapAnnouncementDelay`
- **summary**: The delay after an announcement before a coldkey swap can be performed.

### `coldkeySwapAnnouncements(AccountId32)`: `(u32,H256)`

- **interface**: `api.query.subtensorModule.coldkeySwapAnnouncements`
- **modifier**: `Optional`
- **summary**: A map of the coldkey swap announcements from a coldkey to the block number the coldkey swap can be performed.

### `coldkeySwapDestinationReservations(AccountId32)`: `AccountId32`

- **interface**: `api.query.subtensorModule.coldkeySwapDestinationReservations`
- **modifier**: `Optional`
- **summary**: Destination account reserved by an in-flight coldkey-swap announcement.

    Announce takes the destination in cleartext so it can be validated before the fee; without a reservation a third party could register that address as their hotkey during the delay and force `NewColdKeyIsHotkey` at execute, repeatedly delaying recovery while the source stays announcement-restricted.

### `coldkeySwapDisputes(AccountId32)`: `u32`

- **interface**: `api.query.subtensorModule.coldkeySwapDisputes`
- **modifier**: `Optional`
- **summary**: A map of the coldkey swap disputes from a coldkey to the block number the coldkey swap was disputed. Zero means root cleared the dispute but retained the recovery lock; a successful swap or full root reset releases it.

### `coldkeySwapReannouncementDelay`: `u32`

- **interface**: `api.query.subtensorModule.coldkeySwapReannouncementDelay`
- **summary**: The delay after the initial delay has passed before a new announcement can be made.

### `coldkeySwapReservedDestination(AccountId32)`: `AccountId32`

- **interface**: `api.query.subtensorModule.coldkeySwapReservedDestination`
- **modifier**: `Optional`
- **summary**: Reverse index of [`ColdkeySwapDestinationReservations`]: announcer → reserved destination, so reannounce / clear / execute can free the prior reservation without scanning.

### `coldkeySwapV2PolicySnapshots(AccountId32)`: `bool`

- **interface**: `api.query.subtensorModule.coldkeySwapV2PolicySnapshots`
- **modifier**: `Optional`
- **summary**: V2 announcement-time decision for ignoring unsolicited destination balance when deciding whether to import the source auto-stake policy. The privilege is honored only while the matching destination reservation remains live. Legacy hash-only announcements have no entry.

### `collateralDrainRatio(NetUid)`: `FixedU128`

- **interface**: `api.query.subtensorModule.collateralDrainRatio`
- **summary**: MAP ( netuid ) --> CollateralDrainRatio (k)

    Alpha of locked collateral released per alpha of hotkey emission earned (miner incentive and validator dividends). Snapshot into `MinerCollateral` at each registration.

### `collateralLockShare(NetUid)`: `u16`

- **interface**: `api.query.subtensorModule.collateralLockShare`
- **summary**: MAP ( netuid ) --> CollateralLockShare (p)

    Share of the registration price locked as miner collateral instead of burned, normalized so `u16::MAX` = 100%. 0 (the default) disables collateral: the whole registration price is burned as before.

### `commitRevealWeightsEnabled(NetUid)`: `bool`

- **interface**: `api.query.subtensorModule.commitRevealWeightsEnabled`
- **summary**: MAP ( netuid ) --> commit reveal v2 weights are enabled

### `commitRevealWeightsVersion`: `u16`

- **interface**: `api.query.subtensorModule.commitRevealWeightsVersion`
- **summary**: ITEM ( CommitRevealWeightsVersion )

### `consensus(NetUid)`: `Vec<PerU16>`

- **interface**: `api.query.subtensorModule.consensus`
- **summary**: MAP ( netuid ) --> consensus

### `consensusByMechanism(NetUidStorageIndex)`: `Vec<PerU16>`

- **interface**: `api.query.subtensorModule.consensusByMechanism`
- **summary**: MAP ( netuid storage index ) --> previous epoch consensus for each mechanism

### `crv3WeightCommits(u16, u64)`: `Vec<(AccountId32,Bytes,u64)>`

- **interface**: `api.query.subtensorModule.crv3WeightCommits`
- **summary**: MAP (netuid, epoch) → VecDeque\<(who, ciphertext, reveal_round)> Deprecated: superseded by `CRV3WeightCommitsV2`.

### `crv3WeightCommitsV2(u16, u64)`: `Vec<(AccountId32,u64,Bytes,u64)>`

- **interface**: `api.query.subtensorModule.crv3WeightCommitsV2`
- **summary**: MAP (netuid, epoch) → VecDeque\<(who, commit_block, ciphertext, reveal_round)> Deprecated: superseded by `TimelockedWeightCommits`.

### `currentDissolveCleanupStatus`: `DissolveCleanupStatus`

- **interface**: `api.query.subtensorModule.currentDissolveCleanupStatus`
- **modifier**: `Optional`
- **summary**: ITEM ( current_dissolve_cleanup_status ) dissolve status for the network

### `decayingHotkeyLock(u16, AccountId32)`: `LockState`

- **interface**: `api.query.subtensorModule.decayingHotkeyLock`
- **modifier**: `Optional`
- **summary**: DMAP ( netuid, hotkey ) --> LockState | Total decaying lock per hotkey per subnet.

### `decayingLock(AccountId32, u16)`: `bool`

- **interface**: `api.query.subtensorModule.decayingLock`
- **modifier**: `Optional`
- **summary**: DMAP ( coldkey, netuid ) --> false | When present and false, this coldkey's lock is perpetual. Missing entries mean the lock decays by default.

### `deferredBasketCashClaimed(AccountId32, AccountId32)`: `i128`

- **interface**: `api.query.subtensorModule.deferredBasketCashClaimed`

### `deferredBasketCashRate(AccountId32)`: `FixedI128`

- **interface**: `api.query.subtensorModule.deferredBasketCashRate`
- **summary**: TAO-per-root-stake accumulator for deferred credits sold during subnet dissolution.

### `deferredBasketCashReserve(AccountId32)`: `u64`

- **interface**: `api.query.subtensorModule.deferredBasketCashReserve`
- **summary**: Sold deferred dividends held in the root reserves, outside the basket NAV.

### `deferredBasketConversions(AccountId32, u16, u64)`: `DeferredBasketConversion`

- **interface**: `api.query.subtensorModule.deferredBasketConversions`
- **modifier**: `Optional`
- **summary**: Final share/alpha conversion retained only until all stake-change corrections use it.

### `deferredBasketDebts(AccountId32, AccountId32)`: `BTreeMap<u16, PalletSubtensorStakingDeferredDividendsDeferredBasketDebt>`

- **interface**: `api.query.subtensorModule.deferredBasketDebts`
- **summary**: Stake-change corrections. One bounded row per coldkey, like BasketClaimed.

### `deferredBasketGeneration(AccountId32)`: `u64`

- **interface**: `api.query.subtensorModule.deferredBasketGeneration`
- **summary**: Monotone identifier, retained across subnet reuse and pending-batch completion.

### `deferredBasketRates(AccountId32, u16)`: `DeferredBasketState`

- **interface**: `api.query.subtensorModule.deferredBasketRates`
- **modifier**: `Optional`
- **summary**: Alpha-per-root-stake entitlement for a dividend batch whose valuation is deferred.

### `delegates(AccountId32)`: `PerU16`

- **interface**: `api.query.subtensorModule.delegates`
- **summary**: MAP ( hot ) --> take | Returns the hotkey delegation take. And signals that this key is open for delegation

### `difficulty(NetUid)`: `u64`

- **interface**: `api.query.subtensorModule.difficulty`
- **summary**: MAP ( netuid ) --> Difficulty

### `dissolveCleanupQueue`: `Vec<u16>`

- **interface**: `api.query.subtensorModule.dissolveCleanupQueue`
- **summary**: ITEM ( dissolve_cleanup_queue ) Networks dissolved but some storage not removed yet

### `dissolveNetworkScheduleDuration`: `u32`

- **interface**: `api.query.subtensorModule.dissolveNetworkScheduleDuration`
- **summary**: Duration of dissolve network schedule before execution

### `dividends(NetUid)`: `Vec<PerU16>`

- **interface**: `api.query.subtensorModule.dividends`
- **summary**: MAP ( netuid ) --> dividends

### `emaPriceHalvingBlocks(NetUid)`: `u64`

- **interface**: `api.query.subtensorModule.emaPriceHalvingBlocks`
- **summary**: MAP ( netuid ) --> Halving time of average moving price.

### `emission(NetUid)`: `Vec<u64>`

- **interface**: `api.query.subtensorModule.emission`
- **summary**: MAP ( netuid ) --> emission

### `emissionBarQuantile`: `FixedU128`

- **interface**: `api.query.subtensorModule.emissionBarQuantile`
- **summary**: ITEM --> Emission Bar Quantile (q)

### `emissionBarRank`: `u16`

- **interface**: `api.query.subtensorModule.emissionBarRank`
- **summary**: ITEM --> Emission Bar Rank (N). When non-zero, overrides the quantile.

### `emissionGateBar`: `FixedU128`

- **interface**: `api.query.subtensorModule.emissionGateBar`
- **summary**: ITEM --> Emission gate bar (theta): the q-mass demand-share threshold the Hill gate is centered on. Recomputed on a fixed block cadence from the same EMA-price shares that drive emission. Zero means "not yet computed" and disables the gate.

### `emissionGateExponent`: `FixedU128`

- **interface**: `api.query.subtensorModule.emissionGateExponent`
- **summary**: ITEM --> Emission Gate Exponent (h)

### `firstEmissionBlockNumber(NetUid)`: `u64`

- **interface**: `api.query.subtensorModule.firstEmissionBlockNumber`
- **modifier**: `Optional`
- **summary**: MAP ( netuid ) --> block number of first emission

### `flowBurnBonusBps`: `u64`

- **interface**: `api.query.subtensorModule.flowBurnBonusBps`
- **summary**: Bonus for gamma, registration burns, alpha burns and recycling in basis points.

### `flowCoverCapBps`: `u64`

- **interface**: `api.query.subtensorModule.flowCoverCapBps`
- **summary**: Scale of the surviving opening debit eligible for cover. Credit application clamps this to `<= 10_000` (100% of remaining debit).

### `flowDecayCheckpoint`: `(u64,{"bits":"u128"})`

- **interface**: `api.query.subtensorModule.flowDecayCheckpoint`
- **summary**: Block and cumulative elapsed time in decay periods at the last rate change.

### `flowDecayRate`: `u64`

- **interface**: `api.query.subtensorModule.flowDecayRate`
- **summary**: Credited flow forgetting time constant, in blocks.

### `flowEmaSmoothingFactor`: `u64`

- **interface**: `api.query.subtensorModule.flowEmaSmoothingFactor`
- **summary**: ITEM --> Flow EMA smoothing factor (flow alpha), u64 normalized

### `flowGateEnabled`: `bool`

- **interface**: `api.query.subtensorModule.flowGateEnabled`
- **summary**: Root-controlled cutover. Collection is independent of this flag.

### `flowGateTemperature`: `FixedU128`

- **interface**: `api.query.subtensorModule.flowGateTemperature`
- **summary**: Temperature of the credited-flow sigmoid, in ranks.

### `flowLockBonusBps`: `u64`

- **interface**: `api.query.subtensorModule.flowLockBonusBps`
- **summary**: Bonus in basis points for TAO atomically bought and locked via `add_stake_and_lock`.

### `flowMaturityCheckpoint`: `(u64,{"bits":"u128"})`

- **interface**: `api.query.subtensorModule.flowMaturityCheckpoint`
- **summary**: Block and integrated maturity periods at the last rate change.

### `flowMaturityRate`: `u64`

- **interface**: `api.query.subtensorModule.flowMaturityRate`
- **summary**: Liquid purchase maturity period in blocks.

### `flowNet(NetUid)`: `i128`

- **interface**: `api.query.subtensorModule.flowNet`
- **summary**: Signed decaying net traded RAO at the last update.

### `flowNetLast(NetUid)`: `FixedU128`

- **interface**: `api.query.subtensorModule.flowNetLast`
- **summary**: Cumulative decay periods when the signed net was last written.

### `flowNormExponent`: `FixedU128`

- **interface**: `api.query.subtensorModule.flowNormExponent`
- **summary**: ITEM --> Flow Normalization Exponent (p)

### `flowPendingCoverBps`: `u64`

- **interface**: `api.query.subtensorModule.flowPendingCoverBps`
- **summary**: Weight of pending short covers against open interest.

### `flowPriceLiquidityK`: `u64`

- **interface**: `api.query.subtensorModule.flowPriceLiquidityK`
- **summary**: Pool-depth emission ramp half-credit constant `K` in rao TAO (0 = dormant). When nonzero, scales each subnet's effective price by `SubnetTAO / (SubnetTAO + K)`.

### `flowPriceMaturityLambda`: `FixedU128`

- **interface**: `api.query.subtensorModule.flowPriceMaturityLambda`
- **summary**: Maturity discount strength on EMA prices in `get_shares_price_ema` (0 = dormant).

### `flowShortMinHold`: `u64`

- **interface**: `api.query.subtensorModule.flowShortMinHold`
- **summary**: Minimum interest duration in blocks on voluntary short close.

### `flowStartBlock`: `u64`

- **interface**: `api.query.subtensorModule.flowStartBlock`
- **modifier**: `Optional`
- **summary**: First block of forward-only flow accounting.

### `flowUnmatured(NetUid)`: `Unmatured`

- **interface**: `api.query.subtensorModule.flowUnmatured`
- **summary**: Aggregate unmatured RAO, projected lazily.

### `gammaBalances(u16, AccountId32)`: `GammaBalance`

- **interface**: `api.query.subtensorModule.gammaBalances`
- **summary**: DMAP ( netuid, coldkey ) --> gamma | The coldkey's gamma on the subnet held at no hotkey.

### `gammaDeposits(u16, AccountId32)`: `GammaDeposit`

- **interface**: `api.query.subtensorModule.gammaDeposits`
- **modifier**: `Optional`
- **summary**: DMAP ( netuid, hotkey ) --> deposit | The gamma held at a hotkey on the subnet.

### `gammaEnabled`: `bool`

- **interface**: `api.query.subtensorModule.gammaEnabled`
- **summary**: ITEM ( enabled ) | Whether gamma can be minted at all; a subnet also needs [`SubnetGammaEnabled`].

### `gammaSpent(u16, AccountId32, AccountId32)`: `GammaBalance`

- **interface**: `api.query.subtensorModule.gammaSpent`
- **summary**: NMAP ( netuid, service, hotkey ) --> gamma | The gamma the hotkey has spent at the service on the subnet.

### `hasMigrationRun(Bytes)`: `bool`

- **interface**: `api.query.subtensorModule.hasMigrationRun`
- **summary**: Storage for migration run status

### `hotkeyDisassociatedAt(AccountId32)`: `u64`

- **interface**: `api.query.subtensorModule.hotkeyDisassociatedAt`
- **modifier**: `Optional`
- **summary**: MAP ( hotkey ) --> block_number | Last block at which `hotkey` was disassociated from its coldkey. Used at pending-child activation to invalidate any incoming `PendingChildKeys` entry scheduled before the release.

### `hotkeyLock(u16, AccountId32)`: `LockState`

- **interface**: `api.query.subtensorModule.hotkeyLock`
- **modifier**: `Optional`
- **summary**: DMAP ( netuid, hotkey ) --> LockState | Total lock per hotkey per subnet.

### `hotkeyRoot(u16, AccountId32)`: `AccountId32`

- **interface**: `api.query.subtensorModule.hotkeyRoot`
- **modifier**: `Optional`
- **summary**: DMap ( netuid, hotkey ) --> root_hotkey | first hotkey in this subnet's swap lineage. Absent means the hotkey is its own root (never swapped into, or never recorded). Ban/score against the root, not a single SS58.

### `hotkeySuccessor(u16, AccountId32)`: `AccountId32`

- **interface**: `api.query.subtensorModule.hotkeySuccessor`
- **modifier**: `Optional`
- **summary**: DMap ( netuid, old_hotkey ) --> new_hotkey | hotkey swap successor on a subnet.

    Written on each successful hotkey swap so watchers can follow identity without an archive node. Per-subnet because a swap may move a UID on one netuid while the old hotkey remains registered elsewhere.

### `hotkeySwapBasketCredits(AccountId32, AccountId32)`: `Null`

- **interface**: `api.query.subtensorModule.hotkeySwapBasketCredits`
- **modifier**: `Optional`
- **summary**: Claim-only fund associations created when a root swap leaves a staker's stake behind. These never grow StakingHotkeys or the work of a stake exit. Claims and coldkey swaps bound their selection before admitting work.

### `identitiesV2(AccountId32)`: `ChainIdentityV2`

- **interface**: `api.query.subtensorModule.identitiesV2`
- **modifier**: `Optional`
- **summary**: MAP ( coldkey ) --> identity

### `immuneOwnerUidsLimit(NetUid)`: `u16`

- **interface**: `api.query.subtensorModule.immuneOwnerUidsLimit`
- **summary**: MAP ( netuid ) --> Burn key limit

### `immunityPeriod(NetUid)`: `u16`

- **interface**: `api.query.subtensorModule.immunityPeriod`
- **summary**: MAP ( netuid ) --> immunity_period

### `incentive(NetUidStorageIndex)`: `Vec<PerU16>`

- **interface**: `api.query.subtensorModule.incentive`
- **summary**: MAP ( netuid ) --> incentive

### `isNetworkMember(AccountId32, u16)`: `bool`

- **interface**: `api.query.subtensorModule.isNetworkMember`
- **summary**: DMAP ( hotkey, netuid ) --> bool

### `issuanceAccountingGap`: `i128`

- **interface**: `api.query.subtensorModule.issuanceAccountingGap`
- **summary**: Frozen at `migrate_tao_removal_accounting`: `Subtensor TotalIssuance − Balances::total_issuance` at that moment (signed so a pre-existing Balances surplus is negative). Lets the invariant hold when the two ledgers already disagreed before burn accounting.

### `kappa(NetUid)`: `u16`

- **interface**: `api.query.subtensorModule.kappa`
- **summary**: MAP ( netuid ) --> Kappa

### `keys(u16, u16)`: `AccountId32`

- **interface**: `api.query.subtensorModule.keys`
- **summary**: DMAP ( netuid, uid ) --> hotkey

### `largestLocked(NetUid)`: `u64`

- **interface**: `api.query.subtensorModule.largestLocked`
- **summary**: MAP ( netuid ) --> largest_locked

### `lastAdjustmentBlock(NetUid)`: `u64`

- **interface**: `api.query.subtensorModule.lastAdjustmentBlock`
- **summary**: MAP ( netuid ) -->  Block at last adjustment.

### `lastColdkeyHotkeyStakeBlock(AccountId32, AccountId32)`: `u64`

- **interface**: `api.query.subtensorModule.lastColdkeyHotkeyStakeBlock`
- **modifier**: `Optional`
- **summary**: Map (coldkey, hotkey) --> u64 the last block at which **root** stake was added/removed/claimed for that pair. Used solely as the age basis for `RootStakeUnlockInterval`. Non-root stake ops must not write this map.

### `lastEpochBlock(NetUid)`: `u64`

- **interface**: `api.query.subtensorModule.lastEpochBlock`
- **summary**: MAP ( netuid ) --> last epoch attempt block (consumed slot). Drives normal-cadence scheduling and the admin freeze window. Advances on every `should_run_epoch == true` slot — including consistency-skipped slots — and on a successful `sudo_set_tempo` (cycle reset).

### `lastHotkeyEmissionOnNetuid(AccountId32, u16)`: `AlphaBalance`

- **interface**: `api.query.subtensorModule.lastHotkeyEmissionOnNetuid`
- **summary**: DMap ( hot, netuid ) --> emission | last hotkey emission on network.

### `lastHotkeySwapOnNetuid(u16, AccountId32)`: `u64`

- **interface**: `api.query.subtensorModule.lastHotkeySwapOnNetuid`
- **summary**: DMap ( netuid, coldkey ) --> blocknumber | last hotkey swap on network.

### `lastMechansimStepBlock(NetUid)`: `u64`

- **interface**: `api.query.subtensorModule.lastMechansimStepBlock`
- **summary**: MAP ( netuid ) --> last_mechanism_step_block

### `lastOwnerHotkeyLostBlock(u16, AccountId32)`: `u64`

- **interface**: `api.query.subtensorModule.lastOwnerHotkeyLostBlock`
- **modifier**: `Optional`
- **summary**: DOUBLE MAP ( netuid, hotkey ) --> last block at which `hotkey` stopped being the subnet owner hotkey on `netuid`. Enables `O(1)` owner-hotkey handovers by letting individual conviction locks settle lazily across the owner-policy transition block.

### `lastOwnerHotkeyPromotedBlock(u16, AccountId32)`: `u64`

- **interface**: `api.query.subtensorModule.lastOwnerHotkeyPromotedBlock`
- **modifier**: `Optional`
- **summary**: DOUBLE MAP ( netuid, hotkey ) --> block at which `hotkey` was last promoted to `SubnetOwnerHotkey(netuid)`. Forbids same-block promotion + demotion so lazy `LastOwnerHotkeyLostBlock` settlement (`lock.last_update < lost_at`) is never bypassed.

### `lastPowRegistrationBlock(AccountId32)`: `u64`

- **interface**: `api.query.subtensorModule.lastPowRegistrationBlock`
- **modifier**: `Optional`
- **summary**: Last accepted PoW challenge block per hotkey. Keeping one watermark prevents recent proof replay without an ever-growing used-seal list.

### `lastRateLimitedBlock(RateLimitKey)`: `u64`

- **interface**: `api.query.subtensorModule.lastRateLimitedBlock`
- **summary**: MAP ( RateLimitKey ) --> Block number in which the last rate limited operation occured

### `lastTxBlock(AccountId32)`: `u64`

- **interface**: `api.query.subtensorModule.lastTxBlock`
- **summary**: MAP ( key ) --> last_block

### `lastTxBlockChildKeyTake(AccountId32)`: `u64`

- **interface**: `api.query.subtensorModule.lastTxBlockChildKeyTake`
- **summary**: MAP ( key ) --> last_tx_block_childkey_take

### `lastTxBlockDelegateTake(AccountId32)`: `u64`

- **interface**: `api.query.subtensorModule.lastTxBlockDelegateTake`
- **summary**: MAP ( key ) --> last_tx_block_delegate_take

### `lastUpdate(NetUidStorageIndex)`: `Vec<u64>`

- **interface**: `api.query.subtensorModule.lastUpdate`
- **summary**: MAP ( netuid ) --> last_update

### `lastYumaStepBlock(NetUid)`: `u64`

- **interface**: `api.query.subtensorModule.lastYumaStepBlock`
- **modifier**: `Optional`
- **summary**: Last epoch that actually updated bonds. Frozen while Null consensus runs.

### `liquidAlphaConsensusMode(NetUid)`: `ConsensusMode`

- **interface**: `api.query.subtensorModule.liquidAlphaConsensusMode`
- **summary**: Consensus mode used by liquid alpha for each subnet.

### `liquidAlphaOn(NetUid)`: `bool`

- **interface**: `api.query.subtensorModule.liquidAlphaOn`
- **summary**: MAP ( netuid ) --> Whether or not Liquid Alpha is enabled

### `loadedEmission(NetUid)`: `Vec<(AccountId32,u64,u64)>`

- **interface**: `api.query.subtensorModule.loadedEmission`
- **modifier**: `Optional`
- **summary**: MAP ( netuid ) --> (hotkey, se, ve)

### `lock(AccountId32, u16, AccountId32)`: `LockState`

- **interface**: `api.query.subtensorModule.lock`
- **modifier**: `Optional`
- **summary**: DMAP ( coldkey, netuid, hotkey ) --> LockState | Exponential lock per coldkey per subnet.

### `lockingColdkeys(u16, AccountId32, AccountId32)`: `Null`

- **interface**: `api.query.subtensorModule.lockingColdkeys`
- **modifier**: `Optional`
- **summary**: NMAP ( netuid, hotkey, coldkey ) --> () | Reverse index for non-zero locks targeting this hotkey on this subnet.

### `maturityRate`: `u64`

- **interface**: `api.query.subtensorModule.maturityRate`
- **summary**: ITEM( maturity_rate ) | Decay timescale in blocks for lock conviction.

### `maxAllowedUids(NetUid)`: `u16`

- **interface**: `api.query.subtensorModule.maxAllowedUids`
- **summary**: MAP ( netuid ) --> max_allowed_uids

### `maxAllowedValidators(NetUid)`: `u16`

- **interface**: `api.query.subtensorModule.maxAllowedValidators`
- **summary**: MAP ( netuid ) --> max_allowed_validators

### `maxBurn(NetUid)`: `TaoBalance`

- **interface**: `api.query.subtensorModule.maxBurn`
- **summary**: MAP ( netuid ) --> MaxBurn

### `maxChildkeyTake`: `PerU16`

- **interface**: `api.query.subtensorModule.maxChildkeyTake`
- **summary**: ITEM ( default_childkey_take )

### `maxDelegateTake`: `PerU16`

- **interface**: `api.query.subtensorModule.maxDelegateTake`
- **summary**: ITEM ( default_delegate_take )

### `maxDifficulty(NetUid)`: `u64`

- **interface**: `api.query.subtensorModule.maxDifficulty`
- **summary**: MAP ( netuid ) --> MaxDifficulty

### `maxEpochsPerBlock`: `u8`

- **interface**: `api.query.subtensorModule.maxEpochsPerBlock`
- **summary**: ITEM ( max_epochs_per_block )

### `maxMechanismCount`: `MechId`

- **interface**: `api.query.subtensorModule.maxMechanismCount`
- **summary**: ITEM( max_mechanism_count )

### `maxRegistrationsPerBlock(NetUid)`: `u16`

- **interface**: `api.query.subtensorModule.maxRegistrationsPerBlock`
- **summary**: ITEM( global_max_registrations_per_block )

### `maxTimelockedCommitsPerHotkey(NetUid)`: `u8`

- **interface**: `api.query.subtensorModule.maxTimelockedCommitsPerHotkey`
- **summary**: MAP ( netuid ) --> maximum Yuma timelocked commits per hotkey and queue epoch.

### `maxWeightsLimit(NetUid)`: `u16`

- **interface**: `api.query.subtensorModule.maxWeightsLimit`
- **summary**: MAP ( netuid ) --> max_weight_limit

### `mechanismCountCurrent(NetUid)`: `MechId`

- **interface**: `api.query.subtensorModule.mechanismCountCurrent`
- **summary**: MAP ( netuid ) --> Current number of subnet mechanisms

### `mechanismEmissionSplit(NetUid)`: `Vec<u16>`

- **interface**: `api.query.subtensorModule.mechanismEmissionSplit`
- **modifier**: `Optional`
- **summary**: MAP ( netuid ) --> Normalized vector of emission split proportion between subnet mechanisms

### `mechWeightDelegate(u16, AccountId32)`: `AccountId32`

- **interface**: `api.query.subtensorModule.mechWeightDelegate`
- **modifier**: `Optional`
- **summary**: The account authorized to submit weights for a validator on one mechanism. The tuple key is the mechanism storage index and the validator hotkey.

### `mechWeightDelegateMechanismMoves(u16, u8, AccountId32)`: `Null`

- **interface**: `api.query.subtensorModule.mechWeightDelegateMechanismMoves`
- **modifier**: `Optional`
- **summary**: Pending moves indexed by mechanism and origin hotkey.

### `mechWeightDelegateMoveOrigins(u16, AccountId32, AccountId32, u8)`: `Null`

- **interface**: `api.query.subtensorModule.mechWeightDelegateMoveOrigins`
- **modifier**: `Optional`
- **summary**: Incoming rename edges for a validator hotkey. These must be removed on deregistration.

### `mechWeightDelegateMoveQueue(u16, AccountId32, u8)`: `PendingMechWeightDelegateMove`

- **interface**: `api.query.subtensorModule.mechWeightDelegateMoveQueue`
- **modifier**: `Optional`

### `mechWeightDelegatePurgeQueue(u16, AccountId32)`: `Option`

- **interface**: `api.query.subtensorModule.mechWeightDelegatePurgeQueue`
- **modifier**: `Optional`
- **summary**: Invalidated validator hotkeys awaiting bounded removal of their grants.

### `mechWeightDelegateRetirementQueue(u16, u8)`: `Null`

- **interface**: `api.query.subtensorModule.mechWeightDelegateRetirementQueue`
- **modifier**: `Optional`
- **summary**: Retired mechanisms whose grants must be removed before another count change.

### `mechWeightDelegateTargets(u16, AccountId32, u8)`: `Null`

- **interface**: `api.query.subtensorModule.mechWeightDelegateTargets`
- **modifier**: `Optional`
- **summary**: Mechanisms granted by one validator. Per-grant rows avoid rewriting a set.

### `minActivityCutoff`: `u16`

- **interface**: `api.query.subtensorModule.minActivityCutoff`

### `minAllowedUids(NetUid)`: `u16`

- **interface**: `api.query.subtensorModule.minAllowedUids`
- **summary**: MAP ( netuid ) --> min_allowed_uids

### `minAllowedWeights(NetUid)`: `u16`

- **interface**: `api.query.subtensorModule.minAllowedWeights`
- **summary**: MAP ( netuid ) --> min_allowed_weights

### `minBurn(NetUid)`: `TaoBalance`

- **interface**: `api.query.subtensorModule.minBurn`
- **summary**: MAP ( netuid ) --> MinBurn

### `minChildkeyTake`: `PerU16`

- **interface**: `api.query.subtensorModule.minChildkeyTake`
- **summary**: ITEM ( min_childkey_take )

### `minChildkeyTakePerSubnet(NetUid)`: `PerU16`

- **interface**: `api.query.subtensorModule.minChildkeyTakePerSubnet`
- **summary**: MAP ( netuid ) --> take | Returns the subnet-specific minimum childkey take.

### `minDelegateTake`: `PerU16`

- **interface**: `api.query.subtensorModule.minDelegateTake`
- **summary**: ITEM ( min_delegate_take )

### `minDifficulty(NetUid)`: `u64`

- **interface**: `api.query.subtensorModule.minDifficulty`
- **summary**: MAP ( netuid ) --> MinDifficulty

### `minerBurned(NetUid)`: `FixedU128`

- **interface**: `api.query.subtensorModule.minerBurned`
- **summary**: MAP ( netuid ) --> miner_burned | Proportion (0..1) of this tempo's miner (incentive) emission that was withheld from miners during emission distribution because the recipient hotkey is owned by the subnet owner (immune key). Counts emission that is either recycled or burned, so the value is independent of the subnet's RecycleOrBurn configuration. Observational only: coinbase already withholds once in payout and must **not** mutate live [`SubnetEmissionWeights`] from this value. It does **not** scale the subnet's share of chain emission.

### `minerBurnedAutoBurn(NetUid)`: `u64`

- **interface**: `api.query.subtensorModule.minerBurnedAutoBurn`
- **summary**: Parts of `u64::MAX` last moved from the miner slot into the burn slot by the historical `sync_emission_weights_from_miner_withheld` helper. Coinbase no longer calls that sync; these rows remain for dissolution cleanup of any pre-fix state.

### `minerBurnedAutoRecycle(NetUid)`: `u64`

- **interface**: `api.query.subtensorModule.minerBurnedAutoRecycle`
- **summary**: Parts of `u64::MAX` last moved from the miner slot into the recycle slot by the historical `sync_emission_weights_from_miner_withheld` helper. Same coinbase rule as `MinerBurnedAutoBurn`.

### `minerCollateral(u16, AccountId32, AccountId32)`: `MinerCollateralState`

- **interface**: `api.query.subtensorModule.minerCollateral`
- **modifier**: `Optional`
- **summary**: NMAP ( netuid, hotkey, coldkey ) --> MinerCollateralState

    Standing registration collateral of a `(hotkey, coldkey)` stake position on a subnet. Keyed by coldkey so nominators on the same hotkey are never charged for the owner's bond. The entry persists across deregistration and is only removed when fully drained through earned emission.

### `minNonImmuneUids(NetUid)`: `u16`

- **interface**: `api.query.subtensorModule.minNonImmuneUids`
- **summary**: MAP ( netuid ) --> minimum required number of non-immortal & non-immune UIDs

### `netTaoFlowEnabled`: `bool`

- **interface**: `api.query.subtensorModule.netTaoFlowEnabled`

### `networkImmunityPeriod`: `u64`

- **interface**: `api.query.subtensorModule.networkImmunityPeriod`
- **summary**: ITEM( network_immunity_period )

### `networkLastLockCost`: `TaoBalance`

- **interface**: `api.query.subtensorModule.networkLastLockCost`
- **summary**: ITEM( last_network_lock_cost )

### `networkLockReductionInterval`: `u64`

- **interface**: `api.query.subtensorModule.networkLockReductionInterval`
- **summary**: ITEM( network_lock_reduction_interval )

### `networkMinLockCost`: `TaoBalance`

- **interface**: `api.query.subtensorModule.networkMinLockCost`
- **summary**: ITEM( min_network_lock_cost )

### `networkPowRegistrationAllowed(NetUid)`: `bool`

- **interface**: `api.query.subtensorModule.networkPowRegistrationAllowed`
- **summary**: MAP ( netuid ) --> network_pow_allowed

### `networkRateLimit`: `u64`

- **interface**: `api.query.subtensorModule.networkRateLimit`
- **summary**: ITEM( network_rate_limit )

### `networkRegisteredAt(NetUid)`: `u64`

- **interface**: `api.query.subtensorModule.networkRegisteredAt`
- **summary**: MAP ( netuid ) --> block_created

### `networkRegistrationAllowed(NetUid)`: `bool`

- **interface**: `api.query.subtensorModule.networkRegistrationAllowed`
- **summary**: MAP ( netuid ) --> network_registration_allowed

### `networkRegistrationEscrow(u32)`: `(AccountId32,u64)`

- **interface**: `api.query.subtensorModule.networkRegistrationEscrow`
- **modifier**: `Optional`
- **summary**: Escrow-backed queue entries. Absence denotes a pre-upgrade balance lock. Keep the existing queue encoding unchanged so pending registrations remain decodable.

### `networkRegistrationLockId`: `u32`

- **interface**: `api.query.subtensorModule.networkRegistrationLockId`
- **summary**: MAP ( coldkey ) --> lock_id

### `networkRegistrationQueue`: `Vec<PalletSubtensorSubnetsSubnetNetworkRegistrationInfo>`

- **interface**: `api.query.subtensorModule.networkRegistrationQueue`
- **summary**: ITEM ( network_registration_queue ) Network registrations waiting to be executed.

### `networkRegistrationStartBlock`: `u64`

- **interface**: `api.query.subtensorModule.networkRegistrationStartBlock`
- **summary**: ITEM( NetworkRegistrationStartBlock )

### `networksAdded(NetUid)`: `bool`

- **interface**: `api.query.subtensorModule.networksAdded`
- **summary**: MAP ( netuid ) --> network_is_added

### `neuronCertificates(u16, AccountId32)`: `NeuronCertificate`

- **interface**: `api.query.subtensorModule.neuronCertificates`
- **modifier**: `Optional`
- **summary**: MAP ( netuid, hotkey ) --> certificate

### `nextStakeJobId`: `u64`

- **interface**: `api.query.subtensorModule.nextStakeJobId`
- **summary**: Ensures unique IDs for StakeJobs storage map

### `nextSubnetLeaseId`: `u32`

- **interface**: `api.query.subtensorModule.nextSubnetLeaseId`
- **summary**: ITEM ( next_lease_id ) | The next lease id.

### `nominatorMinRequiredStake`: `u64`

- **interface**: `api.query.subtensorModule.nominatorMinRequiredStake`
- **summary**: ITEM( nominator_min_required_stake ) --- Factor of DefaultMinStake in per-mill format.

### `nullPruningTarget(NetUid)`: `u16`

- **interface**: `api.query.subtensorModule.nullPruningTarget`
- **modifier**: `Optional`
- **summary**: Explicit Null pruning continuation. Every completed batch leaves a usable subnet.

### `numStakingColdkeys`: `u64`

- **interface**: `api.query.subtensorModule.numStakingColdkeys`

### `ownedHotkeys(AccountId32)`: `Vec<AccountId32>`

- **interface**: `api.query.subtensorModule.ownedHotkeys`
- **summary**: MAP ( cold ) --> Vec\<hot> | Returns the vector of hotkeys controlled by this coldkey.

### `owner(AccountId32)`: `AccountId32`

- **interface**: `api.query.subtensorModule.owner`
- **summary**: MAP ( hot ) --> cold | Returns the controlling coldkey for a hotkey

### `ownerCutAutoLockEnabled(NetUid)`: `bool`

- **interface**: `api.query.subtensorModule.ownerCutAutoLockEnabled`
- **summary**: MAP ( netuid ) --> bool | Whether subnet owner cut should be auto-locked. Missing entries default to false, so auto-locking is disabled unless explicitly enabled.

### `ownerCutEnabled(NetUid)`: `bool`

- **interface**: `api.query.subtensorModule.ownerCutEnabled`
- **summary**: MAP ( netuid ) --> owner_cut_enabled

    Deprecated: an owner slot of zero in [`SubnetEmissionWeights`] now means "disabled". Kept only as the seed for `migrate_seed_subnet_emission_weights`.

### `ownerHyperparamRateLimit`: `u16`

- **interface**: `api.query.subtensorModule.ownerHyperparamRateLimit`
- **summary**: Global number of epochs used to rate limit subnet owner hyperparameter updates

### `palletVersion`: `u16`

- **interface**: `api.query.subtensorModule.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage

### `parentKeys(AccountId32, u16)`: `Vec<(u64,AccountId32)>`

- **interface**: `api.query.subtensorModule.parentKeys`
- **summary**: DMAP ( child, netuid ) --> Vec\<(proportion,parent)>

### `pendingBasketDeposits(AccountId32, u16)`: `AlphaBalance`

- **interface**: `api.query.subtensorModule.pendingBasketDeposits`
- **summary**: DMAP ( hotkey, netuid ) --> alpha | Root dividend credits waiting to enter the validator's beta basket. Epochs enqueue here instead of depositing inline (a deposit prices a share mint against the fund's full NAV — one AMM quote per holding — so running one per validator inside the epoch made epoch blocks scale with `validators x holdings`). Credits merge per (hotkey, origin subnet) and are flushed as a single batched deposit per hotkey: by the one-hotkey-per-block round-robin drain (`flush_pending_basket_deposits_block`), or eagerly whenever the hotkey's claimant base or basket is touched (claims, basket stakes, root stake changes, hotkey swaps), so stake added after an epoch can never capture dividends earned before it arrived. Credits whose spot value is below `RootClaimableThreshold[ROOT]` stay queued and keep merging until they are worth a deposit, which is what keeps dust from ever becoming a basket holding row. Hotkeys deregistered from root have their remaining queued credits recycled and purged (pending only — basket holdings are untouched).

### `pendingBasketFlushCursor`: `Bytes`

- **interface**: `api.query.subtensorModule.pendingBasketFlushCursor`
- **modifier**: `Optional`
- **summary**: ITEM ( raw storage key ) | Round-robin cursor of the per-block pending-basket-deposit flush over [`PendingBasketDeposits`]: the drain flushes one hotkey per block and resumes here, so every queued hotkey gets its turn even when some entries are deferred dust that stays in the map after its hotkey's visit.

### `pendingChildKeyCooldown`: `u64`

- **interface**: `api.query.subtensorModule.pendingChildKeyCooldown`
- **summary**: Pending-childkey cooldown ceiling (blocks), settable by root.

    Still readable via RPC / EVM. Scheduling delay is `min(this value, subnet tempo)` so production (7_200) tracks one tempo, while root can shorten the delay (including to 0 for tests).

### `pendingChildKeys(u16, AccountId32)`: `(Vec<(u64,AccountId32)>,u64)`

- **interface**: `api.query.subtensorModule.pendingChildKeys`
- **summary**: DMAP ( netuid, parent ) --> (Vec\<(proportion,child)>, cool_down_block)

### `pendingEpochAt(NetUid)`: `u64`

- **interface**: `api.query.subtensorModule.pendingEpochAt`
- **summary**: MAP ( netuid ) --> block at which a manually triggered epoch should fire. `0` means no trigger pending. Cleared after the triggered epoch runs.

### `pendingGammaEmission(NetUid)`: `AlphaBalance`

- **interface**: `api.query.subtensorModule.pendingGammaEmission`
- **summary**: MAP ( netuid ) --> alpha | The subnet's emission accrued to its gamma shares since they were last allotted it.

### `pendingOwnerCut(NetUid)`: `AlphaBalance`

- **interface**: `api.query.subtensorModule.pendingOwnerCut`
- **summary**: MAP ( netuid ) --> pending_owner_cut

### `pendingPoolLiquidityTax(NetUid)`: `(u64,u64,u64)`

- **interface**: `api.query.subtensorModule.pendingPoolLiquidityTax`
- **modifier**: `Optional`
- **summary**: Accumulated per-block pool liquidity tax per subnet awaiting epoch or dissolution summary emission: `(start_block, tao_burned, alpha_recycled)`.

### `pendingRootAlphaDivs(NetUid)`: `AlphaBalance`

- **interface**: `api.query.subtensorModule.pendingRootAlphaDivs`
- **summary**: MAP ( netuid ) --> pending_root_alpha_emission

### `pendingServerEmission(NetUid)`: `AlphaBalance`

- **interface**: `api.query.subtensorModule.pendingServerEmission`
- **summary**: MAP ( netuid ) --> pending_server_emission

### `pendingValidatorEmission(NetUid)`: `AlphaBalance`

- **interface**: `api.query.subtensorModule.pendingValidatorEmission`
- **summary**: MAP ( netuid ) --> pending_validator_emission

### `poolLiquidityTaxBps`: `u16`

- **interface**: `api.query.subtensorModule.poolLiquidityTaxBps`
- **summary**: Annual pool liquidity tax in basis points (default 0 = off). Applied each block to every non-root subnet's `SubnetTAO` and `SubnetAlphaIn` at a matched fraction so the pool price does not change. Root sets it via `AdminUtils::sudo_set_pool_liquidity_tax_bps` (max 5_000).

### `powRegistrationsThisInterval(NetUid)`: `u16`

- **interface**: `api.query.subtensorModule.powRegistrationsThisInterval`
- **summary**: MAP ( netuid ) --> pow_registrations_this_interval

### `priceGateEnabled`: `bool`

- **interface**: `api.query.subtensorModule.priceGateEnabled`
- **summary**: Stage 2 of the emission gate pipeline: when true, applies the 508 Hill price gate.

### `prometheus(u16, AccountId32)`: `PrometheusInfo`

- **interface**: `api.query.subtensorModule.prometheus`
- **modifier**: `Optional`
- **summary**: MAP ( netuid, hotkey ) --> prometheus_info

### `raoRecycledForRegistration(NetUid)`: `TaoBalance`

- **interface**: `api.query.subtensorModule.raoRecycledForRegistration`
- **summary**: MAP ( netuid ) --> global_RAO_recycled_for_registration

### `recycleOrBurn(NetUid)`: `RecycleOrBurnEnum`

- **interface**: `api.query.subtensorModule.recycleOrBurn`
- **summary**: MAP ( netuid ) --> recycle_or_burn

### `registeredSubnetCounter(NetUid)`: `u64`

- **interface**: `api.query.subtensorModule.registeredSubnetCounter`
- **summary**: MAP ( netuid ) --> registered_subnet_counter

    Monotonic counter incremented on every successful `do_register_network` for a given netuid. Consumers that persist per-netuid state keyed by `(user, netuid)` (e.g. the staking precompile `AllowancesStorage`) can mix the current counter value into their storage key so that entries written under a previous registration of the same netuid become unreachable after the netuid is re-registered, without requiring unbounded storage iteration on deregistration.

### `registrationsThisBlock(NetUid)`: `u16`

- **interface**: `api.query.subtensorModule.registrationsThisBlock`
- **summary**: MAP ( netuid ) --> Registrations of this Block.

### `registrationsThisInterval(NetUid)`: `u16`

- **interface**: `api.query.subtensorModule.registrationsThisInterval`
- **summary**: MAP ( netuid ) --> registrations_this_interval

### `removalMode`: `TaoRemovalMode`

- **interface**: `api.query.subtensorModule.removalMode`
- **summary**: Global burn-vs-recycle switch for all TAO removals that go through [`Pallet::recycle_or_burn_tao`] / [`Pallet::recycle_or_burn_credit`]. Default [`TaoRemovalMode::Burn`]. Root sets it via `AdminUtils::sudo_set_tao_removal_mode`.

### `revealPeriodEpochs(NetUid)`: `u64`

- **interface**: `api.query.subtensorModule.revealPeriodEpochs`
- **summary**: Map (netuid) --> Number of epochs allowed for commit reveal periods

### `rho(NetUid)`: `u16`

- **interface**: `api.query.subtensorModule.rho`
- **summary**: MAP ( netuid ) --> Rho

### `rootAlphaDividendsPerSubnet(u16, AccountId32)`: `AlphaBalance`

- **interface**: `api.query.subtensorModule.rootAlphaDividendsPerSubnet`
- **summary**: DMAP ( netuid, hotkey ) --> u64 | Last root alpha dividend this hotkey got on tempo.

### `rootClaimable(AccountId32)`: `BTreeMap`

- **interface**: `api.query.subtensorModule.rootClaimable`
- **summary**: MAP ( hot ) --> MAP(netuid ) --> claimable_dividends | LEGACY per-subnet root claimable rates. Superseded by the unified [`BasketRate`]; only read (and drained) by `migrate_seed_beta_basket`. Do not use in runtime logic.

### `rootClaimableThreshold(NetUid)`: `FixedI128`

- **interface**: `api.query.subtensorModule.rootClaimableThreshold`
- **summary**: Basket redemption is fund-level (not per-subnet), so only the `NetUid::ROOT` entry is consulted: a claim below `RootClaimableThreshold[ROOT]` TAO is skipped as dust. Other entries are inert.

### `rootClaimed(u16, AccountId32, AccountId32)`: `u128`

- **interface**: `api.query.subtensorModule.rootClaimed`
- **summary**: LEGACY per-subnet claimed watermarks. Superseded by the unified [`BasketClaimed`]; only read (and drained) by `migrate_seed_beta_basket`. Do not use in runtime logic.

### `rootProp(NetUid)`: `FixedU128`

- **interface**: `api.query.subtensorModule.rootProp`
- **summary**: MAP ( netuid ) --> root_prop | The subnet root proportion.

### `rootStakeUnlockInterval`: `u64`

- **interface**: `api.query.subtensorModule.rootStakeUnlockInterval`
- **summary**: Minimum number of blocks root (netuid 0) stake must be held before it can be removed from root (via `remove_stake`, move/swap/transfer off root, etc.), keyed off `LastColdkeyHotkeyStakeBlock`. `0` disables the hold (default), preserving legacy behaviour. When set >= one tempo it neutralises epoch-boundary "just-in-time" dividend sniping: root stake is 1:1 TAO with no AMM slippage, so without this friction a sniper can stake right before a boundary, capture a full tempo's root dividend pro-rata to instantaneous stake, and exit immediately.

### `savedYumaMaxAllowedValidators(NetUid)`: `u16`

- **interface**: `api.query.subtensorModule.savedYumaMaxAllowedValidators`
- **modifier**: `Optional`
- **summary**: Restore the Yuma validator capacity when leaving sole-permit Null mode.

### `scalingLawPower(NetUid)`: `u16`

- **interface**: `api.query.subtensorModule.scalingLawPower`
- **summary**: MAP ( netuid ) --> scaling_law_power

### `services(u16, AccountId32)`: `ServiceInfo`

- **interface**: `api.query.subtensorModule.services`
- **modifier**: `Optional`
- **summary**: MAP ( netuid, hotkey ) --> service_info

### `servingRateLimit(NetUid)`: `u64`

- **interface**: `api.query.subtensorModule.servingRateLimit`
- **summary**: MAP ( netuid ) --> serving_rate_limit

### `stakeMoveCooldownUntil(u16, AccountId32)`: `u64`

- **interface**: `api.query.subtensorModule.stakeMoveCooldownUntil`
- **summary**: DMap ( netuid, hotkey ) --> blocknumber | block at which alpha moved into this hotkey may be moved again by an owner-driven hotkey swap.

    Unlike [`LastHotkeySwapOnNetuid`], this is bound to the stake position rather than its current owner, so changing the owning coldkey cannot reset the recovery window. Delegator withdrawals do not consult this map.

### `stakerYieldHalfLifeBlocks`: `u64`

- **interface**: `api.query.subtensorModule.stakerYieldHalfLifeBlocks`

### `stakeThreshold`: `u64`

- **interface**: `api.query.subtensorModule.stakeThreshold`
- **summary**: ITEM( weights_min_stake )

### `stakeWeight(NetUid)`: `Vec<u16>`

- **interface**: `api.query.subtensorModule.stakeWeight`
- **summary**: DMAP ( netuid ) --> stake_weight | weight for stake used in YC.

### `stakingColdkeys(AccountId32)`: `u64`

- **interface**: `api.query.subtensorModule.stakingColdkeys`
- **modifier**: `Optional`

### `stakingColdkeysByIndex(u64)`: `AccountId32`

- **interface**: `api.query.subtensorModule.stakingColdkeysByIndex`
- **modifier**: `Optional`

### `stakingHotkeys(AccountId32)`: `Vec<AccountId32>`

- **interface**: `api.query.subtensorModule.stakingHotkeys`
- **summary**: MAP ( cold ) --> Vec\<hot> | Maps coldkey to hotkeys that stake to it

### `startCallDelay`: `u64`

- **interface**: `api.query.subtensorModule.startCallDelay`
- **summary**: ITEM( start_call_delay )

### `subnetAlphaIn(NetUid)`: `AlphaBalance`

- **interface**: `api.query.subtensorModule.subnetAlphaIn`
- **summary**: MAP ( netuid ) --> alpha_supply_in_pool | Returns the amount of alpha in the pool.

### `subnetAlphaInEmission(NetUid)`: `AlphaBalance`

- **interface**: `api.query.subtensorModule.subnetAlphaInEmission`
- **summary**: MAP ( netuid ) --> alpha_in_emission | Returns the amount of alph in  emission into the pool per block.

### `subnetAlphaOut(NetUid)`: `AlphaBalance`

- **interface**: `api.query.subtensorModule.subnetAlphaOut`
- **summary**: MAP ( netuid ) --> alpha_supply_in_subnet | Returns the amount of alpha in the subnet.

### `subnetAlphaOutEmission(NetUid)`: `AlphaBalance`

- **interface**: `api.query.subtensorModule.subnetAlphaOutEmission`
- **summary**: MAP ( netuid ) --> alpha_out_emission | Returns the amount of alpha out emission into the network per block.

### `subnetBasketLiveAlpha(NetUid)`: `u64`

- **interface**: `api.query.subtensorModule.subnetBasketLiveAlpha`
- **summary**: MAP ( netuid ) --> sum of all funds' live escrow alpha on that subnet. Kept in sync on every holding change.

### `subnetBasketSellRate(NetUid)`: `FixedU128`

- **interface**: `api.query.subtensorModule.subnetBasketSellRate`
- **summary**: MAP ( netuid ) --> cumulative sell-allowance TAO per unit of live basket alpha (`R`). Bumped each coinbase block by `ΔT / SubnetBasketLiveAlpha` when live alpha > 0. Funds settle `live_holding × (R − R_last)` into [`BasketSellAllowance`].

### `subnetCreatedViaLease(NetUid)`: `bool`

- **interface**: `api.query.subtensorModule.subnetCreatedViaLease`
- **summary**: MAP ( netuid ) --> true when the subnet was registered through a lease. Persists after the lease ends; such subnets may not lower their owner cut below the launch default.

### `subnetCumulativeTaoEmission(NetUid)`: `TaoBalance`

- **interface**: `api.query.subtensorModule.subnetCumulativeTaoEmission`
- **summary**: MAP ( netuid ) --> cumulative pool-side TAO emission | Running sum of each block's `SubnetTaoInEmission + SubnetExcessTao` (inflation TAO injected into the subnet). Starts at 0 for every subnet (never seeded from [`SubnetTAO`]) and grows only from forward inflation. Observability companion to the live-holdings sell-rate index [`SubnetBasketSellRate`].

### `subnetEmaProtocolFlow(NetUid)`: `(u64,SubstrateFixedFixedI128)`

- **interface**: `api.query.subtensorModule.subnetEmaProtocolFlow`
- **modifier**: `Optional`
- **summary**: MAP ( netuid ) --> subnet_ema_protocol_flow | EMA of protocol cost flow, same smoothing as SubnetEmaTaoFlow.

### `subnetEmaTaoFlow(NetUid)`: `(u64,SubstrateFixedFixedI128)`

- **interface**: `api.query.subtensorModule.subnetEmaTaoFlow`
- **modifier**: `Optional`
- **summary**: MAP ( netuid ) --> subnet_ema_tao_flow | Returns the EMA of TAO inflow-outflow balance.

### `subnetEmissionEnabled(NetUid)`: `bool`

- **interface**: `api.query.subtensorModule.subnetEmissionEnabled`
- **summary**: MAP ( netuid ) --> subnet_emission_enabled

    When false, subnet pool-side emission is disabled for this subnet: `alpha_in`, `tao_in`, and `excess_tao` chain buys are all treated as zero. `alpha_out`, owner cut, root proportion, pending server emission, and pending validator emission are intentionally left unchanged.

    Defaults to true so existing subnets keep current behavior.

### `subnetEmissionWeights(NetUid)`: `Vec<u64>`

- **interface**: `api.query.subtensorModule.subnetEmissionWeights`
- **summary**: MAP ( netuid ) --> `[burn, recycle, owner, validator, miner]` in `u64::MAX` parts, summing to one less the subnet's gamma shares. See `subnets::emission_weights`.

### `subnetEmissionWeightsRateLimit`: `u64`

- **interface**: `api.query.subtensorModule.subnetEmissionWeightsRateLimit`
- **summary**: Blocks an owner must wait between subnet emission weight vector updates. Set network-wide through `AdminUtils::sudo_set_subnet_emission_weights_rate_limit`.

### `subnetEpochConsensus(NetUid)`: `EpochConsensus`

- **interface**: `api.query.subtensorModule.subnetEpochConsensus`
- **summary**: Epoch reward algorithm per subnet. Existing and new subnets default to Yuma.

### `subnetEpochIndex(NetUid)`: `u64`

- **interface**: `api.query.subtensorModule.subnetEpochIndex`
- **summary**: MAP ( netuid ) --> monotonic epoch counter. Incremented by exactly one each time the subnet's epoch slot is consumed in `run_coinbase`

### `subnetExcessTao(NetUid)`: `TaoBalance`

- **interface**: `api.query.subtensorModule.subnetExcessTao`
- **summary**: MAP ( netuid ) --> excess_tao | Returns the excess TAO swapped (chain buys) into this subnet on the last block.

### `subnetFastMovingPrice(NetUid)`: `FixedU128`

- **interface**: `api.query.subtensorModule.subnetFastMovingPrice`
- **modifier**: `Optional`
- **summary**: MAP ( netuid ) --> fast moving price | A fast EMA of the subnet's spot price (TAO per alpha, unclamped) with a [`BASKET_FAST_EMA_HALF_LIFE_BLOCKS`] half-life, updated once per block right after [`SubnetMovingPrice`] from the spot at the end of the previous block, so no extrinsic in the current block can move it. It remains an emission-independent valuation anchor and is required by `swap_basket` in the default [`BasketTradePriceReference::StrictestEmaAndSpot`] mode. Trades are refused while it is missing or zero; governance-selected spot-only mode does not require it.

### `subnetGammaEmission(NetUid)`: `Vec<(u16,u64)>`

- **interface**: `api.query.subtensorModule.subnetGammaEmission`
- **summary**: MAP ( netuid ) --> gamma shares | The subnet's shares of its alpha emission to other subnets' gamma, in `u64::MAX` parts, in ascending target order.

### `subnetGammaEmissionWhitelisted(NetUid)`: `bool`

- **interface**: `api.query.subtensorModule.subnetGammaEmissionWhitelisted`
- **summary**: MAP ( netuid ) --> whitelisted | Whether subnets may give the subnet gamma shares.

### `subnetGammaEnabled(NetUid)`: `bool`

- **interface**: `api.query.subtensorModule.subnetGammaEnabled`
- **summary**: MAP ( netuid ) --> enabled | Whether gamma can be minted on the subnet.

### `subnetGammaPrice(NetUid)`: `FixedU128`

- **interface**: `api.query.subtensorModule.subnetGammaPrice`
- **summary**: MAP ( netuid ) --> gamma_price | The highest price a subnet's alpha mints gamma at: set to the median subnet alpha price at registration, each block it falls to the spot price at once and rises toward it by [`SubnetFastMovingPrice`]'s weight of the gap, at most of itself.

### `subnetIdentitiesV3(NetUid)`: `SubnetIdentityV3`

- **interface**: `api.query.subtensorModule.subnetIdentitiesV3`
- **modifier**: `Optional`
- **summary**: MAP ( netuid ) --> SubnetIdentityOfV3

### `subnetInitialFunding(NetUid)`: `(u64,({"bits":"u128"},{"bits":"u128"}))`

- **interface**: `api.query.subtensorModule.subnetInitialFunding`
- **modifier**: `Optional`
- **summary**: Price-only pending initial pool funding recorded at subnet registration: `(amount_rao, (decay_clock, maturity_clock))`. Never enters CreditedFlow.

### `subnetLeases(u32)`: `SubnetLease`

- **interface**: `api.query.subtensorModule.subnetLeases`
- **modifier**: `Optional`
- **summary**: MAP ( lease_id ) --> subnet lease | The subnet lease for a given lease id.

### `subnetLeaseShares(u32, AccountId32)`: `FixedU128`

- **interface**: `api.query.subtensorModule.subnetLeaseShares`
- **summary**: DMAP ( lease_id, contributor ) --> shares | The shares of a contributor for a given lease.

### `subnetLeaseTerminationHotkey(u32)`: `AccountId32`

- **interface**: `api.query.subtensorModule.subnetLeaseTerminationHotkey`
- **modifier**: `Optional`
- **summary**: Internal settlement marker: a formally terminated lease's residual payout hotkey. Kept only while a contributor debt or residual stake remains; the frozen lease layout is unchanged.

### `subnetLeaseUnpaidDividends(u32, AccountId32)`: `AlphaBalance`

- **interface**: `api.query.subtensorModule.subnetLeaseUnpaidDividends`
- **summary**: DMAP ( lease_id, contributor ) --> alpha | A contributor's dividend slices that could not be transferred yet. The alpha stays in the lease position and is retried, for that contributor only, at the next distribution.

### `subnetLimit`: `u16`

- **interface**: `api.query.subtensorModule.subnetLimit`
- **summary**: The Subtensor [`TotalIssuance`] tracks cumulative TAO ever issued for the emission schedule (the 21M hard cap).

    Under [`TaoRemovalMode::Burn`] it intentionally diverges from `Balances::total_issuance`: burned TAO leaves Balances but stays counted here so it is never re-minted. Invariant after `migrate_tao_removal_accounting`: `TotalIssuance == Balances::total_issuance + TotalTaoBurned + IssuanceAccountingGap`.

    ITEM ( maximum_number_of_networks )

### `subnetLocked(NetUid)`: `TaoBalance`

- **interface**: `api.query.subtensorModule.subnetLocked`
- **summary**: MAP ( netuid ) --> total_subnet_locked

### `subnetMechanism(NetUid)`: `u16`

- **interface**: `api.query.subtensorModule.subnetMechanism`
- **summary**: MAP ( netuid ) --> subnet mechanism

### `subnetMovingAlpha`: `FixedI128`

- **interface**: `api.query.subtensorModule.subnetMovingAlpha`
- **summary**: ITEM ( moving_alpha ) -- subnet moving alpha.

### `subnetMovingPrice(NetUid)`: `FixedI128`

- **interface**: `api.query.subtensorModule.subnetMovingPrice`
- **summary**: MAP ( netuid ) --> moving_price | The subnet moving price.

### `subnetOwner(NetUid)`: `AccountId32`

- **interface**: `api.query.subtensorModule.subnetOwner`
- **summary**: MAP ( netuid ) --> subnet_owner

### `subnetOwnerCut`: `u16`

- **interface**: `api.query.subtensorModule.subnetOwnerCut`
- **summary**: ITEM( subnet_owner_cut )

    Deprecated: superseded by the owner slot of [`SubnetEmissionWeights`]. Kept as the seed for `migrate_seed_subnet_emission_weights` and for legacy global views; no emission path reads it.

### `subnetOwnerCutAccrued(NetUid)`: `AlphaBalance`

- **interface**: `api.query.subtensorModule.subnetOwnerCutAccrued`
- **summary**: MAP ( netuid ) --> cumulative alpha accrued to the owner slot since the subnet was registered (seeded at migration from the legacy global cut; written as an explicit zero at registration). The legacy lock refund on dissolution deducts this history, so it must not depend on the owner's current, adjustable share. An absent entry means the subnet pre-dates the seed migration; the refund then falls back to the legacy `issuance × SubnetOwnerCut` deduction (`owner_cut_alpha_for_lock_refund`).

### `subnetOwnerHotkey(NetUid)`: `AccountId32`

- **interface**: `api.query.subtensorModule.subnetOwnerHotkey`
- **summary**: MAP ( netuid ) --> subnet_owner_hotkey

### `subnetProtocolAlpha(NetUid)`: `AlphaBalance`

- **interface**: `api.query.subtensorModule.subnetProtocolAlpha`
- **summary**: MAP ( netuid ) --> protocol_alpha | Returns the protocol-owned alpha cached for the subnet.

### `subnetProtocolFlow(NetUid)`: `i64`

- **interface**: `api.query.subtensorModule.subnetProtocolFlow`
- **summary**: MAP ( netuid ) --> subnet_protocol_flow | Per-block accumulator for protocol cost (emission + chain buys - root sells).

### `subnetRootSellTao(NetUid)`: `TaoBalance`

- **interface**: `api.query.subtensorModule.subnetRootSellTao`
- **summary**: MAP ( netuid ) --> root_sell_tao | Returns the TAO received from root dividend sells on this subnet on the last block.

### `subnetStakerYieldEma(NetUid)`: `u64`

- **interface**: `api.query.subtensorModule.subnetStakerYieldEma`
- **modifier**: `Optional`
- **summary**: MAP (netuid) --> nano-bps | High-precision EMA of measured alpha-staker yield. Updated once per subnet epoch from nominator dividends after take over the tempo's peak stake. Values are whole-bps × [`crate::coinbase::staker_yield::YIELD_EMA_SCALE`]; readers convert with [`Pallet::measured_staker_yield_bps`]. `OptionQuery`: when absent, readers fall back to `2 × root_proportion`, and the first sample EMA-blends into that seed (Jacob 2026-12-16). Replaces the former whole-bps `SubnetStakerYieldBps` map (see `migrate_staker_yield_ema_precision`).

### `subnetStakerYieldStakePeak(NetUid)`: `u64`

- **interface**: `api.query.subtensorModule.subnetStakerYieldStakePeak`
- **summary**: MAP (netuid) --> rao | Peak of [`TotalAlphaStaked`] over the current tempo, for the measured-yield denominator (resists unstake-before-epoch inflation).

### `subnetState(NetUid)`: `SubnetLifecycleState`

- **interface**: `api.query.subtensorModule.subnetState`
- **modifier**: `Optional`
- **summary**: MAP (netuid) --> user-visible subnet lifecycle state.

    Absence means that the netuid is neither an existing subnet nor one whose deferred dissolution cleanup is still in progress.

### `subnetTAO(NetUid)`: `TaoBalance`

- **interface**: `api.query.subtensorModule.subnetTAO`
- **summary**: MAP ( netuid ) --> tao_in_subnet | Returns the amount of TAO in the subnet.

### `subnetTaoFlow(NetUid)`: `i64`

- **interface**: `api.query.subtensorModule.subnetTaoFlow`
- **summary**: MAP ( netuid ) --> subnet_tao_flow | Returns the TAO inflow-outflow balance.

### `subnetTaoInEmission(NetUid)`: `TaoBalance`

- **interface**: `api.query.subtensorModule.subnetTaoInEmission`
- **summary**: MAP ( netuid ) --> tao_in_emission | Returns the amount of tao emitted into this subent on the last block.

### `subnetUidToLeaseId(NetUid)`: `u32`

- **interface**: `api.query.subtensorModule.subnetUidToLeaseId`
- **modifier**: `Optional`
- **summary**: MAP ( netuid ) --> lease_id | The lease id for a given netuid.

### `subnetVolume(NetUid)`: `u128`

- **interface**: `api.query.subtensorModule.subnetVolume`
- **summary**: MAP ( netuid ) --> total_volume | The total amount of TAO bought and sold since the start of the network.

### `subnetworkN(NetUid)`: `u16`

- **interface**: `api.query.subtensorModule.subnetworkN`
- **summary**: MAP ( netuid ) --> subnetwork_n (Number of UIDs in the network).

### `subtokenEnabled(NetUid)`: `bool`

- **interface**: `api.query.subtensorModule.subtokenEnabled`
- **summary**: MAP ( netuid ) --> If subtoken trading enabled

### `taoBurnedLastBlock`: `TaoBalance`

- **interface**: `api.query.subtensorModule.taoBurnedLastBlock`
- **summary**: Finalized TAO burned during the previous block (readable rate).

### `taoBurnedThisBlock`: `TaoBalance`

- **interface**: `api.query.subtensorModule.taoBurnedThisBlock`
- **summary**: TAO burned so far in the current block; rolled into [`TaoBurnedLastBlock`] at `on_initialize`.

### `taoFlowCutoff`: `FixedI128`

- **interface**: `api.query.subtensorModule.taoFlowCutoff`
- **summary**: ITEM --> TAO Flow Cutoff

### `taoInRefundDeploymentBlock`: `u64`

- **interface**: `api.query.subtensorModule.taoInRefundDeploymentBlock`
- **summary**: ITEM( TaoInRefundDeploymentBlock )

### `taoRecycledLastBlock`: `TaoBalance`

- **interface**: `api.query.subtensorModule.taoRecycledLastBlock`
- **summary**: Finalized TAO recycled during the previous block (readable rate).

### `taoRecycledThisBlock`: `TaoBalance`

- **interface**: `api.query.subtensorModule.taoRecycledThisBlock`
- **summary**: TAO recycled so far in the current block; rolled into [`TaoRecycledLastBlock`] at `on_initialize`.

### `taoUsdPrice`: `TaoUsdPriceState`

- **interface**: `api.query.subtensorModule.taoUsdPrice`
- **modifier**: `Optional`
- **summary**: ITEM ( state ) | The TAO/USD price, once fed.

### `taoUsdPriceOracle`: `AccountId32`

- **interface**: `api.query.subtensorModule.taoUsdPriceOracle`
- **modifier**: `Optional`
- **summary**: ITEM ( oracle ) | The account that feeds the TAO/USD price.

### `taoWeight`: `u64`

- **interface**: `api.query.subtensorModule.taoWeight`
- **summary**: The Subtensor [`TotalIssuance`] represents the total issuance of tokens on the Bittensor network.

    It is comprised of three parts:
    - The total amount of issued tokens, tracked in the TotalIssuance of the Balances pallet
    - The total amount of tokens staked in the system, tracked in [`TotalStake`]
    - The total amount of tokens locked up for subnet reg, tracked in [`TotalSubnetLocked`] attained by iterating over subnet lock.

    Eventually, Bittensor should migrate to using Holds afterwhich time we will not require this separate accounting. ITEM --> Global weight

### `targetRegistrationsPerInterval(NetUid)`: `u16`

- **interface**: `api.query.subtensorModule.targetRegistrationsPerInterval`
- **summary**: MAP ( netuid ) --> target_registrations_this_interval

### `tempo(NetUid)`: `u16`

- **interface**: `api.query.subtensorModule.tempo`
- **summary**: MAP ( netuid ) --> tempo

### `timelockedWeightCommits(u16, u64)`: `Vec<(AccountId32,u64,Bytes,u64)>`

- **interface**: `api.query.subtensorModule.timelockedWeightCommits`
- **summary**: MAP (netuid, epoch) → VecDeque\<(who, commit_block, ciphertext, reveal_round)> Stores a queue of weight commits for an account on a given subnet.

### `tokenSymbol(NetUid)`: `Bytes`

- **interface**: `api.query.subtensorModule.tokenSymbol`
- **summary**: MAP ( netuid ) --> token_symbol | Returns the token symbol for a subnet.

### `totalAlphaStaked(NetUid)`: `AlphaBalance`

- **interface**: `api.query.subtensorModule.totalAlphaStaked`
- **summary**: MAP ( netuid ) --> alpha | Returns the total alpha staked across all hotkeys on a subnet.

### `totalHotkeyAlpha(AccountId32, u16)`: `AlphaBalance`

- **interface**: `api.query.subtensorModule.totalHotkeyAlpha`
- **summary**: DMAP ( hot, netuid ) --> alpha | Returns the total amount of alpha a hotkey owns.

### `totalHotkeyAlphaLastEpoch(AccountId32, u16)`: `AlphaBalance`

- **interface**: `api.query.subtensorModule.totalHotkeyAlphaLastEpoch`
- **summary**: DMAP ( hot, netuid ) --> alpha | Returns the total amount of alpha a hotkey owned in the last epoch.

### `totalHotkeySharesV2(AccountId32, u16)`: `SafeFloat`

- **interface**: `api.query.subtensorModule.totalHotkeySharesV2`
- **summary**: DMAP ( hot, netuid ) --> total_alpha_shares | Returns the number of alpha shares for a hotkey on a subnet, stores SafeFloat.

### `totalIssuance`: `TaoBalance`

- **interface**: `api.query.subtensorModule.totalIssuance`
- **summary**: ITEM ( total_issuance )

### `totalNetworks`: `u16`

- **interface**: `api.query.subtensorModule.totalNetworks`
- **summary**: ITEM( total_number_of_existing_networks )

### `totalStake`: `TaoBalance`

- **interface**: `api.query.subtensorModule.totalStake`
- **summary**: ITEM ( total_stake )

### `totalTaoBurned`: `TaoBalance`

- **interface**: `api.query.subtensorModule.totalTaoBurned`
- **summary**: Cumulative TAO destroyed under burn mode since the accounting upgrade (Balances issuance down; [`TotalIssuance`] unchanged). Starts at 0; no backfill.

### `totalTaoRecycled`: `TaoBalance`

- **interface**: `api.query.subtensorModule.totalTaoRecycled`
- **summary**: Cumulative TAO recycled under recycle mode since the accounting upgrade (both Balances issuance and [`TotalIssuance`] down). Starts at 0; no backfill.

### `totalVotingPower(NetUid)`: `u64`

- **interface**: `api.query.subtensorModule.totalVotingPower`
- **summary**: MAP ( netuid ) --> total_voting_power | Sum of all validator voting-power entries on the subnet. Kept in sync with `VotingPower` so consumers can read the aggregate without iterating the complete validator map.

### `transactionKeyLastBlock(AccountId32, u16, u16)`: `u64`

- **interface**: `api.query.subtensorModule.transactionKeyLastBlock`
- **summary**: NMAP ( hot, netuid, name ) --> last_block | Returns the last block of a transaction for a given key, netuid, and name.

### `transferToggle(NetUid)`: `bool`

- **interface**: `api.query.subtensorModule.transferToggle`
- **summary**: MAP ( netuid ) --> transfer_toggle

### `txChildkeyTakeRateLimit`: `u64`

- **interface**: `api.query.subtensorModule.txChildkeyTakeRateLimit`
- **summary**: ITEM ( tx_childkey_take_rate_limit )

### `txDelegateTakeRateLimit`: `u64`

- **interface**: `api.query.subtensorModule.txDelegateTakeRateLimit`
- **summary**: ITEM ( tx_delegate_take_rate_limit )

### `txRateLimit`: `u64`

- **interface**: `api.query.subtensorModule.txRateLimit`
- **summary**: ITEM ( tx_rate_limit )

### `uids(u16, AccountId32)`: `u16`

- **interface**: `api.query.subtensorModule.uids`
- **modifier**: `Optional`
- **summary**: DMAP ( netuid, hotkey ) --> uid

### `unconvertedGammaEmission(u16, u16)`: `AlphaBalance`

- **interface**: `api.query.subtensorModule.unconvertedGammaEmission`
- **summary**: DMAP ( netuid, target ) --> alpha | Alpha allotted to the subnet's gamma share of the target and not yet converted.

### `unlockRate`: `u64`

- **interface**: `api.query.subtensorModule.unlockRate`
- **summary**: ITEM( unlock_rate ) | Decay timescale in blocks for locked mass.

### `usedWork(Bytes)`: `u64`

- **interface**: `api.query.subtensorModule.usedWork`
- **summary**: StorageItem Global Used Work.

### `validatorPermit(NetUid)`: `Vec<bool>`

- **interface**: `api.query.subtensorModule.validatorPermit`
- **summary**: MAP ( netuid ) --> validator_permit

### `validatorPruneLen(NetUid)`: `u64`

- **interface**: `api.query.subtensorModule.validatorPruneLen`
- **summary**: MAP ( netuid ) --> validator_prune_len

### `validatorTrust(NetUid)`: `Vec<PerU16>`

- **interface**: `api.query.subtensorModule.validatorTrust`
- **summary**: MAP ( netuid ) --> validator_trust

### `votingPower(u16, AccountId32)`: `u64`

- **interface**: `api.query.subtensorModule.votingPower`
- **summary**: DMAP ( netuid, hotkey ) --> voting_power | EMA of stake for voting This tracks stake EMA updated every epoch when VotingPowerTrackingEnabled is true. Used by smart contracts to determine validator voting power for subnet governance.

### `votingPowerDisableAtBlock(NetUid)`: `u64`

- **interface**: `api.query.subtensorModule.votingPowerDisableAtBlock`
- **summary**: MAP ( netuid ) --> block_number | Block at which voting power tracking will be disabled. When set (non-zero), tracking continues until this block, then automatically disables and clears VotingPower entries for the subnet. Provides a 14-day grace period.

### `votingPowerEmaAlpha(NetUid)`: `u64`

- **interface**: `api.query.subtensorModule.votingPowerEmaAlpha`
- **summary**: MAP ( netuid ) --> u64 | EMA alpha value for voting power calculation. Higher alpha = faster response to stake changes. Stored as u64 with 18 decimal precision (1.0 = 10^18). Only settable by sudo/root.

### `votingPowerTrackingEnabled(NetUid)`: `bool`

- **interface**: `api.query.subtensorModule.votingPowerTrackingEnabled`
- **summary**: MAP ( netuid ) --> bool | Whether voting power tracking is enabled for this subnet. When enabled, VotingPower EMA is updated every epoch. Default is false. When disabled with disable_at_block set, tracking continues until that block.

### `weightCommits(u16, AccountId32)`: `Vec<(H256,u64,u64,u64)>`

- **interface**: `api.query.subtensorModule.weightCommits`
- **modifier**: `Optional`
- **summary**: MAP (netuid, who) --> VecDeque\<(hash, commit_epoch, commit_block, _unused)> Stores a queue of commit-reveal-v2 commits for an account on a given netuid.

### `weights(u16, u16)`: `Vec<(u16,u16)>`

- **interface**: `api.query.subtensorModule.weights`
- **summary**: DMAP ( netuid, uid ) --> weights

### `weightsSetRateLimit(NetUid)`: `u64`

- **interface**: `api.query.subtensorModule.weightsSetRateLimit`
- **summary**: MAP ( netuid ) --> weights_set_rate_limit

### `weightsVersionKey(NetUid)`: `u64`

- **interface**: `api.query.subtensorModule.weightsVersionKey`
- **summary**: MAP ( netuid ) --> weights_version_key

### `weightsVersionKeyRateLimit`: `u64`

- **interface**: `api.query.subtensorModule.weightsVersionKeyRateLimit`
- **summary**: ITEM( weights_version_key_rate_limit ) --- Rate limit in tempos.

### `yuma3On(NetUid)`: `bool`

- **interface**: `api.query.subtensorModule.yuma3On`
- **summary**: MAP ( netuid ) --> Whether or not Yuma3 is enabled


## `sudo` {#pallet-sudo}

### `key`: `AccountId32`

- **interface**: `api.query.sudo.key`
- **modifier**: `Optional`
- **summary**: The `AccountId` of the sudo key.

### `palletVersion`: `u16`

- **interface**: `api.query.sudo.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage


## `swap` {#pallet-swap}

### `balancerAlphaReservoir(NetUid)`: `AlphaBalance`

- **interface**: `api.query.swap.balancerAlphaReservoir`
- **summary**: Alpha protocol liquidity that could not be injected without exceeding balancer weight bounds.

### `balancerTaoReservoir(NetUid)`: `TaoBalance`

- **interface**: `api.query.swap.balancerTaoReservoir`
- **summary**: TAO protocol liquidity that could not be injected without exceeding balancer weight bounds.

### `defaultFeeRateStore`: `u16`

- **interface**: `api.query.swap.defaultFeeRateStore`

### `feeRate(NetUid)`: `u16`

- **interface**: `api.query.swap.feeRate`
- **summary**: The fee rate applied to swaps per subnet, normalized value between 0 and u16::MAX.

### `hasMigrationRun(Bytes)`: `bool`

- **interface**: `api.query.swap.hasMigrationRun`
- **summary**: Storage for migration run status

### `palletVersion`: `u16`

- **interface**: `api.query.swap.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage

### `palSwapInitialized(NetUid)`: `bool`

- **interface**: `api.query.swap.palSwapInitialized`
- **summary**: Storage to determine whether balancer swap was initialized for a specific subnet.

### `scrapReservoirAlpha(NetUid)`: `AlphaBalance`

- **interface**: `api.query.swap.scrapReservoirAlpha`
- **summary**: Alpha reservoir for scraps of protocol claimed fees.

### `swapBalancer(NetUid)`: `Balancer`

- **interface**: `api.query.swap.swapBalancer`
- **summary**: u64-normalized reserve weight


## `system` {#pallet-system}

### `account(AccountId32)`: `AccountInfo`

- **interface**: `api.query.system.account`
- **summary**: The full account information for a particular account ID.

### `allExtrinsicsLen`: `u32`

- **interface**: `api.query.system.allExtrinsicsLen`
- **modifier**: `Optional`
- **summary**: Total length (in bytes) for all extrinsics put together, for the current block.

### `authorizedUpgrade`: `CodeUpgradeAuthorization`

- **interface**: `api.query.system.authorizedUpgrade`
- **modifier**: `Optional`
- **summary**: `Some` if a code upgrade has been authorized.

### `blockHash(u32)`: `H256`

- **interface**: `api.query.system.blockHash`
- **summary**: Map of block numbers to block hashes.

### `blockWeight`: `PerDispatchClass`

- **interface**: `api.query.system.blockWeight`
- **summary**: The current weight for the block.

### `digest`: `Digest`

- **interface**: `api.query.system.digest`
- **summary**: Digest of the current block, also part of the block header.

### `eventCount`: `u32`

- **interface**: `api.query.system.eventCount`
- **summary**: The number of events in the `Events<T>` list.

### `events`: `Vec<FrameSystemEventRecord>`

- **interface**: `api.query.system.events`
- **summary**: Events deposited for the current block.

    NOTE: The item is unbound and should therefore never be read on chain. It could otherwise inflate the PoV size of a block.

    Events have a large in-memory size. Box the events to not go out-of-memory just in case someone still reads them from within the runtime.

### `eventTopics(H256)`: `Vec<(u32,u32)>`

- **interface**: `api.query.system.eventTopics`
- **summary**: Mapping between a topic (represented by T::Hash) and a vector of indexes of events in the `<Events<T>>` list.

    All topic vectors have deterministic storage locations depending on the topic. This allows light-clients to leverage the changes trie storage tracking mechanism and in case of changes fetch the list of events of interest.

    The value has the type `(BlockNumberFor<T>, EventIndex)` because if we used only just the `EventIndex` then in case if the topic has the same contents on the next block no notification will be triggered thus the event might be lost.

### `executionPhase`: `Phase`

- **interface**: `api.query.system.executionPhase`
- **modifier**: `Optional`
- **summary**: The execution phase of the block.

### `extrinsicCount`: `u32`

- **interface**: `api.query.system.extrinsicCount`
- **modifier**: `Optional`
- **summary**: Total extrinsics count for the current block.

### `extrinsicData(u32)`: `Bytes`

- **interface**: `api.query.system.extrinsicData`
- **summary**: Extrinsics data for the current block (maps an extrinsic's index to its data).

### `extrinsicWeightReclaimed`: `Weight`

- **interface**: `api.query.system.extrinsicWeightReclaimed`
- **summary**: The weight reclaimed for the extrinsic.

    This information is available until the end of the extrinsic execution. More precisely this information is removed in `note_applied_extrinsic`.

    Logic doing some post dispatch weight reduction must update this storage to avoid duplicate reduction.

### `inherentsApplied`: `bool`

- **interface**: `api.query.system.inherentsApplied`
- **summary**: Whether all inherents have been applied.

### `lastRuntimeUpgrade`: `LastRuntimeUpgradeInfo`

- **interface**: `api.query.system.lastRuntimeUpgrade`
- **modifier**: `Optional`
- **summary**: Stores the `spec_version` and `spec_name` of when the last runtime upgrade happened.

### `number`: `u32`

- **interface**: `api.query.system.number`
- **summary**: The current block number being processed. Set by `execute_block`.

### `palletVersion`: `u16`

- **interface**: `api.query.system.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage

### `parentHash`: `H256`

- **interface**: `api.query.system.parentHash`
- **summary**: Hash of the previous block.

### `upgradedToTripleRefCount`: `bool`

- **interface**: `api.query.system.upgradedToTripleRefCount`
- **summary**: True if we have upgraded so that AccountInfo contains three types of `RefCount`. False (default) if not.

### `upgradedToU32RefCount`: `bool`

- **interface**: `api.query.system.upgradedToU32RefCount`
- **summary**: True if we have upgraded so that `type RefCount` is `u32`. False (default) if not.


## `timestamp` {#pallet-timestamp}

### `didUpdate`: `bool`

- **interface**: `api.query.timestamp.didUpdate`
- **summary**: Whether the timestamp has been updated in this block.

    This value is updated to `true` upon successful submission of a timestamp by a node. It is then checked at the end of each block execution in the `on_finalize` hook.

### `now`: `u64`

- **interface**: `api.query.timestamp.now`
- **summary**: The current time for the current block.

### `palletVersion`: `u16`

- **interface**: `api.query.timestamp.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage


## `transactionFeeParameters` {#pallet-transactionfeeparameters}

### `coldkeySwapCost`: `TaoBalance`

- **interface**: `api.query.transactionFeeParameters.coldkeySwapCost`

### `hotkeySwapCost`: `TaoBalance`

- **interface**: `api.query.transactionFeeParameters.hotkeySwapCost`

### `lengthFeePerByte`: `Perbill`

- **interface**: `api.query.transactionFeeParameters.lengthFeePerByte`

### `minimumFeeMultiplier`: `FixedU128`

- **interface**: `api.query.transactionFeeParameters.minimumFeeMultiplier`

### `palletVersion`: `u16`

- **interface**: `api.query.transactionFeeParameters.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage

### `weightFeePerRefTime`: `Perbill`

- **interface**: `api.query.transactionFeeParameters.weightFeePerRefTime`


## `transactionPayment` {#pallet-transactionpayment}

### `nextFeeMultiplier`: `FixedU128`

- **interface**: `api.query.transactionPayment.nextFeeMultiplier`

### `palletVersion`: `u16`

- **interface**: `api.query.transactionPayment.palletVersion`
- **modifier**: `Required`
- **summary**: Returns the current pallet version from storage

### `storageVersion`: `Releases`

- **interface**: `api.query.transactionPayment.storageVersion`
