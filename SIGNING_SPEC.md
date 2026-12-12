# Approval signing in Ledger Workspace

Shipped in Ledger Workspace 0.2.0a3 and later, against Governance Ledger
0.9.3. The Workspace export contains the Ledger authority bundle and
publication receipt. Signing adds a detached approval statement signature
to the outer Workspace export. This document is the complete signed-payload
specification: an independent implementation following it byte for byte
produces signatures this verifier accepts, and verifies signatures this
signer produces.

## Run it

Use Python 3.11+ in an isolated virtual environment. Install from the source
checkout with `python -m pip install ".[repository-policy]"`, or install the
matching wheel with the `repository-policy` extra. Cryptography is a required
dependency, so signing and verification work on every install; the former
`approval-signing` extra remains as a no-op alias. Prepare
dependencies before going offline; serving, signing, and verification make no
network requests beyond the browser's loopback connection. 

- Start the authoring process with
  `waveframe-ledger-workspace --repository-policy --approval-signing-key approver-private.pem`.
  Use an existing local Ed25519 PKCS#8 PEM key held by the approver; a passphrase
  for an encrypted PEM is entered only at the hidden terminal prompt. Never
  upload it or put the private file in the checkout. An authoring process with a
  configured key signs every approval; it does not fall back to unsigned on error.
  Keep this loopback process under the approver's control and stop it after use.
- Review the policy, confirm each permission, enter the recorded name and
  approve. The browser enables download only after success. Save the JSON export.
- In a separate process and on a separate port, run
  `waveframe-ledger-workspace --repository-policy --port 8766 --expected-approver-key expected-public.pem`.
  Configure the approver's Ed25519 SubjectPublicKeyInfo PEM obtained and checked
  independently of the export. This mode **requires** a matching signature.
- Under **Verify export**, choose the JSON. A successful check reports both
  “Package consistency verified” and “Signature verified for expected approver.”
  This means the key you independently associated with the expected approver
  signed the receipt. It does not separately verify the recorded name against
  a directory, prove who was physically at the keyboard, or establish the time.
  The time remains a recorded field.
- With no expected key configured, Workspace makes no signer claim. A legacy
  unsigned export remains eligible for consistency-only verification; a signed
  export is reported as present but not checked against a trusted key.

## Exact statement bytes (v1)

1. Validate the Ledger bundle and receipt using Ledger's v3 publication verifier.
   Use the validated receipt's `receipt_hash` string. It is `sha256:` followed
   by exactly 64 lowercase hexadecimal characters.
2. Join the three lines below with ASCII LF (0x0a) and append **one final LF**.
   Encode in ASCII (identical bytes in UTF-8). No BOM, CR, length prefix or
   surrounding whitespace. The first line is the domain/purpose and the second
   selects statement version 1.

   ```text
   waveframe-ledger-workspace/repository-policy-approval
   v1
   sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
   ```

3. Sign those bytes directly with Ed25519 (no extra prehash). The outer
   `approval_signature` object has exactly `scheme: "ed25519-v1"` and
   `signature`: the 64 signature bytes encoded as 128 lowercase hex characters.
   No embedded keys or identities are trusted. The signature does not change
   the Ledger receipt or its hash.

Known-answer fixture for the example statement above (public test material only):

- Private seed: `000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f`
- Public key: `03a107bff3ce10be1d70dd18e74bc09967e4d6309ba50d5f1ddc8664125531b8`
- Signature: `336a11d91f04b84b1688e567becc50c5a3470608d646c614922544cad0c86690feed48d78ccb23f7beec664820da02534d57b1e46f05fc4ebfcc6de92163890d`

## Replay

From a source checkout, with pytest and both extras installed, run
`python -m pytest -q` and `node tests/approval_signing_ui.cjs`. The tests cover
signed approval, legacy verification, trust failure, stripping, the known-answer
vector, and a forced failure after confirmation through the local HTTP server.
The Node test exercises real UI handlers with a fake DOM, including a stale
download button. A browser walkthrough should additionally test downloaded
files and both verification modes against the installed wheel. Use only
disposable synthetic keys and a synthetic policy during replay.
