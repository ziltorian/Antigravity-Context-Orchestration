# Windows installation

Inspect the source before installing. Sign in through the normal Antigravity UI. From the cloned repository, run these PowerShell commands. They refuse to overwrite existing ACO files.

```powershell
$ErrorActionPreference = 'Stop'
$root = Join-Path $env:USERPROFILE '.gemini\config'
$paths = @(
    'skills\aco-orchestration\SKILL.md',
    'agents\aco-coordinator.md',
    'agents\aco-implementer.md',
    'agents\aco-verifier.md',
    'agents\aco-architect.md',
    'agents\aco-product-qa.md',
    'agents\aco-research.md',
    'agents\aco-skill-manager.md'
)
foreach ($rel in $paths) {
    if (-not (Test-Path -LiteralPath $rel -PathType Leaf)) {
        throw "Missing source: $rel"
    }
    if (Test-Path -LiteralPath (Join-Path $root $rel)) {
        throw "Existing configuration: $rel. Review and back up before updating."
    }
}
foreach ($rel in $paths) {
    $dest = Join-Path $root $rel
    New-Item -ItemType Directory -Force (Split-Path $dest) | Out-Null
    Copy-Item -LiteralPath $rel -Destination $dest
}
```

Start a new conversation and explicitly request ACO AUDIT on a disposable workspace. Check actual native agent calls and compare their result to the source files.

To uninstall, remove only these eight ACO files after confirming ownership. Preserve other skills, agents and settings. Updates require reviewing differences and preserving intentional edits.

Other platforms: locate the current client's user-level configuration directory using official documentation. Runtime and installation outside the tested Windows setup remain unverified.
