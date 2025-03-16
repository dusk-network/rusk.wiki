# Prover Methods

## Table of Contents

- [Types](#types)
  - [Type Conventions](#type-conventions)
  - [Request Types](#request-types)
  - [Response Types](#response-types)
- [Methods](#methods)
  - [Proof Generation](#proof-generation)
    - [prove](#prove)
  - [Proof Verification](#proof-verification)
    - [verifyProof](#verifyproof)
- [Implementation Notes](#implementation-notes)
  - [Proof Generation Process](#proof-generation-process)
  - [Resource Management](#resource-management)
  - [Input Data Format](#input-data-format)

## Prover Types

The prover-related endpoints provide functionality for generating and verifying zero-knowledge proofs.

## Types

> NOTE: Some parameter names in this API documentation differ from their internal Rusk codebase counterparts to provide better clarity and consistency with zero-knowledge proof terminology:
> 
> 1. Parameter name improvements:
>    - `input_data` → `witness`: Uses standard zero-knowledge proof terminology where private inputs are called "witnesses"
>    - `proof_data` → `proof`: Simplified for clarity and to match industry-standard naming conventions
>
> These naming improvements align the API with academic literature and industry standards for zero-knowledge proof systems while maintaining functional equivalence with the underlying implementation.

### Type Conventions

- All proof data is represented as hex-encoded strings
- All error messages are descriptive strings indicating the failure reason

### Request Types

```typescript
type ProveRequest = {
    witness: string    // Hex-encoded witness data (private inputs)
}

type VerifyProofRequest = {
    proof: string,     // Hex-encoded proof data
    public_inputs: string  // Hex-encoded public inputs data
}
```

### Response Types

```typescript
// Successful proof generation returns the hex-encoded proof string directly
type ProveResponse = {
    proof: string          // Hex-encoded proof data
}

type VerifyProofResponse = {
    valid: boolean,        // Indicates proof validity
    reason?: string        // Present if valid is false, explains failure reason
}
```

## Methods

### Proof Generation

### prove

Generates a Zero-Knowledge proof for the provided proof input data.

#### Parameters

[ProveRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| witness | string | yes | Hex-encoded proof input data |

#### Returns

Returns a [ProveResponse](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid input data format |
| -32603 | Internal error | Proof generation error |
| -32000 | Resource exhausted | Server resource limits exceeded |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "prove",
    "params": {
        "witness": "0x123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0"
    }
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "proof": "0xabcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789"
    }
}

// Error Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "error": {
        "code": -32000,
        "message": "Resource exhausted: server computation limit exceeded",
        "data": "Proof computation terminated after exceeding resource allocation"
    }
}
```

#### Implementation
- **Source**: `rusk/rusk/src/lib/http/prover.rs`
- **Primary Method**:
  ```rust
  fn prove(&self, data: &[u8]) -> Result<Vec<u8>, Error>
  ```
- **Process**:
  1. Decode hex-encoded input data to bytes
  2. Pass raw bytes to the LocalProver implementation
  3. Receive generated proof as bytes
  4. Hex-encode the proof data for response
- **Resource Considerations**:
  - CPU and memory intensive operation
  - Processing time scales with proof complexity
  - Concurrent proof generation requests are limited by rate limiter

### Proof Verification

### verifyProof

Verifies a Zero-Knowledge proof against the provided public inputs.

#### Parameters

[VerifyProofRequest](#request-types):
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| proof | string | yes | Hex-encoded proof data |
| public_inputs | string | yes | Hex-encoded public inputs data |

#### Returns

Returns a [VerifyProofResponse](#response-types) object.

#### Errors

| Code | Message | Description |
|------|---------|-------------|
| -32602 | Invalid params | Invalid proof data or public inputs format |
| -32603 | Internal error | Verification process error |

#### Examples

```json
// Request
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "verifyProof",
    "params": {
        "proof": "0xabcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789",
        "public_inputs": "0x123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0"
    }
}

// Response - Valid Proof
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "valid": true
    }
}

// Response - Invalid Proof
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "valid": false,
        "reason": "Proof verification failed: mathematical relationship not satisfied"
    }
}
```

#### Implementation
- **Source**: Not currently implemented, would require extending the codebase
- **Required Changes**:
  1. Add a public verification method to `rusk_prover::LocalProver`:
     ```rust
     fn verify(&self, proof: &[u8], public_inputs: &[u8]) -> Result<bool, Error>
     ```
  2. Implement the verification logic in `LocalProver` utilizing the existing internal verification functions

## Implementation Notes

### Proof Generation Process

1. **Input Requirements**:
   - Input data must be correctly formatted according to the proving system
   - The exact format depends on the specific circuit being proven
   - Input size and structure are validated before processing begins

2. **Computation Process**:
   - Proof generation is CPU and memory intensive
   - Processing time varies based on circuit complexity
   - Server allocates dedicated resources for proving operations
   - Interruptible for resource management reasons

3. **Output Format**:
   - Proofs are returned as hex-encoded binary data
   - Proof structure follows the appropriate cryptographic standard
   - Output size varies based on the circuit and security parameters

### Resource Management

1. **Scheduling**:
   - Requests are processed in order of receipt
   - Heavy load may result in queuing and increased response times
   - Rate limiting prevents resource exhaustion

2. **Resource Allocation**:
   - Each proof operation is allocated a maximum CPU time and memory
   - Operations exceeding limits are terminated with a resource exhaustion error
   - Complex proofs may require multiple attempts during off-peak hours

3. **Prioritization**:
   - System may prioritize verification over generation during high load
   - Critical operations may receive priority scheduling
   - Consider breaking large proof operations into smaller components

### Input Data Format

1. **General Format**:
   - All binary data is hex-encoded (with optional '0x' prefix)
   - Inputs must adhere to the format expected by the circuit
   - Malformed inputs result in immediate rejection

2. **Circuit-Specific Requirements**:
   - Transaction proofs require specific transaction components
   - Validity proofs require the state data being validated
   - Detailed format specifications are available in the circuit documentation

3. **Size Limitations**:
   - Maximum input size is enforced (typically 1MB)
   - Proof complexity is assessed before computation begins
   - Extremely complex proofs may be rejected even if under size limits
