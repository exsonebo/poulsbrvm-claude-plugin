# Pouls BRVM pour Claude Code

Plugin Claude Code donnant accès aux données de la Bourse régionale des valeurs
mobilières (BRVM) : cours et fiches des sociétés cotées, résumé de séance et
indices, historiques de prix, dividendes, comptes annuels et rapports publiés
avec la source de chaque chiffre, comparaisons, filtres de valorisation et
signaux techniques, ainsi que le portefeuille, les alertes, les notifications
et le Trading Studio du compte connecté.

Les données de marché sont en francs CFA (XOF) et accompagnées de leur date de
séance ; les comptes gardent la devise et l'unité de chaque rapport. Le plugin
ne passe aucun ordre de bourse. Il peut modifier le compte connecté
(portefeuilles, opérations, alertes, communauté, stratégies, affichage du
Trading Studio) uniquement sur demande explicite, et demande confirmation
avant toute suppression.

## Installation

```
/plugin marketplace add exsonebo/poulsbrvm-claude-plugin
/plugin install poulsbrvm@poulsbrvm
```

Puis connectez votre compte : `/mcp`, sélectionnez `poulsbrvm` et suivez la
page de connexion qui s'ouvre dans le navigateur.

L'accès exige un compte Pouls BRVM avec un abonnement en cours, quelle que soit
la formule. Les abonnements se gèrent sur [poulsbrvm.com](https://poulsbrvm.com/).

Le guide d'installation pas à pas est publié sur
[poulsbrvm.com/claude](https://poulsbrvm.com/claude).

## Contenu

| Composant | Rôle |
| --- | --- |
| Serveur MCP `poulsbrvm` | 54 outils : marché, analyse, filtres, rapports publiés, compte et Trading Studio |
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
