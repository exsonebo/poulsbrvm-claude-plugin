---
description: Fiche complète d'une valeur cotée à la BRVM
argument-hint: <société ou ticker>
---

Établis la fiche de la valeur suivante : $ARGUMENTS

Marche à suivre :
1. Si l'argument n'est pas un ticker, résous-le avec `search_companies`. En cas
   d'ambiguïté, demande laquelle des sociétés trouvées est visée plutôt que de
   choisir à sa place.
2. Appelle `get_stock_details` pour le cours et les ratios.
3. Appelle `get_price_history` pour situer la tendance récente.
4. Appelle `get_dividends` pour l'historique de distribution.
5. Appelle `get_company_financials` si la question porte sur la solidité ou la
   valorisation de la société : comptes annuels, flux de trésorerie, dette
   nette, ou pour une banque crédits, dépôts, solvabilité et coût du risque.
6. Appelle `get_company_reports` si la question porte sur les derniers
   résultats publiés ou sur un rapport précis (annuel, semestriel,
   trimestriel).

Présente le cours et sa date de séance en premier, puis la tendance, puis les
dividendes, puis les éléments de comptes. Pour un chiffre tiré d'un rapport,
cite le rapport et sa date de publication, tels que les donne `provenance`.
Reprends la devise et l'unité de chaque exercice ; si elles manquent, dis-le.

Termine par ce que les données ne disent pas, quand c'est utile : liquidité
faible, historique court, comptes non publiés, champ absent du rapport,
rapport publié dont les chiffres ne sont pas encore validés.

Aucune recommandation d'achat ou de vente.
