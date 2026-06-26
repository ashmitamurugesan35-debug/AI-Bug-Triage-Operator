# Triage Dashboard — Runbook

## What this is
A Linear/Height-style engineering triage dashboard for the **AI Bug Triage &
Release Operator** project. One screen, all the rows from `organized_feedback`,
filtered, sorted, and one-click approvable.

Live URL (Pod: Support triage): **https://triage-dashboard.apps.lemma.work**

## Layout (top → bottom)
| Region | What it shows |
| --- | --- |
| Top bar | Pod brand · title · Live WS pill · theme toggle |
| Page head | "Triage queue" with v2 tag and signed-in info |
| 6 stat tiles | In queue · High (p1) · Medium (p2) · Low (p3) · Pending review · Approved |
| Toolbar | Search · priority chips with counts · status chips · result count |
| Table | Source · Category · Priority · Summary · Status · Created · Action |
| Drawer | Summary · Original feedback · Draft reply · Approve / Edit / Reject |

## Columns & colors
- **Source** — pill with brand SVG icon + name (GitHub / Slack / Discord / Email / Sentry / Intercom / Linear / Twitter / Customer Survey)
- **Category** — colored chip per category (Bug/Security = red, Performance = amber, Feature Request = blue, Integration = indigo)
- **Priority** — Red pill (High) · Amber pill (Medium) · Slate pill (Low)
- **Summary** — AI-generated 1-line summary, 2-line clamp
- **Status** — pending_approval / approved / needs_revision / rejected, with a colored dot
- **Created** — relative time (`12m ago`) + absolute on hover
- **Action** — **Approve** button (green outline → fills green when clicked); chevron opens detail drawer

## Approve flow
1. Click **Approve** in a row (or chevron → drawer → "Approve & send").
2. Optimistic update: row turns green and shows "Approved".
3. `client.records.update(organized_feedback, id, { status: "approved" })` writes back.
4. Stats refresh (Pending – 1, Approved + 1).
5. Toast: ✓ "Approved · reply queued for send".
6. Live-stream (`datastore.watchChanges`) keeps the UI in sync across users/agents without polling.

## Edit draft
Open the drawer (chevron) → **Edit reply** → inline textarea → **Save draft**
writes back via `records.update`.

## Reject
Drawer → **Reject** marks status=`rejected` (also live).

## Live data stream
Subscribes to `organized_feedback` table changes over WebSocket; merges in place
keyed by record id. No polling — `apps.md` shows why.

## Theme & density
Light default · Toggle moon icon for dark (Inter on near-black, accents
translated, status pills readable in both modes).

## Local edits
The bundle is a single HTML file at `app/index.html`. Edit, then redeploy:

```bash
lemma apps deploy triage-dashboard app/index.html --yes
```

## Seed data
`seed.jsonl` (14 rows, mixed priority/status/source). After table changes,
re-import:
```bash
lemma records import organized_feedback seed.jsonl
```

## Demo / preview mode (no auth required)
Add `?demo=1` to the deployed URL to preview with bundled sample data instead
of the live table. Optional helpers:
- `?openId=<id>` — auto-opens the detail drawer
- `?action=approve&openId=<id>` — auto-fires Approve
- `?theme=dark` — forces dark mode on load

The demo bootstrap is **no-op without `?demo=1`** — production traffic goes
straight to the real SDK + table.
