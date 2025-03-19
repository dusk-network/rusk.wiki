# Table of Contents

[JSON-RPC Server Architecture Specification](#json-rpc-server-architecture-specification)

1. [Core Architecture](#core-architecture)
   1. [Architectural Components](#architectural-components)
   2. [Component Diagram](#component-diagram)

2. [Component Responsibilities](#component-responsibilities)
   1. [Transport Layer](#transport-layer)
      1. [HTTP Router](#http-router)
      2. [WebSocket Router](#websocket-router)
   2. [Service Layer](#service-layer)
      1. [JSON-RPC Request Handler Specification](#json-rpc-request-handler-specification)
      2. [Method Dispatcher](#method-dispatcher)
   3. [Domain Layer](#domain-layer)
      1. [Block Service](#block-service)
      2. [Transaction Service](#transaction-service)
      3. [Contract Service](#contract-service)
      4. [Network Service](#network-service)
      5. [Prover Service](#prover-service)
   4. [Infrastructure Layer](#infrastructure-layer)
      1. [State Manager](#state-manager)
      2. [Database Adapter](#database-adapter)
      3. [Event Subscription Manager](#event-subscription-manager)
      4. [Rate Limiter](#rate-limiter)
      5. [Metrics Collector](#metrics-collector)

3. [State Management](#state-management)

4. [Directory Structure](#directory-structure)

5. [Module Integration Strategy](#module-integration-strategy)

6. [Axum and Tower Integration](#axum-and-tower-integration)
   1. [Axum Components](#axum-components)
   2. [Tower Middleware Layers](#tower-middleware-layers)
   3. [Tower Extensions](#tower-extensions)

7. [Implementation Guidelines](#implementation-guidelines)
   1. [HTTP Router Implementation](#http-router-implementation)
   2. [WebSocket Router Implementation](#websocket-router-implementation)
   3. [JSON-RPC Request Handler](#json-rpc-request-handler-1)
   4. [WebSocket Handler](#websocket-handler)
   5. [Application State](#application-state)

8. [Initialization Sequence](#initialization-sequence)

9. [Error Handling Strategy](#error-handling-strategy)

10. [Testing Strategy](#testing-strategy)

[Implementation Plan for JSON-RPC Server](#implementation-plan-for-json-rpc-server)

1. [Overview](#overview)

2. [Implementation Phases](#implementation-phases)
   1. [Phase 1: Core Infrastructure & Block Methods](#phase-1-core-infrastructure--block-methods)
      1. [Core Infrastructure Setup](#core-infrastructure-setup)
      2. [Transport Layer Basics](#transport-layer-basics)
      3. [Infrastructure Components](#infrastructure-components)
      4. [Block Service](#block-service-1)

   2. [Phase 2: Transaction Methods](#phase-2-transaction-methods)
      1. [Transaction Service](#transaction-service-1)
      2. [Enhance Infrastructure](#enhance-infrastructure)

   3. [Phase 3: Contract Methods](#phase-3-contract-methods)
      1. [Contract Service](#contract-service-1)

   4. [Phase 4: Network Methods](#phase-4-network-methods)
      1. [Network Service](#network-service-1)

   5. [Phase 5: Prover Methods](#phase-5-prover-methods)
      1. [Prover Service](#prover-service-1)

   6. [Phase 6: WebSocket Subscriptions](#phase-6-websocket-subscriptions)
      1. [WebSocket Transport Layer](#websocket-transport-layer)
      2. [Subscription Infrastructure](#subscription-infrastructure)
      3. [Subscription Service](#subscription-service)

3. [Integration Testing Schedule](#integration-testing-schedule)

4. [Performance Testing](#performance-testing)

5. [Documentation Updates](#documentation-updates)

6. [Final Review](#final-review)

# JSON-RPC Server Architecture Specification

## Core Architecture

The JSON-RPC server will be implemented as a module within the blockchain node, providing both HTTP and WebSocket interfaces for client interaction.

### Architectural Components

The system consists of these major components:

1. **Transport Layer**
   - HTTP Router
   - WebSocket Router

2. **Service Layer**
   - JSON-RPC Request Handler
   - Method Dispatcher

3. **Domain Layer**
   - Block Service
   - Transaction Service
   - Contract Service
   - Network Service
   - Prover Service

4. **Infrastructure Layer**
   - State Manager
   - Database Adapter
   - Event Subscription Manager
   - Rate Limiter
   - Metrics Collector

### Component Diagram

```
┌───────────────────────────────────────────────────────────────────┐
│                        CLIENT APPLICATIONS                        │
└───────────────────────────────────────────────────────────────────┘
                ▲                               ▲
                │                               │
                │ HTTP                          │ WebSocket
                │                               │
┌───────────────────────────┐   ┌───────────────────────────────────┐
│      HTTP ROUTER          │   │      WEBSOCKET ROUTER             │
└───────────────────────────┘   └───────────────────────────────────┘
                ▲                               ▲
                │                               │
                └───────────────┬───────────────┘
                                │
                                ▼
┌───────────────────────────────────────────────────────────────────┐
│                    JSON-RPC REQUEST HANDLER                       │
├───────────────────────────────────────────────────────────────────┤
│                       METHOD DISPATCHER                           │
└───────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌───────────────────────────────────────────────────────────────────┐
│                          DOMAIN SERVICES                          │
├─────────────────┬──────────────┬────────────────┬─────────────────┤
│  Block Service  │  Transaction │   Contract     │  Network/Prover │
│                 │   Service    │   Service      │    Services     │
└─────────────────┴──────────────┴────────────────┴─────────────────┘
                                │
                                ▼
┌───────────────────────────────────────────────────────────────────┐
│                     INFRASTRUCTURE LAYER                          │
├─────────────────┬──────────────┬────────────────┬─────────────────┤
│  State Manager  │    Database  │     Event      │  Rate Limiter/  │
│                 │    Adapter   │  Subscription  │     Metrics     │
└─────────────────┴──────────────┴────────────────┴─────────────────┘
                                │
                                ▼
┌───────────────────────────────────────────────────────────────────┐
│                     BLOCKCHAIN NODE CORE                          │
└───────────────────────────────────────────────────────────────────┘
```

## Component Responsibilities

### Transport Layer

#### HTTP Router

- Handles incoming HTTP requests
- Validates JSON-RPC request format
- Passes request to JSON-RPC Request Handler
- Returns JSON-RPC response to client
- Handles HTTP-specific headers (e.g., Rusk-Version, Content-Type)
- Manages HTTP-specific concerns (CORS, content-type, etc.)

#### WebSocket Router

- Manages WebSocket connections lifecycle
- Handles subscription requests
- Maintains active subscription lists
- Broadcasts events to subscribed clients
- Handles WebSocket-specific concerns (connection keep-alive, etc.)

### Service Layer

#### JSON-RPC Request Handler Specification

- Validates JSON-RPC 2.0 compliance
- Parses request parameters
- Constructs proper JSON-RPC responses
- Handles JSON-RPC errors
- Provides unified handling for both HTTP and WebSocket requests

#### Method Dispatcher

- Routes requests to appropriate domain services
- Manages method resolution based on the requested method name
- Validates method exists and is accessible
- Provides proper error responses for unknown methods

### Domain Layer

#### Block Service

Implements block-related JSON-RPC methods as documented in the [JSON-RPC block methods documentation](https://github.com/dusk-network/rusk/wiki/%5BDraft%5D-JSON%E2%80%90RPC-API-block-methods).

#### Transaction Service

Implements transaction-related JSON-RPC methods as documented in the [JSON-RPC transaction methods documentation](https://github.com/dusk-network/rusk/wiki/%5BDraft%5D-JSON%E2%80%90RPC-API-transaction-methods).

#### Contract Service

Implements contract-related JSON-RPC methods as documented in the [JSON-RPC contract methods documentation](https://github.com/dusk-network/rusk/wiki/%5BDraft%5D-JSON%E2%80%90RPC-API-contract-methods).

#### Network Service

Implements network-related JSON-RPC methods as documented in the [JSON-RPC network methods documentation](https://github.com/dusk-network/rusk/wiki/%5BDraft%5D-JSON%E2%80%90RPC-API-network-methods).

#### Prover Service

Implements prover-related JSON-RPC methods as documented in the [JSON-RPC prover methods documentation](https://github.com/dusk-network/rusk/wiki/%5BDraft%5D-JSON%E2%80%90RPC-API-prover-methods).

### Infrastructure Layer

#### State Manager

- Maintains shared state needed across components
- Provides thread-safe access to state
- Manages state lifecycle (initialization, updates, etc.)
- Coordinates state consistency across HTTP and WebSocket interfaces

#### Database Adapter

- Provides interface to the blockchain state
- Abstracts database implementation details
- Handles connection pooling and query execution
- Manages database transactions

#### Event Subscription Manager

- Tracks active subscriptions
- Filters events based on subscription criteria
- Manages subscription quotas and limits
- Ensures efficient delivery of events to subscribers

#### Rate Limiter

- Enforces rate limits on API requests
- Prevents abuse of resource-intensive methods
- Provides different limits based on method type
- Tracks rate limit consumption by client

#### Metrics Collector

- Gathers server performance metrics
- Tracks request/response times
- Monitors active connections
- Records error rates and types
- Us

## State Management 

The JSON-RPC server will use a shared state approach across both HTTP and WebSocket interfaces. The state will be managed through an `AppState` struct with these components:

1. **DatabaseState**: Interface to blockchain data
2. **SubscriptionState**: WebSocket subscriptions management 
3. **ConfigState**: Server configuration parameters
4. **MetricsState**: Performance metrics collection

The state will be thread-safe using appropriate concurrency primitives and initialized at server startup.

## Directory Structure

```
jsonrpc/
├── mod.rs                 # Module entry point/exports
├── config.rs              # JSON-RPC specific configuration
├── error.rs               # Error types and handling
├── transport/             # Transport layer
│   ├── mod.rs
│   ├── error.rs           # Connection/protocol errors
│   ├── http.rs            # HTTP router implementation
│   └── ws.rs              # WebSocket router implementation
├── handler/               # JSON-RPC handling
│   ├── mod.rs
│   ├── error.rs           # JSON-RPC protocol errors
│   ├── request.rs         # Request parsing and validation
│   ├── response.rs        # Response construction
│   └── dispatcher.rs      # Method dispatching
├── service/               # Domain services
│   ├── mod.rs
│   ├── error.rs           # Domain/business logic errors
│   ├── block.rs           # Block-related methods
│   ├── transaction.rs     # Transaction-related methods
│   ├── contract.rs        # Contract-related methods
│   ├── network.rs         # Network-related methods
│   ├── prover.rs          # Prover-related methods
│   └── subscription.rs    # Implements WebSocket subscription methods
├── model/                 # Data models
│   ├── mod.rs
│   ├── block.rs           # Block-related data structures
│   ├── transaction.rs     # Transaction-related data structures
│   ├── contract.rs        # Contract-related data structures
│   ├── network.rs         # Network-related data structures
│   ├── subscription.rs    # Subscription-related data structures
│   └── prover.rs          # Prover-related data structures
└── infrastructure/        # Infrastructure components
    ├── mod.rs
    ├── error.rs           # Database/state management errors
    ├── state.rs           # State management
    ├── db.rs              # Database interface
    ├── subscription.rs    # Event subscription management
    ├── rate_limiter.rs    # Rate limiting
    └── metrics.rs         # Metrics collection
```

## Module Integration Strategy

The JSON-RPC module will integrate with node components through interfaces:

```rust
// Define interfaces for accessing node components
pub trait BlockchainStateAccess {
    async fn get_block_by_hash(&self, hash: &str) -> Result<Block, BlockchainError>;
    // ... other methods
}
```

The module will provide initialization and lifecycle methods:

```rust
pub struct JsonRpcServer {
    // Server state and configuration
}

impl JsonRpcServer {
    pub fn new(node_components: NodeComponents, config: JsonRpcConfig) -> Self {
        // Initialize the server
    }
    
    pub async fn start(&self) -> Result<(), ServerError> {
        // Start HTTP and WebSocket servers
    }
    
    pub async fn shutdown(&self) -> Result<(), ServerError> {
        // Clean shutdown of servers
    }
}
```

## Axum and Tower Integration

The server will leverage Axum 0.8.1 framework with Tower middleware for common functionality:

### Axum Components

1. **Router Configuration**
   - Configure HTTP routes for JSON-RPC endpoints
   - Set up WebSocket upgrade handlers
   - Configure route-specific middleware

2. **Request Extraction**
   - Extract JSON-RPC requests from HTTP bodies
   - Validate request structure
   - Parse parameters according to method specifications

3. **Response Formatting**
   - Format JSON-RPC responses
   - Set appropriate content-type headers
   - Handle errors consistently

### Tower Middleware Layers

Implement the following as Tower middleware layers:

1. **Authentication Layer** (will be implemented in the future)
   - Verify API keys if required
   - Apply to routes based on configuration

2. **Rate Limiting Layer**
   - Track request rates per client/IP
   - Apply different limits based on method complexity
   - Return appropriate rate-limit headers

3. **Logging Layer**
   - Log request/response details
   - Capture timing information
   - Redact sensitive information

4. **Metrics Layer**
   - Record request counts
   - Measure response times
   - Track error rates
   - Expose Prometheus metrics

5. **Timeout Layer**
   - Apply method-specific timeouts
   - Handle graceful cancellation
   - Return appropriate timeout errors

6. **CORS Layer**
   - Configure allowed origins
   - Handle preflight requests
   - Set appropriate headers

7. **Version Header Layer**
   - Process Rusk-Version header
   - Apply version compatibility logic
   - Return version information

### Tower Extensions

Implement the following as Tower extensions:

1. **Request Context**
   - Propagate client information
   - Carry request metadata
   - Track request lifecycle

2. **Error Handling**
   - Convert internal errors to JSON-RPC errors
   - Standardize error responses
   - Provide debugging information when appropriate

3. **Database Access**
   - Provide access to blockchain state
   - Handle connection pooling
   - Manage transaction boundaries

## Implementation Guidelines

### HTTP Router Implementation

```rust
// In transport/http.rs
pub fn create_http_router(state: AppState) -> Router {
    Router::new()
        .route("/", post(handle_jsonrpc_request))
        .layer(TraceLayer::new_for_http())
        .layer(TimeoutLayer::new(Duration::from_secs(30)))
        .layer(RateLimitLayer::new(100, Duration::from_secs(60)))
        .layer(CorsLayer::permissive())
        .layer(VersionHeaderLayer::new())
        .with_state(state)
}
```

### WebSocket Router Implementation

```rust
// In transport/ws.rs
pub fn create_ws_router(state: AppState) -> Router {
    Router::new()
        .route("/ws", get(handle_ws_upgrade))
        .layer(TraceLayer::new_for_http())
        .layer(RateLimitLayer::new(20, Duration::from_secs(60)))
        .layer(CorsLayer::permissive())
        .layer(VersionHeaderLayer::new())
        .with_state(state)
}
```

### JSON-RPC Request Handler

```rust
// In handler/request.rs
pub async fn handle_jsonrpc_request(
    State(state): State<AppState>,
    Json(request): Json<JsonRpcRequest>,
) -> Json<JsonRpcResponse> {
    // 1. Validate JSON-RPC request format
    // 2. Dispatch to appropriate method handler
    // 3. Return JSON-RPC response
}
```

### WebSocket Handler

```rust
// In transport/ws.rs
pub async fn handle_ws_upgrade(
    ws: WebSocketUpgrade,
    State(state): State<AppState>,
) -> impl IntoResponse {
    ws.on_upgrade(|socket| handle_ws_connection(socket, state))
}

async fn handle_ws_connection(socket: WebSocket, state: AppState) {
    // 1. Handle WebSocket messages
    // 2. Process subscription requests
    // 3. Send subscription events
}
```

### Application State

```rust
// In infrastructure/state.rs
pub struct AppState {
    pub database: Arc<DatabaseAdapter>,
    pub subscriptions: Arc<RwLock<SubscriptionManager>>,
    pub config: JsonRpcConfig,
    pub metrics: Arc<Metrics>,
}

impl AppState {
    pub fn new(
        node_components: NodeComponents,
        config: JsonRpcConfig,
    ) -> Self {
        // Initialize state components
    }
}
```

## Initialization Sequence

1. Create JsonRpcConfig from node configuration
2. Initialize AppState with node components
3. Create HTTP and WebSocket routers
4. Configure middleware layers
5. Start HTTP and WebSocket servers
6. Register for node events to handle subscriptions

## Error Handling Strategy

The JSON-RPC server implements a layered error handling approach with dedicated error types for each architectural layer, using the `thiserror` crate for error definitions and context propagation.

### Error Structure

Each architectural layer has its own error module:

```
jsonrpc/
├── error.rs               # Common error types and utilities
├── transport/
│   ├── error.rs           # Connection/protocol errors
├── handler/
│   ├── error.rs           # JSON-RPC protocol errors
├── service/
│   ├── error.rs           # Domain/business logic errors
├── infrastructure/
│   ├── error.rs           # Database/state management errors
```

### Error Types

Define specific error enums for each layer using `thiserror`:

```rust
// Core JSON-RPC error response
pub struct JsonRpcError {
    pub code: i32,
    pub message: String,
    pub data: Option<Value>,
}
```

### Error Context

Implement a `WithContext` trait for including additional context in errors:

```rust
pub trait WithContext<T, E> {
    fn with_context<C, F>(self, context: F) -> Result<T, E>
    where
        F: FnOnce() -> C,
        C: Display + Send + Sync + 'static;
}
```

### JSON-RPC Error Codes

Map internal errors to standard JSON-RPC error codes:

| Code | Message | Description |
|------|---------|-------------|
| -32700 | Parse error | Invalid JSON |
| -32600 | Invalid request | Not conforming to JSON-RPC spec |
| -32601 | Method not found | Method does not exist |
| -32602 | Invalid params | Invalid parameters |
| -32603 | Internal error | Internal JSON-RPC error |

Custom error code ranges:
| Code Range | Category |
|------------|----------|
| -32000 to -32099 | Server errors |
| -32100 to -32199 | Database errors |
| -32200 to -32299 | Application logic errors |
| -32300 to -32399 | Rate limiting and quotas |
| -32400 to -32499 | Authentication/authorization |

### Error Metrics

Integrate error handling with metrics collection:

- Record error occurrences by type and layer
- Track error rates for each endpoint/method
- Monitor error distribution patterns
- Set up alerting thresholds for critical errors

Metrics to collect:
- Error counts by type
- Error rates by endpoint
- Latency impact of errors
- Error severity distribution
- Client-specific error patterns

### WebSocket Error Handling

For WebSocket connections:
- Send error responses in JSON-RPC format
- Track subscription-specific errors
- Monitor connection health metrics

### Error Response Format

Standardize error responses:
- Include error code and message
- Add context-specific details when appropriate
- Normalize error representations across layers
- Maintain consistent severity levels

## Testing Strategy

1. Unit test individual components
2. Integration test JSON-RPC methods
3. Mock node components for isolated testing
4. Test error handling and edge cases
5. Test WebSocket subscriptions
6. Benchmark performance under load

# Implementation Plan for JSON-RPC Server

## Overview

This document outlines the incremental implementation plan for the JSON-RPC server, starting with core infrastructure and block-related methods, then progressively adding other service modules.

## Implementation Phases

### Phase 1: Core Infrastructure & Block Methods

**Objective:** Implement the foundational server infrastructure and block-related JSON-RPC methods.

1. **Core Infrastructure Setup**
   - Create base project structure
   - Implement error handling framework
   - Set up configuration management
   - Create AppState structure

2. **Transport Layer Basics**
   - Implement HTTP router
   - Set up basic JSON-RPC request/response handling
   - Implement method dispatcher

3. **Infrastructure Components**
   - Implement database adapter
   - Set up metrics collection
   - Implement basic rate limiting

4. **Block Service**
   - Implement block query methods:
     - `getBlockByHash`
     - `getBlockByHeight`
     - `getLatestBlock`
   - Add block range methods:
     - `getBlockRange`
     - `getLatestBlocks`
     - `getBlocksCount`
   - Implement block status method:
     - `getBlockStatus`
   - Add block event methods:
     - `getBlockEventsByHash`
     - `getBlockEventsByHeight`
     - `getLatestBlockEvents`
   - Implement block transaction methods:
     - `getBlockTransactionsByHash`
     - `getBlockTransactionRangeByHash`
     - `getLastBlockTransactionsByHash`
     - `getBlockTransactionsByHeight`
     - `getBlockTransactionRangeByHeight`
     - `getLastBlockTransactionsByHeight`

### Phase 2: Transaction Methods

**Objective:** Add transaction-related JSON-RPC methods.

1. **Transaction Service**
   - Implement transaction query methods:
     - `getTransactionByHash`
     - `getTransactionStatus`
     - `getTransactionsBatch`
   - Add transaction receipt methods:
     - `getTransactionReceiptByHash`
   - Implement mempool methods:
     - `getMempoolTransactions`
     - `getMempoolTransactionByHash`
     - `getMempoolInfo`
     - `getMempoolTransactionsCount`
   - Add transaction processing methods:
     - `simulateTransaction`
     - `sendTransaction`
     - `estimateTransactionFee`
     - `decodeRawTransaction`
     - `suggestTransactionFee`

2. **Enhance Infrastructure**
   - Improve rate limiting for transaction-specific endpoints
   - Add transaction-specific metrics
   - Implement caching for frequently accessed transaction data

### Phase 3: Contract Methods

**Objective:** Implement contract-related JSON-RPC methods.

1. **Contract Service**
   - Implement contract execution methods:
     - `callContract`
     - `queryContract`
     - `deployContract`
   - Add transfer contract methods:
     - `getAccountBalance`
     - `getAccountNonce`
     - `validateNullifiers`
     - `getMoonlightTransactionHistory`
     - `getMoonlightTransactionsByMemo`
     - `getTransferEvents`
     - `getDepositEvents`
     - `getWithdrawEvents`
     - `getConvertEvents`
   - Implement stake contract methods:
     - `getProvisioners`
     - `getProvisionerInfo`
     - `getStakeEvents`
     - `getUnstakeEvents`
     - `getSlashEvents`
     - `getHardSlashEvents`
     - `getProvisionerChanges`
   - Add generic contract methods:
     - `getContractEvents`
     - `getContractEventsByTopic`
     - `getContractEventsByBlockHeight`
     - `getContractEventsByBlockHash`
     - `getContractFinalizedEvents`
     - `getContractTransactions`
     - `getContractTransactionsByBlockHeight`
     - `getContractTransactionsByBlockHash`
     - `getItemAddedEvents`
     - `getItemRemovedEvents`
     - `getItemModifiedEvents`
     - `syncContract`
     - `getNextBlockWithPhoenixTransaction`

### Phase 4: Network Methods

**Objective:** Add network information JSON-RPC methods.

1. **Network Service**
   - Implement node information methods:
     - `getNodeInfo`
     - `getNodeVersion`
     - `getChainId`
   - Add network status methods:
     - `getNetworkStatus`
   - Implement network peer methods:
     - `getNetworkPeers`
     - `getNetworkPeersLocation`

### Phase 5: Prover Methods

**Objective:** Implement zero-knowledge proof-related JSON-RPC methods.

1. **Prover Service**
   - Implement proof generation method:
     - `prove`
   - Add proof verification method:
     - `verifyProof`

### Phase 6: WebSocket Subscriptions

**Objective:** Add WebSocket support and subscription methods.

1. **WebSocket Transport Layer**
   - Implement WebSocket router
   - Set up connection management
   - Create subscription tracking

2. **Subscription Infrastructure**
   - Implement event subscription manager
   - Set up event sourcing from node
   - Create event filtering and delivery system

3. **Subscription Service**
   - Implement block event subscriptions:
     - `subscribeBlockAcceptance`
     - `subscribeBlockFinalization`
     - `subscribeChainReorganization`
   - Add contract event subscriptions:
     - `subscribeContractEvents`
     - `subscribeContractTransferEvents`
   - Implement mempool event subscriptions:
     - `subscribeMempoolAcceptance`
     - `subscribeMempoolEvents`
   - Add subscription management:
     - `unsubscribe`
     - `getSubscriptionStatus`

## Integration Testing Schedule

- After Phase 1: Test block query functionality
- After Phase 2: Test transaction submission and retrieval
- After Phase 3: Test contract interaction
- After Phase 4: Test network information retrieval
- After Phase 5: Test proof generation and verification
- After Phase 6: Test WebSocket subscriptions

## Performance Testing

- Conduct load testing after each phase
- Perform comprehensive performance testing after all phases are complete
- Optimize based on identified bottlenecks

## Documentation Updates

- Update API documentation after each phase
- Create examples for each implemented method
- Document any deviations from the original specification

## Final Review

- Conduct security review of the entire API
- Verify implementation matches specification
- Perform backwards compatibility validation
- Ensure all error cases are handled properly
