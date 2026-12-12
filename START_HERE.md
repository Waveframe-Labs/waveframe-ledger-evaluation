---
title: "Ledger Workspace alpha quickstart"
filetype: "documentation"
type: "guidance"
domain: "governance"
version: "0.2.0"
status: "Draft"
created: "2026-11-22"
updated: "2026-12-12"
author:
  name: "Shawn C. Wright"
  email: "swright@waveframelabs.org"
  orcid: "https://orcid.org/0009-0006-6043-9295"
maintainer:
  name: "Waveframe Labs"
  url: "https://waveframelabs.org"
license: "LicenseRef-Waveframe-Proprietary"
copyright:
  holder: "Waveframe Labs"
  year: "2026"
ai_assisted: "partial"
dependencies: []
anchors: []
---

# Try Ledger Workspace

Ledger shows which files a coding agent may edit, records who approved that
policy revision, and exports a package another reviewer can verify offline.
As of 0.2.0a3 the approver can sign the approval with an Ed25519 key, and the
verifier can require that signature against an independently trusted public
key. The signature authenticates the approver and protects the recorded time
from edits. It does not independently prove when approval happened, and the
tool does not claim otherwise.

## Install

Extract this archive and open a terminal in the extracted directory. Use
Python 3.11 or newer and a connection to PyPI for dependencies. The two
wheels are in this archive.

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install "./packages/governance_ledger-0.9.3-py3-none-any.whl" "./packages/waveframe_ledger_workspace-0.2.0a4-py3-none-any.whl[repository-policy]"
```

**macOS or Linux**

```sh
python3 -m venv .venv
.venv/bin/python -m pip install "./packages/governance_ledger-0.9.3-py3-none-any.whl" "./packages/waveframe_ledger_workspace-0.2.0a4-py3-none-any.whl[repository-policy]"
```

## Make a signing key

The approver needs an Ed25519 key pair. Generate a disposable one for this
evaluation. Save this as `make_keys.py`:

```python
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey
from cryptography.hazmat.primitives import serialization
key = Ed25519PrivateKey.generate()
open("approver-private.pem", "wb").write(key.private_bytes(
    serialization.Encoding.PEM,
    serialization.PrivateFormat.PKCS8,
    serialization.NoEncryption()))
open("approver-public.pem", "wb").write(key.public_key().public_bytes(
    serialization.Encoding.PEM,
    serialization.PublicFormat.SubjectPublicKeyInfo))
print("keys written")
```

Run it with the environment you just created:

- Windows PowerShell: `.\.venv\Scripts\python.exe make_keys.py`
- macOS or Linux: `.venv/bin/python make_keys.py`

Keep the private key with the approver. The public key is what a verifier
trusts, obtained independently of the export itself.

## Ten-minute walkthrough

1. Start the authoring process with signing required:
   - Windows PowerShell: `.\.venv\Scripts\waveframe-ledger-workspace.exe --repository-policy --approval-signing-key approver-private.pem`
   - macOS or Linux: `.venv/bin/waveframe-ledger-workspace --repository-policy --approval-signing-key approver-private.pem`
   Open the local address printed in the terminal.
2. Review the prefilled policy. Check that it permits editing README.md and
   CHANGELOG.md. Confirm each permission, enter an approver name, and approve
   the version you reviewed. Download the export. It now carries an
   `approval_signature` beside the authority bundle and publication receipt.
3. Run the Guard example. The README edit should go through. The edit to
   `src/unpublished.py` should block. These edits use a temporary repository.
4. Stop the authoring process. Start a separate verify process that requires
   the expected approver:
   - Windows PowerShell: `.\.venv\Scripts\waveframe-ledger-workspace.exe --repository-policy --port 8766 --expected-approver-key approver-public.pem`
   - macOS or Linux: `.venv/bin/waveframe-ledger-workspace --repository-policy --port 8766 --expected-approver-key approver-public.pem`
   Open **Verify export** and choose the file you downloaded. Check the
   source, version, recorded approver, verified receipt, and
   `signature_status: verified`.
5. Now try to break it. In a copy of the export, change one character of the
   signature and verify again: it should be rejected, with package
   consistency and signer trust reported as separate facts. Delete the
   `approval_signature` entirely and verify again: in expected-approver mode
   that is rejected too. An unsigned export still verifies for consistency
   alone in a process started without `--expected-approver-key`, and the
   result says only that much.
6. Return to the editor, add `Tech Lead approval is required before editing.`,
   and review again. Ledger should show the clause and block approval.
7. Replace the policy with `Agents may modify README.md.` and
   `Agents must not modify README.md.` as two separate clauses, and review
   again. Ledger should name the duplicate or conflicting clauses and block
   approval.

The draft lives in memory during the session. Keep the export to retain the
evidence. A second reviewer can verify it in a fresh process, offline, with
nothing but the export and the approver's public key.

For your own trial, use a short, sanitized rule about editing existing files.
The built-in examples show which sentence forms Ledger supports.
