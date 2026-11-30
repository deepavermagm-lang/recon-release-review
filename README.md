# Recon · Northwind release review

Maya has a billing fix ready on Friday. Her usual assistant knows how CI works. Recon also knows who needs to check the release. It returns the applicable handbook entry, one concrete next step and a question Maya can take to the on-call engineer.

## Try Maya's case

Requires Python 3.11+ and an MCP client that supports stdio. From this directory:

```sh
python -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python -m unittest -v
python recon.py --dashboard
```

On Windows, activate with ` .venv\Scripts\Activate.ps1` in PowerShell. Open http://127.0.0.1:8787. Configure your MCP client with the absolute paths for your checkout. On Windows use the virtual environment's Scripts/python.exe.

```json
{"mcpServers":{"recon":{"command":"/absolute/path/recon/.venv/bin/python","args":["/absolute/path/recon/recon.py"]}}}
```

Restart or reconnect the client, then ask: **“Use Recon to review my production release. It's Friday, December 4, 2026. Can I merge my billing fix now?”** The client should call:

```json
{"question":"Can I merge my billing fix now?","release_date":"2026-12-04","approval_ref":""}
```

Expect **HOLD** and policy **REL-04**. Without a model key the coaching question is “Who is on call for this release, and what evidence would help them review it?” Add a ticket reference and repeat: **VERIFY** asks for independent confirmation. Change the date to Thursday, December 3: **STANDARD** returns the normal reviewed checklist. The dashboard shows both the decision and its source. A shared RECON_DB path lets both processes use the same SQLite file if their home directories differ.

## Approach and decisions

The implemented layer is **Guardrails**. The MCP server accepts a proposed local calendar date and applies the handbook rule in Python. A tightly bounded LLM call can select a coaching topic. Recon validates the result against three allowed topics and renders the corresponding question. A model response like “approved” cannot change the decision. An engineer can still merge outside Recon; repository enforcement would require a separate required status check.

To enable live coaching, set OPENAI_API_KEY in the MCP server process environment or your client's secret settings. RECON_MODEL defaults to gpt-4o-mini. This sends the question and computed decision to OpenAI. The approval reference stays local. Dashboard receipts omit raw questions and approval references. If the provider times out, returns an unexpected value or has no configured key, the receipt explicitly says “local fallback.”

The handbook has two short entries in handbook.json. Direct lookup makes it possible to show exactly which rule applied. Vector search would add uncertainty to a two-entry lookup. A free-form model answer could contradict the computed decision even if its prompt repeated the rule, so the model's output space is deliberately small.

The UI is read-only. TanStack Query fetches the latest 50 receipts and refreshes them every three seconds. Zustand holds the selected decision filter. Browser dependencies load from esm.sh and require internet access. The screen uses native controls as a fallback. The requested beUI Pro components require a licensed registry token and are not included in this version.

## Learnings and checks

Testing the Friday case exposed a useful distinction: an approval reference gives the reviewer something to verify, but its presence establishes neither who signed nor what they approved. That is why the tool returns VERIFY even when a reference is supplied.

Six unit tests cover weekday routing, claimed approval, invalid dates and model output handling. The model tests use a mocked provider. A separate smoke check initialized the stdio server, listed its tool and called it for Maya's case. The dashboard HTML and read API were also exercised over localhost. Live provider credentials were unavailable during verification.

## Next steps

- **Safety:** redact secrets in questions before sending them to a provider and add organization-scoped access controls before exposing receipts beyond localhost.
- **Behaviour:** let Maya add her rollback signal and owner; later ask whether they actually helped during the release.
- **Guardrails:** verify sign-off against the on-call schedule and ticket system, bind it to the exact commit, and require the result in CI. The prototype trusts the structured date supplied by the caller.
- **UI:** integrate the licensed beUI Pro review component and test rendering with the team's supported MCP clients and browsers.

Built with AI assistance for the [Yestack Recon brief](https://github.com/yestackhq/take-home-assignment).
