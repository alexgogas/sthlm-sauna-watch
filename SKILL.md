---
name: "sthlm-sauna"
description: "Check STHLM Sauna (sthlmsauna.se) Vinterviken availability by day, time, session type or group size, and add, list or remove watches (GitHub Actions + phone push) that alert when a full slot frees up. Never books without approval."
---

# STHLM Sauna – availability & slot watcher

The user is a member at STHLM Sauna Vinterviken, Stockholm. All times are Europe/Stockholm.

## HARD RULE: never book without approval
Never book, pay, submit or click any booking/confirm control unless the user has said an explicit "yes, book <that slot>" in the current conversation. Checking availability is read-only and always fine.

## 1. Check availability (read-only, no login needed)
Fetch (WebFetch / web fetch):

```
https://sthlmsauna.se/wp-json/sthlmsauna/v1/availability?product_ids=1786%2C1792%2C1793%2C25382%2C36299%2C50855%2C73394%2C78381%2C87268&from=<FROM>&to=<TO>&persons=<N>&resource_id=1787
```

- `from` / `to`: Unix seconds. `from` = 00:00 Stockholm time on the first day wanted; `to` = 00:00 the day after the last day wanted. Keep the range small (1–7 days) so the response stays short. Compute timestamps carefully (CEST = UTC+2 until the last Sunday of October, then CET = UTC+1). Example: 2026-09-27 00:00 CEST = 1790460000.
- `persons`: 1, 2 or 3 (group size). Availability is per group size.
- `resource_id=1787` = Vinterviken.

The response has `slots[]`, each with `product_id`, `start`, `end` (ISO with offset), `available` (free spots), `booked`.
Use `available` only. Ignore `can_book` / `book_reason`, because anonymous fetches show `not_subscribed` for member sessions even though the user can book them.

### product_id → session
| id | Session |
|---|---|
| 1793 | Mixbastu |
| 1792 | Dambastu |
| 1786 | Herrbastu |
| 25382 | Yoga & Sauna (Mon) |
| 78381 | Aufguss (Fri/Sun mornings) |
| 87268 | Allmänhetens pass (Wed 17–19) |
| 36299, 50855, 73394 | other/unused (keep in the query) |

Slots are 2 hours long. Weekly member schedule: Mon Herrbastu 07–11, Yoga 11–13, Mix 13–01 · Tue Mix 07–17, Dam 17–21, Mix 21–01 · Wed Mix 07–17, Public 17–19, Mix 19–01 · Thu Dam 07–13, Mix 13–01 · Fri Aufguss 07–09, Mix 11–01 · Sat Mix 07–01 · Sun Aufguss 07–09, Mix 09–01.

### Presenting results
Apply the user's filters (days, time window, session type, persons). Show a compact list: `Tue 30 Sep 21:00 · Mixbastu · 3 free`. Say clearly if nothing matches, and mention the nearest alternative. End with the booking link: https://sthlmsauna.se/boka/

## 2. Watches: alert when a full slot frees up
Watches run on GitHub Actions in the user's public `sthlm-sauna-watch` repo. Below, `$REPO` means `"$(gh api user --jq .login)/sthlm-sauna-watch"`. A cron-job.org job starts it every 5 minutes (the workflow has no GitHub schedule). Each alert is a phone push via ntfy that opens the booking page. It never books.
The watch list is private: it lives in the repo **variable** `WATCHES` (a YAML document), not in the repo files. Manage it with the `gh` CLI; always pass `--repo $REPO`.

If this surface can't run shell commands with a logged-in `gh`, say so. Show the user the full YAML to paste at github.com/<their username>/sthlm-sauna-watch → Settings → Secrets and variables → Actions → Variables → `WATCHES`.

### First-time setup
Before any watch operation, run `gh repo view $REPO`. If the repo doesn't exist, offer to set it up (about 15 minutes, most of it the user's part in step 6) and do these steps in order. Stop and explain if any step fails.
If this surface can't run shell commands, the user can do all of it by hand: point them to the "Setup" section of the README at github.com/alexgogas/sthlm-sauna-watch.
1. **gh:** run `gh auth status`. If `gh` is missing or not logged in, ask the user to install it (macOS: `brew install gh`; other systems: https://cli.github.com) and run `gh auth login` themselves (GitHub.com, HTTPS, log in with a web browser). Never handle their GitHub password or tokens.
2. **Repo:** tell the user a **public** repo named `sthlm-sauna-watch` will be created in their account (public repos get free unlimited Actions minutes; the watch list and notification topic stay private). After they say yes, run `gh repo create sthlm-sauna-watch --public --template alexgogas/sthlm-sauna-watch`. Then run `gh api repos/$REPO/actions/permissions -X PUT -F enabled=true` to make sure Actions is on.
3. **Notifications:** generate a topic with `T="sauna-$(openssl rand -hex 12)"` and save it with `gh secret set NTFY_TOPIC --repo $REPO --body "$T"`. Show the topic to the user **once**. Ask them to install the ntfy app (iOS/Android), tap +, and subscribe to exactly that topic on the default server `ntfy.sh`. Tell them to keep the topic private, because anyone who knows it can read the alerts. Once they've subscribed, send a test with `curl -s -d "Sauna watch is set up" "ntfy.sh/$T"` and ask whether it arrived. Don't repeat the topic later.
4. **Watch list:** write `check_every_minutes: 15` + `watches: []` to the `WATCHES` variable (see Read / write).
5. **Test run:** run `gh workflow run watch.yml --repo $REPO`. Then run `gh run list --repo $REPO --workflow watch.yml --limit 1` and `gh run watch <id> --repo $REPO --exit-status`. The log should end with "Nothing to check". If the run list is empty, or `gh workflow run` says no workflow was found (a brand-new repo can take a few seconds to register it), wait a few seconds and retry.
6. **5-minute trigger:** GitHub's own schedule only fires every few hours, so a free cron-job.org job starts the workflow instead. The user must do this themselves, because it needs a new account and a GitHub token. Never ask them to paste the token into the chat. Give them these steps, with their username filled into the URL:
   - **Token:** github.com → Settings → Developer settings → Personal access tokens → *Fine-grained tokens* → *Generate new token*. Name `sauna cron`; expiration: GitHub defaults to 30 days, so pick the longest option it offers (a custom date up to a year ahead) and suggest a renewal reminder; Repository access → *Only select repositories* → `sthlm-sauna-watch`; Repository permissions → **Actions: Read and write**, nothing else. Generate and copy it.
   - **cron-job.org:** sign up (free) → *Create cronjob*. URL `https://api.github.com/repos/<username>/sthlm-sauna-watch/actions/workflows/watch.yml/dispatches`; schedule every 5 minutes; turn on the notification for failed runs. On the *Advanced* tab: method **POST**, body `{"ref":"main"}`, headers `Authorization: Bearer <token>`, `Accept: application/vnd.github+json` and `X-GitHub-Api-Version: 2022-11-28`. Save, then *Test run*: the response should be **204 No Content**.
   - When they say it's saved, run `gh run list --repo $REPO --workflow watch.yml --event workflow_dispatch --limit 5`. If fewer than 2 runs have come in since, ask them to check again in about 10 minutes. The runs should be about 5 minutes apart.
7. Tell the user setup is done, then carry on with what they asked for (usually adding a watch).

### Format
```yaml
check_every_minutes: 15       # how often to check; default 15, minimum 5
watches:
  - name: Sat 4 Oct 21:00 Mix x2   # shown in the notification; keep it short
    session: Mixbastu              # Mixbastu | Dambastu | Herrbastu | Yoga & Sauna | Aufguss | Allmänhetens pass
    date: 2026-10-04               # one day, YYYY-MM-DD
    time: "21:00"                  # exact slot start (quoted)
    persons: 2                     # 1-3; alert only when this many spots are free (default 1)
```
Other optional fields: `days: [tue, wed]`, `after: "19:00"`, `before: "23:00"` (slot start window), `from_date` / `to_date` (default: today to 14 days ahead), and `alert_if_already_open: false` (alert only on cancellations, not on slots already free when the watch starts).

How the watcher behaves, so you can explain it:
- A watch stops after its first alert. Any edit to a watch (even its name) re-arms it.
- Slots starting within 1 hour are ignored. A watch whose last possible slot is under an hour away stops being checked.
- Only the `WATCHES` variable is used when it's set; `watches.yml` in the repo is ignored.

### Read / write
- Read: `gh variable get WATCHES --repo $REPO`. If it isn't found, start from `check_every_minutes: 15` + `watches: []`.
- Write: always read, modify and write back the **whole** document. Keep `check_every_minutes` and the other watches exactly as they were. Write the YAML to a temp file, then run `gh variable set WATCHES --repo $REPO < <file>`. Read it back to confirm.
- On every write, drop watches whose `date` / `to_date` is in the past, and tell the user which ones you dropped.

### Add a watch
1. Check current availability first (section 1). If the slot is already open, say so with the booking link and ask whether the user still wants a watch.
2. Build the entry. For a specific slot use `session`, `date`, `time` and `persons`. For a filter ("any Mixbastu Tue–Thu after 19"), use `days` / `after` / `before` / dates, plus `alert_if_already_open: false` if the user has just seen the slots that are already open.
3. Write it (see above). Then run `gh workflow view watch.yml --repo $REPO`. If the workflow is disabled, enable it with `gh workflow enable`. Also run `gh run list --repo $REPO --workflow watch.yml --limit 3`. If the newest run is more than 20 minutes old, warn that the cron-job.org trigger isn't working (usually an expired token; cron-job.org may also have switched the job off after repeated failures) and point to setup step 6.
4. Confirm in one or two lines: what is watched, for how many people, how often, and that it stops after the alert or an hour before the slot. Remind the user that GitHub can run checks a few minutes late.

### List / remove / change
- List: show one line per watch, e.g. `Sat 4 Oct 21:00 · Mixbastu · x2`, and mark expired ones. Whether a watch has already alerted isn't visible (that state is kept inside the Actions run); the user will have had the notification.
- Remove: write the document back without that watch. To remove all, use `watches: []`.
- Change frequency: set `check_every_minutes` (default 15; minimum 5, lower values act as 5).
- Pause or resume everything: `gh workflow disable watch.yml` / `gh workflow enable watch.yml`.

## 3. Booking (only after explicit approval)
- On a phone, the fastest path is for the user to tap https://sthlmsauna.se/boka/, choose the group size, date and slot, and confirm. They're already logged in there.
- If Claude in Chrome tools are available and the user says "yes, book it", open https://sthlmsauna.se/boka/ in a new tab, pick the group size, the date and the slot, then stop at the final confirm button. Show the user exactly what will be booked and get one more "yes" before clicking. Never enter passwords or payment details.