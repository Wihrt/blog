---
title: "Cilium 1.20 : plus d'automatisation et d'extensibilité"
slug: "cilium-1-20-plus-d-automatisation-et-d-extensibilite"
date: 2026-12-21T07:00:38+00:00
draft: false
author: "Arnaud Hatzenbuhler"
description: "Gateway API v1.6, plugins datapath, ztunnel et binaire CNI allégé : ce qu'apporte Cilium 1.20 aux équipes Platform."
tags:
  - cilium
  - kubernetes
  - networking
  - security
  - platform-engineering
series:
  - Veille techno
series_order: 211
showTableOfContents: true
---

## Cilium 1.20 : automatisation et extensibilité au cœur de la release

Cilium 1.20 est disponible. C'est une release qui couvre un spectre large — Gateway API, sécurité, opérationnel, scalabilité — et qui mérite qu'on s'y attarde, surtout pour les équipes qui gèrent des clusters à taille réelle.

## Ce que contient cette release

Le support Gateway API passe de v1.4 à v1.6, avec trois ajouts notables :

- **ExternalAuth filters** : authentification pré-requête avant que le trafic atteigne le backend.
- **TCPRoute/UDPRoute** : gestion du trafic non-HTTP directement via la Gateway API.
- **ListenerSets** : délégation de gateway en contexte multi-tenant.

Côté réseau, l'IPAM ENI supporte maintenant IPv6 sur AWS (beta), et un **système de plugins datapath** permet aux cloud providers d'étendre le chemin eBPF de Cilium sans avoir à forker le projet. C'est une décision d'architecture importante pour la maintenabilité à long terme.

Sécurité : intégration du `ztunnel` sidecarless via tunnels HBONE, support `ClusterNetworkPolicy` Kubernetes, et une nouvelle entité `cluster-mesh` pour les politiques cross-cluster.

Opérationnel : le binaire `cilium-cni` passe de 76 Mo à 16 Mo — une réduction de 80% qui simplifie les déploiements sur des fleets importantes. Le support MCS-API pour la découverte de services cross-cluster passe en stable. La distribution topologique avec `PreferSameZone` et `PreferSameNode` arrive nativement. Enfin, l'agrégation des BPF policy-map pour les identités `world`/`remote-node` réduit la pression sur les maps à grande échelle.

## Pourquoi c'est pertinent pour une équipe Platform

La tendance de fond de cette release, c'est l'automatisation. Pas l'automatisation comme mot d'ordre marketing, mais comme résultat concret de choix d'ingénierie.

La sélection automatique `netkit`/`veth` selon le kernel installé évite de gérer des cas particuliers dans les pipelines de déploiement sur des fleets avec des versions de kernel hétérogènes. Le plugin datapath extensible permet aux providers de s'adapter sans diverger du projet upstream — ce qui réduit la dette de maintenance à long terme. La distribution topologique native retire une couche de configuration manuelle pour optimiser la latence.

Pour une équipe Platform Engineering, chaque feature qui supprime un cas manuel à gérer est un gain réel : moins de drift de configuration, moins d'exceptions dans les runbooks, moins de surface de friction pour les équipes applicatives qui consomment la plateforme.

Cilium 1.20 ne révolutionne pas la stack réseau Kubernetes. Mais il la rend plus opérable, et c'est souvent ce qui fait la différence entre un outil qu'on subit et un outil qu'on choisit.

**Source** : https://isovalent.com/blog/post/cilium-1-20
