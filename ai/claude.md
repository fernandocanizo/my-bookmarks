# Claude

All things Claude. Plugins, configurations, learning resources, tips, whatever.

**API Management for Claude**
- [Claude Console](https://platform.claude.com/)

## Plugins

- [Status line](https://github.com/sirmalloc/ccstatusline)

- [code-review-graph](https://code-review-graph.com/)
  Analyzes the code and builds a connected graph showing relationships that
  helps reduce token usage as far as 10x less.

- [Graphify](https://graphify.net/)
  **Untested**
  Looks like it does the same thing code-review-graph does.

  > Graphify is an open-source skill that helps AI coding assistants understand
  > multi-modal codebases by building a queryable knowledge graph from code,
  > docs, papers and diagrams.

- [LLM Dark Patterns](https://github.com/waitdeadai/llm-dark-patterns)
  **Untested**

  A set of Claude Code hooks that test with Bash or Python or other binary, for
  LLM dark patterns and avoid them.

### Unused

- [WorkTrunk](https://github.com/max-sixty/worktrunk)
  > Worktrunk is a CLI for Git worktree management, designed for parallel AI
  > agent workflows

  After an analysis with Claude Code we concluded this tool doesn't add much to our current workflow.

| Worktrunk feature | Value to me as the agent |
| --- | --- |
| `wt switch -c` (create + cd) | None. `git worktree add -b <branch> <path> <base>` is already one command, and I can't keep a `cd` between calls anyway. |
| Path template | None. Your CodeGraph rule already tells me where to put worktrees. |
| `wt merge`, `wt step commit/squash/push` | Negative. They stage, commit and merge, which Rocky's rules and your auto-mode deny list forbid. |
| `wt list` | Marginal. `git worktree list` plus `git status` gives me the same facts. |
| `wt remove`, `wt step prune` | Marginal. Saves one command. |
| Hooks and `wt step copy-ignored` | The only real gain: a fresh worktree needs `.env` and `pnpm install`. But a two-line rule or a script does the same, as `util/deps-auto.sh` already does. |

The cost side is concrete:
- Rules to patch: three corrections in CLAUDE.md (path, forbidden commands, base branch), in a file that is already 88K.
- Plugin overhead: it adds hooks that run every session and a permission auto-approval hook, on top of superpowers and gentle-ai.
- Second source of truth: worktree placement would live in both the worktrunk config and your CodeGraph rule.

Worktrunk's real audience is the human who runs several agents in parallel. If you start running parallel sessions yourself, install only the shell integration and use wt by hand. That needs no CLAUDE.md change and no plugin.
