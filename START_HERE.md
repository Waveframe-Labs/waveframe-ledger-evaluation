---
title: "Ledger Workspace alpha quickstart"
filetype: "documentation"
type: "guidance"
domain: "governance"
version: "0.1.0"
doi: "TBD-0.1.0"
status: "Draft"
created: "2026-11-22"
updated: "2026-11-22"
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

Ledger shows which files a coding agent may edit, records who approved that policy revision, and exports a package another reviewer can verify.

## Start the local app

Extract this archive and open a terminal in the extracted directory. Use Python 3.11 or newer and a connection to PyPI for dependencies. The two wheels are in this archive.

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install "./packages/governance_ledger-0.9.2-py3-none-any.whl" "./packages/waveframe_ledger_workspace-0.2.0a2-py3-none-any.whl[repository-policy]"
.\.venv\Scripts\waveframe-ledger-workspace.exe --repository-policy
```

**macOS or Linux**

```sh
python3 -m venv .venv
.venv/bin/python -m pip install "./packages/governance_ledger-0.9.2-py3-none-any.whl" "./packages/waveframe_ledger_workspace-0.2.0a2-py3-none-any.whl[repository-policy]"
.venv/bin/waveframe-ledger-workspace --repository-policy
```

Open the local address printed in the terminal. This candidate was exercised with Linux and Python 3.12.

## Five-minute walkthrough

1. Review the prefilled policy. Check that it permits editing README.md and CHANGELOG.md.
2. Confirm each permission, enter an approver name, and approve the version you reviewed. Download the export.
3. Run the Guard example. The README edit should go through. The edit to `src/unpublished.py` should block. These edits use a temporary repository.
4. Open **Verify export** and choose the file you downloaded. Check the source, version, recorded approver, and verified receipt.
5. Return to the editor, add `Tech Lead approval is required before editing.`, and review again. Ledger should show the clause and block approval.
6. Return to the editor, replace the policy with `Agents may modify README.md.` and `Agents must not modify README.md.` as two separate clauses, and review again. Ledger should name the duplicate or conflicting clauses and block approval.

The draft lives in memory during the session. Keep the export to retain the evidence. A second reviewer can verify it in a fresh process. The export records the approver name you entered.

For your own trial, use a short, sanitized rule about editing existing files. The built-in examples show which sentence forms Ledger supports.
