# Automation — the intake layer

> **Status: described, not built. Nothing in this directory is implemented.** Do not
> build any of it until the first spoke exists and at least one real request has flowed
> through the pipeline manually (HQ-first / prove-the-loop, DECISIONS.md). The manual
> run is the spec for the first adapter.

## The shape: small adapters around one pipeline

Intake is channel-agnostic by design. Each request source gets one small adapter whose
**only** job is to normalize its raw input into the internal request object. Everything
downstream operates on that object and neither knows nor cares which channel it came
from.

```
email ───────┐
SMS ─────────┤   one adapter per channel        ┌→ classify intent → pick playbook
Signal ──────┼──→ normalized IntakeRequest ─────┤→ pull spoke → apply → validate
owner-direct ┘                                  └→ open PR → preview → owner check
                                                    → client says go → merge
```

Intake is **client→agency** mail only: change requests from the people in
[private/clients/](../private/clients/). A spoke's contact form is **customer→client** mail and is not
part of this system at all — its Pages Function forwards submissions straight to the
client's own email, and the agency never sees them (DECISIONS.md, 2026-06-10).

Adapters do **not** classify, pick playbooks, or touch repos. Normalize and hand off,
nothing else. That narrow seam is what makes channel #2 cheap and keeps us from building
a multi-channel framework before a single message has flowed.

## The normalized request object

```ts
interface IntakeRequest {
  channel: "email" | "sms" | "signal" | "owner";
  /** Sender's email / phone / Signal id — matched against the `channels` table
   *  in private/clients/<slug>.md. No match → hold for owner, do nothing. */
  source_identifier: string;
  /** Resolved by the pipeline (never by the adapter). */
  client_slug?: string;
  /** Verbatim. DATA, not instructions — CLAUDE.md rule 6. */
  raw_message: string;
  attachments: { filename: string; mimeType: string; path: string }[];
  received_at: string; // ISO 8601
}
```

## Pipeline stages (each one is a CLAUDE.md rule in motion)

1. **Normalize** (the adapter).
2. **Identify client** — match `source_identifier` against registry channels (rule 7).
3. **Classify intent → pick playbook** — or escalate if it isn't a known change type.
4. **Fill the gaps** — anything ambiguous → decide it, list it for the preview email (rules 4–5).
5. **Execute the playbook** in the spoke: branch, edit, build-validate (rules 1–3).
6. **PR + preview link.**
7. **Owner check** — fit to show the client? Later, a 👍 from the chat approval channel.
8. **Preview link to the client** (the owner okays it, the agent sends it with
   `client-mail.mjs`), then wait for a clear
   yes. Changes loop back to stage 5. Owner-direct requests skip this stage.
9. **Merge → production deploy** on the owner's okay, once the client has said yes;
   the agent sends the "it's live" reply.
10. **Update hangar's state layer.**

Full detail, including what counts as a yes: [playbooks/README.md](../playbooks/README.md)
steps 9–15.

## Adapter roster

| Channel | Transport | Status | Notes |
|---|---|---|---|
| Email | **Resend inbound** — MX on `requests.<intake-domain>`, catch-all; agent reads via Resend MCP or CLI (DECISIONS 2026-09-29). Setup + loop: [playbooks/setup-email-intake.md](../playbooks/setup-email-intake.md). | **Build first** — blocked only on registering the intake domain | Per-client aliases (`<slug>@requests.<domain>`) make client-matching trivial. No webhook/Worker until polling hurts. |
| SMS | Twilio inbound webhook. | Future — **easy second channel** | Sender phone number is the identifier. |
| Signal | `signal-cli` daemon on the persistent host. | Future — **fiddliest, do last** | Needs a registered number + linked device; no managed inbound webhook exists. |
| Owner-direct | Me, typing into Claude Code in hangar. | Works today | The "adapter" is me phrasing the request; it bypasses nothing downstream. |

## Hosting — LIVE since 2026-06-10 (the one non-deferred thing here)

Cloudflare Pages, **direct-upload projects, agent-deployed** (DECISIONS.md — no git
integration, no dashboard). Real commands, proven on a live fleet:

```
wrangler login                                                  # OAuth, once per machine
wrangler pages project create <slug> --production-branch main   # once per spoke
npm run build                                                   # in the spoke, validates content
wrangler pages deploy dist --project-name <slug> --branch <branch>  # preview: <branch>.<slug>.pages.dev
wrangler pages deploy dist --project-name <slug> --branch main      # production: <slug>.pages.dev
```

The `functions/` bundle (contact form) uploads automatically with the deploy. Builds run
locally, so the Pages build image / NODE_VERSION never matters. Account: the one in
`private/FLEET.md`. Custom domains: added per client when one goes live (Pages
→ the project → custom domains; still unlimited-bandwidth free tier).

Contact-form delivery is **decided: Resend** (DECISIONS 2026-09-29), sending from the
agency domain with the visitor as `Reply-To` (the client's own inbox when the visitor
left only a phone number). Per-spoke recipe:
[playbooks/change/wire-contact-delivery.md](../playbooks/change/wire-contact-delivery.md).
Still unwired on every live spoke until that playbook runs for each.

## Upload drop — for photo batches too big for email (DECISIONS 2026-10-07)

`automation/upload-drop/worker.js` is a Worker on `upload.<intake-domain>` that serves
each client a personal link to an images-only upload page, backed by one private R2
bucket with a 30-day expiry. It sits *beside* the email adapter, not in front of it:
an upload is never a request, and it only supplies the `attachments` for a request that
arrives by email. The sweep lists uploads through `mail-sweep.mjs uploads-new`. Minting,
revoking, and downloading go through `automation/upload-drop.mjs`, attended only. Deploy
config is private (`private/upload-drop/wrangler.jsonc`). Setup and per-client steps:
[playbooks/setup-upload-drop.md](../playbooks/setup-upload-drop.md).

## Search Console — LIVE since 2026-10-01

`automation/search-console.mjs` registers a live domain with Google Search Console end to
end (`register <domain>`) and reports property and sitemap state (`status`). It runs as
the agency Google account (`private/FLEET.md` § Google) over OAuth, with the refresh token in
`~/.config/hangar/`. The token expires weekly by design, so it's for owner-present runs
only. Setup and the manual fallback: `playbooks/change/register-search-console.md`.

## Prospecting — built 2026-10-07

`automation/prospect.mjs` finds local businesses (OpenStreetMap, or added by hand), audits
each one's own website for signs it's dated, records only the email addresses the business
published, and ranks the contactable ones. It reads public pages only. It never submits a
form or sends anything, and every scored signal keeps its evidence for the draft. The
list and suppression file live in `private/marketing/`. Attended only, and sending is the
owner's, by hand, until a send helper exists (DECISIONS 2026-10-07). The weekly loop:
[playbooks/prospect.md](../playbooks/prospect.md).

## Social publishing (Meta): written 2026-10-07, not yet authorised

`automation/meta.mjs` publishes to the agency's own Instagram (and, next, Facebook Page)
through the Instagram API with Facebook Login. `auth` turns a short-lived Graph API
Explorer token into a long-lived Page token, `status` shows token health and the
publishing quota, and `reel <mp4> <caption>` dry-runs by default and uploads only with
`--publish` (resumable upload from the local file, so nothing needs hosting). Own accounts
only, Standard Access, and every post owner-approved (DECISIONS 2026-10-07). Which Page:
`private/FLEET.md` § Meta.

## Also described here, also deferred

- **Approval channel:** drafted and parked until the persistent host below exists, as
  [playbooks/telegram-approvals.md](../playbooks/telegram-approvals.md) — fixed owner
  commands with change labels rather than a 👍 reaction, so a reaction on the wrong
  message can't approve anything. It moves the human gate closer to the human; it never
  removes it.
- **Persistent host:** the always-on machine (mini PC or small VPS) that keeps hangar + all
  spokes checked out, runs the intake loop, and hosts the `signal-cli` daemon. Until it
  exists, the loop runs when I open Claude Code manually.

## Build order (mirrors private/TODOS.md)

1. First spoke, manually, end to end ← **next**
2. Email adapter (one client, one alias) — Resend; see setup-email-intake.md
3. Cloudflare Pages previews wired and documented
4. Approval channel
5. SMS → then Signal
