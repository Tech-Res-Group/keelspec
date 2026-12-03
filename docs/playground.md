# The playground: KeelSpec running live on keelspec.com

Status: design, agreed 2026-12-02. The workflow runner it depends on has been built
(`keelspec run WF-x`); the playground itself has not.

## What a visitor does

1. Leaves an email address (the gate; it also records the lead).
2. Opens the payments example: the workflow, the agent, its policies and scenarios.
3. Edits a policy, an agent's instructions or a workflow step in the browser.
4. Clicks **Validate** and sees the PAC codes, or **Simulate** and sees every
   scenario's route.
5. Clicks **Run** with a case id. The workflow runs for real: the three example MCP
   servers (synthetic data), a real model through FifeRouter, every tool call decided
   by policy. The run view shows each step, each policy decision and the route.
6. At the approval step the run pauses. The visitor plays the payments ops lead and
   clicks **Approve** or **Reject**, and the run continues.
7. Sees the run record, the agent inventory and an evidence record for what they ran.

## Decisions

| question | decision |
|---|---|
| model endpoint | FifeRouter, a low-cost model |
| spending | hard cap of USD 5 a day, set on the FifeRouter key itself, so a 402 `spend_cap` refusal stops runs even if every other limit fails |
| access | email gate; the address goes to the site's existing lead store |
| per visitor | 2 runs a day, 1 at a time |
| per run | the agent's own budgets (20 steps, USD 0.50), 30 workflow steps, 120 s wall time |
| data | synthetic only; content capture off; run directories deleted after 24 hours |

## Architecture

```
browser ── /playground.html (static, same site chrome)
   │
   └── /api/play/*  ── edge (Caddy) ──> keelspec-playground container
                                          │  one temp copy of the example per session
                                          │  keelspec validate / simulate / run WF-x
                                          ├── stdio ──> servers.case_management
                                          ├── stdio ──> servers.payments_ledger
                                          ├── stdio ──> servers.iso20022_parser
                                          └── HTTPS ──> FifeRouter (its own key)
```

- **A separate container**, `keelspec-playground`, beside the site API in
  `site/docker-compose.yml`. It gets its own FifeRouter key and nothing else: no
  admin token, no lead-store write access except through the site API, and no
  Postmark or Anthropic keys. CPU and memory limits keep it from starving the site,
  which shares the same Hetzner box.
- **Sessions are directories.** Each session is a temporary copy of
  `examples/payments-exceptions/` plus a signed cookie. Edits are written into the
  copy; nothing a visitor does touches another session or the image.

## What a visitor may edit, and why not more

A `TOOL-` file's `server.command` is a program the runtime starts. Letting a visitor
edit tool files, the config, or the server code would let them run any command on the
server. So the playground accepts edits to these files only:

- `product/policies/*.md`
- `product/agents/*.md`, with `tools` restricted to the three example tools
- `product/workflows/*.md`
- `product/scenarios/*.md`

The playground also refuses edits that are not valid YAML frontmatter or are over
32 KB. It never loads plugins (`-p`), and it never accepts a new `TOOL-` file or a
change to `product.config.yaml`. The example's tool files and servers are baked into
the image, read-only.

## API

| method | path | does |
|---|---|---|
| POST | `/api/play/session` | email in, session cookie and a fresh copy out |
| GET | `/api/play/files` | the editable files |
| PUT | `/api/play/files/{path}` | save one edit (allowlisted paths only) |
| POST | `/api/play/validate` | `keelspec validate --json` |
| POST | `/api/play/simulate` | every scenario, with routes |
| POST | `/api/play/run` | start `WF-payment-exception` with `{case_id}`; returns a run id |
| GET | `/api/play/runs/{id}` | the record so far (polled by the page) |
| POST | `/api/play/runs/{id}/approve` and `/reject` | sign as the visitor, then resume |
| GET | `/api/play/inventory` | `keelspec inventory --format json` |

## Build order

1. **Workflow runner.** Done: `keelspec run WF-x`, approve or reject, resume.
2. **Playground service.** Sessions, the edit allowlist, the endpoints above, rate
   limits, the 24-hour cleanup, and tests that try to escape the allowlist.
3. **The page.** Editor, run view (polling), approval buttons, inventory and evidence.
4. **Going live.** These steps need the owner:
   - Create a FifeRouter key with a USD 5 daily cap.
   - Put it in `/opt/keelspec-site/.env` as `PLAYGROUND_FIFEROUTER_API_KEY`. It never
     goes in the repository or the chat.
   - Pick the model.
   - Merge, which deploys.

## Risks

- **Cost.** The FifeRouter cap is the backstop; the per-visitor limits keep normal
  use far below it.
- **Abuse.** Rate limits per session and per IP (salted hash, as the site already
  does). The email gate raises the effort.
- **Prompt injection by visitors.** This is the point of the demo: a visitor who
  writes "release the funds" into an agent's instructions should see the policy
  refuse it. Funds cannot actually move, because the servers are synthetic.
- **Load on a small server.** One run at a time per visitor and a global
  concurrency limit (4). If it is popular, the box goes up a size.
