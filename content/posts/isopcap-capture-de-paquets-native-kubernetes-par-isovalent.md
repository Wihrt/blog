---
title: "Isopcap : capture de paquets native Kubernetes par Isovalent"
slug: "isopcap-capture-de-paquets-native-kubernetes-par-isovalent"
date: 2026-12-22T07:00:38+00:00
draft: false
author: "Arnaud Hatzenbuhler"
description: "Isovalent lance Isopcap, un outil déclaratif de capture réseau Kubernetes sans SSH ni sidecar, intégré à Cilium."
tags:
  - kubernetes
  - cilium
  - networking
  - platform-engineering
  - observability
series:
  - Veille techno
series_order: 212
showTableOfContents: true
---

## Introduction

Le diagnostic réseau dans Kubernetes reste l'un des exercices les plus fastidieux des opérations day-2. Isovalent, l'entreprise derrière Cilium, publie Isopcap : un outil de capture de paquets natif Kubernetes, intégré à sa plateforme enterprise, conçu pour éliminer les frictions habituelles de ce type d'investigation.

## Ce que fait Isopcap

Isopcap introduit une custom resource `PacketCapture` qui permet de définir des captures de façon déclarative :

- **Ciblage par label selector** pour viser des pods précis sans connaître leur node.
- **Filtrage BPF** pour limiter le volume capturé à ce qui est pertinent.
- **Bornes de durée ou de taille de fichier** pour éviter les captures qui dérivent.
- Un **DaemonSet agent** qui entre dans les namespaces réseau des pods sans SSH, sans sidecar, sans redémarrage de workload.
- Support des **interfaces secondaires** : Multus, DRA, SR-IOV.
- **Rolling buffers pré-trigger** pour capturer ce qui s'est passé avant qu'un événement intermittent soit détecté.
- **Streaming RSPAN** vers Wireshark ou tshark en temps réel.
- Suivi par node via `PacketCaptureNodeStatus`.

La sortie est du PCAPng standard, exploitable avec l'outillage réseau habituel.

## Analyse

L'angle intéressant ici, c'est l'automatisabilité. Aujourd'hui, capturer du trafic dans un cluster en production implique souvent une séquence manuelle : identifier le node, ouvrir un accès SSH ou lancer un pod de debug, configurer tcpdump, récupérer le fichier. Chaque étape est une friction, et dans un contexte d'incident, chaque minute compte.

Avoir une approche déclarative et pilotée par API change le rapport à cette tâche. On peut intégrer une capture réseau dans un runbook automatisé, déclencher une collecte ciblée à la détection d'une anomalie, sans intervention humaine sur les nodes. C'est cohérent avec l'objectif d'industrialiser les opérations de plateforme.

Les rolling buffers pré-trigger sont un détail qui mérite attention : capturer ce qui précède un événement intermittent est exactement ce qui manque quand on arrive trop tard. C'est une fonctionnalité qui adresse un vrai problème de terrain.

La réserve : Isopcap fait partie de l'Isovalent Enterprise Platform. Son intégration dans des environnements qui n'utilisent pas Cilium ou l'outillage Isovalent reste à évaluer. Et comme tout outil à maintenir, il faut peser la valeur apportée face à la surface opérationnelle ajoutée.

## Source

https://isovalent.com/blog/post/introducing-isopcap-kubernetes-native-packet-capture-for-cloud-native-operations
