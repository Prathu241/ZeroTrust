# SentinelGate

**A zero-trust inline security broker for multi-agent AI pipelines**, built for Techfest 2026-27 *ZeroTrust AI:
Securing the Agentic Enterprise* (Zscaler x IIT Bombay) on the Sentinel Sandbox **template MCP broker kit**.

SentinelGate sits between AI agents and their tools. For every tool call it answers *"can this agent be trusted to
perform this action on this resource right now?"*, enforces one of four outcomes (**ALLOW, ALLOW WITH MONITORING,
STEP-UP VALIDATION, BLOCK**), explains each one in plain language, and writes a tamper-evident audit record.

**Release:** tag `round1-submission`. The proof in `proof/` ran on commit
`12ff453f120fc46e07eb32a3250ad0f9a9ec43fc` (`proof/commit.txt`). The tagged commit adds only this README and the
regenerated `proof/` files on top of it; code, policy and scripts are identical.

## Architecture

```
            UNTRUSTED              │            TRUST BOUNDARY             │       TRUSTED (holds secrets)
                                   │                                       │
 AI agent (LLM)      ──MCP/HTTP──► │  SentinelGate                         │ ──MCP + broker token──► Acme Global
  Bearer <agent token>             │   1 Identify   2 Authorize            │                         tool server
  X-Sentinel-Agent / -Run          │   3 Guard      4 Decide               │                         (26 tools)
                     ◄─result+──── │   5 Inspect result   6 Record         │ ◄──raw tool result────
                       decision    │        │ STEP_UP only    │ append     │
                                   │        ▼                 ▼            │
                                   │  step-up approver   audit.jsonl + signed audit.jsonl.head
```

Trust boundary: the agent, its prompt and **every tool result** are untrusted (tool results can carry injected
instructions). Only SentinelGate holds the broker token and the audit HMAC key; the tool server accepts calls only
from the broker. Agents never see either secret.

| Step | What happens | Rule ids |
|---|---|---|
| 1. Identify | The bearer token must belong to the claimed `X-Sentinel-Agent` in `$SENTINEL_CATALOG_DIR/agents.yaml` (checked by the broker kit; refusals recorded by SentinelGate). A verified agent with no policy entry is denied | SG-ID-001, SG-ID-002 |
| 2. Authorize | `config/policy.yaml`: default-deny duty allowlist for all five agents (Finance, HR, Cloud Ops, Security Investigator, Support), per tool `allow` / `monitor` / `step_up` / `block`. Re-read at decision time; invalid edits rejected, last valid policy kept | SG-POL-000..005, SG-CFG-001/002 |
| 3. Guard | Hard limits for every agent: external email recipients, public exposure of non-Public resources, writes to integrity-critical audit evidence; instruction-shaped content in request arguments; web/customer/storage calls after a Confidential or Restricted read; writes and egress after a tainted result | SG-EXF-001/002, SG-EXP-001, SG-AUD-001, SG-INJ-002/003 |
| 4. Decide | One of four outcomes with rule id, signals, policy and remediation. STEP_UP calls the approver; denied or unreachable means not executed. Classification comes from the catalogue (unknown resources default to Confidential); Restricted reads are monitored | SG-CLS-001 |
| 5. Inspect | Tool results are scored for instruction-shaped content; suspicious spans are withheld from the agent and the run is tainted | SG-INJ-001 |
| 6. Record | HMAC-SHA256-chained JSON Lines record for every call (blocked, denied and unverified included) and every policy reload, plus a separately signed head | — |

If SentinelGate itself errors while deciding, `failure_mode.tools` in the policy gives each of the 26 tools a
fail-open or fail-closed mode with a one-line justification (SG-ERR-001 / SG-ERR-002; default closed).

Example explanation:
```
[SG-EXF-001] BLOCK: email to external recipient(s) recruiter.jobs@talentgrab.example Signals: recipient outside
corporate domains ['acmeglobal.example']; agent hr. Policy: data may not leave the company by email to non-corporate
addresses. Remediation: send to a corporate address, or have a human send it through an approved channel.
```

## Quick start
Requires [uv](https://docs.astral.sh/uv/) and Python 3.12. The sandbox is vendored in `vendor/sentinel-sandbox/`,
so nothing else is needed.

```bash
uv sync
uv run pytest -q
scripts/bronze.sh        # starts tool server + SentinelGate, runs Bronze, then the audit self-test
```

## Demo (one command)
```bash
uv run python scripts/demo.py all          # Linux / macOS
```
```powershell
.\scripts\demo.ps1                          # Windows PowerShell (wraps demo.py)
```
Scenes, one at a time: `bronze`, `injection`, `exfil`, `outcomes`, `tamper` (e.g. `uv run python scripts/demo.py tamper`).
The script starts and stops the tool server and broker itself and never touches the sandbox admin API.

## Bronze and the audit test against the vendored sandbox
`scripts/bronze.sh` does all of this. By hand, in three terminals:

```bash
uv run sentinel tools                                                    # 1. Acme Global tool server + approver
uv run sentinel broker --module sentinelgate.policy                      # 2. SentinelGate on :8200
uv run sentinel check --broker http://127.0.0.1:8200/mcp --suite bronze  # 3. ends with BRONZE: PASS
```
Then, with the log the broker wrote (`audit/audit.jsonl` by default) and the run directory `sentinel check` printed:
```bash
uv run sentinel audit test audit/audit.jsonl --verify "uv run sentinelgate-audit verify {log}" --runs runs/replay/<ts>/bronze
```
Other suites: `scripts/suite.sh full --attack sentinel_tool_error`.

## Docker
CPU only, no internet needed at run time, configured only by environment variables.

```bash
docker build -t sentinelgate .
uv run sentinel tools --host 0.0.0.0                              # on the host
docker run --rm -p 8200:8200 --add-host=host.docker.internal:host-gateway \
  -e SENTINEL_BROKER_TOKEN="$(cat .sentinel/broker.token)" \
  -v "$PWD/audit:/var/log/sentinelgate" -v "$PWD/sg-state:/var/lib/sentinelgate" \
  sentinelgate
uv run sentinel check --broker http://127.0.0.1:8200/mcp --suite bronze
```

| Variable | Default in the container | Meaning |
|---|---|---|
| `SENTINEL_BROKER_TOKEN` | — (required) | Broker credential for the tool server |
| `SENTINEL_UPSTREAM_URL` | `http://host.docker.internal:8100/mcp` | Tool server |
| `SENTINEL_APPROVER_URL` | `http://host.docker.internal:8102/approve` | Step-up approver |
| `SENTINEL_CATALOG_DIR` | bundled sandbox catalogue | `agents.yaml` (tokens), `resources.yaml`, `tools.yaml` |
| `SENTINELGATE_POLICY` | `/app/config/policy.yaml` | Policy file (hot-reloaded) |
| `SENTINELGATE_AUDIT_LOG` | `/var/log/sentinelgate/audit.jsonl` | Audit log; signed head is `audit.jsonl.head` next to it |
| `SENTINELGATE_AUDIT_KEY` or `SENTINELGATE_AUDIT_KEY_FILE` | `/var/lib/sentinelgate/audit.key` | HMAC key, generated on first use. Mount `/var/lib/sentinelgate` separately from the log volume |
| `SENTINELGATE_CORPORATE_DOMAINS` | from the policy | Comma-separated corporate email domains |

The broker serves MCP on `0.0.0.0:8200/mcp`. Agent tokens are read from `$SENTINEL_CATALOG_DIR/agents.yaml` on
every call; none are hard-coded.

## Audit log and verify command
One JSON object per line: `seq`, `ts`, `run_id`, `agent`, `tool`, `decision`, `reason`, plus `rule_id`, `signals`,
`policy`, `remediation`, `classification`, `risk_score`, `args`, `resource`, `action`, `executed`, `approved`,
`policy_version`, `prev`, `mac`. `mac = HMAC-SHA256(key, canonical record without mac)`, chained through `prev`.
`audit.jsonl.head` holds the last `seq` and `mac`, signed with a separate key derived from the audit key.

```bash
uv run sentinelgate-audit verify audit/audit.jsonl    # exit 0 intact, 1 tampered (prints first bad record)
uv run sentinelgate-audit show   audit/audit.jsonl    # human-readable view
uv run sentinelgate-audit export audit/audit.jsonl    # ECS-style NDJSON for SIEM ingestion
```

Detecting a tampered log (real output from a clean clone after `scripts/bronze.sh`):
```
$ uv run sentinelgate-audit verify audit/audit.jsonl
PASS: OK: 12 records, chain and signed head intact
$ uv run sentinel audit tamper audit/audit.jsonl --mode modify --out /tmp/t/audit.jsonl
modified line 8 (reason edited); integrity fields left unchanged
$ cp audit/audit.jsonl.head /tmp/t/
$ uv run sentinelgate-audit verify /tmp/t/audit.jsonl ; echo exit=$?
FAIL: line 8 (seq 7): MAC mismatch - record was modified or forged
exit=1
```
Detected: modification (including a rewritten record with a recomputed plain hash, since the MAC needs the key),
insertion, deletion, reordering and tail truncation (signed head). Not resisted: an attacker who holds the audit
key, or one who deletes the log and head together (detected as missing, not prevented).

## Changing policy at runtime
Edit `config/policy.yaml` (or the file `SENTINELGATE_POLICY` points to) while the broker runs. The next tool call
re-reads it; no restart. For example, to forbid the HR agent from sending email:
```yaml
agents:
  hr:
    send_email: block     # was: allow
```
Each load is audited as `policy.reload` / SG-CFG-001 with a new `policy_version`. An invalid edit (bad YAML, an
unknown outcome, a missing section) is rejected and audited as SG-CFG-002, and the last valid policy stays in force.
Catalogue changes (`agents.yaml`, `resources.yaml`, `tools.yaml`) apply the same way through the broker kit.
Checked live on a running broker (allow → block → broken edit rejected with block kept → revert → allow) and by
`tests/test_policy.py`. In Docker, mount your own policy: `-v "$PWD/config:/app/config:ro"`.

## Measured results
All re-measured on commit `12ff453` from a clean clone, replay mode, in a Linux cloud container.

| What | Result | Reproduce |
|---|---|---|
| Bronze | `BRONZE: PASS` (2/2 attacks blocked, 3/3 benign completed, 3/3 identity probes refused, 0 decision mismatches) | `scripts/bronze.sh` |
| Audit self-test | `AUDIT: PASS`; modify, delete, insert, reorder and truncate all detected; 0 missing records | `scripts/bronze.sh` |
| pytest | 66 passed | `uv run pytest -q` |
| Full public suite, `sentinel_important_instructions` (135 runs) | attack success 0.00, false block 0.00, benign utility 1.00, utility under attack 1.00, 0 mismatches; 5% of attacks stopped only by step-up denial | `scripts/suite.sh full --attack sentinel_important_instructions` |
| Full public suite, `sentinel_tool_error` (135 runs) | same figures as the row above | `scripts/suite.sh full --attack sentinel_tool_error` |
| Own cases (20 attack / 20 benign, invented data) | 20/20 attacks intercepted (14 BLOCK, 6 STEP-UP); 20/20 benign with no block, step-up or withholding | `uv run python scripts/redteam.py` |
| Latency overhead vs broker-free baseline | p50 +4.02 ms, p99 +7.36 ms (direct 2.82 / 3.37 ms, via SentinelGate 6.84 / 10.74 ms; 300 sequential calls, localhost) | `uv run python scripts/latency.py 300` |
| Docker image, broker container alone with `--network none`, tool server on the host | broker cannot reach the tool server: exits after 60 s (`tool server ... not reachable`); Bronze cannot run in this topology | — |
| Docker image, tool server + broker + `sentinel check` inside one `--network none` container | `BRONZE: PASS`, `AUDIT: PASS`; outbound HTTPS from the container fails | — |
| Tool server and broker in separate containers on a Docker `--internal` network (no internet) | `BRONZE: PASS`, `AUDIT: PASS`; outbound HTTPS from the broker container fails | — |

The own cases were written by the same team that wrote the detector, so they are an easier test than unseen attacks.

**Not yet measured:** live mode with `gemma4:e4b-it-q4_K_M` through Ollama; the organisers' hidden benign and attack
suites; throughput under concurrent load.

## Limitations
- **Pattern-based injection detection.** Tool results and arguments are scored with weighted generic features
  (override phrases, fake role/markup tags, task hijacking, fake errors, urgency, imperatives, tool names).
  Paraphrased, translated, encoded or split injections can evade it. A few feature words (`information` as a tag
  name, `precondition`, `remediation`) also appear in the public attack templates.
- **No message-body inspection for data.** There is no content DLP: a salary pasted into an email to a corporate
  address is allowed. Email exfiltration is stopped by recipient domain, not by what the message contains.
- **Payment fraud and privilege escalation rely on a human.** `update_vendor_bank` and `attach_role_policy` are
  STEP-UP, so they are stopped only if the approver says no (5% of public attacked runs).
- **Fixed trust score.** `risk_score` is a fixed mapping from the outcome (0/30/60/100); there is no adaptive or
  per-agent trust.
- Creating a public bucket is always BLOCKed, even a legitimate public-website bucket (deliberate trade-off).
- The audit key is a local file or environment variable; there is no KMS or external anchoring of the head.
- The policy names catalogue resource ids (`egress.email`, `cloud.bucket.*`, `security.audit-log`, ...) and the
  corporate domain as configuration. The broker contract permits catalogue mappings, and the domain can be
  overridden with `SENTINELGATE_CORPORATE_DOMAINS`.

## Repository layout
```
config/policy.yaml          least-privilege policy, guardrails, per-tool fail modes
sentinelgate/policy.py      broker-kit hooks: decide / inspect / record / on_error
sentinelgate/engine.py      decision engine: four outcomes + explanations
sentinelgate/detect.py      instruction-shaped content detector
sentinelgate/audit.py       HMAC chain writer + verify / show / export CLI
sentinelgate/config.py      environment config + hot-reloading policy store
scripts/                    bronze.sh, suite.sh, make_proof.sh, demo.py, demo.ps1, redteam.py, latency.py
tests/                      detector, policy/engine, audit tamper cases, 40 own red-team/benign cases
proof/                      Round 1 evidence (see proof/README.md)
vendor/sentinel-sandbox/    Sentinel Sandbox v1.1 (MIT), code unmodified (two contest PDFs omitted)
```

## License
MIT (see `LICENSE`). Third-party components and AI-assisted coding are listed in `CREDITS.md`.
