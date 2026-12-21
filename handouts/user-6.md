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

1. Read this file fully. Use only the values in this file and in the local placeholders file.
2. Treat `user-6` as this person's id. Work on branch `user-6` only.
3. Complete every step marked **Agent can do**.
4. When a step is marked **Needs your attention** or **Needs your input**, stop and ask with a dialog. Wait for the answer. Do not invent an invite, password, key, name, or username.
5. After the dialog, write the answer into `handouts/user-6.placeholders.local.md`. Do not write filled values into this handout.
6. Do not paste secrets into chat, commits, screenshots, or this file. For a credential, report `filled` or `empty`. Do not repeat the value.
7. Do not commit to `main`. Do not edit another person's branch. Do not commit the local placeholders file.
8. After each step, report `done`, `blocked`, or `waiting on admin`, with the evidence. Name the placeholder. For a credential, do not print the value.
9. The person is ready to deploy to the branch preview only when bootup steps 1–10 are `done`.
10. Always tell the human to log in on **normal Chrome**. Never send them to an automation browser, DevTools Chrome, or any agent-controlled browser for Google, GitHub, Grok, Supabase, or Vercel login.
11. Before clone, test, or local preview, run the **Local tools checklist**. Install a missing tool when needed, then re-check it.

## Your identity

| Item | Your value |
| --- | --- |
| User-id | `user-6` |
| Git branch | `user-6` |
| Branch page label | `Preview branch: user-6` |
| Stable preview URL | https://ai-agent-workshop-2026-git-user-6-fsees-projects.vercel.app |
| GitHub branch | https://github.com/FSEE-AI/ai-agent-workshop-2026/tree/user-6 |
| This handout | https://github.com/FSEE-AI/ai-agent-workshop-2026/blob/main/handouts/user-6.md |
| Real name | Placeholder `REAL_NAME`. Ask with a dialog. Write it in the local placeholders file. |
| GitHub username | Placeholder `GITHUB_USERNAME`. Ask with a dialog. Write it in the local placeholders file. |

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
| Your real name / GitHub username | Not in this handout. The agent asks with a dialog and writes `REAL_NAME` and `GITHUB_USERNAME` into the local placeholders file. |
| GitHub org invite with write access | Not sent yet |
| FSEE Team invite, Premium seat or higher | Not sent yet |
| Supabase org invite | Not sent yet |
| Vercel team invite | Not sent yet |
| Shared Cloud Agent tools, secrets, and MCP | Not set yet |

Until those invites arrive, you can clone and read the public repo. You cannot push `user-6`.

## Dialog and placeholders

A step marked **Needs your attention** needs you to click, accept, log in, or confirm. A step marked **Needs your input** needs a value from you. The agent asks with a dialog, then writes the answer into a local placeholders file.

| Rule | What the agent does |
| --- | --- |
| Ask with a dialog | One question at a time. Wait for the answer. Do not ask the person to paste the answer into chat. |
| Write the answer | Create or update `handouts/user-6.placeholders.local.md`. Set only the placeholder that was asked. |
| Keep this handout empty | Leave every filled value out of this file. The placeholder table below stays blank in git. |
| Credentials | Write the value only in the local file. In chat, say the placeholder name and `filled` or `empty`. Do not repeat the value. |
| Do not invent | If the person skips the dialog, leave the placeholder empty and mark the step `blocked`. |
| 1–4 path | Do not ask for Supabase keys or a Vercel token. Branch preview deploy does not need them. Ask for a credential only when a later step says it needs that name. |
| Local file | `handouts/user-6.placeholders.local.md` is local only. Git ignores `handouts/*.placeholders.local.md`. Do not commit it. |

### Placeholders

| Placeholder | Kind | Ask at | Dialog question |
| --- | --- | --- | --- |
| `REAL_NAME` | other | before step 2 | What name should this handout use for you? |
| `WORK_EMAIL` | other | step 2 | Which email should invites use? |
| `CHROME_PROFILE` | other | first login | Which normal Chrome profile holds your work logins? |
| `GITHUB_USERNAME` | other | step 4 | What is your GitHub username? |
| `FSEE_TEAM_INVITE` | attention | step 2 | Have you accepted the FSEE Team invite in normal Chrome? |
| `GITHUB_CONNECTED` | attention | step 3 | Have you connected your own GitHub from the dashboard in normal Chrome? |
| `GITHUB_WRITE` | attention | step 4 | Can you open the repo while signed in, with write access? |
| `SUPABASE_INVITE` | attention | step 5 | Have you accepted the Supabase org invite and opened staging? |
| `VERCEL_INVITE` | attention | step 6 | Have you accepted the Vercel team invite and opened the project? |
| `GIT_PUSH_AUTH` | attention | step 9, only if push asks you to sign in | Did Git Credential Manager sign you in through normal Chrome? |
| `PREVIEW_OPENED` | attention | step 10 | Did the branch preview open in normal Chrome and show the branch label? |
| `PREVIEW_MATCHES` | attention | step 13 | Does the preview URL show the change you just pushed? |
| `NEXT_PUBLIC_SUPABASE_URL` | config | only if a later step needs the app to call Supabase | Confirm the staging URL, or leave the value already in Shared team values. |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | credential | only if a later step needs the publishable key | Enter the publishable key in this dialog. It stays in the local file. |
| `SUPABASE_SERVICE_ROLE_KEY` | credential | only if a later step needs the privileged key | Enter the privileged key in this dialog. It stays in the local file. |
| `VERCEL_TOKEN` | credential | only if a later step needs the Vercel API | Enter the token in this dialog. It stays in the local file. |

The last four rows stay unused on the current boot path. Do not copy a secret into this handout.

When writing the local file, use this shape. Leave a line empty until its dialog is answered.

```text
# Local placeholders for user-6
# Do not commit. Do not paste credential values into chat.

REAL_NAME=
WORK_EMAIL=
CHROME_PROFILE=
GITHUB_USERNAME=
FSEE_TEAM_INVITE=
GITHUB_CONNECTED=
GITHUB_WRITE=
SUPABASE_INVITE=
VERCEL_INVITE=
GIT_PUSH_AUTH=
PREVIEW_OPENED=
PREVIEW_MATCHES=
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
VERCEL_TOKEN=
```

## Bootup steps: agent ready → branch preview deploy

Start when the agent has this handout. Stop when a push to `user-6` updates the branch preview.

| # | Step | Who | Attention | Done when |
| --- | --- | --- | --- | --- |
| 1 | Agent reads this handout and confirms user-id `user-6`, branch `user-6`, and the preview URL | Agent can do | — | Agent reports the id, branch, and preview URL |
| 2 | Accept the FSEE Team invite. Seat must be Premium or higher | Human must do | Needs your attention. Ask with a dialog. Write `WORK_EMAIL` and `FSEE_TEAM_INVITE`. | Human can open https://grok.com/dashboard on FSEE Team |
| 3 | Dashboard → Integrations → connect **your own** GitHub | Human must do | Needs your attention. Ask with a dialog. Write `CHROME_PROFILE` and `GITHUB_CONNECTED`. | Human can see `FSEE-AI/ai-agent-workshop-2026` |
| 4 | Accept the GitHub org invite and confirm write access | Human must do | Needs your input. Ask with a dialog. Write `GITHUB_USERNAME` and `GITHUB_WRITE`. | Human can open the repo while signed in |
| 5 | Accept the Supabase org invite and open staging `ai-workshop-2026` | Human must do | Needs your attention. Ask with a dialog. Write `SUPABASE_INVITE`. | Human can open the staging project |
| 6 | Accept the Vercel team invite and open project `ai-agent-workshop-2026` | Human must do | Needs your attention. Ask with a dialog. Write `VERCEL_INVITE`. | Human can open the project |
| 7 | Clone the repo, check out `user-6`, run `npm ci` and `npm test` | Agent can do | — | `npm test` prints `ok` |
| 8 | Start local preview and confirm the page says `Preview branch: user-6` | Agent can do | — | Local page shows that label |
| 9 | Confirm `git push` to `user-6` works | Agent can do after step 4 | Needs your input only if push asks you to sign in. Ask with a dialog. Write `GIT_PUSH_AUTH`. | Push to `user-6` succeeds |
| 10 | Open the branch preview in **normal Chrome** | Human must do | Needs your attention. Ask with a dialog. Write `PREVIEW_OPENED`. | Page shows `Preview branch: user-6` |
| 11 | Make a tiny change on `user-6`, commit, and push | Agent can do | — | New commit is on `origin/user-6` |
| 12 | Wait for Vercel to build that branch | Vercel | — | Preview deploy is READY |
| 13 | Confirm the preview URL shows the new change | Human / agent | Needs your attention. Ask with a dialog. Write `PREVIEW_MATCHES`. | https://ai-agent-workshop-2026-git-user-6-fsees-projects.vercel.app matches the push |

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
| Agent opens a login page | The agent cannot finish Google, GitHub, Grok, Supabase, or Vercel login. | Stop. Ask with a dialog for the human to log in on normal Chrome. Write the result into the local placeholders file, then continue. |
| Retrying login in the automation browser | The same rejection happens again. | Do not retry there. Switch to normal Chrome. |
| Branch preview opened while signed out | Vercel sends the browser to a login page. | Ask with a dialog. Sign in on normal Chrome with the invited Vercel account, then reopen the preview URL. |
| Using a Chrome profile that is not the work login | The site looks signed out, or the wrong account opens. | Ask with a dialog for the profile name. Write `CHROME_PROFILE`. Use that normal Chrome profile. |
| Asking the agent to “just log in” | The agent has no safe way to complete those logins. | Ask with a dialog. Human logs in on normal Chrome. Agent waits, writes the result, and then checks. |

## Local tools checklist

Under admin Steps 1–4, the helper-agent builds and deploys from this machine. Check these tools first. Install only what is missing.

| Tool | Check | Needed for | If missing |
| --- | --- | --- | --- |
| Git | `git --version` | Clone, checkout `user-6`, commit, push | Install Git. On Windows, install Git for Windows so `git.exe` and Git Credential Manager are available. |
| Node.js | `node --version` | `npm test` | Install Node.js LTS. |
| npm | `npm --version` | `npm ci` | Comes with Node.js. Reinstall Node.js if `npm` is missing. |
| npx | `npx --version` | Local preview: `npx --yes serve -l 4173` | Comes with Node.js. Reinstall Node.js if `npx` is missing. |
| Normal Chrome | Human opens it | Branch preview login and viewing | Ask with a dialog for the human to use normal Chrome. Write `CHROME_PROFILE`. Do not install or use an automation browser for login. |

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
| Placeholders | Attention and input answers are in `handouts/user-6.placeholders.local.md`, and this handout still has no filled secrets |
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
- Do not commit `.env`, keys, tokens, or `handouts/*.placeholders.local.md`.
- Do not put production keys on a laptop or in chat.
- Do not paste a credential from a dialog into chat, a commit, or this handout.
- Do not log in on DevTools Chrome, an automation browser, or any agent-controlled browser.
- Always log in on normal Chrome for Google, GitHub, Grok, Supabase, and Vercel.
- Do not merge to `main` unless the admin asks.
- Do not treat this draft as finished. Re-read it when the admin says it was updated.
