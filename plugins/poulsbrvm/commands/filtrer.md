---
description: Filtre la cote BRVM sur des critères fondamentaux ou techniques
argument-hint: <critères, ex. PER < 10 et rendement > 5%>
---

Filtre la cote BRVM selon les critères suivants : $ARGUMENTS

Choisis l'outil selon la nature des critères :
- ratios de valorisation (PER, rendement du dividende, capitalisation) →
  `screen_by_valuation` ;
- signaux datés (RSI, moyennes mobiles, franchissements) →
  `screen_technical_signals` ;
- critères généraux ou mixtes → `screen_stocks`.

Si aucun critère n'est fourni, demande lequel appliquer plutôt que d'en
inventer un.

Restitue un tableau : société, ticker, la valeur de chaque critère retenu, et
pour un signal technique la date à laquelle il s'est déclenché. Indique le
nombre de valeurs retenues et, si le filtre ne renvoie rien, dis-le clairement
au lieu d'élargir les seuils de ta propre initiative.

Le résultat d'un filtre est une liste de valeurs répondant à des critères, pas
une sélection recommandée : formule-le en ces termes.
