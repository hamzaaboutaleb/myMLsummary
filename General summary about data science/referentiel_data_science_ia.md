# DATA SCIENCE & INTELLIGENCE ARTIFICIELLE
**Référentiel de connaissances fondamentales — Niveau Bac+5**

*Édition : décembre 2026*

## Présentation

Ce référentiel sert à consolider, entretenir et actualiser les connaissances d’un diplômé de Master en Data Science ou Data Science & Big Data. Il vise les révisions, les entretiens techniques et les concours.

**Lecture d’une fiche.** Chaque notion suit le même plan : Définition, Principe, Objectif, Caractéristiques, Avantages et limites, Exemple, Comparaison, Formules. Une rubrique sans objet (par exemple une formule pour une notion organisationnelle) est omise. Les notions indissociables (moyenne, médiane, mode) partagent une fiche.

**Notations communes.** $n$ : nombre d’observations ; $p$ : nombre de variables ; $X \in \mathbb{R}^{n \times p}$ : matrice des données ; $y$ : cible ; $\hat{y}$ : prédiction ; $\theta$, $w$ : paramètres ; $\mathcal{L}$ : fonction de perte ; $\mathbb{E}$ : espérance.

**Méthode de révision conseillée.** Lire la synthèse de la partie, réciter de mémoire définition et formules de chaque fiche, puis vérifier. Revenir sur les fiches manquées à J+2, J+7 et J+30.

---

## Table des matières

- [Partie 1 — Fondamentaux de la Data Science](#partie-1--fondamentaux-de-la-data-science)
  - [1.1 Cadre général](#11-cadre-général)
  - [1.2 Architectures et intégration](#12-architectures-et-intégration)
  - [1.3 Qualité, gouvernance et préparation](#13-qualité-gouvernance-et-préparation)
- [Partie 2 — Statistiques et probabilités](#partie-2--statistiques-et-probabilités)
  - [2.1 Statistique descriptive](#21-statistique-descriptive)
  - [2.2 Probabilités](#22-probabilités)
  - [2.3 Inférence](#23-inférence)
- [Partie 3 — Machine Learning](#partie-3--machine-learning)
  - [3.1 Principes](#31-principes)
  - [3.2 Algorithmes supervisés](#32-algorithmes-supervisés)
  - [3.3 Apprentissage non supervisé](#33-apprentissage-non-supervisé)
  - [3.4 Conception et généralisation](#34-conception-et-généralisation)
- [Partie 4 — Évaluation des modèles](#partie-4--évaluation-des-modèles)
  - [4.1 Protocole](#41-protocole)
  - [4.2 Classification](#42-classification)
  - [4.3 Régression et sélection](#43-régression-et-sélection)
- [Partie 5 — Deep Learning](#partie-5--deep-learning)
  - [5.1 Fondations](#51-fondations)
  - [5.2 Optimisation et régularisation](#52-optimisation-et-régularisation)
  - [5.3 Architectures](#53-architectures)
- [Partie 6 — NLP et Large Language Models](#partie-6--nlp-et-large-language-models)
  - [6.1 Représentation du texte](#61-représentation-du-texte)
  - [6.2 Transformers et LLM](#62-transformers-et-llm)
  - [6.3 Évaluation](#63-évaluation)
- [Partie 7 — Data Engineering et Big Data](#partie-7--data-engineering-et-big-data)
  - [7.1 Fondements](#71-fondements)
  - [7.2 Frameworks](#72-frameworks)
  - [7.3 Pipelines et flux](#73-pipelines-et-flux)
  - [7.4 Formats](#74-formats)
- [Partie 8 — MLOps et déploiement](#partie-8--mlops-et-déploiement)
  - [8.1 Cycle et service](#81-cycle-et-service)
  - [8.2 Industrialisation](#82-industrialisation)
- [Partie 9 — Business Intelligence et Data Visualization](#partie-9--business-intelligence-et-data-visualization)
  - [9.1 Indicateurs et conception](#91-indicateurs-et-conception)
  - [9.2 Outils](#92-outils)
- [Partie 10 — Intelligence artificielle et notions avancées](#partie-10--intelligence-artificielle-et-notions-avancées)
  - [10.1 Paradigmes](#101-paradigmes)
  - [10.2 Décision et interprétation](#102-décision-et-interprétation)
  - [10.3 Responsabilité](#103-responsabilité)
  - [10.4 Perception et agents](#104-perception-et-agents)
- [Récapitulatif des comparaisons indispensables](#récapitulatif-des-comparaisons-indispensables)
- [Questions d’entraînement pour entretiens et concours](#questions-dentraînement-pour-entretiens-et-concours)
- [Glossaire](#glossaire)

---

## Partie 1 — Fondamentaux de la Data Science

### 1.1 Cadre général

#### Science des données (Data Science)
- **Définition :** Discipline qui combine statistiques, informatique et expertise métier pour extraire des connaissances et construire des systèmes de décision à partir de données.
- **Principe de fonctionnement :** Formuler une question, collecter et préparer les données, modéliser, évaluer, puis déployer et surveiller.
- **Objectif :** Décrire, expliquer, prédire et prescrire.
- **Caractéristiques :** Interdisciplinaire ; itérative ; fondée sur la preuve empirique ; la valeur se mesure sur la décision améliorée, pas seulement sur la métrique du modèle.
- **Avantages et limites :** Automatise et objective des décisions ; dépend fortement de la qualité des données et d’un problème bien posé.
- **Exemple concret :** Prédire la résiliation (churn) d’abonnés pour cibler les actions de rétention.
- **Comparaison :** La Data Science couvre tout le processus ; le Machine Learning en est la boîte à outils de modélisation ; l’IA est le champ plus large des systèmes accomplissant des tâches associées à l’intelligence.

#### Cycle de vie d’un projet (CRISP-DM)
- **Définition :** Cadre méthodologique (Cross-Industry Standard Process for Data Mining) en six phases.
- **Principe de fonctionnement :** Compréhension métier → compréhension des données → préparation → modélisation → évaluation → déploiement, avec retours en arrière.
- **Objectif :** Structurer le projet et aligner le modèle sur un besoin métier.
- **Caractéristiques :** Itératif ; la préparation est souvent la phase la plus coûteuse ; des critères de succès métier et techniques sont fixés au départ.
- **Avantages et limites :** Indépendant des outils ; traite peu la surveillance en production, ce que complète le MLOps.
- **Exemple concret :** Fraude bancaire : objectif (réduire les pertes), audit des transactions, variables, modèle, validation du coût des erreurs, scoring en temps réel.
- **Comparaison :** KDD insiste sur la découverte de connaissances ; SEMMA (SAS) sur la modélisation ; TDSP (Microsoft) sur le travail d’équipe.

#### Data Mining, Data Analytics et Business Intelligence
- **Définition :** Le Data Mining découvre des motifs dans de grands volumes ; la Data Analytics analyse les données pour répondre à des questions ; la BI (Business Intelligence) met à disposition des indicateurs pour piloter.
- **Principe de fonctionnement :** Mining : algorithmes (classification, segmentation, associations). Analytics : exploration, tests, modèles. BI : intégration, modèle décisionnel, tableaux de bord.
- **Objectif :** Passer des données brutes à la décision.
- **Exemple concret :** Découvrir que deux produits sont achetés ensemble (Mining) ; expliquer une baisse des ventes (Analytics) ; suivre le chiffre d’affaires quotidien (BI).

| Niveau d’analyse | Question | Exemple |
|---|---|---|
| Descriptive | Que s’est-il passé ? | Ventes du trimestre |
| Diagnostique | Pourquoi ? | Analyse d’une chute régionale |
| Prédictive | Que va-t-il se passer ? | Prévision de la demande |
| Prescriptive | Que faire ? | Optimisation des stocks |

#### Types de données
- **Définition :** Classification des données selon leur structure et leur échelle de mesure.
- **Principe de fonctionnement :** Structure : structurées (tables), semi-structurées (JSON, XML, logs), non structurées (texte, image, audio). Nature : qualitatives ou quantitatives.
- **Objectif :** Choisir les statistiques, encodages, stockages et modèles adaptés.
- **Caractéristiques :** Nominale (ville), ordinale (niveau de satisfaction), discrète (nombre d’achats), continue (température). Échelle d’intervalle (°C, zéro arbitraire) ou de rapport (revenu, zéro absolu). Cas particuliers : séries temporelles, données transversales, de panel, spatiales, graphes.
- **Exemple concret :** Un code postal s’écrit avec des chiffres mais reste nominal.
- **Comparaison :** Une moyenne a un sens sur une échelle d’intervalle ou de rapport, pas sur une variable nominale.

### 1.2 Architectures et intégration

#### Entrepôt, lac et lakehouse (Data Warehouse, Data Lake, Data Lakehouse)
- **Définition :** L’entrepôt stocke des données structurées, intégrées et historisées pour l’analyse ; le lac conserve des données brutes de tous formats ; le lakehouse ajoute des fonctions d’entrepôt (transactions, schéma) à un stockage de type lac.
- **Principe de fonctionnement :** Entrepôt : schéma à l’écriture (schema-on-write), modèles en étoile ou en flocon. Lac : schéma à la lecture (schema-on-read) sur stockage objet. Lakehouse : formats de table (Delta Lake, Apache Iceberg, Apache Hudi) apportant ACID, évolution de schéma et voyage dans le temps.
- **Objectif :** Centraliser les données pour la BI et le ML.
- **Caractéristiques :** ACID : atomicité, cohérence, isolation, durabilité. L’architecture « médaillon » organise les zones bronze (brut), argent (nettoyé) et or (métier).
- **Exemple concret :** Snowflake, BigQuery, Redshift (entrepôts) ; S3 ou ADLS (lac) ; Databricks (lakehouse).

| Critère | Data Warehouse | Data Lake | Lakehouse |
|---|---|---|---|
| Données | Structurées | Tous formats | Tous formats |
| Schéma | À l’écriture | À la lecture | Appliqué par la couche de table |
| Usage | BI, reporting | ML, exploration | BI et ML |
| Coût de stockage | Plus élevé | Faible | Faible à modéré |
| Risque | Rigidité | « Marécage de données » | Complexité d’exploitation |

#### Modélisation dimensionnelle (OLTP, OLAP, schéma en étoile)
- **Définition :** Organisation des données en tables de faits (mesures) et de dimensions (contexte).
- **Principe de fonctionnement :** L’OLTP gère de nombreuses transactions courtes sur un schéma normalisé ; l’OLAP agrège de grands historiques sur un schéma dénormalisé.
- **Objectif :** Accélérer et simplifier l’analyse.
- **Caractéristiques :** Étoile : dimensions dénormalisées ; flocon : dimensions normalisées. Le grain définit ce que représente une ligne de faits. Les dimensions à évolution lente (SCD) de type 2 conservent l’historique.
- **Exemple concret :** Fait « ventes » lié aux dimensions produit, date, magasin, client.
- **Comparaison :** L’OLTP sert l’application ; l’OLAP sert la décision.

#### ETL et ELT
- **Définition :** ETL : Extraire, Transformer, Charger ; ELT : Extraire, Charger, Transformer.
- **Principe de fonctionnement :** En ETL, la transformation a lieu avant le chargement dans la cible ; en ELT, dans la cible, avec sa puissance de calcul.
- **Objectif :** Intégrer des sources hétérogènes.
- **Caractéristiques :** Chargement complet ou incrémental ; capture des changements (CDC) ; idempotence.
- **Exemple concret :** ETL : masquer des données personnelles avant stockage. ELT : charger le brut dans BigQuery puis transformer avec dbt.

| Critère | ETL | ELT |
|---|---|---|
| Lieu de transformation | Moteur intermédiaire | Entrepôt ou lakehouse |
| Données brutes conservées | Pas nécessairement | Généralement oui |
| Flexibilité | Moindre | Forte |
| Cas typique | Conformité stricte, systèmes historiques | Cloud, gros volumes |

### 1.3 Qualité, gouvernance et préparation

#### Qualité des données (Data Quality)
- **Définition :** Degré d’adéquation des données à leur usage.
- **Principe de fonctionnement :** Définir des règles, profiler, contrôler, corriger à la source.
- **Objectif :** Fiabiliser analyses et modèles.
- **Caractéristiques :** Exactitude, complétude, cohérence, actualité (fraîcheur), unicité, validité.
- **Exemple concret :** Contrôle bloquant si plus de 1 % des identifiants clients sont vides.
- **Comparaison :** La validité (format correct) ne garantit pas l’exactitude (valeur vraie).

**Formules mathématiques**

$$
\text{Complétude} = 1 - \frac{N_{manquants}}{N_{total}}
$$

*Variables :* $N_{manquants}$ : valeurs absentes ; $N_{total}$ : valeurs attendues.

#### Gouvernance des données (Data Governance)
- **Définition :** Ensemble des rôles, politiques et processus encadrant la gestion des données.
- **Principe de fonctionnement :** Propriétaires (data owners), intendants (data stewards), catalogue, lignage (lineage), contrôle d’accès.
- **Objectif :** Sécurité, conformité (RGPD ; loi marocaine 09-08), confiance et réutilisation.
- **Caractéristiques :** Métadonnées, classification de sensibilité, durée de conservation, moindre privilège.
- **Avantages et limites :** Réduit les risques et les doublons ; peut devenir bureaucratique sans parrainage métier.
- **Exemple concret :** Tracer un indicateur financier jusqu’à ses tables sources.
- **Comparaison :** La gouvernance fixe les règles ; la gestion des données les exécute. La pseudonymisation reste réversible avec une information séparée ; l’anonymisation vise l’irréversibilité.

#### Analyse exploratoire (EDA)
- **Définition :** Examen systématique des données avant modélisation (Exploratory Data Analysis).
- **Principe de fonctionnement :** Analyses univariée, bivariée et multivariée par résumés et graphiques.
- **Objectif :** Comprendre les distributions, détecter les anomalies, formuler des hypothèses.
- **Caractéristiques :** Vérifier types, valeurs manquantes, doublons, déséquilibre, corrélations, fuites potentielles.
- **Exemple concret :** Un histogramme révèle des revenus très asymétriques qui suggèrent une transformation logarithmique.
- **Comparaison :** L’EDA génère des hypothèses ; l’analyse confirmatoire les teste, idéalement sur d’autres données.

#### Valeurs manquantes et aberrantes
- **Définition :** Donnée absente (missing value) ou observation très éloignée de la masse (outlier).
- **Principe de fonctionnement :** Manquantes : suppression, imputation (médiane, mode, KNN, MICE), indicateur d’absence. Aberrantes : règle de l’écart interquartile, score z, Isolation Forest.
- **Objectif :** Éviter biais et instabilité.
- **Caractéristiques :** MCAR (absence totalement aléatoire), MAR (dépend de variables observées), MNAR (dépend de la valeur manquante ou de facteurs non observés).
- **Avantages et limites :** La suppression est simple mais peut biaiser ; l’imputation préserve l’effectif mais sous-estime souvent l’incertitude.
- **Exemple concret :** Des hauts revenus qui taisent leur salaire constituent un cas MNAR.
- **Comparaison :** Une valeur aberrante n’est pas forcément une erreur : elle peut être la fraude recherchée.

**Formules mathématiques**

$$
x \notin [Q_1 - 1{,}5\,IQR,\; Q_3 + 1{,}5\,IQR]
$$

*Variables :* $Q_1$, $Q_3$ : premier et troisième quartiles ; $IQR = Q_3 - Q_1$.

#### Nettoyage et transformation
- **Définition :** Opérations rendant les données cohérentes et exploitables.
- **Principe de fonctionnement :** Déduplication, correction des formats, encodage, mise à l’échelle, transformations de distribution, discrétisation.
- **Objectif :** Adapter les données aux hypothèses des algorithmes.
- **Caractéristiques :** Encodage one-hot (nominal), ordinal (ordre réel), par cible (avec calcul hors pli). Les paramètres s’apprennent sur l’entraînement seul.
- **Exemple concret :** $\log(1+x)$ sur des montants positifs très asymétriques.
- **Comparaison :** Voir le tableau Normalisation et standardisation.

**Formules mathématiques**

$$
x' = \frac{x - x_{min}}{x_{max} - x_{min}} \qquad z = \frac{x - \mu}{\sigma}
$$

*Variables :* $x_{min}$, $x_{max}$ : extrêmes ; $\mu$ : moyenne ; $\sigma$ : écart-type, estimés sur l’entraînement.

| Critère | Normalisation (min-max) | Standardisation |
|---|---|---|
| Résultat | Intervalle $[0,1]$ | Moyenne 0, écart-type 1 |
| Sensibilité aux extrêmes | Forte | Modérée |
| Usage | Images, entrées bornées | SVM, régression régularisée, PCA |
| Forme de la distribution | Inchangée | Inchangée |

> À retenir : la standardisation ne rend pas une variable gaussienne. Les arbres n’ont généralement pas besoin de mise à l’échelle.

### Synthèse de la partie 1
- Un projet part d’une question métier et suit un cycle itératif.
- Entrepôt, lac et lakehouse diffèrent par le schéma, les formats et les garanties.
- ETL transforme avant chargement, ELT après.
- Toute statistique de prétraitement s’apprend sur le seul jeu d’entraînement.

---

## Partie 2 — Statistiques et probabilités

### 2.1 Statistique descriptive

#### Statistiques descriptives
- **Définition :** Méthodes résumant un jeu de données observé.
- **Principe de fonctionnement :** Mesures de position, de dispersion et de forme, complétées par des graphiques.
- **Objectif :** Synthétiser sans généraliser.
- **Caractéristiques :** Asymétrie (skewness) et aplatissement (kurtosis) décrivent la forme.
- **Exemple concret :** Résumer les délais de livraison d’un mois.
- **Comparaison :** La statistique descriptive décrit l’échantillon ; l’inférentielle conclut sur la population.

**Formules mathématiques**

$$
g_1 = \frac{m_3}{m_2^{3/2}} \qquad g_2 = \frac{m_4}{m_2^{2}} - 3
$$

*Variables :* $m_k = \frac1n\sum_i (x_i-\bar{x})^k$ : moment centré d’ordre $k$ ; $g_2$ : excès d’aplatissement (0 pour la loi normale).

#### Moyenne, médiane et mode
- **Définition :** Moyenne : somme divisée par l’effectif ; médiane : valeur centrale des données triées ; mode : valeur la plus fréquente.
- **Principe de fonctionnement :** La moyenne utilise toutes les valeurs, la médiane leur rang, le mode leur fréquence.
- **Objectif :** Résumer la tendance centrale.
- **Caractéristiques :** La moyenne minimise la somme des carrés des écarts, la médiane celle des écarts absolus. Plusieurs modes sont possibles.
- **Avantages et limites :** La moyenne est pratique mathématiquement mais sensible aux extrêmes ; la médiane est robuste.
- **Exemple concret :** Salaires 4, 5, 5, 6, 30 : moyenne 10, médiane 5, mode 5.
- **Comparaison :** En asymétrie à droite, on observe souvent mode < médiane < moyenne, sans que ce soit une loi générale.

**Formules mathématiques**

$$
\bar{x} = \frac{1}{n}\sum_{i=1}^{n} x_i
$$

*Variables :* $x_i$ : observation $i$.

#### Variance et écart-type
- **Définition :** Mesures de dispersion autour de la moyenne.
- **Principe de fonctionnement :** Moyenne des écarts au carré ; l’écart-type en est la racine.
- **Objectif :** Quantifier la variabilité et le risque.
- **Caractéristiques :** L’écart-type est dans l’unité de la variable. Le diviseur $n-1$ (correction de Bessel) rend la variance d’échantillon sans biais.
- **Exemple concret :** Deux machines de même moyenne, dont l’une produit des pièces bien plus irrégulières.
- **Comparaison :** Le coefficient de variation $s/\bar{x}$ compare des dispersions relatives sur une échelle de rapport.

**Formules mathématiques**

$$
s^2 = \frac{1}{n-1}\sum_{i=1}^{n}(x_i-\bar{x})^2 \qquad \sigma^2 = \mathbb{E}\left[(X-\mu)^2\right]
$$

*Variables :* $s^2$ : variance d’échantillon ; $\sigma^2$ : variance de la population.

#### Quartiles, quantiles et percentiles
- **Définition :** Le quantile d’ordre $\alpha$ est un seuil sous lequel se trouve au moins la proportion $\alpha$ de la distribution.
- **Principe de fonctionnement :** Tri et, si besoin, interpolation (plusieurs conventions existent).
- **Objectif :** Situer une valeur et décrire les queues.
- **Caractéristiques :** $Q_1$, $Q_2$ (médiane), $Q_3$ = 25e, 50e, 75e percentiles. La boîte à moustaches les représente.
- **Exemple concret :** Latence p95 de 200 ms : 95 % des requêtes prennent au plus 200 ms.
- **Comparaison :** Un percentile est un rang de position, pas un pourcentage de réussite.

**Formules mathématiques**

$$
q_\alpha = \inf\{x : F(x) \ge \alpha\}
$$

*Variables :* $F$ : fonction de répartition ; $\alpha \in (0,1)$.

#### Covariance et corrélation
- **Définition :** Mesures de variation conjointe de deux variables.
- **Principe de fonctionnement :** La covariance donne le sens ; la corrélation la normalise.
- **Objectif :** Détecter des associations et des redondances.
- **Caractéristiques :** Pearson mesure un lien linéaire ; Spearman un lien monotone sur les rangs ; Kendall la concordance des paires. $r \in [-1,1]$.
- **Avantages et limites :** Simple ; sensible aux extrêmes (Pearson) et aveugle à certains liens non linéaires.
- **Exemple concret :** $Y=X^2$ avec $X$ symétrique autour de 0 : corrélation nulle mais dépendance totale.

**Formules mathématiques**

$$
\mathrm{Cov}(X,Y)=\mathbb{E}[(X-\mu_X)(Y-\mu_Y)] \qquad \rho=\frac{\mathrm{Cov}(X,Y)}{\sigma_X\sigma_Y}
$$

*Variables :* $\mu$ : moyennes ; $\sigma$ : écarts-types (non nuls).

| Critère | Corrélation | Causalité |
|---|---|---|
| Sens | Association | Une intervention sur $X$ modifie $Y$ |
| Symétrie | Symétrique | Orientée |
| Preuve | Données observées | Expérience randomisée, ou hypothèses causales explicites |
| Piège | Variable confondante, hasard, causalité inverse, biais de sélection | Hypothèses non vérifiables |

> À retenir : glaces et noyades sont corrélées parce que la chaleur influence les deux. Le paradoxe de Simpson montre qu’une tendance peut s’inverser après stratification.

### 2.2 Probabilités

#### Variables aléatoires, espérance et variance
- **Définition :** Fonction associant un nombre à chaque issue d’une expérience aléatoire.
- **Principe de fonctionnement :** Discrète : loi de masse ; continue à densité : fonction $f$ intégrant à 1.
- **Objectif :** Modéliser l’incertitude.
- **Caractéristiques :** L’espérance est linéaire ; la variance d’une somme inclut les covariances.
- **Exemple concret :** Nombre de clics (discret) ; temps d’attente (continu).
- **Comparaison :** Une densité n’est pas une probabilité : $P(X=x)=0$ pour une variable continue.

**Formules mathématiques**

$$
\mathbb{E}[X]=\sum_x x\,P(X=x) \;\text{ou}\; \int x f(x)\,dx \qquad \mathrm{Var}(X+Y)=\mathrm{Var}(X)+\mathrm{Var}(Y)+2\,\mathrm{Cov}(X,Y)
$$

*Variables :* $X$, $Y$ : variables aléatoires ; $f$ : densité.

#### Lois de probabilité
- **Définition :** Description des valeurs possibles d’une variable et de leurs probabilités.
- **Principe de fonctionnement :** Chaque famille est définie par des paramètres.
- **Objectif :** Choisir un modèle génératif et une fonction de perte.
- **Caractéristiques :** Voir le tableau.
- **Exemple concret :** Nombre d’appels par minute modélisé par une loi de Poisson.
- **Comparaison :** Loi binomiale : nombre de succès sur $n$ essais fixés ; géométrique : rang du premier succès.

| Loi | Formule | Espérance ; variance | Usage |
|---|---|---|---|
| Bernoulli$(p)$ | $p^x(1-p)^{1-x}$ | $p$ ; $p(1-p)$ | Succès ou échec |
| Binomiale$(n,p)$ | $\binom{n}{k}p^k(1-p)^{n-k}$ | $np$ ; $np(1-p)$ | Nombre de succès |
| Poisson$(\lambda)$ | $e^{-\lambda}\lambda^k/k!$ | $\lambda$ ; $\lambda$ | Comptages |
| Géométrique$(p)$ | $(1-p)^{k-1}p$ | $1/p$ ; $(1-p)/p^2$ | Premier succès |
| Uniforme$(a,b)$ | $1/(b-a)$ | $(a+b)/2$ ; $(b-a)^2/12$ | Équiprobabilité |
| Normale$(\mu,\sigma^2)$ | $\frac{1}{\sigma\sqrt{2\pi}}e^{-(x-\mu)^2/(2\sigma^2)}$ | $\mu$ ; $\sigma^2$ | Erreurs, moyennes |
| Exponentielle$(\lambda)$ | $\lambda e^{-\lambda x}$ | $1/\lambda$ ; $1/\lambda^2$ | Temps d’attente |

Autres lois utiles : Student (moyenne à variance inconnue), $\chi^2$ (variances, indépendance), Fisher (rapport de variances), Bêta (proportions), Gamma (durées).

#### Probabilité conditionnelle et indépendance
- **Définition :** Probabilité de $A$ sachant que $B$ est réalisé.
- **Principe de fonctionnement :** On restreint l’univers à $B$.
- **Objectif :** Actualiser une probabilité avec une information.
- **Caractéristiques :** Indépendance : $P(A\cap B)=P(A)P(B)$. L’indépendance conditionnelle n’implique pas l’indépendance marginale.
- **Exemple concret :** Probabilité d’achat sachant une visite de la page produit.
- **Comparaison :** $P(A\mid B) \neq P(B\mid A)$ en général. Des événements incompatibles de probabilités non nulles sont dépendants.

**Formules mathématiques**

$$
P(A\mid B)=\frac{P(A\cap B)}{P(B)} \qquad P(B)=\sum_i P(B\mid A_i)P(A_i)
$$

*Variables :* $P(B)>0$ ; $(A_i)$ : partition de l’univers.

#### Théorème de Bayes
- **Définition :** Relation inversant les probabilités conditionnelles.
- **Principe de fonctionnement :** La probabilité a priori, multipliée par la vraisemblance puis normalisée, donne l’a posteriori.
- **Objectif :** Diagnostic, filtrage, inférence bayésienne.
- **Caractéristiques :** Le taux de base pèse fortement.
- **Exemple concret :** Prévalence 1 %, sensibilité 99 %, spécificité 95 % : $P(M\mid +)=0{,}0099/(0{,}0099+0{,}0495)\approx 16{,}7\,\%$.
- **Comparaison :** Fréquentiste : paramètre fixe ; bayésien : paramètre décrit par une loi.

**Formules mathématiques**

$$
P(\theta\mid D)=\frac{P(D\mid\theta)P(\theta)}{P(D)}
$$

*Variables :* $\theta$ : hypothèse ; $D$ : données ; $P(\theta)$ : a priori ; $P(D\mid\theta)$ : vraisemblance ; $P(D)$ : évidence.

#### Loi des grands nombres et théorème central limite
- **Définition :** Deux résultats sur le comportement des moyennes.
- **Principe de fonctionnement :** Loi des grands nombres : la moyenne converge vers l’espérance. TCL : pour des variables i.i.d. de variance finie, la moyenne standardisée tend vers une loi normale.
- **Objectif :** Justifier l’estimation et l’inférence.
- **Caractéristiques :** La vitesse dépend de l’asymétrie ; la règle « n ≥ 30 » n’est qu’une heuristique.
- **Exemple concret :** La moyenne de nombreux paniers d’achat est approximativement normale même si les paniers ne le sont pas.
- **Comparaison :** Le TCL porte sur la moyenne, pas sur les données individuelles.

**Formules mathématiques**

$$
\frac{\bar{X}_n-\mu}{\sigma/\sqrt{n}} \xrightarrow{\;d\;} \mathcal{N}(0,1)
$$

*Variables :* $\bar{X}_n$ : moyenne de $n$ variables ; $\xrightarrow{d}$ : convergence en loi.

### 2.3 Inférence

#### Échantillonnage
- **Définition :** Sélection d’un sous-ensemble d’une population.
- **Principe de fonctionnement :** Aléatoire simple, stratifié, en grappes, systématique ; bootstrap (rééchantillonnage avec remise).
- **Objectif :** Inférer à moindre coût.
- **Caractéristiques :** La représentativité compte autant que la taille.
- **Avantages et limites :** Le stratifié réduit souvent la variance ; les grappes coûtent moins mais l’augmentent.
- **Exemple concret :** Stratifier par région avant une enquête.
- **Comparaison :** Stratifié : on tire dans chaque strate ; grappes : on tire des groupes entiers. L’erreur d’échantillonnage diminue avec $n$, pas le biais de sélection.

**Formules mathématiques**

$$
SE(\bar{x})=\frac{s}{\sqrt{n}}
$$

*Variables :* $SE$ : erreur standard de la moyenne, sous observations indépendantes.

#### Estimation et maximum de vraisemblance
- **Définition :** Procédé donnant une valeur à un paramètre inconnu à partir des données.
- **Principe de fonctionnement :** Méthode des moments, maximum de vraisemblance (MLE), maximum a posteriori (MAP).
- **Objectif :** Ajuster des modèles.
- **Caractéristiques :** Qualités : biais, variance, erreur quadratique, convergence, efficacité.
- **Exemple concret :** La proportion observée est le MLE du paramètre de Bernoulli.
- **Comparaison :** Le MAP ajoute un a priori au MLE ; un a priori gaussien correspond à L2, laplacien à L1.

**Formules mathématiques**

$$
\hat{\theta}_{MLE}=\arg\max_\theta\sum_{i=1}^n\log p(x_i\mid\theta) \qquad MSE(\hat\theta)=\mathrm{Biais}^2+\mathrm{Var}
$$

*Variables :* $p(x_i\mid\theta)$ : probabilité ou densité ; $\hat\theta$ : estimateur.

#### Intervalle de confiance
- **Définition :** Intervalle produit par une procédure qui couvre le vrai paramètre avec une fréquence donnée.
- **Principe de fonctionnement :** Estimation ± valeur critique × erreur standard.
- **Objectif :** Exprimer l’incertitude.
- **Caractéristiques :** La largeur diminue en $1/\sqrt{n}$ et augmente avec le niveau de confiance.
- **Exemple concret :** Taux de conversion 10 % avec $n=1000$ : environ $[8{,}1\,\% ; 11{,}9\,\%]$ à 95 %.
- **Comparaison :** Un IC à 95 % ne signifie pas que le paramètre a 95 % de chances d’être dans cet intervalle précis (c’est l’interprétation de l’intervalle de crédibilité bayésien). L’intervalle de prédiction, plus large, concerne une observation future.

**Formules mathématiques**

$$
\bar{x}\pm t_{1-\alpha/2,\,n-1}\frac{s}{\sqrt{n}}
$$

*Variables :* $t$ : quantile de Student ; $\alpha$ : risque ; $s$ : écart-type d’échantillon.

#### Tests d’hypothèses
- **Définition :** Procédure de décision entre une hypothèse nulle $H_0$ et une alternative $H_1$.
- **Principe de fonctionnement :** Fixer $H_0$, $\alpha$ et le test ; calculer la statistique ; comparer à sa loi sous $H_0$.
- **Objectif :** Évaluer si les données sont compatibles avec $H_0$ (tests A/B).
- **Caractéristiques :** Test uni ou bilatéral ; vérifier indépendance et conditions d’application.
- **Exemple concret :** Comparer les conversions de deux pages.
- **Comparaison :** Ne pas rejeter $H_0$ ne la prouve pas.

**Formules mathématiques**

$$
t=\frac{\bar{x}-\mu_0}{s/\sqrt{n}} \qquad \chi^2=\sum_i\frac{(O_i-E_i)^2}{E_i}
$$

*Variables :* $\mu_0$ : moyenne sous $H_0$ ; $O_i$, $E_i$ : effectifs observés et attendus.

| Situation | Test usuel | Alternative non paramétrique |
|---|---|---|
| Deux groupes indépendants | t de Welch | Mann-Whitney |
| Mesures appariées | t apparié | Wilcoxon |
| Plus de deux groupes | ANOVA | Kruskal-Wallis |
| Deux variables qualitatives | $\chi^2$ | Test exact de Fisher |

#### Valeur p (p-value)
- **Définition :** Probabilité, sous $H_0$ et le modèle, d’obtenir un résultat au moins aussi extrême que l’observé.
- **Principe de fonctionnement :** Si $p\le\alpha$, on rejette $H_0$.
- **Objectif :** Mesurer l’incompatibilité avec $H_0$.
- **Caractéristiques :** Dépend de la taille d’échantillon ; les comparaisons multiples exigent une correction (Bonferroni $\alpha/m$, Benjamini-Hochberg pour le taux de fausses découvertes).
- **Avantages et limites :** Standardisée ; souvent mal interprétée et vulnérable au « p-hacking ».
- **Exemple concret :** $p=0{,}03$ avec $\alpha=0{,}05$ : rejet.
- **Comparaison :** Ce n’est ni la probabilité que $H_0$ soit vraie ni la taille de l’effet. Rapporter l’effet et son intervalle.

**Formules mathématiques**

$$
p = P_{H_0}(|T|\ge |t_{obs}|)
$$

*Variables :* $T$ : statistique ; $t_{obs}$ : valeur observée (cas bilatéral symétrique).

#### Erreurs de type I et II, puissance
- **Définition :** Type I : rejeter $H_0$ vraie ; type II : ne pas rejeter $H_0$ fausse.
- **Principe de fonctionnement :** $\alpha$ contrôle le type I ; $\beta$ dépend de l’effet, de $n$, de la variance et de $\alpha$.
- **Objectif :** Dimensionner une étude.
- **Caractéristiques :** Puissance $1-\beta$, souvent visée à 80 %.
- **Exemple concret :** Alarme incendie : fausse alerte (I), incendie manqué (II).
- **Comparaison :** À $n$ fixé, réduire $\alpha$ augmente en général $\beta$.

**Formules mathématiques**

$$
n \approx \frac{2\sigma^2\,(z_{1-\alpha/2}+z_{1-\beta})^2}{\delta^2}
$$

*Variables :* $n$ : taille par groupe ; $\delta$ : différence à détecter ; $z$ : quantiles normaux.

#### Régression statistique
- **Définition :** Modélisation de l’espérance conditionnelle d’une réponse en fonction d’explicatives.
- **Principe de fonctionnement :** Moindres carrés (linéaire) ou vraisemblance (modèles linéaires généralisés : logistique, Poisson).
- **Objectif :** Expliquer, estimer des effets ajustés, prédire.
- **Caractéristiques :** Hypothèses du modèle linéaire : linéarité, erreurs indépendantes, homoscédasticité, exogénéité, pas de colinéarité parfaite ; normalité des erreurs pour l’inférence exacte en petit échantillon.
- **Avantages et limites :** Interprétable ; sensible à la spécification.
- **Exemple concret :** Effet du prix sur la demande à publicité constante.
- **Comparaison :** La statistique privilégie l’inférence sur les coefficients, le ML la généralisation prédictive.

**Formules mathématiques**

$$
y = X\beta+\varepsilon \qquad VIF_j=\frac{1}{1-R_j^2}
$$

*Variables :* $\beta$ : coefficients ; $\varepsilon$ : erreur ; $R_j^2$ : $R^2$ de la régression de la variable $j$ sur les autres.

### Synthèse de la partie 2
- Choisir des résumés robustes quand la distribution est asymétrique.
- Bayes impose de tenir compte du taux de base.
- Intervalle de confiance et p-value sont des propriétés de la procédure, pas des probabilités sur l’hypothèse.
- Corrélation n’implique pas causalité.

---

## Partie 3 — Machine Learning

### 3.1 Principes

#### Apprentissage automatique (Machine Learning)
- **Définition :** Ensemble de méthodes permettant à un programme d’améliorer sa performance sur une tâche à partir de données.
- **Principe de fonctionnement :** Choisir une famille de fonctions, puis minimiser un risque empirique régularisé.
- **Objectif :** Généraliser à des données nouvelles.
- **Caractéristiques :** Données, modèle, perte, optimisation, évaluation. Aucun algorithme n’est meilleur sur tous les problèmes (théorème « No Free Lunch »).
- **Avantages et limites :** Capte des relations complexes ; dépend des données et peut reproduire leurs biais.
- **Exemple concret :** Détecter du courrier indésirable.
- **Comparaison :** La programmation classique écrit les règles ; le ML les apprend.

**Formules mathématiques**

$$
\hat{f}=\arg\min_{f\in\mathcal{F}}\frac1n\sum_{i=1}^n \mathcal{L}(y_i,f(x_i))+\lambda\,\Omega(f)
$$

*Variables :* $\mathcal{F}$ : famille de modèles ; $\Omega$ : pénalité de complexité ; $\lambda$ : son poids.

#### Types d’apprentissage
- **Définition :** Catégories selon la supervision disponible.
- **Principe de fonctionnement :** Supervisé : paires $(x,y)$. Non supervisé : $x$ seul. Semi-supervisé : peu d’étiquettes et beaucoup de données non étiquetées. Auto-supervisé : la cible est dérivée de la donnée.
- **Objectif :** Exploiter au mieux l’information disponible.
- **Caractéristiques :** Le semi-supervisé utilise notamment le pseudo-étiquetage et suppose une structure partagée.
- **Exemple concret :** Prédire un prix (supervisé) ; segmenter des clients (non supervisé) ; classer des radios avec peu d’annotations (semi-supervisé).
- **Comparaison :** L’auto-supervisé préentraîne les LLM en prédisant des tokens.

| Critère | Supervisé | Non supervisé |
|---|---|---|
| Cible | Connue | Absente |
| Tâches | Classification, régression | Clustering, réduction de dimension, associations |
| Évaluation | Comparaison à la vérité | Critères internes et utilité métier |

#### Classification et régression
- **Définition :** La classification prédit une catégorie ; la régression une valeur numérique.
- **Principe de fonctionnement :** Classification : scores ou probabilités puis seuil. Régression : estimation d’une fonction continue.
- **Objectif :** Automatiser une décision ou une estimation.
- **Caractéristiques :** Binaire, multiclasse (une seule classe), multi-étiquettes (plusieurs).
- **Exemple concret :** Défaut de paiement (classification) ; montant de la perte (régression).
- **Comparaison :** La régression logistique est utilisée en classification malgré son nom.

| Critère | Classification | Régression |
|---|---|---|
| Sortie | Classe | Nombre |
| Pertes | Entropie croisée, hinge | MSE, MAE, Huber |
| Métriques | F1, AUC | RMSE, MAE, R² |

### 3.2 Algorithmes supervisés

#### Régression linéaire
- **Définition :** Modèle prédisant la cible par une combinaison linéaire des variables.
- **Principe de fonctionnement :** Minimisation de la somme des carrés des résidus.
- **Objectif :** Régression interprétable et référence de base.
- **Caractéristiques :** Linéaire en les paramètres ; accepte des termes polynomiaux.
- **Avantages et limites :** Rapide et lisible ; sensible aux extrêmes et à la multicolinéarité.
- **Exemple concret :** Estimer un loyer selon surface et quartier.
- **Comparaison :** Ridge et Lasso en sont des versions régularisées.

**Formules mathématiques**

$$
\hat{y}=w^\top x+b \qquad \hat{w}=(X^\top X)^{-1}X^\top y
$$

*Variables :* $w$ : poids ; $b$ : biais (inclus dans $X$ par une colonne de 1 pour la formule fermée) ; $X^\top X$ inversible.

#### Régression logistique
- **Définition :** Modèle linéaire du logarithme des cotes d’une classe.
- **Principe de fonctionnement :** Sigmoïde appliquée à un score linéaire ; ajustement par maximum de vraisemblance.
- **Objectif :** Classification probabiliste.
- **Caractéristiques :** Frontière linéaire ; extension multiclasse par softmax.
- **Avantages et limites :** Interprétable et souvent bien calibrée ; limitée sans ingénierie des variables non linéaires.
- **Exemple concret :** Probabilité de résiliation.
- **Comparaison :** $e^{w_j}$ est un rapport de cotes (odds ratio), pas un rapport de probabilités.

**Formules mathématiques**

$$
P(y=1\mid x)=\frac{1}{1+e^{-(w^\top x+b)}} \qquad \mathcal{L}=-\frac1n\sum_i\left[y_i\log\hat p_i+(1-y_i)\log(1-\hat p_i)\right]
$$

*Variables :* $\hat p_i$ : probabilité prédite ; $y_i\in\{0,1\}$.

#### K plus proches voisins (KNN)
- **Définition :** Méthode prédisant à partir des $k$ exemples les plus proches.
- **Principe de fonctionnement :** Calcul des distances puis vote (classification) ou moyenne (régression).
- **Objectif :** Modéliser localement sans forme paramétrique.
- **Caractéristiques :** Apprentissage paresseux ; mise à l’échelle indispensable ; petit $k$ : variance forte ; grand $k$ : biais fort.
- **Avantages et limites :** Simple ; coûteux en prédiction et fragile en grande dimension (fléau de la dimension).
- **Exemple concret :** Recommander selon des clients similaires.
- **Comparaison :** KNN est supervisé ; K-Means est non supervisé.

**Formules mathématiques**

$$
d(x,z)=\left(\sum_{j=1}^p |x_j-z_j|^q\right)^{1/q}
$$

*Variables :* distance de Minkowski ; $q=1$ Manhattan, $q=2$ euclidienne.

#### Bayes naïf (Naive Bayes)
- **Définition :** Classifieur bayésien supposant les variables indépendantes conditionnellement à la classe.
- **Principe de fonctionnement :** Choisir la classe de probabilité a posteriori maximale.
- **Objectif :** Classification rapide, surtout de texte.
- **Caractéristiques :** Variantes gaussienne, multinomiale, Bernoulli ; lissage de Laplace.
- **Avantages et limites :** Efficace avec peu de données ; probabilités souvent mal calibrées.
- **Exemple concret :** Filtrage anti-spam.
- **Comparaison :** Modèle génératif, alors que la régression logistique est discriminative.

**Formules mathématiques**

$$
\hat{c}=\arg\max_c\left[\log P(c)+\sum_{j=1}^p\log P(x_j\mid c)\right]
$$

*Variables :* $c$ : classe ; $x_j$ : variable $j$.

#### Arbres de décision (Decision Trees)
- **Définition :** Modèle hiérarchique de règles de partition.
- **Principe de fonctionnement :** À chaque nœud, choisir la coupure réduisant le plus l’impureté (CART, ID3, C4.5).
- **Objectif :** Classification ou régression lisible.
- **Caractéristiques :** Profondeur, effectif minimal par feuille, élagage.
- **Avantages et limites :** Non linéaire et sans mise à l’échelle ; instable et sujet au surapprentissage.
- **Exemple concret :** Octroi de crédit par seuils de revenu et d’endettement.
- **Comparaison :** Gini et entropie donnent souvent des arbres proches ; en régression on réduit la variance.

**Formules mathématiques**

$$
Gini=1-\sum_c p_c^2 \qquad H=-\sum_c p_c\log_2 p_c \qquad Gain=H(S)-\sum_v\frac{|S_v|}{|S|}H(S_v)
$$

*Variables :* $p_c$ : proportion de la classe $c$ ; $S_v$ : sous-ensemble issu de la coupure.

#### Méthodes d’ensemble : Bagging et Boosting
- **Définition :** Combinaison de plusieurs modèles.
- **Principe de fonctionnement :** Bagging : modèles entraînés en parallèle sur des échantillons bootstrap puis agrégés. Boosting : modèles ajoutés séquentiellement pour corriger l’ensemble courant. Stacking : un méta-modèle combine des prédictions hors pli.
- **Objectif :** Améliorer la généralisation.
- **Caractéristiques :** La diversité des modèles est essentielle.
- **Exemple concret :** Random Forest (bagging), XGBoost (boosting).
- **Comparaison :** Voir le tableau.

**Formules mathématiques**

$$
\mathrm{Var}\left(\frac1B\sum_{b=1}^B T_b\right)=\rho\sigma^2+\frac{1-\rho}{B}\sigma^2
$$

*Variables :* $B$ : nombre de modèles ; $\sigma^2$ : variance de chacun ; $\rho$ : corrélation entre deux modèles.

| Critère | Bagging | Boosting |
|---|---|---|
| Construction | Parallèle | Séquentielle |
| Effet principal | Réduit la variance | Réduit surtout le biais |
| Base typique | Arbres profonds | Arbres peu profonds |
| Sensibilité au bruit | Plus faible | Plus forte |

#### Forêt aléatoire (Random Forest)
- **Définition :** Bagging d’arbres avec sélection aléatoire de variables à chaque coupure.
- **Principe de fonctionnement :** La double randomisation décorrèle les arbres ; vote ou moyenne.
- **Objectif :** Modèle tabulaire robuste.
- **Caractéristiques :** Estimation hors sac (out-of-bag) sur les observations non tirées (environ 36,8 %).
- **Avantages et limites :** Peu de réglages ; modèle volumineux, extrapolation impossible en régression.
- **Exemple concret :** Prévoir des pannes à partir de capteurs.
- **Comparaison :** Voir le tableau.

**Formules mathématiques**

$$
\hat f(x)=\frac1B\sum_{b=1}^B T_b(x)
$$

*Variables :* $T_b$ : arbre $b$.

| Critère | Random Forest | Gradient Boosting |
|---|---|---|
| Arbres | Indépendants, profonds | Successifs, peu profonds |
| Ajouter des arbres | Stabilise | Peut surapprendre |
| Réglage | Simple | Plus délicat |
| Performance tabulaire | Solide | Souvent supérieure une fois réglé |

#### Gradient Boosting
- **Définition :** Boosting qui réalise une descente de gradient dans l’espace des fonctions.
- **Principe de fonctionnement :** Chaque arbre approche le gradient négatif de la perte.
- **Objectif :** Prédiction précise sur données tabulaires.
- **Caractéristiques :** Taux d’apprentissage, nombre d’arbres, profondeur, sous-échantillonnage, arrêt précoce.
- **Avantages et limites :** Flexible sur les pertes ; entraînement séquentiel et sensible aux réglages.
- **Exemple concret :** Score de risque.
- **Comparaison :** AdaBoost repondère les observations ; le Gradient Boosting ajuste des pseudo-résidus.

**Formules mathématiques**

$$
F_m(x)=F_{m-1}(x)+\eta\,h_m(x) \qquad r_{im}=-\left[\frac{\partial \mathcal{L}(y_i,F(x_i))}{\partial F(x_i)}\right]_{F=F_{m-1}}
$$

*Variables :* $h_m$ : arbre ajouté ; $\eta$ : taux d’apprentissage ; $r_{im}$ : pseudo-résidu.

#### XGBoost, LightGBM et CatBoost
- **Définition :** Implémentations optimisées du gradient boosting.
- **Principe de fonctionnement :** XGBoost : approximation au second ordre et régularisation. LightGBM : histogrammes, croissance par feuille, GOSS et EFB. CatBoost : arbres symétriques, statistiques de cible ordonnées et boosting ordonné.
- **Objectif :** Vitesse, passage à l’échelle et précision.
- **Caractéristiques :** Gestion des valeurs manquantes ; XGBoost et LightGBM traitent aussi les catégorielles dans leurs versions récentes.
- **Exemple concret :** Prédiction de clics avec de nombreuses variables catégorielles.
- **Comparaison :** Voir le tableau.

**Formules mathématiques**

$$
Gain=\frac12\left[\frac{G_L^2}{H_L+\lambda}+\frac{G_R^2}{H_R+\lambda}-\frac{(G_L+G_R)^2}{H_L+H_R+\lambda}\right]-\gamma
$$

*Variables :* $G$, $H$ : sommes des gradients et hessiennes à gauche ($L$) et à droite ($R$) ; $\lambda$ : pénalité L2 ; $\gamma$ : coût d’une feuille (XGBoost).

| Bibliothèque | Point fort | Vigilance |
|---|---|---|
| XGBoost | Robustesse, régularisation | Nombreux hyperparamètres |
| LightGBM | Vitesse sur gros volumes | Surapprentissage sur petits jeux (`num_leaves`) |
| CatBoost | Variables catégorielles, bons réglages par défaut | Entraînement parfois plus lent |

#### Machines à vecteurs de support (SVM)
- **Définition :** Modèle cherchant l’hyperplan de marge maximale.
- **Principe de fonctionnement :** Marge souple avec pénalité $C$ ; l’astuce du noyau calcule des produits scalaires dans un espace transformé.
- **Objectif :** Classification et régression (SVR).
- **Caractéristiques :** Noyaux linéaire, polynomial, RBF ; seuls les vecteurs de support déterminent la solution.
- **Avantages et limites :** Efficace en grande dimension ; coûteux sur très gros jeux avec noyau, probabilités non natives.
- **Exemple concret :** Classification de textes.
- **Comparaison :** $C$ élevé : moins de régularisation. $\gamma$ élevé : frontière très locale.

**Formules mathématiques**

$$
\min_{w,b,\xi}\frac12\|w\|^2+C\sum_i\xi_i \;\; \text{s.c.}\; y_i(w^\top x_i+b)\ge1-\xi_i,\ \xi_i\ge0 \qquad K(x,z)=e^{-\gamma\|x-z\|^2}
$$

*Variables :* $y_i\in\{-1,+1\}$ ; $\xi_i$ : violations de marge ; $K$ : noyau RBF.

### 3.3 Apprentissage non supervisé

#### K-Means
- **Définition :** Partitionnement en $K$ groupes représentés par leur centroïde.
- **Principe de fonctionnement :** Alterner affectation au centroïde le plus proche et recalcul des moyennes (algorithme de Lloyd).
- **Objectif :** Segmentation.
- **Caractéristiques :** Initialisation k-means++ ; convergence vers un minimum local ; choix de $K$ par coude ou silhouette.
- **Avantages et limites :** Rapide ; suppose des groupes compacts et comparables, sensible aux extrêmes.
- **Exemple concret :** Segmenter des clients par récence, fréquence, montant.
- **Comparaison :** Les mélanges gaussiens (GMM) donnent des affectations probabilistes et des formes elliptiques.

**Formules mathématiques**

$$
J=\sum_{k=1}^K\sum_{x_i\in C_k}\|x_i-\mu_k\|^2 \qquad s(i)=\frac{b(i)-a(i)}{\max(a(i),b(i))}
$$

*Variables :* $\mu_k$ : centroïde ; $a(i)$ : distance moyenne intra-groupe ; $b(i)$ : distance moyenne au groupe voisin le plus proche.

#### DBSCAN
- **Définition :** Clustering fondé sur la densité.
- **Principe de fonctionnement :** Un point cœur a au moins `minPts` voisins (lui compris) dans un rayon $\varepsilon$ ; les groupes s’étendent par connexité de densité.
- **Objectif :** Trouver des formes arbitraires et le bruit.
- **Caractéristiques :** Points cœurs, frontières, bruit ; $K$ non imposé.
- **Avantages et limites :** Robuste au bruit ; difficile avec des densités variables ou en grande dimension.
- **Exemple concret :** Zones de forte activité géographique.
- **Comparaison :** HDBSCAN gère mieux les densités variables.

**Formules mathématiques**

$$
N_\varepsilon(x)=\{z : d(x,z)\le\varepsilon\}
$$

*Variables :* $N_\varepsilon$ : voisinage ; $d$ : distance.

#### Analyse en composantes principales (PCA)
- **Définition :** Projection linéaire sur des axes orthogonaux de variance maximale.
- **Principe de fonctionnement :** Centrer les données puis diagonaliser la covariance ou calculer la SVD.
- **Objectif :** Réduire la dimension, visualiser, décorréler.
- **Caractéristiques :** Standardiser si les unités diffèrent ; choisir le nombre d’axes par variance expliquée.
- **Avantages et limites :** Rapide ; axes parfois peu interprétables, structures non linéaires ignorées.
- **Exemple concret :** Résumer 50 capteurs corrélés en 5 composantes.
- **Comparaison :** Voir le tableau. t-SNE et UMAP servent surtout à visualiser des structures non linéaires.

**Formules mathématiques**

$$
\Sigma=\frac{1}{n-1}X_c^\top X_c \qquad \Sigma v_k=\lambda_k v_k \qquad EVR_k=\frac{\lambda_k}{\sum_j\lambda_j}
$$

*Variables :* $X_c$ : données centrées ; $v_k$ : axe ; $\lambda_k$ : variance portée ; $EVR$ : part de variance expliquée.

| Critère | PCA | Clustering |
|---|---|---|
| But | Réduire les variables | Grouper les observations |
| Sortie | Coordonnées continues | Affectations |
| Critère | Variance | Similarité |

#### Règles d’association (Association Rules)
- **Définition :** Règles « si $A$ alors $B$ » extraites de transactions.
- **Principe de fonctionnement :** Apriori ou FP-Growth trouvent les ensembles fréquents, puis filtrent les règles.
- **Objectif :** Analyse du panier.
- **Caractéristiques :** Support, confiance, lift ; explosion combinatoire.
- **Exemple concret :** {pain} → {beurre}.
- **Comparaison :** Un lift supérieur à 1 indique une association positive, pas une causalité.

**Formules mathématiques**

$$
supp(A\cup B)=P(A,B) \qquad conf(A\to B)=P(B\mid A) \qquad lift=\frac{P(A,B)}{P(A)P(B)}
$$

*Variables :* $A$, $B$ : ensembles d’articles disjoints ; $supp(A\cup B)$ : part des transactions contenant tous les articles de $A$ et $B$.

### 3.4 Conception et généralisation

#### Ingénierie des variables (Feature Engineering)
- **Définition :** Création de variables informatives à partir des données brutes.
- **Principe de fonctionnement :** Agrégats, ratios, interactions, encodages, variables calendaires, retards.
- **Objectif :** Rendre le signal plus accessible.
- **Caractéristiques :** Chaque variable doit être disponible à l’instant de prédiction.
- **Exemple concret :** Nombre de transactions sur les 24 heures précédentes.
- **Comparaison :** Le deep learning apprend une partie des représentations ; sur le tabulaire l’ingénierie reste décisive.

#### Sélection des variables (Feature Selection)
- **Définition :** Choix d’un sous-ensemble des variables existantes.
- **Principe de fonctionnement :** Filtres (corrélation, information mutuelle), méthodes enveloppantes (RFE), méthodes intégrées (Lasso, arbres).
- **Objectif :** Réduire coût, bruit et surapprentissage.
- **Caractéristiques :** À faire à l’intérieur de chaque pli.
- **Avantages et limites :** Gain de lisibilité ; risque d’écarter des interactions.
- **Exemple concret :** Garder 30 variables sur 500.
- **Comparaison :** L’importance par impureté favorise les variables à forte cardinalité ; l’importance par permutation, calculée hors entraînement, est préférable mais affectée par la colinéarité.

**Formules mathématiques**

$$
I(X;Y)=\sum_{x,y}p(x,y)\log\frac{p(x,y)}{p(x)p(y)}
$$

*Variables :* $I$ : information mutuelle (cas discret).

| Critère | Feature Selection | Feature Extraction |
|---|---|---|
| Variables | Originales conservées | Nouvelles variables construites |
| Interprétabilité | Préservée | Souvent réduite |
| Exemples | Lasso, RFE | PCA, autoencodeur, embeddings |

#### Réglage des hyperparamètres (Hyperparameter Tuning)
- **Définition :** Recherche des réglages fixés hors de l’apprentissage des paramètres.
- **Principe de fonctionnement :** Grille, recherche aléatoire, optimisation bayésienne, Hyperband.
- **Objectif :** Optimiser la généralisation.
- **Caractéristiques :** Espaces logarithmiques pour les taux et pénalités ; budget et graine tracés.
- **Avantages et limites :** La recherche aléatoire est souvent plus efficace que la grille quand peu d’hyperparamètres comptent.
- **Exemple concret :** Régler profondeur et taux d’apprentissage d’un boosting.
- **Comparaison :** Paramètre : appris (poids). Hyperparamètre : choisi ($k$, $C$).

**Formules mathématiques**

$$
\lambda^*=\arg\min_{\lambda\in\Lambda} \widehat{R}_{val}(\lambda)
$$

*Variables :* $\Lambda$ : espace de recherche ; $\widehat{R}_{val}$ : erreur de validation.

#### Validation croisée (Cross-validation)
- **Définition :** Évaluation par rotations entre entraînement et validation.
- **Principe de fonctionnement :** $K$ plis : chacun sert une fois à valider.
- **Objectif :** Estimer la performance plus stablement.
- **Caractéristiques :** Stratifiée (classes), groupée (un même patient dans un seul pli), temporelle (passé vers futur), leave-one-out.
- **Avantages et limites :** Exploite mieux les données ; coûte $K$ entraînements.
- **Exemple concret :** Cinq plis stratifiés pour un jeu médical.
- **Comparaison :** La validation croisée imbriquée sépare réglage (boucle interne) et évaluation (boucle externe).

**Formules mathématiques**

$$
CV_K=\frac1K\sum_{k=1}^K M_k
$$

*Variables :* $M_k$ : métrique sur le pli $k$.

#### Surapprentissage et sous-apprentissage (Overfitting, Underfitting)
- **Définition :** Surapprentissage : le modèle mémorise le bruit. Sous-apprentissage : il ne capte pas le signal.
- **Principe de fonctionnement :** Se diagnostiquent par les courbes d’apprentissage.
- **Objectif :** Ajuster la complexité.
- **Exemple concret :** Un arbre sans limite (surapprentissage) ; une droite sur une relation en U (sous-apprentissage).
- **Comparaison :** Voir le tableau.

| Critère | Overfitting | Underfitting |
|---|---|---|
| Erreur d’entraînement | Faible | Élevée |
| Erreur de validation | Nettement plus élevée | Élevée |
| Remèdes | Données, régularisation, arrêt précoce, simplification | Modèle plus riche, variables, moins de régularisation |

#### Compromis biais-variance
- **Définition :** Décomposition de l’erreur quadratique attendue.
- **Principe de fonctionnement :** Le biais vient d’hypothèses trop fortes, la variance de la sensibilité à l’échantillon.
- **Objectif :** Comprendre la généralisation.
- **Caractéristiques :** La courbe classique en U peut être complétée par la « double descente » dans les modèles surparamétrés.
- **Exemple concret :** KNN avec $k=1$ : variance élevée.
- **Comparaison :** Le biais statistique diffère du biais social ou algorithmique.

**Formules mathématiques**

$$
\mathbb{E}\left[(y-\hat f(x))^2\right]=\underbrace{(\mathbb{E}\hat f(x)-f(x))^2}_{\text{biais}^2}+\underbrace{\mathrm{Var}(\hat f(x))}_{\text{variance}}+\sigma^2
$$

*Variables :* $y=f(x)+\varepsilon$ ; $\sigma^2$ : bruit irréductible.

#### Régularisation
- **Définition :** Contrainte limitant la complexité.
- **Principe de fonctionnement :** Pénalité sur les poids, arrêt précoce, dropout, augmentation de données.
- **Objectif :** Réduire la variance.
- **Caractéristiques :** L1 (Lasso) annule des poids ; L2 (Ridge) les réduit ; Elastic Net combine.
- **Avantages et limites :** Meilleure généralisation ; un excès provoque un sous-apprentissage.
- **Exemple concret :** Ridge face à des variables colinéaires.
- **Comparaison :** Standardiser avant de pénaliser ; le biais n’est généralement pas pénalisé.

**Formules mathématiques**

$$
J(w)=\mathcal{L}(w)+\lambda_1\|w\|_1+\lambda_2\|w\|_2^2
$$

*Variables :* $\lambda_1$, $\lambda_2$ : intensités des pénalités.

#### Fuite de données (Data Leakage)
- **Définition :** Utilisation d’une information indisponible en conditions réelles de prédiction.
- **Principe de fonctionnement :** Cible déguisée, prétraitement sur tout le jeu, mélange du futur et du passé, doublons entre ensembles.
- **Objectif :** La détecter pour éviter des scores illusoires.
- **Caractéristiques :** Prévention : découper d’abord, pipelines, jointures « à date ».
- **Exemple concret :** Utiliser « date de clôture du compte » pour prédire la résiliation.
- **Comparaison :** La fuite donne un bon score hors ligne et un échec en production ; le surapprentissage se voit généralement dès la validation.

### Synthèse de la partie 3
- Commencer par une référence simple, puis comparer des ensembles.
- Bagging réduit la variance, boosting surtout le biais.
- Mise à l’échelle : essentielle pour KNN, SVM, K-Means, PCA et pénalisation.
- Prétraitement et sélection restent à l’intérieur des plis pour éviter les fuites.

---

## Partie 4 — Évaluation des modèles

### 4.1 Protocole

#### Jeux d’entraînement, de validation et de test
- **Définition :** Trois partitions aux rôles distincts.
- **Principe de fonctionnement :** Entraînement : apprendre les paramètres. Validation : choisir modèle et seuil. Test : estimer la performance finale.
- **Objectif :** Mesurer la généralisation sans optimisme.
- **Caractéristiques :** Découpage stratifié, groupé ou temporel selon les données.
- **Avantages et limites :** Simple ; instable sur petits échantillons.
- **Exemple concret :** 70/15/15, à adapter au volume.
- **Comparaison :** Le test consulté à répétition devient un jeu de validation.

### 4.2 Classification

#### Matrice de confusion (Confusion Matrix)
- **Définition :** Tableau croisant classes réelles et prédites.
- **Principe de fonctionnement :** Compter VP, FP, FN, VN à un seuil donné.
- **Objectif :** Analyser la nature des erreurs.
- **Caractéristiques :** Convention à préciser (lignes = réel).
- **Exemple concret :** Sur 1 000 cas : VP=40, FP=30, FN=10, VN=920.
- **Comparaison :** FP correspond à une erreur de type I, FN à une erreur de type II.

| Réel \ Prédit | Positif | Négatif |
|---|---|---|
| Positif | VP | FN |
| Négatif | FP | VN |

#### Exactitude (Accuracy)
- **Définition :** Proportion de prédictions correctes.
- **Principe de fonctionnement :** Diagonale divisée par le total.
- **Objectif :** Résumé global quand classes et coûts sont équilibrés.
- **Avantages et limites :** Intuitive ; trompeuse si les classes sont déséquilibrées.
- **Exemple concret :** Exemple ci-dessus : 96 %. Prédire toujours « négatif » donne déjà 95 %.
- **Comparaison :** L’« accuracy » (exactitude) n’est pas la « precision » (précision).

**Formules mathématiques**

$$
Acc=\frac{VP+VN}{VP+VN+FP+FN}
$$

*Variables :* VP, VN, FP, FN : cases de la matrice.

#### Précision et rappel (Precision, Recall)
- **Définition :** Précision : part des positifs prédits qui sont vrais. Rappel : part des positifs réels retrouvés.
- **Principe de fonctionnement :** Baisser le seuil augmente le rappel (ou le laisse égal) et diminue souvent la précision.
- **Objectif :** Arbitrer entre fausses alertes et oublis.
- **Exemple concret :** Exemple : précision 57,1 %, rappel 80 %. Dépistage : privilégier le rappel ; blocage de courriels : la précision.

**Formules mathématiques**

$$
Precision=\frac{VP}{VP+FP} \qquad Recall=\frac{VP}{VP+FN}
$$

*Variables :* mêmes notations.

| Critère | Precision | Recall |
|---|---|---|
| Question | Mes alertes sont-elles justes ? | Ai-je tout trouvé ? |
| Erreur pénalisée | FP | FN |
| Dépend de la prévalence | Oui | Non, en théorie |

#### F1-score
- **Définition :** Moyenne harmonique de la précision et du rappel.
- **Principe de fonctionnement :** Pénalise le déséquilibre entre les deux.
- **Objectif :** Résumer la performance sur la classe positive.
- **Caractéristiques :** $F_\beta$ avec $\beta>1$ favorise le rappel ; agrégations macro (classes à poids égal), micro, pondérée.
- **Avantages et limites :** Utile en déséquilibre ; ignore les VN.
- **Exemple concret :** Exemple : $F1\approx 66{,}7\,\%$.
- **Comparaison :** Macro-F1 met en évidence les classes rares.

**Formules mathématiques**

$$
F_\beta=(1+\beta^2)\frac{P\cdot R}{\beta^2 P+R} \qquad F_1=\frac{2PR}{P+R}
$$

*Variables :* $P$ : précision ; $R$ : rappel.

#### Sensibilité et spécificité (Sensitivity, Specificity)
- **Définition :** Sensibilité = rappel ; spécificité = part des négatifs réels correctement identifiés.
- **Principe de fonctionnement :** Calculées séparément par classe réelle.
- **Objectif :** Évaluer des tests diagnostiques.
- **Exemple concret :** Exemple : spécificité $920/950\approx96{,}8\,\%$.
- **Comparaison :** La spécificité n’est pas la précision.

**Formules mathématiques**

$$
Se=\frac{VP}{VP+FN} \qquad Sp=\frac{VN}{VN+FP} \qquad FPR=1-Sp
$$

*Variables :* FPR : taux de faux positifs.

#### Courbe ROC et AUC
- **Définition :** La courbe ROC trace le taux de vrais positifs en fonction du FPR pour tous les seuils ; l’AUC est son aire.
- **Principe de fonctionnement :** Balayage du seuil.
- **Objectif :** Mesurer la capacité de classement.
- **Caractéristiques :** AUC 0,5 : hasard ; 1 : classement parfait.
- **Avantages et limites :** Indépendante du seuil et peu de la prévalence ; optimiste en apparence sur des positifs très rares, et muette sur la calibration.
- **Exemple concret :** AUC 0,85 : un positif pris au hasard est mieux classé qu’un négatif dans 85 % des cas.
- **Comparaison :** La courbe précision-rappel (PR-AUC) est plus informative en fort déséquilibre ; sa référence aléatoire vaut la prévalence.

**Formules mathématiques**

$$
AUC=P(s^+>s^-)+\tfrac12 P(s^+=s^-)
$$

*Variables :* $s^+$, $s^-$ : scores d’un positif et d’un négatif tirés au hasard.

#### Classes déséquilibrées
- **Définition :** Situation où une classe est beaucoup plus rare.
- **Principe de fonctionnement :** Métriques adaptées, poids de classes, sous ou sur-échantillonnage (SMOTE), réglage du seuil.
- **Objectif :** Détecter la classe rare selon ses coûts.
- **Caractéristiques :** Rééchantillonner uniquement l’entraînement.
- **Avantages et limites :** Le rééchantillonnage peut aider le rappel mais dégrade la calibration.
- **Exemple concret :** Fraude à 0,1 %.
- **Comparaison :** Changer le seuil modifie la décision, non le modèle.

**Formules mathématiques**

$$
t^*=\frac{C_{FP}}{C_{FP}+C_{FN}} \qquad MCC=\frac{VP\cdot VN-FP\cdot FN}{\sqrt{(VP+FP)(VP+FN)(VN+FP)(VN+FN)}}
$$

*Variables :* $t^*$ : seuil optimal si les probabilités sont calibrées et les bonnes décisions de coût nul ; $C$ : coûts ; MCC : corrélation de Matthews.

#### Calibration et perte logarithmique
- **Définition :** Un modèle est calibré si les probabilités annoncées correspondent aux fréquences observées.
- **Principe de fonctionnement :** Diagramme de fiabilité ; correction de Platt ou régression isotonique.
- **Objectif :** Fonder des décisions sur les probabilités.
- **Exemple concret :** Parmi les cas notés 0,7, environ 70 % sont positifs.
- **Comparaison :** Une bonne AUC n’implique pas une bonne calibration.

**Formules mathématiques**

$$
Brier=\frac1n\sum_i(\hat p_i-y_i)^2
$$

*Variables :* $\hat p_i$ : probabilité prédite ; $y_i\in\{0,1\}$.

### 4.3 Régression et sélection

#### MAE, MSE et RMSE
- **Définition :** Erreurs moyennes absolue, quadratique et racine quadratique.
- **Principe de fonctionnement :** Agréger les résidus.
- **Objectif :** Quantifier l’erreur de régression.
- **Caractéristiques :** MAE et RMSE dans l’unité de la cible ; MSE dans son carré.
- **Avantages et limites :** MAE robuste ; MSE/RMSE pénalisent fortement les grandes erreurs.
- **Exemple concret :** Erreurs 1, 1, 10 : MAE = 4 ; RMSE ≈ 5,83.
- **Comparaison :** Minimiser la MSE vise la moyenne conditionnelle, la MAE la médiane.

**Formules mathématiques**

$$
MAE=\frac1n\sum|y_i-\hat y_i| \qquad MSE=\frac1n\sum(y_i-\hat y_i)^2 \qquad RMSE=\sqrt{MSE}
$$

*Variables :* $y_i$ : réel ; $\hat y_i$ : prédit.

#### Coefficient de détermination (R²)
- **Définition :** Réduction relative de l’erreur quadratique par rapport à la prédiction par la moyenne.
- **Principe de fonctionnement :** Comparer somme des carrés résiduelle et totale.
- **Objectif :** Juger l’ajustement.
- **Caractéristiques :** Peut être négatif, notamment sur test.
- **Avantages et limites :** Sans unité ; ne prouve ni causalité ni bonne spécification, et ne diminue pas par ajout de variables en MCO sur l’entraînement.
- **Exemple concret :** $R^2=0{,}8$ : erreur quadratique réduite de 80 %.
- **Comparaison :** Le $R^2$ ajusté pénalise le nombre de variables.

**Formules mathématiques**

$$
R^2=1-\frac{\sum(y_i-\hat y_i)^2}{\sum(y_i-\bar y)^2} \qquad R^2_{adj}=1-(1-R^2)\frac{n-1}{n-p-1}
$$

*Variables :* $\bar y$ : moyenne ; $p$ : nombre de prédicteurs hors constante.

#### Comparaison et sélection des modèles
- **Définition :** Choix d’un modèle selon performance et contraintes.
- **Principe de fonctionnement :** Mêmes plis, même métrique, comparaison à une référence, incertitude.
- **Objectif :** Retenir le modèle le plus utile.
- **Caractéristiques :** Latence, coût, interprétabilité, équité, maintenance ; AIC et BIC pour des modèles à vraisemblance.
- **Exemple concret :** Préférer une logistique à un boosting pour un gain d’AUC négligeable et une exigence d’explication.
- **Comparaison :** Test de McNemar pour deux classifieurs sur les mêmes cas ; les scores de plis ne sont pas indépendants.

**Formules mathématiques**

$$
AIC=2k-2\ln\hat L \qquad BIC=k\ln n-2\ln\hat L
$$

*Variables :* $k$ : nombre de paramètres ; $\hat L$ : vraisemblance maximisée. Plus petit est meilleur.

### Synthèse de la partie 4
- Choisir la métrique d’après le coût des erreurs, avant d’entraîner.
- En déséquilibre : précision, rappel, PR-AUC, plutôt que l’accuracy.
- Classement (AUC), calibration et décision (seuil) sont trois questions différentes.
- Le test ne sert qu’à l’évaluation finale.

---

## Partie 5 — Deep Learning

### 5.1 Fondations

#### Neurone artificiel et Perceptron
- **Définition :** Le neurone calcule une somme pondérée suivie d’une activation ; le perceptron est un classifieur linéaire à seuil.
- **Principe de fonctionnement :** Le perceptron corrige ses poids lorsqu’il se trompe.
- **Objectif :** Brique élémentaire des réseaux.
- **Caractéristiques :** Converge si les données sont linéairement séparables.
- **Avantages et limites :** Simple ; incapable de résoudre XOR avec une seule couche.
- **Exemple concret :** Décider OU logique.
- **Comparaison :** La régression logistique est un neurone sigmoïde entraîné par entropie croisée.

**Formules mathématiques**

$$
a=\phi(w^\top x+b) \qquad w\leftarrow w+\eta\,(y-\hat y)\,x
$$

*Variables :* $\phi$ : activation ; $\eta$ : taux d’apprentissage ; règle du perceptron avec $y,\hat y\in\{0,1\}$.

#### Réseaux de neurones artificiels (ANN, MLP)
- **Définition :** Composition de couches de neurones.
- **Principe de fonctionnement :** Entrée, couches cachées, sortie.
- **Objectif :** Approcher des fonctions complexes et apprendre des représentations.
- **Caractéristiques :** Le théorème d’approximation universelle garantit une capacité d’expression, pas la réussite de l’apprentissage.
- **Avantages et limites :** Puissant ; gourmand en données et calcul, peu interprétable.
- **Exemple concret :** Reconnaître des chiffres manuscrits.
- **Comparaison :** « Deep » désigne plusieurs couches cachées.

**Formules mathématiques**

$$
h^{(l)}=\phi\left(W^{(l)}h^{(l-1)}+b^{(l)}\right)
$$

*Variables :* $h^{(0)}=x$ ; $W^{(l)}$, $b^{(l)}$ : paramètres de la couche $l$.

#### Fonctions d’activation
- **Définition :** Fonctions introduisant la non-linéarité.
- **Principe de fonctionnement :** Appliquées aux sorties des couches.
- **Objectif :** Permettre des relations complexes et adapter la sortie à la tâche.
- **Caractéristiques :** Sigmoïde et tanh saturent ; ReLU peut produire des neurones « morts ».
- **Exemple concret :** Softmax pour trois classes exclusives ; sigmoïdes indépendantes en multi-étiquettes.
- **Comparaison :** GELU et SwiGLU sont courantes dans les Transformers.

| Fonction | Formule | Sortie | Usage |
|---|---|---|---|
| Sigmoïde | $1/(1+e^{-z})$ | $(0,1)$ | Sortie binaire |
| Tanh | $(e^z-e^{-z})/(e^z+e^{-z})$ | $(-1,1)$ | RNN |
| ReLU | $\max(0,z)$ | $[0,\infty)$ | Couches cachées |
| Leaky ReLU | $\max(\alpha z,z)$, $0<\alpha<1$ | $\mathbb{R}$ | Éviter les neurones morts |
| GELU | $z\,\Phi(z)$ | $\mathbb{R}$ | Transformers |
| Softmax | $e^{z_i}/\sum_j e^{z_j}$ | Somme 1 | Multiclasse |

#### Propagation avant et rétropropagation (Forward Propagation, Backpropagation)
- **Définition :** La propagation avant calcule la sortie et la perte ; la rétropropagation calcule les gradients.
- **Principe de fonctionnement :** Règle de dérivation en chaîne, de la sortie vers l’entrée.
- **Objectif :** Fournir les gradients à l’optimiseur.
- **Caractéristiques :** Différentiation automatique ; gradients évanescents ou explosifs.
- **Avantages et limites :** Efficace ; mémorise les activations.
- **Exemple concret :** Calcul de l’effet d’un poids de la première couche sur la perte.
- **Comparaison :** La rétropropagation calcule les gradients, l’optimiseur met à jour les poids.

**Formules mathématiques**

$$
\delta^{(L)}=\nabla_a\mathcal{L}\odot\phi'(z^{(L)}) \qquad \delta^{(l)}=(W^{(l+1)\top}\delta^{(l+1)})\odot\phi'(z^{(l)}) \qquad \frac{\partial\mathcal{L}}{\partial W^{(l)}}=\delta^{(l)}a^{(l-1)\top}
$$

*Variables :* $z^{(l)}$ : préactivation ; $a^{(l)}$ : activation ; $\delta^{(l)}$ : erreur ; $\odot$ : produit terme à terme (activations élémentaires).

#### Fonctions de perte (Loss Functions)
- **Définition :** Mesure différentiable de l’écart entre prédiction et cible.
- **Principe de fonctionnement :** Choisie selon la tâche et le modèle de bruit.
- **Objectif :** Définir ce que l’on optimise.
- **Caractéristiques :** MSE, MAE, Huber (régression) ; entropie croisée, focale (classification) ; triplet, contrastive (représentations).
- **Exemple concret :** Entropie croisée pour la classification d’images.
- **Comparaison :** La perte guide l’optimisation ; la métrique juge l’utilité.

**Formules mathématiques**

$$
\mathcal{L}_{CE}=-\sum_{c}y_c\log\hat p_c \qquad \mathcal{L}_{Huber}=\begin{cases}\frac12 r^2 & |r|\le\delta\\ \delta(|r|-\frac12\delta) & \text{sinon}\end{cases}
$$

*Variables :* $y_c$ : indicatrice de classe ; $r=y-\hat y$ ; $\delta$ : seuil.

### 5.2 Optimisation et régularisation

#### Descente de gradient (Gradient Descent)
- **Définition :** Minimisation itérative dans la direction opposée au gradient.
- **Principe de fonctionnement :** Variantes par lot complet, stochastique (un exemple) ou mini-lot.
- **Objectif :** Apprendre les paramètres.
- **Caractéristiques :** Taux trop grand : divergence ; trop petit : lenteur. Planification (warm-up, décroissance cosinus), écrêtage du gradient.
- **Avantages et limites :** Passe à l’échelle ; aucune garantie de minimum global en non convexe.
- **Exemple concret :** Mini-lots de 64 images.
- **Comparaison :** Voir le tableau.

**Formules mathématiques**

$$
\theta_{t+1}=\theta_t-\eta\nabla_\theta\mathcal{L}(\theta_t) \qquad I_{epoch}=\lceil n/B\rceil
$$

*Variables :* $\eta$ : taux ; $B$ : taille de lot ; $I_{epoch}$ : itérations par époque.

| Notion | Définition | Exemple ($n=10\,000$, $B=100$) |
|---|---|---|
| Batch | Exemples traités ensemble | 100 exemples |
| Iteration | Traitement d’un batch ; une mise à jour sans accumulation | 100 par époque |
| Epoch | Passage sur tout le jeu | 10 époques = 1 000 itérations |

#### Optimiseurs : SGD, RMSprop, Adam
- **Définition :** Règles de mise à jour des poids.
- **Principe de fonctionnement :** SGD suit le gradient (avec momentum possible) ; RMSprop adapte le pas par la moyenne des carrés ; Adam combine les moments d’ordre 1 et 2.
- **Objectif :** Accélérer et stabiliser la convergence.
- **Caractéristiques :** AdamW découple la décroissance des poids ; il est très utilisé pour les Transformers.
- **Avantages et limites :** Adam converge vite avec peu de réglages ; SGD avec momentum généralise parfois mieux.
- **Exemple concret :** AdamW pour un affinage de BERT.
- **Comparaison :** La décroissance des poids et la pénalité L2 ne sont pas équivalentes avec Adam.

**Formules mathématiques**

$$
s_t=\rho s_{t-1}+(1-\rho)g_t^2 \quad \theta_{t+1}=\theta_t-\frac{\eta g_t}{\sqrt{s_t}+\epsilon}
$$

$$
m_t=\beta_1 m_{t-1}+(1-\beta_1)g_t,\quad v_t=\beta_2 v_{t-1}+(1-\beta_2)g_t^2,\quad \theta_{t+1}=\theta_t-\eta\frac{m_t/(1-\beta_1^t)}{\sqrt{v_t/(1-\beta_2^t)}+\epsilon}
$$

*Variables :* première formule : RMSprop ; seconde : Adam. $g_t$ : gradient ; $\beta_1,\beta_2,\rho$ : coefficients d’oubli ; $\epsilon$ : stabilité.

#### Normalisation par lot (Batch Normalization)
- **Définition :** Normalisation des activations à partir des statistiques du mini-lot.
- **Principe de fonctionnement :** Centrer, réduire, puis appliquer une échelle et un décalage appris.
- **Objectif :** Stabiliser et accélérer l’entraînement.
- **Caractéristiques :** En inférence, utilise des moyennes mobiles.
- **Avantages et limites :** Permet des taux plus élevés ; fragile avec de très petits lots.
- **Exemple concret :** Entre convolution et activation d’un CNN.
- **Comparaison :** La Layer Normalization (ou RMSNorm), indépendante du lot, est préférée dans les Transformers.

**Formules mathématiques**

$$
\hat x=\frac{x-\mu_B}{\sqrt{\sigma_B^2+\epsilon}},\qquad y=\gamma\hat x+\beta
$$

*Variables :* $\mu_B$, $\sigma_B^2$ : statistiques du lot ; $\gamma,\beta$ : appris.

#### Dropout
- **Définition :** Désactivation aléatoire d’activations à l’entraînement.
- **Principe de fonctionnement :** Dropout inversé : les activations conservées sont redimensionnées.
- **Objectif :** Réduire la co-adaptation et le surapprentissage.
- **Caractéristiques :** Inactif en inférence.
- **Avantages et limites :** Simple ; peut ralentir la convergence.
- **Exemple concret :** Taux de 0,5 dans une couche dense.
- **Comparaison :** L’arrêt précoce et l’augmentation de données sont des régularisations complémentaires.

**Formules mathématiques**

$$
\tilde a=\frac{m\odot a}{1-q},\quad m_i\sim\mathrm{Bernoulli}(1-q)
$$

*Variables :* $q$ : probabilité de désactivation.

### 5.3 Architectures

#### Réseaux convolutifs (CNN)
- **Définition :** Réseaux exploitant des filtres locaux à poids partagés.
- **Principe de fonctionnement :** Convolutions, activations, sous-échantillonnage, tête de prédiction.
- **Objectif :** Traiter des données en grille.
- **Caractéristiques :** Champ réceptif, équivariance à la translation ; connexions résiduelles (ResNet).
- **Avantages et limites :** Peu de paramètres ; contexte global moins direct.
- **Exemple concret :** Détecter des défauts industriels.
- **Comparaison :** Les Vision Transformers utilisent l’attention sur des patchs.

**Formules mathématiques**

$$
O=\left\lfloor\frac{W-K+2P}{S}\right\rfloor+1
$$

*Variables :* $O$, $W$ : tailles de sortie et d’entrée ; $K$ : noyau ; $P$ : remplissage ; $S$ : pas (dilatation 1).

#### Réseaux récurrents : RNN, LSTM, GRU
- **Définition :** Réseaux à état interne pour les séquences.
- **Principe de fonctionnement :** L’état est mis à jour pas à pas ; LSTM et GRU utilisent des portes.
- **Objectif :** Séries temporelles, signaux, texte.
- **Caractéristiques :** LSTM : état de cellule, portes d’oubli, d’entrée, de sortie. GRU : portes de mise à jour et de réinitialisation.
- **Avantages et limites :** Traitement incrémental ; peu parallélisable, dépendances longues difficiles.
- **Exemple concret :** Prévoir une consommation électrique.
- **Comparaison :** GRU est plus léger que LSTM ; les Transformers traitent les positions en parallèle à l’entraînement.

**Formules mathématiques**

$$
h_t=\tanh(W_hh_{t-1}+W_xx_t+b) \qquad c_t=f_t\odot c_{t-1}+i_t\odot\tilde c_t,\quad h_t=o_t\odot\tanh(c_t)
$$

*Variables :* $h_t$ : état caché ; $c_t$ : cellule ; $f_t,i_t,o_t$ : portes ; $\tilde c_t$ : candidat.

#### Autoencodeurs (Autoencoders)
- **Définition :** Réseaux apprenant à reconstruire leur entrée via une représentation latente.
- **Principe de fonctionnement :** Encodeur puis décodeur.
- **Objectif :** Compression, débruitage, détection d’anomalies.
- **Caractéristiques :** Variantes débruitante, parcimonieuse, variationnelle (VAE).
- **Avantages et limites :** Non linéaire ; peut apprendre une copie triviale ou bien reconstruire les anomalies.
- **Exemple concret :** Erreur de reconstruction élevée sur une machine défaillante.
- **Comparaison :** Un autoencodeur linéaire avec MSE retrouve le sous-espace de la PCA.

**Formules mathématiques**

$$
\mathcal{L}=\|x-g(f(x))\|^2 \qquad \mathcal{L}_{VAE}=-\mathbb{E}_{q(z\mid x)}[\log p(x\mid z)]+D_{KL}(q(z\mid x)\,\|\,p(z))
$$

*Variables :* $f$ : encodeur ; $g$ : décodeur ; $z$ : latent ; $D_{KL}$ : divergence de Kullback-Leibler.

#### Apprentissage par transfert (Transfer Learning)
- **Définition :** Réutilisation de connaissances apprises sur une autre tâche.
- **Principe de fonctionnement :** Geler un modèle préentraîné et ajouter une tête, ou affiner tout ou partie.
- **Objectif :** Réduire données et coûts.
- **Caractéristiques :** Dépend de la proximité des domaines.
- **Avantages et limites :** Très efficace ; risque de transfert négatif et de biais hérités.
- **Exemple concret :** Adapter un ResNet à des images médicales.
- **Comparaison :** Le fine-tuning est une forme de transfert qui modifie des poids.

### Synthèse de la partie 5
- Propagation avant, perte, rétropropagation, mise à jour : la boucle fondamentale.
- Choisir activation de sortie et perte ensemble.
- CNN pour la localité, réseaux récurrents pour l’état séquentiel, Transformers pour l’attention.
- Dropout et BatchNorm se comportent différemment à l’entraînement et en inférence.

---

## Partie 6 — NLP et Large Language Models

### 6.1 Représentation du texte

#### Prétraitement du texte
- **Définition :** Préparation d’un texte pour l’analyse (NLP : Natural Language Processing).
- **Principe de fonctionnement :** Nettoyage, normalisation Unicode, casse, mots vides.
- **Objectif :** Réduire le bruit.
- **Caractéristiques :** Dépend de la tâche ; les Transformers requièrent leur propre tokenizer et peu de nettoyage.
- **Avantages et limites :** Allège le vocabulaire ; peut détruire du sens (négations).
- **Exemple concret :** Conserver « ne… pas » en analyse de sentiment.
- **Comparaison :** Le français et l’arabe (dont la darija) exigent des outils adaptés.

#### Tokenisation (Tokenization)
- **Définition :** Découpage d’un texte en unités (tokens).
- **Principe de fonctionnement :** Mots, caractères ou sous-mots (BPE, WordPiece, Unigram).
- **Objectif :** Produire les entrées du modèle.
- **Caractéristiques :** Vocabulaire et tokens spéciaux.
- **Avantages et limites :** Les sous-mots gèrent les mots rares ; le découpage peut pénaliser certaines langues.
- **Exemple concret :** Un mot long découpé en plusieurs fragments.
- **Comparaison :** Un token n’est pas nécessairement un mot.

#### Racinisation et lemmatisation (Stemming, Lemmatization)
- **Définition :** Réduction d’une forme à sa racine approximative ou à son lemme.
- **Principe de fonctionnement :** Règles de troncature contre analyse morphologique et lexique.
- **Objectif :** Regrouper les variantes.
- **Caractéristiques :** La lemmatisation dépend souvent de la catégorie grammaticale.
- **Avantages et limites :** La racinisation est rapide mais grossière ; la lemmatisation précise mais plus coûteuse.
- **Exemple concret :** « mangeaient » → racine « mang », lemme « manger ».
- **Comparaison :** Le lemme est un mot du dictionnaire, la racine pas forcément.

#### Sac de mots et TF-IDF (Bag of Words)
- **Définition :** Vecteurs de comptage, éventuellement pondérés par la rareté.
- **Principe de fonctionnement :** Une dimension par terme ; l’ordre est ignoré.
- **Objectif :** Classification et recherche.
- **Caractéristiques :** Vecteurs creux ; les n-grammes gardent un peu d’ordre.
- **Avantages et limites :** Interprétable et solide en référence ; ignore la synonymie.
- **Exemple concret :** Classer des tickets de support.
- **Comparaison :** BM25 améliore la recherche par saturation de la fréquence et correction de longueur.

**Formules mathématiques**

$$
\text{tf-idf}(t,d)=tf(t,d)\times\log\frac{N}{df(t)}
$$

*Variables :* $tf$ : fréquence dans $d$ ; $N$ : nombre de documents ; $df$ : documents contenant $t$ (des variantes lissées existent).

#### Plongements lexicaux (Word Embeddings), Word2Vec et GloVe
- **Définition :** Vecteurs denses représentant des mots.
- **Principe de fonctionnement :** Word2Vec prédit le contexte (Skip-gram) ou le mot (CBOW) ; GloVe factorise les cooccurrences globales.
- **Objectif :** Encoder des similarités.
- **Caractéristiques :** Vecteurs statiques ; FastText ajoute les sous-mots.
- **Avantages et limites :** Compacts ; un seul vecteur par mot et biais appris.
- **Exemple concret :** « médecin » proche d’« hôpital ».
- **Comparaison :** Les embeddings contextuels (BERT) changent selon la phrase.

**Formules mathématiques**

$$
J_{NS}=\log\sigma(u_o^\top v_c)+\sum_{i=1}^{k}\mathbb{E}\left[\log\sigma(-u_i^\top v_c)\right]
$$

$$
J_{GloVe}=\sum_{i,j}f(X_{ij})(w_i^\top\tilde w_j+b_i+\tilde b_j-\log X_{ij})^2
$$

*Variables :* objectif Skip-gram avec échantillonnage négatif (à maximiser) et perte GloVe ; $v_c$ : mot central ; $u_o$ : contexte ; $k$ : négatifs ; $X_{ij}$ : cooccurrences.

### 6.2 Transformers et LLM

#### Attention et auto-attention (Self-Attention)
- **Définition :** Mécanisme pondérant des informations selon leur pertinence.
- **Principe de fonctionnement :** Requêtes, clés, valeurs ; en auto-attention toutes viennent de la même séquence.
- **Objectif :** Modéliser des dépendances à longue distance.
- **Caractéristiques :** Multi-têtes ; masque causal ; attention croisée entre deux séquences.
- **Avantages et limites :** Parallélisable ; coût quadratique avec la longueur.
- **Exemple concret :** Relier un pronom à son antécédent.
- **Comparaison :** Les poids d’attention ne constituent pas à eux seuls une explication fiable.

**Formules mathématiques**

$$
\mathrm{Attention}(Q,K,V)=\mathrm{softmax}\left(\frac{QK^\top}{\sqrt{d_k}}\right)V
$$

*Variables :* $Q,K,V$ : matrices ; $d_k$ : dimension des clés.

#### Transformers
- **Définition :** Architecture fondée sur l’attention et des réseaux feed-forward.
- **Principe de fonctionnement :** Blocs avec connexions résiduelles, normalisation, information de position.
- **Objectif :** Traiter texte, images, audio.
- **Caractéristiques :** Encodeur, décodeur ou les deux ; cache clé-valeur en génération.
- **Avantages et limites :** Passe à l’échelle ; coûteux en mémoire et données.
- **Exemple concret :** Traduction (encodeur-décodeur).
- **Comparaison :** Variantes MoE (mélange d’experts) : seule une partie des paramètres est activée.

**Formules mathématiques**

$$
PE_{(pos,2i)}=\sin\left(pos/10000^{2i/d}\right),\quad PE_{(pos,2i+1)}=\cos\left(pos/10000^{2i/d}\right)
$$

*Variables :* encodage positionnel d’origine ; $pos$ : position ; $i$ : indice ; $d$ : dimension. RoPE est une alternative courante.

#### BERT et GPT
- **Définition :** Deux familles de Transformers préentraînés.
- **Principe de fonctionnement :** BERT : encodeur bidirectionnel, mots masqués. GPT : décodeur causal, token suivant.
- **Objectif :** BERT : compréhension ; GPT : génération.
- **Caractéristiques :** Voir le tableau.
- **Exemple concret :** BERT pour extraire des entités ; GPT pour rédiger.
- **Comparaison :** La frontière d’usage s’est estompée, l’architecture reste distincte.

| Critère | BERT | GPT |
|---|---|---|
| Contexte | Bidirectionnel | Gauche (causal) |
| Objectif de préentraînement | Modélisation masquée | Modélisation causale |
| Usage typique | Classification, extraction, embeddings | Génération, dialogue |

#### Grands modèles de langage (LLM)
- **Définition :** Modèles de langage de très grande taille préentraînés sur de vastes corpus.
- **Principe de fonctionnement :** Préentraînement, puis affinage par instructions et alignement (RLHF, DPO). Génération token par token.
- **Objectif :** Modèle généraliste pour de multiples tâches.
- **Caractéristiques :** Fenêtre de contexte ; température, top-k, top-p ; modèles de raisonnement entraînés à produire des étapes intermédiaires.
- **Avantages et limites :** Polyvalents ; hallucinations, biais, coût, connaissances datées, injection d’instructions.
- **Exemple concret :** Assistant de synthèse de contrats avec relecture humaine.
- **Comparaison :** Modèle à poids ouverts et logiciel open source ne sont pas synonymes.

**Formules mathématiques**

$$
P(x_{1:T})=\prod_{t=1}^{T}P(x_t\mid x_{<t}) \qquad p_i=\frac{e^{z_i/\tau}}{\sum_j e^{z_j/\tau}}
$$

*Variables :* $x_t$ : token ; $z_i$ : logit ; $\tau>0$ : température.

#### Ajustement fin (Fine-tuning)
- **Définition :** Poursuite de l’entraînement d’un modèle préentraîné sur des données ciblées.
- **Principe de fonctionnement :** Mise à jour complète ou partielle avec un faible taux d’apprentissage.
- **Objectif :** Spécialiser le comportement, le style, le format ou la tâche.
- **Caractéristiques :** Exige des données de qualité et une évaluation de référence.
- **Avantages et limites :** Performances spécialisées ; coût, oubli catastrophique, surapprentissage.
- **Exemple concret :** Classifier des réclamations selon une nomenclature interne.
- **Comparaison :** Voir le tableau Fine-tuning et RAG.

#### LoRA et QLoRA
- **Définition :** LoRA entraîne une correction de faible rang ; QLoRA l’applique à un modèle de base quantifié en 4 bits.
- **Principe de fonctionnement :** Les poids initiaux sont gelés ; seuls les adaptateurs sont appris.
- **Objectif :** Réduire la mémoire et le coût d’affinage.
- **Caractéristiques :** QLoRA : quantification NF4, double quantification.
- **Avantages et limites :** Adaptateurs légers ; qualité dépendante du rang et de la tâche, QLoRA parfois plus lent.
- **Exemple concret :** Plusieurs adaptateurs métier sur un même modèle de base.
- **Comparaison :** LoRA est une méthode de PEFT (Parameter-Efficient Fine-Tuning).

**Formules mathématiques**

$$
W'=W+\frac{\alpha}{r}BA
$$

*Variables :* $W\in\mathbb{R}^{d\times k}$ gelée ; $B\in\mathbb{R}^{d\times r}$, $A\in\mathbb{R}^{r\times k}$ apprises ; $r$ : rang ; $\alpha$ : facteur d’échelle.

#### Génération augmentée par récupération (RAG)
- **Définition :** Génération appuyée sur des passages retrouvés dans une base de connaissances.
- **Principe de fonctionnement :** Indexer (découper, vectoriser) ; retrouver (recherche dense, BM25 ou hybride) ; reclasser ; générer avec le contexte et citer.
- **Objectif :** Apporter des connaissances privées ou récentes.
- **Caractéristiques :** Découpage (chunking), métadonnées, contrôle d’accès.
- **Avantages et limites :** Mise à jour sans réentraînement et traçabilité ; dépend de la récupération et n’élimine pas les hallucinations.
- **Exemple concret :** Assistant sur les procédures internes.
- **Comparaison :** Voir le tableau.

| Critère | Fine-tuning | RAG |
|---|---|---|
| Modifie | Les poids | Le contexte |
| Idéal pour | Comportement, format, tâche | Faits changeants, documents |
| Mise à jour | Réentraînement | Réindexation |
| Traçabilité | Faible | Sources citables |
| Combinaison | Possible | Possible |

#### Embeddings et recherche de similarité (Similarity Search)
- **Définition :** Recherche des vecteurs les plus proches d’une requête.
- **Principe de fonctionnement :** Encoder, puis comparer par cosinus, produit scalaire ou distance L2.
- **Objectif :** Recherche sémantique, recommandation, déduplication.
- **Caractéristiques :** Même modèle d’embedding pour requêtes et documents ; recherche exacte ou approchée (ANN, à ne pas confondre avec les réseaux de neurones).
- **Avantages et limites :** Retrouve des paraphrases ; rate parfois des identifiants exacts.
- **Exemple concret :** « mot de passe perdu » retrouve « réinitialiser ses accès ».
- **Comparaison :** La recherche lexicale compare les termes, la recherche dense le sens appris.

**Formules mathématiques**

$$
\cos(a,b)=\frac{a^\top b}{\|a\|\,\|b\|}
$$

*Variables :* $a$, $b$ : vecteurs non nuls.

#### Bases de données vectorielles (Vector Databases)
- **Définition :** Systèmes stockant et indexant des vecteurs avec métadonnées.
- **Principe de fonctionnement :** Index HNSW, IVF ; quantification produit (PQ).
- **Objectif :** Recherche rapide à grande échelle.
- **Caractéristiques :** Compromis rappel, latence, mémoire ; filtrage et mises à jour.
- **Avantages et limites :** Performante ; infrastructure supplémentaire.
- **Exemple concret :** pgvector, Qdrant, Milvus.
- **Comparaison :** FAISS est une bibliothèque d’indexation, pas une base complète.

#### Ingénierie des instructions (Prompt Engineering)
- **Définition :** Conception des entrées pour orienter un modèle.
- **Principe de fonctionnement :** Contexte, consigne, contraintes, exemples, format de sortie ; ingénierie du contexte (choix de ce qui entre dans la fenêtre).
- **Objectif :** Améliorer la fiabilité sans modifier les poids.
- **Caractéristiques :** Zero-shot, few-shot, chaînage ; versionnement et tests.
- **Avantages et limites :** Rapide ; sensible au modèle et sans garantie.
- **Exemple concret :** Exiger un JSON conforme à un schéma et le valider.
- **Comparaison :** Le prompt guide ; le fine-tuning modifie les paramètres.

### 6.3 Évaluation

#### Évaluation NLP et LLM
- **Définition :** Mesure de la qualité, de la sûreté et du coût.
- **Principe de fonctionnement :** Métriques automatiques, jeux de référence, juges humains ou LLM.
- **Objectif :** Comparer et détecter les régressions.
- **Caractéristiques :** Pour le RAG, évaluer séparément récupération (recall@k, MRR, nDCG) et génération (fidélité, pertinence).
- **Avantages et limites :** Les métriques sont reproductibles mais partielles ; le juge LLM est extensible mais biaisé et doit être calibré sur des humains.
- **Exemple concret :** Jeu d’or de 200 questions métier.
- **Comparaison :** Un benchmark public peut être contaminé et ne remplace pas une évaluation sur le cas d’usage.

**Formules mathématiques**

$$
PPL=\exp\left(-\frac1N\sum_{i=1}^N\log p(x_i\mid x_{<i})\right) \qquad MRR=\frac1{|Q|}\sum_{q\in Q}\frac1{rang_q}
$$

$$
BLEU=BP\cdot\exp\left(\sum_{n=1}^{N}w_n\log p_n\right) \qquad \text{ROUGE-N}_{rappel}=\frac{\text{n-grammes communs}}{\text{n-grammes de la référence}}
$$

*Variables :* $N$ : tokens (perplexité) ou ordre maximal (BLEU) ; $p_n$ : précision des n-grammes ; $w_n$ : poids ; $BP$ : pénalité de brièveté ; $rang_q$ : rang du premier résultat pertinent.

| Tâche | Métriques |
|---|---|
| Classification, NER | Précision, rappel, F1 |
| Traduction | BLEU, chrF, COMET |
| Résumé | ROUGE, fidélité |
| Modèle de langage | Perplexité (comparable à tokenisation égale) |
| Recherche | recall@k, MRR, nDCG |

### Synthèse de la partie 6
- Du sac de mots aux embeddings contextuels : la représentation gagne en sens.
- L’attention est le cœur du Transformer.
- RAG pour les connaissances, fine-tuning pour le comportement.
- Évaluer chaque composant et conserver un jeu de tests métier.

---

## Partie 7 — Data Engineering et Big Data

### 7.1 Fondements

#### Concepts fondamentaux du Data Engineering
- **Définition :** Conception et exploitation des systèmes qui collectent, stockent et servent les données.
- **Principe de fonctionnement :** Ingestion, stockage, transformation, service.
- **Objectif :** Fournir des données fiables aux analystes et aux modèles.
- **Caractéristiques :** Idempotence, partitionnement, évolution de schéma, observabilité, contrats de données.
- **Exemple concret :** Alimenter chaque nuit les tables de reporting.
- **Comparaison :** Le Data Engineer construit la plateforme ; le Data Scientist exploite les données pour modéliser.

#### Architecture Big Data
- **Définition :** Architecture traitant des données dont le volume, la vélocité ou la variété dépassent les outils classiques.
- **Principe de fonctionnement :** Stockage distribué, calcul parallèle, ingestion, couches de service.
- **Objectif :** Passer à l’échelle horizontalement.
- **Caractéristiques :** Les « V » : volume, vélocité, variété, véracité, valeur. Lambda (voies batch et temps réel) ; Kappa (tout en flux).
- **Avantages et limites :** Extensible ; complexe et coûteuse.
- **Exemple concret :** Analyse de journaux de millions d’appareils.
- **Comparaison :** Lambda duplique la logique, Kappa repose sur le rejeu du flux.

#### Calcul distribué (Distributed Computing)
- **Définition :** Exécution d’un calcul sur plusieurs machines coordonnées.
- **Principe de fonctionnement :** Partitionner, calculer localement, échanger, agréger.
- **Objectif :** Capacité et tolérance aux pannes.
- **Caractéristiques :** Partitionnement, réplication, shuffle, déséquilibre (data skew). Théorème CAP : lors d’une partition réseau, arbitrer entre cohérence et disponibilité.
- **Avantages et limites :** Passage à l’échelle ; coût réseau et accélération limitée par la part séquentielle.
- **Exemple concret :** Agrégation de milliards de lignes.
- **Comparaison :** Mise à l’échelle verticale (machine plus grosse) ou horizontale (plus de machines).

**Formules mathématiques**

$$
S(N)=\frac{1}{(1-p)+p/N}
$$

*Variables :* loi d’Amdahl ; $p$ : fraction parallélisable ; $N$ : processeurs.

### 7.2 Frameworks

#### Hadoop et HDFS
- **Définition :** Écosystème distribué comprenant HDFS (stockage), YARN (ressources) et MapReduce (calcul).
- **Principe de fonctionnement :** Fichiers découpés en blocs (128 Mo par défaut) répliqués (3 par défaut) ; NameNode pour les métadonnées, DataNodes pour les blocs.
- **Objectif :** Stocker et traiter de grands volumes sur du matériel courant.
- **Caractéristiques :** Localité des données.
- **Avantages et limites :** Tolérant aux pannes ; inadapté aux nombreux petits fichiers et aux accès aléatoires fréquents.
- **Exemple concret :** Archive de logs sur un cluster.
- **Comparaison :** Le stockage objet cloud remplace souvent HDFS.

#### MapReduce
- **Définition :** Modèle de programmation parallèle par paires clé-valeur.
- **Principe de fonctionnement :** Map → shuffle et tri → Reduce.
- **Objectif :** Traitements massifs tolérants aux pannes.
- **Caractéristiques :** Écritures disque intermédiaires ; combiner optionnel.
- **Avantages et limites :** Robuste ; lent pour les traitements itératifs.
- **Exemple concret :** Compter les occurrences de mots.
- **Comparaison :** Spark conserve les données en mémoire quand c’est utile.

**Formules mathématiques**

$$
map:(k_1,v_1)\to list(k_2,v_2) \qquad reduce:(k_2,list(v_2))\to list(k_3,v_3)
$$

*Variables :* $k$ : clés ; $v$ : valeurs.

#### Apache Spark
- **Définition :** Moteur unifié de calcul distribué.
- **Principe de fonctionnement :** Un driver construit un graphe (DAG) exécuté par des executors ; évaluation paresseuse : transformations puis actions.
- **Objectif :** SQL, ETL, flux et ML.
- **Caractéristiques :** DataFrames, optimiseur Catalyst, exécution adaptative ; transformations étroites ou larges (shuffle).
- **Avantages et limites :** Rapide et polyvalent ; réglage mémoire et surcoût sur petits volumes.
- **Exemple concret :** Joindre des téraoctets de transactions.
- **Comparaison :** `repartition` redistribue avec shuffle ; `coalesce` réduit les partitions en l’évitant généralement.

### 7.3 Pipelines et flux

#### Pipelines de données (Data Pipelines)
- **Définition :** Chaîne automatisée d’étapes de traitement.
- **Principe de fonctionnement :** Sources → ingestion → transformations → contrôles → destination.
- **Objectif :** Livrer des données à temps.
- **Caractéristiques :** Reprises, rattrapage (backfill), surveillance, lignage.
- **Avantages et limites :** Reproductibles ; fragiles aux changements de schéma sans contrat.
- **Exemple concret :** CRM → entrepôt → tableau de bord.
- **Comparaison :** Le pipeline traite ; l’orchestrateur ordonne.

#### Traitement par lots et en flux (Batch, Stream Processing)
- **Définition :** Traitement d’ensembles bornés ou d’événements continus.
- **Principe de fonctionnement :** Planification périodique contre traitement au fil de l’eau avec fenêtres.
- **Objectif :** Adapter la latence au besoin.
- **Caractéristiques :** Temps d’événement et temps de traitement, watermarks, données tardives ; garanties au plus une fois, au moins une fois, exactement une fois (dans un périmètre défini).
- **Exemple concret :** Paie mensuelle (lots) ; détection de fraude (flux).

| Critère | Batch | Stream |
|---|---|---|
| Latence | Minutes à jours | Millisecondes à secondes |
| Complexité | Modérée | Plus élevée |
| Outils | Spark, SQL | Flink, Kafka Streams, Spark Structured Streaming |

#### Apache Kafka
- **Définition :** Plateforme distribuée de diffusion d’événements fondée sur un journal.
- **Principe de fonctionnement :** Producteurs écrivent dans des topics partitionnés ; des groupes de consommateurs lisent selon leurs offsets.
- **Objectif :** Découpler les systèmes en temps réel.
- **Caractéristiques :** Ordre garanti dans une partition seulement ; réplication ; rétention ; depuis Kafka 4.0, métadonnées gérées par KRaft, sans ZooKeeper.
- **Avantages et limites :** Débit élevé et rejeu ; exploitation exigeante.
- **Exemple concret :** Flux des paiements vers la détection de fraude.
- **Comparaison :** Contrairement à une file classique, la lecture ne supprime pas le message.

**Formules mathématiques**

$$
N_{actifs}\le N_{partitions}
$$

*Variables :* nombre de consommateurs actifs d’un groupe consommateur classique pour un topic.

#### Orchestration des données (Data Orchestration)
- **Définition :** Coordination des tâches, dépendances et reprises.
- **Principe de fonctionnement :** Déclenchement horaire, par événement ou par disponibilité de données.
- **Objectif :** Fiabiliser les enchaînements.
- **Caractéristiques :** Dépendances, alertes, historique.
- **Exemple concret :** Lancer l’entraînement après validation des données.
- **Comparaison :** Alternatives à Airflow : Dagster, Prefect.

#### Apache Airflow
- **Définition :** Orchestrateur de workflows définis en code.
- **Principe de fonctionnement :** Un DAG (graphe orienté acyclique) de tâches, lancé par un planificateur et exécuté par des workers.
- **Objectif :** Orchestrer des traitements par lots.
- **Caractéristiques :** Opérateurs, capteurs, XCom pour de petites métadonnées, nouvelles tentatives, backfill.
- **Avantages et limites :** Flexible et riche ; pas un moteur de traitement distribué ni de flux continu.
- **Exemple concret :** Extraire → tester → transformer → publier.
- **Comparaison :** Airflow déclenche Spark ; Spark calcule.

### 7.4 Formats

#### CSV, JSON, Parquet et Avro
- **Définition :** Formats d’échange et de stockage.
- **Principe de fonctionnement :** Texte tabulaire, texte hiérarchique, binaire colonnaire, binaire orienté lignes avec schéma.
- **Objectif :** Choisir selon lecture, écriture et interopérabilité.
- **Caractéristiques :** Compression et partitionnement.
- **Exemple concret :** Événements Avro dans Kafka, puis Parquet dans le lac.
- **Comparaison :** Parquet excelle en lecture analytique de quelques colonnes ; Avro en écriture et évolution de schéma.

| Format | Organisation | Schéma | Lisible | Usage |
|---|---|---|---|---|
| CSV | Lignes | Aucun | Oui | Échange simple |
| JSON | Hiérarchie | Flexible | Oui | API, logs |
| Parquet | Colonnes | Intégré | Non | Analytique |
| Avro | Lignes | Intégré | Non | Streaming |

### Synthèse de la partie 7
- Le shuffle et le déséquilibre des partitions sont des goulots classiques.
- Batch ou stream se décide par la latence réellement nécessaire.
- Kafka transporte, Spark ou Flink calculent, Airflow orchestre.
- Parquet pour l’analyse, Avro pour les événements.

---

## Partie 8 — MLOps et déploiement

### 8.1 Cycle et service

#### Cycle de vie d’un modèle en production (MLOps)
- **Définition :** Pratiques unissant ML, ingénierie logicielle et exploitation.
- **Principe de fonctionnement :** Données → entraînement → validation → enregistrement → déploiement → surveillance → réentraînement.
- **Objectif :** Livrer des modèles fiables et maintenables.
- **Caractéristiques :** Versionner code, données, modèle, environnement ; automatisation graduée.
- **Avantages et limites :** Réduit les incidents ; investissement d’outillage.
- **Exemple concret :** Modèle de crédit avec validation avant promotion.
- **Comparaison :** Le DevOps gère surtout le code ; le MLOps gère aussi données et dérives.

#### Entraînement et service (Model Training, Model Serving)
- **Définition :** L’entraînement produit le modèle ; le service fournit ses prédictions.
- **Principe de fonctionnement :** Service par lots, en ligne, en flux ou embarqué.
- **Objectif :** Mettre la prédiction à disposition.
- **Caractéristiques :** Latence, débit, coût ; écart entraînement-service (training-serving skew) limité par un feature store.
- **Exemple concret :** Score de churn chaque nuit ou score de fraude instantané.
- **Comparaison :** Stratégies de mise en production ci-dessous.

**Formules mathématiques**

$$
L = \lambda W
$$

*Variables :* loi de Little : $L$ : requêtes moyennes dans le système ; $\lambda$ : débit d’arrivée ; $W$ : temps moyen de séjour (régime stable).

| Stratégie | Principe |
|---|---|
| Shadow | Le nouveau modèle reçoit le trafic sans décider |
| Canary | Petite part du trafic, puis extension |
| Blue-green | Bascule entre deux environnements |
| Test A/B | Comparaison randomisée de l’effet métier |

#### API REST
- **Définition :** Interface HTTP organisée autour de ressources.
- **Principe de fonctionnement :** Requêtes GET, POST, PUT, DELETE ; échanges souvent en JSON.
- **Objectif :** Exposer un modèle aux applications.
- **Caractéristiques :** Sans état, codes de statut, validation, authentification, versionnement.
- **Avantages et limites :** Universelle ; surcoût face à gRPC pour des échanges intensifs.
- **Exemple concret :** `POST /v1/predictions` renvoie un score.
- **Comparaison :** PUT est idempotent, POST ne l’est pas par défaut.

#### Docker
- **Définition :** Plateforme de conteneurisation.
- **Principe de fonctionnement :** Un Dockerfile produit une image ; un conteneur en est une instance.
- **Objectif :** Exécuter de façon cohérente entre environnements.
- **Caractéristiques :** Couches, registre d’images, volumes ; partage du noyau de l’hôte.
- **Avantages et limites :** Portable et léger ; ne garantit pas à lui seul la reproductibilité (versions à fixer).
- **Exemple concret :** Image contenant modèle et API.
- **Comparaison :** La VM embarque son système invité ; Kubernetes orchestre les conteneurs.

### 8.2 Industrialisation

#### MLflow
- **Définition :** Plateforme open source de gestion du cycle ML et GenAI.
- **Principe de fonctionnement :** Journalise paramètres, métriques et artefacts ; empaquette et enregistre les modèles.
- **Objectif :** Tracer et comparer les expériences.
- **Caractéristiques :** Tracking, Models, Model Registry ; traçage et évaluation d’applications LLM.
- **Avantages et limites :** Indépendant des frameworks ; demande un serveur et une gouvernance.
- **Exemple concret :** Comparer vingt entraînements.
- **Comparaison :** Alternatives : Weights & Biases, services de suivi des plateformes cloud.

#### Registre de modèles (Model Registry)
- **Définition :** Catalogue versionné des modèles et métadonnées.
- **Principe de fonctionnement :** Versions, alias ou étiquettes (par exemple « champion », « challenger »), approbations.
- **Objectif :** Savoir quel modèle est en production et revenir en arrière.
- **Caractéristiques :** Lignage vers données et code. Dans MLflow, les alias remplacent les anciens « stages ».
- **Exemple concret :** Promouvoir la version 7 après tests.
- **Comparaison :** Le dépôt Git versionne le code ; le registre, les modèles.

#### Intégration et déploiement continus (CI/CD)
- **Définition :** Automatisation des tests et de la livraison.
- **Principe de fonctionnement :** CI : tester chaque changement ; CD : livrer (delivery) ou déployer automatiquement (deployment).
- **Objectif :** Livrer souvent et sûrement.
- **Caractéristiques :** Tests de code, de données et de modèle ; portes de qualité ; CT (Continuous Training).
- **Avantages et limites :** Moins d’erreurs manuelles ; tests ML plus difficiles à écrire.
- **Exemple concret :** Refus du déploiement si le rappel d’un sous-groupe baisse.
- **Comparaison :** Le réentraînement automatique ne doit pas impliquer une promotion automatique.

#### Surveillance des modèles (Model Monitoring)
- **Définition :** Suivi continu du service, des données et de la performance.
- **Principe de fonctionnement :** Journaux, métriques, seuils, alertes.
- **Objectif :** Détecter les dégradations.
- **Caractéristiques :** Latence, erreurs, qualité des entrées, distributions, métriques métier ; étiquettes souvent retardées.
- **Exemple concret :** Alerte si la part de valeurs manquantes triple.
- **Comparaison :** Surveiller l’infrastructure ne suffit pas à surveiller le modèle.

#### Dérives : Data Drift et Concept Drift
- **Définition :** Data drift : changement de la distribution des entrées. Concept drift : changement de la relation entre entrées et cible.
- **Principe de fonctionnement :** Tests (Kolmogorov-Smirnov, $\chi^2$), PSI, suivi de performance.
- **Objectif :** Déclencher analyse ou réentraînement.
- **Caractéristiques :** Dérive soudaine, progressive ou saisonnière ; le label shift modifie $P(Y)$.
- **Exemple concret :** Nouvelle clientèle plus jeune (données) ; nouvelles techniques de fraude (concept).
- **Comparaison :** Une dérive des entrées ne dégrade pas nécessairement la performance.

**Formules mathématiques**

$$
PSI=\sum_{i=1}^{K}(a_i-e_i)\ln\frac{a_i}{e_i}
$$

*Variables :* $a_i$, $e_i$ : proportions actuelle et de référence dans la classe $i$ (non nulles). Les seuils usuels 0,1 et 0,25 sont empiriques.

| Critère | Data Drift | Concept Drift |
|---|---|---|
| Ce qui change | $P(X)$ | $P(Y\mid X)$ |
| Étiquettes nécessaires | Non | Généralement oui |
| Réponse | Vérifier les sources, évaluer l’impact | Réétiqueter, réentraîner, revoir les variables |

#### Reproductibilité
- **Définition :** Capacité à retrouver un résultat avec les mêmes éléments.
- **Principe de fonctionnement :** Versions du code (Git), des données (DVC, formats de table), de l’environnement, des graines.
- **Objectif :** Auditer et déboguer.
- **Caractéristiques :** Le calcul GPU peut rester non déterministe.
- **Exemple concret :** Reconstituer le modèle d’une décision passée.
- **Comparaison :** Reproduire (mêmes données) diffère de répliquer (nouvelles données).

#### Cloud AI et plateformes ML
- **Définition :** Services gérés pour développer, entraîner et servir des modèles.
- **Principe de fonctionnement :** Calcul à la demande, pipelines, registres, API de modèles.
- **Objectif :** Accélérer l’industrialisation.
- **Caractéristiques :** Sécurité, localisation des données, coût.
- **Avantages et limites :** Élasticité ; dépendance au fournisseur.
- **Exemple concret :** Amazon SageMaker AI, Azure Machine Learning, Google Vertex AI (et leurs évolutions de nom), Databricks.
- **Comparaison :** IaaS fournit l’infrastructure ; PaaS la plateforme ; SaaS l’application.

### Synthèse de la partie 8
- Un modèle en production est un système vivant.
- Versionner code, données, modèle et environnement.
- Déployer progressivement et prévoir le retour arrière.
- Distinguer dérive des données et dérive de concept.

---

## Partie 9 — Business Intelligence et Data Visualization

### 9.1 Indicateurs et conception

#### KPI et indicateurs de performance
- **Définition :** Mesure liée à un objectif stratégique ou opérationnel (Key Performance Indicator).
- **Principe de fonctionnement :** Définition, formule, cible, fréquence, responsable.
- **Objectif :** Piloter.
- **Caractéristiques :** Critères SMART ; indicateurs avancés (leading) et retardés (lagging) ; métriques de garde-fou.
- **Avantages et limites :** Alignement ; risque d’optimiser l’indicateur au détriment du but (loi de Goodhart).
- **Exemple concret :** Taux de rétention mensuel.
- **Comparaison :** Tout KPI est une métrique, l’inverse est faux.

**Formules mathématiques**

$$
\text{Conversion}=\frac{N_{conv}}{N_{visiteurs}} \qquad \text{Croissance}=\frac{V_t-V_{t-1}}{V_{t-1}}
$$

*Variables :* $N_{conv}$ : convertis ; $V_t$ : valeur de la période $t$ ($V_{t-1}\neq0$).

#### Visualisation des données (Data Visualization)
- **Définition :** Encodage graphique de données.
- **Principe de fonctionnement :** Position, longueur, couleur, taille.
- **Objectif :** Comparer et révéler des motifs.
- **Caractéristiques :** La position et la longueur se lisent plus précisément que l’aire ou l’angle.
- **Avantages et limites :** Rapide à lire ; peut tromper (axe tronqué sur des barres, 3D, double axe).
- **Exemple concret :** Barres triées des ventes par région.
- **Comparaison :** Visualisation exploratoire (pour soi) ou explicative (pour un public).

#### Types de graphiques
- **Définition :** Formes visuelles adaptées à une question.
- **Principe de fonctionnement :** Choisir selon comparaison, évolution, distribution, relation ou composition.
- **Objectif :** Transmettre le message juste.
- **Caractéristiques :** Voir le tableau.
- **Exemple concret :** Nuage de points pour prix et surface.
- **Comparaison :** Histogramme : distribution d’une variable continue ; barres : comparaison de catégories.

| Question | Graphique | À éviter |
|---|---|---|
| Comparer | Barres | Camembert à nombreuses parts |
| Évolution | Courbe | Catégories non ordonnées reliées |
| Distribution | Histogramme, boîte, violon | Moyenne seule |
| Relation | Nuage de points | Double axe ambigu |
| Composition | Barres empilées, treemap | 3D |
| Matrice | Carte de chaleur | Palette non ordonnée |
| Flux | Sankey, entonnoir | Surcharge de liens |

#### Conception des tableaux de bord (Dashboards)
- **Définition :** Vue synthétique d’indicateurs orientée décision.
- **Principe de fonctionnement :** Public et décisions d’abord ; hiérarchie du général au détail.
- **Objectif :** Permettre d’agir rapidement.
- **Caractéristiques :** Contexte (cible, comparaison), cohérence, accessibilité (daltonisme), fraîcheur affichée.
- **Avantages et limites :** Vision partagée ; surcharge et abandon possibles.
- **Exemple concret :** Cinq KPI en haut, tendances au centre, détail filtrable en bas.
- **Comparaison :** Stratégique, tactique ou opérationnel ; dashboard (suivi) et rapport (analyse détaillée).

### 9.2 Outils

#### Power BI et Tableau
- **Définition :** Plateformes de BI et de visualisation.
- **Principe de fonctionnement :** Connexion, modélisation, calculs, publication.
- **Objectif :** Analyse en libre-service.
- **Caractéristiques :** Sécurité au niveau des lignes ; import ou requête directe.
- **Exemple concret :** Suivi commercial partagé.
- **Comparaison :** Voir le tableau.

| Critère | Power BI | Tableau |
|---|---|---|
| Écosystème | Microsoft | Salesforce |
| Langage de calcul | DAX | Champs calculés, expressions LOD |
| Préparation | Power Query | Tableau Prep |
| Force | Modèle sémantique, intégration | Exploration visuelle |

#### DAX et Power Query
- **Définition :** DAX : langage de calcul du modèle ; Power Query : préparation des données (langage M).
- **Principe de fonctionnement :** Power Query transforme au chargement ; les mesures DAX sont évaluées à la requête selon le contexte de filtre.
- **Objectif :** Préparer puis calculer.
- **Caractéristiques :** Colonne calculée (contexte de ligne, stockée) et mesure (contexte de filtre) ; `CALCULATE` modifie le contexte.
- **Exemple concret :** Marge en pourcentage.
- **Comparaison :** Transformer en amont dès que possible, calculer les agrégats en mesures.

**Formules mathématiques**

$$
\text{Marge\%}=\texttt{DIVIDE}(\textstyle\sum CA-\sum Cout,\;\sum CA)
$$

*Variables :* écriture schématique ; `DIVIDE` gère la division par zéro.

#### Storytelling avec les données
- **Définition :** Récit structuré reliant données, contexte et action.
- **Principe de fonctionnement :** Situation → problème → preuve → recommandation.
- **Objectif :** Convaincre et faire décider.
- **Caractéristiques :** Un message par graphique, titres affirmatifs, incertitude signalée.
- **Avantages et limites :** Mémorable ; risque de sélection biaisée des faits.
- **Exemple concret :** « La résiliation a doublé chez les nouveaux clients : revoir l’accueil. »
- **Comparaison :** L’exploration cherche, le storytelling communique.

### Synthèse de la partie 9
- Un KPI a une définition unique, une cible et un responsable.
- Le graphique découle de la question.
- Un bon dashboard sert une décision.
- Préparation avec Power Query, mesures avec DAX.

---

## Partie 10 — Intelligence artificielle et notions avancées

### 10.1 Paradigmes

#### IA symbolique et connexionniste
- **Définition :** La première manipule des connaissances explicites ; la seconde apprend des représentations par réseaux.
- **Principe de fonctionnement :** Règles, logique, recherche contre optimisation de poids.
- **Objectif :** Raisonner ou percevoir.
- **Caractéristiques :** L’approche neuro-symbolique les combine.
- **Exemple concret :** Système expert fiscal ; reconnaissance vocale.

| Critère | Symbolique | Connexionniste |
|---|---|---|
| Connaissance | Explicite | Distribuée dans les poids |
| Force | Traçabilité, contraintes | Perception, généralisation |
| Faiblesse | Fragilité, maintenance | Opacité, données |

#### IA faible et IA forte (Weak AI, Strong AI)
- **Définition :** IA spécialisée dans des tâches, contre hypothèse d’un système doté d’une compréhension véritable.
- **Principe de fonctionnement :** La distinction, issue de la philosophie (Searle), porte sur la nature de l’esprit artificiel.
- **Objectif :** Cadrer les débats.
- **Caractéristiques :** L’AGI (intelligence artificielle générale) désigne une capacité large ; elle n’a pas de définition consensuelle et ne coïncide pas exactement avec « IA forte ».
- **Exemple concret :** Un détecteur de tumeurs relève de l’IA étroite.
- **Comparaison :** La performance sur des tests ne prouve pas la conscience.

#### IA générative
- **Définition :** Modèles produisant de nouveaux contenus à partir d’une distribution apprise.
- **Principe de fonctionnement :** Transformers autorégressifs, diffusion, GAN, VAE.
- **Objectif :** Créer texte, image, audio, vidéo, code.
- **Caractéristiques :** Conditionnement, échantillonnage.
- **Avantages et limites :** Productivité ; hallucinations, deepfakes, droits et coûts.
- **Exemple concret :** Génération de données synthétiques.
- **Comparaison :** Discriminatif : $P(y\mid x)$ ; génératif : $P(x)$ ou $P(x\mid c)$.

**Formules mathématiques**

$$
x_t=\sqrt{\bar\alpha_t}\,x_0+\sqrt{1-\bar\alpha_t}\,\epsilon \qquad \min_G\max_D\;\mathbb{E}[\log D(x)]+\mathbb{E}[\log(1-D(G(z)))]
$$

*Variables :* bruitage d’un modèle de diffusion ($\epsilon$ gaussien, $\bar\alpha_t$ : planification) ; objectif d’un GAN ($G$ générateur, $D$ discriminateur).

### 10.2 Décision et interprétation

#### Apprentissage par renforcement (Reinforcement Learning)
- **Définition :** Un agent apprend à agir pour maximiser une récompense cumulée.
- **Principe de fonctionnement :** Processus de décision markovien : états, actions, transitions, récompenses, politique.
- **Objectif :** Décision séquentielle.
- **Caractéristiques :** Exploration-exploitation ; méthodes par valeur, par politique, acteur-critique.
- **Avantages et limites :** Apprend des stratégies ; coûteux en essais, récompense mal conçue exploitable.
- **Exemple concret :** Contrôle d’un robot.
- **Comparaison :** Le retour est une récompense, pas la bonne réponse ; un bandit n’a pas d’évolution d’état.

**Formules mathématiques**

$$
G_t=\sum_{k=0}^{\infty}\gamma^k r_{t+k+1} \qquad Q(s,a)\leftarrow Q(s,a)+\alpha\left[r+\gamma\max_{a'}Q(s',a')-Q(s,a)\right]
$$

*Variables :* $\gamma$ : actualisation ; $\alpha$ : taux ; $s'$ : état suivant (Q-learning).

#### IA explicable (XAI)
- **Définition :** Méthodes rendant les modèles ou leurs décisions compréhensibles.
- **Principe de fonctionnement :** Modèles interprétables ou explications a posteriori, locales ou globales.
- **Objectif :** Déboguer, auditer, justifier.
- **Caractéristiques :** Fidélité, stabilité, compréhensibilité ; dépendance partielle, importance par permutation, contrefactuels.
- **Avantages et limites :** Confiance mieux fondée ; explications parfois trompeuses.
- **Exemple concret :** Motifs d’un refus de crédit.
- **Comparaison :** Expliquer le modèle n’explique pas la causalité du monde.

#### SHAP et LIME
- **Définition :** SHAP attribue des contributions par valeurs de Shapley ; LIME ajuste localement un modèle simple.
- **Principe de fonctionnement :** SHAP moyenne les contributions marginales sur les coalitions ; LIME perturbe l’entrée et pondère par proximité.
- **Objectif :** Expliquer des prédictions.
- **Caractéristiques :** TreeSHAP est efficace pour les arbres ; les résultats dépendent de la référence et de la gestion des corrélations.
- **Exemple concret :** Le revenu contribue à +0,12 au score.
- **Comparaison :** SHAP a des propriétés d’additivité ; LIME est léger mais sensible à l’échantillonnage.

**Formules mathématiques**

$$
\phi_j=\sum_{S\subseteq F\setminus\{j\}}\frac{|S|!\,(|F|-|S|-1)!}{|F|!}\left[v(S\cup\{j\})-v(S)\right]
$$

$$
\xi(x)=\arg\min_{g\in G}\mathcal{L}(f,g,\pi_x)+\Omega(g)
$$

*Variables :* valeur de Shapley et objectif LIME ; $F$ : variables ; $v$ : valeur d’une coalition ; $f$ : modèle ; $g$ : substitut ; $\pi_x$ : voisinage ; $\Omega$ : complexité.

### 10.3 Responsabilité

#### Biais algorithmiques
- **Définition :** Erreurs ou traitements systématiquement défavorables à certains groupes.
- **Principe de fonctionnement :** Sources : données, étiquettes, variables proxy, conception, usage et boucles de rétroaction.
- **Objectif :** Détecter et réduire les discriminations.
- **Caractéristiques :** Plusieurs critères d’équité, généralement incompatibles entre eux quand les taux de base diffèrent.
- **Exemple concret :** Recrutement appris sur des embauches historiques biaisées.
- **Comparaison :** Retirer la variable sensible ne supprime pas ses proxys.

**Formules mathématiques**

$$
DP=P(\hat Y=1\mid A=a)-P(\hat Y=1\mid A=b) \qquad EO=TPR_a-TPR_b
$$

*Variables :* $A$ : groupe ; $DP$ : écart de parité démographique ; $EO$ : écart d’égalité des chances.

#### Éthique et réglementation de l’IA
- **Définition :** Principes et règles encadrant conception et usage.
- **Principe de fonctionnement :** Évaluation des risques, supervision humaine, documentation, recours.
- **Objectif :** Protéger droits et sécurité.
- **Caractéristiques :** Équité, transparence, vie privée, sûreté, responsabilité. L’AI Act de l’UE suit une approche par les risques : pratiques interdites, haut risque, obligations de transparence, modèles à usage général. Après le « Digital Omnibus » de juillet 2026, les obligations pour les systèmes à haut risque s’appliquent à partir du 2 décembre 2027 (annexe III) et du 2 août 2028 (produits de l’annexe I).
- **Avantages et limites :** Confiance ; coûts de conformité.
- **Exemple concret :** Fiche modèle (model card) décrivant limites et populations testées.
- **Comparaison :** Légal ne signifie pas automatiquement éthique.

### 10.4 Perception et agents

#### Vision par ordinateur (Computer Vision)
- **Définition :** Interprétation automatique d’images et de vidéos.
- **Principe de fonctionnement :** CNN, Vision Transformers.
- **Objectif :** Classification, détection, segmentation, OCR, suivi.
- **Caractéristiques :** Augmentation de données, préentraînement.
- **Avantages et limites :** Automatise l’inspection ; sensible à l’éclairage et au changement de domaine.
- **Exemple concret :** Contrôle qualité sur une ligne de production.
- **Comparaison :** Classification (image), détection (boîtes), segmentation (pixels).

**Formules mathématiques**

$$
IoU=\frac{|A\cap B|}{|A\cup B|} \qquad Dice=\frac{2|A\cap B|}{|A|+|B|}
$$

*Variables :* $A$ : région prédite ; $B$ : région réelle.

#### IA multimodale (Multimodal AI)
- **Définition :** Modèles traitant plusieurs modalités.
- **Principe de fonctionnement :** Encodeurs, espace commun ou fusion précoce, intermédiaire, tardive ; apprentissage contrastif (CLIP).
- **Objectif :** Relier texte, image, audio, vidéo.
- **Caractéristiques :** Alignement des modalités.
- **Avantages et limites :** Contexte riche ; données et évaluation plus complexes.
- **Exemple concret :** Interroger un document contenant des graphiques.
- **Comparaison :** Multimodal ne signifie pas nécessairement génératif.

**Formules mathématiques**

$$
\mathcal{L}_{i}=-\log\frac{e^{s(x_i,t_i)/\tau}}{\sum_j e^{s(x_i,t_j)/\tau}}
$$

*Variables :* perte contrastive dans le sens image → texte ; $s$ : similarité ; $\tau$ : température.

#### Agents intelligents et systèmes agentiques
- **Définition :** Un agent perçoit et agit vers un but ; un système agentique à LLM choisit des étapes et utilise des outils.
- **Principe de fonctionnement :** Boucle observer → raisonner → agir → vérifier, avec mémoire et conditions d’arrêt.
- **Objectif :** Accomplir des tâches à plusieurs étapes.
- **Caractéristiques :** Appel d’outils, protocoles tels que MCP, orchestration multi-agents.
- **Avantages et limites :** Autonomie utile ; erreurs cumulées, coût, injection d’instructions.
- **Exemple concret :** Agent qui interroge une base, analyse et propose un rapport à valider.
- **Comparaison :** Un workflow suit un chemin fixé ; un agent décide dynamiquement. Sécurité : moindre privilège, bac à sable, validation humaine des actions irréversibles.

### Synthèse de la partie 10
- L’IA dépasse le ML : règles, recherche, planification.
- Explication, équité et causalité sont des questions distinctes.
- Plus un système est autonome, plus les garde-fous comptent.
- Les règles juridiques évoluent : vérifier les textes en vigueur.

---

## Récapitulatif des comparaisons indispensables

| Paire | Différence essentielle | Fiche détaillée |
|---|---|---|
| Classification / Régression | Classe contre valeur numérique | Partie 3 |
| Supervisé / Non supervisé | Avec ou sans cible | Partie 3 |
| Bagging / Boosting | Parallèle et variance contre séquentiel et surtout biais | Partie 3 |
| Random Forest / Gradient Boosting | Arbres indépendants contre correctifs successifs | Partie 3 |
| Overfitting / Underfitting | Mémorise le bruit contre manque le signal | Partie 3 |
| Normalization / Standardization | $[0,1]$ contre moyenne 0 et écart-type 1 | Partie 1 |
| Feature Selection / Extraction | Sous-ensemble contre nouvelles variables | Partie 3 |
| Precision / Recall | Fiabilité des alertes contre couverture des positifs | Partie 4 |
| Correlation / Causation | Association contre effet d’une intervention | Partie 2 |
| PCA / Clustering | Réduire les colonnes contre grouper les lignes | Partie 3 |
| Batch / Epoch / Iteration | Lot, passage complet, pas de traitement d’un lot | Partie 5 |
| Fine-tuning / RAG | Modifier les poids contre fournir un contexte | Partie 6 |
| Data Lake / Data Warehouse | Brut et flexible contre structuré et gouverné pour l’analyse | Partie 1 |
| ETL / ELT | Transformer avant ou après chargement | Partie 1 |
| Data Drift / Concept Drift | $P(X)$ contre $P(Y\mid X)$ | Partie 8 |

## Questions d’entraînement pour entretiens et concours

1. Pourquoi une accuracy de 99 % peut-elle être sans valeur ? *(Déséquilibre : comparer à la classe majoritaire.)*
2. Pourquoi L1 produit-elle des zéros ? *(Géométrie anguleuse de la contrainte, non-dérivabilité en 0.)*
3. Pourquoi diviser par $\sqrt{d_k}$ dans l’attention ? *(Limiter la variance des produits scalaires et la saturation du softmax.)*
4. Score excellent hors ligne, mauvais en production : quelles causes ? *(Fuite, écart entraînement-service, dérive, évaluation non représentative.)*
5. Pourquoi ne pas sur-échantillonner avant le découpage ? *(Des copies ou voisins synthétiques contaminent la validation.)*
6. Que signifie $p=0{,}20$ ? *(Résultat peu incompatible avec $H_0$ ; ce n’est pas la preuve de $H_0$.)*
7. Quand préférer PR-AUC à ROC-AUC ? *(Positifs rares et intérêt centré sur eux.)*
8. Pourquoi Random Forest supporte-t-elle l’ajout d’arbres ? *(La moyenne se stabilise.)*

## Glossaire

| Terme | Définition courte |
|---|---|
| A/B Testing | Expérience randomisée comparant des variantes |
| ACID | Atomicité, cohérence, isolation, durabilité |
| Ablation | Retrait d’un composant pour mesurer son apport |
| Alignment | Adaptation du comportement d’un modèle aux attentes et règles |
| Ancrage (Grounding) | Appui d’une réponse sur des sources vérifiables |
| ANN | Réseau de neurones artificiel, ou recherche approchée des voisins |
| Artefact | Fichier produit : modèle, rapport, jeu de données |
| Backfill | Retraitement de périodes passées |
| Baseline | Référence simple de comparaison |
| Bootstrap | Rééchantillonnage avec remise |
| CDC | Capture des changements d’une source |
| Chunking | Découpage de documents en passages |
| Context Window | Nombre maximal de tokens traités ensemble |
| DAG | Graphe orienté acyclique |
| Data Lineage | Traçabilité de l’origine et des transformations |
| Deepfake | Contenu synthétique imitant une personne ou un événement |
| Distillation | Transfert d’un grand modèle vers un plus petit |
| Early Stopping | Arrêt selon la validation |
| Embedding | Représentation vectorielle dense |
| Ensemble | Combinaison de modèles |
| Feature | Variable explicative |
| Feature Store | Système partagé de gestion et de service des variables |
| Ground Truth | Étiquette ou valeur de référence |
| Guardrail | Garde-fou technique ou métrique de protection |
| Hallucination | Contenu plausible mais faux ou non étayé |
| Hyperparameter | Réglage fixé hors apprentissage des paramètres |
| Idempotence | Répéter une opération ne change pas son effet |
| Inference | Utilisation d’un modèle, ou conclusion statistique sur une population |
| Label | Valeur cible d’un exemple |
| Latency | Délai de réponse |
| Logit | Score avant sigmoïde ou softmax ; log des cotes en binaire |
| Lineage | Voir Data Lineage |
| MoE | Mélange d’experts à activation partielle |
| Outlier | Observation atypique |
| Pipeline | Chaîne d’étapes reproductible |
| Quantization | Réduction de la précision numérique |
| Recall@k | Part des éléments pertinents présents dans les $k$ premiers |
| RLHF | Apprentissage par renforcement à partir de retours humains |
| Schema | Structure et types des données |
| Shuffle | Redistribution de données entre nœuds ou mélange d’exemples |
| Skew | Asymétrie, ou déséquilibre de partitions |
| Throughput | Débit traité par unité de temps |
| Token | Unité élémentaire traitée par un modèle de langage |

---
