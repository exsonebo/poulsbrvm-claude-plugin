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
   valorisation de la société.

Présente le cours et sa date de séance en premier, puis la tendance, puis les
dividendes, puis les éléments de comptes. Tous les montants en XOF.

Termine par ce que les données ne disent pas, quand c'est utile : liquidité
faible, historique court, comptes non publiés.

Aucune recommandation d'achat ou de vente.
