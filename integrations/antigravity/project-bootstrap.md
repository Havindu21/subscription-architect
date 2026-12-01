# Project skill bootstrap for a new developer

Portal prompt generators should provide a concise installation/read handoff plus versioned application/catalog facts, followed by the application's requirements. Keep discovery, options, proposal, implementation and testing procedures in the skill rather than copying them into the prompt. The fuller manual bootstrap below covers installation and recovery only. A repository URL alone does not install or activate a skill. This block asks the coding agent to perform installation using its terminal and file tools; it is not an Antigravity plugin or automatic installer.

## Instructions to include at the start of the handoff

```text
First make the subscription-architect skill available in this application workspace.
Skill source: https://github.com/Havindu21/subscription-architect.git
Project destination: .agents/skills/subscription-architect

1. Identify the application workspace root from the folders I opened. In a
   multi-folder workspace use the shared product root when available. Ask only
   if the destination is ambiguous; do not install into an unrelated repository.
2. Check the project destination and the host's existing registered skills.
   If an installation exists, read it first. Do not overwrite it, reset it,
   pull into it or discard local changes automatically.
3. If no usable installation exists, use your terminal tools to run these
   commands from the application workspace root, subject to host permissions:
   mkdir -p .agents/skills
   git clone https://github.com/Havindu21/subscription-architect.git .agents/skills/subscription-architect
   Do not install globally or edit application source/configuration for this step.
4. Read the installed SKILL.md explicitly in this session. Do not assume
   installation alone means the host has loaded the instructions. Follow its
   referenced discovery and architecture workflow before implementing anything.
5. For an Engine integration also read references/integration-models.md and
   references/subscription-engine-adapter.md. Confirm that Model 3 guidance, the Options & Trade-Offs checkpoint,
   legacy strategy choices and catalog storage rules exist. If these are missing,
   report the version gap; do not substitute invented Engine behavior.
6. Report the actual skill path and Git commit when available, the files read,
   and any installation or version problem. Never claim installation succeeded
   merely because the repository URL was supplied.
7. If terminal/network permissions, Git availability or a conflicting destination
   prevents installation, explain the concrete blocker and give the developer
   the same project installation commands as the manual fallback. If terminal
   installation is unavailable, they may copy the repository contents into that
   destination instead. Verify the files after installation. Explicit reading supports the current session; do not claim native registration
   unless verified. If the host needs a restart for discovery, explain that.

After loading the skill, inspect the application and use the supplied Portal
facts and my business requirements to propose the integration. Installation
does not approve application implementation. Work within the application;
Engine, Portal and the skill source repository are external dependencies.
```

## Developer handoff

The Portal integration prompt includes the bootstrap. Paste that prompt together with product requirements in one message: the agent should install if absent, explicitly read the skill and begin discovery in the same session when its tools/permissions allow. No separate install prompt is required. For older prompts, prepend the bootstrap above. Save its integration guide as project reference and attach the context JSON when available. Keep real API keys and webhook secrets out of prompts; configure them in the product backend's environment.

For Model 3 an empty catalog is a valid starting point: the approved product UI can create and publish plans through Engine APIs. Do not require developers to seed plans in the Portal. The Portal reads Engine records; products do not send a separate synchronization request to the Portal. Product database projections and mappings need their own retry and reconciliation strategy.

If a generated compatibility prompt conflicts with the installed adapter or current API documentation, explain the discrepancy before relying on the disputed operation. A copied prompt is reference material, not proof that the skill is installed or that an API supports a feature.

## Verification scope

Check a fresh workspace, an existing installation with local changes, an outdated installation missing the adapter, and an installation blocked by unavailable tools or network access. Expected results are installation and explicit loading, preservation of existing work, an honest version-gap report, and an actionable manual fallback respectively. These instructions do not establish that an Antigravity agent has executed those cases; record actual host execution separately from documentation and filesystem checks.

## Later prompts and updates

Reuse the installed skill; do not clone on every request. On a fresh chat, explicitly select the skill if the host supports it, or instruct the agent to read `.agents/skills/subscription-architect/SKILL.md`. Host discovery varies. Existing installations are not silently upgraded: inspect their commit and local changes and report version gaps with a safe update path. The repository link fetches only published remote commits; local skill changes must be pushed before other developers can install them. The running Portal must also be rebuilt/restarted or deployed with its updated generator before copied prompts include this bootstrap.
