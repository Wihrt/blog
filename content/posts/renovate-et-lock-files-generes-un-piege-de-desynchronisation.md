---
title: "Renovate et lock files générés : un piège de désynchronisation"
slug: "renovate-et-lock-files-generes-un-piege-de-desynchronisation"
date: 2026-12-18T07:00:38+00:00
draft: false
author: "Arnaud Hatzenbuhler"
description: "Retour d'expérience sur un conflit entre Renovate et un workflow agentique GitHub, résolu par un scope précis."
tags:
  - automation
  - ci-cd
  - devops
  - platform-engineering
  - git
series:
  - Veille techno
series_order: 210
showTableOfContents: true
---

## Introduction

L'automatisation des mises à jour de dépendances avec Renovate est une pratique bien établie. Mais quand on l'intègre dans des contextes plus complexes — comme les workflows agentiques GitHub — des problèmes de synchronisation peuvent apparaître là où on ne les attend pas.

## Ce que documente l'article

L'auteur décrit un cas concret : dans un workflow agentique GitHub, des lock files sont générés automatiquement. Renovate, en faisant son travail, met à jour les SHAs d'actions dans ces fichiers générés — mais ne touche pas les scripts inline qui doivent leur correspondre. La désynchronisation est silencieuse et difficile à détecter.

Un premier correctif instinctif — déclencher un workflow de recompilation sur tout changement de lock file — introduit un bug de rollback : le workflow peut écraser des changements légitimes en cours.

La solution retenue est plus chirurgicale :

- Exclure les lock files **générés** du scope de Renovate via `ignorePaths`
- Laisser Renovate (ou les mises à jour manuelles) modifier uniquement le manifeste source : `.github/aw/actions-lock.json`
- Scoper étroitement le workflow de recompilation pour qu'il ne se déclenche que sur ce fichier source

## Point de vue

Ce type de retour d'expérience illustre un principe fondamental en automatisation : **le périmètre d'action d'un outil est aussi important que l'outil lui-même**. Laisser Renovate agir sur des fichiers générés plutôt que sur la source, c'est introduire une responsabilité ambiguë dans le pipeline — et les responsabilités ambiguës finissent toujours par produire des comportements inattendus.

Pour une équipe Platform Engineering, la leçon est directement applicable : chaque outil d'automatisation doit avoir un domaine clairement délimité. Quand plusieurs outils interagissent sur les mêmes artefacts, la question à poser en premier n'est pas « comment les faire cohabiter » mais « lequel est la source de vérité, et sur quoi ».

L'idée de faciliter l'automatisation via de bons outils est juste — mais elle suppose un découpage précis des responsabilités. Sans ça, on accumule de la dette comportementale qui se manifeste au pire moment.

## Source

https://blog.frankel.ch/github-agentic-workflow-renovate
