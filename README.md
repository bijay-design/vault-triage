# VaultTriage (Local Ticket Triage Studio)

A **privacy-first, local customer-support ticket triage desktop app** with structured output validation, audit trails, and human-in-the-loop approval gates.

Built for e-commerce, SaaS, IT helpdesks, and privacy-sensitive teams (finance, healthcare, legal) to sort incoming support tickets, prioritize urgent issues, and draft replies **without sending customer data to external cloud APIs**.

---

## Why Local-First?

- **Zero-Cloud Privacy:** Runs locally on Windows with optional local LLM inference via Ollama (`qwen3:4b`).
- **Human-in-the-Loop Safety:** Sensitive actions (like `issue_refund`) pause at an approval gate (`needs_approval`) until a human reviews and authorizes the action.
- **Structured & Reliable Outputs:** Every decision and final payload is validated against strict Pydantic schemas (`AgentDecision`, `TriageResult`).
- **Full Audit Trail:** Every run records its ticket input, classification, tool trace, and status locally.

---

## Key Features

- **Automated Classification:** Sorts tickets into `billing`, `shipping`, `account`, or `technical` with priority levels (`low`, `medium`, `high`).
- **Draft Replies & Summaries:** Generates concise ticket summaries and ready-to-review draft replies.
- **Dual Backend Support:** Instant deterministic **Fast Mock** mode for testing, plus opt-in **Ollama Local Inference** (`localhost:11434`) for on-device reasoning.
- **Saved Runs & Trace Inspector:** Browse past runs and inspect step-by-step tool calls inside the Tkinter desktop GUI.
- **Automated Evaluation Suite:** Includes `pytest` checks covering pause/resume flows, approval-key mismatch rejection, and completed-run guards.

---

## How It Works

```text
Incoming Support Ticket (ID, Customer, Message)
                    │
                    ▼
        ┌───────────────────────┐
        │   Local Triage Agent  │  ◄── Fast Mock or Local Ollama
        │  (Pydantic Validated) │
        └───────────┬───────────┘
                    │
        ┌───────────┴───────────┐
        ▼                       ▼
   Low-Risk Ticket       Sensitive Action
 (e.g., Shipping/FAQ)    (e.g., Refund)
        │                       │
        ▼                       ▼
   Draft Reply &          Pause for Human
  Complete Trace         Approval & Resume
        │                       │
        └───────────┬───────────┘
                    ▼
         Local Audit Log & GUI
