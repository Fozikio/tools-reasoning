# @fozikio/tools-reasoning

> **This repository is archived.** These tools have been part of [cortex-engine](https://github.com/Fozikio/cortex-engine) since 1.0.0, and that project is a retired experiment too. Nothing here is maintained.


> **Built into cortex-engine v1.0.0+**
> These tools are now included in [`@fozikio/cortex-engine`](https://github.com/Fozikio/cortex-engine) core — no separate install needed. This package remains available for use with cortex-engine **v0.x only**. If you're on v1.0.0+, just install `@fozikio/cortex-engine`.


Cognitive reasoning plugin for cortex-engine. Higher-order thinking tools for abstraction, contradiction detection, signal surfacing, prospective memory, and explained retrieval.

## Install

```
npm install @fozikio/tools-reasoning
```

## Tools

| Tool | Description |
|------|-------------|
| `abstract` | Propose a higher-level concept that subsumes 2-10 memories using LLM reasoning |
| `contradict` | Record a contradiction between an observation and an existing belief or memory |
| `surface` | List unresolved cognitive signals -- contradictions, tensions, and gaps |
| `intention` | Set prospective memory reminders that surface when a trigger condition occurs |
| `notice` | Fast-path observation recording without embedding (embedded in next batch job) |
| `resolve` | Mark a cognitive signal as resolved with an optional note |
| `query_explain` | Semantic search over memory with LLM-generated relevance explanations |

## Usage

List the package under `plugins` in your cortex config (`.fozikio/agent.yaml`, or `.fozikio/config.yaml` if you have no `agent.yaml`). The engine imports it and registers its tools:

```yaml
cortex:
  store: sqlite
  plugins:
    - "@fozikio/tools-reasoning"
```

## Documentation

- **[Wiki](https://github.com/Fozikio/cortex-engine/wiki)** â€” Guides, architecture, and full tool reference
- **[Plugin Authoring](https://github.com/Fozikio/cortex-engine/wiki/Plugin-Authoring)** â€” Build your own plugins
- **[Contributing](https://github.com/Fozikio/.github/blob/main/CONTRIBUTING.md)** â€” How to contribute

## License

MIT
