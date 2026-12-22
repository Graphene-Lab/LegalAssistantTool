# Contributing to LegalAssistantTool

LegalAssistantTool is a plugin tool of the AIOrchestrator engine: the hosts load it from
`Tools/LegalAssistantTool/` at runtime. [README.md](README.md) covers what the tool does; this file
lists the rules a change must respect.

## AIOrchestrator contract

The plugin must remain compatible with the rules in `AGENT_TOOLS_GUIDE.md` of the AIOrchestrator
project (sibling checkout: `../AIOrchestrator/API/AGENT_TOOLS_GUIDE.md`). Whoever modifies the tool
must follow the checklist in `TOOL_CHECKLIST.md` of the AIOrchestrator project
(`../AIOrchestrator/API/TOOL_CHECKLIST.md`).

## Rules for this plugin

- The class derives from `BaseAgentTool` and keeps `[ToolPurpose(ToolPurpose.Legal)]`.
- Public methods and their XML docs **are** the agent's surface: no public method without docs,
  and a public method is never renamed (the model calls it by that name).
- AnyCPU, no `RuntimeIdentifier`, `GenerateDocumentationFile` stays on.
- The plugin folder never carries `AIOrchestrator.dll` or its dependency graph; only the plugin's
  unique dependencies ship with it.
- No state is written into `Tools/LegalAssistantTool/` or next to the host executable; persist
  under the sandbox workspace or the host's `PersistentData\`/app-data folders.
- A new metadata goes in a class attribute (or a `virtual` member with a default) — never an
  `abstract` member: the dlls already shipped must keep loading.
- Nested projects stay excluded from the library compile.
- The date-based version (`1.yy.MM.dd`) stays unchanged.
- **Every citation must exist in the local archive.** A plausible-looking citation that cannot be
  resolved is the one failure this tool must not have; the opinion path is grounded by
  construction (`docs/OPINION-ENGINE.md`).
- **The non-host dependencies are listed one by one** in `AIOffice.csproj` (Lucene, SQLite/FTS5,
  `UglyToad.PdfPig`, `e_sqlite3` native). Do not replace them with a `**\*` glob: the plugin's bin
  also contains the host's own assets.
- The design and pipeline notes are in `docs/`.
- `CHECKLIST_COMPLIANCE.md` records the tool's conformity with the checklist and is updated
  whenever the checklist or the tool changes.

## Build and tests

```powershell
dotnet build LegalAssistantTool.csproj
dotnet run --project LegalAssistantTool.Tests/LegalAssistantTool.Tests.csproj
```

`LegalAssistantTool.Tests`, `LegalAssistantTool.Benchmark` and `LegalAssistantTool.Puppet` are
console applications, excluded from the library compile.

## Release

Publish a `v*` tag: `plugin-release.yml` creates the GitHub Release zip for the hosts and
`publish.yml` pushes the `Graphene.LegalAssistantTool` NuGet package. Update this plugin's `version`
in `Graphene-Lab/AgentBridge-PluginStore` (`v1/plugins.json`) on every release. The GitHub Release
zip must exist before any host release that must ship it.
