---
title: "Claude Code et Codex : vers l'agent factory"
slug: "claude-code-et-codex-vers-l-agent-factory"
date: 2026-12-24T07:00:38+00:00
draft: false
author: "Arnaud Hatzenbuhler"
description: "Un protocole ouvert (UHP) permet à Claude Code et Codex de collaborer, se relire et résoudre leurs conflits sans humain."
tags:
  - ai
  - automation
  - open-source
  - platform-engineering
  - ci-cd
series:
  - Veille techno
series_order: 212
showTableOfContents: true
---

## Quand les agents de code commencent à se parler entre eux

L'automatisation du développement logiciel franchit une nouvelle étape : au lieu d'utiliser un seul agent IA pour coder, on peut désormais orchestrer plusieurs agents qui planifient, implémentent, relisent et corrigent le travail des autres, sans supervision humaine à chaque étape.

## Ce que dit l'article

L'article de Daily Dose of DS décrit la construction d'un "software factory" basé sur deux agents, Claude Code et Codex, capables de :

- planifier une tâche ensemble,

- implémenter le code,

- se relire mutuellement,

- résoudre leurs propres conflits de merge.

Tout ça déclenché à partir d'un seul message de chat. La brique technique derrière ça, c'est HarnessRouter, un outil open-source, qui s'appuie sur l'Unified Harness Protocol (UHP), un standard ouvert donnant une interface commune à différents harnesses d'agents. Concrètement, chaque étape du workflow peut utiliser un harness différent sans réécriture. Les auteurs ont testé l'ensemble sur deux tickets réels (une fonctionnalité de recherche et un dark mode) implémentés en parallèle sur la même application.

## Mon avis

Le point intéressant n'est pas tant "les agents codent seuls" — on en a déjà vu des variantes — mais l'approche d'interopérabilité via un protocole commun. C'est exactement le problème qu'on a résolu côté infra avec des standards comme CNI ou CSI : sans contrat commun, chaque outil devient un silo, et toute évolution impose une réécriture complète.

Pour une équipe Platform Engineering, ce genre de standard change la donne : on peut imaginer brancher plusieurs harnesses d'agents dans un pipeline CI/CD existant, sans dépendre d'un seul fournisseur ou d'un seul format d'agent. C'est ce type de brique d'abstraction qui rend l'automatisation IA réellement industrialisable, au-delà du POC de démo. Reste à voir comment ça tient en charge réelle, avec du code legacy complexe et des reviews humaines qui gardent un droit de veto.

## Source

https://blog.dailydoseofds.com/p/build-an-ai-software-factory-with
