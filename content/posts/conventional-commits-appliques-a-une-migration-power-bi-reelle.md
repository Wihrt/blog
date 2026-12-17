---
title: "Conventional Commits appliqués à une migration Power BI réelle"
slug: "conventional-commits-appliques-a-une-migration-power-bi-reelle"
date: 2026-12-17T07:00:38+00:00
draft: false
author: "Arnaud Hatzenbuhler"
description: "Retour d'expérience sur les Conventional Commits hors contexte logiciel classique, entre discipline et automatisation CI/CD."
tags:
  - git
  - ci-cd
  - devops
  - platform-engineering
  - automation
series:
  - Veille techno
series_order: 209
showTableOfContents: true
---

## Contexte

Les Conventional Commits existent depuis longtemps, mais leur adoption reste inégale dans les équipes. Ce retour d'expérience les ancre dans un cas concret — une migration de dashboards Power BI vers GitHub — ce qui change la perspective habituelle centrée sur le développement logiciel pur.

## Ce que dit l'article

L'auteur a découvert les Conventional Commits et Conventional Branches via une conférence, puis les a appliqués à une migration réelle. Plusieurs points méritent attention :

- **Adaptation aux sources non-GitHub** : tickets ServiceNow, demandes ad hoc — la convention doit couvrir des cas que le standard ne prévoit pas toujours.
- **Historique comme outil de communication** : un log structuré devient lisible par des parties prenantes non techniques.
- **Releases GitHub enrichies** : les noms de branches structurés alimentent directement les notes de release automatiques.
- **Conseil d'adoption** : commencer sur un side project pour construire les réflexes avant de scaler.

## Analyse

Derrière la question de la convention se cache une question plus fondamentale : qu'est-ce qu'on veut automatiser ?

Un historique de commits structuré, c'est de l'infrastructure de données. Il permet de générer des changelogs sans effort, de conditionner des pipelines CI/CD sur le type de changement (`feat`, `fix`, `chore`...), et de produire des releases versionnées sans intervention manuelle. Ce n'est pas une question de propreté ou d'esthétique — c'est un contrat machine-lisible sur l'intention du changement.

Ce qui est intéressant dans ce retour, c'est l'extension à des contextes non-logiciels : migrations de dashboards, scripts d'infrastructure, configurations. Dès qu'il y a du versioning Git, la convention s'applique et les gains sont identiques. Les équipes Platform Engineering qui gèrent des dépôts d'IaC ou de configuration ont tout à y gagner.

La vraie barrière à l'adoption n'est pas technique — c'est l'habitude. D'où le conseil de commencer petit, qui reste le plus pragmatique.

## Source

https://allthingsopen.org/articles/conventional-commits-worth-discipline-real-world-migrations
