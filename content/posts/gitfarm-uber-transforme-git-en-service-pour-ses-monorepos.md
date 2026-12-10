---
title: "GitFarm : Uber transforme Git en service pour ses monorepos"
slug: "gitfarm-uber-transforme-git-en-service-pour-ses-monorepos"
date: 2026-12-10T07:00:38+00:00
draft: false
author: "Arnaud Hatzenbuhler"
description: "Uber remplace les clones Git locaux par une API gRPC avec checkouts préchauffés, réduisant la latence de 15 min à 500 ms."
tags:
  - git
  - platform-engineering
  - automation
  - ci-cd
series:
  - Veille techno
series_order: 204
showTableOfContents: true
---

## Contexte

Gérer des monorepos massifs impose des contraintes que les outils Git classiques ne sont pas conçus pour absorber. Uber a choisi de répondre à ce problème en construisant **GitFarm**, une plateforme interne de Git-as-a-Service, plutôt que d'optimiser les clones locaux indéfiniment.

## Ce que fait GitFarm

GitFarm expose les opérations Git via une **API gRPC**, en s'appuyant sur deux mécanismes clés :

- Des **checkouts préchauffés** (`prewarmed checkouts`) pour éviter de repartir de zéro à chaque requête.
- Des **sandboxes éphémères** pour isoler les opérations sans état persistant côté client.

Les résultats mesurés en production depuis début 2025 sont significatifs :

- Latence de checkout : de **10-15 minutes à moins de 500 ms**.
- Consommation ressources client réduite de **plus de 80 %**.
- Un service de code ownership : **70+ cœurs CPU → 16 cœurs**.
- Un service d'audit de conformité : latence médiane de **110-160 s → 20-30 s**.

La roadmap prévoit des sparse checkouts, des workspaces bare, des sessions plus longues et du mirroring de dépôts. L'usage pour des **workloads d'agents de code** est explicitement mentionné.

## Point de vue

L'intuition derrière GitFarm est simple : traiter Git comme un service à part entière plutôt que comme un outil local que chaque processus doit instancier lui-même. Et c'est précisément là que ça devient pertinent pour les équipes Platform Engineering.

Quand on cherche à industrialiser des pipelines CI/CD ou à faire tourner des agents d'automatisation, **l'accès au code est souvent le goulot d'étranglement invisible**. On optimise le compute, les conteneurs, les caches — et on oublie que cloner un dépôt de plusieurs gigaoctets à chaque job, c'est du temps et des ressources qui s'accumulent.

Centraliser les opérations Git derrière une API `gRPC` avec des checkouts déjà prêts, c'est une approche qui s'inscrit directement dans la logique de réduction des frictions pour l'automatisation. La mention des agents de code dans la roadmap n'est pas anodine : c'est probablement le cas d'usage qui va pousser ce type d'infrastructure au-delà d'Uber.

L'échelle d'Uber reste un prérequis évident pour justifier ce niveau d'investissement. Mais l'idée de concevoir l'accès Git comme une primitive de plateforme — au même titre que les secrets ou les registres d'images — mérite d'être gardée en tête pour toute organisation qui commence à industrialiser sérieusement ses workflows d'automatisation.

## Source

https://www.infoq.com/news/2026/08/uber-gitfarm-git-as-a-service
