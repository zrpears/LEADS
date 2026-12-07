# Leads — notes for Claude

Zach's phone app for EMS agency prospects and, in the Clients tab, his current clients and their service visits. Built to feel like his Jot app (repo `zrpears/Jot`): a blue sticky note for quick capture, peel the bottom-left corner for the list.

## Where it lives
- App: this public repo, served by GitHub Pages at https://zrpears.github.io/LEADS/ and installed with Chrome's "Install / Add to Home screen". It has its own address (not under /Jot/) so Android treats it as a separate app.
- Data: `leads.json` in the private `zrpears/Jot-data` repo, next to Jot's `data.json`, using the same fine-grained access key. Both apps are on the same origin (zrpears.github.io), so Leads reads the key from `leads.gh`, falling back to Jot's `jot.gh`. Local copy: `leads.data.v1` in localStorage.

## Files
- `index.html` — the whole app, one file, no build step, no libraries (Google Fonts: Caveat, Figtree).
- `sw.js` — offline shell cache. Only clears caches named `leads-*` so it never wipes Jot's cache. Bump `CACHE` when shell files change.
- `manifest.webmanifest`, blue "L" icons, `.nojekyll`.

## Features
- Capture note: agency, contact, title, phone, email, state, county, notes, follow-up chips (No date / Tomorrow / Next week / Pick date). "Stick it" saves.
- Tabs: Follow-ups (overdue / today / this week / later / none), Pipeline (open leads by status), Clients, Closed (lost / no bid only). Search, call and email buttons per row.
- Clients: any record with status `won` (shown as "Client (won)"). The note has a Lead / Client switch to add a client directly. The Clients tab lists upcoming service visits (past due / today / next 7 days / later, with a check-off button) above the client list. Badge = visits in the next 7 days.
- Visits: scheduled in a client's sheet (date, optional time, note, repeat once / monthly / every 2 months (default) / quarterly). Checking off a repeating visit books the next one. Visit changes save immediately. Zach asked to keep the client list empty until he fills it in himself.
- Edit sheet: status, follow-up, contact log (logging moves New lead → Contacted and sets last contact), contact fields, agency type, current billing, annual transports, contract/RFP date, notes. Undo toast on save and delete.
- CSV export.

## leads.json
`{"app":"leads","version":1,"leads":{"<id>":{"agency","contact","title","phone","email","state","area","status":"new|contacted|meeting|rfp|proposal|won|lost|nobid","follow":"YYYY-MM-DD"|null,"last":"YYYY-MM-DD"|null,"type","billing","transports","rfpDate","notes","log":[{"d":"YYYY-MM-DD","t":"..."}],"visits":[{"id","d":"YYYY-MM-DD","t":"HH:MM"|null,"note","rep":null|"monthly"|"bimonthly"|"quarterly","done":false,"doneAt"?}],"created":<ms>,"src":"me"|"claude","u":<ms>}}}`
- Sync merges by id, newest `u` wins. Deletes are `{"deleted":true,"u":<ms>}`, pruned after 30 days.
- To add a lead for Zach, edit `leads.json` in `zrpears/Jot-data`, set `src` to `"claude"` and `u` to now in ms.

## Working on it
- Keep it one file. Test at about 360 × 760 in light and dark mode before pushing. Add fields, never rename them.
