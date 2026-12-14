<!-- codebase-tree-memory · v1 — copy this file into your project root, or merge the block below into an existing AGENTS.md / CLAUDE.md -->

## Project Memory & Cleanup Rules

Keep one living map of this project: schema, files, permissions, workflows. Read the map before you edit; update it and clean up after you finish.

**Where the map lives** — `.agent-memory/TREE.md` (structure) and `.agent-memory/HISTORY.md` (active change log). Small repo, one file is fine; keep it short enough that a fresh session reads all of it.

### The 6 rules

1. **Schema index.** Record every table/collection, its fields, types, and constraints. Never guess a field name: if the map is silent or stale, read the schema, its migrations, or the ORM models, then fix the map.
2. **File index.** Map each file path to what it does, what it exports, and which route/entrypoint reaches it. No file in the tree without a role; no role without a file.
3. **Permission links.** For every route, handler, or job that touches data, write the gate in front of it: `Route → Auth/RBAC/rate limit → Schema it reads/writes`. A path with no gate listed is either public or a bug — decide which, and write it down.
4. **Workflow tree.** Group things by execution flow, not by alphabet: `Entry → Auth/Permission → Logic/Code → DB read/write → Side effects (mail, payment, webhook)`. Any step must trace down to the exact file, function, permission, and schema.
5. **History with expiry.** Per change, log what changed, why, and which nodes it touched. When a change makes an earlier entry untrue, delete or archive it in the same commit — an outdated note that stays active is worse than no note.
6. **Dead code & schema cleanup.** After the change works, sweep the branch you touched: orphaned helpers, unused imports, routes nothing reaches, fields nothing reads, indexes nothing uses. Verify zero references first, then delete. Dropping a live column, collection, or table is a **stop-and-ask**, never a cleanup.

### Before you code
Read the branch of the tree you are about to change (rules 1–4). If the branch is missing, build it from the code before editing anything. Do not invent a schema, a permission, or a file path.

### After you code
Sync rules 1–4 (schema, files, gates, flow), apply rule 5 (log this change, prune what it expired), apply rule 6 (remove what this change left behind). All in the same commit as the change.

### Hard stops
- Zero references verified before any deletion; list what you removed and how you checked.
- Never delete data, columns, or collections in production without explicit confirmation.
- If the map and the code disagree, the code wins — then fix the map.
