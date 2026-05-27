# EdV Fork — perplexity-web-mcp

This is an EdV-maintained fork of [`jacob-bd/perplexity-web-mcp`](https://github.com/jacob-bd/perplexity-web-mcp).
It exists to carry small patches we need before (or instead of) upstream merging them,
while staying current with upstream.

- **upstream** (`origin`): https://github.com/jacob-bd/perplexity-web-mcp
- **our fork** (`fork`): https://github.com/afarrell/perplexity-web-mcp
- **integration branch**: `edv` — this = upstream `main` + every patch EdV carries. pipx installs from this branch.

## EdV patches carried on `edv`

| Patch | Files | Upstream PR? |
|-------|-------|--------------|
| Side-effect-free config detection (don't spawn MCP servers during config checks) | `setup.py`, `shared.py`, `server.py` | not yet filed |
| `usage` tools report logged-out account instead of "0 quota" on an expired cookie | `mcp/server.py` (`pplx_usage`), `cli/main.py` (`_cmd_usage_impl`) | not yet filed |

The usage patch probes `/api/user` (which 401s on a stale cookie) *before* reading the
rate-limit/settings endpoints (which silently return free-tier zeros on a rejected cookie).
Without it, an expired session looks like quota exhaustion.

## Install (local checkout → pipx)

pipx installs from this checkout. **Pin Python 3.12** — the package caps at `<3.14` and a bare
`pipx install` grabs the system 3.14 and fails.

```sh
cd /Users/alex/Claude/perplexity-web-mcp
pipx install --force --python /opt/homebrew/bin/python3.12 .
pkill -f pwm-mcp        # kill stale MCP subprocesses so Claude relaunches on new code
pgrep -fa pwm-mcp || echo "clean — relaunches on next pplx_* call"
```

**Discipline:** commit, *then* reinstall. Never edit-then-reinstall — uncommitted source installs
but isn't tracked, and the next sync silently drops it (this is exactly how a prior patch got lost).

## Keep in sync with upstream

```sh
cd /Users/alex/Claude/perplexity-web-mcp
git fetch origin
git checkout edv
git rebase origin/main                       # replay EdV patches onto latest upstream
# resolve conflicts if upstream touched the same code; drop any patch upstream has merged
git push --force-with-lease fork edv
pipx install --force --python /opt/homebrew/bin/python3.12 .
pkill -f pwm-mcp
uv run pytest tests/test_cli_main.py -q       # smoke-test the CLI surface
git checkout -- uv.lock                       # `uv run` rewrites uv.lock with reordering churn — discard it
```

Known pre-existing failures on `edv` unrelated to our patches: 5 `tests/test_shared.py::TestAsk*`
(stale assertions vs the multi-turn conversation-ID suffix) and 1 live `test_fetch_rate_limits_live`
(needs a valid session). Don't chase these when validating an EdV patch.

If upstream merges one of our patches, drop that commit during the rebase so divergence shrinks.

## Upstream-first

Both patches look upstream-mergeable (real bugs, not EdV-specific). File them as separate small PRs
to `jacob-bd/perplexity-web-mcp` and drop them from `edv` once merged. Maintain `edv` as if they
never will, so we're never blocked on upstream.
