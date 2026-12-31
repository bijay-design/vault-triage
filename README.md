---

## Quick Demo (Text Walkthrough)

1. Launch `Start-TriageStudio.bat` on Windows.
2. Select **Fast Mock (Instant)** and enter a sample ticket (such as `TCK-2001` or `TCK-2002`).
3. Click **Run Ticket** to inspect the structured output and approval/audit trace.

Example output shape:

```json
{
  "ticket_id": "TCK-2001",
  "category": "billing",
  "priority": "high",
  "status": "needs_approval",
  "proposed_action": "issue_refund"
}
