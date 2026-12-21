# Handoff: user-3

| Field | Value |
| --- | --- |
| Status | Draft. Admin will keep updating this file until every setup step is ready. |
| Updated | 2026-12-21 |
| Your user-id | `user-3` |
| Your branch | `user-3` |
| Audience | The person assigned `user-3`, and that person's coding agent |

Read this whole file before doing any setup or coding.

## Instructions for the agent

1. Read this file fully. Use only the values in this file.
2. Treat `user-3` as this person's id. Work on branch `user-3` only.
3. Complete every step marked **Agent can do**.
4. When a step is marked **Human must do**, stop and tell the human exactly what to click or accept. Do not invent an invite, password, or key.
5. Do not paste secrets into chat, commits, screenshots, or this file.
6. Do not commit to `main`. Do not edit another person's branch.
7. After each step, report `done`, `blocked`, or `waiting on admin`, with the evidence.
8. The person is ready to code only when the **Ready-to-code checkpoint** is all `done`.

## Your identity

| Item | Your value |
| --- | --- |
| User-id | `user-3` |
| Git branch | `user-3` |
| Branch page label | `Preview branch: user-3` |
| Stable preview URL | https://ai-agent-workshop-2026-git-user-3-fsees-projects.vercel.app |
| GitHub branch | https://github.com/FSEE-AI/ai-agent-workshop-2026/tree/user-3 |
| This handout | https://github.com/FSEE-AI/ai-agent-workshop-2026/blob/main/handouts/user-3.md |

The preview URL asks for a Vercel login until you are on the Vercel team. Open it in normal Chrome after you accept the Vercel invite. Do not use an automation browser for that login.

## Shared team values

| Item | Value |
| --- | --- |
| Grok team | FSEE Team (`151239311`) |
| Grok dashboard | https://grok.com/dashboard |
| Cloud Agents | https://grok.com/dashboard/cloud-agents |
| GitHub org | `FSEE-AI` |
| App repo | https://github.com/FSEE-AI/ai-agent-workshop-2026 |
| Default branch | `main` |
| Production site | https://ai-agent-workshop-2026-silk.vercel.app |
| Supabase org | FSEE AI Workshop |
| Staging project | `ai-workshop-2026` |
| Staging ref | `sdlwczubidmwvsyxcdwc` |
| Staging URL | https://sdlwczubidmwvsyxcdwc.supabase.co |
| Vercel team | FSEE's projects (`fsees-projects`) |
| Vercel project | `ai-agent-workshop-2026` |
| Install | `npm ci` |
| Test | `npm test` |
| Local preview | `npx --yes serve -l 4173` then open http://localhost:4173 |

Public config names are in `.env.example`. This handout does not contain keys.

## What is ready now

| Item | State |
| --- | --- |
| Repo on GitHub | Ready. `main` has the demo page. |
| Your branch `user-3` | Ready on GitHub. |
| Your Vercel preview | Ready. Page shows `Preview branch: user-3`. |
| Production `main` | Ready at the silk URL. |
| Staging Supabase project | Exists. Keys are not in this file. |
| Team Cloud Agent environment | Not ready yet. Admin Steps 5–10 are still open. |

## What is waiting on admin

| Item | State |
| --- | --- |
| Your real name / GitHub username on this handout | Not filled yet |
| GitHub org invite with write access | Not sent yet |
| FSEE Team invite, Premium seat or higher | Not sent yet |
| Supabase org invite | Not sent yet |
| Vercel team invite | Not sent yet |
| Shared Cloud Agent tools, secrets, and MCP | Not set yet |

Until those invites arrive, you can clone and read the public repo. You cannot push `user-3`.

## Setup steps

| # | Step | Who | Done when |
| --- | --- | --- | --- |
| 1 | Re-read this file and confirm user-id `user-3` | Agent | Agent reports the id, branch, and preview URL |
| 2 | Accept the FSEE Team invite. Seat must be Premium or higher | Human must do | Human can open https://grok.com/dashboard on FSEE Team |
| 3 | Dashboard → Integrations → connect **your own** GitHub | Human must do | Human can see `FSEE-AI/ai-agent-workshop-2026` |
| 4 | Accept the GitHub org invite and confirm write access | Human must do | Human can open the repo while signed in |
| 5 | Accept the Supabase org invite and open staging `ai-workshop-2026` | Human must do | Human can open the staging project |
| 6 | Accept the Vercel team invite and open project `ai-agent-workshop-2026` | Human must do | Human can open the project and the `user-3` preview |
| 7 | Clone the repo, check out `user-3`, run `npm ci` and `npm test` | Agent can do | `npm test` prints `ok` |
| 8 | Start local preview and confirm the page says `Preview branch: user-3` | Agent can do | Local page shows that label |
| 9 | Push is allowed only after GitHub write access works | Agent can do after step 4 | `git push` to `user-3` succeeds |
| 10 | Start one Cloud Agent on this repo after Steps 5–10 of the admin runbook are ready | Later | Agent uses the team environment |

Use normal Chrome for steps 2–6. Automation browsers are rejected by Google, GitHub, Grok, Supabase, and Vercel login.

## Agent commands

Run these from the clone folder after step 4, or earlier for read-only local work:

```bash
git clone https://github.com/FSEE-AI/ai-agent-workshop-2026.git
cd ai-agent-workshop-2026
git checkout user-3
npm ci
npm test
```

On Windows PowerShell, use `npx.cmd --yes serve -l 4173` for the local preview.

Stay on `user-3`. A push to `user-3` updates https://ai-agent-workshop-2026-git-user-3-fsees-projects.vercel.app.

## Ready-to-code checkpoint

| Check | Ready when |
| --- | --- |
| Identity | This file still says `user-3` |
| Local repo | Clone exists, branch is `user-3` |
| Install and test | `npm ci` and `npm test` succeed |
| Local page | Page shows `Preview branch: user-3` |
| GitHub write | Push to `user-3` works |
| Preview | Vercel preview for `user-3` is READY |
| Accounts | Grok, GitHub, Supabase, and Vercel invites are accepted |

Cloud Agent team tools are a later checkpoint. Local coding can start after the rows above are done.

## Do not

- Do not use another person's user-id or branch.
- Do not commit `.env`, keys, or tokens.
- Do not put production keys on a laptop or in chat.
- Do not log in on an automation browser.
- Do not merge to `main` unless the admin asks.
- Do not treat this draft as finished. Re-read it when the admin says it was updated.
