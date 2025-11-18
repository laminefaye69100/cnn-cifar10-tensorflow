# 📘 Classification d’Images – CNN sur CIFAR-10 (TensorFlow/Keras)

Projet complet de classification d’images basé sur un **réseau de neurones convolutionnel (CNN)**, entraîné entièrement **from scratch** sur le dataset CIFAR-10.

Ce projet illustre toutes les étapes essentielles d’un pipeline vision professionnel :  
préparation des données → conception du modèle → entraînement contrôlé → évaluation avancée → analyse d’erreurs.

---

# ✨ Objectifs du projet

- Comprendre comment construire un CNN **from scratch**
- Maîtriser un pipeline complet TensorFlow/Keras  
- Apprendre à analyser un modèle : courbes, métriques, erreurs  
- Créer un projet propre et réutilisable pour un portfolio IA  
- Servir de base au transfer learning (ResNet, EfficientNet…)

---

# 🧠 Fonctionnalités principales

## 🖼️ Préparation et exploration du dataset
- Chargement complet de CIFAR-10  
- Visualisation des 10 classes  
- Normalisation en `[0,1]`  
- Split **stratifié** train / validation / test  
- Compréhension des difficultés : images petites, classes proches

## 🧩 CNN construit from scratch
- Architecture compacte mais efficace :
  - 3 blocs Conv2D + ReLU + MaxPool
  - Dense(128) + Dropout(0.5)
  - Softmax final (10 classes)
- ~356k paramètres  
- Suffisant pour bien apprendre CIFAR-10

## 🛠️ Pipeline d’entraînement avancé
- Optimiseur **Adam (1e-3)**
- Callbacks professionnels :
  - **ModelCheckpoint**
  - **EarlyStopping**
  - **ReduceLROnPlateau**
- Monitoring complet des courbes entraînement/validation

## 📊 Évaluation détaillée
- Accuracy test : **77,36 %**
- Courbes : loss & accuracy  
- Matrice de confusion  
- Classification report  
- Analyse avancée des erreurs (20 pires erreurs)

---

# 📂 Structure du dépôt

```
cnn-cifar10-tensorflow/
│── Classification d’images avec CNN.ipynb   # Notebook principal
│── cnn_baseline_best.keras                  # Meilleur modèle sauvegardé
│── README.md                                # Documentation
└── ...
```

---

# 🧬 Architecture du modèle

```
Conv2D(32, 3×3, ReLU)
MaxPooling

Conv2D(64, 3×3, ReLU)
MaxPooling

Conv2D(128, 3×3, ReLU)
MaxPooling

Flatten
Dense(128, ReLU)
Dropout(0.5)

Dense(10, Softmax)
```

Paramètres totaux : **≈ 356 000**

---

# 📈 Résultats

### ✔ Accuracy validation max : ~78 %  
### ✔ Accuracy test : **77,36 %**

### Forces  
- Très bonnes performances sur les véhicules  
- Modèle stable grâce aux callbacks  
- Generalisation cohérente pour un CNN “from scratch”

### Faiblesses  
- Images trop petites → classes animales difficiles  
- Confusions cat/dog, truck/automobile, airplane/ship

---

# 🔍 Analyse des erreurs (Top 20 confident errors)

Le notebook inclut une visualisation des **erreurs où le modèle est le plus confiant**, révélant :

- Ambiguïtés structurelles (truck ↔ automobile)  
- Angles atypiques  
- Manque de texture ou de lumière  
- Bruit fortement présent sur certaines images  

---

# 🛠 Installation

## 1️⃣ Installer les dépendances

```bash
pip install tensorflow numpy matplotlib scikit-learn
```

## 2️⃣ Lancer Jupyter Notebook

```bash
jupyter notebook
```

Puis ouvrez :

```
Classification d’images avec CNN.ipynb
```

---

# 🚀 Comment utiliser le notebook

1. Charger le dataset CIFAR-10  
2. Explorer les classes  
3. Normaliser et splitter les données  
4. Construire le CNN baseline  
5. Entraîner avec callbacks  
6. Analyser les performances  
7. Visualiser les erreurs top-20  
8. Conclusion + pistes d’amélioration  

---

# 🧩 Pistes d’amélioration

Pour viser **85–90 %**, vous pouvez :

- Ajouter **Batch Normalization**  
- Intégrer une **data augmentation** plus élaborée  
- Augmenter la profondeur du CNN  
- Ajouter du L2 regularization  
- Passer au **Transfer Learning** (ResNet50, EfficientNet…)  
- Entraîner sur des images en 224×224  

---

# 🧑‍💻 Compétences démontrées

- Manipulation de dataset image  
- Construction d’un CNN  
- Entraînement complet avec callbacks  
- Analyse des performances  
- Interprétation des erreurs  
- Propositions d’améliorations  
- Structuration d’un projet IA propre et lisible  

---

# 👨‍🎓 Auteur  
**Amadou Lamine Faye**  
GitHub : https://github.com/laminefaye69100  

---

# 📜 Licence  
Projet disponible pour usage personnel, académique et démonstration.

---

# 📝 Notes supplémentaires

- Fonctionne sans GPU (CPU ok)  
- Modèle compact et rapide  
- Compatible Windows / macOS / Linux  
- TensorFlow 2.20+ recommandé  
