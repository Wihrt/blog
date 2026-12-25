---
title: "Postgres LISTEN/NOTIFY : lever la limite de 2 900 writes/s"
slug: "postgres-listen-notify-lever-la-limite-de-2-900-writes-s"
date: 2026-12-25T07:00:38+00:00
draft: false
author: "Arnaud Hatzenbuhler"
description: "Comment le buffering applicatif contourne le verrou global de NOTIFY et atteint 60 000 writes/s sur un seul serveur Postgres."
tags:
  - postgresql
  - database
  - automation
  - platform-engineering
series:
  - Veille techno
series_order: 214
showTableOfContents: true
---

## Contexte

Postgres LISTEN/NOTIFY est souvent écarté trop vite pour des architectures event-driven ou des workflows d'automatisation. Sa réputation de faible scalabilité le reléguait aux cas d'usage triviaux. Un article de DBOS creuse le problème et propose une solution qui change le rapport de force.

## Ce que dit l'article

Le plafond de ~2 900 writes/seconde de NOTIFY n'est pas une fatalité matérielle : il vient d'un **verrou exclusif global** (`AsyncQueueLock`) pris à chaque transaction contenant un `NOTIFY`. Ce verrou garantit que les notifications sont émises dans l'ordre des commits — une garantie forte, mais qui empêche toute optimisation de type group commit et sérialise l'ensemble des transactions concernées.

La solution proposée : **bufferiser les notifications en mémoire** côté applicatif et les flusher par batch. Le verrou global n'est acquis qu'une fois par batch, et non plus à chaque écriture. Un mécanisme de fallback par polling compense les notifications potentiellement perdues en cas de crash du process.

Les résultats mesurés : **60 000 stream writes/seconde sur un seul serveur Postgres**, avec une latence de 15 à 100ms — soit un gain d'un facteur 20 par rapport au comportement par défaut.

## Analyse

L'intérêt de cette approche dépasse la performance brute. Pour des équipes DevOps ou Platform Engineering qui cherchent à automatiser des workflows internes — triggers sur des événements de base, coordination de jobs, fan-out léger — LISTEN/NOTIFY redevient une option à considérer sérieusement.

L'alternative habituelle consiste à introduire un broker externe : Redis Pub/Sub, Kafka, ou un équivalent. Ces outils sont justifiés à grande échelle, mais ils ajoutent de la surface opérationnelle : déploiement, monitoring, failover, coût cognitif pour les équipes. Si Postgres est déjà dans la stack, contourner sa limite structurelle par du buffering applicatif plutôt qu'en ajoutant un composant est une décision d'ingénierie défendable.

C'est aussi un rappel utile : avant de sortir un nouvel outil, vaut le coup de comprendre précisément pourquoi l'outil existant est limité. La contrainte est parfois moins fondamentale qu'elle n'y paraît.

## Source

https://www.dbos.dev/blog/postgres-listen-notify-scalability
