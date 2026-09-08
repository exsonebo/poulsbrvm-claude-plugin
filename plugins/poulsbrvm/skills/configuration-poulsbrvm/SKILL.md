---
name: configuration-poulsbrvm
description: Guide l'utilisateur dans la connexion du serveur MCP Pouls BRVM et diagnostique les échecs d'authentification. À utiliser à la première installation du plugin, quand un outil `poulsbrvm` répond une erreur d'authentification ou d'accès refusé, ou quand l'utilisateur demande comment connecter son compte Pouls BRVM.
---

# Connexion du serveur Pouls BRVM

Le plugin embarque un serveur MCP distant qui exige une connexion OAuth avant
que ses outils ne répondent. Aucune clé d'API n'est à saisir : l'utilisateur se
connecte avec son compte Pouls BRVM habituel, dans une page servie par le
serveur.

## Prérequis

L'accès est réservé aux comptes Pouls BRVM disposant d'un abonnement
**Semestriel** ou **Annuel** actif. Un compte gratuit ou dont l'abonnement a
expiré peut se connecter mais recevra un refus d'accès sur les outils. Les
abonnements se gèrent sur poulsbrvm.com, jamais depuis Claude.

## Première connexion

1. Vérifier que le serveur est bien chargé : `/mcp` liste les serveurs MCP
   disponibles et leur état. `poulsbrvm` doit y figurer.
2. S'il est marqué comme nécessitant une authentification, le sélectionner et
   lancer la connexion. Le navigateur s'ouvre sur la page de connexion Pouls
   BRVM.
3. Saisir l'adresse e-mail et le mot de passe du compte, puis autoriser l'accès
   demandé (portée `pouls:market`).
4. Revenir dans Claude. Les outils du serveur sont désormais utilisables.

Ne jamais ouvrir directement l'URL de connexion dans un navigateur : elle exige
une demande d'autorisation en cours et répond une erreur si on l'appelle seule.
Le seul chemin valable est celui lancé par `/mcp`.

## Diagnostic

**Le serveur n'apparaît pas dans `/mcp`.** Le plugin n'est pas activé.
Vérifier avec `/plugin` que `poulsbrvm` est bien installé et activé, puis
redémarrer la session.

**Erreur d'authentification ou 401.** La session OAuth a expiré ou a été
révoquée. Relancer la connexion depuis `/mcp`.

**Accès refusé alors que la connexion a réussi.** Le compte n'a pas
d'abonnement Semestriel ou Annuel actif, ou celui-ci est arrivé à échéance.
C'est un état attendu, pas une panne : l'indiquer à l'utilisateur et le
renvoyer vers son espace de compte sur poulsbrvm.com. Ne pas proposer de
contournement.

**Un outil de compte répond vide.** `get_portfolio`, `get_alerts` et
`get_notifications` ne lisent que les données du compte connecté. Un
portefeuille vide renvoie légitimement un résultat vide.

## Ce que le serveur ne fait pas

Tous les outils sont en lecture seule. Aucun ne passe d'ordre de bourse, ne
crée d'alerte, ne modifie une position ni ne supprime quoi que ce soit. Si
l'utilisateur demande une action de ce type, expliquer qu'elle se fait sur
poulsbrvm.com et ne tenter aucun appel d'outil.
