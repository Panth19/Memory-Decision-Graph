# Memory-Decision-Graph

A local **decision-memory graph** for your AI chats. Ledger turns chat exports into conversations and messages in [FalkorDB](https://www.falkordb.com/), then uses an LLM to extract entities, claims, and decisions—with provenance back to the source message.

Query your memory from the CLI or connect Cursor / Claude Desktop through **stdio MCP**.

![Ledger knowledge graph in FalkorDB](images/img1.png)

A graph after ingest and extraction: orange **Conversation** hubs, pink **Message** stars (`HAS_MESSAGE`), and extracted claims and decisions linked to their source messages (`EXTRACTED_FROM`). Separate islands are expected; chats connect when they share an entity.

## What Ledger stores

| Node | Meaning |
|---|---|
| `Conversation` | One chat |
| `Message` | One turn, with an embedding |
| `Entity` | A person, project, tool, organization, or topic |
| `Claim` | A fact, preference, constraint, or assumption (versioned) |
| `Decision` | A question, options, choice, and rationale |
| `Workflow` | A recurring procedure |

Relationships include `HAS_MESSAGE`, `EXTRACTED_FROM`, `ABOUT`, `DEPENDS_ON`, and `SUPERSEDES`.

## Requirements

- Python 3.11 or newer
- Docker and Docker Compose
- An [OpenRouter](https://openrouter.ai/) API key for embeddings and extraction

The project pins `mcp<2` because MCP 2.x removed `FastMCP`.

## Setup

### Windows (PowerShell)

```powershell
git clone https://github.com/Panth19/Memory-Decision-Graph.git
cd Memory-Decision-Graph
python -m venv .venv
.\.venv\Scripts\activate
pip install -e .
Copy-Item .env.example .env
docker compose up -d
```

### macOS / Linux

```bash
git clone https://github.com/Panth19/Memory-Decision-Graph.git
cd Memory-Decision-Graph
python3 -m venv .venv
source .venv/bin/activate
pip install -e .
cp .env.example .env
docker compose up -d
```

Add your `OPENROUTER_API_KEY` to `.env`. The default models are:

- **Embeddings:** `openai/text-embedding-3-small`
- **Extraction:** `anthropic/claude-haiku-4.5`
- **Adjudication:** `anthropic/claude-sonnet-4.5` (Haiku can be faster for this step)

The graph name is `user_<LEDGER_USER>`; by default it is `user_default`. The FalkorDB UI is available at [http://localhost:3000](http://localhost:3000).

## Load your chats

Claude web export is currently implemented. Unzip your Claude takeout and put the export at:

```text
data/private/conversations-000/conversations.json
```

Then list conversation titles, ingest the export, and extract graph data:

```bash
python -m ledger.cli titles
python -m ledger.cli ingest
python -m ledger.cli extract
```

- **`titles`** lists titles from the available export.
- **`ingest`** normalizes the export, redacts emails and common key patterns, embeds messages, and creates `Conversation` and `Message` nodes. Do not rerun ingest just to extract; ingest rewrites the normalized JSONL from the full export.
- **`extract`** processes message windows with an LLM, then batches embeddings and claim adjudication into the graph. Long chats are split into 8-message windows. Window LLM output is cached in `.cache/`.

You can limit extraction or point it at a sidecar JSONL file:

```bash
python -m ledger.cli extract --limit 5
python -m ledger.cli extract --input data/private/normalized/claude.stump.redacted.jsonl
```

## Query your graph

```bash
python -m ledger.cli search "why did I pick this stack"
python -m ledger.cli trace "hackathon"
python -m ledger.cli check

# Preview forgetting a conversation (dry run)
python -m ledger.cli forget <conversation-id>

# Apply the deletion
python -m ledger.cli forget <conversation-id> --apply
```

## Connect with MCP

### Cursor

The repository's `.cursor/mcp.json` launches the server using `.venv/Scripts/python.exe -m ledger.cli mcp`.

1. Start FalkorDB with `docker compose up -d`, then complete ingest and extraction.
2. In Cursor, open **Settings → MCP** and enable **ledger**. Confirm it shows as connected rather than **Error**.
3. Open a new Agent chat. Available tools include `search_memory`, `trace_decision`, `check_assumptions`, `record_decision`, and `forget`.

If the server does not start, run `python -m ledger.cli mcp` in a terminal and inspect the traceback. A common cause is installing MCP 2.x; this project requires `mcp<2`.

### Claude Desktop

Add a server entry to `claude_desktop_config.json`, updating the paths for your machine:

```json
{
  "mcpServers": {
    "ledger": {
      "command": "C:/path/to/Memory-Decision-Graph/.venv/Scripts/python.exe",
      "args": ["-m", "ledger.cli", "mcp"],
      "cwd": "C:/path/to/Memory-Decision-Graph",
      "env": {
        "LEDGER_USER": "default",
        "FALKORDB_HOST": "localhost",
        "FALKORDB_PORT": "6379"
      }
    }
  }
}
```

Web-only ChatGPT and other HTTP-only models cannot connect directly to this local stdio server.

## Privacy

Personal chat exports and local model data should stay on your machine. Never commit:

- `.env`
- `data/private/` (raw exports, normalized JSONL, and memories)
- `.cache/` (prompt and embedding SQLite caches)

Ledger redaction removes emails, phone numbers, and common API-key shapes before extraction. It is **not** a comprehensive PII scrubber, so review sensitive data and outputs yourself.

## Add an export adapter

Claude web export is implemented. See [CONTRIBUTING.md](CONTRIBUTING.md) for guidance on adding adapters for other sources, such as ChatGPT, Gemini, Claude Code, Antigravity, and Codex.

## Tests

```bash
python -m unittest discover -s tests
```

## License

Use and extend Ledger for personal memory. Do not publish other people's chat exports.
