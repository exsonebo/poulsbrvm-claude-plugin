---
name: analyse-marche-brvm
description: Méthode d'analyse du marché BRVM avec les outils Pouls BRVM — enchaînement des outils, pièges des données et règles de restitution. À utiliser dès qu'une question porte sur une action cotée à la BRVM, un indice BRVM (Composite, 30, Prestige), un dividende, les comptes ou les rapports publiés d'une société, un comparatif de valeurs, un filtre technique ou fondamental sur la cote, ou le portefeuille Pouls BRVM de l'utilisateur.
---

# Analyser le marché BRVM

Ce guide couvre les outils de lecture — marché, analyse, filtres et compte connecté : lequel
appeler, dans quel ordre, et ce que les données ne disent pas. Le serveur expose en plus des outils
préfixés `poulsbrvm_` qui écrivent sur le compte ; la dernière section dit quand ils entrent en jeu.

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

**« Qu'a publié la société ? »** → `get_company_reports`. Il liste les rapports déposés à la BRVM
(rapports annuels, états financiers, rapports trimestriels et semestriels, commentaires
d'activité) avec leur date de publication et leur lien, et joint à chaque rapport les chiffres et
le dividende qui en ont été tirés puis validés. Pour une série sur plusieurs exercices,
`get_company_financials` reste l'outil.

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
Le dividende par exercice (`dividend_per_share`) est **net d'IRVM**, par action au nombre de titres
actuel : c'est lui qui sert au rendement. Le brut (`gross_dividend_per_share` dans `get_dividends`,
`dividend_gross_per_share` dans `get_company_financials`) et l'année de paiement ne sont renseignés
que si un rapport vérifié les donne ; ne déduisez pas le brut d'un taux d'impôt, et dites « net »
quand vous citez le montant.

**Variation du jour.** Le serveur recalcule `change` et `change_percent` depuis `close` et
`previous_close`. N'utilisez aucun autre champ de variation, même s'il apparaît dans une réponse
brute.

**Historique.** `get_stock_details` ne renvoie pas les cotations séance par séance sans
`include_history: true` (plafonné à 120 séances). Ne demandez l'historique détaillé que si vous
allez vraiment l'exploiter — sinon `history_summary` et `change_over_window_pct` suffisent.
`period` vaut `1y` par défaut, la seule fenêtre où toutes les performances sont renseignées.

**Comparaison.** `compare_stocks` accepte deux ou trois actions. La troisième n'est débloquée que
pour une session authentifiée à un compte éligible.

## Comptes et rapports publiés

**Ce que porte `get_company_financials`.** Un exercice par ligne : chiffre d'affaires ou produit
net bancaire (`revenue`), résultat net, capitaux propres, dividende par action, marge nette et
rentabilité des capitaux propres, croissance d'un exercice à l'autre. S'y ajoutent, quand le
rapport les donne, les flux de trésorerie d'exploitation, d'investissement et de financement, le
capex, le free cash-flow, la dette financière brute, la trésorerie, les dettes locatives et la
dette nette. `debt_includes_leases` dit si la dette inclut les loyers : deux dettes nettes ne se
comparent que si ce champ concorde.

**Part du groupe.** Le BPA et les capitaux propres suivent la part du groupe quand le rapport la
publie ; c'est le cas de Sonatel et d'Orange Côte d'Ivoire. Une exception, décrite sur la page
Méthodologie : TotalEnergies Marketing Sénégal (TTLS), exercice 2025. La part des minoritaires
imprimée dans ses comptes consolidés est égale à la quote-part des sociétés mises en équivalence ;
elle n'est pas retenue, et le BPA porte sur le résultat consolidé total. La réponse de
`get_company_financials` pour TTLS porte alors un champ `method_exception` : dites-le quand vous
citez ce BPA ou ce PER.

**Banques.** Quand `sector_class` vaut `financial_institution`, free cash-flow et dette nette n'ont
pas de sens : les dépôts sont la matière première du bilan. Lisez à la place les crédits et dépôts
de la clientèle, le ratio de solvabilité et le coût du risque. Ne calculez pas de dette nette pour
une banque. `solvency_ratio_source` dit d'où vient le ratio de solvabilité : `brvm_report` pour le
rapport de la banque, `poulsbrvm` pour un ratio des données de Pouls BRVM qu'aucun rapport vérifié ne
confirme encore. Dans ce second cas, citez-le comme une donnée Pouls BRVM.

**Provenance.** `provenance` donne, champ par champ, la source (`source_type`), le lien du rapport,
sa date de publication, le niveau de confiance et le statut. `brvm_report` désigne un rapport
officiel déposé à la BRVM ; `poulsbrvm` une donnée de Pouls BRVM non encore relevée dans un rapport. La provenance
d'un champ prime sur celle de la ligne : un même exercice peut mêler les deux. Quand vous citez un
chiffre tiré d'un rapport, citez le rapport et sa date.

**Devise et unité.** `currency` et `unit` sont conservés par exercice, tels que le rapport les
donne (souvent `XOF` en `millions`). Sur les exercices anciens ils sont parfois absents : dites
que l'unité n'est pas précisée plutôt que de la supposer, et ne mettez pas bout à bout deux
exercices dont l'unité diffère.

**Absences et contrôles.** Un champ que le rapport ne publie pas reste `null` : signalez-le, ne
l'estimez pas. `accounting_checks` indique si l'équilibre du bilan a été vérifié (`pass`) ou s'il
n'était pas testable (`not_testable`).

**Avantage concurrentiel.** `competitive_advantage` n'est renseigné que pour une analyse validée et
sourcée : type d'avantage, thèse, justification, risques, rapport d'origine. Quand il vaut `null`,
aucune analyse validée n'existe ; n'en improvisez pas une à sa place.

**Données en attente.** Les deux outils n'exposent que des chiffres validés par l'administrateur.
Un rapport listé par `get_company_reports` avec `financials: null` n'a pas encore de chiffres
validés : son extraction attend la validation ou n'a pas été faite. Dites-le ainsi, sans conclure
que la société n'a rien publié ni que le rapport ne contient rien.

## Restitution

Tous les montants sont en franc CFA BCEAO (`XOF`). Chaque réponse porte la date des données
disponibles : citez-la, la BRVM ne cote pas tous les jours et l'écart avec la date du jour est
une information en soi.

Le marché est peu liquide. Un titre peut ne pas avoir coté depuis plusieurs séances : une
variation « nulle » veut souvent dire « pas d'échange », pas « stabilité ». Vérifiez le volume
avant de commenter une variation.

Les résultats sont informatifs et ne constituent pas un conseil en investissement personnalisé.
Présentez les chiffres et ce qu'ils décrivent ; laissez la décision à l'utilisateur.

## Compte connecté

`get_portfolio`, `get_alerts`, `get_notifications` et `get_community_ideas` lisent le compte sans
rien y changer : ce sont eux qu'il faut appeler pour répondre à une question.

Les outils préfixés `poulsbrvm_` écrivent — créer ou renommer un portefeuille, enregistrer des
positions, saisir une opération, poser une alerte, suivre un auteur, commenter, enregistrer une
stratégie, piloter le graphique du Trading Studio ouvert. Ne les appelez que si l'utilisateur
demande le changement, et seulement quand la cible et les valeurs sont sans ambiguïté.

Trois précautions tiennent à ce que font réellement les endpoints. `poulsbrvm_save_portfolio`
remplace la liste entière des positions : une ligne omise est retirée, donc relire le portefeuille
avant de le réécrire. Les cinq outils `poulsbrvm_delete_*` suppriment définitivement, demandez
confirmation et restituez le contenu supprimé que la réponse renvoie, seule façon de le
reconstituer. L'abonnement, le paiement, le code promo et le numéro WhatsApp ne se modifient pas
depuis l'assistant : renvoyez vers la page que l'outil indique.
