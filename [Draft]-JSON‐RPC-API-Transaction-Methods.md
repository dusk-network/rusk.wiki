# Transaction Methods

## Table of Contents

- [Transaction Types](#transaction-types)
- [Types](#types)
  - [Request Types](#request-types)
  - [Response Types](#response-types)
- [Methods](#methods)
  - Transaction Queries
    - [getTransactionByHash](#gettransactionbyhash)
    - [getTransactionStatus](#gettransactionstatus)
    - [getTransactionsByAddress](#gettransactionsbyaddress)
    - [getTransactionsBatch](#gettransactionsbatch)
    - [getTransactionsCount](#gettransactionscount)
    - [getTransactionReceiptByHash](#gettransactionreceiptbyhash)
    - [findTransactionsByMemo](#findtransactionsbymemo)
  - Mempool Queries
    - [getMempoolTransactions](#getmempooltransactions)
    - [getMempoolTransactionByHash](#getmempooltransactionbyhash)
    - [getMempoolInfo](#getmempoolinfo)
    - [getMempoolTransactionsCount](#getmempooltransactionscount)
  - Transaction Processing
    - [simulateTransaction](#simulatetransaction)
    - [sendTransaction](#sendtransaction)
    - [estimateTransactionFee](#estimatetransactionfee)
    - [decodeRawTransaction](#decoderawtransaction)
  - Moonlight Transactions
    - [getMoonlightTransactionsByMemo](#getmoonlighttransactionsbymemo)
  - Gas Price
    - [suggestTransactionFee](#suggesttransactionfee)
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

type TransactionsCountRequest = {
    from_block?: number,     // Optional starting block height
    to_block?: number        // Optional ending block height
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

type TransactionsCountResponse = {
    count: string,           // Total transaction count as numeric string
    from_block: string,      // Starting block height as numeric string
    to_block: string         // Ending block height as numeric string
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
    total_size: string,      // Total size in bytes as numeric string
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
- **Method**: 
```rust
// Note: While the API uses tx_hash for clarity, internally this maps to Transaction::id
async fn tx_by_hash(ctx: &Context<'_>, hash: String) -> OptResult<SpentTransaction>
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
- **Method**: 
```rust
// Uses the same underlying method as getTransactionByHash but returns only status fields
async fn tx_by_hash(ctx: &Context<'_>, hash: String) -> OptResult<SpentTransaction>
```

### getTransactionsByAddress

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
- **Source**: Would be built on top of existing transaction and block query functions
- Similar to getMoonlightTransactionHistory but supports both transaction types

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
- **Source**: Would use multiple calls to existing transaction query methods
- Returns null for transaction hashes that couldn't be found

### getTransactionsCount

Returns the total number of transactions in the blockchain within the specified range.

#### Parameters

[TransactionsCountRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| from_block | number | no | Optional starting block height (inclusive, default: 0) |
| to_block | number | no | Optional ending block height (inclusive, default: latest) |

#### Returns

Returns a [TransactionsCountResponse](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid block range parameters |
| -32603 | Internal error | Database or internal error |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getTransactionsCount",
    "params": {
        "from_block": 1000,
        "to_block": 1050
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "count": "156",
        "from_block": "1000",
        "to_block": "1050"
    }
}
```

#### Implementation
- **Source**: Would use block data to calculate total transactions

### getTransactionReceiptByHash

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
- **Source**: Would combine transaction data with event data
- Similar to `getTransactionByHash` but with more execution details

### findTransactionsByMemo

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
- **Source**: Would build on existing moonlight transaction query with memo
- Similar to `getMoonlightTransactionsByMemo` but expanded to all transaction types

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
- **Method**: 
```rust
async fn mempool<'a>(ctx: &Context<'_>) -> FieldResult<Vec<Transaction<'a>>>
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
- **Method**: 
```rust
async fn mempool_by_hash<'a>(ctx: &Context<'_>, hash: String) -> OptResult<Transaction<'a>>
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
        "total_size": "125000",
        "min_gas_price": "800000000",
        "max_gas_price": "2000000000",
        "avg_gas_price": "1100000000"
    }
}
```

#### Implementation
- **Source**: Would use mempool queries to gather statistics
- Similar to `getGasPrice` but with additional information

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
- **Source**: Would use mempool count query
- Lightweight alternative to `getMempoolInfo`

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
- **Method**: 
```rust
async fn handle_preverify(&self, data: &[u8]) -> anyhow::Result<ResponseData>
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
- **Method**: 
```rust
async fn propagate_tx(&self, tx: &[u8]) -> anyhow::Result<ResponseData>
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
- **Source**: Would use transaction simulation to estimate gas
- Similar to `simulateTransaction` but returns fee information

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
- **Source**: Would use transaction parsing functionality
- Similar to verification step in `simulateTransaction` but without execution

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
- **Method**: 
```rust
async fn moonlight_tx_by_memo(ctx: &Context<'_>, memo: Vec<u8>) -> OptResult<MoonlightTransfers>
```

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
- **Method**: 
```rust
async fn get_gas_price(&self, max_transactions: usize) -> anyhow::Result<ResponseData>
```

Notes:
- All gas prices are returned as numeric strings to handle large numbers without precision loss
- Statistics are calculated from mempool transactions only
- When mempool is empty, all values default to 1
- Average is calculated using ceiling division to ensure sufficient gas price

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
