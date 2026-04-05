# repo-graph — Claude Code Build Prompt

Build a local MCP server called `repo-graph` that solves the AI context problem for large .NET monorepos. Instead of re-reading the entire codebase on every task, Claude Code queries this server to get only the files that matter for a given change or question. Everything runs locally — no external API calls, no cloud dependencies, no HTTP port binding.

-----

## Step 0 — Registry Configuration (DO THIS FIRST, before any installs)

Create the following two config files at the repo root. Leave the placeholders as-is — the user will fill them in before running installs.

### `.npmrc`

```
registry=https://<YOUR_JFROG_URL>/artifactory/api/npm/<YOUR_NPM_REPO>/
always-auth=true
///<YOUR_JFROG_URL>/artifactory/api/npm/<YOUR_NPM_REPO>/:_authToken=<YOUR_JFROG_TOKEN>
```

### `NuGet.Config`

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <clear />
    <add key="JFrogNuGet"
         value="https://<YOUR_JFROG_URL>/artifactory/api/nuget/<YOUR_NUGET_REPO>/index.json" />
  </packageSources>
  <packageSourceCredentials>
    <JFrogNuGet>
      <add key="Username" value="<YOUR_USERNAME>" />
      <add key="ClearTextPassword" value="<YOUR_JFROG_TOKEN>" />
    </JFrogNuGet>
  </packageSourceCredentials>
</configuration>
```

After creating these two files, print this message and stop:

```
⚠️  STOP — Fill in your JFrog details in .npmrc and NuGet.Config before continuing.
Replace all <YOUR_*> placeholders with your actual repo URL, repo name, username,
and generated API token. Then tell me "continue" to proceed to Phase 1.
```

Do not proceed to Phase 1 until the user explicitly confirms they have filled in the placeholders.

-----

## Phase 1 — Project Scaffold

Create a Node.js/TypeScript project at `./repo-graph/` with the following structure:

```
repo-graph/
  src/
    index.ts
    server/
      tools.ts
    analyser/
      blastRadius.ts
    indexer/
      indexAll.ts
      indexChanged.ts
      gitUtils.ts
    watcher.ts
    cli.ts
  parser/
    RepoGraphParser.csproj
    Program.cs
    Extractor/
      SyntaxExtractor.cs
    Models/
      NodeModel.cs
      EdgeModel.cs
      ParseResult.cs
  dist/
  package.json
  tsconfig.json
  .npmrc              ← already created in Step 0
  NuGet.Config        ← already created in Step 0
  .gitignore
  README.md
```

### `package.json`

```json
{
  "name": "repo-graph",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "build": "tsc",
    "start": "node dist/index.js",
    "build:parser": "dotnet build parser/RepoGraphParser.csproj -c Release -o parser/bin"
  },
  "dependencies": {
    "@modelcontextprotocol/sdk": "latest",
    "chokidar": "latest"
  },
  "devDependencies": {
    "typescript": "latest",
    "@types/node": "latest"
  }
}
```

### `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "outDir": "dist",
    "rootDir": "src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true
  },
  "include": ["src/**/*"]
}
```

### `parser/RepoGraphParser.csproj`

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.CodeAnalysis.CSharp" Version="*" />
    <PackageReference Include="Microsoft.Data.Sqlite" Version="*" />
  </ItemGroup>
</Project>
```

### `.gitignore`

```
dist/
node_modules/
parser/bin/
parser/obj/
*.db
*.db-shm
*.db-wal
```

-----

## Phase 2 — Roslyn Parser (`parser/`)

Build a .NET 8 console app. It is the only component that touches the SQLite database and the only component that reads `.cs` files. The Node.js layer communicates with it exclusively via `child_process.spawn`, passing a JSON payload to stdin and reading a JSON result from stdout.

### Stdin contract

```json
{
  "command": "parse" | "delete" | "stats",
  "filePath": "relative/path/to/File.cs",
  "repoRoot": "C:/repos/my-repo",
  "dbPath": "C:/repos/my-repo/.repo-graph/graph.db"
}
```

### `parser/Models/NodeModel.cs`

```csharp
public record NodeModel(
    string Id,
    string FilePath,
    string FileHash,
    string Kind,
    string Name,
    string? Namespace,
    int StartLine,
    int EndLine,
    string? Metadata
);
```

### `parser/Models/EdgeModel.cs`

```csharp
public record EdgeModel(
    string Id,
    string FromId,
    string ToId,
    string Kind
);
```

### `parser/Models/ParseResult.cs`

```csharp
public record ParseResult(
    bool Success,
    string? Error,
    int NodesUpserted,
    int EdgesUpserted,
    long DurationMs
);
```

### `parser/Extractor/SyntaxExtractor.cs`

Using `Microsoft.CodeAnalysis.CSharp`, implement a `SyntaxExtractor` class with method `Extract(string filePath, string repoRoot)` that returns `(List<NodeModel> nodes, List<EdgeModel> edges)`.

Extract the following **nodes**:

- Classes — name, namespace, base class name, interfaces implemented
- Methods — name, containing class, parameter type names, return type name
- Interfaces
- Records
- Structs
- File-level `using` directives (as import nodes)

Extract the following **edges** (kind values shown):

- `calls` — method invocations, matched by invoked method name to known node names
- `inherits` — class to its base class
- `implements` — class to each interface it implements
- `imports` — file to each namespace in its using directives
- `tests` — test methods to the method they test, inferred by:
  - Presence of `[Fact]`, `[Theory]` (xUnit) or `[Test]` (NUnit) attributes
  - Method name convention `MethodUnderTest_Scenario_Expected`

Node `id` = SHA-256 hex of `"{relativePath}#{NodeName}"`.
`fileHash` = SHA-256 hex of the file’s raw bytes.

### `parser/Program.cs`

- Read stdin as JSON, deserialize to a command object
- For `parse`: call `SyntaxExtractor.Extract`, upsert results into SQLite, return `ParseResult` as JSON to stdout
- For `delete`: remove all nodes and edges for the given `filePath` from SQLite
- For `stats`: return `{ totalFiles, totalNodes, totalEdges, lastIndexed }` from SQLite
- Exit code 0 on success, 1 on error (write error message to stderr)

### SQLite schema — created by the parser on first run if tables do not exist

```sql
CREATE TABLE IF NOT EXISTS nodes (
    id          TEXT PRIMARY KEY,
    file_path   TEXT NOT NULL,
    file_hash   TEXT NOT NULL,
    kind        TEXT NOT NULL,
    name        TEXT NOT NULL,
    namespace   TEXT,
    start_line  INTEGER,
    end_line    INTEGER,
    metadata    TEXT
);

CREATE TABLE IF NOT EXISTS edges (
    id       TEXT PRIMARY KEY,
    from_id  TEXT NOT NULL,
    to_id    TEXT NOT NULL,
    kind     TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS file_index (
    file_path    TEXT PRIMARY KEY,
    file_hash    TEXT NOT NULL,
    last_indexed INTEGER NOT NULL
);

CREATE INDEX IF NOT EXISTS idx_edges_from  ON edges(from_id);
CREATE INDEX IF NOT EXISTS idx_edges_to    ON edges(to_id);
CREATE INDEX IF NOT EXISTS idx_nodes_file  ON nodes(file_path);
```

-----

## Phase 3 — Node.js Indexer (`src/indexer/`)

The indexer spawns the Roslyn parser process for each file. It never reads the SQLite file directly — all DB operations go through the parser subprocess.

### `src/indexer/gitUtils.ts`

Use Node’s built-in `child_process` only — no `simple-git` or any other package:

```typescript
import { execSync } from 'child_process'

export function getChangedFiles(repoRoot: string): string[] {
  return execSync('git diff --name-only HEAD~1', { cwd: repoRoot })
    .toString().trim().split('\n')
    .filter(f => f.endsWith('.cs') && f.length > 0)
}
```

### `src/indexer/indexAll.ts` — Full index

- Walk the repo recursively for all `.cs` files using Node’s built-in `fs`
- Skip directories: `bin`, `obj`, `.git`, `node_modules`, `packages`, `TestResults`
- For each file: spawn the Roslyn parser with command `parse`
- Log progress every 100 files: `Indexed N/Total files...`
- On completion log: `✅ Full index complete: N files, M nodes, K edges in Xs`
- Store the db at `{repoRoot}/.repo-graph/graph.db` — create the directory if it does not exist

### `src/indexer/indexChanged.ts` — Incremental update

- Accept an array of changed file paths
- For each: spawn parser with command `parse` (parser handles hash comparison internally and skips unchanged files)
- For deleted files: spawn parser with command `delete`
- Log: `⚡ Incremental update: N files re-indexed in Xms`
- Target: under 2 seconds for 5–10 changed files

-----

## Phase 4 — Blast Radius Analyser (`src/analyser/blastRadius.ts`)

```typescript
export interface NodeSummary {
  id: string
  filePath: string
  name: string
  kind: string
  namespace?: string
}

export interface BlastRadius {
  changedFiles: string[]
  affectedFiles: string[]
  affectedNodes: NodeSummary[]
  testFiles: string[]
  totalFilesExcluded: number
  analysisDepth: number
}

export function getBlastRadius(
  changedFiles: string[],
  dbPath: string,
  depth: number = 3
): BlastRadius
```

Algorithm — query SQLite by spawning the parser with a `query` command, or by shelling out to `sqlite3` CLI if available. The query logic must:

1. Find all nodes where `file_path` is in `changedFiles`
1. Traverse `edges` in reverse (find rows where `to_id` matches any affected node id) up to `depth` hops
1. Collect the unique set of `file_path` values from all traversed nodes
1. Separately identify test files: nodes with `kind = 'method'` and metadata indicating a test attribute, linked via `tests` edges to any affected node
1. Compute `totalFilesExcluded` = total rows in `file_index` minus `affectedFiles.length`

Return the full `BlastRadius` object.

-----

## Phase 5 — MCP Server (`src/server/tools.ts` + `src/index.ts`)

Use `@modelcontextprotocol/sdk` with **stdio transport only**. No HTTP, no WebSocket, no port.

### `src/index.ts`

```typescript
import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js'
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js'
import { registerTools } from './server/tools.js'

const server = new McpServer({ name: 'repo-graph', version: '1.0.0' })
registerTools(server)

const transport = new StdioServerTransport()
await server.connect(transport)
```

### Tool: `build_repo_graph`

Triggers a full index of the repo.

```
Input:  { repoRoot: string }
Output: { filesIndexed: number, nodesCreated: number, edgesCreated: number, durationMs: number }
```

### Tool: `get_blast_radius`

Returns the minimal set of files Claude should read for a given change.

```
Input:  { repoRoot: string, changedFiles: string[], depth?: number }
Output: BlastRadius
```

### Tool: `find_symbol`

Locates where a class, method, or interface is defined.

```
Input:  { repoRoot: string, symbolName: string, kind?: string }
Output: Array<{ filePath, name, kind, namespace, startLine, endLine }>
```

### Tool: `get_file_dependencies`

For a given file, returns everything it imports and everything that imports it.

```
Input:  { repoRoot: string, filePath: string }
Output: { imports: string[], importedBy: string[], nodes: NodeSummary[] }
```

### Tool: `get_graph_stats`

Returns summary stats about the current graph state.

```
Input:  { repoRoot: string }
Output: { totalFiles, totalNodes, totalEdges, lastIndexed, nodesByKind }
```

-----

## Phase 6 — File Watcher (`src/watcher.ts`)

Using `chokidar`:

- Watch `repoRoot/**/*.cs` for `add`, `change`, `unlink` events
- Debounce all events by 300ms, then process as a batch
- On `add` or `change`: call incremental indexer with changed paths
- On `unlink`: spawn parser with `delete` command for that path
- Log after each batch: `⚡ Graph updated: N files re-indexed in Xms`

### `src/hooks.ts` — Git hook installer

Write the following to `{repoRoot}/.git/hooks/post-commit` and set it executable:

```bash
#!/bin/sh
node "<ABSOLUTE_PATH_TO>/repo-graph/dist/cli.js" index-changed "<REPO_ROOT>"
```

Replace the path placeholders with the actual resolved paths at install time.

-----

## Phase 7 — CLI (`src/cli.ts`)

```
repo-graph index <repoRoot>                        # Full index, print stats
repo-graph index-changed <repoRoot>                # Incremental index using git diff HEAD~1
repo-graph blast <repoRoot> --files <f1,f2,...>    # Print BlastRadius as formatted JSON
repo-graph stats <repoRoot>                        # Print graph stats
repo-graph watch <repoRoot>                        # Start file watcher (blocking)
repo-graph install-hooks <repoRoot>                # Install git post-commit hook
```

Parse arguments using Node’s built-in `process.argv` — no CLI framework packages needed.

-----

## Phase 8 — MCP Config and README

### `.mcp.json` (place at repo root or user config)

```json
{
  "mcpServers": {
    "repo-graph": {
      "command": "node",
      "args": ["<ABSOLUTE_PATH_TO>/repo-graph/dist/index.js"],
      "transport": "stdio"
    }
  }
}
```

### `README.md` contents

Include the following sections:

1. **Prerequisites** — Node.js 20, .NET 8 SDK, Visual Studio with .NET Compiler Platform SDK
1. **JFrog Setup** — Fill in `.npmrc` and `NuGet.Config` placeholders
1. **Install** — `npm install` then `npm run build` then `npm run build:parser`
1. **First Run** — `node dist/cli.js index <repoRoot>`
1. **MCP Config** — How to add `.mcp.json` to Claude Code
1. **Usage from Claude Code** — Example prompts for each tool
1. **Git Hook** — `node dist/cli.js install-hooks <repoRoot>`
1. **Performance** — Expected benchmarks: full index ~30–60s first run, incremental <2s, blast radius query <500ms

-----

## Build Order and Acceptance Criteria

Build and smoke-test each phase before starting the next. Confirm:

- [ ] Step 0: `.npmrc` and `NuGet.Config` created with correct placeholder format
- [ ] Phase 1: `npm install` succeeds from JFrog, `tsc` compiles with zero errors
- [ ] Phase 2: `dotnet build` succeeds; parser accepts a valid `.cs` file path via stdin and returns valid JSON to stdout
- [ ] Phase 3: `node dist/cli.js index <repoRoot>` completes on a sample .NET solution without crashing
- [ ] Phase 4: `node dist/cli.js blast <repoRoot> --files <file>` returns a valid BlastRadius JSON in under 500ms
- [ ] Phase 5: MCP server starts via `node dist/index.js` with no output other than ready state; all five tools are registered
- [ ] Phase 6: File watcher starts and logs an update within 1 second of saving a `.cs` file
- [ ] Phase 7: All CLI commands run without errors
- [ ] Phase 8: README and `.mcp.json` template generated

-----

## How to Trigger This from Claude Code

Once installed and the MCP server is running, you can tell Claude Code:

```
Build the Repo Code graph for this project
```

Claude Code will call `build_repo_graph` with the current repo root. Subsequent tasks will call `get_blast_radius` automatically to read only the relevant files.
