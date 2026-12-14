# Protocol Specification

## 1. Overview

`web3-msg-experiment` implements an authenticated peer-to-peer messaging protocol using EIP-712 typed-data signatures for message integrity and sender authentication.

## 2. Message Envelope

Each message payload includes:
- `sender`: Signer address (`0x...`)
- `recipient`: Target address (`0x...`)
- `content`: UTF-8 message body
- `nonce`: Monotonic or unique per-message identifier
- `timestamp`: Unix epoch timestamp (milliseconds)
- `signature`: EIP-712 detached signature over the typed message struct

## 3. Transport & Node Flow

1. Sender constructs the EIP-712 typed payload and signs it using their private key.
2. Node (`src/node.ts`) validates structural fields, timestamp bounds, and EIP-712 signature before forwarding or persisting.
3. API (`src/api/`) and CLI (`src/cli/`) expose send, receive, and status endpoints.
