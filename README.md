# Réponse transcriptomique des feuilles de cacaoyer soumises au déficit hydrique

### Réanalyse RNA-seq du *Cacao Gene Atlas* à 5 h

Dans ce projet, je réanalyse des données RNA-seq publiques du cacaoyer (*Theobroma cacao*) pour étudier la réponse des feuilles au déficit hydrique. Je compare deux conditions expérimentales — plants arrosés et plants privés d'arrosage — afin d'identifier les gènes dont l'expression varie face au manque d'eau.

Ce travail me permet de mettre en pratique la préparation de données transcriptomiques, l'analyse d'expression différentielle et l'interprétation biologique de résultats RNA-seq dans un contexte de biologie végétale.

![Cabosse et feuilles de cacaoyer](assets/cacao-drought-hero.png)

*Image d'illustration — cabosse et feuilles de cacaoyer ; elle ne représente pas les échantillons étudiés.*

## Résumé

Le déficit hydrique est un facteur important pour le cacaoyer (*Theobroma cacao*), une espèce dont la production peut être affectée lorsque la disponibilité en eau diminue. Dans ce projet, je réanalyse un sous-ensemble de données RNA-seq du *Cacao Gene Atlas* afin de comparer l'expression des gènes dans des feuilles de plants arrosés et de plants privés d'arrosage.

L'analyse porte sur des prélèvements réalisés à 5 h, avec trois réplicats biologiques par condition. Elle vise à mettre en évidence les gènes dont l'expression varie dans les feuilles lors d'un déficit hydrique, puis à replacer ces variations dans leur contexte biologique.

> **Question de recherche** — Quelles différences d'expression génique observe-t-on dans les feuilles de cacaoyer entre des plants arrosés et des plants soumis à un déficit hydrique, à un même moment de la journée ?

## Contexte scientifique

Le cacaoyer est sensible au manque d'eau : celui-ci peut modifier les échanges gazeux, la photosynthèse et, à terme, la production. Étudier la réponse des feuilles permet d'observer une partie des mécanismes moléculaires mobilisés par la plante face à cette contrainte.

Le [*Cacao Gene Atlas*](https://pmc.ncbi.nlm.nih.gov/articles/PMC11201900/) rassemble des transcriptomes répliqués couvrant différents tissus, stades de développement et situations de stress. Ce jeu de données constitue une base utile pour explorer la réponse transcriptionnelle du cacaoyer. Les travaux consacrés au stress hydrique chez *T. cacao* montrent également que cette espèce est sensible au déficit en eau et que sa réponse dépend du génotype et des conditions expérimentales ([Osorio Zambrano *et al.*, 2021](https://pmc.ncbi.nlm.nih.gov/articles/PMC8450537/)).

## Dispositif étudié

| Élément | Description |
| --- | --- |
| Organisme | *Theobroma cacao* L. |
| Tissu | Feuilles |
| Horaire de prélèvement | 5 h |
| Conditions comparées | Plants arrosés / plants privés d'arrosage |
| Réplication | 3 réplicats biologiques par condition |
| Type de données | Comptages RNA-seq |
| Ressource d'origine | [NCBI BioProject PRJNA933172](https://www.ncbi.nlm.nih.gov/bioproject/936437) |

## Objectif de l'analyse

Comparer l'expression des gènes entre les deux conditions afin d'identifier les transcrits dont l'abondance varie lorsque l'eau devient limitante. Les résultats décriront la réponse observée dans ce jeu de données ; ils ne suffiront pas, à eux seuls, à conclure sur la tolérance à la sécheresse au champ.

## Démarche

1. vérifier les métadonnées et sélectionner les échantillons concernés ;
2. préparer une matrice de comptages adaptée à l'analyse différentielle ;
3. comparer les profils d'expression entre les deux conditions ;
4. examiner les gènes et processus biologiques les plus marquants ;
5. produire des tableaux et figures reproductibles.

## Données et reproductibilité

Les données proviennent du *Cacao Gene Atlas* ([Kulesza *et al.*, 2024](https://doi.org/10.1186/s12870-024-05171-9)). Le dépôt contient les métadonnées des bibliothèques dans `data/metadata/cacao-runinfo.csv`.

La matrice de comptages `Additional_File_6._Replicate_Count_Data_and_Metadata.xlsx` n'est pas incluse, car elle est trop volumineuse pour GitHub. Pour reproduire l'analyse, il faut la télécharger depuis la ressource d'origine puis la placer dans `data/raw/`.

## Organisation du dépôt

```text
assets/            # image de couverture du projet
data/
├── metadata/      # métadonnées des bibliothèques RNA-seq
├── raw/           # données sources, non versionnées
└── processed/     # données préparées pendant l'analyse
docs/              # notes et documentation
results/           # figures et tableaux produits
scripts/           # scripts d'analyse
```

## Références

- Kulesza, E. *et al.* (2024). [The cacao gene atlas: a transcriptome developmental atlas reveals highly tissue-specific and dynamically-regulated gene networks in *Theobroma cacao* L.](https://doi.org/10.1186/s12870-024-05171-9). *BMC Plant Biology*, 24, 601.
- Osorio Zambrano, M. A. *et al.* (2021). [Cacao (*Theobroma cacao* L.) response to water stress: physiological characterization and antioxidant gene expression profiling in commercial clones.](https://doi.org/10.3389/fpls.2021.700855). *Frontiers in Plant Science*, 12, 700855.
