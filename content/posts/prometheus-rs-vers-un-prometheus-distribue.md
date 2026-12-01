---
title: "Prometheus.rs : vers un Prometheus distribué"
slug: "prometheus-rs-vers-un-prometheus-distribue"
date: 2026-12-01T09:59:49+00:00
draft: false
author: "Arnaud Hatzenbuhler"
description: "PROM-116 lance Distributed Prometheus.rs, un projet Rust expérimental plus rapide et plus léger pour Prometheus."
tags:
  - rust
  - observability
  - monitoring
  - platform-engineering
  - open-source
series:
  - Veille techno
series_order: 199
showTableOfContents: true
---

## Un projet expérimental, pas un rewrite

La communauté Prometheus vient de merger PROM-116, qui ouvre la voie à un projet expérimental sous le dépôt `prometheus-community/prometheus.rs`. L'objectif : explorer une version distribuée de Prometheus, écrite en Rust, avec un stockage colonnaire. Important à préciser d'entrée : le Prometheus Go historique n'est ni réécrit ni déprécié. Il garde son scope single-node, et reste prioritaire en cas de conflit de design.

## Ce que montrent les premiers prototypes

Les premiers benchmarks publiés dans l'article sont significatifs :

- Mémoire du collector divisée par 30 par rapport au Go classique.
- Décodage 8,1x plus rapide que le format expfmt existant.
- Requêtes PromQL de 4,8x à 24x plus rapides sur des range queries à 100k séries.

L'architecture s'appuie sur des petites crates Rust standalone, avec des garde-fous explicites : binaires séparés, dépendances à sens unique entre les composants. Thanos et Cortex, eux, restent des projets CNCF indépendants, non impactés par cette initiative.

## Pourquoi ça mérite l'attention des équipes plateforme

L'idée derrière ce type de projet, c'est de trouver des outils qui facilitent l'automatisation à grande échelle plutôt que de la complexifier. Une division par 30 de la mémoire collector et des requêtes PromQL accélérées d'un facteur à deux chiffres, ça change concrètement le dimensionnement des clusters d'observabilité sur des volumétries importantes. Moins de ressources à provisionner, moins de tuning manuel sur le long terme, plus de marge pour industrialiser le scaling au lieu de le gérer à la main.

Le choix de garder le Go comme référence single-node et d'isoler le Rust dans des crates séparées avec dépendances à sens unique est une approche saine. Ça évite le piège classique du rewrite qui casse tout l'écosystème existant (exporters, intégrations, alerting). Pour une équipe plateforme, c'est un signal à suivre de près plutôt qu'à adopter immédiatement : le projet est expérimental, mais la direction prise est cohérente avec les besoins réels de scaling horizontal en observabilité.

Source : https://prometheus.io/blog/2026/11/26/exploring-horizontally-scalable-prometheus-in-rust
