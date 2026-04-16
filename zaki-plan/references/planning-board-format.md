# Planning Board Format

Every plan output must follow this exact format.

---

## Subtask Board

```
╔══════════════════════════════════════════════════════════╗
║  FEATURE: <Feature Name>                                 ║
╠══════════════════════════════════════════════════════════╣
║  ST-01 [ ] <Imperative verb phrase>                      ║
║         Scope: src/core/<feature>/...                    ║
║         Criteria:                                        ║
║           - Verifiable fact (not "handles errors")       ║
║           - Returns null when not found (not "handles")  ║
║         Tests: YES — describe what tests cover           ║
║         Deps: none                                       ║
╠──────────────────────────────────────────────────────────╣
║  ST-02 [ ] <Next subtask>                                ║
║         Scope: src/core/<feature>/v1/...                 ║
║         Criteria:                                        ║
║           - Throws NotFoundException when id not found   ║
║           - Returns ResponseDto on success               ║
║         Tests: NO — covered by e2e                       ║
║         Deps: ST-01                                      ║
╚══════════════════════════════════════════════════════════╝
```

**Status markers:** `[ ]` pending | `[~]` in progress | `[✓]` done | `[!]` blocked

**Subtask fields:**
- **ID** — sequential: ST-01, ST-02, ST-03…
- **Title** — imperative verb phrase: "Add `UserRepository.findByEmail`"
- **Scope** — exact file paths touched
- **Criteria** — verifiable facts, not intentions. "Returns null if not found" ✓ — "handles errors properly" ✗
- **Tests** — YES (describe) or NO (explain why)
- **Deps** — which ST-IDs must complete first

---

## Data Flow

```
Source → Transform → Sink
```

Example:
```
Client → POST /feature → FeatureController
       → FeatureService.create(dto)
       → FeatureRepository.create(data) → Prisma → PostgreSQL
       → BullMQ job (if async side effect)
       → Response DTO ← Client
```

---

## Advantages / Disadvantages / Risks

| | Notes |
|---|---|
| **Advantages** | What this approach does well |
| **Disadvantages** | What it gives up or complicates |
| **Risks** | Data consistency, migration safety, breaking changes |
| **Performance risks** | What degrades at scale — suggest Redis/BullMQ/index where relevant |

---

## DB Schema Changes

DBML snippet for any new or modified models:

```dbml
Table feature_name {
  id        uuid [pk, default: `gen_random_uuid()`]
  field     varchar [not null]
  createdAt timestamp [default: `now()`]
  deletedAt timestamp  // soft delete
}
```

If no schema changes: "No schema changes required."

---

## Open Questions

List anything still unresolved after clarification. Each item must state:
- What is unknown
- What input would resolve it
- What assumption will be used if no answer is given

---

## Critical Files

| File | Action | Notes |
|------|--------|-------|
| `path/to/file.ts` | Create / Edit / Delete | Brief reason |
