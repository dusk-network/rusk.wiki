# Network Methods

## Table of Contents

- [Types](#types)
  - [Type Conventions](#type-conventions)
  - [Request Types](#request-types)
  - [Response Types](#response-types)
- [Methods](#methods)
  - [Node Information](#node-information)
    - [getNodeInfo](#getnodeinfo)
    - [getNodeVersion](#getnodeversion)
    - [getChainId](#getchainid)
  - [Network Status](#network-status)
    - [getNetworkStatus](#getnetworkstatus)
  - [Network Peers](#network-peers)
    - [getNetworkPeers](#getnetworkpeers)
    - [getNetworkPeersLocation](#getnetworkpeerslocation)
- [Implementation Notes](#implementation-notes)
  - [Peer Data Processing](#peer-data-processing)
  - [Connectivity Statistics](#connectivity-statistics)
  - [Node Version Reporting](#node-version-reporting)

## Network Types

The network-related endpoints provide information about the node's network connections, peer nodes, and chain identification.

## Types

> NOTE: Some field names in this API documentation differ from their internal Rusk codebase counterparts to provide better clarity and consistency with common blockchain API conventions:
> 
> 1. Field name changes:
>    - Network configuration:
>      - `bootstrapping_nodes` → `bootstrap_nodes`: More standard terminology
>      - `kadcast_address` → `public_address`: More descriptive for external API
>      - `kadcast_id` → `network_id`: More intuitive for network identification
>    
>    - Network peer information:
>      - `ip` → `address`: More complete as it includes port information
>      - `kad_height` → `bucket_depth`: Better describes the kadcast bucket structure
>    
>    - Peer location data:
>      - `countryCode` → `country_code`: Converted to snake_case for consistency
>    
>    - Network status:
>      - `local_height` → `current_block_height`: Clearer meaning
>
> 2. Format standardization:
>    - All durations are represented as seconds in string format
>    - All timestamps follow ISO 8601 format
>    - All block heights are represented as strings to handle large numbers
>    - Geographic coordinates use standard decimal format with 6 decimal places

### Type Conventions

String representation is used for:
- Node addresses (host:port format)
- Peer IDs (base58-encoded)
- Hashes (hex-encoded)
- Timestamps (ISO 8601 format)

### Request Types

```typescript
type NetworkPeersRequest = {
    limit?: number       // Optional maximum number of peers to return
}

// Other methods don't require request parameters
```

### Response Types

```typescript
type NodeInfo = {
    version: string,            // Semantic version of the node
    version_build: string,      // Build information
    chain_id: number,           // Chain ID
    public_address: string,    // Public Kadcast address
    bootstrap_nodes: string[], // List of bootstrap node addresses
    vm_config: {                // VM configuration
        block_gas_limit: string,
        gas_per_deploy_byte: string,
        min_deploy_points: string,
        min_deployment_gas_price: string,
        generation_timeout?: string,
        features: Record<string, string>  // Enabled features with activation heights
    }
}

type NodeVersion = {
    version: string,            // Semantic version of the node
    version_build: string,      // Build information
}

type NetworkPeer = {
    address: string,           // Peer address in host:port format
    bucket_depth: number,        // Kadcast height
}

type PeerLocation = {
    address: string,           // Peer address
    lat: number,               // Latitude
    lon: number,               // Longitude
    city?: string,             // Optional city name
    country?: string,          // Optional country name
    country_code?: string       // Optional country code
}

type NetworkStatus = {
    connected_peers: number,   // Number of connected peers
    current_block_height: string, // Height of current local block as numeric string
    network_id: number,        // Network identifier 
}
```

## Methods

### Node Information

### getNodeInfo

Returns general information about the node, including version, configuration, and network details.

#### Parameters

None

#### Returns

Returns a [NodeInfo](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32603 | Internal error | Error retrieving node information |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getNodeInfo"
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "version": "0.13.0",
        "version_build": "67a80ef",
        "chain_id": 1,
        "public_address": "127.0.0.1:9000",
        "bootstrap_nodes": [
            "mainnet-kadcast.dusk.network:9000",
            "mainnet2-kadcast.dusk.network:9000"
        ],
        "vm_config": {
            "block_gas_limit": "3000000000",
            "gas_per_deploy_byte": "100",
            "min_deploy_points": "5000000",
            "min_deployment_gas_price": "2000",
            "generation_timeout": "2s",
            "features": {
                "ABI_PUBLIC_SENDER": "1000000"
            }
        }
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain.rs`
- **Primary Method**:
  ```rust
  async fn get_info(&self) -> anyhow::Result<ResponseData>
  ```
- **Process**:
  1. Collect version information from `VERSION` and `VERSION_BUILD` constants
  2. Retrieve network configuration from `network().read().await.conf()`
  3. Extract chain ID from `n_conf.kadcast_id`
  4. Get public address from `n_conf.public_address`
  5. Get bootstrap nodes from `n_conf.bootstrapping_nodes`
  6. Retrieve VM configuration from `vm_conf`
  7. Combine all data into a structured response
- **Related Configuration Access**:
  ```rust
  let n_conf = self.network().read().await.conf().clone();
  let vm_conf = self.inner().vm_handler().read().await.vm_config.clone();
  ```

### getNodeVersion

Returns version information about the node for compatibility checking.

#### Parameters

None

#### Returns

Returns a [NodeVersion](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32603 | Internal error | Error retrieving version information |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getNodeVersion"
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "version": "0.13.0",
        "version_build": "67a80ef"
    }
}
```

#### Implementation
- **Source**: Based on version constants in Rusk codebase
- **Primary Method**: Direct access to version constants
- **Process**:
  1. Extract version from `VERSION` constant
  2. Extract build information from `VERSION_BUILD` constant
  3. Return formatted version information
- **Related Constants**:
  ```rust
  crate::VERSION      // Semantic version
  crate::VERSION_BUILD // Build identifier
  ```

### getChainId

Returns the ID of the blockchain network this node is connected to.

#### Parameters

None

#### Returns

Returns the chain ID as a number.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32603 | Internal error | Error retrieving chain ID |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getChainId"
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": 1
}
```

#### Implementation
- **Source**: `rusk/src/lib/node/rusk.rs`
- **Primary Method**:
  ```rust
  Rusk::chain_id(&self)
  ```
- **Process**:
  1. Query the Transfer Contract to get chain ID
  2. Return chain ID as a number
- **Related Methods**:
  ```rust
  self.query(TRANSFER_CONTRACT, "chain_id", &())
  ```

### Network Status

### getNetworkStatus

Returns current network status including node state, sync status, and connection health.

#### Parameters

None

#### Returns

Returns a [NetworkStatus](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32603 | Internal error | Error retrieving network status |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getNetworkStatus"
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "connected_peers": 8,
        "current_block_height": "1050",
        "network_id": 1,
    }
}
```

#### Implementation
- **Source**: Combination of network and node data
- **Primary Methods**:
  ```rust
  async fn alive_nodes(&self, amount: usize) -> anyhow::Result<ResponseData>
  ```
  and block height query
- **Process**:
  1. Count connected peers via `network().read().await.alive_nodes(usize::MAX).await.len()`
  2. Get current block height from latest block
  3. Get network ID (chain ID) from `Rusk::chain_id()`
  4. Return formatted network status
- **Related Methods**:
  ```rust
  // For peer count
  network().read().await.alive_nodes(usize::MAX).await

  // For current block height
  db.read().await.view(|t| {
      t.op_read(MD_HASH_KEY)?.map(|hash| t.light_block(&hash))
  })

  // For network ID
  Rusk::chain_id(&self)
  ```

#### Future Enhancements

The `getNetworkStatus` method could be enhanced in future API versions to provide more detailed network connectivity metrics:

1. **Extended peer information**:
   - Breakdown of inbound vs. outbound connections
   - Peer connection quality statistics
   - Geographic distribution metrics

2. **Bandwidth and message metrics**:
   - Upload/download bandwidth usage in bytes per second
   - Message statistics (sent/received/pending)
   - Protocol-specific message counts

3. **Network health indicators**:
   - Connectivity score (0-100) based on multiple health factors
   - Kadcast routing table health metrics
   - Message propagation timing statistics

4. **Resource utilization**:
   - Network-related CPU usage
   - Memory allocation for peer connections
   - I/O wait times for network operations

These enhancements would provide more comprehensive information for monitoring node health and diagnosing network-related issues. Clients requiring detailed network telemetry are advised to implement additional monitoring solutions until these enhancements are available.

### Network Peers

### getNetworkPeers

Returns a list of connected peer nodes.

#### Parameters

[NetworkPeersRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| limit | number | no | Maximum number of peers to return (default: all peers) |

#### Returns

Returns an array of [NetworkPeer](#response-types) objects.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid limit parameter |
| -32603 | Internal error | Error retrieving peer information |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getNetworkPeers",
    "params": {
        "limit": 5
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": [
        {
            "address": "104.25.26.31:9000",
            "bucket_depth": 2,
        },
        {
            "address": "89.163.145.22:9000",
            "bucket_depth": 1,
        }
    ]
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain.rs`
- **Primary Method**:
  ```rust
  async fn alive_nodes(&self, amount: usize) -> anyhow::Result<ResponseData>
  ```
- **Process**:
  1. Query network for alive nodes up to specified limit
  2. Extract peer address and kad-bucket information
  3. Return formatted peer list
- **Related Network Methods**:
  ```rust
  network.read().await.alive_nodes(amount).await
  ```

### getNetworkPeersLocation

Returns geographical information about connected peers.

#### Parameters

None

#### Returns

Returns an array of [PeerLocation](#response-types) objects.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32603 | Internal error | Error retrieving peer location information |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "getNetworkPeersLocation"
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": [
        {
            "address": "104.25.26.31:9000",
            "lat": 37.774929,
            "lon": -122.419416,
            "city": "San Francisco",
            "country": "United States",
            "country_code": "US"
        },
        {
            "address": "89.163.145.22:9000",
            "lat": 52.520008,
            "lon": 13.404954,
            "city": "Berlin",
            "country": "Germany",
            "country_code": "DE"
        }
    ]
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/chain/geo.rs`
- **Primary Method**:
  ```rust
  async fn peers_location(&self) -> anyhow::Result<ResponseData>
  ```
- **Process**:
  1. Check cache for location data (60s TTL)
  2. If expired, query network for peer list
  3. For each peer IP:
     - Query IP geolocation API
     - Extract location data (lat, lon, city, country)
     - Format response
  4. Update cache
  5. Return formatted location data
- **Related Methods**:
  ```rust
  network().read().await.table().await  // Get peer list
  // IP API query
  client.get(url).send().await?.bytes().await?.to_vec()
  ```
- **External Dependencies**:
  - Uses external IP geolocation API (ip-api.com)
  - API key from environment variable `IP_API_KEY` for pro queries
  - Fallback to free tier with 45 peers limit if no API key set

## Implementation Notes

### Peer Data Processing

1. Peer Connection States:
   - Connected: Active and healthy connection
   - Connecting: Connection in progress
   - Disconnected: Previously connected, now offline
   
2. Peer Data Sources:
   - Kadcast routing table
   - Connection manager
   - Network statistics tracker

3. Performance Considerations:
   - Peer information caching (up to 60s)
   - Pagination for large peer lists
   - Location data may be incomplete for some peers

### Connectivity Statistics

1. Bandwidth Calculation:
   - Measured over a 60-second rolling window
   - Differentiated by message types
   - Reset on node restart

2. Connectivity Score Factors:
   - Number of active connections
   - Geographic distribution
   - Connection uptime
   - Message propagation metrics
   - Bucket saturation

3. Scoring Algorithm:
   - Scale of 0-100
   - Above 80 is considered healthy
   - Below 40 indicates network issues

### Node Version Reporting

1. Version Components:
   - Semantic version (major.minor.patch)
   - Build hash (from git commit)
   - Protocol version (network compatibility)
   
2. Feature Reporting:
   - Features list dependencies on node configuration
   - Feature availability may affect API behavior
   - Critical features are always reported

3. Compatibility:
   - Client applications should check protocol version
   - Client libraries should validate against minimum supported version
   - Version mismatch handling is client responsibility
