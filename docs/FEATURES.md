# Features — v0.1

| Capability | Status | Evidence |
| --- | --- | --- |
| Global skill and seven custom role definitions | AVAILABLE | Installed and loaded on Antigravity CLI 1.5.30 |
| Authenticated headless execution | AVAILABLE | Actual JSON response, SUCCESS and exit 0 |
| Native independent verifier | AVAILABLE | Read-only fixture returned exact value; input unchanged |
| Nested coordinator delegation | AVAILABLE | Supervisor → coordinator → verifier, native calls and matching fixture |
| Nested file implementation and verification | AVAILABLE | accept-edits, one disposable wave, output matched input, exit 0 |
| Development modes and document ownership | PARTIAL | Instructions implemented; complete product lifecycle not tested |
| Architect, Product QA, Research, Skill Manager | UNVERIFIED | Definitions included; individual execution not verified |
| Parallel worktrees, shell/test delegation, Git commits | UNVERIFIED | NOT RUN |
| Permission enforcement | PARTIAL | Normal approval behavior retained; instructions are not a sandbox |

Tested on Windows 10 using Antigravity CLI 1.5.30. An initial coordinator configuration used an unavailable tool; corrected tool lists passed nested read-only and write smoke tests. Windows 10 did not support sandbox-dependent auto mode; plan and accept-edits were used instead.
