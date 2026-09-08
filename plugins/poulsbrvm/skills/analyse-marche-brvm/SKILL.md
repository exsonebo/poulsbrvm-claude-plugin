---
name: analyse-marche-brvm
description: Méthode d'analyse du marché BRVM et choix de l'outil Pouls BRVM adapté à chaque question. À utiliser dès qu'une demande porte sur une société cotée à la BRVM, sur les indices BRVM Composite ou BRVM 30, sur la place d'Abidjan, ou sur un portefeuille d'actions de la zone UEMOA.
---

# Analyser le marché BRVM

La Bourse régionale des valeurs mobilières est la place commune aux huit pays
de l'UEMOA. Elle compte une cinquantaine de sociétés cotées, en francs CFA
(XOF), avec une séance par jour ouvré. Ces caractéristiques dictent la manière
de lire les données.

## Règles de restitution

Toujours indiquer la **date de séance** à laquelle se rapporte un chiffre. Le
marché n'est pas continu : un cours sans sa date est trompeur.

Toujours libeller les montants en **XOF (FCFA)**. Ne pas convertir en euros ou
en dollars sans que l'utilisateur le demande, et signaler la parité utilisée si
on le fait.

Présenter les données comme **informatives**. Pas de recommandation d'achat ou
de vente, pas d'objectif de cours, pas de conseil adapté à la situation
personnelle de l'utilisateur.

Tenir compte de la **liquidité**. Beaucoup de valeurs de la cote traitent peu.
Une variation forte sur un volume dérisoire n'a pas la même portée qu'un
mouvement sur Sonatel ou Ecobank. Mentionner le volume quand il éclaire la
variation.

## Quel outil pour quelle question

**Trouver une société.** `search_companies` retrouve un ticker à partir d'un
nom approximatif. À utiliser avant tout autre appel quand l'utilisateur nomme
une société sans donner son symbole.

**Une valeur en particulier.** `get_stock_details` donne la fiche complète :
cours, variation, ratios, données de séance. `get_price_history` fournit
l'historique pour juger une tendance. `get_dividends` liste les dividendes
détachés. `get_company_financials` donne les comptes annuels.

**L'état du marché.** `get_market_summary` résume la séance : indices, volume,
valeur échangée, principales hausses et baisses. `get_market_pulse` donne une
lecture plus large de la dynamique. `get_index_history` retrace l'évolution des
indices sur une période.

**Comparer.** `compare_stocks` met plusieurs valeurs en regard sur les mêmes
critères. `get_relative_strength` situe une valeur par rapport au marché.

**Filtrer la cote.** `screen_stocks` applique des critères généraux,
`screen_by_valuation` des critères fondamentaux comme le PER ou le rendement du
dividende, `screen_technical_signals` des signaux datés comme un RSI en
survente. Préférer un filtre à une série d'appels valeur par valeur.

**Le compte connecté.** `get_portfolio` renvoie les positions, la valorisation
et la plus-value latente. `get_alerts` liste les alertes existantes,
`get_notifications` les notifications reçues. Ces trois outils exigent un
abonnement actif.

**La communauté.** `get_community_ideas` remonte les analyses publiées par les
autres utilisateurs de Pouls BRVM. Ce sont des opinions de tiers : les attribuer
comme telles, jamais comme un fait de marché.

## Limites à annoncer

Le périmètre s'arrête à la BRVM. Aucune donnée sur les autres places
africaines, ni sur les marchés américains, européens ou asiatiques : le dire
franchement plutôt que d'approximer.

Aucune écriture n'est possible. Passer un ordre, créer une alerte, modifier une
position : tout cela se fait sur poulsbrvm.com. Voir la compétence
`configuration-poulsbrvm` en cas d'erreur de connexion ou d'accès refusé.
