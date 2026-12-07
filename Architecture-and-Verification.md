# Architecture and verification

| Component | Responsibility |
| --- | --- |
| `core` | BDK descriptor policy, PSBT validation, signing rules, fees, and privacy analysis |
| `cli` | Wallet persistence, synchronization, coordinator commands, and offline signing |
| `api` | Loopback-only Axum coordinator and isolated signer mode |
| `web` | React dashboard for setup, payments, approvals, history, backups, and privacy |

Signet is a shared Bitcoin test network. Regtest runs against a local node for reproducible testing. The default Signet service sees the wallet scripts it is asked to scan. A local Bitcoin Core node keeps those queries local. The privacy report flags patterns such as address reuse and likely change, which can have multiple explanations.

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
