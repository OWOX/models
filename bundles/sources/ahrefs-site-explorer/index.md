---
title: "Ahrefs Site Explorer"
description: |
  What the OWOX Data Marts Ahrefs Site Explorer connector loads for one or more domains, and how the three tables fit together.
  All three are monthly history of a domain, all countries together, and share one grain: one domain in one month.
  [Metrics History](./metrics-history.md) holds the estimated organic visits and their cost, [Keywords History](./keywords-history.md)
  the number of ranking keywords by position bucket, and [Referring Domains History](./referring-domains-history.md) the number of live referring domains.
  The two smaller tables join Metrics History on `target` and `date`.

  Every run returns all months from the HistoryFrom date and updates rows by target and month, so a late correction by Ahrefs reaches the tables on the next run.
  The connector loads monthly counts only, not the lists of keywords or referring domains. Every request costs at least 50 Ahrefs API units,
  and the cost grows with every month of history.

  The connector is published in OWOX/owox-community-connectors. Install it from there, or take it as the base for your own connector:
  https://github.com/OWOX/owox-community-connectors/tree/main/connectors/ahrefs-site-explorer

  Definitions below follow its version 1.0.0 at commit e5085cb58.
tags: ["owox", "index", "connector", "ahrefs-site-explorer"]
type: "index"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/tree/e5085cb58872d79d194a109104c0591695ef8794/connectors/ahrefs-site-explorer"
    title: "OWOX community connectors — Ahrefs Site Explorer connector"
    last_modified: 2026-12-10
---

<!-- OWOX:GENERATED:START — regenerated on export, do not edit inside this block -->

**Authors:** [Ievgen Krasovytskyi](https://github.com/ikrasovytskyi)

| Data Mart | Fields | Last updated | Description |
|-----------|--------|--------------|-------------|
| [Keywords History](./keywords-history.md) | 5 | 2026-12-14 | Monthly number of organic keywords of one domain by position bucket, all countries: positions 1 to 3, 4 to 10, and 11 or lower. |
| [Metrics History](./metrics-history.md) | 4 | 2026-12-14 | Monthly estimated organic traffic and traffic cost of one domain, all countries. |
| [Referring Domains History](./referring-domains-history.md) | 3 | 2026-12-14 | Monthly number of live referring domains of one domain, with no quality filter. |

# Example Questions

- How did the estimated organic traffic of my domain and its competitors change month by month?
- Did the number of keywords in the top 3 grow after the number of referring domains grew?
- What is the estimated cost of my organic traffic compared with each competitor this year?

# Explore this model

**[▶ Explore on canvas](https://model.owox.com/?okf=https://github.com/OWOX/models/tree/main/bundles/sources/ahrefs-site-explorer)**

One click opens this model in a free OWOX canvas you can poke around in — no account needed.

<!-- OWOX:GENERATED:END -->

## Model preview

![Ahrefs Site Explorer data model diagram](../../res/screens/sources/ahrefs-site-explorer.svg)
