---
title: "Flux Schema : validation Kubernetes et catalogue MCP"
slug: "flux-schema-validation-kubernetes-et-catalogue-mcp"
date: 2026-12-29T07:00:38+00:00
draft: false
author: "Arnaud Hatzenbuhler"
description: "Plugin Flux validant les manifests via JSON Schema/CEL, avec catalogue de schémas exposé en serveur MCP pour agents GitOps."
tags:
  - kubernetes
  - gitops
  - ci-cd
  - ai
  - cli
series:
  - Veille techno
series_order: 216
showTableOfContents: true
---

## Contexte

Valider des manifests Kubernetes avant qu'ils n'atteignent le cluster reste un chantier mal outillé dans beaucoup de pipelines. Les erreurs de schéma ou de configuration passent en PR, et c'est souvent le cluster de staging qui joue le rôle de filet. Flux Schema cherche à corriger ça avec une approche plus rigoureuse.

## Ce que fait Flux Schema

Flux Schema est un plugin pour le CLI Flux qui apporte plusieurs fonctionnalités distinctes :

- **Validation stricte** via JSON Schema et règles CEL, avec les mêmes sémantiques d'évaluation que l'API server Kubernetes.
- **Ecosystem Schema Catalog** : un catalogue CDN de ~9 000 schémas couvrant 100+ projets CNCF et cloud providers, rafraîchi quotidiennement depuis les releases upstream.
- **Gestion des secrets SOPS** : le plugin est capable de traiter des secrets chiffrés sans les exposer en clair.
- **`flux schema explain`** : équivalent de `kubectl explain`, utilisable sans accès à un cluster.
- **Intégration CI** via GitHub Actions.
- **Serveur MCP public** : le catalogue est exposé sans authentification pour les agents IA, avec une commande `flux schema discover` pour inventorier un repo GitOps de façon structurée.

## Analyse

L'axe qui mérite attention, ce n'est pas uniquement la validation en PR — c'est déjà une pratique connue, même si souvent mal implémentée. Ce qui est plus intéressant, c'est la décision d'exposer le catalogue comme serveur MCP accessible publiquement.

L'idée derrière : les agents IA qui travaillent sur des repos GitOps s'appuient aujourd'hui sur leurs données d'entraînement pour connaître les schémas Kubernetes et les CRDs. Ces données sont souvent incomplètes ou périmées. En leur donnant accès à un catalogue de schémas réels et à jour, on change le niveau de fiabilité des suggestions générées.

Les benchmarks cités sont parlants : 4/4 tâches réussies avec le serveur MCP contre 1/4 sans, et 57% de tokens consommés en moins. Ce dernier chiffre est souvent sous-estimé dans les discussions sur les agents — moins de tokens, c'est moins de coût et un contexte plus utile.

Pour les équipes plateforme qui commencent à intégrer des agents dans leurs workflows GitOps, ce type d'outil infrastructure — des sources de vérité accessibles par des machines — va devenir aussi important que la doc humaine. `flux schema discover` va dans ce sens en fournissant un inventaire structuré du repo, navigable programmatiquement.

La validation en CI reste le bénéfice immédiat. L'exposition MCP est le pari à plus long terme.

## Source

https://fluxcd.io/blog/2026/07/flux-schema-validation
