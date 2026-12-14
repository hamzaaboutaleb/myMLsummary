# **MACHINE LEARNING**

# **Chapitre 4 : Machines à vecteurs de support (Support Vector Machines — SVM)**

## **1. Introduction au SVM**

### **1.1. Définition**

Le **Support Vector Machine (SVM)**, ou machine à vecteurs de support, est un algorithme d'apprentissage automatique supervisé (*Supervised Learning*) principalement utilisé pour les problèmes de classification. Il peut également être utilisé pour la régression.

Son objectif est de trouver une frontière de décision (*Decision Boundary*) qui sépare les différentes classes en maximisant la marge (*Margin*) entre cette frontière et les observations les plus proches.

Ces observations les plus proches sont appelées **vecteurs de support (Support Vectors)**.

### **1.2. Exemple intuitif**

Supposons que nous souhaitions séparer deux catégories de données :

- Classe A : cercles bleus.
- Classe B : cercles rouges.

Plusieurs droites peuvent séparer ces deux classes.

SVM cherche la droite qui maximise la distance entre la frontière de séparation et les observations les plus proches de chaque classe.

Cette stratégie permet généralement d'obtenir une meilleure capacité de généralisation.

### **1.3. Caractéristiques principales**

| Caractéristique     | Description                                                   |
| ------------------- | ------------------------------------------------------------- |
| Type                | Apprentissage supervisé                                       |
| Utilisation         | Classification et régression                                  |
| Nature              | Modèle paramétrique dans son espace de représentation         |
| Principe            | Maximisation de la marge                                      |
| Éléments essentiels | Support Vectors                                               |
| Frontière           | Hyperplan                                                     |
| Fonctionnalité      | Linéaire et non linéaire                                      |
| Sensibilité         | Sensible à l'échelle des variables                            |
| Complexité          | Dépend notamment du nombre d'observations et du noyau utilisé |

## **2. Concepts fondamentaux du SVM**

### **2.1. Hyperplan (Hyperplane)**

Un hyperplan est une frontière qui permet de séparer les différentes classes dans un espace multidimensionnel.

Pour un problème à deux dimensions, l'hyperplan est une droite :

\\[ \boxed{w^Tx+b=0} \\]

Pour un problème à trois dimensions, il s'agit d'un plan.

Dans un espace de dimension supérieure, il s'agit d'un hyperplan.

Où :

- \\(w\\) : vecteur des poids (*Weight Vector*).
- \\(x\\) : vecteur des caractéristiques (*Features*).
- \\(b\\) : biais (*Bias*).

La fonction de décision est :

\\[ f(x)=w^Tx+b \\]

La classe prédite dépend du signe de cette fonction :

\\[ \hat{y}= \begin{cases} +1 & \text{si } w^Tx+b>0\\\ -1 & \text{si } w^Tx+b<0 \end{cases} \\]

### **2.2. Marge (Margin)**

La marge représente la distance entre l'hyperplan de séparation et les observations les plus proches.

SVM cherche à maximiser cette marge.

Il existe deux limites parallèles à l'hyperplan principal :

\\[ w^Tx+b=+1 \\]

\\[ w^Tx+b=-1 \\]

La largeur de la marge est :

\\[ \boxed{Margin=\frac{2}{\\|w\\|}} \\]

Où \\(\\|w\\|\\) représente la norme euclidienne du vecteur des poids.

**À retenir :** maximiser la marge revient à minimiser la norme de \\(w\\).

### **2.3. Vecteurs de support (Support Vectors)**

Les vecteurs de support sont les observations les plus proches de l'hyperplan de séparation.

Ils déterminent la position de l'hyperplan et la largeur de la marge.

Leur rôle est fondamental : les observations éloignées de la frontière ont généralement moins d'influence directe sur la solution finale.

### **2.4. Frontière de décision et marges**

On distingue :

- **Decision Boundary :** hyperplan qui sépare les classes.
- **Positive Margin Boundary :** limite de marge associée à la classe positive.
- **Negative Margin Boundary :** limite de marge associée à la classe négative.
- **Support Vectors :** observations situées sur les limites de marge ou qui les contraignent.

## **3. SVM linéaire (Linear SVM)**

### **3.1. Définition**

Le SVM linéaire est utilisé lorsque les données peuvent être séparées par une frontière linéaire.

Son objectif est de trouver l'hyperplan optimal maximisant la marge entre les classes.

### **3.2. Cas de séparation parfaite (Hard Margin SVM)**

Le Hard Margin SVM suppose que les données sont parfaitement séparables.

Il cherche à minimiser :

\\[ \boxed{ \min\_{w,b}\frac{1}{2}\\|w\\|^2 } \\]

Sous les contraintes :

\\[ \boxed{ y_i(w^Tx_i+b)\geq1 } \\]

Où :

- \\(x_i\\) : observation.
- \\(y_i\\) : classe réelle, généralement codée -1 ou +1.
- \\(w\\) : vecteur des poids.
- \\(b\\) : biais.

Cette formulation impose qu'aucune observation ne soit mal classée et que toutes respectent la marge.

**Limite :** le Hard Margin SVM est sensible au bruit et aux valeurs aberrantes. Une seule observation problématique peut rendre la séparation impossible.

### **3.3. Soft Margin SVM**

Dans les données réelles, les classes ne sont pas toujours parfaitement séparables.

Le Soft Margin SVM autorise certaines violations de la marge et même certaines erreurs de classification.

Il introduit des variables appelées **Slack Variables** (\\(\xi_i\\)).

La fonction objectif devient :

\\[ \boxed{ \min\_{w,b,\xi} \frac{1}{2}\\|w\\|^2+C\sum\_{i=1}^{n}\xi_i } \\]

Sous les contraintes :

\\[ y_i(w^Tx_i+b)\geq1-\xi_i \\]

\\[ \xi_i\geq0 \\]

Où :

- \\(\xi_i\\) : mesure la violation de la marge.
- \\(C\\) : paramètre de régularisation.

### **3.4. Rôle du paramètre C**

Le paramètre \\(C\\) contrôle le compromis entre la largeur de la marge et les erreurs de classification.

| Valeur de C | Comportement                                                        |
| ----------- | ------------------------------------------------------------------- |
| C élevé     | Pénalise fortement les erreurs, marge potentiellement plus étroite. |
| C faible    | Accepte davantage de violations, marge potentiellement plus large.  |

**Interprétation :**

- Un C trop élevé peut entraîner du surapprentissage (*Overfitting*).
- Un C trop faible peut entraîner du sous-apprentissage (*Underfitting*).

## **4. Fonction de perte : Hinge Loss**

### **4.1. Définition**

La Hinge Loss est une fonction de perte couramment associée au SVM.

Elle mesure la violation de la marge par une observation.

\\[ \boxed{ L(y,f(x))=\max(0,1-yf(x)) } \\]

Où :

- \\(y\\) : classe réelle (-1 ou +1).
- \\(f(x)\\) : score produit par le modèle.

### **4.2. Interprétation**

Trois situations sont possibles :

1. Si \\(yf(x)\geq1\\), la prédiction est correcte et respecte la marge : perte nulle.
2. Si \\(0\<yf(x)<1\\), la prédiction est correcte, mais elle viole la marge : perte positive.
3. Si \\(yf(x)<0\\), la prédiction est incorrecte : perte importante.

La Hinge Loss encourage donc le modèle à classer correctement les observations tout en respectant une marge suffisante.

## **5. SVM non linéaire et Kernel Trick**

### **5.1. Pourquoi utiliser un SVM non linéaire ?**

Certaines données ne peuvent pas être séparées correctement par une simple droite ou un hyperplan dans leur espace initial.

Exemple : une classe peut entourer complètement une autre classe.

Dans ce cas, une frontière linéaire ne suffit pas.

SVM peut résoudre ce problème grâce à une technique appelée **Kernel Trick**.

### **5.2. Kernel Trick (Astuce du noyau)**

Le Kernel Trick consiste à utiliser une fonction noyau pour calculer implicitement les similarités entre les observations dans un espace de caractéristiques de dimension supérieure.

L'objectif est de rendre les données plus facilement séparables par un hyperplan.

On note cette transformation :

\\[ \phi(x) \\]

La fonction noyau est définie par :

\\[ \boxed{ K(x_i,x_j)=\phi(x_i)^T\phi(x_j) } \\]

Elle permet d'effectuer certains calculs sans construire explicitement les nouvelles coordonnées transformées.

### **5.3. Principaux types de noyaux (Kernels)**

#### **A. Linear Kernel**

Utilisé lorsque les données sont approximativement séparables linéairement.

\\[ \boxed{K(x_i,x_j)=x_i^Tx_j} \\]

#### **B. Polynomial Kernel**

Permet de représenter des relations polynomiales entre les variables.

\\[ \boxed{ K(x_i,x_j)=(\gamma x_i^Tx_j+r)^d } \\]

Où :

- \\(\gamma\\) : coefficient de noyau.
- \\(r\\) : constante.
- \\(d\\) : degré du polynôme.

#### **C. RBF Kernel (Radial Basis Function)**

Également appelé noyau gaussien, il est très utilisé pour les problèmes non linéaires.

\\[ \boxed{ K(x_i,x_j)= \exp(-\gamma\\|x_i-x_j\\|^2) } \\]

Où \\(\gamma\\) contrôle l'influence des observations.

#### **D. Sigmoid Kernel**

Il utilise une fonction hyperbolique tangente.

\\[ \boxed{ K(x_i,x_j)= \tanh(\gamma x_i^Tx_j+r) } \\]

### **5.4. Comparaison des noyaux**

| Noyau      | Utilisation                                      |
| ---------- | ------------------------------------------------ |
| Linear     | Relations linéaires                              |
| Polynomial | Relations polynomiales                           |
| RBF        | Relations non linéaires complexes                |
| Sigmoid    | Noyau basé sur la fonction tangente hyperbolique |

**À retenir :** le noyau RBF est un choix courant lorsqu'on ne connaît pas la forme de la frontière de décision, mais il faut ajuster ses hyperparamètres.

## **6. Hyperparamètres du SVM**

Les hyperparamètres influencent directement les performances du modèle.

| Hyperparamètre | Description                                                 |
| -------------- | ----------------------------------------------------------- |
| `C`            | Contrôle la pénalisation des erreurs.                       |
| `kernel`       | Type de noyau utilisé.                                      |
| `gamma`        | Contrôle l'influence des observations pour certains noyaux. |
| `degree`       | Degré du noyau polynomial.                                  |
| `coef0`        | Terme indépendant de certains noyaux.                       |
| `class_weight` | Permet d'ajuster le poids des classes.                      |
| `tol`          | Tolérance utilisée pour le critère de convergence.          |

### **6.1. Paramètre Gamma**

Le paramètre Gamma intervient notamment avec les noyaux RBF, Polynomial et Sigmoid.

Pour le noyau RBF :

- Gamma élevé : influence locale des observations, frontière plus complexe.
- Gamma faible : influence plus étendue, frontière généralement plus lisse.

Un Gamma trop élevé peut provoquer du surapprentissage.

Un Gamma trop faible peut provoquer du sous-apprentissage.

### **6.2. Interaction entre C et Gamma**

Pour un SVM utilisant le noyau RBF :

- C élevé et Gamma élevé : modèle potentiellement très complexe.
- C faible et Gamma faible : modèle potentiellement trop simple.
- Les valeurs optimales dépendent du jeu de données.

Il est recommandé d'utiliser la validation croisée (*Cross-Validation*) et Grid Search pour sélectionner les meilleurs paramètres.

## **7. Classification et régression avec SVM**

### **7.1. SVC (Support Vector Classification)**

`SVC` est utilisé pour les problèmes de classification.

Il peut utiliser différents noyaux :

- Linear.
- Polynomial.
- RBF.
- Sigmoid.

### **7.2. SVR (Support Vector Regression)**

`SVR` est une variante du SVM destinée aux problèmes de régression.

Contrairement à la classification, l'objectif est de prédire une valeur continue.

SVR cherche à ajuster une fonction tout en tolérant une certaine marge d'erreur appelée **Epsilon Tube**.

La zone située à l'intérieur de cette marge ne génère pas de pénalité dans la formulation classique de SVR.

Le paramètre \\(\epsilon\\) contrôle la largeur de cette zone.

### **7.3. Comparaison**

| SVC                                 | SVR                              |
| ----------------------------------- | -------------------------------- |
| Classification                      | Régression                       |
| Prédit une classe                   | Prédit une valeur continue       |
| Sépare les classes                  | Approxime les valeurs numériques |
| Utilise une marge de classification | Utilise un Epsilon Tube          |

## **8. Prétraitement des données**

### **8.1. Pourquoi standardiser les données ?**

SVM est sensible à l'échelle des variables, particulièrement lorsque les distances et les produits scalaires influencent le modèle.

Exemple :

- Âge : entre 18 et 60.
- Salaire : entre 3 000 et 30 000 DH.

Sans standardisation, les variables ayant une grande amplitude peuvent dominer les calculs.

### **8.2. Standardisation avec StandardScaler**

La formule est :

\\[ \boxed{ Z=\frac{X-\mu}{\sigma} } \\]

Où :

- \\(X\\) : valeur initiale.
- \\(\mu\\) : moyenne.
- \\(\sigma\\) : écart-type.

Il faut ajuster le scaler uniquement sur les données d'entraînement pour éviter le *Data Leakage*.

## **9. Implémentation pratique avec Python et Scikit-learn**

### **9.1. Importation des bibliothèques**

```
import numpy as npfrom sklearn.datasets import make_classificationfrom sklearn.model_selection import train_test_splitfrom sklearn.preprocessing import StandardScalerfrom sklearn.svm import SVCfrom sklearn.metrics import (    accuracy_score,    precision_score,    recall_score,    f1_score,    confusion_matrix,    classification_report,    roc_auc_score)
```

### **9.2. Génération des données**

```
X, y = make_classification(    n_samples=1000,    n_features=5,    n_informative=4,    n_redundant=0,    n_classes=2,    random_state=42)
```

### **9.3. Séparation des données**

```
X_train, X_test, y_train, y_test = train_test_split(    X,    y,    test_size=0.2,    random_state=42,    stratify=y)
```

### **9.4. Standardisation**

```
scaler = StandardScaler()X_train = scaler.fit_transform(X_train)X_test = scaler.transform(X_test)
```

### **9.5. Création du modèle**

```
model = SVC(    kernel="rbf",    C=1.0,    gamma="scale")
```

### **9.6. Entraînement**

```
model.fit(X_train, y_train)
```

### **9.7. Prédiction**

```
y_pred = model.predict(X_test)
```

### **9.8. Évaluation**

```
print("Accuracy:", accuracy_score(y_test, y_pred))print("Precision:", precision_score(y_test, y_pred))print("Recall:", recall_score(y_test, y_pred))print("F1-Score:", f1_score(y_test, y_pred))print("Confusion Matrix:")print(confusion_matrix(y_test, y_pred))print("Classification Report:")print(classification_report(y_test, y_pred))
```

Pour calculer l'AUC, il faut demander les scores de décision :

```
model = SVC(    kernel="rbf",    C=1.0,    gamma="scale",    probability=True)model.fit(X_train, y_train)y_proba = model.predict_proba(X_test)[:, 1]print("ROC-AUC:", roc_auc_score(y_test, y_proba))
```

La paramètre `probability=True` active l'estimation des probabilités, qui nécessite un traitement supplémentaire lors de l'entraînement.

## **10. Avantages et limites du SVM**

### **10.1. Avantages**

- Efficace dans les espaces de grande dimension.
- Peut gérer les problèmes linéaires et non linéaires.
- Utilise les vecteurs de support pour construire la frontière de décision.
- Le principe de maximisation de la marge favorise la généralisation.
- Fonctionne bien sur des jeux de données de taille petite ou moyenne.
- Différents noyaux permettent de modéliser des relations complexes.

### **10.2. Limites**

- Sensible à la standardisation des variables.
- Le choix des hyperparamètres peut être difficile.
- L'entraînement peut devenir coûteux sur de grands jeux de données.
- Moins facile à interpréter qu'une régression logistique.
- Peut être sensible au choix du noyau.
- L'estimation des probabilités nécessite une étape supplémentaire dans `SVC`.

### **10.3. Applications**

| Domaine                 | Application                                    |
| ----------------------- | ---------------------------------------------- |
| Santé                   | Classification des maladies.                   |
| Finance                 | Classification des risques de crédit.          |
| Cybersécurité           | Détection des spams et comportements suspects. |
| Reconnaissance d'images | Classification d'images.                       |
| NLP                     | Classification de textes.                      |
| Industrie               | Classification des défauts de fabrication.     |

## **11. Comparaison entre SVM, KNN et régression logistique**

| Critère        | SVM                                            | KNN                      | Régression logistique                |
| -------------- | ---------------------------------------------- | ------------------------ | ------------------------------------ |
| Apprentissage  | Supervisé                                      | Supervisé                | Supervisé                            |
| Classification | Oui                                            | Oui                      | Oui                                  |
| Régression     | Oui (SVR)                                      | Oui                      | Non, dans sa forme classique         |
| Nature         | Paramétrique dans l'espace de caractéristiques | Non paramétrique         | Paramétrique                         |
| Principe       | Maximisation de la marge                       | Proximité des voisins    | Modélisation des probabilités        |
| Frontière      | Linéaire ou non linéaire                       | Flexible                 | Linéaire dans l'espace des variables |
| Normalisation  | Importante                                     | Importante               | Selon les données                    |
| Entraînement   | Peut être coûteux                              | Très rapide              | Optimisation des coefficients        |
| Prédiction     | Généralement rapide après entraînement         | Potentiellement coûteuse | Généralement rapide                  |

## **12. Glossaire des termes techniques**

| Terme anglais                 | Équivalent français                    |
| ----------------------------- | -------------------------------------- |
| Support Vector Machine        | Machine à vecteurs de support          |
| Support Vector                | Vecteur de support                     |
| Hyperplane                    | Hyperplan                              |
| Decision Boundary             | Frontière de décision                  |
| Margin                        | Marge                                  |
| Maximum Margin                | Marge maximale                         |
| Hard Margin                   | Marge stricte                          |
| Soft Margin                   | Marge souple                           |
| Linear SVM                    | SVM linéaire                           |
| Non-linear SVM                | SVM non linéaire                       |
| Slack Variables               | Variables d'écart                      |
| Hinge Loss                    | Perte charnière                        |
| Kernel Trick                  | Astuce du noyau                        |
| Kernel Function               | Fonction noyau                         |
| Linear Kernel                 | Noyau linéaire                         |
| Polynomial Kernel             | Noyau polynomial                       |
| RBF Kernel                    | Noyau à fonction de base radiale       |
| Gaussian Kernel               | Noyau gaussien                         |
| Hyperparameter                | Hyperparamètre                         |
| Regularization                | Régularisation                         |
| Support Vector Classification | Classification par vecteurs de support |
| Support Vector Regression     | Régression par vecteurs de support     |
| Epsilon Tube                  | Tube epsilon                           |
| Standardization               | Standardisation                        |
| Cross-Validation              | Validation croisée                     |
| Grid Search                   | Recherche par grille                   |
| Overfitting                   | Surapprentissage                       |
| Underfitting                  | Sous-apprentissage                     |

## **13. Synthèse : fonctionnement global du SVM**

Le fonctionnement du SVM peut être résumé en huit étapes :

1. Disposer d'un jeu de données d'entraînement étiqueté.
2. Préparer et standardiser les variables.
3. Choisir le type de noyau.
4. Déterminer les hyperparamètres, notamment C et Gamma.
5. Identifier les vecteurs de support.
6. Construire l'hyperplan qui maximise la marge.
7. Utiliser cet hyperplan pour prédire les classes.
8. Évaluer les performances sur les données de test.

**Idée fondamentale à retenir :**

SVM est un algorithme supervisé qui cherche à construire un hyperplan optimal séparant les classes en maximisant la marge entre les observations les plus proches. Pour les problèmes non linéaires, il utilise le Kernel Trick afin de construire des frontières de décision plus complexes.

## **14. Points essentiels à maîtriser pour les examens**

| Question                                                              | Réponse essentielle                                                           |
| --------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Que signifie SVM ?                                                    | Support Vector Machine.                                                       |
| Quel est son objectif principal ?                                     | Maximiser la marge entre les classes.                                         |
| Que sont les Support Vectors ?                                        | Les observations les plus proches de l'hyperplan.                             |
| Qu'est-ce qu'un hyperplan ?                                           | Une frontière de séparation dans un espace multidimensionnel.                 |
| Quelle est la largeur de la marge ?                                   | \\(2/\\\|w\\\|\\).                                                            |
| Quelle est la différence entre Hard et Soft Margin ?                  | Hard interdit les violations ; Soft les autorise.                             |
| Quel est le rôle de C ?                                               | Contrôler la pénalisation des erreurs.                                        |
| Qu'est-ce que Hinge Loss ?                                            | Fonction de perte utilisée pour pénaliser les violations de marge.            |
| Qu'est-ce que Kernel Trick ?                                          | Calculer implicitement les similarités dans un espace transformé.             |
| Quel noyau est fréquemment utilisé pour les problèmes non linéaires ? | RBF.                                                                          |
| Quel est le rôle de Gamma ?                                           | Contrôler l'influence des observations pour certains noyaux.                  |
| Que signifie SVR ?                                                    | Support Vector Regression.                                                    |
| Que signifie SVC ?                                                    | Support Vector Classification.                                                |
| Pourquoi standardiser les variables ?                                 | Pour éviter que les échelles différentes influencent excessivement le modèle. |
| Comment sélectionner les hyperparamètres ?                            | Grid Search et Cross-Validation.                                              |

**Fin du chapitre 4 : Support Vector Machines (SVM).**