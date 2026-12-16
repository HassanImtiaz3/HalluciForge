# Architecture map

Text-only map of HalluciForge 0.3.0, checked against the files in `src/`. All three entry points call the same `run(name, args)` dispatcher.

```text
 SDK                         CLI (src/cli.mjs)
 import { run }              ├─ halluciforge <tool>   JSON args on stdin ──► run()
   from "halluciforge"       ├─ halluciforge tools    prints schemas ◄────── src/tools.mjs
 (package exports            └─ halluciforge mcp      legacy JSON-RPC over stdio
  src/core.mjs)                                        ├─ initialize  (required first)
      │                                                ├─ ping
      │                                                ├─ tools/list ◄─────── src/tools.mjs   ) rejected with
      │                                                └─ tools/call ──► run()                ) -32002 "Initialize
      │                                                          │                             ) first" otherwise
      └───────────────────────────┬──────────────────────────────┘
                                  ▼
 src/core.mjs  run(name, args): pure core, stateless, no network, no persistence
 ├─ hf_capture, hf_plan, hf_record, hf_assess, hf_compare, hf_harvest   (inline)
 ├─ hf_source_ingest ─────────► src/source-evidence.mjs
 ├─ hf_experiment_register ───► src/experiment-register.mjs
 └─ any other name ───────────► src/innovation.mjs  runInnovation()
                                ├─ hf_epistemic_split ► src/epistemic-split.mjs
                                └─ hf_provenance links ► src/evidence-links.mjs

 src/tools.mjs: 8 core schemas + innovationTools (13) = 21 tool schemas (0.3.0 snapshot; counts may change in later releases)
 src/paired-summary.mjs: internal helper for bench/frozen-pairs.mjs, not a tool
```

## Trust boundary

- Callers supply every input. The core validates and structures it, and never fetches, executes or stores anything.
- Assessments return `verified: false`. Reported support is not verification.
- The MCP server is an experimental legacy stdio transport over the same dispatcher, not a separate implementation.
- MCP clients must call `initialize` before `tools/list` or `tools/call`; any other method sent first is rejected with `-32002 "Initialize first"` (`src/cli.mjs`).

## Check it yourself

```sh
node src/cli.mjs tools | node -e 'let d="";process.stdin.on("data",c=>d+=c).on("end",()=>console.log(JSON.parse(d).length))'   # 21
echo '{"id":"h1","domain":"education","observation":"long practice sessions","claim":"shorter sessions improve completion","proposer":"researcher"}' | node src/cli.mjs hf_capture
node -e 'import("./src/core.mjs").then(m=>console.log(Object.keys(m)))'   # [ 'run' ]
npm test
```
