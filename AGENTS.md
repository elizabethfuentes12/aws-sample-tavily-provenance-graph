# aws-sample-tavily-provenance-graph

Strands research agent (`strands-agents>=1.65`, Python 3.10+, `uv`) that stores what it reads from Tavily in a Neo4j
graph, using only harness pieces (MemoryManager store + hook). Demo 01 runs locally in a notebook (OpenAI model);
Demo 02 deploys the same Agent to AgentCore Runtime V2 (Bedrock, Tavily via Gateway, graph in AuraDB).

## Commands
Run from the demo folder. Keys (`OPENAI_API_KEY`, `TAVILY_API_KEY` or `TAVILY_KEY`) come from the shell, not `.env`.
```bash
# Demo 01 (tests need a running Neo4j: ./scripts/setup_local_neo4j.sh start, or AuraDB values in .env)
cd 01-local-graph-agent && uv venv && uv pip install -r requirements.txt && cp .env.example .env
uv run pytest
uv run jupyter lab test_local_graph_agent.ipynb      # or: uv run python test_local_graph_agent.py

# Demo 02 offline tests (no AWS, no network); also install Demo 01 requirements: a static test imports strands
cd 02-agentcore-runtime-v2 && uv venv && uv pip install -r requirements.txt -r ../01-local-graph-agent/requirements.txt jupyter
uv run pytest

# Demo 02 deploy (needs AWS credentials and a Neo4j AuraDB; use ONE path)
./build_package.sh                                   # arm64 package, no Docker -> build/ (git-ignored)
./cdk/deploy.sh && uv run python invoke_agent.py --series     # ./cdk/destroy.sh removes it
uv run jupyter lab deploy_with_boto3.ipynb           # or deploy_with_cli.ipynb; cleanup runs only with CONFIRM_DELETE = True

# Regenerate generated files (from repo root, in the Demo 02 venv: needs nbformat)
python scripts/build_local_notebook.py && python scripts/sync_gateway_schema.py
cd 01-local-graph-agent/images && d2 --pad 30 how-the-agent-works.d2 how-the-agent-works.svg && rsvg-convert -w 1600 how-the-agent-works.svg -o how-the-agent-works.png
```

## Gotchas
- Edit notebook cells in `scripts/build_local_notebook.py` / `scripts/build_test_deployed_notebook.py`, never in the
  generated `.ipynb` / `.py`. The local notebook's web-tools cell is the source of truth for the tools; after changing it run
  the two regenerate commands above (`schemas/tavily-openapi.json` is generated). `test_gateway_tools_match_the_local_tools` fails on drift.
- `01-local-graph-agent/web_facts_store.py` and `02-agentcore-runtime-v2/agent/web_facts_store.py` must stay identical,
  and so must the `Agent(...)` wiring in the notebook and `agent/research_agent.py` (`tests/test_static.py`).
- One `build_package.sh` and one `schemas/tavily-openapi.json` serve all three deploy paths; never copy them.
- Pins: `aws-cdk-lib==2.273.0` is the first with Runtime `platform_version` that still emits cloud-assembly schema 54
  (CDK CLI 2.1126.0 reads it; 2.274.0+ need CDK CLI >= 2.1148.2). `boto3>=1.43.95` is the first with `platformVersion`
  in `CreateAgentRuntime`. `aws-opentelemetry-distro>=0.18.0` sends spans to the agent's own log group.
- Runtime V2: model, driver and store are built at startup, then `app.run()` at module level; the Gateway `MCPClient` and the
  `Agent` are built per request. `entryPoint` is `["opentelemetry-instrument", "research_agent.py"]` on every deploy path
  (guarded by a test). `research_agent.py` keeps one Agent per runtime session in the module global `session_agent`.
- Gateway turns each `operationId` + `description` into a tool named `tavily___search_web` / `tavily___read_web_page`
  (filter `^tavily___`). The Gateway trust condition uses `gateway/<name>-*` because the ID is `<name>-<suffix>`.
  Runtime names allow only letters, digits and `_`.
- The local tools are `@tool` functions on Tavily's API, not Tavily's remote MCP: its descriptions can't be changed and
  steered the model to search too often.
- Not `neo4j-agent-memory`'s store: its extraction supports only OpenAI/Anthropic, so it can't run on Bedrock.
- `WebFactsGraph.add()` drops facts whose URL no web tool returned and facts whose subject/object is a number; dropped
  facts stay in `WebFactsGraph.dropped` with the reason. Restart the notebook kernel after pulling store changes.
- Graph labels are `WebFact` / `WebEntity` / `WebSource` and `clear()` deletes only those, because AuraDB may be shared
  with other graphs (`Entity`/`Fact`).
- AuraDB on macOS: set `SSL_CERT_FILE` to `certifi.where()` before connecting. Never use `neo4j+ssc` or disable verification.
- The Demo 02 CLI-notebook test needs AWS CLI v2 >= 2.36.46 (first with `--platform-version`) with `groff` or `mandoc` installed.
- CDK secrets `tavily-graph-agent/tavily-api-key` and `tavily-graph-agent/neo4j-aura` are created by `cdk/deploy.sh`,
  outside CDK; after rotating the AuraDB password update the second one. Notebook paths create their own secret and an
  AgentCore Identity credential provider instead.
- Demo 02 `.env` holds `AWS_REGION` and `AGENT_RUNTIME_ARN` (written by `cdk/deploy.sh`). `load_dotenv()` never overrides the shell.
- Observability needs `logs:PutResourcePolicy` on `/aws/bedrock-agentcore/runtimes/*` in the CDK role.
- Tool metrics accumulate over a session's Agent; use `tools_this_turn()` for per-turn tool use.

## Conventions
- Build the harness, not Python around the LLM: the notebook shows `Agent(...)` and calls it directly. No `build_agent()`
  helpers, loops or counters around agent calls, no hand-seeded facts.
- Tool and store descriptions say what, when, when not, parameters, result and limits, and never name the backend
  (a test bans Neo4j/graph/Tavily words there). The system prompt holds only the role, the no-own-knowledge + cite-URL rule and the length.
- Notebooks print no account IDs (`mask()`), take secrets only from env vars, pass them to the CLI through mode-600 files.
- No credential values in the repo, not even fake ones: tests read `TAVILY_API_KEY` / `NEO4J_*` from the environment or
  generate random ones (`offline_credentials()`); `.env.example` has empty values.
- Notebook S3 buckets block public access and deny non-TLS requests (`aws:SecureTransport`); offline tests assert it.
- Prefer Strands docs (strandsagents.com) and official AWS docs over blogs.

## Boundaries
- Always: run `uv run pytest` in the demo you changed; keep the two `web_facts_store.py` copies identical.
- Ask first: changing a pinned version, an IAM policy, or the deploy scripts; running any deploy or `destroy`.
- Never: commit `.env`, keys, account IDs or ARNs; edit generated notebooks/schema by hand; use Docker for the package build.
