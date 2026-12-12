# Waveframe Ledger: Evaluation Package

This repository holds the public evaluation package for Ledger Workspace 0.2.0a5 and Ledger 0.9.4, from Waveframe Labs. It exists so practitioners can try the workflow on their own machine, with no access to Waveframe Labs' private repositories and no account of any kind.

## What it does

Ledger Workspace shows which files a coding agent may edit under a short written policy. You review the exact source text beside the permissions it would grant, confirm each permission, approve the revision you reviewed, and export a bundle with a receipt that another person can verify in a separate process. The approver can sign the approval with an Ed25519 key, and the verifier can require that signature against an independently trusted public key. The signature authenticates the approver and protects the recorded time from edits. It does not independently prove when approval happened, and the tool does not claim otherwise.

If a clause in the policy cannot be supported, approval blocks and the clause is named, with the reason. Nothing is silently dropped, and nothing is issued on the strength of a clause the reviewer never saw resolved.

## The claim being tested

For the policy language Ledger supports, the authority that gets issued has to match what a human reviewed and approved, clause by clause. Unsupported, conflicting, or approval-gated clauses block issuance instead of being carried along quietly.

This was checked in Source Fidelity Challenge 01 (November 22, 2026): five fixed policy texts run against the build released at that time, five of five passed with no silent loss. The scope of that result is those five texts and this workflow. Ledger does not interpret arbitrary policy documents, and this package does not claim otherwise.

## Download

The package is a single ZIP, attached to the release on this repository:

[Waveframe_Ledger_Workspace_0.2.0a5_Evaluation.zip](https://github.com/Waveframe-Labs/waveframe-ledger-evaluation/releases/download/v0.2.0a5/Waveframe_Ledger_Workspace_0.2.0a5_Evaluation.zip)

SHA-256: `45dff627167504c18ce47b59a574cf801d23171704a00f61b62df6e327c72f10`

Contents:

- `START_HERE.md`, setup and a ten-minute walkthrough (also readable in this repository)
- `THREAT_MODEL.md`, what Ledger guarantees and where the boundaries sit
- `SIGNING_SPEC.md`, the exact signed statement bytes and verification procedure
- `packages/`, the Ledger 0.9.4 wheel and the Ledger Workspace 0.2.0a5 wheel
- `licenses/`, the license texts for both packages

## Quick start

You need Python 3.11 or newer. Setup pulls Python dependencies from PyPI, the same as any pip install. After that, the app runs locally.

```sh
python3 -m venv .venv
.venv/bin/python -m pip install "./packages/governance_ledger-0.9.4-py3-none-any.whl" "./packages/waveframe_ledger_workspace-0.2.0a5-py3-none-any.whl[repository-policy]"
.venv/bin/waveframe-ledger-workspace --repository-policy
```

That starts unsigned authoring for a first look. The signed flow (key generation, signing-required authoring, expected-approver verification, tamper test) is the walkthrough in `START_HERE.md`.

Windows PowerShell equivalents are in `START_HERE.md`, along with key generation and the walkthrough steps. Step 5 is the new one: tamper with the signature, then strip it, and watch verification reject both while still reporting package consistency as a separate fact. Steps 6 and 7 are the original pair: an approval requirement the system cannot enforce on its own, and a policy that contradicts itself. Both should block, and both should say why.

## Feedback

If you run it, the feedback that matters is short. The questions are in [FEEDBACK.md](FEEDBACK.md). A "no, and here is why" is as useful as a yes. Reply wherever you received the link, or by email.

## License

The package is provided for evaluation. License terms for both packages are in the `licenses/` folder inside the ZIP.

## Contact

Shawn C. Wright, Waveframe Labs
swright@waveframelabs.org
