# Tutoriel FAIR : Traitement d'image avec Python

Ce dépôt propose un tutoriel interactif (Jupyter Notebook) pour illustrer les principes FAIR appliqués à un projet de traitement d’image, selon les recommandations du CNRS.

## Objectifs

- Montrer comment organiser un dépôt scientifique FAIR
- Fournir un exemple de traitement d’image simple en Python
- Associer données, code, et documentation reproductible

## Contenu

- `notebooks/` : tutoriel interactif
- `data/` : images exemples
- `environment.yml` : installation des dépendances

## Installation

```bash
conda env create -f environment.yml
conda activate traitement-image
jupyter notebook
