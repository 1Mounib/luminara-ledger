# Roadmap

## Done for the 80% demo (Assessment 1, 8 Nov 2026)
- Taxpayer portal: upload, read, mask, five specialist agents, deterministic engine, refund meter, source highlighting, Copilot
- Accountant workspace: risk queue, side-by-side verification, overrides with justification, sign-off, audit dossier
- Sovereign Mode and dual-engine mode (cloud AI on Google Gemini)
- Hash-chained audit ledger and an encrypted on-device vault
- Real accounts and a database (Supabase, Sydney): logins, roles with a practice code, Row Level Security, an append-only hash-chained audit log, and masked-only storage
- Import from Gmail (read-only)

## Done after teacher feedback (16 Nov 2026)
- **Round 1:** the Document Triage Agent and routing, Deduction agent decisions and questions to the taxpayer, the tool-using Review Agent for the accountant, "What the agents did", validation checks at Source, and wording that TaxMate supports the tax agent
- **Round 2:** the Admin settings page: versioned agent instructions, the connector registry, the AI performance tab and the MCP address

## Next
1. More use cases: rental property, investments and sole traders, using the agents already in the swarm
2. A trained masking model for names and addresses, running in the browser
3. The actual cost method and the Medicare levy surcharge calculation
4. Compare prompt versions on the AI performance tab (success and agreement rate before and after a change)
5. More connectors, such as a bank feed or payslip import
6. Lodgement through an accredited partner, keeping the tax agent's sign-off

## Out of scope (explained in the technical implementation document)
Rental property and investment calculations, LayoutLMv3, Electron desktop app, Docker/VPS deployment, ATO lodgement (needs DSP accreditation), billing (Stripe/Keygen).
