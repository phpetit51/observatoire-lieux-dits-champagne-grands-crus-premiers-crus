# Lieux-dits viticoles des communes grand cru et premier cru de Champagne

Jeu de données de l'**Observatoire VITACEAE** (Reims, France), version 2.4 (décembre 2026). Il mesure la vigne de chaque lieu-dit cadastral dans les 59 communes de la Marne citées au cahier des charges de l'AOC Champagne pour les mentions « grand cru » (17 communes) et « premier cru » (42 communes).

- **Étude complète** (méthode, cartes, lecture des résultats, questions fréquentes) : [vitaceae.fr, Observatoire](https://vitaceae.fr/observatoire/droit-rural-du-foncier-viticole/lieux-dits-champagne-grands-crus-premiers-crus/)
- **Version de référence (PDF, données, géométries)** : [DOI 10.5281/zenodo.25105086](https://doi.org/10.5281/zenodo.25105086)
- **Version anglaise de l'étude** : [DOI 10.5281/zenodo.25105854](https://doi.org/10.5281/zenodo.25105854)
- **Mêmes tables sur Hugging Face** : [phpetit/observatoire-lieux-dits-champagne-grands-crus-premiers-crus](https://huggingface.co/datasets/phpetit/observatoire-lieux-dits-champagne-grands-crus-premiers-crus)

## Résultats principaux

- 2 321 lieux-dits viticoles (au moins 0,5 ha de vigne, tolérance de 5 m), pour 11 216 ha de vigne.
- Surface de vigne médiane par lieu-dit : 4,2 ha dans les communes grand cru, 3,3 ha dans les communes premier cru.
- Selon la commune grand cru, la médiane va de 3,5 à 8,9 ha.

## Fichiers

| Fichier | Lignes | Contenu |
|---|---|---|
| `T3_lieux_dits_viticoles.csv` | 2 321 | Lieux-dits viticoles : secteur, mention, nom normalisé et nom cadastral, surface, vigne à 0, 5 et 10 m, part dans la vigne de la commune, rang, classe de taille |
| `T1_lieux_dits.csv` | 4 140 | Tous les lieux-dits d'au moins 0,05 ha des 59 anciennes communes, avec la vigne à 0, 5 et 10 m |
| `T2_anciennes_communes.csv` | 59 | Surface, vigne et nombre de lieux-dits par ancienne commune |
| `T4_secteurs_mentions.csv` | 10 | Synthèse par secteur et par mention (moyenne, médiane, 9e décile, maximum) |
| `T5_classes_de_taille.csv` | 12 | Répartition des lieux-dits et de la vigne par classe de taille |
| `T6_communes.csv` | 59 | Synthèse par commune : lieu-dit principal, part des trois premiers |
| `T7_noms_recurrents.csv` | 2 060 | Noms de lieux-dits et communes où ils reviennent |

Surfaces en hectares, parts en proportion (0 à 1). Les géométries (GeoPackage en Lambert 93, GeoJSON en WGS 84) et les cartes sont dans le dépôt Zenodo.

## Sources

- Cahier des charges de l'AOC Champagne homologué par l'arrêté du 24 novembre 2026 (listes grand cru et premier cru identiques au texte du 31 juillet 2025).
- Cadastre Etalab (DGFiP), Marne, édition du 1er septembre 2026 : lieux-dits.
- IGN BD TOPO V3, zones de végétation « Vigne », extraction du 5 décembre 2026.

## Limites

La vigne mesurée est la vigne cartographiée par l'IGN, pas l'aire délimitée de l'AOC (non publiée en données ouvertes). Les secteurs sont un regroupement de présentation sans valeur réglementaire.

## English summary

Vineyard area of every cadastral lieu-dit in the 59 Champagne villages entitled to the "grand cru" (17) or "premier cru" (42) mention: 2,321 lieux-dits with at least 0.5 ha of vines, 11,216 ha in total; median vineyard area per lieu-dit 4.2 ha in grand cru villages and 3.3 ha in premier cru villages. Full study and maps: [vitaceae.fr](https://vitaceae.fr/observatoire/droit-rural-du-foncier-viticole/lieux-dits-champagne-grands-crus-premiers-crus/). English paper: [DOI 10.5281/zenodo.25105854](https://doi.org/10.5281/zenodo.25105854).

## Citation

Petit, P. (2026). *Les lieux-dits viticoles des communes grand cru et premier cru de Champagne* (version 2.4). Observatoire VITACEAE. https://doi.org/10.5281/zenodo.25105086

Licence CC BY 4.0.
