---
title: "Peec AI"
description: |
  What the OWOX Data Marts Peec AI connector loads for one Peec AI project: how visible your brand and its competitors are in AI answers,
  and which sources those answers use.
  [Projects](./projects.md) lists the company's projects and [Brands](./brands.md) the brands tracked in the project, your own and its competitors.
  [Brands Report Daily](./brands-report-daily.md) gives each brand's visibility, share of voice, sentiment, position and win rate by day and AI model channel,
  and joins Brands on `brand_id`. [Domains Report Daily](./domains-report-daily.md) is the cited domains by day and channel,
  [URLs Report Daily](./urls-report-daily.md) the cited pages by day, and [URLs Mentioning Brand Daily](./urls-mentioning-brand-daily.md)
  the cited pages that mention your own brand, which join URLs Report Daily on `date` and `url`.

  Visibility, share of voice and win rate are ratios from 0 to 1, and sentiment is a score from 0 to 100. To add up several days,
  use the count, total and sum columns instead of averaging the daily ratios; share of voice has no raw counts.
  The connector reads the report endpoints only, not prompts, chats or answers. URLs Mentioning Brand Daily needs the OwnBrandId parameter.

  The connector is published in OWOX/owox-community-connectors. Install it from there, or take it as the base for your own connector:
  https://github.com/OWOX/owox-community-connectors/tree/main/connectors/peec-ai

  Definitions below follow its version 1.0.1 at commit c3dfd9e36.
tags: ["owox", "index", "connector", "peec-ai"]
type: "index"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/tree/c3dfd9e361020a0bf4921cf5ff82cc3d7ca8764d/connectors/peec-ai"
    title: "OWOX community connectors — Peec AI connector"
    last_modified: 2026-12-14
---

<!-- OWOX:GENERATED:START — regenerated on export, do not edit inside this block -->

**Authors:** [Ievgen Krasovytskyi](https://github.com/ikrasovytskyi)

| Data Mart | Fields | Last updated | Description |
|-----------|--------|--------------|-------------|
| [Brands](./brands.md) | 5 | 2026-12-14 | Brands tracked in the project: your own brand and its competitors, one row per brand, with their aliases and domains. |
| [Brands Report Daily](./brands-report-daily.md) | 17 | 2026-12-14 | Brand metrics by day and AI model channel: visibility, share of voice, sentiment, position and win rate, with the raw counts to re-aggregate. |
| [Domains Report Daily](./domains-report-daily.md) | 10 | 2026-12-14 | Source domains cited in AI answers, by day and AI model channel: citations, retrievals and the share of chats that retrieved the domain, with the domain's classification and the brands mentioned alongside it. |
| [Projects](./projects.md) | 2 | 2026-12-14 | Projects of the Peec AI company, one row per project. |
| [URLs Mentioning Brand Daily](./urls-mentioning-brand-daily.md) | 9 | 2026-12-14 | Source pages by day that mention your own brand: the third-party pages about you that AI answers use. |
| [URLs Report Daily](./urls-report-daily.md) | 10 | 2026-12-14 | Source pages by day: which URLs AI answers retrieved and cited, with their page type and the brands mentioned alongside. |

# Example Questions

- How did the visibility and share of voice of my brand compare with each competitor by AI model channel this month?
- Which domains and pages do AI answers cite most, and which of them mention my brand?
- In which AI model channels does my brand rank first most often?

# Explore this model

**[▶ Explore on canvas](https://model.owox.com/?okf=https://github.com/OWOX/models/tree/main/bundles/sources/peec-ai)**

One click opens this model in a free OWOX canvas you can poke around in — no account needed.

<!-- OWOX:GENERATED:END -->

## Model preview

![Peec AI data model diagram](../../res/screens/sources/peec-ai.svg)
