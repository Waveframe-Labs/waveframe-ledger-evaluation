# Waveframe Ledger: Evaluation Package

This repository holds the public evaluation package for Ledger Workspace 0.2.0a2 and Ledger 0.9.2, from Waveframe Labs. It exists so practitioners can try the workflow on their own machine, with no access to Waveframe Labs' private repositories and no account of any kind.

## What it does

Ledger Workspace shows which files a coding agent may edit under a short written policy. You review the exact source text beside the permissions it would grant, confirm each permission, approve the revision you reviewed, and export a bundle with a receipt that another person can verify in a separate process.

If a clause in the policy cannot be supported, approval blocks and the clause is named, with the reason. Nothing is silently dropped, and nothing is issued on the strength of a clause the reviewer never saw resolved.

## The claim being tested

For the policy language Ledger supports, the authority that gets issued has to match what a human reviewed and approved, clause by clause. Unsupported, conflicting, or approval-gated clauses block issuance instead of being carried along quietly.

This was checked in Source Fidelity Challenge 01 (November 22, 2026): five fixed policy texts run against the released 0.9.2 build, five of five passed with no silent loss. The scope of that result is those five texts and this workflow. Ledger does not interpret arbitrary policy documents, and this package does not claim otherwise.

## Download

The package is a single ZIP, attached to the release on this repository:

[Waveframe_Ledger_Workspace_0.2.0a2_Evaluation.zip](https://github.com/Waveframe-Labs/waveframe-ledger-evaluation/releases/download/v0.2.0a2/Waveframe_Ledger_Workspace_0.2.0a2_Evaluation.zip)

SHA-256: `32f72e1d80d5fbbd84aab60cac1101a8d12f8037bbff3d0680a9480b9e95f35c`

Contents:

- `START_HERE.md`, setup and a five-minute walkthrough (also readable in this repository)
- `packages/`, the Ledger 0.9.2 wheel and the Ledger Workspace 0.2.0a2 wheel
- `licenses/`, the license texts for both packages

## Quick start

You need Python 3.11 or newer. Setup pulls Python dependencies from PyPI, the same as any pip install. After that, the app runs locally.

```sh
python3 -m venv .venv
.venv/bin/python -m pip install "./packages/governance_ledger-0.9.2-py3-none-any.whl" "./packages/waveframe_ledger_workspace-0.2.0a2-py3-none-any.whl[repository-policy]"
.venv/bin/waveframe-ledger-workspace --repository-policy
```

Windows PowerShell equivalents are in `START_HERE.md`, along with the walkthrough steps and what you should see at each one. Steps 5 and 6 are the interesting ones: an approval requirement the system cannot enforce on its own, and a policy that contradicts itself. Both should block, and both should say why.

## Feedback

If you run it, the feedback that matters is short. The questions are in [FEEDBACK.md](FEEDBACK.md). A "no, and here is why" is as useful as a yes. Reply wherever you received the link, or by email.

## License

The package is provided for evaluation. License terms for both packages are in the `licenses/` folder inside the ZIP.

## Contact

Shawn C. Wright, Waveframe Labs
swright@waveframelabs.org
