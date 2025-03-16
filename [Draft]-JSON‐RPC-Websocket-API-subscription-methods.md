
# WebSocket Methods

## Table of Contents

- [Types](#types)
  - [Type Conventions](#type-conventions)
  - [Request Types](#request-types)
  - [Response Types](#response-types)
- [Methods](#methods)
  - [Block Event Subscriptions](#block-event-subscriptions)
    - [subscribeBlockAcceptance](#subscribeblockacceptance)
    - [subscribeBlockFinalization](#subscribeblockfinalization)
    - [subscribeChainReorganization](#subscribechainreorganization)
  - [Contract Event Subscriptions](#contract-event-subscriptions)
    - [subscribeContractEvents](#subscribecontractevents)
    - [subscribeContractTransferEvents](#subscribecontracttransferevents)
  - [Mempool Event Subscriptions](#mempool-event-subscriptions)
    - [subscribeMempoolAcceptance](#subscribemempoolacceptance)
    - [subscribeMempoolEvents](#subscribemempoolevents)
  - [Subscription Management](#subscription-management)
    - [unsubscribe](#unsubscribe)
    - [getSubscriptionStatus](#getsubscriptionstatus)
- [Implementation Notes](#implementation-notes)
  - [Session Management](#session-management)
  - [Event Delivery](#event-delivery)
  - [Error Handling](#error-handling)

## WebSocket Protocol

The WebSocket methods provide real-time event streaming capabilities for blockchain events. Unlike HTTP-based methods, WebSocket methods establish a persistent connection that enables server-to-client push notifications for subscribed events.

## Types

> NOTE: Some field names in this API documentation differ from their internal Rusk codebase counterparts to provide better clarity and consistency with other API methods:
> 
> 1. Field name changes:
>    - BlockHeader:
>      - `generator_bls_pubkey` → `validator`: More intuitive for block validator's key
>      - `prev_block_hash` → `previous_hash`: More descriptive
>      - `txroot` → `transactions_root`: More explicit
>      - `iteration` → `sequence`: More descriptive for block sequence
>    - Transaction:
>      - `id` → `tx_hash`: More explicit and consistent with transaction methods
>      - `inner` → `transaction_data`: Better describes content
>    - Event:
>      - `topic` → `event_name`: Consistent with contract methods
>      - `origin` → `tx_hash`: Consistent naming for transaction references
>
> 2. Format standardization:
>    - All numeric values that can exceed JavaScript's safe integer range (2^53-1) are represented as strings
>    - All binary data uses consistent encoding (hex for most fields, base58 for public keys)
>    - Timestamps are represented as Unix epoch seconds

### Type Conventions

- All hashes are hex-encoded strings
- Addresses and public keys are base58-encoded
- Large numeric values are represented as strings to prevent precision loss
- All timestamps are Unix epoch seconds

### Request Types

```typescript
// Core JSON-RPC request structure
interface JsonRpcRequest {
    jsonrpc: "2.0";
    id: number;
    method: string;
    params?: any;
}

// Base subscription request - common fields for all subscription types
interface SubscriptionRequestBase {
    jsonrpc: "2.0";
    id: number;
}

// Block event subscription requests
interface BlockSubscriptionRequest extends SubscriptionRequestBase {
    method: "subscribeBlockAcceptance" | "subscribeBlockFinalization" | "subscribeChainReorganization";
    params: {
        include_txs?: boolean;       // Include full transaction details (only for subscribeBlockAcceptance)
    };
}

// Contract event subscription requests
interface ContractSubscriptionRequest extends SubscriptionRequestBase {
    method: "subscribeContractEvents" | "subscribeContractTransferEvents";
    params: {
        contract_id: string;         // Hex-encoded 32-byte contract ID
        event_names?: string[];      // Optional array of event names to filter by (only for subscribeContractEvents)
        include_metadata?: boolean;  // Include additional event metadata (default: false)
        min_amount?: string;         // Optional minimum amount filter as numeric string (only for subscribeContractTransferEvents)
    };
}

// Mempool event subscription requests
interface MempoolSubscriptionRequest extends SubscriptionRequestBase {
    method: "subscribeMempoolAcceptance" | "subscribeMempoolEvents";
    params: {
        contract_id?: string;        // Optional hex-encoded 32-byte contract ID to filter by
        include_details?: boolean;   // Include full transaction details (default: false) (only for subscribeMempoolAcceptance)
    };
}

// Subscription management requests
interface UnsubscribeRequest extends JsonRpcRequest {
    method: "unsubscribe";
    params: {
        subscription_id: string;     // ID of subscription to cancel
    };
}

interface SubscriptionStatusRequest extends JsonRpcRequest {
    method: "getSubscriptionStatus";
    params: {
        subscription_id: string;     // ID of subscription to check
    };
}
```

### Response Types

```typescript
// Core JSON-RPC response structure
interface JsonRpcResponse {
    jsonrpc: "2.0";
    id: number;
    result?: any;
    error?: {
        code: number;
        message: string;
        data?: any;
    };
}

// Subscription response (initial confirmation)
interface SubscriptionResponse {
    jsonrpc: "2.0";
    id: number;
    result: string;  // Subscription ID
}

// Event notification (server-to-client)
interface EventNotification {
    jsonrpc: "2.0";
    id: null;                    // Explicitly null for notifications
    method: "subscription";
    params: {
        subscription: string;    // Subscription ID
        result: EventResult;     // Event-specific data structure
    };
}

// Block header structure
interface BlockHeader {
    version: number;               // Protocol version number
    height: string;                // Block height as numeric string
    previous_hash: string;         // Previous block hash as hex string
    timestamp: number;             // Unix timestamp in seconds
    hash: string;                  // Block hash as hex string
    state_hash: string;            // State hash as hex string
    validator: string;             // Validator's BLS public key as base58 string
    transactions_root: string;     // Transactions merkle root as hex string
    gas_limit: string;             // Maximum gas allowed as numeric string
    seed: string;                  // Random seed as hex string
    sequence: number;              // Block sequence number in consensus round
}

// Transaction structure
interface Transaction {
    tx_hash: string;               // Transaction hash as hex string
    version: number;               // Protocol version number
    type: "Moonlight" | "Phoenix"; // Transaction type
    gas_limit: string;             // Gas limit as numeric string
    gas_price: string;             // Gas price as numeric string
    gas_spent?: string;            // Gas spent as numeric string (for executed txs)
    transaction_data: MoonlightTxData | PhoenixTxData;
}

// Moonlight transaction data
interface MoonlightTxData {
    sender: string;                // Base58-encoded BLS public key
    receiver?: string;             // Optional base58-encoded BLS public key
    value?: string;                // Optional amount as numeric string
    nonce: string;                 // Nonce as numeric string
    memo?: string;                 // Optional hex-encoded memo
    call?: ContractCall;           // Optional contract call
}

// Phoenix transaction data
interface PhoenixTxData {
    nullifiers: string[];          // Array of hex-encoded nullifiers
    outputs: string[];             // Array of hex-encoded outputs
    fee?: string;                  // Optional fee as numeric string
    proof: string;                 // Hex-encoded proof
    call?: ContractCall;           // Optional contract call
}

// Contract call structure
interface ContractCall {
    contract_id: string;           // Hex-encoded 32-byte contract ID
    function: string;              // Function name
    args: string;                  // Hex-encoded arguments
}

// Event types
type EventResult = 
    | BlockAcceptanceEvent
    | BlockFinalizationEvent
    | ChainReorganizationEvent
    | ContractEvent
    | MempoolAcceptanceEvent
    | MempoolRemovalEvent;

// Block acceptance event
interface BlockAcceptanceEvent {
    type: "accepted";
    block: {
        header: BlockHeader;
        transactions?: Transaction[];  // Present if include_txs=true
        transactions_count: number;
        reward: string;                // Block reward as numeric string
        fees: string;                  // Total fees as numeric string
        gas_spent: string;             // Total gas spent as numeric string
    };
}

// Block finalization event
interface BlockFinalizationEvent {
    type: "finalized";
    block: {
        hash: string;                  // Block hash as hex string
        height: string;                // Block height as numeric string
        timestamp: number;             // Finalization timestamp
        consensus_round: number;       // Consensus round number
    };
}

// Chain reorganization event
interface ChainReorganizationEvent {
    type: "reverted";
    block: {
        hash: string;                  // Block hash as hex string
        height: string;                // Block height as numeric string
        previous_hash?: string;        // New parent block hash
    };
}

// Contract event
interface ContractEvent {
    contract_id: string;               // Contract ID as hex string
    event_name: string;                // Event name
    data: string;                      // Event data as hex string
    tx_hash: string;                   // Transaction hash as hex string
    block_height: string;              // Block height as numeric string
    metadata?: {                       // Present if include_metadata=true
        timestamp: number;             // Block timestamp
        index: number;                 // Event index in transaction
        transaction: {
            type: "Moonlight" | "Phoenix";
            gas_spent: string;         // Gas spent as numeric string
            success: boolean;
            error?: string;            // Present if success is false
        };
    };
}

// Contract transfer event (specialized)
interface ContractTransferEvent {
    contract_id: string;               // Contract ID as hex string
    event_name: "transfer";            // Always "transfer"
    data: {
        sender: string;                // Base58-encoded address
        receiver: string;              // Base58-encoded address
        amount: string;                // Amount as numeric string
        memo?: string;                 // Optional hex-encoded memo
    };
    tx_hash: string;                   // Transaction hash as hex string
    block_height: string;              // Block height as numeric string
    metadata?: {                       // Present if include_metadata=true
        timestamp: number;             // Block timestamp
        index: number;                 // Event index in transaction
        nonce?: string;                // Present for Moonlight, as numeric string
    };
}

// Mempool acceptance event
interface MempoolAcceptanceEvent {
    type: "included";
    transaction: {
        tx_hash: string;               // Transaction hash as hex string
        version: number;               // Protocol version
        gas_price: string;             // Gas price as numeric string
        gas_limit: string;             // Gas limit as numeric string
        type: "Moonlight" | "Phoenix"; // Transaction type
        details?: {                    // Present if include_details=true
            // Varies based on transaction type
            // See MoonlightTxData and PhoenixTxData
        };
        metadata?: {
            timestamp: number;         // Acceptance timestamp
        };
    };
}

// Mempool removal event
interface MempoolRemovalEvent {
    type: "removed";
    transaction: {
        tx_hash: string;               // Transaction hash as hex string
        reason: "executed" | "replaced" | "expired" | "invalid";
        metadata?: {
            timestamp: number;         // Removal timestamp
            replacement_tx_hash?: string; // Present for "replaced" reason
            error?: string;            // Present for "invalid" reason
        };
    };
}

// Subscription status response
interface SubscriptionStatusResponse {
    jsonrpc: "2.0";
    id: number;
    result: {
        active: boolean;               // true if subscription is active
        events_processed: number;      // Number of events processed
        events_dropped: number;        // Number of events dropped
        last_event_time?: number;      // Timestamp of last event
        throttled: boolean;            // true if rate limiting is active
    };
}

// Unsubscribe response
interface UnsubscribeResponse {
    jsonrpc: "2.0";
    id: number;
    result: boolean;                   // true if unsubscription was successful
}
```

## Methods

### Block Event Subscriptions

### subscribeBlockAcceptance

Subscribes to new block acceptance events.

#### Parameters

[BlockSubscriptionRequest](#request-types) with:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| include_txs | boolean | no | Include full transaction details (default: false) |

#### Returns

Upon subscription, returns a subscription ID string. Subsequently sends [BlockAcceptanceEvent](#response-types) notifications.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid subscription parameters |
| -32603 | Internal error | Internal subscription error |
| -32000 | Subscription failed | Unable to create subscription |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "subscribeBlockAcceptance",
    "params": {
        "include_txs": true
    }
}

// Response (initial)
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": "subscription_id_1"
}

// Notification (subsequent)
{
    "jsonrpc": "2.0",
    "id": null,
    "method": "subscription",
    "params": {
        "subscription": "subscription_id_1",
        "result": {
            "type": "accepted",
            "block": {
                "header": {
                    "version": 1,
                    "height": "1000",
                    "timestamp": 1650000000,
                    "hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
                    "previous_hash": "6a4bd159d2f1c89cb51042f5025b4f957377b6a62777c8f8186fb8a0a9b69d93",
                    "state_hash": "8f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624b",
                    "validator": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
                    "transactions_root": "9f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624c",
                    "gas_limit": "1000000",
                    "seed": "af42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624d",
                    "sequence": 0
                },
                "transactions": [
                    {
                        "tx_hash": "cf42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624e",
                        "version": 1,
                        "type": "Moonlight",
                        "gas_limit": "50000",
                        "gas_price": "1000",
                        "gas_spent": "45000",
                        "transaction_data": {
                            "sender": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
                            "receiver": "DV5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZe",
                            "value": "1000000000",
                            "nonce": "5",
                            "call": {
                                "contract_id": "0200000000000000000000000000000000000000000000000000000000000000",
                                "function": "transfer",
                                "args": "deadbeef"
                            }
                        }
                    }
                ],
                "transactions_count": 1,
                "reward": "500000000",
                "fees": "45000000",
                "gas_spent": "45000"
            }
        }
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http.rs` and `rusk/rusk/src/lib/http/event.rs` 
- **Process**:
  1. WebSocket connection is established
  2. Client subscribes to block events 
  3. Server processes block events from `node_receiver`
  4. Events are converted to JSON and sent over WebSocket
- **Related Events**: 
  ```rust
  // Uses node_data::events::Event
  ```

### subscribeBlockFinalization

Subscribes to block finalization events.

#### Parameters

[BlockSubscriptionRequest](#request-types) with no additional parameters.

#### Returns

Upon subscription, returns a subscription ID string. Subsequently sends [BlockFinalizationEvent](#response-types) notifications.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid subscription parameters |
| -32603 | Internal error | Internal subscription error |
| -32000 | Subscription failed | Unable to create subscription |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "subscribeBlockFinalization",
    "params": {}
}

// Response (initial)
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": "subscription_id_2"
}

// Notification (subsequent)
{
    "jsonrpc": "2.0",
    "id": null,
    "method": "subscription",
    "params": {
        "subscription": "subscription_id_2",
        "result": {
            "type": "finalized",
            "block": {
                "hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
                "height": "1000",
                "timestamp": 1650000120,
                "consensus_round": 4
            }
        }
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http.rs` and `rusk/rusk/src/lib/http/event.rs`
- **Process**:
  1. WebSocket connection is established
  2. Client subscribes to block state change events
  3. Server processes block state changes from `node_receiver`
  4. State change events are converted to JSON and sent over WebSocket
- **Related Events**:
  ```rust
  // Uses node_data::events::Event with block state change events
  ```

### subscribeChainReorganization

Subscribes to chain reorganization events.

#### Parameters

[BlockSubscriptionRequest](#request-types) with no additional parameters.

#### Returns

Upon subscription, returns a subscription ID string. Subsequently sends [ChainReorganizationEvent](#response-types) notifications.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid subscription parameters |
| -32603 | Internal error | Internal subscription error |
| -32000 | Subscription failed | Unable to create subscription |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "subscribeChainReorganization",
    "params": {}
}

// Response (initial)
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": "subscription_id_3"
}

// Notification (subsequent)
{
    "jsonrpc": "2.0",
    "id": null,
    "method": "subscription",
    "params": {
        "subscription": "subscription_id_3",
        "result": {
            "type": "reverted",
            "block": {
                "hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
                "height": "1000",
                "previous_hash": "6a4bd159d2f1c89cb51042f5025b4f957377b6a62777c8f8186fb8a0a9b69d93"
            }
        }
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http.rs` and `rusk/rusk/src/lib/http/event.rs`
- **Process**:
  1. WebSocket connection is established
  2. Client subscribes to chain reorg events
  3. Server processes chain reorg events from `node_receiver`
  4. Reorg events are converted to JSON and sent over WebSocket
- **Related Events**:
  ```rust
  // Uses node_data::events::Event with reverted block events
  ```

### Contract Event Subscriptions

### subscribeContractEvents

Subscribes to events from a specific contract.

#### Parameters

[ContractSubscriptionRequest](#request-types) with:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| contract_id | string | yes | Hex-encoded 32-byte contract ID |
| event_names | string[] | no | Optional array of event names to filter by |
| include_metadata | boolean | no | Include additional event metadata (default: false) |

#### Returns

Upon subscription, returns a subscription ID string. Subsequently sends [ContractEvent](#response-types) notifications.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid contract ID or parameters |
| -32603 | Internal error | Internal subscription error |
| -32000 | Subscription failed | Unable to create subscription |
| -32004 | Contract not found | Specified contract doesn't exist |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "subscribeContractEvents",
    "params": {
        "contract_id": "0200000000000000000000000000000000000000000000000000000000000000",
        "event_names": ["transfer"],
        "include_metadata": true
    }
}

// Response (initial)
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": "subscription_id_4"
}

// Notification (subsequent)
{
    "jsonrpc": "2.0",
    "id": null,
    "method": "subscription",
    "params": {
        "subscription": "subscription_id_4",
        "result": {
            "contract_id": "0200000000000000000000000000000000000000000000000000000000000000",
            "event_name": "transfer",
            "data": "...", // Hex-encoded event data
            "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
            "block_height": "1000",
            "metadata": {
                "timestamp": 1650000000,
                "index": 0,
                "transaction": {
                    "type": "Moonlight",
                    "gas_spent": "45000",
                    "success": true
                }
            }
        }
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http.rs` and `rusk/rusk/src/lib/http/event.rs`
- **Process**:
  1. WebSocket connection is established
  2. Client subscribes to contract events with specific contract ID
  3. Server filters contract events based on contract ID and event names
  4. Contract events are converted to JSON and sent over WebSocket
- **Related Events**:
  ```rust
  // Uses node_data::events::contract::ContractEvent
  ```

### subscribeContractTransferEvents

Subscribes to transfer events from a specific contract with decoded transfer data.

#### Parameters

[ContractSubscriptionRequest](#request-types) with:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| contract_id | string | yes | Hex-encoded 32-byte contract ID |
| min_amount | string | no | Optional minimum amount filter as a numeric string |
| include_metadata | boolean | no | Include additional event metadata (default: false) |

#### Returns

Upon subscription, returns a subscription ID string. Subsequently sends [ContractTransferEvent](#response-types) notifications.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid contract ID or parameters |
| -32603 | Internal error | Internal subscription error |
| -32000 | Subscription failed | Unable to create subscription |
| -32004 | Contract not found | Specified contract doesn't exist |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "subscribeContractTransferEvents",
    "params": {
        "contract_id": "0200000000000000000000000000000000000000000000000000000000000000",
        "min_amount": "1000000000",
        "include_metadata": true
    }
}

// Response (initial)
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": "subscription_id_5"
}

// Notification (subsequent)
{
    "jsonrpc": "2.0",
    "id": null,
    "method": "subscription",
    "params": {
        "subscription": "subscription_id_5",
        "result": {
            "contract_id": "0200000000000000000000000000000000000000000000000000000000000000",
            "event_name": "transfer",
            "data": {
                "sender": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
                "receiver": "DV5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZe",
                "amount": "1000000000",
                "memo": "48656c6c6f20776f726c64"
            },
            "tx_hash": "7f42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624a",
            "block_height": "1000",
            "metadata": {
                "timestamp": 1650000000,
                "index": 0,
                "nonce": "5"
            }
        }
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http.rs` and `rusk/rusk/src/lib/http/event.rs`
- **Process**:
  1. WebSocket connection is established
  2. Client subscribes to contract transfer events with specific contract ID
  3. Server filters transfer events based on contract ID and optional min_amount
  4. Transfer events are parsed into structured format
  5. Structured events are converted to JSON and sent over WebSocket
- **Related Events**:
  ```rust
  // Uses node_data::events::contract::ContractEvent with transfer topic
  ```

### Mempool Event Subscriptions

### subscribeMempoolAcceptance

Subscribes to events for transactions being accepted into the mempool.

#### Parameters

[MempoolSubscriptionRequest](#request-types) with:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| contract_id | string | no | Optional hex-encoded 32-byte contract ID to filter by |
| include_details | boolean | no | Include full transaction details (default: false) |

#### Returns

Upon subscription, returns a subscription ID string. Subsequently sends [MempoolAcceptanceEvent](#response-types) notifications.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid parameters |
| -32603 | Internal error | Internal subscription error |
| -32000 | Subscription failed | Unable to create subscription |
| -32004 | Contract not found | Specified contract doesn't exist |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "subscribeMempoolAcceptance",
    "params": {
        "contract_id": "0200000000000000000000000000000000000000000000000000000000000000",
        "include_details": true
    }
}

// Response (initial)
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": "subscription_id_6"
}

// Notification (subsequent)
{
    "jsonrpc": "2.0",
    "id": null,
    "method": "subscription",
    "params": {
        "subscription": "subscription_id_6",
        "result": {
            "type": "included",
            "transaction": {
                "tx_hash": "cf42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624e",
                "version": 1,
                "gas_price": "1000",
                "gas_limit": "50000",
                "type": "Moonlight",
                "details": {
                    "sender": "DU5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZd",
                    "receiver": "DV5KRFf74RyPiZdU8qWngsSk3YRVzPh34B7maWrlrqghkwZe",
                    "value": "1000000000",
                    "nonce": "5",
                    "call": {
                        "contract_id": "0200000000000000000000000000000000000000000000000000000000000000",
                        "function": "transfer",
                        "args": "deadbeef"
                    }
                },
                "metadata": {
                    "timestamp": 1650000000
                }
            }
        }
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http.rs` and `rusk/rusk/src/lib/http/event.rs`
- **Process**:
  1. WebSocket connection is established
  2. Client subscribes to mempool acceptance events
  3. Server processes transaction inclusion events from mempool
  4. Events are filtered by contract ID if specified
  5. Transaction details are included if requested
  6. Events are converted to JSON and sent over WebSocket
- **Related Events**:
  ```rust
  // Uses node_data::events::transactions::TransactionEvent
  ```

### subscribeMempoolEvents

Subscribes to all mempool events including both acceptance and removal.

#### Parameters

[MempoolSubscriptionRequest](#request-types) with no additional parameters.

#### Returns

Upon subscription, returns a subscription ID string. Subsequently sends either [MempoolAcceptanceEvent](#response-types) or [MempoolRemovalEvent](#response-types) notifications.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid parameters |
| -32603 | Internal error | Internal subscription error |
| -32000 | Subscription failed | Unable to create subscription |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "subscribeMempoolEvents",
    "params": {}
}

// Response (initial)
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": "subscription_id_7"
}

// Notification (acceptance)
{
    "jsonrpc": "2.0",
    "id": null,
    "method": "subscription",
    "params": {
        "subscription": "subscription_id_7",
        "result": {
            "type": "included",
            "transaction": {
                "tx_hash": "cf42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624e",
                "version": 1,
                "gas_price": "1000",
                "gas_limit": "50000",
                "type": "Moonlight"
            }
        }
    }
}

// Notification (removal)
{
  "jsonrpc": "2.0",
  "id": null,
  "method": "subscription",
  "params": {
      "subscription": "subscription_id_7",
      "result": {
          "type": "removed",
          "transaction": {
              "tx_hash": "cf42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624e",
              "reason": "executed",
              "metadata": {
                  "timestamp": 1650000060
              }
          }
      }
  }
}

// Notification (replacement)
{
  "jsonrpc": "2.0",
  "id": null,
  "method": "subscription",
  "params": {
      "subscription": "subscription_id_7",
      "result": {
          "type": "removed",
          "transaction": {
              "tx_hash": "cf42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624e",
              "reason": "replaced",
              "metadata": {
                  "timestamp": 1650000120,
                  "replacement_tx_hash": "df42e39b74c3d85b21586837d7fee0b464981c935d271b5852684407b0d1624f"
              }
          }
      }
  }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http.rs` and `rusk/rusk/src/lib/http/event.rs`
- **Process**:
1. WebSocket connection is established
2. Client subscribes to all mempool events
3. Server processes transaction inclusion and removal events from mempool
4. Events are converted to JSON and sent over WebSocket
- **Related Events**:
```rust
// Uses node_data::events::transactions::TransactionEvent
```

### Subscription Management

### unsubscribe

Cancels an active subscription.

#### Parameters

[UnsubscribeRequest](#request-types) with:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_id | string | yes | ID of the subscription to cancel |

#### Returns

Returns a boolean indicating success.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid subscription ID |
| -32603 | Internal error | Internal error during unsubscription |

#### Examples

```json
// Request
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "unsubscribe",
  "params": {
      "subscription_id": "subscription_id_1"
  }
}

// Response
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": true
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http.rs`
- **Process**:
1. Server receives unsubscribe request with subscription ID
2. Server removes subscription from active subscriptions
3. Server confirms successful unsubscription
- **Related Events**: None

### getSubscriptionStatus

Retrieves the status of an active subscription.

#### Parameters

[SubscriptionStatusRequest](#request-types) with:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_id | string | yes | ID of the subscription to check |

#### Returns

Returns a [SubscriptionStatusResponse](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid subscription ID |
| -32603 | Internal error | Internal error retrieving status |
| -32000 | Subscription not found | Specified subscription doesn't exist |

#### Examples

```json
// Request
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "getSubscriptionStatus",
  "params": {
      "subscription_id": "subscription_id_1"
  }
}

// Response
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
      "active": true,
      "events_processed": 42,
      "events_dropped": 0,
      "last_event_time": 1650000120,
      "throttled": false
  }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http.rs`
- **Process**:
1. Server receives status request with subscription ID
2. Server retrieves subscription metrics
3. Server returns formatted status information
- **Related Events**: None

## Implementation Notes

### Session Management

1. **Connection Establishment**:
 - WebSocket connections support the standard WebSocket handshake
 - The Rusk-Version header can be used to specify version requirements
 - Each connection receives a unique session ID

2. **Authentication/Authorization**:
 - WebSocket connections inherit the same authentication as HTTP requests
 - No additional authentication mechanism is required
 - Access control is enforced at the proxy/network level

3. **Connection Limits**:
 - Maximum concurrent connections per IP is configurable
 - Maximum subscriptions per connection is limited
 - Rate limiting can be applied to prevent abuse

4. **Session Termination**:
 - When a WebSocket connection closes, all subscriptions are automatically canceled
 - Clients can explicitly unsubscribe to free up resources
 - Idle connections may be terminated after a configurable timeout

### Event Delivery

1. **Ordering Guarantees**:
 - Block events are strictly ordered by block height
 - Contract events maintain transaction execution order
 - Mempool events have no strict ordering guarantees

2. **Delivery Semantics**:
 - At-least-once delivery for critical events
 - No persistence across disconnections
 - Events during client disconnection are lost

3. **Rate Limiting**:
 - Server may throttle event delivery for overactive subscriptions
 - Slow consumers may receive throttling warnings
 - Buffer limits prevent memory exhaustion

4. **Filtering**:
 - Contract events can be filtered by event name
 - Mempool transactions can be filtered by contract ID
 - Transfer events can be filtered by minimum amount

### Error Handling

1. **Standard JSON-RPC Errors**:
 - -32700: Parse error (invalid JSON)
 - -32600: Invalid request (not conforming to JSON-RPC 2.0)
 - -32601: Method not found
 - -32602: Invalid parameters
 - -32603: Internal error

2. **Rusk-specific Error Codes**:
 - -32000: Subscription failed
 - -32001: Version mismatch
 - -32002: Session expired
 - -32003: Rate limited
 - -32004: Contract not found
 - -32005: Block not found
 - -32006: Transaction failed

3. **Connection Errors**:
 - WebSocket connection errors follow standard codes
 - Session recovery is not supported; clients must resubscribe after reconnection
 - Network-level disconnections are handled according to WebSocket protocol
