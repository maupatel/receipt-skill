---
name: receipt-audit
description: Audits a repo, warehouse docs, or metric layer for receipt risks: stale definitions, missing owners, no freshness SLO, grain traps, restricted metrics without gates. Use for data product audits and metric governance reviews. Changes no files.
license: MIT
metadata:
  author: Maulik Patel
  version: 0.1.0
---
# Receipt Audit
Map metrics, sources, owners, definitions, freshness, and permission gates. Rank risks by decision impact and likelihood. Output: top 10 risks with evidence links, quick wins under one day, and a 30-day governance plan. Never invent owners, dates, or usage numbers.
