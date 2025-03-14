# Contract Methods

## Table of Contents

- [Types](#types)
  - [Type Conventions](#type-conventions)
  - [Request Types](#request-types)
  - [Response Types](#response-types)
- [Methods](#methods)
  - Contract Execution
    - [callContract](#callcontract)
    - [queryContract](#querycontract)
    - [deployContract](#deploycontract)
  - Transfer Contract Methods
    - [getAccountBalance](#getaccountbalance)
    - [getAccountNonce](#getaccountnonce)
    - [validateNullifiers](#validatenullifiers)
    - [getMoonlightTransactionHistory](#getmoonlighttransactionhistory)
    - [getMoonlightTransactionsByMemo](#getmoonlighttransactionsbymemo)
    - [getTransferEvents](#gettransferevents)
    - [getDepositEvents](#getdepositevents)
    - [getWithdrawEvents](#getwithdrawevents)
    - [getConvertEvents](#getconvertevents)
  - Stake Contract Methods
    - [getProvisioners](#getprovisioners)
    - [getProvisionerInfo](#getprovisionerinfo)
    - [getStakeEvents](#getstakeevents)
    - [getUnstakeEvents](#getunstakeevents)
    - [getSlashEvents](#getslashevents)
    - [getHardSlashEvents](#gethardslashevents)
    - [getProvisionerChanges](#getprovisionerchanges)
  - Generic Contract Methods
    - [getContractEvents](#getcontractevents)
    - [getContractEventsByTopic](#getcontractEventsbytopic)
    - [getContractEventsByBlockHeight](#getcontracteventsbyblockheight)
    - [getContractEventsByBlockHash](#getcontracteventsbyblockhashs)
    - [getContractFinalizedEvents](#getcontractfinializedevents)
    - [getContractTransactions](#getcontracttransactions)
    - [getContractTransactionsByBlockHeight](#getcontracttransactionsbyblockheight)
    - [getContractTransactionsByBlockHash](#getcontracttransactionsbyblockhashs)
    - [getItemAddedEvents](#getitemaddedevents)
    - [getItemRemovedEvents](#getitemremovedevents)
    - [getItemModifiedEvents](#getitemmodifiedevents)
    - [syncContract](#synccontract)
    - [getNextBlockWithPhoenixTransaction](#getnextblockwithphoenixtransaction)
- [Implementation Notes](#implementation-notes)
  - [Contract Query Processing](#contract-query-processing)
  - [Contract Event Handling](#contract-event-handling)
  - [Contract Transaction Processing](#contract-transaction-processing)

## Contract Types

Contracts in the Dusk Network have the following characteristics:
- They are identified by a 32-byte hex-encoded contract ID
- The Transfer Contract has a fixed ID: `0200000000000000000000000000000000000000000000000000000000000000`
- The Stake Contract has a fixed ID: `0300000000000000000000000000000000000000000000000000000000000000`
- Contract events are emitted during transaction execution
- Contracts can be called with different methods and parameters

## Types

> NOTE: Some field names and values in this API documentation differ from their internal Rusk codebase counterparts to provide better clarity and consistency with common blockchain API conventions:
> 1. Field name changes:
>    - `origin` → `tx_hash`: More explicit and consistent with blockchain conventions
>    - `inner` → `data`: Better describes the field's purpose
>    - `pk` → `public_key`: More explicit naming
>    - `topic` → `event_name`: More intuitive for event types
>
> 2. Format changes:
>    - Contract IDs are always represented as 64-character hex strings
>    - BLS public keys are always represented as base58-encoded strings
>    - Large numbers are represented as strings to avoid precision loss

### Type Conventions

String representation is used for:
- Contract IDs (hex-encoded 32-byte strings)
- Public keys (base58-encoded strings)
- Values that can exceed JavaScript's Number.MAX_SAFE_INTEGER (2^53 - 1):
  - Account balances (atomic units)
  - Gas values and limits

Number representation is used for:
- User-defined limits and counts
- Block heights (when used as parameters)
- Other values that won't exceed 2^53 - 1

### Request Types

```typescript
type ContractCallRequest = {
    contract_id: string,   // 32-byte contract ID as hex string
    method: string,        // Contract method name
    args: any,             // Method arguments (format depends on method)
    caller?: string        // Optional caller address (base58-encoded)
}

type ContractQueryRequest = {
    contract_id: string,   // 32-byte contract ID as hex string
    method: string,        // Contract method name
    args: any              // Method arguments (format depends on method)
}

type ContractDeployRequest = {
    contract_code: string,       // Hex-encoded contract bytecode
    constructor_args?: any,      // Optional constructor arguments
    deployer: string            // Base58-encoded BLS public key of deployer
}

type AccountRequest = {
    public_key: string      // Base58-encoded BLS public key
}

type NullifiersRequest = {
    nullifiers: string[]    // Array of hex-encoded nullifiers
}

type MoonlightTransactionHistoryRequest = {
    public_key: string,      // Base58-encoded BLS public key
    ordering?: string,       // Optional sort order: "asc" (default) or "desc"
    limit?: number,          // Optional maximum number of transactions
    offset?: number          // Optional number of transactions to skip
}

type MoonlightTransactionMemoRequest = {
    memo: string            // Hex-encoded memo data
}

type EventsRequest = {
    contract_id?: string,    // Optional 32-byte contract ID as hex string
    event_name?: string,     // Optional event name to filter by
    from_block?: number,     // Optional starting block height (inclusive)
    to_block?: number,       // Optional ending block height (inclusive)
    limit?: number,          // Optional maximum number of events to return (default: 100)
    offset?: number          // Optional number of events to skip (default: 0)
}

type ContractEventsRequest = {
    contract_id: string,    // 32-byte contract ID as hex string
    event_name?: string,    // Optional event name filter
    from_block?: number,    // Optional starting block height (inclusive)
    to_block?: number,      // Optional ending block height (inclusive)
    limit?: number,         // Optional maximum number of events to return (default: 100)
    offset?: number         // Optional number of events to skip (default: 0)
}

type ContractEventsByBlockHeightRequest = {
    height: number,         // Block height
    contract_id?: string    // Optional 32-byte contract ID as hex string
}

type ContractEventsByBlockHashRequest = {
    block_hash: string,     // 32-byte block hash as hex string
    contract_id?: string    // Optional 32-byte contract ID as hex string
}

type ContractFinalizedEventsRequest = {
    contract_id: string,    // 32-byte contract ID as hex string
    limit?: number,         // Optional maximum number of events to return (default: 100)
    offset?: number         // Optional number of events to skip (default: 0)
}

type ContractTransactionsRequest = {
    contract_id: string,    // 32-byte contract ID as hex string
    from_block?: number,    // Optional starting block height (inclusive)
    to_block?: number,      // Optional ending block height (inclusive)
    limit?: number,         // Optional maximum number of transactions to return (default: 100)
    offset?: number         // Optional number of transactions to skip (default: 0)
}

type ContractTransactionsByBlockHeightRequest = {
    height: number,         // Block height
    contract_id: string     // 32-byte contract ID as hex string
}

type ContractTransactionsByBlockHashRequest = {
    block_hash: string,     // 32-byte block hash as hex string
    contract_id: string     // 32-byte contract ID as hex string
}

type ContractSyncRequest = {
    contract_id: string     // 32-byte contract ID as hex string
}

type NextPhoenixBlockRequest = {
    from_height: number     // Starting block height to search from
}

type ProvisionerInfoRequest = {
    public_key: string      // Base58-encoded BLS public key
}

type ProvisionerChangesRequest = {
    from_block?: number,     // Optional starting block height (inclusive)
    to_block?: number        // Optional ending block height (inclusive)
}
```

### Response Types

```typescript
type ContractCallResponse = {
    success: boolean,
    result?: any,          // Method-specific return value
    error?: string         // Present if success is false
}

type ContractDeployResponse = {
    success: boolean,
    contract_id?: string,  // 32-byte contract ID as hex string if success
    error?: string         // Present if success is false
}

type AccountInfo = {
    balance: string,       // Account balance as numeric string
    nonce: string          // Account nonce as numeric string
}

type NullifiersResponse = {
    existing: string[],    // Array of hex-encoded nullifiers that exist
    nonexistent: string[]  // Array of hex-encoded nullifiers that don't exist
}

type ContractEvent = {
    target: string,        // 32-byte contract ID as hex string
    event_name: string,    // Event name
    data: string,          // Event data as hex string
    tx_hash: string        // 32-byte transaction hash as hex string
}

type BlockEvents = {
    events: ContractEvent[],
    block_height: string,  // Block height as numeric string
    block_hash: string     // 32-byte block hash as hex string
}

type ContractEventsResponse = {
    blocks: BlockEvents[],
    total_events: number   // Total number of events matching the request
}

type ContractFinalizedEvent = {
    target: string,        // 32-byte contract ID as hex string
    event_name: string,    // Event name
    data: string,          // Event data as hex string
    tx_hash: string,       // 32-byte transaction hash as hex string
    block_height: string,  // Block height as numeric string
    block_hash: string     // 32-byte block hash as hex string
}

type ContractFinalizedEventsResponse = {
    events: ContractFinalizedEvent[],
    total: number          // Total number of events available
}

type ContractTransaction = {
    tx_hash: string,       // 32-byte transaction hash as hex string
    type: "Phoenix" | "Moonlight",
    gas_spent: string,     // Gas spent as numeric string
    success: boolean,
    error?: string,        // Present if success is false
    data: {                // Transaction-specific data
        // For Moonlight transactions:
        sender?: string,    // Base58-encoded address
        receiver?: string,  // Base58-encoded address
        value?: string,     // Amount as numeric string
        nonce?: string,     // Nonce as numeric string
        // For Phoenix transactions:
        nullifiers?: string[],
        outputs?: string[]
    }
}

type BlockTransactions = {
    transactions: ContractTransaction[],
    block_height: string,  // Block height as numeric string
    block_hash: string     // 32-byte block hash as hex string
}

type ContractTransactionsResponse = {
    blocks: BlockTransactions[],
    total_transactions: number  // Total number of transactions matching the request
}

type MoonlightEvent = {
    sender: string,       // Base58-encoded address
    receiver: string,     // Base58-encoded address
    value: string,        // Amount as numeric string
    memo?: string,        // Hex-encoded memo if present
    gas_spent?: string,   // Gas spent if transaction (not present for event)
    refund_info?: [string, string]  // Tuple of [address, amount] if refund occurred
}

type MoonlightTransactionGroup = {
    events: {
        target: string,     // 32-byte contract ID as hex string
        event_name: string, // Event name: "moonlight", "deposit", etc.
        data: MoonlightEvent | string  // Parsed for known events, hex string otherwise
    }[],
    tx_hash: string,       // 32-byte transaction hash as hex string
    block_height: string   // Block height as numeric string
}

type MoonlightTransactionHistoryResponse = {
    transactions: MoonlightTransactionGroup[],
    total: number         // Total number of transactions available
}

type MoonlightTransactionsByMemoResponse = {
    transactions: MoonlightTransactionGroup[],
    total: number         // Total number of transactions available
}

type Provisioner = {
    public_key: string,    // Base58-encoded BLS public key
    amount: string,        // Staked amount as numeric string
    locked_amount: string, // Locked amount as numeric string
    eligibility: string,   // Eligibility score as numeric string
    reward: string,        // Accumulated rewards as numeric string
    faults: number,        // Number of faults
    hard_faults: number,   // Number of severe faults
    owner: {
        type: "Account" | "Contract",
        address: string    // Base58-encoded address or hex-encoded contract ID
    }
}

type ProvisionersResponse = {
    provisioners: Provisioner[],
    total: number         // Total number of provisioners
}

type ProvisionerChange = {
    public_key: string,   // Base58-encoded BLS public key
    previous?: {          // Previous state if available
        amount: string,
        locked_amount: string,
        eligibility: string,
        reward: string,
        faults: number,
        hard_faults: number
    },
    current?: {           // Current state if available
        amount: string,
        locked_amount: string,
        eligibility: string,
        reward: string,
        faults: number,
        hard_faults: number
    }
}

type ProvisionerChangesResponse = {
    changes: ProvisionerChange[],
    from_block: string,    // Block height as numeric string
    to_block: string      // Block height as numeric string
}

type NextPhoenixBlockResponse = {
    height?: string       // Block height as numeric string, null if not found
}
```

## Methods

### callContract

Executes a contract method that modifies state, returning the result.

#### Parameters

[ContractCallRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| contract_id | string | yes | 32-byte contract ID as hex string |
| method | string | yes | Contract method name |
| args | any | yes | Method arguments (format depends on method) |
| caller | string | no | Optional caller address (base58-encoded) |

#### Returns

Returns a [ContractCallResponse](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid contract ID format or method arguments |
| -32603 | Internal error | Execution error |
| -32000 | Contract not found | Contract doesn't exist |
| -32001 | Method not found | Contract method doesn't exist |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "callContract",
    "params": {
        "contract_id": "0200000000000000000000000000000000000000000000000000000000000000",
        "method": "transfer",
        "args": {
            "to": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZe",
            "amount": "1000000000"
        },
        "caller": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd"
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "success": true,
        "result": {
            "transaction_id": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
        }
    }
}

// Error response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "success": false,
        "error": "Insufficient balance"
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/rusk.rs`
- **Method**: 
```rust
fn handle_contract_query(&self, contract: &str, topic: &str, data: &[u8], feeder: bool)
```

### queryContract

Executes a read-only contract method, returning the result without modifying state.

#### Parameters

[ContractQueryRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| contract_id | string | yes | 32-byte contract ID as hex string |
| method | string | yes | Contract method name |
| args | any | yes | Method arguments (format depends on method) |

#### Returns

Returns a [ContractCallResponse](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid contract ID format or method arguments |
| -32603 | Internal error | Execution error |
| -32000 | Contract not found | Contract doesn't exist |
| -32001 | Method not found | Contract method doesn't exist |

#### Examples

```json
// Request for a token balance
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "queryContract",
    "params": {
        "contract_id": "0200000000000000000000000000000000000000000000000000000000000000",
        "method": "get_balance",
        "args": {
            "address": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd"
        }
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "success": true,
        "result": {
            "balance": "100000000000"
        }
    }
}

// Request for token metadata
{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "queryContract",
    "params": {
        "contract_id": "0200000000000000000000000000000000000000000000000000000000000000",
        "method": "get_metadata"
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": {
        "success": true,
        "result": {
            "name": "Dusk",
            "symbol": "DUSK",
            "decimals": 6
        }
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/rusk.rs`
- **Method**: 
```rust
fn handle_contract_query(&self, contract: &str, topic: &str, data: &[u8], feeder: bool)
```

### deployContract

Deploys a new smart contract to the blockchain.

#### Parameters

[ContractDeployRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| contract_code | string | yes | Hex-encoded contract bytecode |
| constructor_args | any | no | Optional constructor arguments |
| deployer | string | yes | Base58-encoded BLS public key of the deployer |

#### Returns

Returns a [ContractDeployResponse](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid contract code or arguments format |
| -32603 | Internal error | Deployment error |
| -32000 | Insufficient gas | Deployment requires more gas |
| -32001 | Invalid constructor | Constructor execution failed |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "deployContract",
    "params": {
        "contract_code": "0x...", // Hex-encoded contract bytecode
        "constructor_args": {
            "name": "My Token",
            "symbol": "TKN",
            "decimals": 18
        },
        "deployer": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd"
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "success": true,
        "contract_id": "efda355bc94a3be09006dc90f3714a0ee22c586c5e577e429ef3b5e3e464a8da"
    }
}

// Error response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "success": false,
        "error": "Insufficient gas for deployment"
    }
}
```

#### Implementation
- **Source**: The contract deployment uses transaction submission methods behind the scenes
- Related Rusk functions:
```rust
// Related to gas pricing for deployments
Rusk::gas_per_deploy_byte(&self) -> u64
Rusk::min_deployment_gas_price(&self) -> u64
Rusk::min_deploy_points(&self) -> u64
```

### getAccountBalance

Returns the balance of a specific account.

#### Parameters

[AccountRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| public_key | string | yes | Base58-encoded BLS public key |

#### Returns

Returns an [AccountInfo](#response-types) object with balance information.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid public key format |
| -32603 | Internal error | Database or state query error |
| -32000 | Account not found | Account doesn't exist in state |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getAccountBalance",
    "params": {
        "public_key": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd"
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "balance": "150000000000"
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/rusk.rs`
- **Method**: 
```rust
fn get_account(&self, pk: &str) -> anyhow::Result<ResponseData>
```

### getAccountNonce

Returns the current nonce for an account.

#### Parameters

[AccountRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| public_key | string | yes | Base58-encoded BLS public key |

#### Returns

Returns an [AccountInfo](#response-types) object with nonce information.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid public key format |
| -32603 | Internal error | Database or state query error |
| -32000 | Account not found | Account doesn't exist in state |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getAccountNonce",
    "params": {
        "public_key": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd"
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "nonce": "42"
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/rusk.rs`
- **Method**: 
```rust
fn get_account(&self, pk: &str) -> anyhow::Result<ResponseData>
```

### validateNullifiers

Checks if nullifiers already exist in the state.

#### Parameters

[NullifiersRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| nullifiers | string[] | yes | Array of hex-encoded nullifier values |

#### Returns

Returns a [NullifiersResponse](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid nullifier format |
| -32603 | Internal error | State query error |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "validateNullifiers",
    "params": {
        "nullifiers": [
            "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624c",
            "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624d"
        ]
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "existing": [
            "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624c"
        ],
        "nonexistent": [
            "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624d"
        ]
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/node/rusk.rs`
- **Method**: 
```rust
Rusk::existing_nullifiers(&self, nullifiers: &Vec<BlsScalar>)
```

### getMoonlightTransactionHistory

Gets the Moonlight transaction history for an account.

#### Parameters

[MoonlightTransactionHistoryRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| public_key | string | yes | Base58-encoded BLS public key |
| ordering | string | no | Sort order: "asc" (default) or "desc" |
| limit | number | no | Maximum number of transactions to return (default: 100) |
| offset | number | no | Number of transactions to skip (default: 0) |

#### Returns

Returns a [MoonlightTransactionHistoryResponse](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid public key format or pagination parameters |
| -32603 | Internal error | Database error |
| -32000 | Account not found | Account doesn't exist or has no transactions |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getMoonlightTransactionHistory",
    "params": {
        "public_key": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
        "ordering": "desc",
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
                "events": [
                    {
                        "target": "0200000000000000000000000000000000000000000000000000000000000000",
                        "event_name": "moonlight",
                        "data": {
                            "sender": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
                            "receiver": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZe",
                            "value": "1000000000",
                            "memo": "48656c6c6f20776f726c64"
                        }
                    }
                ],
                "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
                "block_height": "1000"
            }
        ],
        "total": 45
    }
}
```

#### Implementation
- **Source**: `node/src/archive/moonlight.rs`
- **Method**: 
```rust
Archive::full_moonlight_history(&self, pk: AccountPublicKey, ord: Option<Order>)
```

### getMoonlightTransactionsByMemo

Gets Moonlight transactions that match a specific memo.

#### Parameters

[MoonlightTransactionMemoRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| memo | string | yes | Hex-encoded memo data |

#### Returns

Returns a [MoonlightTransactionsByMemoResponse](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid memo format |
| -32603 | Internal error | Database error |
| -32000 | No matching transactions | No transactions with the specified memo |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getMoonlightTransactionsByMemo",
    "params": {
        "memo": "48656c6c6f20776f726c64" // "Hello world" in hex
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "transactions": [
            {
                "events": [
                    {
                        "target": "0200000000000000000000000000000000000000000000000000000000000000",
                        "event_name": "moonlight",
                        "data": {
                            "sender": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
                            "receiver": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZe",
                            "value": "1000000000",
                            "memo": "48656c6c6f20776f726c64"
                        }
                    }
                ],
                "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
                "block_height": "1000"
            }
        ],
        "total": 1
    }
}
```

#### Implementation
- **Source**: `node/src/archive/moonlight.rs`
- **Method**: 
```rust
Archive::moonlight_txs_by_memo(&self, memo: Vec<u8>)
```

### getTransferEvents

Gets transfer events from the Transfer Contract.

#### Parameters

[EventsRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| from_block | number | no | Optional starting block height (inclusive) |
| to_block | number | no | Optional ending block height (inclusive) |
| limit | number | no | Optional maximum number of events to return (default: 100) |
| offset | number | no | Optional number of events to skip (default: 0) |

#### Returns

Returns a [ContractEventsResponse](#response-types) object filtered for "transfer" events.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid block range or pagination parameters |
| -32603 | Internal error | Database error |
| -32000 | Range too large | Range exceeds maximum (100 blocks) |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getTransferEvents",
    "params": {
        "from_block": 1000,
        "to_block": 1010,
        "limit": 10,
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
                "events": [
                    {
                        "target": "0200000000000000000000000000000000000000000000000000000000000000",
                        "event_name": "transfer",
                        "data": "0x...",
                        "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
                    }
                ],
                "block_height": "1000",
                "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
            }
        ],
        "total_events": 1
    }
}
```

#### Implementation
- **Source**: `node/src/archive/sqlite.rs`
- **Method**: 
```rust
// Uses fetch_events_by_topic filtered for "transfer" topic
Archive::fetch_events_by_topic
```

### getDepositEvents

Gets deposit events from the Transfer Contract.

#### Parameters

[EventsRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| contract_id | string | no | Optional recipient contract ID as hex string |
| from_block | number | no | Optional starting block height (inclusive) |
| to_block | number | no | Optional ending block height (inclusive) |
| limit | number | no | Optional maximum number of events to return (default: 100) |
| offset | number | no | Optional number of events to skip (default: 0) |

#### Returns

Returns a [ContractEventsResponse](#response-types) object filtered for "deposit" events.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid contract ID format, block range, or pagination parameters |
| -32603 | Internal error | Database error |
| -32000 | Range too large | Range exceeds maximum (100 blocks) |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getDepositEvents",
    "params": {
        "contract_id": "0300000000000000000000000000000000000000000000000000000000000000",
        "from_block": 1000,
        "to_block": 1010,
        "limit": 10,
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
                "events": [
                    {
                        "target": "0200000000000000000000000000000000000000000000000000000000000000",
                        "event_name": "deposit",
                        "data": "0x...",
                        "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
                    }
                ],
                "block_height": "1000",
                "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
            }
        ],
        "total_events": 1
    }
}
```

#### Implementation
- **Source**: `node/src/archive/sqlite.rs`
- **Method**: 
```rust
// Uses fetch_events_by_topic filtered for "deposit" topic
Archive::fetch_events_by_topic
```

### getWithdrawEvents

Gets withdrawal events from the Transfer Contract.

#### Parameters

[EventsRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| from_block | number | no | Optional starting block height (inclusive) |
| to_block | number | no | Optional ending block height (inclusive) |
| limit | number | no | Optional maximum number of events to return (default: 100) |
| offset | number | no | Optional number of events to skip (default: 0) |

#### Returns

Returns a [ContractEventsResponse](#response-types) object filtered for "withdraw" events.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid block range or pagination parameters |
| -32603 | Internal error | Database error |
| -32000 | Range too large | Range exceeds maximum (100 blocks) |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getWithdrawEvents",
    "params": {
        "from_block": 1000,
        "to_block": 1010,
        "limit": 10,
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
                "events": [
                    {
                        "target": "0200000000000000000000000000000000000000000000000000000000000000",
                        "event_name": "withdraw",
                        "data": "0x...",
                        "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
                    }
                ],
                "block_height": "1000",
                "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
            }
        ],
        "total_events": 1
    }
}
```

#### Implementation
- **Source**: `node/src/archive/sqlite.rs`
- **Method**: 
```rust
// Uses fetch_events_by_topic filtered for "withdraw" topic
Archive::fetch_events_by_topic
```

### getConvertEvents

Gets asset conversion events from the Transfer Contract.

#### Parameters

[EventsRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| from_block | number | no | Optional starting block height (inclusive) |
| to_block | number | no | Optional ending block height (inclusive) |
| limit | number | no | Optional maximum number of events to return (default: 100) |
| offset | number | no | Optional number of events to skip (default: 0) |

#### Returns

Returns a [ContractEventsResponse](#response-types) object filtered for "convert" events.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid block range or pagination parameters |
| -32603 | Internal error | Database error |
| -32000 | Range too large | Range exceeds maximum (100 blocks) |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getConvertEvents",
    "params": {
        "from_block": 1000,
        "to_block": 1010,
        "limit": 10,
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
                "events": [
                    {
                        "target": "0200000000000000000000000000000000000000000000000000000000000000",
                        "event_name": "convert",
                        "data": "0x...",
                        "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
                    }
                ],
                "block_height": "1000",
                "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
            }
        ],
        "total_events": 1
    }
}
```

#### Implementation
- **Source**: `node/src/archive/sqlite.rs`
- **Method**: 
```rust
// Uses fetch_events_by_topic filtered for "convert" topic
Archive::fetch_events_by_topic
```

### getProvisioners

Gets the list of all provisioners (validators).

#### Parameters

None

#### Returns

Returns a [ProvisionersResponse](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32603 | Internal error | State query error |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getProvisioners"
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "provisioners": [
            {
                "public_key": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
                "amount": "100000000000",
                "locked_amount": "0",
                "eligibility": "85",
                "reward": "500000000",
                "faults": 0,
                "hard_faults": 0,
                "owner": {
                    "type": "Account",
                    "address": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZe"
                }
            }
        ],
        "total": 1
    }
}
```

#### Implementation
- **Source**: `rusk/src/lib/http/rusk.rs`
- **Method**: 
```rust
Rusk::provisioners(&self, base_commit: Option<[u8; 32]>)
```

### getProvisionerInfo

Gets information about a specific provisioner.

#### Parameters

[ProvisionerInfoRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| public_key | string | yes | Base58-encoded BLS public key |

#### Returns

Returns a provisioner object from the [ProvisionersResponse](#response-types).

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid public key format |
| -32603 | Internal error | State query error |
| -32000 | Provisioner not found | Provisioner doesn't exist |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getProvisionerInfo",
    "params": {
        "public_key": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd"
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "public_key": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
        "amount": "100000000000",
        "locked_amount": "0",
        "eligibility": "85",
        "reward": "500000000",
        "faults": 0,
        "hard_faults": 0,
        "owner": {
            "type": "Account",
            "address": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZe"
        }
    }
}
```

#### Implementation
- **Source**: `rusk/src/lib/node/rusk.rs`
- **Method**: 
```rust
Rusk::provisioner(&self, pk: &BlsPublicKey)
```

### getStakeEvents

Gets stake-related events.

#### Parameters

[EventsRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| from_block | number | no | Optional starting block height (inclusive) |
| to_block | number | no | Optional ending block height (inclusive) |
| limit | number | no | Optional maximum number of events to return (default: 100) |
| offset | number | no | Optional number of events to skip (default: 0) |

#### Returns

Returns a [ContractEventsResponse](#response-types) object filtered for "stake" events.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid block range or pagination parameters |
| -32603 | Internal error | Database error |
| -32000 | Range too large | Range exceeds maximum (100 blocks) |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getStakeEvents",
    "params": {
        "from_block": 1000,
        "to_block": 1010,
        "limit": 10,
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
                "events": [
                    {
                        "target": "0300000000000000000000000000000000000000000000000000000000000000",
                        "event_name": "stake",
                        "data": "0x...",
                        "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
                    }
                ],
                "block_height": "1000",
                "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
            }
        ],
        "total_events": 1
    }
}
```

#### Implementation
- **Source**: `node/src/archive/sqlite.rs`
- **Method**: 
```rust
// Uses fetch_events_by_topic filtered for "stake" topic
Archive::fetch_events_by_topic
```

### getUnstakeEvents

Gets unstake-related events.

#### Parameters

[EventsRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| from_block | number | no | Optional starting block height (inclusive) |
| to_block | number | no | Optional ending block height (inclusive) |
| limit | number | no | Optional maximum number of events to return (default: 100) |
| offset | number | no | Optional number of events to skip (default: 0) |

#### Returns

Returns a [ContractEventsResponse](#response-types) object filtered for "unstake" events.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid block range or pagination parameters |
| -32603 | Internal error | Database error |
| -32000 | Range too large | Range exceeds maximum (100 blocks) |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getUnstakeEvents",
    "params": {
        "from_block": 1000,
        "to_block": 1010,
        "limit": 10,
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
                "events": [
                    {
                        "target": "0300000000000000000000000000000000000000000000000000000000000000",
                        "event_name": "unstake",
                        "data": "0x...",
                        "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
                    }
                ],
                "block_height": "1000",
                "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
            }
        ],
        "total_events": 1
    }
}
```

#### Implementation
- **Source**: `node/src/archive/sqlite.rs`
- **Method**: 
```rust
// Uses fetch_events_by_topic filtered for "unstake" topic
Archive::fetch_events_by_topic
```

### getSlashEvents

Gets slashing-related events.

#### Parameters

[EventsRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| from_block | number | no | Optional starting block height (inclusive) |
| to_block | number | no | Optional ending block height (inclusive) |
| limit | number | no | Optional maximum number of events to return (default: 100) |
| offset | number | no | Optional number of events to skip (default: 0) |

#### Returns

Returns a [ContractEventsResponse](#response-types) object filtered for "slash" events.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid block range or pagination parameters |
| -32603 | Internal error | Database error |
| -32000 | Range too large | Range exceeds maximum (100 blocks) |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getSlashEvents",
    "params": {
        "from_block": 1000,
        "to_block": 1010,
        "limit": 10,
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
                "events": [
                    {
                        "target": "0300000000000000000000000000000000000000000000000000000000000000",
                        "event_name": "slash",
                        "data": "0x...",
                        "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
                    }
                ],
                "block_height": "1000",
                "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
            }
        ],
        "total_events": 1
    }
}
```

#### Implementation
- **Source**: `node/src/archive/sqlite.rs`
- **Method**: 
```rust
// Uses fetch_events_by_topic filtered for "slash" topic
Archive::fetch_events_by_topic
```

### getHardSlashEvents

Gets severe slashing-related events.

#### Parameters

[EventsRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| from_block | number | no | Optional starting block height (inclusive) |
| to_block | number | no | Optional ending block height (inclusive) |
| limit | number | no | Optional maximum number of events to return (default: 100) |
| offset | number | no | Optional number of events to skip (default: 0) |

#### Returns

Returns a [ContractEventsResponse](#response-types) object filtered for "hard_slash" events.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid block range or pagination parameters |
| -32603 | Internal error | Database error |
| -32000 | Range too large | Range exceeds maximum (100 blocks) |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getHardSlashEvents",
    "params": {
        "from_block": 1000,
        "to_block": 1010,
        "limit": 10,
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
                "events": [
                    {
                        "target": "0300000000000000000000000000000000000000000000000000000000000000",
                        "event_name": "hard_slash",
                        "data": "0x...",
                        "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
                    }
                ],
                "block_height": "1000",
                "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
            }
        ],
        "total_events": 1
    }
}
```

#### Implementation
- **Source**: `node/src/archive/sqlite.rs`
- **Method**: 
```rust
// Uses fetch_events_by_topic filtered for "hard_slash" topic
Archive::fetch_events_by_topic
```

### getProvisionerChanges

Gets provisioner state changes.

#### Parameters

[ProvisionerChangesRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| from_block | number | no | Optional starting block height (inclusive) |
| to_block | number | no | Optional ending block height (inclusive) |

#### Returns

Returns a [ProvisionerChangesResponse](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid block range |
| -32603 | Internal error | State query error |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getProvisionerChanges",
    "params": {
        "from_block": 1000,
        "to_block": 1010
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "changes": [
            {
                "public_key": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
                "previous": {
                    "amount": "50000000000",
                    "locked_amount": "0",
                    "eligibility": "50",
                    "reward": "100000000",
                    "faults": 0,
                    "hard_faults": 0
                },
                "current": {
                    "amount": "100000000000",
                    "locked_amount": "0",
                    "eligibility": "85",
                    "reward": "500000000",
                    "faults": 0,
                    "hard_faults": 0
                }
            }
        ],
        "from_block": "1000",
        "to_block": "1010"
    }
}
```

#### Implementation
- **Source**: `rusk/src/lib/node/rusk.rs`
- **Method**: 
```rust
Rusk::last_provisioners_change(&self, base_commit: Option<[u8; 32]>)
```

### getContractEvents

Returns contract events matching the specified criteria.

#### Parameters

[ContractEventsRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| contract_id | string | yes | 32-byte contract ID as hex string |
| event_name | string | no | Optional event name filter |
| from_block | number | no | Optional starting block height (inclusive) |
| to_block | number | no | Optional ending block height (inclusive) |
| limit | number | no | Optional maximum number of events to return (default: 100) |
| offset | number | no | Optional number of events to skip (default: 0) |

#### Returns

Returns a [ContractEventsResponse](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid contract ID format or filter parameters |
| -32603 | Internal error | Database error |
| -32000 | Contract not found | Contract doesn't exist |
| -32001 | Range too large | Range exceeds maximum (100 blocks) |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getContractEvents",
    "params": {
        "contract_id": "0200000000000000000000000000000000000000000000000000000000000000",
        "event_name": "transfer",
        "from_block": 1000,
        "to_block": 1010,
        "limit": 10,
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
                "events": [
                    {
                        "target": "0200000000000000000000000000000000000000000000000000000000000000",
                        "event_name": "transfer",
                        "data": "0x...",
                        "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
                    }
                ],
                "block_height": "1000",
                "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
            }
        ],
        "total_events": 1
    }
}
```

#### Implementation
- **Source**: `node/src/archive/sqlite.rs`
- **Method**: 
```rust
// Uses multiple methods to collect events from blocks
Archive::fetch_events_by_topic
```

### getContractEventsByTopic

Returns events filtered by contract ID and event name.

#### Parameters

[ContractEventsRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| contract_id | string | yes | 32-byte contract ID as hex string |
| event_name | string | yes | Event name to filter by |
| from_block | number | no | Optional starting block height (inclusive) |
| to_block | number | no | Optional ending block height (inclusive) |
| limit | number | no | Optional maximum number of events to return (default: 100) |
| offset | number | no | Optional number of events to skip (default: 0) |

#### Returns

Returns a [ContractEventsResponse](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid contract ID format or filter parameters |
| -32603 | Internal error | Database error |
| -32000 | Contract not found | Contract doesn't exist |
| -32001 | Range too large | Range exceeds maximum (100 blocks) |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getContractEventsByTopic",
    "params": {
        "contract_id": "0200000000000000000000000000000000000000000000000000000000000000",
        "event_name": "transfer",
        "from_block": 1000,
        "to_block": 1010,
        "limit": 10,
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
                "events": [
                    {
                        "target": "0200000000000000000000000000000000000000000000000000000000000000",
                        "event_name": "transfer",
                        "data": "0x...",
                        "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
                    }
                ],
                "block_height": "1000",
                "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
            }
        ],
        "total_events": 1
    }
}
```

#### Implementation
- **Source**: `node/src/archive/sqlite.rs`
- **Method**: 
```rust
// Uses fetch_events_by_topic with contract and topic filtering
Archive::fetch_events_by_topic
```

### getContractEventsByBlockHeight

Returns contract events from a specific block height.

#### Parameters

[ContractEventsByBlockHeightRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| height | number | yes | Block height. Non-negative values query the specific height, any negative value returns events from the most recently accepted block |
| contract_id | string | no | Optional 32-byte contract ID as hex string to filter events |

#### Returns

Returns a [BlockEvents](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid contract ID format |
| -32603 | Internal error | Database error |
| -32000 | Block not found | Block at specified height doesn't exist |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getContractEventsByBlockHeight",
    "params": {
        "height": 1000,
        "contract_id": "0200000000000000000000000000000000000000000000000000000000000000"
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "events": [
            {
                "target": "0200000000000000000000000000000000000000000000000000000000000000",
                "event_name": "transfer",
                "data": "0x...",
                "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
            }
        ],
        "block_height": "1000",
        "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/graphql/archive/events.rs`
- **Method**: 
```rust
async fn events_by_height(ctx: &Context<'_>, height: i64) -> OptResult<ContractEvents>
```

### getContractEventsByBlockHash

Returns contract events from a block identified by its hash.

#### Parameters

[ContractEventsByBlockHashRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| block_hash | string | yes | 32-byte block hash as hex string |
| contract_id | string | no | Optional 32-byte contract ID as hex string to filter events |

#### Returns

Returns a [BlockEvents](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid block hash or contract ID format |
| -32603 | Internal error | Database error |
| -32000 | Block not found | Block with specified hash doesn't exist |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getContractEventsByBlockHash",
    "params": {
        "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
        "contract_id": "0200000000000000000000000000000000000000000000000000000000000000"
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "events": [
            {
                "target": "0200000000000000000000000000000000000000000000000000000000000000",
                "event_name": "transfer",
                "data": "0x...",
                "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
            }
        ],
        "block_height": "1000",
        "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/graphql/archive/events.rs`
- **Method**: 
```rust
async fn events_by_hash(ctx: &Context<'_>, hash: String) -> OptResult<ContractEvents>
```

### getContractFinalizedEvents

Returns only finalized events for a specific contract.

#### Parameters

[ContractFinalizedEventsRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| contract_id | string | yes | 32-byte contract ID as hex string |
| limit | number | no | Maximum number of events to return (default: 100) |
| offset | number | no | Number of events to skip (default: 0) |

#### Returns

Returns a [ContractFinalizedEventsResponse](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid contract ID format or pagination parameters |
| -32603 | Internal error | Database error |
| -32000 | Contract not found | Contract doesn't exist |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getContractFinalizedEvents",
    "params": {
        "contract_id": "0200000000000000000000000000000000000000000000000000000000000000",
        "limit": 10,
        "offset": 0
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "events": [
            {
                "target": "0200000000000000000000000000000000000000000000000000000000000000",
                "event_name": "transfer",
                "data": "0x...",
                "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
                "block_height": "1000",
                "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
            }
        ],
        "total": 45
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/graphql/archive/events.rs`
- **Method**: 
```rust
async fn finalized_events_by_contractid(ctx: &Context<'_>, hex_contract_id: String) -> OptResult<ContractEvents>
```

### getContractTransactions

Returns transactions interacting with a specific contract.

#### Parameters

[ContractTransactionsRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| contract_id | string | yes | 32-byte contract ID as hex string |
| from_block | number | no | Optional starting block height (inclusive) |
| to_block | number | no | Optional ending block height (inclusive) |
| limit | number | no | Optional maximum number of transactions to return (default: 100) |
| offset | number | no | Optional number of transactions to skip (default: 0) |

#### Returns

Returns a [ContractTransactionsResponse](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid contract ID format or filter parameters |
| -32603 | Internal error | Database error |
| -32000 | Contract not found | Contract doesn't exist |
| -32001 | Range too large | Range exceeds maximum (100 blocks) |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getContractTransactions",
    "params": {
        "contract_id": "0200000000000000000000000000000000000000000000000000000000000000",
        "from_block": 1000,
        "to_block": 1010,
        "limit": 10,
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
                "transactions": [
                    {
                        "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
                        "type": "Moonlight",
                        "gas_spent": "21000",
                        "success": true,
                        "data": {
                            "sender": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
                            "receiver": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZe",
                            "value": "1000000000",
                            "nonce": "42"
                        }
                    }
                ],
                "block_height": "1000",
                "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
            }
        ],
        "total_transactions": 45
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/graphql/block.rs`
- **Method**: 
```rust
async fn block_txs(ctx: &Context<'_>, last: Option<u64>, range: Option<[u64; 2]>, contract: Option<String>) -> FieldResult<Vec<SpentTransaction>>
```

### getContractTransactionsByBlockHeight

Returns contract transactions from a specific block height.

#### Parameters

[ContractTransactionsByBlockHeightRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| height | number | yes | Block height. Non-negative values query the specific height, any negative value returns transactions from the most recently accepted block |
| contract_id | string | yes | 32-byte contract ID as hex string to filter transactions |

#### Returns

Returns a [BlockTransactions](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid contract ID format |
| -32603 | Internal error | Database error |
| -32000 | Block not found | Block at specified height doesn't exist |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getContractTransactionsByBlockHeight",
    "params": {
        "height": 1000,
        "contract_id": "0200000000000000000000000000000000000000000000000000000000000000"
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
                "type": "Moonlight",
                "gas_spent": "21000",
                "success": true,
                "data": {
                    "sender": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
                    "receiver": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZe",
                    "value": "1000000000",
                    "nonce": "42"
                }
            }
        ],
        "block_height": "1000",
        "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/graphql/block.rs`
- **Method**: 
```rust
async fn block_txs(ctx: &Context<'_>, last: Option<u64>, range: Option<[u64; 2]>, contract: Option<String>) -> FieldResult<Vec<SpentTransaction>>
```

### getContractTransactionsByBlockHash

Returns contract transactions from a block identified by its hash.

#### Parameters

[ContractTransactionsByBlockHashRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| block_hash | string | yes | 32-byte block hash as hex string |
| contract_id | string | yes | 32-byte contract ID as hex string to filter transactions |

#### Returns

Returns a [BlockTransactions](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid block hash or contract ID format |
| -32603 | Internal error | Database error |
| -32000 | Block not found | Block with specified hash doesn't exist |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getContractTransactionsByBlockHash",
    "params": {
        "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
        "contract_id": "0200000000000000000000000000000000000000000000000000000000000000"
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
                "type": "Moonlight",
                "gas_spent": "21000",
                "success": true,
                "data": {
                    "sender": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
                    "receiver": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZe",
                    "value": "1000000000",
                    "nonce": "42"
                }
            }
        ],
        "block_height": "1000",
        "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/graphql/block.rs`
- **Method**: 
```rust
async fn block_txs(ctx: &Context<'_>, last: Option<u64>, range: Option<[u64; 2]>, contract: Option<String>) -> FieldResult<Vec<SpentTransaction>>
```

### getItemAddedEvents

Gets item addition events for contracts.

#### Parameters

[ContractEventsRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| contract_id | string | yes | 32-byte contract ID as hex string |
| from_block | number | no | Optional starting block height (inclusive) |
| to_block | number | no | Optional ending block height (inclusive) |
| limit | number | no | Optional maximum number of events to return (default: 100) |
| offset | number | no | Optional number of events to skip (default: 0) |

#### Returns

Returns a [ContractEventsResponse](#response-types) object filtered for "item-added" events.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid contract ID format or filter parameters |
| -32603 | Internal error | Database error |
| -32000 | Contract not found | Contract doesn't exist |
| -32001 | Range too large | Range exceeds maximum (100 blocks) |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getItemAddedEvents",
    "params": {
        "contract_id": "efda355bc94a3be09006dc90f3714a0ee22c586c5e577e429ef3b5e3e464a8da",
        "from_block": 1000,
        "to_block": 1010,
        "limit": 10,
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
                "events": [
                    {
                        "target": "efda355bc94a3be09006dc90f3714a0ee22c586c5e577e429ef3b5e3e464a8da",
                        "event_name": "item-added",
                        "data": "0x...",
                        "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
                    }
                ],
                "block_height": "1000",
                "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
            }
        ],
        "total_events": 1
    }
}
```

#### Implementation
- **Source**: `node/src/archive/sqlite.rs`
- **Method**: 
```rust
// Uses fetch_events_by_topic filtered for "item-added" topic
Archive::fetch_events_by_topic
```

### getItemRemovedEvents

Gets item removal events for contracts.

#### Parameters

[ContractEventsRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| contract_id | string | yes | 32-byte contract ID as hex string |
| from_block | number | no | Optional starting block height (inclusive) |
| to_block | number | no | Optional ending block height (inclusive) |
| limit | number | no | Optional maximum number of events to return (default: 100) |
| offset | number | no | Optional number of events to skip (default: 0) |

#### Returns

Returns a [ContractEventsResponse](#response-types) object filtered for "item-removed" events.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid contract ID format or filter parameters |
| -32603 | Internal error | Database error |
| -32000 | Contract not found | Contract doesn't exist |
| -32001 | Range too large | Range exceeds maximum (100 blocks) |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getItemRemovedEvents",
    "params": {
        "contract_id": "efda355bc94a3be09006dc90f3714a0ee22c586c5e577e429ef3b5e3e464a8da",
        "from_block": 1000,
        "to_block": 1010,
        "limit": 10,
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
                "events": [
                    {
                        "target": "efda355bc94a3be09006dc90f3714a0ee22c586c5e577e429ef3b5e3e464a8da",
                        "event_name": "item-removed",
                        "data": "0x...",
                        "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
                    }
                ],
                "block_height": "1000",
                "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
            }
        ],
        "total_events": 1
    }
}
```

#### Implementation
- **Source**: `node/src/archive/sqlite.rs`
- **Method**: 
```rust
// Uses fetch_events_by_topic filtered for "item-removed" topic
Archive::fetch_events_by_topic
```

### getItemModifiedEvents

Gets item modification events for contracts.

#### Parameters

[ContractEventsRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| contract_id | string | yes | 32-byte contract ID as hex string |
| from_block | number | no | Optional starting block height (inclusive) |
| to_block | number | no | Optional ending block height (inclusive) |
| limit | number | no | Optional maximum number of events to return (default: 100) |
| offset | number | no | Optional number of events to skip (default: 0) |

#### Returns

Returns a [ContractEventsResponse](#response-types) object filtered for "item-modified" events.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid contract ID format or filter parameters |
| -32603 | Internal error | Database error |
| -32000 | Contract not found | Contract doesn't exist |
| -32001 | Range too large | Range exceeds maximum (100 blocks) |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getItemModifiedEvents",
    "params": {
        "contract_id": "efda355bc94a3be09006dc90f3714a0ee22c586c5e577e429ef3b5e3e464a8da",
        "from_block": 1000,
        "to_block": 1010,
        "limit": 10,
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
                "events": [
                    {
                        "target": "efda355bc94a3be09006dc90f3714a0ee22c586c5e577e429ef3b5e3e464a8da",
                        "event_name": "item-modified",
                        "data": "0x...",
                        "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
                    }
                ],
                "block_height": "1000",
                "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
            }
        ],
        "total_events": 1
    }
}
```

#### Implementation
- **Source**: `node/src/archive/sqlite.rs`
- **Method**: 
```rust
// Uses fetch_events_by_topic filtered for "item-modified" topic
Archive::fetch_events_by_topic
```

### syncContract

Triggers contract sync operation.

#### Parameters

[ContractSyncRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| contract_id | string | yes | 32-byte contract ID as hex string |

#### Returns

Returns a success message.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid contract ID format |
| -32603 | Internal error | Sync operation error |
| -32000 | Contract not found | Contract doesn't exist |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "syncContract",
    "params": {
        "contract_id": "efda355bc94a3be09006dc90f3714a0ee22c586c5e577e429ef3b5e3e464a8da"
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "success": true,
        "message": "Contract sync triggered successfully"
    }
}
```

#### Implementation
- This would use contract call functionality through the RUES on topic "sync"

### getNextBlockWithPhoenixTransaction

Gets the height of the next block containing a Phoenix transaction after the specified height.

#### Parameters

[NextPhoenixBlockRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| from_height | number | yes | Starting block height to search from |

#### Returns

Returns a [NextPhoenixBlockResponse](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid height (negative) |
| -32603 | Internal error | Database error |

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
    "result": {
        "height": "1002"
    }
}

// Response when not found
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "height": null
    }
}
```

#### Implementation
- **Source**: `node/src/archive/sqlite.rs`
- **Method**: 
```rust
Archive::next_phoenix(&self, block_height: i64)
```

## Implementation Notes

### Contract Query Processing

1. Parameter Encoding for Contract Calls:
   - Parameters must be encoded according to the contract's ABI
   - Basic types:
     - Numbers: Encoded as little-endian bytes
     - Strings: Encoded as UTF-8 bytes with length prefix
     - Addresses: Base58-decoded to bytes
     - Booleans: Encoded as single byte (0 or 1)
   - Complex types:
     - Arrays: Encoded with length prefix
     - Structs: Fields encoded in order defined by ABI

2. Response Processing:
   - Contract response bytes are decoded according to the method's return type
   - Error responses include detailed error message and code
   - Large numeric values returned as strings to avoid precision loss

3. Caching:
   - Read-only contract query results can be cached
   - Cache invalidation on block updates
   - Separate caches for different contracts

### Contract Event Handling

1. Event Filtering:
   - Events can be filtered by contract ID, event name, and block range
   - Event name filtering is case-sensitive
   - Block range is inclusive of both ends

2. Event Data Deserialization:
   - Event data is deserialized based on event name
   - Common event names (transfer, deposit, etc.) have predefined schemas
   - Custom event data may require contract-specific parsing
   - All numeric values are converted to strings for consistency

3. Pagination:
   - Event queries support limit and offset parameters
   - Maximum limit may be enforced (typically 100)
   - Total count provided for client-side pagination

### Contract Transaction Processing

1. Transaction Filtering:
   - Transactions can be filtered by contract ID and block range
   - Only transactions interacting with the specified contract are returned
   - Transactions in pending state (mempool) are not included

2. Transaction Data Format:
   - Moonlight transactions include sender, receiver, value, and nonce
   - Phoenix transactions include nullifiers and outputs
   - All transaction details include gas spent and success status

3. Rate Limiting:
   - Contract transaction queries are more resource-intensive
   - Stricter rate limits may apply (typically 40 requests per minute)
   - Consider implementing response caching for popular queries
