# Pouls BRVM pour Claude Code

Plugin Claude Code donnant accès aux données de la Bourse régionale des valeurs
mobilières (BRVM) : cours et fiches des sociétés cotées, résumé de séance et
indices, historiques de prix, dividendes, comptes annuels, comparaisons,
filtres de valorisation et signaux techniques, ainsi que le portefeuille, les
alertes et les notifications du compte connecté.

Toutes les données sont en francs CFA (XOF) et accompagnées de leur date de
séance. **Le plugin est strictement en lecture seule** : il ne passe aucun ordre
de bourse et ne modifie aucune donnée de compte.

## Installation

```
/plugin marketplace add exsonebo/poulsbrvm-claude-plugin
/plugin install poulsbrvm@poulsbrvm
```

Puis connectez votre compte : `/mcp`, sélectionnez `poulsbrvm` et suivez la
page de connexion qui s'ouvre dans le navigateur.

L'accès exige un compte Pouls BRVM disposant d'un abonnement **Semestriel** ou
**Annuel** actif. Les abonnements se gèrent sur [poulsbrvm.com](https://poulsbrvm.com/).

Le guide d'installation pas à pas est publié sur
[poulsbrvm.com/claude](https://poulsbrvm.com/claude).

## Contenu

| Composant | Rôle |
| --- | --- |
| Serveur MCP `poulsbrvm` | 17 outils de marché et de compte, en lecture seule |
| `/seance` | Résumé de la dernière séance : indices, volumes, hausses et baisses |
| `/valeur <société>` | Fiche complète d'une valeur cotée |
| `/filtrer <critères>` | Filtre la cote sur des critères fondamentaux ou techniques |
| `/portefeuille` | Revue du portefeuille du compte connecté |
| Agent `analyste-brvm` | Analyses croisées multi-valeurs |
| Compétence `analyse-marche-brvm` | Méthode d'analyse et choix de l'outil adapté |
| Compétence `configuration-poulsbrvm` | Connexion du serveur et diagnostic des erreurs |

## Exemples

```
/seance
/valeur Sonatel
/filtrer PER inférieur à 10 et rendement du dividende supérieur à 5 %
/portefeuille
```

## Périmètre et avertissement

Le plugin ne couvre que les sociétés cotées à la BRVM. Les données sont
fournies à titre informatif et ne constituent ni un conseil en investissement,
ni une recommandation d'achat ou de vente.

## Développement

Validation locale des manifestes :

```
claude plugin validate ./plugins/poulsbrvm --strict
claude plugin validate . --strict
```

Essai sans installation :

```
claude --plugin-dir ./plugins/poulsbrvm
```

## Licence

MIT — voir [LICENSE](LICENSE).
