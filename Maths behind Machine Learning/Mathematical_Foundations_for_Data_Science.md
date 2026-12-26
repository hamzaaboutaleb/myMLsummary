# Mathematical Foundations for Data Science
## Probabilités, statistiques et algèbre linéaire
*Référentiel mathématique, niveau Bac+5*

**Mode d'emploi.** Chaque fiche suit le même plan en huit rubriques, de la définition aux points à retenir. La numérotation (§x.y.z) sert aux renvois. Les notions très liées sont parfois regroupées, et une notion présente à plusieurs endroits du programme est traitée une fois puis rappelée. Le signe $\approx$ signale une valeur approchée.

## Sommaire


**PARTIE I — PROBABILITÉS**

- 2.1. Fondamentaux des probabilités
- 2.2. Variables aléatoires
- 2.3. Lois de probabilité discrètes
- 2.4. Lois de probabilité continues
- 2.5. Lois conjointes et distributions multivariées
- 2.6. Inégalités et théorèmes fondamentaux
- 2.7. Applications en Data Science

**PARTIE II — STATISTIQUES**

- 3.1. Statistiques descriptives
- 3.2. Statistiques inférentielles
- 3.3. Tests d'hypothèses
- 3.4. Régression et modélisation statistique
- 3.5. Statistiques avancées
- 3.6. Applications en Data Science

**PARTIE III — ALGÈBRE LINÉAIRE**

- 4.1. Fondamentaux
- 4.2. Opérations sur les matrices
- 4.3. Systèmes d'équations linéaires
- 4.4. Espaces vectoriels et transformations linéaires
- 4.5. Valeurs propres et vecteurs propres
- 4.6. Décompositions matricielles
- 4.7. Normes et distances
- 4.8. Applications en Data Science et Machine Learning

**SYNTHÈSE FINALE**

- S.1. Fiche de révision : probabilités
- S.2. Fiche de révision : statistiques
- S.3. Fiche de révision : algèbre linéaire
- S.4. Des concepts mathématiques aux algorithmes
- S.5. Glossaire français-anglais
- S.6. Erreurs et confusions fréquentes
- S.7. Bibliographie

---

# PARTIE I — PROBABILITÉS

## 2.1. Fondamentaux des probabilités

### 2.1.1 Expérience aléatoire et univers fondamental Ω (*Random experiment, sample space*)

**1. Définition**
Une **expérience aléatoire** est un protocole dont l'issue ne peut être prédite avec certitude, mais dont l'ensemble des issues possibles est connu. Cet ensemble est l'**univers** $\Omega$ ; un élément $\omega \in \Omega$ est une **issue** (ou réalisation).

**2. Intuition mathématique**
Modéliser le hasard, c'est d'abord choisir $\Omega$ : le « catalogue » des mondes possibles. L'aléa est entièrement porté par le tirage de $\omega$ ; tout le reste (variables, statistiques) est une fonction déterministe de $\omega$.

**3. Formule mathématique**
Le modèle complet est l'**espace probabilisé** $(\Omega, \mathcal{F}, \mathbb{P})$, avec $\mathcal{F}$ une tribu ($\sigma$-algèbre) de parties de $\Omega$ et $\mathbb{P}$ une mesure de probabilité. Pour $n$ répétitions d'une expérience d'univers $\Omega_0$ : $\Omega = \Omega_0^{\,n}$, et $\lvert\Omega\rvert = \lvert\Omega_0\rvert^{n}$ si $\Omega_0$ est fini.

**4. Propriétés importantes**
- $\Omega$ peut être fini, dénombrable ($\mathbb{N}$) ou non dénombrable ($\mathbb{R}$, espace de trajectoires).
- Ses issues sont exclusives et exhaustives.
- Si $\Omega$ est au plus dénombrable, on prend usuellement $\mathcal{F} = \mathcal{P}(\Omega)$ ; sur $\mathbb{R}$, on prend la tribu borélienne, car on ne peut pas mesurer de façon cohérente toutes les parties.
- Le choix de $\Omega$ n'est pas unique : il dépend du niveau de description utile.

**5. Exemple détaillé**
Trois lancers d'une pièce : $\Omega = \{P,F\}^3$, $\lvert\Omega\rvert = 2^3 = 8$. Si la pièce est équilibrée et les lancers indépendants, chaque issue a probabilité $1/8$. L'événement « exactement deux piles » contient $\{PPF, PFP, FPP\}$, de probabilité $3/8$.

**6. Application en Data Science**
Un jeu de données est vu comme la réalisation de $n$ tirages dans un univers muni d'une loi inconnue $P_{\text{data}}$. L'hypothèse i.i.d. revient à prendre un espace produit ; le *data drift* signifie que la loi a changé entre entraînement et production.

**7. Notions à ne pas confondre**
- Issue $\omega$ (élément) vs événement $A$ (partie de $\Omega$).
- Univers $\Omega$ vs **population** statistique (voir Partie II).
- Aléatoire ne signifie pas équiprobable.

**8. Points essentiels à retenir**
Toute probabilité est définie relativement à un triplet $(\Omega,\mathcal{F},\mathbb{P})$. Spécifier $\Omega$ évite la plupart des paradoxes.

### 2.1.2 Événements et opérations sur les événements (*Events, set operations*)

**1. Définition**
Un **événement** est un élément $A \in \mathcal{F}$, donc une partie de $\Omega$. Il est réalisé si $\omega \in A$.

**2. Intuition mathématique**
La logique des propositions devient de la théorie des ensembles : « ou » = union, « et » = intersection, « non » = complémentaire, « implique » = inclusion.

**3. Formule mathématique**
Pour $A,B \in \mathcal{F}$ quelconques (formule du **crible**) :

$$
\mathbb{P}(A\cup B)=\mathbb{P}(A)+\mathbb{P}(B)-\mathbb{P}(A\cap B)
$$

et pour $n$ événements :

$$
\mathbb{P}\Big(\bigcup_{i=1}^n A_i\Big)=\sum_{k=1}^{n}(-1)^{k+1}\sum_{i_1<\dots<i_k}\mathbb{P}(A_{i_1}\cap\dots\cap A_{i_k})
$$

**4. Propriétés importantes**
- Lois de De Morgan : $(A\cup B)^c = A^c\cap B^c$, $(A\cap B)^c = A^c\cup B^c$.
- Différence : $\mathbb{P}(A\setminus B)=\mathbb{P}(A)-\mathbb{P}(A\cap B)$.
- Croissance : $A\subseteq B \Rightarrow \mathbb{P}(A)\le\mathbb{P}(B)$.
- Borne de l'union (Boole) : $\mathbb{P}(\cup_i A_i)\le\sum_i \mathbb{P}(A_i)$, sans hypothèse d'indépendance.
- $\mathcal{F}$ est stable par complémentaire et union dénombrable.

**5. Exemple détaillé**
Un dé équilibré : $A$ = « pair » $=\{2,4,6\}$, $B$ = « au moins 4 » $=\{4,5,6\}$. $A\cap B=\{4,6\}$. Donc $\mathbb{P}(A\cup B)=\tfrac36+\tfrac36-\tfrac26=\tfrac46\approx 0{,}667$.

**6. Application en Data Science**
La borne de l'union fonde les bornes de généralisation sur une classe finie d'hypothèses et la correction de Bonferroni. Les filtres sur un dataset (masques booléens) sont exactement ces opérations ensemblistes.

**7. Notions à ne pas confondre**
- $\mathbb{P}(A\cup B)$ n'est égal à $\mathbb{P}(A)+\mathbb{P}(B)$ que si $\mathbb{P}(A\cap B)=0$.
- « Ou » mathématique est inclusif ; le « ou exclusif » est $A\triangle B$.

**8. Points essentiels à retenir**
Crible, De Morgan et borne de l'union sont les trois outils de calcul élémentaires.

### 2.1.3 Événement complémentaire (*Complementary event*)

**1. Définition**
Le complémentaire de $A$ est $A^c=\Omega\setminus A$ (noté aussi $\bar A$) : il se réalise exactement quand $A$ ne se réalise pas.

**2. Intuition mathématique**
La masse totale vaut 1 : ce qui n'est pas dans $A$ est dans $A^c$. Il est souvent plus simple de calculer le contraire (« aucun ») que l'événement visé (« au moins un »).

**3. Formule mathématique**

$$
\mathbb{P}(A^c)=1-\mathbb{P}(A)
$$

valable pour tout $A\in\mathcal{F}$. Pour $n$ événements mutuellement indépendants : $\mathbb{P}(\text{au moins un } A_i)=1-\prod_{i=1}^n\big(1-\mathbb{P}(A_i)\big)$.

**4. Propriétés importantes**
- $A\cap A^c=\varnothing$, $A\cup A^c=\Omega$, $(A^c)^c=A$.
- La règle vaut conditionnellement : $\mathbb{P}(A^c\mid B)=1-\mathbb{P}(A\mid B)$.
- En revanche $\mathbb{P}(A\mid B^c)\neq 1-\mathbb{P}(A\mid B)$ en général.

**5. Exemple détaillé**
On effectue 20 tests indépendants au seuil $\alpha=0{,}05$, toutes les hypothèses nulles étant vraies. $\mathbb{P}(\text{au moins un faux positif})=1-0{,}95^{20}\approx 1-0{,}3585=0{,}6415$.

**6. Application en Data Science**
Calcul du risque de fausses découvertes en tests multiples, disponibilité de systèmes redondants, *rappel* et taux de faux négatifs ($\text{FNR}=1-\text{rappel}$).

**7. Notions à ne pas confondre**
Complémentaire vs incompatible : $A^c$ est incompatible avec $A$, mais un événement incompatible avec $A$ n'est pas forcément $A^c$ (il est seulement inclus dans $A^c$).

**8. Points essentiels à retenir**
Réflexe « au moins un » : passer au complémentaire.

### 2.1.4 Événements incompatibles (*Mutually exclusive events*)

**1. Définition**
$A$ et $B$ sont incompatibles (disjoints) si $A\cap B=\varnothing$. Une famille est deux à deux incompatible si $A_i\cap A_j=\varnothing$ pour $i\ne j$.

**2. Intuition mathématique**
La réalisation de l'un interdit celle de l'autre : les probabilités s'additionnent sans double compte.

**3. Formule mathématique**

$$
\mathbb{P}\Big(\bigcup_i A_i\Big)=\sum_i\mathbb{P}(A_i)
$$

pour une famille au plus dénombrable d'événements deux à deux incompatibles.

**4. Propriétés importantes**
- $\mathbb{P}(A\cap B)=0$. La réciproque est fausse dans les espaces continus : une intersection non vide peut être de probabilité nulle.
- Deux événements incompatibles de probabilités strictement positives ne sont **jamais** indépendants, car $0\ne\mathbb{P}(A)\mathbb{P}(B)$.
- Une famille incompatible et exhaustive forme une **partition** de $\Omega$.

**5. Exemple détaillé**
Carte tirée d'un jeu de 52 : $A$ = « cœur », $B$ = « pique ». $\mathbb{P}(A\cup B)=\tfrac{13}{52}+\tfrac{13}{52}=0{,}5$. Or $\mathbb{P}(A\mid B)=0\ne\mathbb{P}(A)=0{,}25$ : savoir $B$ informe totalement sur $A$.

**6. Application en Data Science**
En classification multiclasse (*single-label*), les classes sont incompatibles : la sortie *softmax* somme à 1. En *multi-label*, elles ne le sont pas : on utilise une sigmoïde par étiquette.

**7. Notions à ne pas confondre**
Incompatibilité (ensembliste, indépendante de $\mathbb{P}$) vs indépendance (numérique, dépendante de $\mathbb{P}$).

**8. Points essentiels à retenir**
Incompatibles ⇒ on additionne ; indépendants ⇒ on multiplie. Ce n'est pas la même chose.

### 2.1.5 Événements indépendants (*Independent events*)

**1. Définition**
$A$ et $B$ sont indépendants ($A\perp B$) si $\mathbb{P}(A\cap B)=\mathbb{P}(A)\,\mathbb{P}(B)$. Une famille $(A_i)$ est **mutuellement** indépendante si la factorisation vaut pour **toute** sous-famille finie.

**2. Intuition mathématique**
Apprendre que $B$ est réalisé ne modifie pas la probabilité de $A$ : la proportion de $A$ dans $B$ est la même que dans $\Omega$.

**3. Formule mathématique**
Si $\mathbb{P}(B)>0$ :

$$
A\perp B \iff \mathbb{P}(A\mid B)=\mathbb{P}(A)
$$

Indépendance **conditionnelle** sachant $C$ ($\mathbb{P}(C)>0$) : $\mathbb{P}(A\cap B\mid C)=\mathbb{P}(A\mid C)\,\mathbb{P}(B\mid C)$.

**4. Propriétés importantes**
- $A\perp B \Rightarrow A\perp B^c$, $A^c\perp B$, $A^c\perp B^c$.
- L'indépendance deux à deux n'implique pas l'indépendance mutuelle.
- Indépendance et indépendance conditionnelle ne s'impliquent dans aucun sens.
- L'indépendance dépend de la mesure $\mathbb{P}$.

**5. Exemple détaillé**
Deux pièces équilibrées indépendantes. $A$ = « 1re = pile », $B$ = « 2e = pile », $C$ = « les deux résultats sont identiques ». Chacun a probabilité $1/2$ et chaque intersection deux à deux $1/4$ : indépendance deux à deux. Mais $\mathbb{P}(A\cap B\cap C)=1/4\neq 1/8$ : pas d'indépendance mutuelle.

**6. Application en Data Science**
L'hypothèse i.i.d. factorise la vraisemblance ; Naive Bayes suppose l'indépendance conditionnelle des *features* sachant la classe (§2.7.2) ; les modèles graphiques encodent les indépendances conditionnelles.

**7. Notions à ne pas confondre**
- Indépendance vs incompatibilité (§2.1.4).
- Indépendance vs absence de corrélation (§2.2.10).

**8. Points essentiels à retenir**
Indépendance = factorisation. C'est une hypothèse de modélisation à justifier, pas une évidence.

### 2.1.6 Axiomes de Kolmogorov (*Kolmogorov axioms*)

**1. Définition**
Une probabilité est une application $\mathbb{P}:\mathcal{F}\to\mathbb{R}$ vérifiant trois axiomes : positivité, normalisation, $\sigma$-additivité.

**2. Intuition mathématique**
Une probabilité est une **mesure** (comme une masse ou une aire) de masse totale 1. Les axiomes ne disent pas quelle valeur donner, seulement les règles de cohérence.

**3. Formule mathématique**

$$
\text{(K1) } \mathbb{P}(A)\ge 0,\qquad \text{(K2) } \mathbb{P}(\Omega)=1,\qquad \text{(K3) } \mathbb{P}\Big(\bigsqcup_{i=1}^{\infty}A_i\Big)=\sum_{i=1}^{\infty}\mathbb{P}(A_i)
$$

où $\bigsqcup$ désigne une union d'événements deux à deux disjoints de $\mathcal{F}$.

**4. Propriétés importantes**
Conséquences : $\mathbb{P}(\varnothing)=0$ ; $0\le\mathbb{P}(A)\le1$ ; complémentaire ; croissance ; crible ; **continuité monotone** : si $A_n\uparrow A$ alors $\mathbb{P}(A_n)\to\mathbb{P}(A)$ (de même pour $A_n\downarrow A$).

**5. Exemple détaillé**
Sur $\Omega=\mathbb{N}^*$, poser $\mathbb{P}(\{k\})=2^{-k}$ définit une probabilité car $\sum_{k\ge1}2^{-k}=1$. La probabilité d'obtenir un entier pair est $\sum_{m\ge1}4^{-m}=\tfrac13$. En revanche, il n'existe **pas** de loi uniforme sur $\mathbb{N}$ : une masse constante $c$ donnerait une somme égale à $0$ ou $+\infty$.

**6. Application en Data Science**
Ils garantissent la cohérence des scores probabilistes : *softmax* produit des nombres positifs sommant à 1. Respecter les axiomes ne garantit pas la **calibration** du modèle.

**7. Notions à ne pas confondre**
Mesure de probabilité (axiomes) vs interprétation (fréquentiste, bayésienne, §2.1.7) ; événement de probabilité nulle vs événement impossible.

**8. Points essentiels à retenir**
Trois axiomes, dont découlent toutes les règles de calcul.

### 2.1.7 Probabilité classique et fréquentiste (*Classical and frequentist probability*)

**1. Définition**
- **Classique** (Laplace) : sur $\Omega$ fini équiprobable, rapport cas favorables / cas possibles.
- **Fréquentiste** : limite de la fréquence relative d'un événement sur des répétitions indépendantes identiques.
- **Bayésienne** (pour mémoire) : degré de croyance cohérent, mis à jour par les données.

**2. Intuition mathématique**
La première s'appuie sur la symétrie, la deuxième sur la répétition, la troisième sur l'information disponible. Toutes obéissent aux axiomes de Kolmogorov.

**3. Formule mathématique**

$$
\mathbb{P}(A)=\frac{\lvert A\rvert}{\lvert\Omega\rvert}\quad\text{(classique)},\qquad f_n(A)=\frac{1}{n}\sum_{i=1}^{n}\mathbf{1}_A(\omega_i)\xrightarrow[n\to\infty]{\text{p.s.}}\mathbb{P}(A)
$$

où $\mathbf{1}_A$ est l'indicatrice de $A$. La convergence est un **théorème** (loi forte, §2.6.5) sous hypothèse i.i.d.

**4. Propriétés importantes**
- Dénombrement : $n!$ permutations ; $\binom{n}{k}=\frac{n!}{k!(n-k)!}$ combinaisons ; $\frac{n!}{(n-k)!}$ arrangements.
- L'écart-type de $f_n$ vaut $\sqrt{p(1-p)/n}$ : convergence en $1/\sqrt n$.
- La définition fréquentiste ne s'applique pas directement aux événements uniques.

**5. Exemple détaillé**
Probabilité d'exactement 2 as dans une main de 5 cartes : $\binom{4}{2}\binom{48}{3}/\binom{52}{5}=6\times17\,296/2\,598\,960\approx 0{,}0399$. Pour l'estimer par fréquence avec $n=10^4$ mains simulées, l'erreur-type est $\approx\sqrt{0{,}0399\times0{,}9601/10^4}\approx 0{,}0020$.

**6. Application en Data Science**
Taux de clic, taux d'erreur sur un jeu de test : estimations fréquentielles. Les *priors* de lissage ou de régularisation relèvent du point de vue bayésien.

**7. Notions à ne pas confondre**
Fréquence observée $f_n$ (aléatoire) vs probabilité $p$ (constante du modèle). Le « sophisme du joueur » confond convergence des fréquences et compensation des tirages passés.

**8. Points essentiels à retenir**
Classique = symétrie ; fréquentiste = long terme ; bayésien = croyance actualisée.

### 2.1.8 Probabilité conditionnelle (*Conditional probability*)

**1. Définition**
Pour $\mathbb{P}(B)>0$, la probabilité de $A$ sachant $B$ est la probabilité de $A$ dans l'univers restreint à $B$.

**2. Intuition mathématique**
L'information « $B$ est réalisé » élimine les issues hors de $B$, puis on **renormalise** pour que la masse restante vaille 1.

**3. Formule mathématique**

$$
\mathbb{P}(A\mid B)=\frac{\mathbb{P}(A\cap B)}{\mathbb{P}(B)},\qquad \mathbb{P}(B)>0
$$

$\mathbb{P}(A\cap B)$ : probabilité conjointe ; $\mathbb{P}(B)$ : probabilité marginale du conditionnant. Le conditionnement par un événement de probabilité nulle ($X=x$ pour $X$ continue) se définit via les densités (§2.5.3).

**4. Propriétés importantes**
- $\mathbb{P}(\cdot\mid B)$ est une probabilité : toutes les règles s'appliquent.
- En général $\mathbb{P}(A\mid B)\ne\mathbb{P}(B\mid A)$.
- Conditionnements successifs : $\mathbb{P}(A\mid B\cap C)=\mathbb{P}(A\cap B\mid C)/\mathbb{P}(B\mid C)$.

**5. Exemple détaillé**
Sur 1 000 e-mails : 200 spams, dont 120 contiennent « gratuit » ; 40 non-spams le contiennent aussi. $\mathbb{P}(\text{mot}\mid\text{spam})=120/200=0{,}60$, tandis que $\mathbb{P}(\text{spam}\mid\text{mot})=120/160=0{,}75$.

**6. Application en Data Science**
Un classifieur supervisé discriminant estime $\mathbb{P}(Y=k\mid X=\mathbf{x})$. Précision $=\mathbb{P}(Y=1\mid\hat Y=1)$, rappel $=\mathbb{P}(\hat Y=1\mid Y=1)$. Les modèles de langage factorisent un texte en probabilités conditionnelles du prochain *token*.

**7. Notions à ne pas confondre**
- Conditionnelle $\mathbb{P}(A\mid B)$ vs conjointe $\mathbb{P}(A\cap B)$.
- Inversion du conditionnement (« sophisme du procureur »).
- Conditionnement (observation) vs intervention causale $\mathbb{P}(Y\mid do(X))$.

**8. Points essentiels à retenir**
Conditionner = restreindre puis renormaliser.

### 2.1.9 Formule des probabilités composées (*Chain rule*)

**1. Définition**
Décomposition d'une probabilité d'intersection en produit de probabilités conditionnelles successives.

**2. Intuition mathématique**
Pour que tout se réalise, il faut que $A_1$ se réalise, puis $A_2$ sachant $A_1$, et ainsi de suite.

**3. Formule mathématique**

$$
\mathbb{P}(A_1\cap\dots\cap A_n)=\mathbb{P}(A_1)\prod_{k=2}^{n}\mathbb{P}(A_k\mid A_1\cap\dots\cap A_{k-1})
$$

valable si $\mathbb{P}(A_1\cap\dots\cap A_{n-1})>0$.

**4. Propriétés importantes**
- L'ordre de décomposition est arbitraire : $n!$ factorisations équivalentes.
- En densités : $p(x_1,\dots,x_n)=p(x_1)\prod_{k\ge2}p(x_k\mid x_{1:k-1})$.
- Sous indépendance mutuelle, elle se réduit au produit des marginales.

**5. Exemple détaillé**
Trois as consécutifs sans remise : $\tfrac{4}{52}\times\tfrac{3}{51}\times\tfrac{2}{50}=\tfrac{24}{132\,600}\approx 1{,}81\times10^{-4}$.

**6. Application en Data Science**
Base des modèles **autorégressifs** (LLM : $p(\text{texte})=\prod_t p(w_t\mid w_{<t})$), des réseaux bayésiens ($p=\prod_i p(x_i\mid \text{parents}_i)$) et des chaînes de Markov. En pratique on somme des log-probabilités pour éviter l'*underflow*.

**7. Notions à ne pas confondre**
Règle de chaîne probabiliste vs règle de chaîne du calcul différentiel (rétropropagation).

**8. Points essentiels à retenir**
Toute loi jointe se factorise sans hypothèse ; les modèles ajoutent des hypothèses pour simplifier chaque facteur.

### 2.1.10 Théorème des probabilités totales (*Law of total probability*)

**1. Définition**
Si $(B_i)_{i\in I}$ est une partition au plus dénombrable de $\Omega$ avec $\mathbb{P}(B_i)>0$, alors la probabilité de $A$ est la moyenne pondérée des $\mathbb{P}(A\mid B_i)$.

**2. Intuition mathématique**
On découpe par cas (« diviser pour régner ») et on pondère chaque cas par sa fréquence.

**3. Formule mathématique**

$$
\mathbb{P}(A)=\sum_{i\in I}\mathbb{P}(A\mid B_i)\,\mathbb{P}(B_i)
$$

Version continue (densités) : $p(y)=\int p(y\mid x)\,p(x)\,dx$.

**4. Propriétés importantes**
- $\mathbb{P}(A)$ est comprise entre $\min_i$ et $\max_i$ des $\mathbb{P}(A\mid B_i)$.
- Analogue pour l'espérance : $\mathbb{E}[X]=\mathbb{E}\big[\mathbb{E}[X\mid Y]\big]$ (espérance totale).
- C'est l'opération de **marginalisation**.

**5. Exemple détaillé**
Trois usines produisent 50 %, 30 %, 20 % des pièces, avec des taux de défaut de 1 %, 2 %, 5 %. $\mathbb{P}(D)=0{,}5\times0{,}01+0{,}3\times0{,}02+0{,}2\times0{,}05=0{,}021$.

**6. Application en Data Science**
Calcul de l'**évidence** en inférence bayésienne, densité d'un mélange gaussien $p(x)=\sum_k\pi_k\,\mathcal{N}(x;\mu_k,\Sigma_k)$, algorithme *forward* des HMM. Le paradoxe de Simpson naît de pondérations différentes entre groupes.

**7. Notions à ne pas confondre**
Moyenne des taux conditionnels **pondérée** par $\mathbb{P}(B_i)$ vs moyenne simple (ici $2{,}67\,\%\ne2{,}1\,\%$).

**8. Points essentiels à retenir**
Marginaliser = sommer (ou intégrer) sur les variables non observées.

### 2.1.11 Théorème de Bayes (*Bayes' theorem*)

**1. Définition**
Relation qui inverse un conditionnement : elle exprime la probabilité d'une hypothèse sachant une observation à partir de la probabilité de l'observation sous les hypothèses.

**2. Intuition mathématique**
*A posteriori* ∝ vraisemblance × *a priori*. Les données ne créent pas la croyance, elles la **révisent**.

**3. Formule mathématique**

$$
\mathbb{P}(H_i\mid E)=\frac{\mathbb{P}(E\mid H_i)\,\mathbb{P}(H_i)}{\sum_j\mathbb{P}(E\mid H_j)\,\mathbb{P}(H_j)}
$$

$(H_j)$ : partition d'hypothèses ; $E$ : observation avec $\mathbb{P}(E)>0$ ; $\mathbb{P}(H_i)$ : *prior* ; $\mathbb{P}(E\mid H_i)$ : vraisemblance ; dénominateur : évidence.

**4. Propriétés importantes**
- Forme en cotes : $\dfrac{\mathbb{P}(H\mid E)}{\mathbb{P}(H^c\mid E)}=\underbrace{\dfrac{\mathbb{P}(E\mid H)}{\mathbb{P}(E\mid H^c)}}_{\text{rapport de vraisemblance}}\times\dfrac{\mathbb{P}(H)}{\mathbb{P}(H^c)}$.
- Un *prior* nul reste nul.
- Le *posterior* d'une étape est le *prior* de la suivante (si les observations sont conditionnellement indépendantes sachant $H$).

**5. Exemple détaillé**
Maladie de prévalence 1 %, sensibilité 95 %, spécificité 90 %. $\mathbb{P}(+)=0{,}95\times0{,}01+0{,}10\times0{,}99=0{,}1085$. Donc $\mathbb{P}(M\mid +)=0{,}0095/0{,}1085\approx 0{,}0876$. Après un second test positif, conditionnellement indépendant : cotes $=\tfrac{0{,}01}{0{,}99}\times 9{,}5^2\approx0{,}9116$, soit $\mathbb{P}\approx 0{,}477$.

**6. Application en Data Science**
Naive Bayes, inférence bayésienne, filtre de Kalman, recalibrage d'un classifieur quand la proportion des classes change (*prior shift*).

**7. Notions à ne pas confondre**
- Sensibilité $\mathbb{P}(+\mid M)$ vs valeur prédictive positive $\mathbb{P}(M\mid+)$.
- Vraisemblance (fonction de l'hypothèse) vs probabilité de l'hypothèse.

**8. Points essentiels à retenir**
Ne jamais oublier le taux de base (*base rate fallacy*).

### 2.1.12 Arbres de probabilités (*Probability trees*)

**1. Définition**
Représentation arborescente d'une expérience séquentielle : chaque nœud est un conditionnement, chaque arête porte une probabilité conditionnelle.

**2. Intuition mathématique**
Un chemin de la racine à une feuille représente une intersection d'événements.

**3. Formule mathématique**
- Probabilité d'un chemin = **produit** des arêtes (§2.1.9).
- Probabilité d'un événement = **somme** des chemins qui y mènent (§2.1.10).
- Bayes = chemin visé / somme des chemins compatibles avec l'observation.

**4. Propriétés importantes**
- Les arêtes issues d'un même nœud somment à 1.
- Les feuilles forment une partition de $\Omega$.
- La taille croît exponentiellement avec la profondeur.

**5. Exemple détaillé**
Test de §2.1.11 :

| Chemin | Calcul | Probabilité |
|---|---|---|
| $M$, $+$ | $0{,}01\times0{,}95$ | 0,0095 |
| $M$, $-$ | $0{,}01\times0{,}05$ | 0,0005 |
| $M^c$, $+$ | $0{,}99\times0{,}10$ | 0,0990 |
| $M^c$, $-$ | $0{,}99\times0{,}90$ | 0,8910 |

La somme vaut 1 et $\mathbb{P}(M\mid+)=0{,}0095/(0{,}0095+0{,}0990)\approx0{,}0876$.

**6. Application en Data Science**
Analyse de funnels et de décisions, modèles hiérarchiques, *softmax* hiérarchique, *beam search* (exploration partielle de l'arbre des séquences).

**7. Notions à ne pas confondre**
Arbre de probabilités (décrit une loi) vs **arbre de décision** en ML (partitionne l'espace des *features* par apprentissage).

**8. Points essentiels à retenir**
Multiplier le long d'une branche, additionner entre branches.

### Comparatif : probabilité conditionnelle vs indépendance

| Critère | Probabilité conditionnelle | Indépendance |
|---|---|---|
| Nature | Une quantité (un nombre) | Une propriété d'un couple d'événements |
| Définition | $\mathbb{P}(A\mid B)=\mathbb{P}(A\cap B)/\mathbb{P}(B)$ | $\mathbb{P}(A\cap B)=\mathbb{P}(A)\mathbb{P}(B)$ |
| Condition | $\mathbb{P}(B)>0$ | Aucune |
| Symétrie | $\mathbb{P}(A\mid B)\ne\mathbb{P}(B\mid A)$ en général | Symétrique en $A,B$ |
| Lien | Toujours définie (si $\mathbb{P}(B)>0$) | Cas particulier où $\mathbb{P}(A\mid B)=\mathbb{P}(A)$ |
| Usage en DS | Cible d'un modèle prédictif | Hypothèse simplificatrice (i.i.d., Naive Bayes) |

### Comparatif : probabilité fréquentiste vs bayésienne

| Critère | Fréquentiste | Bayésienne |
|---|---|---|
| Sens d'une probabilité | Fréquence limite | Degré de croyance |
| Paramètre $\theta$ | Constante inconnue | Variable aléatoire avec *prior* |
| Aléa | Dans l'échantillonnage | Aussi dans l'incertitude sur $\theta$ |
| Résultat type | Estimateur, intervalle de confiance, p-value | Loi *a posteriori*, intervalle de crédibilité |
| Interprétation d'un intervalle à 95 % | La procédure couvre $\theta$ dans 95 % des répétitions | $\mathbb{P}(\theta\in I\mid\text{données})=0{,}95$ |
| Petits échantillons | Parfois instable | Régularisé par le *prior*, mais sensible à son choix |
| Coût | Souvent optimisation | Souvent intégration (MCMC, variationnel) |

## 2.2. Variables aléatoires

### 2.2.1 Définition d'une variable aléatoire (*Random variable*)

**1. Définition**
Une variable aléatoire (v.a.) réelle est une application **mesurable** $X:\Omega\to\mathbb{R}$, c'est-à-dire telle que $\{\omega: X(\omega)\le x\}\in\mathcal{F}$ pour tout $x$.

**2. Intuition mathématique**
$X$ n'est ni « une variable » ni « aléatoire » en soi : c'est une fonction déterministe qui résume l'issue par un nombre. Le hasard vient du tirage de $\omega$.

**3. Formule mathématique**
La **loi** de $X$ est la mesure image :

$$
P_X(B)=\mathbb{P}(X\in B)=\mathbb{P}\big(\{\omega:X(\omega)\in B\}\big),\quad B \text{ borélien}
$$

**4. Propriétés importantes**
- Sommes, produits, images par une fonction mesurable de v.a. sont des v.a.
- Deux v.a. différentes peuvent avoir la même loi ($X\stackrel{d}{=}Y$).
- Un **vecteur aléatoire** est à valeurs dans $\mathbb{R}^d$.

**5. Exemple détaillé**
Deux dés, $X$ = somme. $\lvert\Omega\rvert=36$ et $X=7$ correspond à 6 issues, donc $\mathbb{P}(X=7)=6/36\approx0{,}1667$.

**6. Application en Data Science**
Chaque colonne d'un dataset est modélisée par une v.a. ; la cible $Y$ et la prédiction $\hat f(X)$ aussi. La perte $L(Y,\hat f(X))$ est une v.a. dont le **risque** est l'espérance.

**7. Notions à ne pas confondre**
$X$ (fonction), $x$ (valeur réalisée), $P_X$ (loi). $X=Y$ p.s. est bien plus fort que $X\stackrel{d}{=}Y$.

**8. Points essentiels à retenir**
En pratique on travaille avec la loi de $X$, sans expliciter $\Omega$.

### 2.2.2 Variables aléatoires discrètes et continues (*Discrete vs continuous random variables*)

**1. Définition**
$X$ est **discrète** si elle prend p.s. ses valeurs dans un ensemble au plus dénombrable. Elle est **continue à densité** (absolument continue) s'il existe $f_X\ge0$ telle que $\mathbb{P}(X\in B)=\int_B f_X(x)\,dx$.

**2. Intuition mathématique**
Discrète : masses ponctuelles. Continue : masse étalée, chaque point ayant une probabilité nulle.

**3. Formule mathématique**

$$
\mathbb{P}(X\in B)=\sum_{x\in B}p_X(x)\quad\text{(discrète)},\qquad \mathbb{P}(X\in B)=\int_B f_X(x)\,dx\quad\text{(continue)}
$$

**4. Propriétés importantes**
- Pour $X$ continue : $\mathbb{P}(X=x)=0$, donc $\mathbb{P}(a<X<b)=\mathbb{P}(a\le X\le b)$.
- Il existe des lois **mixtes** (atome en 0 et partie continue) et des lois singulières.
- La nature dépend du modèle : un montant en centimes est discret mais modélisé en continu.

**5. Exemple détaillé**
Temps d'attente en caisse : 0 avec probabilité 0,3, sinon exponentiel de taux $\lambda=0{,}5$ min⁻¹. Loi mixte : $\mathbb{P}(X>2)=0{,}7\,e^{-1}\approx0{,}2575$, et $\mathbb{E}[X]=0{,}7\times2=1{,}4$ min.

**6. Application en Data Science**
Le type de la cible détermine la famille de modèle et la perte : Bernoulli → entropie croisée ; continue gaussienne → erreur quadratique ; comptage → Poisson ; données à excès de zéros → modèles mixtes (*zero-inflated*).

**7. Notions à ne pas confondre**
Type **statistique** d'une variable (Partie II) vs type machine (un identifiant entier est catégoriel).

**8. Points essentiels à retenir**
Sommes pour le discret, intégrales pour le continu.

### 2.2.3 Fonction de masse de probabilité (*Probability Mass Function, PMF*)

**1. Définition**
Pour $X$ discrète, $p_X(x)=\mathbb{P}(X=x)$.

**2. Intuition mathématique**
Un histogramme théorique : la hauteur de chaque barre **est** une probabilité.

**3. Formule mathématique**

$$
p_X(x)\ge0,\qquad\sum_{x\in\mathcal{X}}p_X(x)=1,\qquad\mathbb{P}(X\in A)=\sum_{x\in A}p_X(x)
$$

$\mathcal{X}$ : support de $X$.

**4. Propriétés importantes**
- $0\le p_X(x)\le1$.
- $\mathbb{E}[g(X)]=\sum_x g(x)\,p_X(x)$ (théorème de transfert), sous convergence absolue.
- La CDF est la somme cumulée de la PMF.

**5. Exemple détaillé**
Nombre de piles en 2 lancers équilibrés : $p(0)=0{,}25$, $p(1)=0{,}5$, $p(2)=0{,}25$ ; $\mathbb{P}(X\ge1)=0{,}75$.

**6. Application en Data Science**
La sortie *softmax* est la PMF conditionnelle de la classe ; la *log-loss* vaut $-\log p_{\theta}(y\mid\mathbf{x})$. La PMF empirique est le vecteur des fréquences relatives.

**7. Notions à ne pas confondre**
PMF (probabilité) vs PDF (densité, peut dépasser 1).

**8. Points essentiels à retenir**
La PMF caractérise la loi d'une v.a. discrète.

### 2.2.4 Fonction de densité (*Probability Density Function, PDF*)

**1. Définition**
Fonction $f_X\ge0$, intégrable, d'intégrale 1, telle que $\mathbb{P}(a\le X\le b)=\int_a^b f_X(x)\,dx$.

**2. Intuition mathématique**
Une **probabilité par unité de $x$** : $\mathbb{P}(x\le X\le x+dx)\approx f_X(x)\,dx$. C'est l'aire sous la courbe qui est une probabilité.

**3. Formule mathématique**

$$
\int_{-\infty}^{+\infty}f_X(x)\,dx=1,\qquad f_X(x)=F_X'(x)\ \text{(presque partout)}
$$

**4. Propriétés importantes**
- $f_X(x)$ peut être supérieure à 1, voire non bornée.
- Définie à un ensemble de mesure nulle près.
- Elle a une unité (inverse de celle de $X$) et change par transformation (jacobien, §2.5.8).
- $\mathbb{E}[g(X)]=\int g(x)f_X(x)\,dx$ si l'intégrale converge absolument.

**5. Exemple détaillé**
$f(x)=2x$ sur $[0,1]$ : intégrale $=1$ ; $f(0{,}9)=1{,}8>1$ ; $\mathbb{P}(X>0{,}5)=1-0{,}25=0{,}75$ ; $\mathbb{E}[X]=2/3$.

**6. Application en Data Science**
Estimation de densité (KDE, mélanges gaussiens), détection d'anomalies par faible densité, *normalizing flows*. La vraisemblance d'un modèle continu est un produit de densités : une log-vraisemblance positive est possible.

**7. Notions à ne pas confondre**
$f_X(x)$ n'est pas $\mathbb{P}(X=x)$ (qui vaut 0).

**8. Points essentiels à retenir**
Densité ≠ probabilité ; seule son intégrale l'est.

### 2.2.5 Fonction de répartition (*Cumulative Distribution Function, CDF*)

**1. Définition**
$F_X(x)=\mathbb{P}(X\le x)$, pour tout $x\in\mathbb{R}$.

**2. Intuition mathématique**
La masse accumulée à gauche de $x$. Elle existe pour **toute** v.a. réelle.

**3. Formule mathématique**

$$
F_X(x)=\sum_{t\le x}p_X(t)\ \text{ ou }\ \int_{-\infty}^{x}f_X(t)\,dt,\qquad Q(u)=\inf\{x:F_X(x)\ge u\},\ u\in(0,1)
$$

$Q$ : fonction quantile (inverse généralisée).

**4. Propriétés importantes**
- Croissante, continue à droite, limites 0 et 1.
- $\mathbb{P}(a<X\le b)=F(b)-F(a)$ ; saut en $x$ = $\mathbb{P}(X=x)$.
- Caractérise entièrement la loi.
- Si $F_X$ est continue, $F_X(X)\sim\mathcal{U}(0,1)$ ; si $U\sim\mathcal{U}(0,1)$, $Q(U)$ a la loi $F_X$.

**5. Exemple détaillé**
$X\sim\mathrm{Exp}(\lambda=0{,}5)$ : $F(x)=1-e^{-0{,}5x}$. $\mathbb{P}(1<X\le3)=e^{-0{,}5}-e^{-1{,}5}\approx0{,}3834$. Médiane : $Q(0{,}5)=\ln2/0{,}5\approx1{,}386$.

**6. Application en Data Science**
Échantillonnage par inversion (§2.7.11), test de Kolmogorov-Smirnov, *quantile transformation*, calcul de p-values, CDF empirique $\hat F_n(x)=\frac1n\sum_i\mathbf{1}_{x_i\le x}$.

**7. Notions à ne pas confondre**
CDF vs fonction de survie $S=1-F$ ; CDF vs quantile (son inverse).

**8. Points essentiels à retenir**
La CDF est la description universelle d'une loi.

### 2.2.6 Espérance mathématique (*Expected value*)

**1. Définition**
Moyenne des valeurs de $X$ pondérée par sa loi, définie si $\mathbb{E}\lvert X\rvert<\infty$.

**2. Intuition mathématique**
Centre de gravité de la distribution ; limite des moyennes empiriques (LGN).

**3. Formule mathématique**

$$
\mathbb{E}[X]=\sum_x x\,p_X(x)\quad\text{ou}\quad\int_{\mathbb{R}}x\,f_X(x)\,dx
$$

**4. Propriétés importantes**
- **Linéarité** : $\mathbb{E}[aX+bY+c]=a\mathbb{E}[X]+b\mathbb{E}[Y]+c$, même sans indépendance.
- $X\le Y \Rightarrow \mathbb{E}[X]\le\mathbb{E}[Y]$.
- Si $X\perp Y$ : $\mathbb{E}[XY]=\mathbb{E}[X]\,\mathbb{E}[Y]$ (réciproque fausse).
- Pour $X\ge0$ : $\mathbb{E}[X]=\int_0^\infty\mathbb{P}(X>t)\,dt$.
- $\mathbb{E}[Y\mid X]$ minimise $\mathbb{E}[(Y-g(X))^2]$ parmi les fonctions $g$ (si $\mathbb{E}[Y^2]<\infty$).
- Elle peut ne pas exister (loi de Cauchy).

**5. Exemple détaillé**
Gain : $+100$ € avec probabilité 0,02, $-3$ € sinon. $\mathbb{E}[G]=100\times0{,}02-3\times0{,}98=-0{,}94$ €. Linéarité : sur 1 000 parties, espérance $-940$ €.

**6. Application en Data Science**
Le risque $R(f)=\mathbb{E}[L(Y,f(X))]$ est l'objet à minimiser ; l'*empirical risk minimization* le remplace par une moyenne. La SGD repose sur un gradient de mini-batch non biaisé.

**7. Notions à ne pas confondre**
Espérance (paramètre de la loi) vs moyenne empirique (aléatoire) ; espérance vs mode ou médiane ; $\mathbb{E}[g(X)]\ne g(\mathbb{E}[X])$ (§2.6.3).

**8. Points essentiels à retenir**
La linéarité est universelle ; la multiplicativité exige l'indépendance (ou la non-corrélation).

### 2.2.7 Variance et écart-type (*Variance, standard deviation*)

**1. Définition**
$\mathrm{Var}(X)=\mathbb{E}\big[(X-\mathbb{E}[X])^2\big]$ (si $\mathbb{E}[X^2]<\infty$) ; $\sigma_X=\sqrt{\mathrm{Var}(X)}$.

**2. Intuition mathématique**
Dispersion quadratique moyenne autour du centre ; $\sigma$ la ramène dans l'unité de $X$.

**3. Formule mathématique**

$$
\mathrm{Var}(X)=\mathbb{E}[X^2]-\mathbb{E}[X]^2,\qquad\mathrm{Var}(aX+b)=a^2\,\mathrm{Var}(X)
$$

$$
\mathrm{Var}(X+Y)=\mathrm{Var}(X)+\mathrm{Var}(Y)+2\,\mathrm{Cov}(X,Y)
$$

**4. Propriétés importantes**
- $\mathrm{Var}(X)\ge0$, nulle ssi $X$ est constante p.s.
- $\mathbb{E}[X]=\arg\min_c\mathbb{E}[(X-c)^2]$.
- Variance totale : $\mathrm{Var}(Y)=\mathbb{E}[\mathrm{Var}(Y\mid X)]+\mathrm{Var}(\mathbb{E}[Y\mid X])$.
- Pour $X_i$ i.i.d. : $\mathrm{Var}(\bar X_n)=\sigma^2/n$.

**5. Exemple détaillé**
Dé équilibré : $\mathbb{E}[X]=3{,}5$, $\mathbb{E}[X^2]=91/6$, $\mathrm{Var}=91/6-12{,}25=35/12\approx2{,}917$, $\sigma\approx1{,}708$.

**6. Application en Data Science**
Décomposition biais-variance, PCA (directions de variance maximale), standardisation, initialisation des poids (Xavier, He) qui contrôle la variance des activations, *bagging* qui la réduit.

**7. Notions à ne pas confondre**
Variance d'une loi vs variance empirique (diviseur $n-1$) ; écart-type vs erreur standard (Partie II).

**8. Points essentiels à retenir**
La variance n'est pas linéaire : les termes croisés sont les covariances.

### 2.2.8 Moments d'une distribution (*Moments*)

**1. Définition**
Moment d'ordre $k$ : $m_k=\mathbb{E}[X^k]$. Moment **centré** : $\mu_k=\mathbb{E}[(X-\mu)^k]$. Moment **standardisé** : $\mu_k/\sigma^k$.

**2. Intuition mathématique**
Ils décrivent successivement la position (ordre 1), la dispersion (2), l'asymétrie (3) et le poids des queues (4).

**3. Formule mathématique**

$$
\gamma_1=\frac{\mu_3}{\sigma^3}\ \text{(skewness)},\qquad\kappa=\frac{\mu_4}{\sigma^4}\ \text{(kurtosis)},\qquad\gamma_2=\kappa-3\ \text{(excès)}
$$

**4. Propriétés importantes**
- Si $\mathbb{E}\lvert X\rvert^k<\infty$, les moments d'ordre inférieur existent.
- Loi normale : $\gamma_1=0$, $\kappa=3$.
- Les moments ne caractérisent pas toujours la loi (contre-exemple : log-normale).
- $\gamma_1=0$ n'implique pas la symétrie.

**5. Exemple détaillé**
$X\sim\mathcal{B}(p=0{,}1)$ : $\sigma^2=0{,}09$, $\gamma_1=\dfrac{1-2p}{\sqrt{p(1-p)}}=0{,}8/0{,}3\approx2{,}667$ : forte asymétrie à droite.

**6. Application en Data Science**
*Feature engineering* sur distributions asymétriques (log, Box-Cox), méthode des moments, optimiseur **Adam** (estimations mobiles des deux premiers moments du gradient), *batch normalization*.

**7. Notions à ne pas confondre**
Moment brut vs centré ; kurtosis vs excès de kurtosis (les bibliothèques renvoient souvent l'excès).

**8. Points essentiels à retenir**
Quatre premiers moments : centre, échelle, asymétrie, queues.

### 2.2.9 Fonction génératrice des moments (*Moment Generating Function, MGF*)

**1. Définition**
$M_X(t)=\mathbb{E}[e^{tX}]$, lorsqu'elle est finie sur un voisinage de 0.

**2. Intuition mathématique**
Une « transformée » de la loi qui encode tous les moments dans ses dérivées en 0 et transforme les sommes indépendantes en produits.

**3. Formule mathématique**

$$
M_X(t)=\sum_{k\ge0}\frac{t^k}{k!}\mathbb{E}[X^k],\qquad\mathbb{E}[X^k]=M_X^{(k)}(0)
$$

**4. Propriétés importantes**
- Si finie près de 0, elle caractérise la loi.
- $M_{aX+b}(t)=e^{bt}M_X(at)$.
- $X\perp Y \Rightarrow M_{X+Y}=M_XM_Y$.
- La **fonction caractéristique** $\varphi_X(t)=\mathbb{E}[e^{itX}]$ existe toujours.
- Cumulants : $K(t)=\ln M(t)$, $K'(0)=\mathbb{E}X$, $K''(0)=\mathrm{Var}(X)$.

**5. Exemple détaillé**
$X\sim\mathrm{Exp}(\lambda)$ : $M(t)=\lambda/(\lambda-t)$ pour $t<\lambda$. $M'(0)=1/\lambda$, $M''(0)=2/\lambda^2$, donc $\mathrm{Var}=1/\lambda^2$. Avec $\lambda=2$ : espérance 0,5, variance 0,25.

**6. Application en Data Science**
Bornes de Chernoff $\mathbb{P}(X\ge a)\le\inf_{t>0}e^{-ta}M_X(t)$, inégalités de concentration (bandits UCB, théorie de l'apprentissage), familles exponentielles (log-partition).

**7. Notions à ne pas confondre**
MGF vs fonction génératrice des probabilités $G(s)=\mathbb{E}[s^X]$ (v.a. entières) vs fonction caractéristique.

**8. Points essentiels à retenir**
Produit des MGF = somme de v.a. indépendantes.

### 2.2.10 Covariance et corrélation entre variables aléatoires (*Covariance, correlation*)

**1. Définition**
$\mathrm{Cov}(X,Y)=\mathbb{E}[(X-\mathbb{E}X)(Y-\mathbb{E}Y)]$ et $\rho_{XY}=\mathrm{Cov}(X,Y)/(\sigma_X\sigma_Y)$, pour des variances finies (non nulles pour $\rho$).

**2. Intuition mathématique**
La covariance mesure la co-variation **linéaire** ; $\rho$ est le cosinus de l'angle entre les variables centrées dans $L^2$.

**3. Formule mathématique**

$$
\mathrm{Cov}(X,Y)=\mathbb{E}[XY]-\mathbb{E}[X]\,\mathbb{E}[Y],\qquad-1\le\rho_{XY}\le1
$$

**4. Propriétés importantes**
- Bilinéaire, symétrique, $\mathrm{Cov}(X,X)=\mathrm{Var}(X)$.
- $\rho=\pm1$ ssi $Y=aX+b$ p.s. ($a\ne0$).
- $\rho$ est invariante par transformation affine croissante de chaque variable.
- Indépendance ⇒ $\mathrm{Cov}=0$ ; la réciproque est fausse.

**5. Exemple détaillé**
$X$ uniforme sur $\{-1,0,1\}$, $Y=X^2$. $\mathbb{E}[XY]=\mathbb{E}[X^3]=0$, $\mathbb{E}[X]=0$ donc $\mathrm{Cov}=0$, alors que $Y$ est entièrement déterminée par $X$.

**6. Application en Data Science**
Matrice de covariance (PCA, Mahalanobis, gaussiennes), sélection de variables, détection de multicolinéarité, théorie du portefeuille.

**7. Notions à ne pas confondre**
Covariance (dépend des unités) vs corrélation ; corrélation vs dépendance ; corrélation vs causalité (voir Partie II).

**8. Points essentiels à retenir**
$\rho=0$ signifie « pas de liaison linéaire », pas « pas de liaison ».

### Comparatif : PMF vs PDF vs CDF

| Critère | PMF | PDF | CDF |
|---|---|---|---|
| Variables | Discrètes | Continues à densité | Toutes (réelles) |
| Définition | $p(x)=\mathbb{P}(X=x)$ | $\mathbb{P}(X\in B)=\int_B f$ | $F(x)=\mathbb{P}(X\le x)$ |
| Valeurs | $[0,1]$ | $[0,+\infty)$ | $[0,1]$ |
| Normalisation | $\sum p=1$ | $\int f=1$ | $F(-\infty)=0$, $F(+\infty)=1$ |
| Forme | Barres | Courbe | Croissante (escalier si discrète) |
| Probabilité d'un intervalle | Somme | Intégrale | $F(b)-F(a)$ pour $(a,b]$ |
| Passage | $p(x)=F(x)-F(x^-)$ | $f=F'$ p.p. | Cumul de $p$ ou $f$ |

## 2.3. Lois de probabilité discrètes

### 2.3.1 Loi de Bernoulli (*Bernoulli distribution*)

**1. Définition**
$X\sim\mathcal{B}(p)$ vaut 1 (succès) avec probabilité $p$ et 0 sinon, $p\in[0,1]$.

**2. Intuition mathématique**
L'atome de l'aléa binaire : une question oui/non.

**3. Formule mathématique**

$$
p(x)=p^x(1-p)^{1-x},\ x\in\{0,1\};\qquad\mathbb{E}[X]=p,\quad\mathrm{Var}(X)=p(1-p)
$$

$p$ : probabilité de succès.

**4. Propriétés importantes**
- $X^k=X$, donc $\mathbb{E}[X^k]=p$.
- Variance maximale ($1/4$) en $p=0{,}5$.
- $\mathbf{1}_A\sim\mathcal{B}(\mathbb{P}(A))$.
- Famille exponentielle de paramètre naturel $\mathrm{logit}(p)=\ln\frac{p}{1-p}$.

**5. Exemple détaillé**
Clic sur une bannière, $p=0{,}03$ : $\mathbb{E}=0{,}03$, $\mathrm{Var}=0{,}03\times0{,}97=0{,}0291$, $\sigma\approx0{,}171$.

**6. Application en Data Science**
Modèle de la cible en classification binaire ; la log-vraisemblance négative est la *binary cross-entropy*. *Dropout* : masques de Bernoulli.

**7. Notions à ne pas confondre**
Bernoulli (un essai) vs binomiale ($n$ essais) ; loi de Bernoulli vs loi de Rademacher ($\pm1$).

**8. Points essentiels à retenir**
Moyenne $p$, variance $p(1-p)$.

### 2.3.2 Loi binomiale (*Binomial distribution*)

**1. Définition**
$X\sim\mathcal{B}(n,p)$ : nombre de succès en $n$ essais de Bernoulli **indépendants** de même paramètre $p$.

**2. Intuition mathématique**
$\binom{n}{k}$ compte les positions possibles des $k$ succès ; chaque configuration a probabilité $p^k(1-p)^{n-k}$.

**3. Formule mathématique**

$$
\mathbb{P}(X=k)=\binom{n}{k}p^k(1-p)^{n-k},\ k=0,\dots,n;\qquad\mathbb{E}=np,\ \ \mathrm{Var}=np(1-p)
$$

$n$ : nombre d'essais ; $p$ : probabilité de succès.

**4. Propriétés importantes**
- $X=\sum_{i=1}^n B_i$ avec $B_i$ i.i.d. $\mathcal{B}(p)$.
- $\mathcal{B}(n_1,p)+\mathcal{B}(n_2,p)$ indépendantes $=\mathcal{B}(n_1+n_2,p)$.
- Mode : $\lfloor(n+1)p\rfloor$.
- Approximations : normale $\mathcal{N}(np,np(1-p))$ si $np$ et $n(1-p)$ sont grands (repère $\ge 5$ ou 10) ; Poisson si $n$ grand, $p$ petit.
- MGF : $(1-p+pe^t)^n$.

**5. Exemple détaillé**
$n=10$, $p=0{,}2$ : $\mathbb{P}(X=3)=120\times0{,}2^3\times0{,}8^7\approx0{,}2013$. $\mathbb{E}=2$, $\mathrm{Var}=1{,}6$. $\mathbb{P}(X\ge1)=1-0{,}8^{10}\approx0{,}8926$.

**6. Application en Data Science**
Nombre de conversions en test A/B, nombre d'erreurs sur un jeu de test (intervalle de confiance sur l'*accuracy*), vote de classifieurs.

**7. Notions à ne pas confondre**
Binomiale (avec remise, $p$ constant) vs hypergéométrique (sans remise) ; binomiale ($n$ fixé) vs géométrique ($n$ aléatoire).

**8. Points essentiels à retenir**
Conditions : $n$ fixé, indépendance, $p$ constant.

### 2.3.3 Loi géométrique (*Geometric distribution*)

**1. Définition**
Convention retenue : $X\sim\mathcal{G}(p)$ est le **nombre d'essais** jusqu'au premier succès inclus, $X\in\{1,2,\dots\}$, $0<p\le1$.

**2. Intuition mathématique**
$k-1$ échecs puis un succès : un temps d'attente discret.

**3. Formule mathématique**

$$
\mathbb{P}(X=k)=(1-p)^{k-1}p;\qquad\mathbb{E}=\frac1p,\ \ \mathrm{Var}=\frac{1-p}{p^2};\qquad\mathbb{P}(X>k)=(1-p)^k
$$

**4. Propriétés importantes**
- **Sans mémoire** : $\mathbb{P}(X>m+n\mid X>m)=\mathbb{P}(X>n)$ ; seule loi à support $\mathbb{N}^*$ ayant cette propriété.
- L'autre convention (nombre d'échecs $Y=X-1$) donne $\mathbb{E}[Y]=(1-p)/p$, même variance.
- La somme de $r$ géométriques i.i.d. suit une binomiale négative.

**5. Exemple détaillé**
$p=0{,}2$ : $\mathbb{P}(X=3)=0{,}8^2\times0{,}2=0{,}128$ ; $\mathbb{E}=5$ ; $\mathrm{Var}=20$ ; $\mathbb{P}(X>5)=0{,}8^5\approx0{,}3277$.

**6. Application en Data Science**
Modèle de rétention ou de *churn* en temps discret, nombre de tentatives avant succès, facteur d'actualisation en apprentissage par renforcement (horizon géométrique d'espérance $1/(1-\gamma)$).

**7. Notions à ne pas confondre**
Les deux conventions (vérifier celle de la bibliothèque : `scipy.stats.geom` compte les essais, `numpy` également) ; géométrique vs exponentielle (analogue continu).

**8. Points essentiels à retenir**
Espérance $1/p$ (en essais), absence de mémoire.

### 2.3.4 Loi de Poisson (*Poisson distribution*)

**1. Définition**
$X\sim\mathcal{P}(\lambda)$, $\lambda>0$ : nombre d'événements dans une fenêtre fixée, pour des événements survenant indépendamment à taux constant.

**2. Intuition mathématique**
Limite de la binomiale quand on découpe la fenêtre en une infinité d'instants, chacun avec une chance infime.

**3. Formule mathématique**

$$
\mathbb{P}(X=k)=e^{-\lambda}\frac{\lambda^k}{k!},\ k\in\mathbb{N};\qquad\mathbb{E}[X]=\mathrm{Var}(X)=\lambda
$$

$\lambda$ : nombre moyen d'événements par fenêtre.

**4. Propriétés importantes**
- $\mathcal{B}(n,p_n)\xrightarrow{d}\mathcal{P}(\lambda)$ si $np_n\to\lambda$.
- Somme de Poisson indépendantes : Poisson de paramètre $\sum\lambda_i$.
- Amincissement : en gardant chaque événement avec probabilité $q$, on obtient $\mathcal{P}(\lambda q)$.
- Processus de Poisson : temps inter-arrivées exponentiels de taux $\lambda$.
- $\lambda$ grand : $\approx\mathcal{N}(\lambda,\lambda)$.

**5. Exemple détaillé**
$\lambda=4$ appels/min : $\mathbb{P}(X=2)=8e^{-4}\approx0{,}1465$ ; $\mathbb{P}(X\le2)=13e^{-4}\approx0{,}2381$.

**6. Application en Data Science**
Régression de Poisson (lien log) pour les comptages, *traffic forecasting*, bootstrap de Poisson en *streaming*.

**7. Notions à ne pas confondre**
Si la variance empirique dépasse nettement la moyenne (surdispersion), préférer la binomiale négative.

**8. Points essentiels à retenir**
Événements rares, moyenne = variance.

### 2.3.5 Loi hypergéométrique (*Hypergeometric distribution*)

**1. Définition**
Population de $N$ éléments dont $K$ « succès » ; on en tire $n$ **sans remise** ; $X$ = nombre de succès tirés.

**2. Intuition mathématique**
Comptage de sous-ensembles équiprobables : choisir $k$ parmi les $K$ et $n-k$ parmi les $N-K$.

**3. Formule mathématique**

$$
\mathbb{P}(X=k)=\frac{\binom{K}{k}\binom{N-K}{n-k}}{\binom{N}{n}},\quad\max(0,n-N+K)\le k\le\min(n,K)
$$

Avec $p=K/N$ : $\mathbb{E}=np$, $\mathrm{Var}=np(1-p)\dfrac{N-n}{N-1}$.

**4. Propriétés importantes**
- $\frac{N-n}{N-1}$ : **correction de population finie**, inférieure à 1 dès $n>1$.
- Tirages échangeables mais dépendants.
- Si $N\to\infty$ avec $K/N\to p$ : convergence vers $\mathcal{B}(n,p)$ (repère pratique : $n/N<0{,}05$).

**5. Exemple détaillé**
$N=50$, $K=5$ défectueux, $n=10$ : $\mathbb{P}(X=0)=\binom{45}{10}/\binom{50}{10}\approx0{,}3106$ ; $\mathbb{E}=1$ ; $\mathrm{Var}=0{,}9\times40/49\approx0{,}735$.

**6. Application en Data Science**
Test exact de Fisher, analyse d'enrichissement (bio-informatique), contrôle qualité, échantillonnage sans remise.

**7. Notions à ne pas confondre**
Hypergéométrique (sans remise) vs binomiale (avec remise).

**8. Points essentiels à retenir**
Même espérance que la binomiale, variance plus faible.

### 2.3.6 Loi multinomiale (*Multinomial distribution*)

**1. Définition**
$n$ essais indépendants à $K$ modalités de probabilités $(p_1,\dots,p_K)$, $\sum p_k=1$ ; $\mathbf{X}=(X_1,\dots,X_K)$ compte les occurrences.

**2. Intuition mathématique**
La binomiale à $K$ issues : répartir $n$ objets dans $K$ cases.

**3. Formule mathématique**

$$
\mathbb{P}(\mathbf{X}=\mathbf{x})=\frac{n!}{x_1!\cdots x_K!}\prod_{k=1}^{K}p_k^{x_k},\qquad\sum_k x_k=n
$$

$\mathbb{E}[X_k]=np_k$, $\mathrm{Var}(X_k)=np_k(1-p_k)$, $\mathrm{Cov}(X_j,X_k)=-np_jp_k$ ($j\ne k$).

**4. Propriétés importantes**
- Marginales binomiales $\mathcal{B}(n,p_k)$.
- Covariances négatives (contrainte de somme) ; matrice de covariance de rang au plus $K-1$.
- $n=1$ : loi **catégorielle**.
- *Prior* conjugué : Dirichlet.

**5. Exemple détaillé**
$n=5$, $p=(0{,}5;0{,}3;0{,}2)$, $\mathbf{x}=(2,2,1)$ : coefficient $5!/(2!2!1!)=30$, probabilité $30\times0{,}25\times0{,}09\times0{,}2=0{,}135$.

**6. Application en Data Science**
Sacs de mots et Naive Bayes multinomial, LDA (*topic models*), entropie croisée multiclasse (loi catégorielle), test du χ².

**7. Notions à ne pas confondre**
Catégorielle (1 tirage) vs multinomiale ($n$ tirages) ; les frameworks nomment souvent « multinomial » un tirage catégoriel.

**8. Points essentiels à retenir**
Composantes dépendantes car leur somme vaut $n$.

### 2.3.7 Loi uniforme discrète (*Discrete uniform distribution*)

**1. Définition**
$X$ prend les valeurs $\{a,a+1,\dots,b\}$ avec la même probabilité ; $N=b-a+1$.

**2. Intuition mathématique**
Ignorance totale sur un ensemble fini : aucune valeur privilégiée.

**3. Formule mathématique**

$$
\mathbb{P}(X=k)=\frac1N;\qquad\mathbb{E}=\frac{a+b}{2},\quad\mathrm{Var}=\frac{N^2-1}{12}
$$

**4. Propriétés importantes**
- Maximise l'entropie ($\ln N$) parmi les lois sur $N$ points.
- La somme de deux uniformes indépendantes n'est pas uniforme (loi triangulaire).

**5. Exemple détaillé**
Dé : $a=1$, $b=6$ : $\mathbb{E}=3{,}5$, $\mathrm{Var}=35/12\approx2{,}917$.

**6. Application en Data Science**
Tirage de mini-batchs et de *folds*, bootstrap (rééchantillonnage uniforme des indices), *random search* sur hyperparamètres discrets.

**7. Notions à ne pas confondre**
Uniforme discrète (variance $(N^2-1)/12$) vs continue ($(b-a)^2/12$).

**8. Points essentiels à retenir**
Référence d'entropie maximale sur un ensemble fini.

### Comparatif : loi de Bernoulli vs loi binomiale

| Critère | Bernoulli $\mathcal{B}(p)$ | Binomiale $\mathcal{B}(n,p)$ |
|---|---|---|
| Objet | Un essai | Nombre de succès en $n$ essais |
| Support | $\{0,1\}$ | $\{0,\dots,n\}$ |
| PMF | $p^x(1-p)^{1-x}$ | $\binom{n}{x}p^x(1-p)^{n-x}$ |
| Espérance | $p$ | $np$ |
| Variance | $p(1-p)$ | $np(1-p)$ |
| Lien | Cas $n=1$ | Somme de $n$ Bernoulli i.i.d. |
| Usage | Label binaire d'un individu | Nombre de positifs d'un lot |

### Comparatif : loi binomiale vs loi de Poisson

| Critère | Binomiale $\mathcal{B}(n,p)$ | Poisson $\mathcal{P}(\lambda)$ |
|---|---|---|
| Paramètres | $n$, $p$ | $\lambda$ |
| Support | Borné $\{0,\dots,n\}$ | Infini $\mathbb{N}$ |
| Espérance / variance | $np$ / $np(1-p)$ | $\lambda$ / $\lambda$ |
| Contexte | Nombre d'essais connu | Occurrences dans un continuum |
| Dispersion | Variance < moyenne ($0<p\le1$) | Variance = moyenne |
| Lien | Tend vers Poisson si $n\to\infty$, $np\to\lambda$ | Approximation si $n$ grand, $p$ petit |

Exemple : pour $n=1000$, $p=0{,}003$, $\mathbb{P}(X=2)\approx0{,}2242$ (binomiale) contre $\approx0{,}2240$ avec $\lambda=3$ (Poisson).

## 2.4. Lois de probabilité continues

### 2.4.1 Loi uniforme continue (*Continuous uniform distribution*)

**1. Définition**
$X\sim\mathcal{U}(a,b)$, $a<b$ : densité constante sur $[a,b]$.

**2. Intuition mathématique**
La probabilité d'un sous-intervalle est proportionnelle à sa longueur.

**3. Formule mathématique**

$$
f(x)=\frac{1}{b-a}\mathbf{1}_{[a,b]}(x),\qquad F(x)=\frac{x-a}{b-a}\ (x\in[a,b])
$$

$\mathbb{E}=\dfrac{a+b}{2}$, $\mathrm{Var}=\dfrac{(b-a)^2}{12}$.

**4. Propriétés importantes**
- Transformation affine d'une uniforme : uniforme.
- Entropie différentielle $\ln(b-a)$, maximale parmi les densités à support $[a,b]$.
- $\mathcal{U}(0,1)$ est la source de tous les générateurs.

**5. Exemple détaillé**
$\mathcal{U}(0,10)$ : $\mathbb{P}(2<X<5)=0{,}3$ ; $\mathbb{E}=5$ ; $\mathrm{Var}=100/12\approx8{,}333$.

**6. Application en Data Science**
Initialisation uniforme des poids, *random search*, échantillonnage par inversion, bruit de quantification.

**7. Notions à ne pas confondre**
Un *prior* uniforme n'est pas « non informatif » après reparamétrisation.

**8. Points essentiels à retenir**
Densité $1/(b-a)$, variance $(b-a)^2/12$.

### 2.4.2 Loi normale ou gaussienne (*Normal / Gaussian distribution*)

**1. Définition**
$X\sim\mathcal{N}(\mu,\sigma^2)$, $\sigma>0$ (le second paramètre est la **variance**).

**2. Intuition mathématique**
Loi limite des sommes de nombreuses petites contributions indépendantes (TCL) ; à moyenne et variance fixées, c'est la loi d'entropie maximale.

**3. Formule mathématique**

$$
f(x)=\frac{1}{\sigma\sqrt{2\pi}}\exp\Big(-\frac{(x-\mu)^2}{2\sigma^2}\Big),\qquad x\in\mathbb{R}
$$

$\mathbb{E}=\mu$, $\mathrm{Var}=\sigma^2$, $M(t)=e^{\mu t+\sigma^2t^2/2}$. CDF standard $\Phi(z)=\int_{-\infty}^z\varphi(t)\,dt$, sans primitive élémentaire.

**4. Propriétés importantes**
- Standardisation : $Z=(X-\mu)/\sigma\sim\mathcal{N}(0,1)$ ; $\Phi(-z)=1-\Phi(z)$.
- $aX+b\sim\mathcal{N}(a\mu+b,a^2\sigma^2)$.
- Somme de normales **indépendantes** : $\mathcal{N}(\sum\mu_i,\sum\sigma_i^2)$.
- Règle 68-95-99,7 (valeurs $\approx$ 68,27 %, 95,45 %, 99,73 % à $1,2,3\,\sigma$).
- Quantile : $\mathbb{P}(\lvert Z\rvert\le1{,}96)\approx0{,}95$.
- Skewness 0, kurtosis 3.

**5. Exemple détaillé**
QI modélisé par $\mathcal{N}(100,15^2)$. $\mathbb{P}(X>130)=\mathbb{P}(Z>2)=1-\Phi(2)\approx0{,}02275$. Quantile 95 % : $100+1{,}645\times15\approx124{,}7$.

**6. Application en Data Science**
Bruit de la régression linéaire (MLE ⇔ moindres carrés), *priors* gaussiens (ridge), processus gaussiens, VAE, modèles de diffusion, initialisations.

**7. Notions à ne pas confondre**
$\mathcal{N}(\mu,\sigma^2)$ (notation) vs `scale`$=\sigma$ (bibliothèques) ; normalité des données vs normalité des résidus ou de la moyenne ; standardisation (ne rend pas gaussien) vs transformation de normalisation.

**8. Points essentiels à retenir**
Stable par transformation affine et somme indépendante ; queues fines, donc peu robuste aux valeurs extrêmes.

### 2.4.3 Loi exponentielle (*Exponential distribution*)

**1. Définition**
$X\sim\mathrm{Exp}(\lambda)$, **taux** $\lambda>0$ : durée d'attente jusqu'au prochain événement d'un processus de Poisson.

**2. Intuition mathématique**
Un système qui ne vieillit pas : le risque instantané de survenue est constant.

**3. Formule mathématique**

$$
f(x)=\lambda e^{-\lambda x},\quad F(x)=1-e^{-\lambda x},\quad x\ge0;\qquad\mathbb{E}=\frac1\lambda,\ \ \mathrm{Var}=\frac1{\lambda^2}
$$

**4. Propriétés importantes**
- Sans mémoire : $\mathbb{P}(X>s+t\mid X>s)=\mathbb{P}(X>t)$ (unique loi continue sur $\mathbb{R}_+$).
- Taux de hasard constant $h(t)=\lambda$.
- Médiane $\ln2/\lambda$.
- Minimum d'exponentielles indépendantes : $\mathrm{Exp}(\sum\lambda_i)$.
- $\mathrm{Exp}(\lambda)=\Gamma(1,\lambda)$.

**5. Exemple détaillé**
Durée de vie moyenne 5 ans ($\lambda=0{,}2$) : $\mathbb{P}(X>10)=e^{-2}\approx0{,}1353$ ; et $\mathbb{P}(X>15\mid X>5)$ vaut aussi $e^{-2}$.

**6. Application en Data Science**
Analyse de survie, files d'attente, fiabilité, temps entre requêtes.

**7. Notions à ne pas confondre**
Paramétrisation par le taux $\lambda$ vs l'échelle $1/\lambda$ (`numpy` et `scipy` attendent `scale`$=1/\lambda$) ; loi exponentielle vs **famille** exponentielle.

**8. Points essentiels à retenir**
Analogue continu de la géométrique.

### 2.4.4 Loi gamma (*Gamma distribution*)

**1. Définition**
$X\sim\Gamma(\alpha,\beta)$, forme $\alpha>0$, **taux** $\beta>0$, support $\mathbb{R}_+^*$.

**2. Intuition mathématique**
Pour $\alpha$ entier : temps d'attente du $\alpha$-ième événement d'un processus de Poisson de taux $\beta$ (loi d'Erlang).

**3. Formule mathématique**

$$
f(x)=\frac{\beta^\alpha}{\Gamma(\alpha)}x^{\alpha-1}e^{-\beta x},\quad x>0;\qquad\mathbb{E}=\frac\alpha\beta,\ \ \mathrm{Var}=\frac\alpha{\beta^2}
$$

$\Gamma(\alpha)=\int_0^\infty t^{\alpha-1}e^{-t}dt$, avec $\Gamma(n)=(n-1)!$.

**4. Propriétés importantes**
- Somme indépendante à même taux : $\Gamma(\alpha_1,\beta)+\Gamma(\alpha_2,\beta)=\Gamma(\alpha_1+\alpha_2,\beta)$.
- $cX\sim\Gamma(\alpha,\beta/c)$ pour $c>0$.
- $\Gamma(1,\beta)=\mathrm{Exp}(\beta)$ ; $\Gamma(k/2,1/2)=\chi^2_k$.
- *Prior* conjugué du taux de Poisson et de la précision gaussienne.

**5. Exemple détaillé**
3e appel avec 2 appels/min : $X\sim\Gamma(3,2)$, $\mathbb{E}=1{,}5$ min, $\mathrm{Var}=0{,}75$. $\mathbb{P}(X\le1)=1-e^{-2}(1+2+2)=1-5e^{-2}\approx0{,}3233$.

**6. Application en Data Science**
Modélisation de montants et durées positifs asymétriques (GLM gamma), inférence bayésienne sur des taux.

**7. Notions à ne pas confondre**
Fonction $\Gamma$ vs loi gamma ; taux $\beta$ vs échelle $\theta=1/\beta$.

**8. Points essentiels à retenir**
Généralise l'exponentielle et le χ².

### 2.4.5 Loi bêta (*Beta distribution*)

**1. Définition**
$X\sim\mathrm{Beta}(\alpha,\beta)$, $\alpha,\beta>0$, support $[0,1]$.

**2. Intuition mathématique**
Une loi **sur une probabilité** : $\alpha-1$ et $\beta-1$ jouent le rôle de succès et d'échecs virtuels.

**3. Formule mathématique**

$$
f(x)=\frac{x^{\alpha-1}(1-x)^{\beta-1}}{B(\alpha,\beta)},\quad B(\alpha,\beta)=\frac{\Gamma(\alpha)\Gamma(\beta)}{\Gamma(\alpha+\beta)}
$$

$\mathbb{E}=\dfrac{\alpha}{\alpha+\beta}$, $\mathrm{Var}=\dfrac{\alpha\beta}{(\alpha+\beta)^2(\alpha+\beta+1)}$. Mode $\dfrac{\alpha-1}{\alpha+\beta-2}$ si $\alpha,\beta>1$.

**4. Propriétés importantes**
- $\mathrm{Beta}(1,1)=\mathcal{U}(0,1)$.
- Conjuguée de Bernoulli/binomiale : après $s$ succès et $f$ échecs, $\mathrm{Beta}(\alpha+s,\beta+f)$.
- $1-X\sim\mathrm{Beta}(\beta,\alpha)$.
- Généralisation multivariée : Dirichlet.

**5. Exemple détaillé**
*Prior* $\mathrm{Beta}(2,2)$, 7 succès sur 10 : *posterior* $\mathrm{Beta}(9,5)$, moyenne $9/14\approx0{,}643$, mode $8/12\approx0{,}667$, écart-type $\approx0{,}124$.

**6. Application en Data Science**
Tests A/B bayésiens, *Thompson sampling*, lissage de taux de clic, *mixup*.

**7. Notions à ne pas confondre**
Loi bêta vs fonction bêta vs erreur de type II $\beta$ (Partie II).

**8. Points essentiels à retenir**
La loi naturelle d'une proportion inconnue.

### 2.4.6 Loi du khi-deux χ² (*Chi-squared distribution*)

**1. Définition**
Si $Z_1,\dots,Z_k$ sont i.i.d. $\mathcal{N}(0,1)$, $Q=\sum_{i=1}^kZ_i^2\sim\chi^2_k$ ($k$ degrés de liberté).

**2. Intuition mathématique**
Carré de la norme d'un vecteur gaussien standard en dimension $k$.

**3. Formule mathématique**

$$
f(x)=\frac{x^{k/2-1}e^{-x/2}}{2^{k/2}\,\Gamma(k/2)},\ x>0;\qquad\mathbb{E}=k,\ \ \mathrm{Var}=2k
$$

**4. Propriétés importantes**
- $\chi^2_k=\Gamma(k/2,\,1/2)$ ; additivité des degrés de liberté sous indépendance.
- **Cochran** : pour un échantillon gaussien, $(n-1)S^2/\sigma^2\sim\chi^2_{n-1}$ et $S^2\perp\bar X$.
- $k$ grand : $\approx\mathcal{N}(k,2k)$.

**5. Exemple détaillé**
Dé lancé 60 fois, effectifs $(8,12,9,11,6,14)$, attendus 10 : $\chi^2=\sum(O-E)^2/E=(4+4+1+1+16+16)/10=4{,}2$. Avec 5 ddl, le seuil à 5 % est $\approx11{,}07$ : pas de rejet. (La statistique suit la loi χ² **asymptotiquement**.)

**6. Application en Data Science**
Tests d'adéquation et d'indépendance, sélection de variables catégorielles, seuils de Mahalanobis pour les anomalies, intervalle sur une variance.

**7. Notions à ne pas confondre**
Loi χ² vs statistique de Pearson (approximativement χ²).

**8. Points essentiels à retenir**
Somme de carrés de gaussiennes standard.

### 2.4.7 Loi de Student (*Student's t-distribution*)

**1. Définition**
Si $Z\sim\mathcal{N}(0,1)$ et $V\sim\chi^2_\nu$ indépendantes, $T=Z/\sqrt{V/\nu}\sim t_\nu$.

**2. Intuition mathématique**
Une gaussienne dont l'échelle est incertaine : les queues sont plus épaisses.

**3. Formule mathématique**

$$
f(t)=\frac{\Gamma\big(\frac{\nu+1}{2}\big)}{\sqrt{\nu\pi}\,\Gamma\big(\frac\nu2\big)}\Big(1+\frac{t^2}{\nu}\Big)^{-\frac{\nu+1}{2}}
$$

$\mathbb{E}=0$ si $\nu>1$ ; $\mathrm{Var}=\nu/(\nu-2)$ si $\nu>2$.

**4. Propriétés importantes**
- Pour un échantillon i.i.d. gaussien : $\dfrac{\bar X-\mu}{S/\sqrt n}\sim t_{n-1}$.
- $t_\nu\to\mathcal{N}(0,1)$ quand $\nu\to\infty$ ; $t_1$ = Cauchy (sans espérance).
- $T^2\sim F(1,\nu)$.

**5. Exemple détaillé**
$n=10$, $\bar x=52$, $s=6$, $\mu_0=50$ : $t=2/(6/\sqrt{10})\approx1{,}054$ ; seuil bilatéral à 5 % : $t_{9;0,975}\approx2{,}262$ (contre 1,96 en normale).

**6. Application en Data Science**
Tests t et intervalles sur les coefficients de régression, régression robuste à bruit Student, noyau de **t-SNE**.

**7. Notions à ne pas confondre**
$t$ (variance estimée) vs $Z$ (variance connue).

**8. Points essentiels à retenir**
Indispensable pour les petits échantillons à variance inconnue.

### 2.4.8 Loi de Fisher-Snedecor F (*F-distribution*)

**1. Définition**
Si $U\sim\chi^2_{d_1}$ et $V\sim\chi^2_{d_2}$ indépendantes, $F=\dfrac{U/d_1}{V/d_2}\sim F(d_1,d_2)$.

**2. Intuition mathématique**
Rapport de deux estimations de variance : proche de 1 si les deux mesurent la même dispersion.

**3. Formule mathématique**

$$
f(x)=\frac{1}{B(\frac{d_1}{2},\frac{d_2}{2})}\Big(\frac{d_1}{d_2}\Big)^{d_1/2}x^{d_1/2-1}\Big(1+\frac{d_1}{d_2}x\Big)^{-\frac{d_1+d_2}{2}},\ x>0
$$

$\mathbb{E}=\dfrac{d_2}{d_2-2}$ ($d_2>2$) ; $\mathrm{Var}=\dfrac{2d_2^2(d_1+d_2-2)}{d_1(d_2-2)^2(d_2-4)}$ ($d_2>4$).

**4. Propriétés importantes**
- $1/F\sim F(d_2,d_1)$.
- $t_\nu^2=F(1,\nu)$.
- $d_1F\xrightarrow{d}\chi^2_{d_1}$ quand $d_2\to\infty$.

**5. Exemple détaillé**
ANOVA : carré moyen inter $=30$ (2 ddl), intra $=5$ (27 ddl) : $F=6$. Seuil $F_{0,95}(2,27)\approx3{,}354$ : rejet de l'égalité des moyennes ($p\approx0{,}007$).

**6. Application en Data Science**
ANOVA, test global de significativité d'une régression, comparaison de modèles emboîtés.

**7. Notions à ne pas confondre**
Loi F vs score F1 (métrique sans rapport).

**8. Points essentiels à retenir**
Rapport de χ² réduits ; sensible à la non-normalité pour le test d'égalité de variances.

### 2.4.9 Loi log-normale (*Log-normal distribution*)

**1. Définition**
$X$ est log-normale $\mathrm{LN}(\mu,\sigma^2)$ si $\ln X\sim\mathcal{N}(\mu,\sigma^2)$.

**2. Intuition mathématique**
Produit de nombreux facteurs positifs indépendants : TCL appliqué au logarithme.

**3. Formule mathématique**

$$
f(x)=\frac{1}{x\sigma\sqrt{2\pi}}\exp\Big(-\frac{(\ln x-\mu)^2}{2\sigma^2}\Big),\ x>0
$$

$\mathbb{E}=e^{\mu+\sigma^2/2}$, $\mathrm{Var}=(e^{\sigma^2}-1)e^{2\mu+\sigma^2}$, médiane $e^\mu$, mode $e^{\mu-\sigma^2}$.

**4. Propriétés importantes**
- Mode < médiane < moyenne (asymétrie à droite).
- Stable par produit indépendant.
- Tous les moments existent mais la MGF est infinie pour $t>0$.

**5. Exemple détaillé**
$\mu=0$, $\sigma=1$ : médiane 1, moyenne $e^{0{,}5}\approx1{,}649$, mode $e^{-1}\approx0{,}368$, variance $(e-1)e\approx4{,}671$.

**6. Application en Data Science**
Revenus, prix, latences. Modéliser $\ln y$ ; attention : $e^{\widehat{\ln y}}$ estime la **médiane**, pas la moyenne (correction $e^{\hat\sigma^2/2}$ sous normalité).

**7. Notions à ne pas confondre**
$\mu,\sigma$ sont les paramètres de $\ln X$, non la moyenne et l'écart-type de $X$.

**8. Points essentiels à retenir**
Positif, asymétrique, multiplicatif.

### 2.4.10 Loi de Weibull (*Weibull distribution*)

**1. Définition**
$X\sim\mathrm{Weibull}(k,\eta)$, forme $k>0$, échelle $\eta>0$, $x\ge0$.

**2. Intuition mathématique**
Exponentielle « déformée » autorisant un risque croissant ou décroissant avec l'âge.

**3. Formule mathématique**

$$
S(x)=\mathbb{P}(X>x)=e^{-(x/\eta)^k},\qquad h(x)=\frac{f(x)}{S(x)}=\frac{k}{\eta}\Big(\frac x\eta\Big)^{k-1}
$$

$\mathbb{E}=\eta\,\Gamma(1+1/k)$, $\mathrm{Var}=\eta^2\big[\Gamma(1+2/k)-\Gamma(1+1/k)^2\big]$.

**4. Propriétés importantes**
- $k<1$ : risque décroissant (mortalité infantile) ; $k=1$ : exponentielle de taux $1/\eta$ ; $k>1$ : usure.
- Loi des valeurs extrêmes pour des minima.
- $(X/\eta)^k\sim\mathrm{Exp}(1)$.

**5. Exemple détaillé**
$k=2$, $\eta=1000$ h : $S(500)=e^{-0{,}25}\approx0{,}7788$ ; $\mathbb{E}=1000\,\Gamma(1{,}5)\approx886{,}2$ h.

**6. Application en Data Science**
Maintenance prédictive, analyse de survie paramétrique, modélisation du *churn*.

**7. Notions à ne pas confondre**
Weibull vs gamma ; échelle $\eta$ vs moyenne.

**8. Points essentiels à retenir**
Le paramètre de forme $k$ gouverne l'évolution du risque.

### Comparatif : loi normale vs loi uniforme

| Critère | Normale $\mathcal{N}(\mu,\sigma^2)$ | Uniforme $\mathcal{U}(a,b)$ |
|---|---|---|
| Support | $\mathbb{R}$ | $[a,b]$ borné |
| Densité | En cloche | Constante |
| Moyenne / variance | $\mu$ / $\sigma^2$ | $(a+b)/2$ / $(b-a)^2/12$ |
| Excès de kurtosis | 0 | $-1{,}2$ |
| Entropie maximale sous | Moyenne et variance fixées | Support borné fixé |
| Valeurs extrêmes | Possibles, rares | Impossibles |
| Usage | Bruit, erreurs, *priors* | Tirages aléatoires, ignorance bornée |

## 2.5. Lois conjointes et distributions multivariées

### 2.5.1 Distribution conjointe et densité conjointe (*Joint distribution, joint density*)

**1. Définition**
La loi conjointe de $(X,Y)$ est la loi du vecteur aléatoire : $F_{X,Y}(x,y)=\mathbb{P}(X\le x,Y\le y)$. Elle s'exprime par une PMF $p(x,y)$ (discret) ou, si elle existe, une densité $f(x,y)$.

**2. Intuition mathématique**
Une « carte » de la masse dans le plan : elle contient les comportements individuels **et** la dépendance.

**3. Formule mathématique**

$$
\mathbb{P}\big((X,Y)\in A\big)=\iint_A f(x,y)\,dx\,dy,\quad f\ge0,\ \iint f=1,\quad f=\frac{\partial^2F}{\partial x\,\partial y}\ \text{(p.p.)}
$$

**4. Propriétés importantes**
- La conjointe détermine les marginales, pas l'inverse (rôle des **copules** : théorème de Sklar).
- $\mathbb{E}[g(X,Y)]=\iint g\,f$.
- $X$ et $Y$ à densité n'impliquent pas que $(X,Y)$ en ait une (cas $Y=X$).

**5. Exemple détaillé**
$f(x,y)=x+y$ sur $[0,1]^2$ : intégrale $=1$. $\mathbb{P}(X+Y\le1)=\int_0^1\int_0^{1-x}(x+y)\,dy\,dx=1/3$.

**6. Application en Data Science**
Un modèle **génératif** apprend $p(\mathbf{x},y)$ ou $p(\mathbf{x})$ ; en grande dimension, le fléau de la dimension impose des structures factorisées.

**7. Notions à ne pas confondre**
Conjointe vs marginales vs conditionnelle.

**8. Points essentiels à retenir**
La conjointe est l'information complète.

### 2.5.2 Distributions marginales (*Marginal distributions*)

**1. Définition**
Loi d'une composante seule, obtenue en éliminant les autres.

**2. Intuition mathématique**
Projection de la masse conjointe sur un axe (les « marges » d'un tableau).

**3. Formule mathématique**

$$
p_X(x)=\sum_y p(x,y),\qquad f_X(x)=\int_{\mathbb{R}}f(x,y)\,dy
$$

**4. Propriétés importantes**
- Linéarité : $\mathbb{E}[X+Y]$ ne dépend que des marginales.
- Mêmes marginales, conjointes différentes possibles.

**5. Exemple détaillé**
Table conjointe utilisée dans cette section :

| $p(x,y)$ | $Y=0$ | $Y=1$ | $p_X$ |
|---|---|---|---|
| $X=0$ | 0,4 | 0,1 | 0,5 |
| $X=1$ | 0,2 | 0,3 | 0,5 |
| $p_Y$ | 0,6 | 0,4 | 1 |

Pour $f(x,y)=x+y$ : $f_X(x)=x+1/2$.

**6. Application en Data Science**
Analyse univariée en EDA ; marginalisation des variables latentes (EM, VAE : $p(x)=\int p(x\mid z)p(z)\,dz$).

**7. Notions à ne pas confondre**
Marginale $p(x)$ vs conditionnelle $p(x\mid y)$.

**8. Points essentiels à retenir**
Marginaliser = sommer sur l'autre variable.

### 2.5.3 Distributions conditionnelles (*Conditional distributions*)

**1. Définition**
Loi de $Y$ quand $X=x$ : $p(y\mid x)=p(x,y)/p_X(x)$, pour $p_X(x)>0$ (ou densités, $f_X(x)>0$).

**2. Intuition mathématique**
Une « tranche » de la conjointe, renormalisée.

**3. Formule mathématique**

$$
f_{Y\mid X}(y\mid x)=\frac{f(x,y)}{f_X(x)},\qquad\mathbb{E}[Y\mid X=x]=\int y\,f_{Y\mid X}(y\mid x)\,dy
$$

**4. Propriétés importantes**
- $\mathbb{E}[Y\mid X]$ est une **variable aléatoire**, fonction de $X$.
- $\mathbb{E}[\mathbb{E}[Y\mid X]]=\mathbb{E}[Y]$.
- Bayes en densités : $f(x\mid y)=f(y\mid x)f_X(x)/f_Y(y)$.

**5. Exemple détaillé**
Table de §2.5.2 : $p(Y=1\mid X=0)=0{,}1/0{,}5=0{,}2$ et $p(Y=1\mid X=1)=0{,}3/0{,}5=0{,}6$. Donc $\mathbb{E}[\mathbb{E}[Y\mid X]]=0{,}5\times0{,}2+0{,}5\times0{,}6=0{,}4=\mathbb{E}[Y]$.

**6. Application en Data Science**
La régression estime $\mathbb{E}[Y\mid X]$, la classification $p(Y\mid X)$, la régression quantile des quantiles conditionnels.

**7. Notions à ne pas confondre**
$\mathbb{E}[Y\mid X=x]$ (nombre) vs $\mathbb{E}[Y\mid X]$ (v.a.).

**8. Points essentiels à retenir**
Apprendre un modèle supervisé = approcher une loi conditionnelle ou l'un de ses résumés.

### 2.5.4 Indépendance de variables aléatoires (*Independence of random variables*)

**1. Définition**
$X\perp Y$ si $\mathbb{P}(X\in A,Y\in B)=\mathbb{P}(X\in A)\,\mathbb{P}(Y\in B)$ pour tous boréliens $A,B$ (voir §2.1.5).

**2. Intuition mathématique**
Toutes les tranches conditionnelles sont identiques à la marginale.

**3. Formule mathématique**

$$
X\perp Y\iff F_{X,Y}(x,y)=F_X(x)F_Y(y)\iff f(x,y)=f_X(x)f_Y(y)\ \text{(p.p., si densités)}
$$

**4. Propriétés importantes**
- $g(X)\perp h(Y)$ pour toutes fonctions mesurables.
- Loi de $X+Y$ : **convolution** $f_{X+Y}(s)=\int f_X(x)f_Y(s-x)\,dx$.
- Une densité factorisable $g(x)h(y)$ exige aussi un support rectangulaire (produit).

**5. Exemple détaillé**
Table §2.5.2 : $p(0,0)=0{,}4\ne0{,}5\times0{,}6=0{,}3$ : dépendance. Pour deux $\mathcal{U}(0,1)$ indépendantes, la somme a la densité triangulaire sur $[0,2]$.

**6. Application en Data Science**
Hypothèse i.i.d. ; **ICA** cherche des composantes indépendantes ; tests d'indépendance ; fuite de données quand des observations dépendantes sont réparties entre *train* et *test*.

**7. Notions à ne pas confondre**
Indépendance vs non-corrélation (équivalentes dans le cas conjointement gaussien).

**8. Points essentiels à retenir**
Conjointe = produit des marginales.

### 2.5.5 Covariance et matrice de covariance (*Covariance matrix*)

**1. Définition**
Pour $\mathbf{X}\in\mathbb{R}^p$ à moments d'ordre 2 : $\Sigma=\mathrm{Cov}(\mathbf{X})=\mathbb{E}[(\mathbf{X}-\boldsymbol\mu)(\mathbf{X}-\boldsymbol\mu)^{\top}]$, $\Sigma_{ij}=\mathrm{Cov}(X_i,X_j)$ (covariance scalaire : §2.2.10).

**2. Intuition mathématique**
Ellipsoïde de dispersion : $\mathbf{a}^{\top}\Sigma\mathbf{a}$ est la variance dans la direction $\mathbf{a}$.

**3. Formule mathématique**

$$
\mathrm{Cov}(A\mathbf{X}+\mathbf{b})=A\,\Sigma A^{\top},\qquad S=\frac{1}{n-1}X_c^{\top}X_c
$$

$X_c\in\mathbb{R}^{n\times p}$ : données centrées par colonne.

**4. Propriétés importantes**
- Symétrique, **semi-définie positive** ; définie positive ssi aucune combinaison linéaire non nulle n'est constante p.s.
- $\mathrm{rg}(S)\le\min(p,n-1)$.
- Diagonale : variances.

**5. Exemple détaillé**
$\Sigma=\begin{pmatrix}4&2\\2&3\end{pmatrix}$, $\mathbf{a}=(1,-1)^{\top}$ : $\mathrm{Var}(X_1-X_2)=4+3-4=3$. Valeurs propres $(7\pm\sqrt{17})/2\approx5{,}562$ et $1{,}438$.

**6. Application en Data Science**
PCA (vecteurs propres de $\Sigma$), LDA/QDA, filtre de Kalman, *whitening*, régularisation de Ledoit-Wolf quand $p\approx n$.

**7. Notions à ne pas confondre**
Matrice de covariance vs matrice de Gram $XX^{\top}$ ($n\times n$) ; covariance vs précision $\Sigma^{-1}$.

**8. Points essentiels à retenir**
$\mathrm{Var}(\mathbf{a}^{\top}\mathbf{X})=\mathbf{a}^{\top}\Sigma\mathbf{a}\ge0$.

### 2.5.6 Corrélation (*Correlation*)

**1. Définition**
Matrice de corrélation $R=D^{-1}\Sigma D^{-1}$, $D=\mathrm{diag}(\sigma_1,\dots,\sigma_p)$ (coefficient scalaire : §2.2.10).

**2. Intuition mathématique**
Covariance des variables standardisées : une mesure sans unité.

**3. Formule mathématique**
$R_{ij}=\Sigma_{ij}/(\sigma_i\sigma_j)$, pour $\sigma_i,\sigma_j>0$.

**4. Propriétés importantes**
- Semi-définie positive, diagonale de 1, $\mathrm{tr}(R)=p$.
- Des coefficients deux à deux arbitraires ne forment pas forcément une matrice de corrélation valide.
- Corrélation **partielle** : liée à la précision $\Theta=\Sigma^{-1}$ par $\rho_{ij\cdot\text{reste}}=-\Theta_{ij}/\sqrt{\Theta_{ii}\Theta_{jj}}$.

**5. Exemple détaillé**
Matrice de §2.5.5 : $R_{12}=2/\sqrt{4\times3}\approx0{,}577$. Avec $\rho_{12}=\rho_{13}=0{,}9$, il faut $\rho_{23}\ge2\times0{,}81-1=0{,}62$.

**6. Application en Data Science**
*Heatmaps* d'EDA, filtrage de variables redondantes, PCA sur variables standardisées.

**7. Notions à ne pas confondre**
Corrélation marginale vs partielle.

**8. Points essentiels à retenir**
PCA sur $R$ si les échelles sont hétérogènes.

### 2.5.7 Loi normale multivariée (*Multivariate normal distribution*)

**1. Définition**
$\mathbf{X}\sim\mathcal{N}_p(\boldsymbol\mu,\Sigma)$ si toute combinaison linéaire $\mathbf{a}^{\top}\mathbf{X}$ est gaussienne (éventuellement dégénérée).

**2. Intuition mathématique**
Image affine d'un bruit blanc : $\mathbf{X}=\boldsymbol\mu+L\mathbf{Z}$ avec $LL^{\top}=\Sigma$. Lignes de niveau ellipsoïdales.

**3. Formule mathématique**
Si $\Sigma$ est définie positive :

$$
f(\mathbf{x})=\frac{1}{(2\pi)^{p/2}\lvert\Sigma\rvert^{1/2}}\exp\Big(-\tfrac12(\mathbf{x}-\boldsymbol\mu)^{\top}\Sigma^{-1}(\mathbf{x}-\boldsymbol\mu)\Big)
$$

$\lvert\Sigma\rvert$ : déterminant.

**4. Propriétés importantes**
- Marginales et conditionnelles gaussiennes. Pour des blocs $(1,2)$ :

$$
\mathbf{X}_1\mid\mathbf{X}_2=\mathbf{x}_2\sim\mathcal{N}\big(\boldsymbol\mu_1+\Sigma_{12}\Sigma_{22}^{-1}(\mathbf{x}_2-\boldsymbol\mu_2),\ \Sigma_{11}-\Sigma_{12}\Sigma_{22}^{-1}\Sigma_{21}\big)
$$

- Conjointement gaussiennes et non corrélées ⇒ indépendantes. Des marginales gaussiennes ne suffisent pas.
- $(\mathbf{X}-\boldsymbol\mu)^{\top}\Sigma^{-1}(\mathbf{X}-\boldsymbol\mu)\sim\chi^2_p$.

**5. Exemple détaillé**
$\boldsymbol\mu=\mathbf{0}$, $\Sigma=\begin{pmatrix}4&2\\2&3\end{pmatrix}$. Sachant $X_2=3$ : moyenne $\tfrac23\times3=2$, variance $4-4/3\approx2{,}667$. Pour $\mathbf{x}=(2,1)^{\top}$, $\lvert\Sigma\rvert=8$, distance de Mahalanobis au carré $=1$ et $f(\mathbf{x})=e^{-0{,}5}/(2\pi\sqrt8)\approx0{,}0341$.

**6. Application en Data Science**
GMM, LDA/QDA, processus gaussiens (le conditionnement ci-dessus **est** la prédiction), Kalman, VAE (reparamétrisation $\mathbf{z}=\boldsymbol\mu+L\boldsymbol\varepsilon$).

**7. Notions à ne pas confondre**
Vecteur gaussien vs vecteur à marginales gaussiennes.

**8. Points essentiels à retenir**
Famille close par transformation affine, marginalisation et conditionnement.

### 2.5.8 Transformation de variables aléatoires (*Change of variables*)

**1. Définition**
Détermination de la loi de $\mathbf{Y}=g(\mathbf{X})$ connaissant celle de $\mathbf{X}$.

**2. Intuition mathématique**
La probabilité se conserve ; si $g$ étire l'espace d'un facteur $\lvert\det J\rvert$, la densité est divisée d'autant.

**3. Formule mathématique**
Pour $g$ difféomorphisme $C^1$ entre ouverts de $\mathbb{R}^p$ :

$$
f_Y(\mathbf{y})=f_X\big(g^{-1}(\mathbf{y})\big)\,\big\lvert\det J_{g^{-1}}(\mathbf{y})\big\rvert
$$

$J_{g^{-1}}$ : matrice jacobienne de l'inverse.

**4. Propriétés importantes**
- Non injective : sommer sur toutes les branches inverses.
- Toujours disponible : méthode de la CDF, $F_Y(y)=\mathbb{P}(g(X)\le y)$.
- Discret : $p_Y(y)=\sum_{x:g(x)=y}p_X(x)$, sans jacobien.

**5. Exemple détaillé**
$X\sim\mathcal{U}(0,1)$, $Y=-\ln X/\lambda$ : $x=e^{-\lambda y}$, $\lvert dx/dy\rvert=\lambda e^{-\lambda y}$, donc $f_Y(y)=\lambda e^{-\lambda y}$ : $Y\sim\mathrm{Exp}(\lambda)$. Pour $Z\sim\mathcal{N}(0,1)$, $Z^2$ (deux branches) suit $\chi^2_1$.

**6. Application en Data Science**
*Normalizing flows* ($\log p(\mathbf{x})=\log p(\mathbf{z})-\log\lvert\det J_g(\mathbf{z})\rvert$), *reparameterization trick*, transformations de *features*.

**7. Notions à ne pas confondre**
Transformer la variable vs transformer la densité (le mode n'est pas invariant).

**8. Points essentiels à retenir**
Ne jamais oublier le jacobien pour les densités.

## 2.6. Inégalités et théorèmes fondamentaux

### 2.6.1 Inégalité de Markov (*Markov's inequality*)

**1. Définition**
Borne la queue d'une v.a. **positive** par son espérance.

**2. Intuition mathématique**
Si la moyenne est faible, les grandes valeurs ne peuvent pas être fréquentes.

**3. Formule mathématique**

$$
\mathbb{P}(X\ge a)\le\frac{\mathbb{E}[X]}{a},\qquad X\ge0\ \text{p.s.},\ a>0
$$

**4. Propriétés importantes**
- Preuve : $X\ge a\,\mathbf{1}_{X\ge a}$.
- Optimale sans autre hypothèse (atteinte par une loi à deux points).
- Appliquée à $\lvert X\rvert^k$ ou $e^{tX}$, elle donne Tchebychev et Chernoff.

**5. Exemple détaillé**
Latence positive de moyenne 100 ms : $\mathbb{P}(X\ge500)\le0{,}2$. Si la loi était exponentielle, la valeur exacte serait $e^{-5}\approx0{,}0067$.

**6. Application en Data Science**
Brique des preuves de concentration et de convergence (SGD, bornes PAC), garanties de SLA sans hypothèse de loi.

**7. Notions à ne pas confondre**
Borne (majorant) vs probabilité exacte.

**8. Points essentiels à retenir**
Très générale, souvent lâche.

### 2.6.2 Inégalité de Bienaymé-Tchebychev (*Chebyshev's inequality*)

**1. Définition**
Borne la probabilité de s'écarter de la moyenne en fonction de la variance.

**2. Intuition mathématique**
Variance faible ⇒ concentration autour de $\mu$.

**3. Formule mathématique**

$$
\mathbb{P}(\lvert X-\mu\rvert\ge\varepsilon)\le\frac{\sigma^2}{\varepsilon^2},\qquad\mathbb{P}(\lvert X-\mu\rvert\ge k\sigma)\le\frac1{k^2}
$$

pour $\sigma^2<\infty$, $\varepsilon>0$, $k>0$.

**4. Propriétés importantes**
- Markov appliqué à $(X-\mu)^2$.
- Informative seulement si $k>1$.
- Implique la loi faible des grands nombres.
- Sous bornitude, **Hoeffding** est bien plus fine : $\mathbb{P}(\lvert\bar X_n-\mu\rvert\ge\varepsilon)\le2e^{-2n\varepsilon^2/(b-a)^2}$ ($X_i\in[a,b]$ indépendantes).

**5. Exemple détaillé**
$k=2$ : borne $0{,}25$, contre $\approx0{,}0455$ pour une gaussienne. Estimer une proportion à $\pm0{,}05$ avec confiance 95 % : Tchebychev exige $n\ge0{,}25/(0{,}05\times0{,}05^2)=2000$ ; Hoeffding, $n\ge\ln40/0{,}005\approx737{,}8$, soit 738.

**6. Application en Data Science**
Tailles d'échantillon conservatrices, détection d'anomalies sans hypothèse de normalité, bornes de généralisation.

**7. Notions à ne pas confondre**
Tchebychev (toute loi) vs règle 68-95-99,7 (gaussienne).

**8. Points essentiels à retenir**
Au plus $1/k^2$ de la masse au-delà de $k$ écarts-types.

### 2.6.3 Inégalité de Jensen (*Jensen's inequality*)

**1. Définition**
Pour $\varphi$ convexe et $X$ intégrable, l'image de la moyenne est inférieure à la moyenne des images.

**2. Intuition mathématique**
La courbe d'une fonction convexe est sous ses cordes.

**3. Formule mathématique**

$$
\varphi\big(\mathbb{E}[X]\big)\le\mathbb{E}\big[\varphi(X)\big]
$$

Sens inversé si $\varphi$ est concave.

**4. Propriétés importantes**
- Égalité ssi $X$ est constante p.s. ou $\varphi$ affine sur le support (pour $\varphi$ strictement convexe : $X$ constante).
- Conséquences : $\mathbb{E}[X]^2\le\mathbb{E}[X^2]$ ; moyenne géométrique ≤ arithmétique ; $D_{\mathrm{KL}}\ge0$.
- Version conditionnelle valable.

**5. Exemple détaillé**
$X\in\{1,9\}$ équiprobable : $\sqrt{\mathbb{E}X}=\sqrt5\approx2{,}236\ge\mathbb{E}\sqrt X=2$ (concave).

**6. Application en Data Science**
ELBO (EM, VAE) : $\ln p(x)\ge\mathbb{E}_q[\ln p(x,z)-\ln q(z)]$. Ensembles : sous perte convexe, la perte de la prédiction moyenne ne dépasse pas la perte moyenne des modèles.

**7. Notions à ne pas confondre**
$\mathbb{E}[\ln X]$ vs $\ln\mathbb{E}[X]$.

**8. Points essentiels à retenir**
Convexe : $\varphi(\mathbb{E})\le\mathbb{E}(\varphi)$.

### 2.6.4 Loi faible des grands nombres (*Weak law of large numbers*)

**1. Définition**
Pour $X_i$ i.i.d. d'espérance finie $\mu$, la moyenne empirique $\bar X_n$ converge **en probabilité** vers $\mu$.

**2. Intuition mathématique**
Pour $n$ grand fixé, un écart notable à $\mu$ est très improbable.

**3. Formule mathématique**

$$
\forall\varepsilon>0,\quad\mathbb{P}(\lvert\bar X_n-\mu\rvert>\varepsilon)\xrightarrow[n\to\infty]{}0
$$

**4. Propriétés importantes**
- Preuve immédiate par Tchebychev si $\sigma^2<\infty$ (borne $\sigma^2/(n\varepsilon^2)$) ; le théorème de Khintchine n'exige que $\mathbb{E}\lvert X\rvert<\infty$.
- Fausse pour la loi de Cauchy : $\bar X_n$ reste Cauchy.
- Ne donne pas à elle seule la vitesse.

**5. Exemple détaillé**
Pièce équilibrée, $n=10\,000$, $\varepsilon=0{,}02$ : Tchebychev borne la probabilité d'écart par $0{,}25/(10^4\times4\cdot10^{-4})=0{,}0625$ (la valeur réelle est bien plus petite, de l'ordre de $6\times10^{-5}$).

**6. Application en Data Science**
Consistance du risque empirique et des estimateurs, Monte Carlo, stabilité des métriques sur grands jeux de test.

**7. Notions à ne pas confondre**
LGN (limite $\mu$) vs TCL (forme des fluctuations).

**8. Points essentiels à retenir**
La moyenne empirique est consistante.

### 2.6.5 Loi forte des grands nombres (*Strong law of large numbers*)

**1. Définition**
Sous les mêmes hypothèses (i.i.d., $\mathbb{E}\lvert X\rvert<\infty$), $\bar X_n$ converge **presque sûrement** vers $\mu$ (Kolmogorov).

**2. Intuition mathématique**
Pour presque toute trajectoire infinie, la suite des moyennes finit par rester près de $\mu$.

**3. Formule mathématique**

$$
\mathbb{P}\Big(\lim_{n\to\infty}\bar X_n=\mu\Big)=1
$$

**4. Propriétés importantes**
- Implique la loi faible.
- La réciproque d'intégrabilité est vraie : si $\bar X_n$ converge p.s. vers une limite finie (i.i.d.), alors $\mathbb{E}\lvert X\rvert<\infty$.
- **Glivenko-Cantelli** : $\sup_x\lvert\hat F_n(x)-F(x)\rvert\to0$ p.s.

**5. Exemple détaillé**
Estimation de $\mathbb{E}[U^2]$, $U\sim\mathcal{U}(0,1)$ : $\bar X_n\to1/3$ p.s. ; $\mathrm{Var}(U^2)=4/45$, d'où un écart-type de $\bar X_n$ d'environ $0{,}0030$ pour $n=10^4$.

**6. Application en Data Science**
Justifie qu'**une** exécution d'une simulation ou d'une chaîne de Markov (théorème ergodique) converge.

**7. Notions à ne pas confondre**
Forte (trajectoire par trajectoire) vs faible (à chaque $n$ séparément). Aucune n'implique de « compensation » des écarts passés : ils sont dilués.

**8. Points essentiels à retenir**
Fonde l'interprétation fréquentiste.

### 2.6.6 Théorème central limite (*Central Limit Theorem*)

**1. Définition**
Pour $X_i$ i.i.d. d'espérance $\mu$ et de variance $\sigma^2\in(0,\infty)$, la moyenne standardisée converge **en loi** vers $\mathcal{N}(0,1)$.

**2. Intuition mathématique**
Les détails de la loi d'origine s'effacent dans la somme : seules moyenne et variance subsistent.

**3. Formule mathématique**

$$
Z_n=\frac{\sqrt n\,(\bar X_n-\mu)}{\sigma}\xrightarrow{d}\mathcal{N}(0,1),\quad\text{soit}\quad\bar X_n\approx\mathcal{N}\Big(\mu,\frac{\sigma^2}{n}\Big)
$$

**4. Propriétés importantes**
- Vitesse (**Berry-Esseen**) : erreur sur la CDF $\le C\rho/(\sigma^3\sqrt n)$, $\rho=\mathbb{E}\lvert X-\mu\rvert^3$.
- « $n\ge30$ » est un repère, non une garantie (forte asymétrie, queues lourdes).
- Variance infinie : limites stables non gaussiennes.
- Multivarié : $\sqrt n(\bar{\mathbf{X}}_n-\boldsymbol\mu)\xrightarrow{d}\mathcal{N}(\mathbf{0},\Sigma)$.
- **Méthode delta** : $\sqrt n\,(g(\bar X_n)-g(\mu))\xrightarrow{d}\mathcal{N}(0,g'(\mu)^2\sigma^2)$ si $g'(\mu)\ne0$.

**5. Exemple détaillé**
100 lancers d'un dé ($\mu=3{,}5$, $\sigma^2=35/12$) : $\mathbb{P}(\bar X>3{,}8)\approx\mathbb{P}(Z>0{,}3/0{,}1708)=\mathbb{P}(Z>1{,}757)\approx0{,}0395$ (approximation, sans correction de continuité).

**6. Application en Data Science**
Intervalles de confiance, tests A/B, bruit approximativement gaussien du gradient de mini-batch (sous conditions), normalité asymptotique du MLE.

**7. Notions à ne pas confondre**
Le TCL ne dit pas que les **données** deviennent normales quand $n$ croît.

**8. Points essentiels à retenir**
Fluctuations de la moyenne en $\sigma/\sqrt n$.

### 2.6.7 Convergence en probabilité (*Convergence in probability*)

**1. Définition**
$X_n\xrightarrow{P}X$ si $\forall\varepsilon>0$, $\mathbb{P}(\lvert X_n-X\rvert>\varepsilon)\to0$.

**2. Intuition mathématique**
La proportion des mondes où $X_n$ est loin de $X$ s'évanouit.

**3. Formule mathématique**
Condition suffisante : $\mathbb{E}\lvert X_n-X\rvert^r\to0$ (convergence $L^r$, $r\ge1$).

**4. Propriétés importantes**
- Stable par fonction continue, somme, produit.
- p.s. ⇒ probabilité ⇒ loi ; $L^r$ ⇒ probabilité.
- De toute suite convergente en probabilité on extrait une sous-suite convergeant p.s.

**5. Exemple détaillé**
$X_n\in\{0,n\}$ avec $\mathbb{P}(X_n=n)=1/n$ : $X_n\xrightarrow{P}0$, mais $\mathbb{E}[X_n]=1$ pour tout $n$ : pas de convergence $L^1$.

**6. Application en Data Science**
Définition de la **consistance** d'un estimateur ($\hat\theta_n\xrightarrow{P}\theta$) et cadre PAC.

**7. Notions à ne pas confondre**
Consistance vs absence de biais ; convergence en probabilité vs convergence des espérances.

**8. Points essentiels à retenir**
Proximité des variables avec probabilité tendant vers 1.

### 2.6.8 Convergence en loi (*Convergence in distribution*)

**1. Définition**
$X_n\xrightarrow{d}X$ si $F_{X_n}(x)\to F_X(x)$ en tout point $x$ de **continuité** de $F_X$.

**2. Intuition mathématique**
Seules les distributions se rapprochent ; les variables peuvent vivre sur des espaces différents.

**3. Formule mathématique**
Équivalences (Portmanteau, Lévy) : $\mathbb{E}[g(X_n)]\to\mathbb{E}[g(X)]$ pour toute $g$ continue bornée ; $\varphi_{X_n}(t)\to\varphi_X(t)$ pour tout $t$.

**4. Propriétés importantes**
- **Slutsky** : $X_n\xrightarrow{d}X$, $Y_n\xrightarrow{P}c$ ⇒ $X_n+Y_n\xrightarrow{d}X+c$, $X_nY_n\xrightarrow{d}cX$.
- Théorème de l'image continue.
- Vers une constante, convergence en loi ⇔ en probabilité.

**5. Exemple détaillé**
$Z\sim\mathcal{N}(0,1)$, $X_n=-Z$ : chaque $X_n$ a la loi de $Z$, donc $X_n\xrightarrow{d}Z$, mais $\lvert X_n-Z\rvert=2\lvert Z\rvert$ ne tend pas vers 0.

**6. Application en Data Science**
TCL, lois asymptotiques des statistiques de test, convergence des chaînes MCMC vers la loi cible.

**7. Notions à ne pas confondre**
Convergence des CDF vs des densités (non impliquée).

**8. Points essentiels à retenir**
Le mode le plus faible.

### 2.6.9 Convergence presque sûre (*Almost sure convergence*)

**1. Définition**
$X_n\xrightarrow{\text{p.s.}}X$ si $\mathbb{P}(\{\omega:X_n(\omega)\to X(\omega)\})=1$.

**2. Intuition mathématique**
Convergence ponctuelle, sauf sur un ensemble de probabilité nulle.

**3. Formule mathématique**
**Borel-Cantelli** : si $\sum_n\mathbb{P}(\lvert X_n-X\rvert>\varepsilon)<\infty$ pour tout $\varepsilon>0$, alors $X_n\to X$ p.s.

**4. Propriétés importantes**
- Implique la convergence en probabilité, pas la réciproque.
- Stable par fonction continue.
- N'implique pas $L^1$ sans domination ou intégrabilité uniforme.

**5. Exemple détaillé**
$X_n$ indépendantes de loi $\mathcal{B}(1/n)$ : $X_n\xrightarrow{P}0$, mais $\sum1/n=\infty$, donc (second lemme de Borel-Cantelli) $X_n=1$ une infinité de fois p.s. : pas de convergence p.s. Avec $\mathcal{B}(1/n^2)$, elle a lieu.

**6. Application en Data Science**
Garanties de convergence de la SGD (conditions de Robbins-Monro $\sum\eta_t=\infty$, $\sum\eta_t^2<\infty$) et du Q-learning.

**7. Notions à ne pas confondre**
p.s. vs « sûrement » (pour tout $\omega$) ; p.s. vs en probabilité.

**8. Points essentiels à retenir**
p.s. ⇒ $P$ ⇒ $d$.

### Comparatif : convergence en loi vs convergence en probabilité

| Critère | En loi ($\xrightarrow{d}$) | En probabilité ($\xrightarrow{P}$) |
|---|---|---|
| Porte sur | Les distributions | Les variables elles-mêmes |
| Définition | $F_{X_n}(x)\to F_X(x)$ aux points de continuité | $\mathbb{P}(\lvert X_n-X\rvert>\varepsilon)\to0$ |
| Espace commun requis | Non | Oui |
| Force | Plus faible | Plus forte : implique $\xrightarrow{d}$ |
| Réciproque | Vraie si la limite est constante | — |
| Théorème type | TCL | Loi faible des grands nombres |
| Somme de deux suites | Pas stable en général (Slutsky si une limite constante) | Stable |

## 2.7. Applications en Data Science

### 2.7.1 Probabilités en classification (*Probabilistic classification*)

**1. Définition**
Estimer $\eta_k(\mathbf{x})=\mathbb{P}(Y=k\mid X=\mathbf{x})$, puis décider à partir de ces probabilités.

**2. Intuition mathématique**
Séparer l'**inférence** (quelle probabilité ?) de la **décision** (quelle action, à quel coût ?).

**3. Formule mathématique**
Classifieur de Bayes (perte 0-1) : $h^*(\mathbf{x})=\arg\max_k\eta_k(\mathbf{x})$. Avec coûts $c_{FP},c_{FN}$ (bonnes décisions gratuites), prédire 1 si :

$$
\eta_1(\mathbf{x})\ge\tau^*=\frac{c_{FP}}{c_{FP}+c_{FN}}
$$

**4. Propriétés importantes**
- Aucun classifieur n'a une erreur inférieure à l'**erreur de Bayes** $\mathbb{E}[1-\max_k\eta_k(X)]$.
- Calibration : $\mathbb{P}(Y=1\mid\hat p=q)=q$.
- *Log-loss* et score de Brier sont des règles de score strictement propres.
- Génératif : modélise $p(\mathbf{x}\mid y)p(y)$ ; discriminatif : $p(y\mid\mathbf{x})$ directement.

**5. Exemple détaillé**
Fraude : $c_{FN}=100$, $c_{FP}=5$ ⇒ $\tau^*=5/105\approx0{,}0476$. Une transaction à $\hat p=0{,}08$ est bloquée : coût attendu $0{,}92\times5=4{,}6$ contre $0{,}08\times100=8$ si on la laisse passer.

**6. Application en Data Science**
Choix du seuil, courbes ROC/PR, recalibration (Platt, isotonique, *temperature scaling*).

**7. Notions à ne pas confondre**
Score (ordonne) vs probabilité calibrée ; AUC élevée n'implique pas calibration.

**8. Points essentiels à retenir**
Le seuil 0,5 n'est optimal que pour des coûts symétriques (binaire).

### 2.7.2 Naive Bayes (*Naive Bayes classifier*)

**1. Définition**
Classifieur génératif supposant les *features* indépendantes **conditionnellement à la classe**.

**2. Intuition mathématique**
Chaque variable apporte un « vote » en log-vraisemblance, ajouté au *prior*.

**3. Formule mathématique**

$$
\hat y=\arg\max_k\Big[\ln\pi_k+\sum_{j=1}^p\ln p(x_j\mid y=k)\Big]
$$

$\pi_k$ : proportion de la classe $k$. Variantes : gaussien, Bernoulli, multinomial. Lissage de Laplace : $\hat\theta_{kw}=\dfrac{N_{kw}+\alpha}{N_k+\alpha V}$ ($N_{kw}$ : occurrences du mot $w$ en classe $k$ ; $N_k$ : total ; $V$ : taille du vocabulaire).

**4. Propriétés importantes**
- Entraînement en une passe, $O(np)$.
- Robuste en classement même si l'hypothèse est fausse ; probabilités souvent trop extrêmes.
- Frontière linéaire pour les versions multinomiale et Bernoulli.

**5. Exemple détaillé**
$\pi_{spam}=0{,}4$, $\pi_{ham}=0{,}6$ ; présence de « gratuit » : 0,6 / 0,1 ; de « réunion » : 0,05 / 0,4. Les deux mots présents : spam $=0{,}4\times0{,}6\times0{,}05=0{,}012$ ; ham $=0{,}6\times0{,}1\times0{,}4=0{,}024$. $\mathbb{P}(\text{spam}\mid\mathbf{x})=0{,}012/0{,}036=1/3$.

**6. Application en Data Science**
*Baseline* en classification de textes, filtrage anti-spam, flux de données.

**7. Notions à ne pas confondre**
Naive Bayes n'est pas une « inférence bayésienne » complète (paramètres ponctuels) ; vs réseau bayésien (dépendances générales).

**8. Points essentiels à retenir**
Sommer des logs ; toujours lisser les comptes nuls.

### 2.7.3 Modèles probabilistes (*Probabilistic models*)

**1. Définition**
Famille de lois $\{p_\theta:\theta\in\Theta\}$ censée décrire le processus générateur des données.

**2. Intuition mathématique**
Une « histoire » de la fabrication des données, qu'on inverse pour inférer les inconnues.

**3. Formule mathématique**
Facteur graphique orienté : $p(x_1,\dots,x_d)=\prod_ip(x_i\mid\mathrm{pa}_i)$ ($\mathrm{pa}_i$ : parents). Modèle à variables latentes : $p_\theta(\mathbf{x})=\int p_\theta(\mathbf{x}\mid\mathbf{z})p(\mathbf{z})\,d\mathbf{z}$.

**4. Propriétés importantes**
- Identifiabilité : $p_\theta=p_{\theta'}\Rightarrow\theta=\theta'$ (les mélanges ne le sont qu'à permutation près).
- Familles exponentielles : $p(x\mid\eta)=h(x)\exp(\eta^{\top}T(x)-A(\eta))$, $\nabla A=\mathbb{E}[T]$.
- Incertitude **aléatorique** (irréductible) vs **épistémique** (réductible par plus de données).

**5. Exemple détaillé**
Mélange $0{,}3\,\mathcal{N}(0,1)+0{,}7\,\mathcal{N}(3,1)$ en $x=1$ : contributions $0{,}3\times0{,}2420=0{,}0726$ et $0{,}7\times0{,}0540=0{,}0378$ ; responsabilité de la composante 1 $\approx0{,}658$ (étape E de l'algorithme EM).

**6. Application en Data Science**
GMM, HMM, LDA, réseaux bayésiens, VAE, modèles de diffusion, modèles de langage.

**7. Notions à ne pas confondre**
Modèle probabiliste vs algorithme d'inférence ; génératif vs discriminatif.

**8. Points essentiels à retenir**
Les hypothèses sont explicites, donc vérifiables.

### 2.7.4 Maximum de vraisemblance (*Maximum Likelihood Estimation, MLE*)

**1. Définition**
Choisir le paramètre qui rend les données observées les plus vraisemblables dans le modèle.

**2. Intuition mathématique**
La vraisemblance $L(\theta)$ est $p_\theta(\text{données})$ lue comme fonction de $\theta$, données fixées ; ce n'est **pas** une loi sur $\theta$.

**3. Formule mathématique**
Pour $x_1,\dots,x_n$ i.i.d. :

$$
\hat\theta_{\text{MLE}}=\arg\max_{\theta\in\Theta}\ell(\theta),\qquad\ell(\theta)=\sum_{i=1}^n\ln p_\theta(x_i)
$$

Condition du premier ordre (optimum intérieur, $\ell$ dérivable) : score $\nabla_\theta\ell(\theta)=0$. Information de Fisher par observation :

$$
I(\theta)=\mathbb{E}\big[\nabla\ln p_\theta(X)\,\nabla\ln p_\theta(X)^{\top}\big]=-\mathbb{E}\big[\nabla^2\ln p_\theta(X)\big]
$$

(seconde égalité sous conditions de régularité).

**4. Propriétés importantes**
- Sous régularité, identifiabilité et modèle bien spécifié : consistant ; $\sqrt n(\hat\theta-\theta_0)\xrightarrow{d}\mathcal{N}(0,I(\theta_0)^{-1})$ ; asymptotiquement efficace (borne de Cramér-Rao).
- **Invariance** : le MLE de $g(\theta)$ est $g(\hat\theta)$.
- Peut être biaisé, ne pas exister ou ne pas être unique.
- Équivaut à minimiser $D_{\mathrm{KL}}(\hat p_{\text{data}}\,\Vert\,p_\theta)$ (cas discret), donc l'entropie croisée.
- Modèle mal spécifié : converge vers la loi du modèle la plus proche au sens KL.

**5. Exemple détaillé**
- Bernoulli, $k=7$ succès sur $n=10$ : $\ell(p)=k\ln p+(n-k)\ln(1-p)$ ; $\ell'(p)=0$ ⇒ $\hat p=k/n=0{,}7$. Erreur standard asymptotique $\sqrt{\hat p(1-\hat p)/n}\approx0{,}145$.
- Gaussienne, données $(2,4,4,6,9)$ : $\hat\mu=\bar x=5$ ; $\hat\sigma^2=\frac1n\sum(x_i-\bar x)^2=28/5=5{,}6$ (biaisé ; la version sans biais vaut $28/4=7$).

**6. Application en Data Science**
Presque toutes les pertes usuelles sont des log-vraisemblances négatives : MSE (bruit gaussien), MAE (bruit de Laplace), entropie croisée (Bernoulli/catégorielle), perte de Poisson. EM réalise le MLE (local) en présence de variables latentes.

**7. Notions à ne pas confondre**
Vraisemblance vs probabilité *a posteriori* ; MLE vs estimateur sans biais.

**8. Points essentiels à retenir**
Maximiser la log-vraisemblance ; risque de surapprentissage quand les données sont rares (0 succès ⇒ $\hat p=0$).

### 2.7.5 Estimation bayésienne (*Bayesian estimation*)

**1. Définition**
Traiter $\theta$ comme une v.a. de loi *a priori* $p(\theta)$ et calculer sa loi *a posteriori* sachant les données $D$.

**2. Intuition mathématique**
Le résultat n'est pas un point mais une **distribution** de valeurs plausibles.

**3. Formule mathématique**

$$
p(\theta\mid D)=\frac{p(D\mid\theta)\,p(\theta)}{\int p(D\mid\theta')\,p(\theta')\,d\theta'},\qquad p(x_{new}\mid D)=\int p(x_{new}\mid\theta)\,p(\theta\mid D)\,d\theta
$$

La seconde formule (prédictive *a posteriori*) suppose $x_{new}\perp D\mid\theta$.

**4. Propriétés importantes**
- La moyenne *a posteriori* minimise la perte quadratique attendue ; la médiane, la perte absolue ; le mode, la perte 0-1 (cas discret).
- **Conjugaison** : Beta-Bernoulli, Dirichlet-multinomiale, Gamma-Poisson, gaussienne-gaussienne.
- L'influence du *prior* s'efface quand $n\to\infty$ (Bernstein-von Mises, sous conditions).
- Sans conjugaison : MCMC, inférence variationnelle, Laplace.

**5. Exemple détaillé**
*Prior* $\mathrm{Beta}(2,2)$, 7 succès sur 10 ⇒ $\mathrm{Beta}(9,5)$ (§2.4.5). Moyenne $9/14\approx0{,}643=\frac{4}{14}\times0{,}5+\frac{10}{14}\times0{,}7$ : compromis entre *prior* et MLE. Intervalle de crédibilité équi-queues à 95 % $\approx[0{,}386;\,0{,}861]$.

**6. Application en Data Science**
Tests A/B bayésiens, optimisation bayésienne d'hyperparamètres, réseaux de neurones bayésiens, *Thompson sampling*.

**7. Notions à ne pas confondre**
Intervalle de crédibilité vs intervalle de confiance.

**8. Points essentiels à retenir**
*Posterior* ∝ vraisemblance × *prior* ; on moyenne sur l'incertitude au lieu d'optimiser.

### 2.7.6 Maximum a posteriori (*MAP*)

**1. Définition**
Mode de la loi *a posteriori*.

**2. Intuition mathématique**
Un MLE pénalisé par la plausibilité *a priori* du paramètre.

**3. Formule mathématique**

$$
\hat\theta_{\text{MAP}}=\arg\max_\theta\big[\ln p(D\mid\theta)+\ln p(\theta)\big]
$$

**4. Propriétés importantes**
- *Prior* gaussien $\mathcal{N}(0,\tau^2I)$ ⇒ pénalité $\frac{1}{2\tau^2}\Vert\theta\Vert_2^2$ (**ridge**) ; *prior* de Laplace de paramètre d'échelle $b$ ⇒ $\frac1b\Vert\theta\Vert_1$ (**lasso**).
- Pour la régression $y=\mathbf{x}^{\top}\mathbf{w}+\varepsilon$, $\varepsilon\sim\mathcal{N}(0,\sigma^2)$, et la perte $\Vert\mathbf{y}-X\mathbf{w}\Vert_2^2+\lambda\Vert\mathbf{w}\Vert_2^2$ : $\lambda=\sigma^2/\tau^2$.
- *Prior* constant ⇒ MAP = MLE.
- **Non invariant** par reparamétrisation (contrairement au MLE).

**5. Exemple détaillé**
*Prior* $\mathrm{Beta}(2,2)$, 7/10 : $\hat p_{\text{MAP}}=(7+2-1)/(10+4-2)=8/12\approx0{,}667$ (MLE : 0,7). Avec 0 succès sur 3 : MAP $=1/5=0{,}2$ au lieu de 0.

**6. Application en Data Science**
*Weight decay*, régularisation L1/L2, lissage de Laplace (MAP sous *prior* Dirichlet à paramètres $\alpha+1$).

**7. Notions à ne pas confondre**
MAP (mode) vs moyenne *a posteriori* vs inférence bayésienne complète.

**8. Points essentiels à retenir**
Régulariser revient souvent à poser un *prior*.

### Comparatif : MLE vs MAP

| Critère | MLE | MAP |
|---|---|---|
| Objectif | $\max\ln p(D\mid\theta)$ | $\max\ln p(D\mid\theta)+\ln p(\theta)$ |
| *Prior* | Aucun | Explicite |
| Statut de $\theta$ | Constante inconnue | Variable aléatoire |
| Petits échantillons | Surapprentissage possible | Régularisé |
| $n$ grand | Les deux coïncident asymptotiquement (sous régularité, *prior* positif près de $\theta_0$) | idem |
| Reparamétrisation | Invariant | Non invariant |
| Analogue ML | Perte non pénalisée | Perte + régularisation |
| Sortie | Point | Point (pas d'incertitude) |

### 2.7.7 Probabilités dans la régression logistique (*Logistic regression*)

**1. Définition**
Modèle discriminatif : $Y\mid\mathbf{x}\sim\mathcal{B}(\sigma(\mathbf{w}^{\top}\mathbf{x}+b))$.

**2. Intuition mathématique**
Le **log-odds** est linéaire en $\mathbf{x}$ ; la sigmoïde le ramène dans $(0,1)$.

**3. Formule mathématique**

$$
p=\sigma(z)=\frac{1}{1+e^{-z}},\quad z=\mathbf{w}^{\top}\mathbf{x}+b,\quad\ln\frac{p}{1-p}=z
$$

$$
\mathrm{NLL}=-\sum_{i=1}^n\big[y_i\ln p_i+(1-y_i)\ln(1-p_i)\big],\qquad\nabla_{\mathbf{w}}\mathrm{NLL}=X^{\top}(\mathbf{p}-\mathbf{y})
$$

**4. Propriétés importantes**
- $\sigma'(z)=\sigma(z)(1-\sigma(z))$.
- NLL convexe, sans solution analytique générale.
- Données linéairement séparables : le MLE diverge ($\Vert\mathbf{w}\Vert\to\infty$) sans régularisation.
- $e^{w_j}$ : *odds ratio* pour une unité de $x_j$, autres variables fixées (interprétation détaillée en Partie II).
- Extension multiclasse : *softmax* $p_k=e^{z_k}/\sum_je^{z_j}$.

**5. Exemple détaillé**
$z=-3+0{,}8x$, $x=5$ : $z=1$, $p=\sigma(1)\approx0{,}7311$ ; perte si $y=1$ : $-\ln p\approx0{,}3133$, si $y=0$ : $\approx1{,}3133$. $e^{0{,}8}\approx2{,}226$.

**6. Application en Data Science**
*Scoring*, CTR, couche de sortie des réseaux de neurones.

**7. Notions à ne pas confondre**
Malgré son nom, c'est un modèle de classification ; logit vs probabilité.

**8. Points essentiels à retenir**
MLE Bernoulli + lien logit = entropie croisée.

### 2.7.8 Entropie et incertitude (*Entropy*)

**1. Définition**
Entropie de Shannon d'une v.a. discrète $X$ de loi $p$ : quantité moyenne d'information (« surprise ») apportée par une observation.

**2. Intuition mathématique**
L'information d'une issue est $-\log p(x)$ : nulle pour un événement certain, grande pour un événement rare, additive pour des événements indépendants. En base 2, $H$ est la longueur moyenne minimale de code (à moins d'un bit près pour un code préfixe symbole par symbole).

**3. Formule mathématique**

$$
H(X)=-\sum_{x\in\mathcal{X}}p(x)\log p(x)=\mathbb{E}[-\log p(X)],\qquad 0\log0:=0
$$

Base 2 : bits ; base $e$ : nats. Entropie conjointe et conditionnelle :

$$
H(X,Y)=H(X)+H(Y\mid X),\qquad H(Y\mid X)=\sum_xp(x)\,H(Y\mid X=x)
$$

Entropie croisée d'un modèle $q$ sous la vraie loi $p$ :

$$
H(p,q)=-\sum_xp(x)\log q(x)=H(p)+D_{\mathrm{KL}}(p\,\Vert\,q)
$$

(La notation $H(p,q)$ désigne ici l'entropie croisée, non l'entropie conjointe.)

**4. Propriétés importantes**
- $0\le H(X)\le\log\lvert\mathcal{X}\rvert$ ; 0 ssi $X$ est déterministe, maximum ssi uniforme.
- Concave en $p$.
- Conditionner ne peut pas augmenter l'entropie **en moyenne** : $H(Y\mid X)\le H(Y)$.
- $H(g(X))\le H(X)$.
- Entropie **différentielle** $h(X)=-\int f\ln f$ : peut être négative et dépend des unités. Gaussienne : $h=\frac12\ln(2\pi e\sigma^2)$ ; multivariée : $\frac12\ln\big((2\pi e)^p\lvert\Sigma\rvert\big)$.

**5. Exemple détaillé**
- Pièce équilibrée : $H=1$ bit. Pièce avec $p=0{,}9$ : $H=-0{,}9\log_20{,}9-0{,}1\log_20{,}1\approx0{,}469$ bit.
- Vraie loi $p=(0{,}5;0{,}5)$, modèle $q=(0{,}9;0{,}1)$ : $H(p,q)\approx1{,}737$ bits $=1+0{,}737$.
- Arbre de décision : nœud à 5+/5− ($H=1$), scindé en (4+,1−) et (1+,4−), chacun d'entropie $\approx0{,}722$. Gain d'information $=1-0{,}722=0{,}278$ bit.

**6. Application en Data Science**
Critère de découpe des arbres (ID3, C4.5), entropie croisée comme perte, *perplexity* des modèles de langage ($e^{H}$ en nats), bonus d'entropie en apprentissage par renforcement, *active learning*, principe du maximum d'entropie.

**7. Notions à ne pas confondre**
Entropie vs variance (l'entropie ignore la valeur numérique des modalités) ; entropie vs entropie croisée ; gain d'information vs indice de Gini $1-\sum p_k^2$.

**8. Points essentiels à retenir**
$H$ mesure l'incertitude ; minimiser l'entropie croisée revient à minimiser la KL, $H(p)$ étant constant.

### 2.7.9 Information mutuelle (*Mutual information*)

**1. Définition**
Réduction moyenne de l'incertitude sur $Y$ apportée par la connaissance de $X$.

**2. Intuition mathématique**
Distance (au sens KL) entre la loi conjointe et ce qu'elle serait sous indépendance. Elle capte **toute** dépendance, linéaire ou non.

**3. Formule mathématique**

$$
I(X;Y)=\sum_{x,y}p(x,y)\log\frac{p(x,y)}{p(x)\,p(y)}=D_{\mathrm{KL}}\big(p_{XY}\,\Vert\,p_X\otimes p_Y\big)
$$

$$
I(X;Y)=H(Y)-H(Y\mid X)=H(X)+H(Y)-H(X,Y)
$$

Intégrales et densités dans le cas continu.

**4. Propriétés importantes**
- Symétrique, $\ge0$, nulle ssi $X\perp Y$.
- Cas discret : $I(X;Y)\le\min(H(X),H(Y))$ ; $I(X;X)=H(X)$.
- **Inégalité de traitement des données** : si $X\to Y\to Z$ est une chaîne de Markov, $I(X;Z)\le I(X;Y)$.
- Invariante par bijections (bimesurables) de chaque variable.
- Gaussienne bivariée : $I=-\frac12\ln(1-\rho^2)$.

**5. Exemple détaillé**
Table de §2.5.2. $H(Y)=H(0{,}4)\approx0{,}971$ bit. $H(Y\mid X)=0{,}5\,H(0{,}2)+0{,}5\,H(0{,}6)\approx0{,}5\times0{,}722+0{,}5\times0{,}971=0{,}846$ bit. Donc $I\approx0{,}125$ bit.

**6. Application en Data Science**
Sélection de variables (filtre, mRMR), évaluation de clustering (NMI), *InfoNCE* en apprentissage contrastif (borne inférieure de $I$), *information bottleneck*.

**7. Notions à ne pas confondre**
Information mutuelle vs corrélation (§2.2.10) : pour $Y=X^2$, $\rho=0$ mais $I>0$. L'estimation empirique de $I$ sur variables continues est biaisée et sensible à la discrétisation.

**8. Points essentiels à retenir**
$I=0$ ⇔ indépendance.

### 2.7.10 Divergence de Kullback-Leibler (*KL divergence*)

**1. Définition**
Mesure de l'écart d'une loi $q$ par rapport à une loi de référence $p$, ou entropie relative.

**2. Intuition mathématique**
Surcoût moyen de codage quand on utilise un code optimisé pour $q$ alors que les données suivent $p$ ; aussi le log-rapport de vraisemblance moyen en faveur de $p$.

**3. Formule mathématique**

$$
D_{\mathrm{KL}}(p\,\Vert\,q)=\sum_xp(x)\log\frac{p(x)}{q(x)}\quad\text{ou}\quad\int p(x)\log\frac{p(x)}{q(x)}\,dx
$$

Finie seulement si $p$ est absolument continue par rapport à $q$ : $D=+\infty$ dès que $p>0$ là où $q=0$ sur un ensemble de masse positive.

**4. Propriétés importantes**
- **Inégalité de Gibbs** : $D\ge0$, égalité ssi $p=q$ p.p. (Jensen).
- Non symétrique, pas d'inégalité triangulaire : ce n'est pas une distance.
- Convexe en $(p,q)$ ; additive pour des lois produits.
- Invariante par bijection.
- *Forward* KL $D(p\Vert q)$, minimisée en $q$ : couvre les modes (MLE). *Reverse* KL $D(q\Vert p)$ : se concentre sur un mode (variationnel).
- Entre gaussiennes univariées :

$$
D\big(\mathcal{N}(\mu_1,\sigma_1^2)\,\Vert\,\mathcal{N}(\mu_2,\sigma_2^2)\big)=\ln\frac{\sigma_2}{\sigma_1}+\frac{\sigma_1^2+(\mu_1-\mu_2)^2}{2\sigma_2^2}-\frac12
$$

**5. Exemple détaillé**
$p=(0{,}5;0{,}5)$, $q=(0{,}9;0{,}1)$ : $D(p\Vert q)=0{,}5\log_2\tfrac{0{,}5}{0{,}9}+0{,}5\log_2\tfrac{0{,}5}{0{,}1}\approx0{,}737$ bit ; $D(q\Vert p)\approx0{,}531$ bit. Gaussiennes $\mathcal{N}(1,1)$ vs $\mathcal{N}(0,4)$ : $\ln2+2/8-0{,}5\approx0{,}443$ nat.

**6. Application en Data Science**
Entropie croisée, terme de régularisation des VAE, distillation de connaissances, contraintes de mise à jour en RL (TRPO, PPO), t-SNE, suivi de dérive (PSI, version symétrisée discrétisée).

**7. Notions à ne pas confondre**
KL vs **Jensen-Shannon** $\frac12D(p\Vert m)+\frac12D(q\Vert m)$, $m=\frac{p+q}{2}$ (symétrique, bornée par $\log2$) vs distance de Wasserstein (géométrique).

**8. Points essentiels à retenir**
Positive, asymétrique, $+\infty$ hors support.

### 2.7.11 Échantillonnage probabiliste (*Probabilistic sampling*)

**1. Définition**
Génération de réalisations (pseudo-)aléatoires suivant une loi cible $p$. (L'échantillonnage d'une **population** est traité en Partie II.)

**2. Intuition mathématique**
Transformer des uniformes en la loi voulue, directement ou par correction d'une loi plus simple.

**3. Formule mathématique**
- **Inversion** : $X=F^{-1}(U)$, $U\sim\mathcal{U}(0,1)$ (§2.2.5).
- **Rejet** : si $p(x)\le Mq(x)$, tirer $x\sim q$ et accepter avec probabilité $p(x)/(Mq(x))$ ; taux d'acceptation $1/M$ pour $p,q$ normalisées.
- **Metropolis-Hastings** : accepter $x'\sim q(\cdot\mid x)$ avec probabilité $\min\Big(1,\dfrac{\tilde p(x')\,q(x\mid x')}{\tilde p(x)\,q(x'\mid x)}\Big)$, $\tilde p\propto p$.

**4. Propriétés importantes**
- MH n'exige pas la constante de normalisation ; il produit des tirages **corrélés**, asymptotiquement de loi $p$ (sous irréductibilité et apériodicité).
- **Gibbs** : tirer chaque composante selon sa conditionnelle.
- **Ancestral** : suivre l'ordre du graphe (§2.7.3).
- Fixer la graine assure la reproductibilité.

**5. Exemple détaillé**
Inversion : $u=0{,}7$, $\lambda=2$ : $x=-\ln(0{,}3)/2\approx0{,}602$. Rejet : $p(x)=6x(1-x)$ (Beta(2,2)), $q$ uniforme, $M=1{,}5$ ⇒ acceptation $\approx66{,}7\,\%$.

**6. Application en Data Science**
MCMC bayésien, génération de texte (température $p_k\propto e^{z_k/T}$, *top-k*, *top-p*), diffusion, *negative sampling*, bootstrap.

**7. Notions à ne pas confondre**
Échantillonner d'une loi vs maximiser (*greedy decoding*).

**8. Points essentiels à retenir**
En grande dimension, le rejet s'effondre ; les méthodes MCMC prennent le relais, avec diagnostics de convergence.

### 2.7.12 Monte Carlo et simulation (*Monte Carlo methods*)

**1. Définition**
Approximation d'une espérance (donc d'une intégrale ou d'une probabilité) par une moyenne sur des tirages aléatoires.

**2. Intuition mathématique**
La loi des grands nombres utilisée comme algorithme.

**3. Formule mathématique**

$$
I=\mathbb{E}_p[g(X)]\approx\hat I_n=\frac1n\sum_{i=1}^ng(X_i),\quad X_i\stackrel{\text{iid}}{\sim}p,\qquad\mathrm{Var}(\hat I_n)=\frac{\mathrm{Var}(g(X))}{n}
$$

Échantillonnage préférentiel (*importance sampling*), si $q>0$ là où $gp\ne0$ :

$$
I=\mathbb{E}_q\Big[g(X)\,\frac{p(X)}{q(X)}\Big]
$$

**4. Propriétés importantes**
- Sans biais ; erreur $O(n^{-1/2})$, vitesse **indépendante de la dimension** (la constante peut en dépendre).
- TCL : intervalle approché $\hat I_n\pm1{,}96\,s/\sqrt n$ (variance finie).
- Réduction de variance : variables de contrôle, antithétiques, stratification.
- Diviser l'erreur par 10 exige 100 fois plus de tirages.

**5. Exemple détaillé**
Estimation de $\pi$ : $g=4\cdot\mathbf{1}_{u^2+v^2\le1}$, $(u,v)$ uniforme sur $[0,1]^2$. $\mathrm{Var}(g)=\pi(4-\pi)\approx2{,}697$ ; pour $n=10^4$, erreur standard $\approx0{,}0164$. Si 7 860 points tombent dans le quart de disque : $\hat\pi=3{,}144$.

**6. Application en Data Science**
MC *dropout*, gradients de politique (REINFORCE), gradient stochastique, simulation de risque, tests par permutation, valeurs de Shapley approchées.

**7. Notions à ne pas confondre**
Monte Carlo (tirages indépendants) vs MCMC (dépendants) vs quasi-Monte Carlo (suites déterministes à faible discrépance).

**8. Points essentiels à retenir**
Toujours rapporter l'erreur standard avec l'estimation.

---

# PARTIE II — STATISTIQUES

## 3.1. Statistiques descriptives

Fil rouge numérique de la section : l'échantillon $\mathbf{x}=(4,5,7,8,8,10,12,18)$, $n=8$ (temps de réponse en ms).

### 3.1.1 Population, échantillon, individu et variable statistique (*population, sample, unit, variable*)

**1. Définition**
La **population** $\mathcal{U}$ est l'ensemble des unités visées par l'étude ; un **individu** (unité statistique) en est un élément $u\in\mathcal{U}$ ; un **échantillon** est une suite $(u_1,\dots,u_n)$ d'unités observées. Une **variable statistique** est une application $X:\mathcal{U}\to\mathcal{M}$, où $\mathcal{M}$ est l'ensemble des modalités ou valeurs.

**2. Intuition mathématique**
La description résume ce qui a été observé ; l'inférence (§3.2) remonte de l'échantillon à la population ou au mécanisme qui l'a engendré. Un individu correspond à une ligne du tableau, une variable à une colonne.

**3. Formule mathématique**

$$x_i = X(u_i),\qquad i=1,\dots,n,\qquad \hat F_n(t)=\frac1n\sum_{i=1}^n \mathbf{1}\{x_i\le t\}$$

$\hat F_n$ est la fonction de répartition empirique ; elle est définie dès que les valeurs sont ordonnées.

**4. Propriétés importantes**
- Un recensement observe toute la population ; il n'élimine ni les erreurs de mesure ni la non-réponse.
- Sous tirage i.i.d. selon $F$, $\sup_t\lvert\hat F_n(t)-F(t)\rvert\to 0$ presque sûrement (Glivenko-Cantelli).
- La population peut être finie (clients d'une base) ou conceptuellement infinie (toutes les mesures possibles d'un capteur).

**5. Exemple détaillé**
Étude de latence : population = toutes les requêtes du mois ; individu = une requête ; échantillon = 8 requêtes tirées ; variable = temps de réponse. $\hat F_8(8)=5/8=0{,}625$ : 62,5 % des requêtes observées durent au plus 8 ms.

**6. Application en Data Science**
Le choix de l'unité (utilisateur, session, transaction) conditionne le découpage train/test : des lignes d'un même utilisateur des deux côtés produisent une fuite d'information (*data leakage*).

**7. Notions à ne pas confondre**
Individu statistique n'implique pas personne ; variable statistique (observée sur des unités) et variable aléatoire (§2.2, modèle mathématique) ; base de sondage (liste effectivement accessible) et population cible.

**8. Points essentiels à retenir**
Définir population, unité et variable avant tout calcul ; l'unité d'analyse détermine l'hypothèse d'indépendance.

### 3.1.2 Types de variables : qualitatives, quantitatives, discrètes, continues (*categorical / numerical, discrete / continuous*)

**1. Définition**
Une variable est **qualitative** si ses modalités sont des catégories : **nominale** (sans ordre) ou **ordinale** (ordonnée). Elle est **quantitative** si ses valeurs sont numériques et que les opérations arithmétiques ont un sens : **discrète** (ensemble fini ou dénombrable) ou **continue** (valeurs dans un intervalle).

**2. Intuition mathématique**
Le type est fixé par les transformations qui préservent l'information : bijection quelconque (nominale), croissante (ordinale), affine $ax+b$, $a>0$ (échelle d'intervalle), linéaire $ax$, $a>0$ (échelle de rapport).

**3. Formule mathématique**
Encodage indicateur (*one-hot*) d'une variable à $K$ modalités $c_1,\dots,c_K$ :

$$\phi(x)=\big(\mathbf{1}\{x=c_1\},\dots,\mathbf{1}\{x=c_K\}\big)^{\top}\in\{0,1\}^K,\qquad \sum_{k=1}^K\phi_k(x)=1$$

**4. Propriétés importantes**

| Type | Opérations licites | Résumés pertinents |
|---|---|---|
| Nominale | $=,\neq$ | mode, fréquences |
| Ordinale | $+$ ordre | médiane, quantiles, rangs |
| Intervalle (°C) | $+$ différences | moyenne, écart-type |
| Rapport (kg, ms) | $+$ quotients | coefficient de variation, moyenne géométrique |

La continuité est une propriété du modèle : toute mesure est enregistrée avec une précision finie.

**5. Exemple détaillé**
Code postal : chiffres, mais nominal. Satisfaction de 1 à 5 : ordinale (l'écart 1→2 n'est pas garanti égal à 4→5). Nombre d'achats : discrète. Durée : continue, échelle de rapport. Avec la couleur $\in\{\text{rouge, vert, bleu}\}$, « vert » est encodé $(0,1,0)$.

**6. Application en Data Science**
Encodage (one-hot, ordinal, *target encoding*, embeddings), choix de la perte (entropie croisée pour une cible catégorielle, quadratique pour une cible continue, Poisson pour un comptage) et du test (§3.3). Dans un modèle linéaire avec constante, on supprime une indicatrice pour éviter la colinéarité parfaite.

**7. Notions à ne pas confondre**
Type de stockage (`int`, `float`) et type statistique ; ordinale et discrète quantitative ; discrétisation d'une variable continue (perte d'information) et variable naturellement discrète.

**8. Points essentiels à retenir**
L'échelle de mesure détermine les résumés, les encodages et les tests admissibles.

### 3.1.3 Tableaux de fréquences, fréquences absolue et relative (*frequency table, absolute / relative frequency*)

**1. Définition**
Pour des modalités ou classes $C_1,\dots,C_K$ formant une partition, la **fréquence absolue** (effectif) $n_k$ est le nombre d'observations dans $C_k$ ; la **fréquence relative** est $f_k=n_k/n$. Le **tableau de fréquences** les rassemble, avec les cumuls si les classes sont ordonnées.

**2. Intuition mathématique**
C'est la distribution empirique : $f_k$ estime $\mathbb{P}(X\in C_k)$.

**3. Formule mathématique**

$$n_k=\sum_{i=1}^n\mathbf{1}\{x_i\in C_k\},\quad f_k=\frac{n_k}{n},\quad F_k=\sum_{j\le k}f_j,\quad d_k=\frac{f_k}{a_k}$$

$a_k$ est l'amplitude de la classe et $d_k$ la densité (hauteur d'un histogramme d'aire totale 1).

**4. Propriétés importantes**
- $\sum_k n_k=n$, $\sum_k f_k=1$, $F_K=1$.
- Sous i.i.d., $\mathbb{E}[f_k]=p_k$ et $\mathrm{Var}(f_k)=p_k(1-p_k)/n$ ; le vecteur $(n_1,\dots,n_K)$ est multinomial (§2.3).
- L'aspect d'un histogramme dépend des classes (règle de Freedman-Diaconis : largeur $\approx 2\,\mathrm{IQR}\,n^{-1/3}$).

**5. Exemple détaillé**

| Classe | $n_k$ | $f_k$ | $F_k$ | $d_k$ (par ms) |
|---|---|---|---|---|
| $[4,8[$ | 3 | 0,375 | 0,375 | 0,09375 |
| $[8,12[$ | 3 | 0,375 | 0,750 | 0,09375 |
| $[12,16[$ | 1 | 0,125 | 0,875 | 0,03125 |
| $[16,20[$ | 1 | 0,125 | 1 | 0,03125 |

La moyenne reconstruite par les centres de classes vaut $(3\cdot6+3\cdot10+14+18)/8=10$, contre 9 sur les données brutes : le regroupement introduit une approximation.

**6. Application en Data Science**
Diagnostic du déséquilibre des classes, repérage des catégories rares, *binning*, histogrammes des algorithmes de boosting, détection de dérive (PSI, khi-deux).

**7. Notions à ne pas confondre**
Fréquence relative (observée) et probabilité (théorique) ; histogramme (variable continue, aire proportionnelle) et diagramme en barres (catégories) ; densité $d_k$ et proportion $f_k$.

**8. Points essentiels à retenir**
Avec des classes d'amplitudes inégales, représenter la densité, non l'effectif.

### 3.1.4 Moyenne arithmétique et moyenne pondérée (*arithmetic mean, weighted mean*)

**1. Définition**
La moyenne arithmétique est la somme des valeurs divisée par $n$ ; la moyenne pondérée affecte à chaque valeur un poids $w_i\ge0$, avec $\sum_i w_i>0$.

**2. Intuition mathématique**
Centre de gravité des observations : les écarts positifs et négatifs s'y compensent. C'est la constante la plus proche des données au sens des moindres carrés.

**3. Formule mathématique**

$$\bar x=\frac1n\sum_{i=1}^n x_i,\qquad \bar x_w=\frac{\sum_i w_ix_i}{\sum_i w_i},\qquad \bar x=\arg\min_{c}\sum_i(x_i-c)^2$$

**4. Propriétés importantes**
- Linéarité : $\overline{ax+b}=a\bar x+b$ ; $\sum_i(x_i-\bar x)=0$.
- Agrégation : $\bar x=\sum_g (n_g/n)\,\bar x_g$.
- Point de rupture nul : une seule valeur arbitraire la déplace arbitrairement.
- $\bar X$ est sans biais pour $\mu=\mathbb{E}[X]$, de variance $\sigma^2/n$ (i.i.d., variance finie).
- Pour des données positives : harmonique $\le$ géométrique $\le$ arithmétique.

**5. Exemple détaillé**
$\bar x=72/8=9$ ms. Sans la valeur 18 : $54/7\approx7{,}71$ ms. Moyenne pondérée de notes 12, 15, 9 (coefficients 2, 3, 5) : $(24+45+45)/10=11{,}4$, contre 12 sans pondération.

**6. Application en Data Science**
Risque empirique (moyenne des pertes), prédiction d'une feuille d'arbre de régression, centroïdes de k-means, *mini-batch gradient*, pondération de classes ou par probabilité d'inclusion inverse (§3.2).

**7. Notions à ne pas confondre**
Moyenne empirique $\bar x$ (aléatoire avant observation) et espérance $\mu$ (§2.2) ; moyenne des ratios et ratio des sommes ; moyenne de moyennes non pondérée et moyenne globale (paradoxe de Simpson).

**8. Points essentiels à retenir**
Optimale pour la perte quadratique, mais sensible aux valeurs extrêmes.

### 3.1.5 Médiane et mode (*median, mode*)

**1. Définition**
Avec les statistiques d'ordre $x_{(1)}\le\dots\le x_{(n)}$, la **médiane** sépare l'échantillon en deux moitiés. Le **mode** est la valeur (ou classe) de fréquence maximale ; pour une loi continue, un maximum de la densité.

**2. Intuition mathématique**
La médiane ne dépend que des rangs ; le mode désigne la valeur la plus typique. Les trois indicateurs de position correspondent à trois pertes : quadratique (moyenne), absolue (médiane), 0-1 (mode, cas discret).

**3. Formule mathématique**

$$\mathrm{med}=\begin{cases}x_{((n+1)/2)} & n\text{ impair}\\[2pt] \tfrac12\big(x_{(n/2)}+x_{(n/2+1)}\big)& n\text{ pair}\end{cases}\qquad \mathrm{med}\in\arg\min_c\sum_i\lvert x_i-c\rvert$$

$$\mathrm{mode}\in\arg\max_k n_k$$

**4. Propriétés importantes**
- Médiane : point de rupture 50 % ; équivariante par toute transformation strictement monotone (au choix d'interpolation près si $n$ est pair).
- Mode : applicable au nominal ; pas nécessairement unique (distribution bimodale).
- En loi unimodale asymétrique à droite, on observe souvent mode < médiane < moyenne : règle empirique, non un théorème.

**5. Exemple détaillé**
$n=8$ : médiane $=(x_{(4)}+x_{(5)})/2=(8+8)/2=8$ ms. Mode $=8$ (deux occurrences). Remplacer 18 par 1 800 ne change ni l'une ni l'autre, alors que la moyenne passe à 231,75.

**6. Application en Data Science**
Imputation robuste (médiane, mode), perte MAE (qui estime la médiane conditionnelle), *median of means*, vote majoritaire (mode) dans les forêts et k-NN, estimateur MAP (mode a posteriori, §2.7).

**7. Notions à ne pas confondre**
Médiane et moyenne ; mode empirique d'une variable continue (souvent sans intérêt sans classes ou estimation par noyau) et mode de la densité.

**8. Points essentiels à retenir**
Distribution asymétrique ou contaminée : rapporter la médiane ; plusieurs modes signalent souvent un mélange de sous-populations.

### 3.1.6 Quantiles, quartiles et percentiles (*quantiles, quartiles, percentiles*)

**1. Définition**
Le **quantile** d'ordre $p\in(0,1)$ est le plus petit $q$ tel que la répartition atteigne $p$. Les **quartiles** sont $Q_1,Q_2,Q_3$ ($p=0{,}25;\,0{,}5;\,0{,}75$) ; le **percentile** $P_k$ est le quantile d'ordre $k/100$.

**2. Intuition mathématique**
Inverse généralisée de la CDF : « quelle valeur laisse une proportion $p$ à sa gauche ? »

**3. Formule mathématique**

$$Q(p)=\inf\{x: F(x)\ge p\}$$

Interpolation linéaire empirique (type 7, défaut de NumPy et R) : $h=(n-1)p+1$,

$$\hat Q(p)=x_{(\lfloor h\rfloor)}+(h-\lfloor h\rfloor)\big(x_{(\lfloor h\rfloor+1)}-x_{(\lfloor h\rfloor)}\big)$$

**4. Propriétés importantes**
- $Q$ est croissante et équivariante par transformation croissante continue (exactement pour la définition par l'infimum).
- $Q(p)$ minimise $\mathbb{E}[\rho_p(X-c)]$ avec la perte *pinball* $\rho_p(u)=u\,(p-\mathbf{1}\{u<0\})$, si l'espérance existe.
- Si $U\sim\mathcal{U}(0,1)$, alors $Q(U)\sim F$ (§2.5).
- Plusieurs conventions empiriques coexistent : elles diffèrent sensiblement pour les petits $n$.

**5. Exemple détaillé**
$Q_1$ : $h=2{,}75$, $\hat Q=5+0{,}75(7-5)=6{,}5$. $Q_2=8$. $Q_3$ : $h=6{,}25$, $10+0{,}25(12-10)=10{,}5$. $P_{90}$ : $h=7{,}3$, $12+0{,}3\cdot6=13{,}8$. Avec la convention $h=(n+1)p$ (type 6), on obtiendrait $Q_1=5{,}5$ et $Q_3=11{,}5$.

**6. Application en Data Science**
SLA de latence (p95, p99), régression quantile et intervalles de prédiction, *robust scaling*, seuils de décision, découpage en quantiles, *split points* du boosting.

**7. Notions à ne pas confondre**
Percentile (valeur) et rang centile d'une observation (proportion) ; quantile d'ordre $p$ et probabilité $p$ ; quantile $z_{1-\alpha/2}$ et niveau $\alpha$.

**8. Points essentiels à retenir**
Préciser la convention d'interpolation ; la moyenne de p99 calculés par serveur n'est pas le p99 global.

### 3.1.7 Étendue et écart interquartile (*range, interquartile range, IQR*)

**1. Définition**
L'étendue est $R=x_{(n)}-x_{(1)}$ ; l'écart interquartile est $\mathrm{IQR}=Q_3-Q_1$.

**2. Intuition mathématique**
$R$ mesure l'amplitude totale ; l'IQR la largeur des 50 % centraux.

**3. Formule mathématique**

$$\mathrm{IQR}=Q(0{,}75)-Q(0{,}25),\qquad \text{barrières de Tukey : }\;[\,Q_1-1{,}5\,\mathrm{IQR},\;Q_3+1{,}5\,\mathrm{IQR}\,]$$

**4. Propriétés importantes**
- Invariants par translation, multipliés par $\lvert a\rvert$ sous $x\mapsto ax+b$.
- $R$ : point de rupture nul, croît (au sens large) avec $n$. IQR : point de rupture 25 %.
- Loi normale : $\mathrm{IQR}\approx1{,}349\,\sigma$, d'où l'estimateur robuste $\hat\sigma\approx\mathrm{IQR}/1{,}349$.
- Sous normalité, environ 0,7 % des valeurs sortent des barrières de Tukey.

**5. Exemple détaillé**
$R=18-4=14$ ; $\mathrm{IQR}=10{,}5-6{,}5=4$ ; barrières $[0{,}5;\,16{,}5]$. La valeur 18 est signalée. Écart absolu médian (MAD), autre mesure robuste : médiane des $\lvert x_i-8\rvert=2{,}5$.

**6. Application en Data Science**
Boîtes à moustaches, détection d'outliers (§3.6), mise à l'échelle robuste $(x-\mathrm{med})/\mathrm{IQR}$, largeur de classes d'histogramme.

**7. Notions à ne pas confondre**
IQR et écart-type (échelles différentes) ; « hors barrières » et « erroné » : une distribution à queue lourde produit légitimement de tels points.

**8. Points essentiels à retenir**
IQR et MAD résistent aux extrêmes ; l'étendue sert au contrôle de cohérence.

### 3.1.8 Variance et écart-type (*variance, standard deviation*)

**1. Définition**
Moyenne des carrés des écarts à la moyenne ; l'écart-type en est la racine carrée. La définition théorique est en §2.2.

**2. Intuition mathématique**
Dispersion quadratique autour du centre de gravité : $\sqrt{n}$ fois l'écart-type ($1/n$) est la distance euclidienne entre $\mathbf{x}$ et le vecteur constant $\bar x\mathbf{1}$.

**3. Formule mathématique**

$$s_n^2=\frac1n\sum_i(x_i-\bar x)^2=\overline{x^2}-\bar x^2,\qquad s^2=\frac{1}{n-1}\sum_i(x_i-\bar x)^2,\qquad s=\sqrt{s^2}$$

$s_n^2$ décrit les données observées ; $s^2$ ($n\ge2$, correction de Bessel) estime sans biais $\sigma^2$ sous i.i.d. de variance finie.

**4. Propriétés importantes**
- $\mathrm{Var}(ax+b)=a^2\,\mathrm{Var}(x)$ ; nulle ssi les données sont constantes.
- $\mathbb{E}[s_n^2]=\frac{n-1}{n}\sigma^2$ : l'usage de $\bar x$ consomme un degré de liberté.
- $s$ est biaisé vers le bas pour $\sigma$ (Jensen, §2.6).
- Décomposition totale = intra + inter (base de l'ANOVA).
- Sous normalité, $(n-1)s^2/\sigma^2\sim\chi^2_{n-1}$.
- La formule $\overline{x^2}-\bar x^2$ est numériquement instable ; préférer l'algorithme de Welford.

**5. Exemple détaillé**
Écarts : $-5,-4,-2,-1,-1,1,3,9$ ; carrés : $25,16,4,1,1,1,9,81$, somme 138. $s_n^2=17{,}25$ ; $s^2=138/7\approx19{,}71$ ; $s\approx4{,}44$ ms. La seule valeur 18 apporte $81/138\approx59\,\%$ de la somme.

**6. Application en Data Science**
Standardisation $z=(x-\bar x)/s$, critère de *split* en régression, PCA (variance expliquée), batch normalization, initialisation des réseaux, compromis biais-variance.

**7. Notions à ne pas confondre**
Diviseur $n$ (défaut `numpy.var`) et $n-1$ (défaut pandas) ; écart-type (dispersion des individus) et erreur standard (précision d'un estimateur, §3.2).

**8. Points essentiels à retenir**
La variance est additive (pour des variables non corrélées) ; l'écart-type est dans l'unité des données.

### 3.1.9 Coefficient de variation (*coefficient of variation*)

**1. Définition**
Rapport de l'écart-type à la moyenne, pour une variable en échelle de rapport à moyenne strictement positive.

**2. Intuition mathématique**
Dispersion relative, sans unité : « l'écart-type vaut quel pourcentage de la moyenne ? »

**3. Formule mathématique**

$$\mathrm{CV}=\frac{s}{\bar x}\qquad(\bar x>0)$$

**4. Propriétés importantes**
Invariant par changement d'unité $x\mapsto ax$ ($a>0$), pas par translation. Instable si $\bar x\approx0$. Loi exponentielle : $\mathrm{CV}=1$ ; loi de Poisson : $1/\sqrt\lambda$ (§2.3, §2.4).

**5. Exemple détaillé**
$\mathrm{CV}=4{,}44/9\approx0{,}493$, soit 49 %. Des salaires de moyenne 3 000 et d'écart-type 600 (CV 20 %) sont relativement moins dispersés.

**6. Application en Data Science**
Comparer la volatilité de séries d'échelles différentes, filtrer des variables quasi constantes, évaluer la stabilité d'un score entre plis.

**7. Notions à ne pas confondre**
CV et validation croisée (même sigle) ; CV et écart-type ; sur des °C, le CV n'a pas de sens (zéro arbitraire).

**8. Points essentiels à retenir**
Réservé aux grandeurs positives avec zéro absolu.

### 3.1.10 Asymétrie et aplatissement (*skewness, kurtosis*)

**1. Définition**
Moments centrés réduits d'ordre 3 (asymétrie) et 4 (aplatissement). Le **kurtosis d'excès** retranche 3, valeur de la loi normale.

**2. Intuition mathématique**
Le signe de l'asymétrie indique la queue dominante (positif : à droite). Le kurtosis mesure surtout le poids des queues, c'est-à-dire la propension aux valeurs extrêmes, et non le caractère « pointu » du pic.

**3. Formule mathématique**

$$\gamma_1=\mathbb{E}\Big[\big(\tfrac{X-\mu}{\sigma}\big)^3\Big],\quad \gamma_2=\mathbb{E}\Big[\big(\tfrac{X-\mu}{\sigma}\big)^4\Big]-3,\quad g_1=\frac{m_3}{m_2^{3/2}},\quad g_2=\frac{m_4}{m_2^2}-3$$

avec $m_r=\frac1n\sum_i(x_i-\bar x)^r$ et des moments d'ordre 3 ou 4 finis. Versions corrigées : $G_1=g_1\frac{\sqrt{n(n-1)}}{n-2}$, $G_2=\frac{(n-1)\big[(n+1)g_2+6\big]}{(n-2)(n-3)}$.

**4. Propriétés importantes**
- Invariants par translation et changement d'échelle positif ; $\gamma_1$ change de signe avec $x\mapsto-x$.
- Loi symétrique avec $\mathbb{E}\lvert X\rvert^3<\infty$ : $\gamma_1=0$ (réciproque fausse).
- $\gamma_2\ge\gamma_1^2-2$.
- Exponentielle : $\gamma_1=2$, $\gamma_2=6$ ; uniforme continue : $\gamma_2=-1{,}2$.

**5. Exemple détaillé**
$m_2=17{,}25$, $m_3=69{,}75$, $m_4=942{,}75$. $g_1\approx0{,}974$ (asymétrie à droite) ; $g_2\approx0{,}168$. Corrigés : $G_1\approx1{,}21$, $G_2\approx1{,}75$. Avec $n=8$, ces estimations sont très instables.

**6. Application en Data Science**
Décider d'une transformation (log, Box-Cox, Yeo-Johnson), détecter des queues lourdes qui fragilisent la perte quadratique, contrôler les résidus, risque financier.

**7. Notions à ne pas confondre**
Kurtosis (normale = 3) et kurtosis d'excès (normale = 0) ; asymétrie d'une loi et déséquilibre des classes ; $\gamma_1=0$ n'implique pas la normalité.

**8. Points essentiels à retenir**
Indiquer la convention ; ces moments exigent de grands échantillons et toujours un graphique.

### 3.1.11 Covariance empirique (*sample covariance*)

**1. Définition**
Moyenne des produits des écarts de deux variables à leurs moyennes. Définition théorique : §2.2 et §2.5.

**2. Intuition mathématique**
Positive si les deux variables sont le plus souvent du même côté de leur moyenne, négative si elles sont de côtés opposés.

**3. Formule mathématique**

$$s_{xy}=\frac{1}{n-1}\sum_{i=1}^n(x_i-\bar x)(y_i-\bar y),\qquad S=\frac{1}{n-1}X_c^{\top}X_c$$

$X_c\in\mathbb{R}^{n\times p}$ est la matrice des données centrées ; observations appariées, $n\ge2$.

**4. Propriétés importantes**
- Bilinéaire : $\mathrm{Cov}(ax+b,cy+d)=ac\,\mathrm{Cov}(x,y)$.
- $\lvert s_{xy}\rvert\le s_xs_y$ (Cauchy-Schwarz).
- $S$ est symétrique semi-définie positive, de rang au plus $\min(p,n-1)$ : non inversible si $p\ge n$.
- Indépendance ⇒ covariance théorique nulle (si elle existe), réciproque fausse.

**5. Exemple détaillé**
$a=(1,2,3,4,5)$, $b=(2,3,5,4,16)$ : $\bar a=3$, $\bar b=6$. Produits des écarts : $8,3,0,-2,20$, somme 29 ; $s_{ab}=29/4=7{,}25$. Par ailleurs, $s_a^2=2{,}5$ et $s_b^2=32{,}5$.

**6. Application en Data Science**
PCA (diagonalisation de $S$), distance de Mahalanobis, LDA/QDA, modèles de mélange gaussiens ; estimation rétrécie (Ledoit-Wolf) en grande dimension.

**7. Notions à ne pas confondre**
Covariance (dépend des unités) et corrélation (sans unité) ; covariance nulle et indépendance.

**8. Points essentiels à retenir**
Le signe se lit, pas l'amplitude ; la matrice de covariance est l'objet central de l'analyse multivariée.

### 3.1.12 Corrélations de Pearson et de Spearman (*Pearson and Spearman correlation*)

**1. Définition**
Le coefficient de Pearson $r$ est la covariance normalisée par les écarts-types. Le coefficient de Spearman $r_s$ est le coefficient de Pearson calculé sur les rangs.

**2. Intuition mathématique**
$r$ est le cosinus de l'angle entre les vecteurs centrés : il mesure l'alignement **linéaire**. $r_s$ mesure la tendance **monotone**.

**3. Formule mathématique**

$$r=\frac{\sum_i(x_i-\bar x)(y_i-\bar y)}{\sqrt{\sum_i(x_i-\bar x)^2}\sqrt{\sum_i(y_i-\bar y)^2}},\qquad r_s=1-\frac{6\sum_i d_i^2}{n(n^2-1)}$$

$d_i$ : différence des rangs. La seconde formule n'est exacte qu'**en l'absence d'ex æquo** ; sinon, appliquer Pearson aux rangs moyens. Variables non constantes.

**4. Propriétés importantes**
- $r,r_s\in[-1,1]$ ; $\lvert r\rvert=1$ ssi relation affine exacte ; $\lvert r_s\rvert=1$ ssi relation strictement monotone (sans ex æquo).
- $r$ est invariant par transformation affine croissante ; $r_s$ par toute transformation strictement croissante.
- En régression linéaire simple avec constante, $R^2=r^2$ (§3.4).
- $r$ est très sensible aux points influents ; $r_s$ l'est beaucoup moins.
- Tau de Kendall : (paires concordantes − discordantes)/nombre de paires, autre mesure de rang.

**5. Exemple détaillé**
Données précédentes : $r=7{,}25/\sqrt{2{,}5\cdot32{,}5}\approx0{,}804$. Rangs de $b$ : $(1,2,4,3,5)$, $\sum d_i^2=2$, $r_s=1-12/120=0{,}9$. Le point $b=16$ rompt la linéarité mais non la monotonie. Kendall : $\tau=0{,}8$.

**6. Application en Data Science**
Cartes de corrélation en EDA, filtrage de variables redondantes, diagnostic de multicolinéarité, évaluation de modèles de ranking, *information coefficient* en finance.

**7. Notions à ne pas confondre**
$r=0$ et indépendance ($Y=X^2$ avec $X$ symétrique) ; pente de régression $\hat\beta_1=r\,s_y/s_x$ et corrélation ; corrélation et causalité. Test de significativité : §3.3.

**8. Points essentiels à retenir**
Toujours tracer le nuage de points (quartet d'Anscombe) ; Pearson pour le linéaire, Spearman pour le monotone ou les données ordinales.

### Comparatif : Variance vs écart-type

| Critère | Variance | Écart-type |
|---|---|---|
| Définition | $\sigma^2=\mathbb{E}[(X-\mu)^2]$ | $\sigma=\sqrt{\mathrm{Var}(X)}$ |
| Unité | carré de l'unité de $X$ | unité de $X$ |
| Sous $aX+b$ | $\times a^2$ | $\times\lvert a\rvert$ |
| Additivité (non corrélées) | oui | non ($\sigma_{X+Y}=\sqrt{\sigma_X^2+\sigma_Y^2}$) |
| Usage | calcul, décompositions, optimisation | communication, standardisation |

### Comparatif : Corrélation vs covariance

| Critère | Covariance | Corrélation |
|---|---|---|
| Formule | $\mathrm{Cov}(X,Y)$ | $\mathrm{Cov}(X,Y)/(\sigma_X\sigma_Y)$ |
| Domaine | $\mathbb{R}$ (borné par $\pm\sigma_X\sigma_Y$) | $[-1,1]$ |
| Unité | produit des unités | sans unité |
| Changement d'échelle | $\times ac$ | inchangée si $ac>0$, signe inversé si $ac<0$ |
| PCA associée | sensible aux échelles | équivaut à la PCA sur données standardisées |

### Comparatif : Pearson vs Spearman

| Critère | Pearson | Spearman |
|---|---|---|
| Relation mesurée | linéaire | monotone |
| Calcul | valeurs | rangs |
| Données | quantitatives | quantitatives ou ordinales |
| Valeurs extrêmes | très sensible | résistant |
| Invariance | affine croissante | toute transformation strictement croissante |
| Inférence usuelle | exacte sous normalité bivariée | sans hypothèse de forme (permutation) |

### Comparatif : Corrélation vs causalité

| Critère | Corrélation (association) | Causalité |
|---|---|---|
| Objet | loi observée $\mathbb{P}(Y\mid X=x)$ | loi sous intervention $\mathbb{P}(Y\mid \mathrm{do}(X=x))$ |
| Symétrie | symétrique | orientée |
| Explications possibles | $X\to Y$, $Y\to X$, cause commune, sélection (*collider*), hasard | effet de $X$ sur $Y$ |
| Établissement | données observationnelles | randomisation, ou hypothèses causales explicites (ajustement, variables instrumentales, différence de différences) |
| Exemple | glaces et noyades (température) | effet d'un traitement randomisé |

Une corrélation n'implique pas la causalité ; une causalité peut exister avec une corrélation nulle (effets non monotones ou compensés).

## 3.2. Statistiques inférentielles

### 3.2.1 Population et échantillonnage (*population and sampling*)

**1. Définition**
Notions de population et d'échantillon : voir §3.1.1. L'**échantillonnage** est le mécanisme aléatoire (plan de sondage) $p(s)$ qui attribue une probabilité à chaque échantillon possible $s$.

**2. Intuition mathématique**
Deux cadres : *fondé sur le plan* (la population est finie et fixe, seul le tirage est aléatoire) et *fondé sur le modèle* (les $X_i$ sont i.i.d. de loi $P_\theta$).

**3. Formule mathématique**

$$\pi_i=\mathbb{P}(i\in s),\qquad \hat t_{HT}=\sum_{i\in s}\frac{y_i}{\pi_i}$$

L'estimateur de Horvitz-Thompson du total $t=\sum_{i=1}^N y_i$ est sans biais pour le plan si tous les $\pi_i>0$.

**4. Propriétés importantes**
Un échantillon *probabiliste* (probabilités d'inclusion connues et non nulles) permet de quantifier l'erreur ; un échantillon de convenance ne le permet pas sans hypothèses supplémentaires. $\sum_{i=1}^N\pi_i=\mathbb{E}[\lvert s\rvert]$.

**5. Exemple détaillé**
$N=1000$ ; un individu avec $\pi_i=0{,}01$ représente $1/\pi_i=100$ unités, un autre avec $\pi_i=0{,}1$ en représente 10.

**6. Application en Data Science**
Repondération après sous-échantillonnage des négatifs, pondération par score de propension, correction du *covariate shift* par $p_{test}(x)/p_{train}(x)$.

**7. Notions à ne pas confondre**
Représentativité et grande taille : un très grand échantillon mal tiré reste biaisé. Échantillonnage de données et échantillonnage de variables aléatoires par simulation (§2.7).

**8. Points essentiels à retenir**
La validité de l'inférence vient du mécanisme de tirage, pas de la seule taille $n$.

### 3.2.2 Échantillonnage aléatoire simple (*simple random sampling*)

**1. Définition**
Tirage de $n$ unités parmi $N$ tel que les $\binom{N}{n}$ sous-ensembles soient équiprobables (sans remise).

**2. Intuition mathématique**
Une loterie équitable : chaque unité a la même chance, et chaque groupe de $n$ unités aussi.

**3. Formule mathématique**

$$\pi_i=\frac nN,\qquad \mathrm{Var}(\bar y)=\Big(1-\frac nN\Big)\frac{S^2}{n},\qquad S^2=\frac{1}{N-1}\sum_{i=1}^N(y_i-\mu)^2$$

**4. Propriétés importantes**
$\bar y$ est sans biais pour $\mu$. Le facteur $1-n/N$ (correction de population finie, fpc) est négligeable si $n/N<5\,\%$. Les observations sans remise sont négativement corrélées ; avec remise, elles sont i.i.d. et $\mathrm{Var}(\bar y)=\sigma^2/n$, avec $\sigma^2=(N-1)S^2/N$.

**5. Exemple détaillé**
$N=1000$, $n=100$, $S=10$ : erreur standard $=\sqrt{0{,}9}\cdot10/\sqrt{100}\approx0{,}949$, contre 1 sans correction.

**6. Application en Data Science**
Découpage train/test aléatoire, bootstrap (avec remise, §3.5), mini-batchs.

**7. Notions à ne pas confondre**
« Au hasard » au sens courant (convenance) et tirage aléatoire ; probabilités d'inclusion égales ne suffisent pas à définir un tirage simple (le systématique les a aussi).

**8. Points essentiels à retenir**
Référence à laquelle on compare tous les autres plans.

### 3.2.3 Échantillonnage stratifié (*stratified sampling*)

**1. Définition**
La population est partitionnée en $H$ strates de tailles $N_h$ ; un tirage aléatoire simple indépendant de taille $n_h$ est effectué dans **chaque** strate.

**2. Intuition mathématique**
On élimine la part de variance due aux différences entre strates. Efficace si les strates sont homogènes à l'intérieur et différentes entre elles.

**3. Formule mathématique**

$$\bar y_{st}=\sum_{h}W_h\bar y_h,\quad W_h=\frac{N_h}{N},\quad \mathrm{Var}(\bar y_{st})=\sum_h W_h^2\Big(1-\frac{n_h}{N_h}\Big)\frac{S_h^2}{n_h}$$

Allocation proportionnelle : $n_h=nW_h$. Allocation de Neyman (variance minimale à $n$ fixé, coûts égaux) : $n_h=n\,\dfrac{N_hS_h}{\sum_kN_kS_k}$.

**4. Propriétés importantes**
Sans biais ; l'allocation proportionnelle fait au moins aussi bien que le tirage simple à des termes d'ordre $1/N_h$ près. Une mauvaise allocation non proportionnelle peut faire pire.

**5. Exemple détaillé**
Trois strates : $W=(0{,}6;0{,}3;0{,}1)$, $S_h=(10,20,40)$, moyennes $(50,70,120)$, $\mu=63$, $n=100$, fpc négligée.
- Tirage simple : variance totale $\approx$ intra + inter $=781$, donc $\mathrm{Var}\approx7{,}81$.
- Proportionnel : $\sum W_hS_h^2/n=3{,}40$.
- Neyman : $(\sum W_hS_h)^2/n=2{,}56$, avec $n_h=(37{,}5;37{,}5;25)$, à arrondir.

**6. Application en Data Science**
`stratify=y` dans les découpages et la validation croisée stratifiée pour les classes rares ; blocage dans les tests A/B.

**7. Notions à ne pas confondre**
Strates (toutes échantillonnées, hétérogènes entre elles) et grappes (certaines seulement, idéalement semblables entre elles). La méthode des quotas n'est pas probabiliste.

**8. Points essentiels à retenir**
Repondérer par $W_h$ dès que l'allocation n'est pas proportionnelle.

### 3.2.4 Échantillonnage systématique et par grappes (*systematic and cluster sampling*)

**1. Définition**
**Systématique** : départ aléatoire $r$ uniforme dans $\{1,\dots,k\}$, puis unités $r, r+k, r+2k,\dots$ ($k=N/n$, supposé entier). **Par grappes** : on tire aléatoirement des groupes, puis on observe toutes leurs unités (un degré) ou un sous-échantillon (deux degrés).

**2. Intuition mathématique**
Le systématique est un tirage d'une seule grappe parmi $k$. Les grappes réduisent le coût de collecte, mais des unités voisines apportent une information redondante.

**3. Formule mathématique**
Effet de plan (*design effect*) pour des grappes de taille égale $m$ et de corrélation intra-classe $\rho$ (approximation) :

$$\mathrm{deff}=\frac{\mathrm{Var}_{grappes}}{\mathrm{Var}_{SRS}}\approx 1+(m-1)\rho,\qquad n_{\mathrm{eff}}=\frac{n}{\mathrm{deff}}$$

**4. Propriétés importantes**
- Systématique : $\pi_i=1/k$ ; très efficace si la liste est triée selon une variable liée à $y$, désastreux si une périodicité coïncide avec $k$ ; la variance n'est pas estimable sans biais avec un seul départ.
- Grappes : $\rho>0$ gonfle la variance ; mieux vaut beaucoup de petites grappes que peu de grandes.

**5. Exemple détaillé**
Systématique : $N=1000$, $n=50$, $k=20$, départ 7 : unités $7,27,\dots,987$. Grappes : $n=1000$, $m=20$, $\rho=0{,}05$ : $\mathrm{deff}=1{,}95$, $n_{\mathrm{eff}}\approx513$.

**6. Application en Data Science**
Échantillonnage de logs (un événement sur $k$), tests A/B randomisés par utilisateur ou par zone géographique avec erreurs standards groupées, `GroupKFold` pour des données corrélées par grappe.

**7. Notions à ne pas confondre**
Grappes et strates (§3.2.3) ; systématique et aléatoire simple.

**8. Points essentiels à retenir**
Ignorer le regroupement sous-estime les erreurs standards et gonfle les faux positifs.

### 3.2.5 Biais d'échantillonnage (*sampling bias*)

**1. Définition**
Écart systématique entre la distribution des unités observées et celle de la population cible, dû au mécanisme de sélection, qui biaise les estimateurs.

**2. Intuition mathématique**
Si la probabilité d'être observé dépend de la grandeur étudiée, on observe une loi déformée.

**3. Formule mathématique**
Avec $R=1$ si l'unité est observée et $\rho(y)=\mathbb{P}(R=1\mid Y=y)$ :

$$p(y\mid R=1)=\frac{\rho(y)\,p(y)}{\mathbb{P}(R=1)},\qquad \mathbb{E}[Y\mid R=1]-\mathbb{E}[Y]=\frac{\mathrm{Cov}(Y,\rho(Y))}{\mathbb{E}[\rho(Y)]}$$

**4. Propriétés importantes**
Ne disparaît pas quand $n\to\infty$. Formes : sélection, couverture, non-réponse, auto-sélection, survivant. Données manquantes : MCAR, MAR (ignorable conditionnellement aux variables observées), MNAR.

**5. Exemple détaillé**
Clients satisfaits ($Y=1$) : 50 %. Taux de réponse 40 % chez les satisfaits, 10 % chez les autres. Satisfaction parmi les répondants : $0{,}2/(0{,}2+0{,}05)=80\,\%$.

**6. Application en Data Science**
*Reject inference* en scoring de crédit, boucles de rétroaction des systèmes de recommandation, biais de survie dans les analyses de churn, équité des modèles.

**7. Notions à ne pas confondre**
Biais d'échantillonnage, biais d'un estimateur (§3.2.7), biais d'apprentissage (erreur d'approximation d'un modèle), erreur d'échantillonnage (aléatoire, décroît avec $n$).

**8. Points essentiels à retenir**
Plus de données biaisées donne une réponse fausse avec plus de précision apparente.

### 3.2.6 Estimateurs (*estimators*)

**1. Définition**
Une **statistique** est une fonction mesurable $T(X_1,\dots,X_n)$ de l'échantillon, indépendante des paramètres inconnus. Un **estimateur** $\hat\theta$ de $\theta$ est une statistique destinée à l'approcher ; l'**estimation** est sa valeur sur les données observées.

**2. Intuition mathématique**
Un estimateur est une règle de calcul, donc une variable aléatoire : on juge la règle par sa distribution d'échantillonnage.

**3. Formule mathématique**
Principales méthodes :

$$\text{Moments : }\ \overline{X^r}=\mathbb{E}_{\hat\theta}[X^r];\qquad \text{MLE : }\ \hat\theta=\arg\max_\theta\sum_i\log p(X_i;\theta)$$

MLE, MAP et estimation bayésienne : §2.7. M-estimateurs : $\hat\theta=\arg\min_\theta\sum_i\ell(X_i,\theta)$.

**4. Propriétés importantes**
Critères : biais, variance, risque quadratique, consistance, efficacité, robustesse. Sous conditions de régularité, le MLE est consistant et $\sqrt n(\hat\theta-\theta)\xrightarrow{d}\mathcal{N}(0,I(\theta)^{-1})$ ; il est invariant par reparamétrisation.

**5. Exemple détaillé**
Exponentielle de taux $\lambda$, observations $(2,3,4)$ : $\mathbb{E}[X]=1/\lambda$, donc $\hat\lambda=1/\bar x=1/3$ (moments et MLE coïncident).

**6. Application en Data Science**
L'entraînement d'un modèle est un calcul d'estimateur (minimisation du risque empirique) ; la métrique sur le test est elle-même un estimateur.

**7. Notions à ne pas confondre**
Paramètre (constante inconnue), estimateur (aléatoire), estimation (nombre).

**8. Points essentiels à retenir**
Toujours accompagner une estimation d'une mesure d'incertitude.

### 3.2.7 Biais et variance d'un estimateur (*bias and variance*)

**1. Définition**
Le biais est l'écart entre l'espérance de l'estimateur et la cible ; la variance mesure sa fluctuation d'un échantillon à l'autre.

**2. Intuition mathématique**
Cible : le biais est le décalage du centre des impacts, la variance leur dispersion.

**3. Formule mathématique**

$$\mathrm{Biais}(\hat\theta)=\mathbb{E}_\theta[\hat\theta]-\theta,\qquad \mathrm{MSE}(\hat\theta)=\mathbb{E}_\theta[(\hat\theta-\theta)^2]=\mathrm{Var}(\hat\theta)+\mathrm{Biais}(\hat\theta)^2$$

Décomposition exacte dès que $\mathrm{Var}(\hat\theta)<\infty$.

**4. Propriétés importantes**
- Sans biais n'implique pas MSE minimal.
- L'absence de biais n'est pas préservée par une transformation non linéaire ($s^2$ sans biais, $s$ biaisé).
- En prédiction, avec $y=f(x)+\varepsilon$, $\mathbb{E}[\varepsilon]=0$, $\mathrm{Var}(\varepsilon)=\sigma^2$, bruit indépendant de $\hat f$ : erreur attendue $=$ biais² + variance + $\sigma^2$.

**5. Exemple détaillé**
Données normales, $\sigma^2=4$, $n=10$. Estimateurs $\sum(x_i-\bar x)^2/c$ :

| Diviseur $c$ | Biais | MSE |
|---|---|---|
| $n-1=9$ | 0 | $2\sigma^4/(n-1)\approx3{,}56$ |
| $n=10$ (MLE) | $-0{,}4$ | $(2n-1)\sigma^4/n^2=3{,}04$ |
| $n+1=11$ | $\approx-0{,}73$ | $2\sigma^4/(n+1)\approx2{,}91$ |

Un biais peut donc réduire le MSE.

**6. Application en Data Science**
Régularisation ridge/lasso (biais accru, variance réduite), bagging (variance réduite), boosting (biais réduit), choix de complexité. La *double descente* montre que la courbe en U classique n'est pas universelle.

**7. Notions à ne pas confondre**
Biais statistique, biais (*intercept*) d'un neurone, biais d'échantillonnage.

**8. Points essentiels à retenir**
MSE = variance + biais² ; on arbitre, on n'annule pas forcément le biais.

### 3.2.8 Consistance (*consistency*)

**1. Définition**
Une suite d'estimateurs $\hat\theta_n$ est consistante si elle converge vers $\theta$ en probabilité (faible) ou presque sûrement (forte), pour toute valeur de $\theta$. Modes de convergence : §2.6.

**2. Intuition mathématique**
Avec assez de données, l'erreur devient arbitrairement petite avec une probabilité arbitrairement grande.

**3. Formule mathématique**

$$\forall\varepsilon>0,\quad \mathbb{P}_\theta\big(\lvert\hat\theta_n-\theta\rvert>\varepsilon\big)\xrightarrow[n\to\infty]{}0$$

Condition suffisante : $\mathrm{Biais}(\hat\theta_n)\to0$ et $\mathrm{Var}(\hat\theta_n)\to0$ (via Markov).

**4. Propriétés importantes**
Stabilité par application continue et par opérations (Slutsky). La condition suffisante n'est pas nécessaire. Sans biais et consistant sont indépendants.

**5. Exemple détaillé**
$\hat\mu=X_1$ est sans biais mais non consistant. $\bar X_n+1/n$ est biaisé mais consistant. Pour $\sigma=2$, $n=1600$, Tchebychev donne $\mathbb{P}(\lvert\bar X-\mu\rvert>0{,}2)\le 4/(1600\cdot0{,}04)=0{,}0625$.

**6. Application en Data Science**
Consistance des classifieurs (k-NN avec $k\to\infty$, $k/n\to0$) ; sous modèle mal spécifié, le MLE converge vers le paramètre minimisant la divergence KL à la vraie loi.

**7. Notions à ne pas confondre**
Consistance, absence de biais (propriété à $n$ fixé), convergence de l'optimiseur (algorithmique).

**8. Points essentiels à retenir**
Propriété asymptotique minimale ; elle ne dit rien de la vitesse.

### 3.2.9 Efficacité (*efficiency*)

**1. Définition**
Un estimateur sans biais est efficace si sa variance atteint la borne de Cramér-Rao. L'efficacité relative compare deux variances.

**2. Intuition mathématique**
L'information de Fisher mesure la courbure de la log-vraisemblance ; elle limite la précision atteignable.

**3. Formule mathématique**

$$\mathrm{Var}(\hat\theta)\ge\frac{1}{n\,I(\theta)},\qquad I(\theta)=\mathbb{E}\Big[\Big(\partial_\theta\log p(X;\theta)\Big)^2\Big]=-\mathbb{E}\big[\partial^2_\theta\log p(X;\theta)\big]$$

Conditions : modèle régulier (support indépendant de $\theta$, dérivation sous l'intégrale), échantillon i.i.d., estimateur sans biais. En dimension $d$ : $\mathrm{Cov}(\hat\theta)-I_n(\theta)^{-1}$ est semi-définie positive.

**4. Propriétés importantes**
Le MLE est asymptotiquement efficace sous régularité. Des estimateurs biaisés (James-Stein pour $d\ge3$) peuvent avoir un risque quadratique inférieur. La borne peut ne pas être atteinte.

**5. Exemple détaillé**
Bernoulli : $I(p)=1/[p(1-p)]$ ; $\mathrm{Var}(\bar X)=p(1-p)/n$ atteint la borne. Données normales : la médiane a une efficacité relative asymptotique $2/\pi\approx0{,}637$ par rapport à la moyenne (et fait mieux qu'elle pour la loi de Laplace).

**6. Application en Data Science**
Gradient naturel et matrice de Fisher, *elastic weight consolidation*, plans d'expérience optimaux.

**7. Notions à ne pas confondre**
Efficacité statistique et efficacité computationnelle.

**8. Points essentiels à retenir**
La précision optimale croît en $\sqrt n$ dans les modèles réguliers.

### 3.2.10 Suffisance statistique (*sufficiency*)

**1. Définition**
$T(X)$ est suffisante pour $\theta$ si la loi conditionnelle de $X$ sachant $T(X)$ ne dépend pas de $\theta$.

**2. Intuition mathématique**
$T$ compresse les données sans perdre d'information sur $\theta$.

**3. Formule mathématique**
Théorème de factorisation de Fisher-Neyman :

$$p(x;\theta)=g(T(x),\theta)\,h(x)$$

**4. Propriétés importantes**
- Toute transformation bijective de $T$ reste suffisante ; la suffisance *minimale* est la compression maximale.
- Rao-Blackwell : $\hat\theta^*=\mathbb{E}[\hat\theta\mid T]$ a un MSE inférieur ou égal à celui de $\hat\theta$. Si $T$ est de plus complète, on obtient le meilleur estimateur sans biais (Lehmann-Scheffé).
- Familles exponentielles : $\sum_i t(x_i)$ est suffisante, de dimension fixe.

**5. Exemple détaillé**
Bernoulli : $p(x;p)=p^{\sum x_i}(1-p)^{n-\sum x_i}$, donc $T=\sum x_i$. Les suites $(1,0,1)$ et $(1,1,0)$ apportent la même information sur $p$. Sachant $T=2$, les 3 suites ont chacune probabilité $1/3$. Normale : $(\sum x_i,\sum x_i^2)$.

**6. Application en Data Science**
Calcul incrémental et distribué (on ne conserve que des sommes), Naive Bayes, *information bottleneck*.

**7. Notions à ne pas confondre**
Suffisance (relative à un modèle) et sélection de variables pour la prédiction.

**8. Points essentiels à retenir**
La suffisance dépend du modèle : si celui-ci est faux, la compression peut détruire le diagnostic.

### 3.2.11 Erreur standard (*standard error*)

**1. Définition**
Écart-type de la distribution d'échantillonnage d'un estimateur ; en pratique, son estimation.

**2. Intuition mathématique**
De combien l'estimation changerait typiquement avec un autre échantillon de même taille.

**3. Formule mathématique**

$$\mathrm{SE}(\bar X)=\frac{\sigma}{\sqrt n},\quad \widehat{\mathrm{SE}}=\frac{s}{\sqrt n};\qquad \widehat{\mathrm{SE}}(\hat p)=\sqrt{\frac{\hat p(1-\hat p)}{n}};\qquad \mathrm{SE}(\bar X_1-\bar X_2)=\sqrt{\frac{\sigma_1^2}{n_1}+\frac{\sigma_2^2}{n_2}}$$

Conditions : observations i.i.d. ; groupes indépendants pour la différence.

**4. Propriétés importantes**
Décroît en $1/\sqrt n$ : quadrupler $n$ la divise par 2. Méthode delta : $\mathrm{SE}(g(\hat\theta))\approx\lvert g'(\theta)\rvert\,\mathrm{SE}(\hat\theta)$. Le bootstrap (§3.5) l'estime sans formule analytique. La dépendance positive la rend plus grande que la formule i.i.d.

**5. Exemple détaillé**
Fil rouge : $\widehat{\mathrm{SE}}=4{,}440/\sqrt8\approx1{,}570$ ms. Précision d'un classifieur $\hat p=0{,}9$ sur 400 exemples : $\sqrt{0{,}09/400}=0{,}015$.

**6. Application en Data Science**
Savoir si un écart de 0,3 point entre deux modèles dépasse le bruit (comparaison appariée), barres d'erreur en validation croisée (les plis ne sont pas indépendants).

**7. Notions à ne pas confondre**
Écart-type des données et erreur standard (voir tableau ci-dessous).

**8. Points essentiels à retenir**
L'erreur standard qualifie la précision d'une estimation, pas la variabilité des individus.

### 3.2.12 Intervalles de confiance (*confidence intervals*)

**1. Définition**
Un intervalle de confiance de niveau $1-\alpha$ est un intervalle aléatoire $[L(X),U(X)]$ tel que $\mathbb{P}_\theta(L\le\theta\le U)\ge1-\alpha$ pour tout $\theta$.

**2. Intuition mathématique**
La probabilité porte sur la **procédure** : sur un grand nombre d'échantillons, environ $100(1-\alpha)\,\%$ des intervalles contiennent $\theta$. Une fois calculé, l'intervalle contient $\theta$ ou non.

**3. Formule mathématique**

| Paramètre | Intervalle | Conditions |
|---|---|---|
| $\mu$, $\sigma$ connu | $\bar x\pm z_{1-\alpha/2}\,\sigma/\sqrt n$ | normalité (exact) ou grand $n$ |
| $\mu$, $\sigma$ inconnu | $\bar x\pm t_{n-1,1-\alpha/2}\,s/\sqrt n$ | normalité (exact), sinon approché |
| $p$ (Wald) | $\hat p\pm z_{1-\alpha/2}\sqrt{\hat p(1-\hat p)/n}$ | grand $n$, $p$ loin de 0 et 1 |
| $p$ (Wilson) | $\dfrac{\hat p+\frac{z^2}{2n}\pm z\sqrt{\frac{\hat p(1-\hat p)}{n}+\frac{z^2}{4n^2}}}{1+z^2/n}$ | recommandé en général |
| $\sigma^2$ | $\Big[\dfrac{(n-1)s^2}{\chi^2_{n-1,1-\alpha/2}},\dfrac{(n-1)s^2}{\chi^2_{n-1,\alpha/2}}\Big]$ | normalité stricte |

Les indices désignent des quantiles (fonction de répartition), avec $z=z_{1-\alpha/2}\approx1{,}96$ à 95 %.

**4. Propriétés importantes**
Largeur croissante avec le niveau, décroissante avec $n$. Dualité : l'IC contient les $\theta_0$ non rejetés au niveau $\alpha$ par le test correspondant. Un intervalle de crédibilité bayésien est une notion différente (§2.7).

**5. Exemple détaillé**
Fil rouge, 95 % : $t_{7;0,975}\approx2{,}365$, marge $2{,}365\times1{,}570\approx3{,}71$, donc $\mu\in[5{,}29;\,12{,}71]$. Variance : $[138/16{,}01;\,138/1{,}690]\approx[8{,}62;\,81{,}66]$. Proportion $60/500$ (Wald) : $0{,}12\pm0{,}028$, soit $[0{,}092;\,0{,}148]$. Pour $0/20$, Wald donne $[0,0]$, Wilson $[0;\,0{,}161]$.

**6. Application en Data Science**
Incertitude sur les métriques (AUC, précision), tests A/B (IC de l'effet), coefficients de régression, bootstrap.

**7. Notions à ne pas confondre**
IC (paramètre) et intervalle de prédiction (observation future). Le chevauchement de deux IC à 95 % n'implique pas une différence non significative.

**8. Points essentiels à retenir**
Rapporter l'effet avec son intervalle plutôt qu'une p-value seule.

### 3.2.13 Marge d'erreur et taille d'échantillon (*margin of error, sample size*)

**1. Définition**
La **marge d'erreur** $E$ est la demi-largeur d'un intervalle symétrique. La **taille d'échantillon** est le $n$ nécessaire pour atteindre une marge ou une puissance visée.

**2. Intuition mathématique**
La précision s'achète au prix quadratique : diviser $E$ par 2 demande 4 fois plus de données.

**3. Formule mathématique**

$$E=z_{1-\alpha/2}\,\mathrm{SE},\qquad n\ge\Big(\frac{z_{1-\alpha/2}\,\sigma}{E}\Big)^2,\qquad n\ge\frac{z_{1-\alpha/2}^2\,p(1-p)}{E^2}$$

Correction de population finie : $n'=\dfrac{n}{1+(n-1)/N}$. Pour comparer deux moyennes (bilatéral, groupes égaux, puissance $1-\beta$, différence $\delta$, approximation normale) :

$$n_{\text{par groupe}}\approx\frac{2\sigma^2(z_{1-\alpha/2}+z_{1-\beta})^2}{\delta^2}$$

**4. Propriétés importantes**
$p=0{,}5$ est le cas le plus défavorable. Arrondir au supérieur. $\sigma$ doit être fixé a priori (pilote, historique). Multiplier par le deff pour des grappes. $E$ ne couvre pas les biais.

**5. Exemple détaillé**
Proportion, $E=0{,}03$, 95 % : $n\ge1067{,}1$, soit 1 068 ; avec $N=5000$ : 880. Moyenne, $\sigma=15$, $E=2$ : $216{,}1$, soit 217.

**6. Application en Data Science**
Durée d'un test A/B, taille d'un jeu de test pour estimer un taux d'erreur à $\pm1$ point, budget d'annotation.

**7. Notions à ne pas confondre**
Marge d'erreur (demi-largeur) et erreur standard ; dimensionnement par précision et par puissance (§3.3.5).

**8. Points essentiels à retenir**
$n$ se calcule **avant** la collecte.

### Comparatif : Population vs échantillon

| Critère | Population | Échantillon |
|---|---|---|
| Contenu | toutes les unités cibles | unités observées |
| Taille | $N$ (éventuellement infinie) | $n$ |
| Grandeurs | paramètres $\mu,\sigma^2,p$ | statistiques $\bar x,s^2,\hat p$ |
| Nature | fixe, inconnue | aléatoire (varie d'un tirage à l'autre) |
| Opération | cible de l'inférence | support du calcul |

### Comparatif : Paramètre vs estimateur

| Critère | Paramètre $\theta$ | Estimateur $\hat\theta$ |
|---|---|---|
| Nature (cadre fréquentiste) | constante inconnue | variable aléatoire |
| Dépend des données | non | oui |
| Possède une loi | non (oui en bayésien : loi a priori) | oui, distribution d'échantillonnage |
| Qualité | sans objet | biais, variance, MSE |
| Exemple | $\mu$ | $\bar X$ (estimation : $\bar x=9$) |

### Comparatif : Écart-type vs erreur standard

| Critère | Écart-type $s$ | Erreur standard $\mathrm{SE}$ |
|---|---|---|
| Décrit | dispersion des observations | précision d'un estimateur |
| Formule (moyenne) | $s$ | $s/\sqrt n$ |
| Quand $n\to\infty$ | tend vers $\sigma$ | tend vers 0 |
| Usage | description, standardisation | IC, tests |
| Fil rouge | 4,44 ms | 1,57 ms |

### Comparatif : Intervalle de confiance vs intervalle de prédiction

| Critère | Intervalle de confiance | Intervalle de prédiction |
|---|---|---|
| Cible | paramètre (fixe) | observation future (aléatoire) |
| Formule (normale, $\sigma$ inconnu) | $\bar x\pm t\,s\sqrt{1/n}$ | $\bar x\pm t\,s\sqrt{1+1/n}$ |
| Sources d'incertitude | estimation | estimation + bruit individuel |
| Largeur quand $n\to\infty$ | tend vers 0 | tend vers $2z\sigma$ |
| Sensibilité à la non-normalité | atténuée par le TCL | forte, quel que soit $n$ |
| Fil rouge (95 %) | $9\pm3{,}71$ | $9\pm11{,}14$ |

Ici $t=t_{n-1,1-\alpha/2}$. L'intervalle de prédiction du fil rouge inclut des durées négatives : signe que le modèle normal est inadapté (préférer une transformation logarithmique).

## 3.3. Tests d'hypothèses

### 3.3.1 Hypothèses nulle et alternative (*null and alternative hypotheses, H0 / H1*)

**1. Définition**
Pour un modèle $\{P_\theta,\ \theta\in\Theta\}$, on oppose $H_0:\theta\in\Theta_0$ à $H_1:\theta\in\Theta_1$, avec $\Theta_0\cap\Theta_1=\varnothing$. Un **test** est une règle de décision définie par une région de rejet $\mathcal{R}$.

**2. Intuition mathématique**
Raisonnement par contradiction probabiliste : on suppose $H_0$ et on regarde si les données deviennent trop improbables. L'asymétrie est voulue : $H_0$ est conservée par défaut.

**3. Formule mathématique**

$$\phi(X)=\mathbf{1}\{X\in\mathcal{R}\},\qquad \sup_{\theta\in\Theta_0}\mathbb{P}_\theta(X\in\mathcal{R})\le\alpha$$

**4. Propriétés importantes**
Hypothèse *simple* (une seule loi) ou *composite*. Les hypothèses et le test se fixent avant de voir les données. Ne pas rejeter $H_0$ ne la démontre pas ; pour conclure à une équivalence, utiliser un test d'équivalence (TOST). Lemme de Neyman-Pearson : entre deux hypothèses simples, le rapport de vraisemblance donne le test le plus puissant.

**5. Exemple détaillé**
Nouveau bouton : $H_0:p_B=p_A$ contre $H_1:p_B\ne p_A$. Procès : $H_0$ = innocence.

**6. Application en Data Science**
Tests A/B, significativité de coefficients, détection de dérive ($H_0$ : même distribution qu'à l'entraînement).

**7. Notions à ne pas confondre**
Hypothèse statistique (sur une loi) et hypothèse métier ; « non rejet » et « acceptation » de $H_0$.

**8. Points essentiels à retenir**
L'égalité figure dans $H_0$ ; ce que l'on veut établir figure dans $H_1$.

### 3.3.2 Tests unilatéraux et bilatéraux (*one-sided and two-sided tests*)

**1. Définition**
Bilatéral : $H_1:\theta\ne\theta_0$. Unilatéral : $H_1:\theta>\theta_0$ ou $\theta<\theta_0$.

**2. Intuition mathématique**
Le bilatéral répartit le risque $\alpha$ dans les deux queues ; l'unilatéral le concentre dans une seule.

**3. Formule mathématique**
Pour une statistique de loi symétrique sous $H_0$ :

$$p_{bil}=\mathbb{P}(\lvert T\rvert\ge\lvert t_{obs}\rvert),\qquad p_{droite}=\mathbb{P}(T\ge t_{obs})$$

**4. Propriétés importantes**
Si l'effet observé va dans le sens de $H_1$ et la loi est symétrique, $p_{uni}=p_{bil}/2$ ; sinon $p_{uni}=1-p_{bil}/2$. L'unilatéral est plus puissant dans la direction choisie et aveugle à l'autre.

**5. Exemple détaillé**
$z_{obs}=2$ : $p_{bil}\approx0{,}0455$, $p_{droite}\approx0{,}0228$. Seuils à 5 % : $\lvert z\rvert>1{,}96$ contre $z>1{,}645$.

**6. Application en Data Science**
Tests de non-infériorité pour le déploiement d'un modèle moins coûteux : $H_1:\Delta>-\text{marge}$.

**7. Notions à ne pas confondre**
Tests khi-deux et F d'ANOVA : rejet dans la queue droite, mais alternative non directionnelle.

**8. Points essentiels à retenir**
Choisir le sens a priori ; dans le doute, bilatéral.

### 3.3.3 Statistique de test (*test statistic*)

**1. Définition**
Fonction $T(X)$ des données dont la loi sous $H_0$ est connue (exactement ou asymptotiquement) et qui tend à prendre des valeurs extrêmes sous $H_1$.

**2. Intuition mathématique**
Souvent un rapport signal/bruit : écart observé divisé par son erreur standard.

**3. Formule mathématique**

$$T=\frac{\hat\theta-\theta_0}{\widehat{\mathrm{SE}}(\hat\theta)}$$

Trois constructions asymptotiques équivalentes au premier ordre : Wald, score, rapport de vraisemblance $\Lambda=2[\ell(\hat\theta)-\ell(\hat\theta_0)]\xrightarrow{d}\chi^2_q$ (Wilks ; modèles emboîtés réguliers, $q$ contraintes, $\theta_0$ non au bord).

**4. Propriétés importantes**
La région de rejet est définie par des quantiles de la loi de $T$ sous $H_0$. Sans loi connue, un test par permutation la construit sous l'hypothèse d'échangeabilité.

**5. Exemple détaillé**
$\bar x=103$, $\mu_0=100$, $\sigma=15$, $n=100$ : $T=3/1{,}5=2$.

**6. Application en Data Science**
Comparaison de modèles GLM emboîtés (déviance), tests par permutation de l'importance d'une variable.

**7. Notions à ne pas confondre**
Statistique de test (dépend du $n$) et taille d'effet (grandeur de la différence).

**8. Points essentiels à retenir**
À effet fixé, $\lvert T\rvert$ croît typiquement en $\sqrt n$.

### 3.3.4 Niveau de signification et p-value (*significance level, p-value*)

**1. Définition**
$\alpha$ est le risque maximal de rejeter $H_0$ à tort, fixé a priori. La **p-value** est la probabilité, sous $H_0$, d'obtenir une statistique au moins aussi défavorable à $H_0$ que celle observée.

**2. Intuition mathématique**
La p-value mesure la surprise des données si $H_0$ (et toutes les hypothèses du modèle) est vraie.

**3. Formule mathématique**

$$p=\sup_{\theta\in\Theta_0}\mathbb{P}_\theta\big(T\ge t_{obs}\big),\qquad\text{rejet de }H_0\iff p\le\alpha$$

(grandes valeurs de $T$ défavorables à $H_0$).

**4. Propriétés importantes**
- Sous une $H_0$ simple avec $T$ continue, $p\sim\mathcal{U}(0,1)$.
- La p-value n'est **ni** $\mathbb{P}(H_0\mid\text{données})$, ni la probabilité que le résultat soit « dû au hasard », ni une taille d'effet.
- Arrêts répétés sans correction (*peeking*), sous-groupes multiples et choix a posteriori (*p-hacking*) invalident le niveau (§3.5).

**5. Exemple détaillé**
$z=2$ : $p\approx0{,}0455$, rejet à 5 %, pas à 1 %. Sur 10 tests indépendants de $H_0$ vraies à 5 %, $\mathbb{P}(\text{au moins un rejet})=1-0{,}95^{10}\approx40\,\%$.

**6. Application en Data Science**
Décision dans les tests A/B, filtrage univarié de variables (avec correction de multiplicité).

**7. Notions à ne pas confondre**
Significativité statistique et importance pratique ; voir le tableau comparatif.

**8. Points essentiels à retenir**
Rapporter p-value exacte, taille d'effet et intervalle de confiance.

### 3.3.5 Erreurs de type I et II, puissance statistique (*type I / type II errors, power*)

**1. Définition**
Type I : rejeter $H_0$ vraie (faux positif). Type II : ne pas rejeter $H_0$ fausse (faux négatif), de probabilité $\beta(\theta)$. **Puissance** : $1-\beta(\theta)$.

**2. Intuition mathématique**
Deux distributions de $T$ se chevauchent ; déplacer le seuil échange un risque contre l'autre. Seuls plus de signal ou moins de bruit réduisent les deux.

**3. Formule mathématique**

$$\pi(\theta)=\mathbb{P}_\theta(X\in\mathcal{R}),\quad\theta\in\Theta_1$$

Test Z bilatéral, avec $\lambda=\delta\sqrt n/\sigma$ :

$$\pi=\Phi(-z_{1-\alpha/2}+\lambda)+\Phi(-z_{1-\alpha/2}-\lambda)$$

**4. Propriétés importantes**
La puissance croît avec $n$, $\lvert\delta\rvert$, $\alpha$, et décroît avec $\sigma$. La puissance « observée » calculée après coup à partir de l'effet estimé n'apporte rien de plus que la p-value. Faible puissance : les effets significatifs sont surestimés (*winner's curse*).

**5. Exemple détaillé**
$\delta=3$, $\sigma=15$, $n=100$, $\alpha=0{,}05$ : $\lambda=2$, puissance $\approx0{,}516$ (bilatéral) et $0{,}639$ (unilatéral). Pour 80 % en bilatéral : $n\ge((1{,}960+0{,}842)\cdot15/3)^2\approx196{,}2$, soit 197.

**6. Application en Data Science**
Dimensionnement des expériences. Analogie avec la classification : $\alpha\leftrightarrow$ taux de faux positifs, puissance $\leftrightarrow$ rappel ; la courbe ROC est la courbe puissance/niveau quand le seuil varie.

**7. Notions à ne pas confondre**
$\alpha$ et proportion de fausses découvertes parmi les rejets (FDR), qui dépend de la prévalence des $H_0$ vraies.

**8. Points essentiels à retenir**
Une étude peu puissante qui ne rejette pas $H_0$ est non informative.

### 3.3.6 Tests paramétriques et non paramétriques (*parametric and nonparametric tests*)

**1. Définition**
Un test **paramétrique** suppose une famille de lois indexée par un paramètre de dimension finie (souvent la normalité) ; un test **non paramétrique** ne suppose pas de forme précise et s'appuie sur les rangs, les signes ou des permutations.

**2. Intuition mathématique**
On échange des hypothèses contre de la robustesse.

**3. Formule mathématique**
Efficacité asymptotique relative (ARE) du Mann-Whitney face au test t, pour un décalage de position : $3/\pi\approx0{,}955$ sous normalité, jamais inférieure à $0{,}864$, et supérieure à 1 pour des queues lourdes.

**4. Propriétés importantes**
« Non paramétrique » n'est pas « sans hypothèse » : indépendance ou échangeabilité restent requises. Les tests de rangs ne testent pas en général une égalité de moyennes. Le TCL rend les tests sur moyennes approximativement valides pour de grands $n$ (variance finie).

**5. Exemple détaillé**
Revenus très asymétriques, $n=15$ par groupe : Mann-Whitney ; $n=10^5$ et objectif = revenu moyen : test de Welch, car la question porte sur la moyenne.

**6. Application en Data Science**
Comparaison de modèles sur plusieurs jeux de données (Wilcoxon, Friedman), latences et métriques à queue lourde.

**7. Notions à ne pas confondre**
Modèle ML non paramétrique (complexité croissant avec $n$) et test non paramétrique.

**8. Points essentiels à retenir**
Choisir d'abord selon la **quantité à comparer**, puis selon les hypothèses plausibles.

### 3.3.7 Test Z (*Z-test*)

**1. Définition**
Test dont la statistique suit (exactement ou asymptotiquement) la loi $\mathcal{N}(0,1)$ sous $H_0$ : moyenne à variance connue, ou proportions en grand échantillon.

**2. Intuition mathématique**
Nombre d'erreurs standards séparant l'observation de la valeur nulle.

**3. Formule mathématique**

$$Z=\frac{\bar X-\mu_0}{\sigma/\sqrt n};\qquad Z=\frac{\hat p-p_0}{\sqrt{p_0(1-p_0)/n}};\qquad Z=\frac{\hat p_1-\hat p_2}{\sqrt{\hat p(1-\hat p)(1/n_1+1/n_2)}}$$

$\hat p$ : proportion groupée. Conditions : indépendance ; normalité ou grand $n$ (moyenne) ; effectifs attendus de succès et d'échecs suffisants (usuellement $\ge5$ à 10).

**4. Propriétés importantes**
Le test Z de deux proportions bilatéral est équivalent au khi-deux $2\times2$ non corrigé ($Z^2=\chi^2$). Exact seulement pour des données normales à $\sigma$ connu.

**5. Exemple détaillé**
112 succès sur 200, $H_0:p=0{,}5$ : $\hat p=0{,}56$, $\mathrm{SE}_0\approx0{,}0354$, $z\approx1{,}697$, $p\approx0{,}090$ (bilatéral) : non rejet à 5 %.

**6. Application en Data Science**
Tests A/B sur taux de conversion ou de clic.

**7. Notions à ne pas confondre**
Test Z et test t ($\sigma$ estimé) ; score $z$ de standardisation et statistique $Z$.

**8. Points essentiels à retenir**
Pour une proportion testée, l'erreur standard se calcule sous $H_0$.

### 3.3.8 Test t de Student à un échantillon (*one-sample t-test*)

**1. Définition**
Test de $H_0:\mu=\mu_0$ lorsque $\sigma$ est inconnu et estimé par $s$. La famille des tests t comprend aussi les versions appariée (§3.3.9) et indépendante (§3.3.10).

**2. Intuition mathématique**
Estimer $\sigma$ ajoute de l'incertitude : la loi de Student (§2.4) a des queues plus lourdes que la normale.

**3. Formule mathématique**

$$T=\frac{\bar X-\mu_0}{S/\sqrt n}\ \underset{H_0}{\sim}\ t_{n-1}$$

Exact si les $X_i$ sont i.i.d. normaux ; approximativement valide pour grand $n$ sinon.

**4. Propriétés importantes**
$t_\nu\to\mathcal{N}(0,1)$ quand $\nu\to\infty$. Robuste à une non-normalité modérée, sensible à l'asymétrie forte, aux valeurs extrêmes et surtout à la dépendance. Taille d'effet : $d=(\bar x-\mu_0)/s$.

**5. Exemple détaillé**
Fil rouge, $H_0:\mu=7$ : $t=(9-7)/1{,}570\approx1{,}274$, $\mathrm{ddl}=7$, $p\approx0{,}243$ (bilatéral). Non rejet ; $d\approx0{,}45$.

**6. Application en Data Science**
Vérifier qu'une métrique respecte une cible, significativité d'un coefficient de régression ($t$ à $n-p-1$ ddl pour $p$ prédicteurs et une constante).

**7. Notions à ne pas confondre**
Loi de Student (§2.4) et test t ; test à un échantillon et à deux.

**8. Points essentiels à retenir**
Test par défaut sur une moyenne ; examiner la distribution si $n$ est petit.

### 3.3.9 Test t apparié (*paired t-test*)

**1. Définition**
Test t à un échantillon appliqué aux différences $D_i=X_i-Y_i$ de mesures liées par paires ; $H_0:\mu_D=0$.

**2. Intuition mathématique**
Chaque unité est son propre témoin : la variabilité entre unités disparaît.

**3. Formule mathématique**

$$T=\frac{\bar D}{S_D/\sqrt n}\sim t_{n-1},\qquad \mathrm{Var}(D)=\sigma_X^2+\sigma_Y^2-2\,\mathrm{Cov}(X,Y)$$

Conditions : paires indépendantes entre elles, différences approximativement normales (pas nécessaire pour $X$ et $Y$ séparément).

**4. Propriétés importantes**
Gain de puissance si $\mathrm{Cov}(X,Y)>0$. IC : $\bar D\pm t_{n-1,1-\alpha/2}S_D/\sqrt n$.

**5. Exemple détaillé**
Temps avant $(12,15,11,14,13,16)$, après $(10,14,10,11,12,13)$ : $D=(2,1,1,3,1,3)$, $\bar D\approx1{,}833$, $s_D\approx0{,}983$, $t\approx4{,}57$, ddl 5, $p\approx0{,}0060$. IC 95 % : $[0{,}80;\,2{,}87]$. Traiter à tort les groupes comme indépendants donnerait $t\approx1{,}81$, $p\approx0{,}10$.

**6. Application en Data Science**
Comparer deux modèles sur les mêmes exemples (pertes appariées). Sur les scores de plis de validation croisée, la dépendance rend le test naïf anticonservateur : utiliser une correction (Nadeau-Bengio) ou 5×2 cv. Pour des décisions binaires appariées : test de McNemar, $\chi^2=(b-c)^2/(b+c)$ sur les désaccords (grand $b+c$).

**7. Notions à ne pas confondre**
Apparié et indépendant ; l'appariement vient du plan d'étude, pas de l'égalité des tailles.

**8. Points essentiels à retenir**
Analyser les différences.

### 3.3.10 Test t indépendant (*two-sample / Welch t-test*)

**1. Définition**
Compare les moyennes de deux groupes indépendants ; $H_0:\mu_1=\mu_2$.

**2. Intuition mathématique**
Différence des moyennes rapportée à l'erreur standard de cette différence.

**3. Formule mathématique**
Welch (variances quelconques) :

$$T=\frac{\bar X_1-\bar X_2}{\sqrt{S_1^2/n_1+S_2^2/n_2}},\quad \nu\approx\frac{(S_1^2/n_1+S_2^2/n_2)^2}{\frac{(S_1^2/n_1)^2}{n_1-1}+\frac{(S_2^2/n_2)^2}{n_2-1}}$$

Student (variances égales) :

$$T=\frac{\bar X_1-\bar X_2}{S_p\sqrt{1/n_1+1/n_2}}\sim t_{n_1+n_2-2},\quad S_p^2=\frac{(n_1-1)S_1^2+(n_2-1)S_2^2}{n_1+n_2-2}$$

Conditions : indépendance intra et inter-groupes, normalité (ou grands $n$). La loi de Welch est approchée.

**4. Propriétés importantes**
Welch est recommandé par défaut : il perd très peu quand les variances sont égales. Taille d'effet : $d$ de Cohen $=(\bar x_1-\bar x_2)/s_p$.

**5. Exemple détaillé**
A $=(23,25,28,30,34)$ : $\bar x=28$, $s^2=18{,}5$. B $=(18,20,21,24,22,21)$ : $\bar x=21$, $s^2=4$. Welch : $\mathrm{SE}\approx2{,}090$, $t\approx3{,}35$, $\nu\approx5{,}43$, $p\approx0{,}018$. Student : $t\approx3{,}58$, ddl 9, $p\approx0{,}006$ (optimiste ici). $d\approx2{,}17$.

**6. Application en Data Science**
A/B sur métriques continues (panier moyen, temps de session).

**7. Notions à ne pas confondre**
Test apparié ; comparaison de plus de deux groupes (ANOVA et non une série de tests t).

**8. Points essentiels à retenir**
Utiliser Welch sans test préalable d'égalité des variances.

### 3.3.11 Test du khi-deux (*chi-squared test*)

**1. Définition**
Compare des effectifs observés $O$ aux effectifs attendus $E$ sous $H_0$ : **ajustement** (loi spécifiée), **indépendance** ou **homogénéité** (table de contingence).

**2. Intuition mathématique**
Somme des écarts quadratiques standardisés.

**3. Formule mathématique**

$$\chi^2=\sum\frac{(O-E)^2}{E},\qquad E_{ij}=\frac{n_{i\cdot}\,n_{\cdot j}}{n}$$

Loi asymptotique $\chi^2_{df}$ : ajustement $df=K-1-m$ ($m$ paramètres estimés par MLE sur les effectifs groupés) ; table $r\times c$ : $df=(r-1)(c-1)$. Conditions : observations indépendantes, effectifs (pas des pourcentages), $E$ suffisants (règle usuelle $E\ge5$).

**4. Propriétés importantes**
Rejet à droite. Taille d'effet : $V$ de Cramér $=\sqrt{\chi^2/[n\min(r-1,c-1)]}$. La correction de Yates ($2\times2$) est conservatrice.

**5. Exemple détaillé**
Indépendance : A : 30 conversions, 70 échecs ; B : 50 et 50. $E=(40,60)$ par ligne. $\chi^2=100/40+100/60+100/40+100/60\approx8{,}33$, ddl 1, $p\approx0{,}0039$ ; avec Yates $7{,}52$, $p\approx0{,}0061$. $V\approx0{,}204$.
Ajustement : dé lancé 120 fois, effectifs $(18,22,16,14,12,38)$, $E=20$ : $\chi^2=22{,}4$, ddl 5 (seuil 11,07), $p\approx4{,}4\times10^{-4}$.

**6. Application en Data Science**
Sélection de variables catégorielles, détection de *sample ratio mismatch* en A/B, dérive de distribution.

**7. Notions à ne pas confondre**
Test du khi-deux et loi du khi-deux (§2.4) ; pour des mesures appariées, McNemar ; significativité et force de l'association.

**8. Points essentiels à retenir**
Vérifier les effectifs attendus, pas observés.

### 3.3.12 Test exact de Fisher (*Fisher's exact test*)

**1. Définition**
Test d'indépendance d'une table $2\times2$ conditionnellement à ses marges.

**2. Intuition mathématique**
À marges fixées, on énumère toutes les tables possibles et on somme les probabilités de celles au moins aussi extrêmes.

**3. Formule mathématique**
Table $\begin{pmatrix}a&b\\c&d\end{pmatrix}$, sous $H_0$ (odds ratio = 1), $a$ suit une loi hypergéométrique (§2.3) :

$$\mathbb{P}(a)=\frac{\binom{a+b}{a}\binom{c+d}{c}}{\binom{n}{a+c}}$$

**4. Propriétés importantes**
Niveau garanti quelle que soit la taille ; conservateur à cause de la discrétion. Plusieurs conventions bilatérales ; la plus courante somme les probabilités $\le\mathbb{P}(a_{obs})$. Extension $r\times c$ : Freeman-Halton.

**5. Exemple détaillé**
Table $\begin{pmatrix}8&2\\1&5\end{pmatrix}$ : marges 10, 6 (lignes), 9, 7 (colonnes), $n=16$. $\mathbb{P}(8)\approx0{,}0236$, $\mathbb{P}(9)\approx0{,}0009$, $\mathbb{P}(3)\approx0{,}0105$. Unilatéral : $p\approx0{,}0245$ ; bilatéral : $p\approx0{,}0350$. Odds ratio observé : $(8\cdot5)/(2\cdot1)=20$. Le khi-deux non corrigé donnerait $p\approx0{,}013$ (approximation douteuse, $E<5$).

**6. Application en Data Science**
Petits échantillons, événements rares, analyses d'enrichissement (bioinformatique).

**7. Notions à ne pas confondre**
Test de Fisher exact, test F de Fisher (variances, ANOVA).

**8. Points essentiels à retenir**
Choix naturel pour une table $2\times2$ à petits effectifs.

### 3.3.13 ANOVA à un facteur (*one-way analysis of variance*)

**1. Définition**
Test de $H_0:\mu_1=\dots=\mu_k$ pour $k$ groupes indépendants, contre : au moins deux moyennes diffèrent. Les extensions (plans factoriels, ANCOVA, mesures répétées) sont traitées en §3.5.

**2. Intuition mathématique**
La variabilité **entre** groupes est-elle grande devant la variabilité **à l'intérieur** ?

**3. Formule mathématique**
Modèle $Y_{ij}=\mu_i+\varepsilon_{ij}$, $\varepsilon_{ij}$ i.i.d. $\mathcal{N}(0,\sigma^2)$.

$$\underbrace{\sum_{i,j}(Y_{ij}-\bar Y)^2}_{SC_T}=\underbrace{\sum_i n_i(\bar Y_i-\bar Y)^2}_{SC_B}+\underbrace{\sum_{i,j}(Y_{ij}-\bar Y_i)^2}_{SC_W},\qquad F=\frac{SC_B/(k-1)}{SC_W/(N-k)}\sim F_{k-1,N-k}$$

Conditions : indépendance, normalité des résidus, homoscédasticité (sinon ANOVA de Welch).

**4. Propriétés importantes**
$\mathbb{E}[SC_W/(N-k)]=\sigma^2$ ; le numérateur l'égale en espérance sous $H_0$ et la dépasse sinon. Pour $k=2$, $F=t^2$ (Student). Tailles d'effet : $\eta^2=SC_B/SC_T$, et $\omega^2$ moins biaisé. Un rejet n'indique pas quelles moyennes diffèrent : post-hoc (Tukey HSD) ou contrastes.

**5. Exemple détaillé**
A $=(5,7,6,6)$, B $=(8,9,7,8)$, C $=(10,9,11,10)$. Moyennes 6, 8, 10 ; globale 8. $SC_B=4(4+0+4)=32$ ; $SC_W=2+2+2=6$. $F=16/(6/9)=24$, ddl $(2,9)$, $p\approx2{,}5\times10^{-4}$. $\eta^2\approx0{,}842$, $\omega^2\approx0{,}793$. Tukey : A–B et B–C $p\approx0{,}018$, A–C $p\approx0{,}0002$.

**6. Application en Data Science**
Tests A/B/n, filtrage univarié (`f_classif`), décomposition de la variance expliquée en régression (l'ANOVA est un modèle linéaire à indicatrices).

**7. Notions à ne pas confondre**
ANOVA (compare des moyennes) et test d'égalité de variances (Levene, Brown-Forsythe) ; MANOVA (plusieurs réponses).

**8. Points essentiels à retenir**
Un test global, puis des comparaisons corrigées.

### 3.3.14 MANOVA (*multivariate analysis of variance*)

**1. Définition**
Généralisation de l'ANOVA à une réponse vectorielle $\mathbf{y}\in\mathbb{R}^p$ : $H_0:\boldsymbol\mu_1=\dots=\boldsymbol\mu_k$.

**2. Intuition mathématique**
On compare des matrices de dispersion. Des groupes peu séparés sur chaque variable peuvent l'être nettement selon une combinaison linéaire.

**3. Formule mathématique**

$$H=\sum_i n_i(\bar{\mathbf{y}}_i-\bar{\mathbf{y}})(\bar{\mathbf{y}}_i-\bar{\mathbf{y}})^{\top},\qquad E=\sum_{i,j}(\mathbf{y}_{ij}-\bar{\mathbf{y}}_i)(\mathbf{y}_{ij}-\bar{\mathbf{y}}_i)^{\top}$$

$$\Lambda_{\text{Wilks}}=\frac{\det E}{\det(E+H)}=\prod_\ell\frac{1}{1+\lambda_\ell}$$

$\lambda_\ell$ : valeurs propres de $E^{-1}H$. Autres statistiques : trace de Pillai $\mathrm{tr}[H(H+E)^{-1}]$, Hotelling-Lawley $\sum\lambda_\ell$, plus grande racine de Roy. Pour $p=2$ (exact) :

$$F=\frac{1-\sqrt\Lambda}{\sqrt\Lambda}\cdot\frac{N-k-1}{k-1}\sim F_{2(k-1),\,2(N-k-1)}$$

Conditions : indépendance, normalité multivariée des résidus, matrices de covariance égales (test de Box), $E$ inversible ($N-k\ge p$).

**4. Propriétés importantes**
Invariante par transformation affine inversible des réponses. Pillai est la plus robuste. Pour $k=2$ : équivalente au $T^2$ de Hotelling. Les directions propres sont les axes discriminants (LDA, §3.5).

**5. Exemple détaillé**
Trois groupes de 4 points de $\mathbb{R}^2$ :
G1 : (2,3),(3,4),(4,4),(3,5) ; G2 : (4,6),(5,6),(5,8),(6,8) ; G3 : (6,4),(7,5),(8,5),(7,6).
Moyennes $(3,4)$, $(5,7)$, $(7,5)$. On obtient $E=\begin{pmatrix}6&4\\4&8\end{pmatrix}$, $H=\begin{pmatrix}32&8\\8&18{,}67\end{pmatrix}$ (arrondi), $\Lambda\approx0{,}0368$, $F\approx16{,}85$, ddl $(4,16)$, $p\approx1{,}4\times10^{-5}$. Pillai $\approx1{,}577$.

**6. Application en Data Science**
Effet d'un traitement sur plusieurs KPI corrélés ; séparabilité de classes dans un espace de représentations de dimension réduite.

**7. Notions à ne pas confondre**
MANOVA et plusieurs ANOVA séparées (ignorent les corrélations) ; MANOVA et LDA (test contre classification).

**8. Points essentiels à retenir**
Un test conjoint fondé sur $E^{-1}H$ ; il exige $N$ nettement supérieur à $p$.

### 3.3.15 Test de corrélation (*correlation test*)

**1. Définition**
Test de $H_0:\rho=0$ (Pearson) ou d'absence d'association monotone (Spearman, Kendall).

**2. Intuition mathématique**
Un même $r$ est d'autant plus convaincant que $n$ est grand.

**3. Formule mathématique**

$$T=r\sqrt{\frac{n-2}{1-r^2}}\ \underset{H_0}{\sim}\ t_{n-2}$$

Exact sous normalité bivariée (il suffit que l'une des variables soit normale et indépendante de l'autre). IC par la transformation de Fisher : $z=\mathrm{artanh}(r)\approx\mathcal{N}\big(\mathrm{artanh}(\rho),\,1/(n-3)\big)$.

**4. Propriétés importantes**
Équivalent au test de la pente en régression simple. Pour $\rho_0\ne0$, utiliser Fisher. Sur des séries temporelles non stationnaires, risque de corrélations fallacieuses.

**5. Exemple détaillé**
$r=0{,}45$, $n=30$ : $t\approx2{,}67$, ddl 28, $p\approx0{,}013$. IC 95 % : $z\approx0{,}485\pm1{,}96\times0{,}192$, soit $\rho\in[0{,}107;\,0{,}697]$. Pour les données de §3.1.12 ($n=5$, $r\approx0{,}804$) : $p\approx0{,}10$, non significatif malgré un $r$ élevé.

**6. Application en Data Science**
Criblage de variables (avec correction de multiplicité).

**7. Notions à ne pas confondre**
Significativité et force : avec $n=10^6$, $r=0{,}01$ est significatif mais négligeable.

**8. Points essentiels à retenir**
Donner $r$, son IC et un nuage de points.

### 3.3.16 Test de Mann-Whitney (*Mann-Whitney U / Wilcoxon rank-sum*)

**1. Définition**
Test de rangs pour deux échantillons indépendants ; $H_0:F_X=F_Y$, sensible à $\mathbb{P}(X>Y)+\tfrac12\mathbb{P}(X=Y)\ne\tfrac12$.

**2. Intuition mathématique**
Compte les paires $(x_i,y_j)$ où $x$ l'emporte.

**3. Formule mathématique**

$$U_X=R_X-\frac{n_1(n_1+1)}{2}=\sum_{i,j}\Big[\mathbf{1}\{x_i>y_j\}+\tfrac12\mathbf{1}\{x_i=y_j\}\Big]$$

$R_X$ : somme des rangs de $X$ dans l'échantillon fusionné. Grands $n$ : $U\approx\mathcal{N}\big(n_1n_2/2,\;n_1n_2(n_1+n_2+1)/12\big)$ (variance à corriger en cas d'ex æquo).

**4. Propriétés importantes**
$U_X+U_Y=n_1n_2$. Ce n'est un test de médianes que si les lois ne diffèrent que par un décalage. Taille d'effet : delta de Cliff $=2U_X/(n_1n_2)-1$.

**5. Exemple détaillé**
X $=(12,15,18,20,25)$, Y $=(10,11,13,14,16,17)$. Rangs de X : $3,6,9,10,11$, $R_X=39$, $U_X=24$, $U_Y=6$. $p\approx0{,}126$ (exact, bilatéral). $\delta=0{,}6$.

**6. Application en Data Science**
$\mathrm{AUC}=U_X/(n_1n_2)$ quand $X$ = scores des positifs et $Y$ = scores des négatifs.

**7. Notions à ne pas confondre**
Wilcoxon **signé** (apparié, §3.3.17) et Wilcoxon **rank-sum** (= Mann-Whitney).

**8. Points essentiels à retenir**
Alternative de rangs au test t indépendant ; il teste une dominance stochastique, pas une différence de moyennes.

### 3.3.17 Test des rangs signés de Wilcoxon (*Wilcoxon signed-rank test*)

**1. Définition**
Test de symétrie autour de 0 de la loi des différences appariées (ou d'une médiane spécifiée à un échantillon).

**2. Intuition mathématique**
Utilise le signe **et** le rang de l'amplitude des différences.

**3. Formule mathématique**

$$W^+=\sum_{D_i>0}\mathrm{rang}(\lvert D_i\rvert),\quad \mathbb{E}[W^+]=\frac{n(n+1)}4,\quad \mathrm{Var}(W^+)=\frac{n(n+1)(2n+1)}{24}$$

$n$ après retrait des différences nulles (convention usuelle) ; sans ex æquo pour la variance. Conditions : paires indépendantes, différences symétriques sous $H_0$, échelle permettant de classer les écarts.

**4. Propriétés importantes**
ARE face au test t : $3/\pi$ sous normalité. Plus puissant que le test du signe, qui n'exige pas la symétrie. Taille d'effet : corrélation bisériale de rang $(W^+-W^-)/(W^++W^-)$.

**5. Exemple détaillé**
$D=(5,-2,8,3,-1,7,4,6)$ : rangs de $\lvert D\rvert$ : $(5,2,8,3,1,7,4,6)$. $W^-=3$, $W^+=33$ ; $p\approx0{,}039$ (exact, bilatéral). Sur les données de §3.3.9 (toutes différences positives, $n=6$) : $p=2/2^6\approx0{,}031$.

**6. Application en Data Science**
Comparaison de deux algorithmes sur plusieurs jeux de données (recommandation de Demšar).

**7. Notions à ne pas confondre**
Test du signe ; Mann-Whitney (groupes indépendants).

**8. Points essentiels à retenir**
Alternative de rangs au test t apparié, sous symétrie.

### 3.3.18 Test de Kruskal-Wallis (*Kruskal-Wallis test*)

**1. Définition**
Extension de Mann-Whitney à $k$ groupes indépendants : ANOVA sur les rangs.

**2. Intuition mathématique**
Les rangs moyens des groupes s'écartent-ils trop du rang moyen global $(N+1)/2$ ?

**3. Formule mathématique**

$$H=\frac{12}{N(N+1)}\sum_{i=1}^k\frac{R_i^2}{n_i}-3(N+1),\qquad H\approx\chi^2_{k-1}$$

$R_i$ : somme des rangs du groupe $i$. Ex æquo : diviser par $1-\sum(t^3-t)/(N^3-N)$, $t$ étant la taille de chaque groupe d'ex æquo. Approximation valable pour des $n_i$ pas trop petits.

**4. Propriétés importantes**
Teste l'égalité des lois ; interprétable en médianes seulement sous formes identiques. Post-hoc : test de Dunn avec correction.

**5. Exemple détaillé**
Données de §3.3.13 : $R=(10{,}5;\,26;\,41{,}5)$, $N=12$. $H_{brut}\approx9{,}24$ ; cinq paires d'ex æquo, correction $\approx0{,}9825$, $H\approx9{,}40$, ddl 2, $p\approx0{,}0091$ (asymptotique).

**6. Application en Data Science**
Comparer une métrique asymétrique entre plusieurs segments.

**7. Notions à ne pas confondre**
Test de Friedman (groupes appariés, $k\ge3$).

**8. Points essentiels à retenir**
Test global non paramétrique, à compléter par des comparaisons deux à deux.

### 3.3.19 Test de Kolmogorov-Smirnov (*Kolmogorov-Smirnov test*)

**1. Définition**
Compare une CDF empirique à une loi continue entièrement spécifiée (un échantillon), ou deux CDF empiriques.

**2. Intuition mathématique**
Plus grand écart vertical entre les deux fonctions de répartition.

**3. Formule mathématique**

$$D_n=\sup_x\lvert\hat F_n(x)-F_0(x)\rvert,\qquad D_{n,m}=\sup_x\lvert\hat F_n(x)-\hat G_m(x)\rvert$$

Asymptotiquement sous $H_0$, $\sqrt n\,D_n$ suit la loi de Kolmogorov (rejet à 5 % si $D_n\gtrsim1{,}358/\sqrt n$, grand $n$) ; pour deux échantillons, remplacer $n$ par $nm/(n+m)$.

**4. Propriétés importantes**
Sans distribution (pour $F_0$ continue) ; invariant par transformation croissante ; sensible surtout près du centre (Anderson-Darling pondère les queues). Si les paramètres de $F_0$ sont estimés sur les mêmes données, les seuils standard sont faux : Lilliefors ou bootstrap paramétrique.

**5. Exemple détaillé**
$F_0=\mathcal{U}(0,1)$, échantillon $(0{,}05;0{,}2;0{,}3;0{,}55;0{,}9)$. Calculer $\max_i\{i/n-x_{(i)},\;x_{(i)}-(i-1)/n\}$ : maximum atteint en $0{,}3$, $D_5=0{,}6-0{,}3=0{,}3$. Seuil exact à 5 % $\approx0{,}563$ (l'approximation asymptotique donne 0,607) ; $p\approx0{,}66$. Avec les deux échantillons de §3.3.16 : $D=0{,}6$, $p\approx0{,}24$.

**6. Application en Data Science**
Détection de dérive de variables continues ; statistique KS en scoring (écart maximal entre CDF des scores positifs et négatifs).

**7. Notions à ne pas confondre**
Test de normalité de Shapiro-Wilk (plus puissant pour ce but) ; statistique KS et AUC.

**8. Points essentiels à retenir**
Détecte toute différence de loi, avec une puissance modérée dans les queues ; à grand $n$, des écarts négligeables deviennent significatifs.

### Comparatif : p-value vs niveau de signification

| Critère | p-value | $\alpha$ |
|---|---|---|
| Nature | variable aléatoire (dépend des données) | constante choisie |
| Moment | après la collecte | avant la collecte |
| Sens | compatibilité des données avec $H_0$ | risque de type I toléré |
| Décision | rejet si $p\le\alpha$ | définit la région de rejet |
| Erreur d'interprétation | « probabilité que $H_0$ soit vraie » | « taux de fausses découvertes » |

### Comparatif : Erreur de type I vs erreur de type II

| Critère | Type I | Type II |
|---|---|---|
| Définition | rejeter $H_0$ vraie | conserver $H_0$ fausse |
| Équivalent classification | faux positif | faux négatif |
| Probabilité | $\le\alpha$ | $\beta(\theta)$ |
| Contrôle | choix du seuil | $n$, taille d'effet, variance, plan |
| Complément | $1-\alpha$ (au moins) | puissance $1-\beta$ |

### Comparatif : Tests paramétriques vs non paramétriques

| Critère | Paramétriques | Non paramétriques |
|---|---|---|
| Hypothèses | forme de loi (souvent normale) | plus faibles (indépendance, parfois symétrie) |
| Cible | moyennes, variances | rangs, lois, dominance stochastique |
| Puissance | optimale si le modèle est exact | proche, parfois supérieure (queues lourdes) |
| Valeurs extrêmes | sensibles | résistants (tests de rangs) |
| Taille d'effet et IC | directs | moins immédiats (Cliff, Hodges-Lehmann) |
| Exemples | Z, t, ANOVA, MANOVA | Mann-Whitney, Wilcoxon, Kruskal-Wallis, KS |

### Aide au choix d'un test

| Question | Plan | Hypothèses paramétriques plausibles | Alternative (rangs, exacte) |
|---|---|---|---|
| Une moyenne / position vs référence | un échantillon | t (§3.3.8) ; Z si $\sigma$ connu | Wilcoxon signé, test du signe |
| Deux mesures sur les mêmes unités | apparié | t apparié (§3.3.9) | Wilcoxon signé |
| Deux groupes, réponse continue | indépendants | Welch (§3.3.10) | Mann-Whitney |
| $\ge3$ groupes, réponse continue | indépendants | ANOVA (Welch si variances inégales) | Kruskal-Wallis |
| $\ge3$ mesures par unité | apparié | ANOVA à mesures répétées, modèle mixte | Friedman |
| Plusieurs réponses continues | groupes | MANOVA (§3.3.14) | PERMANOVA |
| Une proportion vs référence | binaire | Z (grand $n$) | binomial exact |
| Deux proportions | indépendants | Z ou khi-deux | Fisher exact |
| Deux réponses binaires | apparié | McNemar (grand $n$) | McNemar exact |
| Association de deux catégorielles | contingence | khi-deux | Fisher / permutation |
| Association de deux quantitatives | paires | Pearson | Spearman, Kendall |
| Conformité à une loi | un échantillon | khi-deux (classes) | KS, Anderson-Darling |
| Égalité de deux distributions | indépendants | — | KS à deux échantillons |

Avant de choisir : (1) les observations sont-elles indépendantes ou appariées ? (2) quelle quantité répond à la question ? (3) combien de tests, et quelle correction (§3.5) ?

---

## 3.4. Régression et modélisation statistique

Fil rouge : $x=(1,2,3,4,5)$, $y=(2,4,5,4,5)$, avec $n=5$, $\bar x=3$, $\bar y=4$, $S_{xx}=\sum(x_i-\bar x)^2=10$, $S_{xy}=\sum(x_i-\bar x)(y_i-\bar y)=6$.

### 3.4.1 Régression linéaire simple (*Simple linear regression*)

**1. Définition**

Modèle expliquant une réponse quantitative $Y$ par une seule variable $x$ au moyen d'une espérance conditionnelle affine : $\mathbb{E}[Y\mid X=x]=\beta_0+\beta_1x$.

**2. Intuition mathématique**

La droite décrit la *moyenne* de $Y$ à $x$ fixé, non chaque observation. L'erreur $\varepsilon$ regroupe tout ce que $x$ n'explique pas. La pente est la variation moyenne de $Y$ associée à une unité de plus de $x$.

**3. Formule mathématique**

$$
Y_i=\beta_0+\beta_1x_i+\varepsilon_i,\qquad \hat\beta_1=\frac{S_{xy}}{S_{xx}}=r\,\frac{s_y}{s_x},\qquad \hat\beta_0=\bar y-\hat\beta_1\bar x
$$

$$
s^2=\frac{\mathrm{SSE}}{n-2},\qquad \mathrm{SE}(\hat\beta_1)=\frac{s}{\sqrt{S_{xx}}},\qquad t=\frac{\hat\beta_1}{\mathrm{SE}(\hat\beta_1)}\sim t_{n-2}\ \text{sous } H_0:\beta_1=0
$$

$\mathrm{SSE}=\sum(y_i-\hat y_i)^2$, $r$ : corrélation de Pearson (§3.1), $s_x,s_y$ : écarts-types. Conditions : $S_{xx}>0$ ; la loi de Student exacte exige des erreurs gaussiennes i.i.d.

**4. Propriétés importantes**

- La droite passe par $(\bar x,\bar y)$.
- Avec constante, $\sum e_i=0$ et $\sum x_ie_i=0$.
- $R^2=r^2$.
- Asymétrie : la régression de $y$ sur $x$ n'est pas l'inverse de celle de $x$ sur $y$ ; le produit des deux pentes vaut $r^2$.

**5. Exemple détaillé**

$\hat\beta_1=6/10=0{,}6$ ; $\hat\beta_0=4-0{,}6\times3=2{,}2$. Valeurs ajustées : $(2{,}8;\,3{,}4;\,4;\,4{,}6;\,5{,}2)$. Résidus : $(-0{,}8;\,0{,}6;\,1;\,-0{,}6;\,-0{,}2)$, d'où $\mathrm{SSE}=2{,}4$, $s^2=0{,}8$, $\mathrm{SE}(\hat\beta_1)\approx0{,}283$, $t\approx2{,}12$, p-value bilatérale $\approx0{,}124$. L'IC à 95 % de la pente, $0{,}6\pm0{,}90$, contient 0.

**6. Application en Data Science**

Modèle de référence (*baseline*), analyse de tendance, calibration d'un capteur, estimation d'un effet en test A/B (régression sur l'indicatrice du groupe).

**7. Notions à ne pas confondre**

Corrélation (symétrique, sans unité) et pente (asymétrique, avec unité) ; association et causalité ; erreur $\varepsilon_i$ (inobservable) et résidu $e_i$ (calculé).

**8. Points essentiels à retenir**

Pente $=S_{xy}/S_{xx}$. Une pente forte n'implique pas sa significativité, et un petit échantillon laisse une grande incertitude.

### 3.4.2 Régression linéaire multiple (*Multiple linear regression*)

**1. Définition**

Modèle $\mathbf{y}=X\boldsymbol\beta+\boldsymbol\varepsilon$, avec $X\in\mathbb{R}^{n\times(p+1)}$ (colonne de 1 incluse), $\boldsymbol\beta\in\mathbb{R}^{p+1}$.

**2. Intuition mathématique**

On projette $\mathbf{y}$ sur l'espace engendré par les colonnes de $X$ (§4.4). Chaque $\beta_j$ mesure l'effet partiel de $x_j$, les autres régresseurs étant maintenus constants.

**3. Formule mathématique**

$$
y_i=\beta_0+\sum_{j=1}^p\beta_jx_{ij}+\varepsilon_i,\qquad F=\frac{(\mathrm{SST}-\mathrm{SSE})/p}{\mathrm{SSE}/(n-p-1)}\sim F_{p,\,n-p-1}
$$

$\mathrm{SST}=\sum(y_i-\bar y)^2$. La statistique $F$ teste $H_0:\beta_1=\dots=\beta_p=0$, sous erreurs gaussiennes, avec $n>p+1$.

**4. Propriétés importantes**

- Théorème de Frisch-Waugh-Lovell : $\hat\beta_j$ est la pente de la régression de $\mathbf{y}$ résidualisé sur $\mathbf{x}_j$ résidualisé, tous deux par rapport aux autres variables.
- Biais de variable omise : omettre une variable liée à la fois à $y$ et à $x_j$ biaise $\hat\beta_j$.
- « Linéaire » signifie linéaire en $\boldsymbol\beta$ : interactions, logarithmes et polynômes sont permis.

**5. Exemple détaillé**

$x_1=(1,2,3,4,5)$, $x_2=(2,1,4,3,5)$, $y=(6,3,10,11,15)$. Les équations normales donnent $\hat y=0+1\,x_1+2\,x_2$, résidus $(1,-1,-1,1,0)$, $\mathrm{SSE}=4$, $\mathrm{SST}=86$, $R^2\approx0{,}953$, $F=20{,}5$ ($p\approx0{,}047$). La régression sur $x_1$ seul donne une pente de $2{,}6$ au lieu de 1 : elle absorbe l'effet de $x_2$, corrélé à $x_1$.

**6. Application en Data Science**

Prévision tabulaire, ajustement sur des covariables de confusion, couche linéaire d'un réseau de neurones (§4.8).

**7. Notions à ne pas confondre**

*Multiple* (plusieurs prédicteurs) et *multivariée* (plusieurs réponses) ; effet partiel et corrélation marginale, qui peuvent être de signes opposés.

**8. Points essentiels à retenir**

Un coefficient s'interprète « toutes choses égales par ailleurs », relativement aux variables incluses dans le modèle.

### 3.4.3 Méthode des moindres carrés (*Ordinary Least Squares, OLS*)

**1. Définition**

Estimateur minimisant la somme des carrés des résidus.

**2. Intuition mathématique**

Géométriquement, $\hat{\mathbf y}$ est la projection orthogonale de $\mathbf y$ sur $\mathrm{Im}(X)$ : le résidu est orthogonal à chaque colonne. L'algorithmique (QR, pseudo-inverse) relève des §4.3 et §4.6.

**3. Formule mathématique**

$$
\hat{\boldsymbol\beta}=\arg\min_{\boldsymbol\beta}\Vert\mathbf y-X\boldsymbol\beta\Vert_2^2,\qquad X^{\top}X\hat{\boldsymbol\beta}=X^{\top}\mathbf y,\qquad \hat{\boldsymbol\beta}=(X^{\top}X)^{-1}X^{\top}\mathbf y
$$

$$
\hat{\mathbf y}=H\mathbf y,\quad H=X(X^{\top}X)^{-1}X^{\top},\qquad \mathrm{Var}(\hat{\boldsymbol\beta}\mid X)=\sigma^2(X^{\top}X)^{-1},\qquad \hat\sigma^2=\frac{\mathrm{SSE}}{n-p-1}
$$

La forme explicite exige $X$ de rang colonne plein ; la variance suppose des erreurs homoscédastiques et non corrélées.

**4. Propriétés importantes**

- Gauss-Markov : si $\mathbb{E}[\boldsymbol\varepsilon\mid X]=0$ et $\mathrm{Var}(\boldsymbol\varepsilon\mid X)=\sigma^2I$, OLS est le meilleur estimateur linéaire sans biais (BLUE). La normalité n'est pas requise.
- Sous erreurs gaussiennes, OLS coïncide avec le MLE de $\boldsymbol\beta$ (§2.7).
- $H$ est symétrique, idempotente, de trace $p+1$.
- Sensible aux valeurs extrêmes (perte quadratique).

**5. Exemple détaillé**

Fil rouge :

$$
X^{\top}X=\begin{pmatrix}5&15\\15&55\end{pmatrix},\quad X^{\top}\mathbf y=\begin{pmatrix}20\\66\end{pmatrix},\quad \hat{\boldsymbol\beta}=\frac1{50}\begin{pmatrix}55&-15\\-15&5\end{pmatrix}\begin{pmatrix}20\\66\end{pmatrix}=\begin{pmatrix}2{,}2\\0{,}6\end{pmatrix}
$$

**6. Application en Data Science**

Solution analytique de référence ; en grande dimension ou grand volume, on lui préfère la descente de gradient, avec $\nabla=2X^{\top}(X\boldsymbol\beta-\mathbf y)$ (§4.8).

**7. Notions à ne pas confondre**

OLS (critère d'estimation) et régression linéaire (modèle) ; OLS, WLS (poids) et GLS (covariance d'erreur générale) ; OLS (erreurs verticales) et moindres carrés totaux (distances orthogonales).

**8. Points essentiels à retenir**

Ne pas inverser numériquement $X^{\top}X$ : son conditionnement est le carré de celui de $X$ (§4.7). Utiliser QR ou SVD.

### 3.4.4 Hypothèses de la régression linéaire (*Regression assumptions*)

**1. Définition**

Conditions sous lesquelles les propriétés d'OLS et les procédures d'inférence sont valides.

**2. Intuition mathématique**

Chaque hypothèse protège un résultat précis ; une violation n'invalide pas tout.

**3. Formule mathématique**

| Hypothèse | Écriture | Si violée | Remède |
|---|---|---|---|
| Linéarité en $\boldsymbol\beta$, forme correcte | $\mathbb{E}[\mathbf y\mid X]=X\boldsymbol\beta$ | biais | transformations, splines |
| Exogénéité | $\mathbb{E}[\boldsymbol\varepsilon\mid X]=0$ | biais, inconsistance | variables instrumentales, plan expérimental |
| Rang plein | $\mathrm{rang}(X)=p+1$ | non-identifiabilité | supprimer, régulariser |
| Homoscédasticité | $\mathrm{Var}(\varepsilon_i\mid X)=\sigma^2$ | erreurs standards fausses | erreurs robustes, WLS |
| Non-autocorrélation | $\mathrm{Cov}(\varepsilon_i,\varepsilon_j\mid X)=0$, $i\neq j$ | erreurs standards fausses | HAC, GLS |
| Normalité | $\boldsymbol\varepsilon\mid X\sim\mathcal N(0,\sigma^2I)$ | tests non exacts en petit échantillon | bootstrap, TCL |

**4. Propriétés importantes**

- Aucune normalité n'est requise sur $X$ ni sur la loi marginale de $Y$.
- L'absence de biais repose sur linéarité, exogénéité et rang plein.
- Pour $n$ grand, le TCL (§2.6) rend l'inférence approximativement valide sans normalité, sous conditions de moments et de levier.

**5. Exemple détaillé**

Si $Y=x^2+\varepsilon$ avec $x$ symétrique autour de 0, la pente linéaire théorique est nulle : le modèle conclut à l'absence de relation alors qu'elle est forte. Le graphe des résidus, en U, révèle l'erreur de spécification.

**6. Application en Data Science**

Pour la prédiction pure, l'erreur hors échantillon prime ; pour l'explication et la causalité, l'exogénéité est décisive et ne se teste pas à partir des seuls résidus, orthogonaux à $X$ par construction.

**7. Notions à ne pas confondre**

Normalité des erreurs et normalité des variables ; indépendance et simple non-corrélation.

**8. Points essentiels à retenir**

Ordre de gravité usuel : exogénéité et spécification, puis dépendance et variance, enfin normalité.

### 3.4.5 Multicolinéarité (*Multicollinearity*)

**1. Définition**

Dépendance linéaire exacte ou approchée entre régresseurs.

**2. Intuition mathématique**

Si deux variables bougent ensemble, les données renseignent sur leur effet cumulé mais mal sur leurs effets séparés : $X^{\top}X$ est presque singulière.

**3. Formule mathématique**

$$
\mathrm{VIF}_j=\frac1{1-R_j^2},\qquad \mathrm{Var}(\hat\beta_j)=\frac{\sigma^2}{S_{jj}}\,\mathrm{VIF}_j
$$

$R_j^2$ : $R^2$ de la régression de $x_j$ sur les autres régresseurs ; $S_{jj}=\sum_i(x_{ij}-\bar x_j)^2$. Modèle avec constante, erreurs homoscédastiques et non corrélées.

**4. Propriétés importantes**

- Ne biaise pas OLS (hors colinéarité parfaite, où il n'est pas unique) mais gonfle la variance.
- Seuils $\mathrm{VIF}>5$ ou $10$ : conventions, non théorèmes.
- Diagnostic complémentaire : nombre de conditionnement de $X$ standardisée (§4.7).

**5. Exemple détaillé**

Exemple du §3.4.2 : $r_{12}=0{,}8$, donc $\mathrm{VIF}=1/(1-0{,}64)\approx2{,}78$. Avec $\hat\sigma^2=4/2=2$, $\mathrm{SE}(\hat\beta_j)=\sqrt{2\times2{,}78/10}\approx0{,}745$, d'où $t_1\approx1{,}34$ et $t_2\approx2{,}68$, inférieurs au seuil $t_{2;0{,}975}\approx4{,}30$. Le modèle est globalement significatif ($p\approx0{,}047$) sans qu'aucune pente le soit. Pour $r=0{,}99$, $\mathrm{VIF}\approx50$.

**6. Application en Data Science**

Coefficients instables, importances de variables partagées arbitrairement. Remèdes : retrait ou agrégation de variables, ridge (§3.4.13), PCA (§3.5.3). Piège : garder toutes les indicatrices d'une variable catégorielle avec la constante.

**7. Notions à ne pas confondre**

Corrélation deux à deux et multicolinéarité : une dépendance entre plusieurs variables peut exister avec des corrélations par paires modérées.

**8. Points essentiels à retenir**

Problème d'identification des effets individuels, souvent bénin pour la prédiction si la structure de corrélation reste stable.

### 3.4.6 Hétéroscédasticité (*Heteroscedasticity*)

**1. Définition**

La variance conditionnelle de l'erreur dépend des observations : $\mathrm{Var}(\varepsilon_i\mid X)=\sigma_i^2$.

**2. Intuition mathématique**

Le nuage des résidus prend une forme d'entonnoir : certaines observations sont plus bruitées et devraient peser moins.

**3. Formule mathématique**

Estimateur « sandwich » de White (HC0), puis test de Breusch-Pagan (version de Koenker) :

$$
\widehat{\mathrm{Var}}(\hat{\boldsymbol\beta})=(X^{\top}X)^{-1}X^{\top}\mathrm{diag}(e_i^2)\,X\,(X^{\top}X)^{-1},\qquad \mathrm{LM}=nR^2_{\text{aux}}\overset{\approx}{\sim}\chi^2_q
$$

$R^2_{\text{aux}}$ provient de la régression des $e_i^2$ sur $q$ variables explicatives de la variance. Validité asymptotique.

**4. Propriétés importantes**

- OLS reste sans biais mais n'est plus BLUE.
- Les erreurs standards classiques peuvent être sous- ou surestimées.
- HC3 (division de $e_i^2$ par $(1-h_{ii})^2$) est préférable en petit échantillon.
- WLS avec $w_i=1/\sigma_i^2$ est efficace si les variances sont connues à un facteur près.

**5. Exemple détaillé**

$n=100$, un régresseur, $R^2_{\text{aux}}=0{,}08$ : $\mathrm{LM}=8$, $p\approx0{,}0047$ sous $\chi^2_1$. On rejette l'homoscédasticité.

**6. Application en Data Science**

Revenus, ventes ou durées : une transformation logarithmique stabilise souvent la variance. En Deep Learning, prédire $\sigma^2(x)$ avec la vraisemblance gaussienne modélise l'incertitude aléatoire.

**7. Notions à ne pas confondre**

Variance non constante (hétéroscédasticité) et erreurs dépendantes (autocorrélation) ; hétéroscédasticité conditionnelle temporelle (modèles ARCH/GARCH).

**8. Points essentiels à retenir**

Elle affecte d'abord l'inférence : diagnostiquer par graphe, puis utiliser des erreurs robustes.

### 3.4.7 Autocorrélation des résidus (*Residual autocorrelation*)

**1. Définition**

Corrélation entre erreurs à des instants (ou positions) différents, par exemple $\varepsilon_t=\rho\varepsilon_{t-1}+u_t$.

**2. Intuition mathématique**

Les erreurs ont de la mémoire : l'information effective est inférieure à $n$ observations.

**3. Formule mathématique**

$$
\mathrm{DW}=\frac{\sum_{t=2}^n(e_t-e_{t-1})^2}{\sum_{t=1}^ne_t^2}\approx2(1-\hat\rho_1)
$$

$\hat\rho_1$ : autocorrélation d'ordre 1 des résidus. Durbin-Watson suppose une constante et des régresseurs strictement exogènes (pas de $y_{t-1}$). Pour des ordres supérieurs : Breusch-Godfrey ou Ljung-Box.

**4. Propriétés importantes**

- $\mathrm{DW}\in[0,4]$ ; $\approx2$ sans autocorrélation, $<2$ positive, $>2$ négative.
- Avec régresseurs exogènes, OLS reste sans biais, mais les erreurs standards sont fausses (souvent trop petites si $\rho>0$).
- Avec $y_{t-1}$ parmi les régresseurs, l'autocorrélation rend OLS inconsistant.

**5. Exemple détaillé**

$e=(1;\,0{,}8;\,0{,}3;\,-0{,}4;\,-0{,}9;\,-0{,}8)$ : numérateur $1{,}04$, dénominateur $3{,}34$, $\mathrm{DW}\approx0{,}31$, signe d'une forte autocorrélation positive. L'approximation $1-\mathrm{DW}/2\approx0{,}84$ diffère de $\hat\rho_1\approx0{,}60$ à cause des effets de bord sur six points.

**6. Application en Data Science**

Prévision de séries : des résidus autocorrélés signalent une information non exploitée. La validation croisée doit respecter la chronologie. Deux séries intégrées indépendantes peuvent produire une régression fallacieuse (*spurious regression*).

**7. Notions à ne pas confondre**

Autocorrélation de la série (§3.5.8) et autocorrélation des résidus après modélisation.

**8. Points essentiels à retenir**

Remèdes : ajouter la dynamique, différencier, utiliser des erreurs HAC (Newey-West) ou des erreurs ARMA.

### 3.4.8 Résidus et diagnostics (*Residuals and diagnostics*)

**1. Définition**

Résidu : $e_i=y_i-\hat y_i$. Les diagnostics examinent résidus, levier et influence pour détecter les défauts du modèle.

**2. Intuition mathématique**

Un point peut être atypique en $y$ (grand résidu), en $x$ (fort levier), ou modifier fortement l'ajustement (influence).

**3. Formule mathématique**

$$
h_{ii}=H_{ii},\qquad r_i=\frac{e_i}{\hat\sigma\sqrt{1-h_{ii}}},\qquad D_i=\frac{r_i^2}{p+1}\cdot\frac{h_{ii}}{1-h_{ii}}
$$

$r_i$ : résidu studentisé interne ; $D_i$ : distance de Cook ; $H$ : matrice du §3.4.3. En régression simple, $h_{ii}=1/n+(x_i-\bar x)^2/S_{xx}$.

**4. Propriétés importantes**

- $\mathrm{Var}(e_i)=\sigma^2(1-h_{ii})$ : les résidus n'ont pas la même variance.
- $\sum_ih_{ii}=p+1$ ; levier élevé si $h_{ii}>2(p+1)/n$ (repère).
- Graphes clés : résidus contre valeurs ajustées, QQ-plot, *scale-location*, résidus contre levier, résidus dans le temps.

**5. Exemple détaillé**

Fil rouge, point 1 : $h_{11}=0{,}2+4/10=0{,}6$ ; $r_1=-0{,}8/\sqrt{0{,}8\times0{,}4}\approx-1{,}41$ ; $D_1=(2/2)\times0{,}6/0{,}4=1{,}5>1$. Le premier point est influent, bien que son résidu ne soit pas le plus grand.

**6. Application en Data Science**

Détection d'erreurs de saisie, analyse d'erreurs d'un modèle, ajustement des résidus successifs en *gradient boosting*.

**7. Notions à ne pas confondre**

Valeur aberrante, point de levier, point influent ; résidu (échantillon d'entraînement) et erreur de prédiction (données nouvelles).

**8. Points essentiels à retenir**

Toujours tracer les résidus : un bon $R^2$ ne valide pas un modèle (quartet d'Anscombe).

### 3.4.9 Coefficient de détermination R² et R² ajusté (*Coefficient of determination, adjusted R²*)

**1. Définition**

$R^2$ est la réduction relative de la somme des carrés des erreurs par rapport au modèle constant ; $\bar R^2$ la corrige par les degrés de liberté.

**2. Intuition mathématique**

On compare le modèle à la prédiction naïve $\bar y$.

**3. Formule mathématique**

$$
R^2=1-\frac{\mathrm{SSE}}{\mathrm{SST}},\qquad \bar R^2=1-(1-R^2)\,\frac{n-1}{n-p-1}
$$

$p$ : nombre de régresseurs hors constante ; $n>p+1$. Avec constante et sur les données d'ajustement, $\mathrm{SST}=\mathrm{SSR}+\mathrm{SSE}$, donc $R^2=\mathrm{SSR}/\mathrm{SST}$, $\mathrm{SSR}=\sum(\hat y_i-\bar y)^2$.

**4. Propriétés importantes**

- En échantillon, avec constante : $0\le R^2\le1$ et $R^2$ ne décroît jamais quand on ajoute une variable.
- Hors échantillon ou sans constante, il peut être négatif.
- $\bar R^2$ augmente à l'ajout d'une variable si et seulement si son $\lvert t\rvert>1$ ; il peut être négatif.
- Dépend de la dispersion de $x$ : non comparable entre échantillons ou entre transformations de $y$.

**5. Exemple détaillé**

Fil rouge : $\mathrm{SST}=6$, $\mathrm{SSE}=2{,}4$, $R^2=0{,}6$ ; $\bar R^2=1-0{,}4\times4/3\approx0{,}467$. Exemple multiple : $R^2\approx0{,}953$, $\bar R^2\approx0{,}907$.

**6. Application en Data Science**

Métrique descriptive de régression, à compléter par RMSE/MAE sur données de test.

**7. Notions à ne pas confondre**

$R^2$ et corrélation $r$ ; $R^2$ et précision prédictive absolue (RMSE) ; $\bar R^2$ et critères AIC/BIC (§3.6.4).

**8. Points essentiels à retenir**

Un $R^2$ élevé ne prouve ni causalité, ni bonne spécification, ni généralisation.

### 3.4.10 Régression polynomiale (*Polynomial regression*)

**1. Définition**

Régression linéaire sur les puissances d'une variable.

**2. Intuition mathématique**

Courbe en $x$, mais modèle linéaire en $\boldsymbol\beta$ : OLS s'applique à une matrice de Vandermonde.

**3. Formule mathématique**

$$
Y=\beta_0+\beta_1x+\beta_2x^2+\dots+\beta_dx^d+\varepsilon
$$

$d$ : degré ; identifiabilité si au moins $d+1$ valeurs distinctes de $x$.

**4. Propriétés importantes**

- $d$ contrôle le compromis biais-variance (§3.2).
- Puissances brutes très colinéaires : centrer, ou utiliser des polynômes orthogonaux.
- Extrapolation instable et oscillations de Runge à degré élevé ; les splines sont souvent préférables.

**5. Exemple détaillé**

$x=(-2,-1,0,1,2)$, $y=(4{,}1;\,1{,}0;\,0{,}2;\,0{,}9;\,3{,}9)$. L'ajustement quadratique donne $\hat y\approx0{,}063-0{,}05x+0{,}979x^2$, $R^2\approx0{,}997$, contre $R^2\approx0{,}002$ pour la droite.

**6. Application en Data Science**

*Feature engineering*, effets non linéaires et interactions ; les noyaux polynomiaux des SVM en sont la version implicite.

**7. Notions à ne pas confondre**

Non linéaire en $x$ et non linéaire en les paramètres (ex. $\beta_1e^{\beta_2x}$, qui requiert une optimisation itérative).

**8. Points essentiels à retenir**

Choisir le degré par validation croisée, jamais sur le $R^2$ d'entraînement.

### 3.4.11 Régression logistique (*Logistic regression*)

**1. Définition**

Modèle linéaire généralisé pour $Y\in\{0,1\}$ : $Y\mid\mathbf x\sim\mathrm{Bernoulli}(\pi(\mathbf x))$, avec lien logit.

**2. Intuition mathématique**

Le score linéaire vit sur $\mathbb R$ ; la sigmoïde $\sigma(z)=1/(1+e^{-z})$ le ramène dans $(0,1)$. La dérivation probabiliste (vraisemblance, entropie croisée) est au §2.7.

**3. Formule mathématique**

$$
\log\frac{\pi}{1-\pi}=\mathbf x^{\top}\boldsymbol\beta,\qquad \nabla\ell(\boldsymbol\beta)=X^{\top}(\mathbf y-\boldsymbol\pi),\qquad -\nabla^2\ell=X^{\top}WX
$$

$$
\boldsymbol\beta^{(k+1)}=\boldsymbol\beta^{(k)}+(X^{\top}WX)^{-1}X^{\top}(\mathbf y-\boldsymbol\pi)
$$

$\ell$ : log-vraisemblance, $W=\mathrm{diag}(\pi_i(1-\pi_i))$, $\boldsymbol\pi$ évalué en $\boldsymbol\beta^{(k)}$ (Newton/IRLS). Observations conditionnellement indépendantes, $X$ de rang plein.

**4. Propriétés importantes**

- Log-vraisemblance concave ; pas de solution analytique en général.
- En cas de séparation complète, le MLE n'existe pas ($\Vert\hat{\boldsymbol\beta}\Vert\to\infty$) : régulariser.
- Inférence asymptotique : $\widehat{\mathrm{Var}}(\hat{\boldsymbol\beta})=(X^{\top}WX)^{-1}$ ; tests de Wald et du rapport de vraisemblance, $\mathrm{LR}=2(\ell_1-\ell_0)\overset{\approx}{\sim}\chi^2_q$ ($q$ : paramètres supplémentaires).
- Frontière de décision linéaire en les variables utilisées.

**5. Exemple détaillé**

$\mathrm{logit}\,\pi=-4+0{,}8x$. En $x=5$ : $z=0$, $\pi=0{,}5$. En $x=6$ : $z=0{,}8$, $\pi\approx0{,}690$. La cote est multipliée par $e^{0{,}8}\approx2{,}23$, la probabilité non.

**6. Application en Data Science**

*Scoring* de crédit, prédiction de désabonnement, couche de sortie d'un réseau (softmax en multiclasse). Le seuil de décision se choisit selon les coûts, non nécessairement 0,5.

**7. Notions à ne pas confondre**

Régression logistique (classification probabiliste) et régression linéaire sur $y\in\{0,1\}$ ; logit et probit (lien $\Phi^{-1}$).

**8. Points essentiels à retenir**

Linéaire en log-cotes, estimée par maximum de vraisemblance ; la calibration des probabilités doit être vérifiée.

### 3.4.12 Odds, Odds Ratio et interprétation des coefficients (*Odds, odds ratio, coefficient interpretation*)

**1. Définition**

La cote (*odds*) d'un événement de probabilité $\pi<1$ est $\pi/(1-\pi)$ ; l'*odds ratio* (OR) est le rapport de deux cotes.

**2. Intuition mathématique**

Une cote de 3 signifie « trois succès pour un échec ». En régression logistique, les effets sont additifs sur le log des cotes, donc multiplicatifs sur les cotes.

**3. Formule mathématique**

$$
\mathrm{OR}=\frac{\pi_1/(1-\pi_1)}{\pi_0/(1-\pi_0)}=\frac{ad}{bc},\qquad \mathrm{SE}(\log\widehat{\mathrm{OR}})\approx\sqrt{\tfrac1a+\tfrac1b+\tfrac1c+\tfrac1d},\qquad \mathrm{OR}_j=e^{\beta_j}
$$

$a,b$ : événements et non-événements chez les exposés ; $c,d$ : chez les non-exposés ; effectifs tous positifs, approximation de grand échantillon.

| Modèle | Lecture de $\beta_j$ (autres variables fixées) |
|---|---|
| $y$ sur $x$ | $+1$ unité : $+\beta_j$ unités sur $\mathbb E[y]$ |
| $y$ sur $\log x$ | $+1\,\%$ sur $x$ : $\approx+\beta_j/100$ sur $\mathbb E[y]$ |
| $\log y$ sur $x$ | $+1$ unité : facteur $e^{\beta_j}$ sur la médiane (erreur log-normale) |
| $\log y$ sur $\log x$ | élasticité : $+1\,\%$ sur $x$, $\approx+\beta_j\,\%$ sur $y$ |
| logistique | $+1$ unité : cote multipliée par $e^{\beta_j}$ |

**4. Propriétés importantes**

- $\mathrm{OR}=1$ : absence d'association.
- OR proche du risque relatif seulement si l'événement est rare.
- Avec interaction $x_1x_2$, l'effet de $x_1$ vaut $\beta_1+\beta_{12}x_2$.
- Effet marginal sur la probabilité (variable continue) : $\beta_j\pi(1-\pi)$, maximal ($\beta_j/4$) en $\pi=0{,}5$.

**5. Exemple détaillé**

Exposés : $30/70$ ; non-exposés : $10/90$. $\mathrm{OR}=2700/700\approx3{,}86$, IC 95 % de Wald $\approx[1{,}77;\,8{,}42]$. Le risque relatif vaut $0{,}30/0{,}10=3$ : l'OR l'exagère.

**6. Application en Data Science**

Restitution métier d'un *scorecard*, épidémiologie, études cas-témoins (où l'OR reste estimable).

**7. Notions à ne pas confondre**

Cote et probabilité ; OR et risque relatif ; taille brute de $\beta_j$ et importance (elle dépend de l'unité).

**8. Points essentiels à retenir**

Toujours préciser l'unité, les variables tenues fixes et l'échelle ; aucune lecture causale sans hypothèses d'identification.

### 3.4.13 Régularisation statistique (*Statistical regularization*)

**1. Définition**

Ajout d'une pénalité (ou contrainte) sur les coefficients pour réduire la variance et stabiliser l'estimation.

**2. Intuition mathématique**

On accepte un peu de biais contre beaucoup moins de variance. La boule L1 a des sommets, qui favorisent des coefficients exactement nuls (§4.7).

**3. Formule mathématique**

$$
\hat{\boldsymbol\beta}_{\text{ridge}}=\arg\min\Vert\mathbf y-X\boldsymbol\beta\Vert_2^2+\lambda\Vert\boldsymbol\beta\Vert_2^2=(X^{\top}X+\lambda I)^{-1}X^{\top}\mathbf y
$$

$$
\hat{\boldsymbol\beta}_{\text{lasso}}=\arg\min\tfrac12\Vert\mathbf y-X\boldsymbol\beta\Vert_2^2+\lambda\Vert\boldsymbol\beta\Vert_1
$$

*Elastic net* : combinaison des deux pénalités. $\lambda\ge0$. Ces écritures supposent $\mathbf y$ centré et $X$ centrée (constante non pénalisée), idéalement réduite. Les échelles de $\lambda$ dépendent de la normalisation de la perte.

**4. Propriétés importantes**

- Ridge est unique pour $\lambda>0$, même si $p>n$ ; il rétrécit davantage les directions à faibles valeurs singulières (§4.6).
- Lasso sélectionne, mais choisit de façon instable parmi des variables corrélées.
- Vision bayésienne : ridge = MAP sous a priori gaussien, lasso = MAP sous a priori de Laplace (§2.7).

**5. Exemple détaillé**

Fil rouge centré, $\lambda=5$. Ridge : $6/(10+5)=0{,}4$. Lasso : seuillage doux $(S_{xy}-\lambda)_+/S_{xx}=1/10=0{,}1$. OLS : $0{,}6$.

**6. Application en Data Science**

*Weight decay* en Deep Learning, modèles en grande dimension (texte, génomique) ; $\lambda$ choisi par validation croisée.

**7. Notions à ne pas confondre**

Régularisation et normalisation des données ; les p-values usuelles ne sont pas valides après sélection par lasso.

**8. Points essentiels à retenir**

Standardiser avant de pénaliser, avec des statistiques calculées sur l'entraînement seul.

### Comparatif : Régression linéaire vs régression logistique

| Critère | Régression linéaire | Régression logistique |
|---|---|---|
| Réponse | quantitative | binaire (extensions multiclasses) |
| Modèle | $\mathbb E[Y\mid\mathbf x]=\mathbf x^{\top}\boldsymbol\beta$ | $\mathrm{logit}\,\mathbb P(Y=1\mid\mathbf x)=\mathbf x^{\top}\boldsymbol\beta$ |
| Loi conditionnelle | gaussienne pour l'inférence exacte | Bernoulli |
| Estimation | OLS, solution explicite | MLE, itérative |
| Perte | quadratique | entropie croisée (log-loss) |
| Sortie | $\mathbb R$ | probabilité dans $(0,1)$ |
| Coefficient | variation additive de la moyenne | variation de la log-cote |
| Variance | $\sigma^2$ constante (hypothèse) | $\pi(1-\pi)$, dépend de $\mathbf x$ |
| Qualité | $R^2$, RMSE, MAE | log-loss, AUC, Brier, précision/rappel |

## 3.5. Statistiques avancées

### 3.5.1 Analyse de variance (*Analysis of Variance, ANOVA*)

**1. Définition**

Décomposition de la variabilité d'une réponse selon des facteurs qualitatifs. Le test à un facteur est traité au §3.3 ; on ajoute ici la lecture « modèle linéaire ».

**2. Intuition mathématique**

ANOVA est une régression sur les indicatrices des modalités.

**3. Formule mathématique**

$$
Y_{ijk}=\mu+\alpha_i+\gamma_j+(\alpha\gamma)_{ij}+\varepsilon_{ijk},\qquad \eta^2=\frac{\mathrm{SS}_{\text{facteur}}}{\mathrm{SST}}
$$

$\alpha_i,\gamma_j$ : effets principaux ; $(\alpha\gamma)_{ij}$ : interaction ; contraintes d'identification (sommes nulles ou modalité de référence) ; erreurs i.i.d. $\mathcal N(0,\sigma^2)$.

**4. Propriétés importantes**

- En plan équilibré, les sommes de carrés sont orthogonales ; sinon les types I, II, III diffèrent.
- Une interaction forte rend les effets principaux dépendants du contexte.
- Mesures répétées ou effets aléatoires : modèles mixtes.

**5. Exemple détaillé**

Groupes $(1,2,3)$, $(2,3,4)$, $(5,6,7)$ : $\mathrm{SS}_{\text{inter}}=26$, $\mathrm{SS}_{\text{intra}}=6$, $F_{2,6}=13$ ($p\approx0{,}0066$), $\eta^2=26/32\approx0{,}81$, égal au $R^2$ de la régression sur indicatrices.

**6. Application en Data Science**

Plans factoriels, tests multivariés (A/B/n), filtrage de variables numériques face à une cible catégorielle.

**7. Notions à ne pas confondre**

Comparer des moyennes (ANOVA) et des variances (test de Levene) ; significativité et taille d'effet.

**8. Points essentiels à retenir**

Un $F$ significatif n'indique pas quels groupes diffèrent : compléter par des comparaisons post hoc (§3.5.13).

### 3.5.2 Analyse multivariée (*Multivariate analysis*)

**1. Définition**

Étude conjointe d'un vecteur aléatoire $\mathbf X\in\mathbb R^p$ : dépendances, réduction de dimension, classification, tests sur des vecteurs moyens (MANOVA : §3.3 ; loi normale multivariée : §2.5).

**2. Intuition mathématique**

La structure de covariance porte une information invisible variable par variable.

**3. Formule mathématique**

Test $T^2$ de Hotelling pour $H_0:\boldsymbol\mu=\boldsymbol\mu_0$ :

$$
T^2=n(\bar{\mathbf x}-\boldsymbol\mu_0)^{\top}S^{-1}(\bar{\mathbf x}-\boldsymbol\mu_0),\qquad \frac{n-p}{p(n-1)}\,T^2\sim F_{p,\,n-p}
$$

$S$ : covariance empirique (diviseur $n-1$). Conditions : échantillon gaussien i.i.d., $n>p$.

**4. Propriétés importantes**

- Généralise le carré de la statistique $t$.
- Invariant par transformation affine inversible.
- Lié à la distance de Mahalanobis (§4.7).

**5. Exemple détaillé**

$n=10$, $p=2$, $\bar{\mathbf x}-\boldsymbol\mu_0=(1,1)^{\top}$, $S=\begin{pmatrix}4&2\\2&3\end{pmatrix}$ : la forme quadratique vaut $3/8$, $T^2=3{,}75$, $F=\frac{8}{18}\times3{,}75\approx1{,}67$, $p\approx0{,}25$. Pas de rejet.

**6. Application en Data Science**

Détection d'anomalies multivariées, contrôle de procédés, comparaison simultanée de plusieurs métriques.

**7. Notions à ne pas confondre**

Multivariée (plusieurs réponses ou variables conjointes) et multiple (plusieurs prédicteurs).

**8. Points essentiels à retenir**

Panorama : réduction (PCA, AF), discrimination (LDA/QDA), tests ($T^2$, MANOVA). Si $p$ approche $n$, $S$ est mal conditionnée : régulariser.

### 3.5.3 Analyse en composantes principales (*Principal Component Analysis, ACP/PCA*)

**1. Définition**

Transformation orthogonale produisant des composantes non corrélées, ordonnées par variance décroissante. Algèbre : §4.5, §4.6 et §4.8.

**2. Intuition mathématique**

On cherche les axes de plus grande dispersion ; de façon équivalente, le sous-espace minimisant l'erreur quadratique de reconstruction.

**3. Formule mathématique**

$$
\mathbf v_1=\arg\max_{\Vert\mathbf v\Vert=1}\mathbf v^{\top}S\mathbf v,\qquad S\mathbf v_k=\lambda_k\mathbf v_k,\qquad \mathrm{EVR}_k=\frac{\lambda_k}{\sum_j\lambda_j}
$$

$S$ : covariance des données centrées ; $z_{ik}=\mathbf v_k^{\top}(\mathbf x_i-\bar{\mathbf x})$ : score ; EVR : part de variance expliquée.

**4. Propriétés importantes**

- Sensible à l'échelle : sur variables réduites, on diagonalise la matrice de corrélation.
- Signe des axes arbitraire ; axes non uniques si valeurs propres égales.
- Aucune hypothèse gaussienne n'est nécessaire au calcul ; méthode linéaire, sensible aux valeurs extrêmes.

**5. Exemple détaillé**

$S=\begin{pmatrix}2{,}5&2{,}2\\2{,}2&2{,}5\end{pmatrix}$ : $\lambda_1=4{,}7$ avec $\mathbf v_1=(1,1)^{\top}/\sqrt2$ ; $\lambda_2=0{,}3$. La première composante explique $4{,}7/5=94\,\%$ de la variance.

**6. Application en Data Science**

Compression, visualisation, débruitage, *whitening*, régression sur composantes principales.

**7. Notions à ne pas confondre**

PCA (non supervisée, variance totale), LDA (supervisée), analyse factorielle (modèle latent). Forte variance n'implique pas forte valeur prédictive.

**8. Points essentiels à retenir**

Centrer, réduire si les unités diffèrent, ajuster sur l'entraînement seul.

### 3.5.4 Analyse factorielle (*Factor analysis*)

**1. Définition**

Modèle latent expliquant les covariances de $p$ variables par $m<p$ facteurs communs et des bruits propres.

**2. Intuition mathématique**

Des réponses corrélées à un questionnaire reflètent quelques traits non observés.

**3. Formule mathématique**

$$
\mathbf x=\boldsymbol\mu+\Lambda\mathbf f+\boldsymbol\epsilon,\qquad \mathrm{Var}(\mathbf x)=\Lambda\Lambda^{\top}+\Psi
$$

$\Lambda\in\mathbb R^{p\times m}$ : saturations (*loadings*) ; $\mathbf f$ : facteurs, $\mathbb E[\mathbf f]=0$, $\mathrm{Var}(\mathbf f)=I$ ; $\boldsymbol\epsilon$ : centré, non corrélé à $\mathbf f$, de covariance diagonale $\Psi$.

**4. Propriétés importantes**

- Indétermination par rotation : $\Lambda R$, $R$ orthogonale, donne la même covariance ; d'où varimax (orthogonale) ou oblimin (oblique).
- Communalité d'une variable : $\sum_k\lambda_{jk}^2$ ; unicité : $\psi_j$.
- Estimation par maximum de vraisemblance (hypothèse gaussienne) ou axes principaux.

**5. Exemple détaillé**

Un facteur, variables standardisées, $r_{12}=0{,}72$, $r_{13}=0{,}63$, $r_{23}=0{,}56$. Comme $r_{jk}=\lambda_j\lambda_k$ : $\lambda_1=\sqrt{r_{12}r_{13}/r_{23}}=0{,}9$, puis $\lambda_2=0{,}8$, $\lambda_3=0{,}7$ (signe fixé positif). Unicités : $0{,}19$ ; $0{,}36$ ; $0{,}51$.

**6. Application en Data Science**

Psychométrie, segmentation marketing, construction d'indices ; l'analyse factorielle probabiliste préfigure les autoencodeurs variationnels.

**7. Notions à ne pas confondre**

Analyse factorielle et PCA : la première sépare variance commune et spécifique. La PCA probabiliste correspond au cas $\Psi=\sigma^2I$. Exploratoire et confirmatoire.

**8. Points essentiels à retenir**

Les facteurs sont des constructions du modèle : leur interprétation dépend de la rotation choisie.

### 3.5.5 Analyse discriminante (*Discriminant analysis, LDA/QDA*)

**1. Définition**

Classification générative supposant $\mathbf X\mid Y=k\sim\mathcal N(\boldsymbol\mu_k,\Sigma_k)$ ; LDA si $\Sigma_k=\Sigma$, QDA sinon.

**2. Intuition mathématique**

On attribue à la classe dont le centre est le plus proche au sens de Mahalanobis, corrigé par les probabilités a priori (Bayes, §2.1).

**3. Formule mathématique**

$$
\delta_k(\mathbf x)=\mathbf x^{\top}\Sigma^{-1}\boldsymbol\mu_k-\tfrac12\boldsymbol\mu_k^{\top}\Sigma^{-1}\boldsymbol\mu_k+\log\pi_k
$$

$\pi_k$ : probabilité a priori ; on choisit $\arg\max_k\delta_k$. Critère de Fisher à deux classes : $\mathbf w\propto S_W^{-1}(\boldsymbol\mu_1-\boldsymbol\mu_0)$, $S_W$ : dispersion intra-classe.

**4. Propriétés importantes**

- LDA : frontières linéaires ; QDA : quadratiques, avec bien plus de paramètres.
- Réduction supervisée à au plus $\min(K-1,p)$ axes.
- Optimale (Bayes) si le modèle est exact et les paramètres connus.

**5. Exemple détaillé**

$p=1$, $\mu_0=2$, $\mu_1=6$, $\sigma^2=4$. A priori égaux : seuil $4$, erreur théorique $\Phi(-1)\approx0{,}159$. Avec $\pi_0=0{,}8$ : seuil $4+\frac{\sigma^2}{\mu_1-\mu_0}\log4\approx5{,}39$.

**6. Application en Data Science**

*Baseline* performante en petit échantillon, projection supervisée, reconnaissance de formes.

**7. Notions à ne pas confondre**

LDA et régression logistique (même forme de log-cotes, estimation générative contre discriminative) ; LDA et *Latent Dirichlet Allocation* (modèle de thèmes).

**8. Points essentiels à retenir**

Hypothèse de covariance commune = frontière linéaire ; régulariser $\Sigma$ en grande dimension.

### 3.5.6 Analyse de covariance (*ANCOVA*)

**1. Définition**

Modèle linéaire combinant un facteur qualitatif et une ou plusieurs covariables quantitatives.

**2. Intuition mathématique**

On compare les groupes à covariable égale.

**3. Formule mathématique**

$$
Y_{ij}=\mu+\alpha_i+\beta(x_{ij}-\bar x)+\varepsilon_{ij},\qquad \bar y_i^{\text{aj}}=\bar y_i-\hat\beta(\bar x_i-\bar x)
$$

$\bar y_i^{\text{aj}}$ : moyenne ajustée. Hypothèses : celles d'OLS, pentes parallèles, covariable non affectée par le traitement.

**4. Propriétés importantes**

- En expérience randomisée, réduit la variance de l'effet estimé.
- Pentes différentes : ajouter l'interaction groupe × covariable.
- En observationnel, ne corrige que les confusions mesurées et bien modélisées.

**5. Exemple détaillé**

Groupes A et B : $\bar y=(70,78)$, $\bar x=(50,60)$, moyenne globale de $x$ : $55$, $\hat\beta=0{,}5$. Moyennes ajustées : $72{,}5$ et $75{,}5$. L'écart passe de 8 à 3.

**6. Application en Data Science**

Ajustement sur la valeur pré-expérience (CUPED, §3.6.7).

**7. Notions à ne pas confondre**

ANOVA (sans covariable), ANCOVA, MANCOVA (plusieurs réponses).

**8. Points essentiels à retenir**

Ne jamais ajuster sur une variable post-traitement : on peut bloquer l'effet ou créer un biais.

### 3.5.7 Séries temporelles et stationnarité (*Time series, stationarity*)

**1. Définition**

Série temporelle : réalisation d'un processus $(X_t)$ indexé par le temps. Stationnarité faible : moyenne constante, variance finie constante et $\mathrm{Cov}(X_t,X_{t+h})=\gamma(h)$ indépendante de $t$. Stationnarité stricte : lois conjointes invariantes par translation.

**2. Intuition mathématique**

Les propriétés statistiques ne dérivent pas : le passé renseigne sur le futur de façon stable.

**3. Formule mathématique**

$$
X_t=T_t+S_t+R_t,\qquad \nabla X_t=X_t-X_{t-1},\qquad \nabla_sX_t=X_t-X_{t-s}
$$

$T_t$ : tendance, $S_t$ : saisonnalité de période $s$, $R_t$ : reste (décomposition additive ; multiplicative après passage au log).

**4. Propriétés importantes**

- Stricte avec moment d'ordre 2 fini implique faible ; la réciproque vaut pour un processus gaussien.
- Marche aléatoire $X_t=X_{t-1}+\varepsilon_t$, $X_0=0$ : $\mathrm{Var}(X_t)=t\sigma^2$, non stationnaire ; sa différence est un bruit blanc.
- ADF : $H_0$ = racine unitaire ; KPSS : $H_0$ = stationnarité. Les deux se complètent.

**5. Exemple détaillé**

Série $(3,5,7,9,11)$ : tendance linéaire, différences $(2,2,2,2)$ constantes. Une différenciation suffit à éliminer la tendance.

**6. Application en Data Science**

Prévision de demande, supervision, finance. Validation à origine glissante, sans mélange aléatoire ; prévenir les fuites temporelles dans les variables décalées.

**7. Notions à ne pas confondre**

Tendance déterministe (à retirer par régression) et tendance stochastique (à différencier) ; stationnarité et indépendance.

**8. Points essentiels à retenir**

Visualiser, stabiliser la variance, différencier sans excès.

### 3.5.8 Autocorrélation et autocorrélation partielle (*ACF, PACF*)

**1. Définition**

ACF : corrélation entre $X_t$ et $X_{t-h}$. PACF : cette corrélation après élimination linéaire des retards intermédiaires.

**2. Intuition mathématique**

L'ACF mesure le lien total, la PACF le lien direct.

**3. Formule mathématique**

$$
\rho(h)=\frac{\gamma(h)}{\gamma(0)},\qquad \hat\rho(h)=\frac{\sum_{t=h+1}^n(x_t-\bar x)(x_{t-h}-\bar x)}{\sum_{t=1}^n(x_t-\bar x)^2},\qquad \phi_{22}=\frac{\rho(2)-\rho(1)^2}{1-\rho(1)^2}
$$

$\phi_{22}$ : PACF au retard 2 ($\phi_{11}=\rho(1)$). Processus stationnaire.

**4. Propriétés importantes**

- $\rho(0)=1$, $\rho(h)=\rho(-h)$.
- Pour un bruit blanc, $\hat\rho(h)$ est approximativement $\mathcal N(0,1/n)$ : bandes $\pm1{,}96/\sqrt n$.
- Ljung-Box teste conjointement plusieurs retards.

**5. Exemple détaillé**

$x=(2,4,6,8,10)$ (calcul illustratif, série non stationnaire) : $\hat\rho(1)=16/40=0{,}4$, $\hat\rho(2)=-4/40=-0{,}1$, $\hat\phi_{22}=(-0{,}1-0{,}16)/0{,}84\approx-0{,}31$.

**6. Application en Data Science**

Identification des ordres ARMA, choix des variables retardées, détection de saisonnalité, diagnostic des résidus.

**7. Notions à ne pas confondre**

ACF et PACF ; autocorrélation et corrélation croisée entre deux séries.

**8. Points essentiels à retenir**

Une ACF à décroissance très lente suggère la non-stationnarité. Avec 20 retards, environ un dépassement des bandes à 95 % est attendu par hasard.

### 3.5.9 Modèles AR, MA, ARMA et ARIMA (*Autoregressive, moving average, integrated models*)

**1. Définition**

Modèles linéaires fondés sur un bruit blanc $\varepsilon_t$ de variance $\sigma^2$. AR$(p)$ : régression sur les $p$ valeurs passées ; MA$(q)$ : combinaison des $q$ chocs passés ; ARMA : les deux ; ARIMA$(p,d,q)$ : ARMA après $d$ différenciations.

**2. Intuition mathématique**

AR : inertie ; MA : effet de chocs à durée limitée ; I : tendance stochastique.

**3. Formule mathématique**

$$
\phi(B)(1-B)^dX_t=c+\theta(B)\varepsilon_t,\qquad \phi(z)=1-\sum_{i=1}^p\phi_iz^i,\qquad \theta(z)=1+\sum_{j=1}^q\theta_jz^j
$$

$B$ : opérateur retard, $BX_t=X_{t-1}$. Stationnarité (causale) : racines de $\phi$ hors du disque unité ; inversibilité : idem pour $\theta$.

| Modèle | ACF | PACF |
|---|---|---|
| AR$(p)$ | décroissance progressive | coupure après $p$ |
| MA$(q)$ | coupure après $q$ | décroissance progressive |
| ARMA$(p,q)$ | décroissance | décroissance |

**4. Propriétés importantes**

- AR(1), $\lvert\phi\rvert<1$ : moyenne $c/(1-\phi)$, variance $\sigma^2/(1-\phi^2)$, $\rho(h)=\phi^h$.
- MA(1) : $\rho(1)=\theta/(1+\theta^2)$, $\rho(h)=0$ pour $h>1$.
- Un MA fini est toujours stationnaire.
- Ordres choisis par AIC/BIC, validés par la blancheur des résidus ; SARIMA ajoute la saisonnalité, ARIMAX des covariables.

**5. Exemple détaillé**

$X_t=2+0{,}6X_{t-1}+\varepsilon_t$, $\sigma^2=1$ : moyenne 5, variance $1{,}5625$. Si $X_t=8$ : $\hat X_{t+1}=6{,}8$, $\hat X_{t+2}=6{,}08$. Intervalles à 95 % (gaussien, paramètres connus) : $\pm1{,}96$ puis $\pm1{,}96\sqrt{1{,}36}\approx\pm2{,}29$. La prévision revient vers 5.

**6. Application en Data Science**

Référence de prévision univariée, à battre avant tout modèle de boosting ou réseau récurrent.

**7. Notions à ne pas confondre**

MA$(q)$ (modèle sur les chocs) et moyenne mobile de lissage (moyenne des observations).

**8. Points essentiels à retenir**

Démarche de Box-Jenkins : identifier, estimer, diagnostiquer.

### 3.5.10 Lissage exponentiel (*Exponential smoothing*)

**1. Définition**

Prévision par moyenne pondérée du passé, à poids géométriquement décroissants.

**2. Intuition mathématique**

Chaque nouvelle observation corrige le niveau précédent d'une fraction de l'erreur.

**3. Formule mathématique**

$$
\ell_t=\alpha y_t+(1-\alpha)\ell_{t-1}=\ell_{t-1}+\alpha(y_t-\ell_{t-1}),\qquad \hat y_{t+h}=\ell_t
$$

$\alpha\in(0,1]$ : constante de lissage ; $\ell_t$ : niveau. Forme simple adaptée aux séries sans tendance ni saisonnalité. Holt ajoute une tendance, Holt-Winters une saisonnalité.

**4. Propriétés importantes**

- Poids de $y_{t-k}$ : $\alpha(1-\alpha)^k$.
- Équivalent en prévision à ARIMA(0,1,1) avec $\theta=\alpha-1$.
- La famille ETS en donne une formulation à espace d'états, avec vraisemblance et intervalles.

**5. Exemple détaillé**

$\alpha=0{,}3$, $y=(10,12,11,15)$, $\ell_1=10$ : $\ell_2=10{,}6$ ; $\ell_3=10{,}72$ ; $\ell_4=12{,}004$. Prévision suivante : $12{,}0$.

**6. Application en Data Science**

Prévision de stocks à grande échelle, lissage de métriques ; la même récursion apparaît dans le *momentum* et Adam.

**7. Notions à ne pas confondre**

Lissage exponentiel et moyenne mobile à fenêtre fixe ; conventions sur $\alpha$ (parfois poids du passé, notamment dans Adam avec $\beta$).

**8. Points essentiels à retenir**

$\alpha$ grand : réactif et bruité ; $\alpha$ petit : lisse et en retard.

### 3.5.11 Analyse de survie : censure et fonctions de survie (*Survival analysis, censoring*)

**1. Définition**

Étude d'une durée $T\ge0$ jusqu'à un événement, avec observations possiblement incomplètes. Censure à droite : on sait seulement que $T>c$.

**2. Intuition mathématique**

Une observation censurée contribue à l'information tant qu'elle reste « à risque » ; la supprimer ou la traiter comme un événement biaise le résultat.

**3. Formule mathématique**

$$
S(t)=\mathbb P(T>t),\qquad h(t)=\frac{f(t)}{S(t)},\qquad S(t)=e^{-H(t)},\ H(t)=\int_0^th(u)\,du
$$

$$
\hat S(t)=\prod_{t_i\le t}\Big(1-\frac{d_i}{n_i}\Big),\qquad \widehat{\mathrm{Var}}(\hat S(t))\approx\hat S(t)^2\sum_{t_i\le t}\frac{d_i}{n_i(n_i-d_i)}
$$

$f$ : densité, $h$ : risque instantané, $H$ : risque cumulé ; Kaplan-Meier avec $d_i$ événements parmi $n_i$ sujets à risque en $t_i$ ; variance de Greenwood ($n_i>d_i$). Cas continu ; censure supposée non informative.

**4. Propriétés importantes**

- Log-rank : compare des courbes de survie.
- Cox : $h(t\mid\mathbf x)=h_0(t)e^{\mathbf x^{\top}\boldsymbol\beta}$, semi-paramétrique ; $e^{\beta_j}$ est un rapport de risques (*hazard ratio*), supposé constant dans le temps.
- Modèles paramétriques : exponentiel, Weibull (§2.4).

**5. Exemple détaillé**

Durées $2,3^+,4,5,5^+,8$ ($+$ : censuré). $\hat S(2)=5/6\approx0{,}833$ ; $\hat S(4)=0{,}833\times3/4=0{,}625$ ; $\hat S(5)=0{,}625\times2/3\approx0{,}417$ (erreur standard $\approx0{,}22$) ; $\hat S(8)=0$. Médiane estimée : 5.

**6. Application en Data Science**

*Churn*, maintenance prédictive, essais cliniques ; métrique : indice de concordance.

**7. Notions à ne pas confondre**

Censure et troncature (sujets jamais observés) ; risque instantané (un taux, pas une probabilité) et probabilité d'événement ; risques concurrents.

**8. Points essentiels à retenir**

Une classification « événement oui/non » ignore la durée et la censure.

### 3.5.12 Tests A/B (*A/B testing*)

**1. Définition**

Expérience contrôlée randomisée comparant deux variantes sur une métrique prédéfinie.

**2. Intuition mathématique**

La randomisation équilibre en moyenne les facteurs de confusion, observés ou non : l'écart s'interprète causalement.

**3. Formule mathématique**

$$
z=\frac{\hat p_B-\hat p_A}{\sqrt{\bar p(1-\bar p)(1/n_A+1/n_B)}},\qquad n\approx\frac{\big(z_{1-\alpha/2}\sqrt{2\bar p(1-\bar p)}+z_{1-\beta}\sqrt{p_A(1-p_A)+p_B(1-p_B)}\big)^2}{(p_B-p_A)^2}
$$

$\bar p$ : proportion groupée (dans la formule de $n$, $(p_A+p_B)/2$) ; $n$ : taille par groupe ; $1-\beta$ : puissance. Unités indépendantes, effectifs suffisants.

**4. Propriétés importantes**

- Fixer à l'avance métrique, effet minimal détectable, taille et durée.
- Arrêter dès que $p<\alpha$ (*peeking*) gonfle l'erreur de type I : utiliser des méthodes séquentielles.
- L'unité d'analyse doit correspondre à l'unité de randomisation.

**5. Exemple détaillé**

$10\,000$ utilisateurs par groupe, 500 et 570 conversions : $z\approx2{,}20$, $p\approx0{,}028$, écart $0{,}7$ point, IC 95 % $\approx[0{,}08;\,1{,}32]$ point. Pour détecter $5\,\%\to6\,\%$ ($\alpha=0{,}05$ bilatéral, puissance 80 %) : environ $8\,158$ par groupe.

**6. Application en Data Science**

Mise en production de modèles de recommandation, ergonomie, tarification. Aspects opérationnels : §3.6.7.

**7. Notions à ne pas confondre**

Test A/B (allocation fixe) et *bandit* (allocation adaptative) ; significativité statistique et pertinence métier.

**8. Points essentiels à retenir**

Rapporter l'effet et son intervalle, pas seulement la p-value.

### 3.5.13 Correction des comparaisons multiples (*Multiple testing correction*)

**1. Définition**

Procédures contrôlant un taux d'erreur global sur $m$ tests : FWER $=\mathbb P(\ge1$ faux rejet$)$ ou FDR, espérance de la proportion de faux rejets parmi les rejets.

**2. Intuition mathématique**

À force de tester, le hasard produit des « découvertes ».

**3. Formule mathématique**

Avec $p_{(1)}\le\dots\le p_{(m)}$ :

- Bonferroni : rejeter si $p_i\le\alpha/m$ (FWER, dépendance quelconque).
- Holm : rejeter successivement tant que $p_{(i)}\le\alpha/(m-i+1)$ (FWER, plus puissant).
- Benjamini-Hochberg : $k=\max\{i:p_{(i)}\le iq/m\}$, rejeter les $k$ premiers (FDR $\le q$ sous indépendance ou dépendance positive PRDS).

**4. Propriétés importantes**

- Tests indépendants sous $H_0$ : $\mathrm{FWER}=1-(1-\alpha)^m$.
- Holm domine uniformément Bonferroni.
- Benjamini-Yekutieli couvre toute dépendance, au prix de la puissance.
- Post-ANOVA : Tukey HSD (toutes les paires), Dunnett (contre un témoin).

**5. Exemple détaillé**

Vingt tests à 5 % : FWER $\approx64\,\%$. Pour $p=(0{,}001;\,0{,}012;\,0{,}019;\,0{,}03;\,0{,}2)$ à 5 % : Bonferroni (seuil $0{,}01$) rejette 1 hypothèse, Holm 2, BH 4.

**6. Application en Data Science**

Métriques et segments multiples en A/B, génomique, filtrage de variables, comparaison de nombreux modèles.

**7. Notions à ne pas confondre**

FWER et FDR ; taux de fausses découvertes et taux de faux positifs (dénominateurs différents).

**8. Points essentiels à retenir**

FWER en confirmatoire, FDR en exploratoire ; définir la famille de tests avant de regarder les résultats.

### 3.5.14 Méthodes bootstrap (*Bootstrap*)

**1. Définition**

Approximation de la loi d'échantillonnage d'un estimateur par rééchantillonnage avec remise (non paramétrique) ou simulation du modèle estimé (paramétrique).

**2. Intuition mathématique**

La loi empirique remplace la loi inconnue (*plug-in*).

**3. Formule mathématique**

$$
\widehat{\mathrm{SE}}_{\text{boot}}=\sqrt{\frac1{B-1}\sum_{b=1}^B\big(\hat\theta^{*}_b-\bar\theta^{*}\big)^2},\qquad \mathrm{IC}_{\text{percentile}}=\big[\hat\theta^{*}_{(\alpha/2)},\,\hat\theta^{*}_{(1-\alpha/2)}\big]
$$

$\hat\theta^{*}_b$ : estimation sur le $b$-ième rééchantillon de taille $n$ ; $\bar\theta^{*}$ : leur moyenne ; $B$ : nombre de réplications.

**4. Propriétés importantes**

- Erreur Monte-Carlo réduite avec $B$ ; l'erreur due à $n$ ne l'est pas.
- BCa corrige biais et asymétrie.
- Peut échouer : maximum d'un échantillon, variance infinie, dépendance (utiliser blocs ou grappes).

**5. Exemple détaillé**

Échantillon $(2,4,9)$, statistique : moyenne. Les $3^3=27$ rééchantillons donnent exactement une moyenne de 5, une variance $26/9\approx2{,}89$, soit une erreur standard $\approx1{,}70$.

**6. Application en Data Science**

Intervalles sur AUC ou F1, *bagging* et forêts aléatoires (échantillons *out-of-bag*, environ $36{,}8\,\%$ des observations pour $n$ grand).

**7. Notions à ne pas confondre**

Bootstrap (avec remise), test de permutation (échange d'étiquettes sous $H_0$), validation croisée (erreur de prédiction).

**8. Points essentiels à retenir**

Le bootstrap ne crée pas d'information : il doit reproduire le mécanisme d'échantillonnage.

### 3.5.15 Jackknife

**1. Définition**

Rééchantillonnage déterministe retirant une observation à la fois.

**2. Intuition mathématique**

La sensibilité de l'estimateur à chaque point renseigne sur son biais et sa variance.

**3. Formule mathématique**

$$
\widehat{\mathrm{biais}}=(n-1)(\bar\theta_{(\cdot)}-\hat\theta),\qquad \widehat{\mathrm{Var}}=\frac{n-1}{n}\sum_{i=1}^n\big(\hat\theta_{(i)}-\bar\theta_{(\cdot)}\big)^2
$$

$\hat\theta_{(i)}$ : estimation sans l'observation $i$ ; $\bar\theta_{(\cdot)}$ : leur moyenne. Observations i.i.d., estimateur régulier.

**4. Propriétés importantes**

- $\hat\theta_{\text{jack}}=\hat\theta-\widehat{\mathrm{biais}}$ élimine le terme de biais en $1/n$.
- Inconsistant pour des statistiques non lisses comme la médiane.
- Approximation linéaire du bootstrap ; $n$ recalculs.

**5. Exemple détaillé**

$(2,4,9)$, variance *plug-in* $\hat\theta=26/3\approx8{,}67$. Sans chaque point : $6{,}25$ ; $12{,}25$ ; $1$, moyenne $6{,}5$. Biais $=2(6{,}5-8{,}67)\approx-4{,}33$ ; estimation corrigée : $13$, exactement $s^2$ sans biais.

**6. Application en Data Science**

Influence des observations, erreurs standards ; la validation croisée *leave-one-out* et le *jackknife+* (intervalles de prédiction) en reprennent le principe.

**7. Notions à ne pas confondre**

Jackknife (estimer biais et variance de $\hat\theta$) et LOOCV (estimer l'erreur de généralisation).

**8. Points essentiels à retenir**

Simple et reproductible, mais moins général que le bootstrap.

## 3.6. Applications en Data Science

### 3.6.1 Statistiques dans le prétraitement des données (*Data preprocessing*)

**1. Définition**

Transformations (mise à l'échelle, imputation, encodage) dont les paramètres sont estimés sur les données.

**2. Intuition mathématique**

Un prétraitement est un estimateur : il s'apprend sur l'entraînement puis s'applique tel quel ailleurs.

**3. Formule mathématique**

$$
z=\frac{x-\bar x}{s},\qquad x'=\frac{x-x_{\min}}{x_{\max}-x_{\min}},\qquad x_{\text{rob}}=\frac{x-\mathrm{med}}{\mathrm{IQR}}
$$

$s$ : écart-type ; dénominateurs supposés non nuls.

**4. Propriétés importantes**

- La standardisation ne rend pas une variable gaussienne.
- Min-max est très sensible aux extrêmes ; la version robuste l'est peu.
- Données manquantes : MCAR (indépendantes de tout), MAR (dépendantes de l'observé), MNAR (dépendantes du non-observé). L'imputation par la moyenne réduit artificiellement la variance ; l'imputation multiple propage l'incertitude.

**5. Exemple détaillé**

$x=(10,20,30,40,100)$ : $\bar x=40$, $s\approx35{,}36$ ; pour 100 : $z\approx1{,}70$, min-max $=1$, robuste $=(100-30)/20=3{,}5$. La valeur 40 devient $0{,}33$ en min-max, les quatre premières étant comprimées.

**6. Application en Data Science**

Indispensable pour k-NN, k-means, SVM, PCA, modèles pénalisés, descente de gradient ; inutile en principe pour les arbres.

**7. Notions à ne pas confondre**

Standardisation, normalisation min-max, normalisation L2 par ligne, *batch normalization*.

**8. Points essentiels à retenir**

Encapsuler le prétraitement dans le *pipeline* de validation croisée pour éviter la fuite de données (*data leakage*).

### 3.6.2 Détection des valeurs aberrantes (*Outlier detection*)

**1. Définition**

Repérage d'observations peu compatibles avec la structure de la majorité.

**2. Intuition mathématique**

Il faut mesurer l'écart avec des références que les anomalies elles-mêmes ne contaminent pas.

**3. Formule mathématique**

$$
x\notin[Q_1-1{,}5\,\mathrm{IQR},\,Q_3+1{,}5\,\mathrm{IQR}],\qquad M=\frac{0{,}6745\,(x-\mathrm{med})}{\mathrm{MAD}},\qquad d_M^2=(\mathbf x-\boldsymbol\mu)^{\top}\Sigma^{-1}(\mathbf x-\boldsymbol\mu)
$$

MAD : médiane des écarts absolus à la médiane (non nulle) ; seuil usuel $\lvert M\rvert>3{,}5$. Sous normalité avec paramètres connus, $d_M^2\sim\chi^2_p$.

**4. Propriétés importantes**

- Le z-score souffre du *masquage* : l'anomalie gonfle $s$.
- Médiane et MAD ont un point de rupture de 50 %.
- En multivarié, un point peut être anormal sans l'être sur aucun axe ; estimer $\Sigma$ de façon robuste (MCD).

**5. Exemple détaillé**

Données $(10,20,30,40,100)$ : borne haute IQR $=40+30=70$, donc 100 est signalé ; $z\approx1{,}70$ ne le détecte pas ; $M=0{,}6745\times70/10\approx4{,}72$ le détecte.

**6. Application en Data Science**

Fraude, qualité des données, supervision ; méthodes algorithmiques : Isolation Forest, LOF, erreur de reconstruction d'autoencodeur.

**7. Notions à ne pas confondre**

Aberrante, influente (§3.4.8), erreur de saisie, événement rare légitime.

**8. Points essentiels à retenir**

Investiguer avant de supprimer, et documenter la règle.

### 3.6.3 Analyse exploratoire et analyse de distributions (*EDA, distribution analysis*)

**1. Définition**

Examen numérique et graphique des données avant modélisation, portant sur les lois empiriques, les relations et la qualité. Indicateurs : §3.1.

**2. Intuition mathématique**

Des résumés identiques peuvent cacher des formes très différentes.

**3. Formule mathématique**

Fonction de répartition empirique et divergence entre deux échantillons :

$$
\hat F_n(x)=\frac1n\sum_{i=1}^n\mathbf 1\{x_i\le x\},\qquad D=\sup_x\lvert\hat F_{1}(x)-\hat F_{2}(x)\rvert
$$

$D$ : statistique de Kolmogorov-Smirnov (§3.3).

**4. Propriétés importantes**

- $\hat F_n$ converge uniformément vers $F$ (Glivenko-Cantelli).
- L'allure d'un histogramme dépend des classes ; celle d'un KDE, de la largeur de bande.
- QQ-plot : une droite indique la même famille à translation et échelle près.
- Box-Cox (données positives) et Yeo-Johnson réduisent l'asymétrie.

**5. Exemple détaillé**

Pour $(10,20,30,40,100)$, l'asymétrie empirique vaut $\approx1{,}14$ ; après logarithme, $\approx0{,}18$.

**6. Application en Data Science**

Choix des transformations et pertes, détection de dérive (*drift*) par KS, KL (§2.7) ou PSI.

**7. Notions à ne pas confondre**

Exploration (génère des hypothèses) et confirmation (les teste sur des données nouvelles).

**8. Points essentiels à retenir**

Enchaîner univarié, bivarié, multivarié ; réserver le jeu de test avant toute exploration orientée par la cible.

### 3.6.4 Sélection de variables (*Feature selection*)

**1. Définition**

Choix d'un sous-ensemble de prédicteurs pour la performance, la parcimonie ou le coût.

**2. Intuition mathématique**

Chaque variable ajoutée apporte du signal mais aussi de la variance.

**3. Formule mathématique**

$$
\mathrm{AIC}=2k-2\hat\ell,\qquad \mathrm{BIC}=k\log n-2\hat\ell
$$

$k$ : nombre de paramètres, $\hat\ell$ : log-vraisemblance maximisée ; à minimiser, sur les mêmes données et la même réponse.

**4. Propriétés importantes**

- Filtres (corrélation, information mutuelle, F), *wrappers* (sélection pas à pas, RFE), méthodes intégrées (lasso, arbres).
- BIC pénalise davantage dès que $n\ge8$ ; il vise le vrai modèle, AIC la prédiction.
- Après sélection, les p-values classiques sont optimistes.

**5. Exemple détaillé**

$n=100$. Modèle 1 : $k=3$, $\hat\ell=-120$ ; modèle 2 : $k=6$, $\hat\ell=-116$. AIC : $246$ et $244$ (préfère 2) ; BIC : $\approx253{,}8$ et $259{,}6$ (préfère 1).

**6. Application en Data Science**

Grande dimension, contraintes de latence et d'interprétabilité.

**7. Notions à ne pas confondre**

Sélection (garde des variables originales) et extraction (PCA) ; pertinence marginale et conditionnelle ; importance prédictive et effet causal.

**8. Points essentiels à retenir**

Sélectionner à l'intérieur de chaque pli, sinon l'évaluation est biaisée.

### 3.6.5 Évaluation des modèles (*Model evaluation*)

**1. Définition**

Estimation de l'erreur de généralisation sur des données non utilisées pour construire le modèle.

**2. Intuition mathématique**

L'erreur d'entraînement est optimiste.

**3. Formule mathématique**

$$
\mathrm{RMSE}=\sqrt{\tfrac1n\sum(y_i-\hat y_i)^2},\quad \mathrm{MAE}=\tfrac1n\sum\lvert y_i-\hat y_i\rvert,\quad F_1=\frac{2PR}{P+R},\quad \mathrm{CV}_K=\frac1K\sum_{k=1}^K\hat L_k
$$

$P=TP/(TP+FP)$ : précision ; $R=TP/(TP+FN)$ : rappel ; $\hat L_k$ : perte sur le pli $k$ (plis de même taille).

**4. Propriétés importantes**

- AUC ROC : probabilité qu'un positif reçoive un score supérieur à un négatif (ex æquo comptés pour moitié).
- Log-loss et Brier évaluent les probabilités (règles de score propres).
- Validation croisée stratifiée, groupée ou temporelle selon la dépendance ; imbriquée si l'on règle des hyperparamètres.

**5. Exemple détaillé**

$TP=40$, $FP=10$, $FN=20$, $TN=930$ : exactitude $0{,}97$, précision $0{,}80$, rappel $\approx0{,}667$, $F_1\approx0{,}727$, spécificité $\approx0{,}989$, MCC $\approx0{,}715$.

**6. Application en Data Science**

Choix de modèle, de seuil et suivi en production.

**7. Notions à ne pas confondre**

Validation (choisir) et test (estimer une fois) ; *accuracy* (exactitude) et *precision* (précision) ; discrimination et calibration.

**8. Points essentiels à retenir**

La métrique doit refléter les coûts réels.

### 3.6.6 Validation statistique des résultats (*Statistical validation*)

**1. Définition**

Vérification qu'une performance ou un écart n'est pas explicable par le hasard d'échantillonnage.

**2. Intuition mathématique**

Une métrique est une estimation et doit porter une incertitude.

**3. Formule mathématique**

Intervalle de Wilson pour une proportion, test de McNemar pour deux classifieurs sur le même jeu :

$$
\frac{\hat p+\frac{z^2}{2n}\pm z\sqrt{\frac{\hat p(1-\hat p)}{n}+\frac{z^2}{4n^2}}}{1+z^2/n},\qquad \chi^2=\frac{(b-c)^2}{b+c}\overset{\approx}{\sim}\chi^2_1
$$

$z=z_{1-\alpha/2}$ ; $b,c$ : exemples où un seul des deux modèles a raison ($b+c$ assez grand, sinon test binomial exact).

**4. Propriétés importantes**

- Les scores des plis de validation croisée sont dépendants : le test t naïf est anticonservateur.
- Comparaisons appariées : bootstrap des différences.
- Tester beaucoup de modèles sur le même jeu le surapprend.

**5. Exemple détaillé**

850 succès sur 1000 : IC 95 % $\approx[0{,}827;\,0{,}871]$. Avec $b=40$, $c=20$ : $\chi^2\approx6{,}67$, $p\approx0{,}0098$ (sans correction de continuité).

**6. Application en Data Science**

Décision de remplacement d'un modèle ; en Deep Learning, rapporter la variabilité sur plusieurs graines aléatoires.

**7. Notions à ne pas confondre**

Variabilité due au jeu de test et à l'entraînement ; validation interne et externe.

**8. Points essentiels à retenir**

Publier effet, intervalle, protocole et nombre d'essais.

### 3.6.7 Tests A/B et expérimentation (*Experimentation*)

**1. Définition**

Mise en œuvre opérationnelle des tests A/B (théorie : §3.5.12).

**2. Intuition mathématique**

La validité dépend d'abord de l'intégrité de l'expérience ; la puissance, de la variance de la métrique.

**3. Formule mathématique**

Ajustement CUPED :

$$
Y^{\text{cv}}=Y-\theta(X-\mathbb E[X]),\qquad \theta=\frac{\mathrm{Cov}(X,Y)}{\mathrm{Var}(X)},\qquad \mathrm{Var}(Y^{\text{cv}})=(1-\rho^2)\,\mathrm{Var}(Y)
$$

$X$ : mesure antérieure à l'expérience ; $\rho=\mathrm{Corr}(X,Y)$. En pratique, $\theta$ et $\mathbb E[X]$ sont estimés sur les deux groupes réunis.

**4. Propriétés importantes**

- *Sample Ratio Mismatch* (SRM) : test du $\chi^2$ sur l'allocation.
- Tests A/A, métriques de garde-fou, effets de nouveauté, interférences entre unités (violation de SUTVA).

**5. Exemple détaillé**

Allocation prévue 50/50, observée $50\,500/49\,500$ : $\chi^2=10$, $p\approx0{,}0016$, anomalie à investiguer avant toute lecture. Avec $\rho=0{,}6$, CUPED réduit la variance de 36 %.

**6. Application en Data Science**

Évaluation en ligne des modèles : un gain hors ligne doit être confirmé sur les métriques métier.

**7. Notions à ne pas confondre**

Randomisation (affectation) et échantillonnage aléatoire (représentativité) ; analyse en intention de traiter et par traitement reçu.

**8. Points essentiels à retenir**

Contrôler le SRM, respecter le plan préenregistré, couvrir des cycles complets.

### 3.6.8 Déséquilibre des classes (*Class imbalance*)

**1. Définition**

Situation où une classe est beaucoup plus fréquente que les autres.

**2. Intuition mathématique**

À faible prévalence, même un petit taux de faux positifs domine les alertes (Bayes, §2.1).

**3. Formule mathématique**

$$
\mathrm{VPP}=\frac{\mathrm{TPR}\,\pi}{\mathrm{TPR}\,\pi+\mathrm{FPR}(1-\pi)},\qquad p=\frac{\beta p_s}{\beta p_s+1-p_s},\qquad t^{*}=\frac{C_{FP}}{C_{FP}+C_{FN}}
$$

$\pi$ : prévalence ; VPP : précision ; $\beta$ : fraction des négatifs conservée au sous-échantillonnage ; $p_s$ : probabilité prédite sur données sous-échantillonnées, $p$ : probabilité corrigée ; $t^{*}$ : seuil optimal pour des probabilités calibrées et des coûts nuls pour les bonnes décisions.

**4. Propriétés importantes**

- L'exactitude est trompeuse ; préférer précision-rappel.
- Pondération, sur- et sous-échantillonnage altèrent les probabilités : recalibrer.
- Rééchantillonner uniquement les plis d'entraînement.

**5. Exemple détaillé**

$\pi=1\,\%$, TPR $=0{,}9$, FPR $=0{,}05$ : VPP $\approx15{,}4\,\%$. Avec $\beta=0{,}1$ et $p_s=0{,}5$ : $p\approx0{,}091$.

**6. Application en Data Science**

Fraude, diagnostic, pannes ; *focal loss* en vision, SMOTE sur données tabulaires (bénéfice à vérifier).

**7. Notions à ne pas confondre**

Déséquilibre et rareté absolue d'exemples ; ajuster le seuil et rééchantillonner.

**8. Points essentiels à retenir**

Commencer par de bonnes probabilités et un seuil fondé sur les coûts.

### 3.6.9 Interprétation des relations entre variables (*Interpreting relationships*)

**1. Définition**

Analyse de l'association, conditionnelle ou non, entre variables, et de ce qu'elle permet d'affirmer. Corrélations : §3.1 ; information mutuelle : §2.7.

**2. Intuition mathématique**

Une association peut venir d'une cause, d'une cause inverse, d'une cause commune, d'une sélection ou du hasard.

**3. Formule mathématique**

Effet causal d'un traitement $T$ avec ajustement sur $Z$ :

$$
\mathbb P(Y\mid do(T=t))=\sum_z\mathbb P(Y\mid T=t,Z=z)\,\mathbb P(Z=z)
$$

Valide si $Z$ discret satisfait le critère *backdoor* et si $\mathbb P(T=t\mid Z=z)>0$.

**4. Propriétés importantes**

- Paradoxe de Simpson : l'agrégation peut inverser une association.
- Conditionner sur un *collider* crée une association.
- Corrélation nulle n'implique pas indépendance.

**5. Exemple détaillé**

Calculs rénaux : petits calculs, traitement A $81/87$ (93 %) contre B $234/270$ (87 %) ; grands, A $192/263$ (73 %) contre B $55/80$ (69 %). Au total, A $273/350$ (78 %) contre B $289/350$ (83 %). A est meilleur dans chaque strate mais paraît moins bon globalement, car il traite plus de cas difficiles.

**6. Application en Data Science**

Lecture des importances (SHAP, dépendance partielle) : elles décrivent le modèle, pas le mécanisme causal.

**7. Notions à ne pas confondre**

Corrélation et causalité ; confondant, médiateur et collider ; $\mathbb P(Y\mid T)$ et $\mathbb P(Y\mid do(T))$.

**8. Points essentiels à retenir**

La causalité exige une expérience ou des hypothèses explicites.

### 3.6.10 Incertitude et intervalles de prédiction (*Uncertainty, prediction intervals*)

**1. Définition**

Un intervalle de prédiction à $1-\alpha$ couvre une *future observation* avec probabilité $1-\alpha$ ; un intervalle de confiance couvre un paramètre, au sens fréquentiste (§3.2).

**2. Intuition mathématique**

À l'incertitude sur la moyenne s'ajoute le bruit irréductible.

**3. Formule mathématique**

Régression simple gaussienne en $x_0$ :

$$
\hat y_0\pm t_{n-2,1-\alpha/2}\,s\sqrt{\delta+\tfrac1n+\tfrac{(x_0-\bar x)^2}{S_{xx}}}
$$

$\delta=0$ : IC de $\mathbb E[Y\mid x_0]$ ; $\delta=1$ : intervalle de prédiction.

**4. Propriétés importantes**

- Quand $n\to\infty$, l'IC se contracte, pas l'intervalle de prédiction.
- Les deux s'élargissent loin de $\bar x$.
- Prédiction conforme (*split*) : avec des scores $\lvert y_i-\hat y_i\rvert$ sur $n_{\text{cal}}$ points de calibration, prendre le quantile de rang $\lceil(n_{\text{cal}}+1)(1-\alpha)\rceil$ (s'il ne dépasse pas $n_{\text{cal}}$) ; couverture marginale $\ge1-\alpha$ sous échangeabilité.

**5. Exemple détaillé**

Fil rouge, $x_0=4$ : $\hat y_0=4{,}6$, $t_{3;0{,}975}\approx3{,}182$. IC : $4{,}6\pm1{,}56$ ; prédiction : $4{,}6\pm3{,}25$.

**6. Application en Data Science**

Stocks et risque (régression quantile), ensembles de réseaux, *MC dropout*, décision sous incertitude.

**7. Notions à ne pas confondre**

Incertitude aléatoire (bruit) et épistémique (manque de connaissance) ; couverture marginale et conditionnelle ; intervalle de crédibilité (bayésien).

**8. Points essentiels à retenir**

Vérifier empiriquement la couverture, surtout en cas de dérive.

---

# PARTIE III — ALGÈBRE LINÉAIRE

Conventions : corps de base $\mathbb{R}$ (sauf mention de $\mathbb{C}$), vecteurs $\mathbf{x}$ en colonnes, transposée $A^{\top}$, données $X\in\mathbb{R}^{n\times p}$ ($n$ observations en lignes, $p$ variables en colonnes).

## 4.1. Fondamentaux

### 4.1.1 Scalaires, vecteurs, matrices (*Scalars, vectors, matrices*)

**1. Définition**
Un **scalaire** est un élément du corps $\mathbb{R}$. Un **vecteur** de $\mathbb{R}^n$ est un $n$-uplet ordonné de scalaires. Une **matrice** $A\in\mathbb{R}^{m\times n}$ est un tableau à $m$ lignes et $n$ colonnes.

**2. Intuition mathématique**
Un scalaire est une grandeur, un vecteur un point ou un déplacement, une matrice une application linéaire $\mathbb{R}^n\to\mathbb{R}^m$ (ou un empilement de $m$ observations de $n$ variables).

**3. Formule mathématique**

$$
\mathbf{x}=\begin{pmatrix}x_1\\ \vdots\\ x_n\end{pmatrix},\qquad A=(a_{ij})_{1\le i\le m,\;1\le j\le n}
$$

$x_i$ : $i$-ème composante ; $a_{ij}$ : coefficient en ligne $i$, colonne $j$.

**4. Propriétés importantes**
- Un vecteur colonne est une matrice $n\times 1$.
- $\mathbb{R}^{m\times n}$ est un espace vectoriel de dimension $mn$.
- $A\mathbf{x}=\sum_{j=1}^n x_j\,\mathbf{a}_j$ : combinaison linéaire des colonnes $\mathbf{a}_j$.

**5. Exemple détaillé**
$A=\begin{pmatrix}1&2\\3&4\end{pmatrix}$, $\mathbf{x}=(5,6)^{\top}$ :
$A\mathbf{x}=5\,(1,3)^{\top}+6\,(2,4)^{\top}=(17,39)^{\top}$.

**6. Application en Data Science**
Cible $y_i$ (scalaire), observation $\mathbf{x}_i\in\mathbb{R}^p$ (vecteur), jeu de données $X\in\mathbb{R}^{n\times p}$ (matrice).

**7. Notions à ne pas confondre**
Un $n$-uplet de données n'est un vecteur au sens algébrique que si additions et multiplications par un scalaire ont un sens (des codes postaux n'en sont pas un).

**8. Points essentiels à retenir**
Convention : vecteurs en colonnes ; $A\mathbf{x}$ combine les colonnes de $A$.

### 4.1.2 Tableaux multidimensionnels et tenseurs (*Multidimensional arrays, tensors*)

**1. Définition**
En calcul numérique, un **tenseur d'ordre $d$** est un tableau $\mathcal{T}\in\mathbb{R}^{n_1\times\cdots\times n_d}$. En mathématiques, un tenseur est un élément d'un produit tensoriel (ou une forme multilinéaire) ; le tableau n'en est que la représentation dans des bases données.

**2. Intuition mathématique**
Généralisation à $d$ indices : ordre 0 = scalaire, 1 = vecteur, 2 = matrice, 3 et plus = « cube » de données.

**3. Formule mathématique**

$$
\mathcal{T}=(t_{i_1 i_2\ldots i_d}),\qquad \text{nombre de coefficients}=\prod_{k=1}^{d}n_k
$$

$d$ : ordre (nombre d'axes) ; $n_k$ : taille de l'axe $k$. Produit extérieur : $(\mathbf{a}\otimes\mathbf{b}\otimes\mathbf{c})_{ijk}=a_ib_jc_k$.

**4. Propriétés importantes**
- La contraction d'indices généralise le produit matriciel : $C_{ik}=\sum_j A_{ij}B_{jk}$ (notation `einsum` : `ij,jk->ik`).
- Le rang tensoriel (nombre minimal de termes $\mathbf{a}\otimes\mathbf{b}\otimes\mathbf{c}$) est en général NP-difficile à calculer, contrairement au rang matriciel.

**5. Exemple détaillé**
Lot de 32 images RGB $224\times224$ : forme $(32,3,224,224)$, soit $32\times3\times224^2=4\,816\,896$ coefficients ; en float32 (4 octets) : $19\,267\,584$ octets $\approx 19{,}3$ Mo.

**6. Application en Data Science**
Structure de base de PyTorch et TensorFlow : lots d'images (NCHW ou NHWC), séquences (lot, temps, dimension), noyaux de convolution (ordre 4).

**7. Notions à ne pas confondre**
Ordre (nombre d'axes), dimension d'un axe et rang tensoriel sont trois choses distinctes ; les bibliothèques appellent souvent « rank » l'ordre.

**8. Points essentiels à retenir**
Toujours documenter la sémantique des axes ; l'ordre des axes dépend du framework.

### 4.1.3 Dimensions, formes et notation (*Shapes and mathematical notation*)

**1. Définition**
La **forme** (*shape*) d'un tableau est le uplet $(n_1,\ldots,n_d)$ des tailles de ses axes. La notation précise l'ensemble d'appartenance : $\mathbf{x}\in\mathbb{R}^p$, $A\in\mathbb{R}^{m\times n}$.

**2. Intuition mathématique**
La forme est le « type » d'un objet : elle décide quelles opérations sont licites.

**3. Formule mathématique**

$$
\underbrace{A}_{m\times n}\,\underbrace{B}_{n\times q}=\underbrace{C}_{m\times q}
$$

Les dimensions intérieures ($n$) doivent coïncider. Notations : $A_{i:}$ (ligne $i$), $A_{:j}$ (colonne $j$), $\mathbf{e}_i$ (vecteur canonique), $\mathbf{1}_n$ (vecteur de uns), $I_n$ (identité), $\mathbf{x}\odot\mathbf{y}$ (produit terme à terme).

**4. Propriétés importantes**
- $\mathbf{x}^{\top}\mathbf{y}$ est un scalaire ($1\times1$) ; $\mathbf{x}\mathbf{y}^{\top}$ est une matrice $n\times n$ de rang $\le 1$.
- Le *broadcasting* (diffusion des axes de taille 1) est une convention logicielle, non une opération d'algèbre linéaire.

**5. Exemple détaillé**
$X$ de forme $(100,5)$, $\boldsymbol\beta$ de forme $(5,1)$ : $X\boldsymbol\beta$ est $(100,1)$. $X^{\top}X$ est $(5,5)$, $XX^{\top}$ est $(100,100)$.

**6. Application en Data Science**
La vérification des formes est le premier diagnostic d'un réseau de neurones. Soustraire un tableau $(n,)$ d'un tableau $(n,1)$ produit silencieusement une matrice $(n,n)$ : erreur classique dans une perte.

**7. Notions à ne pas confondre**
La « dimension » d'un tableau (nombre d'axes, `ndim`) n'est pas la dimension d'un espace vectoriel (voir §4.1.6).

**8. Points essentiels à retenir**
Écrire les formes à côté de chaque équation matricielle.

### 4.1.4 Espaces et sous-espaces vectoriels (*Vector spaces and subspaces*)

**1. Définition**
Un **espace vectoriel** $E$ sur $\mathbb{R}$ est un ensemble muni d'une addition (groupe commutatif) et d'une multiplication par un scalaire vérifiant, pour tous $\lambda,\mu\in\mathbb{R}$ et $u,v\in E$ : $\lambda(u+v)=\lambda u+\lambda v$, $(\lambda+\mu)u=\lambda u+\mu u$, $\lambda(\mu u)=(\lambda\mu)u$, $1u=u$. Un **sous-espace** $F\subseteq E$ est une partie non vide stable par combinaisons linéaires.

**2. Intuition mathématique**
Un univers « plat » où l'on peut additionner et dilater. Les sous-espaces de $\mathbb{R}^3$ sont $\{0\}$, les droites et plans passant par l'origine, et $\mathbb{R}^3$.

**3. Formule mathématique**

$$
F \text{ sous-espace de } E \iff 0\in F \ \text{ et }\ \forall u,v\in F,\ \forall\lambda\in\mathbb{R},\ \ \lambda u+v\in F
$$

**4. Propriétés importantes**
- L'intersection de sous-espaces est un sous-espace ; la réunion ne l'est pas en général.
- Somme : $F+G=\{f+g\}$ ; elle est directe ($F\oplus G$) si $F\cap G=\{0\}$.
- Exemples non géométriques : polynômes, fonctions $L^2$, matrices.

**5. Exemple détaillé**
$F=\{\mathbf{x}\in\mathbb{R}^3: x_1+x_2+x_3=0\}$ contient $0$ et est stable : c'est un plan vectoriel. $G=\{\mathbf{x}: x_1+x_2+x_3=1\}$ ne contient pas $0$ : sous-espace **affine**, non vectoriel.

**6. Application en Data Science**
L'ensemble des prédictions d'une régression linéaire $\{X\boldsymbol\beta\}$ est le sous-espace engendré par les colonnes de $X$ ; l'ACP cherche un sous-espace de faible dimension.

**7. Notions à ne pas confondre**
Hyperplan vectoriel ($\mathbf{w}^{\top}\mathbf{x}=0$) et hyperplan affine ($\mathbf{w}^{\top}\mathbf{x}+b=0$, frontière d'un SVM ou d'une régression logistique).

**8. Points essentiels à retenir**
Test rapide : $0\in F$ et stabilité par combinaison linéaire.

### 4.1.5 Combinaisons linéaires, familles libres et liées (*Linear combinations, independence*)

**1. Définition**
Une combinaison linéaire de $v_1,\ldots,v_k$ est $\sum\lambda_iv_i$. La famille est **libre** si $\sum\lambda_iv_i=0$ impose tous les $\lambda_i=0$ ; **liée** sinon. $\mathrm{Vect}(v_1,\ldots,v_k)$ est l'ensemble de ces combinaisons.

**2. Intuition mathématique**
Une famille libre n'a aucune redondance : aucun vecteur ne s'obtient à partir des autres.

**3. Formule mathématique**

$$
(v_1,\ldots,v_k)\ \text{libre}\iff \ker V=\{0\}\iff \mathrm{rang}(V)=k,\qquad V=[v_1\,\cdots\,v_k]
$$

**4. Propriétés importantes**
- Toute famille contenant $0$ est liée ; dans $\mathbb{R}^n$, plus de $n$ vecteurs sont toujours liés.
- Une famille orthogonale de vecteurs non nuls est libre.
- $\mathrm{Vect}$ est le plus petit sous-espace contenant la famille.

**5. Exemple détaillé**
$v_1=(1,2,3)$, $v_2=(4,5,6)$, $v_3=(7,8,9)$. On vérifie $2v_2-v_1=(7,8,9)=v_3$, donc $v_1-2v_2+v_3=0$ : famille liée, de rang 2.

**6. Application en Data Science**
Des variables explicatives liées (colinéarité exacte, par exemple toutes les modalités d'un *one-hot* plus la constante) rendent $X^{\top}X$ non inversible ; voir multicolinéarité, §3.4.

**7. Notions à ne pas confondre**
Indépendance **linéaire** (algèbre) et indépendance **statistique** (probabilités, §2.5) sont sans rapport direct.

**8. Points essentiels à retenir**
En pratique, la quasi-dépendance (mauvais conditionnement, §4.7) est aussi nuisible que la dépendance exacte.

### 4.1.6 Base et dimension d'un espace vectoriel (*Basis and dimension*)

**1. Définition**
Une **base** est une famille libre et génératrice. La **dimension** $\dim E$ est le nombre commun d'éléments de toutes les bases (théorème, en dimension finie).

**2. Intuition mathématique**
Une base est un système de coordonnées ; la dimension, le nombre de degrés de liberté.

**3. Formule mathématique**

$$
\forall v\in E,\ \exists!\,(\lambda_1,\ldots,\lambda_n):\ v=\sum_{i=1}^n\lambda_ib_i
$$

$$
\dim(F+G)=\dim F+\dim G-\dim(F\cap G)
$$

**4. Propriétés importantes**
- Dans $E$ de dimension $n$, une famille de $n$ vecteurs est une base dès qu'elle est libre, ou génératrice.
- Toute famille libre peut être complétée en une base (théorème de la base incomplète).
- En base orthonormée, $\lambda_i=\langle v,b_i\rangle$.

**5. Exemple détaillé**
Plan $x_1+x_2+x_3=0$ : $x_1=-x_2-x_3$, base $\{(-1,1,0),(-1,0,1)\}$, dimension 2.
Dans la base $\{(1,1),(1,-1)\}$ de $\mathbb{R}^2$, $(5,1)=3(1,1)+2(1,-1)$ : coordonnées $(3,2)$.

**6. Application en Data Science**
L'hypothèse de variété (*manifold hypothesis*) : des données de grande dimension ambiante ont une dimension intrinsèque faible. L'ACP, les ondelettes, Fourier sont des changements de base.

**7. Notions à ne pas confondre**
Dimension ambiante ($p$), dimension du sous-espace engendré (rang) et dimension intrinsèque d'une variété courbe.

**8. Points essentiels à retenir**
Base = libre + génératrice ; les coordonnées dépendent de la base, pas le vecteur.

### 4.1.7 Rang d'une matrice (*Matrix rank*)

**1. Définition**
$\mathrm{rang}(A)=\dim\mathrm{Im}(A)$ : dimension de l'espace engendré par les colonnes, égale à celle de l'espace engendré par les lignes.

**2. Intuition mathématique**
Nombre de directions réellement indépendantes transmises par $A$ : la quantité d'information linéaire non redondante.

**3. Formule mathématique**

$$
\mathrm{rang}(A)=\#\{i:\sigma_i>0\}\le\min(m,n),\qquad \mathrm{rang}(A)+\dim\ker A=n
$$

$A\in\mathbb{R}^{m\times n}$ ; $\sigma_i$ : valeurs singulières (§4.6.4).

**4. Propriétés importantes**
- $\mathrm{rang}(A)=\mathrm{rang}(A^{\top})=\mathrm{rang}(A^{\top}A)=\mathrm{rang}(AA^{\top})$ (sur $\mathbb{R}$).
- $\mathrm{rang}(AB)\le\min(\mathrm{rang}A,\mathrm{rang}B)$ ; $\mathrm{rang}(A+B)\le\mathrm{rang}A+\mathrm{rang}B$.
- Carrée $n\times n$ inversible $\iff$ rang $n$.

**5. Exemple détaillé**
$A=\begin{pmatrix}1&2&3\\2&4&6\\1&0&1\end{pmatrix}$. $L_2\leftarrow L_2-2L_1=(0,0,0)$ ; $L_3\leftarrow L_3-L_1=(0,-2,-2)$. Deux pivots : $\mathrm{rang}=2$, $\dim\ker=1$.

**6. Application en Data Science**
Si $p>n$, $\mathrm{rang}(X)\le n<p$ : OLS n'a pas de solution unique, d'où la régularisation. L'hypothèse de faible rang fonde la recommandation et LoRA (adaptation de faible rang des LLM).

**7. Notions à ne pas confondre**
Rang exact et **rang numérique** (nombre de $\sigma_i$ au-dessus d'un seuil) : avec du bruit, une matrice est presque toujours de plein rang.

**8. Points essentiels à retenir**
Théorème du rang : rang + dimension du noyau = nombre de colonnes.

### Comparatif : Vecteur vs matrice vs tenseur

| Critère | Vecteur | Matrice | Tenseur (ordre $d\ge3$) |
|---|---|---|---|
| Indices | 1 | 2 | $d$ |
| Forme | $(n,)$ | $(m,n)$ | $(n_1,\ldots,n_d)$ |
| Rôle algébrique | point, direction | application linéaire, forme bilinéaire | application multilinéaire |
| Rang | 0 ou 1 (vu comme $n\times1$) | calculable par SVD | NP-difficile en général |
| Exemple DS | observation, embedding | dataset, poids d'une couche | lot d'images |

### Comparatif : Rang vs dimension

| Critère | Rang | Dimension |
|---|---|---|
| Porte sur | une matrice ou application linéaire | un espace vectoriel |
| Définition | $\dim\mathrm{Im}(A)$ | cardinal d'une base |
| Borne | $\le\min(m,n)$ | $\dim\mathbb{R}^n=n$ |
| Exemple | $X$ de taille $100\times5$ avec une colonne dupliquée : rang $\le4$ | ses lignes vivent dans $\mathbb{R}^5$, de dimension 5 |
| Piège | $\ne$ ordre d'un tenseur | $\ne$ forme d'un tableau |

## 4.2. Opérations sur les matrices

### 4.2.1 Addition, soustraction et multiplication par un scalaire (*Addition, scalar multiplication*)

**1. Définition**
Pour $A,B\in\mathbb{R}^{m\times n}$ et $\lambda\in\mathbb{R}$, les opérations se font coefficient par coefficient.

**2. Intuition mathématique**
Superposition et changement d'échelle d'applications linéaires : $(A+\lambda B)\mathbf{x}=A\mathbf{x}+\lambda B\mathbf{x}$.

**3. Formule mathématique**

$$
(A\pm B)_{ij}=a_{ij}\pm b_{ij},\qquad(\lambda A)_{ij}=\lambda a_{ij}
$$

Condition : formes identiques.

**4. Propriétés importantes**
Commutativité et associativité de l'addition ; $\lambda(A+B)=\lambda A+\lambda B$ ; neutre : matrice nulle ; coût $O(mn)$.

**5. Exemple détaillé**
$A=\begin{pmatrix}1&2\\3&4\end{pmatrix}$, $B=\begin{pmatrix}5&6\\7&8\end{pmatrix}$ : $A+B=\begin{pmatrix}6&8\\10&12\end{pmatrix}$, $B-A=\begin{pmatrix}4&4\\4&4\end{pmatrix}$, $3A=\begin{pmatrix}3&6\\9&12\end{pmatrix}$.

**6. Application en Data Science**
Mise à jour des poids $W\leftarrow W-\eta\nabla_WL$ ; centrage des données $X-\mathbf{1}\bar{\mathbf{x}}^{\top}$ ; connexions résiduelles $\mathbf{x}+f(\mathbf{x})$.

**7. Notions à ne pas confondre**
Ajouter un scalaire à une matrice par *broadcasting* ($A+c$) signifie $A+c\,\mathbf{1}\mathbf{1}^{\top}$, et non $A+cI$.

**8. Points essentiels à retenir**
$\mathbb{R}^{m\times n}$ est un espace vectoriel.

### 4.2.2 Produit matriciel (*Matrix multiplication*)

**1. Définition**
Pour $A\in\mathbb{R}^{m\times n}$, $B\in\mathbb{R}^{n\times q}$, le produit $C=AB\in\mathbb{R}^{m\times q}$ représente la composition des applications linéaires.

**2. Intuition mathématique**
Appliquer $B$ puis $A$. Trois lectures : produits scalaires lignes × colonnes ; colonnes de $AB$ = $A$ appliquée aux colonnes de $B$ ; somme de matrices de rang 1.

**3. Formule mathématique**

$$
c_{ij}=\sum_{k=1}^{n}a_{ik}b_{kj},\qquad AB=\sum_{k=1}^{n}A_{:k}\,B_{k:}
$$

**4. Propriétés importantes**
- Associatif, distributif, **non commutatif** en général.
- $(AB)^{\top}=B^{\top}A^{\top}$.
- $AB=0$ n'implique pas $A=0$ ou $B=0$.
- Coût naïf $O(mnq)$ ; l'ordre de parenthésage change fortement le coût.

**5. Exemple détaillé**
Avec $A,B$ de §4.2.1 : $c_{11}=1\cdot5+2\cdot7=19$, $c_{12}=1\cdot6+2\cdot8=22$, $c_{21}=43$, $c_{22}=50$. Ainsi $AB=\begin{pmatrix}19&22\\43&50\end{pmatrix}\ne BA=\begin{pmatrix}23&34\\31&46\end{pmatrix}$.
Parenthésage : $(AB)\mathbf{v}$ avec $A,B$ de taille $1000\times1000$ coûte $\approx10^9$ multiplications ; $A(B\mathbf{v})$ environ $2\cdot10^6$.

**6. Application en Data Science**
Cœur des couches denses et de l'attention ($QK^{\top}$) ; les GPU sont optimisés pour ce noyau. La rétropropagation évalue des produits vecteur-jacobienne, sans former les jacobiennes.

**7. Notions à ne pas confondre**
Produit de Hadamard (terme à terme, §4.2.5) ; `*` et `@` en NumPy.

**8. Points essentiels à retenir**
Dimensions intérieures égales ; l'ordre compte ; produit = composition.

### 4.2.3 Produit scalaire (*Dot product, inner product*)

**1. Définition**
Un produit scalaire sur $E$ est une forme $\langle\cdot,\cdot\rangle:E\times E\to\mathbb{R}$ bilinéaire, symétrique et définie positive. Le produit canonique de $\mathbb{R}^n$ est $\mathbf{x}^{\top}\mathbf{y}$.

**2. Intuition mathématique**
Mesure l'alignement : longueur de la projection de $\mathbf{x}$ sur $\mathbf{y}$, multipliée par $\Vert\mathbf{y}\Vert$.

**3. Formule mathématique**

$$
\langle\mathbf{x},\mathbf{y}\rangle=\sum_{i=1}^nx_iy_i=\Vert\mathbf{x}\Vert_2\,\Vert\mathbf{y}\Vert_2\cos\theta
$$

$\theta$ : angle entre $\mathbf{x}$ et $\mathbf{y}$ non nuls. Produit pondéré : $\langle\mathbf{x},\mathbf{y}\rangle_M=\mathbf{x}^{\top}M\mathbf{y}$ avec $M$ symétrique définie positive.

**4. Propriétés importantes**
- Cauchy-Schwarz : $\lvert\langle x,y\rangle\rvert\le\Vert x\Vert\,\Vert y\Vert$, égalité si et seulement si $x,y$ sont colinéaires.
- Norme induite $\Vert x\Vert=\sqrt{\langle x,x\rangle}$.
- Autres exemples : $\langle A,B\rangle_F=\mathrm{tr}(A^{\top}B)$ ; $\mathbb{E}[XY]$ sur les variables de carré intégrable.

**5. Exemple détaillé**
$\mathbf{x}=(1,2,2)$, $\mathbf{y}=(2,1,2)$ : $\mathbf{x}^{\top}\mathbf{y}=2+2+4=8$ ; $\Vert x\Vert=\Vert y\Vert=3$ ; $\cos\theta=8/9$, $\theta\approx27{,}3^\circ$.

**6. Application en Data Science**
Score linéaire $\mathbf{w}^{\top}\mathbf{x}+b$ ; attention *scaled dot-product* $\mathbf{q}^{\top}\mathbf{k}/\sqrt{d_k}$ ; recommandation $\mathbf{u}^{\top}\mathbf{v}$ ; astuce du noyau $k(x,y)=\langle\phi(x),\phi(y)\rangle$.

**7. Notions à ne pas confondre**
Le produit scalaire dépend des normes ; la similarité cosinus (§4.7.6) non. Produit extérieur $\mathbf{x}\mathbf{y}^{\top}$ : une matrice.

**8. Points essentiels à retenir**
Résultat scalaire ; nul si et seulement si les vecteurs sont orthogonaux.

### 4.2.4 Produit vectoriel (*Cross product*)

**1. Définition**
Dans $\mathbb{R}^3$ orienté, $\mathbf{a}\times\mathbf{b}$ est le vecteur orthogonal à $\mathbf{a}$ et $\mathbf{b}$, de norme $\Vert a\Vert\Vert b\Vert\sin\theta$, orienté par la règle de la main droite.

**2. Intuition mathématique**
Normale orientée d'un plan ; sa norme est l'aire du parallélogramme.

**3. Formule mathématique**

$$
\mathbf{a}\times\mathbf{b}=(a_2b_3-a_3b_2,\ a_3b_1-a_1b_3,\ a_1b_2-a_2b_1)
$$

**4. Propriétés importantes**
Antisymétrique ($a\times b=-b\times a$), bilinéaire, non associatif ; nul si les vecteurs sont colinéaires. Spécifique à la dimension 3 (et, sous une forme différente, 7).

**5. Exemple détaillé**
$(1,2,3)\times(4,5,6)=(12-15,\ 12-6,\ 5-8)=(-3,6,-3)$. Aire $=\sqrt{54}\approx7{,}35$. Orthogonalité : $(-3)\cdot1+6\cdot2-3\cdot3=0$.

**6. Application en Data Science**
Surtout en vision 3D, robotique, nuages de points (normales de surface), géométrie épipolaire. Rare en ML tabulaire.

**7. Notions à ne pas confondre**
*Cross product* (vecteur) vs *outer product* $ab^{\top}$ (matrice) vs *dot product* (scalaire).

**8. Points essentiels à retenir**
Uniquement en 3D ; résultat vectoriel orthogonal aux deux facteurs.

### 4.2.5 Produit de Hadamard (*Hadamard / element-wise product*)

**1. Définition**
Pour $A,B$ de même forme, $(A\odot B)_{ij}=a_{ij}b_{ij}$.

**2. Intuition mathématique**
Modulation ou masquage coefficient par coefficient.

**3. Formule mathématique**

$$
A\odot B=(a_{ij}b_{ij}),\qquad \mathbf{x}\odot\mathbf{y}=\mathrm{diag}(\mathbf{x})\,\mathbf{y}
$$

**4. Propriétés importantes**
Commutatif, associatif, distributif ; neutre $\mathbf{1}\mathbf{1}^{\top}$. Théorème de Schur : le produit de Hadamard de matrices semi-définies positives est semi-défini positif.

**5. Exemple détaillé**
$\begin{pmatrix}1&2\\3&4\end{pmatrix}\odot\begin{pmatrix}5&6\\7&8\end{pmatrix}=\begin{pmatrix}5&12\\21&32\end{pmatrix}$.

**6. Application en Data Science**
*Dropout* (masque binaire), portes des LSTM/GRU, masques d'attention, dérivée d'une activation dans la rétropropagation, produit de noyaux.

**7. Notions à ne pas confondre**
Produit matriciel (§4.2.2) ; produit de Kronecker $A\otimes B$ (matrice par blocs $a_{ij}B$).

**8. Points essentiels à retenir**
Mêmes formes, terme à terme, commutatif.

### 4.2.6 Transposée (*Transpose*)

**1. Définition**
$A^{\top}\in\mathbb{R}^{n\times m}$ est définie par $(A^{\top})_{ij}=a_{ji}$.

**2. Intuition mathématique**
Échange lignes et colonnes ; c'est l'**adjoint** de $A$ pour le produit scalaire canonique.

**3. Formule mathématique**

$$
\langle A\mathbf{x},\mathbf{y}\rangle=\langle\mathbf{x},A^{\top}\mathbf{y}\rangle
$$

**4. Propriétés importantes**
$(A^{\top})^{\top}=A$ ; $(A+B)^{\top}=A^{\top}+B^{\top}$ ; $(AB)^{\top}=B^{\top}A^{\top}$ ; $(A^{-1})^{\top}=(A^{\top})^{-1}$ ; $\det A^{\top}=\det A$. $A^{\top}A$ est toujours symétrique semi-définie positive. Sur $\mathbb{C}$ : adjoint $A^{H}=\bar A^{\top}$.

**5. Exemple détaillé**
$A=\begin{pmatrix}1&2&3\\4&5&6\end{pmatrix}$ : $A^{\top}=\begin{pmatrix}1&4\\2&5\\3&6\end{pmatrix}$, $AA^{\top}=\begin{pmatrix}14&32\\32&77\end{pmatrix}$.

**6. Application en Data Science**
Matrice de Gram $XX^{\top}$, matrice $X^{\top}X$ des équations normales, rétropropagation : le gradient traverse une couche linéaire via $W^{\top}$.

**7. Notions à ne pas confondre**
Transposée et inverse (tableau ci-dessous).

**8. Points essentiels à retenir**
L'ordre s'inverse : $(AB)^{\top}=B^{\top}A^{\top}$.

### 4.2.7 Matrices identité, nulle et diagonale (*Identity, zero, diagonal matrices*)

**1. Définition**
$I_n$ : $(I_n)_{ij}=\delta_{ij}$. Matrice nulle $0_{m\times n}$ : tous coefficients nuls. Matrice diagonale $D=\mathrm{diag}(d_1,\ldots,d_n)$ : $d_{ij}=0$ si $i\ne j$.

**2. Intuition mathématique**
$I$ ne change rien ; $0$ écrase tout ; $D$ dilate chaque axe indépendamment.

**3. Formule mathématique**

$$
AI_n=I_mA=A\ \ (A\in\mathbb{R}^{m\times n}),\qquad D^k=\mathrm{diag}(d_1^k,\ldots,d_n^k)
$$

**4. Propriétés importantes**
$\det D=\prod d_i$ ; valeurs propres $=d_i$ ; $D$ inversible si tous $d_i\ne0$, avec $D^{-1}=\mathrm{diag}(1/d_i)$. Les matrices diagonales commutent entre elles.

**5. Exemple détaillé**
$D=\mathrm{diag}(2,5)$ : $D\,(3,1)^{\top}=(6,5)^{\top}$, $D^{-1}=\mathrm{diag}(0{,}5;\,0{,}2)$, $\det D=10$.

**6. Application en Data Science**
Standardisation $(X-\mathbf{1}\bar{\mathbf{x}}^{\top})D^{-1}$ ($D$ : écarts-types) ; *ridge* $X^{\top}X+\lambda I$ ; covariances diagonales (Naive Bayes gaussien, VAE) ; préconditionnement d'Adam.

**7. Notions à ne pas confondre**
Une matrice diagonale peut être rectangulaire (le $\Sigma$ de la SVD) ; « diagonalisable » (§4.5.4) n'est pas « diagonale ».

**8. Points essentiels à retenir**
Avec une matrice diagonale, produit et inversion coûtent $O(n)$ par vecteur.

### 4.2.8 Matrice symétrique (*Symmetric matrix*)

**1. Définition**
$A\in\mathbb{R}^{n\times n}$ telle que $A^{\top}=A$.

**2. Intuition mathématique**
Opérateur auto-adjoint : il étire l'espace selon des axes orthogonaux.

**3. Formule mathématique**

$$
a_{ij}=a_{ji},\qquad A=Q\Lambda Q^{\top}
$$

$Q$ orthogonale, $\Lambda$ diagonale réelle (théorème spectral, §4.5.5).

**4. Propriétés importantes**
Valeurs propres réelles ; vecteurs propres de valeurs distinctes orthogonaux. Toute matrice carrée se décompose en $\frac{A+A^{\top}}2+\frac{A-A^{\top}}2$. Forme quadratique : $\mathbf{x}^{\top}A\mathbf{x}=\mathbf{x}^{\top}\frac{A+A^{\top}}{2}\mathbf{x}$.

**5. Exemple détaillé**
$A=\begin{pmatrix}2&1\\1&2\end{pmatrix}$ : valeurs propres 3 et 1, vecteurs $(1,1)$ et $(1,-1)$, orthogonaux.

**6. Application en Data Science**
Covariance, corrélation, noyaux, hessiennes (fonctions $C^2$), laplacien de graphe non orienté.

**7. Notions à ne pas confondre**
Symétrique n'implique ni définie positive ni orthogonale.

**8. Points essentiels à retenir**
Une matrice réelle symétrique est toujours diagonalisable en base orthonormée.

### 4.2.9 Matrice orthogonale (*Orthogonal matrix*)

**1. Définition**
$Q\in\mathbb{R}^{n\times n}$ telle que $Q^{\top}Q=QQ^{\top}=I$ : ses colonnes forment une base orthonormée.

**2. Intuition mathématique**
Rotation ou réflexion : longueurs et angles conservés.

**3. Formule mathématique**

$$
Q^{-1}=Q^{\top},\qquad \Vert Q\mathbf{x}\Vert_2=\Vert\mathbf{x}\Vert_2,\qquad\det Q=\pm1
$$

**4. Propriétés importantes**
Produit d'orthogonales orthogonal ; valeurs propres (dans $\mathbb{C}$) de module 1 ; valeurs singulières égales à 1, donc $\kappa_2(Q)=1$.

**5. Exemple détaillé**
Rotation d'angle $\theta$ : $R=\begin{pmatrix}\cos\theta&-\sin\theta\\ \sin\theta&\cos\theta\end{pmatrix}$. Pour $\theta=90^\circ$, $R\,(3,4)^{\top}=(-4,3)^{\top}$, de norme 5 conservée.

**6. Application en Data Science**
Facteurs de QR et SVD ; initialisation orthogonale des réseaux récurrents (limite explosion et évanouissement des gradients) ; rotations en analyse factorielle (§3.5).

**7. Notions à ne pas confondre**
Une matrice rectangulaire à colonnes orthonormées vérifie $Q^{\top}Q=I$ mais $QQ^{\top}\ne I$ (c'est un projecteur). Une matrice à colonnes seulement orthogonales n'est pas « orthogonale ».

**8. Points essentiels à retenir**
Inverser = transposer ; numériquement stable.

### 4.2.10 Matrice triangulaire (*Triangular matrix*)

**1. Définition**
Triangulaire supérieure $U$ : $u_{ij}=0$ pour $i>j$ ; inférieure $L$ : $l_{ij}=0$ pour $i<j$.

**2. Intuition mathématique**
Système « en escalier » : les inconnues se résolvent l'une après l'autre.

**3. Formule mathématique**
Substitution avant pour $L\mathbf{y}=\mathbf{b}$ (si $l_{ii}\ne0$) :

$$
y_i=\frac{1}{l_{ii}}\Big(b_i-\sum_{j<i}l_{ij}y_j\Big)
$$

**4. Propriétés importantes**
$\det=\prod$ diagonale ; valeurs propres = coefficients diagonaux ; produits et inverses conservent la structure ; résolution en $O(n^2)$.

**5. Exemple détaillé**
$L=\begin{pmatrix}2&0\\1&3\end{pmatrix}$, $\mathbf{b}=(4,11)$ : $y_1=2$, $y_2=(11-2)/3=3$.

**6. Application en Data Science**
Facteurs LU, QR, Cholesky ; masque **causal** (triangulaire) des transformeurs ; *normalizing flows* autorégressifs (déterminant jacobien peu coûteux).

**7. Notions à ne pas confondre**
Triangulaire et triangulaire par blocs ; une diagonale est à la fois inférieure et supérieure.

**8. Points essentiels à retenir**
Les décompositions servent à ramener un problème à des systèmes triangulaires.

### 4.2.11 Matrice inversible et inverse (*Invertible matrix, inverse*)

**1. Définition**
$A\in\mathbb{R}^{n\times n}$ est inversible s'il existe $A^{-1}$ telle que $AA^{-1}=A^{-1}A=I$.

**2. Intuition mathématique**
La transformation peut être annulée : aucune direction n'est écrasée.

**3. Formule mathématique**

$$
\begin{pmatrix}a&b\\c&d\end{pmatrix}^{-1}=\frac{1}{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix},\qquad ad-bc\ne0
$$

Sherman-Morrison (si $1+\mathbf{v}^{\top}A^{-1}\mathbf{u}\ne0$) :

$$
(A+\mathbf{u}\mathbf{v}^{\top})^{-1}=A^{-1}-\frac{A^{-1}\mathbf{u}\mathbf{v}^{\top}A^{-1}}{1+\mathbf{v}^{\top}A^{-1}\mathbf{u}}
$$

**4. Propriétés importantes**
Équivalences : inversible $\iff\det\ne0\iff$ rang $n\iff\ker A=\{0\}\iff0$ n'est pas valeur propre. $(AB)^{-1}=B^{-1}A^{-1}$ ; l'inverse est unique.

**5. Exemple détaillé**
$A=\begin{pmatrix}4&7\\2&6\end{pmatrix}$, $\det=24-14=10$, $A^{-1}=\begin{pmatrix}0{,}6&-0{,}7\\-0{,}2&0{,}4\end{pmatrix}$. Contrôle : première ligne de $AA^{-1}$ : $(2{,}4-1{,}4,\,-2{,}8+2{,}8)=(1,0)$.

**6. Application en Data Science**
Matrice de précision $\Sigma^{-1}$ (gaussienne, Mahalanobis), filtre de Kalman, équations normales. En pratique on **résout** un système (`solve`, Cholesky, QR) sans former l'inverse : moins coûteux et plus stable.

**7. Notions à ne pas confondre**
Inverse et pseudo-inverse (§4.3.5) ; « non singulière » = inversible ; inverse terme à terme $(1/a_{ij})$.

**8. Points essentiels à retenir**
Carrée et de plein rang ; éviter l'inversion explicite.

### 4.2.12 Trace d'une matrice (*Trace*)

**1. Définition**
Pour $A$ carrée, $\mathrm{tr}(A)=\sum_ia_{ii}$.

**2. Intuition mathématique**
Somme des valeurs propres : taux moyen (à un facteur $n$ près) de dilatation ; pour une covariance, variance totale.

**3. Formule mathématique**

$$
\mathrm{tr}(A)=\sum_i\lambda_i,\qquad\mathrm{tr}(AB)=\mathrm{tr}(BA),\qquad\Vert A\Vert_F^2=\mathrm{tr}(A^{\top}A)
$$

$\lambda_i$ : valeurs propres dans $\mathbb{C}$ avec multiplicité ; $AB$ et $BA$ carrées.

**4. Propriétés importantes**
Linéaire ; invariante par similitude ($\mathrm{tr}(P^{-1}AP)=\mathrm{tr}A$) ; invariance cyclique ($\mathrm{tr}(ABC)=\mathrm{tr}(BCA)$, mais pas toute permutation) ; $\mathbf{x}^{\top}A\mathbf{x}=\mathrm{tr}(A\mathbf{x}\mathbf{x}^{\top})$.

**5. Exemple détaillé**
Avec $A,B$ de §4.2.1 : $\mathrm{tr}(AB)=19+50=69$ et $\mathrm{tr}(BA)=23+46=69$.

**6. Application en Data Science**
ACP (variance expliquée $=\lambda_k/\mathrm{tr}\,\Sigma$), degrés de liberté effectifs *ridge* $\mathrm{tr}(H_\lambda)$, KL entre gaussiennes, estimateur de Hutchinson $\mathrm{tr}(A)=\mathbb{E}[\mathbf{z}^{\top}A\mathbf{z}]$ si $\mathbb{E}[\mathbf{z}\mathbf{z}^{\top}]=I$.

**7. Notions à ne pas confondre**
Trace (somme des $\lambda_i$) et déterminant (produit).

**8. Points essentiels à retenir**
L'invariance cyclique est l'outil clé du calcul matriciel.

### 4.2.13 Déterminant (*Determinant*)

**1. Définition**
Unique forme $n$-linéaire alternée des colonnes valant 1 sur $I_n$.

**2. Intuition mathématique**
Facteur orienté de variation des volumes ; nul si la transformation écrase une dimension.

**3. Formule mathématique**

$$
\det A=\sum_{\sigma\in S_n}\varepsilon(\sigma)\prod_{i=1}^na_{i\sigma(i)},\qquad\det A=\prod_i\lambda_i
$$

$S_n$ : permutations ; $\varepsilon$ : signature.

**4. Propriétés importantes**
$\det(AB)=\det A\det B$ ; $\det A^{-1}=1/\det A$ ; $\det(cA)=c^n\det A$ ; échanger deux lignes change le signe ; ajouter à une ligne un multiple d'une autre ne change rien. Calcul par LU en $O(n^3)$.

**5. Exemple détaillé**
$A=\begin{pmatrix}1&2&3\\0&1&4\\5&6&0\end{pmatrix}$, développement selon la ligne 1 : $1(0-24)-2(0-20)+3(0-5)=-24+40-15=1$.

**6. Application en Data Science**
Densité gaussienne multivariée ($\det\Sigma^{-1/2}$, §2.5), changement de variables des *normalizing flows* ($\log\lvert\det J\rvert$). On calcule $\log\det\Sigma=2\sum\log L_{ii}$ par Cholesky pour éviter les dépassements.

**7. Notions à ne pas confondre**
Un petit déterminant ne signifie pas mauvais conditionnement : $0{,}1\,I_{100}$ a $\det=10^{-100}$ et $\kappa=1$.

**8. Points essentiels à retenir**
$\det\ne0\iff$ inversible ; $\lvert\det\rvert$ = facteur de volume.

### 4.2.14 Matrices creuses (*Sparse matrices*)

**1. Définition**
Matrice dont la grande majorité des coefficients sont nuls, stockée en ne conservant que les non-nuls (nombre $\mathrm{nnz}$).

**2. Intuition mathématique**
Peu d'interactions : chaque ligne n'implique que quelques colonnes.

**3. Formule mathématique**

$$
\text{densité}=\frac{\mathrm{nnz}}{mn},\qquad\text{coût de }A\mathbf{x}\ :\ O(\mathrm{nnz}+m)
$$

**4. Propriétés importantes**
Formats : COO (triplets, construction), CSR (lignes rapides), CSC (colonnes rapides). L'inverse d'une creuse est généralement dense ; les factorisations subissent du remplissage (*fill-in*).

**5. Exemple détaillé**
Lignes : $(5,0,0,0)$, $(0,0,8,0)$, $(0,0,0,0)$, $(0,6,0,3)$. En CSR (indices à partir de 0) : valeurs $[5,8,6,3]$, colonnes $[0,2,1,3]$, pointeurs de lignes $[0,1,2,2,4]$.
Pour $10^5\times10^4$ à $0{,}1\,\%$ de densité ($\mathrm{nnz}=10^6$) : dense float64 $=8$ Go ; CSR (valeurs 8 o, indices 4 o) $\approx12{,}4$ Mo.

**6. Application en Data Science**
TF-IDF, *one-hot*, matrices utilisateur-article, graphes (GNN) ; solveurs itératifs (gradient conjugué, Lanczos).

**7. Notions à ne pas confondre**
Zéro **structurel** et donnée **manquante** (une note absente n'est pas une note nulle). Parcimonie des données et parcimonie des paramètres (§4.7.2).

**8. Points essentiels à retenir**
Ne pas centrer une matrice creuse explicitement : elle devient dense (utiliser une SVD tronquée ou un opérateur implicite).

### Comparatif : Produit scalaire vs produit matriciel

| Critère | Produit scalaire | Produit matriciel |
|---|---|---|
| Opérandes | deux vecteurs de même taille | $(m\times n)$ et $(n\times q)$ |
| Résultat | scalaire | matrice $m\times q$ |
| Commutativité | oui (cas réel) | non en général |
| Interprétation | alignement | composition d'applications |
| Coût | $O(n)$ | $O(mnq)$ (naïf) |
| Lien | $\mathbf{x}^{\top}\mathbf{y}$ = cas $1\times n$ par $n\times1$ | chaque $c_{ij}$ est un produit scalaire |

### Comparatif : Transposée vs inverse

| Critère | $A^{\top}$ | $A^{-1}$ |
|---|---|---|
| Existence | toujours | carrée de plein rang |
| Définition | $(A^{\top})_{ij}=a_{ji}$ | $AA^{-1}=I$ |
| Coût | $O(mn)$ | $O(n^3)$ |
| Ordre du produit | $(AB)^{\top}=B^{\top}A^{\top}$ | $(AB)^{-1}=B^{-1}A^{-1}$ |
| Coïncidence | si et seulement si $A$ est orthogonale | idem |

### Comparatif : Matrice orthogonale vs matrice symétrique

| Critère | Orthogonale | Symétrique |
|---|---|---|
| Définition | $Q^{\top}Q=I$ | $A^{\top}=A$ |
| Valeurs propres | module 1 (éventuellement complexes) | réelles |
| Inversibilité | toujours | pas toujours |
| Géométrie | rotation, réflexion (isométrie) | étirements selon des axes orthogonaux |
| Exemple | rotation de $90^\circ$ | matrice de covariance |
| Les deux à la fois | $A^2=I$ : symétries orthogonales (ex. $\mathrm{diag}(1,-1)$) | idem |

## 4.3. Systèmes d'équations linéaires

### 4.3.1 Écriture matricielle $AX=B$ et résolution (*Linear systems*)

**1. Définition**
Un système de $m$ équations à $n$ inconnues s'écrit $A\mathbf{x}=\mathbf{b}$ ; avec $k$ seconds membres, $AX=B$, $A\in\mathbb{R}^{m\times n}$, $X\in\mathbb{R}^{n\times k}$, $B\in\mathbb{R}^{m\times k}$.

**2. Intuition mathématique**
Lecture « lignes » : intersection d'hyperplans. Lecture « colonnes » : quelle combinaison des colonnes de $A$ donne $\mathbf{b}$ ?

**3. Formule mathématique**

$$
\mathcal{S}=\mathbf{x}_p+\ker A=\{\mathbf{x}_p+\mathbf{z}:A\mathbf{z}=0\}
$$

$\mathbf{x}_p$ : une solution particulière (si elle existe). Si $A$ est inversible, $\mathbf{x}=A^{-1}\mathbf{b}$.

**4. Propriétés importantes**
- Zéro, une ou une infinité de solutions (sur $\mathbb{R}$).
- Méthodes directes (LU, Cholesky, QR) ou itératives (gradient conjugué, GMRES) pour les grands systèmes creux.

**5. Exemple détaillé**
$2x+y=5$, $x-y=1$ : en additionnant, $3x=6$, donc $x=2$, $y=1$.

**6. Application en Data Science**
Équations normales, PageRank, processus gaussiens ($(K+\sigma^2I)\boldsymbol\alpha=\mathbf{y}$), pas de Newton $H\boldsymbol\delta=-\nabla L$.

**7. Notions à ne pas confondre**
Système **linéaire** en les inconnues (les coefficients peuvent provenir de transformations non linéaires des données).

**8. Points essentiels à retenir**
Solution $\iff\mathbf{b}\in\mathrm{Im}(A)$ ; unicité $\iff\ker A=\{0\}$.

### 4.3.2 Élimination de Gauss, Gauss-Jordan et pivot (*Gaussian elimination, pivoting*)

**1. Définition**
Transformation d'un système par opérations élémentaires (échange de lignes, multiplication par $\lambda\ne0$, ajout d'un multiple d'une ligne). **Gauss** mène à une forme échelonnée, **Gauss-Jordan** à la forme échelonnée réduite. Le **pivot** est le coefficient utilisé pour annuler les autres d'une colonne.

**2. Intuition mathématique**
On élimine une inconnue à la fois sans changer l'ensemble des solutions.

**3. Formule mathématique**

$$
L_i\leftarrow L_i-\frac{a_{ik}}{a_{kk}}L_k,\qquad i>k,\ a_{kk}\ne0
$$

**4. Propriétés importantes**
- Coût : Gauss $\approx\tfrac23n^3$ opérations ; Gauss-Jordan $\approx n^3$.
- **Pivot partiel** : choisir le plus grand $\lvert a_{ik}\rvert$ de la colonne ; indispensable à la stabilité.
- Gauss-Jordan sur $[A\mid I]$ donne $[I\mid A^{-1}]$.

**5. Exemple détaillé**

$$
\left[\begin{array}{ccc|c}2&1&1&5\\4&-6&0&-2\\-2&7&2&9\end{array}\right]\xrightarrow{L_2-2L_1,\;L_3+L_1}\left[\begin{array}{ccc|c}2&1&1&5\\0&-8&-2&-12\\0&8&3&14\end{array}\right]\xrightarrow{L_3+L_2}\left[\begin{array}{ccc|c}2&1&1&5\\0&-8&-2&-12\\0&0&1&2\end{array}\right]
$$

Remontée : $z=2$, $y=(-12+4)/(-8)=1$, $x=(5-1-2)/2=1$. (Calcul pédagogique sans pivot partiel.)

**6. Application en Data Science**
Base des solveurs LU de LAPACK appelés par NumPy/SciPy ; calcul de rang et de noyau à la main.

**7. Notions à ne pas confondre**
Pivot de Gauss (coefficient, ou la méthode entière dans l'usage français) et pivot du simplexe (programmation linéaire).

**8. Points essentiels à retenir**
Un pivot nul ou très petit impose un échange de lignes.

### 4.3.3 Compatibilité, systèmes sous-déterminés et surdéterminés (*Consistency, under/over-determined*)

**1. Définition**
Système **compatible** : au moins une solution ; **incompatible** : aucune. **Sous-déterminé** : $m<n$ ; **surdéterminé** : $m>n$.

**2. Intuition mathématique**
Plus d'inconnues que de contraintes laisse des libertés ; plus de contraintes que d'inconnues conduit souvent à des contradictions.

**3. Formule mathématique**
Théorème de Rouché-Fontené (Rouché-Capelli) :

$$
\text{compatible}\iff\mathrm{rang}(A)=\mathrm{rang}([A\mid\mathbf{b}])
$$

Si compatible, l'ensemble solution a pour dimension $n-\mathrm{rang}(A)$.

**4. Propriétés importantes**
$m<n$ ne garantit pas l'existence ; $m>n$ n'implique pas l'incompatibilité. La classification par $(m,n)$ est indicative : le rang décide.

**5. Exemple détaillé**
- $x+y=2$, $2x+2y=5$ : rang $A=1$, rang augmenté $2$ : incompatible.
- $x+y+z=1$ : solutions $(1,0,0)+s(-1,1,0)+t(-1,0,1)$.

**6. Application en Data Science**
$n>p$ : régression classique surdéterminée (moindres carrés). $p>n$ ou réseaux surparamétrés : infinité d'interpolateurs ; la descente de gradient partant de 0 sur la perte quadratique linéaire converge (pas adapté) vers la solution de norme minimale (biais implicite).

**7. Notions à ne pas confondre**
Sur/sous-**déterminé** (système) et sur/sous-**apprentissage** (généralisation) : en régression linéaire, c'est le système sous-déterminé qui expose au sur-apprentissage.

**8. Points essentiels à retenir**
Comparer les rangs de $A$ et $[A\mid b]$, puis compter $n-\mathrm{rang}$.

### 4.3.4 Méthode des moindres carrés (*Least squares*)

**1. Définition**
Pour $A\mathbf{x}\approx\mathbf{b}$, chercher $\hat{\mathbf{x}}$ minimisant $\Vert A\mathbf{x}-\mathbf{b}\Vert_2^2$. Angle statistique (hypothèses, Gauss-Markov) : voir §3.4.

**2. Intuition mathématique**
Faute de solution exacte, on projette $\mathbf{b}$ orthogonalement sur $\mathrm{Im}(A)$ : le résidu est perpendiculaire à toutes les colonnes.

**3. Formule mathématique**

$$
A^{\top}A\hat{\mathbf{x}}=A^{\top}\mathbf{b},\qquad\hat{\mathbf{x}}=(A^{\top}A)^{-1}A^{\top}\mathbf{b}\ \ \text{si }\mathrm{rang}(A)=n
$$

**4. Propriétés importantes**
- Les équations normales sont toujours compatibles ; la solution est unique si et seulement si $A$ est de plein rang colonne.
- $\kappa_2(A^{\top}A)=\kappa_2(A)^2$ : préférer QR ou SVD.

**5. Exemple détaillé**
Ajuster $y=\beta_0+\beta_1x$ à $(1,1),(2,2),(3,2)$. $A^{\top}A=\begin{pmatrix}3&6\\6&14\end{pmatrix}$, $A^{\top}b=(5,11)^{\top}$, $\det=6$. Solution $\hat\beta=(2/3,\,1/2)$. Résidus $b-A\hat\beta=(-1/6,\,1/3,\,-1/6)$ : leur somme et $\sum x_ir_i$ sont nulles ; somme des carrés $1/6$.

**6. Application en Data Science**
Régression, *ridge*, ALS, filtrage de Savitzky-Golay, calibration.

**7. Notions à ne pas confondre**
Moindres carrés ordinaires (erreurs sur $b$ seul) vs totaux (erreurs sur $A$ et $b$, résolus par SVD).

**8. Points essentiels à retenir**
Résidu orthogonal à l'image : $A^{\top}(b-A\hat x)=0$.

### 4.3.5 Pseudo-inverse de Moore-Penrose (*Moore-Penrose pseudoinverse*)

**1. Définition**
Unique matrice $A^{+}\in\mathbb{R}^{n\times m}$ vérifiant $AA^{+}A=A$, $A^{+}AA^{+}=A^{+}$, $(AA^{+})^{\top}=AA^{+}$, $(A^{+}A)^{\top}=A^{+}A$.

**2. Intuition mathématique**
La « meilleure inverse possible » : inverse ce qui est inversible et annule le reste.

**3. Formule mathématique**

$$
A^{+}=V\Sigma^{+}U^{\top}
$$

$A=U\Sigma V^{\top}$ (SVD) ; $\Sigma^{+}$ : transposée de $\Sigma$ où chaque $\sigma_i>0$ devient $1/\sigma_i$. Plein rang colonne : $A^{+}=(A^{\top}A)^{-1}A^{\top}$ ; plein rang ligne : $A^{+}=A^{\top}(AA^{\top})^{-1}$.

**4. Propriétés importantes**
- $\mathbf{x}^{+}=A^{+}\mathbf{b}$ est la solution des moindres carrés de **norme minimale**.
- $AA^{+}$ projette sur $\mathrm{Im}A$, $A^{+}A$ sur $\mathrm{Im}A^{\top}$.
- $A^{+}=\lim_{\lambda\to0^{+}}(A^{\top}A+\lambda I)^{-1}A^{\top}$.

**5. Exemple détaillé**
$A=(1\ \ 1)$, $b=2$ : $A^{+}=A^{\top}(AA^{\top})^{-1}=(1/2,1/2)^{\top}$, $x^{+}=(1,1)$, la solution de $x_1+x_2=2$ la plus proche de l'origine.

**6. Application en Data Science**
Régression avec colinéarité ou $p>n$, `pinv`/`lstsq`, *extreme learning machines*.

**7. Notions à ne pas confondre**
$A^{+}A=I$ seulement en plein rang colonne. En général $(AB)^{+}\ne B^{+}A^{+}$.

**8. Points essentiels à retenir**
Existe toujours ; numériquement sensible aux petites $\sigma_i$ (seuil de troncature nécessaire).

## 4.4. Espaces vectoriels et transformations linéaires

### 4.4.1 Applications linéaires (*Linear maps*)

**1. Définition**
$f:E\to F$ est linéaire si $f(\lambda u+v)=\lambda f(u)+f(v)$.

**2. Intuition mathématique**
L'origine reste fixe ; droites envoyées sur des droites ou des points ; parallélisme conservé.

**3. Formule mathématique**

$$
f\Big(\sum_i\lambda_ib_i\Big)=\sum_i\lambda_if(b_i)
$$

$f$ est entièrement déterminée par les images d'une base $(b_i)$.

**4. Propriétés importantes**
$f(0)=0$ ; la composée d'applications linéaires est linéaire ; $\mathcal{L}(E,F)$ a pour dimension $\dim E\cdot\dim F$.

**5. Exemple détaillé**
$f(x,y)=(2x+y,\;x+2y)$ a pour matrice $\begin{pmatrix}2&1\\1&2\end{pmatrix}$ ; $f(1,0)=(2,1)$, $f(0,1)=(1,2)$, $f(3,1)=(7,5)$. En revanche $g(x)=x+1$ n'est pas linéaire ($g(0)\ne0$) : elle est affine.

**6. Application en Data Science**
Couche dense = transformation **affine** $W\mathbf{x}+\mathbf{b}$ suivie d'une non-linéarité. Sans activation, un empilement de couches reste affine. Dérivation, espérance sont linéaires.

**7. Notions à ne pas confondre**
Linéaire vs affine (le « modèle linéaire » avec biais est affine en $x$, linéaire en les paramètres).

**8. Points essentiels à retenir**
En dimension finie, toute application linéaire est une matrice (bases fixées).

### 4.4.2 Noyau et image (*Kernel, image*)

**1. Définition**
$\ker f=\{u\in E:f(u)=0\}$ ; $\mathrm{Im}f=\{f(u):u\in E\}$.

**2. Intuition mathématique**
Noyau : l'information détruite. Image : ce qui est atteignable.

**3. Formule mathématique**

$$
\dim E=\dim\ker f+\mathrm{rang}f
$$

$$
\ker A=(\mathrm{Im}A^{\top})^{\perp},\qquad\mathrm{Im}A=(\ker A^{\top})^{\perp}
$$

**4. Propriétés importantes**
Sous-espaces respectivement de $E$ et de $F$ ; $\ker A^{\top}A=\ker A$ ; $f(u)=f(v)\iff u-v\in\ker f$.

**5. Exemple détaillé**
Pour $A$ de §4.1.7 : $x_1+2x_2+3x_3=0$ et $x_1+x_3=0$ donnent $x_1=-x_3$, $x_2=-x_3$ : $\ker A=\mathrm{Vect}((-1,-1,1))$. $\mathrm{Im}A=\mathrm{Vect}((1,2,1),(2,4,0))$, de dimension 2.

**6. Application en Data Science**
Si $v\in\ker X$, alors $\boldsymbol\beta$ et $\boldsymbol\beta+v$ donnent les mêmes prédictions : non-identifiabilité. L'image de $X$ est l'espace des prédictions.

**7. Notions à ne pas confondre**
Noyau algébrique et noyau $k(x,y)$ (SVM) ou noyau de convolution.

**8. Points essentiels à retenir**
Injective $\iff$ noyau nul ; théorème du rang.

### 4.4.3 Injectivité, surjectivité, isomorphisme (*Injectivity, surjectivity, isomorphism*)

**1. Définition**
Injective : deux antécédents distincts ont des images distinctes. Surjective : $\mathrm{Im}f=F$. Isomorphisme : application linéaire bijective.

**2. Intuition mathématique**
Injective : aucune perte. Surjective : tout est couvert. Isomorphes : mêmes structures sous des noms différents.

**3. Formule mathématique**
Pour $A\in\mathbb{R}^{m\times n}$ :

$$
\text{injective}\iff\mathrm{rang}A=n,\qquad\text{surjective}\iff\mathrm{rang}A=m
$$

**4. Propriétés importantes**
Injective impose $n\le m$, surjective $n\ge m$. En dimension finie égale, injective $\iff$ surjective $\iff$ bijective. Deux espaces de dimension finie sont isomorphes si et seulement s'ils ont même dimension.

**5. Exemple détaillé**
$A=\begin{pmatrix}1&0\\0&1\\0&0\end{pmatrix}$ est injective, non surjective ; $A^{\top}$ est surjective, non injective.

**6. Application en Data Science**
Une projection d'*embedding* vers une dimension inférieure n'est jamais injective ; les *normalizing flows* exigent des transformations bijectives.

**7. Notions à ne pas confondre**
Isomorphisme (structure linéaire) et isométrie (conservation des distances).

**8. Points essentiels à retenir**
Plein rang colonne = injective ; plein rang ligne = surjective.

### 4.4.4 Matrice de transformation et changement de base (*Transformation matrix, change of basis*)

**1. Définition**
La matrice de $f$ dans les bases $\mathcal{B},\mathcal{C}$ a pour colonne $j$ les coordonnées de $f(b_j)$ dans $\mathcal{C}$. La matrice de passage $P$ a pour colonnes les nouveaux vecteurs de base exprimés dans l'ancienne.

**2. Intuition mathématique**
Même transformation, autre système de coordonnées ; un bon choix la simplifie.

**3. Formule mathématique**

$$
\mathbf{x}_{\text{anc}}=P\,\mathbf{x}_{\text{nouv}},\qquad A'=P^{-1}AP
$$

Pour $f:E\to F$ : $A'=Q^{-1}AP$ ($P$, $Q$ passages dans $E$, $F$).

**4. Propriétés importantes**
Des matrices **semblables** ont mêmes rang, trace, déterminant, polynôme caractéristique. En base orthonormée, $P^{-1}=P^{\top}$.

**5. Exemple détaillé**
$A=\begin{pmatrix}2&1\\1&2\end{pmatrix}$, $P=\begin{pmatrix}1&1\\1&-1\end{pmatrix}$. $P^{-1}=\tfrac12P$ et $P^{-1}AP=\mathrm{diag}(3,1)$. Le vecteur $(3,1)$ a pour nouvelles coordonnées $P^{-1}(3,1)^{\top}=(2,1)^{\top}$.

**6. Application en Data Science**
ACP (rotation vers les axes principaux), blanchiment (*whitening*), transformée de Fourier discrète.

**7. Notions à ne pas confondre**
Transformation **active** (on déplace les vecteurs) et **passive** (on change de repère). Semblables ($P^{-1}AP$), équivalentes ($Q^{-1}AP$), congruentes ($P^{\top}AP$).

**8. Points essentiels à retenir**
Les nouvelles coordonnées s'obtiennent par $P^{-1}$, non par $P$.

### 4.4.5 Projection orthogonale et projection sur un sous-espace (*Orthogonal projection*)

**1. Définition**
La projection orthogonale de $v$ sur $F$ est l'unique $p\in F$ tel que $v-p\perp F$. C'est le point de $F$ le plus proche de $v$.

**2. Intuition mathématique**
L'ombre portée perpendiculairement : on garde la composante dans $F$.

**3. Formule mathématique**

$$
\mathrm{proj}_{\mathbf{a}}\mathbf{v}=\frac{\mathbf{a}^{\top}\mathbf{v}}{\mathbf{a}^{\top}\mathbf{a}}\mathbf{a},\qquad P=A(A^{\top}A)^{-1}A^{\top},\qquad P=QQ^{\top}
$$

$A$ : colonnes formant une base de $F$ ; $Q$ : base orthonormée.

**4. Propriétés importantes**
$P^2=P=P^{\top}$ ; valeurs propres dans $\{0,1\}$ ; $\mathrm{tr}P=\dim F$ ; $I-P$ projette sur $F^{\perp}$ ; $\Vert v\Vert^2=\Vert Pv\Vert^2+\Vert(I-P)v\Vert^2$.

**5. Exemple détaillé**
(a) Sur la droite $a=(1,1)$, $v=(3,1)$ : $p=\frac{4}{2}(1,1)=(2,2)$, résidu $(1,-1)\perp a$.
(b) Sur $F=\mathrm{Vect}((1,1,0),(1,0,1))$, $v=(1,2,3)$ : avec la base orthonormée de §4.4.10, $p=(7/3,\,2/3,\,5/3)$ et $v-p=(-4/3,\,4/3,\,4/3)$, orthogonal aux deux générateurs.

**6. Application en Data Science**
*Hat matrix* $H=X(X^{\top}X)^{-1}X^{\top}$ (leviers $h_{ii}$), ACP, têtes d'attention (projections apprises, non orthogonales).

**7. Notions à ne pas confondre**
Projecteur oblique ($P^2=P$ mais $P^{\top}\ne P$) ; « projection » au sens d'une simple multiplication par une matrice (*random projection*, couche de projection).

**8. Points essentiels à retenir**
Projecteur orthogonal $\iff P^2=P=P^{\top}$.

### 4.4.6 Produit scalaire : angle géométrique (*Inner product spaces*)

**1. Définition**
Voir §4.2.3. Angle nouveau : un espace muni d'un produit scalaire est **préhilbertien** (euclidien en dimension finie).

**2. Intuition mathématique**
Le produit scalaire ajoute à l'espace vectoriel les notions de longueur et d'angle.

**3. Formule mathématique**
Identité de polarisation :

$$
\langle u,v\rangle=\tfrac14\big(\Vert u+v\Vert^2-\Vert u-v\Vert^2\big)
$$

**4. Propriétés importantes**
Une norme provient d'un produit scalaire si et seulement si elle vérifie l'identité du parallélogramme $\Vert u+v\Vert^2+\Vert u-v\Vert^2=2\Vert u\Vert^2+2\Vert v\Vert^2$.

**5. Exemple détaillé**
En norme $L_1$, $u=(1,0)$, $v=(0,1)$ : membre gauche $4+4=8$, droit $4$. La norme $L_1$ ne dérive d'aucun produit scalaire.

**6. Application en Data Science**
Espaces de Hilbert à noyau reproduisant (SVM, processus gaussiens).

**7. Notions à ne pas confondre**
Forme bilinéaire quelconque (scores $u^{\top}Wv$) et produit scalaire (exige $W$ symétrique définie positive).

**8. Points essentiels à retenir**
La géométrie dépend du produit scalaire choisi.

### 4.4.7 Normes vectorielles : axiomatique (*Vector norms*)

**1. Définition**
Une norme est une application $\Vert\cdot\Vert:E\to\mathbb{R}_+$ vérifiant séparation ($\Vert x\Vert=0\iff x=0$), homogénéité et inégalité triangulaire. Les normes usuelles sont détaillées en §4.7.

**2. Intuition mathématique**
Mesure de longueur ; sa boule unité (convexe, symétrique) en caractérise la géométrie.

**3. Formule mathématique**

$$
\Vert\lambda x\Vert=\lvert\lambda\rvert\,\Vert x\Vert,\qquad\Vert x+y\Vert\le\Vert x\Vert+\Vert y\Vert
$$

**4. Propriétés importantes**
En dimension finie, toutes les normes sont équivalentes ; toute norme est convexe et induit la distance $d(x,y)=\Vert x-y\Vert$.

**5. Exemple détaillé**
$x=(3,-4)$ : $\Vert x\Vert_1=7$, $\Vert x\Vert_2=5$, $\Vert x\Vert_\infty=4$.

**6. Application en Data Science**
Régularisation, écrêtage de gradient, normalisation d'*embeddings*.

**7. Notions à ne pas confondre**
Norme, semi-norme (séparation non requise), pseudo-norme $L_0$ (§4.7.1).

**8. Points essentiels à retenir**
Trois axiomes ; l'équivalence des normes n'empêche pas des comportements très différents en optimisation.

### 4.4.8 Distances euclidienne, de Manhattan et de Minkowski (*Euclidean, Manhattan, Minkowski distances*)

**1. Définition**
Une **distance** (métrique) vérifie positivité, séparation, symétrie et inégalité triangulaire. Celles-ci sont induites par les normes $L_p$.

**2. Intuition mathématique**
Euclidienne : à vol d'oiseau. Manhattan : trajet sur un quadrillage. Minkowski : famille paramétrée qui interpole, et au-delà.

**3. Formule mathématique**

$$
d_p(x,y)=\Big(\sum_{i=1}^n\lvert x_i-y_i\rvert^p\Big)^{1/p},\quad p\ge1
$$

$p=1$ : Manhattan ; $p=2$ : euclidienne ; $p\to\infty$ : Tchebychev $\max_i\lvert x_i-y_i\rvert$.

**4. Propriétés importantes**
- Invariance par translation ; seule $d_2$ (parmi les $d_p$) est invariante par toute rotation.
- Pour $p<1$, l'inégalité triangulaire est violée.
- $d_2\le d_1\le\sqrt n\,d_2$ ; sensibles aux unités.
- En grande dimension, sous des hypothèses typiques (coordonnées i.i.d.), les distances se concentrent : le contraste proche/lointain s'affaiblit.

**5. Exemple détaillé**
$x=(1,2)$, $y=(4,6)$, écarts $(3,4)$ : $d_1=7$, $d_2=5$, $d_3=91^{1/3}\approx4{,}498$, $d_\infty=4$.

**6. Application en Data Science**
$k$-NN, $k$-means (euclidienne au carré), $k$-médianes (Manhattan), DBSCAN. Standardiser les variables au préalable.

**7. Notions à ne pas confondre**
$d_2^2$ n'est **pas** une distance (triangle violé : points $0,1,2$ sur la droite, $4>1+1$). Voir aussi Mahalanobis (§4.7.7) et cosinus (§4.7.6).

**8. Points essentiels à retenir**
$d_p$ est une métrique pour $p\ge1$ seulement.

### 4.4.9 Orthogonalité et orthonormalité (*Orthogonality, orthonormality*)

**1. Définition**
$u\perp v$ si $\langle u,v\rangle=0$. Famille orthogonale : éléments deux à deux orthogonaux ; orthonormée : de plus tous de norme 1.

**2. Intuition mathématique**
Directions sans recouvrement : chaque coordonnée se calcule indépendamment.

**3. Formule mathématique**

$$
\langle q_i,q_j\rangle=\delta_{ij},\qquad v=\sum_i\langle v,q_i\rangle q_i,\qquad\Vert v\Vert^2=\sum_i\langle v,q_i\rangle^2
$$

(Les deux dernières égalités supposent $(q_i)$ base orthonormée ; la dernière est l'identité de Parseval.)

**4. Propriétés importantes**
Famille orthogonale sans vecteur nul : libre. Pythagore. Complément orthogonal : $E=F\oplus F^{\perp}$ (dimension finie).

**5. Exemple détaillé**
$q_1=(1,1)/\sqrt2$, $q_2=(1,-1)/\sqrt2$, $v=(3,1)$ : coefficients $2\sqrt2$ et $\sqrt2$ ; $8+2=10=\Vert v\Vert^2$.

**6. Application en Data Science**
Composantes principales, régression sur plan orthogonal (coefficients découplés), Fourier, ondelettes.

**7. Notions à ne pas confondre**
Orthogonalité et non-corrélation : $\mathrm{corr}=0$ équivaut à l'orthogonalité des vecteurs **centrés**. Ni l'une ni l'autre n'implique l'indépendance.

**8. Points essentiels à retenir**
Orthonormé = orthogonal + normé.

### 4.4.10 Procédé de Gram-Schmidt (*Gram-Schmidt process*)

**1. Définition**
Algorithme transformant une famille libre $(a_1,\ldots,a_k)$ en une famille orthonormée $(q_1,\ldots,q_k)$ telle que $\mathrm{Vect}(q_1..q_j)=\mathrm{Vect}(a_1..a_j)$ pour tout $j$.

**2. Intuition mathématique**
On retire de chaque nouveau vecteur ce qui est déjà expliqué par les précédents, puis on normalise.

**3. Formule mathématique**

$$
u_j=a_j-\sum_{i<j}\langle a_j,q_i\rangle q_i,\qquad q_j=\frac{u_j}{\Vert u_j\Vert}
$$

**4. Propriétés importantes**
Produit la factorisation QR. La version classique est numériquement instable ; la version **modifiée** (projections soustraites séquentiellement) est meilleure ; Householder est la référence. Coût $\approx2mk^2$.

**5. Exemple détaillé**
$a_1=(1,1,0)$, $a_2=(1,0,1)$. $q_1=(1,1,0)/\sqrt2$ ; $\langle a_2,q_1\rangle=1/\sqrt2$ ; $u_2=(1,0,1)-\tfrac12(1,1,0)=(\tfrac12,-\tfrac12,1)$, $\Vert u_2\Vert=\sqrt{3/2}$ ; $q_2=(1,-1,2)/\sqrt6$.

**6. Application en Data Science**
Orthogonalisation dans Arnoldi/Lanczos, régression séquentielle, décorrélation de représentations.

**7. Notions à ne pas confondre**
Normalisation seule (ne crée pas l'orthogonalité) ; blanchiment ACP (autre base orthogonalisante, indépendante de l'ordre des variables).

**8. Points essentiels à retenir**
Soustraire les projections, normaliser ; le résultat dépend de l'ordre.

### Comparatif : Noyau vs image

| Critère | Noyau $\ker A$ | Image $\mathrm{Im}A$ |
|---|---|---|
| Définition | $\{x:Ax=0\}$ | $\{Ax\}$ |
| Espace (pour $A\in\mathbb{R}^{m\times n}$) | départ $\mathbb{R}^n$ | arrivée $\mathbb{R}^m$ |
| Dimension | $n-\mathrm{rang}A$ | $\mathrm{rang}A$ |
| Caractérise | injectivité ($\ker=\{0\}$) | surjectivité ($\mathrm{Im}=\mathbb{R}^m$) |
| Calcul stable | vecteurs singuliers droits de $\sigma=0$ | vecteurs singuliers gauches de $\sigma>0$ |
| Sens en régression | coefficients indiscernables | prédictions atteignables |

### Comparatif : Projection orthogonale vs transformation linéaire

| Critère | Projection orthogonale | Transformation linéaire générale |
|---|---|---|
| Nature | cas particulier d'application linéaire de $E$ dans $E$ | $E\to F$ quelconque |
| Caractérisation | $P^2=P=P^{\top}$ | linéarité seule |
| Valeurs propres | 0 ou 1 | quelconques (si $E=F$) |
| Inversible | seulement si $P=I$ | possible |
| Norme | $\Vert Px\Vert\le\Vert x\Vert$ | peut dilater |
| Répétition | $P(Px)=Px$ | $A^2x\ne Ax$ en général |

## 4.5. Valeurs propres et vecteurs propres

### 4.5.1 Valeurs propres et vecteurs propres (*Eigenvalues, eigenvectors*)

**1. Définition**
Pour $A$ carrée $n\times n$, $\lambda$ est une valeur propre s'il existe $\mathbf{v}\ne0$ (vecteur propre) tel que $A\mathbf{v}=\lambda\mathbf{v}$. L'**espace propre** est $E_\lambda=\ker(A-\lambda I)$ ; le **spectre** est l'ensemble des valeurs propres ; le rayon spectral est $\rho(A)=\max\lvert\lambda_i\rvert$.

**2. Intuition mathématique**
Directions invariantes : sur elles, $A$ se réduit à une multiplication par $\lambda$ (étirement, contraction, inversion si $\lambda<0$). Des valeurs complexes traduisent une rotation.

**3. Formule mathématique**

$$
A\mathbf{v}=\lambda\mathbf{v},\quad\mathbf{v}\ne0\qquad;\qquad R_A(\mathbf{x})=\frac{\mathbf{x}^{\top}A\mathbf{x}}{\mathbf{x}^{\top}\mathbf{x}}\in[\lambda_{\min},\lambda_{\max}]
$$

L'encadrement du **quotient de Rayleigh** vaut pour $A$ symétrique.

**4. Propriétés importantes**
- $\mathrm{tr}A=\sum\lambda_i$, $\det A=\prod\lambda_i$.
- $A^k$ a pour valeurs propres $\lambda^k$ ; $A+cI$ : $\lambda+c$ ; $A^{-1}$ : $1/\lambda$.
- Des vecteurs propres associés à des valeurs distinctes sont libres.
- $A^k\to0\iff\rho(A)<1$.

**5. Exemple détaillé**
$A=\begin{pmatrix}4&1\\2&3\end{pmatrix}$ : $A(1,1)^{\top}=(5,5)^{\top}$, donc $\lambda=5$ ; $A(1,-2)^{\top}=(2,-4)^{\top}$, donc $\lambda=2$. Trace $7=5+2$, déterminant $10=5\cdot2$.
Méthode de la puissance depuis $(1,0)$ : $(4,2)$, puis $(18,14)$, puis $(86,78)$ : la direction tend vers $(1,1)$.

**6. Application en Data Science**
ACP, PageRank (vecteur propre de valeur 1), clustering spectral (laplacien), courbure de la hessienne, stabilité des réseaux récurrents et chaînes de Markov.

**7. Notions à ne pas confondre**
Valeurs propres et valeurs **singulières** ($\sigma_i=\sqrt{\lambda_i(A^{\top}A)}$) : égales pour les matrices symétriques semi-définies positives ; pour une symétrique, $\sigma_i=\lvert\lambda_i\rvert$.

**8. Points essentiels à retenir**
Un vecteur propre est défini à un facteur non nul près (signe arbitraire en ACP). Les grandes matrices se traitent par méthodes itératives (puissance, Lanczos).

### 4.5.2 Polynôme et équation caractéristiques (*Characteristic polynomial and equation*)

**1. Définition**
$\chi_A(\lambda)=\det(\lambda I-A)$ ; l'équation caractéristique est $\chi_A(\lambda)=0$.

**2. Intuition mathématique**
$\lambda$ est propre exactement quand $A-\lambda I$ écrase une direction, donc a un déterminant nul.

**3. Formule mathématique**

$$
\chi_A(\lambda)=\lambda^n-\mathrm{tr}(A)\lambda^{n-1}+\cdots+(-1)^n\det A
$$

Pour $n=2$ : $\lambda^2-\mathrm{tr}(A)\lambda+\det A$.

**4. Propriétés importantes**
$n$ racines dans $\mathbb{C}$ avec multiplicité ; invariant par similitude ; Cayley-Hamilton : $\chi_A(A)=0$.

**5. Exemple détaillé**
Pour la matrice de §4.5.1 : $\lambda^2-7\lambda+10=0$, $\Delta=9$, $\lambda\in\{5,2\}$. Pour $\lambda=5$ : $(A-5I)v=0$ donne $-v_1+v_2=0$, $v=(1,1)$.

**6. Application en Data Science**
Stationnarité des modèles AR (racines d'un polynôme caractéristique, §3.5) ; calcul manuel en petite dimension.

**7. Notions à ne pas confondre**
Polynôme **minimal** (plus petit annulateur) ; fonction caractéristique d'une loi (probabilités).

**8. Points essentiels à retenir**
On ne calcule pas numériquement les valeurs propres par les racines de $\chi_A$ (très instable) : on utilise l'algorithme QR.

### 4.5.3 Multiplicités algébrique et géométrique (*Algebraic and geometric multiplicity*)

**1. Définition**
Multiplicité algébrique $m_a(\lambda)$ : ordre de la racine dans $\chi_A$. Multiplicité géométrique $m_g(\lambda)=\dim\ker(A-\lambda I)$.

**2. Intuition mathématique**
Combien de fois $\lambda$ apparaît, contre combien de directions propres indépendantes elle possède.

**3. Formule mathématique**

$$
1\le m_g(\lambda)\le m_a(\lambda),\qquad\sum_\lambda m_a(\lambda)=n\ \ (\text{sur }\mathbb{C})
$$

**4. Propriétés importantes**
$A$ est diagonalisable sur $\mathbb{C}$ si et seulement si $m_g=m_a$ pour tout $\lambda$. Une matrice **défective** admet une forme de Jordan. Pour une symétrique réelle, $m_g=m_a$.

**5. Exemple détaillé**
$J=\begin{pmatrix}2&1\\0&2\end{pmatrix}$ : $\chi=(\lambda-2)^2$, $m_a=2$ ; $\ker(J-2I)=\mathrm{Vect}(e_1)$, $m_g=1$ : non diagonalisable. $2I_2$ a $m_a=m_g=2$.

**6. Application en Data Science**
La multiplicité de la valeur 0 du laplacien d'un graphe égale son nombre de composantes connexes. En ACP, des $\lambda$ égales rendent les axes correspondants indéterminés (seul le sous-espace est défini).

**7. Notions à ne pas confondre**
Valeur propre répétée et matrice non diagonalisable : la répétition seule n'empêche rien.

**8. Points essentiels à retenir**
$m_g\le m_a$ ; égalité partout $\iff$ diagonalisable.

### 4.5.4 Diagonalisation et matrices diagonalisables (*Diagonalization*)

**1. Définition**
$A$ est diagonalisable s'il existe $P$ inversible et $D$ diagonale telles que $A=PDP^{-1}$.

**2. Intuition mathématique**
Dans la base des vecteurs propres, la transformation n'est qu'une dilatation axe par axe.

**3. Formule mathématique**

$$
A=PDP^{-1},\qquad A^k=PD^kP^{-1},\qquad e^{A}=Pe^{D}P^{-1}
$$

Colonnes de $P$ : vecteurs propres ; diagonale de $D$ : valeurs propres, dans le même ordre.

**4. Propriétés importantes**
Condition nécessaire et suffisante : une base de vecteurs propres existe. Suffisantes : $n$ valeurs distinctes, ou $A$ symétrique. Dépend du corps (une rotation de $90^\circ$ l'est sur $\mathbb{C}$, pas sur $\mathbb{R}$).

**5. Exemple détaillé**
$P=\begin{pmatrix}1&1\\1&-2\end{pmatrix}$, $D=\mathrm{diag}(5,2)$, $P^{-1}=\tfrac13\begin{pmatrix}2&1\\1&-1\end{pmatrix}$. Alors $A^3=P\,\mathrm{diag}(125,8)\,P^{-1}=\begin{pmatrix}86&39\\78&47\end{pmatrix}$.

**6. Application en Data Science**
Puissances de matrices de transition, analyse de la convergence du gradient (modes découplés), systèmes linéaires dynamiques (*state space models*).

**7. Notions à ne pas confondre**
Diagonalisable $\ne$ inversible : $\mathrm{diag}(1,0)$ est diagonalisable non inversible ; $J$ (§4.5.3) est inversible non diagonalisable.

**8. Points essentiels à retenir**
Toutes les matrices ne sont pas diagonalisables ; toutes ont une SVD.

### 4.5.5 Décomposition spectrale (*Spectral decomposition*)

**1. Définition**
Théorème spectral : toute matrice réelle symétrique s'écrit $A=Q\Lambda Q^{\top}$ avec $Q$ orthogonale et $\Lambda$ diagonale réelle. (Sur $\mathbb{C}$ : matrices normales, $U\Lambda U^{H}$.)

**2. Intuition mathématique**
$A$ est une somme pondérée de projecteurs sur des directions orthogonales.

**3. Formule mathématique**

$$
A=\sum_{i=1}^n\lambda_i\,\mathbf{q}_i\mathbf{q}_i^{\top}
$$

**4. Propriétés importantes**
$f(A)=Q\,f(\Lambda)\,Q^{\top}$ (racine carrée, inverse, exponentielle) si $f$ est définie sur le spectre. Courant-Fischer / Rayleigh : $\lambda_{\max}=\max_{\Vert x\Vert=1}x^{\top}Ax$, atteint en $q_1$.

**5. Exemple détaillé**
$\begin{pmatrix}2&1\\1&2\end{pmatrix}=3\cdot\tfrac12\begin{pmatrix}1&1\\1&1\end{pmatrix}+1\cdot\tfrac12\begin{pmatrix}1&-1\\-1&1\end{pmatrix}$.
Racine carrée : $\tfrac12\begin{pmatrix}\sqrt3+1&\sqrt3-1\\\sqrt3-1&\sqrt3+1\end{pmatrix}$.

**6. Application en Data Science**
ACP (diagonalisation de la covariance), blanchiment $\Sigma^{-1/2}$, théorème de Mercer pour les noyaux, filtres spectraux sur graphes.

**7. Notions à ne pas confondre**
Diagonalisation générale ($P$ quelconque inversible) ; SVD (toute matrice, deux bases).

**8. Points essentiels à retenir**
Symétrique ⇒ base orthonormée de vecteurs propres.

### 4.5.6 Matrices définies et semi-définies positives (*Positive definite / semi-definite matrices*)

**1. Définition**
$A$ symétrique est **semi-définie positive** (SDP, $A\succeq0$) si $x^{\top}Ax\ge0$ pour tout $x$ ; **définie positive** ($A\succ0$) si $x^{\top}Ax>0$ pour tout $x\ne0$.

**2. Intuition mathématique**
La forme quadratique est un « bol » (strict pour définie positive, avec des directions plates pour SDP).

**3. Formule mathématique**

$$
A\succ0\iff\lambda_i>0\ \forall i\iff A=LL^{\top}\ (L_{ii}>0),\qquad A\succeq0\iff\lambda_i\ge0\iff A=B^{\top}B
$$

**4. Propriétés importantes**
- Sylvester : $A\succ0\iff$ tous les mineurs principaux **dominants** sont $>0$. Pour SDP, il faut tous les mineurs principaux $\ge0$.
- Somme de SDP est SDP ; $A\succeq0,\ \lambda>0\Rightarrow A+\lambda I\succ0$.
- Fonction $C^2$ sur un ouvert convexe : convexe $\iff$ hessienne SDP partout.

**5. Exemple détaillé**
$\begin{pmatrix}2&1\\1&2\end{pmatrix}$ : mineurs $2>0$, $3>0$ : définie positive. $\begin{pmatrix}1&2\\2&1\end{pmatrix}$ : $x=(1,-1)$ donne $-2<0$ : indéfinie (valeurs 3 et $-1$), malgré des coefficients tous positifs.

**6. Application en Data Science**
Covariances (SDP), matrices de Gram et noyaux valides, convexité des pertes, *ridge*, détection de points selles.

**7. Notions à ne pas confondre**
Matrice à coefficients positifs et matrice définie positive.

**8. Points essentiels à retenir**
Test pratique de définie positivité : la factorisation de Cholesky réussit.

### Comparatif : Valeur propre vs vecteur propre

| Critère | Valeur propre $\lambda$ | Vecteur propre $\mathbf{v}$ |
|---|---|---|
| Nature | scalaire (éventuellement complexe) | vecteur non nul |
| Signification | facteur d'échelle | direction invariante |
| Calcul | $\det(A-\lambda I)=0$ | $\ker(A-\lambda I)$ |
| Unicité | spectre unique | défini à un facteur près (ou tout un sous-espace) |
| En ACP | variance expliquée par l'axe | direction de l'axe (*loadings*) |

## 4.6. Décompositions matricielles

### 4.6.1 Décomposition LU (*LU decomposition*)

**1. Définition**
$PA=LU$ : $P$ permutation, $L$ triangulaire inférieure à diagonale unité, $U$ triangulaire supérieure.

**2. Intuition mathématique**
Gauss mémorisé : $L$ stocke les multiplicateurs, $U$ la forme échelonnée.

**3. Formule mathématique**

$$
PA=LU\ \Rightarrow\ L\mathbf{y}=P\mathbf{b},\quad U\mathbf{x}=\mathbf{y}
$$

**4. Propriétés importantes**
Existe (avec pivotage) pour toute matrice carrée. Sans $P$, une matrice inversible admet une LU si tous ses mineurs principaux dominants sont non nuls. Coût $\approx\tfrac23n^3$, puis $2n^2$ par second membre. $\det A=\det P^{-1}\prod U_{ii}$.

**5. Exemple détaillé**
Matrice de §4.3.2 :

$$
\begin{pmatrix}2&1&1\\4&-6&0\\-2&7&2\end{pmatrix}=\begin{pmatrix}1&0&0\\2&1&0\\-1&-1&1\end{pmatrix}\begin{pmatrix}2&1&1\\0&-8&-2\\0&0&1\end{pmatrix}
$$

Pour $b=(5,-2,9)$ : $y=(5,-12,2)$, $x=(1,1,2)$. $\det=2\cdot(-8)\cdot1=-16$.

**6. Application en Data Science**
Solveur général carré (`solve`), déterminants, préconditionneurs (ILU).

**7. Notions à ne pas confondre**
Cholesky (cas symétrique défini positif) ; LU n'est pas adaptée aux moindres carrés rectangulaires.

**8. Points essentiels à retenir**
Factoriser une fois, résoudre plusieurs fois.

### 4.6.2 Décomposition QR (*QR decomposition*)

**1. Définition**
$A=QR$, $A\in\mathbb{R}^{m\times n}$ ($m\ge n$), $Q\in\mathbb{R}^{m\times n}$ à colonnes orthonormées, $R\in\mathbb{R}^{n\times n}$ triangulaire supérieure (QR « réduite »).

**2. Intuition mathématique**
$Q$ : base orthonormée de l'image ; $R$ : coordonnées des colonnes de $A$ dans cette base.

**3. Formule mathématique**

$$
A=QR,\qquad\hat{\mathbf{x}}_{LS}=R^{-1}Q^{\top}\mathbf{b}\quad(\mathrm{rang}A=n)
$$

**4. Propriétés importantes**
Existe toujours ; unique si plein rang et $R_{ii}>0$. Calcul par Householder, Givens ou Gram-Schmidt. $\kappa_2(R)=\kappa_2(A)$ : pas de mise au carré du conditionnement.

**5. Exemple détaillé**
Avec §4.4.10 :

$$
\begin{pmatrix}1&1\\1&0\\0&1\end{pmatrix}=\begin{pmatrix}1/\sqrt2&1/\sqrt6\\1/\sqrt2&-1/\sqrt6\\0&2/\sqrt6\end{pmatrix}\begin{pmatrix}\sqrt2&1/\sqrt2\\0&\sqrt{3/2}\end{pmatrix}
$$

**6. Application en Data Science**
Moindres carrés stables, algorithme QR pour les valeurs propres, SVD randomisée.

**7. Notions à ne pas confondre**
Décomposition QR et **algorithme** QR (itération $A_{k+1}=R_kQ_k$).

**8. Points essentiels à retenir**
Méthode de référence pour les moindres carrés bien posés.

### 4.6.3 Décomposition de Cholesky (*Cholesky decomposition*)

**1. Définition**
Pour $A$ symétrique définie positive : $A=LL^{\top}$, $L$ triangulaire inférieure à diagonale strictement positive, unique.

**2. Intuition mathématique**
Une « racine carrée » triangulaire.

**3. Formule mathématique**

$$
L_{jj}=\sqrt{A_{jj}-\sum_{k<j}L_{jk}^2},\qquad L_{ij}=\frac{1}{L_{jj}}\Big(A_{ij}-\sum_{k<j}L_{ik}L_{jk}\Big),\ i>j
$$

**4. Propriétés importantes**
Coût $\approx\tfrac13n^3$ (moitié de LU) ; stable sans pivotage ; $\log\det A=2\sum\log L_{ii}$.

**5. Exemple détaillé**

$$
\begin{pmatrix}4&12&-16\\12&37&-43\\-16&-43&98\end{pmatrix}=LL^{\top},\quad L=\begin{pmatrix}2&0&0\\6&1&0\\-8&5&3\end{pmatrix}
$$

$L_{11}=2$, $L_{21}=12/2=6$, $L_{31}=-8$, $L_{22}=\sqrt{37-36}=1$, $L_{32}=(-43+48)/1=5$, $L_{33}=\sqrt{98-64-25}=3$ ; $\det=36$.

**6. Application en Data Science**
Simuler $\mathcal{N}(\mu,\Sigma)$ par $x=\mu+Lz$ avec $z\sim\mathcal{N}(0,I)$ ; processus gaussiens ; reparamétrisation ; Mahalanobis via $Ly=x-\mu$, $d=\Vert y\Vert_2$.

**7. Notions à ne pas confondre**
Racine matricielle symétrique $A^{1/2}$ (§4.5.5) : autre facteur, non triangulaire.

**8. Points essentiels à retenir**
Réservée aux SPD ; en pratique on ajoute un *jitter* $\varepsilon I$ aux covariances presque singulières (modification du problème, à signaler).

### 4.6.4 Décomposition en valeurs singulières (*Singular Value Decomposition, SVD*)

**1. Définition**
Toute $A\in\mathbb{R}^{m\times n}$ s'écrit $A=U\Sigma V^{\top}$, $U\in\mathbb{R}^{m\times m}$ et $V\in\mathbb{R}^{n\times n}$ orthogonales, $\Sigma\in\mathbb{R}^{m\times n}$ diagonale avec $\sigma_1\ge\sigma_2\ge\cdots\ge0$.

**2. Intuition mathématique**
Toute application linéaire = rotation/réflexion ($V^{\top}$), étirement selon les axes ($\Sigma$), rotation/réflexion ($U$). La sphère unité devient un ellipsoïde (éventuellement aplati) de demi-axes $\sigma_i$.

**3. Formule mathématique**

$$
A=\sum_{i=1}^{r}\sigma_i\mathbf{u}_i\mathbf{v}_i^{\top},\qquad A\mathbf{v}_i=\sigma_i\mathbf{u}_i,\qquad A^{\top}\mathbf{u}_i=\sigma_i\mathbf{v}_i
$$

$r=\mathrm{rang}A$ ; $\mathbf{v}_i$ vecteurs propres de $A^{\top}A$, $\mathbf{u}_i$ de $AA^{\top}$, $\sigma_i^2$ valeurs propres communes non nulles.

**4. Propriétés importantes**
- Existe toujours ; les $\sigma_i$ sont uniques, pas les vecteurs (signes, valeurs multiples).
- $\Vert A\Vert_2=\sigma_1$, $\Vert A\Vert_F^2=\sum\sigma_i^2$, norme nucléaire $\Vert A\Vert_*=\sum\sigma_i$.
- Fournit bases des quatre sous-espaces fondamentaux, rang numérique, pseudo-inverse.
- Coût $O(mn\min(m,n))$ ; SVD tronquée/randomisée pour les grandes tailles.

**5. Exemple détaillé**
$A=\begin{pmatrix}3&0\\4&5\end{pmatrix}$. $A^{\top}A=\begin{pmatrix}25&20\\20&25\end{pmatrix}$, valeurs propres $45$ et $5$ : $\sigma_1=\sqrt{45}\approx6{,}708$, $\sigma_2=\sqrt5\approx2{,}236$. $v_1=(1,1)/\sqrt2$, $v_2=(1,-1)/\sqrt2$ ; $u_i=Av_i/\sigma_i$ : $u_1=(1,3)/\sqrt{10}$, $u_2=(3,-1)/\sqrt{10}$. Contrôle : $\sigma_1\sigma_2=15=\lvert\det A\rvert$.

**6. Application en Data Science**
ACP, LSA/LSI, recommandation, compression, débruitage, *ridge* (facteurs de rétrécissement $\sigma_i^2/(\sigma_i^2+\lambda)$), normalisation spectrale des GAN.

**7. Notions à ne pas confondre**
Décomposition spectrale (carrée ; une seule base) ; « SVD » des systèmes de recommandation (FunkSVD), qui est une factorisation régularisée sur les seules notes observées, pas une SVD.

**8. Points essentiels à retenir**
La factorisation la plus universelle et la plus informative.

### 4.6.5 Décomposition spectrale (rappel)

**1. Définition**
$A=Q\Lambda Q^{\top}$ pour $A$ symétrique : fiche complète en §4.5.5.

**2. Intuition mathématique**
Angle nouveau : c'est le cas particulier de la SVD pour les matrices SDP.

**3. Formule mathématique**

$$
A\succeq0:\ U=V=Q,\ \Sigma=\Lambda\ ;\qquad A \text{ symétrique} :\ \sigma_i=\lvert\lambda_i\rvert
$$

**4. Propriétés importantes**
Si $\lambda_i<0$, le signe est absorbé dans $u_i=-v_i$.

**5. Exemple détaillé**
$\mathrm{diag}(2,-3)$ : valeurs propres $\{2,-3\}$, valeurs singulières $\{3,2\}$.

**6. Application en Data Science**
Choisir `eigh` (symétrique : réel, stable) et non `eig` pour une covariance.

**7. Notions à ne pas confondre**
LU, QR, Cholesky : elles ne révèlent pas le spectre.

**8. Points essentiels à retenir**
Spectrale et SVD coïncident pour les matrices SDP.

### 4.6.6 Lien entre SVD et PCA (*SVD-PCA connection*)

**1. Définition**
L'ACP d'une matrice **centrée** $X_c\in\mathbb{R}^{n\times p}$ s'obtient par sa SVD. Cadre statistique (choix des composantes, interprétation) : §3.5.

**2. Intuition mathématique**
Les vecteurs singuliers droits sont les directions de variance maximale.

**3. Formule mathématique**

$$
X_c=U\Sigma V^{\top}\ \Rightarrow\ S=\frac{X_c^{\top}X_c}{n-1}=V\frac{\Sigma^{\top}\Sigma}{n-1}V^{\top},\qquad\lambda_i=\frac{\sigma_i^2}{n-1},\qquad T=X_cV=U\Sigma
$$

$V$ : axes principaux ; $T$ : scores ; $\lambda_i$ : variances des composantes.

**4. Propriétés importantes**
$v_1=\arg\max_{\Vert v\Vert=1}\Vert X_cv\Vert^2$. Passer par la SVD évite de former $X_c^{\top}X_c$ (conditionnement au carré). Sans centrage, la première composante peut ne refléter que la moyenne.

**5. Exemple détaillé**
Lignes (déjà centrées) : $(2,1),(-2,-1),(1,2),(-1,-2)$. $X_c^{\top}X_c=\begin{pmatrix}10&8\\8&10\end{pmatrix}$, valeurs propres $18$ et $2$ : $\sigma=(\sqrt{18},\sqrt2)$, $\lambda=(6,\,2/3)$, part de variance du premier axe $18/20=90\,\%$. $v_1=(1,1)/\sqrt2$, scores $(3,-3,3,-3)/\sqrt2$.

**6. Application en Data Science**
`PCA` de scikit-learn repose sur la SVD (ou, selon le solveur, sur la covariance) ; `TruncatedSVD` ne centre pas, adapté aux matrices creuses.

**7. Notions à ne pas confondre**
ACP sur covariance vs sur corrélation (variables standardisées) ; ACP vs analyse factorielle (§3.5).

**8. Points essentiels à retenir**
Centrer ; $V$ = axes, $\sigma^2/(n-1)$ = variances.

### 4.6.7 Approximation de rang faible (*Low-rank approximation*)

**1. Définition**
Trouver $B$ de rang $\le k$ le plus proche de $A$.

**2. Intuition mathématique**
Garder les $k$ « modes » les plus énergétiques.

**3. Formule mathématique**
Théorème d'Eckart-Young-Mirsky : $A_k=\sum_{i\le k}\sigma_i u_iv_i^{\top}$ est optimale, avec

$$
\Vert A-A_k\Vert_2=\sigma_{k+1},\qquad\Vert A-A_k\Vert_F=\sqrt{\sum_{i>k}\sigma_i^2}
$$

**4. Propriétés importantes**
Optimale pour toute norme unitairement invariante ; unique si $\sigma_k>\sigma_{k+1}$. Stockage $k(m+n+1)$ au lieu de $mn$.

**5. Exemple détaillé**
Matrice de §4.6.4, $k=1$ : $A_1=\sigma_1u_1v_1^{\top}=\begin{pmatrix}1{,}5&1{,}5\\4{,}5&4{,}5\end{pmatrix}$. $A-A_1=\begin{pmatrix}1{,}5&-1{,}5\\-0{,}5&0{,}5\end{pmatrix}$, norme de Frobenius $\sqrt5=\sigma_2$. Énergie conservée $45/50=90\,\%$.

**6. Application en Data Science**
Compression d'images et de poids, LoRA ($W+BA$, rang faible), complétion de matrices (relaxation par norme nucléaire), approximation de Nyström.

**7. Notions à ne pas confondre**
Avec données manquantes ou contraintes (NMF), la SVD tronquée n'est plus la solution ; le problème est alors non convexe.

**8. Points essentiels à retenir**
SVD tronquée = meilleure approximation de rang $k$.

### Comparatif : Diagonalisation vs décomposition SVD

| Critère | Diagonalisation $PDP^{-1}$ | SVD $U\Sigma V^{\top}$ |
|---|---|---|
| Matrices | carrées diagonalisables | toutes |
| Bases | une, pas forcément orthogonale | deux, orthonormées |
| Diagonale | $\lambda_i$, réelles ou complexes | $\sigma_i\ge0$ |
| Puissances $A^k$ | $PD^kP^{-1}$ | pas de formule simple |
| Stabilité numérique | mauvaise si $P$ mal conditionnée | excellente |
| Usage | dynamique itérative, Markov | ACP, compression, moindres carrés |
| Coïncidence | $A$ symétrique SDP | idem |

## 4.7. Normes et distances

### 4.7.1 Norme $L_0$ (*L0 "norm"*)

**1. Définition**
$\Vert x\Vert_0=\#\{i:x_i\ne0\}$. **Ce n'est pas une norme** : l'homogénéité est violée ($\Vert 2x\Vert_0=\Vert x\Vert_0\ne2\Vert x\Vert_0$ si $x\ne0$). On parle de pseudo-norme par abus de langage.

**2. Intuition mathématique**
Compte les composantes actives : mesure directe de la parcimonie.

**3. Formule mathématique**

$$
\Vert x\Vert_0=\sum_{i=1}^n\mathbf{1}_{\{x_i\ne0\}}=\lim_{p\to0^+}\sum_i\lvert x_i\rvert^p
$$

La limite porte sur $\Vert x\Vert_p^p$, non sur $\Vert x\Vert_p$.

**4. Propriétés importantes**
Sous-additive, non convexe, discontinue ; la minimisation sous contrainte linéaire est NP-difficile en général.

**5. Exemple détaillé**
$x=(3,0,-4,0)$ : $\Vert x\Vert_0=2=\Vert 10x\Vert_0$.

**6. Application en Data Science**
Sélection de sous-ensembles (AIC/BIC pénalisent le nombre de paramètres), *pruning* ; $L_1$ en est la relaxation convexe (la plus serrée sur la boule $\Vert x\Vert_\infty\le1$).

**7. Notions à ne pas confondre**
Distance de Hamming $=\Vert x-y\Vert_0$, qui, elle, est bien une métrique.

**8. Points essentiels à retenir**
$L_0$ n'est pas une norme.

### 4.7.2 Normes $L_1$ et $L_2$ (*L1 and L2 norms*)

**1. Définition**
$\Vert x\Vert_1=\sum\lvert x_i\rvert$ ; $\Vert x\Vert_2=\sqrt{\sum x_i^2}$.

**2. Intuition mathématique**
Boule $L_1$ : un losange (polytope à sommets sur les axes) ; boule $L_2$ : une sphère. Les sommets favorisent des solutions à composantes exactement nulles.

**3. Formule mathématique**

$$
\Vert x\Vert_2\le\Vert x\Vert_1\le\sqrt n\,\Vert x\Vert_2,\qquad\nabla\Vert x\Vert_2^2=2x,\qquad\partial\lvert x_i\rvert=\begin{cases}\{\mathrm{sgn}(x_i)\}&x_i\ne0\\ [-1,1]&x_i=0\end{cases}
$$

**4. Propriétés importantes**
Les deux sont des normes convexes. $L_2$ dérive d'un produit scalaire et est invariante par rotation ; $L_1$ non. $L_1$ n'est pas différentiable aux points à composante nulle. Norme duale de $L_1$ : $L_\infty$ ; $L_2$ est autoduale.

**5. Exemple détaillé**
$x=(3,0,-4,0)$ : $\Vert x\Vert_1=7$, $\Vert x\Vert_2=\sqrt{25}=5$.
Opérateurs proximaux avec $\lambda=1$, $z=(3,\,0{,}5)$ : $L_1$ (seuillage doux, pénalité $\lambda\Vert x\Vert_1$) donne $(2,0)$ ; pénalité $\tfrac\lambda2\Vert x\Vert_2^2$ donne $z/(1+\lambda)=(1{,}5;\,0{,}25)$.

**6. Application en Data Science**
Lasso ($L_1$), *ridge* et *weight decay* ($L_2^2$), *elastic net*, pertes MAE/MSE, écrêtage de gradient par norme $L_2$.

**7. Notions à ne pas confondre**
$\Vert x\Vert_2$ et $\Vert x\Vert_2^2$ (la pénalité *ridge* est au carré). Perte $L_1$ (sur les résidus : robustesse) et régularisation $L_1$ (sur les poids : parcimonie).

**8. Points essentiels à retenir**
$L_1$ sélectionne, $L_2$ rétrécit.

### 4.7.3 Norme $L_p$ (*Lp norm*)

**1. Définition**
Pour $p\ge1$, $\Vert x\Vert_p=(\sum\lvert x_i\rvert^p)^{1/p}$ ; $\Vert x\Vert_\infty=\max\lvert x_i\rvert$.

**2. Intuition mathématique**
Plus $p$ croît, plus les grandes composantes dominent.

**3. Formule mathématique**
Inégalité de Hölder :

$$
\lvert x^{\top}y\rvert\le\Vert x\Vert_p\Vert y\Vert_q,\qquad\frac1p+\frac1q=1
$$

**4. Propriétés importantes**
$\Vert x\Vert_p$ décroît avec $p$ ; inégalité de Minkowski = inégalité triangulaire. Pour $0<p<1$ : **quasi-norme** (triangle violé).

**5. Exemple détaillé**
$x=(3,0,-4,0)$ : $\Vert x\Vert_3=91^{1/3}\approx4{,}498$, $\Vert x\Vert_\infty=4$. Pour $p=0{,}5$, $\Vert(1,1)\Vert_{0{,}5}=4>\Vert(1,0)\Vert+\Vert(0,1)\Vert=2$.

**6. Application en Data Science**
Perturbations adversariales bornées en $L_\infty$, *max-norm*, pertes et distances paramétrables.

**7. Notions à ne pas confondre**
Normes $\ell_p$ de vecteurs, normes $L^p$ de fonctions, normes matricielles **induites** $\Vert A\Vert_p=\max_{\Vert x\Vert_p=1}\Vert Ax\Vert_p$.

**8. Points essentiels à retenir**
Norme seulement si $p\ge1$.

### 4.7.4 Norme de Frobenius (*Frobenius norm*)

**1. Définition**
$\Vert A\Vert_F=\sqrt{\sum_{ij}a_{ij}^2}$.

**2. Intuition mathématique**
Norme euclidienne de la matrice « aplatie » ; énergie totale.

**3. Formule mathématique**

$$
\Vert A\Vert_F^2=\mathrm{tr}(A^{\top}A)=\sum_i\sigma_i^2
$$

**4. Propriétés importantes**
Invariante par transformations orthogonales ; sous-multiplicative ; $\Vert A\Vert_2\le\Vert A\Vert_F\le\sqrt r\,\Vert A\Vert_2$ ($r$ : rang). Ce n'est pas une norme induite ($\Vert I_n\Vert_F=\sqrt n$).

**5. Exemple détaillé**
$A=\begin{pmatrix}1&2\\3&4\end{pmatrix}$ : $\Vert A\Vert_F=\sqrt{30}\approx5{,}477$ ; norme spectrale $\sigma_1\approx5{,}465$ ; nucléaire $\approx5{,}831$.

**6. Application en Data Science**
Objectif de factorisation $\Vert R-UV^{\top}\Vert_F^2$, *weight decay* sur les matrices de poids, erreur de reconstruction ACP.

**7. Notions à ne pas confondre**
Norme spectrale ($\sigma_1$), nucléaire ($\sum\sigma_i$), Frobenius ($\sqrt{\sum\sigma_i^2}$). En NumPy, `norm(A)` = Frobenius, `norm(A,2)` = spectrale.

**8. Points essentiels à retenir**
L'équivalent matriciel de $L_2$.

### 4.7.5 Distance euclidienne (rappel) (*Euclidean distance*)

**1. Définition**
$d_2(x,y)=\Vert x-y\Vert_2$ : fiche complète en §4.4.8.

**2. Intuition mathématique**
Angle nouveau : son lien avec le produit scalaire.

**3. Formule mathématique**

$$
\Vert x-y\Vert^2=\Vert x\Vert^2+\Vert y\Vert^2-2x^{\top}y\ ;\qquad\Vert x\Vert=\Vert y\Vert=1\Rightarrow\Vert x-y\Vert^2=2(1-\cos\theta)
$$

**4. Propriétés importantes**
Sur des vecteurs normés, classement par distance euclidienne et par cosinus coïncident (ordres inversés : distance croissante = similarité décroissante).

**5. Exemple détaillé**
$x=(1,0)$, $y=(0,1)$ : $d_2=\sqrt2$, $2(1-0)=2=d_2^2$.

**6. Application en Data Science**
Calcul vectorisé des distances par matrice de Gram ; recherche de voisins sur *embeddings* normalisés.

**7. Notions à ne pas confondre**
Distance et distance au carré (§4.4.8).

**8. Points essentiels à retenir**
Sensible à l'échelle ; standardiser.

### 4.7.6 Distance cosinus (*Cosine distance*)

**1. Définition**
Similarité cosinus $s=\cos\theta$ ; « distance » cosinus $d_c=1-s$, pour $x,y\ne0$. **Ce n'est pas une métrique.**

**2. Intuition mathématique**
Compare les directions en ignorant les longueurs.

**3. Formule mathématique**

$$
d_c(x,y)=1-\frac{x^{\top}y}{\Vert x\Vert_2\,\Vert y\Vert_2}\in[0,2]
$$

Pour des vecteurs à coefficients positifs (TF-IDF) : $d_c\in[0,1]$.

**4. Propriétés importantes**
- Symétrique, positive, invariante par homothétie positive.
- **Séparation violée** : $d_c(x,2x)=0$ avec $x\ne2x$.
- **Inégalité triangulaire violée**, même sur la sphère unité.
- La distance angulaire $\theta/\pi$ est une métrique sur la sphère unité (sur les directions).

**5. Exemple détaillé**
$x=(1,2,2)$, $y=(2,1,2)$ : $s=8/9\approx0{,}889$, $d_c=1/9\approx0{,}111$.
Contre-exemple : $a=(1,0)$, $b=(1,1)$, $c=(0,1)$ : $d_c(a,c)=1>d_c(a,b)+d_c(b,c)=2(1-1/\sqrt2)\approx0{,}586$.

**6. Application en Data Science**
Recherche documentaire, RAG, *embeddings*, apprentissage contrastif.

**7. Notions à ne pas confondre**
Corrélation de Pearson = cosinus des vecteurs **centrés**.

**8. Points essentiels à retenir**
Dissimilarité utile mais non métrique : prudence avec les structures d'indexation fondées sur le triangle.

### 4.7.7 Distance de Mahalanobis (*Mahalanobis distance*)

**1. Définition**
Pour $\Sigma\succ0$ : $d_M(x,y)=\sqrt{(x-y)^{\top}\Sigma^{-1}(x-y)}$.

**2. Intuition mathématique**
Distance euclidienne après blanchiment : chaque direction est mesurée en écarts-types, corrélations comprises.

**3. Formule mathématique**

$$
d_M(x,y)=\Vert L^{-1}(x-y)\Vert_2,\qquad\Sigma=LL^{\top}
$$

**4. Propriétés importantes**
Métrique ; invariante par transformation affine inversible (si $\Sigma$ est transformée en conséquence) ; $\Sigma=I$ redonne $d_2$. Si $X\sim\mathcal{N}(\mu,\Sigma)$ avec paramètres **connus**, $d_M^2(X,\mu)\sim\chi^2_p$ exactement (approximativement avec paramètres estimés).

**5. Exemple détaillé**
$\Sigma=\begin{pmatrix}1&0{,}8\\0{,}8&1\end{pmatrix}$, $\mu=0$, $\Sigma^{-1}=\frac{1}{0{,}36}\begin{pmatrix}1&-0{,}8\\-0{,}8&1\end{pmatrix}$. $x=(1,1)$ : $d_M^2=0{,}4/0{,}36$, $d_M\approx1{,}054$. $x=(1,-1)$ : $d_M^2=3{,}6/0{,}36=10$, $d_M\approx3{,}162$. Même distance euclidienne $\sqrt2$, mais le second point contredit la corrélation.

**6. Application en Data Science**
Détection d'anomalies, LDA/QDA, *metric learning*, diagnostic de levier.

**7. Notions à ne pas confondre**
Euclidienne standardisée (ignore les corrélations). La covariance empirique est sensible aux valeurs aberrantes (préférer MCD) et singulière si $p\ge n$ (rétrécissement de Ledoit-Wolf).

**8. Points essentiels à retenir**
Tient compte de l'échelle et de la corrélation.

### 4.7.8 Conditionnement et nombre de conditionnement (*Conditioning, condition number*)

**1. Définition**
Le **conditionnement** mesure la sensibilité de la solution d'un problème aux perturbations des données. Pour $A$ inversible, le **nombre de conditionnement** est $\kappa(A)=\Vert A\Vert\,\Vert A^{-1}\Vert$.

**2. Intuition mathématique**
Rapport entre la plus forte et la plus faible dilatation : un ellipsoïde très aplati.

**3. Formule mathématique**

$$
\kappa_2(A)=\frac{\sigma_{\max}}{\sigma_{\min}},\qquad\frac{\Vert\delta x\Vert}{\Vert x\Vert}\le\kappa(A)\frac{\Vert\delta b\Vert}{\Vert b\Vert}\quad(Ax=b,\ b\ne0)
$$

Norme matricielle induite ; pour une rectangulaire de plein rang, $\sigma_{\max}/\sigma_{\min}$.

**4. Propriétés importantes**
$\kappa\ge1$ ; $\kappa=1$ pour $cQ$ ($c\ne0$) ; $\kappa_2(A^{\top}A)=\kappa_2(A)^2$. Règle empirique (approximative) : perte d'environ $\log_{10}\kappa$ chiffres significatifs.

**5. Exemple détaillé**
$A=\begin{pmatrix}1&1\\1&1{,}0001\end{pmatrix}$, $\kappa_2\approx4{,}0\times10^4$. $b=(2;\,2{,}0001)$ donne $x=(1,1)$ ; $b=(2;\,2{,}0002)$ donne $x=(0,2)$.

**6. Application en Data Science**
Multicolinéarité (§3.4) ; vitesse de la descente de gradient (gouvernée par $\kappa$ de la hessienne) ; justification de la standardisation, de la normalisation par lots et du *ridge* ($\kappa=(\lambda_{\max}+\lambda)/(\lambda_{\min}+\lambda)$ pour $X^{\top}X+\lambda I$).

**7. Notions à ne pas confondre**
Conditionnement (propriété du problème) et **stabilité** (propriété de l'algorithme) ; déterminant petit (§4.2.13).

**8. Points essentiels à retenir**
$\kappa$ grand : résultats instables, apprentissage lent.

### Comparatif : Norme L1 vs norme L2

| Critère | $L_1$ | $L_2$ |
|---|---|---|
| Formule | $\sum\lvert x_i\rvert$ | $\sqrt{\sum x_i^2}$ |
| Boule unité | losange, polytope | sphère |
| Différentiabilité | non si une composante est nulle | oui sauf en 0 |
| Invariance par rotation | non | oui |
| Comme régularisation | Lasso : parcimonie | *ridge* (au carré) : rétrécissement |
| Prior bayésien (MAP, §2.7) | Laplace | gaussien |
| Comme perte | MAE : vise la médiane conditionnelle, robuste | MSE (au carré) : vise la moyenne, sensible aux extrêmes |
| Solution | pas de forme close en général | forme close en linéaire |

## 4.8. Applications en Data Science et Machine Learning

### 4.8.1 Datasets, vecteurs de caractéristiques et matrices de données (*Feature vectors, data matrix*)

**1. Définition**
Un **vecteur de caractéristiques** $\mathbf{x}_i\in\mathbb{R}^p$ encode l'observation $i$. La **matrice de données** (*design matrix*) $X\in\mathbb{R}^{n\times p}$ a pour ligne $i$ le vecteur $\mathbf{x}_i^{\top}$.

**2. Intuition mathématique**
Deux géométries : $n$ points dans $\mathbb{R}^p$ (lignes), ou $p$ vecteurs dans $\mathbb{R}^n$ (colonnes).

**3. Formule mathématique**

$$
X=\begin{pmatrix}\mathbf{x}_1^{\top}\\ \vdots\\ \mathbf{x}_n^{\top}\end{pmatrix},\qquad X_c=\Big(I_n-\tfrac1n\mathbf{1}\mathbf{1}^{\top}\Big)X
$$

**4. Propriétés importantes**
$X^{\top}X$ ($p\times p$) résume les relations entre variables ; $XX^{\top}$ ($n\times n$) les similarités entre observations. La matrice de centrage est un projecteur orthogonal.

**5. Exemple détaillé**
Âge, revenu (k€), ville parmi trois : « 30 ans, 40 k€, ville 2 » devient $(30,40,0,1,0)$. Trois observations de ce type donnent $X$ de forme $3\times5$.

**6. Application en Data Science**
Encodage des catégories, mise à l'échelle, valeurs manquantes (§3.6). Ajuster moyennes et écarts-types sur le seul jeu d'entraînement pour éviter la fuite de données.

**7. Notions à ne pas confondre**
Variable brute et caractéristique construite ; encodage ordinal (impose un ordre) et *one-hot*.

**8. Points essentiels à retenir**
Lignes = observations, colonnes = variables (convention à vérifier dans chaque bibliothèque et article).

### 4.8.2 Régression linéaire sous forme matricielle (*Matrix form of linear regression*)

**1. Définition**
$\mathbf{y}=X\boldsymbol\beta+\boldsymbol\varepsilon$. Modèle et inférence : §3.4 ; solution géométrique : §4.3.4.

**2. Intuition mathématique**
$\hat{\mathbf{y}}$ est la projection de $\mathbf{y}$ sur l'image de $X$.

**3. Formule mathématique**

$$
J(\beta)=\frac{1}{2n}\Vert X\beta-y\Vert_2^2,\quad\nabla J=\frac1nX^{\top}(X\beta-y),\quad\nabla^2J=\frac1nX^{\top}X,\quad\hat y=Hy
$$

$H=X(X^{\top}X)^{-1}X^{\top}$ si $X$ est de plein rang colonne ; colonne de uns pour l'ordonnée à l'origine.

**4. Propriétés importantes**
$J$ est convexe (hessienne SDP), strictement si plein rang. $\mathrm{Cov}(\hat\beta\mid X)=\sigma^2(X^{\top}X)^{-1}$ sous erreurs non corrélées homoscédastiques.

**5. Exemple détaillé**
Données de §4.3.4 : $\hat\beta=(2/3,\,1/2)$, $\hat y=(7/6,\,5/3,\,13/6)$, $J(\hat\beta)=\frac{1}{6}\cdot\frac16=1/36$.

**6. Application en Data Science**
Modèle de référence ; dernière couche linéaire d'un réseau ; *linear probing*.

**7. Notions à ne pas confondre**
Résidus $y-\hat y$ (observables) et erreurs $\varepsilon$ (inobservables).

**8. Points essentiels à retenir**
Résoudre par QR/SVD, non en inversant $X^{\top}X$.

### 4.8.3 Régression logistique : forme matricielle (*Logistic regression*)

**1. Définition**
$\mathbf{p}=\sigma(X\mathbf{w})$ terme à terme, $\sigma(z)=1/(1+e^{-z})$, $y_i\in\{0,1\}$. Interprétation (odds) : §3.4 ; vraisemblance : §2.7.

**2. Intuition mathématique**
Score linéaire (distance signée, à un facteur près, à un hyperplan) converti en probabilité.

**3. Formule mathématique**

$$
J(w)=-\frac1n\sum_i\big[y_i\ln p_i+(1-y_i)\ln(1-p_i)\big],\quad\nabla J=\frac1nX^{\top}(p-y),\quad\nabla^2J=\frac1nX^{\top}SX
$$

$S=\mathrm{diag}(p_i(1-p_i))$.

**4. Propriétés importantes**
Convexe ($S\succeq0$) ; pas de solution analytique ; Newton = IRLS. Données parfaitement séparables : le maximum de vraisemblance n'existe pas ($\Vert w\Vert\to\infty$), d'où la régularisation.

**5. Exemple détaillé**
$X$ de §4.3.4, $y=(0,1,1)$, $w=0$ : $p=(0{,}5,\,0{,}5,\,0{,}5)$, $J=\ln2\approx0{,}693$, $\nabla J=\tfrac13X^{\top}(0{,}5,-0{,}5,-0{,}5)=(-1/6,\,-2/3)$.

**6. Application en Data Science**
Classification binaire ; extension softmax multiclasse : gradient $\frac1nX^{\top}(P-Y)$.

**7. Notions à ne pas confondre**
Sigmoïde et softmax ; perte logistique et MSE sur probabilités (non convexe en $w$ en général).

**8. Points essentiels à retenir**
Même forme de gradient qu'en régression linéaire : $X^{\top}(\text{prédiction}-\text{cible})/n$.

### 4.8.4 Calcul des gradients (*Matrix calculus*)

**1. Définition**
Gradient de $f:\mathbb{R}^n\to\mathbb{R}$ : vecteur des dérivées partielles. Jacobienne de $g:\mathbb{R}^n\to\mathbb{R}^m$ : $J_{ij}=\partial g_i/\partial x_j$. Hessienne : matrice des dérivées secondes.

**2. Intuition mathématique**
Le gradient pointe vers la plus forte croissance ; la jacobienne est la meilleure approximation linéaire locale.

**3. Formule mathématique**

$$
\nabla(a^{\top}x)=a,\quad\nabla(x^{\top}Ax)=(A+A^{\top})x,\quad\nabla\tfrac12\Vert Ax-b\Vert^2=A^{\top}(Ax-b)
$$

$$
J_{g\circ h}(x)=J_g(h(x))\,J_h(x),\qquad\nabla_x f(h(x))=J_h(x)^{\top}\nabla f(h(x))
$$

**4. Propriétés importantes**
$\nabla_W\,\mathrm{tr}(W^{\top}A)=A$ ; $\nabla_A\ln\det A=A^{-\top}$ ($\det A>0$). La différentiation automatique **en mode inverse** donne le gradient d'une sortie scalaire pour un coût égal à un petit multiple de l'évaluation.

**5. Exemple détaillé**
$f(x)=x^{\top}Ax$, $A=\begin{pmatrix}2&1\\1&2\end{pmatrix}$, $x=(1,2)$ : $f=14$, $\nabla f=2Ax=(8,10)$.

**6. Application en Data Science**
Rétropropagation (§4.8.9), *autograd*, vérification par différences finies centrées $(f(x+he_i)-f(x-he_i))/2h$ (approximation en $O(h^2)$).

**7. Notions à ne pas confondre**
Conventions de disposition (numérateur/dénominateur) : toujours vérifier les formes. Différentiation automatique, symbolique et numérique.

**8. Points essentiels à retenir**
La règle de la chaîne transposée est le cœur de la rétropropagation.

### 4.8.5 Descente de gradient (*Gradient descent*)

**1. Définition**
Itération $\theta_{t+1}=\theta_t-\eta\nabla J(\theta_t)$, $\eta>0$ taux d'apprentissage.

**2. Intuition mathématique**
Descendre la pente locale ; dans une vallée étroite (mauvais conditionnement), la trajectoire oscille.

**3. Formule mathématique**
Pour $J$ quadratique de hessienne $H\succ0$, convergence de tout point initial si et seulement si

$$
0<\eta<\frac{2}{\lambda_{\max}(H)},\qquad\theta_t-\theta^*=(I-\eta H)^t(\theta_0-\theta^*)
$$

**4. Propriétés importantes**
$J$ convexe à gradient $L$-lipschitzien, $\eta\le1/L$ : erreur en $O(1/t)$ ; fortement convexe : convergence linéaire. En non convexe : seulement la stationnarité (sous conditions).

**5. Exemple détaillé**
Données de §4.3.4, $\beta_0=0$, $J(0)=1{,}5$, $\nabla J=(-5/3,-11/3)$. Avec $\eta=0{,}1$ : $\beta_1\approx(0{,}167,\;0{,}367)$. Ici $\lambda_{\max}\approx5{,}546$, donc $\eta<0{,}361$ ; $\kappa(H)\approx46$.

**6. Application en Data Science**
SGD et mini-lots (gradient estimé sans biais sous échantillonnage uniforme), momentum, Adam/AdamW, planification de $\eta$.

**7. Notions à ne pas confondre**
Descente de gradient (algorithme) et rétropropagation (calcul du gradient). *Weight decay* et pénalité $L_2$ diffèrent avec Adam.

**8. Points essentiels à retenir**
Le conditionnement fixe la vitesse ; standardiser aide.

### 4.8.6 PCA et réduction de dimension (*Dimensionality reduction*)

**1. Définition**
Projection $Z=X_cV_k$ sur les $k$ premiers axes principaux. Statistique : §3.5 ; SVD : §4.6.6.

**2. Intuition mathématique**
Meilleur sous-espace (affine, après centrage) de dimension $k$ au sens des moindres carrés orthogonaux.

**3. Formule mathématique**

$$
V_k=\arg\min_{W^{\top}W=I_k}\Vert X_c-X_cWW^{\top}\Vert_F^2,\qquad\text{erreur}=\sum_{i>k}\sigma_i^2
$$

**4. Propriétés importantes**
Équivalence variance maximale / reconstruction minimale. Un autoencodeur linéaire à perte quadratique, à son optimum, engendre le même sous-espace (sans imposer l'orthogonalité des axes).

**5. Exemple détaillé**
Données de §4.6.6, $k=1$ : reconstructions $\pm(1{,}5;\,1{,}5)$ ; erreur totale $=2=\sigma_2^2$.

**6. Application en Data Science**
Compression, visualisation, débruitage, décorrélation avant un modèle.

**7. Notions à ne pas confondre**
t-SNE et UMAP (non linéaires, distances globales non fiables) ; LDA (supervisée) ; projection aléatoire (Johnson-Lindenstrauss).

**8. Points essentiels à retenir**
Les directions de grande variance ne sont pas nécessairement les plus prédictives.

### 4.8.7 SVD et factorisation matricielle (*Matrix factorization*)

**1. Définition**
Approcher $R\approx UV^{\top}$, $U\in\mathbb{R}^{m\times k}$, $V\in\mathbb{R}^{n\times k}$, $k\ll\min(m,n)$. SVD : §4.6.4.

**2. Intuition mathématique**
Utilisateurs et articles placés dans un même espace latent.

**3. Formule mathématique**

$$
\min_{U,V}\sum_{(i,j)\in\Omega}(r_{ij}-u_i^{\top}v_j)^2+\lambda\big(\Vert U\Vert_F^2+\Vert V\Vert_F^2\big)
$$

$\Omega$ : entrées observées. Mise à jour ALS : $u_i=(V_{\Omega_i}^{\top}V_{\Omega_i}+\lambda I)^{-1}V_{\Omega_i}^{\top}r_{i,\Omega_i}$.

**4. Propriétés importantes**
Non convexe conjointement, convexe en $U$ ou $V$ séparément. Facteurs définis à une matrice inversible près ($UM$, $VM^{-\top}$) sans régularisation.

**5. Exemple détaillé**
$k=1$, $v=(2,1)^{\top}$, notes d'un utilisateur $(4,2)$, $\lambda=1$ : $u=\frac{2\cdot4+1\cdot2}{4+1+1}=\frac{10}{6}\approx1{,}667$ (sans régularisation : $2$).

**6. Application en Data Science**
Recommandation, LSA, NMF (facteurs $\ge0$, interprétables), complétion.

**7. Notions à ne pas confondre**
SVD exacte (matrice complète) vs factorisation sur entrées observées (§4.6.4).

**8. Points essentiels à retenir**
Données manquantes : ne pas les imputer par zéro puis appliquer une SVD sans justification.

### 4.8.8 Embeddings (*plongements vectoriels*)

**1. Définition**
Application apprise d'objets (mots, utilisateurs, images) vers $\mathbb{R}^d$, telle que la géométrie reflète des relations utiles.

**2. Intuition mathématique**
Des codes denses où la proximité traduit la similarité pour la tâche d'apprentissage.

**3. Formule mathématique**

$$
\mathbf{e}_w=E^{\top}\mathbf{o}_w,\qquad E\in\mathbb{R}^{\lvert\mathcal{V}\rvert\times d}
$$

$\mathbf{o}_w$ : vecteur *one-hot* ; $\mathcal{V}$ : vocabulaire.

**4. Propriétés importantes**
Axes non interprétables isolément ; géométrie définie à des transformations près, dépendante de l'objectif ; deux modèles différents ne sont pas directement comparables.

**5. Exemple détaillé**
Exemple jouet construit : Paris $(2,1)$, France $(2,3)$, Italie $(5,3)$, Rome $(5,1)$ : Paris $-$ France $+$ Italie $=(5,1)=$ Rome. Table de $50\,000$ mots en $d=300$ : $1{,}5\times10^7$ paramètres. Les analogies réelles sont approximatives.

**6. Application en Data Science**
word2vec, transformeurs, recherche sémantique (index ANN), recommandation. word2vec *skip-gram* avec échantillonnage négatif factorise implicitement une matrice PMI décalée (Levy et Goldberg, sous hypothèse de dimension suffisante).

**7. Notions à ne pas confondre**
*One-hot* (creux, sans similarité) ; *embedding* statique vs contextuel.

**8. Points essentiels à retenir**
Une couche d'*embedding* est une multiplication matricielle réalisée par indexation.

### 4.8.9 Réseaux de neurones et opérations matricielles (*Neural networks*)

**1. Définition**
Composition de couches $H^{(l)}=\phi\big(H^{(l-1)}W^{(l)}+\mathbf{1}b^{(l)\top}\big)$, convention lignes = observations.

**2. Intuition mathématique**
Alternance de transformations affines (rotation, étirement, translation) et de déformations non linéaires.

**3. Formule mathématique**
Vecteur colonne : $z^{(l)}=W^{(l)}h^{(l-1)}+b^{(l)}$, $h^{(l)}=\phi(z^{(l)})$ ; rétropropagation :

$$
\delta^{(l)}=\big(W^{(l+1)\top}\delta^{(l+1)}\big)\odot\phi'(z^{(l)}),\qquad\nabla_{W^{(l)}}L=\delta^{(l)}h^{(l-1)\top}
$$

$\delta^{(l)}=\partial L/\partial z^{(l)}$ ; $\phi$ appliquée terme à terme.

**4. Propriétés importantes**
Sans non-linéarité, le réseau se réduit à une application affine. Convolution = produit par une matrice creuse structurée. Attention : $\mathrm{softmax}(QK^{\top}/\sqrt{d_k})V$.

**5. Exemple détaillé**
$W=\begin{pmatrix}1&-1\\0{,}5&2\end{pmatrix}$, $x=(2,1)$, $b=(0,-1)$, ReLU : $h=(1,2)$. Sortie $\hat y=(1,1)\,h=3$, cible 1, $L=\tfrac12(3-1)^2=2$. Gradient de sortie : $2h^{\top}=(2,4)$ ; $\delta=(2,2)$ ; $\nabla_WL=\begin{pmatrix}4&2\\4&2\end{pmatrix}$.

**6. Application en Data Science**
MLP, CNN, transformeurs ; calcul par lots sur GPU/TPU.

**7. Notions à ne pas confondre**
$\odot$ et produit matriciel ; convention lignes (code) vs colonnes (théorie).

**8. Points essentiels à retenir**
Passe avant : produits matriciels ; passe arrière : produits par les transposées.

### 4.8.10 Fonctions de perte et régularisation (*Loss functions, regularization*)

**1. Définition**
Minimiser $J(\theta)=\frac1n\sum_i\ell(y_i,f_\theta(x_i))+\lambda\,\Omega(\theta)$.

**2. Intuition mathématique**
Compromis entre ajustement et simplicité.

**3. Formule mathématique**

$$
\ell_{\text{MSE}}=(y-\hat y)^2,\ \ell_{\text{MAE}}=\lvert y-\hat y\rvert,\ \ell_{\text{hinge}}=\max(0,1-y\hat y)\ (y\in\{-1,1\}),\ \Omega\in\{\Vert\theta\Vert_1,\ \Vert\theta\Vert_2^2\}
$$

*Ridge* : $\hat\beta=(X^{\top}X+\lambda I)^{-1}X^{\top}y$ pour l'objectif $\Vert y-X\beta\Vert^2+\lambda\Vert\beta\Vert^2$.

**4. Propriétés importantes**
*Ridge* : solution unique pour $\lambda>0$. L'échelle de $\lambda$ dépend de la normalisation de la perte (somme ou moyenne). En général on ne pénalise pas le biais. Voir §3.4.

**5. Exemple détaillé**
$x=(1,2,3)$, $y=(1,2,2)$, sans constante : $x^{\top}x=14$, $x^{\top}y=11$. OLS $11/14\approx0{,}786$ ; *ridge* ($\lambda=1$) $11/15\approx0{,}733$ ; Lasso pour $\tfrac12\Vert y-x\beta\Vert^2+\lambda\lvert\beta\rvert$ : $(11-1)/14\approx0{,}714$.

**6. Application en Data Science**
Choix de $\lambda$ par validation croisée ; *dropout*, arrêt précoce comme régularisations implicites.

**7. Notions à ne pas confondre**
Perte (optimisée) et métrique d'évaluation (rapportée).

**8. Points essentiels à retenir**
La perte encode l'hypothèse sur le bruit, la pénalité l'a priori sur les paramètres (§2.7).

### 4.8.11 Similarité cosinus (*Cosine similarity*)

**1. Définition**
$s(x,y)=x^{\top}y/(\Vert x\Vert\Vert y\Vert)$ ; fiche complète (et non-métricité de $1-s$) en §4.7.6.

**2. Intuition mathématique**
Angle nouveau : calcul matriciel en masse.

**3. Formule mathématique**

$$
S=\tilde X\tilde X^{\top},\qquad\tilde x_i=x_i/\Vert x_i\Vert_2
$$

**4. Propriétés importantes**
$S$ est SDP, de diagonale 1, de rang $\le p$.

**5. Exemple détaillé**
Lignes $(1,2,2)$ et $(2,1,2)$ normalisées (division par 3) : $S=\begin{pmatrix}1&8/9\\8/9&1\end{pmatrix}$.

**6. Application en Data Science**
Recherche top-$k$ par simple produit matriciel ; perte InfoNCE (cosinus divisé par une température).

**7. Notions à ne pas confondre**
Produit scalaire brut (favorise les grandes normes) ; corrélation (centrage préalable).

**8. Points essentiels à retenir**
Normaliser une fois, puis utiliser des produits scalaires.

### 4.8.12 Calcul des distances dans le clustering (*Distances in clustering*)

**1. Définition**
Évaluation des dissimilarités entre points, ou entre points et centres, qui définit les groupes.

**2. Intuition mathématique**
La métrique choisie décide de la forme des clusters.

**3. Formule mathématique**

$$
D^{(2)}_{ik}=\Vert x_i\Vert^2+\Vert c_k\Vert^2-2x_i^{\top}c_k,\qquad J_{k\text{-means}}=\sum_k\sum_{i\in C_k}\Vert x_i-\mu_k\Vert^2
$$

**4. Propriétés importantes**
La moyenne minimise la somme des distances euclidiennes **au carré** (d'où $k$-means) ; la médiane par coordonnée minimise la somme des distances $L_1$. $k$-means favorise des groupes convexes et de tailles comparables en dispersion.

**5. Exemple détaillé**
$x=(0,0)$, $c_1=(3,3)$, $c_2=(0,5)$. $L_2$ : $4{,}243$ contre $5$, affectation à $c_1$. $L_1$ : $6$ contre $5$, affectation à $c_2$.

**6. Application en Data Science**
$k$-means, $k$-medoids, DBSCAN, hiérarchique (lien simple, complet, Ward), GMM (Mahalanobis).

**7. Notions à ne pas confondre**
$k$-means (non supervisé) et $k$-NN (supervisé).

**8. Points essentiels à retenir**
Standardiser ; la formule de Gram vectorise le calcul mais peut produire de petites valeurs négatives par annulation numérique (tronquer à 0).

### 4.8.13 Matrices de covariance et de corrélation (*Covariance and correlation matrices*)

**1. Définition**
$S=\frac{1}{n-1}X_c^{\top}X_c$ (empirique) ; $R=D^{-1}SD^{-1}$, $D=\mathrm{diag}(s_1,\ldots,s_p)$, $s_j>0$. Version théorique : §2.5 ; interprétation statistique : §3.1.

**2. Intuition mathématique**
Matrices de Gram des variables centrées : $R$ contient les cosinus des angles entre colonnes centrées.

**3. Formule mathématique**

$$
\mathrm{Var}(a^{\top}x)=a^{\top}\Sigma a\ge0,\qquad\mathrm{Cov}(Ax+b)=A\Sigma A^{\top}
$$

**4. Propriétés importantes**
Symétriques SDP ; $\mathrm{rang}S\le\min(p,n-1)$ ; $\mathrm{diag}R=1$, $\mathrm{tr}R=p$, $\lvert R_{ij}\rvert\le1$. $S$ dépend des unités, $R$ non.

**5. Exemple détaillé**
$X$ de lignes $(1,2),(2,4),(3,9)$ : moyennes $(2,5)$, lignes centrées $(-1,-3),(0,-1),(1,4)$. $S=\begin{pmatrix}1&3{,}5\\3{,}5&13\end{pmatrix}$, $R_{12}=3{,}5/\sqrt{13}\approx0{,}971$.

**6. Application en Data Science**
ACP, Mahalanobis, LDA, processus gaussiens, portefeuille, détection de colinéarité.

**7. Notions à ne pas confondre**
Covariance des variables ($p\times p$) et matrice de Gram des observations ($n\times n$). Diviseur $n$ (MLE) ou $n-1$ (sans biais). Matrice de précision $\Sigma^{-1}$ (liée aux corrélations partielles).

**8. Points essentiels à retenir**
En grande dimension ($p$ proche de $n$ ou supérieur), $S$ est mal estimée ou singulière : rétrécissement ou parcimonie.

---

# SYNTHÈSE FINALE

## S.1. Fiche de révision : probabilités

| Résultat | Formule | Condition |
|---|---|---|
| Union | $\mathbb{P}(A\cup B)=\mathbb{P}(A)+\mathbb{P}(B)-\mathbb{P}(A\cap B)$ | toujours |
| Conditionnelle | $\mathbb{P}(A\mid B)=\mathbb{P}(A\cap B)/\mathbb{P}(B)$ | $\mathbb{P}(B)>0$ |
| Indépendance | $\mathbb{P}(A\cap B)=\mathbb{P}(A)\,\mathbb{P}(B)$ | définition |
| Probabilités totales | $\mathbb{P}(A)=\sum_i\mathbb{P}(A\mid B_i)\,\mathbb{P}(B_i)$ | $(B_i)$ partition, $\mathbb{P}(B_i)>0$ |
| Bayes | $\mathbb{P}(B_j\mid A)=\dfrac{\mathbb{P}(A\mid B_j)\,\mathbb{P}(B_j)}{\mathbb{P}(A)}$ | $\mathbb{P}(A)>0$ |
| Variance | $\mathrm{Var}(X)=\mathbb{E}[X^2]-\mathbb{E}[X]^2$ | $\mathbb{E}[X^2]<\infty$ |
| Variance d'une somme | $\mathrm{Var}(X+Y)=\mathrm{Var}(X)+\mathrm{Var}(Y)+2\,\mathrm{Cov}(X,Y)$ | moments d'ordre 2 |
| Espérance totale | $\mathbb{E}[X]=\mathbb{E}[\mathbb{E}[X\mid Y]]$ | $X$ intégrable |
| Variance totale | $\mathrm{Var}(X)=\mathbb{E}[\mathrm{Var}(X\mid Y)]+\mathrm{Var}(\mathbb{E}[X\mid Y])$ | $\mathbb{E}[X^2]<\infty$ |

| Loi | Espérance | Variance |
|---|---|---|
| Bernoulli $(p)$ | $p$ | $p(1-p)$ |
| Binomiale $(n,p)$ | $np$ | $np(1-p)$ |
| Géométrique $(p)$, nombre d'essais | $1/p$ | $(1-p)/p^2$ |
| Poisson $(\lambda)$ | $\lambda$ | $\lambda$ |
| Hypergéométrique $(N,K,n)$ | $nK/N$ | $n\frac KN\left(1-\frac KN\right)\frac{N-n}{N-1}$ |
| Multinomiale, composante $i$ | $np_i$ | $np_i(1-p_i)$ |
| Uniforme discrète $\{a,\dots,b\}$ | $(a+b)/2$ | $((b-a+1)^2-1)/12$ |
| Uniforme $[a,b]$ | $(a+b)/2$ | $(b-a)^2/12$ |
| Normale $(\mu,\sigma^2)$ | $\mu$ | $\sigma^2$ |
| Exponentielle (taux $\lambda$) | $1/\lambda$ | $1/\lambda^2$ |
| Gamma (forme $\alpha$, taux $\beta$) | $\alpha/\beta$ | $\alpha/\beta^2$ |
| Bêta $(\alpha,\beta)$ | $\frac{\alpha}{\alpha+\beta}$ | $\frac{\alpha\beta}{(\alpha+\beta)^2(\alpha+\beta+1)}$ |
| $\chi^2_k$ | $k$ | $2k$ |
| Student $t_\nu$ | $0$ si $\nu>1$ | $\nu/(\nu-2)$ si $\nu>2$ |
| Fisher $F_{d_1,d_2}$ | $\frac{d_2}{d_2-2}$ si $d_2>2$ | $\frac{2d_2^2(d_1+d_2-2)}{d_1(d_2-2)^2(d_2-4)}$ si $d_2>4$ |
| Log-normale $(\mu,\sigma^2)$ | $e^{\mu+\sigma^2/2}$ | $(e^{\sigma^2}-1)e^{2\mu+\sigma^2}$ |
| Weibull (forme $k$, échelle $\eta$) | $\eta\,\Gamma(1+1/k)$ | $\eta^2[\Gamma(1+2/k)-\Gamma(1+1/k)^2]$ |

- **Markov** ($X\ge0$, $a>0$) : $\mathbb{P}(X\ge a)\le\mathbb{E}[X]/a$.
- **Tchebychev** : $\mathbb{P}(\lvert X-\mu\rvert\ge k\sigma)\le1/k^2$.
- **Jensen** ($\varphi$ convexe) : $\varphi(\mathbb{E}[X])\le\mathbb{E}[\varphi(X)]$.
- **TCL** (i.i.d., $0<\sigma^2<\infty$) : $\sqrt n(\bar X_n-\mu)/\sigma\xrightarrow{d}\mathcal{N}(0,1)$.
- **Information** : $H(p)=-\sum p\log p$ ; $D_{KL}(p\Vert q)=\sum p\log(p/q)\ge0$ ; $H(p,q)=H(p)+D_{KL}(p\Vert q)$.

## S.2. Fiche de révision : statistiques

| Objet | Formule | Condition |
|---|---|---|
| Moyenne, variance | $\bar x=\frac1n\sum x_i$ ; $s^2=\frac1{n-1}\sum(x_i-\bar x)^2$ | $n\ge2$ |
| Erreur standard de la moyenne | $\sigma/\sqrt n$, estimée par $s/\sqrt n$ | observations indépendantes |
| Biais-variance | $\mathrm{EQM}(\hat\theta)=\mathrm{Biais}(\hat\theta)^2+\mathrm{Var}(\hat\theta)$ | $\theta$ fixé |
| IC de la moyenne | $\bar x\pm t_{n-1,1-\alpha/2}\,s/\sqrt n$ | exact si normalité, approché sinon |
| IC d'une proportion (Wald) | $\hat p\pm z_{1-\alpha/2}\sqrt{\hat p(1-\hat p)/n}$ | approché ; préférer Wilson si $n$ petit ou $p$ extrême |
| Taille d'échantillon (proportion) | $n\ge z_{1-\alpha/2}^2\,p(1-p)/E^2$ | $E$ : marge visée |
| Test $t$ à un échantillon | $t=(\bar x-\mu_0)/(s/\sqrt n)$ | $t_{n-1}$ sous $H_0$ |
| Welch | $t=(\bar x_1-\bar x_2)/\sqrt{s_1^2/n_1+s_2^2/n_2}$ | ddl de Welch-Satterthwaite |
| Khi-deux | $\chi^2=\sum(O-E)^2/E$ | effectifs attendus suffisants |
| ANOVA à un facteur | $F=\dfrac{SC_{\text{inter}}/(k-1)}{SC_{\text{intra}}/(N-k)}$ | indépendance, normalité, variances égales |
| OLS | $\hat\beta=(X^{\top}X)^{-1}X^{\top}y$ | $X$ de rang colonne plein |
| $R^2$, $R^2$ ajusté | $1-\frac{SCR}{SCT}$ ; $1-(1-R^2)\frac{n-1}{n-p-1}$ | constante incluse, $p$ prédicteurs hors constante |
| VIF | $1/(1-R_j^2)$ | $R_j^2<1$ |
| Logistique | $\ln\frac{\pi}{1-\pi}=\mathbf{x}^{\top}\beta$ ; $OR_j=e^{\beta_j}$ | à autres variables fixées |
| Bonferroni | rejeter si $p_i\le\alpha/m$ | contrôle le FWER |
| Benjamini-Hochberg | plus grand $k$ tel que $p_{(k)}\le kq/m$ | contrôle le FDR (indépendance ou dépendance positive) |

**Démarche d'un test** : hypothèses et $\alpha$ fixés avant de voir les données, vérification des conditions, statistique, p-value, taille d'effet avec intervalle de confiance, puis décision.

## S.3. Fiche de révision : algèbre linéaire

| Propriété | Énoncé | Condition |
|---|---|---|
| Produit | $(AB)_{ij}=\sum_kA_{ik}B_{kj}$ ; en général $AB\ne BA$ | $A$ : $m\times n$, $B$ : $n\times q$ |
| Transposée, inverse | $(AB)^{\top}=B^{\top}A^{\top}$ ; $(AB)^{-1}=B^{-1}A^{-1}$ | $A,B$ inversibles pour l'inverse |
| Trace | $\mathrm{tr}(ABC)=\mathrm{tr}(BCA)$ | produits définis |
| Déterminant | $\det(AB)=\det A\,\det B$ | matrices carrées |
| Théorème du rang | $\mathrm{rg}(A)+\dim\ker(A)=n$ | $A\in\mathbb{R}^{m\times n}$ |
| Inversibilité | $\det A\ne0\iff\mathrm{rg}(A)=n\iff\ker A=\{0\}\iff0\notin\mathrm{Sp}(A)$ | $A$ carrée |
| Projection | $P=A(A^{\top}A)^{-1}A^{\top}$, $P^2=P=P^{\top}$ | colonnes de $A$ libres |
| Valeurs propres | $A\mathbf{v}=\lambda\mathbf{v}$, $\mathbf{v}\ne\mathbf{0}$ ; $\mathrm{tr}A=\sum\lambda_i$ ; $\det A=\prod\lambda_i$ | dans $\mathbb{C}$, avec multiplicités |
| Théorème spectral | $A=Q\Lambda Q^{\top}$ | $A$ réelle symétrique |
| Définie positive | $\mathbf{x}^{\top}A\mathbf{x}>0$ pour $\mathbf{x}\ne0\iff\lambda_i>0$ | $A$ symétrique |
| SVD | $A=U\Sigma V^{\top}$ | toute matrice réelle |
| Eckart-Young | $A_k=\sum_{i\le k}\sigma_i\mathbf{u}_i\mathbf{v}_i^{\top}$ est la meilleure approximation de rang $\le k$ | normes 2 et de Frobenius |
| Conditionnement | $\kappa_2(A)=\sigma_{\max}/\sigma_{\min}$ | $A$ de rang colonne plein |

| Décomposition | Forme | Condition | Usage principal |
|---|---|---|---|
| LU | $PA=LU$ | matrice carrée | systèmes, déterminant |
| QR | $A=QR$ | toute matrice | moindres carrés stables |
| Cholesky | $A=LL^{\top}$ | symétrique définie positive | gaussiennes, Mahalanobis |
| Spectrale | $A=Q\Lambda Q^{\top}$ | symétrique | ACP, formes quadratiques |
| SVD | $A=U\Sigma V^{\top}$ | toute matrice | compression, pseudo-inverse |

Gradients usuels : $\nabla_{\mathbf{x}}(\mathbf{a}^{\top}\mathbf{x})=\mathbf{a}$ ; $\nabla_{\mathbf{x}}(\mathbf{x}^{\top}A\mathbf{x})=(A+A^{\top})\mathbf{x}$ ; $\nabla_{\mathbf{w}}\Vert X\mathbf{w}-\mathbf{y}\Vert_2^2=2X^{\top}(X\mathbf{w}-\mathbf{y})$.

## S.4. Des concepts mathématiques aux algorithmes

| Algorithme | Probabilités | Statistiques | Algèbre linéaire |
|---|---|---|---|
| Régression linéaire | bruit gaussien, MLE | OLS, diagnostics, $R^2$ | projection, QR, SVD |
| Ridge / Lasso | priors gaussien / laplacien, MAP | biais-variance | normes $L_2$ / $L_1$, conditionnement |
| Régression logistique | Bernoulli, entropie croisée | odds ratio | gradient, matrice hessienne |
| Naive Bayes | Bayes, indépendance conditionnelle | estimation de fréquences | calcul vectorisé des log-scores |
| LDA / QDA | gaussienne multivariée | analyse discriminante | covariance, Mahalanobis |
| k plus proches voisins | densités locales | validation croisée | distances et normes |
| k-means | cas limite d'un mélange gaussien | variance intra-classe | distance euclidienne |
| Mélanges gaussiens (EM) | variables latentes, Jensen | maximum de vraisemblance | Cholesky, déterminant |
| Arbres et forêts | entropie, information mutuelle | bootstrap | matrices de données |
| Gradient boosting | fonction de perte probabiliste | descente fonctionnelle, biais-variance | gradients |
| SVM | bornes de généralisation | validation croisée | produit scalaire, noyaux, matrices semi-définies positives |
| ACP | modèle gaussien latent (PPCA) | variance expliquée | SVD, valeurs propres |
| Systèmes de recommandation | modèles à facteurs latents | évaluation hors ligne, tests A/B | factorisation de rang faible, matrices creuses |
| Réseaux de neurones | lois de sortie, softmax | généralisation, régularisation | tenseurs, produits matriciels, Hadamard |
| Transformers | softmax, échantillonnage | évaluation, incertitude | embeddings, produits scalaires, projections |
| VAE | KL, inférence variationnelle | reparamétrisation, Monte Carlo | covariances diagonales |
| Modèles de diffusion | chaînes de Markov gaussiennes | estimation du score | tenseurs, normes |
| Séries temporelles (ARIMA) | processus stochastiques | stationnarité, ACF, PACF | systèmes linéaires, racines de polynômes |
| Analyse de survie (Cox) | fonctions de risque, Weibull | censure, vraisemblance partielle | gradient, hessienne |

## S.5. Glossaire français-anglais

| Français | English | Français | English |
|---|---|---|---|
| Univers | sample space | Échantillon | sample |
| Événement | event | Estimateur | estimator |
| Variable aléatoire | random variable | Biais | bias |
| Loi de probabilité | probability distribution | Erreur standard | standard error |
| Fonction de masse | probability mass function | Intervalle de confiance | confidence interval |
| Densité | probability density function | Intervalle de prédiction | prediction interval |
| Fonction de répartition | cumulative distribution function | Test d'hypothèses | hypothesis testing |
| Espérance | expected value | Niveau de signification | significance level |
| Écart-type | standard deviation | Puissance | statistical power |
| Loi des grands nombres | law of large numbers | Taille d'effet | effect size |
| Théorème central limite | central limit theorem | Degrés de liberté | degrees of freedom |
| Vraisemblance | likelihood | Moindres carrés | least squares |
| Loi a priori / a posteriori | prior / posterior | Résidu | residual |
| Sachant | given, conditional on | Rapport des cotes | odds ratio |
| Indépendant et identiquement distribué | i.i.d. | Valeur aberrante | outlier |
| Entropie croisée | cross-entropy | Surapprentissage | overfitting |
| Vecteur | vector | Noyau | kernel, null space |
| Espace vectoriel | vector space | Image | range, column space |
| Famille libre | linearly independent set | Rang | rank |
| Base | basis | Trace | trace |
| Application linéaire | linear map | Déterminant | determinant |
| Produit scalaire | dot / inner product | Valeur propre | eigenvalue |
| Produit vectoriel | cross product | Vecteur propre | eigenvector |
| Matrice creuse | sparse matrix | Valeur singulière | singular value |
| Matrice définie positive | positive definite matrix | Conditionnement | conditioning |

## S.6. Erreurs et confusions fréquentes

| Erreur | Correction |
|---|---|
| Confondre $\mathbb{P}(A\mid B)$ et $\mathbb{P}(B\mid A)$ | Appliquer Bayes avec la prévalence. |
| Confondre incompatibles et indépendants | Deux événements incompatibles de probabilité non nulle sont dépendants. |
| Lire une densité comme une probabilité | $f(x)$ peut dépasser 1 ; seule son intégrale est une probabilité. |
| Croire que covariance nulle implique indépendance | Faux en général ; vrai pour un vecteur conjointement gaussien. |
| Croire que le TCL rend les données normales | Il porte sur la loi de la moyenne renormalisée. |
| Lire la p-value comme $\mathbb{P}(H_0\mid\text{données})$ | Elle se calcule en supposant $H_0$ vraie. |
| Conclure $H_0$ vraie faute de rejet | Vérifier la puissance ; utiliser un test d'équivalence si nécessaire. |
| « 95 % de chances que $\theta$ soit dans cet IC » | La couverture de 95 % qualifie la procédure fréquentiste. |
| Arrêter un test A/B dès que $p<0{,}05$ | Fixer la taille d'avance ou utiliser une méthode séquentielle. |
| Confondre corrélation et causalité | Examiner facteurs de confusion et plan d'expérience. |
| Prétraiter avant de séparer apprentissage et test | Ajuster les transformations sur l'apprentissage seul (fuite de données). |
| Juger un modèle déséquilibré sur l'exactitude | Examiner précision, rappel, courbe PR, coûts. |
| Lire un coefficient logistique comme un effet sur la probabilité | Il agit sur le log-odds. |
| Inverser $X^{\top}X$ pour résoudre les moindres carrés | Préférer QR ou SVD. |
| Appliquer l'ACP sans centrer | Centrer ; réduire aussi si les unités diffèrent. |
| Écrire $(AB)^{\top}=A^{\top}B^{\top}$ | L'ordre s'inverse. |
| Diagonaliser toute matrice carrée | Il faut une base de vecteurs propres ; la SVD existe toujours. |
| Traiter $L_0$ comme une norme | Elle ne vérifie pas l'homogénéité. |

## S.7. Bibliographie

**Probabilités**

- Blitzstein, J. K. & Hwang, J. *Introduction to Probability*, 2e éd., CRC Press, 2019.
- Durrett, R. *Probability: Theory and Examples*, 5e éd., Cambridge University Press, 2019.
- Billingsley, P. *Probability and Measure*, Wiley.
- Cover, T. M. & Thomas, J. A. *Elements of Information Theory*, 2e éd., Wiley, 2006.

**Statistiques**

- Saporta, G. *Probabilités, analyse des données et statistique*, 3e éd., Technip, 2011.
- Casella, G. & Berger, R. L. *Statistical Inference*, 2e éd., Duxbury, 2002.
- Wasserman, L. *All of Statistics*, Springer, 2004.
- Agresti, A. *Categorical Data Analysis*, 3e éd., Wiley, 2013.
- Efron, B. & Tibshirani, R. J. *An Introduction to the Bootstrap*, Chapman & Hall, 1993.
- Hyndman, R. J. & Athanasopoulos, G. *Forecasting: Principles and Practice*, 3e éd., OTexts, 2021.

**Algèbre linéaire et optimisation**

- Strang, G. *Introduction to Linear Algebra*, Wellesley-Cambridge Press.
- Trefethen, L. N. & Bau, D. *Numerical Linear Algebra*, SIAM, 1997.
- Golub, G. H. & Van Loan, C. F. *Matrix Computations*, 4e éd., Johns Hopkins University Press, 2013.
- Horn, R. A. & Johnson, C. R. *Matrix Analysis*, 2e éd., Cambridge University Press, 2013.
- Boyd, S. & Vandenberghe, L. *Introduction to Applied Linear Algebra*, Cambridge University Press, 2018.

**Machine Learning**

- Deisenroth, M. P., Faisal, A. A. & Ong, C. S. *Mathematics for Machine Learning*, Cambridge University Press, 2020.
- Hastie, T., Tibshirani, R. & Friedman, J. *The Elements of Statistical Learning*, 2e éd., Springer, 2009.
- Bishop, C. M. *Pattern Recognition and Machine Learning*, Springer, 2006.
- Murphy, K. P. *Probabilistic Machine Learning: An Introduction*, MIT Press, 2022.
- Goodfellow, I., Bengio, Y. & Courville, A. *Deep Learning*, MIT Press, 2016.
