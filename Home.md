<img src="https://raw.githubusercontent.com/ahmershahdev/signetvault/main/web/public/signetvault-mark.png" width="80" height="80" alt="SignetVault logo">

# SignetVault

SignetVault is a local dashboard and Rust CLI for coordinating Bitcoin payments on Signet and regtest. Any two of three independent signers can approve a payment. The coordinator uses public wallet descriptors, while each signer keeps their own private key.

- [Quick start](Quick-Start) runs a funded demo with Bitcoin Core on regtest.
- [Payment workflow](Payment-Workflow) explains independent signing, fee bumps, and recovery.
- [Architecture and verification](Architecture-and-Verification) covers the components, chain sources, tests, and security boundaries.

See the [repository README](https://github.com/ahmershahdev/signetvault/blob/main/README.md) for the CLI and HTTP API reference.

## Dashboard preview

![Funded SignetVault dashboard on regtest](https://raw.githubusercontent.com/ahmershahdev/signetvault/main/docs/images/dashboard.png)

[Mobile dashboard preview](https://raw.githubusercontent.com/ahmershahdev/signetvault/main/docs/images/mobile.png)

## Plain-text reference

- [llms.txt](https://raw.githubusercontent.com/ahmershahdev/signetvault/main/llms.txt) indexes the project documentation.
- [llms-full.txt](https://raw.githubusercontent.com/ahmershahdev/signetvault/main/llms-full.txt) collects the operating reference in one file.
