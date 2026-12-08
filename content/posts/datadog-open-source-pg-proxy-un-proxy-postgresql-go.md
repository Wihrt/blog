---
title: "Datadog open source PG Proxy, un proxy PostgreSQL Go"
slug: "datadog-open-source-pg-proxy-un-proxy-postgresql-go"
date: 2026-12-03T07:00:38+00:00
draft: false
author: "Arnaud Hatzenbuhler"
description: "Datadog publie PG Proxy, un proxy PostgreSQL en Go qui remplace PgBouncer, HAProxy et Envoy."
tags:
  - devops
  - database
  - postgresql
  - go
  - open-source
  - platform-engineering
series:
  - Veille techno
series_order: 202
showTableOfContents: true
---

## Un proxy PostgreSQL pour remplacer trois outils

Gérer l'accès à PostgreSQL à grande échelle demande en général plusieurs briques : un pooler de connexions, un load balancer, parfois un proxy applicatif. Datadog a choisi de consolider tout ça dans un seul outil, PG Proxy, désormais open source et écrit en Go.

## Ce que fait PG Proxy

L'outil remplace la combinaison PgBouncer + HAProxy + Envoy que Datadog utilisait auparavant. Ses points clés :

- transaction pooling, avec support des prepared statements nommés
- utilisation de plusieurs cores CPU par instance, contrairement à PgBouncer qui reste mono-thread
- routing dynamique optionnel : les transactions en lecture seule partent vers les replicas, les écritures vers le primary
- changement de backend pilotable de façon centralisée, sans dépendre du déploiement des équipes applicatives
- authentification et télémétrie branchées via des hooks

Datadog fait tourner PG Proxy devant des milliers d'hôtes PostgreSQL en production.

## Mon avis

Le point le plus intéressant n'est pas la performance per se, mais la simplification opérationnelle. Avoir un seul composant pour le pooling, le routing et l'accès, plutôt que trois outils à coordonner, réduit mécaniquement la surface de pannes et de configuration à maintenir.

Le routing dynamique change aussi la donne côté migrations : pouvoir basculer un backend centralement, sans attendre que chaque équipe applicative redéploie son client, enlève un goulot d'étranglement classique en platform engineering. Les hooks d'authentification et de télémétrie vont dans le même sens : on garde le contrôle sur l'intégration avec son stack existant (observabilité, secrets) sans forker le proxy.

Pour une équipe plateforme qui gère déjà PostgreSQL à l'échelle, ça vaut le coup d'évaluer PG Proxy comme remplacement progressif de PgBouncer/HAProxy, surtout si le multi-core et le read/write splitting sont des besoins réels plutôt que du confort.

Source : https://www.datadoghq.com/blog/open-source-pg-proxy
