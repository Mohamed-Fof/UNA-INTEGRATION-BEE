# 🐝 UNA Integration Bee

> **Concours de calcul d'intégrales — Université Nangui Abrogoua**  
> UFR Sciences Fondamentales et Appliquées (UFR-SFA) — 1ère Édition · Samedi 10 mai 2025

---

## 📖 Présentation

L'**UNA Integration Bee** est un concours de calcul d'intégrales organisé par l'UFR Sciences Fondamentales et Appliquées (UFR-SFA) de l'[Université Nangui Abrogoua](https://www.una.edu.ci/) (UNA), en République de Côte d'Ivoire.

Inspiré de l'emblématique [MIT Integration Bee](https://math.mit.edu/~lb13/integrationbee.html) organisé chaque année par le département de mathématiques du Massachusetts Institute of Technology, l'UNA Integration Bee est conçu pour les étudiant·e·s de niveau **licence** (L1, L2, L3). Il vise à :

- stimuler l'intérêt pour le calcul intégral,
- développer la rapidité et la précision de calcul,
- promouvoir la culture mathématique au sein de l'université.

---

## 🏆 Structure du concours

Le concours se déroule en **deux phases** :

### 1. Test de présélection

| Détail | Valeur |
|---|---|
| Durée totale | 1 heure |
| Nombre de questions | 10 |
| Points par question | 2 points |
| Score maximum | 20 points |
| Temps conseillé/question | ≈ 6 minutes |

Les candidat·e·s répondent à 10 intégrales de difficulté croissante. Les meilleures copies sont sélectionnées pour la phase d'élimination.

**Exemples de questions de présélection :**

$$I_1 = \int e^x \left( \frac{1}{x} + \ln(x) \right) dx$$

$$I_4 = \int_0^\pi \frac{x\sin(x)}{1 + \cos^2(x)} \, dx$$

$$I_{10} = \int \frac{1}{x^n + x} \, dx \quad (\forall n \geq 2)$$

### 2. Phase d'élimination

Les candidat·e·s qualifié·e·s s'affrontent en direct. Les intégrales sont projetées une par une sur écran (format Beamer). Le ou la premier·e à soumettre la bonne réponse remporte le point et avance dans le tournoi. Le format est inspiré du Sudden Death de l'Integration Bee du MIT.

**Exemples d'intégrales d'élimination :**

$$I_1 = \int_{0}^{1} t^{2024}(1-t^{2025})^{2025} \, dt$$

$$I_2 = \int e^{t} \left(\frac{1}{t} + \log(t)\right) dt$$

---

## 📋 Règles et consignes

- Les réponses doivent être claires et encadrées ; **la constante d'intégration C n'est pas requise** pour le résultat final.
- Le temps est limité : soyez **précis·e et rapide**.
- Toute **tricherie** entraîne l'annulation immédiate du concours pour le candidat ou la candidate.
- Les calculatrices et aides-mémoire sont **interdits**.

---

## 📁 Contenu du dépôt

| Fichier | Description |
|---|---|
| `Test_Preselection.tex` | Source LaTeX du test de présélection (10 questions) |
| `Test_Preselection.pdf` | Version compilée du test de présélection |
| `EliminationPart.tex` | Source LaTeX des diapositives de la phase d'élimination (Beamer) |
| `EliminationPart.pdf` | Version compilée des diapositives d'élimination |
| `Présentation_IntegrationBEE.pdf` | Présentation générale du concours |

---

## 🛠️ Compilation des fichiers LaTeX

Les fichiers `.tex` sont compilables avec **pdfLaTeX** ou **XeLaTeX**. Assurez-vous d'avoir les paquets suivants installés :

```
amsmath, amsfonts, amssymb, geometry, fancyhdr,
multicol, graphicx, array, tikz, beamer
```

Compilation rapide avec la ligne de commande :

```bash
pdflatex Test_Preselection.tex
pdflatex EliminationPart.tex
```

> ⚠️ Les images `Logotype_Universite_Nangui_Abrogoua.png` et `LogoProjet.png` doivent être présentes dans le même dossier pour une compilation complète.

---

## 🎓 À propos de l'Integration Bee

Le concept d'**Integration Bee** est né au MIT en 1981. Ce concours annuel met au défi les étudiant·e·s de calculer des intégrales de plus en plus difficiles en un temps très court, dans un esprit à la fois compétitif et festif. L'UNA Integration Bee s'inscrit dans cette tradition en l'adaptant au contexte de l'enseignement supérieur ivoirien.

---

## 🏛️ Institution organisatrice

**Université Nangui Abrogoua (UNA)**  
UFR Sciences Fondamentales et Appliquées — Département de Mathématiques  
Abidjan, République de Côte d'Ivoire  
🌐 [www.una.edu.ci](https://www.una.edu.ci/)

---

## 📬 Contact

Pour toute question concernant le concours, veuillez contacter l'équipe organisatrice via les canaux officiels de l'UFR-SFA.

---

*République de Côte d'Ivoire — Union · Discipline · Travail*
