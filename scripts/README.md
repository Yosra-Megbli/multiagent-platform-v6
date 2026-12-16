# Maintenance scripts

One-off helpers used while developing and debugging the platform. They are not
part of the API or the Celery worker.

| Script | Purpose |
|---|---|
| `erp_check.py` | Check the ERPNext connection and read sample stock (run inside the API container) |
| `erp_init.py` | Seed ERPNext with demo items, customers and sales |
| `fix_sales.py` | Check and repair demo sales data in ERPNext |
| `rag_check.py`, `rag_check2.py` | Inspect the `decision_memory` table and its embeddings |
| `rag_reencode.py` | Re-encode `decision_memory` rows with sentence-transformers |
| `erpnext/multiagent_erp_api.py` | Whitelisted Frappe method (`get_item_sales`) to install in the ERPNext app |

The ERPNext scripts read `ERPUIUX_URL`, `ERPUIUX_API_KEY` and `ERPUIUX_SECRET`
from the environment (see `.env.example`).
