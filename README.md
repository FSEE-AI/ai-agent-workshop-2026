# ai-agent-workshop-2026

Starter for the FSEE AI agent workshop.

The demo page is `index.html`. Vercel serves the repository root as a static site.

`npm test` checks that the page heading is `AI Agent Workshop 2026` and that `index.html` contains no secrets.

Teammate handouts are in `handouts/`. Each person and their agent should read only the file for their user-id: `user-1` through `user-6`. `user-6` is the testing set.

When a handout step needs the person, the agent asks with a dialog and writes the answer into `handouts/user-N.placeholders.local.md`. That file stays on the machine. Do not commit it.
