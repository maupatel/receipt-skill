---
name: receipt-review
description: Reviews a diff, SQL change, dashboard change, or RAG answer for missing receipts: definition version, source, freshness, grain, permission, denominator. Use when reviewing analytics or AI changes before merge or publish. Changes no files.
license: MIT
metadata:
  author: Maulik Patel
  version: 0.1.0
---
# Receipt Review
List findings only, ranked by decision risk. For each: location, missing receipt field, wrong-number scenario, smallest fix. Check metric definition version, as-of date, freshness SLO, join grain and fanout, denominator, filters, permission, citation support, and cost. End with ship or no-ship and the one blocker if any.
