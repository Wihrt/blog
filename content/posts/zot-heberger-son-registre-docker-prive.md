---
title: "Zot : héberger son registre Docker privé"
slug: "zot-heberger-son-registre-docker-prive"
date: 2026-12-14T07:00:38+00:00
draft: false
author: "Arnaud Hatzenbuhler"
description: "Zot est un registre OCI-native self-hosted en un binaire, sans base de données, avec GC automatisé."
tags:
  - docker
  - self-hosted
  - open-source
  - automation
  - ci-cd
series:
  - Veille techno
series_order: 206
showTableOfContents: true
---

## Le problème des registres privés

Docker Hub limite les repos privés gratuits à un seul, et rate-limite les pulls anonymes. Pour une équipe qui gère plusieurs images privées en interne, ça devient vite un frein. L'article présenté explore une alternative self-hosted : Zot, un registre de conteneurs OCI-native.

## Ce que dit l'article

Zot se distingue par sa simplicité d'installation : un seul binaire, un fichier de config JSON, aucune base de données externe à provisionner ou maintenir. L'auteur partage sa configuration concrète :

- garbage collection déclenché toutes les heures

- tags `latest` et versions semver conservés indéfiniment

- tags CI préfixés `sha-` supprimés automatiquement après 24h

- authentification via htpasswd ou API keys

- modèle d'accès deny-by-default, sauf pour un compte admin

Ce découpage permet de garder un historique propre sans ménage manuel, tout en évitant l'accumulation de couches inutiles issues des builds CI.

## Mon avis

Ce qui retient l'attention ici, ce n'est pas tant la présence d'un énième registre, mais la logique d'automatisation qui l'accompagne. Un GC qui tourne seul, des règles de rétention basées sur des conventions de nommage CI, une authentification minimaliste mais stricte en un seul fichier : c'est le genre d'outil qui réduit la charge opérationnelle plutôt que de l'ajouter.

Pour une équipe DevOps qui gère déjà beaucoup de composants, chaque brique supplémentaire doit justifier sa complexité. Un binaire unique sans base de données externe simplifie le déploiement, la sauvegarde et la reprise après incident. Associé à une politique de rétention automatisée, ça devient un composant qu'on configure une fois et qu'on oublie, ce qui est exactement l'objectif recherché quand on cherche à automatiser l'infrastructure sans multiplier les points de défaillance.

Reste à voir comment Zot se comporte à plus grande échelle, avec plusieurs milliers d'images et une pression CI/CD soutenue, mais l'approche mérite d'être testée pour des besoins privés de taille moyenne.

Source : https://medium.com/@george.benjamin.lopez/zot-self-hosting-a-private-docker-registry-e951cf78348c
