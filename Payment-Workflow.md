# Payment workflow

1. Each signer runs `signetvault keygen signer.key` on their own machine and shares the printed public key. Hold all three private keys separately.
2. The coordinator creates the vault with those public keys. Each signer uses the same set of public keys in their own wallet database so that they can verify proposed payments independently.
3. The coordinator funds and syncs the vault, builds a payment, and shares the Base64 partially signed Bitcoin transaction (PSBT) with two signers.
4. Each signer reviews the recipient, amount, and fee before signing. They return their signed PSBT to the coordinator.
5. The coordinator combines the two signed copies, reviews the verified approvals, finalizes, and broadcasts. Sync to refresh confirmation status.

See the [CLI walkthrough](https://github.com/ahmershahdev/signetvault/blob/main/README.md#coordinate-a-payment) for commands.

## Fees and recovery

Use RBF to replace an eligible pending transaction. Use CPFP to spend an eligible unconfirmed wallet output and raise the package fee rate. Review and sign either draft through the same two-signer workflow.

**Export backup** saves the public descriptors, network, and address progress. Restore it into a fresh wallet database and sync to rediscover chain history. Keep the original database for submission and signer-approval records. Keep each signer's private key backup independently.
