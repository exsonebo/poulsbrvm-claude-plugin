---
name: analyse-marche-brvm
description: Méthode d'analyse du marché BRVM avec les outils Pouls BRVM — enchaînement des outils, pièges des données et règles de restitution. À utiliser dès qu'une question porte sur une action cotée à la BRVM, un indice BRVM (Composite, 30, Prestige), un dividende, un comparatif de valeurs, un filtre technique ou fondamental sur la cote, ou le portefeuille Pouls BRVM de l'utilisateur.
---

# Analyser le marché BRVM

Dix-sept outils en lecture seule, groupés en quatre familles : marché, analyse, filtres et compte
connecté. Ce guide dit lequel appeler, dans quel ordre, et ce que les données ne disent pas.

## Enchaînements qui marchent

**« Comment s'est passée la séance ? »** → `get_market_summary` seul. Il porte déjà les indices, le
volume, la valeur échangée, la largeur de marché, les hausses, les baisses et les plus actifs.
N'y ajoutez `get_market_pulse` que si la question porte sur une tendance, pas sur une séance : le
pouls couvre la semaine glissante, le sens de la variation du volume et les secteurs.

**« Parle-moi de telle société »** → `search_companies` pour obtenir le ticker, puis
`get_stock_details`. Ne devinez jamais un ticker : la cote compte des libellés proches et un
mauvais ticker renvoie des chiffres plausibles mais faux.

**« Est-ce que c'est cher ? »** → `get_company_financials` et `screen_by_valuation` ensemble.
Le second donne le PER, le price-to-book, le rendement, le nombre de Graham et la décote ; le
premier donne les comptes annuels et la croissance d'un exercice à l'autre. Un PER bas sur des
bénéfices en recul n'est pas une décote.

**« Ça monte plus que le marché ? »** → `get_relative_strength`, pas une soustraction faite à la
main entre `get_stock_details` et `get_index_history`. L'écart est déjà calculé contre le bon
indice de référence.

**« Quels titres acheter ? »** → `screen_stocks` pour l'état courant d'un indicateur,
`screen_technical_signals` pour des signaux datés. Ce sont deux questions différentes : « quels
titres sont en survente aujourd'hui » n'est pas « quels titres ont croisé leur moyenne mobile
cette semaine ».

## Contraintes du screener

`screen_stocks` n'applique pas tous ses paramètres à tous les indicateurs. Une direction
incompatible est rejetée avec un message explicite — lisez toujours `applied_filter` avant de
restituer, il dit ce qui a réellement servi.

| Indicateur | `direction` acceptée | `threshold` | `period` |
| --- | --- | --- | --- |
| `rsi` | `oversold`, `overbought` | 0 à 100, 30 par défaut | 2 à 100, 14 par défaut |
| `bollinger` | `oversold`, `overbought` | ignoré (seuils fixes 0,2 et 0,8) | 2 à 100 |
| `macd` | `bullish`, `bearish` | ignoré (comparé au signal) | ignoré (12, 26 et 9) |
| `sma` | `bullish`, `bearish` | ignoré (écart fixe de 2 %) | 2 à 100 |

`period` est plafonné à 100 : l'API ne charge que les cent dernières séances.

## Pièges de données à connaître

**Dividendes.** `get_dividends` distingue le dividende *voté par exercice* de la *date de
détachement observée en séance*. Ce ne sont pas les mêmes lignes et l'utilisateur confond souvent
les deux — précisez laquelle vous citez. Une ligne portant `amount_conflict: true` signale deux
libellés du même détachement avec des montants divergents (séparateur de milliers lu comme une
virgule décimale) ; le montant le plus élevé est retenu. `unparsed_dates` liste les libellés
illisibles : mentionnez-les si la question porte sur l'exhaustivité.

**Variation du jour.** Le serveur recalcule `change` et `change_percent` depuis `close` et
`previous_close`. N'utilisez aucun autre champ de variation, même s'il apparaît dans une réponse
brute.

**Historique.** `get_stock_details` ne renvoie pas les cotations séance par séance sans
`include_history: true` (plafonné à 120 séances). Ne demandez l'historique détaillé que si vous
allez vraiment l'exploiter — sinon `history_summary` et `change_over_window_pct` suffisent.
`period` vaut `1y` par défaut, la seule fenêtre où toutes les performances sont renseignées.

**Comparaison.** `compare_stocks` accepte deux ou trois actions. La troisième n'est débloquée que
pour une session authentifiée à un compte éligible.

## Restitution

Tous les montants sont en franc CFA BCEAO (`XOF`). Chaque réponse porte la date des données
disponibles : citez-la, la BRVM ne cote pas tous les jours et l'écart avec la date du jour est
une information en soi.

Le marché est peu liquide. Un titre peut ne pas avoir coté depuis plusieurs séances : une
variation « nulle » veut souvent dire « pas d'échange », pas « stabilité ». Vérifiez le volume
avant de commenter une variation.

Les résultats sont informatifs et ne constituent pas un conseil en investissement personnalisé.
Présentez les chiffres et ce qu'ils décrivent ; laissez la décision à l'utilisateur.

## Compte connecté : lecture seule

`get_portfolio`, `get_alerts`, `get_notifications` et `get_community_ideas` lisent le compte de
l'utilisateur. Aucun outil n'écrit. Une demande de création, de modification ou de suppression
d'alerte, de position ou de transaction n'a pas d'outil correspondant : dites-le et renvoyez vers
l'interface web de Pouls BRVM plutôt que de tenter un appel.
