# Handoff: user-6

| Field | Value |
| --- | --- |
| Status | Testing draft. Admin will keep updating this file until every setup step is ready. |
| Updated | 2026-12-21 |
| Your user-id | `user-6` |
| Your branch | `user-6` |
| Audience | The person assigned `user-6`, and that person's coding agent |
| Purpose | Test identity for the full bootup path |

Read this whole file before doing any setup or coding.

## Instructions for the agent

1. Read this file fully. Use only the values in this file.
2. Treat `user-6` as this person's id. Work on branch `user-6` only.
3. Complete every step marked **Agent can do**.
4. When a step is marked **Human must do**, stop and tell the human exactly what to click or accept. Do not invent an invite, password, or key.
5. Do not paste secrets into chat, commits, screenshots, or this file.
6. Do not commit to `main`. Do not edit another person's branch.
7. After each step, report `done`, `blocked`, or `waiting on admin`, with the evidence.
8. The person is ready to deploy to the branch preview only when bootup steps 1–10 are `done`.
9. Always tell the human to log in on **normal Chrome**. Never send them to an automation browser, DevTools Chrome, or any agent-controlled browser for Google, GitHub, Grok, Supabase, or Vercel login.
10. Before clone, test, or local preview, run the **Local tools checklist**. Install a missing tool when needed, then re-check it.

## Your identity

| Item | Your value |
| --- | --- |
| User-id | `user-6` |
| Git branch | `user-6` |
| Branch page label | `Preview branch: user-6` |
| Stable preview URL | https://ai-agent-workshop-2026-git-user-6-fsees-projects.vercel.app |
| GitHub branch | https://github.com/FSEE-AI/ai-agent-workshop-2026/tree/user-6 |
| This handout | https://github.com/FSEE-AI/ai-agent-workshop-2026/blob/main/handouts/user-6.md |

The preview URL asks for a Vercel login until you are on the Vercel team. Open it in **normal Chrome** after you accept the Vercel invite. Always log in on normal Chrome.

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
| Your branch `user-6` | Ready on GitHub. |
| Your Vercel preview | Ready. Page shows `Preview branch: user-6`. |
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

Until those invites arrive, you can clone and read the public repo. You cannot push `user-6`.

## Bootup steps: agent ready → branch preview deploy

Start when the agent has this handout. Stop when a push to `user-6` updates the branch preview.

| # | Step | Who | Done when |
| --- | --- | --- | --- |
| 1 | Agent reads this handout and confirms user-id `user-6`, branch `user-6`, and the preview URL | Agent can do | Agent reports the id, branch, and preview URL |
| 2 | Accept the FSEE Team invite. Seat must be Premium or higher | Human must do | Human can open https://grok.com/dashboard on FSEE Team |
| 3 | Dashboard → Integrations → connect **your own** GitHub | Human must do | Human can see `FSEE-AI/ai-agent-workshop-2026` |
| 4 | Accept the GitHub org invite and confirm write access | Human must do | Human can open the repo while signed in |
| 5 | Accept the Supabase org invite and open staging `ai-workshop-2026` | Human must do | Human can open the staging project |
| 6 | Accept the Vercel team invite and open project `ai-agent-workshop-2026` | Human must do | Human can open the project |
| 7 | Clone the repo, check out `user-6`, run `npm ci` and `npm test` | Agent can do | `npm test` prints `ok` |
| 8 | Start local preview and confirm the page says `Preview branch: user-6` | Agent can do | Local page shows that label |
| 9 | Confirm `git push` to `user-6` works | Agent can do after step 4 | Push to `user-6` succeeds |
| 10 | Open the branch preview in **normal Chrome** | Human must do | Page shows `Preview branch: user-6` |
| 11 | Make a tiny change on `user-6`, commit, and push | Agent can do | New commit is on `origin/user-6` |
| 12 | Wait for Vercel to build that branch | Vercel | Preview deploy is READY |
| 13 | Confirm the preview URL shows the new change | Human / agent | https://ai-agent-workshop-2026-git-user-6-fsees-projects.vercel.app matches the push |

Ready to deploy to the branch preview means steps 1–10 are done. Steps 11–13 are the first real deploy check.

| Gate | Why it blocks deploy |
| --- | --- |
| GitHub write invite | The agent can clone, but cannot push `user-6` |
| Vercel team invite | Branch preview URLs ask for a Vercel login |
| Normal Chrome | Automation browsers reject those logins |

Cloud Agent team tools come after this path. Local coding and branch preview deploy do not wait on admin Steps 5–10.

## Login pitfalls: always use normal Chrome

Always log in on **normal Chrome**. Do this for Google, GitHub, Grok, Supabase, and Vercel.

| Pitfall | What happens | What to do |
| --- | --- | --- |
| Login in DevTools Chrome or any automation browser | Chrome rejects the login. You may see “This browser or app may not be secure” or “Couldn’t sign you in”. | Close that window. Open the same URL in normal Chrome. |
| Agent opens a login page | The agent cannot finish Google, GitHub, Grok, Supabase, or Vercel login. | Stop. Ask the human to log in on normal Chrome, then continue. |
| Retrying login in the automation browser | The same rejection happens again. | Do not retry there. Switch to normal Chrome. |
| Branch preview opened while signed out | Vercel sends the browser to a login page. | Sign in on normal Chrome with the invited Vercel account, then reopen the preview URL. |
| Using a Chrome profile that is not the work login | The site looks signed out, or the wrong account opens. | Use the normal Chrome profile that already holds the work logins. |
| Asking the agent to “just log in” | The agent has no safe way to complete those logins. | Human logs in on normal Chrome. Agent waits and then checks the result. |

## Local tools checklist

Under admin Steps 1–4, the helper-agent builds and deploys from this machine. Check these tools first. Install only what is missing.

| Tool | Check | Needed for | If missing |
| --- | --- | --- | --- |
| Git | `git --version` | Clone, checkout `user-6`, commit, push | Install Git. On Windows, install Git for Windows so `git.exe` and Git Credential Manager are available. |
| Node.js | `node --version` | `npm test` | Install Node.js LTS. |
| npm | `npm --version` | `npm ci` | Comes with Node.js. Reinstall Node.js if `npm` is missing. |
| npx | `npx --version` | Local preview: `npx --yes serve -l 4173` | Comes with Node.js. Reinstall Node.js if `npx` is missing. |
| Normal Chrome | Human opens it | Branch preview login and viewing | Ask the human to use normal Chrome. Do not install or use an automation browser for login. |

On Windows PowerShell, use `npm.cmd` and `npx.cmd` if `npm` or `npx` is blocked.

| Do not install for the 1–4 path | Why |
| --- | --- |
| `vercel` | A push to `user-6` already deploys the branch preview |
| `supabase` | This path does not need the Supabase CLI |
| `gh` | Plain `git` can push |
| Python | Local preview uses `npx serve` |

After any install, re-run the check commands and report the versions. `npx --yes serve` needs network on first run.

## Agent commands

Clone after step 1 for read-only local work. Push only after step 4.

```bash
git clone https://github.com/FSEE-AI/ai-agent-workshop-2026.git
cd ai-agent-workshop-2026
git checkout user-6
npm ci
npm test
```

On Windows PowerShell, use `npx.cmd --yes serve -l 4173` for the local preview.

Stay on `user-6`. A push to `user-6` updates https://ai-agent-workshop-2026-git-user-6-fsees-projects.vercel.app.

## Ready-to-deploy checkpoint

| Check | Ready when |
| --- | --- |
| Identity | This file still says `user-6` |
| Local repo | Clone exists, branch is `user-6` |
| Install and test | `npm ci` and `npm test` succeed |
| Local page | Page shows `Preview branch: user-6` |
| GitHub write | Push to `user-6` works |
| Preview login | Human opened the branch preview in normal Chrome |
| Preview | Vercel preview for `user-6` is READY |
| Accounts | Grok, GitHub, Supabase, and Vercel invites are accepted |
| First deploy | A push to `user-6` appears on the branch preview URL |

Cloud Agent team tools are a later checkpoint. Local coding and branch preview deploy can start after the rows above are done.

## Do not

- Do not use another person's user-id or branch.
- Do not commit `.env`, keys, or tokens.
- Do not put production keys on a laptop or in chat.
- Do not log in on DevTools Chrome, an automation browser, or any agent-controlled browser.
- Always log in on normal Chrome for Google, GitHub, Grok, Supabase, and Vercel.
- Do not merge to `main` unless the admin asks.
- Do not treat this draft as finished. Re-read it when the admin says it was updated.
