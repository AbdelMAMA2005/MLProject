# 🧠 Projet de Classification - Machine Learning (ML)

[![Python](https://img.shields.io/badge/Python-3.12%2B-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-ee4c2c.svg)](https://pytorch.org/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.0%2B-f7931e.svg)](https://scikit-learn.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Ce repository regroupe plusieurs implémentations de modèles de classification de pointe, allant du **Deep Learning (CNN/MLP)** avec PyTorch à l'**Apprentissage Statistique** avec Scikit-learn. Le projet explore des domaines variés tels que la vision par ordinateur et le diagnostic médical.

---

## 🚀 Fonctionnalités Clés

- **Classification d'Images (CIFAR-10)** : Implémentation de Réseaux de Neurones Convolutifs (CNN) pour la reconnaissance d'objets.
- **Reconnaissance de Chiffres (MNIST)** : Comparaison entre Perceptron Multicouche (MLP) et modèles linéaires.
- **Diagnostic Médical (Breast Cancer)** : Application du ML pour la détection précoce du cancer du sein.
- **Visualisation de Données** : Réduction de dimension (t-SNE/PCA) et matrices de confusion détaillées.
- **Pipeline de Prétraitement** : Augmentation de données avec `Albumentations` et normalisation avancée.

---

## 📊 Aperçu des Résultats

Le dossier `results/` contient les visualisations générées lors de l'entraînement. Voici quelques exemples :

| Classification MNIST | Analyse t-SNE (MNIST) | Matrice de Confusion |
| :---: | :---: | :---: |
| ![MLP Classifier](results/mlp_classifier.png) | ![t-SNE](results/tsne_mnist.png) | ![Confusion Matrix](results/confusion_matrix_mlp_mnist.png) |

---

## 🛠️ Installation

### 1. Cloner le repository
```bash
git clone https://github.com/votre-username/MLProject.git
cd MLProject
```

### 2. Configurer l'environnement
Nous recommandons l'utilisation de **Python 3.12**.

```bash
# Création de l'environnement virtuel
python -m venv .venv

# Activation (Windows)
.venv\Scripts\activate

# Activation (macOS/Linux)
source .venv/bin/activate

# Installation des dépendances
pip install -r requirements.txt
```

---

## 📖 Utilisation

Chaque module est encapsulé dans un Notebook Jupyter (`.ipynb`) pour une expérience interactive :

1.  **MNIST** (`mnist_classifier.ipynb`) : Analyse de base et comparaison de modèles.
2.  **CIFAR-10** (`cifar10_classifier.ipynb`) : Entraînement de modèles de Deep Learning complexes.
3.  **Medical** (`breast_cancer_classifier.ipynb`) : Analyse de données tabulaires médicales.

Ouvrez simplement les fichiers dans VS Code ou Jupyter Lab pour commencer l'exploration.

---

## 📁 Architecture du Projet

```text
.
├── breast_cancer_classifier.ipynb  # Diagnostic médical
├── cifar10_classifier.ipynb        # Vision (Deep Learning)
├── mnist_classifier.ipynb          # Chiffres manuscrits
├── cbis_ddsm/                      # Dataset médical spécifique
├── data/                           # Stockage local des datasets
├── rapport/                        # Documentation technique (LaTeX)
├── results/                        # Sorties visuelles et modèles
└── requirements.txt                # Dépendances du projet
```

---

## 🛠️ Stack Technique

- **Core** : Python 3.12, NumPy, Pandas
- **Machine Learning** : Scikit-Learn
- **Deep Learning** : PyTorch, Torchvision
- **Visualisation** : Matplotlib, Seaborn
- **Prétraitement** : Albumentations, Pillow

---

## 📝 Licence

Distribué sous la licence MIT. Voir `LICENSE` pour plus d'informations.

---

*Développé avec ❤️ par *[Abdel MAMA et son équipe]*
