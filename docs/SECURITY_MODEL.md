# Security Model

## 1. Threat Model & Assumptions

- **Authentication**: Every message is bound to a cryptographic EIP-712 signature; unsigned or tampered payloads are rejected.
- **Replay Protection**: `nonce` and `timestamp` fields prevent cross-session and stale-message replay.
- **Transport**: P2P relays are treated as untrusted for message integrity; verification is performed end-to-end on the signed typed-data payload.

## 2. Security Invariants

1. **Non-malleable Signatures**: Signatures are verified against the exact EIP-712 domain separator (`name`, `version`, `chainId`).
2. **Input Validation**: Oversized payloads, malformed addresses, and missing signature fields are rejected before processing.
3. **Key Isolation**: Private keys never leave the local signer context.
