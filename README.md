# ASTER, CASE 3 : expertise indépendante d'images du CCR
Tous les résultats se trouvent dans le dossier [results](results/).
Le notebook [analysis_starter.ipynb](analysis_starter.ipynb) contient le code et les sorties, dont les graphiques, également enregistrés dans [results/figures](results/figures/).

## 1. Objectif et contributions
section1 Deux laboratoires, Northbridge et Westhaven, ont analysé les mêmes images
simulées de cancer colorectal (CCR) et rapportent des résultats différents.
Notre objectif est de refaire une analyse indépendante des 14 images (IHC
EpCAM, immunofluorescence et comptage vivant/mort) afin de déterminer
quelles affirmations de chaque laboratoire sont soutenues par les données.
| Membre | Contribution |
|---|---|
| A | Dépôt Git et branche de travail ; analyse IHC dans Fiji |
| B | Analyse IHC et immunofluorescence dans Fiji |
| C | Comptage vivant/mort ; notebook (nettoyage et graphiques) |
| D | Rédaction du README ; fusion de la branche dans main |

## 2. Méthodes et preuves

Logiciel : Fiji (ImageJ 2.18.0 / 1.54p). Toutes les images sont analysées en entier.

### IHC (EpCAM)
Colour Deconvolution (H DAB), canal Colour_2, seuil 0–150 identique pour les
9 images, mesure du pourcentage de surface (%Area). Le seuil a été vérifié sur
un contrôle positif et un contrôle négatif.

- [Mesures](results/ihc_results.csv)
- [Seuil, positif](results/IHC_POS_01_threshold.png)
- [Seuil, négatif](results/IHC_NEG_01_threshold.png)

Test d'un choix de Westhaven sur IHC_TRT_01 : 8,53 % avec 0–75 contre
34,72 % avec 0–150
([0–75](results/IHC_TRT_01_threshold75.png),
[0–150](results/IHC_TRT_01_threshold150.png)).

### Immunofluorescence
Split Channels, intensité moyenne (Mean) du canal rouge, sans seuil ni
binarisation.

- [Mesures](results/if_results.csv)
- [Preuve](results/IF_measurements.png)

### Comptage vivant/mort
Canaux vert (vivant) et rouge (mort), seuil 80–255, Analyze Particles : taille
200-Infinity px², circularité 0–1, objets de bordure exclus, sans Watershed.
Le seuil 80 a été préféré à 40, qui fusionnait des cellules voisines
(37 contre 52 objets verts avant traitement).

- [Seuil](results/VIAB_threshold.png)
- Avant : [vivantes](results/VIAB_BEFORE_live.csv), [mortes](results/VIAB_BEFORE_dead.csv)
- Après : [vivantes](results/VIAB_AFTER_live.csv), [mortes](results/VIAB_AFTER_dead.csv)
- Contours : [avant vivantes](results/VIAB_BEFORE_live.png), [avant mortes](results/VIAB_BEFORE_dead.png), [après vivantes](results/VIAB_AFTER_live.png), [après mortes](results/VIAB_AFTER_dead.png)
### Rôle des témoins
Le témoin négatif, réalisé sans anticorps primaire, permet de vérifier la présence éventuelle d'une coloration non spécifique (bruit de fond). Le témoin positif, réalisé sur un tissu non traité avec l'anticorps, confirme que la coloration fonctionne correctement et sert de référence pour comparer les résultats.

### Signification du %Area
Le %Area représente le pourcentage de la surface totale de l'image occupée par une coloration brune dépassant le seuil fixé. Il mesure la surface colorée et non directement la quantité de protéine EpCAM. La comparaison des images nécessite donc les mêmes conditions de coloration, d'acquisition et d'analyse, ainsi que le même seuil de détection.

### Fiabilité du comptage
Le seuil de 80 a été préféré au seuil de 40, car ce dernier fusionnait des cellules voisines et pouvait fausser le comptage. Cependant, certaines cellules peuvent encore être mal séparées, les cellules faiblement colorées peuvent être oubliées et celles situées sur les bords sont exclues. Enfin, l'utilisation d'une seule image avant et après traitement limite la représentativité et la fiabilité des résultats.
### Preuves visuelles
![IHC positif, seuil 0–150](results/IHC_POS_01_threshold.png)
![IHC négatif, seuil 0–150](results/IHC_NEG_01_threshold.png)
![IHC traité, seuil 0–75](results/IHC_TRT_01_threshold75.png)
![IHC traité, seuil 0–150](results/IHC_TRT_01_threshold150.png)
![Mesures IF](results/IF_measurements.png)
![Seuil vivant/mort 80–255](results/VIAB_threshold.png)
![Avant, cellules vivantes](results/VIAB_BEFORE_live.png)
![Avant, cellules mortes](results/VIAB_BEFORE_dead.png)
![Après, cellules vivantes](results/VIAB_AFTER_live.png)
![Après, cellules mortes](results/VIAB_AFTER_dead.png)


## 3. Évaluation FAIR, qualité des données et nettoyage
### Nettoyage de measurements_raw.csv
34 lignes avant nettoyage, 30 après. Le fichier source n'est pas modifié.

| Problème | Ligne | Décision et raison |
|---|---|---|
| Doublon | Northbridge, IHC_NEG_01 | Supprimé : mesure comptée deux fois |
| Doublon | Westhaven, IHC_NEG_02 | Supprimé : mesure comptée deux fois |
| Valeur manquante | Northbridge, IHC_NEG_02 | Exclue : aucune valeur inventée |
| Surface de 140 % | Westhaven, IHC_TRT_03 | Exclue : impossible au-delà de 100 % |

Conséquence : deux moyennes reposent sur 2 images au lieu de 3.

[Données nettoyées](results/measurements_clean.csv)

### Évaluation FAIR
- Facile à trouver : … Pas de DOI ni de description détaillée des données.
  *Amélioration  ajouter des métadonnées et une description des fichiers.
- Accessible : … Fichiers remis uniquement au groupe.
  *Amélioration  les déposer dans un dépôt accessible, avec des droits d'accès définis.
- Interopérable : … Formats CSV et TIF, mais colonnes non expliquées.
  *Amélioration  ajouter un dictionnaire de données (colonnes, unités, signification).
- Réutilisable : … Pas de licence ; méthodes décrites seulement en partie.
  *Amélioration  ajouter une licence et documenter les paramètres d'analyse.

## 4. Résultats et comparaison
### IHC (surface marquée moyenne, 
| Équipe | Négatif | Positif | Traité | Diminution |
|---|---:|---:|---:|---:|
| Indépendante | 0,00 | 55,37 | 33,14 | 40,14 |
| Northbridge | 0,07 (n=2) | 66,61 | 47,98 | 27,97 |
| Westhaven | 0,00 | 55,51 | 8,72 (n=2) | 84,30 |

![IHC](results/figures/ihc_comparison.png)
[Synthèse IHC](results/ihc_summary.csv)

### Immunofluorescence (intensité moyenne du rouge, 0–255)
| Équipe | Négatif | Positif | Traité |
|---|---:|---:|---:|
| Indépendante | 1,58 | 64,05 | 28,81 |
| Northbridge | 1,58 | 64,05 | 28,81 |
| Westhaven | 0,00 | 135,57 | 42,19 |

### Viabilité apparente (%)
| Équipe | Avant | Après |
|---|---:|---:|
| Indépendante | 91,23 | 50,91 |
| Northbridge | 86,05 | 50,00 |
| Westhaven | 91,23 | 50,91 |

![Viabilité](results/figures/viability_comparison.png)
[Synthèse viabilité](results/viability_summary.csv) · [Toutes les mesures](results/comparison_all.csv)

### Ce que nous observons<>
Les résultats montrent une diminution des signaux mesurés après traitement dans les trois analyses.

IHC. Dans l’analyse indépendante, la surface marquée moyenne passe de 55,37 % (positif) à 33,14 % (traité), soit une diminution de 40,14 %. Ce résultat diffère de ceux de Northbridge (27,97 et de Westhaven, qui montre une diminution plus forte (84,30 %). La valeur indépendante de la condition positive est proche de celle de Westhaven, mais les valeurs de la condition traitée diffèrent considérablement entre les laboratoires.

Immunofluorescence. L’intensité du rouge passe de 64,05 (positif) à 28,81 (traité). Northbridge rapporte exactement les mêmes valeurs, tandis que Westhaven montre des intensités plus élevées dans les deux conditions (135,57 et 42,19). Malgré ces différences, les trois jeux de données montrent une diminution après traitement.

Viabilité apparente. La viabilité passe de 91,23 % avant traitement à 50,91 % après. Westhaven rapporte les mêmes valeurs, tandis que Northbridge passe de 86,05 % à 50,00 %. Les trois jeux de données indiquent donc une diminution similaire de la viabilité apparente.
Les différences de résultats sont principalement dues aux différences de seuillage : 0–75 sur les champs traités chez Westhaven (IHC), la binarisation de ses images (IF) et les seuils 40 ou 80 (comptage).


## 5. Verdict scientifique et limites
• IHC : Nos résultats soutiennent l’hypothèse d’une diminution du marquage après traitement, mais ne soutiennent pas une inhibition complète du signal, car la surface moyenne marquée passe de 55,37 % (non traité) à 33,14 % (traité), soit une diminution de 40,14 %. Le marquage reste donc présent après traitement.
 • IF : Mesurer sans binarisation (comme nous et Northbridge) est préférable, car cela mesure l’intensité du signal, elle montre une réduction nette de l’intensité moyenne du signal rouge, passant de 64,045 à 28,813 après traitement. Cette méthode permet de visualiser directement la distribution du signal fluorescent dans les cellules.
 • Viabilité : Nos résultats sont en accord avec une diminution de la viabilité cellulaire après traitement, car le pourcentage de cellules viables passe de 91,23 % avant traitement à 50,91 % après traitement. Cela indique une augmentation importante de la mortalité cellulaire, suggérant un effet cytotoxique du traitement.
Limites
 • IHC : La quantification dépend du choix du seuil de segmentation dans Fiji. En effet, le résultat varie de 8,53 % à 34,72 % selon le seuil utilisé (75 ou 150), ce qui peut influencer l’estimation de la surface marquée sur IHC_TRT_01.
 • IF : L’intensité de fluorescence peut être influencée par les paramètres d’acquisition, le bruit de fond. Il est donc important de conserver les mêmes conditions d’analyse pour comparer les échantillons.
 • Viabilité : Le nombre de cellules analysées reste limité (57 cellules avant et 55 après traitement). De plus, la diminution de viabilité ne permet pas, à elle seule, de déterminer le mécanisme responsable de la mort cellulaire.
- Images : les images IHC et IF traitées sont des dérivés numériques des champs positifs ; elles ne prouvent pas un effet biologique du traitement.
 • Comparaison entre laboratoires : Les trois équipes ont analysé les mêmes images ; les écarts viennent donc de l’analyse (seuils, binarisation, valeurs exclues).Remarque scientifique : En l’absence de répétitions expérimentales suffisantes et d’analyses statistiques, il n’est pas possible de conclure à une différence statistiquement significative.

## 6. Reproduction et assistance utilisée
### Reproduction
1. Images originales dans images/, mesures des laboratoires dans
   measurements_raw.csv.
2. Refaire les mesures dans Fiji avec les paramètres de la section 2 et les
   reporter dans fiji_results.csv.
3. Ouvrir analysis_starter.ipynb dans Google Colab, charger
   measurements_raw.csv et fiji_results.csv, puis « Tout exécuter ».
4. Les tableaux et graphiques sont produits dans results/.

### Assistance utilisée
- Claude (IA) : guidage dans Git et Fiji, explications, code Python
  du notebook, structure du README .
Les mesures Fiji ont été réalisées par le groupe.
