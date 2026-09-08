---
description: Passe en revue le portefeuille BRVM du compte connecté
---

Passe en revue le portefeuille du compte Pouls BRVM connecté.

Appelle `get_portfolio`. Si la lecture échoue pour une raison
d'authentification ou d'abonnement, applique la compétence
`configuration-poulsbrvm` au lieu de réessayer.

Présente :
- la valorisation totale et le montant investi, en XOF ;
- la plus-value ou moins-value latente, en montant et en pourcentage ;
- ligne par ligne : quantité, prix de revient, cours actuel, performance ;
- la répartition sectorielle, et le poids de la première ligne si la
  concentration est notable.

Tu peux compléter avec `get_market_summary` pour situer la performance du
portefeuille par rapport à la séance, et `get_alerts` si l'utilisateur veut
savoir ce qu'il surveille déjà.

Décris ce que montrent les chiffres. Ne propose ni arbitrage, ni renforcement,
ni allègement : ce serait un conseil d'investissement personnalisé.

$ARGUMENTS
