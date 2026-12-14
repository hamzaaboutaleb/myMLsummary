# **MACHINE LEARNING**

# **Chapitre 3 : K plus proches voisins (K-Nearest Neighbors — KNN)**

## **1. Introduction au KNN**

### **1.1. Définition**

K-Nearest Neighbors (KNN), ou K plus proches voisins, est un algorithme d'apprentissage automatique supervisé (*Supervised Learning*) utilisé principalement pour :

- La classification (*Classification*).
- La régression (*Regression*).

Son principe consiste à prédire la classe ou la valeur d'une nouvelle observation en examinant les **K observations les plus proches** dans le jeu de données d'entraînement.

Contrairement à certains algorithmes qui apprennent explicitement des paramètres pendant l'entraînement, KNN conserve les données d'entraînement et effectue les calculs de voisinage au moment de la prédiction.

### **1.2. Exemple intuitif**

Supposons que nous souhaitions déterminer si un nouveau fruit est une pomme ou une orange.

Nous connaissons déjà plusieurs fruits avec leurs caractéristiques :

- Poids.
- Diamètre.
- Couleur.

Pour classer le nouveau fruit, KNN recherche les fruits les plus proches selon leurs caractéristiques.

Si parmi les 5 voisins les plus proches :

- 4 sont des pommes.
- 1 est une orange.

Le nouveau fruit sera classé comme une pomme.

### **1.3. Caractéristiques principales**

| Caractéristique | Description                                        |
| --------------- | -------------------------------------------------- |
| Type            | Apprentissage supervisé                            |
| Utilisation     | Classification et régression                       |
| Apprentissage   | Basé sur les instances (*Instance-Based Learning*) |
| Modèle          | Non paramétrique (*Non-Parametric*)                |
| Stratégie       | Lazy Learning                                      |
| Principe        | Proximité entre observations                       |
| Entraînement    | Très rapide                                        |
| Prédiction      | Potentiellement coûteuse                           |

## **2. Principe de fonctionnement**

Le fonctionnement de KNN repose sur quatre étapes principales :

1. Choisir une valeur de K.
2. Calculer la distance entre la nouvelle observation et toutes les observations d'entraînement.
3. Sélectionner les K observations les plus proches.
4. Déterminer la classe majoritaire ou calculer une moyenne selon le type de problème.

### **2.1. Choix de K**

K représente le nombre de voisins à considérer pour effectuer une prédiction.

Exemple :

- K = 1 : on considère uniquement le voisin le plus proche.
- K = 3 : on considère les trois voisins les plus proches.
- K = 5 : on considère les cinq voisins les plus proches.

Le choix de K influence directement les performances du modèle.

### **2.2. Influence de la valeur de K**

**K trop petit :**

- Le modèle devient très sensible au bruit.
- Il peut être influencé par les valeurs aberrantes (*Outliers*).
- Il risque le surapprentissage (*Overfitting*).

**K trop grand :**

- Le modèle prend en compte des observations potentiellement éloignées.
- Les classes minoritaires peuvent être moins bien représentées.
- Il risque le sous-apprentissage (*Underfitting*).

| Valeur de K | Comportement                                  |
| ----------- | --------------------------------------------- |
| K = 1       | Très sensible aux observations individuelles. |
| K faible    | Modèle flexible, risque d'overfitting.        |
| K élevé     | Décision plus lissée, risque d'underfitting.  |

Pour une classification binaire, choisir un K impair peut réduire les égalités lors du vote majoritaire, mais ne les élimine pas systématiquement.

## **3. Mesures de distance (Distance Metrics)**

La distance permet de mesurer la similarité ou la différence entre deux observations.

Le choix de la métrique influence directement les voisins sélectionnés par l'algorithme.

### **3.1. Distance euclidienne (Euclidean Distance)**

C'est la distance géométrique classique entre deux points.

Pour deux points \\(A\\) et \\(B\\) :

\\[ \boxed{ d(A,B)=\sqrt{\sum\_{i=1}^{n}(A_i-B_i)^2} } \\]

Pour deux dimensions :

\\[ d(A,B)=\sqrt{(x_1-y_1)^2+(x_2-y_2)^2} \\]

**Exemple :**

Soient deux points :

\\[ A=(2,3),\quad B=(5,7) \\]

Alors :

\\[ d(A,B)=\sqrt{(5-2)^2+(7-3)^2} \\]

\\[ d(A,B)=\sqrt{9+16}=5 \\]

### **3.2. Distance de Manhattan (Manhattan Distance)**

Elle correspond à la somme des différences absolues entre les coordonnées.

\\[ \boxed{ d(A,B)=\sum\_{i=1}^{n}|A_i-B_i| } \\]

Exemple :

\\[ A=(2,3),\quad B=(5,7) \\]

\\[ d(A,B)=|5-2|+|7-3|=7 \\]

Elle est également appelée distance L1.

### **3.3. Distance de Minkowski (Minkowski Distance)**

Il s'agit d'une généralisation de plusieurs mesures de distance.

\\[ \boxed{ d(A,B)= \left( \sum\_{i=1}^{n}|A_i-B_i|^p \right)^{1/p} } \\]

Où \\(p\\) représente le paramètre de distance.

Cas particuliers :

- \\(p=1\\) : distance de Manhattan.
- \\(p=2\\) : distance euclidienne.

### **3.4. Distance de Chebyshev (Chebyshev Distance)**

Elle correspond à la différence absolue maximale entre les coordonnées.

\\[ \boxed{ d(A,B)=\max_i|A_i-B_i| } \\]

Elle est utile lorsque la plus grande différence sur une dimension est déterminante.

### **3.5. Distance de Hamming (Hamming Distance)**

Elle mesure le nombre de positions différentes entre deux chaînes de même longueur ou deux vecteurs catégoriels.

Exemple :

\\[ A=(1,0,1,1) \\]

\\[ B=(1,1,1,0) \\]

Les positions 2 et 4 sont différentes.

\\[ d_H(A,B)=2 \\]

### **3.6. Comparaison des distances**

| Distance    | Principe                        | Utilisation                         |
| ----------- | ------------------------------- | ----------------------------------- |
| Euclidienne | Racine de la somme des carrés   | Données numériques                  |
| Manhattan   | Somme des différences absolues  | Données numériques                  |
| Minkowski   | Généralisation de L1 et L2      | Données numériques                  |
| Chebyshev   | Différence maximale             | Certaines applications géométriques |
| Hamming     | Nombre de positions différentes | Données binaires ou catégorielles   |

## **4. Classification avec KNN**

### **4.1. Vote majoritaire (Majority Voting)**

En classification, KNN attribue à une nouvelle observation la classe la plus fréquente parmi ses K voisins.

\\[ \boxed{ \hat{y}=\operatorname{mode}(y_1,y_2,\ldots,y_K) } \\]

La fonction `mode` représente la classe la plus fréquente.

**Exemple :**

Pour K = 5 :

| Voisin | Classe |
| ------ | ------ |
| 1      | A      |
| 2      | B      |
| 3      | A      |
| 4      | A      |
| 5      | B      |

Résultat :

- Classe A : 3 votes.
- Classe B : 2 votes.

La prédiction est donc la classe A.

### **4.2. Vote pondéré par la distance (Distance-Weighted Voting)**

Dans le vote majoritaire classique, tous les voisins ont la même importance.

Dans le vote pondéré, les voisins les plus proches ont davantage d'influence.

Un poids courant est :

\\[ \boxed{w_i=\frac{1}{d_i}} \\]

Où \\(d_i\\) représente la distance entre la nouvelle observation et le voisin i.

La classe prédite est celle qui possède la somme de poids la plus élevée :

\\[ \hat{y}= \arg\max_c \sum\_{i\in N_K(x)} w_i\mathbb{1}(y_i=c) \\]

Où :

- \\(N_K(x)\\) : ensemble des K voisins.
- \\(c\\) : classe candidate.
- \\(\mathbb{1}\\) : fonction indicatrice.

Cette méthode donne davantage d'importance aux observations proches.

## **5. Régression avec KNN**

KNN peut également être utilisé pour prédire une valeur numérique.

Contrairement à la classification, qui utilise le vote majoritaire, la régression utilise généralement la moyenne des valeurs des voisins.

### **5.1. Moyenne simple**

\\[ \boxed{ \hat{y}=\frac{1}{K}\sum\_{i=1}^{K}y_i } \\]

**Exemple :**

On souhaite prédire le prix d'une maison en utilisant les trois maisons les plus proches.

Leurs prix sont :

- 900 000 DH.
- 950 000 DH.
- 1 000 000 DH.

La prédiction est :

\\[ \hat{y}=\frac{900000+950000+1000000}{3} \\]

\\[ \boxed{\hat{y}=950000\ DH} \\]

### **5.2. Moyenne pondérée**

On peut également donner plus d'importance aux voisins proches :

\\[ \boxed{ \hat{y}= \frac{\sum\_{i=1}^{K}w_i y_i} {\sum\_{i=1}^{K}w_i} } \\]

Cette méthode permet d'obtenir une prédiction influencée davantage par les observations les plus similaires.

## **6. Normalisation et standardisation des données**

### **6.1. Pourquoi est-ce important ?**

KNN repose sur le calcul des distances.

Par conséquent, les variables ayant des échelles très différentes peuvent influencer injustement le calcul.

**Exemple :**

Un jeu de données contient :

- Âge : entre 18 et 60 ans.
- Salaire : entre 3 000 et 30 000 DH.

Le salaire peut dominer le calcul de la distance en raison de son échelle numérique plus importante.

Il est donc généralement nécessaire de mettre les variables sur des échelles comparables.

### **6.2. Min-Max Scaling (Normalisation Min-Max)**

Cette méthode transforme les valeurs dans un intervalle généralement compris entre 0 et 1.

\\[ \boxed{ X'=\frac{X-X\_{\min}}{X\_{\max}-X\_{\min}} } \\]

### **6.3. Standardisation (StandardScaler)**

La standardisation transforme les variables afin d'obtenir une moyenne de 0 et un écart-type de 1.

\\[ \boxed{ Z=\frac{X-\mu}{\sigma} } \\]

Où :

- \\(X\\) : valeur initiale.
- \\(\mu\\) : moyenne.
- \\(\sigma\\) : écart-type.

### **6.4. Comparaison**

| Min-Max Scaling                                   | StandardScaler                             |
| ------------------------------------------------- | ------------------------------------------ |
| Transforme les valeurs généralement entre 0 et 1. | Centre les données autour de 0.            |
| Utilise le minimum et le maximum.                 | Utilise la moyenne et l'écart-type.        |
| Sensible aux valeurs aberrantes.                  | Également sensible aux valeurs aberrantes. |

**Important :** il faut ajuster le scaler uniquement sur les données d'entraînement, puis appliquer cette transformation aux données de test.

## **7. Hyperparamètres de KNN**

Un hyperparamètre est une valeur définie avant l'entraînement du modèle.

Les principaux hyperparamètres de KNN sont :

| Hyperparamètre | Description                                                 |
| -------------- | ----------------------------------------------------------- |
| `n_neighbors`  | Nombre de voisins K.                                        |
| `weights`      | Type de pondération des voisins.                            |
| `metric`       | Métrique utilisée pour calculer les distances.              |
| `p`            | Paramètre de la distance de Minkowski.                      |
| `algorithm`    | Algorithme utilisé pour rechercher les voisins.             |
| `leaf_size`    | Taille des feuilles pour certaines structures de recherche. |

### **7.1. Algorithmes de recherche des voisins**

Scikit-learn propose plusieurs stratégies :

- **Brute Force :** calcule les distances avec toutes les observations.
- **KD-Tree :** structure arborescente utilisée pour accélérer certaines recherches spatiales.
- **Ball Tree :** structure hiérarchique permettant de rechercher les voisins dans différents espaces métriques.
- **Auto :** laisse Scikit-learn choisir une stratégie adaptée.

## **8. Sélection de la meilleure valeur de K**

Choisir K correctement est essentiel pour obtenir de bonnes performances.

### **8.1. Méthode de validation croisée (Cross-Validation)**

La validation croisée consiste à diviser les données en plusieurs sous-ensembles pour évaluer le modèle sur différentes partitions.

La méthode la plus connue est la K-Fold Cross-Validation.

Exemple avec 5 folds :

1. Diviser les données en 5 parties.
2. Utiliser 4 parties pour entraîner le modèle.
3. Utiliser la partie restante pour l'évaluation.
4. Répéter l'opération 5 fois.
5. Calculer la moyenne des scores.

### **8.2. Grid Search**

Grid Search permet de tester automatiquement plusieurs combinaisons d'hyperparamètres.

Exemple :

```
from sklearn.model_selection import GridSearchCVfrom sklearn.neighbors import KNeighborsClassifierparams = {    "n_neighbors": [3, 5, 7, 9, 11],    "weights": ["uniform", "distance"],    "metric": ["euclidean", "manhattan"]}grid = GridSearchCV(    KNeighborsClassifier(),    params,    cv=5,    scoring="accuracy")grid.fit(X_train, y_train)print(grid.best_params_)print(grid.best_score_)
```

`best_params_` retourne la meilleure combinaison d'hyperparamètres trouvée.

`best_score_` retourne le meilleur score moyen de validation croisée.

## **9. Implémentation pratique avec Python et Scikit-learn**

### **9.1. Importation des bibliothèques**

```
import numpy as npimport matplotlib.pyplot as pltfrom sklearn.datasets import make_classificationfrom sklearn.model_selection import train_test_splitfrom sklearn.preprocessing import StandardScalerfrom sklearn.neighbors import KNeighborsClassifierfrom sklearn.metrics import (    accuracy_score,    confusion_matrix,    classification_report,    f1_score)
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
model = KNeighborsClassifier(    n_neighbors=5,    weights="uniform",    metric="minkowski",    p=2)
```

Dans cet exemple :

- `n_neighbors=5` : utilise les cinq voisins les plus proches.
- `weights="uniform"` : donne le même poids à chaque voisin.
- `metric="minkowski"` : utilise la distance de Minkowski.
- `p=2` : correspond à la distance euclidienne.

### **9.6. Entraînement**

```
model.fit(X_train, y_train)
```

Contrairement à de nombreux algorithmes, KNN ne construit pas un modèle paramétrique complexe pendant cette étape. Il conserve principalement les données d'entraînement.

### **9.7. Prédiction**

```
y_pred = model.predict(X_test)
```

### **9.8. Évaluation**

```
print("Accuracy:", accuracy_score(y_test, y_pred))print("F1 Score:", f1_score(y_test, y_pred))print("Confusion Matrix:")print(confusion_matrix(y_test, y_pred))print("Classification Report:")print(classification_report(y_test, y_pred))
```

## **10. Avantages et limites de KNN**

### **10.1. Avantages**

- Simple à comprendre et à implémenter.
- Aucun entraînement complexe.
- Utilisable en classification et en régression.
- Non paramétrique : ne suppose pas une forme particulière de distribution des données.
- Peut modéliser des frontières de décision non linéaires.
- Peut être efficace sur des jeux de données de petite ou moyenne taille.

### **10.2. Limites**

- Coût de prédiction potentiellement élevé.
- Nécessite de conserver les données d'entraînement.
- Sensible à la normalisation des variables.
- Sensible au bruit et aux valeurs aberrantes.
- Performances affectées par les variables non pertinentes.
- Peut être moins performant dans les espaces de grande dimension.

### **10.3. Problème de la haute dimensionnalité (Curse of Dimensionality)**

Le *Curse of Dimensionality* désigne les difficultés rencontrées lorsque le nombre de dimensions augmente.

Dans un espace de grande dimension :

- Les observations deviennent souvent plus dispersées.
- Les distances entre les points peuvent devenir moins discriminantes.
- La notion de voisinage devient moins efficace.
- Les besoins en données et en calcul peuvent augmenter.

KNN peut donc devenir moins performant lorsque le nombre de variables est très élevé.

## **11. Comparaison avec d'autres algorithmes**

| Critère          | KNN                   | Régression logistique                      | Arbre de décision       |
| ---------------- | --------------------- | ------------------------------------------ | ----------------------- |
| Type             | Supervisé             | Supervisé                                  | Supervisé               |
| Classification   | Oui                   | Oui                                        | Oui                     |
| Régression       | Oui                   | Non, dans sa forme classique               | Oui                     |
| Nature           | Non paramétrique      | Paramétrique                               | Non paramétrique        |
| Entraînement     | Très rapide           | Optimisation des coefficients              | Construction de l'arbre |
| Prédiction       | Potentiellement lente | Généralement rapide                        | Généralement rapide     |
| Normalisation    | Souvent importante    | Dépend des données et de la régularisation | Généralement inutile    |
| Interprétabilité | Moyenne               | Bonne                                      | Bonne                   |

## **12. Glossaire des termes techniques**

| Terme anglais            | Équivalent français                  |
| ------------------------ | ------------------------------------ |
| K-Nearest Neighbors      | K plus proches voisins               |
| Supervised Learning      | Apprentissage supervisé              |
| Instance-Based Learning  | Apprentissage basé sur les instances |
| Lazy Learning            | Apprentissage paresseux              |
| Non-Parametric Model     | Modèle non paramétrique              |
| Distance Metric          | Mesure de distance                   |
| Euclidean Distance       | Distance euclidienne                 |
| Manhattan Distance       | Distance de Manhattan                |
| Minkowski Distance       | Distance de Minkowski                |
| Chebyshev Distance       | Distance de Chebyshev                |
| Hamming Distance         | Distance de Hamming                  |
| Majority Voting          | Vote majoritaire                     |
| Distance-Weighted Voting | Vote pondéré par la distance         |
| Outlier                  | Valeur aberrante                     |
| Feature Scaling          | Mise à l'échelle des variables       |
| Normalization            | Normalisation                        |
| Standardization          | Standardisation                      |
| Min-Max Scaling          | Normalisation Min-Max                |
| StandardScaler           | Standardisation des variables        |
| Hyperparameter           | Hyperparamètre                       |
| Cross-Validation         | Validation croisée                   |
| K-Fold                   | Validation en K parties              |
| Grid Search              | Recherche par grille                 |
| Brute Force              | Recherche exhaustive                 |
| KD-Tree                  | Arbre KD                             |
| Ball Tree                | Arbre Ball                           |
| Curse of Dimensionality  | Fléau de la dimensionnalité          |
| Overfitting              | Surapprentissage                     |
| Underfitting             | Sous-apprentissage                   |

## **13. Synthèse : fonctionnement global de KNN**

Le fonctionnement de KNN peut être résumé en huit étapes :

1. Disposer d'un jeu de données d'entraînement étiqueté.
2. Choisir la valeur de K.
3. Choisir une mesure de distance.
4. Normaliser ou standardiser les variables si nécessaire.
5. Calculer les distances entre la nouvelle observation et les observations d'entraînement.
6. Identifier les K voisins les plus proches.
7. Effectuer un vote majoritaire pour la classification ou une moyenne pour la régression.
8. Retourner la prédiction.

**Idée fondamentale à retenir :**

KNN repose sur l'hypothèse que les observations similaires se trouvent à proximité les unes des autres dans l'espace des caractéristiques. Une nouvelle observation est donc prédite à partir de ses voisins les plus proches.

## **14. Points essentiels à maîtriser pour les examens**

| Question                                           | Réponse essentielle                                               |
| -------------------------------------------------- | ----------------------------------------------------------------- |
| KNN est-il supervisé ou non supervisé ?            | Supervisé.                                                        |
| KNN peut-il faire de la régression ?               | Oui.                                                              |
| Que représente K ?                                 | Le nombre de voisins.                                             |
| Quelle distance est la plus classique ?            | Euclidienne.                                                      |
| Quelle distance correspond à L1 ?                  | Manhattan.                                                        |
| Quelle distance correspond à L2 ?                  | Euclidienne.                                                      |
| Que signifie Lazy Learning ?                       | L'essentiel du calcul est effectué au moment de la prédiction.    |
| KNN est-il paramétrique ?                          | Non paramétrique.                                                 |
| Comment effectuer une classification ?             | Vote majoritaire.                                                 |
| Comment effectuer une régression ?                 | Moyenne des voisins.                                              |
| Pourquoi normaliser les données ?                  | Pour éviter qu'une variable domine les distances par son échelle. |
| Que provoque un K trop petit ?                     | Une forte sensibilité au bruit et un risque d'overfitting.        |
| Que provoque un K trop grand ?                     | Un risque d'underfitting.                                         |
| Quel est le problème de la haute dimensionnalité ? | Curse of Dimensionality.                                          |
| Comment choisir K ?                                | Validation croisée et recherche d'hyperparamètres.                |

**Fin du chapitre 3 : K-Nearest Neighbors (KNN).**