# Block Methods

## Table of Contents

- [Types](#types)
  - [Type Conventions](#type-conventions)
  - [Request Types](#request-types)
  - [Response Types](#response-types)
- [Methods](#methods)
  - [Get Blocks Queries](#get-blocks-queries)
    - [getBlockByHash](#getblockbyhash)
    - [getBlockByHeight](#getblockbyheight)
    - [getLatestBlock](#getlatestblock)
    - [getBlockRange](#getblockrange)
    - [getLatestBlocks](#getlatestblocks)
    - [getBlocksCount](#getblockscount)
    - [getBlockPair](#getblockpair)
  - [Get Block Status](#get-block-status)
    - [getBlockStatus](#getblockstatus)
  - [Get Block Events](#get-block-events)
    - [getBlockEventsByHash](#getblockeventsbyhash)
    - [getBlockEventsByHeight](#getblockeventsbyheight)
    - [getLatestBlockEvents](#getlatestblockevents)
  - [Get Block Transactions](#get-block-transactions)
    - [getBlockTransactionsByHash](#getblocktransactionsbyhash)
    - [getBlockTransactionRangeByHash](#getblocktransactionrangebyhash)
    - [getLastBlockTransactionsByHash](#getlastblocktransactionsbyhash)
    - [getBlockTransactionsByHeight](#getblocktransactionsbyheight)
    - [getBlockTransactionRangeByHeight](#getblocktransactionrangebyheight)
    - [getLastBlockTransactionsByHeight](#getlastblocktransactionsbyheight)
  - [Specialized Methods](#specialized-methods)
    - [getNextBlockWithPhoenixTransaction](#getnextblockwithphoenixtransaction)
  - [Get Gas Price](#get-gas-price)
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

type BlockStatus = "Final" | "Provisional"  // Block status type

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
}

type BlockPairResponse = {
    latest: Block,           // Latest block
    finalized: Block         // Latest finalized block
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

### Get Blocks Queries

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
        "status": "Final",                // String: "Final" or "Provisional",
        "transactions_count": 2,          // Number: simple count
        "block_reward": "1000000000",    // String: u64 reward
        "total_fees": "50000",           // String: u64 fees
        "total_gas_spent": "46000"       // String: u64 gas
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/graphql/block.rs`
- **Primary Method**:
  ```rust
  async fn block_by_hash(ctx: &Context<'_>, hash: String) -> OptResult<Block>
  ```
- **Process**:
  1. Decode the hex block hash
  2. Query the database for block with matching hash
  3. Transform the light block to API block format
  4. Fetch transactions if requested with `include_txs`
  5. Calculate reward, fees, and gas metrics
- **Related DB Methods**:
  ```rust
  DB::view(|t| t.light_block(&hash))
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
        "status": "Final",                // String: "Final" or "Provisional",
        "transactions_count": 2,      // Number: count of transactions
        "block_reward": "1000000000", // String: u64 block reward
        "total_fees": "50000",       // String: u64 total fees
        "total_gas_spent": "46000"   // String: u64 total gas spent
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/graphql/block.rs`
- **Primary Method**:
  ```rust
  async fn block_by_height(ctx: &Context<'_>, height: f64) -> OptResult<Block>
  ```
- **Process**:
  1. Handle negative height as request for latest block
  2. For non-negative height, get block hash at specified height
  3. Use block hash to retrieve full block data
  4. Transform the light block to API block format
  5. Fetch transactions if requested with `include_txs`
- **Related DB Methods**:
  ```rust
  DB::view(|t| t.block_hash_by_height(height as u64))
  DB::view(|t| t.light_block(&hash))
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
        "status": "Final",                // String: "Final" or "Provisional",
        "transactions_count": 1,      // Number: count of transactions
        "block_reward": "1000000000", // String: u64 block reward
        "total_fees": "25000",       // String: u64 total fees
        "total_gas_spent": "21000"   // String: u64 total gas spent
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/graphql/block.rs`
- **Primary Method**:
  ```rust
  async fn last_block(ctx: &Context<'_>) -> FieldResult<Block>
  ```
- **Process**:
  1. Retrieve the latest block hash from metadata
  2. Use hash to fetch the light block
  3. Transform to API block format
  4. Fetch transactions if requested with `include_txs`
- **Related DB Methods**:
  ```rust
  DB::view(|t| {
      let hash = t.op_read(MD_HASH_KEY)?;
      match hash {
          None => Ok(None),
          Some(hash) => t.light_block(&hash),
      }
  })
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
            "status": "Final",                // String: "Final" or "Provisional",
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
- **Primary Method**:
  ```rust
  async fn blocks_range(ctx: &Context<'_>, from: u64, to: u64) -> FieldResult<Vec<Block>>
  ```
- **Process**:
  1. Validate range parameters (from ≤ to)
  2. Get block hash for the highest height in range
  3. Follow prev_block_hash links to collect blocks in range
  4. Transform blocks to API format
  5. Fetch transactions if requested
  6. Return blocks in ascending height order
- **Related DB Methods**:
  ```rust
  DB::view(|t| t.block_hash_by_height(height))
  DB::view(|t| t.light_block(&hash))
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
            "status": "Final",                // String: "Final" or "Provisional",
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
            "status": "Final",                // String: "Final" or "Provisional",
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
- **Primary Method**:
  ```rust
  async fn last_blocks(ctx: &Context<'_>, count: u64) -> FieldResult<Vec<Block>>
  ```
- **Process**:
  1. Verify count is positive
  2. Get latest block first
  3. Follow prev_block_hash links to collect requested number of blocks
  4. Transform blocks to API format
  5. Fetch transactions if requested
  6. Return blocks in descending height order
- **Related Methods**:
  ```rust
  async fn last_block(ctx: &Context<'_>) -> FieldResult<Block>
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
    }
}
```

#### Implementation
- **Source**: Not directly present, would use latest block height
- **Primary Method**:
  ```rust
  async fn last_block(ctx: &Context<'_>) -> FieldResult<Block>
  ```
- **Process**:
  1. Get latest block
  2. Extract height value
  3. Return as total blocks count
- **Related DB Methods**:
  ```rust
  DB::view(|t| {
      let hash = t.op_read(MD_HASH_KEY)?;
      match hash {
          None => Ok(None),
          Some(hash) => t.light_block(&hash),
      }
  })
  ```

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
            "status": "Provisional",                // String: "Final" or "Provisional",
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
            "status": "Final",                // String: "Final" or "Provisional",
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
- **Primary Method**:
  ```rust
  async fn last_block_pair(&self, ctx: &Context<'_>) -> FieldResult<BlockPair>
  ```
- **Process**:
  1. Get latest block using `last_block`
  2. Scan backwards from tip to find latest finalized block
  3. Return both blocks in API format
- **Related Methods**:
  ```rust
  DB::view(|v| {
      for height in (0..=tip_height).rev() {
          if let Ok(Some((hash, Label::Final(_)))) = v.block_label_by_height(height) {
              return Ok((height, hash));
          }
      }
  })
  ```

### Get Block Status

### getBlockStatus

Returns the finalization status of a block identified by its hash.

#### Parameters

[BlockStatusRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| block_hash | string | yes | The block hash as a hex-encoded 32-byte string |

#### Returns

Returns an object with the [BlockStatus](#response-types) of the block.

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
        "status": "Final",          // String: "Final" or "Provisional"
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
- **Primary Method**:
  ```rust
  pub async fn match_finalized_block_height_hash(&self, block_height: i64, hex_block_hash: &str) -> Result<bool>
  ```
- **Process**:
  1. Decode the hex block hash
  2. Check if block exists
  3. Determine if block is finalized using block labels
  4. Return appropriate status
- **Related DB Methods**:
  ```rust
  DB::view(|v| v.block_label_by_height(height))
  ```

### Get Block Events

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
- **Primary Method**:
  ```rust
  pub async fn fetch_json_events_by_hash(&self, hex_block_hash: &str) -> Result<String>
  ```
- **Process**:
  1. Decode the hex block hash
  2. Query archive for events in the specified block
  3. Format events data with contract and transaction context
- **Related Archive Methods**:
  ```rust
  Archive::get_events_by_block_hash(block_hash)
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
- **Primary Method**:
  ```rust
  pub async fn fetch_json_events_by_height(&self, block_height: i64) -> Result<String>
  ```
- **Process**:
  1. Handle negative height as request for latest block
  2. Query archive for events in the specified block
  3. Format events data with contract and transaction context
- **Related Archive Methods**:
  ```rust
  Archive::get_events_by_block_height(block_height)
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
- **Primary Method**:
  ```rust
  pub async fn fetch_json_last_events(&self) -> Result<String>
  ```
- **Process**:
  1. Get the latest block height
  2. Query archive for events in the latest block
  3. Format events data with contract and transaction context
- **Related Archive Methods**:
  ```rust
  Archive::get_events_by_block_height(latest_height)
  ```

### Get Block Transactions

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
- **Primary Method**:
  ```rust
  async fn block_txs(ctx: &Context<'_>, last: Option<u64>, range: Option<[u64; 2]>, contract: Option<String>) -> FieldResult<Vec<SpentTransaction>>
  ```
- **Process**:
  1. Decode the hex block hash
  2. Get block by hash
  3. Extract transaction IDs from block
  4. Fetch full transaction data for each ID
  5. Filter by contract ID if specified
  6. Return formatted transaction list
- **Related DB Methods**:
  ```rust
  DB::view(|t| t.light_block(&hash))
  DB::view(|t| t.ledger_tx(&tx_id))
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
- **Primary Method**: 
  ```rust
  async fn block_txs(ctx: &Context<'_>, last: Option<u64>, range: Option<[u64; 2]>, contract: Option<String>) -> FieldResult<Vec<SpentTransaction>>
  ```
- **Process**:
  1. Decode the hex block hash
  2. Get block by hash
  3. Extract transaction IDs from block
  4. Apply range filtering (start_index to end_index)
  5. Fetch full transaction data for each ID in range
  6. Filter by contract ID if specified
  7. Return formatted transaction list
- **Related DB Methods**:
  ```rust
  DB::view(|t| t.light_block(&hash))
  DB::view(|t| t.ledger_tx(&tx_id))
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
- **Primary Method**:
  ```rust
  async fn block_txs(ctx: &Context<'_>, last: Option<u64>, range: Option<[u64; 2]>, contract: Option<String>) -> FieldResult<Vec<SpentTransaction>>
  ```
- **Process**:
  1. Decode the hex block hash
  2. Get block by hash
  3. Extract transaction IDs from block
  4. Take the last 'count' transactions
  5. Fetch full transaction data for each ID
  6. Filter by contract ID if specified
  7. Return formatted transaction list in reverse order
- **Related DB Methods**:
  ```rust
  DB::view(|t| t.light_block(&hash))
  DB::view(|t| t.ledger_tx(&tx_id))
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
- **Primary Method**:
  ```rust
  async fn block_txs(ctx: &Context<'_>, last: Option<u64>, range: Option<[u64; 2]>, contract: Option<String>) -> FieldResult<Vec<SpentTransaction>>
  ```
- **Process**:
  1. Handle negative height as request for latest block
  2. Get block hash at height
  3. Get block by hash
  4. Extract transaction IDs from block
  5. Fetch full transaction data for each ID
  6. Filter by contract ID if specified
  7. Return formatted transaction list
- **Related DB Methods**:
  ```rust
  DB::view(|t| t.block_hash_by_height(height))
  DB::view(|t| t.light_block(&hash))
  DB::view(|t| t.ledger_tx(&tx_id))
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
- **Primary Method**:
  ```rust
  async fn block_txs(ctx: &Context<'_>, last: Option<u64>, range: Option<[u64; 2]>, contract: Option<String>) -> FieldResult<Vec<SpentTransaction>>
  ```
- **Process**:
  1. Handle negative height as request for latest block
  2. Get block hash at height
  3. Get block by hash
  4. Extract transaction IDs from block
  5. Apply range filtering (start_index to end_index)
  6. Fetch full transaction data for each ID in range
  7. Filter by contract ID if specified
  8. Return formatted transaction list
- **Related DB Methods**:
  ```rust
  DB::view(|t| t.block_hash_by_height(height))
  DB::view(|t| t.light_block(&hash))
  DB::view(|t| t.ledger_tx(&tx_id))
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
- **Primary Method**:
  ```rust
  async fn block_txs(ctx: &Context<'_>, last: Option<u64>, range: Option<[u64; 2]>, contract: Option<String>) -> FieldResult<Vec<SpentTransaction>>
  ```
- **Process**:
  1. Handle negative height as request for latest block
  2. Get block hash at height
  3. Get block by hash
  4. Extract transaction IDs from block
  5. Take the last 'count' transactions
  6. Fetch full transaction data for each ID
  7. Filter by contract ID if specified
  8. Return formatted transaction list in reverse order
- **Related DB Methods**:
  ```rust
  DB::view(|t| t.block_hash_by_height(height))
  DB::view(|t| t.light_block(&hash))
  DB::view(|t| t.ledger_tx(&tx_id))
  ```

### Specialized Methods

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
- **Primary Method**:
  ```rust
  pub async fn next_phoenix(&self, block_height: i64) -> Result<Option<u64>>
  ```
- **Process**:
  1. Search archive for blocks containing Phoenix transactions
  2. Start search from specified height
  3. Return height of next matching block or null if none found
- **Related Archive Methods**:
  ```sql
  SELECT MIN(block_height) FROM events
  WHERE block_height > ? AND topic = 'phoenix'
  ```

### Get Gas Price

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
- **Primary Method**:
  ```rust
  async fn get_gas_price(&self, max_transactions: usize) -> anyhow::Result<ResponseData>
  ```
- **Process**:
  1. Retrieve gas prices from mempool transactions
  2. Limit to specified maximum number of transactions
  3. Calculate statistics (min, max, avg, median)
  4. Return formatted statistics
- **Related DB Methods**:
  ```rust
  DB::view(|t| -> anyhow::Result<Vec<u64>> {
      Ok(t.mempool_txs_ids_sorted_by_fee()?
          .take(max_transactions)
          .map(|(gas_price, _)| gas_price)
          .collect())
  })
  ```
- **Note**: When the mempool is empty, all gas price values default to "1" to ensure a minimum viable gas price is always available.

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
