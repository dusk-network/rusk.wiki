# JSON-RPC Server Architecture Specification

- [JSON-RPC Server Architecture Specification](#json-rpc-server-architecture-specification)
  - [Core Architecture](#core-architecture)
    - [Architectural Components](#architectural-components)
    - [Component Diagram](#component-diagram)
  - [Component Responsibilities](#component-responsibilities)
    - [Transport Layer (`axum`, `axum-server`, Legacy WS)](#transport-layer-axum-axum-server-legacy-ws)
      - [HTTP Listener (`axum`, `axum-server`)](#http-listener-axum-axum-server)
      - [WebSocket Listener (Legacy / Future `axum` Integration)](#websocket-listener-legacy--future-axum-integration)
    - [JSON-RPC Handling Layer (`jsonrpsee`)](#json-rpc-handling-layer-jsonrpsee)
      - [RPC Method Traits (`#[rpc]`)](#rpc-method-traits-rpc)
      - [Method Implementations](#method-implementations)
      - [Module Merging \& Service Creation](#module-merging--service-creation)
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
  - [Axum, jsonrpsee, and Tower Integration](#axum-jsonrpsee-and-tower-integration)
    - [Core Components \& Interaction](#core-components--interaction)
    - [Tower Middleware Integration with Axum](#tower-middleware-integration-with-axum)
    - [Context Propagation](#context-propagation)
  - [Implementation Guidelines](#implementation-guidelines)
    - [Server Initialization (`axum` based)](#server-initialization-axum-based)
    - [RPC Module Definition](#rpc-module-definition)
    - [HTTP Method Implementation Example](#http-method-implementation-example)
    - [WebSocket Subscription Implementation Example (Conceptual for Stage 2)](#websocket-subscription-implementation-example-conceptual-for-stage-2)
    - [Application State Definition](#application-state-definition)
  - [Initialization Sequence (`axum` based)](#initialization-sequence-axum-based)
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
    - [Stage 1: Core Infrastructure \& `axum` HTTP Server](#stage-1-core-infrastructure--axum-http-server)
    - [Stage 2: WebSocket and Subscription Implementation (`axum` Integration)](#stage-2-websocket-and-subscription-implementation-axum-integration)
    - [Integration Testing Schedule](#integration-testing-schedule)
    - [Performance Testing](#performance-testing)
    - [Documentation Updates](#documentation-updates)
    - [Final Review](#final-review)

## Core Architecture

The JSON-RPC server will be implemented as a module within the Rusk node. It utilizes `axum` as the web server framework, handling HTTP(S) connections and routing. The core JSON-RPC logic, including method definitions and dispatch, is managed by the `jsonrpsee` library, which is integrated as a `tower::Service` mounted onto the `axum` router. This architecture supports interaction according to the [JSON-RPC 2.0 specification](https://www.jsonrpc.org/specification).

**Transitional Phase (Post-Stage 1, Pre-Stage 2):** During the initial deployment phase (after Stage 1), the new `axum`-based server will handle **only HTTP JSON-RPC requests**. A separate, pre-existing legacy HTTP server within Rusk will continue to handle **WebSocket connections** exclusively. This temporary coexistence allows for incremental rollout. Stage 2 will focus on integrating WebSocket handling into the `axum` server and decommissioning the legacy server.

### Architectural Components

The system consists of these major conceptual layers and components:

1. **Transport Layer (`axum`, `axum-server`, Legacy WS)**
    - `axum`: Provides routing, middleware application, and request handling for HTTP.
    - `axum-server`: Handles binding to network interfaces, serving the `axum` application, and managing TLS (via `rustls`).
    - *Legacy WS Server (Temporary):* An existing HTTP server component handles WebSocket connections during the transition phase.*

2. **JSON-RPC Handling Layer (`jsonrpsee`)**
    - Provides tools to define RPC methods (`#[rpc]` macros).
    - Builds an `RpcModule` containing the defined methods.
    - Converts the `RpcModule` into a `tower::Service` (`RpcService`) suitable for integration with `axum`.
    - Handles JSON-RPC request parsing, method dispatch within the service, and response/error formatting according to the spec.
    - Manages subscription lifecycles via `SubscriptionSink` (relevant for Stage 2).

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
        - `SubscriptionManager`: Manages event subscriptions (primary use in Stage 2).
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

*Note: Layer 1 is provided by `axum` and `axum-server` (plus the temporary legacy WS server). Layer 2 leverages `jsonrpsee` to provide a service. Layers 3-7 represent the code implemented within the `rusk::jsonrpc` module.*

### Component Diagram

```text
                                       CLIENT APPLICATIONS
                                      ▲                   ▲
                                      │ HTTP              │ WebSocket
                                      │ (via axum)        │ (via Legacy Server - Stage 1)
                                      │                   │ (via axum - Stage 2)
                          ┌───────────┴───────────┐   ┌───┴───────────────────────┐
                          │    axum / axum-server │   │  Legacy WebSocket Server  │
                          │ (Transport Layer)     │   │ (Handles WS - Stage 1)    │
                          │ ┌───────────────────┐ │   └───────────┬───────────────┘
                          │ │ HTTP(S) Listener  │ │               │
                          │ │ (TLS via rustls)  │ │               │
                          │ └─────────┬─────────┘ │               │
                          │           │           │               │
                          │  Axum Router & Tower  │               │
                          │  Middleware (CORS,    │               │
                          │  Governor, Trace etc) │               │
                          │           │           │               │
                          │           ▼           │               │
                          │  Route: /rpc          │               │
                          │ ┌───────────────────┐ │               │
                          │ │ jsonrpsee Service │ │               │
                          │ │ (Tower Service)   │ │               │
                          │ └─────────┬─────────┘ │               │
                          └───────────│───────────┘               │
                                      │                           │
                                      ▼                           │
┌~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~┐
│               JSON-RPC HANDLING LAYER (`jsonrpsee`)               │
│┌─────────────────────────────────────────────────────────────────┐│
││                 jsonrpsee RPC MODULE (Internal)                 ││
││ ┌─────────────────┐ ┌───────────────┐...┌─────────────┐         ││
││ │ Trait `FooRpc`  │ │ Trait `BarRpc`│   │ Trait `Sub` │         ││
││ └───────┬─────────┘ └───────┬───────┘   └──────┬──────┘         ││
││         │                   │                  │ (Stage 2)      ││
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
│         │                   │                       │ (Stage 2)   │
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
│ (State Manager) │              │ (Stage 2)      │ Metrics         │
└─────────────────┴──────────────┴────────────────┴─────────────────┘
                                 │
                                 ▼
┌───────────────────────────────────────────────────────────────────┐
│                      BLOCKCHAIN NODE CORE                         │
│                   (DB Backend, Event Sources)                     │
└───────────────────────────────────────────────────────────────────┘
```

## Component Responsibilities

### Transport Layer (`axum`, `axum-server`, Legacy WS)

Managed by `axum` for routing/handling, `axum-server` for binding/serving, and the legacy server for WS (temporarily).

#### HTTP Listener (`axum`, `axum-server`)

- Uses `axum-server` to bind to a specified network address and port for HTTP/HTTPS traffic.
- `axum-server` handles TLS termination using `rustls` based on configuration.
- `axum::Router` defines routes (e.g., `/health`, `/rpc`).
- Tower middleware (CORS, Rate Limiting, Tracing etc.) is applied to the `axum::Router` using `.layer()`.
- Requests for the `/rpc` route are forwarded to the `jsonrpsee` `tower::Service`.

#### WebSocket Listener (Legacy / Future `axum` Integration)

- **Stage 1:** Handled entirely by a separate, pre-existing legacy HTTP server component within Rusk. This server listens on its configured address and manages WebSocket connections independently.
- **Stage 2:** WebSocket handling will be integrated into the `axum` server. This will likely involve:
  - Using `axum::extract::ws::WebSocketUpgrade` extractor on a specific route (e.g., `/ws`).
  - Handing off the upgraded WebSocket connection to a `jsonrpsee`-based handler or service capable of managing the JSON-RPC protocol and subscriptions over WebSocket.
  - Decommissioning the legacy WebSocket server.

### JSON-RPC Handling Layer (`jsonrpsee`)

Provides the core JSON-RPC processing logic as a `tower::Service` hosted within `axum`.

#### RPC Method Traits (`#[rpc]`)

- Define the available methods using `jsonrpsee`\'s `#[rpc(server, client, subscription)]` procedural macros on traits.
- Specify method names, parameters, and return types (`Result<T, ErrorObjectOwned>`).
- Use `#[method(name = \"...\")]` for specific method naming.
- Use `#[subscription(name = \"...\", item = T)]` for subscription methods (Stage 2), defining the notification type `T`.
- Use `#[unsubscribe(name = \"...\")]` for unsubscribe methods (Stage 2).

#### Method Implementations

- Concrete structs implement the RPC traits.
- Implementations receive `&self` (potentially with `AppState` context injected if configured).
- Contain the core logic for handling requests, interacting with domain/infrastructure layers via `AppState`.
- For subscriptions (Stage 2), implementations interact with the `SubscriptionSink`.

#### Module Merging \& Service Creation

- Individual RPC trait implementations (e.g., `BlockRpcImpl`, `SubscriptionRpcImpl`) are converted into `RpcModule` instances.
- These modules are combined into a single, unified `RpcModule` using `RpcModule::merge()`.
- The final merged module is converted into a `tower::Service` (e.g., `RpcService`) using methods like `RpcModule::into_rpc`. This service is then mounted onto the `axum` router.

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

(Relevant primarily for Stage 2)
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

#### Rate Limiter (Manual \& Middleware)

- **Middleware:** Applied to the `axum::Router` using `tower-governor` via `.layer()`. Limits overall HTTP requests based on IP or other criteria.
- **Manual:** Custom `ManualRateLimiters` struct in `AppState` for fine-grained limiting checked within RPC method implementations.
- **WebSocket Limits (Stage 2):** Connection and event delivery limits will need to be integrated into the `axum`-based WebSocket handling and the `SubscriptionManager`.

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
2. `db_adapter: Arc<dyn DatabaseAdapter + Send + Sync>`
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
├── server.rs              # Server setup (`run_server`, `setup_router`, `load_tls_config`)
├── service/               # Business logic for RPC methods (delegates to infrastructure)
│   ├── mod.rs             # Exports services, defines `build_rpc_module`, `build_rpc_service`
│   ├── error.rs           # Domain/business logic error types (`ServiceError`)
│   ├── block.rs           # Block-related RPC logic (`BlockRpc` trait, `BlockRpcImpl`)
│   ├── transaction.rs     # Transaction-related RPC logic (`TransactionRpc` trait, `TransactionRpcImpl`)
│   ├── contract.rs        # Contract-related RPC logic
│   ├── network.rs         # Network-related RPC logic
│   ├── prover.rs          # Prover-related RPC logic
│   └── subscription.rs    # Subscription RPC method implementations (`SubscriptionRpc` trait, `SubscriptionRpcImpl`)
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
        ├── manager.rs     # Core subscription manager logic (`SubscriptionManager`)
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

1. **Initialization:** A setup function (e.g., `rusk::jsonrpc::server::run_server`) takes necessary node components (like the database backend handle, the node\'s event broadcast receiver for Stage 2) and the `JsonRpcConfig` to initialize `AppState`. This function then sets up the `axum` router, creates the `jsonrpsee` service using the `AppState`, mounts the service on the router, and starts the `axum-server`.
2. **Database Interaction:** The `RuskDbAdapter` within `AppState` uses the node\'s database backend handle.
3. **Event Consumption (Stage 2):** The `SubscriptionManager` will take a `Receiver` end of a `tokio::sync::broadcast` channel created and populated by the node\'s event producers.
4. **Coexistence (Temporary):** The `RuskNodeBuilder` continues to initialize and run the legacy HTTP server alongside spawning the task for the new `axum`-based JSON-RPC server during the transition phase.

```rust
// Example structure (simplified, focusing on axum setup)

pub mod jsonrpc {
    // Assuming server.rs contains run_server, setup_router, load_tls_config
    pub mod server;
    pub mod config;
    pub mod error;
    pub mod infrastructure;
    pub mod model;
    pub mod service;

    // Re-export the main run function
    pub use server::run_server;
}

// In RuskNodeBuilder::build_and_run (conceptual)
async fn build_and_run(self, /* ... other builder args ... */) -> Result<Node, NodeError> {
    // ... Load node config, initialize DB backend ...
    let db_backend = Arc::new(rocksdb::Backend::create_or_open(&self.db_path)?);

    // Load JSON-RPC Config
    let jsonrpc_config = match JsonRpcConfig::load(&self.jsonrpc_config_path) {
        Ok(cfg) => {
            info!("JSON-RPC config loaded successfully.");
            Some(Arc::new(cfg))
        }
        Err(e) => {
            warn!("Failed to load JSON-RPC config: {}. Server will not start.", e);
            None
        }
    };

    let node_event_bus = /* ... get the node's event broadcast channel sender ... */; // Needed for Stage 2

    // Conditionally initialize and spawn JSON-RPC server
    if let Some(config) = jsonrpc_config {
        if config.enabled {
            // Create DB Adapter
            let db_adapter = Arc::new(RuskDbAdapter::new(db_backend.clone()));

            // Initialize other AppState components (Metrics, Rate Limiters)
            let metrics_collector = Arc::new(MetricsCollector::new()); // Placeholder
            let manual_rate_limiters = Arc::new(ManualRateLimiters::from_config(&config.rate_limit));

            // Initialize Subscription Manager (Stage 2)
            let subscription_manager = {
                // let event_receiver = node_event_bus.subscribe(); // Subscribe to node events
                // Arc::new(RwLock::new(SubscriptionManager::new(event_receiver)))
                Arc::new(RwLock::new(SubscriptionManager::new())) // Stage 1 - dummy/empty manager
            };


            // Create AppState
            let app_state = Arc::new(AppState::new(
                config.clone(),
                db_adapter,
                subscription_manager,
                metrics_collector,
                manual_rate_limiters,
            ));

            // Spawn the new JSON-RPC server task
            info!("Spawning JSON-RPC server task...");
            tokio::spawn(async move {
                if let Err(e) = rusk::jsonrpc::run_server(app_state).await {
                    error!("JSON-RPC server failed: {}", e);
                }
            });
        } else {
            info!("JSON-RPC server is disabled in the configuration.");
        }
    }

    // Initialize and run the legacy WebSocket server (Stage 1 coexistence)
    if let Some(legacy_http_config) = self.legacy_http_config {
        // TODO: This legacy server handles WS in Stage 1. Remove in Stage 2.
        info!("Initializing legacy WebSocket server (temporary)...");
        // let legacy_ws_server = LegacyHttpServer::bind(&legacy_http_config.address).await?;
        // tokio::spawn(legacy_ws_server.run());
    }

    // ... rest of the node build and run process ...
    // Ok(Node { /* ... */ })
    unimplemented!() // Placeholder for Node construction
}
```

## Axum, jsonrpsee, and Tower Integration

The server leverages `axum` for web serving and routing, `jsonrpsee` for JSON-RPC protocol handling (as a service), and `tower` middleware applied via `axum`.

```rust
// In RuskNodeBuilder::build_and_run
// ... (load config, create db, create other AppState components) ...
let app_state = Arc::new(AppState::new(...));

// Spawn the new server task
tokio::spawn(async move {
    if let Err(e) = jsonrpc::run_server(app_state).await {
        error!("JSON-RPC server failed: {}", e);
    }
});

// ... keep the existing legacy http server setup block for WS (Stage 1) ...
// if let Some(http) = self.http {
//    // TODO: This legacy server handles WS in Stage 1. Remove in Stage 2.
//    _ws_server = Some(HttpServer::bind(...).await?);
// }
```

### Core Components \& Interaction

1. **`axum::Router`:** Defines URL paths and associates them with handlers or services. Handles middleware application via `.layer()`.
2. **`axum-server`:** Binds to the network socket, handles TLS via `rustls`, and serves the `axum` application.
3. **`jsonrpsee::RpcModule`:** Defines the JSON-RPC methods and subscriptions.
4. **`jsonrpsee::server::RpcService` (or similar):** The `RpcModule` converted into a `tower::Service`. This service is mounted onto the `axum` router (e.g., at `/rpc`). `axum` forwards requests matching the route to this service.
5. **`tower::ServiceBuilder`:** Used within `axum` via `.layer()` to apply middleware to routes or the entire router.

### Tower Middleware Integration with Axum

Middleware is applied directly to the `axum::Router`, not configured within `jsonrpsee`:

```rust
use axum::{routing::get, Router};
use tower::ServiceBuilder;
use tower_http::{cors::{Any, CorsLayer}, trace::TraceLayer};
use tower_governor::{governor::GovernorConfigBuilder, GovernorLayer, key_extractor::PeerIpKeyExtractor};
// ... other imports

async fn setup_router(
    app_state: Arc<AppState>, // If needed for state in middleware/other routes
    rpc_service: RpcService, // The jsonrpsee service
) -> Router {

    // Example: CORS Layer
    let cors_layer = CorsLayer::new()
        .allow_methods([Method::POST, Method::GET]) // Adjust methods as needed
        .allow_origin(Any) // Configure origin policy
        .allow_headers([CONTENT_TYPE]); // Adjust headers

    // Example: Governor Rate Limiting Layer
    // Note: Using PeerIpKeyExtractor requires ConnectInfo<SocketAddr>
    let governor_config = Box::new(
        GovernorConfigBuilder::default()
            .per_second(config_from_appstate.rate_limit.default_limit.requests_per_second()) // Use config
            .burst_size(config_from_appstate.rate_limit.default_limit.burst_size()) // Use config
            .key_extractor(PeerIpKeyExtractor)
            .finish()
            .unwrap(),
    );
    let governor_layer = GovernorLayer { config: governor_config };

    // Example: Trace Layer
    let trace_layer = TraceLayer::new_for_http();

    // Build middleware stack
    let middleware = ServiceBuilder::new()
        .layer(trace_layer)
        .layer(cors_layer);
        // .layer(governor_layer);

    Router::new()
        .route("/health", get(|| async { "OK" })) // Example health check
        .route("/rpc", axum::routing::any_service(rpc_service)) // Mount jsonrpsee service
        .with_state(app_state) // Make AppState available to Axum handlers/extractors
        .layer(middleware) // Apply middleware stack to all routes
        // Or apply middleware selectively: .route("/rpc", post_service(rpc_service).layer(governor_layer))
}
```

- **Middleware Scope:** Layers applied using `.layer(middleware)` on the `Router` apply to all routes defined *before* the `.layer()` call. Layers can also be applied per-route.
- **Rate Limiting:** `tower-governor` is applied as an `axum` layer.
- **WebSocket Middleware (Stage 2):** Middleware specific to WebSocket connections will need careful application, potentially within the WebSocket upgrade handler or custom layers interacting with `axum::extract::ws`.

### Context Propagation

- `AppState` can be made available to `axum` handlers using `axum::extract::State`.
- To make `AppState` available *within* the `jsonrpsee` RPC method implementations, `jsonrpsee` needs to be configured to expect and extract this context when the `RpcModule` / `RpcService` is created. The exact mechanism depends on how `jsonrpsee` is integrated as a service, but typically involves passing the state during service construction.

## Implementation Guidelines

### Server Initialization (`axum` based)

```rust
// In jsonrpc::server (or initialization logic)
use axum::{routing::get, Router, extract::ConnectInfo};
use http::{header::CONTENT_TYPE, Method};
use std::{net::SocketAddr, sync::Arc, time::Duration};
use tower::ServiceBuilder;
use tower_http::{cors::{Any, CorsLayer}, trace::TraceLayer};
use tower_governor::{governor::GovernorConfigBuilder, GovernorLayer, key_extractor::PeerIpKeyExtractor};
use tracing::{error, info};
use crate::jsonrpc::{
    config::{HttpServerConfig, JsonRpcConfig},
    infrastructure::state::AppState,
    service::{self, RpcService},
};

// Helper to load TLS configuration for axum-server
async fn load_tls_config(
    http_config: &HttpServerConfig,
) -> Result<Option<axum_server::tls_rustls::RustlsConfig>, anyhow::Error> {
    if let (Some(cert_path), Some(key_path)) = (&http_config.cert, &http_config.key) {
        info!("Loading TLS config from cert: {}, key: {}", cert_path.display(), key_path.display());
        let config = axum_server::tls_rustls::RustlsConfig::from_pem_file(cert_path, key_path)
            .await
            .map_err(|e| {
                error!("Failed to load TLS certificates: {}", e);
                anyhow::anyhow!("TLS configuration error: {}", e)
             })?;
        Ok(Some(config))
    } else {
        info!("TLS not configured.");
        Ok(None)
    }
}

// Helper to setup Axum router (merged with previous example)
async fn setup_router(
    app_state: Arc<AppState>,
    rpc_service: RpcService,
) -> Router {
    let config = app_state.config();

    // CORS Layer
    let cors_layer = CorsLayer::new()
        .allow_methods([Method::POST, Method::GET])
        .allow_origin(Any) // TODO: Configure origins
        .allow_headers([CONTENT_TYPE]);

    // Governor Rate Limiting Layer
    let governor_conf = Box::new(
        GovernorConfigBuilder::default()
            .per_second(config.rate_limit.default_limit.requests_per_second())
            .burst_size(config.rate_limit.default_limit.burst_size())
            .key_extractor(PeerIpKeyExtractor)
            .finish()
            .unwrap(),
    );
    let governor_layer = GovernorLayer { config: governor_conf };

    // Trace Layer
    let trace_layer = TraceLayer::new_for_http();

    let middleware = ServiceBuilder::new()
        .layer(trace_layer)
        .layer(cors_layer)
        .layer(governor_layer);

    Router::new()
        .route("/health", get(|| async { "OK" }))
        .route("/rpc", axum::routing::any_service(rpc_service))
        .layer(middleware)
        .with_state(app_state)
}

// Main server execution function (called by RuskNodeBuilder)
pub async fn run_server(app_state: Arc<AppState>) -> Result<(), anyhow::Error> {
    let config = app_state.config().clone();

    // 1. Build jsonrpsee RpcModule and convert to Tower Service
    let rpc_service = service::build_rpc_service(app_state.clone());

    // 2. Setup Axum Router
    let router = setup_router(app_state, rpc_service).await;

    // 3. Load TLS Config for axum-server
    let tls_config = load_tls_config(&config.http).await?;

    // 4. Prepare for graceful shutdown
    let shutdown_signal = async {
        tokio::signal::ctrl_c()
            .await
            .expect("failed to install CTRL+C signal handler");
        info!("Received Ctrl+C, initiating graceful shutdown...");
    };

    // 5. Bind and Serve
    let bind_address = config.http.bind_address;
    info!("Binding JSON-RPC server to {} (TLS: {})", bind_address, tls_config.is_some());

    if let Some(tls) = tls_config {
        axum_server::bind_rustls(bind_address, tls)
            .serve(router.into_make_service_with_connect_info::<SocketAddr>())\n            .with_graceful_shutdown(shutdown_signal)
            .await?;
    } else {
         axum_server::bind(bind_address)
            .serve(router.into_make_service_with_connect_info::<SocketAddr>())\n            .with_graceful_shutdown(shutdown_signal)
            .await?;
    }
    info!("JSON-RPC server has shut down gracefully.");
    Ok(()))
}
```

### RPC Module Definition

```rust
// In service/mod.rs or similar
use jsonrpsee::{RpcModule, RpcServiceBuilder}; // Example builder
use std::sync::Arc;
use crate::jsonrpc::{
    error::{self, Error}, // Assuming top-level Error and module
    infrastructure::state::AppState,
    service::{ // Assuming submodules for each service impl
        block::{BlockRpcImpl, BlockRpcServer},
        transaction::{TransactionRpcImpl, TransactionRpcServer},
        contract::{ContractRpcImpl, ContractRpcServer},
        network::{NetworkRpcImpl, NetworkRpcServer},
        prover::{ProverRpcImpl, ProverRpcServer},
        subscription::{SubscriptionRpcImpl, SubscriptionRpcServer}, // Stage 2
    },
};

// Define traits for RPC methods
#[rpc(server, namespace = "block")]
pub trait BlockRpc {
    #[method(name = "getBlockByHeight")]
    async fn get_block_by_height(&self, height: u64) -> RpcResult<Option<serde_json::Value>>;
    // ... other block methods
}

// Example Transaction trait (add others similarly)
#[rpc(server, namespace = "tx")]
pub trait TransactionRpc {
     #[method(name = "sendRawTransaction")]
     async fn send_raw_transaction(&self, raw_tx: String) -> RpcResult<String>; // Returns Tx Hash
}

// Example Subscription trait (Stage 2)
#[rpc(server, client, subscription, namespace = "stream")]
pub trait SubscriptionRpc {
    #[subscription(name = "subscribeNewBlocks" => "newBlock", item = serde_json::Value)]
    async fn subscribe_new_blocks(&self);

    #[unsubscribe(name = "unsubscribeNewBlocks")]
    async fn unsubscribe_new_blocks(&self, subscription_id: String) -> RpcResult<bool>;
}

// Define the concrete Tower Service type expected by Axum
pub type RpcService = tower::util::BoxCloneService<http::Request<axum::body::Body>, http::Response<axum::body::Body>, std::convert::Infallible>;

// Function to build the final RpcModule containing all method implementations
fn build_rpc_module(state: Arc<AppState>) -> RpcModule<Arc<AppState>> {
    let mut module = RpcModule::new(state.clone()); // Pass AppState here for context in methods

    // Register HTTP method implementations (Stage 1)
    module.merge(BlockRpcImpl.into_rpc()).expect("Failed to merge BlockRpc");
    // module.merge(TransactionRpcImpl.into_rpc()).expect("Failed to merge TransactionRpc");
    // ... merge other service impls ...

    // Register WebSocket subscription implementations (Stage 2)
    // module.merge(SubscriptionRpcImpl.into_rpc()).expect("Failed to merge SubscriptionRpc");

    module
}


// Tower Service Builder Example
use jsonrpsee::server::{Server, ServerConfig, TowerServiceBuilder};
use tower_http::cors::CorsLayer; // Example middleware
use std::time::Duration; // For example config

// Configure jsonrpsee server specifics (optional, adjust as needed)
let config = ServerConfig::builder()
    .max_connections(1000) // Example config
    .ping_interval(Duration::from_secs(30)) // Example WS ping config
    .build();

// Create the TowerServiceBuilder.
// We can optionally configure jsonrpsee-level middleware here,
// but prefer applying global middleware at the axum Router level if possible.
let tower_service_builder: TowerServiceBuilder<_, _> = Server::builder()
    .set_config(config)
    // Example: Applying middleware via jsonrpsee's builder (less common if using axum)
    // .set_http_middleware(tower::ServiceBuilder::new().layer(CorsLayer::permissive()))
    .to_service_builder();
```

### HTTP Method Implementation Example

```rust
// In service/block.rs
// ... imports ...

pub struct BlockRpcImpl;

#[async_trait::async_trait]
impl BlockRpcServer for BlockRpcImpl {
    // Method signature matches the trait definition
    async fn get_block_by_height(&self, context: Arc<AppState>, height: u64) -> RpcResult<Option<serde_json::Value>> {
        log::info!("Handling getBlockByHeight for height: {}", height);

        // Access AppState components
        let db = context.db_adapter();
        let config = context.config();
        
        // Check manual rate limits if needed
        // context.manual_rate_limiters().check_method_limit(...) ?

        match db.get_block_by_height(height).await {
            Ok(Some(block_data)) => {
                // Convert block_data to serde_json::Value
                log::debug!("Found block at height {}", height);
                match serde_json::to_value(block_data) {
                    Ok(json_value) => Ok(Some(json_value)),
                    Err(e) => {
                        log::error!("Serialization error for block {}: {}", height, e);
                        // Convert serialization error to internal JSON-RPC error
                        let app_error: error::Error = e.into();
                        Err(app_error.into_error_object(config.sanitization()))
                    }
                }
            }
            Ok(None) => {
                log::debug!("Block not found at height {}", height);
                Ok(None) // Block not found is not an error
            }
            Err(db_err) => {
                log::error!("Database error fetching block {}: {}", height, db_err);
                // Convert the specific database error into our top-level Error
                let app_error: error::Error = db_err.into();
                // Convert our Error into the JSON-RPC ErrorObjectOwned
                Err(app_error.into_error_object(config.sanitization()))
            }
        }
    }
}
```

### WebSocket Subscription Implementation Example (Conceptual for Stage 2)

```rust
// In service/subscription.rs
// ... imports ...
use jsonrpsee::{SubscriptionSink, types::SubscriptionId};
// ...

pub struct SubscriptionRpcImpl;

#[async_trait::async_trait]
impl SubscriptionRpcServer for SubscriptionRpcImpl {

    // Method to handle new subscription requests
    async fn subscribe_new_blocks(&self, context: Arc<AppState>, sink: SubscriptionSink) {
        info!("Handling subscribeNewBlocks request");

        // 1. Accept the subscription tentatively
        // This is necessary to get a SubscriptionId and keep the connection alive.
        // The sink needs to be accepted or rejected quickly.
        match sink.accept().await {
            Ok(()) => {
                let sub_id = sink.subscription_id();
                debug!("Subscription tentatively accepted with ID: {}", sub_id);

                // 2. Get exclusive write access to the SubscriptionManager
                let mut manager = context.subscription_manager().write().await;

                // 3. Try adding the subscription to the manager
                let params = SubscriptionParams::NewBlocks; // Define params struct/enum
                match manager.add_subscription(Topic::NewBlocks, params, sink).await {
                    Ok(actual_sub_id) => {
                        // Should ideally match the sink's ID, confirm if necessary
                        info!("Successfully subscribed client to NewBlocks with ID: {}", actual_sub_id);
                        // The manager now holds the sink and will send notifications.
                    }
                    Err(e) => {
                        error!("Failed to add subscription {} to manager: {}", sub_id, e);
                        // Explicitly reject/close the sink as adding failed
                        let app_error: error::Error = e.into();
                        let error_obj = app_error.into_error_object(context.config().sanitization());
                        if let Err(close_err) = sink.close(error_obj).await {
                             warn!("Failed to send close notification to sink {}: {}", sub_id, close_err);
                        }
                    }
                }
            }
            Err(e) => {
                // Sink was already closed or invalid
                error!("Failed to accept subscription sink: {}", e);
            }
        }
        // Keep the connection alive implicitly by holding the sink in the manager
    }

    // Method to handle unsubscription requests
    async fn unsubscribe_new_blocks(&self, context: Arc<AppState>, subscription_id: String) -> RpcResult<bool> {
        info!("Handling unsubscribeNewBlocks request for ID: {}", subscription_id);

        // Attempt to parse the SubscriptionId
        let sub_id = match SubscriptionId::parse(&subscription_id) {
            Ok(id) => id,
            Err(_) => {
                warn!("Invalid subscription ID format: {}", subscription_id);
                let err = Error::InvalidParams("Invalid subscription ID format".to_string());
                return Err(err.into_error_object(context.config().sanitization()));
            }
        };

        // Get write access to the manager
        let mut manager = context.subscription_manager().write().await;

        // Attempt to remove the subscription
        match manager.remove_subscription(sub_id).await {
            Ok(removed) => {
                if removed {
                    info!("Successfully unsubscribed ID: {}", subscription_id);
                } else {
                    warn!("Attempted to unsubscribe non-existent ID: {}", subscription_id);
                }
                Ok(removed)
            }
            Err(e) => {
                error!("Error removing subscription {}: {}", subscription_id, e);
                let app_error: error::Error = e.into();
                Err(app_error.into_error_object(context.config().sanitization()))
            }
        }
    }
}

// In server.rs (Conceptual Stage 2 Axum WS Handler)
use axum::{
    extract::{ws::{WebSocket, WebSocketUpgrade}, State, ConnectInfo},
    response::Response,
};

async fn websocket_handler(
    ws: WebSocketUpgrade,
    State(state): State<Arc<AppState>>,
    ConnectInfo(addr): ConnectInfo<SocketAddr>, // Extract client IP if needed
    // ... potentially other extractors for auth/context ...
) -> Response {
    info!("Incoming WebSocket upgrade request from: {}", addr);
    // Upgrade the connection and pass it to our handler function
    ws.on_upgrade(move |socket| handle_websocket_connection(socket, state, addr))
}

// Function to handle the established WebSocket connection
async fn handle_websocket_connection(socket: WebSocket, state: Arc<AppState>, addr: SocketAddr) {
    info!("WebSocket connection established from: {}", addr);

    // --- This part requires the actual jsonrpsee integration API --- //
    // Goal: Serve the RpcModule over the existing `socket` (which implements AsyncRead + AsyncWrite + Unpin)
    // Look for functions like `jsonrpsee::server::serve_on` or similar in jsonrpsee docs/examples.

    // Conceptual Example (replace with actual jsonrpsee code):
    use jsonrpsee::server::ServerBuilder;

    let module = crate::jsonrpc::service::build_rpc_module(state.clone());

    // Hypothetical function to serve on an existing stream
    match jsonrpsee::server::serve_on_stream(module, socket).await {
        Ok(_) => {
            info!("WebSocket connection from {} closed gracefully.", addr);
        }
        Err(e) => {
            error!("WebSocket connection from {} failed: {}", addr, e);
        }
    }

    // TODO: Replace conceptual code above with the actual jsonrpsee API.
    warn!("WebSocket handling logic not fully implemented - requires jsonrpsee::server::serve_on_stream or equivalent.");
    // Need to keep the connection alive or it will drop immediately.
    // The actual `serve_on_stream` would likely handle this.
    // For now, just drop: socket.close().await.ok();
}

// In setup_router (Stage 2):
router = router.route("/ws", get(websocket_handler));
```

### Application State Definition

```rust
// In infrastructure/state.rs
use std::sync::Arc;
use tokio::sync::RwLock;
use crate::jsonrpc::config::JsonRpcConfig;
use crate::jsonrpc::infrastructure::db::DatabaseAdapter;
use crate::jsonrpc::infrastructure::subscription::manager::SubscriptionManager; // Actual manager
use crate::jsonrpc::infrastructure::metrics::MetricsCollector;
use crate::jsonrpc::infrastructure::manual_limiter::ManualRateLimiters;

/// Shared application state accessible by all JSON-RPC methods and background tasks.
///
/// Components are wrapped in `Arc` or `Arc<RwLock>` to allow thread-safe access
/// across asynchronous tasks and requests.
#[derive(Clone)]
pub struct AppState {
    /// Server configuration settings.
    config: Arc<JsonRpcConfig>,
    /// Adapter for interacting with the blockchain database.
    db_adapter: Arc<dyn DatabaseAdapter + Send + Sync>, // Ensure trait object is Send + Sync
    /// Manages WebSocket event subscriptions.
    subscription_manager: Arc<RwLock<SubscriptionManager>>,
    /// Collector for application metrics.
    metrics_collector: Arc<MetricsCollector>,
    /// Handles manual, fine-grained rate limiting logic.
    manual_rate_limiters: Arc<ManualRateLimiters>,
}

impl AppState {
    /// Creates a new instance of `AppState`.
    ///
    /// All components should be properly initialized before being passed here.
    pub fn new(
        config: Arc<JsonRpcConfig>,
        db_adapter: Arc<dyn DatabaseAdapter + Send + Sync>,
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

    /// Returns a reference to the server configuration.
    pub fn config(&self) -> &Arc<JsonRpcConfig> { &self.config }

    /// Returns a reference to the database adapter.
    pub fn db_adapter(&self) -> &Arc<dyn DatabaseAdapter + Send + Sync> { &self.db_adapter }

    /// Returns a reference to the subscription manager.
    pub fn subscription_manager(&self) -> &Arc<RwLock<SubscriptionManager>> { &self.subscription_manager }

    /// Returns a reference to the metrics collector.
    pub fn metrics_collector(&self) -> &Arc<MetricsCollector> { &self.metrics_collector }

    /// Returns a reference to the manual rate limiters.
    pub fn manual_rate_limiters(&self) -> &Arc<ManualRateLimiters> { &self.manual_rate_limiters }
}
```

## Initialization Sequence (`axum` based)

1. **Load `JsonRpcConfig`:** Parse configuration from file/environment variables.
2. **Initialize node components:** Obtain necessary handles/interfaces from the main Rusk node process:
    - Database Backend Handle (e.g., `rocksdb::DB` handle or equivalent).
    - Node Event Broadcast Channel `Sender` (the `SubscriptionManager` will subscribe to this) - Stage 2.
3. **Initialize Metrics Recorder:** Set up the global metrics recorder/exporter (e.g., Prometheus exporter).
4. **Initialize `RuskDbAdapter`:** Create an instance of the `RuskDbAdapter`, passing it the database handle.
5. **Initialize `SubscriptionManager` (Stage 2):** Create the `SubscriptionManager`, passing it a `Receiver` cloned from the node's event broadcast channel.
6. **Initialize `ManualRateLimiters`:** Create based on configuration.
7. **Create `AppState`:** Instantiate `AppState`, wrapping components like the DB adapter, subscription manager, config, etc., in `Arc` or `Arc<RwLock>`
8. **Build `jsonrpsee` `RpcModule`:** Create the `RpcModule`, registering all implemented RPC service traits (e.g., `BlockRpcImpl`, `TransactionRpcImpl`, etc.) and passing the `Arc<AppState>` as context.
9. **Convert `RpcModule` to `tower::Service`:** Use the appropriate `jsonrpsee` API to convert the `RpcModule` into a `tower::Service` compatible with `axum` (this is the crucial integration step, see `build_rpc_service` example).
10. **Configure `axum::Router`:**
    - Define routes: `/health` (GET), `/rpc` (POST/GET, mapped to the `jsonrpsee` service), `/ws` (GET, mapped to the `websocket_handler` - Stage 2).
    - Apply `tower` middleware layers (e.g., `TraceLayer`, `CorsLayer`, `GovernorLayer`), and add `AppState` to the router using `.with_state()`.
    - Mount the `jsonrpsee` service onto the `/rpc` route.
    - (Stage 2) Add the WebSocket upgrade handler for the `/ws` route.
    - Add `AppState` via `.with_state()`.
11. **Load TLS Configuration:** Use `axum_server::tls_rustls::RustlsConfig::from_pem_file` if HTTPS is enabled in the config.
12. **Start `axum-server`:** Bind to the configured address and port. Use `axum_server::bind_rustls` for HTTPS or `axum_server::bind` for HTTP. Pass the configured router using `.serve(router.into_make_service_with_connect_info::<SocketAddr>())`.
13. **Handle Graceful Shutdown:** Use `.with_graceful_shutdown()` on the server, passing a future that resolves on a shutdown signal (e.g., Ctrl+C).
14. **Coexistence (Transition Phase):** Crucially, ensure the Rusk node's main startup logic *also* continues to initialize and run the legacy WebSocket server if Stage 1 is complete but Stage 2 is not yet implemented or enabled.

## Error Handling Strategy

The JSON-RPC server implements a layered error handling approach using `thiserror` for defining specific error types per layer and `jsonrpsee::types::ErrorObjectOwned` as the final wire format.

Errors originating within the `jsonrpsee` service (i.e., during RPC method execution) are caught, converted to the top-level `jsonrpc::error::Error`, and then transformed into `ErrorObjectOwned` using `into_error_object()` before being returned to the client. Errors in `axum` middleware (like rate limiting) or handlers outside the `jsonrpsee` service require standard `axum` error handling.

### Error Structure

Each logical layer or significant component defines its own error enum using `thiserror`. These are then wrapped by higher-level error enums, culminating in the top-level `jsonrpc::error::Error`.

```text
jsonrpc/
├── error.rs               # Top-level `Error` enum, wraps others, provides `into_error_object`
├── config.rs              # Contains `ConfigError`
├── service/
│   └── error.rs           # `ServiceError` enum, wraps specific service errors
└── infrastructure/
    ├── error.rs           # `InfrastructureError` enum, wraps specific infra errors
    ├── db.rs              # Contains `DbError` (wrapped by `InfrastructureError`)
    ├── manual_limiter.rs  # Contains `ManualLimiterError` (wrapped by `InfrastructureError`)
    ├── state.rs           # Contains  `StateError` (wrapped by `InfrastructureError`)
    └── subscription/
        └── error.rs       # `SubscriptionError` enum (wrapped by `InfrastructureError`)
```

*Note: Specific errors like `DbError` might be defined within their respective modules (`db.rs`) but are conceptually part of the infrastructure error hierarchy and wrapped by `infrastructure::error::Error`. The top-level `error.rs` wraps errors from `service::error`, `infrastructure::error`, and `config::ConfigError`.*

### Error Types

Specific error enums are defined using `thiserror` for clarity and ease of use. They must implement `std::error::Error` and `Display`.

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
    #[error("Database operation timed out")]
    Timeout,
    #[error("Invalid database state: {0}")]
    InvalidState(String),
}

// Main jsonrpc::error::Error
use thiserror::Error;
use crate::jsonrpc::infrastructure::{
    db::DbError,
    manual_limiter::ManualLimiterError,
    state::StateError,
    subscription::error::SubscriptionError,
};

#[derive(Debug, Error)]
pub enum Error {
    #[error(transparent)]
    Database(#[from] DbError),
    #[error(transparent)]
    Subscription(#[from] SubscriptionError),
    #[error(transparent)]
    RateLimit(#[from] ManualLimiterError),
    #[error(transparent)]
    State(#[from] StateError),
    #[error("Network I/O error: {0}")]
    Io(#[from] std::io::Error),
    // Add mappings for other infra errors
}
```

### Error Conversion (`into_error_object`)

A method on the top-level `jsonrpc::error::Error` converts the internal error into the `ErrorObjectOwned` required by `jsonrpsee`. This method also handles error code mapping and message sanitization.

```rust
// In jsonrpc::error
use jsonrpsee::types::{error::ErrorCode, ErrorObjectOwned};
use crate::jsonrpc::config::SanitizationConfig;
use crate::jsonrpc::infrastructure;
use crate::jsonrpc::service;
use std::borrow::Cow;

impl Error {
    /// Converts the internal error into a JSON-RPC 2.0 `ErrorObjectOwned`.
    ///
    /// This method maps internal error variants to appropriate JSON-RPC error codes
    /// and sanitizes the error message based on the provided configuration.
    pub fn into_error_object(self, sanitize_config: &SanitizationConfig) -> ErrorObjectOwned {
        let (code, detailed_message, data) = match self {
            // Config Errors
            Error::Config(e) => (
                -32001, // Custom: Configuration Error
                format!("Configuration error: {}", e),
                None,
            ),
            // Infrastructure Errors
            Error::Infrastructure(infra_err) => {
                match infra_err {
                    infrastructure::error::Error::Database(db_err) => (
                        -32002, // Custom: Database Error
                        format!("Database error: {}", db_err),
                        None
                    ),
                    infrastructure::error::Error::Subscription(sub_err) => (
                         -32008, // Custom: Subscription Error
                         format!("Subscription error: {}", sub_err),
                         None
                    ),
                    infrastructure::error::Error::RateLimit(rl_err) => (
                         -32007, // Custom: Rate Limit Exceeded
                         format!("Rate limit error: {}", rl_err),
                         None
                    ),
                    infrastructure::error::Error::State(st_err) => (
                         -32003, // Custom: Application State Error
                         format!("Application state error: {}", st_err),
                         None
                    ),
                    infrastructure::error::Error::Io(io_err) => (
                         -32000, // Custom: Generic Infrastructure/IO Error
                         format!("Network I/O error: {}", io_err),
                         None
                    ),
                    // Add mappings for other infra errors
                }
            },
            // Service Errors
            Error::Service(service_err) => {
                // Example: Map specific service errors if needed, otherwise use generic code
                let service_code = match &service_err {
                    service::error::Error::Block(_) => -32010,
                    service::error::Error::Transaction(_) => -32011,
                    // ... other service error mappings ...
                    _ => -32009, // Custom: Generic Service Error
                };
                (service_code, format!("Service error: {}", service_err), None)
            },
            // Serialization/Deserialization Errors
            Error::Serialization(e) | Error::Deserialization(e) => (
                ErrorCode::ParseError.code(), // Standard: Parse Error (covers JSON issues)
                format!("Serialization/Deserialization error: {}", e),
                None,
            ),
            // Standard JSON-RPC Errors
            Error::InvalidParams(msg) => (ErrorCode::InvalidParams.code(), msg, None),
            Error::MethodNotFound(method) => (ErrorCode::MethodNotFound.code(), format!("Method not found: {}", method), None),
            Error::ResourceNotFound(resource) => (-32004, format!("Resource not found: {}", resource), None),
            Error::Validation(reason) => (-32005, format!("Validation error: {}", reason), None),
            Error::Transport(details) => (-32006, format!("Transport error: {}", details), None),
            Error::Timeout(operation) => (-32015, format!("Operation timed out: {}", operation), None),
            Error::Unauthorized(reason) => (-32016, format!("Unauthorized: {}", reason), None),
            // Internal Error (Catch-all)
            Error::Internal(msg) => (ErrorCode::InternalError.code(), msg, None),
        };

        // Apply sanitization based on config
        let sanitized_message = sanitize_message(&detailed_message, sanitize_config).into_owned();

        ErrorObjectOwned::owned(code, sanitized_message, data)
    }
}
```

### JSON-RPC Error Codes

Use standard JSON-RPC error codes where they fit semantically. Use the custom server error range (`-32000` to `-32099`) for application-specific errors.

**Standard Codes Used:**

| Code   | Message          | Description                     | `jsonrpc::error::Error` Variant(s) |
| :----- | :--------------- | :------------------------------ | :--------------------------------- |
| -32700 | Parse error      | Invalid JSON                    | `jsonrpsee` internal               |
| -32600 | Invalid request  | Not conforming to JSON-RPC spec | `jsonrpsee` internal               |
| -32601 | Method not found | Method does not exist           | `Error::MethodNotFound`            |
| -32602 | Invalid params   | Invalid parameters              | `Error::InvalidParams`             |
| -32603 | Internal error   | Internal JSON-RPC error         | `Error::Internal`, some catch-alls |

**Custom Server Error Codes (`-32000` to `-32099`):**

| Proposed Code | Description                   | `jsonrpc::error::Error` Variant(s) (Examples)           |
| :------------ | :---------------------------- | :------------------------------------------------------ |
| -32000        | Generic Infrastructure Error  | `Error::Infrastructure(infra::Error::Io(_))`            |
| -32001        | Configuration Error           | `Error::Config(_)`                                      |
| -32002        | Database Error                | `Error::Infrastructure(infra::Error::Database(_))`      |
| -32003        | Application State Error       | `Error::Infrastructure(infra::Error::State(_))`         |
| -32004        | Resource Not Found            | `Error::ResourceNotFound(_)`                            |
| -32005        | Validation Error              | `Error::Validation(_)`                                  |
| -32006        | Transport Error               | `Error::Transport(_)`                                   |
| -32007        | Rate Limit Exceeded           | `Error::Infrastructure(infra::Error::RateLimit(_))`     |
| -32008        | Subscription Error            | `Error::Infrastructure(infra::Error::Subscription(_))`  |
| -32009        | Generic Service Error         | `Error::Service(_)` (fallback)                          |
| -32010        | Block Service Error           | `Error::Service(service::error::Error::Block(_))`       |
| -32011        | Transaction Service Error     | `Error::Service(service::error::Error::Transaction(_))` |
| ...           | Other Specific Service Errors | ...                                                     |
| -32099        | Unspecified Server Error      | Catch-all if needed                                     |

### Error Metrics

Integrate error handling with metrics collection:

- **Error Count:** Use a counter metric (e.g., `rpc_errors_total`) with labels for error code, error type (e.g., `db`, `config`, `validation`), and potentially the RPC method name.

```rust
// Example usage within into_error_object or where errors are caught
metrics::counter!("rpc_errors_total", "code" => code.to_string(), "type" => error_type_label).increment(1);
```

- **Request Outcome:** Label request duration histograms or summaries with success/failure status to analyze the performance impact of errors.
- **Alerting:** Configure alerts based on:
  - High rate of specific critical errors (e.g., high rate of `InternalError` or `DbError`).
  - Significant increase in overall error rate.
  - High rate of client-facing errors like `-32602 Invalid params` (might indicate client issues or unclear API).

### WebSocket Error Handling

- **Stage 1:** Handled by the legacy server.
- **Stage 2:**
  - **Connection Errors:** Errors during the WebSocket upgrade handshake in the `axum` handler (`websocket_handler`) should be logged. `axum` will typically return an appropriate HTTP error response (e.g., 500) if the upgrade fails server-side.
  - **RPC Errors over WS:** If a standard RPC call (request/response) over an established WebSocket fails within the `jsonrpsee` service, `jsonrpsee` should automatically send back a standard JSON-RPC error response over the WebSocket.
  - **Subscription Initiation Errors:** If an error occurs *during* the `subscribe*` method call (e.g., invalid parameters, initial rate limit check, failure to accept sink), the method should return `Err(ErrorObjectOwned)` which `jsonrpsee` sends back as the response to the subscription request.
  - **Subscription Runtime Errors:**
    - **Adding to Manager:** If `SubscriptionManager::add_subscription` fails *after* `sink.accept()` was called, the `subscribe*` method must explicitly close the sink using `sink.close(error_object).await` to notify the client why the accepted subscription isn't actually working.
    - **Event Publishing:** Errors encountered by the `SubscriptionManager` while trying to send notifications to a client (e.g., buffer full, rate limited) are handled by the `SubscriptionManager` (logged, stats updated, potentially dropping the subscription after repeated failures).

### Error Response Format

Standardize error responses according to JSON-RPC 2.0:

```json
{
  "jsonrpc": "2.0",
  "id": "request_id_or_null",
  "error": {
    "code": -32xxx, // Integer error code (standard or custom)
    "message": "Sanitized error message string", // String description
    "data": null // Optional: Primitive or Structured value (e.g., validation details). Use with extreme caution, ensure no sensitive data.
  }
}
```

- The `message` field **must** be sanitized according to `SanitizationConfig` before being sent.
- The `data` field should generally be `null` unless providing specific, non-sensitive details explicitly allowed by the API design (e.g., detailed validation failures for `InvalidParams`).

## Testing Strategy

1. **Unit Tests:** Test individual functions, modules, and components in isolation (e.g., config parsing, error conversion, filter logic, `RuskDbAdapter` methods with mock backend). Use mock objects extensively.
2. **Infrastructure Integration Tests:** Test interactions between infrastructure components (e.g., `AppState` initialization, `ManualRateLimiters` with config).
3. **Service Integration Tests (`tests/jsonrpc`)**:
    - Modify test setup: Instead of starting a `jsonrpsee::Server`, start an `axum` server using `axum-server`, configured with the test `AppState` and the `jsonrpsee` service mounted on `/rpc`. Use `tokio::test` and potentially `reqwest` or `hyper` for HTTP tests.
    - Use `jsonrpsee::http_client::HttpClient` pointing to the test `axum` server's `/rpc` endpoint to test HTTP methods.
    - **Stage 1:** WebSocket tests target the *legacy* server's address.
    - **Stage 2:** Use `jsonrpsee::ws_client::WsClient` pointing to the test `axum` server's `/ws` endpoint. Test subscription lifecycle, filtering, rate limits, and subscription cleanup. Verify the legacy server is no longer active.
    - Verify `axum` middleware (CORS headers, rate limiting responses) in addition to JSON-RPC responses/errors.
4. **End-to-End Tests:** (Potentially separate) Tests involving a fully running Rusk node and the JSON-RPC server, verifying interactions with real components. Targets the `axum` server endpoint.
5. **Benchmark Tests:** Measure performance under load using tools like `oha` or custom test clients, targeting the `/rpc` endpoint of the `axum` server.

## Implementation Plan (Staged Approach)

### Overview

This plan outlines the incremental implementation of the JSON-RPC server using `axum` for transport and `jsonrpsee` as a hosted service. Stage 1 focuses on HTTP, running alongside the legacy WebSocket server. Stage 2 integrates WebSocket handling into the `axum` server and decommissions the legacy server.

### Stage 1: Core Infrastructure \& `axum` HTTP Server

**Objective:** Implement foundational infrastructure, set up an `axum` server (with `axum-server`) for **HTTP/HTTPS only**, mount the `jsonrpsee` service for non-subscription methods, and run concurrently with the existing legacy WebSocket server.

*Key Tasks:*

1. **Core Infrastructure Setup:** Establish the base project structure, define comprehensive configuration (`JsonRpcConfig`), implement layered error handling (`jsonrpc::error`), create the shared application state (`AppState`), implement the database adapter (`DatabaseAdapter`), set up metrics collection (`infrastructure::metrics`), and build the manual rate limiting system (`ManualRateLimiters`).
2. **`axum` HTTP Server Setup:**
    - Create `jsonrpc::server::run_server` function accepting `AppState`.
    - Inside `run_server`, define `axum::Router`.
    - Define `#[rpc(server)]` traits for non-subscription services.
    - Implement non-subscription service logic (e.g., `BlockRpcImpl`).
    - Build `jsonrpsee::RpcModule` for HTTP methods.
    - Convert `RpcModule` to a `tower::Service` (`RpcService`).
    - Mount `RpcService` onto the `/rpc` route in the `axum::Router`.
    - Add other routes like `/health`.
    - Apply Tower middleware (CORS, Governor, Trace) to the `axum::Router` via `.layer()`.
    - Use `axum-server` to bind and serve the router, handling TLS via `RustlsConfig`.
    - Implement graceful shutdown.
3. **`RuskNodeBuilder` Integration:** Modify the node's `build_and_run` (or equivalent startup sequence) to:
    - Load `JsonRpcConfig`.
    - Create `AppState` (DB handle, etc.).
    - Spawn the `jsonrpc::server::run_server(app_state).await` task using `tokio::spawn`.
    - **Preserve:** Ensure the existing legacy WebSocket server initialization active. Add comments clarifying its temporary role for WS.
4. **Testing:** Unit tests for infra. Integration tests using an `axum` test server, `jsonrpsee::http_client`, verifying HTTP methods.

### Stage 2: WebSocket and Subscription Implementation (`axum` Integration)

**Objective:** Integrate WebSocket support directly into the `axum` server using `axum::extract::ws` and hand off connections to `jsonrpsee` for handling subscriptions. Implement the subscription logic (`SubscriptionManager`, filters, RPC methods) and decommission the legacy WebSocket server.

*Key Tasks:*

1. **Subscription Infrastructure:** Implement core types (`Topic`, `SubscriptionId`, `SubscriptionParams`, `SubscriptionError`), develop event filtering logic (`Filter` trait and implementations), and build the chosen `SubscriptionManager` variant (including the background event processing task, state management, and integration with `AppState`). Integrate manager with `AppState`.
2. **`axum` WebSocket Integration:**
    - Add a WebSocket upgrade route (e.g., `/ws`) to the `axum::Router`.
    - Implement the `axum` WebSocket handler (`async fn handle_websocket(...)`).
    - Determine and implement the mechanism to hand off the `axum::ws::WebSocket` stream to `jsonrpsee` for RPC/subscription handling over WS. (Requires investigating `jsonrpsee` APIs).
    - Define `#[rpc(subscription)]` traits.
    - Implement subscription service logic (`SubscriptionRpcImpl`).
    - Merge subscription RPCs into the main `RpcModule` used by the `jsonrpsee` service.
3. **`RuskNodeBuilder` Modification:** Remove the initialization code for the legacy WebSocket server.
4. **Testing:** Unit tests for subscription infra. Integration tests using `jsonrpsee::ws_client` targeting the `axum` server's `/ws` endpoint. Test full subscription lifecycle, filtering, rate limits, and cleanup. Verify legacy server is gone.

### Integration Testing Schedule

- **Post-Stage 1:** Allocate time specifically for running integration tests (`tests/jsonrpc/`) focusing on all implemented HTTP methods via `HttpClient`. Verify correct responses, error handling according to defined codes, and middleware behavior (CORS, rate limiting). Manually confirm legacy WS server functionality remains intact.
- **Post-Stage 2:** Allocate time for running integration tests (`tests/jsonrpc/`) focusing on WebSocket interactions via `jsonrpsee::ws_client` targeting the `axum` server's `/ws` endpoint. Test subscription lifecycle, filtering, rate limits, and cleanup. Verify legacy server is removed.

### Performance Testing

- **Post-Stage 1:** Conduct initial baseline load tests against the `/rpc` endpoint using `oha` or similar tools. Identify any immediate bottlenecks in HTTP handling, DB access, or basic middleware.
- **Post-Stage 2:** Conduct more comprehensive load tests targeting both `/rpc` (HTTP) and `/ws` (WebSocket subscriptions and potentially RPC over WS). Simulate realistic scenarios. Measure latency, throughput, error rates, and resource usage (CPU, memory).

### Documentation Updates

- **During/After Stage 1:** Document all implemented HTTP RPC methods in the main API documentation (e.g., Wiki, `docs/api.md`). Include request/response examples, error codes. Update `JSON-RPC-server-specs.md` with any deviations found during implementation.
- **During/After Stage 2:** Document all implemented WebSocket subscription methods (`subscribe*`, `unsubscribe*`) and the format of notification messages (`item = ...`). Update API docs and examples. Finalize `JSON-RPC-server-specs.md`.
- **Continuous:** Maintain comprehensive doc comments (`///`) for all public items (structs, traits, functions, fields, modules) including usage examples, error conditions, and safety notes, following the project's documentation standards.

### Final Review

- **Security:** Perform a thorough security review focusing on:
  - Input validation (preventing injection, DoS via large requests).
  - Authentication/Authorization (if applicable, ensure middleware/checks are correct).
  - Error message sanitization (preventing information leakage).
  - Middleware configuration (CORS origins, rate limits).
  - Resource exhaustion (DB connections, memory for subscriptions, file handles).
  - Dependency vulnerabilities (`cargo audit`).
- **Specification Compliance:** Verify that the final implementation adheres to the `JSON-RPC-server-specs.md` document and the JSON-RPC 2.0 standard.
- **Backwards Compatibility:** If replacing an existing API, ensure compatibility or clearly document breaking changes.
- **Error Handling:** Review error handling paths to ensure all expected errors are caught, logged appropriately, and result in correct, sanitized JSON-RPC error responses.
- **Code Quality:** Perform a final code review focusing on clarity, maintainability, adherence to coding style guidelines, and documentation completeness.
