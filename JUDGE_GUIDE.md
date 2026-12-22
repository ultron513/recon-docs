# RECON | Judge guide

**Codegeist 2026  /  Apps for Software Teams**  •  Ayush Das and Ashish Patra

A checkout cleanup removes one line. The value still reaches the caller, but legacy clients lose the flag they depend on. How would a reviewer know that the same change once broke checkout?

RECON brings the reason for a code decision into Jira. It compares two TypeScript revisions, traces affected callers and connects the changed behaviour to an incident, a decision and a regression test. The reviewer can inspect the evidence and decide whether to open a follow-up task.

[Watch the RECON demo on YouTube](https://youtu.be/fBPUtw6fuQE)

### Install on your test site

[Install RECON for Jira and Confluence](https://developer.atlassian.com/console/install/33db1d3d-9e20-41d5-b169-84b69db49c73?signature=AYABeJhcgOhY56rdU07sGgwpl6AAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBgb9Gk5aGrNTNIsLpHU5ixQAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDLDJgUBYaugLBUbuAAIBEIA77wi4DJVTGK%2FU2FdShtMR%2Bvqxni4S8OuttHfUfxJ7AdlQotVp56UhqrDZetcyViFYZfqzyJ3KCZa%2BjGQAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgE777NFbzbbYYzFlZlF9xDRAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMVgkY1VzL1O1mbhU4AgEQgDs%2BOO7jGURifDkh7NjFG001csh%2BxT05B8gzYAl18jBqJOYor9YfPYTtA2s%2BXG0VyYM5z4UC1hdrikySEQAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEAd5S6ocdzQ940yw9f0zXxSUAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAzEYH82RQKaIW%2BzKXcCARCAO3%2BqQkt639CwGj0b1JoSxyZyLdAVyZmZQeTTcGkSaIRwAg9Xv8sLuGfV%2F3CI3pnp14v2GxejNX70prWeAgAAAAAMAAAQAAAAAAAAAAAAAAAAAPOW8vZ1y2dgS7egamiM1jr%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADJyOlFzTdjm%2Fv70%2F9C1KjCO1rZ1l4wNSh%2FoBt428wwqyLeA0Ct0k4%2B5iinFreRW%2Fnjki7B8R%2Fmvv7goS0PtSL%2FLTV8%3D&product=confluence&product=jira)

1. Sign in as a site administrator on an Atlassian Cloud test site with **both Jira and Confluence**. Use a Jira project where you can browse and create tasks.
2. Open the installation link above. Select your test site, check the app identity, review the requested permissions and external backend, then select **Install**.
3. Complete installation for **both products on the same site**. If the screen offers one product at a time, reopen the link for the other. Check Connected apps for RECON.
4. In Jira, create a Task called **Checkout compatibility review**. Open it in full view. Under the issue title, use the app icons or **More actions (...)** to open **RECON · Change review**. Allow access if prompted.
5. Look for **Historical constraint review** and **Load checkout sample**. An empty review is expected on a new issue. Continue with the checkout walkthrough.

> The hosted sample needs only your own Atlassian access. Leave the PR number and JSON fields empty. No local runtime, API token, external repository or team login is required. The app publisher supplies the hosted analysis service.

### If installation stalls

If the site is missing, check administrator rights and both products. If the link is unavailable to an outside admin, the publisher must check Forge sharing. For a missing panel, reload the full issue and check Jira installation. A backend error after installation is covered on the last page.

---

## Review the checkout change

Use the disposable issue you just created. Loading a sample or a successful import replaces the current review on that issue. The sample saves a review in Forge. You can complete this walkthrough without creating a follow-up task.

### 1   Load the sample

Select **Load checkout sample**. Under **Review summary**, expect an imported snapshot with remote revisions unverified. The sample compares **base-1** with **head-1**. It has one changed symbol, one affected caller and one finding.

### 2   Look at the missing branch

Find **Required behaviour removed: Legacy checkout response compatibility**. Compare **Before** and **Proposed** for `checkout.ts#normalizeCheckoutResponse`. For a legacy request with value "ok", the two versions produce different results.

```text
Before     { value: "ok", legacy: true }
Proposed   { value: "ok" }
```

The function still exists. The missing flag explains why the finding can appear with zero removed symbols. **High** describes severity. **Hypothesis** and **potential-conflict** describe how much the evidence supports.

### 3   Trace the evidence

Select **Show evidence (2)** and inspect the relationship records and revisions. Scroll to **Incident timeline**. INC-042 records a prior checkout failure. ADR-017 requires compatibility until dependent clients retire. The timeline also shows the fix and PR-7. These are sample records.

Under **Affected callers**, find `caller.ts#checkout`. Under **Recommended regression tests**, find `legacyCheckout.spec.ts` with an estimated 120 ms runtime. Check **Recorded runs for this revision**. There is no visible run for head-1.

> A defensible review asks for client retirement evidence and a regression run against head-1. The sample establishes a risk. Whether the change caused a new failure remains unknown.

### 4   Check persistence

Select **Revalidate evidence** or reopen the panel. Expect the same saved review. Optionally type a reason under **Your decisions for this revision**, choose **Confirm link** and refresh to inspect your saved decision.

---

## Try a second input

### Preview a follow-up in Jira

1. Return to the sample finding. Choose **Task** under **Jira issue type**. Click **Preview Jira task** below the code comparison.
2. Scroll to the bottom of RECON, past **Inspect a Confluence ADR version**. Check the project, issue type, head revision and proposed description. Select **Cancel** to finish without creating an issue.
3. For a write test, preview again in your test project and choose **Approve and create task** once. Open the returned Jira key and check its summary and label. Repeat the same preview. Expect the existing key with creation hidden.

> An existing task can appear on the first preview if the same finding was already filed. If the panel shows **Creation pending verification**, check Jira and preview later. A previous request may have succeeded.

### Change a different function

Create another test issue and open RECON. Paste only the JSON below into **Import review JSON** and choose **Analyse imported change**. The example changes a shipping fee without supplying a rule for that fee.

```json
{
  "repository": "demo/shipping",
  "pullRequest": "12",
  "mode": "import",
  "reviewedAt": "2026-12-01T12:00:00Z",
  "depth": 2,
  "base": {
    "commit": "fee-a",
    "files": {"fee.ts": "export function fee() { return 5 }"}
  },
  "head": {
    "commit": "fee-b",
    "files": {"fee.ts": "export function fee() { return 8 }"}
  },
  "entities": [],
  "edges": []
}
```

Expect **fee-a to fee-b**, one changed function and no checkout warning. Inspect **Knowledge coverage** for missing context. No confirmed mapping establishes whether 8 is correct. Change the head commit to **fee-c** and its return value to **5**, then import again. Expect no changed symbols. Paste the original JSON into **Compare review revisions** and select **Compare revisions** to compare the two reviews.

---

## Explore live integrations

These checks are optional. The checkout sample stands on its own. A Confluence lookup reads a real page separately from the sample evidence.

### Confluence | Reproduce a decision change

1. Create a standard Confluence page on the same site called **ADR-017 | Checkout**. Put the following lines in separate paragraphs and publish the page.

```text
Status: Accepted
Keep the legacy response until dependent clients retire.
```

2. Note the numeric page ID after **/pages/** in its URL and the published version in page history. Edit the page, keep the original text, append these paragraphs and publish again.

```text
Decision Status: Under Review
Require client migration, passing regression tests,
30 consecutive days without legacy traffic and
engineering leadership approval before removal.
```

3. In Jira, find **Inspect a Confluence ADR version**. Enter the page ID and first version number, usually 1. Select **Retrieve selected version**. Expect **Accepted**. Repeat with the amended version, usually 2. Expect **Accepted** followed by **Under Review** and a warning. Each condition still needs proof.
4. Request a version that does not exist. Expect **Could not load this ADR**. If a valid version fails, check page access, product installation and the exact version number.

### Bitbucket Cloud | Authorised reviewer only

The optional live connector supports one configured account and one repository. On a separate issue, enter an open pull request number from that repository. Leave JSON blank for dependency analysis and select **Load or refresh Bitbucket PR**. Check the repository link and revisions. Historical findings require matching evidence.

After a push, load the PR again and prepare a fresh preview. An old approval should be rejected. Forks are unsupported. Judges without this connection can use the JSON example on the previous page.

### Best Agents | Try RECON in Rovo

On a site with Rovo, select **RECON**. Replace the brackets with your checkout issue key, page ID and second published version. Keep the checkout sample loaded on that issue.

> Investigate [issue key] using Confluence page [ID], version [number]. Can we remove the legacy branch? Cite both sources. Which conditions have proof?

Expect separate citations for the Jira snapshot and the published page. The amendment is **Under Review**. The sample has no recorded test run for head-1, so a passing result remains unverified. If the agent is unavailable, use the Jira panel to inspect both sources manually.

---

## How RECON works

### System architecture

The checkout sample starts in the Jira panel. A live review adds the Bitbucket path. Rovo can investigate the saved review and read a specific Confluence version. Only the Jira panel offers task approval.

```mermaid
flowchart TD
    UI["Jira issue panel"] -->|Sample, JSON or PR number| F["Forge resolver"]
    R["RECON in Rovo"] -->|Read-only actions| A["Forge agent handlers"]
    F -->|Inspect a version| C["Confluence page history"]
    A -->|Read a version| C
    F <-->|Reviews and decisions| K["Forge key-value storage"]
    K -->|Saved review| A
    F -->|Review input| T["TypeScript analysis in Forge"]
    A -->|Authorised review| T
    T -->|Snapshots and permitted evidence| P["Hosted Python service"]
    P <-->|Optional PR revisions| B["Bitbucket Cloud"]
    P -->|Findings, callers and tests| T
    T -->|Review report| UI
    T -->|Investigation results| R
    UI -->|Explicit approval| V["Forge access and duplicate checks"]
    V -->|Create as reviewer| J["Jira follow-up task"]
```

### The route from a change to a decision

**01  /  Jira and Forge**   A native Forge issue panel built with React and TypeScript sends the action through Forge Bridge. The resolver checks the signed-in user's issue access and determines the project and installation.

**02  /  Code and evidence**   The TypeScript Compiler API extracts declarations and calls from both revisions. Reading the base preserves callers of deleted functions. Forge filters evidence records, relationships and test runs according to the viewer's access.

**03  /  Python analysis**   Forge sends source snapshots and authorised evidence to a hosted Python service over authenticated HTTPS. It follows caller relationships, checks which constraints apply at review time and selects tests covering affected behaviour. A retired decision can remain in the timeline.

**04  /  Human decision**   Forge presents the report, stores the review and reviewer decisions in Forge key-value storage, then checks access and freshness again before an approved write. Jira returns an issue key that RECON verifies against the project, type and label.

### Permissions and information flow

- **Jira** uses `read:jira-work` for issue, project and duplicate checks. `write:jira-work` permits approved creation as the user. The resulting task follows Jira project visibility. Review the preview before sharing evidence.
- **Confluence** uses `read:confluence-content.all` and `read:page:confluence` to check access and read page revisions as the user. The inspector verifies the returned version.
- **Forge** uses `storage:app` for reviews, relationships, feedback and task records. The bundled sample is shared with issue viewers. Custom and live reviews are scoped to the importing reviewer. The agent cannot load private imports without a trusted reviewer identity.
- **External processing** includes source code. Use synthetic or approved material. The Python handler processes requests in memory and suppresses access logging. Keep credentials out of imports. The backend relies on Forge to identify the authorised reviewer.

> The evidence graph links a specific decision to a behaviour and a symbol. That gives the reviewer a concrete reason to ask for a test, even when the current Jira issue never mentions the earlier incident.

---

## Evidence and limits

### What the team verified

The 22 December 2026 development record reports **29 Python and 45 TypeScript checks passed**. A separate local evaluation classified six conflicting and six benign edits correctly at change level. These synthetic edits share a small evidence graph. Results on independent repositories remain unknown.

On a development site, a live Bitbucket push invalidated an earlier preview. A fresh approval created a Jira task. Repeated previews and sequential approvals across accounts found the existing task. A second user could read the shared sample and was denied another user's private review.

Confluence returned the two requested versions on the demo site. A user without Confluence access could not read a test page. Page-level restrictions between two licensed users, simultaneous live writes, hosted outage recovery and installation on a clean external site remain unverified. Rovo was unavailable on the separate test site.

### When a result looks incomplete

- **No report** - A sleeping backend can take longer than the request timeout. Wait about a minute and retry the sample. Persistent errors require a publisher check of the HTTPS service, Forge outbound permission and matching service token.
- **Disabled preview** - Select an available issue type. Check Jira create permissions and whether the project requires extra fields. An analysis can still be read without a write.
- **No conflicts** - Check coverage. Dynamic calls and unmapped changes can leave gaps. Imports support relative TypeScript and TSX files up to 160,000 bytes per review, including expanded diffs. Reimport snapshots after changes.

### Publisher configuration

Host the Python service behind HTTPS. Check that **GET /health** returns **ok**. Set `RECON_BACKEND_URL` in the deployment shell and Forge runtime. Match the encrypted Forge `RECON_BACKEND_TOKEN` to the backend secret. Deploy to production, enable external **Sharing** for Jira and Confluence and verify the sample as an outside site admin.

For live PRs, set `RECON_BB_REPO` to workspace/repository, `RECON_BB_ACCOUNT` to the reviewer's account ID and `RECON_BB_EMAIL` to their email. Store `RECON_BB_TOKEN` with `read:repository:bitbucket` and `read:pullrequest:bitbucket` on the backend and restart it.

### Submission and next steps

**Apps for Software Teams**  /  **Best Agents – Rovo/Assignable agents**

The Forge `rovo:agent` module gives RECON two read-only actions. `recon-investigate` reads the saved Jira review. `recon-read-adr` retrieves a specific Confluence version. Together they let a reviewer ask which requirements still lack proof before deciding whether to create a Jira task. Only a person can approve creation in the panel.

Future work includes broader repository support and independent evaluation.

[Forge distribution guide](https://developer.atlassian.com/platform/forge/distribute-your-apps/)  •  [Codegeist 2026 rules](https://codegeist2026.devpost.com/rules)

