# PaperBanana Skill for Claude Code

A Claude Code skill that wraps the [paperbanana](https://github.com/llmsresearch/paperbanana) CLI for generating publication-quality academic diagrams and statistical plots.

## Why a skill instead of MCP?

The paperbanana MCP server only exposes 3 basic tools with limited parameters. The CLI skill provides:

- Full access to all CLI flags (iterations, model/provider selection, config files)
- **Iterative refinement with user feedback** — the skill orchestrates feedback loops by reading previous run artifacts and injecting user corrections into new runs
- Integration with `pueue` for background execution of long-running generation tasks
- Direct access to intermediate outputs (per-iteration images, critic suggestions, descriptions)

## Prerequisites

Install paperbanana:

```bash
pip install paperbanana
# or
uv tool install paperbanana
```

## Installation

Copy `SKILL.md` into your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/paperbanana
cp SKILL.md ~/.claude/skills/paperbanana/SKILL.md
```

## Configuration

Create the env file with your API keys:

```bash
mkdir -p ~/.config/paperbanana
cat > ~/.config/paperbanana/env << 'EOF'
export GOOGLE_API_KEY="your-google-api-key"
export VLM_MODEL="gemini-3-flash-preview"
EOF
```

Or run the interactive setup wizard:

```bash
paperbanana setup
```

## Usage

In Claude Code, use the `/paperbanana` command or just ask naturally:

- "Generate a methodology diagram from method.txt"
- "Create a bar chart from results.csv"
- "Evaluate my diagram against the reference"
- **"Make the arrows thicker and change the encoder block to blue"** (iterative refinement)

## Available Commands

| Command | Description |
|---------|-------------|
| `generate` | Create methodology diagrams from text/PDF |
| `plot` | Generate statistical plots from CSV/JSON data |
| `evaluate` | Compare generated vs reference diagrams (VLM-as-a-Judge) |

## Iterative Refinement

The key advantage over MCP: the skill can read previous run artifacts (`planning.json`, `iter_N/details.json`) and incorporate your feedback into a new generation run. This enables a conversational workflow:

1. Generate initial diagram
2. Review and give feedback ("make X bigger", "change color of Y")
3. Skill reads previous run context + your feedback → re-generates
4. Repeat until satisfied

## Removing the MCP server (optional)

If you were previously using paperbanana as an MCP server, remove it from `~/.claude.json` under the `mcpServers` key.

## License

MIT
