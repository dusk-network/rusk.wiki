# Block Methods

## Table of Contents

- [Types](#types)
  - [Type Conventions](#type-conventions)
  - [Request Types](#request-types)
  - [Response Types](#response-types)
- [Methods](#methods)
  - Get Blocks Queries
    - [getBlockByHash](#getblockbyhash)
    - [getBlockByHeight](#getblockbyheight)
    - [getLatestBlock](#getlatestblock)
    - [getBlockRange](#getblockrange)
    - [getLatestBlocks](#getlatestblocks)
    - [getBlocksCount](#getblockscount)
    - [getBlockPair](#getblockpair)
  - Get Block Status
    - [getBlockStatus](#getblockstatus)
    - [getBlocksWithPendingStatus](#getblockswithpendingstatus)
  - Get Block Events
    - [getBlockEventsByHash](#getblockeventsbyhash)
    - [getBlockEventsByHeight](#getblockeventsbyheight)
    - [getLatestBlockEvents](#getlatestblockevents)
  - Get Block Transactions
    - [getBlockTransactionsByHash](#getblocktransactionsbyhash)
    - [getBlockTransactionRangeByHash](#getblocktransactionrangebyhash)
    - [getLastBlockTransactionsByHash](#getlastblocktransactionsbyhash)
    - [getBlockTransactionsByHeight](#getblocktransactionsbyheight)
    - [getBlockTransactionRangeByHeight](#getblocktransactionrangebyheight)
    - [getLastBlockTransactionsByHeight](#getlastblocktransactionsbyheight)
  - Specialized
    - [getNextBlockWithPhoenixTransaction](#getnextblockwithphoenixtransaction)
  - Get Gas Price
    - [getGasPrice](#getgasprice)
- [Implementation Notes](#implementation-notes)

## Block Types

Blocks in the Dusk Network have two states:
- **Provisional**: Block has been accepted but not yet finalized
- **Final**: Block has reached finality and cannot be reverted

## Types

> NOTE: Some field names and values in this API documentation differ from their internal Rusk codebase counterparts to provide better clarity and consistency with common blockchain API conventions:
> 1. Field name changes:
>    Block and Header:
>    - `prev_block_hash` → `previous_hash`: More descriptive
>    - `generator_bls_pubkey` → `validator`: More intuitive for block validator's key
>    - `txroot` → `transactions_root`: More explicit
>    - `iteration` → `sequence`: More descriptive for block sequence in consensus
>
>    Transaction:
>    - `inner` → `transaction_data`: Better describes the transaction payload structure
>
>    Block statistics:
>    - `reward` → `block_reward`: More explicit
>    - `fees` → `total_fees`: More explicit about the sum
>    - `gas_spent` → `total_gas_spent`: More explicit about the total
>    - `max`/`min` → `maximum`/`minimum`: More formal
>
> 2. Enum value changes:
>    - Block status type: Using `"Final"` instead of internal `"Finalized"` for consistency with status values

### Type Conventions
 
 String representation is used for:
 - Hashes (hex-encoded)
 - Public keys (base58-encoded)
 - Values that can exceed JavaScript's Number.MAX_SAFE_INTEGER (2^53 - 1):
   - Block rewards and fees (atomic units)
   - Gas prices and amounts
   - Chain-dependent values that may grow large
 
 Number representation is used for:
 - User-defined limits and counts
 - Protocol versions
 - Sequence numbers
 - Index values
 - Other values that won't exceed 2^53 - 1

### Request Types

```typescript
type BlockByHashRequest = {
    block_hash: string    // 32-byte block hash as hex string
    include_txs: boolean // Include transaction details
}

type BlockByHeightRequest = {
    height: number       // Block height, -1 for latest
    include_txs: boolean // Include transaction details
}

type BlockRangeRequest = {
    start_height: number  // Starting block height
    end_height: number   // Ending block height (inclusive)
    include_txs: boolean // Include transaction details
}

type LatestBlocksRequest = {
    count: number       // Number of blocks to return
    include_txs: boolean // Include transaction details
}

type BlocksCountRequest = {
    finalized_only?: boolean  // Optional, if true returns only finalized blocks count
}

type BlockPairRequest = {
    include_txs?: boolean     // Optional, if true includes transaction details
}

type BlocksWithPendingStatusRequest = {
    limit?: number,          // Optional maximum number of blocks to return (default: 10)
    offset?: number          // Optional number of blocks to skip (default: 0)
}

type BlockTransactionsByHashRequest = {
    block_hash: string    // 32-byte block hash as hex string
    contract_id?: string  // Optional 32-byte contract ID as hex string
}

type BlockTransactionsByHeightRequest = {
    height: number           // Block height
    contract_id?: string    // Optional 32-byte contract ID as hex string
}

type BlockTransactionRangeByHashRequest = {
    block_hash: string    // 32-byte block hash as hex string
    start_index: number   // Starting transaction index
    end_index: number    // Ending transaction index (inclusive)
    contract_id?: string  // Optional 32-byte contract ID as hex string
}

type BlockTransactionRangeByHeightRequest = {
    height: number           // Block height
    start_index: number     // Starting transaction index
    end_index: number      // Ending transaction index (inclusive)
    contract_id?: string   // Optional 32-byte contract ID as hex string
}

type LastBlockTransactionsByHashRequest = {
    block_hash: string    // 32-byte block hash as hex string
    count: number        // Number of transactions to return
    contract_id?: string  // Optional 32-byte contract ID as hex string
}

type LastBlockTransactionsByHeightRequest = {
    height: number          // Block height
    count: number          // Number of transactions to return
    contract_id?: string   // Optional 32-byte contract ID as hex string
}

type BlockStatusRequest = {
    block_hash: string     // 32-byte block hash as hex string
}

type NextPhoenixBlockRequest = {
    from_height: number    // Block height to start search from
}

type GasPriceRequest = {
    max_transactions?: number  // Maximum number of transactions to analyze
}
```

### Response Types

```typescript
type BlockHeader = {
    version: number          // Protocol version number
    height: string          // u64, Block height as numeric string
    previous_hash: string   // 32-byte block hash as hex string (64 chars)
    timestamp: number       // Unix timestamp in milliseconds
    hash: string           // 32-byte block hash as hex string (64 chars)
    state_hash: string     // 32-byte state hash as hex string (64 chars)
    validator: string      // BLS public key as base58 string
    transactions_root: string // 32-byte merkle root as hex string (64 chars)
    gas_limit: string      // u64, Maximum gas allowed as numeric string
    seed: string          // 32-byte random seed as hex string (64 chars)
    sequence: number      // Block sequence number in consensus round
}

type BlockStatus = {
    type: "Final" | "Provisional"  // Block status type
    timestamp: number            // Unix timestamp in milliseconds
    consensus_round: number      // Consensus round number
}

type Block = {
    header: BlockHeader
    status: BlockStatus
    transactions?: TransactionResponse[] // Present if include_txs was true
    transactions_count: number    // Count of transactions in block
    block_reward: string         // u64, Block reward in atomic units as numeric string
    total_fees: string          // u64, Sum of transaction fees in atomic units as numeric string
    total_gas_spent: string     // u64, Total gas consumed as numeric string
}

type BlockEvent = {
    target: string         // 32-byte target address as hex string (64 chars)
    topic: string         // Event topic name
    data: string         // Event data as hex string
    origin: string       // 32-byte transaction hash as hex string (64 chars)
}

type BlocksCountResponse = {
    total: string,           // Total number of blocks as numeric string
    finalized: string        // Number of finalized blocks as numeric string
}

type BlockPairResponse = {
    latest: Block,           // Latest block
    finalized: Block         // Latest finalized block
}

type BlocksWithPendingStatusResponse = {
    blocks: Block[],         // Array of blocks with pending status
    total: number           // Total number of pending blocks
}

type TransactionResponse = {
    hash: string           // 32-byte transaction hash as hex string (64 chars)
    version: number       // Protocol version number
    type: "Phoenix" | "Moonlight" // Transaction type
    gas_spent: string    // u64, Gas consumed as numeric string
    block_height: string // u64, Block height as numeric string
    transaction_data: PhoenixTransactionData | MoonlightTransactionData
}

type PhoenixTransactionData = {
    nullifiers: string[]  // Array of 32-byte nullifiers as hex strings (64 chars each)
    outputs: string[]    // Array of 32-byte outputs as hex strings (64 chars each)
}

type MoonlightTransactionData = {
    sender: string      // BLS public key as base58 string
    receiver: string    // BLS public key as base58 string
    value: string      // u64, Amount in atomic units as numeric string
    nonce: string      // u64, Transaction nonce as numeric string
}

type GasPriceStats = {
    average: string    // u64, Average gas price in atomic units as numeric string
    maximum: string    // u64, Highest gas price in atomic units as numeric string
    median: string    // u64, Median gas price in atomic units as numeric string
    minimum: string   // u64, Lowest gas price in atomic units as numeric string
}
```

## Methods

### getBlockByHash

Returns detailed information about a block identified by its hash.

#### Parameters

[BlockByHashRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| block_hash | string | yes | The block hash as a hex-encoded 32-byte string |
| include_txs | boolean | no | If true, includes transaction details. Defaults to false |

#### Returns

Returns a [Block](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid hash format (not 64 hex chars) |
| -32603 | Internal error | Database or internal error |
| -32000 | Block not found | Block with specified hash doesn't exist |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getBlockByHash",
    "params": {
        "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
        "include_txs": true
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "header": {
            "version": 1,                  // Number: protocol version
            "height": "1000",             // String: u64 block height
            "previous_hash": "7d31e39a6318d92fd2f3c1032bd8118624edb15c5c3f78e7865f102842d0843c",
            "timestamp": 1650000000,      // Number: Unix timestamp
            "hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
            "state_hash": "9a51e39c85f7d2f3c1032bd8118624edb15c5c3f78e7865f102842d0843c1234",
            "validator": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",  // Base58 BLS key
            "transactions_root": "aa21e39d96f8e4c2bd8118624edb15c5c3f78e7865f102842d0843c12345678",
            "gas_limit": "1000000",       // String: u64 gas limit
            "seed": "ab11e39e07f9d5c3bd8118624edb15c5c3f78e7865f102842d0843c12345678",
            "sequence": 1                  // Number: consensus sequence
        },
        "status": {
            "type": "Final",              // Was "Finalized", corrected to match type
            "timestamp": 1650000100,      // Number: Unix timestamp
            "consensus_round": 3          // Number: consensus round
        },
        "transactions_count": 2,          // Number: simple count
        "block_reward": "1000000000",    // String: u64 reward
        "total_fees": "50000",           // String: u64 fees
        "total_gas_spent": "46000"       // String: u64 gas
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/graphql/block.rs`
- **Method**: 
```rust
async fn block_by_hash(ctx: &Context<'_>, hash: String) -> OptResult<Block>
```

### getBlockByHeight

Returns detailed information about a block at the specified height.

#### Parameters

[BlockByHeightRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| height | number | yes | Block height. Non-negative values query the specific height, any negative value returns the most recently accepted block |
| include_txs | boolean | no | If true, includes transaction details. Defaults to false |

#### Returns

Returns a [Block](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32603 | Internal error | Database or internal error |
| -32000 | Block not found | Block at specified height doesn't exist |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getBlockByHeight",
    "params": {
        "height": 1000,
        "include_txs": true
    }
}

// Request for latest block
{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "getBlockByHeight",
    "params": {
        "height": -1,
        "include_txs": true
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "header": {
            "version": 1,              // u8, Protocol version number (0-255)
            "height": "1000",          // String: u64 block height
            "previous_hash": "7d31e39a6318d92fd2f3c1032bd8118624edb15c5c3f78e7865f102842d0843c",
            "timestamp": 1650000000,   // Number: Unix timestamp in milliseconds
            "hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
            "state_hash": "9a51e39c85f7d2f3c1032bd8118624edb15c5c3f78e7865f102842d0843c1234",
            "validator": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
            "transactions_root": "aa21e39d96f8e4c2bd8118624edb15c5c3f78e7865f102842d0843c12345678",
            "gas_limit": "1000000",    // String: u64 gas limit
            "seed": "ab11e39e07f9d5c3bd8118624edb15c5c3f78e7865f102842d0843c12345678",
            "sequence": 1              // Number: consensus sequence number
        },
        "status": {
            "type": "Final",          // String: "Final" or "Provisional"
            "timestamp": 1650000100,  // Number: Unix timestamp in milliseconds
            "consensus_round": 3      // Number: consensus round number
        },
        "transactions_count": 2,      // Number: count of transactions
        "block_reward": "1000000000", // String: u64 block reward
        "total_fees": "50000",       // String: u64 total fees
        "total_gas_spent": "46000"   // String: u64 total gas spent
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/graphql/block.rs`
- **Method**: 
```rust
async fn block_by_height(ctx: &Context<'_>, height: f64) -> OptResult<Block>
```

### getLatestBlock

Returns information about the most recent block.

#### Parameters

[LatestBlocksRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| include_txs | boolean | no | If true, includes transaction details. Defaults to false |

#### Returns

Returns a [Block](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32603 | Internal error | Database or internal error |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getLatestBlock",
    "params": {
        "include_txs": true
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "header": {
            "version": 1,              // u8, Protocol version number (0-255)
            "height": "1050",          // String: u64 block height
            "previous_hash": "7d31e39a6318d92fd2f3c1032bd8118624edb15c5c3f78e7865f102842d0843c",
            "timestamp": 1650001000,   // Number: Unix timestamp in milliseconds
            "hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
            "state_hash": "9a51e39c85f7d2f3c1032bd8118624edb15c5c3f78e7865f102842d0843c1234",
            "validator": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
            "transactions_root": "aa21e39d96f8e4c2bd8118624edb15c5c3f78e7865f102842d0843c12345678",
            "gas_limit": "1000000",    // String: u64 gas limit
            "seed": "ab11e39e07f9d5c3bd8118624edb15c5c3f78e7865f102842d0843c12345678",
            "sequence": 1              // Number: consensus sequence number
        },
        "status": {
            "type": "Final",          // String: "Final" or "Provisional"
            "timestamp": 1650001100,  // Number: Unix timestamp in milliseconds
            "consensus_round": 3      // Number: consensus round number
        },
        "transactions_count": 1,      // Number: count of transactions
        "block_reward": "1000000000", // String: u64 block reward
        "total_fees": "25000",       // String: u64 total fees
        "total_gas_spent": "21000"   // String: u64 total gas spent
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/graphql/block.rs`
- **Method**: 
```rust
async fn last_block(ctx: &Context<'_>) -> FieldResult<Block>
```

### getBlockRange

Returns a sequence of blocks within the specified height range.

#### Parameters

[BlockRangeRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| start_height | number | yes | Starting block height |
| end_height | number | yes | Ending block height (inclusive) |
| include_txs | boolean | no | If true, includes transaction details. Defaults to false |

#### Returns

Returns an array of [Block](#response-types) objects.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | start_height > end_height |
| -32602 | Invalid params | start_height is negative |
| -32603 | Internal error | Database or internal error |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getBlockRange",
    "params": {
        "start_height": 1000,
        "end_height": 1002,
        "include_txs": true
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": [
        {
            "header": {
                "version": 1,              // u8, Protocol version number (0-255)
                "height": "1000",          // String: u64 block height
                "previous_hash": "7d31e39a6318d92fd2f3c1032bd8118624edb15c5c3f78e7865f102842d0843c",
                "timestamp": 1650000000,   // Number: Unix timestamp in milliseconds
                "hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
                "state_hash": "9a51e39c85f7d2f3c1032bd8118624edb15c5c3f78e7865f102842d0843c1234",
                "validator": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
                "transactions_root": "aa21e39d96f8e4c2bd8118624edb15c5c3f78e7865f102842d0843c12345678",
                "gas_limit": "1000000",    // String: u64 gas limit
                "seed": "ab11e39e07f9d5c3bd8118624edb15c5c3f78e7865f102842d0843c12345678",
                "sequence": 1              // Number: consensus sequence number
            },
            "status": {
                "type": "Final",          // String: "Final" or "Provisional"
                "timestamp": 1650000100,  // Number: Unix timestamp in milliseconds
                "consensus_round": 3      // Number: consensus round number
            },
            "transactions_count": 2,      // Number: count of transactions
            "block_reward": "1000000000", // String: u64 block reward
            "total_fees": "50000",       // String: u64 total fees
            "total_gas_spent": "46000"   // String: u64 total gas spent
        }
        // ... Additional blocks 1001 and 1002 would follow with the same structure
    ]
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/graphql/block.rs`
- **Method**: 
```rust
async fn blocks_range(ctx: &Context<'_>, from: u64, to: u64) -> FieldResult<Vec<Block>>
```

### getLatestBlocks

Returns the specified number of most recent blocks.

#### Parameters

[LatestBlocksRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| count | number | yes | Number of latest blocks to return |
| include_txs | boolean | no | If true, includes transaction details. Defaults to false |

#### Returns

Returns an array of [Block](#response-types) objects, ordered from newest to oldest.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | count <= 0 |
| -32603 | Internal error | Database or internal error |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getLatestBlocks",
    "params": {
        "count": 2,
        "include_txs": true
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": [
        {
            "header": {
                "version": 1,              // u8, Protocol version number (0-255)
                "height": "1002",          // String: u64 block height
                "previous_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
                "timestamp": 1650000200,   // Number: Unix timestamp in milliseconds
                "hash": "9f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624b",
                "state_hash": "aa51e39c85f7d2f3c1032bd8118624edb15c5c3f78e7865f102842d0843c1235",
                "validator": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
                "transactions_root": "ba21e39d96f8e4c2bd8118624edb15c5c3f78e7865f102842d0843c12345679",
                "gas_limit": "1000000",    // String: u64 gas limit
                "seed": "bb11e39e07f9d5c3bd8118624edb15c5c3f78e7865f102842d0843c12345679",
                "sequence": 1              // Number: consensus sequence number
            },
            "status": {
                "type": "Final",          // String: "Final" or "Provisional"
                "timestamp": 1650000300,  // Number: Unix timestamp in milliseconds
                "consensus_round": 3      // Number: consensus round number
            },
            "transactions_count": 1,      // Number: count of transactions
            "block_reward": "1000000000", // String: u64 block reward
            "total_fees": "25000",       // String: u64 total fees
            "total_gas_spent": "21000"   // String: u64 total gas spent
        },
        {
            "header": {
                "version": 1,              // u8, Protocol version number (0-255)
                "height": "1001",          // String: u64 block height
                "previous_hash": "7d31e39a6318d92fd2f3c1032bd8118624edb15c5c3f78e7865f102842d0843c",
                "timestamp": 1650000100,   // Number: Unix timestamp in milliseconds
                "hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
                "state_hash": "9a51e39c85f7d2f3c1032bd8118624edb15c5c3f78e7865f102842d0843c1234",
                "validator": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
                "transactions_root": "aa21e39d96f8e4c2bd8118624edb15c5c3f78e7865f102842d0843c12345678",
                "gas_limit": "1000000",    // String: u64 gas limit
                "seed": "ab11e39e07f9d5c3bd8118624edb15c5c3f78e7865f102842d0843c12345678",
                "sequence": 1              // Number: consensus sequence number
            },
            "status": {
                "type": "Final",          // String: "Final" or "Provisional"
                "timestamp": 1650000200,  // Number: Unix timestamp in milliseconds
                "consensus_round": 3      // Number: consensus round number
            },
            "transactions_count": 2,      // Number: count of transactions
            "block_reward": "1000000000", // String: u64 block reward
            "total_fees": "50000",       // String: u64 total fees
            "total_gas_spent": "46000"   // String: u64 total gas spent
        }
    ]
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/graphql/block.rs`
- **Method**: 
```rust
async fn last_blocks(ctx: &Context<'_>, count: u64) -> FieldResult<Vec<Block>>
```

### getBlocksCount

Returns the total number of blocks in the blockchain.

#### Parameters

[BlocksCountRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| finalized_only | boolean | no | If true, returns only finalized blocks count. Defaults to false |

#### Returns

Returns a [BlocksCountResponse](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32603 | Internal error | Database or internal error |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getBlocksCount",
    "params": {
        "finalized_only": false
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "total": "1050",         // String: Total number of blocks
        "finalized": "1000"      // String: Number of finalized blocks
    }
}
```

#### Implementation
- **Source**: This would use the block height information already available in the node
- The implementation would need to query the latest height and the latest finalized height

### getBlockPair

Returns both the latest block and the latest finalized block.

#### Parameters

[BlockPairRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| include_txs | boolean | no | If true, includes transaction details. Defaults to false |

#### Returns

Returns a [BlockPairResponse](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32603 | Internal error | Database or internal error |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getBlockPair",
    "params": {
        "include_txs": false
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "latest": {
            "header": {
                "version": 1,
                "height": "1050",
                "previous_hash": "9f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624b",
                "timestamp": 1650002000,
                "hash": "af42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624c",
                "state_hash": "ba51e39c85f7d2f3c1032bd8118624edb15c5c3f78e7865f102842d0843c1236",
                "validator": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
                "transactions_root": "ca21e39d96f8e4c2bd8118624edb15c5c3f78e7865f102842d0843c1234567a",
                "gas_limit": "1000000",
                "seed": "cb11e39e07f9d5c3bd8118624edb15c5c3f78e7865f102842d0843c1234567a",
                "sequence": 1
            },
            "status": {
                "type": "Provisional",
                "timestamp": 1650002100,
                "consensus_round": 1
            },
            "transactions_count": 1,
            "block_reward": "1000000000",
            "total_fees": "25000",
            "total_gas_spent": "21000"
        },
        "finalized": {
            "header": {
                "version": 1,
                "height": "1000",
                "previous_hash": "7d31e39a6318d92fd2f3c1032bd8118624edb15c5c3f78e7865f102842d0843c",
                "timestamp": 1650000000,
                "hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
                "state_hash": "9a51e39c85f7d2f3c1032bd8118624edb15c5c3f78e7865f102842d0843c1234",
                "validator": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
                "transactions_root": "aa21e39d96f8e4c2bd8118624edb15c5c3f78e7865f102842d0843c12345678",
                "gas_limit": "1000000",
                "seed": "ab11e39e07f9d5c3bd8118624edb15c5c3f78e7865f102842d0843c12345678",
                "sequence": 1
            },
            "status": {
                "type": "Final",
                "timestamp": 1650000100,
                "consensus_round": 3
            },
            "transactions_count": 2,
            "block_reward": "1000000000",
            "total_fees": "50000",
            "total_gas_spent": "46000"
        }
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/graphql/block.rs`
- **Method**: 
```rust
async fn last_block_pair(&self, ctx: &Context<'_>) -> FieldResult<BlockPair>
```

### getBlockStatus

Returns the finalization status of a block identified by its hash.

#### Parameters

[BlockStatusRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| block_hash | string | yes | The block hash as a hex-encoded 32-byte string |

#### Returns

Returns a [BlockStatus](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid hash format (not 64 hex chars) |
| -32603 | Internal error | Database or internal error |
| -32000 | Block not found | Block with specified hash doesn't exist |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getBlockStatus",
    "params": {
        "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
    }
}

// Response for finalized block
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "type": "Final",          // String: "Final" or "Provisional"
        "timestamp": 1650000100,  // Number: Unix timestamp in milliseconds
        "consensus_round": 3      // Number: consensus round number
    }
}

// Response for non-finalized block
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "type": "Provisional",    // String: "Final" or "Provisional"
        "timestamp": 1650000100,  // Number: Unix timestamp in milliseconds
        "consensus_round": 3      // Number: consensus round number
    }
}
```

#### Implementation
- **Source**: `node/src/archive/sqlite.rs`
- **Method**: 
```rust
pub async fn match_finalized_block_height_hash(&self, block_height: i64, hex_block_hash: &str) -> Result<bool>
```

### getBlocksWithPendingStatus

Returns blocks that have been accepted but not yet finalized.

#### Parameters

[BlocksWithPendingStatusRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| limit | number | no | Maximum number of blocks to return (default: 10) |
| offset | number | no | Number of blocks to skip (default: 0) |

#### Returns

Returns a [BlocksWithPendingStatusResponse](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid pagination parameters |
| -32603 | Internal error | Database or internal error |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getBlocksWithPendingStatus",
    "params": {
        "limit": 2,
        "offset": 0
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "blocks": [
            {
                "header": {
                    "version": 1,
                    "height": "1050",
                    "previous_hash": "9f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624b",
                    "timestamp": 1650002000,
                    "hash": "af42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624c",
                    "state_hash": "ba51e39c85f7d2f3c1032bd8118624edb15c5c3f78e7865f102842d0843c1236",
                    "validator": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
                    "transactions_root": "ca21e39d96f8e4c2bd8118624edb15c5c3f78e7865f102842d0843c1234567a",
                    "gas_limit": "1000000",
                    "seed": "cb11e39e07f9d5c3bd8118624edb15c5c3f78e7865f102842d0843c1234567a",
                    "sequence": 1
                },
                "status": {
                    "type": "Provisional",
                    "timestamp": 1650002100,
                    "consensus_round": 1
                },
                "transactions_count": 1,
                "block_reward": "1000000000",
                "total_fees": "25000",
                "total_gas_spent": "21000"
            },
            {
                "header": {
                    "version": 1,
                    "height": "1049",
                    "previous_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
                    "timestamp": 1650001900,
                    "hash": "9f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624b",
                    "state_hash": "aa51e39c85f7d2f3c1032bd8118624edb15c5c3f78e7865f102842d0843c1235",
                    "validator": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
                    "transactions_root": "ba21e39d96f8e4c2bd8118624edb15c5c3f78e7865f102842d0843c12345679",
                    "gas_limit": "1000000",
                    "seed": "bb11e39e07f9d5c3bd8118624edb15c5c3f78e7865f102842d0843c12345679",
                    "sequence": 1
                },
                "status": {
                    "type": "Provisional",
                    "timestamp": 1650002000,
                    "consensus_round": 2
                },
                "transactions_count": 1,
                "block_reward": "1000000000",
                "total_fees": "25000",
                "total_gas_spent": "21000"
            }
        ],
        "total": 50
    }
}
```

#### Implementation
- **Source**: Would use block labeling information to filter non-finalized blocks
- Similar to fetching blocks but with a filter for Provisional status

### getBlockEventsByHash

Returns events emitted during block execution for a block identified by its hash.

#### Parameters

[BlockByHashRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| block_hash | string | yes | The block hash as a hex-encoded 32-byte string |

#### Returns

Returns an array of [BlockEvent](#response-types) objects.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid hash format (not 64 hex chars) |
| -32603 | Internal error | Database or internal error |
| -32000 | Block not found | Block with specified hash doesn't exist |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getBlockEventsByHash",
    "params": {
        "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": [
        {
            "target": "0200000000000000000000000000000000000000000000000000000000000000",     // 32-byte contract address as hex string
            "topic": "moonlight",   // Event topic name
            "data": "7b2273656e646572223a22...",  // Event data as hex string
            "origin": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"      // 32-byte transaction hash as hex string
        },
        {
            "target": "0200000000000000000000000000000000000000000000000000000000000000",     // 32-byte contract address as hex string
            "topic": "deposit",     // Event topic name
            "data": "7b227265636569766572223a22...",  // Event data as hex string
            "origin": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"      // 32-byte transaction hash as hex string
        }
    ]
}
```

#### Implementation
- **Source**: `node/src/archive/sqlite.rs`
- **Method**: 
```rust
pub async fn fetch_json_events_by_hash(&self, hex_block_hash: &str) -> Result<String>
```

### getBlockEventsByHeight

Returns events emitted during block execution for a block at the specified height.

#### Parameters

[BlockByHeightRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| height | number | yes | Block height to query. Non-negative values query the specific height, any negative value returns events from the most recently accepted block |

#### Returns

Returns an array of [BlockEvent](#response-types) objects.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32603 | Internal error | Database or internal error |
| -32000 | Block not found | Block at specified height doesn't exist |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getBlockEventsByHeight",
    "params": {
        "height": 1000
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": [
        {
            "target": "0200000000000000000000000000000000000000000000000000000000000000",     // 32-byte contract address as hex string
            "topic": "moonlight",   // Event topic name
            "data": "7b2273656e646572223a22...",  // Event data as hex string
            "origin": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"      // 32-byte transaction hash as hex string
        },
        {
            "target": "0200000000000000000000000000000000000000000000000000000000000000",     // 32-byte contract address as hex string
            "topic": "deposit",     // Event topic name
            "data": "7b227265636569766572223a22...",  // Event data as hex string
            "origin": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"      // 32-byte transaction hash as hex string
        }
    ]
}
```

#### Implementation
- **Source**: `node/src/archive/sqlite.rs`
- **Method**: 
```rust
pub async fn fetch_json_events_by_height(&self, block_height: i64) -> Result<String>
```

### getLatestBlockEvents

Returns events emitted during the execution of the latest block.

#### Parameters

None

#### Returns

Returns an array of [BlockEvent](#response-types) objects.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32603 | Internal error | Database or internal error |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getLatestBlockEvents"
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": [
        {
            "target": "0200000000000000000000000000000000000000000000000000000000000000",     // 32-byte contract address as hex string
            "topic": "moonlight",   // Event topic name
            "data": "7b2273656e646572223a22...",  // Event data as hex string
            "origin": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"      // 32-byte transaction hash as hex string
        },
        {
            "target": "0200000000000000000000000000000000000000000000000000000000000000",     // 32-byte contract address as hex string
            "topic": "deposit",     // Event topic name
            "data": "7b227265636569766572223a22...",  // Event data as hex string
            "origin": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"      // 32-byte transaction hash as hex string
        }
    ]
}
```

#### Implementation
- **Source**: `node/src/archive/sqlite.rs`
- **Method**: 
```rust
pub async fn fetch_json_last_events(&self) -> Result<String>
```

### getBlockTransactionsByHash

Returns all transactions from a block identified by its hash.

#### Parameters

[BlockTransactionsByHashRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| block_hash | string | yes | The block hash as a hex-encoded 32-byte string |
| contract_id | string | no | Optional 32-byte contract ID as hex string to filter transactions |

#### Returns

Returns an array of [TransactionResponse](#response-types) objects.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid hash format (not 64 hex chars) |
| -32602 | Invalid params | Invalid contract ID format (if provided) |
| -32603 | Internal error | Database or internal error |
| -32000 | Block not found | Block with specified hash doesn't exist |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getBlockTransactionsByHash",
    "params": {
        "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
        "contract_id": "0200000000000000000000000000000000000000000000000000000000000000"  // Optional
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": [
        {
            "hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",    // 32-byte transaction hash as hex string
            "version": 1,                // u8, Protocol version number (0-255)
            "type": "Moonlight",         // Transaction type: "Phoenix" or "Moonlight"
            "gas_spent": "21000",        // String: u64 gas spent
            "block_height": "1000",      // String: u64 block height
            "transaction_data": {
                "sender": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",      // Base58-encoded BLS public key
                "receiver": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZe",    // Base58-encoded BLS public key
                "value": "1000000000",   // String: u64 amount in atomic units
                "nonce": "42"            // String: u64 nonce
            }
        },
        {
            "hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624b",    // 32-byte transaction hash as hex string
            "version": 1,                // u8, Protocol version number (0-255)
            "type": "Phoenix",           // Transaction type: "Phoenix" or "Moonlight"
            "gas_spent": "25000",        // String: u64 gas spent
            "block_height": "1000",      // String: u64 block height
            "transaction_data": {
                "nullifiers": [
                    "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624c",    // 32-byte nullifier as hex string
                    "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624d"     // 32-byte nullifier as hex string
                ],
                "outputs": [
                    "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624e",    // 32-byte output as hex string
                    "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624f"     // 32-byte output as hex string
                ]
            }
        }
    ]
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/graphql/block.rs`
- **Method**: 
```rust
async fn block_txs(ctx: &Context<'_>, last: Option<u64>, range: Option<[u64; 2]>, contract: Option<String>) -> FieldResult<Vec<SpentTransaction>>
```

### getBlockTransactionRangeByHash

Returns a range of transactions from a block identified by its hash.

#### Parameters

[BlockTransactionRangeByHashRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| block_hash | string | yes | The block hash as a hex-encoded 32-byte string |
| start_index | number | yes | Starting transaction index |
| end_index | number | yes | Ending transaction index (inclusive) |
| contract_id | string | no | Optional 32-byte contract ID as hex string to filter transactions |

#### Returns

Returns an array of [TransactionResponse](#response-types) objects.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid hash format (not 64 hex chars) |
| -32602 | Invalid params | Invalid contract ID format (if provided) |
| -32602 | Invalid params | start_index > end_index |
| -32602 | Invalid params | Invalid index values (negative) |
| -32603 | Internal error | Database or internal error |
| -32000 | Block not found | Block with specified hash doesn't exist |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getBlockTransactionRangeByHash",
    "params": {
        "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
        "start_index": 0,
        "end_index": 1,
        "contract_id": "0200000000000000000000000000000000000000000000000000000000000000"  // Optional
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": [
        {
            "hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",    // 32-byte transaction hash as hex string
            "version": 1,                // u8, Protocol version number (0-255)
            "type": "Moonlight",         // Transaction type: "Phoenix" or "Moonlight"
            "gas_spent": "21000",        // String: u64 gas spent
            "block_height": "1000",      // String: u64 block height
            "transaction_data": {
                "sender": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",      // Base58-encoded BLS public key
                "receiver": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZe",    // Base58-encoded BLS public key
                "value": "1000000000",   // String: u64 amount in atomic units
                "nonce": "42"            // String: u64 nonce
            }
        },
        {
            "hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624b",    // 32-byte transaction hash as hex string
            "version": 1,                // u8, Protocol version number (0-255)
            "type": "Phoenix",           // Transaction type: "Phoenix" or "Moonlight"
            "gas_spent": "25000",        // String: u64 gas spent
            "block_height": "1000",      // String: u64 block height
            "transaction_data": {
                "nullifiers": [
                    "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624c",    // 32-byte nullifier as hex string
                    "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624d"     // 32-byte nullifier as hex string
                ],
                "outputs": [
                    "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624e",    // 32-byte output as hex string
                    "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624f"     // 32-byte output as hex string
                ]
            }
        }
    ]
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/graphql/block.rs`
- **Method**: 
```rust
async fn block_txs(ctx: &Context<'_>, last: Option<u64>, range: Option<[u64; 2]>, contract: Option<String>) -> FieldResult<Vec<SpentTransaction>>
```

### getLastBlockTransactionsByHash

Returns the specified number of most recent transactions from a block identified by its hash.

#### Parameters

[LastBlockTransactionsByHashRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| block_hash | string | yes | The block hash as a hex-encoded 32-byte string |
| count | number | yes | Number of transactions to return |
| contract_id | string | no | Optional 32-byte contract ID as hex string to filter transactions |

#### Returns

Returns an array of [TransactionResponse](#response-types) objects, ordered from newest to oldest.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid hash format (not 64 hex chars) |
| -32602 | Invalid params | Invalid contract ID format (if provided) |
| -32602 | Invalid params | count <= 0 |
| -32603 | Internal error | Database or internal error |
| -32000 | Block not found | Block with specified hash doesn't exist |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getLastBlockTransactionsByHash",
    "params": {
        "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
        "count": 2,
        "contract_id": "0200000000000000000000000000000000000000000000000000000000000000"  // Optional
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": [
        {
            "hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624b",    // 32-byte transaction hash as hex string
            "version": 1,                // u8, Protocol version number (0-255)
            "type": "Phoenix",           // Transaction type: "Phoenix" or "Moonlight"
            "gas_spent": "25000",        // String: u64 gas spent
            "block_height": "1000",      // String: u64 block height
            "transaction_data": {
                "nullifiers": [
                    "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624c",    // 32-byte nullifier as hex string
                    "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624d"     // 32-byte nullifier as hex string
                ],
                "outputs": [
                    "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624e",    // 32-byte output as hex string
                    "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624f"     // 32-byte output as hex string
                ]
            }
        },
        {
            "hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",    // 32-byte transaction hash as hex string
            "version": 1,                // u8, Protocol version number (0-255)
            "type": "Moonlight",         // Transaction type: "Phoenix" or "Moonlight"
            "gas_spent": "21000",        // String: u64 gas spent
            "block_height": "1000",      // String: u64 block height
            "transaction_data": {
                "sender": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",      // Base58-encoded BLS public key
                "receiver": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZe",    // Base58-encoded BLS public key
                "value": "1000000000",   // String: u64 amount in atomic units
                "nonce": "42"            // String: u64 nonce
            }
        }
    ]
}
```

Note: The response follows the same structure as previous transaction methods but returns the most recent transactions from the block in reverse chronological order.

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/graphql/block.rs`
- **Method**: 
```rust
async fn block_txs(ctx: &Context<'_>, last: Option<u64>, range: Option<[u64; 2]>, contract: Option<String>) -> FieldResult<Vec<SpentTransaction>>
```

### getBlockTransactionsByHeight

Returns all transactions from a block at the specified height.

#### Parameters

[BlockTransactionsByHeightRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| height | number | yes | Block height to query. Non-negative values query the specific height, any negative value returns transactions from the most recently accepted block |
| contract_id | string | no | Optional 32-byte contract ID as hex string to filter transactions |

#### Returns

Returns an array of [TransactionResponse](#response-types) objects.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid contract ID format (if provided) |
| -32603 | Internal error | Database or internal error |
| -32000 | Block not found | Block at specified height doesn't exist |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getBlockTransactionsByHeight",
    "params": {
        "height": 1000,
        "contract_id": "0200000000000000000000000000000000000000000000000000000000000000"  // Optional
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": [
        {
            "hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",    // 32-byte transaction hash as hex string
            "version": 1,                // u8, Protocol version number (0-255)
            "type": "Moonlight",         // Transaction type: "Phoenix" or "Moonlight"
            "gas_spent": "21000",        // String: u64 gas spent
            "block_height": "1000",      // String: u64 block height
            "transaction_data": {
                "sender": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",      // Base58-encoded BLS public key
                "receiver": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZe",    // Base58-encoded BLS public key
                "value": "1000000000",   // String: u64 amount in atomic units
                "nonce": "42"            // String: u64 nonce
            }
        },
        {
            "hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624b",    // 32-byte transaction hash as hex string
            "version": 1,                // u8, Protocol version number (0-255)
            "type": "Phoenix",           // Transaction type: "Phoenix" or "Moonlight"
            "gas_spent": "25000",        // String: u64 gas spent
            "block_height": "1000",      // String: u64 block height
            "transaction_data": {
                "nullifiers": [
                    "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624c",    // 32-byte nullifier as hex string
                    "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624d"     // 32-byte nullifier as hex string
                ],
                "outputs": [
                    "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624e",    // 32-byte output as hex string
                    "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624f"     // 32-byte output as hex string
                ]
            }
        }
    ]
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/graphql/block.rs`
- **Method**: 
```rust
async fn block_txs(ctx: &Context<'_>, last: Option<u64>, range: Option<[u64; 2]>, contract: Option<String>) -> FieldResult<Vec<SpentTransaction>>
```

### getBlockTransactionRangeByHeight

Returns a range of transactions from a block at the specified height.

#### Parameters

[BlockTransactionRangeByHeightRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| height | number | yes | Block height to query. Non-negative values query the specific height, any negative value returns transactions from the most recently accepted block |
| start_index | number | yes | Starting transaction index |
| end_index | number | yes | Ending transaction index (inclusive) |
| contract_id | string | no | Optional 32-byte contract ID as hex string to filter transactions |

#### Returns

Returns an array of [TransactionResponse](#response-types) objects.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid contract ID format (if provided) |
| -32602 | Invalid params | start_index > end_index |
| -32602 | Invalid params | Invalid index values (negative) |
| -32603 | Internal error | Database or internal error |
| -32000 | Block not found | Block at specified height doesn't exist |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getBlockTransactionRangeByHeight",
    "params": {
        "height": 1000,
        "start_index": 0,
        "end_index": 1,
        "contract_id": "0200000000000000000000000000000000000000000000000000000000000000"  // Optional
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": [
        {
            "hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",    // 32-byte transaction hash as hex string
            "version": 1,                // u8, Protocol version number (0-255)
            "type": "Moonlight",         // Transaction type: "Phoenix" or "Moonlight"
            "gas_spent": "21000",        // String: u64 gas spent
            "block_height": "1000",      // String: u64 block height
            "transaction_data": {
                "sender": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",      // Base58-encoded BLS public key
                "receiver": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZe",    // Base58-encoded BLS public key
                "value": "1000000000",   // String: u64 amount in atomic units
                "nonce": "42"            // String: u64 nonce
            }
        },
        {
            "hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624b",    // 32-byte transaction hash as hex string
            "version": 1,                // u8, Protocol version number (0-255)
            "type": "Phoenix",           // Transaction type: "Phoenix" or "Moonlight"
            "gas_spent": "25000",        // String: u64 gas spent
            "block_height": "1000",      // String: u64 block height
            "transaction_data": {
                "nullifiers": [
                    "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624c",    // 32-byte nullifier as hex string
                    "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624d"     // 32-byte nullifier as hex string
                ],
                "outputs": [
                    "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624e",    // 32-byte output as hex string
                    "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624f"     // 32-byte output as hex string
                ]
            }
        }
    ]
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/graphql/block.rs`
- **Method**: 
```rust
async fn block_txs(ctx: &Context<'_>, last: Option<u64>, range: Option<[u64; 2]>, contract: Option<String>) -> FieldResult<Vec<SpentTransaction>>
```

### getLastBlockTransactionsByHeight

Returns the specified number of most recent transactions from a block at the specified height.

#### Parameters

[LastBlockTransactionsByHeightRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| height | number | yes | Block height to query. Non-negative values query the specific height, any negative value returns transactions from the most recently accepted block |
| count | number | yes | Number of transactions to return |
| contract_id | string | no | Optional 32-byte contract ID as hex string to filter transactions |

#### Returns

Returns an array of [TransactionResponse](#response-types) objects, ordered from newest to oldest.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid contract ID format (if provided) |
| -32602 | Invalid params | count <= 0 |
| -32603 | Internal error | Database or internal error |
| -32000 | Block not found | Block at specified height doesn't exist |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getLastBlockTransactionsByHeight",
    "params": {
        "height": 1000,
        "count": 2,
        "contract_id": "0200000000000000000000000000000000000000000000000000000000000000"  // Optional
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": [
        {
            "hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624b",    // 32-byte transaction hash as hex string
            "version": 1,                // u8, Protocol version number (0-255)
            "type": "Phoenix",           // Transaction type: "Phoenix" or "Moonlight"
            "gas_spent": "25000",        // String: u64 gas spent
            "block_height": "1000",      // String: u64 block height
            "transaction_data": {
                "nullifiers": [
                    "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624c",    // 32-byte nullifier as hex string
                    "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624d"     // 32-byte nullifier as hex string
                ],
                "outputs": [
                    "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624e",    // 32-byte output as hex string
                    "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624f"     // 32-byte output as hex string
                ]
            }
        },
        {
            "hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",    // 32-byte transaction hash as hex string
            "version": 1,                // u8, Protocol version number (0-255)
            "type": "Moonlight",         // Transaction type: "Phoenix" or "Moonlight"
            "gas_spent": "21000",        // String: u64 gas spent
            "block_height": "1000",      // String: u64 block height
            "transaction_data": {
                "sender": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",      // Base58-encoded BLS public key
                "receiver": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZe",    // Base58-encoded BLS public key
                "value": "1000000000",   // String: u64 amount in atomic units
                "nonce": "42"            // String: u64 nonce
            }
        }
    ]
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/graphql/block.rs`
- **Method**: 
```rust
async fn block_txs(ctx: &Context<'_>, last: Option<u64>, range: Option<[u64; 2]>, contract: Option<String>) -> FieldResult<Vec<SpentTransaction>>
```

### getNextBlockWithPhoenixTransaction

Returns the height of the next block containing a Phoenix transaction after the specified height.

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| from_height | number | yes | Starting block height to search from |

#### Returns

Returns the block height as a string, or null if no Phoenix transaction is found.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32603 | Internal error | Database or internal error |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getNextBlockWithPhoenixTransaction",
    "params": {
        "from_height": 1000
    }
}

// Response when found
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": "1002"     // String: u64 block height
}

// Response when not found
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": null
}
```

#### Implementation
- **Source**: `node/src/archive/sqlite.rs`
- **Method**: 
```rust
pub async fn next_phoenix(&self, block_height: i64) -> Result<Option<u64>>
```

### getGasPrice

Returns gas price statistics from mempool transactions to help users set appropriate gas prices for new transactions.

#### Parameters

[GasPriceRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| max_transactions | number | no | Maximum number of transactions to analyze. If not specified, all available transactions will be analyzed |

#### Returns

Returns a [GasPriceStats](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | max_transactions < 0 |
| -32603 | Internal error | Database or internal error |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getGasPrice",
    "params": {
        "max_transactions": 1000
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "average": "1000000000",    // String: u64, ceiling rounded average gas price
        "maximum": "2000000000",    // String: u64, highest gas price
        "median": "1100000000",     // String: u64, median gas price
        "minimum": "800000000"      // String: u64, lowest gas price
    }
}

// Response when mempool is empty
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "average": "1",    // Default to 1 when no transactions available
        "maximum": "1",
        "median": "1",
        "minimum": "1"
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain.rs`
- **Method**: 
```rust
async fn get_gas_price(&self, max_transactions: usize) -> anyhow::Result<ResponseData>
```

Note: When the mempool is empty, all gas price values default to "1" to ensure a minimum viable gas price is always available.

## Implementation Notes

### Block Query Processing
1. Block Resolution:
   - Handle negative height values (latest block queries)
   - Consider caching latest block data
   - Implement efficient block lookup by hash

2. Response Formatting:
   - Format block status consistently ("Final"/"Provisional")
   - Handle optional transaction inclusion
   - Map Rusk block types to API response types

3. Range Queries:
   - Implement pagination for large ranges
   - Cache frequently requested ranges
   - Handle partial range results

4. Event Queries:
   - Format event data consistently
   - Implement efficient contract filtering
   - Preserve event ordering
