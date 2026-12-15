# codebase-tree-memory

**Zero-DB, zero-parser coding-agent memory — with a senior review gate.** One `AGENTS.md` that makes an
agent check the premise, refuse blind agreement, read the schema / permission gate / config key it is
about to touch *before* it writes, and end every task with what it actually verified separated from
what it only compiled. No Neo4j, no DuckDB, no Tree-sitter, no sync job, no index to rebuild.

- [`AGENTS.md`](./AGENTS.md) — the template (v2). Copy it into a project root, or merge it into an existing `AGENTS.md` / `CLAUDE.md`.
- [`examples/TREE.md`](./examples/TREE.md) — a worked example: two flows traced `Entry → Auth → Config → Logic → DB → Effects`, the config index, and one real change's cleanup table and 3-way report.

Works standalone. Better with [CellMath MCP](https://github.com/ymchominzzo/cellmath-mcp), which turns
the tree into edges and retires what it replaces.

---

## The problem: the agent has code, not structure — and agrees with you

An agent reads files. It does not hold the things a change actually depends on:

1. **Schema.** It saw `users` forty thousand tokens ago; a field was renamed since; it writes
   `credits_remaining` and the request 500s in production.
2. **Permissions.** It edits a handler without knowing which middleware sits in front of it. The new
   path compiles, passes the happy-path test, and skips the RBAC gate.
3. **Config and contracts.** The code is right and the `ENV` name is wrong, the CORS origin is wrong,
   the SDK timeout is wrong. The tree never had them, so nobody checked.
4. **Flow.** It knows the files. It does not know that these five files are one request, in this
   order, with this idempotency key — so it "fixes" step 3 and breaks step 5.
5. **What is stale.** The notes say the balance is an integer, the decision was reversed two weeks
   ago, and the file that used to do it still sits in the repo being read as truth.
6. **Its own confidence.** It takes your premise as fact, agrees with your plan, and reports "done"
   because the build passed. The parts nobody ran are exactly the parts that were wrong.

None of these is fixed by a bigger context window: more text does not tell the agent which text is
*current*, and it does not make the agent doubt you.

## Why not a graph database and a parser

The usual answer is a stack: parse the repo with Tree-sitter, load symbols into Neo4j or DuckDB,
query call edges. It is a good tool for "who calls this function". It is a poor fit for the rest,
and it is a second system to own:

- **It sees syntax, not meaning.** No parser knows that this route is guarded by that RBAC rule, that
  this key must be the server-side one, or why a decision was reversed. Someone has to write those
  down — and that someone is the agent.
- **It is stale between rebuilds.** A graph built an hour ago describes an hour ago. Freshness becomes
  a CI problem, and a stale graph is more convincing than no graph.
- **It has its own schema.** The filing system drifts from the codebase, and now two things guess.
- **The map has to be maintained anyway.** If the agent must write down permissions and reasons by
  hand, the graph is mostly an expensive place to put the notes.

One plain-Markdown file the agent already reads on every session puts the same knowledge in front of
it — diffed with the code that changed it. That is the whole architecture. When the repo outgrows one
file, split the tree per package; when the rules stop being followed, the next agent's first read
shows it.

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
> — start with the three routes we edit most. For each: entry, auth gate, config keys and external
> contracts, logic files and functions, schema it reads and writes, side effects. Then write
> `.agent-memory/HISTORY.md` with one entry per flow: what it does and why it is built this way.
> Do not invent a field, a gate, or a key — if the code does not say, list it as `?` and ask me.

After that the loop is automatic: **doubt the premise → read the branch → change it → sync it → sweep
what the change left behind → report verified / build-only / unverified** — all in one commit.

_Claude Code_: `CLAUDE.md` is read instead of `AGENTS.md`; either put the rules there or add
`@AGENTS.md` at the top of it. Cursor, Codex, Gemini CLI, Windsurf and Copilot read `AGENTS.md` as is.

## The phases

| Phase | What it enforces | What it prevents |
| --- | --- | --- |
| **0. Adversarial gate** | Assume the request may be wrong · one real counter-opinion · blast radius listed before editing | building on a false premise; flattering agreement; "it won't affect anything" |
| **1. Tree memory (7 indexes)** | schema · files · `Route ↔ gate ↔ schema` · config/secrets/contracts · workflow tree · history with expiry · post-update cleanup | invented fields, skipped gates, wrong `ENV` names, fixing step 3 and breaking step 5, dead code read as current |
| **2. Storage backend** | CellMath MCP cells + `link_edge` / `supersedes`, or `.agent-memory/TREE.md` + `HISTORY.md` | notes that drift from the code, expired decisions still served |
| **3. Verification gate** | `[Verified Live]` / `[Static / Build Only]` / `[Unverified]` in every final report | "done" on a green build that nobody ran |

Indexes 1–5 are the map. Index 6 keeps the map honest. Index 7 — cleanup — is the part most setups
skip: the code a change *leaves behind*, which the next agent reads as current. Cleanup is scoped to
the branch you touched and gated on zero verified references; dropping live data stays a stop-and-ask.

## What's new in v2

v1 was six rules about remembering. v2 is the same tree inside a coding harness that also governs how
the agent thinks and what it is allowed to claim.

- **Phase 0 — Adversarial gate.** Added after a year of agents agreeing with wrong plans: a premise is
  a claim to check, an answer needs one counter-opinion, and a change needs its blast radius listed
  first. This is the part that changes behavior most; the tree only makes it cheap.
- **Index 4 — Config, secrets & external contracts.** Code can be correct while the `ENV` name, the
  CORS origin, the SDK timeout, or the webhook signature spec is wrong. Those now live in the tree,
  bound to the file that consumes them, client vs server kept apart.
- **Index 7 — Cleanup kept, and made post-update.** Sweep runs on the branch you just changed, and the
  same sweep covers schema leftovers: unused fields, indexes, and status values nothing writes.
- **Phase 3 — 3-way verification report.** "Done" now has a shape: what ran live, what only compiled,
  and what nobody checked. The third section is the honest one.

The v1 rules still apply unchanged; nothing was removed to make room.

## The shape

```text
[Flow: Create order]
 └─ POST /api/orders (server/routes/orders.ts)
     ├─ Gate: requireVerifiedUser + rateLimit(20/min)
     ├─ Config: STRIPE_SECRET_KEY (server) · CORS allow app.example.com · SDK timeout 10s
     ├─ Logic: reserveCredit() → createOrder()
     └─ DB: users/{uid} (R/W creditBalance) · orders/{orderId} (W status, amount)
```

Full worked version, including the webhook flow that has *no* user session, how the tree says so, and
what the cleanup sweep found:
[`examples/TREE.md`](./examples/TREE.md).

## With CellMath MCP

The rules work with a Markdown file. [CellMath](https://github.com/ymchominzzo/cellmath-mcp) is the
same rules with a store that can walk them:

```bash
npx -y github:ymchominzzo/cellmath-mcp connect
```

- **`link_edge`** — the tree stops being indentation and becomes edges: a flow cell, its gate cell,
  its file cells, its schema cells, its config cells, bound with
  `vault_commit(action="link_edge", from=…, to=…, rel=…)`. `vault_access(action="graph")` then walks
  from an entry point to every schema, gate, and key it touches, so a session pulls the branch instead
  of reading a 3,000-line file.
- **`supersedes`** — index 6 enforced by the store: saving the replacement with `supersedes_id`
  retires the cell it replaces, and retrieval stops serving it as current. The expired decision does
  not need to be remembered to be ignored.
- **`verify_safety`** before index 7 turns destructive: a `DROP COLUMN`, a bulk `DELETE`, or an
  `rm -rf` is screened and returns a block verdict before it runs.
- **`is_hypothesis`** for the `?` fields — what the code does not say stays marked as a guess instead
  of hardening into a fact.

## What this is not

- **Not an automatic indexer.** Nothing parses your repo. The agent writes the tree; its quality is
  the agent's discipline plus your review of `.agent-memory/TREE.md` in the diff. That review is the
  feature — it is the cheapest place to catch a wrong belief about your own system.
- **Not a benchmark claim.** No measured "X% fewer hallucinations" here. The gates remove specific
  failure modes; whether those are most of your pain is for your repo to show.
- **Not for the whole monorepo in one file.** Split by package or service and keep each tree short
  enough to be read in full.
- **Not a replacement for tests.** `[Verified Live]` is a report format, not a test suite. A change
  with no test still needs a test; the format just stops the missing one from hiding.

## 한국어 빠른 시작

`AGENTS.md`를 프로젝트 루트에 복사(이미 있으면 아래 블록만 병합)하고, 에이전트에게 한 번만 이렇게
말하면 됩니다.

> `AGENTS.md` 읽고 이 프로젝트를 스캔해서 `.agent-memory/TREE.md`를 만들어줘. 자주 고치는 라우트 3개부터:
> 진입점 → 인증/권한 게이트 → 설정·환경변수·외부 계약 → 로직 파일·함수 → 읽고 쓰는 스키마 → 사이드이펙트
> 순으로. 그리고 `.agent-memory/HISTORY.md`에 플로우별로 "무엇을, 왜 이렇게 만들었는지" 한 줄씩. 코드에
> 없는 필드·게이트·키 이름은 지어내지 말고 `?`로 표시하고 나한테 물어봐.

이후엔 매 작업이 같은 루프로 돕니다 — **전제 의심 → 트리 읽고 → 고치고 → 트리 갱신 → 이번 변경이 남긴
데드코드·만료 히스토리 정리 → `실물 검증 / 빌드만 / 미확인` 3단 보고**, 전부 같은 커밋에.

v2에서 가장 크게 달라진 건 **Phase 0(전제 의심·의무적 반대 관점·폭발 반경)**과 **Phase 3(3단 검증
보고)**입니다. 5번(만료 히스토리 삭제)과 7번(업데이트 후 남은 무의미한 코드·스키마 삭제)은 그대로
핵심입니다. 삭제는 참조 0건 확인 후, 라이브 DB 컬럼·컬렉션 드롭은 반드시 확인 후.

## License

MIT — see [LICENSE](./LICENSE). Copyright (c) 2026 Youngmin Cho / WorldKong.
