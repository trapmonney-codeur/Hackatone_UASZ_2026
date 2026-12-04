# Dictionnaire de données — Hackathon ML Study JAMS · Thème
## Prédiction de la réussite académique à l'UASZ

> **Confidentialité et usage des données.** Les fichiers remis sont strictement
> réservés au cadre du hackathon. Leur diffusion, publication ou réutilisation
> hors de ce cadre est interdite. Aucune tentative de recoupement avec d'autres
> sources, ni d'identification de personnes, n'est autorisée : ce travail ne
> fait pas partie du sujet et constitue un manquement au règlement.
>
>

**Version du 1er décembre 2026 — Édition du 1er au 31 décembre 2026**

---

## 1. Fichiers fournis

| Fichier | Lignes | Colonnes | Contient la cible ? | Quand | Usage |
|---|---|---|---|---|---|
| `train.csv` | 3000 | 29 | Oui | 1er décembre | Entraîner les modèles |
| `validation.csv` | 500 | 29 | Oui | 1er décembre | Évaluer/comparer ses modèles en interne |
| `test.csv` | 500 | 27 | **Non** | 28 décembre, 18h | Générer les prédictions finales à soumettre |
| `exemple_soumission.csv` | 500 | 2 | — | 1er décembre | Modèle exact du fichier à rendre |

Les trois jeux (`train`, `validation`, `test`) sont issus de la **même population
de 4000 étudiant·es**, avec une répartition par filière quasi identique entre les
trois (tirage stratifié) : ce que vous observez sur `train`/`validation` est donc
représentatif de `test`.

Un quatrième fichier, contenant la valeur réelle de la cible pour les 500 lignes
de `test.csv`, est détenu par le comité d'organisation et sert exclusivement au
calcul du score officiel. Il n'est diffusé à aucune équipe.

## 2. Variable cible

**`moyenne_generale_annuelle`** (nombre décimal, sur 20) — moyenne générale de
l'étudiant·e à la fin de l'année universitaire 2025-2026. C'est **la seule
valeur à prédire**. Elle est absente de `test.csv` ; vous devez la prédire
pour chacun des 500 `id_etudiant` de ce fichier.

**Métrique officielle : MAE (erreur absolue moyenne)** entre vos prédictions et
les valeurs réelles du jeu de test. Plus la MAE est basse, meilleur est le score
(voir le barème complet dans la fiche de présentation et le règlement).

La colonne `resultat_annuel` (Admis si moyenne ≥ 10, sinon Ajourné) est
fournie dans `train`/`validation` à titre **purement informatif** (pratique
pour vos analyses exploratoires et vos graphiques) — ce n'est **pas** une
cible à prédire, elle n'existe pas dans `test.csv`, et **l'utiliser comme
variable explicative constitue une fuite de données** puisqu'elle est calculée
directement à partir de la cible.

## 3. Dictionnaire complet des colonnes

| # | Colonne | Type | Description | Exemple |
|---|---|---|---|---|
| 1 | `id_etudiant` | texte | Identifiant unique de l'étudiant·e | `UASZ-2026-01234` |
| 2 | `nom` | texte | Nom de famille — **à ne pas utiliser comme variable** | `Diatta` |
| 3 | `prenom` | texte | Prénom — **à ne pas utiliser comme variable** | `Aïssatou` |
| 4 | `sexe` | catégorie | `M` ou `F` | `F` |
| 5 | `age` | entier | Âge en années au moment du bilan annuel (18 à 29) | `21` |
| 6 | `nationalite` | catégorie | Sénégalaise, ou pays de la sous-région (6 valeurs) | `Sénégalaise` |
| 7 | `region_origine` | catégorie | Région d'origine (Sénégal) ou `Étranger - {pays}` (19 valeurs) | `Ziguinchor` |
| 8 | `ufr` | catégorie | Unité de Formation et de Recherche (4 valeurs) | `UFR Sciences et Technologies` |
| 9 | `filiere` | catégorie | Filière précise (20 valeurs, cf. annexe) | `Licence Informatique` |
| 10 | `niveau_etude` | catégorie | L1, L2, L3, M1 ou M2 | `L2` |
| 11 | `mode_inscription` | catégorie | Présentiel ou Distanciel (FOAD) | `Présentiel` |
| 12 | `serie_bac` | catégorie | Série du baccalauréat (S1, S2, S3, L1, L2, G) | `S2` |
| 13 | `mention_bac` | catégorie | Passable, Assez Bien, Bien, Très Bien | `Assez Bien` |
| 14 | `moyenne_bac` | décimal /20 | Moyenne obtenue au baccalauréat | `12.4` |
| 15 | `annee_obtention_bac` | entier | Année d'obtention du bac | `2024` |
| 16 | `boursier` | Oui/Non | Bénéficie d'une bourse | `Non` |
| 17 | `redoublant` | Oui/Non | Redouble le niveau actuel | `Non` |
| 18 | `nb_redoublements` | entier | Nombre total de redoublements depuis le bac (0 à 3) | `0` |
| 19 | `niveau_education_parents` | catégorie | Aucun, Primaire, Secondaire, Supérieur | `Secondaire` |
| 20 | `distance_domicile_km` | décimal | Distance entre le logement actuel et le campus | `4.2` |
| 21 | `acces_internet_stable` | Oui/Non | Accès jugé stable à Internet | `Oui` |
| 22 | `emploi_parallele` | Oui/Non | Exerce une activité rémunérée en parallèle | `Non` |
| 23 | `participation_vie_associative` | Oui/Non | Membre d'un club/d'une association (Club Info, AEEM…) | `Oui` |
| 24 | `taux_assiduite_pct` | décimal % | Taux de présence aux enseignements | `78.5` |
| 25 | `heures_etude_hebdo` | décimal | Heures d'étude personnelle déclarées / semaine | `9.0` |
| 26 | `nb_absences_non_justifiees` | entier | Nombre d'absences non justifiées sur l'année | `6` |
| 27 | `moyenne_semestre1` | décimal /20 | Moyenne du 1er semestre (connue avant la prédiction) | `11.8` |
| 28 | `moyenne_generale_annuelle` | décimal /20 | **CIBLE** — absente de `test.csv` | `12.1` |
| 29 | `resultat_annuel` | Admis/Ajourné | Dérivé de la cible, informatif uniquement, absent de `test.csv` | `Admis` |

`test.csv` contient les colonnes 1 à 27 uniquement (pas les colonnes 28-29).

## 4. Valeurs manquantes

Les colonnes suivantes contiennent des valeurs manquantes (`NaN`), comme dans
toute enquête déclarative — c'est l'occasion de réutiliser ce que vous avez vu
au Module 5 (Nettoyage des données). Taux constatés sur `train.csv` :

| Colonne | Taux de valeurs manquantes |
|---|---|
| `niveau_education_parents` | 11,2 % |
| `emploi_parallele` | 8,9 % |
| `acces_internet_stable` | 8,7 % |
| `heures_etude_hebdo` | 6,8 % |
| `distance_domicile_km` | 5,1 % |
| `participation_vie_associative` | 4,0 % |

Aucune valeur manquante dans l'identifiant, les variables démographiques de
base, `moyenne_bac`, `moyenne_semestre1` ni dans la cible. Les mêmes colonnes
sont concernées dans `validation.csv` et `test.csv`, à des taux comparables :
votre chaîne de traitement doit donc savoir imputer ces valeurs **aussi au
moment de la prédiction**, et pas seulement à l'entraînement.

## 5. Repères statistiques (sur `train.csv`)

**La cible**

- Moyenne générale annuelle : **moyenne 10,92/20**, écart-type 3,27, min 1,50, max 19,50
- Taux de réussite (`resultat_annuel = Admis`) : **61,8 %**


**Structure de l'effectif**

- 20 filières réparties sur les 4 UFR : Sciences Économiques et Sociales 37,9 %,
  Sciences et Technologies 35,8 %, Lettres, Arts et Sciences Humaines 19,1 %,
  Sciences de la Santé 7,2 %
- Aucune filière sous 2,1 % de l'effectif (soit au moins ~64 étudiant·es dans
  `train`) : les analyses par filière restent pertinentes partout
- Niveaux : L1 36,7 %, L2 29,9 %, L3 24,5 %, M1 4,7 %, M2 4,1 %
- Mentions au bac : Passable 62,3 %, Assez Bien 22,7 %, Bien 12,5 %, Très Bien 2,4 %
- 91,0 % d'étudiant·es sénégalais·es, 9,0 % issus de la sous-région
  (Guinée-Bissau, Gambie, Guinée, Mauritanie, Mali)


## 6. Annexe — les 20 filières couvertes

**UFR Sciences et Technologies** : Informatique · Mathématiques
Fondamentales et Appliquées · Physique · Chimie · Agroforesterie ·
Géographie · Master Génie Logiciel · Licence Professionnelle Création
Multimédia

**UFR Sciences Économiques et Sociales** : Gestion des Entreprises · Droit
(Sciences Juridiques) · Analyse et Politiques Économiques · Informatique
Appliquée à la Gestion des Organisations · Sociologie · Tourisme · Master
MIAGE · Master Entrepreneuriat et Développement (ENDEV)

**UFR Lettres, Arts et Sciences Humaines** : Lettres Modernes · Langues
Étrangères Appliquées (LEA) · Histoire et Civilisations

**UFR Sciences de la Santé** : Doctorat en Médecine (PCEM/DCEM)

---
*Document remis aux équipes — Hackathon ML Study JAMS · Cohorte 1 · UASZ AI Community*
