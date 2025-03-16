# Contract Methods

All contract-related methods follow JSON-RPC 2.0 specification and require HTTP POST requests to the endpoint.

## Rate Limiting

- Maximum 100 requests per minute per IP for read-only contract calls
- Maximum 60 requests per minute per IP for event queries
- Maximum 40 requests per minute per IP for transaction history
- Maximum 20 requests per minute per IP for Moonlight history

## Methods

### callContractMethod

Executes a read-only contract method.

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| contract_id | string | yes | Contract ID as hex-encoded 32-byte string |
| method | string | yes | Contract method name |
| parameters | object | no | Method parameters as a JSON object. Structure depends on the contract method being called |

#### Returns

Returns method execution result:
```typescript
{
    "success": boolean,
    "result": any,       // Method-specific return value as JSON
    "error"?: string    // present if execution failed
}
```

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid contract ID or parameters format |
| -32603 | Internal error | Execution error |
| -32000 | Contract not found | Contract doesn't exist |
| -32001 | Method not found | Contract method doesn't exist |

#### Examples

```json
// Request for a token balance
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "callContractMethod",
    "params": {
        "contract_id": "0200000000000000000000000000000000000000000000000000000000000000",
        "method": "get_balance",
        "parameters": {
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
            "balance": "100000"
        }
    }
}

// Request for token metadata
{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "callContractMethod",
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
            "name": "Test Token",
            "symbol": "TEST",
            "decimals": 18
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

#### Implementation Notes

Contract parameter encoding process:

1. Parameter Preparation:
   - JSON parameters are validated against the contract method's schema
   - Each parameter is converted to its appropriate binary format according to the contract ABI
   - Complex types (structs, arrays) are recursively encoded

2. ABI Encoding:
   - Parameters are encoded according to the contract's ABI specification
   - Base types encoding:
     - Numbers: encoded as fixed-size little-endian bytes
     - Strings: encoded as length-prefixed UTF-8 bytes
     - Addresses: decoded from base58 to bytes
     - Booleans: encoded as single byte (0 or 1)
   - Complex types encoding:
     - Arrays: encoded as length prefix followed by encoded elements
     - Objects: encoded according to their field order in the ABI

3. Call Preparation:
   - Method name and encoded parameters are combined into the call data
   - Call data is hex-encoded before being passed to the Rusk method
   - Contract ID is validated and converted to bytes

4. Response Processing:
   - Raw response bytes are decoded according to the method's return type
   - Decoded data is converted to appropriate JSON types
   - Error responses are parsed and converted to user-friendly messages

Example of internal parameter encoding:
```rust
// For the get_balance example above:
// 1. Address is decoded from base58
let address_bytes = bs58::decode("DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd").into_vec()?;

// 2. Parameters are encoded according to ABI
let mut call_data = Vec::new();
call_data.extend(b"get_balance");  // method name
call_data.extend(address_bytes);    // encoded address parameter

// 3. Data is hex-encoded for Rusk call
let hex_data = hex::encode(call_data);
```

### getContractDataByTopic

Returns contract data for a specific topic.

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| contract_id | string | yes | Contract ID as hex-encoded 32-byte string |
| topic | string | yes | Data topic to query |

#### Returns

Returns contract data:
```typescript
{
    "success": boolean,
    "data": string,     // hex-encoded data
    "error"?: string    // present if query failed
}
```

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid contract ID format |
| -32603 | Internal error | Query error |
| -32000 | Contract not found | Contract doesn't exist |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getContractDataByTopic",
    "params": {
        "contract_id": "0200000000000000000000000000000000000000000000000000000000000000",
        "topic": "state"
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "success": true,
        "data": "0x..."
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/rusk.rs`
- **Method**: 
```rust
fn handle_contract_query(&self, contract: &str, topic: &str, data: &[u8], feeder: bool)
```

### getContractEventsByBlockHeight

Returns contract events from a specific block height.

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| block_height | number | yes | Block height |
| contract_id | string | no | Filter by contract ID (hex-encoded 32-byte string) |

#### Returns

Returns an array of contract events:
```typescript
{
    "events": [
        {
            "target": string,     // hex-encoded contract ID
            "topic": string,      // event topic
            "data": string,       // hex-encoded event data
            "origin": string      // hex-encoded transaction hash
        }
    ],
    "block_height": number,
    "block_hash": string         // hex-encoded block hash
}
```

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid height or contract ID format |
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
        "block_height": 1000,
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
                "topic": "transfer",
                "data": "0x...",
                "origin": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
            }
        ],
        "block_height": 1000,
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

### getLatestContractEvents

Returns contract events from the latest block.

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| contract_id | string | no | Filter by contract ID (hex-encoded 32-byte string) |

#### Returns

Returns an array of contract events (same structure as `getContractEventsByBlockHeight`).

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid contract ID format |
| -32603 | Internal error | Database error |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getLatestContractEvents",
    "params": {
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
                "topic": "transfer",
                "data": "0x...",
                "origin": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
            }
        ],
        "block_height": 1050,
        "block_hash": "9f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624b"
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/graphql/archive/events.rs`
- **Method**: 
```rust
// height = -1
async fn events_by_height(ctx: &Context<'_>, height: i64) -> OptResult<ContractEvents>
```

### getContractEventsByBlockHash

Returns contract events from a block identified by its hash.

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| block_hash | string | yes | Block hash as hex-encoded 32-byte string |
| contract_id | string | no | Filter by contract ID (hex-encoded 32-byte string) |

#### Returns

Returns an array of contract events:
```typescript
{
    "events": [
        {
            "target": string,     // hex-encoded contract ID
            "topic": string,      // event topic
            "data": string,       // hex-encoded event data
            "origin": string      // hex-encoded transaction hash
        }
    ],
    "block_height": number,
    "block_hash": string         // hex-encoded block hash
}
```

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
                "topic": "transfer",
                "data": "0x...",
                "origin": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
            }
        ],
        "block_height": 1000,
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

### getContractEventsByBlocksRange

Returns contract events from blocks within the specified height range.

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| start_height | number | yes | Starting block height (inclusive) |
| end_height | number | yes | Ending block height (inclusive) |
| contract_id | string | no | Filter by contract ID (hex-encoded 32-byte string) |

#### Returns

Returns an array of contract events grouped by blocks:
```typescript
{
    "blocks": [
        {
            "events": [
                {
                    "target": string,     // hex-encoded contract ID
                    "topic": string,      // event topic
                    "data": string,       // hex-encoded event data
                    "origin": string      // hex-encoded transaction hash
                }
            ],
            "block_height": number,
            "block_hash": string         // hex-encoded block hash
        }
    ]
}
```

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid height range or contract ID format |
| -32603 | Internal error | Database error |
| -32000 | Range too large | Range exceeds maximum (100 blocks) |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getContractEventsByBlocksRange",
    "params": {
        "start_height": 1000,
        "end_height": 1010,
        "contract_id": "0200000000000000000000000000000000000000000000000000000000000000"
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
                        "topic": "transfer",
                        "data": "0x...",
                        "origin": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
                    }
                ],
                "block_height": 1000,
                "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
            }
        ]
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/graphql/archive/events.rs`
- **Method**: 
```rust
// Uses events_by_height in a loop
async fn events_by_height(ctx: &Context<'_>, height: i64) -> OptResult<ContractEvents>
```

### getContractFinalizedEvents

Returns only finalized events for a specific contract.

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| contract_id | string | yes | Contract ID as hex-encoded 32-byte string |
| limit | number | no | Maximum number of events to return (default: 100) |
| offset | number | no | Number of events to skip (default: 0) |

#### Returns

Returns an array of finalized contract events:
```typescript
{
    "events": [
        {
            "target": string,     // hex-encoded contract ID
            "topic": string,      // event topic
            "data": string,       // hex-encoded event data
            "origin": string,     // hex-encoded transaction hash
            "block_height": number,
            "block_hash": string  // hex-encoded block hash
        }
    ],
    "total": number              // total number of events available
}
```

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
                "topic": "transfer",
                "data": "0x...",
                "origin": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
                "block_height": 1000,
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

### getContractTransactionsByBlockHeight

Returns contract transactions from a specific block height.

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| block_height | number | yes | Block height |
| contract_id | string | yes | Contract ID as hex-encoded 32-byte string |

#### Returns

Returns an array of transactions involving the contract:
```typescript
{
    "transactions": [
        {
            "id": string,              // transaction hash
            "type": string,            // "Moonlight" or "Phoenix"
            "gas_spent": number,
            "success": boolean,
            "error"?: string,          // present if success is false
            "inner": {
                // Transaction-specific data
                // For Moonlight transactions:
                "sender"?: string,      // base58-encoded address
                "receiver"?: string,    // base58-encoded address
                "value"?: number,
                "nonce"?: number,
                // For Phoenix transactions:
                "nullifiers"?: string[],
                "outputs"?: string[]
            }
        }
    ],
    "block_height": number,
    "block_hash": string              // hex-encoded block hash
}
```

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid height or contract ID format |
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
        "block_height": 1000,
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
                "id": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
                "type": "Moonlight",
                "gas_spent": 21000,
                "success": true,
                "inner": {
                    "sender": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
                    "receiver": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZe",
                    "value": 1000000000,
                    "nonce": 42
                }
            }
        ],
        "block_height": 1000,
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

### getLatestContractTransactions

Returns contract transactions from the latest block.

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| contract_id | string | yes | Contract ID as hex-encoded 32-byte string |

#### Returns

Returns an array of transactions involving the contract (same structure as `getContractTransactionsByBlockHeight`).

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid contract ID format |
| -32603 | Internal error | Database error |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getLatestContractTransactions",
    "params": {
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
                "id": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
                "type": "Moonlight",
                "gas_spent": 21000,
                "success": true,
                "inner": {
                    "sender": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
                    "receiver": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZe",
                    "value": 1000000000,
                    "nonce": 42
                }
            }
        ],
        "block_height": 1050,
        "block_hash": "9f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624b"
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

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| block_hash | string | yes | Block hash as hex-encoded 32-byte string |
| contract_id | string | yes | Contract ID as hex-encoded 32-byte string |

#### Returns

Returns an array of transactions involving the contract (same structure as `getContractTransactionsByBlockHeight`).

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
                "id": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
                "type": "Moonlight",
                "gas_spent": 21000,
                "success": true,
                "inner": {
                    "sender": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
                    "receiver": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZe",
                    "value": 1000000000,
                    "nonce": 42
                }
            }
        ],
        "block_height": 1000,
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

### getContractTransactionsByBlocksRange

Returns contract transactions from blocks within the specified height range.

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| start_height | number | yes | Starting block height (inclusive) |
| end_height | number | yes | Ending block height (inclusive) |
| contract_id | string | yes | Contract ID as hex-encoded 32-byte string |

#### Returns

Returns an array of transactions grouped by blocks:
```typescript
{
    "blocks": [
        {
            "transactions": [
                {
                    "id": string,
                    "type": string,
                    "gas_spent": number,
                    "success": boolean,
                    "error"?: string,
                    "inner": object
                }
            ],
            "block_height": number,
            "block_hash": string
        }
    ]
}
```

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid height range or contract ID format |
| -32603 | Internal error | Database error |
| -32000 | Range too large | Range exceeds maximum (100 blocks) |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getContractTransactionsByBlocksRange",
    "params": {
        "start_height": 1000,
        "end_height": 1010,
        "contract_id": "0200000000000000000000000000000000000000000000000000000000000000"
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
                        "id": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
                        "type": "Moonlight",
                        "gas_spent": 21000,
                        "success": true,
                        "inner": {
                            "sender": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
                            "receiver": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZe",
                            "value": 1000000000,
                            "nonce": 42
                        }
                    }
                ],
                "block_height": 1000,
                "block_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a"
            }
        ]
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/graphql/block.rs`
- **Method**: 
```rust
async fn block_txs(ctx: &Context<'_>, last: Option<u64>, range: Option<[u64; 2]>, contract: Option<String>) -> FieldResult<Vec<SpentTransaction>>
```

### getMoonlightTransactionsByContract

Returns Moonlight transactions history for a specific contract.

#### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| contract_id | string | yes | Contract ID as hex-encoded 32-byte string |
| ordering | string | no | Sort order: "asc" (default) or "desc" |
| limit | number | no | Maximum number of transactions to return (default: 100) |
| offset | number | no | Number of transactions to skip (default: 0) |

#### Returns

Returns an array of Moonlight transactions involving the contract:
```typescript
{
    "transactions": [
        {
            "events": [
                {
                    "target": string,     // hex-encoded contract ID
                    "topic": string,      // "moonlight", "deposit", "withdraw", etc.
                    "data": {
                        "sender": string,    // base58-encoded address
                        "receiver": string,  // base58-encoded address
                        "value": number,
                        "memo"?: string     // hex-encoded memo if present
                    }
                }
            ],
            "origin": string,            // hex-encoded transaction hash
            "block_height": number      // height of containing block
        }
    ],
    "total": number                    // total number of transactions available
}
```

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
    "method": "getMoonlightTransactionsByContract",
    "params": {
        "contract_id": "0200000000000000000000000000000000000000000000000000000000000000",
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
                        "topic": "moonlight",
                        "data": {
                            "sender": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
                            "receiver": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZe",
                            "value": 1000000000,
                            "memo": "48656c6c6f20776f726c64"
                        }
                    }
                ],
                "origin": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
                "block_height": 1000
            }
        ],
        "total": 45
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/graphql/archive/moonlight.rs`
- **Method**: 
```rust
async fn full_moonlight_history(ctx: &Context<'_>, address: String, ordering: Option<String>) -> OptResult<DeserializedMoonlightGroups>
```

#### Implementation Notes

1. Transaction Data Processing:
   - Events are grouped by transaction
   - Each transaction can have multiple related events
   - Common event topics:
     - `moonlight`: Basic transfer event
     - `deposit`: Contract deposit event
     - `withdraw`: Contract withdrawal event
     - `convert`: Asset conversion event

2. Event Data Deserialization:
   - Raw event data is deserialized into typed structures
   - Addresses are converted to base58 format
   - Numeric values are properly decoded from bytes
   - Memos are hex-encoded for consistency

3. Ordering:
   - Default ascending order (oldest first)
   - Descending order available (newest first)
   - Ordering applies to block height

4. Pagination:
   - Implemented through limit and offset
   - Maximum limit may be enforced by the node
   - Total count provided for UI pagination
