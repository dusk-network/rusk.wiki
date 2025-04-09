# JSON-RPC Server Architecture Specification

- [JSON-RPC Server Architecture Specification](#json-rpc-server-architecture-specification)
  - [Core Architecture](#core-architecture)
    - [Architectural Components](#architectural-components)
    - [Component Diagram](#component-diagram)
  - [Component Responsibilities](#component-responsibilities)
    - [Transport Layer (`jsonrpsee::server`)](#transport-layer-jsonrpseeserver)
      - [HTTP Listener](#http-listener)
      - [WebSocket Listener](#websocket-listener)
    - [Service Layer (`jsonrpsee::RpcModule`)](#service-layer-jsonrpseerpcmodule)
      - [RPC Method Traits (`#[rpc]`)](#rpc-method-traits-rpc)
      - [Method Implementations](#method-implementations)
      - [Module Merging](#module-merging)
    - [Domain Layer (Services)](#domain-layer-services)
      - [Block Service](#block-service)
      - [Transaction Service](#transaction-service)
      - [Contract Service](#contract-service)
      - [Network Service](#network-service)
      - [Prover Service](#prover-service)
      - [Subscription Service](#subscription-service)
    - [Infrastructure Layer](#infrastructure-layer)
      - [Application State (`AppState`)](#application-state-appstate)
      - [Database Adapter](#database-adapter)
      - [Event Subscription Manager](#event-subscription-manager)
      - [Rate Limiter (Manual \& Middleware)](#rate-limiter-manual--middleware)
      - [Metrics Collector](#metrics-collector)
      - [Configuration (`JsonRpcConfig`)](#configuration-jsonrpcconfig)
      - [Error Handling (`jsonrpc::error`)](#error-handling-jsonrpcerror)
  - [State Management (`AppState`)](#state-management-appstate)
  - [Directory Structure](#directory-structure)
  - [Module Integration Strategy](#module-integration-strategy)
  - [jsonrpsee and Tower Integration](#jsonrpsee-and-tower-integration)
    - [jsonrpsee Components](#jsonrpsee-components)
    - [Tower Middleware Integration](#tower-middleware-integration)
    - [Context Propagation](#context-propagation)
  - [Implementation Guidelines](#implementation-guidelines)
    - [Server Initialization](#server-initialization)
    - [RPC Module Definition](#rpc-module-definition)
    - [HTTP Method Implementation Example](#http-method-implementation-example)
    - [WebSocket Subscription Implementation Example](#websocket-subscription-implementation-example)
    - [Application State Definition](#application-state-definition)
  - [Initialization Sequence](#initialization-sequence)
  - [Error Handling Strategy](#error-handling-strategy)
    - [Error Structure](#error-structure)
    - [Error Types](#error-types)
    - [Error Conversion (`into_error_object`)](#error-conversion-into_error_object)
    - [JSON-RPC Error Codes](#json-rpc-error-codes)
    - [Error Metrics](#error-metrics)
    - [WebSocket Error Handling](#websocket-error-handling)
    - [Error Response Format](#error-response-format)
  - [Testing Strategy](#testing-strategy)
  - [Implementation Plan (Staged Approach)](#implementation-plan-staged-approach)
    - [Overview](#overview)
    - [Stage 1: Core Infrastructure \& HTTP Server](#stage-1-core-infrastructure--http-server)
    - [Stage 2: WebSocket and Subscription Implementation](#stage-2-websocket-and-subscription-implementation)
    - [Integration Testing Schedule](#integration-testing-schedule)
    - [Performance Testing](#performance-testing)
    - [Documentation Updates](#documentation-updates)
    - [Final Review](#final-review)

## Core Architecture

The JSON-RPC server will be implemented as a module within the Rusk node,
leveraging the `jsonrpsee` library to provide both HTTP and WebSocket interfaces
for client interaction according to the [JSON-RPC 2.0 specification](https://www.jsonrpc.org/specification).

### Architectural Components

The system consists of these major conceptual layers and components:

1. **Transport Layer (Handled by `jsonrpsee::server`)**
   - Provides HTTP and WebSocket listeners.
   - Manages connections and basic protocol handling.
   - Integrates optional `tower` middleware (e.g., CORS, rate limiting).

2. **RPC Dispatch Layer (Handled by `jsonrpsee::RpcModule`)**
   - Receives validated requests from the Transport Layer.
   - Dispatches calls to the appropriate implemented RPC method based on name and namespace.
   - Manages subscription lifecycles via `SubscriptionSink`.

3. **Service Implementation Layer (`rusk::jsonrpc::service`)**
   - **Our Code:** Contains implementations of the RPC method traits defined using `#[rpc(...)]`.
   - Holds the core business logic for each RPC method.
   - Interacts with the Infrastructure Layer via `AppState`.
   - Includes specific service modules (Block, Transaction, Contract, Network, Prover, Subscription).

4. **Infrastructure Layer (`rusk::jsonrpc::infrastructure`)**
   - **Our Code:** Provides shared, supporting components accessible via `AppState`.
   - Includes:
     - `AppState`: Central state management.
     - `DatabaseAdapter`: Interface to blockchain data.
     - `SubscriptionManager`: Manages event subscriptions.
     - `ManualRateLimiters`: Fine-grained rate limiting logic.
     - `MetricsCollector`: Metrics setup.
     - `Configuration`: `JsonRpcConfig` access.
     - `Error Handling`: Infrastructure-specific error types.

5. **Configuration (`rusk::jsonrpc::config`)**
   - **Our Code:** Defines `JsonRpcConfig` and handles loading/validation.

6. **Error Handling (`rusk::jsonrpc::error`)**
   - **Our Code:** Defines the top-level `Error` enum and conversion to `ErrorObjectOwned`.

7. **Data Models (`rusk::jsonrpc::model`)**
   - **Our Code:** Defines request/response structures for serialization.

*Note: Layers 1 and 2 are primarily provided by the external `jsonrpsee` library, while layers 3-7 represent the code implemented within the `rusk::jsonrpc` module, corresponding to the Directory Structure.*

### Component Diagram

```text
┌───────────────────────────────────────────────────────────────────┐
│                        CLIENT APPLICATIONS                        │
└───────────────────────────────────────────────────────────────────┘
                ▲                               ▲
                │ HTTP                          │ WebSocket
                │                               │
┌~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~┐
│                 Handled by jsonrpsee::server                      │
│┌─────────────────────────────────────────────────────────────────┐│
││                  jsonrpsee SERVER (Transport Layer)             ││
││    ┌─────────────────────┐     ┌──────────────────────────────┐ ││
││    │    HTTP Listener    │     │    WebSocket Listener        │ ││
││    └──────────┬──────────┘     └─────────────┬────────────────┘ ││
││               │                              │                  ││
││               │ Tower Middleware (Optional)  │ Tower Middleware ││
││               │ (e.g., Governor, CORS)       │ (Optional, e.g.  ││
││               │                              │ WS Connect Logic)││
││───────────────└───────────────┬──────────────┴──────────────────┘│
└ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~│~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ┘
                                 │
                                 ▼
┌~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~┐
│                 Handled by jsonrpsee::RpcModule                   │
│┌─────────────────────────────────────────────────────────────────┐│
││                 jsonrpsee RPC MODULE (Dispatch Layer)           ││
││ ┌─────────────────┐ ┌───────────────┐...┌─────────────┐         ││
││ │ Trait `FooRpc`  │ │ Trait `BarRpc`│   │ Trait `Sub` │         ││
││ └───────┬─────────┘ └───────┬───────┘   └──────┬──────┘         ││
││         │                   │                  │                ││
││         └───────── Method Dispatching ─────────┘                ││
│└─────────────────────────────────────────────────────────────────┘│
└~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~│~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~┘
                                │
                                ▼ Calls Implemented Methods
┌───────────────────────────────────────────────────────────────────┐
│             SERVICE IMPLEMENTATION LAYER (Our Code)               │
│               (Corresponds to `rusk::jsonrpc::service/*`)         │
│ ┌─────────────────┐ ┌──────────────┐ ... ┌──────────────────────┐ │
│ │ `FooRpcImpl`    │ │ `BarRpcImpl` │     │ `SubscriptionRpcImpl`│ │
│ └───────┬─────────┘ └───────┬──────┘     └──────────┬───────────┘ │
│         │                   │                       │             │
│         └────────── Accesses AppState ──────────────┘             │
└───────────────────────────────────────────────────────────────────┘
                                │
                                ▼ (Access via AppState Context)
┌───────────────────────────────────────────────────────────────────┐
│               INFRASTRUCTURE LAYER (Our Code)                     │
│    (Corresponds to `rusk::jsonrpc::infrastructure/*`, `.config`,  │
│     `.error`, `.model`)                                           │
├─────────────────┬──────────────┬────────────────┬─────────────────┤
│ `AppState`      │ DB Adapter   │ Sub Manager    │ Rate Limiter/   │
│ (State Manager) │              │                │ Metrics         │
└─────────────────┴──────────────┴────────────────┴─────────────────┘
                                 │
                                 ▼
┌───────────────────────────────────────────────────────────────────┐
│                      BLOCKCHAIN NODE CORE                         │
│                   (DB Backend, Event Sources)                     │
└───────────────────────────────────────────────────────────────────┘
```

## Component Responsibilities

### Transport Layer (`jsonrpsee::server`)

Managed by `jsonrpsee::server::ServerBuilder` and the resulting `jsonrpsee::server::Server`.

#### HTTP Listener

- Binds to a specified network address and port for HTTP traffic.
- Handles incoming HTTP connections.
- Decodes HTTP requests into potential JSON-RPC calls.
- Can be configured with TLS.
- Can integrate `tower::Layer` middleware (e.g., CORS, Rate Limiting) via `ServerBuilder::http_middleware`.
- Passes valid JSON-RPC requests to the `RpcModule`.

#### WebSocket Listener

- Binds to a specified network address and port for WebSocket traffic.
- Handles the WebSocket upgrade handshake.
- Manages the lifecycle of individual WebSocket connections.
- Can be configured with TLS.
- Handles JSON-RPC requests received over WebSocket.
- Manages subscription requests (`subscribe` methods) and notifications.
- Can integrate connection-level logic (e.g., rate limiting on connection) via validators (`ServerBuilder::ws_rpc_connect_validator`).

### Service Layer (`jsonrpsee::RpcModule`)

Represents the collection of available JSON-RPC methods.

#### RPC Method Traits (`#[rpc]`)

- Define the available methods using `jsonrpsee`'s `#[rpc(server, client, subscription)]` procedural macros on traits.
- Specify method names, parameters, and return types (`Result<T, ErrorObjectOwned>`).
- Use `#[method(name = "...")]` for specific method naming.
- Use `#[subscription(name = "...", item = T)]` for subscription methods, defining the notification type `T`.
- Use `#[unsubscribe(name = "...")]` for unsubscribe methods.

#### Method Implementations

- Concrete structs implement the RPC traits.
- Implementations receive `&self` (and potentially context via `#[method(context = C)]` or `#[subscription(context = C)]`) allowing access to `AppState`.
- Contain the core logic for handling requests, interacting with domain/infrastructure layers.
- For subscriptions, implementations interact with the `SubscriptionSink` to manage the subscription lifecycle and potentially send initial responses.

#### Module Merging

- Individual RPC trait implementations (e.g., `BlockRpcImpl`, `SubscriptionRpcImpl`) are converted into `RpcModule` instances.
- These modules are combined into a single, unified `RpcModule` using `RpcModule::merge()`.
- The final merged module is registered with the `jsonrpsee::server::Server`.

### Domain Layer (Services)

While `jsonrpsee` handles the direct RPC dispatch, this layer represents the conceptual grouping of related functionalities. The logic might reside directly within the RPC trait implementations or be delegated to separate service structs if complexity warrants.

#### Block Service

Implements block-related JSON-RPC methods as documented in the
[JSON-RPC block methods documentation](https://github.com/dusk-network/rusk/wiki/%5BDraft%5D-JSON%E2%80%90RPC-API-block-methods).

#### Transaction Service

Implements transaction-related JSON-RPC methods as documented in the
[JSON-RPC transaction methods documentation](https://github.com/dusk-network/rusk/wiki/%5BDraft%5D-JSON%E2%80%90RPC-API-transaction-methods).

#### Contract Service

Implements contract-related JSON-RPC methods as documented in the
[JSON-RPC contract methods documentation](https://github.com/dusk-network/rusk/wiki/%5BDraft%5D-JSON%E2%80%90RPC-API-contract-methods).

#### Network Service

Implements network-related JSON-RPC methods as documented in the
[JSON-RPC network methods documentation](https://github.com/dusk-network/rusk/wiki/%5BDraft%5D-JSON%E2%80%90RPC-API-network-methods).

#### Prover Service

Implements prover-related JSON-RPC methods as documented in the
[JSON-RPC prover methods documentation](https://github.com/dusk-network/rusk/wiki/%5BDraft%5D-JSON%E2%80%90RPC-API-prover-methods).

#### Subscription Service

Implements subscription-related JSON-RPC methods (defined via `#[rpc(subscription)]`) as documented in the
[JSON-RPC subscription methods documentation](https://github.com/dusk-network/rusk/wiki/%5BDraft%5D-JSON%E2%80%90RPC-Websocket-API-subscription-methods). Interacts heavily with the `Event Subscription Manager`.

### Infrastructure Layer

Provides supporting components accessible typically via the `AppState`.

#### Application State (`AppState`)

- Central struct holding shared, thread-safe components (`Arc`-wrapped).
- Passed as context to RPC method implementations.
- Includes configuration, database adapter, subscription manager, rate limiters, metrics collector, etc.

#### Database Adapter

- Provides an async trait interface (`DatabaseAdapter`) to the blockchain state database.
- Concrete implementation (`RuskDbAdapter`) wraps the actual database client (e.g., RocksDB).
- Abstracts database interaction logic.

#### Event Subscription Manager

- Manages the lifecycle of active client subscriptions.
- Tracks subscribers per topic.
- Processes events from the node (via a broadcast channel).
- Filters events based on subscription criteria.
- Pushes relevant event notifications to clients via their `SubscriptionSink`.
- Manages subscription limits and statistics.

#### Rate Limiter (Manual & Middleware)

- **Middleware:** `tower-governor` layer integrated via `ServerBuilder::http_middleware` for overall HTTP request rate limiting based on IP.
- **Manual:** Custom `ManualRateLimiters` struct in `AppState` for fine-grained limiting:
  - Per-method limits checked within RPC method implementations.
  - Per-client WebSocket connection limits checked during connection validation.
  - Per-client, per-topic event delivery limits checked by the `SubscriptionManager` before sending notifications.

#### Metrics Collector

- Uses the `metrics` crate and an exporter (e.g., `metrics-exporter-prometheus`).
- Initializes and registers metrics (counters, gauges, histograms).
- `AppState` likely holds a handle or allows direct use of `metrics` macros.
- Metrics recorded by middleware (request duration/count) and manually within services/infrastructure (e.g., subscription counts, database query times, errors).

#### Configuration (`JsonRpcConfig`)

- Holds all server configuration loaded from file/env.
- Includes settings for HTTP, WebSocket, rate limiting, features, etc.
- Accessible via `AppState`.

#### Error Handling (`jsonrpc::error`)

- Defines the main `jsonrpc::error::Error` enum using `thiserror`.
- Implements conversion from infrastructure/service errors.
- Provides `into_error_object()` to convert internal errors into `jsonrpsee::types::ErrorObjectOwned` for JSON-RPC responses.
- Handles sanitization.

## State Management (`AppState`)

The JSON-RPC server uses a shared `AppState` struct, typically wrapped in an `Arc`, to provide access
to shared resources across requests and WebSocket connections. This ensures thread safety and consistent
access to components like the database adapter, configuration, and subscription manager.

Components within `AppState`:

1. `config: Arc<JsonRpcConfig>`
2. `db_adapter: Arc<dyn DatabaseAdapter>`
3. `subscription_manager: Arc<RwLock<SubscriptionManager>>` (or chosen implementation)
4. `metrics_collector: Arc<MetricsCollector>` (or mechanism to use global recorder)
5. `manual_rate_limiters: Arc<ManualRateLimiters>`

Initialization occurs once at server startup, and the `AppState` clone is passed
to `jsonrpsee` to be potentially available as context in RPC methods.

## Directory Structure

```text
jsonrpc/
├── mod.rs                 # Module entry point/exports
├── config.rs              # JSON-RPC specific configuration (`JsonRpcConfig`, builders, loading)
├── error.rs               # Root error types and handling (`Error`, `into_error_object`)
├── service/               # Business logic for RPC methods (delegates to infrastructure)
│   ├── mod.rs
│   ├── error.rs           # Domain/business logic error types (`ServiceError`)
│   ├── block.rs           # Block-related RPC logic
│   ├── transaction.rs     # Transaction-related RPC logic
│   ├── contract.rs        # Contract-related RPC logic
│   ├── network.rs         # Network-related RPC logic
│   ├── prover.rs          # Prover-related RPC logic
│   └── subscription.rs    # Subscription RPC method implementations
├── model/                 # Data structures for request/response serialization
│   ├── mod.rs
│   ├── block.rs           # Block-related data structures
│   ├── transaction.rs     # Transaction-related data structures
│   ├── contract.rs        # Contract-related data structures
│   ├── network.rs         # Network-related data structures
│   ├── subscription.rs    # Subscription-related data structures
│   └── prover.rs          # Prover-related data structures
└── infrastructure/        # Interaction with lower-level systems
    ├── mod.rs
    ├── error.rs           # Infrastructure-level errors (`InfrastructureError`, `DbError`, etc.)
    ├── client_info.rs     # Represents client connection information (e.g., IP address)
    ├── state.rs           # Shared application state (`AppState`)
    ├── db.rs              # Database adapter (`DatabaseAdapter` trait, `RuskDbAdapter`)
    ├── manual_limiter.rs  # Manual, fine-grained rate limiting logic
    ├── metrics.rs         # Metrics collection setup and registration
    └── subscription/      # WebSocket event subscription management
        ├── mod.rs
        ├── error.rs       # Subscription-specific errors (`SubscriptionError`)
        ├── types.rs       # Core subscription types (`Topic`, `SubscriptionId`, Params)
        ├── manager.rs     # Core subscription manager logic
        └── filters/       # Event filtering logic for subscriptions
            ├── mod.rs
            ├── filter.rs           # Base `Filter` trait
            ├── block_filter.rs     # Block-specific filter
            ├── contract_filter.rs  # Contract-specific filter
            ├── mempool_filter.rs   # Mempool-specific filter
            └── transfer_filter.rs  # Transfer-specific filter
```

## Module Integration Strategy

The JSON-RPC module (`rusk::jsonrpc`) integrates with the broader Rusk node primarily through:

1. **Initialization:** A setup function (e.g., `rusk::jsonrpc::server::start_server`) takes necessary node components (like the database backend handle, the node's event broadcast receiver) and the `JsonRpcConfig` to initialize `AppState` and start the `jsonrpsee` server.
2. **Database Interaction:** The `RuskDbAdapter` within `AppState` uses the node's database backend handle.
3. **Event Consumption:** The `SubscriptionManager` (Variant A or B) takes a `Receiver` end of a `tokio::sync::broadcast` channel created and populated by the node's event producers (e.g., `ChainEventStreamer`).

```rust
// Example structure (simplified)

pub mod jsonrpc {
    // ... all submodules ...

    pub async fn run_server(
        config: config::JsonRpcConfig,
        db_backend: Arc<tokio::sync::RwLock<node::database::rocksdb::Backend>>,
        event_receiver: tokio::sync::broadcast::Receiver<events::NodeBroadcastEvent>, // Or RelocatedRuesEvent
    ) -> Result<(), anyhow::Error> {
        // 1. Initialize Metrics
        let metrics_handle = infrastructure::metrics::init_metrics_recorder()?;

        // 2. Initialize DB Adapter
        let db_adapter = Arc::new(infrastructure::db::RuskDbAdapter::new(db_backend));

        // 3. Initialize Subscription Manager (passing event_receiver)
        let subscription_manager = Arc::new(tokio::sync::RwLock::new(
            infrastructure::subscription::SubscriptionManager::new(event_receiver, /* other deps */)
        ));

        // 4. Initialize Manual Rate Limiters
        let manual_rate_limiters = Arc::new(
            infrastructure::manual_limiter::ManualRateLimiters::new(config.rate_limit.clone())?
        );

        // 5. Create AppState
        let state = infrastructure::state::AppState::new(
            Arc::new(config),
            db_adapter,
            subscription_manager,
            // Pass metrics handle or configure global usage
            Arc::new(infrastructure::metrics::MetricsCollector::new(metrics_handle)),
            manual_rate_limiters,
        );

        // 6. Build RPC Module
        let rpc_module = service::build_rpc_module(state.clone());

        // 7. Build jsonrpsee Server
        let server = server::setup_server(state, rpc_module).await?;

        // 8. Start server & handle shutdown
        server.start().await?;
        // ... handle shutdown signal ...
        server.stop().await;

        Ok(())
    }
}
```

## jsonrpsee and Tower Integration

The server leverages `jsonrpsee` for core JSON-RPC handling and can integrate `tower` middleware for common cross-cutting concerns.

### jsonrpsee Components

1. **`ServerBuilder`:** Configures HTTP/WebSocket listeners, ports, TLS, connection limits, message sizes, and middleware.
2. **`Server`:** The running server instance.
3. **`RpcModule`:** Collection of registered RPC methods and subscriptions.
4. **`#[rpc]` Macros:** Define RPC interfaces on traits.
5. **`SubscriptionSink`:** Handle for managing a single client subscription.
6. **`ErrorObjectOwned`:** Standard JSON-RPC error structure used in results.

### Tower Middleware Integration

`jsonrpsee` allows integration of `tower::Layer` middleware primarily for the HTTP transport:

- **HTTP Middleware:** Apply layers like `CorsLayer`, `TraceLayer`, `TimeoutLayer`, `tower_governor::GovernorLayer` using `ServerBuilder::http_middleware`.
- **WebSocket Middleware:** WebSocket connections are handled differently. Middleware applying to the *entire connection lifecycle* isn't typically done via standard Tower layers applied to the server builder. Instead:
  - **Connection Validation:** Use hooks like `ServerBuilder::ws_rpc_connect_validator` for checks (e.g., rate limiting, authentication) *before* the RPC module is invoked for the connection.
  - **Per-Message Logic:** Complex per-message processing would likely need to be built into the RPC method implementations or potentially via custom `RpcModule` extensions if `jsonrpsee` supports them.

Common Middleware Used:

1. **Rate Limiting (HTTP):** `tower_governor::GovernorLayer` applied via `http_middleware`.
2. **Logging:** `tower_http::trace::TraceLayer` applied via `http_middleware`.
3. **Timeout (HTTP):** `tower_http::timeout::TimeoutLayer` applied via `http_middleware`.
4. **CORS (HTTP):** `tower_http::cors::CorsLayer` applied via `http_middleware`.

### Context Propagation

- `AppState` (or parts of it) can be made available to RPC method implementations using `jsonrpsee`'s context features (`#[method(context = C)]`, `#[subscription(context = C)]`).
- The `AppState` itself needs to be passed when building the server/module.

## Implementation Guidelines

### Server Initialization

```rust
// In server.rs or initialization logic
use jsonrpsee::server::{ServerBuilder, ServerHandle};
use jsonrpsee::RpcModule;
use std::net::SocketAddr;
use tower_http::cors::{Any, CorsLayer};
// ... other imports

async fn setup_server(
    state: AppState,
    module: RpcModule<AppState>,
) -> Result<(ServerHandle, SocketAddr), anyhow::Error> {
    let cors = CorsLayer::new()
        .allow_methods([Method::POST])
        .allow_origin(Any) // Configure appropriately
        .allow_headers([CONTENT_TYPE]);

    // Example: Add tower-governor middleware
    let governor_config = Box::new(
        tower_governor::governor::GovernorConfigBuilder::default()
            .per_second(10)
            .burst_size(30)
            .key_extractor(tower_governor::key_extractor::PeerIpKeyExtractor)
            .finish()
            .unwrap(),
    );

    let http_middleware = tower::ServiceBuilder::new()
        .layer(tower_http::trace::TraceLayer::new_for_http())
        .layer(cors)
        .layer(tower_governor::GovernorLayer { config: governor_config }); // Apply governor

    let builder = ServerBuilder::new()
        .http_only() // Start with HTTP only for Stage 1
        // .ws_only() // Or enable WS for Stage 2
        // .enable_ws_ping() // Configure WS features if needed
        .http_middleware(http_middleware); // Apply middleware

    // For Stage 2, add WS listener configuration:
    // let builder = builder.ws_rpc_connect_validator(...);

    let server = builder.build(state.config().http().bind_address()).await?;
    // For Stage 2, also bind WebSocket: `server.start_ws(ws_bind_addr).await?`

    let addr = server.local_addr()?;
    let handle = server.start(module)?;

    Ok((handle, addr))
}
```

### RPC Module Definition

```rust
// In service/mod.rs or similar
use jsonrpsee::{RpcModule, ErrorObjectOwned};
use jsonrpsee::proc_macros::rpc;
use crate::jsonrpc::infrastructure::state::AppState;
// ... import service impls ...

// Define traits for RPC methods
#[rpc(server, namespace = "block")]
pub trait BlockRpc {
    #[method(name = "getBlockByHeight")]
    async fn get_block_by_height(&self, context: Context<AppState>, height: u64) -> Result<Option<serde_json::Value>, ErrorObjectOwned>;
    // ... other block methods
}

#[rpc(server, subscription, namespace = "stream")]
pub trait SubscriptionRpc {
    #[subscription(name = "subscribeEvents", item = String)]
    async fn subscribe_events(&self, context: Context<AppState>);

    #[unsubscribe(name = "unsubscribeEvents")]
    async fn unsubscribe_events(&self, context: Context<AppState>, subscription_id: String) -> Result<bool, ErrorObjectOwned>;
}

// Function to build the final module
pub fn build_rpc_module(state: AppState) -> RpcModule<AppState> {
    let mut module = RpcModule::new(state);

    // Register HTTP method implementations (Stage 1)
    module.merge(BlockRpcImpl.into_rpc()).unwrap();
    module.merge(TransactionRpcImpl.into_rpc()).unwrap();
    // ... merge other service impls ...

    // Register WebSocket subscription implementations (Stage 2)
    // module.merge(SubscriptionRpcImpl.into_rpc()).unwrap();

    module
}
```

### HTTP Method Implementation Example

```rust
// In service/block.rs
use crate::jsonrpc::infrastructure::state::AppState;
use jsonrpsee::proc_macros::rpc;
use jsonrpsee::{ErrorObjectOwned, types::ErrorObject};

// Implement the trait
pub struct BlockRpcImpl;

#[async_trait::async_trait]
impl BlockRpcServer for BlockRpcImpl {
    async fn get_block_by_height(&self, context: Context<AppState>, height: u64) -> Result<Option<serde_json::Value>, ErrorObjectOwned> {
        log::info!("Handling getBlockByHeight for height: {}", height);

        // Access AppState components via context
        let db = context.db_adapter();
        let config = context.config();
        
        // Check manual rate limits if needed
        // context.manual_rate_limiters().check_method_limit(...) ?

        match db.get_block_by_height(height).await {
            Ok(Some(block_data)) => {
                // Convert block_data to serde_json::Value
                Ok(Some(serde_json::to_value(block_data).map_err(|e| ErrorObject::internal_error())?))
            }
            Ok(None) => Ok(None),
            Err(db_err) => {
                log::error!("Database error: {}", db_err);
                // Convert db_err to ErrorObjectOwned using jsonrpc::error::Error
                let app_error: crate::jsonrpc::error::Error = db_err.into();
                Err(app_error.into_error_object(config.sanitization()))
            }
        }
    }
}
```

### WebSocket Subscription Implementation Example

```rust
// In service/subscription.rs
use crate::jsonrpc::infrastructure::state::AppState;
use jsonrpsee::proc_macros::rpc;
use jsonrpsee::{ErrorObjectOwned, SubscriptionSink};
use jsonrpsee::types::SubscriptionId;
use crate::jsonrpc::infrastructure::subscription::Topic;

// Implement the trait
pub struct SubscriptionRpcImpl;

#[async_trait::async_trait]
impl SubscriptionRpcServer for SubscriptionRpcImpl {
    async fn subscribe_events(&self, context: Context<AppState>, sink: SubscriptionSink) {
        log::info!("Client connected for event subscription");
        sink.accept().await.unwrap(); // Acknowledge the subscription

        // Generate a unique SubscriptionId (e.g., using Uuid)
        let sub_id = SubscriptionId::from(uuid::Uuid::new_v4().to_string());

        // Add subscription to the SubscriptionManager
        let filter = None; // Or create a specific filter
        match context.subscription_manager().write().await.add_subscription(
            context.session_id(), // Need a way to get SessionId
            Topic::BlockAcceptance, // Example Topic
            sink.clone(), // Clone sink for the manager
            filter
        ).await {
            Ok(generated_id) => {
                 // Optionally send the subscription ID back to the client if needed by protocol
                 // sink.send(&SubscriptionMessage::from_json(&json!({ "subscription": generated_id })).unwrap()).await;
                 log::info!("Subscription {} added for topic {}", generated_id, Topic::BlockAcceptance);
            }
            Err(e) => {
                log::error!("Failed to add subscription: {}", e);
                // Attempt to close the sink with an error
                let _ = sink.close(ErrorObject::from(e).into_owned()).await;
            }
        }
    }

    async fn unsubscribe_events(&self, context: Context<AppState>, subscription_id: String) -> Result<bool, ErrorObjectOwned> {
        log::info!("Client requested unsubscribe for ID: {}", subscription_id);
        let parsed_id = SubscriptionId::from_str(&subscription_id).map_err(|_| ErrorObject::invalid_params("Invalid subscription ID format"))?;

        match context.subscription_manager().write().await.remove_subscription(parsed_id).await {
            Ok(_) => Ok(true),
            Err(e) => {
                 log::warn!("Failed to remove subscription {}: {}", subscription_id, e);
                 Err(ErrorObject::from(e).into_owned())
            }
        }
    }
}
```

### Application State Definition

```rust
// In infrastructure/state.rs
use std::sync::Arc;
use tokio::sync::RwLock;
use crate::jsonrpc::config::JsonRpcConfig;
use crate::jsonrpc::infrastructure::db::DatabaseAdapter;
use crate::jsonrpc::infrastructure::subscription::SubscriptionManager; // Actual manager
use crate::jsonrpc::infrastructure::metrics::MetricsCollector;
use crate::jsonrpc::infrastructure::manual_limiter::ManualRateLimiters;

#[derive(Clone)]
pub struct AppState {
    config: Arc<JsonRpcConfig>,
    db_adapter: Arc<dyn DatabaseAdapter>,
    subscription_manager: Arc<RwLock<SubscriptionManager>>,
    metrics_collector: Arc<MetricsCollector>,
    manual_rate_limiters: Arc<ManualRateLimiters>,
}

impl AppState {
    pub fn new(
        config: Arc<JsonRpcConfig>,
        db_adapter: Arc<dyn DatabaseAdapter>,
        subscription_manager: Arc<RwLock<SubscriptionManager>>,
        metrics_collector: Arc<MetricsCollector>,
        manual_rate_limiters: Arc<ManualRateLimiters>,
    ) -> Self {
        Self {
            config,
            db_adapter,
            subscription_manager,
            metrics_collector,
            manual_rate_limiters,
        }
    }

    // Public getters for components
    pub fn config(&self) -> &Arc<JsonRpcConfig> { &self.config }
    pub fn db_adapter(&self) -> &Arc<dyn DatabaseAdapter> { &self.db_adapter }
    pub fn subscription_manager(&self) -> &Arc<RwLock<SubscriptionManager>> { &self.subscription_manager }
    pub fn metrics_collector(&self) -> &Arc<MetricsCollector> { &self.metrics_collector }
    pub fn manual_rate_limiters(&self) -> &Arc<ManualRateLimiters> { &self.manual_rate_limiters }
}
```

## Initialization Sequence

1. Load `JsonRpcConfig` from file/env.
2. Initialize node components (Database Backend, Event Broadcast channel).
3. Initialize Metrics Recorder.
4. Initialize `RuskDbAdapter`.
5. Initialize `SubscriptionManager` (passing event receiver).
6. Initialize `ManualRateLimiters`.
7. Create `AppState` instance, wrapping components in `Arc`/`Arc<RwLock>`.
8. Build the merged `RpcModule` by creating service implementations (passing `AppState` if needed) and merging their modules.
9. Configure `jsonrpsee::ServerBuilder`:
    - Set HTTP/WebSocket listeners and ports.
    - Apply HTTP Tower middleware (CORS, Governor, Trace, etc.).
    - Configure WebSocket connection validators (e.g., for manual rate limiting).
    - Configure TLS if needed.
10. Build and start the `jsonrpsee::Server`, passing the `RpcModule`.
11. Handle graceful shutdown signals.

## Error Handling Strategy

The JSON-RPC server implements a layered error handling approach using `thiserror` for defining specific error types per layer and `jsonrpsee::types::ErrorObjectOwned` as the final wire format.

### Error Structure

Each logical layer or significant component has its own error module:

```text
jsonrpc/
├── error.rs               # Top-level `Error` enum, wraps others
├── config.rs              # Contains `ConfigError` (though defined here, conceptually part of config)
├── service/
│   └── error.rs           # `ServiceError` enum, wraps specific service errors
└── infrastructure/
    ├── error.rs           # `InfrastructureError` enum, wraps specific infra errors
    ├── db.rs              # Contains `DbError` (defined here)
    ├── manual_limiter.rs  # Contains `ManualLimiterError` (defined here, wrapped by infra::error)
    ├── state.rs           # Contains  `StateError` (defined here)
    └── subscription/
        └── error.rs       # `SubscriptionError` enum
```

*Note: Specific errors like `DbError` might be defined within their respective modules (`db.rs`) but are conceptually part of the infrastructure error hierarchy and wrapped by `infrastructure::error::Error`. The top-level `error.rs` wraps errors from `service::error`, `infrastructure::error`, and `config::ConfigError`.*

### Error Types

Define specific error enums for each layer using `thiserror`, ensuring they implement `std::error::Error` and `Display`.

```rust
// Example: infrastructure::error::DbError
use thiserror::Error;

#[derive(Debug, Error)]
pub enum DbError {
    #[error("Database connection error: {0}")]
    Connection(String),
    #[error("Query failed: {0}")]
    QueryFailed(String),
    #[error("Resource not found: {0}")]
    NotFound(String),
    // ... other variants
}

// Main jsonrpc::error::Error
use thiserror::Error;
use crate::jsonrpc::infrastructure;
use crate::jsonrpc::service;
// ...

#[derive(Debug, Error)]
pub enum Error {
    #[error(transparent)]
    Config(#[from] config::ConfigError),
    #[error(transparent)]
    Infrastructure(#[from] infrastructure::error::Error),
    #[error(transparent)]
    Service(#[from] service::error::Error),
    #[error("Serialization error: {0}")]
    Serialization(#[from] serde_json::Error),
    #[error("Invalid parameters: {0}")]
    InvalidParams(String),
    #[error("Internal server error: {0}")]
    Internal(String),
    // ... other mappings ...
}
```

### Error Conversion (`into_error_object`)

Implement conversion from the internal `jsonrpc::error::Error` to `jsonrpsee::types::ErrorObjectOwned`:

```rust
// In jsonrpc::error
use jsonrpsee::types::{error::ErrorCode, ErrorObjectOwned};
use crate::jsonrpc::config::SanitizationConfig;

impl Error {
    pub fn into_error_object(self, sanitize_config: &SanitizationConfig) -> ErrorObjectOwned {
        let (code, message, data) = match self {
            Error::Config(e) => (ErrorCode::InternalError.code(), format!("Configuration error: {}", e), None),
            Error::Infrastructure(e) => (
                // Map infra errors to codes
                ErrorCode::InternalError.code(),
                format!("Infrastructure error: {}", e),
                None
            ),
            Error::Service(e) => (
                // Map service errors to codes (potentially custom range)
                -32001, // Example custom code
                format!("Service error: {}", e),
                None
            ),
            Error::Serialization(e) => (ErrorCode::ParseError.code(), "Serialization error".to_string(), None),
            Error::InvalidParams(msg) => (ErrorCode::InvalidParams.code(), msg, None),
            Error::Internal(msg) => (ErrorCode::InternalError.code(), msg, None),
            // ... other mappings ...
        };

        // Apply sanitization to the message
        let sanitized_message = sanitize_message(&message, sanitize_config).into_owned();

        ErrorObjectOwned::owned(code, sanitized_message, data)
    }
}

// sanitize_message helper function (implementation omitted for brevity)
fn sanitize_message<'a>(message: &'a str, config: &SanitizationConfig) -> std::borrow::Cow<'a, str> { 
    // ... implementation ...
     message.into() // Placeholder
}
```

RPC method implementations should catch internal errors, convert them to `jsonrpc::error::Error`, and then use `into_error_object()` before returning them as `Err(...)`.

### JSON-RPC Error Codes

Map internal errors to standard JSON-RPC error codes:

| Code   | Message          | Description                     |
| ------ | ---------------- | ------------------------------- |
| -32700 | Parse error      | Invalid JSON                    |
| -32600 | Invalid request  | Not conforming to JSON-RPC spec |
| -32601 | Method not found | Method does not exist           |
| -32602 | Invalid params   | Invalid parameters              |
| -32603 | Internal error   | Internal JSON-RPC error         |

Custom error code ranges:

| Code Range       | Category                     |
| ---------------- | ---------------------------- |
| -32000 to -32099 | Server errors                |
| -32100 to -32199 | Database errors              |
| -32200 to -32299 | Application logic errors     |
| -32300 to -32399 | Rate limiting and quotas     |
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

- **Connection Errors:** Handled by `jsonrpsee` during setup or via validators. Logged or cause connection rejection.
- **RPC Errors:** Methods invoked over WebSocket return `Result<_, ErrorObjectOwned>` just like HTTP methods. `jsonrpsee` sends the error object back over the WebSocket.
- **Subscription Errors:**
  - Errors during `subscribe*` calls return an `ErrorObjectOwned` to the client.
  - Errors adding the subscription internally (e.g., in `SubscriptionManager::add_subscription`) should ideally be propagated back so the `subscribe*` method can return an `ErrorObjectOwned`. If not possible, the `SubscriptionSink::close` method can be used to notify the client of the failure.
  - Errors during event *publishing* (e.g., client buffer full, rate limited) are handled by the `SubscriptionManager` (logged, stats updated, potentially dropping the subscription after repeated failures).

### Error Response Format

Standardize error responses:

- Include error code and message
- Add context-specific details when appropriate
- Normalize error representations across layers
- Maintain consistent severity levels

## Testing Strategy

1. **Unit Tests:** Test individual functions, modules, and components in isolation (e.g., config parsing, error conversion, filter logic, `RuskDbAdapter` methods with mock backend). Use mock objects extensively.
2. **Infrastructure Integration Tests:** Test interactions between infrastructure components (e.g., `AppState` initialization, `ManualRateLimiters` with config).
3. **Service Integration Tests (`tests/jsonrpc`)**:
    - Start a test instance of the `jsonrpsee` server (`ServerBuilder`).
    - Use `jsonrpsee::http_client::HttpClient` to test all HTTP RPC methods.
    - Use `jsonrpsee::ws_client::WsClient` to test WebSocket connectivity and all subscription RPC methods (`subscribe*`, `unsubscribe`, `getStatus`).
    - Mock dependencies like the `DatabaseAdapter` and the node's event source (`broadcast::channel`) to control test scenarios.
    - Verify correct responses for valid requests and appropriate `ErrorObjectOwned` for errors.
    - Test rate limiting (HTTP middleware, manual method limits, WS connection limits, subscription creation limits, event delivery limits).
    - Test subscription event filtering and delivery.
    - Test error handling paths and edge cases.
4. **End-to-End Tests:** (Potentially separate) Tests involving a fully running Rusk node and the JSON-RPC server, verifying interactions with real components.
5. **Benchmark Tests:** Measure performance under load using tools like `oha` or custom test clients.

## Implementation Plan (Staged Approach)

### Overview

This plan outlines the incremental implementation of the `jsonrpsee`-based JSON-RPC server, divided into two main stages to prioritize delivering HTTP functionality first, followed by WebSocket subscriptions.

### Stage 1: Core Infrastructure & HTTP Server

**Objective:** Implement the foundational server infrastructure (configuration, errors, state, DB, metrics, rate limiting), set up the `jsonrpsee` server for **HTTP only**, and implement all non-subscription RPC methods.

*Key Tasks:*

- **Core Infrastructure Setup:** Establish the base project structure, define comprehensive configuration (`JsonRpcConfig`), implement layered error handling (`jsonrpc::error`), create the shared application state (`AppState`), implement the database adapter (`DatabaseAdapter`), set up metrics collection (`infrastructure::metrics`), and build the manual rate limiting system (`ManualRateLimiters`).
- **HTTP Server Setup:** Initialize and configure the `jsonrpsee::Server` for HTTP transport, integrate necessary Tower middleware (e.g., `tower-governor` for rate limiting, CORS, tracing), define server-side RPC traits (`#[rpc(server)]`) for all non-subscription service categories (Block, Tx, Contract, Network, Prover).
- **Implement HTTP Services:** Develop the core logic within service implementations (e.g., `BlockRpcImpl`) for all defined HTTP RPC methods, handling requests, interacting with the `AppState` (Database, Config, Rate Limiters), and formatting responses or errors.
- **Testing:** Create unit tests for core infrastructure components (config, errors, state), integration tests for the database adapter against a real backend, and comprehensive HTTP client integration tests (`jsonrpsee::http_client`) verifying all RPC methods, rate limiting, error handling, and other server features.

### Stage 2: WebSocket and Subscription Implementation

**Objective:** Add WebSocket support to the server, implement the chosen subscription management strategy, implement subscription-related RPC methods, and add WebSocket-specific testing.

*Key Tasks:*

- **Subscription Infrastructure:** Implement core subscription types (e.g., `Topic`, `SubscriptionId`, parameter structs, `SubscriptionError`), develop event filtering logic (`Filter` trait and implementations), and build the chosen `SubscriptionManager` variant (including the background event processing task, state management, and integration with `AppState`).
- **WebSocket Server Setup:** Enable and configure the WebSocket listener in the `jsonrpsee::ServerBuilder`, integrate connection-level validation (e.g., manual rate limiting using `ws_rpc_connect_validator`), define subscription-specific RPC traits (`#[rpc(subscription)]`), and merge the subscription service module into the main `RpcModule`.
- **Implement Subscription Service:** Develop the logic for subscription-related RPC methods (`subscribe*`, `unsubscribe`, `getSubscriptionStatus`) within a service implementation (e.g., `SubscriptionRpcImpl`), interacting with the `SubscriptionManager` to manage subscription lifecycles and status.
- **Testing:** Create unit tests for the subscription infrastructure (manager logic, filters, types), comprehensive WebSocket client integration tests (`jsonrpsee::ws_client`) covering connection, subscription lifecycle (subscribing, event delivery, filtering, rate limits, unsubscribing, status checks), and specific tests for the background event processing task's behavior and error handling.

### Integration Testing Schedule

- [ ] After Stage 1: Test all HTTP RPC methods and core infrastructure (config, errors, metrics, HTTP rate limits).
- [ ] After Stage 2: Test WebSocket connectivity, all subscription methods, event delivery with filters, WebSocket rate limits, and subscription cleanup.

### Performance Testing

- Conduct load testing after each stage
- Perform comprehensive performance testing after all stages are complete
- Optimize based on identified bottlenecks

### Documentation Updates

- Update API documentation after each stage
- Create examples for each implemented method
- Document any deviations from the original specification

### Final Review

- Conduct security review of the entire API
- Verify implementation matches specification
- Perform backwards compatibility validation
- Ensure all error cases are handled properly
