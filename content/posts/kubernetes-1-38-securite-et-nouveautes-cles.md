---
title: "Kubernetes 1.38 : sécurité et nouveautés clés"
slug: "kubernetes-1-38-securite-et-nouveautes-cles"
date: 2026-12-07T07:00:38+00:00
draft: false
author: "Arnaud Hatzenbuhler"
description: "Kubernetes 1.38 apporte 69 améliorations, dont 18 liées à la sécurité : cgroups writables, isolation réseau, seccomp via OCI."
tags:
  - kubernetes
  - security
  - devops
  - platform-engineering
  - automation
series:
  - Veille techno
series_order: 202
showTableOfContents: true
---

## Kubernetes 1.38 : ce qui change côté sécurité

Chaque nouvelle version de Kubernetes apporte son lot de changements, mais celle-ci mérite une attention particulière côté sécurité : 69 améliorations au total, dont 18 ayant un impact direct sur la posture de sécurité des clusters.

## Les nouveautés à retenir

Plusieurs features entrent en phase alpha dans cette version :

- des cgroups writables pour des containers non privilégiés, ce qui évite de recourir au mode privileged dans certains cas d'usage ;

- une isolation réseau native des Pods via le champ `podNetwork: Isolated` ;

- la distribution de profils seccomp depuis des registries OCI ;

- la compression des objets stockés dans etcd.

D'autres fonctionnalités passent en beta ou en stable, confirmant la trajectoire de durcissement sécuritaire des dernières releases. Un point important à ne pas rater lors de la montée de version : le remplacement de SPDY par WebSockets, déjà engagé depuis plusieurs versions, devient stable et ne peut plus être désactivé. Ça peut nécessiter une revue des policies RBAC existantes.

## Mon avis

La distribution des profils seccomp via des registries OCI est, à mon sens, le changement le plus structurant de cette liste. Ça permet de traiter les profils de sécurité comme n'importe quel artefact : versionnés, poussés dans un registry, tirés au moment du déploiement. Pour une équipe plateforme, c'est un pas de plus vers une automatisation propre de la sécurité, sans dépendre de ConfigMaps gérées à la main ou de scripts maison pour synchroniser les profils entre clusters.

Combiné à un flux GitOps, ça permet d'imaginer un pipeline où le profil seccomp est versionné avec l'application elle-même, testé en CI, puis déployé automatiquement. C'est le genre de brique qui, une fois en place, réduit significativement la friction entre équipes sécurité et équipes plateforme.

Source : https://webflow.sysdig.com/blog/kubernetes-1-38-new-security-features
