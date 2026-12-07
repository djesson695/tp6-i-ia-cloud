# Journal, séance 6

## Tableau de décisions

Fixé le 07/12/2026 à 23:48, avant le premier entraînement.

| Décision | Valeur |
|---|---|
| Métrique d'arbitrage entre deux approches | `pr_auc` |
| Critère de départage si l'écart est sous le bruit | `duree_entrainement_s` (la plus courte) |
| Écart minimal pour déclarer une approche meilleure | au moins 0,01 de PR-AUC **et** plus grand que la variation d'une même approche entre ses deux graines |
| Nom du validateur au registre | Djessim Djabou |

**Question 0.1.** Un écart est réel s'il dépasse nettement la variation obtenue en changeant seulement la graine, et s'il va dans le même sens sur les deux graines. Sinon je le traite comme du bruit.
