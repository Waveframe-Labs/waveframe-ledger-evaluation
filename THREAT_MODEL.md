# Ledger threat model and trust boundaries

What Ledger guarantees, what it does not, and where the boundaries sit.
Claim-precise: no guarantee is stated beyond what the shipped code and
tests establish. Current as of Ledger Workspace 0.2.0a4 and Governance
Ledger 0.9.3.

## The guarantee

A human writes a policy in plain sentences. Ledger derives permissions
from those sentences, shows the derivation clause by clause, and blocks
approval when any clause's meaning is unsupported. Unsupported meaning
is never silently dropped. The approved revision is exported as a bundle
binding the source text, the derived permissions, and the recorded
approver. A second reviewer can verify that bundle offline.

With signing enabled, the approval carries an Ed25519 signature. A
verifier holding the approver's public key, obtained independently of
the export, can confirm the export was approved by the holder of the
matching private key and that the recorded approval time was not edited
after signing.

## What signing does not prove

- **Not proof of when.** The signature authenticates the approver and
  protects the recorded time from edits. It does not independently prove
  when approval happened. There is no trusted timestamp.
- **Not proof of human intent.** A signature proves the key holder
  signed. Key custody is the approver's responsibility. A shared,
  copied, or compromised private key signs exactly like the original.
- **Not proof of identity beyond the key.** The recorded approver name
  is text inside the signed bundle. Anyone can sign a bundle naming any
  approver. Assurance comes only from verifying against a public key
  obtained through a channel you already trust.

## Verification modes

- **Expected-approver mode** (`--expected-approver-key`): signature
  required and checked against the trusted key. Removed, altered, or
  substituted signatures are rejected. This is the mode that
  authenticates an approver.
- **Consistency mode** (no trusted key): the bundle is checked for
  internal consistency only. A structurally valid signature from an
  unknown key reports `not_checked`, because without a trust input the
  verifier cannot establish authenticity. Consistency is not
  authentication, and the interface reports them as separate facts.

## Enforcement boundary

Ledger proves what was approved. It does not, by itself, force every
action through that approval.

- Guard checks proposed actions against approved authority where Guard
  is integrated. Paths that never reach Guard are outside the guarantee:
  direct filesystem access, shell commands and subprocesses, third-party
  tools, and any process running with the user's own permissions.
- Moves, deletes, renames, and creates are outside the current policy
  language. Only modifying existing paths is represented. A clause
  asking for more blocks approval rather than being partially honored.
- Runtime enforcement is a deployment property, not a Ledger property.
  Sandboxing, filesystem permissions, and merge controls remain the
  deployer's responsibility.

## Historical validity vs current authorization

An export proves an approval happened under a recorded revision. It
does not prove that revision is still current.

- A superseded export still verifies. Offline verification cannot know
  about revocation or replacement, and the verifier does not claim
  otherwise.
- Treat a verified export as evidence about a past approval. Deciding
  whether that approval still authorizes work today requires a current
  source of truth outside the export.

## Repository and path binding

- Authority binds to path strings as written in the policy. It is not
  bound to a repository identity, remote URL, or commit. The same export
  presented against a different repository with matching paths verifies
  the same way. Binding authority to a specific repository is the
  deployer's responsibility today.
- Path matching is literal. Symlinks, case-insensitive filesystems,
  and renames between review and execution can make the same string
  name different files, or different strings name the same file. Ledger
  does not resolve these; the enforcement point must.
- The policy language is deliberately narrow. Exact paths, one glob
  form, and two-path lists are supported. Directory scope beyond the
  prefix form, exceptions, role gates, and approval conditions block
  approval with guidance naming the supported form.

## Evidence behind these claims

- Independent red-team mutation testing of the signed export: 2,150
  systematic mutations, 2,149 rejected, the one acceptance (a receipt
  field mutated from `true` to `1`) fixed and shipped in Ledger 0.9.3.
  Substituted evidence signed by a different key and signature-removal
  downgrade attempts were rejected in expected-approver mode. This was
  a context-free model review, not a formal security audit.
- Fail-closed translation is tested behavior: unsupported clauses block
  issuance, and ambiguity inside literal path operands no longer blocks
  legitimate paths (Ledger 0.9.3).

## Out of scope

Ledger is not a sandbox, not an identity provider, not a timestamp
authority, and not a revocation service. It is evidence infrastructure:
what was approved, by which key, with unsupported meaning blocking
issuance instead of disappearing.
