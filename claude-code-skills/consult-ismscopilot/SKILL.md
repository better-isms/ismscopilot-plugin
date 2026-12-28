---
name: consult-ismscopilot
description: >
  For compliance work (ISO 27001, ISO 27701, ISO 42001, SOC 2, GDPR, NIS 2,
  DORA, EU AI Act, Cyber Resilience Act, NIST SP 800-171/CMMC, HIPAA, PCI DSS
  and similar), consult the ismscopilot MCP server instead of answering from
  memory: when you need to know what a rule requires, when the work needs
  compliance judgement (even if the user names no framework), and before you
  finish it. Keep code, git and shell work local. The human decides.
---

# Consult ISMS Copilot

You do the work and read the files. ISMS Copilot brings the compliance
judgement. The human decides.

1. Call `create_conversation` on the `ismscopilot` MCP server with the
   question, or with the text to check. One conversation per deliverable, then
   `send_message` for follow-ups.
2. Before you send, remove secrets, credentials and personal data the question
   does not need. Never send health records, payment card numbers or
   government ID numbers: describe them instead. Do not paste framework text:
   the specialist brings it.
3. If the reply is still generating, call `get_reply` until it is complete.
4. Use the answer in your work. Tell the user what was checked and what was
   not, and which points to verify against the official text.
5. If the tools are not available or a usage limit is reached, do the work
   without them and say which parts were not checked.
