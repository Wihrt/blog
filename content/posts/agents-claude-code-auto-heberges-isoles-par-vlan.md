---
title: "Agents Claude Code auto-hébergés, isolés par VLAN"
slug: "agents-claude-code-auto-heberges-isoles-par-vlan"
date: 2026-12-02T07:00:38+00:00
draft: false
author: "Arnaud Hatzenbuhler"
description: "Un homelab transforme Claude Code en agents isolés par VLAN et proxy de secrets."
tags:
  - ai
  - self-hosted
  - homelab
  - security
  - automation
  - ci-cd
series:
  - Veille techno
series_order: 201
showTableOfContents: true
---

## Un homelab comme laboratoire d'automatisation

L'auteur de cet article a construit une infrastructure personnelle pour faire tourner des agents Claude Code en continu, pilotés depuis des issues Forgejo. Le tout sur un Dell Optiplex Micro recyclé, sous Proxmox. Rien d'exotique côté matériel, mais l'architecture de sécurité mérite qu'on s'y arrête.

## Ce que décrit l'article

Le setup repose sur plusieurs briques :

- des VM jetables pour exécuter les agents, séparées en VLAN distinctes de celles des services, pour qu'un agent compromis ne puisse pas scanner le réseau interne ;
- agent-vault, un proxy qui porte les clés API à la place des agents, qui n'en détiennent donc jamais aucune ;
- les déploiements déplacés vers Semaphore UI, pour garder les secrets CI hors d'atteinte des agents ;
- tipoca, un harness webhook maison pour Forgejo qui ouvre une session tmux par issue labellisée ;
- des jobs planifiés qui tournent sans privilège et ne peuvent déclencher d'action que via des sorties validées (safe-outputs).

## Pourquoi c'est intéressant pour une équipe plateforme

Cette architecture illustre un vrai problème de fond : donner des capacités d'action à des agents IA sans leur donner les clés du royaume. Ce n'est pas une question de confiance dans le modèle, c'est une question de conception système. Isolation réseau, proxy de secrets, permissions minimales, jobs non privilégiés : ce sont exactement les principes qu'on applique déjà pour sécuriser des pipelines CI/CD classiques, simplement transposés à des agents autonomes.

L'idée de fond reste la même qu'ailleurs : chercher les outils qui facilitent une automatisation sûre, pas juste rapide. Pour une équipe DevOps ou plateforme qui envisage d'intégrer des agents IA dans ses workflows, ce genre de retour terrain donne des pistes concrètes de garde-fous à mettre en place avant de laisser un agent toucher à une issue ou un déploiement. Ce n'est pas une solution clé en main, mais un patron réutilisable.

Source : https://kudmitry.com/articles/self-hosted-software-development-factory
