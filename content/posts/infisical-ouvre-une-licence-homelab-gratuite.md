---
title: "Infisical ouvre une licence homelab gratuite"
slug: "infisical-ouvre-une-licence-homelab-gratuite"
date: 2026-12-16T07:00:38+00:00
draft: false
author: "Arnaud Hatzenbuhler"
description: "Infisical propose une licence homelab gratuite incluant SSO, rotation et secrets dynamiques."
tags:
  - security
  - self-hosted
  - homelab
  - open-source
  - automation
series:
  - Veille techno
series_order: 208
showTableOfContents: true
---

## Une licence pensée pour les self-hosters

Infisical, l'outil de gestion de secrets open-source, lance un programme de licence homelab gratuite destiné aux personnes qui self-host leur infrastructure. L'idée : donner accès à quasiment toutes les fonctionnalités premium, sans frais, pour un usage non commercial.

## Ce qui est inclus

La licence couvre jusqu'à dix identités, humaines ou machines, et inclut :

- SSO

- rotation de secrets

- secrets dynamiques

- point-in-time recovery

- workflows d'approbation

- honey tokens

- scanning de secrets

Seules certaines fonctionnalités pensées pour les grandes organisations restent exclues du périmètre. Pour obtenir une clé, il faut self-hoster Infisical, rejoindre le forum communautaire et passer un examen de certification. La licence est valable un an et se renouvelle via une nouvelle certification.

## Pourquoi ça compte pour les équipes Platform/DevOps

La gestion des secrets reste un point de friction classique dans les homelabs et les petites infras : soit on bricole avec des fichiers `.env` mal protégés, soit on paye pour un SaaS, soit on déploie un Vault qu'on maîtrise à moitié. Avoir une solution complète, avec rotation et secrets dynamiques inclus, change la donne pour qui veut construire des pipelines CI/CD propres sans budget dédié.

Le mécanisme d'accès — forum communautaire plus certification — est aussi intéressant d'un point de vue produit. Ça filtre les usages sans juste ériger un mur payant, et ça pousse à comprendre l'outil avant de le mettre en prod perso. Pour qui cherche à automatiser la gestion des secrets dans un contexte self-hosted, c'est clairement le genre de ressource à tester.

Source : https://infisical.com/blog/infisical-homelab-license
