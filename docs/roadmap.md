# Roadmap

## Now

1. Keep the 20 skills aligned with the sportsleader-data manifest when datasets change.
2. Add worked examples that start from a manifest URL and a declared decision time.
3. Keep portable input and output shapes stable: charters, fold tables, prediction rows, and model cards.

## Later

A `sports-leader-lab` skill can document the research-lab tools the main [sports-leader MCP connector](https://github.com/WalrusQuant/sports-leader-mcp) has served since [pull request 51](https://github.com/WalrusQuant/sports-leader-mcp/pull/51) (merged 2026-11-27). It should call `data-sources` for files rather than replacing it.

## Quality bar

- A description that distinguishes the skill.
- Explicit inputs and outputs.
- Sports-specific decision rules.
- No dependency on code in this repository.
- Honest reporting of baselines, uncertainty, sample size, and limitations.
