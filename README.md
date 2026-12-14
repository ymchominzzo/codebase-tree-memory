# codebase-tree-memory

**Zero-DB, zero-parser coding-agent memory.** Six rules in `AGENTS.md` that make an agent read the
schema, the permission gate, and the file it is about to change *before* it writes — and clean up the
dead code and expired notes the change leaves behind. No Neo4j, no DuckDB, no Tree-sitter, no sync
job, no index to rebuild.

- [`AGENTS.md`](./AGENTS.md) — the template. Copy it into a project root (or merge it into an existing `AGENTS.md` / `CLAUDE.md`).
- [`examples/TREE.md`](./examples/TREE.md) — a worked example: two flows traced `Entry → Auth → Logic → DB → Effects`, plus the history and dead-code sweep of one real change.

Works standalone. Better with [CellMath MCP](https://github.com/ymchominzzo/cellmath-mcp), which turns
the tree into edges and retires what it replaces.

---

## The problem: the agent has code, not structure

An agent reads files. It does not hold the four things a change depends on:

1. **Schema.** It saw `users` forty thousand tokens ago; a field was renamed since; it writes
   `credits_remaining` and the request 500s in production.
2. **Permissions.** It edits a handler without knowing which middleware sits in front of it. The new
   path compiles, passes the happy-path test, and skips the RBAC gate.
3. **Flow.** It knows the files. It does not know that these five files are one request, in this
   order, with this idempotency key — so it "fixes" step 3 and breaks step 5.
4. **What is stale.** The notes say the balance is an integer, the decision was reversed two weeks
   ago, and the file that used to do it still sits in the repo being read as truth.

Each one costs a round trip at best and a bad deploy at worst. None of them is fixed by a bigger
context window: more text does not tell the agent which text is *current*.

## Why not a graph database and a parser

The usual answer is a stack: parse the repo with Tree-sitter, load symbols into Neo4j or DuckDB,
query call edges. It is a good tool for "who calls this function". It is a poor fit for the rest,
and it is a second system to own:

- **It sees syntax, not meaning.** No parser knows that this route is guarded by that RBAC rule, or
  why a decision was reversed. Someone has to write those down — and that someone is the agent.
- **It is stale between rebuilds.** A graph built an hour ago describes an hour ago. Freshness becomes
  a CI problem, and a stale graph is more convincing than no graph.
- **It has its own schema.** The filing system drifts from the codebase, and now two things guess.
- **The map has to be maintained anyway.** If the agent must write down permissions and reasons by
  hand, the graph is mostly an expensive place to put the notes.

Six rules put the same knowledge in a file the agent already reads on every session — thirty-odd
lines of plain Markdown, in the project, diffed with the code that changed it. That is the whole
architecture. When the repo outgrows one file, split the tree per package; when the rules stop being
followed, the next agent's first read shows it.

## 30-second quick start

```bash
# 1. In your project root, with no AGENTS.md yet
curl -fsSL https://raw.githubusercontent.com/ymchominzzo/codebase-tree-memory/main/AGENTS.md \
  -o AGENTS.md

# 2. Give the map a home
mkdir -p .agent-memory
```

Already have an `AGENTS.md`? Append the rules without the template's header comment:
`curl -fsSL https://raw.githubusercontent.com/ymchominzzo/codebase-tree-memory/main/AGENTS.md | tail -n +3 >> AGENTS.md`

Then say this to your agent, once:

> Read `AGENTS.md`. Scan this project and write `.agent-memory/TREE.md` for the flows we actually ship
> — start with the three routes we edit most. For each: entry, auth gate, logic files and functions,
> schema it reads and writes, side effects. Then write `.agent-memory/HISTORY.md` with one entry per
> flow: what it does and why it is built this way. Do not invent a field or a gate — if the code does
> not say, list it as `?` and ask me.

After that the loop is automatic: **read the branch, change it, sync it, sweep what the change left
behind** — all in one commit.

_Claude Code_: `CLAUDE.md` is read instead of `AGENTS.md`; either put the rules there or add
`@AGENTS.md` at the top of it. Cursor, Codex, Gemini CLI, Windsurf and Copilot read `AGENTS.md` as is.

## The 6 rules

| # | Rule | What it prevents |
| --- | --- | --- |
| 1 | **Schema index** — every table/collection, fields, types, constraints | invented fields, wrong types, broken migrations |
| 2 | **File index** — path → role, exports, entrypoint | edits in the wrong layer, duplicate helpers |
| 3 | **Permission links** — `Route ↔ Auth/RBAC gate ↔ Schema` | handlers that skip a gate, endpoints that quietly go public |
| 4 | **Workflow tree** — `Entry → Auth → Logic → DB → Effects` | fixing step 3 and breaking step 5; lost idempotency |
| 5 | **History with expiry** — log the change, delete what it made untrue | outdated notes served as current truth |
| 6 | **Dead code & schema cleanup** — sweep after the change, verify 0 refs, then delete | orphaned helpers, unused fields and indexes, `crediting` states nobody writes |

Rules 1–4 are the map. Rule 5 keeps the map honest. Rule 6 is the part most setups skip: the code a
change *leaves behind*, which the next agent reads as current. Cleanup is scoped to the branch you
touched and gated on zero verified references; dropping live data stays a stop-and-ask.

## The shape

```text
[Flow: Create order]
 └─ POST /api/orders (server/routes/orders.ts)
     ├─ Auth: requireVerifiedUser + rateLimit(20/min)
     ├─ Logic: reserveCredit() → createOrder()
     └─ DB: users/{uid} (R/W creditBalance) · orders/{orderId} (W status, amount)
```

Full worked version, including the webhook flow that has *no* user session and how the tree says so:
[`examples/TREE.md`](./examples/TREE.md).

## With CellMath MCP

The rules work with a Markdown file. [CellMath](https://github.com/ymchominzzo/cellmath-mcp) is the
same rules with a store that can walk them:

```bash
npx -y github:ymchominzzo/cellmath-mcp connect
```

- **`link_edge`** — the tree stops being indentation and becomes edges: a flow cell, its gate cell,
  its file cells, its schema cells, bound with `vault_commit(action="link_edge", from=…, to=…, rel=…)`.
  `vault_access(action="graph")` then walks from an entry point to every schema and gate it touches,
  so a session pulls the branch instead of reading a 3,000-line file.
- **`supersedes`** — rule 5 enforced by the store: saving the replacement with `supersedes_id` retires
  the cell it replaces, and retrieval stops serving it as current. The expired decision does not need
  to be remembered to be ignored.
- **`verify_safety`** before rule 6 turns destructive: a `DROP COLUMN`, a bulk `DELETE`, or an
  `rm -rf` is screened and returns a block verdict before it runs.
- **`is_hypothesis`** for the `?` fields — what the code does not say stays marked as a guess instead
  of hardening into a fact.

## What this is not

- **Not an automatic indexer.** Nothing parses your repo. The agent writes the tree; its quality is
  the agent's discipline plus your review of `.agent-memory/TREE.md` in the diff. That review is the
  feature — it is the cheapest place to catch a wrong belief about your own system.
- **Not a benchmark claim.** No measured "X% fewer hallucinations" here. The rules remove four
  specific failure modes; whether that is most of your pain is for your repo to show.
- **Not for the whole monorepo in one file.** Split by package or service and keep each tree short
  enough to be read in full.

## 한국어 빠른 시작

`AGENTS.md`를 프로젝트 루트에 복사(이미 있으면 아래 블록만 병합)하고, 에이전트에게 한 번만 이렇게
말하면 됩니다.

> `AGENTS.md` 읽고 이 프로젝트를 스캔해서 `.agent-memory/TREE.md`를 만들어줘. 자주 고치는 라우트 3개부터:
> 진입점 → 인증/권한 게이트 → 로직 파일·함수 → 읽고 쓰는 스키마 → 사이드이펙트 순으로. 그리고
> `.agent-memory/HISTORY.md`에 플로우별로 "무엇을, 왜 이렇게 만들었는지" 한 줄씩. 코드에 없는 필드나
> 게이트는 지어내지 말고 `?`로 표시하고 나한테 물어봐.

이후엔 매 작업이 같은 루프로 돕니다 — **트리 읽고 → 고치고 → 트리 갱신 → 이번 변경이 남긴 데드코드·만료
히스토리 정리**, 전부 같은 커밋에. 6원칙 중 5번(만료 히스토리 삭제)과 6번(업데이트 후 남은 무의미한
코드·스키마 삭제)이 핵심입니다. 삭제는 참조 0건 확인 후, 라이브 DB 컬럼·컬렉션 드롭은 반드시 확인 후.

## License

MIT — see [LICENSE](./LICENSE). Copyright (c) 2026 Youngmin Cho / WorldKong.
