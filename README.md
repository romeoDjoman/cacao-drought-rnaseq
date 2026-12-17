# Cacao drought RNA-seq

Dans ce projet, je réanalyse des données RNA-seq du cacaoyer (*Theobroma cacao*) pour étudier la réponse des feuilles au déficit hydrique.

Je m'intéresse à deux groupes de plants, prélevés à 5 h : des plants arrosés et des plants privés d'arrosage. Chaque groupe comprend trois réplicats biologiques.

## Objectif

Comparer l'expression des gènes entre les deux conditions afin d'identifier les gènes dont l'activité varie lorsque l'eau devient limitante.

## Données

Les données proviennent du [Cacao Gene Atlas](https://www.ncbi.nlm.nih.gov/bioproject/936437) (BioProject `PRJNA933172`), un jeu de données RNA-seq produit par le laboratoire Guiltinan-Maximova à Penn State.

- matrice de comptages : `Additional_File_6._Replicate_Count_Data_and_Metadata.xlsx` ;
- métadonnées des bibliothèques : `data/metadata/cacao-runinfo.csv`.

La matrice de comptages n'est pas incluse dans le dépôt car elle est trop volumineuse. Elle doit être placée dans `data/raw/` pour reproduire l'analyse.

## Démarche

1. vérifier les métadonnées et sélectionner les échantillons pertinents ;
2. préparer une matrice de comptages pour l'analyse différentielle ;
3. comparer les plants arrosés et les plants soumis au déficit hydrique ;
4. présenter les résultats sous forme de tableaux et de figures, puis les replacer dans leur contexte biologique.

## Organisation

```text
data/
├── metadata/      # métadonnées des bibliothèques RNA-seq
├── raw/           # données sources, non versionnées
└── processed/     # données préparées pendant l'analyse
docs/              # notes et documentation
results/           # figures et tableaux produits
scripts/           # scripts d'analyse
```

## Ressources utiles

- [Cacao SCA eFP Browser](https://bar.utoronto.ca/efp_cacao_sca/cgi-bin/efpWeb.cgi)
- [Cacao CCN eFP Browser](https://bar.utoronto.ca/efp_cacao_ccn/cgi-bin/efpWeb.cgi)
- [Cacao TC eFP Browser](https://bar.utoronto.ca/efp_cacao_tc/cgi-bin/efpWeb.cgi)
