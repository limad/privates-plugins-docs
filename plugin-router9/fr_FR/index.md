---
layout: default
title: Documentation 9Router
lang: fr_FR
pluginId: router9
---

# Description

Plugin d'intégration du routeur/proxy IA local **9Router**. Il permet de surveiller l'usage, les quotas et l'état des providers (Gemini/Antigravity, etc.) depuis Jeedom.

> **Important**
>
> Ce plugin ne installe ni ne configure 9Router : l'instance doit déjà fonctionner et être joignable depuis la box.

# Versions supportées

| Composant | Version |
|-----------|---------|
| Jeedom    | >= 4.4  |

# Installation

Téléchargez, installez et activez le plugin comme tout plugin Jeedom. À l'installation et à la mise à jour, le jeu de widgets *iso* est téléchargé depuis GitHub (widgets par défaut de Jeedom s'il est indisponible).

# Configuration du plugin

| Paramètre | Description |
|-----------|-------------|
| URL de 9Router | Adresse de l'API (défaut : `http://127.0.0.1:20128`) |
| Mot de passe dashboard | Mot de passe du dashboard 9Router, utilisé pour se connecter automatiquement (stocké chiffré) |
| Clé API (optionnel) | Clé envoyée en `Authorization: Bearer` (stockée chiffrée) |

# Équipements

Deux types d'équipement :

- **Routeur global** : statistiques globales (statut, requêtes totales, tokens totaux, coût total).
- **Compte Gemini/Antigravity** : un équipement par compte provider (statut, email, tier, quota restant, dernière erreur).

Le bouton **Scanner 9Router** de la page du plugin liste les providers détectés et indique s'ils existent déjà dans Jeedom. Les valeurs sont rafraîchies toutes les 5 minutes (cron) ou via la commande *Rafraîchir*.

Le bouton **Forcer template Iso** réapplique les widgets iso aux commandes de l'équipement.

# Panel Live Monitor

Le panel affiche en temps réel les dernières requêtes passant par 9Router (heure, provider, modèle, tokens, coût, statut). Il est réservé aux administrateurs.

# Limitations connues

- Les commandes *Reset stats*, *Toggle* et *Choix du modèle* ne déclenchent pas encore d'action côté 9Router.

# Assistant IA (plugin MCP Server)

Si le plugin **MCP Server** (`mcp_jeedom`) est installé et actif, router9 lui fournit automatiquement deux outils en lecture seule, sans configuration : un assistant IA connecté à Jeedom peut alors répondre à « quel compte 9Router est en erreur ? », « combien me reste-t-il de quota sur Antigravity ? » ou « quel usage aujourd'hui / ce mois-ci ? ».

- `ext__router9__get_accounts` : état du service 9Router (joignable, version, mise à jour disponible) et, pour chaque compte ou fournisseur : type (OAuth ou clé API), actif, état du dernier test, dernière erreur et son heure, dernière utilisation, modèles bloqués temporairement, plan et quota restant (dernière valeur relevée par le plugin), id de l'équipement Jeedom. Filtre possible sur un fournisseur. Comptes en erreur en tête.
- `ext__router9__get_usage` : usage sur une période (aujourd'hui, 24 h, 7, 30 ou 60 jours, tout) : requêtes, tokens d'entrée, de sortie et en cache, coût estimé par 9Router (en $), répartis par fournisseur, par modèle et par compte.

Ces outils lisent uniquement l'API locale de 9Router et les commandes du plugin : aucune requête n'est envoyée aux fournisseurs d'IA, et aucun outil ne modifie quoi que ce soit (pas d'activation/désactivation de compte). **Aucune clé n'est transmise** : ni la clé API ni le mot de passe du plugin, ni cookie, jeton, clé des comptes 9Router, identifiant de connexion ou URL. Les emails de compte sont masqués (`l***@gmail.com#a1b2` : le suffixe distingue deux comptes du même domaine). Les données renvoyées (noms de compte masqués, usage) sont transmises au service d'IA que vous avez connecté à MCP Server.

# FAQ

**Aucune donnée ne remonte ?** Vérifiez l'URL, le mot de passe/la clé API, puis le log `router9`.
