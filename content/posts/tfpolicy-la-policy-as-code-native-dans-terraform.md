---
title: "tfpolicy : la policy-as-code native dans Terraform"
slug: "tfpolicy-la-policy-as-code-native-dans-terraform"
date: 2026-12-28T07:00:38+00:00
draft: false
author: "Arnaud Hatzenbuhler"
description: "HashiCorp lance tfpolicy en beta : gouvernance Terraform en HCL, sans Sentinel ni OPA, avec checks post-déploiement."
tags:
  - terraform
  - devops
  - platform-engineering
  - security
series:
  - Veille techno
series_order: 215
showTableOfContents: true
---

## Contexte

La gouvernance de l'infrastructure est un sujet récurrent dans les équipes Platform Engineering : comment appliquer des règles de conformité sans ralentir les équipes, sans multiplier les outils, sans créer une dette d'outillage difficile à maintenir ? HashiCorp tente d'y répondre avec `tfpolicy`, désormais en beta publique.

## Ce que propose tfpolicy

`tfpolicy` est un framework de policy-as-code intégré nativement à Terraform. Les règles de gouvernance s'écrivent en **HCL**, le même langage que l'infrastructure elle-même. Pas de Sentinel, pas d'OPA, pas de langage supplémentaire à apprendre ou de toolchain tiers à maintenir.

Les capacités clés annoncées :

- **Évaluation des relations entre ressources** : les règles peuvent prendre en compte le contexte, pas seulement les attributs isolés.
- **Récupération de données externes** à l'évaluation, pour des politiques dynamiques.
- **Blocage de providers et modules non approuvés** avant déploiement.
- **Checks post-déploiement** sur l'état réel de l'infrastructure, et non uniquement sur le plan Terraform.
- Support des **workflows assistés par IA** pour écrire ou convertir des politiques.

HashiCorp précise que Sentinel et OPA restent supportés. `tfpolicy` est positionné comme une option moins coûteuse en friction pour les équipes déjà standardisées sur Terraform.

## Analyse

L'intention derrière `tfpolicy` rejoint une conviction simple : plus un outil est coûteux à utiliser, moins il est utilisé. La gouvernance qui vit dans un langage séparé, dans un pipeline séparé, maintenue par une équipe différente — elle finit souvent contournée ou ignorée.

Ramener les règles de conformité dans le même fichier, avec le même langage, dans le même workflow, c'est une façon pragmatique de réduire ce coût. Ce n'est pas révolutionnaire sur le principe, mais l'exécution compte.

La feature la plus intéressante à regarder de près est probablement celle des **checks post-déploiement sur l'état réel**. La plupart des outils de policy-as-code travaillent sur le plan, pas sur l'infrastructure en place. Intégrer une vérification de drift ou de conformité live dans le cycle Terraform ouvre un périmètre plus large : audit continu, détection de dérive, conformité opérationnelle — pas seulement à l'apply.

Pour des équipes avec des stacks multi-outils ou des besoins de gouvernance complexes, OPA et Sentinel gardent leur pertinence. Mais pour une équipe 100% Terraform qui cherche à poser des garde-fous sans ajouter de couche, `tfpolicy` mérite d'être évalué sérieusement.

## Source

https://devops.com/hashicorp-introduces-tfpolicy-a-native-policy-framework-for-terraform
