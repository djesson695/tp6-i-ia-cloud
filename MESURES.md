# Mesures, séance 6 (mesures 1 à 6, questions 1.1 à 1.5)

7 décembre 2026, sur mon poste, sans réseau ni Azure. Sorties brutes : `sorties/`.

## Mesure 1 : données

| Grandeur | Valeur |
|---|---|
| Lignes de test / positifs, graine 42 | 100 054 / 130 |
| Lignes de test / positifs, graine 7 | 101 995 / 108 |
| Empreinte de `donnees/manifeste.json` | `ad8eda0d558f` |
| Empreinte de `train-metadata.csv` | `536e8208` |

**Question 1.1.** La proportion porte sur les **patients** et non sur les lignes : chacun a un nombre très différent de lésions et de malignes.

## Mesure 2 : premier run

| PR-AUC | Précision au rappel cible | Seuil | Durée | Run |
|---|---|---|---|---|
| 0,0505 | 0,0041 | 0,2850 | 27 s | `2c31a00cc82345119ac6932d69204d78` |

**Question 1.2.** Le seuil diffère de celui de S2 (0,4619), car ce n'est pas la même chaîne : rappel cible de 0,90 au lieu de 0,80, et 40 colonnes au lieu de 39 (`tbp_lv_dnn_lesion_confidence`, écartée en S2 car absente en production, est présente ici). Une égalité de seuil ne prouverait la reproductibilité qu'à réglages identiques.

## Mesure 3 : export puis import

Observé avec le client MLflow (et non dans l'interface web).

| Observation | Avant `importer_suivi.py` | Après |
|---|---|---|
| Métriques et paramètres lisibles | oui | oui |
| Chemin des artefacts | `session/suivi/artefacts/...` (dossier disparu) | `poste/suivi/artefacts/...` |
| `model/modele.joblib` lisible | non | oui |

**Question 1.3.** (a) Les métriques sont **dans** la base SQLite, qui a voyagé ; les artefacts sont désignés par un chemin **absolu** qui n'existe plus. (b) `importer_suivi.py` réécrit ce préfixe dans les expériences, les runs et les versions de modèle. (c) Deux postes du groupe n'ont pas les mêmes chemins : le suivi de l'un ne retrouve pas ses fichiers chez l'autre.

## Mesure 4 : quatre runs

| Run | PR-AUC | Précision au rappel cible | Durée d'entraînement |
|---|---|---|---|
| reference-g42 | 0,0505 | 0,0041 | 27 s |
| reference-g7 | 0,0654 | 0,0061 | 30 s |
| variante-g42 | 0,0834 | 0,0051 | 5 s |
| variante-g7 | 0,0469 | 0,0052 | 5 s |

## Mesure 5 : écarts de PR-AUC

| Grandeur | Valeur |
|---|---|
| Variante − référence, graine 42 | +0,0329 |
| Variante − référence, graine 7 | −0,0185 |
| Variation de la référence entre graines | 0,0149 |
| Variation de la variante entre graines | 0,0365 |

**Question 1.4.** Non : l'écart change de signe d'une graine à l'autre et reste sous la variation de la variante elle-même. Je n'ai pas le droit de la dire meilleure, malgré ses 0,083 sur la graine 42. Selon mon critère de départage (durée), je promeus la **variante**, environ six fois plus rapide à entraîner. Réserve : les deux approches utilisent une colonne absente en production ; il faudrait la retirer avant tout service réel.

## Mesure 6 : registre et chaîne (`sorties/04_registre.txt`)

| Relevé | Valeur |
|---|---|
| Version promue | `dermascan-tabulaire` v2 (variante-g42), validée par Djessim Djabou |
| Version de repli | v1 (reference-g42) |
| Fichier servi = version promue | OK |
| Artefact du run = fichier servi | OK |
| Manifeste du run = manifeste local | OK |
| Données du manifeste = données locales | OK |
| Commit | `hors-git` |

**Question 1.5.** Avec l'autre fichier, le premier maillon rompt (« fichier servi = version promue ») et le code de sortie est 1. Un code non nul suffit à arrêter une chaîne automatique (exigence H2) : je le lancerais avant de construire et de pousser l'image.
