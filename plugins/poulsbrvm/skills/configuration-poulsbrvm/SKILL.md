---
name: configuration-poulsbrvm
description: Configure et vérifie la connexion au serveur MCP Pouls BRVM. À utiliser à la première installation du plugin, quand un outil BRVM répond « non autorisé », quand l'utilisateur demande à se connecter à son compte Pouls BRVM, ou quand le serveur poulsbrvm n'apparaît pas dans la liste des serveurs MCP.
---

# Configuration du plugin Pouls BRVM

Le plugin embarque un seul serveur MCP distant, `poulsbrvm`, sur
`https://poulsbrvm-mcp.borielflowai.cloud/mcp`. Il n'y a **ni clé d'API à saisir, ni variable
d'environnement à définir** : l'authentification passe par OAuth 2.1 avec PKCE et enregistrement
dynamique du client. Le serveur est son propre serveur d'autorisation, adossé aux comptes du site
Pouls BRVM.

## Déroulé attendu

1. Après l'installation du plugin, redémarrer Claude Code — le serveur n'est monté qu'au démarrage
   de la session suivante.
2. Lancer `/mcp` : `poulsbrvm` doit apparaître avec le statut « needs authentication ».
3. Choisir l'authentification. Le navigateur s'ouvre sur la page de connexion hébergée par le
   serveur ; l'utilisateur saisit ses identifiants Pouls BRVM habituels.
4. Le statut passe à « connected » et les outils deviennent appelables.

Les identifiants ne sont jamais stockés par le serveur MCP : ils sont vérifiés auprès du site
Pouls BRVM, qui renvoie un jeton d'accès d'une heure et un jeton de rafraîchissement de trente jours.

## Prérequis d'abonnement

L'accès exige un compte Pouls BRVM avec un **abonnement en cours**, quelle que soit sa durée :
Mensuel, Trimestriel, Semestriel, Annuel et premium offert ouvrent le serveur de la même façon. Seul
un abonnement absent, expiré ou résilié ferme l'accès. Le droit est revérifié à chaque requête : une
résiliation coupe l'accès immédiatement, sans attendre l'expiration du jeton.

Si la connexion est refusée pour ce motif, ne pas chercher de contournement technique : indiquer à
l'utilisateur que le compte n'a pas d'abonnement en cours et le renvoyer vers la page d'abonnement de
https://poulsbrvm.com/.

## Diagnostic

| Symptôme | Cause probable | Action |
| --- | --- | --- |
| `poulsbrvm` absent de `/mcp` | session non redémarrée après installation | redémarrer Claude Code |
| Statut « failed » | serveur injoignable | vérifier https://poulsbrvm-mcp.borielflowai.cloud/health |
| Connexion refusée après saisie | aucun abonnement en cours sur le compte | renvoyer vers la page d'abonnement |
| Un outil répond 401 en cours de session | jeton expiré ou abonnement résilié | relancer `/mcp` et se réauthentifier |
| Le screener renvoie moins de résultats qu'attendu | résultats premium non débloqués | vérifier que la session est bien authentifiée |

## Portée : ce que le serveur peut changer

Les outils de marché, d'analyse et de filtres lisent seulement. Les outils préfixés `poulsbrvm_`
écrivent sur le compte connecté : portefeuilles, opérations, alertes, communauté, stratégies et
affichage du Trading Studio ouvert. Ils ne s'appellent que sur une demande explicite, avec une
cible sans ambiguïté, et cinq d'entre eux suppriment définitivement — demander confirmation avant.

Trois choses restent hors de portée du serveur : l'abonnement et son paiement, les codes promo, le
numéro WhatsApp et son consentement. Les outils correspondants les lisent et renvoient le lien de
la page où les changer ; ne jamais annoncer une résiliation, un paiement ou un changement de
numéro comme effectué.
