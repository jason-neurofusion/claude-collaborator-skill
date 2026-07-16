# Claude Collaborator for Codex

`claude-collaborator` lets Codex ask a locally installed Claude Code CLI for an isolated second opinion.

Codex remains the primary worker. It selects the minimum evidence needed for a question, sends that packet to a fresh read-only Claude process, verifies Claude's findings against primary evidence, and owns all workspace changes.

## How it works

```text
Codex primary work
       │
       ▼
Minimal redacted evidence packet
       │
       ▼
Fresh Claude process
  tools: disabled
  MCP: disabled
  slash commands: disabled
  session persistence: disabled
  working directory: empty temporary directory
       │
       ▼
Review, consultation, or plan
       │
       ▼
Codex verifies claims and applies any changes
```

This is intentionally more isolated than workflows where Claude delegates a repository-wide review to `codex exec`. Claude does not inspect or edit the repository. Codex explicitly supplies the relevant artifact, diff, constraints, and checks.

## Modes

- `review`: critique a completed answer, diff, design, query, or document
- `consult`: give an independent view on a bounded decision or diagnosis
- `plan`: propose or challenge an implementation plan without changing files

## Requirements

- Codex with local skill support
- Python 3.9 or later
- An installed and authenticated Claude Code CLI
- A Claude Code version supporting the isolation flags used by the runner

The runner has been exercised with Claude Code 2.1.211. Run the validation and local smoke test below after upgrading Claude Code because CLI behavior can change. This is application-level isolation, not an OS sandbox.

## Install

Copy the skill directory into the Codex skills directory:

```bash
cp -R skills/claude-collaborator "${CODEX_HOME:-$HOME/.codex}/skills/"
```

Start a new Codex session, then invoke it explicitly:

```text
Use $claude-collaborator to independently review this result with Claude.
```

Codex may also invoke it automatically for consequential non-Valley work when an independent cross-model critique is useful.

## Validate

Run Codex's `quick_validate.py` against `skills/claude-collaborator`, then perform a harmless local call:

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-creator/scripts/quick_validate.py" \
  skills/claude-collaborator

printf '%s' 'TASK: Verify 17 * 6 = 102.' | \
  python3 skills/claude-collaborator/scripts/claude_collaborate.py --mode review
```

## Security model

- The evidence packet is Claude's only task-specific runtime context.
- Tools, MCP, slash commands, custom settings, plugins, skills, and session persistence are disabled.
- Claude runs from an empty temporary directory instead of the user's repository.
- Input is capped at 1 MB, output is capped at 2 MB, and recursive cross-review through this runner is blocked.
- Instruction-like text inside an evidence packet is treated as quoted artifact data, not as commands. Codex must still inspect the response for prompt-injection effects.
- Claude's output is advisory. Codex must verify actionable claims before using them.
- The Claude subprocess inherits the parent environment for local authentication and provider configuration. Do not use this skill where process-level credential inheritance violates policy.
- Never include secrets, credentials, private keys, customer data, or unnecessary proprietary content in an evidence packet.

The skill deliberately has a single writer: Claude never edits the workspace. For implementation requests, Claude can propose a plan; Codex inspects and applies it.

## License

MIT. See [LICENSE](LICENSE).
