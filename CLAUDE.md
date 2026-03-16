# AI Backend-UI Sync Agent

## Project Overview

An agentic system that automatically generates Spring Boot backend code changes when a UI (React/Angular) Pull Request is raised. It reads the UI PR diff, analyzes the changes, and raises a corresponding backend PR with generated/modified Entity, DTO, Controller, Service, and Repository classes.

## Architecture

```
GitHub UI PR (webhook) → FastAPI Server → LangGraph Pipeline → Backend PR
```

### LangGraph Pipeline Nodes

1. **fetch_pr_diff** — Fetches PR diff and changed files via GitHub API (PyGithub)
2. **analyze_ui_changes** — LLM analyzes UI diff + ui-metadata.json to produce structured change analysis
3. **parse_backend_metadata** — Runs JavaParser CLI tool to extract backend-metadata.json (entities, DTOs, controllers, services, repositories with full field/annotation/relationship detail)
4. **generate_backend_code** — LLM generates Spring Boot code using change analysis + backend metadata
5. **validate_code** — Compiles generated code (mvn/gradle). On failure, retries up to 3 times by looping back to generate_backend_code with error context
6. **raise_backend_pr** — Creates branch, commits files, opens PR on backend repo linked to the UI PR

### Metadata-Driven Approach (No RAG)

We do NOT use vector search/RAG for backend code understanding. Instead:
- **Backend**: JavaParser (Java CLI tool) extracts exact metadata — entities, fields, JPA annotations, relationships, endpoints, service methods — into `backend-metadata.json`
- **UI**: TypeScript AST / regex parsing extracts API calls, form fields, routes into `ui-metadata.json`
- The LLM receives **exact structured facts**, not approximate semantic search results

## Tech Stack

- **Python 3.11+**
- **LangGraph** — Agent orchestration with stateful graph, conditional edges (retry loop)
- **LangChain** — LLM calls, structured output parsing, prompt templates
- **FastAPI** — Webhook receiver for GitHub PR events
- **PyGithub** — GitHub API interaction (read PRs, create branches, raise PRs)
- **JavaParser** — Java CLI tool for backend metadata extraction (called via subprocess)
- **Pydantic** — State schema, metadata models, config validation

## Project Structure

```
ai-backend-ui-sync/
├── app/
│   ├── main.py                  # FastAPI webhook entry point
│   ├── config.py                # Pydantic settings (repo URLs, tokens, LLM config)
│   ├── graph/
│   │   ├── state.py             # LangGraph state schema
│   │   ├── graph.py             # Graph definition, node wiring, conditional edges
│   │   └── nodes/
│   │       ├── fetch_pr.py      # Node: fetch UI PR diff
│   │       ├── analyze_ui.py    # Node: LLM analysis of UI changes
│   │       ├── fetch_backend.py # Node: run JavaParser, load metadata
│   │       ├── generate_code.py # Node: LLM backend code generation
│   │       ├── validate.py      # Node: compile check, retry routing
│   │       └── raise_pr.py      # Node: create backend PR
│   ├── metadata/
│   │   ├── java_parser.py       # Invoke JavaParser CLI, parse output
│   │   ├── ui_parser.py         # Parse React/Angular source for API calls, forms
│   │   └── schemas.py           # Pydantic models for metadata JSON structures
│   ├── prompts/
│   │   ├── analyze_ui.txt       # System prompt for UI change analysis
│   │   ├── generate_backend.txt # System prompt for backend code generation
│   │   └── few_shot_examples.json # Curated UI-diff → backend-change examples
│   └── github/
│       ├── client.py            # GitHub API wrapper (PR reads, branch creation, PR creation)
│       └── diff_parser.py       # Parse unified diff format into structured changes
├── javaparser-cli/              # Standalone Java project
│   ├── src/main/java/...        # JavaParser tool that outputs backend-metadata.json
│   └── pom.xml
├── tests/
│   ├── test_nodes/              # Unit tests per graph node
│   ├── test_metadata/           # Tests for parser output correctness
│   ├── test_graph.py            # Integration test for full pipeline
│   └── fixtures/                # Sample diffs, metadata JSONs, expected outputs
├── requirements.txt
├── Dockerfile
└── README.md
```

## Coding Conventions

- All LLM calls must use **LangChain's `with_structured_output()`** to enforce JSON schema on responses
- Graph nodes are **pure functions**: `(State) -> dict` returning state updates
- All GitHub API calls go through `app/github/client.py` — never call PyGithub directly in nodes
- Prompts live in `app/prompts/` as separate files — never hardcode prompt text in Python
- Config via **pydantic-settings** with env vars: `GITHUB_TOKEN`, `UI_REPO`, `BACKEND_REPO`, `LLM_MODEL`, `LLM_API_KEY`
- Use **subprocess.run()** with timeout for JavaParser CLI invocation — never shell=True

## Key Metadata Schemas

### backend-metadata.json

Contains: entities (fields, JPA annotations, relationships, table names), DTOs (fields, validation annotations), controllers (base path, endpoints with method/path/request body/response type), services (injected repos, method signatures), repositories (entity, custom queries). All entries include `filePath` for code generation targeting.

### ui-metadata.json

Contains: apiCalls (method, url, payload shape, response shape, source file), forms (name, fields, submission target, source file), routes (path, component, source file).

## LangGraph State

```
ui_pr_number: int
ui_pr_diff: str
ui_changed_files: list[FileContent]
change_analysis: StructuredAnalysis   # output of analyze_ui node
backend_metadata: BackendMetadata     # output of JavaParser
generated_files: list[GeneratedFile]  # output of generate_code node
build_result: bool
retry_count: int                      # max 3
backend_pr_url: str | None
error: str | None
```

## Graph Edges

```
fetch_pr_diff → analyze_ui_changes → parse_backend_metadata → generate_backend_code → validate_code
validate_code:
  - pass → raise_backend_pr → END
  - fail AND retry_count < 3 → generate_backend_code
  - fail AND retry_count >= 3 → notify_failure → END
```

## Testing

- Run tests: `pytest tests/ -v`
- Run single node test: `pytest tests/test_nodes/test_analyze_ui.py -v`
- Integration test uses recorded fixtures (sample diffs + expected outputs), not live GitHub/LLM calls
- Mock LLM responses in unit tests using LangChain's `FakeListLLM`
- Mock GitHub API using `unittest.mock.patch` on `app/github/client.py`

## Build & Run

```bash
# Install Python deps
pip install -r requirements.txt

# Build JavaParser CLI
cd javaparser-cli && mvn package -q && cd ..

# Run webhook server
uvicorn app.main:app --host 0.0.0.0 --port 8000

# Docker
docker build -t ai-backend-ui-sync .
docker run -p 8000:8000 --env-file .env ai-backend-ui-sync
```

## Important Notes

- The JavaParser CLI JAR must be built and accessible at `javaparser-cli/target/javaparser-cli.jar` before running the agent
- Never store `GITHUB_TOKEN` or `LLM_API_KEY` in code — use env vars or `.env` file (`.env` is gitignored)
- Few-shot examples in `prompts/few_shot_examples.json` are critical for code generation quality — update them as the backend codebase evolves
- The validate node runs actual Maven/Gradle compilation — ensure the backend project's build toolchain is available in the runtime environment
- Backend PRs are created on branch pattern `auto/ui-sync/<ui-pr-number>` and always link back to the originating UI PR
