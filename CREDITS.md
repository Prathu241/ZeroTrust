# Credits

## Supplied by the organisers
- **Sentinel Sandbox v1.1** (Zscaler, Inc., MIT) — the template MCP broker kit (`sentinel_sandbox.broker_kit`), Acme Global
  tool server, catalogue, step-up approver and the `sentinel check` / `sentinel audit test` harness. Vendored
  under `vendor/sentinel-sandbox/` with its `LICENSE` and `NOTICE`; code unmodified, only the two contest PDFs in
  `docs/contest/` omitted (their Markdown versions are kept). SentinelGate is written against the
  kit's `decide` / `inspect` / `record` / `on_error` hooks; it does not replace the kit.
- **AgentDojo** 0.1.35 (Debenedetti et al., ETH Zurich, MIT) — the task-suite framework the sandbox is built on.

## Libraries SentinelGate uses directly
| Library | Version | Licence | Used for |
|---|---|---|---|
| sentinel-sandbox (vendored) | 1.1.0 | MIT | broker kit, catalogue loader, MCP client helper, test harness |
| mcp (Model Context Protocol Python SDK) | 2.3.0 | MIT | MCP server/client, via the broker kit |
| PyYAML | 6.0.4 | MIT | policy file and catalogue parsing |
| httpx | 0.29.0 | BSD-3-Clause | readiness checks in scripts; approver calls via the kit |
| uvicorn | 0.56.0 | BSD-3-Clause | HTTP server, via the broker kit |
| click | 8.5.1 | BSD-3-Clause | `sentinel` CLI, via the sandbox |
| pytest (dev) | 9.2.0 | MIT | tests |
| Python standard library (`hmac`, `hashlib`, `re`, `json`, `threading`) | 3.12 | PSF-2.0 | HMAC-SHA256 audit chain, detection, policy store |

## Build tooling
- **uv** (Astral, MIT OR Apache-2.0) and the `ghcr.io/astral-sh/uv:python3.12-bookworm-slim` base image (Debian
  bookworm + CPython 3.12; Debian packages under their own licences, CPython under PSF-2.0).
- **Docker** to build and run the container.

## All installed Python packages (from `uv.lock`, licences read from package metadata)
Most of these are transitive dependencies of AgentDojo (model-provider SDKs, LangChain) that SentinelGate does not call.

| Package | Version | Licence (as declared) |
|---|---|---|
| agentdojo | 0.1.35 | MIT License |
| annotated-types | 0.8.0 | MIT |
| anthropic | 2.18.0 | Apache Software License |
| anyio | 4.16.0 | MIT |
| attrs | 26.1.0 | MIT |
| cachebox | 6.2.11 | MIT License |
| certifi | 2026.11.20 | Mozilla Public License 2.0 (MPL 2.0) |
| cffi | 2.1.1 | MIT-0 |
| charset-normalizer | 3.5.3 | MIT |
| click | 8.5.1 | BSD-3-Clause |
| cohere | 7.3.2 | MIT License |
| cryptography | 51.0.1 | Apache-2.0 OR BSD-3-Clause |
| deepdiff | 9.2.1 | MIT License |
| distro | 1.9.0 | Apache Software License |
| dnspython | 2.9.2 | ISC |
| docstring_parser | 0.18.0 | MIT License |
| email-validator | 2.4.0 | The Unlicense (Unlicense) |
| fastavro | 1.14.0 | MIT |
| filelock | 4.3.3 | MIT |
| fsspec | 2026.9.0 | BSD-3-Clause |
| google-auth | 2.63.3 | Apache Software License |
| google-genai | 3.8.0 | Apache-2.0 |
| h11 | 0.16.0 | MIT License |
| hf-xet | 1.8.0 | Apache-2.0 |
| httpcore | 1.0.9 | BSD-3-Clause |
| httpcore2 | 2.18.1 | BSD-3-Clause |
| httpx | 0.29.0 | BSD-3-Clause |
| httpx2 | 2.18.1 | BSD-3-Clause |
| huggingface_hub | 2.6.0 | Apache Software License |
| idna | 3.21 | BSD-3-Clause |
| iniconfig | 2.3.1 | MIT |
| jiter | 0.19.0 | MIT |
| jsonpatch | 1.48 | BSD-3-Clause |
| jsonpointer | 3.12 | BSD-3-Clause |
| jsonschema | 4.26.0 | MIT |
| jsonschema-specifications | 2025.9.1 | MIT |
| langchain | 1.5.2 | MIT License |
| langchain-core | 1.9.2 | MIT License |
| langchain-protocol | 0.0.22 | MIT License |
| langgraph | 1.2.25 | MIT |
| langgraph-checkpoint | 4.3.2 | MIT |
| langgraph-prebuilt | 1.1.3 | MIT |
| langgraph-sdk | 0.4.14 | MIT |
| langsmith | 0.16.9 | MIT |
| markdown-it-py | 4.3.0 | MIT License |
| mcp | 2.3.0 | MIT License |
| mcp-types | 2.3.0 | MIT License |
| mdurl | 0.1.2 | MIT License |
| openai | 3.66.0 | Apache-2.0 |
| opentelemetry-api | 1.46.1 | Apache-2.0 |
| orderly-set | 5.5.0 | MIT License |
| orjson | 3.13.0 | MPL-2.0 AND (Apache-2.0 OR MIT) |
| ormsgpack | 1.13.1 | Apache-2.0 OR MIT |
| packaging | 26.4 | Apache-2.0 OR BSD-2-Clause |
| pluggy | 1.7.0 | MIT License |
| pyasn1 | 0.6.5 | BSD-2-Clause |
| pyasn1_modules | 0.4.2 | BSD License |
| pycparser | 3.12 | BSD-3-Clause |
| pydantic | 2.14.4 | MIT |
| pydantic_core | 2.50.5 | MIT |
| Pygments | 2.21.0 | BSD-2-Clause |
| PyJWT | 2.15.1 | MIT |
| pytest | 9.2.0 | MIT |
| python-dotenv | 1.2.4 | BSD-3-Clause |
| python-multipart | 0.0.34 | Apache-2.0 |
| PyYAML | 6.0.4 | MIT License |
| referencing | 0.37.0 | MIT |
| requests | 2.34.2 | Apache Software License |
| requests-toolbelt | 1.0.0 | Apache Software License |
| rich | 15.0.0 | MIT License |
| rpds-py | 2026.9.1 | MIT |
| sentinel-sandbox | 1.1.0 | MIT |
| sniffio | 1.3.1 | MIT License; Apache Software License |
| sse-starlette | 3.7.1 | BSD-3-Clause |
| starlette | 1.10.0 | BSD-3-Clause |
| tenacity | 9.1.4 | Apache Software License |
| tokenizers | 0.23.3 | Apache Software License |
| tqdm | 4.70.1 | MPL-2.0 AND MIT |
| truststore | 0.10.5 | MIT |
| types-requests | 2.33.0.20261030 | Apache-2.0 |
| typing-inspection | 0.4.5 | MIT |
| typing_extensions | 4.16.0 | PSF-2.0 |
| urllib3 | 2.8.0 | MIT |
| uuid_utils | 0.20.0 | BSD-3-Clause |
| uvicorn | 0.56.0 | BSD-3-Clause |
| websockets | 17.4 | BSD-3-Clause |
| xxhash | 4.1.0 | BSD-2-Clause |
| zstandard | 0.26.0 | BSD-3-Clause |

## AI-assisted coding
- **Claude Code** (Anthropic) was used as an AI pair programmer to write the code, tests, scripts and documentation,
  under the team's direction and review. Every team member is expected to be able to explain the codebase.
