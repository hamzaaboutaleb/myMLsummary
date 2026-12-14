# **Decision Tree (Arbre de décision)**

## **1. Introduction**

Un **Decision Tree (arbre de décision)** est un algorithme de Machine Learning supervisé utilisé pour résoudre deux types de problèmes :

- **Classification** : prédire une classe ou une catégorie.
- **Régression** : prédire une valeur numérique.

Il construit un modèle sous forme d'arbre, composé de questions successives sur les caractéristiques (*features*) des données.

Chaque question divise les données en groupes de plus en plus homogènes jusqu'à obtenir une prédiction.

**Exemple :** prédire si un client va souscrire à un abonnement.

L'arbre peut poser les questions suivantes :

1. Le client a-t-il moins de 30 ans ?
2. Son revenu est-il supérieur à 5 000 DH ?
3. A-t-il déjà souscrit à un service similaire ?

En fonction des réponses, l'arbre prédit `Oui` ou `Non`.

[Streamlining Complex Decisions With Decision Trees: Complete Guide](https://images.openai.com/static-rsc-4/xEysBvpP6y8XzN4Ygv5DvqySaOPzOnzA1b8eoLaty77TpPS17vcZqMnP_dxHvdoiQGMcygigHKAeMi7kigLilqa3QGmQWv9MM-sc3VI1pcx0cPX_88ii0aFNGaTM9z4TD90stYKiyx8EBhLf9GrHGuX4IWAHoq5LNonNPTpUNf8?purpose=inline)

[xmind.app](https://xmind.app/blog/streamline-complex-decisions-with-decision-trees/?utm_source=chatgpt.com)

## **2. Structure d'un arbre de décision**

Un arbre de décision est constitué de plusieurs éléments.

| Élément                          | Définition                                                                   |
| -------------------------------- | ---------------------------------------------------------------------------- |
| Root Node (racine)               | Premier nœud qui contient toutes les données.                                |
| Decision Node (nœud de décision) | Nœud qui effectue une séparation selon une condition.                        |
| Branch (branche)                 | Chemin représentant le résultat d'une condition.                             |
| Leaf Node (feuille)              | Nœud terminal qui fournit la prédiction.                                     |
| Splitting (division)             | Opération consistant à diviser un ensemble de données.                       |
| Pruning (élagage)                | Opération consistant à supprimer certaines branches pour simplifier l'arbre. |
| Depth (profondeur)               | Nombre maximal de niveaux de l'arbre.                                        |

**Exemple :**

```
             Revenu > 5000 ?
               /       \
             Oui        Non
             /           \
      Âge < 30 ?        Refusé
        /    \
      Oui    Non
       |      |
    Accepté  Refusé
```

- Racine : `Revenu > 5000 ?`
- Nœuds de décision : `Âge < 30 ?`
- Feuilles : `Accepté`, `Refusé`.
- Branches : les chemins Oui/Non.

## **3. Principe de fonctionnement**

L'objectif de l'algorithme est de trouver les meilleures questions permettant de séparer les données.

Le processus se déroule en plusieurs étapes :

1. L'algorithme reçoit les données d'entraînement.
2. Il examine les différentes caractéristiques disponibles.
3. Il cherche la meilleure caractéristique et le meilleur seuil de séparation.
4. Il divise les données en sous-groupes.
5. Il répète le processus sur chaque sous-groupe.
6. Il arrête la division selon des critères d'arrêt.
7. Il attribue une prédiction à chaque feuille.

Ce processus est appelé **Recursive Binary Splitting** (division binaire récursive) dans le cas d'une séparation en deux groupes.

### **Exemple concret**

Supposons un dataset contenant des informations sur des étudiants :

| Étudiant | Heures d'étude | Présence | Réussite |
| -------- | -------------- | -------- | -------- |
| A        | 2              | Faible   | Non      |
| B        | 3              | Faible   | Non      |
| C        | 5              | Élevée   | Oui      |
| D        | 7              | Élevée   | Oui      |
| E        | 8              | Élevée   | Oui      |

L'algorithme peut identifier une règle :

```
Heures d'étude > 4 ?
       /       \
     Non       Oui
      |         |
     Non       Oui
```

Cette règle permet de séparer les étudiants selon leur probabilité de réussite dans cet exemple.

## **4. Comment choisir la meilleure séparation ?**

C'est l'une des parties les plus importantes de l'algorithme.

L'arbre doit sélectionner la séparation qui rend les groupes obtenus les plus homogènes possible.

Les critères de séparation dépendent du type de problème.

### **4.1 Gini Impurity (impureté de Gini)**

Utilisée principalement pour les problèmes de classification.

Elle mesure le degré d'impureté d'un ensemble de données.

\\[ Gini = 1-\sum\_{i=1}^{K}p_i^2 \\]

Avec :

- \\(K\\) : nombre de classes.
- \\(p_i\\) : proportion des observations appartenant à la classe \\(i\\).

**Exemple :**

Un groupe contient :

- 50 % de Oui.
- 50 % de Non.

\\[ Gini=1-(0.5^2+0.5^2)=0.5 \\]

Si le groupe contient uniquement des Oui :

\\[ Gini=1-(1^2+0^2)=0 \\]

Interprétation :

- Gini = 0 : groupe parfaitement pur.
- Gini élevé : groupe plus mélangé.

L'algorithme cherche à réduire l'impureté après chaque séparation.

### **4.2 Entropy (entropie)**

L'entropie mesure le désordre ou l'incertitude dans un ensemble de données.

\\[ Entropy=-\sum\_{i=1}^{K}p_i\log_2(p_i) \\]

Pour deux classes :

- 50 % Oui.
- 50 % Non.

\\[ Entropy=-(0.5\log_2(0.5)+0.5\log_2(0.5))=1 \\]

Si toutes les observations appartiennent à une seule classe :

\\[ Entropy=0 \\]

**Interprétation :**

- Entropy = 0 : aucune incertitude.
- Entropy élevée : forte incertitude.

### **4.3 Information Gain (gain d'information)**

Le gain d'information mesure la réduction de l'entropie après une séparation.

\\[ IG=Entropy(parent)-Entropy(children) \\]

Plus le gain d'information est élevé, meilleure est la séparation selon ce critère.

### **4.4 Gini vs Entropy**

| Critère           | Gini            | Entropy                        |
| ----------------- | --------------- | ------------------------------ |
| Mesure            | Impureté        | Incertitude                    |
| Valeur minimale   | 0               | 0                              |
| Séparation idéale | Groupes purs    | Groupes purs                   |
| Calcul            | Plus simple     | Utilise le logarithme          |
| Utilisation       | CART, notamment | ID3, C4.5 et CART configurable |

**À retenir :** Gini et Entropy sont deux critères différents permettant d'évaluer la qualité d'une séparation. Ils conduisent souvent à des résultats similaires.

## **5. Decision Tree pour la régression**

Un arbre de décision peut également prédire une valeur numérique.

Dans ce cas, il ne cherche pas à séparer les classes, mais à obtenir des groupes dont les valeurs numériques sont proches.

Il utilise notamment :

- Mean Squared Error (MSE).
- Mean Absolute Error (MAE).

### **Mean Squared Error (MSE)**

\\[ MSE=\frac{1}{n}\sum\_{i=1}^{n}(y_i-\hat{y}\_i)^2 \\]

L'objectif est de minimiser l'erreur quadratique moyenne dans les feuilles.

**Exemple :**

Prédire le prix d'une maison selon sa superficie.

| Superficie | Prix       |
| ---------- | ---------- |
| 50 m²      | 400 000 DH |
| 70 m²      | 500 000 DH |
| 100 m²     | 700 000 DH |
| 150 m²     | 950 000 DH |

L'arbre peut créer des groupes selon la superficie et prédire une valeur moyenne pour chaque feuille.

## **6. Critères d'arrêt**

Sans limitation, un arbre peut continuer à diviser les données jusqu'à créer des feuilles contenant très peu d'observations.

Pour éviter cela, on utilise plusieurs critères :

| Paramètre               | Rôle                                                                  |
| ----------------------- | --------------------------------------------------------------------- |
| `max_depth`             | Profondeur maximale de l'arbre.                                       |
| `min_samples_split`     | Nombre minimal d'observations nécessaires pour diviser un nœud.       |
| `min_samples_leaf`      | Nombre minimal d'observations dans une feuille.                       |
| `max_leaf_nodes`        | Nombre maximal de feuilles.                                           |
| `min_impurity_decrease` | Réduction minimale d'impureté nécessaire pour effectuer une division. |
| `max_features`          | Nombre maximal de caractéristiques examinées lors d'une séparation.   |

Ces paramètres permettent de contrôler la complexité du modèle.

## **7. Overfitting et Underfitting**

### **7.1 Overfitting (surapprentissage)**

Un arbre trop profond peut apprendre les détails et le bruit des données d'entraînement.

Conséquences :

- Excellentes performances sur les données d'entraînement.
- Mauvaises performances sur les nouvelles données.
- Faible capacité de généralisation.

### **7.2 Underfitting (sous-apprentissage)**

Un arbre trop simple ne capture pas suffisamment les relations présentes dans les données.

Conséquences :

- Mauvaises performances sur les données d'entraînement.
- Mauvaises performances sur les données de test.

[Exploration of Titanic Survival Using Decision Trees | by Gamze Deniz | Medium](https://images.openai.com/static-rsc-4/NdA9sq3FgyQ18dQV8NGfSoZamY16X7vWge3r9Sw1ao9X4Rp6cTXrvxCwxd28zkM8k_TZP9yh-DqEhTQP1ZLFZjop4LfKNT7kTOKhGC0ejiUjcTeDvZRnPb260RZGlVAS6MDPJDRNhVWrq5uJTbhTBYHL1d-AJ4bOB3lgieiRHxE?purpose=inline)

[medium.com](https://medium.com/%40ngamzedeniz/exploration-of-titanic-survival-using-decision-trees-b1a5cc9019c8?utm_source=chatgpt.com)

### **7.3 Pruning (élagage)**

Le pruning consiste à supprimer certaines branches pour réduire la complexité de l'arbre.

Deux approches principales :

- **Pre-pruning** : limiter la croissance de l'arbre pendant son entraînement, par exemple avec `max_depth`.
- **Post-pruning** : construire l'arbre puis supprimer certaines branches.

Dans Scikit-learn, le paramètre `ccp_alpha` permet d'utiliser le *Cost-Complexity Pruning*.

## **8. Algorithmes historiques et variantes**

Plusieurs algorithmes reposent sur le principe des arbres de décision.

| Algorithme | Caractéristiques                                                                                       |
| ---------- | ------------------------------------------------------------------------------------------------------ |
| ID3        | Utilise principalement l'Information Gain et l'Entropy.                                                |
| C4.5       | Extension d'ID3, notamment avec le Gain Ratio et la gestion des valeurs manquantes.                    |
| CART       | Classification And Regression Trees ; construit des arbres binaires pour classification et régression. |

**Gain Ratio :** critère utilisé par C4.5 pour corriger la tendance du gain d'information à privilégier certaines divisions ayant beaucoup de groupes.

## **9. Implémentation avec Python et Scikit-learn**

### **9.1 Classification**

```
from sklearn.tree import DecisionTreeClassifierfrom sklearn.model_selection import train_test_splitfrom sklearn.metrics import accuracy_score, classification_report# X : variables indépendantes# y : variable cibleX_train, X_test, y_train, y_test = train_test_split(    X, y,    test_size=0.2,    random_state=42)model = DecisionTreeClassifier(    criterion="gini",    max_depth=4,    min_samples_split=5,    min_samples_leaf=2,    random_state=42)model.fit(X_train, y_train)y_pred = model.predict(X_test)print("Accuracy:", accuracy_score(y_test, y_pred))print(classification_report(y_test, y_pred))
```

### **9.2 Régression**

```
from sklearn.tree import DecisionTreeRegressorfrom sklearn.metrics import mean_squared_error, r2_scoremodel = DecisionTreeRegressor(    criterion="squared_error",    max_depth=4,    min_samples_leaf=2,    random_state=42)model.fit(X_train, y_train)y_pred = model.predict(X_test)print("MSE:", mean_squared_error(y_test, y_pred))print("R2:", r2_score(y_test, y_pred))
```

### **9.3 Visualiser l'arbre**

```
from sklearn.tree import plot_treeimport matplotlib.pyplot as pltplt.figure(figsize=(15, 8))plot_tree(    model,    feature_names=X.columns,    filled=True,    rounded=True)plt.show()
```

Attention : pour utiliser `plot_tree`, le modèle doit avoir été entraîné et les noms des caractéristiques doivent correspondre à celles utilisées pendant l'entraînement.

## **10. Évaluation du modèle**

Les métriques dépendent du type de problème.

| Classification   | Régression |
| ---------------- | ---------- |
| Accuracy         | MSE        |
| Precision        | RMSE       |
| Recall           | MAE        |
| F1-score         | R²         |
| Confusion Matrix | —          |
| ROC-AUC          | —          |

Un modèle ne doit pas être évalué uniquement avec l'Accuracy, particulièrement lorsque les classes sont déséquilibrées.

## **11. Avantages et inconvénients**

**Avantages**

- Facile à comprendre et à interpréter.
- Peut capturer des relations non linéaires.
- Ne nécessite généralement pas de normalisation des données.
- Accepte les variables numériques et catégorielles après préparation adaptée.
- Peut être utilisé pour classification et régression.
- Permet de visualiser les règles de décision.

**Inconvénients**

- Sensible aux variations des données d'entraînement.
- Risque élevé d'overfitting.
- Peut produire des arbres très complexes.
- Les arbres individuels sont parfois moins performants que les méthodes d'ensemble.
- Les arbres standards de Scikit-learn ne prennent pas directement en charge les valeurs manquantes dans toutes les configurations : un prétraitement peut être nécessaire.

## **12. Comparaison avec les algorithmes précédents**

| Critère          | Linear Regression           | Logistic Regression         | KNN        | SVM              | Decision Tree        |
| ---------------- | --------------------------- | --------------------------- | ---------- | ---------------- | -------------------- |
| Type             | Supervisé                   | Supervisé                   | Supervisé  | Supervisé        | Supervisé            |
| Classification   | Non                         | Oui                         | Oui        | Oui              | Oui                  |
| Régression       | Oui                         | Non                         | Oui        | Oui              | Oui                  |
| Non-linéarité    | Limitée sans transformation | Limitée sans transformation | Oui        | Oui, avec kernel | Oui                  |
| Normalisation    | Souvent utile               | Souvent utile               | Importante | Importante       | Généralement inutile |
| Interprétabilité | Élevée                      | Élevée                      | Moyenne    | Faible           | Élevée               |

## **13. Glossaire des termes importants**

| Terme anglais           | Traduction / signification      |
| ----------------------- | ------------------------------- |
| Decision Tree           | Arbre de décision               |
| Root Node               | Nœud racine                     |
| Decision Node           | Nœud de décision                |
| Leaf Node               | Nœud feuille                    |
| Branch                  | Branche                         |
| Splitting               | Division                        |
| Split Criterion         | Critère de séparation           |
| Gini Impurity           | Impureté de Gini                |
| Entropy                 | Entropie                        |
| Information Gain        | Gain d'information              |
| Gain Ratio              | Ratio de gain                   |
| Pruning                 | Élagage                         |
| Pre-pruning             | Élagage préalable               |
| Post-pruning            | Élagage a posteriori            |
| Tree Depth              | Profondeur de l'arbre           |
| Overfitting             | Surapprentissage                |
| Underfitting            | Sous-apprentissage              |
| Threshold               | Seuil                           |
| Feature Importance      | Importance des caractéristiques |
| Cost-Complexity Pruning | Élagage par coût-complexité     |

## **14. Points essentiels à maîtriser pour un examen Bac+5**

1. Un Decision Tree est un algorithme d'apprentissage supervisé.
2. Il est utilisé en classification et en régression.
3. Gini et Entropy mesurent l'impureté d'un groupe.
4. Information Gain mesure la réduction de l'entropie.
5. Une feuille représente une prédiction.
6. Une profondeur excessive favorise l'overfitting.
7. `max_depth`, `min_samples_split` et `min_samples_leaf` contrôlent la complexité.
8. Le pruning réduit la taille de l'arbre.
9. CART signifie Classification And Regression Trees.
10. Un arbre de décision ne nécessite généralement pas de normalisation.
11. Les arbres sont sensibles aux changements des données.
12. Random Forest et Gradient Boosting sont des méthodes d'ensemble qui utilisent plusieurs arbres.

**À retenir :** un Decision Tree apprend une succession de règles conditionnelles pour diviser les données en groupes homogènes et produire une prédiction. Sa force est son interprétabilité ; sa principale faiblesse est le risque de surapprentissage.