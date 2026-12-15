---
title: "RSCode : VS Code réécrit en Rust par l'IA"
slug: "rscode-vs-code-reecrit-en-rust-par-l-ia"
date: 2026-12-15T07:00:38+00:00
draft: false
author: "Arnaud Hatzenbuhler"
description: "RSCode reconstruit VS Code en Rust natif sur GPUI, plus rapide et léger, porté par des agents IA."
tags:
  - rust
  - ai
  - open-source
  - automation
  - platform-engineering
series:
  - Veille techno
series_order: 207
showTableOfContents: true
---

## Un portage Rust de VS Code, écrit par des agents IA

VS Code reste l'éditeur dominant, mais son empreinte mémoire et ses temps de démarrage sont un point de friction connu pour qui travaille sur de gros dépôts. RSCode propose une approche radicale : reconstruire VS Code 1.150.0 en natif sur GPUI, tout en conservant l'extension host original (sur Bun) pour les extensions non modifiées.

## Ce que dit le projet

Les chiffres communiqués par l'auteur sont parlants :

- Ouverture de 21 627 fichiers en 1.9s, contre 12.6s pour VS Code et 2.7s pour Zed

- Pic mémoire à 199 MiB, contre 1153 MiB pour VS Code

- 442 composants portés 1:1 avec l'upstream

- AI, télémétrie et support remote volontairement exclus

- Build disponible pour macOS et Linux, Windows en cours

Point notable : l'intégralité du portage a été réalisée par des agents IA, en 1997 sessions, pour un coût annoncé de 10 434$. Les extensions existantes continuent de tourner telles quelles, sans modification, grâce au maintien de l'extension host historique.

## Ce que ça implique pour les équipes DevOps/Platform

Le gain de performance est réel, mais ce qui mérite surtout l'attention, c'est la méthode. Porter un IDE entier, avec sa complexité et son écosystème d'extensions, en confiant le travail à des agents IA tout en trackant coût et nombre de sessions, c'est un signal concret sur ce que l'automatisation peut faire face à du legacy massif.

C'est exactement le type de réflexe qu'on cherche à appliquer côté infra : identifier les tâches répétitives ou les portages lourds, et voir où l'automatisation, IA ou non, peut réduire le travail manuel sans tout casser. Le choix de RSCode de garder l'extension host intact plutôt que de tout réécrire est aussi une leçon de pragmatisme transposable à nos propres migrations d'outils internes.

Reste à voir comment le projet tiendra dans la durée, notamment sur la maintenance face aux futures versions de VS Code.

Source : https://github.com/rokartur/rscode
