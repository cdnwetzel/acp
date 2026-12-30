# Autonomous Coding Pipeline (ACP)

> **Status (2026-12-29):** decision-pending. The acp-vs-dx authority relationship is unruled; see the PROPOSED contract series in this repo.

Deterministic orchestrator, LLM-as-worker. One developer + one agent = two-person team.

Lifecycle gates: INTAKE -> PLAN -> CODE -> REVIEW -> TEST -> VERIFY -> VALIDATE
Human gates: Intake, Plan, Validate. Everything between runs unattended.

Resume anywhere: state is an append-only event ledger (state.jsonl).
Resume anywhere: state is an append-only event ledger (state.jsonl).
No automatic retries: failures fail closed and are ledgered; reruns are
operator-driven; a human deny is terminal for its gate window.
