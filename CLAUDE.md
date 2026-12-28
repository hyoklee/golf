# golf

LLM wiki for the MultiSenseGolf dataset. Read [wiki/index.md](wiki/index.md)
first, and follow the schema in [wiki/CLAUDE.md](wiki/CLAUDE.md) when changing
anything. The pattern is described in [llm-wiki.md](llm-wiki.md).

- `doc/` holds the task prompts and dated reports. Treat them as raw sources:
  put corrections in `wiki/`, not in the reports.
- Keep bulk data, runtime state and agent workspaces off `/home`. The packing
  task ([wiki/concept-single-file-packing.md](wiki/concept-single-file-packing.md))
  uses `/flare/IOWarp/hyoklee/ergo_golf/`.
- Use conventional commit messages.
