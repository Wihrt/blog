---
title: "HAR : orchestrer des agents de coding avec isolation git"
slug: "har-orchestrer-des-agents-de-coding-avec-isolation-git"
date: 2026-12-11T07:00:38+00:00
draft: false
author: "Arnaud Hatzenbuhler"
description: "HAR isole chaque agent de code dans son worktree git, valide les résultats et offre un dashboard local pour la flotte d'agents."
tags:
  - ai
  - git
  - automation
  - platform-engineering
  - open-source
  - observability
series:
  - Veille techno
series_order: 205
showTableOfContents: true
---

## Contexte

Les agents de code prolifèrent — Claude Code, Cursor, Codex — mais les workflows qui les orchestrent restent souvent bricolés. Configs dispersées, collisions entre agents parallèles, absence de traçabilité : les équipes qui tentent de passer à l'échelle se heurtent rapidement aux mêmes limites.

## Ce que fait HAR

HAR est un framework open-source, CLI et serveur MCP, conçu pour exécuter des workflows de coding multi-agents de façon structurée. Les points clés :

- **Isolation par agent** : chaque agent dispose de son propre worktree git, sa branche dédiée, ses ports et sa base de données. Pas de collision, pas d'état partagé non maîtrisé.
- **Validation déterministe** : des gates lient les résultats produits au code exact qui les a générés. Fini les artefacts flottants sans provenance claire.
- **Artefacts de preuve** : les reviewers disposent d'éléments vérifiables, ce qui facilite l'intégration de ces workflows dans des processus de validation existants.
- **Mission Control local** : un dashboard pour observer l'ensemble de la flotte d'agents en temps réel.
- **Agnostique** : compatible avec tout agent MCP — Claude Code, Cursor, Codex, et d'autres.

L'ambition affichée : remplacer les configs éparpillées (`README`, `CLAUDE.md`, fichiers CI) par un seul contrat versionné et commité.

## Avis

La direction est bonne. Automatiser avec des agents, c'est une chose. Automatiser de façon reproductible, traçable et observable, c'en est une autre.

L'isolation par worktree git est une réponse directe à un problème concret : quand plusieurs agents travaillent en parallèle sur un même repo, les conflits et les états incohérents arrivent vite. Donner à chaque agent un espace propre, c'est une décision d'architecture saine.

La partie observabilité locale mérite attention. Dans beaucoup d'équipes, le monitoring des workflows automatisés est l'angle mort. On déploie, on espère. Un dashboard de flotte, même local, change la posture opérationnelle.

Pour des équipes Platform Engineering qui veulent exposer des workflows agents à des développeurs, la notion de contrat unique et versionné est aussi une piste sérieuse : ça évite la prolifération de configs ad hoc difficiles à maintenir.

À surveiller sur la durée, notamment sur la robustesse des gates de validation en conditions réelles et la capacité à s'intégrer dans des pipelines CI/CD existants.

## Source

https://www.producthunt.com/products/har
