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
4. Le statut passe à « connected » et les dix-sept outils deviennent appelables.

Les identifiants ne sont jamais stockés par le serveur MCP : ils sont vérifiés auprès du site
Pouls BRVM, qui renvoie un jeton d'accès d'une heure et un jeton de rafraîchissement de trente jours.

## Prérequis d'abonnement

L'accès exige un compte Pouls BRVM avec un abonnement **Semestriel ou Annuel** actif. Les formules
Mensuel, Trimestriel et Parrainage sont refusées par le serveur, ainsi que tout abonnement expiré,
suspendu ou résilié. Le droit d'accès est revérifié à chaque requête : une résiliation coupe l'accès
immédiatement, sans attendre l'expiration du jeton.

Si la connexion est refusée pour ce motif, ne pas chercher de contournement technique : indiquer à
l'utilisateur que la formule en cours ne donne pas accès au MCP et le renvoyer vers la page
d'abonnement de https://poulsbrvm.com/.

## Diagnostic

| Symptôme | Cause probable | Action |
| --- | --- | --- |
| `poulsbrvm` absent de `/mcp` | session non redémarrée après installation | redémarrer Claude Code |
| Statut « failed » | serveur injoignable | vérifier https://poulsbrvm-mcp.borielflowai.cloud/health |
| Connexion refusée après saisie | abonnement non éligible ou expiré | renvoyer vers la page d'abonnement |
| Un outil répond 401 en cours de session | jeton expiré ou abonnement résilié | relancer `/mcp` et se réauthentifier |
| Le screener renvoie moins de résultats qu'attendu | résultats premium non débloqués | vérifier que la session est bien authentifiée |

## Portée : lecture seule

Le serveur n'expose aucune écriture. Aucune alerte, position, notification ou transaction ne peut
être créée, modifiée ou supprimée. Si l'utilisateur demande une telle action, le dire clairement
plutôt que de tenter un appel : le renvoyer vers l'interface web de Pouls BRVM.
