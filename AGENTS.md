---
title: "LLM Wiki Schema & Agent Instructions — Kripto-Kurs/.github"
repo: "Kripto-Kurs/.github"
organization: "Kripto-Kurs"
type: schema
languages: [en, az]
tags: [llm-wiki, schema, agents, kripto-kurs, cryptography, github-profile]
created: 2026-12-20
updated: 2026-12-20
---

# `AGENTS.md` — `Kripto-Kurs/.github` LLM Wiki Schema

> Navigation / Naviqasiya: [Wiki Index](wiki/index.md) · [Overview](wiki/overview.md) · [Raw Sources](wiki/raw/README.md) · [Activity Log](wiki/log.md) · [Claude Schema](CLAUDE.md)

---

## 🇬🇧 English

### Purpose
This schema defines Layer 3 of the Karpathy-style LLM Wiki for `Kripto-Kurs/.github`, governing how agents maintain [wiki/](wiki/index.md) without modifying immutable Layer 1 files.

### 3-Layer Architecture
1. **Layer 1 — Raw Sources (Immutable):** Cataloged in [wiki/raw/README.md](wiki/raw/README.md) and never modified:
   - [README.md](README.md)
   - [profile/README.md](profile/README.md)
2. **Layer 2 — The Wiki (Compiled Knowledge):** Bilingual (EN + AZ) Obsidian pages under `wiki/`:
   - [wiki/index.md](wiki/index.md) (`type: index`) — Master catalog and graph hub
   - [wiki/overview.md](wiki/overview.md) (`type: overview`) — OER Cryptography & Blockchain course mission and 10-module curriculum overview
   - [wiki/entities/organization-profile.md](wiki/entities/organization-profile.md) (`type: entity`) — Inventory of `README.md`, `profile/README.md`, badges, modules, and tech stack
   - [wiki/concepts/community-and-governance.md](wiki/concepts/community-and-governance.md) (`type: concept`) — GitHub `.github` behavior, Open Educational Resource (OER) positioning, and absent community health files
   - [wiki/syntheses/org-ecosystem-map.md](wiki/syntheses/org-ecosystem-map.md) (`type: synthesis`) — Cross-repository synthesis across `.github`, `Kripto-Kurs.github.io`, and `Kripto-Kurs`
   - [wiki/raw/README.md](wiki/raw/README.md) (`type: raw-index`) — Immutable Layer 1 inventory
   - [wiki/log.md](wiki/log.md) (`type: log`) — Chronological activity log
3. **Layer 3 — The Schema:** `AGENTS.md` (this file) and [CLAUDE.md](CLAUDE.md).

### Operating Rules
- **100% Grounded:** Document only facts present in [README.md](README.md) and [profile/README.md](profile/README.md). Note explicitly that `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`, `ISSUE_TEMPLATE/`, `PULL_REQUEST_TEMPLATE.md`, `.github/workflows/`, and local image/LaTeX assets do not exist in this repository.
- **Bilingual Parity:** Every `.md` file must provide complete English (`🇬🇧 English`) and Azerbaijani (`🇦🇿 Azərbaycan dili`) content.
- **Obsidian Graph Integrity:** Preserve YAML frontmatter, use relative Markdown links, and verify zero broken links and zero orphan pages.
- **Immutability & Git Safety:** Never modify `README.md` or `profile/README.md`, and do not run `git commit` or `git push`.

---

## 🇦🇿 Azərbaycan dili

### Məqsəd
Bu sxem `Kripto-Kurs/.github` repozitoriyası üçün Karpathy üslublu LLM Vikisinin 3-cü Qatını müəyyən edir və agentlərin dəyişməz Qat 1 fayllarına toxunmadan [wiki/](wiki/index.md) bilik bazasını necə saxlayacağını tənzimləyir.

### 3-Qatlı Arxitektura
1. **Qat 1 — Xam Mənbələr (Dəyişməz):** [wiki/raw/README.md](wiki/raw/README.md) faylında kataloqlaşdırılıb və heç vaxt dəyişdirilmir:
   - [README.md](README.md)
   - [profile/README.md](profile/README.md)
2. **Qat 2 — Viki (Tərtib Edilmiş Bilik):** `wiki/` altındakı ikidilli (EN + AZ) Obsidian səhifələri:
   - [wiki/index.md](wiki/index.md) (`type: index`) — Əsas kataloq və qraf mərkəzi
   - [wiki/overview.md](wiki/overview.md) (`type: overview`) — OER Kriptoqrafiya və Blokçeyn kursunun missiyası və 10 modullu proqram icmalı
   - [wiki/entities/organization-profile.md](wiki/entities/organization-profile.md) (`type: entity`) — `README.md`, `profile/README.md`, nişanlar, modullar və texnoloji yığının inventarı
   - [wiki/concepts/community-and-governance.md](wiki/concepts/community-and-governance.md) (`type: concept`) — GitHub `.github` davranışı, Açıq Təhsil Resursu (OER) modeli və mövcud olmayan icma faylları
   - [wiki/syntheses/org-ecosystem-map.md](wiki/syntheses/org-ecosystem-map.md) (`type: synthesis`) — `.github`, `Kripto-Kurs.github.io` və `Kripto-Kurs` arasında sintez
   - [wiki/raw/README.md](wiki/raw/README.md) (`type: raw-index`) — Dəyişməz Qat 1 inventarı
   - [wiki/log.md](wiki/log.md) (`type: log`) — Xronoloji fəaliyyət jurnalı
3. **Qat 3 — Sxem:** `AGENTS.md` (bu fayl) və [CLAUDE.md](CLAUDE.md).

### İş Qaydaları
- **100% Əsaslandırılmış:** Yalnız [README.md](README.md) və [profile/README.md](profile/README.md) fayllarındakı faktları sənədləşdirin. `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`, `ISSUE_TEMPLATE/`, `PULL_REQUEST_TEMPLATE.md`, `.github/workflows/` və lokal şəkil/LaTeX aktivlərinin bu repozitoriyada olmadığını açıq qeyd edin.
- **İkidilli Bərabərlik:** Hər `.md` faylı tam İngilis (`🇬🇧 English`) və Azərbaycan (`🇦🇿 Azərbaycan dili`) məzmunu təqdim etməlidir.
- **Obsidian Qraf Bütövlüyü:** YAML frontmatter sahələrini qoruyun, nisbi Markdown keçidlərindən istifadə edin və qırıq keçidlərin və yetim səhifələrin olmamasını yoxlayın.
- **Dəyişməzlik və Git Təhlükəsizliyi:** `README.md` və `profile/README.md` fayllarını dəyişməyin, `git commit` və `git push` icra etməyin.
