| Component | Responsibility |
| --- | --- |
| `core` | BDK descriptor policy, PSBT validation, signing rules, fees, and privacy analysis |
| `cli` | Wallet persistence, synchronization, coordinator commands, and offline signing |
| `api` | Loopback-only Axum coordinator and isolated signer mode |
| `web` | React dashboard for setup, payments, approvals, history, backups, and privacy |

Signet is a shared Bitcoin test network. Regtest runs against a local node for reproducible testing. The default Signet service sees the wallet scripts it is asked to scan. A local Bitcoin Core node keeps those queries local. The privacy report flags patterns such as address reuse and likely change, which can have multiple explanations.

## Architecture diagram

```mermaid
flowchart LR
    Browser["React dashboard"] --> API["Local Axum coordinator"]
    CLI["Rust CLI"] --> Wallet["BDK descriptor wallet"]
    API --> Wallet
    Wallet --> SQLite[("SQLite wallet and activity")]
    Wallet --> Chain["Bitcoin Core or Signet Esplora"]
    Wallet --> Draft["Base64 PSBT"]
    Draft --> SignerA["Independent signer A"]
    Draft --> SignerB["Independent signer B"]
    SignerA --> Combine["Combine and verify approvals"]
    SignerB --> Combine
    Combine --> Wallet
```

The coordinator handles unsigned and signed PSBTs. Each signer reviews and signs independently with their own key.

## Wallet data model

```mermaid
erDiagram
    VAULT ||--|{ KEYCHAIN : tracks
    VAULT ||--o{ ACTIVITY : shows
    ACTIVITY ||--o{ APPROVAL : records
    ACTIVITY o|--o{ ACTIVITY : fee_bumps
    VAULT {
        string network
    }
    KEYCHAIN {
        string role
        string public_descriptor
        integer last_revealed_index
    }
    ACTIVITY {
        string txid PK
        string status
        integer confirmations
        integer sent_sats
        integer received_sats
        integer fee_sats
    }
    APPROVAL {
        string fingerprint
        integer signed_inputs
    }
```

This is the logical model for the public wallet and history views. BDK persists descriptors, revealed address indexes, and chain data in SQLite. SignetVault stores submission data and fee-bump links in `signetvault_activity`, keyed by transaction ID. Approvals are part of the submission JSON.

## Run the checks

~~~sh
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test --workspace --locked
cargo test --workspace --locked --test regtest -- --ignored
npm --prefix web ci
npm --prefix web test
npm --prefix web run build
~~~

The ignored integration test starts Bitcoin Core and exercises the coordinator flow and fee bumps. See the [GitHub Actions runs](https://github.com/ahmershahdev/signetvault/actions) for CI results.

Keep mainnet keys and real funds outside SignetVault. See the [security policy](https://github.com/ahmershahdev/signetvault/blob/main/SECURITY.md) for local access assumptions, dependency status, and private reporting.
