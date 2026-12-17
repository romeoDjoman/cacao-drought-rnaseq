# Réponse transcriptomique du cacaoyer au déficit hydrique

*Réanalyse du Cacao Gene Atlas : comparaison de feuilles prélevées à 5 h chez des plants arrosés et des plants privés d'arrosage.*

**Mots-clés :** bioinformatique végétale · RNA-seq · expression différentielle · déficit hydrique · *Theobroma cacao*

## Objectif

Ce projet étudie la réponse transcriptionnelle des feuilles de cacaoyer (*Theobroma cacao*) au déficit hydrique. Il s'appuie sur les données publiques du **Cacao Gene Atlas** et compare, à 5 h, des plants arrosés à des plants privés d'arrosage (trois réplicats biologiques par condition).

L'objectif est d'identifier les gènes dont l'expression varie entre les deux conditions, tout en distinguant cette réponse de la variabilité associée à l'heure de prélèvement. Les résultats décrivent les conditions expérimentales étudiées ; ils ne permettent pas à eux seuls de conclure sur la tolérance à la sécheresse au champ.

## Données

| Ressource | Description |
| --- | --- |
| [Cacao Gene Atlas](https://www.ncbi.nlm.nih.gov/bioproject/936437) | Jeu de données RNA-seq public du laboratoire Guiltinan-Maximova (Penn State) |
| BioProject | `PRJNA933172` |
| Matrice de comptages | Fichier `Additional_File_6._Replicate_Count_Data_and_Metadata.xlsx` téléchargé depuis Dryad |
| Métadonnées des runs | `data/metadata/cacao-runinfo.csv` |

Les fichiers bruts et les matrices de comptages, volumineux, ne sont pas versionnés dans Git. Ils doivent être placés dans `data/raw/` après téléchargement.

## Structure du dépôt

```text
.
├── data/
│   ├── raw/           # données sources, non versionnées
│   ├── metadata/      # métadonnées versionnées des bibliothèques RNA-seq
│   └── processed/     # jeux de données générés, non versionnés
├── docs/              # documentation et notes de travail
├── results/           # tableaux et figures générés, non versionnés
├── scripts/           # scripts d'analyse reproductibles
├── cacao-runinfo.csv  # métadonnées des runs SRA
└── README.md          # page d'accueil du projet
```

## Analyse prévue

1. Sélectionner les six bibliothèques correspondant aux feuilles prélevées à 5 h.
2. Vérifier les métadonnées, l'intégrité des comptages et la qualité des échantillons.
3. Construire une matrice de comptages adaptée à l'analyse différentielle.
4. Comparer les conditions « arrosé » et « déficit hydrique » avec une méthode statistique documentée.
5. Produire des tableaux, figures et une interprétation biologique reproductibles.

## Résultats

L'analyse est en cours. Les méthodes, seuils statistiques, résultats et interprétation seront ajoutés au fur et à mesure dans `docs/` et `results/`.

## Références et ressources utiles

- [Cacao SCA eFP Browser](https://bar.utoronto.ca/efp_cacao_sca/cgi-bin/efpWeb.cgi)
- [Cacao CCN eFP Browser](https://bar.utoronto.ca/efp_cacao_ccn/cgi-bin/efpWeb.cgi)
- [Cacao TC eFP Browser](https://bar.utoronto.ca/efp_cacao_tc/cgi-bin/efpWeb.cgi)

## Licence

À préciser avant publication du dépôt.
