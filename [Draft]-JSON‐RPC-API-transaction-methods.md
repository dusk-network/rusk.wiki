# Transaction Methods

## Table of Contents

- [Transaction Types](#transaction-types)
- [Types](#types)
  - [Request Types](#request-types)
  - [Response Types](#response-types)
- [Methods](#methods)
  - [Transaction Queries](#transaction-queries)
    - [getTransactionByHash](#gettransactionbyhash)
    - [getTransactionStatus](#gettransactionstatus)
    - [getTransactionsByAddress](#gettransactionsbyaddress)
    - [getTransactionsBatch](#gettransactionsbatch)
    - [getTransactionReceiptByHash](#gettransactionreceiptbyhash)
    - [findTransactionsByMemo](#findtransactionsbymemo)
  - [Mempool Queries](#mempool-queries)
    - [getMempoolTransactions](#getmempooltransactions)
    - [getMempoolTransactionByHash](#getmempooltransactionbyhash)
    - [getMempoolInfo](#getmempoolinfo)
    - [getMempoolTransactionsCount](#getmempooltransactionscount)
  - [Transaction Processing](#transaction-processing)
    - [simulateTransaction](#simulatetransaction)
    - [sendTransaction](#sendtransaction)
    - [estimateTransactionFee](#estimatetransactionfee)
    - [decodeRawTransaction](#decoderawtransaction)
  - [Moonlight Transactions](#moonlight-transactions)
    - [getMoonlightTransactionsByMemo](#getmoonlighttransactionsbymemo)
  - [Gas Price](#gas-price)
    - [suggestTransactionFee](#suggesttransactionfee)
- [Future Enhancements](#future-enhancements)
  - [Required Indexing Improvements](#required-indexing-improvements)
  - [Method Enhancements](#method-enhancements)
  - [Provisional Solutions](#provisional-solutions)
- [Implementation Notes](#implementation-notes)
  - [Transaction Processing](#transaction-processing)
  - [Error Cases](#error-cases)
  - [Validation Middleware](#validation-middleware)
  - [Metrics Collection](#metrics-collection)
  - [Rate Limiting](#rate-limiting-1)

## Transaction Types

The Dusk Network supports two types of transactions, as defined in `node-data/src/ledger/transaction.rs`:

```rust
pub enum ProtocolTransaction {
    Phoenix(PhoenixTransaction),
    Moonlight(MoonlightTransaction)
}
```

Each transaction type has specific structures and validation rules defined in the core protocol.

## Types

> NOTE: Some field names and values in this API documentation differ from their internal Rusk codebase counterparts to provide better clarity and consistency with common blockchain API conventions:
> 1. Field name changes:
>    - `id` → `tx_hash`: More explicit and consistent with blockchain conventions
>    - `type` → `tx_type`: Clearer distinction from `protocol_type`
>    - `inner` → `transaction_data`: Better describes the field's purpose
>    - `origin` → `tx_hash`: Consistent naming across all transaction references
> 2. Enum value changes:
>    - `tx_type`: Changed from numeric values to string literals
>      - Internal `0` → API `"Phoenix"`
>      - Internal `1` → API `"Moonlight"`
>      This makes the API more self-documenting and easier to use

### Request Types

```typescript
// Transaction query parameters
type TransactionRequest = {
    tx_hash: string    // 32-byte transaction hash as hex string
                      // Internal Rusk name: 'id'
}

type TransactionSubmitRequest = {
    tx_data: string    // Raw transaction bytes as hex string
}

type TransactionSimulateRequest = {
    tx_data: string    // Raw transaction bytes as hex string
}

type TransactionMemoRequest = {
    memo: string       // Transaction memo as hex string
}

type TransactionsByAddressRequest = {
    address: string,         // Base58-encoded BLS public key
    from_block?: number,     // Optional starting block height
    to_block?: number,       // Optional ending block height
    type?: string,           // Optional transaction type filter: "Phoenix", "Moonlight", or "All" (default)
    limit?: number,          // Optional maximum number of transactions to return (default: 100)
    offset?: number,         // Optional number of transactions to skip (default: 0)
    include_pending?: boolean // Optional, include mempool transactions (default: false)
}

type TransactionsBatchRequest = {
    tx_hashes: string[]     // Array of transaction hashes as hex-encoded 32-byte strings
}

type TransactionReceiptRequest = {
    tx_hash: string          // Transaction hash as hex-encoded 32-byte string
}

type FindTransactionsByMemoRequest = {
    memo: string,            // Hex-encoded memo data
    from_block?: number,     // Optional starting block height
    to_block?: number,       // Optional ending block height
    limit?: number,          // Optional maximum number of transactions to return (default: 100)
    offset?: number          // Optional number of transactions to skip (default: 0)
}

type EstimateTransactionFeeRequest = {
    tx_data: string,         // Raw transaction bytes as hex string
    max_fee?: string         // Optional maximum fee as numeric string
}

type DecodeRawTransactionRequest = {
    tx_data: string          // Raw transaction bytes as hex string
}

type GasPriceRequest = {
    max_transactions?: number  // Optional, maximum number of transactions to analyze
}

// Response Types
type BaseTransaction = {
    tx_hash: string     // Transaction hash as hex string
                       // Internal Rusk name: 'id'
    version: number     // u32, transaction version number
    tx_type: "Phoenix" | "Moonlight"  // Transaction type
                      // Internal Rusk name: 'type' (0 = Phoenix, 1 = Moonlight)
    gas_price: string  // Amount in Dusk atomic units as numeric string
    gas_limit: string  // Gas limit as numeric string
    raw: string       // Complete transaction data as hex string
}

type TransactionStatus = {
    status: "Pending" | "Executed" | "Failed"
    block_height?: string   // Block height as numeric string if executed
    block_hash?: string     // 32-byte block hash as hex string if executed
    gas_spent?: string      // Gas spent as numeric string if executed
    timestamp?: string      // Block timestamp as numeric string if executed
    error?: string         // Error message if failed
}

type MoonlightTransactionData = {
    sender: string          // Base58-encoded BLS public key
    receiver: string        // Base58-encoded BLS public key
    value: string          // Amount in Dusk atomic units as numeric string
    nonce: string         // Transaction nonce as numeric string
    memo?: string         // Optional hex-encoded memo
}

type PhoenixTransactionData = {
    nullifiers: string[]   // Array of hex-encoded nullifiers
    outputs: string[]      // Array of hex-encoded outputs
    proof: string         // Hex-encoded zero-knowledge proof
}

type TransactionResponse = BaseTransaction & TransactionStatus & {
    transaction_data: MoonlightTransactionData | PhoenixTransactionData
                    // Internal Rusk name: 'inner'
}

type MempoolTransaction = BaseTransaction

type SimulationResponse = {
    success: boolean      // Whether simulation was successful
    gas_estimate?: string // Estimated gas usage as numeric string
    error?: string       // Error message if simulation failed
}

type SubmissionResponse = {
    success: boolean     // Whether submission was successful
    tx_hash?: string    // Transaction hash if successful
                       // Internal Rusk name: 'id'
    error?: string      // Error message if submission failed
}

type ContractEvent = {
    target: string     // 32-byte contract address as hex string
    topic: string     // Event topic name
    data: string      // Event data as hex string
}

type MoonlightEventGroup = {
    events: ContractEvent[]
    tx_hash: string     // Transaction hash as hex string
                      // Internal Rusk name: 'origin'
    block_height: string // Block height as numeric string
}

type MoonlightMemoResponse = {
    transactions: MoonlightEventGroup[]
}

type TransactionsByAddressResponse = {
    transactions: TransactionResponse[],
    total: number            // Total number of transactions matching the query
}

type TransactionsBatchResponse = {
    transactions: (TransactionResponse | null)[],  // Array of transactions or null for not found entries
    found: number            // Number of transactions found
}

type TransactionReceipt = {
    tx_hash: string,         // Transaction hash as hex-encoded 32-byte string
    block_hash: string,      // Block hash as hex-encoded 32-byte string
    block_height: string,    // Block height as numeric string
    status: "Success" | "Failed", // Transaction execution status
    gas_spent: string,       // Gas consumed as numeric string
    gas_price: string,       // Gas price as numeric string
    fee: string,            // Total fee paid as numeric string
    events: {
        target: string,      // Contract ID as hex-encoded 32-byte string
        event_name: string,  // Event name
        data: string         // Event data as hex string
    }[],
    error?: string          // Error message, present if status is "Failed"
}

type FindTransactionsByMemoResponse = {
    transactions: TransactionResponse[],
    total: number            // Total number of transactions matching the query
}

type MempoolInfoResponse = {
    count: number,           // Number of transactions in mempool
    min_gas_price: string,   // Minimum gas price as numeric string
    max_gas_price: string,   // Maximum gas price as numeric string
    avg_gas_price: string    // Average gas price as numeric string
}

type MempoolTransactionsCountResponse = {
    count: number            // Number of transactions in mempool
}

type EstimateTransactionFeeResponse = {
    fee: string,             // Estimated fee as numeric string
    gas_estimate: string     // Estimated gas usage as numeric string
}

type DecodedTransaction = {
    version: number,         // Transaction version number
    type: "Phoenix" | "Moonlight", // Transaction type
    gas_price: string,       // Gas price as numeric string
    gas_limit: string,       // Gas limit as numeric string
    transaction_data: PhoenixTransactionData | MoonlightTransactionData,
    call_data?: {
        contract_id: string, // Contract ID as hex-encoded 32-byte string
        method: string,      // Method name
        arguments: string    // Arguments as hex string
    },
    deploy_data?: {
        code: string,        // Contract bytecode as hex string
        constructor_args: string // Constructor arguments as hex string
    },
    memo?: string           // Memo as hex string
}

type GasPriceStats = {
    average: string    // Ceiling rounded average gas price as numeric string
    max: string       // Maximum gas price as numeric string
    median: string    // Median gas price as numeric string
    min: string       // Minimum gas price as numeric string
}
```

Note: All numeric values are returned as strings to handle large numbers without precision loss, as JavaScript numbers can't safely represent u64 values.

## Methods

### Transaction Queries

### getTransactionByHash

Returns detailed information about a transaction identified by its hash.

#### Parameters

[TransactionRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| tx_hash | string | yes | Transaction hash as hex-encoded 32-byte string |

#### Returns

Returns a [TransactionResponse](#response-types) object:

```json
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
        "version": 1,
        "tx_type": "Moonlight",
        "protocol_type": "Moonlight",
        "gas_price": "1000000000",
        "gas_limit": "21000",
        "raw": "0x...", // Complete transaction data as hex string
        "status": "Executed",
        "block_height": "1000",
        "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
        "gas_spent": "21000",
        "timestamp": "1650000000",
        "transaction_data": {
            "sender": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
            "receiver": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZe",
            "value": "1000000000",
            "nonce": "42",
            "memo": "48656c6c6f20776f726c64" // Optional, hex-encoded
        }
    }
}
```

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid hash format (not 64 hex chars) |
| -32603 | Internal error | Database or internal error |
| -32000 | Transaction not found | Transaction with specified hash doesn't exist |

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/graphql/tx.rs`
- **Primary Method**:
  ```rust
  async fn tx_by_hash(ctx: &Context<'_>, hash: String) -> OptResult<SpentTransaction>
  ```
- **Process**:
  1. Decode the hex transaction hash
  2. Query database for transaction with matching hash
  3. Transform to API transaction format
  4. Fetch related block data to include block_height, block_hash and timestamp
- **Related DB Methods**:
  ```rust
  DB::view(|t| t.ledger_tx(&hash))
  ```

### getTransactionStatus

Returns detailed status information for a transaction identified by its hash.

#### Parameters

[TransactionRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| tx_hash | string | yes | Transaction hash as hex-encoded 32-byte string |

#### Returns

Returns a [TransactionStatus](#response-types) object:

```json
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "status": "Executed",
        "block_height": "1000",
        "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
        "gas_spent": "21000",
        "timestamp": "1650000000"
    }
}
```

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid hash format (not 64 hex chars) |
| -32603 | Internal error | Database or internal error |
| -32000 | Transaction not found | Transaction with specified hash doesn't exist |

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/graphql/tx.rs`
- **Primary Method**:
  ```rust
  async fn tx_by_hash(ctx: &Context<'_>, hash: String) -> OptResult<SpentTransaction>
  ```
- **Process**:
  1. Decode the hex transaction hash
  2. Query database for transaction with matching hash
  3. Extract status information (block height, gas spent, error)
  4. Query block details to get timestamp
  5. Return formatted status information
- **Related DB Methods**:
  ```rust
  DB::view(|t| t.ledger_tx(&hash))
  DB::view(|t| t.block_hash_by_height(tx.block_height))
  DB::view(|t| t.block_header(&block_hash))
  ```

### getTransactionsByAddress

**WARNING**: This method is complex and can be inefficient without proper indexing. It should be used with caution and may require additional implementation work. See Implementation section for details.

Returns transactions related to a specific address, both sent and received.

#### Parameters

[TransactionsByAddressRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| address | string | yes | Base58-encoded BLS public key |
| from_block | number | no | Optional starting block height (inclusive) |
| to_block | number | no | Optional ending block height (inclusive) |
| type | string | no | Optional transaction type filter: "Phoenix", "Moonlight", or "All" (default) |
| limit | number | no | Optional maximum number of transactions to return (default: 100) |
| offset | number | no | Optional number of transactions to skip (default: 0) |
| include_pending | boolean | no | Optional, include mempool transactions (default: false) |

#### Returns

Returns a [TransactionsByAddressResponse](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid address format or pagination parameters |
| -32603 | Internal error | Database or internal error |
| -32000 | Range too large | Block range exceeds maximum (default: 1000 blocks) |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getTransactionsByAddress",
    "params": {
        "address": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
        "from_block": 1000,
        "to_block": 1050,
        "type": "Moonlight",
        "limit": 10,
        "offset": 0,
        "include_pending": true
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "transactions": [
            {
                "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
                "version": 1,
                "tx_type": "Moonlight",
                "gas_price": "1000000000",
                "gas_limit": "21000",
                "raw": "0x...",
                "status": "Executed",
                "block_height": "1050",
                "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
                "gas_spent": "21000",
                "timestamp": "1650000000",
                "transaction_data": {
                    "sender": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
                    "receiver": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZe",
                    "value": "1000000000",
                    "nonce": "42",
                    "memo": "48656c6c6f20776f726c64"
                }
            }
        ],
        "total": 45
    }
}
```

#### Implementation
- **Source**: Would require custom implementation combining multiple data sources
- **Primary Method**: Custom combination of block and transaction queries
- **Process**:
  1. Decode the base58 address
  2. Query blocks within requested range
  3. For each block, extract and filter transactions:
     - For Moonlight: Filter by sender/receiver match
     - For Phoenix: Not directly filterable (would require client-side filtering)
  4. Apply pagination parameters
  5. Return formatted transaction list with total count
- **Related Methods**:
  ```rust
  async fn block_txs(ctx: &Context<'_>, last: Option<u64>, range: Option<[u64; 2]>, contract: Option<String>)
  async fn blocks_range(ctx: &Context<'_>, from: u64, to: u64)
  ```
- **Implementation complexity**: High
  - Requires scanning blocks for transactions involving the specified address
  - Needs to handle both Phoenix and Moonlight transaction types differently
  - For Moonlight: Can search by sender/receiver directly
  - For Phoenix: Requires additional cryptographic operations to determine address involvement
- **Performance considerations**:
  - Without an address index, this operation would require scanning potentially many blocks
  - Initial implementation should limit the block range to prevent excessive resource usage
  - Results should be cached where possible
- **Interim approach**: 
  - Initial implementation may only support Moonlight transactions reliably
  - Phoenix transaction support may be limited or require additional parameters

### getTransactionsBatch

Returns multiple transactions by their hashes in a single request.

#### Parameters

[TransactionsBatchRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| tx_hashes | string[] | yes | Array of transaction hashes as hex-encoded 32-byte strings |

#### Returns

Returns a [TransactionsBatchResponse](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid hash format or too many hashes (max: 100) |
| -32603 | Internal error | Database or internal error |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getTransactionsBatch",
    "params": {
        "tx_hashes": [
            "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
            "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624b",
            "9f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624c"
        ]
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "transactions": [
            {
                "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
                "version": 1,
                "tx_type": "Moonlight",
                "gas_price": "1000000000",
                "gas_limit": "21000",
                "raw": "0x...",
                "status": "Executed",
                "block_height": "1000",
                "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
                "gas_spent": "21000",
                "timestamp": "1650000000",
                "transaction_data": {
                    "sender": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
                    "receiver": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZe",
                    "value": "1000000000",
                    "nonce": "42"
                }
            },
            null,  // Transaction not found
            {
                "tx_hash": "9f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624c",
                "version": 1,
                "tx_type": "Phoenix",
                "gas_price": "1000000000",
                "gas_limit": "25000",
                "raw": "0x...",
                "status": "Executed",
                "block_height": "1002",
                "block_hash": "af42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624e",
                "gas_spent": "25000",
                "timestamp": "1650000200",
                "transaction_data": {
                    "nullifiers": [
                        "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624c",
                        "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624d"
                    ],
                    "outputs": [
                        "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624e",
                        "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624f"
                    ]
                }
            }
        ],
        "found": 2
    }
}
```

#### Implementation
- **Source**: Would build on `tx_by_hash` with batch processing
- **Primary Method**: Multiple calls to:
  ```rust
  async fn tx_by_hash(ctx: &Context<'_>, hash: String) -> OptResult<SpentTransaction>
  ```
- **Process**:
  1. Process each transaction hash in the array
  2. Attempt to fetch full transaction data
  3. Record null for any transaction hash not found
  4. Count successful retrievals
  5. Return array of transactions (or null) in same order as input hashes
- **Related DB Methods**:
  ```rust
  DB::view(|t| t.ledger_tx(&hash))
  ```

### getTransactionReceiptByHash

**WARNING**: This method is complex and can be inefficient without proper indexing. It should be used with caution and may require additional implementation work. See Implementation section for details.

Returns a receipt with detailed execution results for a transaction.

#### Parameters

[TransactionReceiptRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| tx_hash | string | yes | Transaction hash as hex-encoded 32-byte string |

#### Returns

Returns a [TransactionReceipt](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid hash format |
| -32603 | Internal error | Database or internal error |
| -32000 | Transaction not found | Transaction with specified hash doesn't exist |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getTransactionReceiptByHash",
    "params": {
        "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
        "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
        "block_height": "1000",
        "status": "Success",
        "gas_spent": "21000",
        "gas_price": "1000000000",
        "fee": "21000000000000",
        "events": [
            {
                "target": "0200000000000000000000000000000000000000000000000000000000000000",
                "event_name": "moonlight",
                "data": "0x..."
            },
            {
                "target": "0200000000000000000000000000000000000000000000000000000000000000",
                "event_name": "deposit",
                "data": "0x..."
            }
        ]
    }
}

// Response for failed transaction
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
        "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
        "block_height": "1000",
        "status": "Failed",
        "gas_spent": "21000",
        "gas_price": "1000000000",
        "fee": "21000000000000",
        "events": [],
        "error": "Insufficient balance"
    }
}
```

#### Implementation
- **Source**: Would combine transaction data with block and event data
- **Primary Method**: Custom combination of transaction and event queries
- **Process**:
  1. Get transaction by hash
  2. Extract block information
  3. Query events emitted by this transaction
  4. Calculate fee from gas_spent * gas_price
  5. Format comprehensive receipt with transaction and event data
- **Related Methods**:
  ```rust
  async fn tx_by_hash(ctx: &Context<'_>, hash: String)
  Archive::get_events_by_tx_hash(tx_hash)
  ```
- **Implementation complexity**: Medium
  - Requires fetching transaction and its block
  - Needs to retrieve associated events from the archive
  - Calculation of total fee requires multiplying gas_spent by gas_price
- **Performance considerations**:
  - Events lookup might be costly without a transaction-to-events index
  - Receipt should be cached after generation
- **Interim approach**:
  - Initial implementation might return a simplified receipt with basic execution information
  - Full event inclusion might be added later when optimized event indexing is available

### findTransactionsByMemo

**WARNING**: This method is complex and can be inefficient without proper indexing. It should be used with caution and may require additional implementation work. See Implementation section for details.

Searches for transactions with a specific memo field.

#### Parameters

[FindTransactionsByMemoRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| memo | string | yes | Hex-encoded memo data |
| from_block | number | no | Optional starting block height (inclusive) |
| to_block | number | no | Optional ending block height (inclusive) |
| limit | number | no | Optional maximum number of transactions to return (default: 100) |
| offset | number | no | Optional number of transactions to skip (default: 0) |

#### Returns

Returns a [FindTransactionsByMemoResponse](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid memo format or pagination parameters |
| -32603 | Internal error | Database or internal error |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "findTransactionsByMemo",
    "params": {
        "memo": "48656c6c6f20776f726c64",  // "Hello world" in hex
        "from_block": 1000,
        "to_block": 2000,
        "limit": 10,
        "offset": 0
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "transactions": [
            {
                "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
                "version": 1,
                "tx_type": "Moonlight",
                "gas_price": "1000000000",
                "gas_limit": "21000",
                "raw": "0x...",
                "status": "Executed",
                "block_height": "1050",
                "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
                "gas_spent": "21000",
                "timestamp": "1650000000",
                "transaction_data": {
                    "sender": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
                    "receiver": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZe",
                    "value": "1000000000",
                    "nonce": "42",
                    "memo": "48656c6c6f20776f726c64"
                }
            }
        ],
        "total": 3
    }
}
```

#### Implementation
- **Source**: Would extend existing Moonlight memo query functionality
- **Primary Method**: Based on:
  ```rust
  async fn moonlight_tx_by_memo(ctx: &Context<'_>, memo: Vec<u8>) -> OptResult<MoonlightTransfers>
  ```
- **Process**:
  1. Decode hex memo to bytes
  2. Query archive for transactions with matching memo
     - For Moonlight: Direct query by memo field
     - For Phoenix: Not supported in initial implementation
  3. Apply block range and pagination parameters
  4. Transform to standard transaction format
  5. Return formatted results with count
- **Related Archive Methods**:
  ```rust
  Archive::moonlight_txs_by_memo(memo)
  ```
- **Implementation complexity**: Medium to High
  - For Moonlight: Can leverage existing [`getMoonlightTransactionsByMemo`](#getmoonlighttransactionsbymemo) method
  - For Phoenix: Limited support as memo structure differs significantly
- **Performance considerations**:
  - Without a memo index, this operation would require scanning many transactions
  - Search should be limited by block range to improve performance
- **Interim approach**:
  - Initial implementation may only support Moonlight transactions
  - Phoenix transaction support may be added later when appropriate indexing is available

### Mempool Queries

### getMempoolTransactions

Returns a list of transactions currently in the mempool.

#### Parameters

None

#### Returns

Returns an array of [MempoolTransaction](#response-types) objects:

```json
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "transactions": [
            {
                "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
                "version": 1,
                "tx_type": "Moonlight",
                "protocol_type": "Moonlight",
                "gas_price": "1000000000",
                "gas_limit": "21000",
                "raw": "0x..." // Complete transaction data as hex string
            },
            // ... more transactions
        ]
    }
}
```

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32603 | Internal error | Database or internal error |

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/graphql/tx.rs`
- **Primary Method**:
  ```rust
  async fn mempool<'a>(ctx: &Context<'_>) -> FieldResult<Vec<Transaction<'a>>>
  ```
- **Process**:
  1. Query all transactions currently in mempool
  2. Transform each to API transaction format
  3. Return sorted by fee (highest to lowest)
- **Related DB Methods**:
  ```rust
  DB::view(|db| db.mempool_txs_sorted_by_fee()?.map(|t| t.into()).collect())
  ```

### getMempoolTransactionByHash

Returns a specific transaction from the mempool.

#### Parameters

[TransactionRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| tx_hash | string | yes | Transaction hash as hex-encoded 32-byte string |

#### Returns

Returns a [MempoolTransaction](#response-types) object or null if not found:

```json
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
        "version": 1,
        "tx_type": "Moonlight",
        "protocol_type": "Moonlight",
        "gas_price": "1000000000",
        "gas_limit": "21000",
        "raw": "0x..." // Complete transaction data as hex string
    }
}
```

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid hash format (not 64 hex chars) |
| -32603 | Internal error | Database or internal error |

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/graphql/tx.rs`
- **Primary Method**:
  ```rust
  async fn mempool_by_hash<'a>(ctx: &Context<'_>, hash: String) -> OptResult<Transaction<'a>>
  ```
- **Process**:
  1. Decode the hex transaction hash
  2. Query mempool for transaction with matching hash
  3. Return formatted transaction or null if not found
- **Related DB Methods**:
  ```rust
  DB::view(|db| db.mempool_tx(hash))
  ```

### getMempoolInfo

Returns general statistics about the mempool.

#### Parameters

None

#### Returns

Returns a [MempoolInfoResponse](#response-types) object.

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
    "method": "getMempoolInfo"
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "count": 25,
        "min_gas_price": "800000000",
        "max_gas_price": "2000000000",
        "avg_gas_price": "1100000000"
    }
}
```

#### Implementation
- **Source**: Would build on existing mempool queries
- **Primary Method**: Custom calculation based on mempool data
- **Process**:
  1. Count transactions in mempool
  2. Extract gas prices from all mempool transactions
  3. Calculate min, max, and average gas prices
  4. Return formatted statistics
- **Related DB Methods**:
  ```rust
  DB::view(|t| t.mempool_txs_ids_sorted_by_fee()?.collect::<Vec<_>>())
  ```

### getMempoolTransactionsCount

Returns the count of transactions in the mempool.

#### Parameters

None

#### Returns

Returns a [MempoolTransactionsCountResponse](#response-types) object.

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
    "method": "getMempoolTransactionsCount"
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "count": 25
    }
}
```

#### Implementation
- **Source**: Would use mempool query with count
- **Primary Method**: Custom count operation based on mempool data
- **Process**:
  1. Query mempool transaction IDs
  2. Count the number of IDs returned
  3. Return count value
- **Related DB Methods**:
  ```rust
  DB::view(|t| t.mempool_txs_ids_sorted_by_fee()?.count())
  ```
- Lightweight alternative to [`getMempoolInfo`](#getmempoolinfo) for count-only queries

### Transaction Processing

### simulateTransaction

Simulates a transaction execution without actually submitting it to the network.

#### Parameters

[TransactionSubmitRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| tx_data | string | yes | Raw transaction data as hex-encoded string |

#### Returns

Returns a [SimulationResponse](#response-types) object:

```json
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "success": true,
        "gas_estimate": "21000"
    }
}

// Or in case of failure:
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "success": false,
        "error": "Insufficient balance"
    }
}
```

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid transaction data format |
| -32603 | Internal error | Simulation process error |

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain.rs`
- **Primary Method**:
  ```rust
  async fn handle_preverify(&self, data: &[u8]) -> anyhow::Result<ResponseData>
  ```
- **Process**:
  1. Deserialize raw transaction bytes
  2. Perform transaction validation without execution
  3. Check nullifiers, balances, nonces, and signatures
  4. Estimate gas usage
  5. Return success flag with gas estimate or error details
- **Related Methods**:
  ```rust
  MempoolSrv::check_tx(&db, &vm, &tx, true, usize::MAX)
  ```

### sendTransaction

Submits a transaction to the network.

#### Parameters

[TransactionSubmitRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| tx_data | string | yes | Raw transaction data as hex-encoded string |

#### Returns

Returns a [SubmissionResponse](#response-types) object:

```json
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "success": true,
        "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
    }
}

// Or in case of failure:
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "success": false,
        "error": "Invalid transaction format"
    }
}
```

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid transaction data format |
| -32603 | Internal error | Submission process error |
| -32000 | Transaction rejected | Transaction failed validation |

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain.rs`
- **Primary Method**:
  ```rust
  async fn propagate_tx(&self, tx: &[u8]) -> anyhow::Result<ResponseData>
  ```
- **Process**:
  1. Deserialize raw transaction bytes
  2. Validate transaction format
  3. Create network message for transaction
  4. Propagate to connected network nodes
  5. Return transaction hash or error
- **Related Methods**:
  ```rust
  network.read().await.route_internal(tx_message)
  ```

### estimateTransactionFee

Estimates the fee for a transaction without submitting it.

#### Parameters

[EstimateTransactionFeeRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| tx_data | string | yes | Raw transaction bytes as hex string |
| max_fee | string | no | Optional maximum fee as numeric string |

#### Returns

Returns an [EstimateTransactionFeeResponse](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid transaction data format |
| -32603 | Internal error | Fee estimation error |
| -32000 | Fee too high | Estimated fee exceeds maximum allowed |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "estimateTransactionFee",
    "params": {
        "tx_data": "0x...",
        "max_fee": "25000000000000"
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "fee": "21000000000000",
        "gas_estimate": "21000"
    }
}
```

#### Implementation
- **Source**: Would build on transaction simulation
- **Primary Method**: Extension of:
  ```rust
  async fn handle_preverify(&self, data: &[u8]) -> anyhow::Result<ResponseData>
  ```
- **Process**:
  1. Deserialize raw transaction bytes
  2. Perform transaction validation and gas estimation
  3. Calculate fee by multiplying gas estimate by gas price
  4. Check against max_fee parameter if provided
  5. Return fee estimation or error
- **Related Methods**:
  ```rust
  MempoolSrv::check_tx(&db, &vm, &tx, true, usize::MAX)
  ```
- Similar to [`simulateTransaction`](#simulatetransaction) but returns fee information

### decodeRawTransaction

Decodes a raw transaction and returns its contents without submitting it.

#### Parameters

[DecodeRawTransactionRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| tx_data | string | yes | Raw transaction bytes as hex string |

#### Returns

Returns a [DecodedTransaction](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid transaction data format |
| -32603 | Internal error | Decoding error |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "decodeRawTransaction",
    "params": {
        "tx_data": "0x..."
    }
}

// Response for Moonlight transaction
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "version": 1,
        "type": "Moonlight",
        "gas_price": "1000000000",
        "gas_limit": "21000",
        "transaction_data": {
            "sender": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
            "receiver": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZe",
            "value": "1000000000",
            "nonce": "42"
        },
        "call_data": {
            "contract_id": "0200000000000000000000000000000000000000000000000000000000000000",
            "method": "transfer",
            "arguments": "0x..."
        },
        "memo": "48656c6c6f20776f726c64"
    }
}

// Response for Phoenix transaction
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "version": 1,
        "type": "Phoenix",
        "gas_price": "1000000000",
        "gas_limit": "25000",
        "transaction_data": {
            "nullifiers": [
                "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624c",
                "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624d"
            ],
            "outputs": [
                "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624e",
                "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624f"
            ]
        }
    }
}
```

#### Implementation
- **Source**: Would build on transaction deserialization
- **Primary Method**: Custom deserialization without validation
- **Process**:
  1. Deserialize raw transaction bytes
  2. Extract transaction metadata (version, type, gas parameters)
  3. Parse transaction-specific data (Moonlight or Phoenix)
  4. Extract contract call data if present
  5. Return detailed breakdown without execution
- **Related Methods**:
  ```rust
  ProtocolTransaction::from_slice(data)
  ```
- Similar to verification step in [`simulateTransaction`](#simulatetransaction) but without execution

### Moonlight Transactions

### getMoonlightTransactionsByMemo

Returns Moonlight transactions that match a specific memo.

#### Parameters

[TransactionMemoRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| memo | string | yes | Transaction memo as hex-encoded string |

#### Returns

Returns a [MoonlightMemoResponse](#response-types) object:

```json
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "transactions": [
            {
                "events": [
                    {
                        "target": "0200000000000000000000000000000000000000000000000000000000000000",
                        "topic": "moonlight",
                        "data": "7b2273656e646572223a22..."  // hex-encoded event data
                    }
                ],
                "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
                "block_height": "1000"
            }
        ]
    }
}
```

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid memo format |
| -32603 | Internal error | Database or internal error |

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/graphql/archive/moonlight.rs`
- **Primary Method**:
  ```rust
  async fn moonlight_tx_by_memo(ctx: &Context<'_>, memo: Vec<u8>) -> OptResult<MoonlightTransfers>
  ```
- **Process**:
  1. Decode hex memo to bytes
  2. Query archive for Moonlight transactions with matching memo
  3. Format transaction groups with event details
  4. Return formatted results
- **Related Archive Methods**:
  ```rust
  Archive::moonlight_txs_by_memo(memo)
  ```

### Gas Price

### suggestTransactionFee

Returns gas price statistics from current mempool transactions to help users set appropriate gas prices for new transactions.

#### Parameters

[GasPriceRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| max_transactions | number | no | Maximum number of mempool transactions to analyze, sorted by fee from highest to lowest. If not specified, all mempool transactions will be analyzed. |

#### Returns

Returns a [GasPriceStats](#response-types) object:

```json
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "average": "1000000000",  // Ceiling rounded average
        "max": "2000000000",
        "median": "1100000000",
        "min": "800000000"
    }
}

// When mempool is empty
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "average": "1",
        "max": "1",
        "median": "1",
        "min": "1"
    }
}
```

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid max_transactions value (must be positive) |
| -32603 | Internal error | Database or internal error |

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain.rs`
- **Primary Method**:
  ```rust
  async fn get_gas_price(&self, max_transactions: usize) -> anyhow::Result<ResponseData>
  ```
- **Process**:
  1. Retrieve gas prices from mempool transactions
  2. Limit to specified maximum number of transactions
  3. Calculate statistics (average, maximum, median, minimum)
  4. Return formatted statistics for client fee calculation
- **Related DB Methods**:
  ```rust
  DB::view(|t| -> anyhow::Result<Vec<u64>> {
      Ok(t.mempool_txs_ids_sorted_by_fee()?
          .take(max_transactions)
          .map(|(gas_price, _)| gas_price)
          .collect())
  })
  ```

Notes:
- All gas prices are returned as numeric strings to handle large numbers without precision loss
- Statistics are calculated from mempool transactions only
- When mempool is empty, all values default to 1
- Average is calculated using ceiling division to ensure sufficient gas price

## Future Enhancements

The Transaction API can be enhanced in future versions to provide more comprehensive functionality and improved performance. Several methods in this documentation are marked as requiring additional implementation work for optimal performance.

### Required Indexing Improvements

The following indexing enhancements will enable more efficient implementations of transaction query methods:

1. **Address indexing**:
   - Create indexes for both sender and receiver addresses
   - Support address lookup for both Moonlight and Phoenix transactions
   - Enable efficient filtering of transactions by address

2. **Memo indexing**:
   - Build searchable indexes for transaction memos
   - Support partial and full memo matching
   - Include both Moonlight and Phoenix transaction memos

3. **Event indexing**:
   - Create direct links between transactions and their generated events
   - Enable efficient retrieval of all events generated by a transaction
   - Support filtering events by transaction hash

4. **Transaction count tracking**:
   - Maintain running counters for total transactions
   - Track transaction counts by type, block range, and status
   - Provide efficient count queries without requiring full scans

### Method Enhancements

The following methods will be enhanced when the appropriate indexing is available:

1. [**`getTransactionsByAddress`**](#gettransactionsbyaddress):
   - Will be optimized to use address indexes instead of block scanning
   - Will support Phoenix transactions with the same efficiency as Moonlight
   - Will include advanced filtering options by transaction type, status, and date

2. [**`findTransactionsByMemo`**](#getmoonlighttransactionsbymemo)
   - Will be extended to support all transaction types
   - Will include improved search capabilities (partial matching, case insensitivity)
   - Will support more efficient pagination for large result sets

3. [**`getTransactionReceiptByHash`**](#gettransactionreceiptbyhash):
   - Will provide more detailed execution information
   - Will include complete event data with decoded parameters
   - Will offer gas usage breakdowns by operation

4. **`getTransactionsCount`** (to be added):
   - Will provide efficient counts of transactions by various criteria
   - Will support counting by status, type, date range, and address
   - Will include growth metrics and historical analysis

### Provisional Solutions

Until these enhancements are fully implemented, clients requiring these capabilities should consider the following approaches:

1. **For address-based transaction queries**:
   - Use narrower block ranges to improve performance
   - Consider implementing client-side filtering for Phoenix transactions
   - Maintain local address indexes for frequently queried addresses

2. **For memo searching**:
   - Use [`getMoonlightTransactionsByMemo`](#getmoonlighttransactionsbymemo) for Moonlight transactions
   - Implement client-side filtering for Phoenix transactions
   - Consider maintaining custom indexes for important memos

3. **For transaction receipt data**:
   - Combine data from [`getTransactionByHash`](#gettransactionbyhash) with block and event queries
   - Cache receipt data client-side for frequently accessed transactions
   - Implement custom event filtering logic if needed

4. **For transaction counting**:
   - Use block transaction counts to estimate total transactions
   - Maintain client-side counters for specific address activity
   - Consider sampling approaches for trend analysis

## Implementation Notes

### Transaction Query Processing
1. Transaction Location Handling:
   - Check both mempool and blockchain when querying by hash
   - Different response formatting for mempool vs blockchain transactions
   - Consider response caching strategies

2. Response Formatting:
   - Ensure consistent ordering based on query type
   - Map Rusk transaction types to API response types
   - Handle both Phoenix and Moonlight transaction formats

3. Batch Processing:
   - Implement efficient range queries
   - Handle pagination properly
   - Optimize contract filtering

### Gas Price Handling
1. Gas Price Statistics:
   - Cache gas price statistics with appropriate TTL
   - Handle empty mempool case (return default values)
   - Consider background updates for heavy load
