# calculatrice-python

# 🧮 Calculatrice Pro

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)
[![GitHub stars](https://img.shields.io/badge/Stars-⭐-brightgreen)](https://github.com/votre-username/CalculatricePro/stargazers)

> **Une calculatrice scientifique complète avec interface graphique moderne**

Calculatrice Pro est une application desktop puissante qui combine **calculs scientifiques avancés**, **gestion de mémoire**, **historique intelligent** et **thèmes personnalisables**. Conçue pour les étudiants, ingénieurs et passionnés de mathématiques.

---

## ✨ Fonctionnalités

### 🧮 **Calculs Mathématiques**
| Fonction | Description | Exemple |
|----------|-------------|---------|
| ➕➖✖️➗ | Opérations de base | 2 + 3 × 4 = 14 |
| ^ | Puissance | 2 ^ 3 = 8 |
| √ | Racine carrée | √16 = 4 |
| x² | Carré | 5² = 25 |
| % | Pourcentage | 200% = 2 |
| ! | Factorielle | 5! = 120 |
| 1/x | Inverse | 1/4 = 0.25 |

### 📐 **Fonctions Trigonométriques**
- **sin** : Sinus d'un angle
- **cos** : Cosinus d'un angle  
- **tan** : Tangente d'un angle
- Support des degrés et radians

### 📊 **Logarithmes**
- **log** : Logarithme base 10
- **ln** : Logarithme népérien

### 🧠 **Mémoire Intégrée**
| Touche | Action |
|--------|--------|
| M+ | Ajoute à la mémoire |
| M- | Retire de la mémoire |
| MR | Rappelle la mémoire |
| MC | Efface la mémoire |

### 📜 **Historique Avancé**
- Sauvegarde des 20 derniers calculs
- Réutilisation d'un calcul en un clic
- Export de l'historique en fichier texte

### 🎨 **Thèmes Personnalisables**
- 🌙 Thème sombre (par défaut)
- ☀️ Thème clair
- 🌌 Thème violet
- 🔥 Thème rouge

### ⌨️ **Raccourcis Clavier**
| Touche | Action |
|--------|--------|
| `Entrée` | Calculer |
| `Backspace` | Effacer un caractère |
| `Escape` | Tout effacer |
| `Ctrl+Z` | Annuler |
| `Ctrl+R` | Refaire |
| `m` | Rappeler mémoire |

---

## 🚀 Installation

### Prérequis
- Python 3.8 ou supérieur
- Aucune bibliothèque externe nécessaire (Tkinter est inclus avec Python)

### Installation rapide
bash
# 1. Télécharger le script
git clone https://github.com/votre-username/CalculatricePro.git
cd CalculatricePro

# 2. Lancer l'application
python calculatrice_pro.py



Guide d'Utilisation
1. Calculs de base
text
Exemple : 2 + 3 × 4
1. Appuyez sur : 2
2. Appuyez sur : +
3. Appuyez sur : 3
4. Appuyez sur : ×
5. Appuyez sur : 4
6. Appuyez sur : =
Résultat : 14
2. Utiliser les fonctions avancées
text
Exemple : sin(30°) = 0.5
1. Appuyez sur : 3
2. Appuyez sur : 0
3. Appuyez sur : sin
Résultat : 0.5
3. Utiliser la mémoire
text
1. Calculer : 10 + 5 = 15
2. Appuyez sur : M+ (15 est ajouté en mémoire)
3. Calculer : 20 - 5 = 15
4. Appuyez sur : MR (affiche la mémoire : 15)
4. Naviguer dans l'historique
text
1. Faites plusieurs calculs
2. Cliquez sur la liste déroulante de l'historique
3. Sélectionnez un calcul pour le réutiliser
5. Changer de thème
text
1. Cliquez sur "🎨 Thème" dans la barre de menu
2. Choisissez : sombre, clair, violet ou rouge
🎯 Exemples d'Utilisation
Mathématiques
python
# Pythagore
3² + 4² = 9 + 16 = 25
√25 = 5

# Puissance
2^8 = 256
10^3 = 1000

# Factorielle
5! = 5×4×3×2×1 = 120
Trigonométrie
python
sin(30°) = 0.5
cos(60°) = 0.5
tan(45°) = 1

# Pour un triangle rectangle
# Angle = 30°, hypoténuse = 10
# Côté opposé = 10 × sin(30°) = 5
# Côté adjacent = 10 × cos(30°) = 8.66
Sciences
python
# Conversion degrés → radians
180° = π radians
90° = π/2 radians

# Logarithme
log(100) = 2 (car 10² = 100)
ln(e) = 1
📁 Structure du Projet
text
CalculatricePro/
│
├── calculatrice_pro.py     # Code source principal
├── README.md               # Documentation
├── LICENSE                 # Licence MIT
└── screenshots/            # Captures d'écran (optionnel)
    ├── interface.png
    ├── theme_dark.png
    └── theme_light.png
🛠️ Technologies
Composant	Technologie
Interface	Tkinter (Python natif)
Calculs	Math (bibliothèque standard)
Thèmes	Tkinter personnalisé
Gestion mémoire	Variables Python
🤝 Contribution
Les contributions sont les bienvenues !

Comment contribuer :
Fork le projet

Créez votre branche (git checkout -b feature/AmazingFeature)

Commitez vos changements (git commit -m 'Add some AmazingFeature')

Poussez sur la branche (git push origin feature/AmazingFeature)

Ouvrez une Pull Request

Idées d'amélioration :
□ Mode scientifique avancé
□ Graphiques de fonctions
□ Conversion d'unités
□ Mode programmation (binaire, hexadécimal)
□ Calcul matriciel
□ Nombres complexes
□ Intégration/calcul différentiel

