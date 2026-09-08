---
description: Résume la dernière séance de la BRVM (indices, volumes, hausses et baisses)
---

Résume la dernière séance disponible de la BRVM.

Appelle `get_market_summary`, et complète avec `get_market_pulse` si la
dynamique du marché mérite d'être précisée.

Structure la réponse ainsi :
- la date de séance, annoncée en premier ;
- le niveau des indices BRVM Composite et BRVM 30 avec leur variation ;
- le volume et la valeur échangée, en XOF ;
- les principales hausses et les principales baisses, avec pour chacune la
  variation et le volume traité.

Signale toute variation forte réalisée sur un volume faible : sur cette place,
elle n'a pas la portée qu'une même variation aurait sur une valeur liquide.

Reste factuel : aucune recommandation, aucun objectif de cours.

$ARGUMENTS
