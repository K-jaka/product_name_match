# Product Name-Match - Data Alignment via Fuzzy Logic
This project provides a Python-based fuzzy matching solution that aligns partner and account data between internal database and 'external' data sources (collected from a web crawler).

The goal is to identify the most likely matches between partner names, even when the names, addresses, or formats differ — enabling the business to:
- Detect which external partners correspond to our existing ones,
- Identify new potential leads not yet in our system, and
- Reconcile inventory or sales records across data sources.

Business use case:
- 
When partner and account names differ slightly, direct matching fails.
This script applies fuzzy string matching and address similarity checks to bridge that gap.

By running this tool, the business gains:
- Confidence-scored mappings between “their” and “our” data,
- A clear list of possible duplicates or mismatched records,
- Geographic context via address comparison, and prioritized leads for CRM enrichment.

This helps operations, marketing, and BI teams reconcile partner data automatically, improving and supporting our strategic partner management.
