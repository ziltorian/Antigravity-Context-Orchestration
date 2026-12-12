# Antigravity Context Orchestration (ACO)

ACO is a lightweight multi-agent software development workflow for Google Antigravity, adapted from [Codex Context Orchestration (CCO)](https://github.com/ziltorian/Codex-Context-Orchestration).

**Version 0.1 — experimental.** ACO coordinates actual native agents rather than simulating subagents in one conversation. It consists of a skill and seven agent definitions, not a separate Python application or model provider.

## Principles

- Supervisor focuses on product outcomes; coordinator owns implementation waves.
- Delegate coherent packages with explicit write scopes and evidence-based completion.
- Recover context from project documentation and Git; protect concurrent user changes.
- English internal communication, user-language reports.
- Explicit activation, no automatic push, permission bypass or paid-model escalation.

## Installation

Requires a working Antigravity installation with custom agents and skills support. Tested with Antigravity CLI 1.5.30 on Windows 10.

```sh
git clone https://github.com/ziltorian/Antigravity-Context-Orchestration.git
cd Antigravity-Context-Orchestration
```

Copy the skill directory and seven agent definitions to the user-level configuration directory. See [installation instructions](docs/INSTALL.md).

## Usage

```text
/aco-orchestration DEVELOP. Recover project context and continue according to the roadmap and user requirements.
```

```text
/aco-orchestration FIX. Reproduce and fix existing defects. No new features. NO_COMMIT.
```

Headless CLI example from an authorized project directory:

```powershell
$agy = "$env:LOCALAPPDATA\agy\bin\agy.exe"
& $agy -p 'Explicitly activate aco-orchestration in AUDIT mode. Review the project without editing files.' --mode plan --output-format json --print-timeout 90s
```

Use accept-edits only for explicitly authorized edits. Respect permission prompts. The tested Windows 10 client cannot use the sandbox-dependent auto mode.

## Architecture

The main agent is Supervisor. Coordinator delegates implementation and verification. Supervisor may directly call Product QA, Research or Skill Manager for scoped tasks.

| Agent | Responsibility |
| --- | --- |
| aco-coordinator | Package ownership, integration, verification, authorized commits |
| aco-implementer | Implementation and tests |
| aco-verifier | Independent evidence and behavioral checks |
| aco-architect | Architecture and risk review |
| aco-product-qa | User workflow evaluation |
| aco-research | Relevant evidence |
| aco-skill-manager | Authorized skill candidates |

Modes: BUILD, DEVELOP, FIX, E2E, READY, AUDIT, DOCS. Default NO_COMMIT.

## Verification and limits

Authenticated headless invocation, native read-only delegation and nested implementation/verification on disposable files passed. Full builds, shell/test delegation, Git commits, parallel worktrees and other specialist roles remain unverified. Agent instructions are not a security sandbox.

See [features](docs/FEATURES.md) and [roadmap](docs/ROADMAP.md). ACO is independent of Google. License not yet specified by the repository owner.
