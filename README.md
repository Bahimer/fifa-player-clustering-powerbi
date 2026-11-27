# Segmentation des joueurs FIFA 23 · Python + Power BI

Peut-on regrouper automatiquement les joueurs de football selon leur **style de jeu**, à partir de leurs six statistiques FIFA (vitesse, tir, passe, dribble, défense, physique) ? Et ces groupes correspondent-ils à des rôles réels sur le terrain ?

Projet en deux parties : un notebook Python (préparation, K-Means, ACP) et un rapport Power BI pour explorer les profils.

![Projection ACP des joueurs](img/acp.png)

## Résultat

5 profils, nommés d'après le poste majoritaire de leurs joueurs :

| Profil | Joueurs | Poste majoritaire | Exemples |
|---|---|---|---|
| Ailier / meneur offensif | 3 766 | 76 % ailiers ou meneurs | Messi, Mbappé, Salah |
| Attaquant de pointe | 2 750 | 80 % avant-centres | Lewandowski, Haaland, Immobile |
| Défenseur central | 3 420 | 84 % défenseurs centraux | Van Dijk, Rúben Dias, Rüdiger |
| Latéral | 4 685 | 55 % latéraux | Walker, T. Hernández, Carvajal |
| Milieu | 3 221 | 66 % milieux | De Bruyne, Casemiro, Kimmich |

![Statistiques moyennes par profil](img/profils.png)

## Démarche

1. **Données** : extrait du *FIFA 23 Complete Player Dataset* (Kaggle), 50 000 premières lignes. Un même joueur y apparaît jusqu'à 4 fois (mises à jour successives) : après dédoublonnage, il reste **17 842 joueurs de champ** (les gardiens n'ont pas ces six statistiques).
2. **Séparer le style du niveau** : sur les notes brutes, K-Means regroupait les joueurs par niveau (Van Dijk et Kanté se retrouvaient avec Messi). Chaque statistique est donc exprimée par rapport à la moyenne du joueur, puis standardisée.
3. **Choix de k** : méthode du coude et score de silhouette. La silhouette reste autour de 0,25 entre k = 3 et k = 6 (les profils se chevauchent) ; k = 5 est le premier découpage où chaque groupe correspond à un rôle clair.
4. **Lecture des groupes** : croisement avec les postes réels, et non nommage à la main.
5. **ACP** sur deux axes pour visualiser les groupes (78 % de la variance).

![Choix du nombre de groupes](img/choix_k.png)

## Rapport Power BI

Projet au format **PBIP** (`fifa-player-clustering.pbip`), versionné en TMDL et PBIR. Trois pages : profils (KPI, effectifs, statistiques moyennes), carte ACP avec les meilleurs joueurs du profil sélectionné, et table des joueurs avec la marge de progression (potentiel − note). Filtres synchronisés par profil et nationalité.

![Page Profils](img/powerbi-profils.png)

| Carte ACP | Joueurs et potentiel |
|---|---|
| ![Carte ACP](img/powerbi-carte-acp.png) | ![Joueurs](img/powerbi-joueurs.png) |

Les données sont lues directement depuis ce dépôt (paramètre `DataUrl`) : ouvrir le `.pbip` et cliquer sur **Actualiser** suffit, sur n'importe quel PC.

## Limites

- Séparation modérée entre groupes : beaucoup de joueurs sont polyvalents.
- Six statistiques seulement : les sous-statistiques FIFA (interceptions, centres, finition…) permettraient d'aller plus loin, par exemple pour séparer un milieu récupérateur d'un meneur de jeu.
- Dédoublonnage sans identifiant joueur (nom, nationalité, club, âge) : un joueur transféré en cours de saison reste en double (Cristiano Ronaldo, Manchester United puis Al Nassr).

## Structure

```
data/fifa23_players.csv            extrait dédoublonné (entrée du notebook)
data/players_with_profiles.csv     résultat : profil et coordonnées ACP par joueur
notebooks/clustering_analysis.ipynb
img/                               graphiques du notebook
fifa-player-clustering.pbip        rapport Power BI
```

Stack : Python (pandas, scikit-learn, matplotlib) · Power BI (DAX, Power Query, PBIP)
