# MACHINE LEARNING
# Chapitre 1 : La régression linéaire (Linear Regression)

## 1. Introduction à la régression linéaire

### 1.1. Définition

La régression linéaire (*Linear Regression*) est un algorithme d'apprentissage automatique supervisé (*Supervised Learning*) qui permet de modéliser la relation entre une ou plusieurs variables indépendantes et une variable dépendante.

Son objectif est de prédire une valeur numérique continue en trouvant une fonction mathématique qui représente au mieux la relation entre les données.

**Exemples d'applications :**
- Prédire le prix d'une maison.
- Estimer le salaire d'une personne selon son expérience.
- Prévoir les ventes d'une entreprise.
- Estimer le rendement agricole selon les conditions météorologiques.

### 1.2. Pourquoi utiliser la régression linéaire ?

La régression linéaire est utilisée lorsque :
- La variable à prédire est numérique et continue.
- On souhaite comprendre la relation entre plusieurs variables.
- On souhaite effectuer des prédictions à partir de données historiques.

**Différence entre régression et classification :**

| Régression | Classification |
|---|---|
| Prédit une valeur numérique continue. | Prédit une catégorie ou une classe. |
| Exemple : prix d'une maison. | Exemple : maison vendue ou non vendue. |
| Exemple : température. | Exemple : e-mail spam ou non spam. |

### 1.3. Notions fondamentales

- **Variable indépendante (Independent Variable / Feature) :** variable utilisée comme entrée du modèle pour effectuer une prédiction.
- **Variable dépendante (Dependent Variable / Target) :** variable que le modèle cherche à prédire.
- **Observation (Sample) :** une ligne ou un individu dans le jeu de données.
- **Prédiction (Prediction) :** valeur estimée par le modèle.
- **Coefficient (Coefficient / Weight) :** paramètre qui représente l'influence d'une variable indépendante sur la prédiction.

**Exemple : prédiction d'une note selon les heures d'étude.**

| Heures d'étude (X) | Note obtenue (Y) |
|---:|---:|
| 1 | 8 |
| 2 | 10 |
| 3 | 13 |
| 4 | 15 |
| 5 | 18 |

- X représente la variable indépendante.
- Y représente la variable dépendante.

Le modèle apprend la relation entre les heures d'étude et les notes afin de prédire la note d'un nouvel étudiant.

---

## 2. Modélisation mathématique de la régression linéaire

### 2.1. Principe de la droite de régression

La régression linéaire cherche à trouver une droite qui représente au mieux la distribution des observations.

Cette droite est appelée **droite de régression (Best-Fit Line)**.

L'objectif est de minimiser les différences entre les valeurs réellement observées et les valeurs prédites par le modèle.

### 2.2. Équation de la régression linéaire simple

Lorsqu'on dispose d'une seule variable indépendante, le modèle est représenté par :

\[
\boxed{\hat{y}=\beta_0+\beta_1x}
\]

Où :

- \(\hat{y}\) : valeur prédite.
- \(x\) : variable indépendante.
- \(\beta_0\) : ordonnée à l'origine (*Intercept*).
- \(\beta_1\) : pente ou coefficient (*Slope*).

**Interprétation :**

- L'ordonnée à l'origine représente la valeur prédite lorsque X = 0.
- La pente indique la variation de Y lorsque X augmente d'une unité.

Exemple : si \(\beta_1=5\), alors une augmentation d'une unité de X entraîne une augmentation de 5 unités de la valeur prédite de Y.

### 2.3. Régression linéaire multiple

Lorsque plusieurs variables indépendantes sont utilisées, on parle de régression linéaire multiple.

Son équation est :

\[
\boxed{
\hat{y}=\beta_0+\beta_1x_1+\beta_2x_2+\cdots+\beta_nx_n
}
\]

Où :

- \(x_1,x_2,\ldots,x_n\) : variables indépendantes.
- \(\beta_0\) : ordonnée à l'origine.
- \(\beta_1,\beta_2,\ldots,\beta_n\) : coefficients associés aux variables indépendantes.

**Exemple : prédiction du prix d'une maison.**

Le prix peut dépendre de plusieurs caractéristiques :
- Superficie.
- Nombre de chambres.
- Localisation.
- Ancienneté du logement.

Chaque variable contribue à la prédiction finale selon son coefficient.

### 2.4. Fonction hypothèse (Hypothesis Function)

La fonction hypothèse est la fonction mathématique utilisée par le modèle pour effectuer ses prédictions.

Dans le cas simple :

\[
h_\theta(x)=\theta_0+\theta_1x
\]

Dans le cas multiple :

\[
h_\theta(x)=\theta_0+\theta_1x_1+\cdots+\theta_nx_n
\]

Les notations \(\theta\) et \(\beta\) représentent ici les paramètres du modèle.

**À retenir :** la fonction hypothèse représente le modèle de prédiction. L'entraînement consiste à déterminer les paramètres qui permettent d'obtenir les meilleures prédictions.

---

## 3. Calcul et minimisation des erreurs

### 3.1. Valeur réelle et valeur prédite

Lorsqu'un modèle effectue une prédiction, il existe généralement une différence entre :
- La valeur réelle observée.
- La valeur prédite par le modèle.

Cette différence constitue l'erreur de prédiction.

### 3.2. Résidu (Residual)

Un résidu correspond à la différence entre une valeur réelle et sa valeur prédite.

\[
\boxed{e_i=y_i-\hat{y}_i}
\]

Où :

- \(y_i\) : valeur réelle.
- \(\hat{y}_i\) : valeur prédite.
- \(e_i\) : résidu.

Un résidu positif signifie que la valeur réelle est supérieure à la prédiction. Un résidu négatif signifie que la prédiction est supérieure à la valeur réelle.

### 3.3. Méthode des moindres carrés (Least Squares Method)

La méthode des moindres carrés permet de déterminer la droite qui minimise la somme des carrés des résidus.

\[
\boxed{RSS=\sum_{i=1}^{n}(y_i-\hat{y}_i)^2}
\]

RSS signifie *Residual Sum of Squares* (somme des carrés des résidus).

Pourquoi élever les résidus au carré ?
- Pour éviter que les erreurs positives et négatives s'annulent.
- Pour pénaliser davantage les grandes erreurs.

L'objectif est de trouver les coefficients qui minimisent cette somme.

---

## 4. Fonction de coût (Cost Function)

### 4.1. Définition

La fonction de coût mesure l'écart entre les prédictions du modèle et les valeurs réelles.

Elle permet de quantifier la performance du modèle pendant son entraînement.

Une valeur faible de la fonction de coût indique généralement que les prédictions sont proches des valeurs réelles.

### 4.2. Erreur quadratique moyenne (Mean Squared Error – MSE)

La MSE est l'une des fonctions de coût les plus utilisées en régression linéaire.

Elle correspond à la moyenne des carrés des erreurs de prédiction.

\[
\boxed{
MSE=\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat{y}_i)^2
}
\]

Où :
- n : nombre d'observations.
- \(y_i\) : valeur réelle.
- \(\hat{y}_i\) : valeur prédite.

### 4.3. Différence entre RSS et MSE

| RSS | MSE |
|---|---|
| Somme des carrés des résidus. | Moyenne des carrés des résidus. |
| Ne divise pas par le nombre d'observations. | Divise par le nombre d'observations. |
| Dépend de la taille du jeu de données. | Permet une mesure moyenne de l'erreur. |

**Objectif de l'entraînement :** trouver les paramètres du modèle qui minimisent la fonction de coût.

---

## 5. Optimisation : la descente de gradient (Gradient Descent)

### 5.1. Définition

La descente de gradient est un algorithme d'optimisation utilisé pour minimiser la fonction de coût.

Elle permet d'ajuster progressivement les paramètres du modèle afin de réduire les erreurs de prédiction.

### 5.2. Principe de fonctionnement

Le processus suit plusieurs étapes :

1. Initialiser les paramètres du modèle avec des valeurs initiales.
2. Calculer les prédictions.
3. Calculer la fonction de coût.
4. Calculer le gradient de la fonction de coût par rapport aux paramètres.
5. Mettre à jour les paramètres dans la direction qui réduit le coût.
6. Répéter le processus jusqu'à atteindre une convergence satisfaisante.

### 5.3. Mise à jour des paramètres

La règle générale de mise à jour est :

\[
\boxed{
\theta_j := \theta_j -
\alpha\frac{\partial J(\theta)}{\partial\theta_j}
}
\]

Où :

- \(\theta_j\) : paramètre du modèle.
- \(\alpha\) : taux d'apprentissage (*Learning Rate*).
- \(J(\theta)\) : fonction de coût.
- \(\frac{\partial J}{\partial\theta_j}\) : gradient de la fonction de coût par rapport au paramètre.

### 5.4. Taux d'apprentissage (Learning Rate)

Le taux d'apprentissage détermine l'amplitude des modifications appliquées aux paramètres à chaque itération.

- Un taux trop faible peut rendre l'apprentissage très lent.
- Un taux trop élevé peut empêcher la convergence et provoquer des oscillations.

### 5.5. Convergence

La convergence correspond au moment où les mises à jour des paramètres ne permettent plus de réduire significativement la fonction de coût.

Le modèle a alors atteint une solution suffisamment stable selon le critère d'arrêt choisi.

### 5.6. Différence entre moindres carrés et descente de gradient

- **Moindres carrés (OLS) :** méthode permettant de déterminer les coefficients qui minimisent la somme des carrés des résidus.
- **Descente de gradient :** méthode itérative d'optimisation permettant de rechercher les paramètres qui minimisent la fonction de coût.

Les deux méthodes peuvent servir à entraîner une régression linéaire.

---

## 6. Hypothèses de la régression linéaire (Assumptions)

La régression linéaire repose sur plusieurs hypothèses statistiques.

Ces hypothèses sont importantes pour garantir la fiabilité des estimations et des interprétations statistiques.

### 6.1. Linéarité (Linearity)

La relation entre les variables indépendantes et la variable dépendante doit être linéaire.

### 6.2. Indépendance des erreurs (Independence of Errors)

Les erreurs de prédiction doivent être indépendantes les unes des autres.

Une erreur ne doit pas être systématiquement liée à une autre.

### 6.3. Homoscédasticité (Homoscedasticity)

La variance des erreurs doit rester constante pour les différentes valeurs des variables explicatives.

Lorsque cette variance change, on parle d'hétéroscédasticité (*Heteroscedasticity*).

### 6.4. Normalité des erreurs (Normality of Errors)

Les erreurs doivent suivre approximativement une distribution normale.

Cette hypothèse est particulièrement importante pour certaines procédures d'inférence statistique.

### 6.5. Absence de multicolinéarité (No Multicollinearity)

Dans une régression multiple, les variables indépendantes ne doivent pas être fortement corrélées entre elles.

Une multicolinéarité importante peut rendre l'estimation et l'interprétation des coefficients difficiles.

### 6.6. Absence d'autocorrélation (No Autocorrelation)

Les erreurs ne doivent pas présenter de dépendance entre elles, notamment dans les données temporelles.

### 6.7. Additivité (Additivity)

L'effet total des variables indépendantes correspond à la somme de leurs effets individuels, sans interaction entre elles dans le modèle considéré.

---

## 7. Évaluation des performances du modèle (Evaluation Metrics)

Après l'entraînement, il faut mesurer la qualité des prédictions du modèle.

Plusieurs métriques sont utilisées.

### 7.1. Erreur absolue moyenne (Mean Absolute Error – MAE)

La MAE mesure la moyenne des valeurs absolues des erreurs.

\[
\boxed{
MAE=\frac{1}{n}\sum_{i=1}^{n}|y_i-\hat{y}_i|
}
\]

Elle indique l'écart absolu moyen entre les valeurs réelles et prédites.

### 7.2. Erreur quadratique moyenne (Mean Squared Error – MSE)

\[
\boxed{
MSE=\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat{y}_i)^2
}
\]

Elle pénalise davantage les grandes erreurs à cause de l'élévation au carré.

### 7.3. Racine de l'erreur quadratique moyenne (Root Mean Squared Error – RMSE)

\[
\boxed{RMSE=\sqrt{MSE}}
\]

La RMSE exprime l'erreur dans la même unité que la variable cible.

### 7.4. Coefficient de détermination (R²)

Le coefficient R² mesure la proportion de la variance de la variable dépendante expliquée par le modèle.

\[
\boxed{
R^2=1-\frac{RSS}{TSS}
}
\]

Où :
- RSS : somme des carrés des résidus.
- TSS : somme totale des carrés par rapport à la moyenne.

Un R² proche de 1 indique que le modèle explique une grande partie de la variabilité observée.

Il peut également être négatif si le modèle est moins performant qu'une prédiction constante par la moyenne.

### 7.5. Coefficient de détermination ajusté (Adjusted R²)

Le R² ajusté tient compte du nombre de variables indépendantes utilisées dans le modèle.

Il pénalise l'ajout de variables qui n'apportent pas suffisamment d'information explicative.

### 7.6. Comparaison des métriques

| Métrique | Ce qu'elle mesure | Interprétation souhaitée |
|---|---|---|
| MAE | Erreur absolue moyenne | Faible |
| MSE | Erreur quadratique moyenne | Faible |
| RMSE | Racine de la MSE | Faible |
| R² | Variance expliquée | Élevé |
| R² ajusté | Variance expliquée corrigée du nombre de variables | Élevé |

---

## 8. Régularisation (Regularization)

### 8.1. Problème du surapprentissage (Overfitting)

Le surapprentissage apparaît lorsqu'un modèle s'adapte excessivement aux données d'entraînement et perd en capacité de généralisation.

La régularisation permet de limiter ce problème en ajoutant une pénalité à la fonction de coût.

### 8.2. Régression Ridge (L2)

La régression Ridge ajoute une pénalité basée sur les carrés des coefficients.

Elle vise à limiter l'amplitude des coefficients et à réduire le surapprentissage.

Elle est particulièrement utile lorsque les variables indépendantes présentent une forte multicolinéarité.

### 8.3. Régression Lasso (L1)

La régression Lasso utilise une pénalité basée sur les valeurs absolues des coefficients.

Elle peut ramener certains coefficients exactement à zéro.

Elle permet ainsi de réaliser une sélection automatique des variables.

### 8.4. Régression Elastic Net

Elastic Net combine les deux techniques de régularisation :
- L1 : Lasso.
- L2 : Ridge.

Elle associe leurs propriétés dans une seule méthode.

### 8.5. Comparaison

| Technique | Régularisation | Particularité |
|---|---|---|
| Ridge | L2 | Réduit l'amplitude des coefficients. |
| Lasso | L1 | Peut annuler certains coefficients. |
| Elastic Net | L1 + L2 | Combine les deux approches. |

---

## 9. Implémentation pratique avec Python et Scikit-learn

### 9.1. Importation des bibliothèques

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.linear_model import LinearRegression
```

- NumPy : opérations numériques et manipulation des tableaux.
- Matplotlib : visualisation des données.
- Scikit-learn : construction et entraînement du modèle.

### 9.2. Génération des données

```python
np.random.seed(42)

X = np.random.rand(50, 1) * 100

Y = 3.5 * X + np.random.randn(50, 1) * 20
```

Nous générons 50 observations.

X représente les variables indépendantes et Y les valeurs cibles.

### 9.3. Création et entraînement du modèle

```python
model = LinearRegression()

model.fit(X, Y)
```

- `LinearRegression()` : crée un modèle de régression linéaire.
- `fit(X, Y)` : entraîne le modèle à partir des données.

Pendant l'entraînement, le modèle apprend les coefficients qui représentent au mieux la relation entre X et Y.

### 9.4. Prédiction

```python
Y_pred = model.predict(X)
```

La méthode `predict()` utilise les paramètres appris pour produire des prédictions.

### 9.5. Visualisation

```python
plt.figure(figsize=(8, 6))

plt.scatter(X, Y, label="Données réelles")

plt.plot(X, Y_pred, color="red",
         linewidth=2, label="Droite de régression")

plt.title("Régression linéaire")
plt.xlabel("X")
plt.ylabel("Y")

plt.legend()
plt.grid(True)
plt.show()
```

La représentation graphique permet de visualiser :
- Les observations réelles.
- La droite de régression.
- La relation entre les variables.

### 9.6. Récupération des paramètres appris

```python
print("Coefficient :", model.coef_[0][0])

print("Intercept :", model.intercept_[0])
```

Résultats :

```text
Coefficient : 3.4553132007706204
Intercept : 1.9337854893777546
```

Le modèle apprend donc une équation approximative :

\[
\hat{Y}=1.934+3.455X
\]

---

## 10. Avantages, limites et applications

### 10.1. Avantages

- Simple à comprendre et à implémenter.
- Coefficients facilement interprétables.
- Faible coût de calcul.
- Bon modèle de référence (*Baseline Model*).
- Disponible dans de nombreuses bibliothèques de Machine Learning.

### 10.2. Limites

- Suppose une relation linéaire entre les variables.
- Sensible aux valeurs aberrantes (*Outliers*).
- Sensible à la multicolinéarité.
- Nécessite une préparation appropriée des variables (*Feature Engineering*).
- Peut souffrir de surapprentissage ou de sous-apprentissage.
- Peu adaptée aux relations complexes et fortement non linéaires.

### 10.3. Domaines d'application

| Domaine | Application |
|---|---|
| Immobilier | Prédiction des prix des logements. |
| Finance | Analyse des tendances financières. |
| Agriculture | Estimation des rendements agricoles. |
| E-commerce | Prévision des ventes. |
| Santé | Prédiction de certains résultats médicaux. |
| Marketing | Analyse de l'influence des dépenses publicitaires. |

---

## 11. Glossaire des termes techniques

| Terme anglais | Équivalent français |
|---|---|
| Machine Learning | Apprentissage automatique |
| Supervised Learning | Apprentissage supervisé |
| Regression | Régression |
| Feature | Caractéristique / Variable d'entrée |
| Target | Variable cible |
| Sample | Observation |
| Prediction | Prédiction |
| Best-Fit Line | Droite d'ajustement |
| Slope | Pente |
| Intercept | Ordonnée à l'origine |
| Coefficient | Coefficient |
| Residual | Résidu |
| Least Squares | Moindres carrés |
| RSS | Somme des carrés des résidus |
| Hypothesis Function | Fonction hypothèse |
| Cost Function | Fonction de coût |
| Gradient Descent | Descente de gradient |
| Learning Rate | Taux d'apprentissage |
| Iteration | Itération |
| Convergence | Convergence |
| MSE | Erreur quadratique moyenne |
| MAE | Erreur absolue moyenne |
| RMSE | Racine de l'erreur quadratique moyenne |
| R-squared | Coefficient de détermination |
| Regularization | Régularisation |
| Ridge | Régularisation L2 |
| Lasso | Régularisation L1 |
| Elastic Net | Régularisation combinée |
| Overfitting | Surapprentissage |
| Underfitting | Sous-apprentissage |
| Outlier | Valeur aberrante |
| Multicollinearity | Multicolinéarité |
| Homoscedasticity | Homoscédasticité |
| Heteroscedasticity | Hétéroscédasticité |
| Feature Engineering | Ingénierie des caractéristiques |
| Baseline Model | Modèle de référence |

---

## 12. Synthèse : fonctionnement global de la régression linéaire

La régression linéaire suit une logique générale :

1. Disposer d'un jeu de données contenant des variables indépendantes et une variable cible.
2. Construire une fonction hypothèse représentant la relation entre les variables.
3. Calculer les prédictions.
4. Mesurer les erreurs à l'aide de la fonction de coût.
5. Optimiser les paramètres avec une méthode comme la descente de gradient ou les moindres carrés.
6. Évaluer les performances du modèle.
7. Vérifier les hypothèses statistiques et interpréter les résultats.
8. Utiliser le modèle pour effectuer de nouvelles prédictions.

**Idée fondamentale à retenir :**

La régression linéaire cherche à apprendre une relation mathématique entre les variables d'entrée et une variable cible continue, en estimant des coefficients qui minimisent les erreurs de prédiction.