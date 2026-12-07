# Quick start

Install stable Rust, Node.js 22, and Bitcoin Core. Put the `bitcoind` binary on your PATH or set `BITCOIND_EXE` to its absolute path.

~~~sh
git clone https://github.com/ahmershahdev/signetvault.git
cd signetvault
npm --prefix web run demo
~~~

Open the loopback URL printed by the command. The demo creates a temporary regtest vault and mines test funds. It prints two sample signed PSBT paths. In **Transactions**, import both PSBTs, combine them, and review the recipient, amount, fees, and approvals before finalizing and broadcasting. Use **History** to see the transaction, and use **Sync wallet** to refresh confirmations. Stop the demo with Ctrl+C.

For a persistent coordinator, build the frontend and start the local API.

~~~sh
npm --prefix web ci
npm --prefix web run build
cargo run -p signetvault-api
~~~

Open http://127.0.0.1:3000. This coordinator defaults to Signet and stores wallet data in `signetvault.sqlite`. Use a distinct database for each coordinator or signer. For an existing Bitcoin Core node, see the [chain-source configuration](https://github.com/ahmershahdev/signetvault/blob/main/README.md#chain-sources-and-fees).
