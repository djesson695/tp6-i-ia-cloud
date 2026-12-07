# Gouvernance, séance 6 (questions 2.1 à 2.5)

> Le sujet du projet (`ProjetFilRouge_MLOps_Sujet.md`) n'était pas disponible. Le classement des sujets repose sur leur nom et sur ce qu'en dit l'énoncé : **brouillon à revoir** avec le sujet.

## 2.1 Classement AI Act (brouillon)

| Sujet | Usage du service proposé | Niveau | Article ou annexe | Ce qui ferait changer de niveau |
|---|---|---|---|---|
| ISIC approfondi | trier des lésions de peau pour un dermatologue | haut risque | art. 6, §1 et annexe I (dispositif médical, règlement 2017/745) | un prototype d'étude jamais mis en service sort du champ des obligations |
| Eedi | repérer les erreurs de compréhension d'élèves en mathématiques | haut risque s'il évalue ou oriente les élèves | annexe III, point 3 (éducation) | une simple aide à la rédaction de questions pour l'enseignant, sans évaluer d'élève |
| DEEP-VOICE | détecter une voix générée par IA | risque minimal | aucun cas de l'annexe III à première vue | usage par les forces de l'ordre ou pour identifier des personnes (annexe III) |

**Question 2.1 (ISIC approfondi).**
1. Niveau : haut risque.
2. Raison : un logiciel qui aide à décider d'un examen est un dispositif médical, soumis à évaluation par un organisme notifié.
3. Obligations attendues : gestion des risques, qualité des données, journalisation, documentation, contrôle humain.
4. Le tri ne remplace pas le dermatologue, mais cela ne suffit pas à abaisser le niveau.
5. Il changerait pour un usage strictement de recherche, sans mise sur le marché ni mise en service.

## 2.2 Journal

| Champ | Conservé ? | Transformation | Durée | Besoin qui la justifie |
|---|---|---|---|---|
| `ts` | oui | aucune | 24 mois | reconstituer un incident, réclamations tardives |
| `request_id` | oui | aucune (aléatoire) | 24 mois | relier une réclamation à une ligne |
| `patient_ref` | oui | hachage salé | 24 mois | suivre un même patient, droit d'accès |
| `model_version` | oui | aucune | 24 mois | savoir quel modèle a répondu |
| `image_digest` | oui | aucune | 24 mois | retrouver l'image exacte du service |
| `probabilite_maligne` | oui | 4 décimales | 24 mois | audit et dérive de la sortie |
| `decision` | oui | aucune | 24 mois | ce qui a été rendu au praticien |
| `covariables` | oui, 4 champs | âge en tranche de 10 ans | 24 mois | détection de dérive |

**Question 2.2.** Non : hacher une vignette ne fait que reconnaître le même fichier, et l'image reste une donnée de santé, parfois identifiante. On ne journalise ni la vignette ni une version réduite.

**Question 2.3 (ISIC).** Avec des données réelles, le journal devient un traitement de données de santé (RGPD art. 9) : base légale, analyse d'impact (art. 35) et information des patients. Il faut un hébergement agréé pour la santé, un accès restreint et tracé, et le sel dans un coffre de secrets. Les durées doivent être validées par le DPO et la purge faite là où les données sont stockées.

## 2.3 Chaîne de traçabilité

| Maillon | Identifiant qui mène au suivant | Où il est écrit | Présent aujourd'hui ? |
|---|---|---|---|
| Ligne de journal | `image_digest`, `model_version` | journal d'inférence | oui en S5 (conçu en S3) |
| Image | empreinte du fichier de modèle | registre de conteneurs, `/model/info` | oui en S5 |
| Version au registre | `run_id`, `sha256_modele` | registre MLflow | oui pour le tabulaire, pas pour le CNN servi |
| Run | `sha256_manifeste` | tags du run | oui |
| Manifeste de données | `sha256` des données, `commit` | `donnees/manifeste.json` | oui pour les données |
| Commit du code | identifiant git | manifeste et tags | **non** (`hors-git`) |

**Question 2.4.** Le dernier maillon est rompu : on ne sait pas quel code a produit les données. La partie 3 le répare en créant le dépôt git (`.gitignore` d'abord), puis en committant le code **avant** de lancer `preparer.py`.

**Question 2.5.** À la promotion, écrire dans le paquet du modèle son nom et sa version de registre (`dermascan-tabulaire/2`) ; l'API les recopie dans `model_version`, sans saisie manuelle.
