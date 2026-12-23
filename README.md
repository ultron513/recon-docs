# RECON

**Codegeist 2026 · Apps for Software Teams** — Ayush Das and Ashish Patra

A checkout cleanup removes one line. The value still reaches the caller, but
legacy clients lose the flag they depend on. How would a reviewer know that
the same change once broke checkout?

RECON brings the reason for a code decision into Jira. It compares two
TypeScript revisions, traces affected callers, and connects the changed
behaviour to an incident, a decision, and a regression test — so the
reviewer can inspect the evidence and decide whether to open a follow-up
task.

[Watch the RECON demo on YouTube](https://youtu.be/fBPUtw6fuQE)

## Try it

The full walkthrough — installing on a Jira + Confluence test site, loading
the checkout sample, tracing the evidence, and the optional live
integrations (Confluence ADR versions, Bitbucket PRs, RECON in Rovo) — is
in the [judge guide](JUDGE_GUIDE.md).

The hosted sample needs only your own Atlassian access: no local runtime,
API token, external repository, or team login.

## How it works

1. **Jira and Forge** — a native Forge issue panel (React + TypeScript)
   sends the sample, imported JSON, or PR number through Forge Bridge; the
   resolver checks the signed-in user's issue access.
2. **Code and evidence** — the TypeScript Compiler API extracts
   declarations and calls from both revisions, preserving callers of
   deleted functions. Evidence is filtered by the viewer's access.
3. **Python analysis** — Forge sends source snapshots and authorised
   evidence to a hosted Python service over authenticated HTTPS. It follows
   caller relationships, checks which constraints apply at review time, and
   selects tests covering the affected behaviour.
4. **Human decision** — Forge stores the review and reviewer decisions,
   rechecks access and freshness, and only creates a Jira follow-up task
   after explicit approval in the panel.

## Verified so far

As of 22 December 2026: 29 Python and 45 TypeScript checks passed, and a
local evaluation classified six conflicting and six benign synthetic edits
correctly at change level. Results on independent repositories, clean-site
installation, and some live-integration paths remain unverified — see
[Evidence and limits](JUDGE_GUIDE.md#evidence-and-limits) in the judge
guide for the honest list.

## Docs in this repo

- [Judge guide](JUDGE_GUIDE.md) — install, walkthrough, architecture,
  permissions, and troubleshooting
- [Privacy policy](privacy.html)
- [Terms](terms.html)
