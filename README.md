[![M8ven Score](https://m8ven.ai/badge/mcp/apumiaaifund/backflow-due-demo)](https://m8ven.ai/mcp/apumiaaifund/backflow-due-demo?s=readme)

---
project: backflow-due
category: Vertical B2B SaaS & Municipal Backflow Testing Compliance
verified: true
_synthetic: false
preservation: 100.0%
---

# BackflowDue — Deterministic Annual Water Valve Compliance & PSI Verifier

**BackflowDue** is a turnkey vertical SaaS & Go-To-Market kit built for **Certified US Backflow Prevention Testers** ($149/month per tester flat-rate pricing model).

## Core Architecture (Zero-Float Milli-PSI & Annual Compliance Precision)
* **`app/backflow_engine.py`**: Integer milli-PSI differential pressure evaluator for RPZ & DCVA backflow assemblies + 28-digit `Decimal` annual recurring route calculator (eliminates IEEE 754 float drift).
* **`app/main.py`**: Municipal Water Purveyor 365-day renewal radar (30-day advance SMS trigger) & digital compliance certificate issuer.
* **`db/schema.sql`**: PostgreSQL / Supabase schema for commercial/irrigation backflow assemblies.
* **`docs/FAQ_AND_TROUBLESHOOTING.md`**: Buyer self-help handbook & US Water Purveyor reporting reference.
* **`tests/`**: Pytest deterministic verification suite.
