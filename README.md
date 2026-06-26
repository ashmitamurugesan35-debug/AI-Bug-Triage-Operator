# Triage Dashboard

A Linear / Height-style engineering triage dashboard for an *AI Bug Triage &
Release Operator*. Single-page HTML, no framework, no build. Reads
`organized_feedback` rows from a Lemma pod table, shows them grouped,
color-coded, and one-click approvable.

![Light mode](screenshot-light.jpg)

**[Live demo](https://triage-dashboard.apps.lemma.work)** · try `?demo=1` to preview without auth, `?theme=dark` for the dark palette.

## What it does

- **Queue with KPIs.** Six stat tiles — In queue, High, Medium, Low, Pending review, Approved.
- **Filtering & searching.** Priority chips with badge counts, status chips, and a unified search across summaries, sources, replies, and original feedback.
- **Color-coded priority.** Red `High`, amber `Medium`, slate `Low`. Category chips color-code too.
- **One-click Approve.** Per-row Approve button → optimistic UI → `client.records.update(...)` → toast. Already-approved rows show `Approved`. Failures auto-revert.
- **Detail drawer.** Click any row to see Summary, Original feedback, and the AI's draft reply. Inline **Edit reply**, **Approve & send**, or **Reject**.
- **Live updates.** Subscribes to `datastore.watchChanges` over WebSocket — merges inserts/updates/deletes in place. No polling.
- **Light & dark.** Indigo accent, mono numbers, hairline borders. Theme persists in `localStorage`.

## Repo layout

```
triage-dashboard/
├── app/
│   └── index.html          ← the entire app, single file, ~1,370 lines
├── seed.jsonl              ← 14 sample rows for `lemma records import`
├── screenshot-light.jpg
├── screenshot-dark.jpg
├── RUNBOOK.md              ← operator notes
└── .gitignore
```

No build step, no `node_modules`, no framework. The Lemma runtime serves
`app/index.html` straight; the SDK is fetched from the pod API at runtime and
pod auth context (`window.__LEMMA_CONFIG__`) is injected by the host.

## HTML line map (so you know where to jump in)

| Lines | What |
| --- | --- |
| `1–14` | `<head>`, fonts, `__PAGE_META__`, `?theme=dark` flag |
| `15–351` | **CSS** — design tokens & components. Edit here for look-and-feel. |
| `352–408` | App shell HTML (topbar, stat strip, toolbar, table, drawer, toast). |
| `409–448` | SDK loader — short-circuits on a mock client for demo mode. |
| `449–1372` | App script — state, fetch helpers, formatting, refilter/render, approve/reject mutators, drawer, live-stream subscription, toast, wire-up, demo bootstrap. |

## Edit + redeploy

```bash
nano app/index.html
lemma apps deploy triage-dashboard app/index.html --yes
```

Open at https://triage-dashboard.apps.lemma.work.

## Seed / dev data

`seed.jsonl` has 14 realistic feedback rows spanning 9 sources (GitHub, Slack,
Discord, Email, Sentry, Intercom, Linear, Twitter, Customer Survey) and a mix
of priorities & statuses — so the dashboard demos itself, not an empty state.

```bash
lemma records import organized_feedback seed.jsonl
```

## Demo URL flags (front-end preview only)

| Flag | Effect |
| --- | --- |
| `?demo=1` | Use bundled sample data instead of the live table. |
| `?openId=<id>` | Auto-open the detail drawer. |
| `?action=approve&openId=<id>` | Auto-fire Approve. |
| `?theme=dark` | Force dark mode. |

The demo bootstrap is **inert without `?demo=1`**: production traffic is unaffected.

## Architecture notes

- **Identity & RLS.** App runs as the signed-in user; SDK calls go through the
  table's row-level security. You never filter by `user_id`.
- **Live updates, never polling.** `client.datastore.watchChanges({ table, onChange })`
  merges deltas in place keyed by `record_id`. No `setInterval(refetch)`.
- **Optimistic writes.** Approve/Reject mutate state and patch on success.
- **One step per concern.** Approve is a direct `records.update`. The
  `triage_bot` agent produces the `draft_reply`; this app only displays and
  approves.
- **Status enum.** `pending_approval | approved | needs_revision | rejected`.

## Pushing to GitHub from your machine

```bash
# 1. Extract the zip
unzip triage-dashboard.zip -d ~/code && cd ~/code/triage-dashboard

# 2. Init + commit (this README explains why)
git init -b main
git add -A
git commit -m "Initial commit: Triage dashboard for organized_feedback"

# 3. Create empty repo on github.com (do NOT init with README), then:
git remote add origin git@github.com:<you>/triage-dashboard.git
git push -u origin main
```

Or with the GitHub CLI:
```bash
gh repo create triage-dashboard --public --source=. --push
```

## License

Add a `LICENSE` file before publishing if you intend this as open-source.
MIT is the usual default for a small static app like this.

— built with [Lemma](https://lemma.work), an agent-shaped pod runtime.
