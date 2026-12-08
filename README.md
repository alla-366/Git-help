# Git-help

A practical Persian reference for learning Git, its internal model, commands, collaboration workflows, and troubleshooting.

## Project structure

```text
Git-help/
├── README.md
├── 00-concepts/
├── 01-getting-started/
├── 02-basic-operations/
├── 03-branching-merging/
├── 04-remote-collaboration/
├── 05-history-management/
├── 06-tags-releases/
├── 07-stash-worktree/
├── 08-file-management/
├── 09-inspection-debugging/
├── 10-advanced-features/
├── 11-internals/
├── 12-workflows/
└── 13-troubleshooting/
```

## Learning and documentation principles

- Keep conceptual explanations separate from command references.
- Document each command in its own `.help` file.
- Explain command syntax, commonly used options, practical examples, and important notes.
- Use practical scenarios and inspect repository state before risky operations.
- Clearly identify destructive operations and explain safe recovery practices.
- Keep documentation focused; do not add unrelated topics without a deliberate scope decision.

## Sections

| Directory | Scope |
|---|---|
| `00-concepts` | Git fundamentals and mental models |
| `01-getting-started` | Repository initialization, cloning, and configuration |
| `02-basic-operations` | Daily status, staging, commits, and inspection |
| `03-branching-merging` | Branch creation, switching, and merging |
| `04-remote-collaboration` | Remotes, fetch, pull, push, and tracking |
| `05-history-management` | Reset, restore, revert, rebase, and reflog |
| `06-tags-releases` | Tags and version identification |
| `07-stash-worktree` | Temporary changes and multiple working trees |
| `08-file-management` | Git-aware file operations and cleanup |
| `09-inspection-debugging` | Blame, grep, and bisect |
| `10-advanced-features` | Hooks, submodules, sparse checkout, archive, and bundle |
| `11-internals` | Git objects and object storage |
| `12-workflows` | Individual and team development workflows |
| `13-troubleshooting` | Diagnosing and recovering from common problems |

Documentation language: Persian. Command names, flags, paths, and Git terminology remain in their original form where appropriate.
