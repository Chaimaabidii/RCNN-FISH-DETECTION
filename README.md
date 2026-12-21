# Détection d'objets avec R-CNN

Ce dépôt contient les expérimentations de détection d'objets basées sur les familles Fast R-CNN, Faster R-CNN et Mask R-CNN, réalisées dans le cadre du PFE.

## Contenu

- `fast_rcnn.ipynb` et `fast_rcnn_pfe.ipynb` : expérimentations Fast R-CNN.
- `faster_rcnn.ipynb` et `faster_rcnn_pfe.ipynb` : expérimentations Faster R-CNN.
- `mask_rcnn_pfe .ipynb` : expérimentation Mask R-CNN.

## Prérequis

- Python 3.9 ou supérieur
- PyTorch et Torchvision
- Jupyter Notebook / JupyterLab

## Utilisation

Lancez le notebook correspondant au modèle souhaité, puis exécutez les cellules dans l'ordre :

```bash
jupyter notebook faster_rcnn_pfe.ipynb
```

Avant l'exécution, renseignez les chemins vers le jeu de données, les annotations et les poids dans le notebook choisi.

## Remarque

Ne versionnez pas les jeux de données, modèles entraînés ni informations sensibles. Référencez-les plutôt par un lien ou une procédure de téléchargement.
