# Business Intelligence & Data Visualization — Référentiel technique

> **Public** : Data Analyst, BI Analyst, Data Scientist disposant déjà de bases en analyse de données.
> **État des informations** : décembre 2026. Power BI et Microsoft Fabric évoluent tous les mois : les points sensibles (licences, limites, fonctionnalités en préversion) sont signalés par ⚠️ et doivent être revérifiés sur Microsoft Learn.
> **Code** : les exemples DAX et M s'appuient sur le jeu de données de la section suivante. Ils n'ont pas été exécutés dans Power BI Desktop ; les résultats chiffrés du jeu fil rouge ont été recalculés indépendamment. Testez chaque mesure dans votre environnement.

## Comment utiliser ce document

- **Première lecture** : parties 1 → 5 dans l'ordre, en reproduisant le jeu de données.
- **Révision** : [fiche de révision](#fiche), [tableau DAX](#tableau-dax), [erreurs fréquentes](#erreurs), [points essentiels](#essentiels).
- Les concepts majeurs suivent la grille **Définition → Objectif → Fonctionnement → Exemple → Application BI → Avantages/limites → Erreurs → À retenir**. Les notions plus simples sont condensées en tableaux pour éviter les répétitions.
- Légende : ✅ bonne pratique · ❌ à éviter · ⚠️ dépend de la licence, de la version, ou piège.

## Table des matières

- [Jeu de données fil rouge](#dataset)
- [Partie 1 — Fondamentaux de la BI](#p1)
  - [1. Introduction à la Business Intelligence](#s1)
- [Partie 2 — Power BI](#p2)
  - [2. Présentation et architecture](#s2) · [3. Connexion et acquisition](#s3) · [4. Construction de rapports](#s4)
- [Partie 3 — Power Query](#p3)
  - [5. Fondamentaux](#s5) · [6. Transformations](#s6) · [7. Langage M](#s7) · [8. Optimisation](#s8)
- [Partie 4 — Modélisation des données](#p4)
  - [9. Fondamentaux](#s9) · [10. Schémas](#s10) · [11. Modélisation dans Power BI](#s11)
- [Partie 5 — DAX](#p5)
  - [12. Introduction](#s12) · [13. Fonctions](#s13) · [14. Contextes](#s14) · [15. Time Intelligence](#s15) · [16. Mesures KPI](#s16)
- [Partie 6 — KPI](#p6)
  - [17. Fondamentaux](#s17) · [18. Conception](#s18)
- [Partie 7 — Data Visualization](#p7)
  - [19. Perception et principes](#s19) · [20. Types de graphiques](#s20) · [21. Dashboards](#s21)
- [Partie 8 — Data Storytelling](#p8)
  - [22. Fondamentaux](#s22) · [23. Présentation des résultats](#s23)
- [Partie 9 — Performance et gouvernance](#p9)
  - [24. Optimisation](#s24) · [25. Sécurité et gouvernance](#s25)
- [Partie 10 — Cas pratiques](#p10)
  - [Projet commercial](#projet1) · [Projet bancaire](#projet2) · [Projet RH](#projet3)
- [Partie 11 — Entretiens techniques](#p11)
  - [Questions / réponses](#qr) · [Exercices DAX corrigés](#exercices)
- **Annexes** : [Fiche de révision](#fiche) · [Fonctions DAX](#tableau-dax) · [Glossaire](#glossaire) · [Erreurs et confusions](#erreurs) · [Points essentiels](#essentiels) · [Bibliographie](#biblio)

---

<a id="dataset"></a>
## Jeu de données fil rouge

Une enseigne fictive de matériel informatique, deux magasins, montants en dirhams (MAD).

**DimProduct**

| ProductKey | Product | Category |
|---|---|---|
| P1 | Laptop | Informatique |
| P2 | Souris | Accessoires |
| P3 | Écran | Informatique |

**DimStore** : S1 = Casablanca, S2 = Rabat.
**DimCustomer** : C1 Amine, C2 Salma, C3 Youssef, C4 Nadia (aucun achat).

**FactSales** — grain : *une ligne de commande*

| OrderID | Line | OrderDate | ShipDate | Cust. | Prod. | Store | Qty | SalesAmount | CostAmount |
|---|---|---|---|---|---|---|---|---|---|
| O1 | 1 | 2025-01-15 | 2025-01-18 | C1 | P1 | S1 | 1 | 8000 | 6000 |
| O1 | 2 | 2025-01-15 | 2025-01-18 | C1 | P2 | S1 | 2 | 300 | 180 |
| O2 | 1 | 2025-02-10 | 2025-02-12 | C2 | P3 | S2 | 2 | 4000 | 3000 |
| O3 | 1 | 2026-01-20 | 2026-01-22 | C1 | P3 | S1 | 1 | 2000 | 1500 |
| O4 | 1 | 2026-01-25 | 2026-01-28 | C3 | P1 | S2 | 1 | 8000 | 6000 |
| O5 | 1 | 2026-02-05 | 2026-02-08 | C2 | P2 | S1 | 10 | 1500 | 900 |
| O6 | 1 | 2026-02-28 | 2026-03-02 | C3 | P3 | S2 | 3 | 6000 | 4500 |

**FactTarget** (objectifs, grain : mois × magasin) et **FactVisits** (visites, même grain)

| MonthStart | StoreKey | TargetAmount | Visitors |
|---|---|---|---|
| 2026-01-01 | S1 | 2500 | 100 |
| 2026-01-01 | S2 | 7500 | 80 |
| 2026-02-01 | S1 | 2000 | 120 |
| 2026-02-01 | S2 | 6000 | 90 |

Totaux de contrôle : CA total **29 800** ; 2025 **12 300** ; 2026 **17 500** ; marge brute **7 720** ; **6** commandes ; **7** lignes.

### Reproduire le jeu dans Power BI

Créez une requête vide par table (Accueil → Nouvelle source → Requête vide → Éditeur avancé).

```m
// Requête FactSales
let
    Source = #table(
        type table [OrderID = text, Line = Int64.Type, OrderDate = date, ShipDate = date,
                    CustomerKey = text, ProductKey = text, StoreKey = text,
                    Quantity = Int64.Type, SalesAmount = Currency.Type, CostAmount = Currency.Type],
        {
            {"O1",1,#date(2025,1,15),#date(2025,1,18),"C1","P1","S1",1,8000,6000},
            {"O1",2,#date(2025,1,15),#date(2025,1,18),"C1","P2","S1",2,300,180},
            {"O2",1,#date(2025,2,10),#date(2025,2,12),"C2","P3","S2",2,4000,3000},
            {"O3",1,#date(2026,1,20),#date(2026,1,22),"C1","P3","S1",1,2000,1500},
            {"O4",1,#date(2026,1,25),#date(2026,1,28),"C3","P1","S2",1,8000,6000},
            {"O5",1,#date(2026,2,5), #date(2026,2,8), "C2","P2","S1",10,1500,900},
            {"O6",1,#date(2026,2,28),#date(2026,3,2), "C3","P3","S2",3,6000,4500}
        })
in
    Source
```

```m
// Requête DimProduct
#table(type table [ProductKey = text, Product = text, Category = text],
    {{"P1","Laptop","Informatique"},{"P2","Souris","Accessoires"},{"P3","Écran","Informatique"}})

// Requête DimStore
#table(type table [StoreKey = text, City = text], {{"S1","Casablanca"},{"S2","Rabat"}})

// Requête DimCustomer
#table(type table [CustomerKey = text, Customer = text],
    {{"C1","Amine"},{"C2","Salma"},{"C3","Youssef"},{"C4","Nadia"}})

// Requête FactTarget
#table(type table [MonthStart = date, StoreKey = text, TargetAmount = Currency.Type],
    {{#date(2026,1,1),"S1",2500},{#date(2026,1,1),"S2",7500},
     {#date(2026,2,1),"S1",2000},{#date(2026,2,1),"S2",6000}})

// Requête FactVisits
#table(type table [MonthStart = date, StoreKey = text, Visitors = Int64.Type],
    {{#date(2026,1,1),"S1",100},{#date(2026,1,1),"S2",80},
     {#date(2026,2,1),"S1",120},{#date(2026,2,1),"S2",90}})
```

*Chaque bloc après un commentaire `//` est une requête distincte.* La table de dates se crée en DAX :

```dax
DimDate =
ADDCOLUMNS (
    CALENDAR ( DATE ( 2025, 1, 1 ), DATE ( 2026, 12, 31 ) ),   -- un jour par ligne, sans trou
    "Year", YEAR ( [Date] ),                                   -- année
    "MonthNo", MONTH ( [Date] ),                               -- sert au tri
    "Month", FORMAT ( [Date], "MMM", "fr-FR" ),                -- libellé court
    "Quarter", "T" & QUARTER ( [Date] ),                       -- trimestre
    "YearMonth", FORMAT ( [Date], "yyyy-MM" )                  -- triable tel quel
)
```

Ensuite : **Marquer comme table de dates** sur `DimDate[Date]`, et trier `Month` par `MonthNo`.

Relations (toutes 1:\*, filtre unidirectionnel dimension → fait) :

```text
DimDate[Date]            ──► FactSales[OrderDate]     (active)
DimDate[Date]            ┄┄► FactSales[ShipDate]      (inactive)
DimDate[Date]            ──► FactTarget[MonthStart], FactVisits[MonthStart]
DimStore[StoreKey]       ──► FactSales, FactTarget, FactVisits
DimProduct[ProductKey]   ──► FactSales
DimCustomer[CustomerKey] ──► FactSales
```

---

<a id="p1"></a>
# PARTIE 1 — Fondamentaux de la Business Intelligence

<a id="s1"></a>
## 1. Introduction à la Business Intelligence

### 1.1 Définition

**Définition.** La *Business Intelligence* (informatique décisionnelle) est l'ensemble des processus, architectures et outils qui transforment des données brutes en informations fiables, partagées et exploitables pour décider.

**Objectif.** Répondre de manière répétable à : *que s'est-il passé ? où ? pourquoi ? que surveiller maintenant ?*

**Fonctionnement.** Collecter → intégrer et nettoyer → modéliser → définir les indicateurs → restituer → agir → mesurer l'effet.

**Exemple.** Une chaîne de magasins consolide chaque nuit ses caisses, son ERP et son CRM, puis publie le CA et la marge par magasin à 7 h.

**Application BI.** Pilotage commercial, contrôle de gestion, suivi des risques, supply chain, RH.

**Avantages** : une définition commune des chiffres, moins de consolidation manuelle, détection rapide des écarts.
**Limites** : la BI ne corrige pas une donnée mal saisie ; elle décrit surtout le passé et le présent ; sans décision associée, un rapport n'a pas de valeur.

**Erreurs fréquentes** : commencer par l'outil plutôt que par la question ; confondre « beaucoup de rapports » et « bon pilotage ».

**À retenir** : la BI est une **chaîne de confiance** entre la donnée et la décision.

### 1.2 Rôle de la BI dans l'entreprise

| Niveau | Décideur | Horizon | Exemple de question | Livrable |
|---|---|---|---|---|
| Stratégique | Direction | Trimestre, année | Quelles régions développer ? | Scorecard |
| Tactique | Managers | Semaine, mois | Quelle campagne ajuster ? | Dashboard analytique |
| Opérationnel | Équipes terrain | Heure, jour | Quelles commandes sont bloquées ? | Liste d'actions |

### 1.3 BI, Data Analytics, Data Science, Data Engineering

| Critère | BI | Data Analytics | Data Science | Data Engineering |
|---|---|---|---|---|
| Question type | Que se passe-t-il ? | Pourquoi ? | Que va-t-il se passer ? Que faire ? | Comment livrer la donnée de façon fiable ? |
| Méthodes | Modèle dimensionnel, KPI | Exploration, statistiques | ML, inférence, optimisation | Pipelines, stockage distribué, orchestration |
| Livrable | Rapports, modèles sémantiques | Analyses, recommandations | Modèles prédictifs | Tables, pipelines, plateformes |
| Outils fréquents | Power BI, Tableau, SQL | SQL, Python, Excel | Python, R, notebooks | SQL, Spark, dbt, Airflow, Fabric |
| Réussite | Adoption, chiffres fiables | Décision éclairée | Gain mesuré du modèle | Fraîcheur, disponibilité, coût |

Les frontières sont poreuses. **Exemple** sur le *churn* télécom : le Data Engineer livre l'historique des abonnés ; la BI suit le taux de résiliation ; l'analyste montre qu'il monte chez les clients ayant subi des coupures ; le Data Scientist prédit qui risque de partir.

On distingue aussi quatre niveaux d'analyse : **descriptif** (quoi), **diagnostique** (pourquoi), **prédictif** (quoi ensuite), **prescriptif** (que faire).

### 1.4 Cycle de vie d'un projet BI

```text
 Cadrage ─► Exigences ─► Audit des ─► Conception ─► ETL/ELT ─► Modèle et
   ▲        métier       sources      (architecture)            mesures
   │                                                              │
   └── Exploitation ◄── Déploiement ◄── Recette métier ◄── Restitution
       et évolution     + formation
```

| Phase | Livrable | Piège |
|---|---|---|
| Cadrage | Objectifs, sponsor, périmètre | Pas de propriétaire métier |
| Exigences | Matrice « questions × dimensions » et dictionnaire KPI | « Je veux tout voir » |
| Audit | Qualité, clés, volumes, fréquence | Découvrir les doublons en production |
| Conception | Grain, faits, dimensions, mode de stockage | Grain non défini |
| Réalisation | Pipelines, modèle, mesures, rapport | Logique métier dupliquée |
| Recette | Rapprochement avec la source de référence | Valider seulement l'esthétique |
| Exploitation | Supervision, accès, usage | Refresh en échec non surveillé |

**Cas professionnel** : avant de publier un rapport de CA, le rapprocher avec la comptabilité sur un mois clos et documenter tout écart (avoirs, taxes, devises, dates de facturation).

### 1.5 Architecture générale d'une solution BI

```text
 SOURCES           INGESTION        STOCKAGE                  SÉMANTIQUE      CONSOMMATION
┌─────────┐      ┌───────────┐   ┌───────────────────────┐   ┌────────────┐   ┌────────────┐
│ ERP CRM │      │ Pipelines │   │ Bronze : brut         │   │ Relations  │   │ Rapports   │
│ SQL API │ ───► │ CDC, batch│──►│ Silver : nettoyé      │──►│ Mesures    │──►│ Dashboards │
│ CSV XLSX│      │ streaming │   │ Gold   : modèle métier│   │ Sécurité   │   │ Excel, API │
└─────────┘      └───────────┘   └───────────────────────┘   └────────────┘   └────────────┘
        ◄────────── Gouvernance : catalogue, lignage, qualité, accès ──────────►
```

Le découpage **Bronze / Silver / Gold** (*medallion architecture*) est une convention d'organisation en couches, pas une obligation.

### 1.6 Sources de données

| Source | Nature | Forces | Points de vigilance |
|---|---|---|---|
| CSV | Texte délimité, sans types | Universel | Encodage, séparateur `;` ou `,`, décimales, dates |
| Excel | Classeur | Proche du métier | Cellules fusionnées, colonnes renommées à la main |
| Base SQL | Relationnelle | Typée, filtrable à la source | Charge sur la production, droits |
| API REST | HTTP + JSON/XML | Données à jour d'un SaaS | Pagination, quotas, authentification, schéma variable |
| ERP | Gestion intégrée (finance, stocks, achats) | Source de référence | Schéma complexe, codes métier |
| CRM | Relation client, opportunités | Pipeline commercial | Saisie incomplète, doublons de clients |

**Cas d'utilisation** : joindre les commandes de l'ERP aux opportunités du CRM exige une **clé client commune**. Sans référentiel client (*Master Data Management*), la consolidation est fausse.

```sql
-- Extraction utile : seulement les colonnes et la période nécessaires
SELECT o.order_id,          -- identifiant de commande
       o.order_date,        -- axe temporel
       o.customer_id,       -- clé vers la dimension client
       l.product_id,        -- clé vers la dimension produit
       l.quantity,          -- fait additif
       l.quantity * l.unit_price AS sales_amount   -- montant de la ligne
FROM   orders      AS o
JOIN   order_lines AS l ON l.order_id = o.order_id  -- descend au grain « ligne »
WHERE  o.order_date >= '2025-01-01';                -- filtre exécuté à la source
```

### 1.7 Reporting opérationnel vs stratégique

| | Opérationnel | Stratégique |
|---|---|---|
| Fraîcheur | Minutes à jour | Semaine, mois |
| Détail | Ligne, transaction | Agrégé, tendances |
| Action | Immédiate | Orientation, budget |
| Exemple | Colis en retard à traiter | Part de marché et marge par région |
| Risque | Surcharge d'alertes | Chiffres trop tardifs ou trop agrégés |

### 1.8 BI traditionnelle vs Modern BI

| | BI traditionnelle | Modern BI |
|---|---|---|
| Production | Équipe IT centrale | Libre-service encadré |
| Délai | Long | Itératif |
| Infrastructure | Souvent sur site, cubes | Cloud, stockage et calcul élastiques |
| Force | Contrôle et cohérence | Agilité et exploration |
| Risque | File d'attente des demandes | Prolifération de chiffres contradictoires |

✅ Le modèle **hub and spoke** combine les deux : une équipe centrale publie des modèles sémantiques certifiés, les métiers construisent leurs rapports dessus.

### 1.9 Data-driven decision making

**Définition** : décider en intégrant explicitement des preuves issues des données, en plus de l'expertise.

**Fonctionnement** : question → hypothèse → données → analyse → décision → **mesure de l'effet** (idéalement par test A/B).

**Exemple** : au lieu de « les promos marchent », comparer un groupe de magasins avec promotion à un groupe comparable sans promotion, sur la **marge** et pas seulement le volume.

**Limites** : données biaisées, corrélation prise pour causalité, et optimisation d'un indicateur au détriment de l'objectif (**loi de Goodhart**).

### 1.10 OLTP vs OLAP

**OLTP** (*Online Transaction Processing*) enregistre les opérations ; **OLAP** (*Online Analytical Processing*) les analyse.

| | OLTP | OLAP |
|---|---|---|
| Opérations | Insertions et mises à jour unitaires | Lectures et agrégations massives |
| Modèle | Normalisé (souvent 3NF) | Dimensionnel, dénormalisé |
| Stockage typique | En lignes | En colonnes |
| Historique | Limité, état courant | Long historique |
| Priorité | Intégrité, latence d'écriture (ACID) | Vitesse de lecture |
| Exemple | Valider un virement | Volume des virements par région sur 3 ans |

**Pourquoi le stockage en colonnes ?** Pour calculer `SUM(montant)`, le moteur ne lit que la colonne `montant`, qui se compresse bien car ses valeurs sont homogènes.

**Erreur fréquente** : lancer des agrégations lourdes sur la base de production et ralentir les caisses.

Opérations OLAP classiques : **slice** (fixer une dimension), **dice** (sous-cube sur plusieurs), **drill-down / roll-up** (détailler / agréger), **pivot** (permuter les axes).

### 1.11 Data Warehouse, Data Mart, Data Lake

| | Data Warehouse | Data Mart | Data Lake |
|---|---|---|---|
| Définition | Entrepôt intégré et historisé de l'entreprise | Sous-ensemble orienté domaine | Stockage de fichiers bruts à grande échelle |
| Données | Structurées, modélisées | Structurées, ciblées | Tous formats |
| Schéma | À l'écriture (*schema-on-write*) | À l'écriture | À la lecture (*schema-on-read*) |
| Utilisateurs | BI, analystes | Un métier | Data Engineers, Data Scientists |
| Risque | Coût, délai d'évolution | Silos incohérents | « Marécage » sans catalogue |
| Exemple | Ventes + finance + RH intégrées | Mart marketing | Logs web, images, JSON |

Le **Lakehouse** combine fichiers ouverts et fonctionnalités de table (transactions, schéma), par exemple avec le format Delta Lake, utilisé par Microsoft Fabric.

**Approches de conception** : **Kimball** (marts dimensionnels reliés par des dimensions conformes, *bottom-up*) ; **Inmon** (entrepôt d'entreprise normalisé puis marts, *top-down*) ; **Data Vault** (hubs, links, satellites pour l'auditabilité).

**À retenir** : l'OLTP fait tourner l'activité ; le warehouse conserve une vérité intégrée ; le mart la sert à un métier ; le lake conserve la matière brute.

---

<a id="p2"></a>
# PARTIE 2 — Power BI

<a id="s2"></a>
## 2. Présentation et architecture de Power BI

### 2.1 Qu'est-ce que Power BI ?

**Définition.** La plateforme de BI de Microsoft : préparation des données (Power Query), modélisation (moteur tabulaire), calcul (DAX), visualisation et diffusion. Elle fait partie de **Microsoft Fabric**, plateforme de données plus large (lakehouse, warehouse, pipelines, temps réel, OneLake).

**Objectif.** Permettre à des analystes de construire des modèles réutilisables et de les diffuser de manière sécurisée.

**Limites** : moins libre qu'une bibliothèque de code pour les graphiques sur mesure ; DAX demande un réel apprentissage ; le partage dépend des licences.

### 2.2 Les composants

| Composant | Rôle | Remarques |
|---|---|---|
| **Power BI Desktop** | Application Windows gratuite de création (`.pbix`, projet `.pbip`) | Pas de version native macOS |
| **Power BI Service** | SaaS : publication, partage, refresh, sécurité, dashboards, applications | Édition web de rapports et de modèles |
| **Power BI Mobile** | Consultation, alertes, mise en page téléphone | Pas un outil de modélisation |
| **Power BI Report Server** | Portail de rapports **sur site** | Fonctionnalités plus restreintes que le Service |
| **Gateway** | Pont chiffré entre le cloud et les sources privées | Voir [3.7](#gateway) |

⚠️ **Report Server** : il héberge des rapports Power BI et des rapports paginés (RDL), mais n'offre pas tout le Service (pas de dashboards Power BI ni d'applications, par exemple). À partir de SQL Server 2025, il remplace SQL Server Reporting Services comme solution de reporting sur site de Microsoft. Utilisez la version de Desktop **optimisée pour Report Server** pour y publier. Les droits dépendent de la licence SQL Server ou de la capacité réservée.

### 2.3 Licences

⚠️ Tarifs publics en dollars, engagement annuel, constatés fin 2026 ; ils varient selon pays, contrat et devise.

| Licence | Usage | Points clés |
|---|---|---|
| **Fabric Free** | Contenu personnel | Peut consulter le contenu partagé hébergé sur une capacité **F64 ou plus** (rôle Viewer) |
| **Pro** (≈ 14 $/utilisateur/mois) | Publier, partager, collaborer | Modèle jusqu'à 1 Go, 8 refresh planifiés/jour en capacité partagée |
| **Premium Per User** (≈ 24 $) | Fonctions avancées par utilisateur | Modèles jusqu'à 100 Go, 48 refresh/jour ; les lecteurs d'un espace PPU ont besoin de PPU |
| **Capacité Fabric (F SKU)** | Puissance de calcul mutualisée | En dessous de F64, chaque lecteur a besoin de Pro ou PPU. Les auteurs gardent une licence Pro/PPU |

Les anciennes capacités **Premium P** sont en cours de remplacement par les capacités Fabric.

### 2.4 Architecture globale

```text
                                ┌──────────────── Power BI Service / Fabric ───────────────┐
 ┌──────────────┐   Publier     │  Workspace                                               │
 │ PBI Desktop  │──────────────►│   ├─ Modèle sémantique ◄── refresh / DirectQuery         │
 │ Power Query  │               │   ├─ Rapports (pages, visuels)                           │
 │ Modèle + DAX │               │   ├─ Dashboards (tuiles épinglées)                       │
 │ Rapport      │               │   └─ Dataflows                                           │
 └──────┬───────┘               │              │                                           │
        │                       │              ▼                                           │
        │                       │         Application (audiences) ──► Web, Mobile, Teams   │
        │                       └──────────────┬───────────────────────────────────────────┘
        ▼                                      │ requêtes
   Sources cloud                        ┌──────▼──────┐
                                        │   Gateway   │──► Sources sur site / réseau privé
                                        └─────────────┘
```

Quand un utilisateur ouvre une page : chaque visuel génère une **requête DAX** → le modèle sémantique l'exécute (en mémoire, ou en la traduisant pour la source) → le visuel affiche le résultat.

### 2.5 Rapport, dashboard, modèle sémantique

Le terme **dataset** a été renommé **semantic model** (modèle sémantique).

| | Modèle sémantique | Rapport | Dashboard |
|---|---|---|---|
| Contient | Tables, relations, mesures, rôles | Pages de visuels | Tuiles |
| Nombre de pages | — | Une ou plusieurs | **Une** |
| Sources | Plusieurs sources de données | **Un** modèle | Tuiles de plusieurs rapports/modèles |
| Créé dans | Desktop ou Service | Desktop ou Service | **Service uniquement** |
| Interactivité | — | Filtres, segments, drill | Limitée ; clic vers le rapport |
| Alertes sur données | — | Non (au sens des tuiles) | Oui, sur certaines tuiles (carte, jauge, KPI) |

⚠️ Dans le langage courant, « dashboard » désigne souvent une page de rapport. En entretien, précisez la distinction Power BI.

✅ **Un modèle, plusieurs rapports légers** (*thin reports*) connectés à ce modèle : les définitions restent uniques.

### 2.6 Espaces de travail (Workspaces)

**Définition** : conteneur collaboratif d'éléments, avec des rôles.

| Action | Viewer | Contributor | Member | Admin |
|---|---|---|---|---|
| Consulter | ✔ | ✔ | ✔ | ✔ |
| Créer et modifier le contenu | ✘ | ✔ | ✔ | ✔ |
| Publier/mettre à jour l'application | ✘ | Selon réglage | ✔ | ✔ |
| Ajouter des utilisateurs | ✘ | ✘ | Rôles égaux ou inférieurs | ✔ |
| Supprimer l'espace | ✘ | ✘ | ✘ | ✔ |
| Soumis à la RLS | **Oui** | Non | Non | Non |

**Mon espace de travail** est personnel : ne l'utilisez pas pour du contenu d'entreprise.

✅ Séparez **Développement / Test / Production** (⚠️ les *deployment pipelines* exigent PPU ou une capacité) et attribuez les rôles à des **groupes** Microsoft Entra ID.

### 2.7 Applications, publication et partage

Une **application** (*app*) est la version packagée et en lecture du contenu d'un workspace, avec navigation et **audiences**. Les modifications ne sont visibles des lecteurs qu'après **mise à jour de l'application**.

| Mode de diffusion | Usage | Précaution |
|---|---|---|
| Application | Diffusion large et stable | Méthode recommandée |
| Accès au workspace | Co-construction | Trop de droits si utilisé pour de simples lecteurs |
| Partage d'un élément / lien | Besoin ponctuel | Droits difficiles à suivre |
| Teams, SharePoint Online | Intégration au travail quotidien | Les droits Power BI restent nécessaires |
| Intégration (*Embedded*) | Application métier | Licences et authentification spécifiques |
| **Publier sur le web** | Données **publiques** uniquement | ❌ Accessible à tout Internet, sans authentification |

**Publication** : Desktop → *Accueil → Publier* → choisir le workspace → configurer identifiants, gateway et refresh → vérifier la sécurité → mettre à jour l'application.

**Erreurs fréquentes** : écraser un modèle utilisé par d'autres rapports sans analyse d'impact ; donner le rôle Member à des lecteurs (RLS contournée).

**À retenir** : le **modèle** porte la vérité, le **rapport** la présente, le **workspace** l'organise, l'**application** la distribue.

---

<a id="s3"></a>
## 3. Connexion et acquisition des données

### 3.1 CSV, Excel, JSON

```m
let
    // Lit le fichier : séparateur ;, encodage UTF-8 (65001)
    Source = Csv.Document(File.Contents("C:\data\ventes.csv"),
                          [Delimiter = ";", Encoding = 65001, QuoteStyle = QuoteStyle.Csv]),
    // La première ligne devient l'en-tête
    Entetes = Table.PromoteHeaders(Source, [PromoteAllScalars = true]),
    // Typage explicite avec culture française (31/12/2026 ; 1 234,50)
    Types = Table.TransformColumnTypes(Entetes,
              {{"Date", type date}, {"Montant", Currency.Type}}, "fr-FR")
in
    Types
```

```m
let
    Classeur = Excel.Workbook(File.Contents("C:\data\budget.xlsx"), null, true),
    // Cibler un Tableau Excel nommé est plus robuste qu'une plage de feuille
    Tableau = Classeur{[Item = "tblBudget", Kind = "Table"]}[Data]
in
    Tableau
```

```m
let
    Json = Json.Document(File.Contents("C:\data\clients.json")),   // liste d'enregistrements
    EnTable = Table.FromRecords(Json),                              // un record = une ligne
    // Déplie l'objet imbriqué « adresse »
    Adresse = Table.ExpandRecordColumn(EnTable, "adresse", {"ville", "pays"})
in
    Adresse
```

✅ Pour des fichiers partagés, préférez **SharePoint / OneDrive** à un chemin `C:\` : le Service y accède sans gateway. Pour des fichiers mensuels de même structure, utilisez le connecteur **Dossier** et la combinaison de fichiers.

### 3.2 Bases SQL

```m
let
    Source = Sql.Database(ServerName, DatabaseName),          // deux paramètres Power Query
    Ventes = Source{[Schema = "dbo", Item = "vw_Sales"]}[Data], // une vue dédiée à la BI
    Recent = Table.SelectRows(Ventes, each [OrderDate] >= #date(2025, 1, 1))  // repliable
in
    Recent
```

✅ Exposez des **vues** : elles isolent le modèle des changements de schéma. Utilisez un compte en **lecture seule**.

### 3.3 API

```m
let
    Source = Json.Document(
        Web.Contents(
            "https://api.exemple.com",                 // base FIXE (exigée par le refresh cloud)
            [
                RelativePath = "v1/orders",            // partie variable du chemin
                Query = [page = "1", size = "500"],    // paramètres d'URL
                Timeout = #duration(0, 0, 2, 0)        // 2 minutes
            ])),
    Table1 = Table.FromRecords(Source[data])
in
    Table1
```

Pagination :

```m
let
    GetPage = (n as number) as list =>
        Json.Document(Web.Contents("https://api.exemple.com",
            [RelativePath = "v1/orders", Query = [page = Number.ToText(n)]]))[data],
    // Génère les pages tant que la réponse n'est pas vide
    Pages = List.Generate(
        () => [n = 1, rows = GetPage(1)],          // état initial
        each not List.IsEmpty([rows]),             // condition de poursuite
        each [n = [n] + 1, rows = GetPage([n] + 1)],
        each [rows]),                              // valeur produite
    Lignes = Table.FromRecords(List.Combine(Pages))
in
    Lignes
```

`api.exemple.com` est fictif. Ne codez jamais un jeton en dur ; pour des API volumineuses, ingérez d'abord dans un entrepôt.

### 3.4 Modes de stockage et de connexion

#### Import

**Définition / fonctionnement** : les données sont copiées et compressées dans le moteur **VertiPaq**. Les requêtes s'exécutent en mémoire ; les données datent du dernier refresh.
**Avantages** : très rapide, toutes les fonctions de modélisation et DAX.
**Limites** : fraîcheur liée au refresh, taille du modèle limitée par la licence.
**Usage** : choix **par défaut**.

#### DirectQuery

**Fonctionnement** : le modèle ne stocke que les métadonnées ; chaque interaction génère des requêtes (souvent SQL) envoyées à la source.
**Avantages** : données fraîches, volumes très grands, sécurité possible à la source (SSO).
**Limites** : performances dépendantes de la source, transformations et fonctions restreintes, charge multipliée par visuel et utilisateur, limite d'un million de lignes retournées par requête source (réglable au-delà sur certaines capacités).
✅ Index ou stockage colonne, schéma en étoile, peu de visuels par page, bouton **Appliquer** sur les filtres.

#### Direct Lake (⚠️ Microsoft Fabric, capacité requise)

**Fonctionnement** : le moteur charge à la demande les colonnes des tables **Delta** de OneLake directement en mémoire, sans import complet. Le « refresh » est un **framing** : une mise à jour des métadonnées vers la dernière version des fichiers.

| Variante | Comportement |
|---|---|
| Direct Lake **sur OneLake** | **Pas de repli** DirectQuery ; compatible avec la sécurité OneLake et les modèles composites |
| Direct Lake **sur point de terminaison SQL** | Peut **se replier en DirectQuery** (vue SQL, sécurité SQL granulaire, dépassement de garde-fous), si le repli est activé |

**Limite** : la préparation des données doit être faite en amont ; la qualité des fichiers Delta (compaction) influence les performances.

#### Live Connection

**Fonctionnement** : le rapport se connecte à un modèle **existant** (Power BI, Analysis Services). Rien n'est modélisé localement ; modèle et sécurité sont à la source.
**Usage** : réutiliser un modèle certifié. Un **modèle composite** (DirectQuery sur un modèle publié) permet ensuite d'y ajouter des tables locales.

#### Comparaison

| Critère | Import | DirectQuery | Direct Lake | Live Connection |
|---|---|---|---|---|
| Données stockées dans le modèle | Oui | Non | Chargées à la demande depuis OneLake | Dans le modèle distant |
| Fraîcheur | Dernier refresh | À la requête (caches possibles) | Dernier framing | Selon le modèle distant |
| Vitesse | Excellente | Variable | Proche de l'Import | Selon le modèle distant |
| Power Query | Complet | Limité (repliable) | Non, préparation en amont | Aucun |
| Modélisation locale | Complète | Étendue avec limites | Selon variante | Mesures de rapport seulement |
| Cas type | La majorité | Quasi temps réel, très gros volumes | Lakehouse/warehouse Fabric | Modèle d'entreprise |

**Modèle composite** : mélange de modes. Le mode **Dual** (table à la fois importée et interrogeable en DirectQuery) convient aux dimensions partagées. Les **agrégations** répondent aux requêtes résumées depuis une table importée, le détail restant en DirectQuery.

```text
Choisir un mode
 Modèle certifié existant ?  ── oui ─► Live Connection
        │ non
 Données en Delta dans Fabric et gros volume ? ── oui ─► Direct Lake
        │ non
 Fraîcheur inférieure au refresh possible, ou volume non importable ? ── oui ─► DirectQuery
        │ non
        └─► Import
```

### 3.5 Actualisation (Refresh)

| Type | Effet |
|---|---|
| À la demande / planifié | Recharge les données d'un modèle Import |
| Incrémental | Ne recharge que les partitions récentes (voir [24.8](#incremental)) |
| Framing (Direct Lake) | Pointe vers la nouvelle version Delta |
| Cache de tuiles | Met à jour les tuiles en DirectQuery/Live |
| Refresh de page / automatique | Réinterroge les visuels en DirectQuery (fréquence bornée par la capacité) |

⚠️ En capacité partagée : **8** refresh planifiés par jour ; en PPU ou capacité : **48** via l'interface. Un refresh complet peut temporairement demander environ le double de la mémoire du modèle. Activez les **notifications d'échec**.

**Causes d'échec classiques** : identifiants expirés, gateway hors ligne, colonne renommée, délai dépassé, mémoire insuffisante, erreur de type, **source dynamique** non prise en charge (URL construite par concaténation).

<a id="gateway"></a>
### 3.6 Gateway

**Définition** : logiciel qui relaie les requêtes du cloud vers des sources non accessibles publiquement, par connexion **sortante** chiffrée.

| | Mode personnel | Mode standard (entreprise) | Gateway de réseau virtuel |
|---|---|---|---|
| Utilisateurs | Un seul | Plusieurs | Plusieurs |
| Refresh Import | ✔ | ✔ | ✔ |
| DirectQuery / Live sur site | ✘ | ✔ | Sources d'un réseau Azure |
| Administration | Faible | Centralisée, cluster possible | Service managé (⚠️ capacité requise) |

✅ Machine dédiée toujours allumée, proche des données, en **cluster** pour la haute disponibilité, mises à jour régulières.

### 3.7 Identifiants et connexions

- Les identifiants sont configurés **séparément** dans Desktop et dans le Service ; ils ne sont pas à écrire dans le code M.
- Méthodes : OAuth2 (Entra ID), Windows, Basic, clé API, principal de service, identité de workspace selon le connecteur.
- **Niveaux de confidentialité** (*Public, Organizational, Private*) : ils empêchent d'envoyer des données d'une source vers une autre lors d'un pliage. Une mauvaise configuration cause l'erreur *Formula.Firewall*. Ne les désactivez pas sans analyse.
- **SSO en DirectQuery** : la source reçoit l'identité du lecteur et peut appliquer sa propre sécurité.

**Bonnes pratiques de connexion** : paramètres pour serveur/base/environnement ; comptes de service gérés par l'équipe (jamais le compte personnel d'un salarié) ; moindre privilège ; filtrer à la source ; documenter propriétaire et fréquence de chaque source.

---

<a id="s4"></a>
## 4. Construction de rapports Power BI

### 4.1 Interface Desktop

| Zone | Rôle |
|---|---|
| Vue **Rapport** | Canevas des pages |
| Vue **Données/Table** | Inspecter les lignes, créer des colonnes |
| Vue **Modèle** | Relations, propriétés |
| Vue **Requêtes DAX** | Écrire et tester des requêtes `EVALUATE` |
| Volets Données, Visualisations (création/format), Filtres | Construction |

### 4.2 Créer un visuel : le mécanisme

Les champs placés en **axe/légende/lignes** définissent les **groupes** (contexte de filtre) ; les champs en **valeurs** sont des **agrégations** ou des mesures calculées dans chaque groupe.

✅ Créez des **mesures explicites** (`CA = SUM(...)`) plutôt que de glisser des colonnes numériques : la définition est centralisée et réutilisable.

**Visual calculations** : calculs DAX définis **sur un visuel** (cumul, variation entre lignes) au lieu du modèle, par exemple `Cumul = RUNNINGSUM ( [CA] )`. Ils sont disponibles de façon générale en 2026. Utilisez-les pour un besoin propre à un visuel ; un KPI officiel reste une mesure du modèle.

### 4.3 Filtres et segments

| Niveau | Portée | Exemple |
|---|---|---|
| Visuel | Un visuel | Top 10 produits |
| Page | Tous les visuels de la page | Région = Nord |
| Rapport (toutes les pages) | Tout le rapport | Exclure les données de test |
| Extraction (*drill-through*) | Page cible | Le client sélectionné |
| Segment (*slicer*) | Page, ou synchronisé entre pages | Choix de l'année |

Types de filtres : basique, avancé (contient, supérieur à), **Top N**, date relative.
⚠️ Un filtre **n'est pas une sécurité** : utilisez la RLS.

✅ Affichez la période et les filtres actifs ; proposez un bouton de réinitialisation.

### 4.4 Interactions entre visuels

*Format → Modifier les interactions* : **Filtrer** (ne montre que la sélection), **Mettre en surbrillance** (la sélection sur fond du total), **Aucune**. Désactivez l'interaction qui viderait une carte de total censée servir de repère.

### 4.5 Drill-down et Drill-through

| | Drill-down | Drill-through |
|---|---|---|
| Action | Descendre dans une hiérarchie **du même visuel** | Aller vers **une autre page** filtrée |
| Exemple | Année → Trimestre → Mois | Clic droit sur un client → fiche client |
| Réglage | Plusieurs champs sur l'axe | Champ dans la zone « extraction » de la page cible |

✅ Ajoutez un bouton Retour et un titre dynamique :

```dax
Titre Fiche =
"Fiche magasin : "                                    -- libellé fixe
    & SELECTEDVALUE ( DimStore[City], "Tous" )        -- valeur unique, sinon "Tous"
```

### 4.6 Tooltips, bookmarks, navigation

- **Info-bulle de page** : une petite page dédiée s'affiche au survol, filtrée par le point survolé. Gardez-la légère (elle lance ses propres requêtes).
- **Signets** (*bookmarks*) : mémorisent un état (filtres, visibilité, tri). Usage : basculer graphique/tableau, réinitialiser, raconter une histoire. Réglez les options *Données / Affichage / Page active* selon l'intention, et nommez les objets dans le volet Sélection.
- **Navigation** : boutons et navigateur de pages ; en mode édition Desktop, le clic sur un bouton exige `Ctrl`.

### 4.7 Paramètres de champs (Field Parameters)

**Définition** : table de paramètres qui permet à l'utilisateur de changer la **mesure ou la dimension** affichée.

```dax
Choix Mesure = {
    ( "Chiffre d'affaires", NAMEOF ( [CA] ),          0 ),  -- libellé, champ, ordre
    ( "Marge brute",        NAMEOF ( [Marge Brute] ), 1 ),
    ( "Commandes",          NAMEOF ( [Nb Commandes] ),2 )
}
```

Créez-le via *Modélisation → Nouveau paramètre → Champs* (l'interface ajoute les métadonnées nécessaires ; écrire seulement le DAX ne suffit pas). **Limite** : formats hétérogènes à gérer, et non pris en charge dans certains scénarios de connexion dynamique.

À ne pas confondre avec les **paramètres numériques** (*what-if*) et les **calculation groups** (appliquer un même calcul, tel YTD, à plusieurs mesures).

### 4.8 Mise en forme conditionnelle

Couleurs de fond, police, barres de données, icônes, URL ; pilotées par des règles, un dégradé ou **une mesure** :

```dax
Couleur Atteinte =
SWITCH (
    TRUE (),                               -- évalue les conditions dans l'ordre
    ISBLANK ( [Atteinte %] ), BLANK (),    -- pas d'objectif : pas de couleur
    [Atteinte %] >= 1,    "#0072B2",       -- objectif atteint (bleu)
    [Atteinte %] >= 0.9,  "#E69F00",       -- proche (orange)
    "#D55E00"                              -- en retard (vermillon)
)
```

### 4.9 Thèmes, export, publication

```json
{
  "name": "Corporate accessible",
  "dataColors": ["#0072B2", "#E69F00", "#009E73", "#CC79A7", "#56B4E9", "#D55E00"],
  "background": "#FFFFFF",
  "foreground": "#1F1F1F",
  "tableAccent": "#0072B2"
}
```

`dataColors` définit la palette des séries. Importez via *Affichage → Thèmes*.

Exports : **PDF**, **PowerPoint**, données d'un visuel (CSV/XLSX, selon les droits), **Analyser dans Excel**, rapports **paginés** pour des documents imprimables de nombreuses pages. ⚠️ Les administrateurs peuvent restreindre ces exports.

⚠️ **Fonctionnalités à connaître** : le visuel **Q&A** est retiré fin 2026 (Microsoft oriente vers Copilot, qui exige une capacité payante) ; les anciens visuels cartographiques Bing sont remplacés par **Azure Maps**.

### 4.10 Exemples de rapports professionnels

```text
Rapport « Pilotage commercial »
 P1 Synthèse    : 4 cartes (CA, marge %, commandes, atteinte) + tendance 13 mois + écart par magasin
 P2 Produits    : barres triées, matrice catégorie > produit, nuage volume × marge
 P3 Clients     : actifs, nouveaux, récurrents ; top 20
 P4 Détail      : page d'extraction « fiche magasin »

Rapport « Service client »
 P1 Temps réel  : tickets ouverts, SLA en risque, file par priorité
 P2 Tendance    : délai médian, réouvertures, satisfaction
 P3 Causes      : Pareto des motifs
```

**Erreurs fréquentes** : 20 visuels par page ; segments partout ; couleurs sans signification ; titres génériques (« Somme de Montant par Ville »).

**À retenir** : un rapport est un **outil de réponse à des questions**, pas une galerie de visuels.

---

<a id="p3"></a>
# PARTIE 3 — Power Query et transformation des données

<a id="s5"></a>
## 5. Fondamentaux de Power Query

### 5.1 Définition et rôle

**Définition** : moteur de connexion et de préparation des données présent dans Power BI, Excel, les dataflows et d'autres services. Son langage est **M**.
**Objectif** : rendre la préparation **répétable, traçable et automatisable**.
**Fonctionnement** : chaque clic génère une étape M ; au refresh, la requête entière est réévaluée.
**Exemple** : importer 12 CSV mensuels, les empiler, typer, dédoublonner, charger.
**Limites** : pas conçu pour remplacer une plateforme de traitement massif ; une logique partagée par plusieurs modèles doit remonter dans la source, un dataflow ou l'entrepôt.
**Erreur fréquente** : modifier manuellement le fichier source au lieu d'ajouter une étape.
**À retenir** : on ne corrige pas les données, on **décrit la recette** qui les corrige.

### 5.2 ETL et ELT

| | ETL | ELT |
|---|---|---|
| Ordre | Extraire → Transformer → Charger | Extraire → Charger → Transformer |
| Calcul | Moteur intermédiaire | Dans l'entrepôt/lakehouse |
| Brut conservé | Pas nécessairement | Oui, en général |
| Outils | Power Query, SSIS | SQL, dbt, Spark, Fabric |

Power Query vers un modèle Import est un **ETL**. Quand le pliage délègue les transformations à la base, la transformation s'exécute en réalité à la source.

**Principe de Roche** : transformer les données **le plus en amont possible, et aussi en aval que nécessaire**.

### 5.3 Architecture

```text
Source ─► Connecteur ─► Requête M (étapes) ─► Moteur d'évaluation (« mashup »)
              │                                   │
              └──◄── partie repliée (SQL) ◄───────┤
                                                  └─► reste exécuté localement ─► Modèle
```

M est **paresseux** (*lazy*) : une expression n'est évaluée que si son résultat est nécessaire. L'aperçu de l'éditeur porte sur un échantillon de lignes : activez le **profil de colonne sur l'ensemble des données** avant de conclure à l'absence d'erreurs.

### 5.4 Éditeur et étapes appliquées

L'éditeur comprend : liste des **requêtes**, **aperçu**, **barre de formule**, **Paramètres de requête** avec les **Applied Steps**, et l'**Éditeur avancé**.

Chaque étape référence en général la précédente. Renommez-les (`FiltrerAnnéeCourante` plutôt que `Lignes filtrées1`), documentez par des commentaires, et attention : insérer ou supprimer une étape au milieu peut casser les suivantes.

### 5.5 Power Query vs DAX

| | Power Query (M) | DAX |
|---|---|---|
| Moment | **Au refresh** (avant chargement) | Colonnes/tables : au refresh ; mesures : **à la requête** |
| Rôle | Façonner les tables | Calculer selon le contexte d'analyse |
| Exemple | Séparer « Nom Prénom » | Marge % selon le filtre |
| Réagit aux segments | Non | Mesures : oui |

---

<a id="s6"></a>
## 6. Transformations de données

Dans les extraits, `Source` désigne la table à l'étape précédente ; chaque ligne est une **étape** à placer dans un `let … in`.

### 6.1 Changer les types

| Avant (texte) | Après |
|---|---|
| `"15/01/2026"`, `"1 250,5"` | date `2026-01-15`, nombre `1250.5` |

```m
Types = Table.TransformColumnTypes(Source,
    {{"DateVente", type date}, {"Montant", Currency.Type}, {"CodePostal", type text}},
    "fr-FR")          // culture d'INTERPRÉTATION du texte source
```

✅ Codes (postaux, clients) en **texte** pour conserver les zéros. `Currency.Type` = décimal fixe (4 décimales), adapté aux montants.
❌ Se fier au type `any` ou à la détection automatique sur les 200 premières lignes.

### 6.2 Supprimer les doublons

| Avant | | Après | |
|---|---|---|---|
| ID | Ville | ID | Ville |
| 1 | Rabat | 1 | Rabat |
| 1 | Rabat | 2 | Fès |
| 2 | Fès | | |

```m
SansDoublons = Table.Distinct(Source, {"ID"})   // unicité jugée sur ID seulement
```

⚠️ Si les lignes d'un même ID diffèrent, laquelle garder ? Définissez la règle (la plus récente) et ne comptez pas sur un simple tri préalable, qui n'est pas garanti :

```m
DernierParClient = Table.Group(Source, {"ID"},
    {{"Ligne", each Table.Max(_, "DateMaj"), type record}})   // ligne la plus récente par ID
```

Développez ensuite la colonne `Ligne`. M distingue la casse : `"ABC"` ≠ `"abc"`, alors que le modèle Power BI ne la distingue pas par défaut. Normalisez avant.

### 6.3 Supprimer les valeurs nulles

| Avant : Montant | Après |
|---|---|
| 100, `null`, 250 | 100, 250 |

```m
SansNull = Table.SelectRows(Source, each [Montant] <> null and [Montant] <> "")
```

❌ Supprimer systématiquement : un `null` peut signifier *inconnu*, *non applicable* ou *pas encore arrivé*. `null` n'est pas `0`.

### 6.4 Remplacer des valeurs

| Avant | Après |
|---|---|
| `Casa`, `CASABLANCA`, `null` | `Casablanca`, `Casablanca`, `Non renseigné` |

```m
Normalise = Table.TransformColumns(Source,
    {{"Ville", each if _ = null then "Non renseigné"
                    else if List.Contains({"casa","casablanca"}, Text.Lower(Text.Trim(_)))
                    then "Casablanca" else Text.Trim(_), type text}})
```

Pour un remplacement simple : `Table.ReplaceValue(Source, null, 0, Replacer.ReplaceValue, {"Remise"})`. Pour de nombreuses variantes, utilisez une **table de correspondance** jointe.

### 6.5 Filtrer les lignes

Avant : années 2023 à 2026 → Après : 2025 et 2026.

```m
Filtre = Table.SelectRows(Source,
    each [DateVente] >= #date(2025,1,1) and [Statut] <> "Annulée")
```

✅ Filtrez **tôt** : moins de données, et le filtre est généralement repliable.

### 6.6 Trier

Avant : 30, 10, 20 → Après : 30, 20, 10.

```m
Trie = Table.Sort(Source, {{"Montant", Order.Descending}})
```

Le tri n'a aucun effet sur l'ordre d'affichage des visuels (réglé dans le rapport) et coûte cher sur de gros volumes. Ne triez que si une logique en dépend.

### 6.7 Split Column

| Avant : Client | Après : Prénom / Nom |
|---|---|
| `Salma Alaoui` | `Salma` / `Alaoui` |

```m
Scinde = Table.SplitColumn(Source, "Client",
    Splitter.SplitTextByEachDelimiter({" "}, QuoteStyle.None, false),  // au 1er espace
    {"Prenom", "Nom"})
```

⚠️ Les noms composés cassent les règles naïves : contrôlez les cas limites. On peut aussi scinder **en lignes** (liste de tags → une ligne par tag), ce qui change le grain.

### 6.8 Merge Columns

| Avant : Ville / Pays | Après : Lieu |
|---|---|
| `Rabat` / `Maroc` | `Rabat, Maroc` |

```m
Fusion = Table.CombineColumns(Source, {"Ville", "Pays"},
    Combiner.CombineTextByDelimiter(", ", QuoteStyle.None), "Lieu")
```

Avec des `null`, préférez `Text.Combine({[Ville], [Pays]}, ", ")`, qui les ignore. ❌ Ne confondez pas avec **Merge Queries** (jointure).

### 6.9 Unpivot et Pivot

**Unpivot** transforme des colonnes en lignes : c'est la transformation clé pour les fichiers « budget ».

| Avant | Jan | Fév | | Après : Magasin | Mois | Montant |
|---|---|---|---|---|---|---|
| S1 | 2500 | 2000 | → | S1 | Jan | 2500 |
| S2 | 7500 | 6000 | | S1 | Fév | 2000 |
| | | | | S2 | Jan | 7500 |
| | | | | S2 | Fév | 6000 |

```m
Depivote = Table.UnpivotOtherColumns(Source, {"Magasin"}, "Mois", "Montant")
```

`UnpivotOtherColumns` absorbera automatiquement une future colonne `Mar`.

**Pivot** fait l'inverse :

```m
Pivote = Table.Pivot(Source, List.Distinct(Source[Mois]), "Mois", "Montant", List.Sum)
// valeurs distinctes → en-têtes ; List.Sum agrège s'il y a plusieurs lignes
```

### 6.10 Group By

| Avant : lignes | | Après | |
|---|---|---|---|
| O1 / 8000, O1 / 300, O2 / 4000 | → | O1 : 8300, 2 lignes | O2 : 4000, 1 ligne |

```m
Groupe = Table.Group(Source, {"OrderID"},
    {{"Total",  each List.Sum([SalesAmount]), Currency.Type},  // somme du groupe
     {"Lignes", each Table.RowCount(_), Int64.Type}})          // _ = sous-table du groupe
```

⚠️ Agréger **détruit le détail** : ne le faites que si le grain cible est acté.

### 6.11 Merge Queries (jointures)

| Ventes | | Produits | | Résultat |
|---|---|---|---|---|
| P1, 8000 | + | P1, Laptop | → | P1, 8000, Laptop |
| P9, 100 | | P2, Souris | | P9, 100, `null` |

```m
Jointure = Table.NestedJoin(Ventes, {"ProductKey"}, Produits, {"ProductKey"},
                            "P", JoinKind.LeftOuter),
Etendu   = Table.ExpandTableColumn(Jointure, "P", {"Product"})   // choisit les colonnes
```

| `JoinKind` | Lignes conservées |
|---|---|
| `LeftOuter` / `RightOuter` | Toutes à gauche / à droite |
| `Inner` | Seulement les correspondances |
| `FullOuter` | Toutes |
| `LeftAnti` / `RightAnti` | Sans correspondance (contrôle qualité) |

⚠️ Une clé dupliquée côté droit **multiplie les lignes** et gonfle le CA. Contrôlez le nombre de lignes avant/après. La correspondance approximative (*fuzzy*) doit être validée manuellement.

### 6.12 Append Queries

| Ventes2025 | Ventes2026 | Résultat |
|---|---|---|
| 3 lignes | 4 lignes | 7 lignes |

```m
Union = Table.Combine({Ventes2025, Ventes2026})   // alignement par NOM de colonne
```

Une colonne absente d'un côté est remplie de `null` : un `Montant` renommé `Amount` crée deux colonnes à moitié vides.

| Merge | Append |
|---|---|
| Ajoute des **colonnes** (JOIN) | Ajoute des **lignes** (UNION ALL) |

### 6.13 Conditional Column et Custom Column

| Avant : Montant | Après : Segment |
|---|---|
| 300, 4000, 8000 | Petit, Moyen, Grand |

```m
Segment = Table.AddColumn(Source, "Segment",
    each if [Montant] = null then "Inconnu"      // traiter null en premier
         else if [Montant] < 1000 then "Petit"
         else if [Montant] < 5000 then "Moyen"
         else "Grand", type text)
```

| Avant : CA / Coût | Après : Marge |
|---|---|
| 8000 / 6000 | 2000 |

```m
Marge = Table.AddColumn(Source, "Marge",
    each [SalesAmount] - [CostAmount], Currency.Type)   // donner le type évite "any"
```

⚠️ `null` se propage : `null - 5` vaut `null`, et `if null > 0` provoque une erreur. ❌ Ne calculez pas des **ratios** ligne par ligne pour les sommer ensuite : utilisez une mesure DAX.

### 6.14 Gestion des erreurs

| Avant : Qté (texte) | Après |
|---|---|
| `"5"`, `"abc"` | 5, `null` + motif |

```m
Sur = Table.AddColumn(Source, "QteNum", each
        let r = try Number.FromText([Qte]) in       // r : enregistrement de résultat
        if r[HasError] then null else r[Value], type nullable number),
Motif = Table.AddColumn(Sur, "Erreur", each
        try (let x = Number.FromText([Qte]) in null) otherwise "Qte non numérique", type text)
```

Autres outils : `Table.ReplaceErrorValues`, `Table.RemoveRowsWithErrors`, `Table.SelectRowsWithErrors`.
✅ Isolez les rejets dans une **table de qualité** plutôt que de les supprimer silencieusement.

### 6.15 Dates et heures

| Avant | Après |
|---|---|
| `2026-02-28T23:30:00Z` | date UTC 2026-02-28 ; heure locale selon le fuseau |

```m
Dt     = DateTimeZone.FromText("2026-02-28T23:30:00Z"),
Utc    = DateTimeZone.ToUtc(Dt),                 // référence stable
Jour   = Date.From(DateTimeZone.RemoveZone(Utc)),// date seule
FinM   = Date.EndOfMonth(Jour),                  // 2026-02-28
Delai  = Duration.Days(#date(2026,3,2) - Jour)   // 2
```

✅ Séparez la **date** et l'**heure** en deux colonnes (forte baisse de cardinalité). ⚠️ `DateTime.LocalNow()` renvoie l'heure de la machine d'exécution : dans le Service, c'est généralement UTC. Attention aux changements d'heure.

### 6.16 Nettoyage de texte

| Avant | Après |
|---|---|
| `"  sALMA   aLAOUI "` | `"Salma Alaoui"` |

```m
Propre = Table.TransformColumns(Source, {{"Nom", each
    Text.Proper(                                   // initiales en majuscule
      Text.Combine(
        List.Select(Text.Split(Text.Clean(_), " "), each _ <> ""),  // retire espaces multiples
        " ")), type nullable text}})
```

`Text.Trim` ne traite que les extrémités ; `Text.Clean` retire les caractères de contrôle. Les espaces insécables demandent `Text.Replace(_, Character.FromNumber(160), " ")`.

---

<a id="s7"></a>
## 7. Langage M

### 7.1 Principes

M est **fonctionnel**, **sensible à la casse**, à évaluation paresseuse. Commentaires : `//` et `/* */`. Les noms avec espaces s'écrivent `#"Mon étape"`.

### 7.2 `let … in`

```m
let
    Prix = 100,                    // variable (immuable)
    Taux = 0.2,
    TTC  = Prix * (1 + Taux),      // dépend des deux précédentes
    Inutile = 1 / 0                // jamais évaluée, car non référencée
in
    TTC                            // résultat : 120
```

`let` définit des noms ; `in` désigne le résultat. L'ordre d'évaluation suit les **dépendances**, pas l'ordre d'écriture.

### 7.3 Types structurés

```m
let
    Liste   = {1, 2, 3},                                   // liste
    Record  = [Nom = "Laptop", Prix = 8000],               // enregistrement
    Tableau = #table({"Nom","Prix"}, {{"Laptop",8000},{"Souris",150}}),
    A = Liste{0},                       // 1 : index à partir de 0
    B = Record[Prix],                   // 8000 : champ
    C = Tableau{1}[Nom],                // "Souris" : ligne puis champ
    D = Tableau[Prix],                  // {8000,150} : colonne → liste
    E = List.Transform(Liste, each _ * 10)   // {10,20,30}
in
    [A = A, B = B, C = C, D = D, E = E]
```

`each x` est un raccourci de `(_) => x` ; dans une table, `[Col]` signifie `_[Col]`. `{5}?` renvoie `null` au lieu d'une erreur si l'élément n'existe pas.

### 7.4 Fonctions et fonctions personnalisées

```m
// Requête nommée fnNettoyerTexte
(texte as nullable text) as nullable text =>        // signature typée
    if texte = null then null
    else Text.Proper(Text.Trim(Text.Clean(texte)))
```

```m
Applique = Table.TransformColumns(Source, {{"Ville", fnNettoyerTexte, type nullable text}})
```

Fonction à argument optionnel :

```m
(montant as number, optional taux as number) as number =>
    montant * (1 + (taux ?? 0.2))        // ?? : valeur de repli si null
```

### 7.5 Gestion des erreurs

```m
A = try 1 + "a",                       // [HasError = true, Error = [...]]
B = try Number.FromText("x") otherwise 0,
C = try Number.FromText("x") catch (e) => e[Message],   // syntaxe récente
D = if Valeur < 0 then error "Montant négatif" else Valeur
```

### 7.6 Paramètres et réutilisation

**Paramètre** : valeur nommée et typée (serveur, dossier, date de début) modifiable sans éditer le code, y compris dans les réglages du Service pour beaucoup de cas.

```m
Source = Sql.Database(pServeur, pBase)
```

Réutilisation : requête **référence** (réutilise la logique) ; **duplication** (copie indépendante) ; fonctions ; **dataflows** pour partager entre modèles. ⚠️ Une référence ne garantit pas que la source ne sera lue qu'une fois.

### 7.7 Bonnes pratiques M

- Étapes nommées et courtes ; types déclarés.
- Sélectionner les colonnes **à conserver** (`Table.SelectColumns`) : une nouvelle colonne source n'entre pas par surprise.
- `MissingField.UseNull` seulement quand l'absence est acceptable.
- `Table.Buffer` / `List.Buffer` avec discernement : ils stabilisent un résultat en mémoire mais **bloquent le pliage**.
- Aucun secret dans le code.

**À retenir** : listes `{}`, enregistrements `[]`, tables `#table`, fonctions `=>`, `each` = fonction à un argument.

---

<a id="s8"></a>
## 8. Optimisation Power Query

### 8.1 Query Folding

**Définition** : traduction des étapes M en une requête native (SQL…) exécutée **par la source**.
**Objectif** : réduire les données transférées et profiter des index.
**Fonctionnement** : le moteur replie les étapes tant que le connecteur sait les traduire. Dès qu'une étape ne l'est pas, les suivantes sont en général calculées localement (certains connecteurs optimisent malgré tout).
**Exemple** :

```m
let
    Src = Sql.Database("srv", "dw"),
    T   = Src{[Schema="dbo", Item="FactSales"]}[Data],
    F   = Table.SelectRows(T, each [OrderDate] >= #date(2026,1,1)),     // repliable
    C   = Table.SelectColumns(F, {"OrderDate","StoreKey","Amount"}),    // repliable
    G   = Table.Group(C, {"StoreKey"},
              {{"CA", each List.Sum([Amount]), Currency.Type}})         // repliable
in
    G
```

SQL attendu (la forme exacte varie) :

```sql
SELECT StoreKey, SUM(Amount) AS CA
FROM   dbo.FactSales
WHERE  OrderDate >= '2026-01-01'
GROUP  BY StoreKey;
```

**Pourquoi c'est important** : refresh plus rapide, moins de mémoire, **indispensable** en DirectQuery et fortement recommandé pour le refresh incrémental.

**Vérifier** : clic droit sur une étape → *Afficher la requête native* ; indicateurs de pliage (Power Query Online) ; **Diagnostics de requête** ; trace côté serveur. Une option grisée est un indice, pas une preuve.

| Généralement repliable | Souvent bloquant |
|---|---|
| Choisir/renommer des colonnes | Ajouter un index |
| Filtrer les lignes | `Table.Buffer` |
| Regrouper, agréger | Fusion entre **sources différentes** |
| Jointure sur la même base | Fonctions M sans équivalent (`Text.Proper`) |
| Trier, Top N | Certains changements de type |
| Calculs arithmétiques simples | SQL natif écrit à la main (sans option) |

SQL natif avec pliage ultérieur :

```m
Q = Value.NativeQuery(Source,
      "SELECT * FROM dbo.FactSales WHERE StoreKey = @s",
      [s = "S1"],                        // paramètre : évite l'injection SQL
      [EnableFolding = true])            // connecteurs compatibles seulement
```

**Erreurs** : placer une étape bloquante avant les filtres ; croire que CSV ou Excel se replient (ce sont des fichiers : pas de moteur de requête).

### 8.2 Chargement des requêtes

Décochez **Activer le chargement** pour les requêtes intermédiaires (staging) : elles restent utilisables mais n'alourdissent pas le modèle. *Inclure dans l'actualisation du rapport* est une option distincte.

### 8.3 Ordre d'optimisation et gros volumes

```text
1. Filtrer les lignes      2. Retirer les colonnes     3. Joindre / agréger
4. Typer (selon pliage)    5. Étapes non repliables en dernier
```

Gros volumes : vues ou tables préparées en amont, **refresh incrémental**, agrégations, éviter les colonnes texte très uniques, paramètre pour limiter les données en développement, dataflows pour mutualiser.

### 8.4 Bonnes pratiques ETL

| Contrôle | Exemple |
|---|---|
| Complétude | Nombre de lignes chargées vs source |
| Unicité | Clés de dimension sans doublon |
| Intégrité | Anti-jointure faits ↔ dimensions |
| Validité | Montants et dates dans des bornes |
| Réconciliation | Total CA vs comptabilité |
| Fraîcheur | Date du dernier enregistrement affichée |

```sql
-- Ventes orphelines : produit absent du référentiel
SELECT s.product_id, COUNT(*) AS nb_lignes   -- volume concerné par clé manquante
FROM   order_lines AS s
LEFT JOIN products AS p ON p.product_id = s.product_id
WHERE  p.product_id IS NULL                  -- aucune correspondance
GROUP  BY s.product_id;
```

---

<a id="p4"></a>
# PARTIE 4 — Modélisation des données

<a id="s9"></a>
## 9. Fondamentaux de la modélisation

### 9.1 Définition

**Définition** : organiser les données en tables, clés et relations représentant les processus métier.
**Objectif** : calculs **justes**, requêtes **rapides**, modèle **compréhensible**.
**Pourquoi avant les visuels** : un mauvais modèle produit des totaux faux et oblige à écrire un DAX compliqué.
**Fonctionnement** : *conceptuel* (entités métier) → *logique* (attributs, clés) → *physique* (types, stockage).

**Méthode de Kimball en quatre étapes** : choisir le **processus** → déclarer le **grain** → identifier les **dimensions** → identifier les **faits**.

### 9.2 Faits et dimensions

| | Table de faits | Table de dimension |
|---|---|---|
| Répond à | Combien ? | Qui, quoi, où, quand ? |
| Contient | Clés étrangères, mesures numériques | Attributs descriptifs |
| Taille | Très grande, croît vite | Petite à moyenne, large |
| Usage | Agrégée | Filtre, regroupe, étiquette |

Types de faits : **transactionnel** (une vente), **instantané périodique** (stock chaque soir), **instantané cumulatif** (commande avec dates de chaque jalon), **sans fait** (*factless* : présence à une formation).

Additivité :

| Mesure | Exemple | Sommable sur |
|---|---|---|
| Additive | Montant vendu | Toutes les dimensions |
| Semi-additive | Solde, stock, effectif | Pas sur le temps |
| Non additive | Taux, prix unitaire | Jamais : recalculer le ratio |

$$\text{Taux de marge global} = \frac{\sum \text{Marge}}{\sum \text{CA}} \neq \frac{1}{n}\sum_{i=1}^{n}\text{taux}_i$$

### 9.3 Clés

- **Clé primaire** : identifie de façon unique une ligne (`DimProduct[ProductKey]`).
- **Clé étrangère** : référence cette clé (`FactSales[ProductKey]`).
- **Clé naturelle/métier** : code de la source. **Clé de substitution** (*surrogate*) : entier technique créé dans l'entrepôt, indispensable pour historiser.
- Power BI n'a pas de relation sur clé composite : créez **une** colonne clé, idéalement en amont.
- Un **membre inconnu** (clé `-1`) évite de perdre les faits non rattachés.

```sql
CREATE TABLE dim_product (
    product_key  INT PRIMARY KEY,           -- clé de substitution
    product_code VARCHAR(20) NOT NULL,      -- clé métier
    product_name VARCHAR(100) NOT NULL,     -- attribut
    category     VARCHAR(50)  NOT NULL      -- attribut dénormalisé
);
CREATE TABLE fact_sales (
    order_id     VARCHAR(20) NOT NULL,      -- dimension dégénérée
    line_no      INT         NOT NULL,      -- avec order_id : le grain
    product_key  INT         NOT NULL REFERENCES dim_product(product_key),
    quantity     INT         NOT NULL,      -- fait additif
    sales_amount DECIMAL(18,2) NOT NULL,    -- fait additif
    PRIMARY KEY (order_id, line_no)
);
```

### 9.4 Relations et cardinalité

| Cardinalité | Exemple | Commentaire |
|---|---|---|
| 1:\* | Produit → Ventes | Cas normal |
| 1:1 | Employé ↔ détail confidentiel | Souvent fusionnable |
| \*:\* | Clients ↔ Comptes | Table de pont recommandée |

**Direction** du filtrage : *unidirectionnelle* (le côté 1 filtre le côté \*) ou *bidirectionnelle*.
**Active / inactive** : une seule relation active par chemin entre deux tables ; les autres s'activent avec `USERELATIONSHIP`.

### 9.5 Granularité (grain)

**Définition** : ce que représente **exactement une ligne** (« une ligne de commande », « un solde par compte et par jour »).
**Erreur grave** : mélanger des grains. Si le budget mensuel est recopié sur chaque vente, il est compté plusieurs fois. ✅ Deux tables de faits séparées reliées par des dimensions communes.
**À retenir** : on peut toujours agréger un grain fin ; on ne peut pas reconstituer le détail d'un grain grossier.

### 9.6 Hiérarchies, dimensions conformes, autres types

- **Hiérarchie** : niveaux ordonnés (Année → Trimestre → Mois → Jour ; Catégorie → Produit). Gérer les hiérarchies irrégulières (niveaux manquants).
- **Dimension conforme** : même définition et mêmes clés partagées entre plusieurs faits (`DimDate`, `DimStore` pour ventes, objectifs et visites). C'est la condition pour comparer des processus.
- **Jeu de rôles** (*role-playing*) : `DimDate` comme date de commande et d'expédition.
- **Dégénérée** : attribut sans table (`OrderID` dans le fait).
- **Fourre-tout** (*junk*) : regroupe de petits indicateurs.

### 9.7 Slowly Changing Dimensions (SCD)

**Définition** : stratégies pour gérer l'évolution d'attributs (un client déménage).

| Type | Principe | Historique |
|---|---|---|
| 0 | Valeur d'origine figée | Original seulement |
| 1 | Écraser | Aucun |
| 2 | Nouvelle ligne versionnée | Complet |
| 3 | Colonne « ancienne valeur » | Limité |
| 4 | Table d'historique séparée | Complet |
| 6 | Combinaison 1 + 2 + 3 | Complet + valeur courante |

SCD 2 :

| CustomerKey | CustomerCode | Ville | ValidFrom | ValidTo | IsCurrent |
|---|---|---|---|---|---|
| 101 | C1 | Rabat | 2024-01-01 | 2026-03-01 | 0 |
| 245 | C1 | Casablanca | 2026-03-01 | 9999-12-31 | 1 |

```sql
-- 1) Fermer la version courante si un attribut suivi a changé
UPDATE dim_customer
SET    valid_to = CURRENT_DATE, is_current = 0
WHERE  is_current = 1
  AND  EXISTS (SELECT 1 FROM stg_customer s
               WHERE s.customer_code = dim_customer.customer_code
                 AND s.city <> dim_customer.city);       -- détecte le changement

-- 2) Insérer la nouvelle version (et les nouveaux clients)
INSERT INTO dim_customer (customer_code, city, valid_from, valid_to, is_current)
SELECT s.customer_code, s.city, CURRENT_DATE, DATE '9999-12-31', 1
FROM   stg_customer s
WHERE  NOT EXISTS (SELECT 1 FROM dim_customer d
                   WHERE d.customer_code = s.customer_code AND d.is_current = 1);
```

`customer_key` est supposée auto-générée ; l'intervalle est `[valid_from, valid_to[` ; les valeurs `NULL` demandent une comparaison adaptée. La clé 101 ou 245 est affectée au fait **au chargement**, selon la date de la transaction. Pour compter les clients, comptez `CustomerCode`, pas `CustomerKey`.

---

<a id="s10"></a>
## 10. Schémas de modélisation

### 10.1 Star Schema

```text
                    ┌──────────────┐
                    │   DimDate    │
                    └──────┬───────┘
                           │1
                           │*
┌──────────────┐ 1     * ┌─┴────────────┐ *     1 ┌──────────────┐
│ DimCustomer  ├─────────┤  FactSales   ├─────────┤  DimProduct  │
└──────────────┘         └─┬────────────┘         └──────────────┘
                           │*
                           │1
                    ┌──────┴───────┐
                    │   DimStore   │
                    └──────────────┘
```

### 10.2 Exemple complet de modèle de ventes

| Table | Grain | Colonnes principales | Rôle |
|---|---|---|---|
| `FactSales` | Une ligne de commande | OrderID, Line, OrderDate, ShipDate, CustomerKey, ProductKey, StoreKey, Quantity, SalesAmount, CostAmount | Événements mesurables |
| `DimCustomer` | Un client (ou une version) | CustomerKey, nom, segment, ville | Qui achète |
| `DimProduct` | Un produit | ProductKey, nom, catégorie, marque | Quoi |
| `DimDate` | Un jour | Date, année, mois, trimestre, férié | Quand |
| `DimStore` | Un magasin | StoreKey, ville, région, surface | Où |

```sql
SELECT d.year_no, st.city, p.category,          -- attributs des dimensions
       SUM(f.sales_amount)                 AS ca,
       SUM(f.sales_amount - f.cost_amount) AS marge
FROM   fact_sales f
JOIN   dim_date    d  ON d.date_key     = f.order_date_key  -- quand
JOIN   dim_store   st ON st.store_key   = f.store_key       -- où
JOIN   dim_product p  ON p.product_key  = f.product_key     -- quoi
GROUP  BY d.year_no, st.city, p.category;                   -- grain du résultat
```

### 10.3 Snowflake Schema

Les dimensions sont **normalisées** en sous-tables.

```text
DimCategory 1──* DimSubCategory 1──* DimProduct 1──* FactSales *──1 DimStore *──1 DimCity *──1 DimRegion
```

### 10.4 Galaxy Schema (Fact Constellation)

Plusieurs faits partagent des dimensions conformes.

```text
        DimDate ──────────────┬──────────────┐
           │                  │              │
       FactSales          FactTarget     FactVisits
           │                  │              │
        DimStore ─────────────┴──────────────┘
           (DimProduct et DimCustomer ne filtrent que FactSales)
```

❌ Ne reliez **jamais** deux tables de faits entre elles directement : passez par les dimensions.

### 10.5 Comparaison

| Critère | Étoile | Flocon |
|---|---|---|
| Redondance | Plus élevée | Plus faible |
| Jointures | Peu | Davantage |
| Lisibilité | Excellente | Moyenne |
| Maintenance d'un libellé | Dans plusieurs lignes | Un seul endroit |
| Performance analytique | Généralement meilleure | Généralement moindre |
| Propagation des filtres Power BI | Directe | En chaîne |
| Cas favorable | Restitution BI | Entrepôt normalisé, référentiels partagés |

### 10.6 Pourquoi l'étoile dans Power BI

1. **Filtres** : chaque dimension atteint le fait en un saut.
2. **Performance** : moins de relations traversées ; la redondance des dimensions se compresse bien en colonnes.
3. **DAX** plus simple et prévisible.
4. **Ergonomie** : l'utilisateur trouve les champs.

✅ Si la source est en flocon, **aplatissez** les dimensions dans une vue ou Power Query. ❌ Une table géante unique (*One Big Table*) semble simple mais répète les attributs, gère mal plusieurs faits et complique les calculs.

---

<a id="s11"></a>
## 11. Modélisation dans Power BI

### 11.1 Créer des relations et propager les filtres

Vue Modèle → glisser la clé de la dimension sur celle du fait → vérifier cardinalité, direction, état actif. Vérifiez à la main : la **détection automatique** peut créer des liens faux.

```text
DimProduct[Category] = "Accessoires"
      │ filtre
      ▼
DimProduct → {P2}
      │ relation 1:*
      ▼
FactSales → 2 lignes (300 + 1500 = 1800)
```

Le filtre ne remonte **pas** par défaut : filtrer `FactSales` ne réduit pas `DimProduct`.

Une clé du fait absente de la dimension apparaît sous une ligne **(Vide)** : c'est un signal de qualité.

### 11.2 Table calendrier

**Exigences** pour la time intelligence classique : une ligne par jour, **dates uniques et sans trou**, couvrant des **années complètes**, sans valeur vide, **marquée comme table de dates**.
✅ Désactivez l'option **Date/heure automatique**, qui crée des tables cachées pour chaque colonne date et gonfle le modèle. Préférez une table de dates fournie par l'entrepôt (jours fériés, calendrier fiscal). `CALENDARAUTO()` est pratique mais une date aberrante (1900) étire la table.

Hiérarchie : clic droit sur `Year` → *Créer une hiérarchie* → ajouter `Quarter`, `Month`, `Date`.

### 11.3 Relations inactives

```dax
CA Expédié =
CALCULATE (
    SUM ( FactSales[SalesAmount] ),
    USERELATIONSHIP ( FactSales[ShipDate], DimDate[Date] )  -- active ce lien le temps du calcul
)
```

Jeu fil rouge : février 2026 en date de commande = **7 500** ; en date d'expédition = **1 500** (O6 part en mars : **6 000**).

### 11.4 Many-to-many

Exemple : un compte bancaire a plusieurs titulaires, un client plusieurs comptes.

```text
DimCustomer 1──* BridgeCustomerAccount *──1 DimAccount 1──* FactTransaction
```

```dax
Montant Client =
CALCULATE (
    SUM ( FactTransaction[Amount] ),
    CROSSFILTER ( BridgeCustomerAccount[AccountKey], DimAccount[AccountKey], BOTH )
)   -- autorise Client → Pont → Compte → Transaction, pour cette mesure seulement
```

⚠️ La somme des montants par client peut **dépasser le total** (compte joint compté pour chaque titulaire). C'est normal : annotez-le, ou répartissez avec un coefficient.

La relation native \*:\* est possible mais masque souvent un problème de grain ; réservez-la aux cas compris.

### 11.5 Ambiguïtés

Une **ambiguïté** apparaît quand plusieurs chemins de filtres relient deux tables. Causes : relations bidirectionnelles, faits reliés entre eux, boucles. Symptômes : relation forcée inactive, résultats surprenants.

✅ Filtrage unidirectionnel par défaut ; `CROSSFILTER` ponctuel ; pour « n'afficher que les produits vendus » dans un segment, mettez un filtre visuel `[CA]` non vide plutôt qu'un lien bidirectionnel.

### 11.6 Checklist de modélisation

- [ ] Grain de chaque fait écrit noir sur blanc
- [ ] Schéma en étoile, relations 1:\*, filtres unidirectionnels
- [ ] Clés de dimension uniques et sans vide
- [ ] Table de dates marquée
- [ ] Mesures explicites, organisées en dossiers, avec format et description
- [ ] Colonnes techniques masquées, colonnes inutiles supprimées
- [ ] Noms métier compréhensibles
- [ ] Totaux rapprochés avec la source

---

<a id="p5"></a>
# PARTIE 5 — DAX (Data Analysis Expressions)

<a id="s12"></a>
## 12. Introduction à DAX

### 12.1 Définition et rôle

**Définition** : langage d'expressions et de requêtes des modèles tabulaires (Power BI, Analysis Services, Power Pivot).
**Objectif** : définir des calculs qui s'adaptent à l'analyse en cours.
**Fonctionnement** : toute expression est évaluée dans un **contexte** et renvoie un **scalaire** ou une **table**.
**Avantages** : une mesure sert des milliers de combinaisons de filtres.
**Limites** : la syntaxe est simple, la sémantique des contextes ne l'est pas.

### 12.2 DAX vs SQL vs M

| | DAX | SQL | M |
|---|---|---|---|
| Paradigme | Fonctionnel, contextuel | Déclaratif, ensembliste | Fonctionnel, séquence de transformations |
| Unité de travail | Colonnes et tables d'un modèle | Tables d'une base | Valeurs, listes, tables |
| Jointures | Implicites via les relations | Explicites | Explicites (`NestedJoin`) |
| Moment | Refresh ou requête | À la requête | Au refresh |
| Usage | Mesures | Extraction, transformation | Préparation |

```sql
SELECT category, SUM(sales_amount) AS ca      -- le groupe est écrit dans la requête
FROM   fact_sales JOIN dim_product USING (product_key)
GROUP  BY category;
```

```dax
CA = SUM ( FactSales[SalesAmount] )   -- le groupe vient du visuel, pas de la formule
```

```dax
EVALUATE                                          -- une requête DAX renvoie une table
SUMMARIZECOLUMNS ( DimProduct[Category], "CA", [CA] )
ORDER BY DimProduct[Category]
```

### 12.3 Colonnes calculées, mesures, tables calculées

| | Colonne calculée | Mesure | Table calculée |
|---|---|---|---|
| Évaluée | Au refresh | À chaque requête | Au refresh |
| Contexte initial | **Ligne** | **Filtre** | Aucun |
| Stockée | Oui (mémoire) | Non | Oui |
| Utilisable en segment/axe | Oui | Non | Ses colonnes, oui |
| Exemple | Tranche de prix | Marge % | Calendrier |

```dax
-- Colonne calculée dans FactSales : une valeur par ligne
Marge Ligne = FactSales[SalesAmount] - FactSales[CostAmount]

-- Mesure : agrège selon le contexte
Marge Brute = SUM ( FactSales[SalesAmount] ) - SUM ( FactSales[CostAmount] )

-- Table calculée
Magasins Actifs = DISTINCT ( FactSales[StoreKey] )
```

**Règle** : besoin d'un **axe ou d'un filtre** → colonne (idéalement créée en amont) ; besoin d'un **résultat agrégé** → mesure.

### 12.4 Syntaxe et références

```text
Nom Mesure = FONCTION ( 'Nom de Table'[Colonne], [Autre Mesure] )
```

- Colonne : **toujours** `Table[Colonne]`. Mesure : **toujours** `[Mesure]` sans table. Cette convention lève toute ambiguïté.
- Apostrophes obligatoires si le nom de table contient espace ou caractère spécial.
- Opérateurs : `+ - * / ^`, `&` (concaténation), `= == <> < >`, `&&`, `||`, `IN`.
- `BLANK()` n'est ni zéro ni le `NULL` SQL : `BLANK() + 5 = 5`. `==` distingue vide et zéro.
- Selon les paramètres régionaux, le séparateur d'arguments peut être `;`. Ce document utilise `,`.

---

<a id="s13"></a>
## 13. Fonctions DAX fondamentales

Mesures de base utilisées partout :

```dax
CA           = SUM ( FactSales[SalesAmount] )
Coût         = SUM ( FactSales[CostAmount] )
Marge Brute  = [CA] - [Coût]
Taux Marge   = DIVIDE ( [Marge Brute], [CA] )          -- DIVIDE gère la division par zéro
Nb Commandes = DISTINCTCOUNT ( FactSales[OrderID] )    -- et non le nombre de lignes
```

### 13.1 Agrégation

| Fonction | Syntaxe | Comportement | Exemple → résultat |
|---|---|---|---|
| `SUM` | `SUM(T[c])` | Somme | `SUM(FactSales[Quantity])` → 20 |
| `AVERAGE` | `AVERAGE(T[c])` | Moyenne, ignore les vides | `AVERAGE(FactSales[SalesAmount])` → 4 257,14 |
| `MIN` / `MAX` | `MIN(T[c])` ou `MIN(a, b)` | Extrême d'une colonne ou de deux scalaires | `MAX(FactSales[SalesAmount])` → 8 000 |
| `COUNT` | `COUNT(T[c])` | Valeurs non vides (pas les booléens) | `COUNT(FactSales[OrderID])` → 7 |
| `COUNTA` | `COUNTA(T[c])` | Valeurs non vides, tous types | `COUNTA(DimCustomer[Customer])` → 4 |
| `COUNTROWS` | `COUNTROWS(T)` | Lignes d'une table | `COUNTROWS(FactSales)` → 7 |
| `DISTINCTCOUNT` | `DISTINCTCOUNT(T[c])` | Valeurs distinctes, **vide inclus** | `DISTINCTCOUNT(FactSales[CustomerKey])` → 3 |

Les **itérateurs** (`SUMX`, `AVERAGEX`, `MINX`, `MAXX`, `COUNTX`, `RANKX`) évaluent une expression ligne par ligne puis agrègent :

```dax
CA Recalculé =
SUMX (
    FactSales,                                             -- table parcourue
    FactSales[Quantity] * RELATED ( DimProduct[PrixListe] ) -- expression par ligne
)
-- PrixListe est une colonne hypothétique, absente du jeu fil rouge
```

### 13.2 Logique

```dax
Statut Marge =
IF ( [Taux Marge] >= 0.3, "Bonne", "À surveiller" )        -- IF(condition, vrai, [faux])

Niveau =
SWITCH (
    TRUE (),                      -- première condition vraie
    [CA] >= 15000, "Fort",        -- ordre du plus strict au plus large
    [CA] >= 5000,  "Moyen",
    "Faible"                      -- valeur par défaut
)

Libellé Catégorie =
SWITCH ( SELECTEDVALUE ( DimProduct[Category] ),   -- forme « par valeur »
    "Informatique", "IT", "Accessoires", "ACC", "Tous" )

Alerte = IF ( AND ( [CA] > 0, [Taux Marge] < 0.3 ), 1, 0 )   -- AND : 2 arguments
Alerte2 = IF ( [CA] > 0 && [Taux Marge] < 0.3, 1, 0 )        -- && : chaînable
Hors = IF ( OR ( [CA] = 0, [Nb Commandes] = 0 ), "Vide", "OK" )
NonIT = NOT ( SELECTEDVALUE ( DimProduct[Category] ) = "Informatique" )
CA Zéro = COALESCE ( [CA], 0 )        -- première valeur non vide
```

⚠️ Remplacer systématiquement les vides par `0` force l'affichage de toutes les combinaisons et dégrade les performances.

### 13.3 CALCULATE

```text
CALCULATE ( <expression>, <filtre ou modificateur 1>, <filtre 2>, … )
```

**Définition** : évalue une expression dans un **contexte de filtre modifié**.

**Ordre d'évaluation** (à connaître par cœur) :

1. Les arguments de filtre sont évalués dans le contexte **d'origine**.
2. Le contexte est copié ; la **transition de contexte** s'applique s'il existe un contexte de ligne.
3. Les **modificateurs** s'appliquent (`USERELATIONSHIP`, `CROSSFILTER`, `ALL…`, `REMOVEFILTERS`).
4. Les filtres sont posés : ils **remplacent** les filtres existants sur les mêmes colonnes (sauf `KEEPFILTERS`) et se combinent en **ET** entre eux.

```dax
CA IT = CALCULATE ( [CA], DimProduct[Category] = "Informatique" )
-- équivaut à : CALCULATE ( [CA], FILTER ( ALL ( DimProduct[Category] ),
--                                 DimProduct[Category] = "Informatique" ) )

CA IT ou Acc = CALCULATE ( [CA], DimProduct[Category] IN { "Informatique", "Accessoires" } )
```

### 13.4 FILTER, KEEPFILTERS

```dax
CA Grosses Lignes =
CALCULATE (
    [CA],
    FILTER ( FactSales, FactSales[SalesAmount] >= 4000 )   -- table filtrée ligne par ligne
)                                                          -- résultat total : 26 000
```

```dax
CA IT Gardé = CALCULATE ( [CA], KEEPFILTERS ( DimProduct[Category] = "Informatique" ) )
```

| Ligne de matrice | `CA` | `CA IT` | `CA IT Gardé` |
|---|---|---|---|
| Accessoires | 1 800 | **28 000** | *(vide)* |
| Informatique | 28 000 | 28 000 | 28 000 |
| Total | 29 800 | 28 000 | 28 000 |

`CA IT` remplace le filtre de la ligne ; `KEEPFILTERS` l'**intersecte**.

❌ `FILTER ( FactSales, … )` quand un filtre de colonne suffit : on filtre une table entière (et ses tables liées) pour rien. ✅ `CALCULATE([CA], FactSales[SalesAmount] >= 4000)`, ou `KEEPFILTERS` si les filtres existants doivent rester.

### 13.5 ALL, REMOVEFILTERS, ALLEXCEPT, ALLSELECTED

| Fonction | Retire les filtres… | Retourne une table ? |
|---|---|---|
| `ALL(T)` ou `ALL(T[c])` | Sur la table ou les colonnes | Oui (ou modificateur) |
| `REMOVEFILTERS(...)` | Idem | Non, modificateur seulement |
| `ALLEXCEPT(T, T[c])` | Sur toute la table **sauf** les colonnes citées | Oui / modificateur |
| `ALLSELECTED(...)` | Internes au visuel, en **conservant** les filtres externes (segments) | Oui / modificateur |

```dax
Part Magasin     = DIVIDE ( [CA], CALCULATE ( [CA], REMOVEFILTERS ( DimStore ) ) )
-- Casablanca 39,6 % ; Rabat 60,4 %

Part Sélection   = DIVIDE ( [CA], CALCULATE ( [CA], ALLSELECTED ( DimStore ) ) )
-- 100 % réparti entre les seuls magasins cochés dans le segment

CA Catégorie     = CALCULATE ( [CA], ALLEXCEPT ( DimProduct, DimProduct[Category] ) )
-- matrice Catégorie > Produit, ligne « Laptop » : 28 000
-- (avec le produit seul en lignes, sans catégorie dans le contexte : 29 800)
```

⚠️ `ALLEXCEPT` ne conserve que les filtres **présents** sur la colonne citée. Si la catégorie n'est pas dans le contexte, rien n'est conservé. Le motif `REMOVEFILTERS(DimProduct), VALUES(DimProduct[Category])` est souvent plus prévisible.
⚠️ `ALLSELECTED` utilisé à l'intérieur d'un itérateur a un comportement subtil : évitez-le.

### 13.6 Relations

```dax
-- Colonne calculée dans FactSales : du côté * vers le côté 1
Catégorie = RELATED ( DimProduct[Category] )

-- Colonne calculée dans DimProduct : du côté 1 vers le côté *
Nb Lignes = COUNTROWS ( RELATEDTABLE ( FactSales ) )    -- Laptop 2, Souris 2, Écran 3

CA Expédié = CALCULATE ( [CA], USERELATIONSHIP ( FactSales[ShipDate], DimDate[Date] ) )

-- Nombre de produits achetés par le contexte client
Produits Achetés =
CALCULATE (
    COUNTROWS ( DimProduct ),
    CROSSFILTER ( FactSales[ProductKey], DimProduct[ProductKey], BOTH )  -- NONE, ONEWAY, BOTH
)
```

`RELATED` exige un contexte de ligne ; `RELATEDTABLE` est une table (et déclenche une transition de contexte).

### 13.7 Fonctions de table

```dax
VALUES ( DimProduct[Category] )    -- valeurs visibles ; peut inclure la ligne vide d'intégrité
DISTINCT ( DimProduct[Category] )  -- valeurs distinctes visibles, sans cette ligne vide ajoutée

Résumé =
ADDCOLUMNS (
    SUMMARIZE ( FactSales, DimStore[City] ),  -- SUMMARIZE : uniquement les groupes
    "CA", [CA]                                -- mesure ajoutée : transition de contexte
)

Vue =
SELECTCOLUMNS ( DimProduct,                   -- projette et renomme
    "Article", DimProduct[Product],
    "Famille", DimProduct[Category] )

Top Produits =
TOPN ( 2, VALUES ( DimProduct[Product] ), [CA], DESC )  -- Laptop 16 000, Écran 12 000

CA Top 2 Produits =
VAR T = TOPN ( 2, ALL ( DimProduct[Product] ), [CA], DESC )
RETURN CALCULATE ( [CA], KEEPFILTERS ( T ) )  -- total : 28 000

A = UNION ( VALUES ( DimStore[City] ), ROW ( "City", "Fès" ) )   -- colonnes par position
B = INTERSECT ( VALUES ( FactSales[CustomerKey] ), VALUES ( DimCustomer[CustomerKey] ) )
```

⚠️ Une table calculée nommée ne se passe pas telle quelle comme filtre dans une mesure dynamique : construisez la table dans une variable. `TOPN` peut renvoyer plus de N lignes en cas d'égalité et ne trie pas le résultat. `UNION` conserve les doublons. Évitez d'ajouter des colonnes calculées dans `SUMMARIZE` : préférez `ADDCOLUMNS` ou `SUMMARIZECOLUMNS`.

Classement :

```dax
Rang Produit =
IF (
    HASONEVALUE ( DimProduct[Product] ),                    -- pas de rang sur le total
    RANKX ( ALL ( DimProduct[Product] ), [CA], , DESC, DENSE )
)
```

### 13.8 Texte et dates

| Fonction | Exemple | Résultat |
|---|---|---|
| `FORMAT` | `FORMAT(DATE(2026,2,5), "dd/MM/yyyy")` | `"05/02/2026"` (texte) |
| `LEFT` | `LEFT("MA-CAS-001", 2)` | `"MA"` |
| `RIGHT` | `RIGHT("MA-CAS-001", 3)` | `"001"` |
| `MID` | `MID("MA-CAS-001", 4, 3)` | `"CAS"` (position à partir de 1) |
| `YEAR/MONTH/DAY` | `MONTH(DATE(2026,2,5))` | 2 |
| `TODAY` | `TODAY()` | Date du jour (UTC dans le Service) |
| `DATEDIFF` | `DATEDIFF(DATE(2026,2,28), DATE(2026,3,2), DAY)` | 2 |

⚠️ `FORMAT` renvoie du **texte** : plus de tri numérique ni d'axe continu. Préférez la chaîne de format de la mesure, éventuellement **dynamique**. `DATEDIFF` compte les **frontières** franchies : entre le 31/01 et le 01/02 en `MONTH`, le résultat est 1.

### 13.9 Fonctions DAX définies par l'utilisateur

Depuis 2026, les **UDF** (disponibilité générale annoncée en juin 2026) permettent de factoriser une logique et de la réutiliser dans le modèle :

```dax
DEFINE
    FUNCTION Variation = ( actuel : NUMERIC, reference : NUMERIC ) =>
        DIVIDE ( actuel - reference, reference )
EVALUATE
    { Variation ( 17500, 12300 ) }        -- 0,4228
```

Vérifiez la version de votre environnement avant de les employer (⚠️ non disponibles sur d'anciennes versions ni nécessairement sur Report Server).

---

<a id="s14"></a>
## 14. Comprendre le contexte DAX

C'est **le** chapitre à maîtriser.

### 14.1 Les deux contextes

| | Contexte de ligne (*row context*) | Contexte de filtre (*filter context*) |
|---|---|---|
| Question | « Sur quelle ligne suis-je ? » | « Quelles lignes sont visibles ? » |
| Créé par | Colonne calculée, itérateurs | Visuels, segments, filtres, `CALCULATE` |
| Filtre le modèle ? | **Non** | **Oui**, via les relations |
| Accès aux colonnes | Valeur de la ligne courante | Nécessite une agrégation |

```dax
-- Colonne calculée : contexte de ligne
Marge Ligne = FactSales[SalesAmount] - FactSales[CostAmount]   -- O1-1 : 2 000

-- Colonne calculée : PIÈGE
Total Partout = SUM ( FactSales[SalesAmount] )                 -- 29 800 sur CHAQUE ligne
```

La deuxième formule agrège le contexte de filtre (vide), que le contexte de ligne ne modifie pas.

### 14.2 Contexte de filtre : exemple progressif

Une seule mesure, `CA = SUM(FactSales[SalesAmount])` :

| Étape | Contexte | Lignes visibles | Résultat |
|---|---|---|---|
| Carte sans filtre | Aucun | 7 | **29 800** |
| Segment Année = 2026 | Année | 4 | **17 500** |
| + ligne « Casablanca » | Année, magasin | O3, O5 | **3 500** |
| + colonne « Accessoires » | Année, magasin, catégorie | O5 | **1 500** |
| Total de la matrice | Année seule | 4 | **17 500** |

Chaque **cellule** est évaluée indépendamment. Un total n'est pas la somme des cellules : c'est la mesure évaluée avec **moins de filtres**.

### 14.3 Propagation des filtres

```text
Contexte : DimStore[City] = "Rabat"  ET  DimDate[Year] = 2026

DimStore (S2) ───┐
                 ├──► FactSales : O4, O6  ──► CA = 14 000
DimDate (2026) ──┘
DimCustomer : toujours 4 lignes (le filtre ne remonte pas)
```

### 14.4 Context Transition

**Définition** : `CALCULATE` transforme chaque **contexte de ligne** actif en **contexte de filtre** équivalent. Toute **référence à une mesure** contient un `CALCULATE` implicite.

```dax
-- Colonnes calculées dans DimCustomer
CA Faux  = SUM ( FactSales[SalesAmount] )               -- 29 800 pour chaque client
CA Juste = CALCULATE ( SUM ( FactSales[SalesAmount] ) ) -- transition : filtre sur la ligne
CA Aussi = [CA]                                         -- CALCULATE implicite
```

| Client | `CA Faux` | `CA Juste` |
|---|---|---|
| Amine | 29 800 | 10 300 |
| Salma | 29 800 | 5 500 |
| Youssef | 29 800 | 14 000 |
| Nadia | 29 800 | *(vide)* |

Utilité dans une mesure :

```dax
CA Moyen par Client Acheteur =
AVERAGEX (
    VALUES ( FactSales[CustomerKey] ),   -- un élément par acheteur visible
    [CA]                                 -- transition : CA de CE client
)                                        -- 29 800 / 3 = 9 933,33
```

⚠️ La transition filtre sur **toutes les colonnes** de la ligne. Sur une table sans clé unique, deux lignes identiques sont prises ensemble et comptées en double. Elle est aussi coûteuse sur des millions de lignes.

### 14.5 Comment une mesure s'évalue dans un visuel

```text
1. Le visuel détermine ses groupes (axes, lignes, colonnes, totaux)
2. Pour chacun : contexte = filtres rapport + page + visuel + segments + sélections + groupe
3. Le contexte se propage par les relations
4. La mesure est calculée (avec ses propres modifications via CALCULATE)
5. Les combinaisons entièrement vides sont masquées
```

(Conceptuellement ; le moteur calcule en réalité les cellules par lots.)

Problème classique du total :

```dax
Bonus Faux = IF ( [CA] > 10000, [CA] * 0.01, 0 )

Bonus Juste =
SUMX (
    VALUES ( DimCustomer[CustomerKey] ),              -- force le calcul client par client
    VAR ca = [CA]
    RETURN IF ( ca > 10000, ca * 0.01, 0 )
)
```

| Client | Bonus Faux | Bonus Juste |
|---|---|---|
| Amine (10 300) | 103 | 103 |
| Youssef (14 000) | 140 | 140 |
| Total | **298** | **243** |

Au total, `Bonus Faux` teste 29 800 > 10 000 puis prend 1 % de tout.

### 14.6 VAR et RETURN

**Définition** : une variable stocke un résultat calculé **là où elle est définie** ; elle est ensuite **constante**.

```dax
Croissance Annuelle % =
VAR Actuel    = [CA]                                              -- contexte courant
VAR Précédent = CALCULATE ( [CA], SAMEPERIODLASTYEAR ( DimDate[Date] ) )
VAR Résultat  = DIVIDE ( Actuel - Précédent, Précédent )          -- variation relative
RETURN
    IF ( NOT ISBLANK ( Précédent ), Résultat )                    -- vide sans historique
```

**Avantages** : lisibilité, calcul évité en double, débogage (`RETURN Précédent` pour inspecter).

Piège :

```dax
Faux =
VAR x = [CA]
RETURN CALCULATE ( x, DimProduct[Category] = "Accessoires" )  -- renvoie x inchangé !
```

### 14.7 Mesure vs colonne calculée dans le contexte

Une colonne calculée ne réagit **jamais** à un segment : elle est figée au refresh. Une « Marge % » en colonne, ensuite moyennée dans un visuel, donne une **moyenne non pondérée** :

- Moyenne des taux des 7 lignes ≠ 25,9 %
- `DIVIDE([Marge Brute], [CA])` = 7 720 / 29 800 = **25,9 %** ✅

### 14.8 Erreurs fréquentes liées au contexte

| Symptôme | Cause | Correction |
|---|---|---|
| Même valeur sur toutes les lignes | Relation absente/inversée, ou `ALL` trop large | Vérifier le modèle |
| Colonne calculée = total général | Pas de transition de contexte | `CALCULATE` |
| Total incohérent | Logique non additive | `SUMX(VALUES(…), …)` |
| « Une valeur unique ne peut pas être déterminée » | Colonne nue dans une mesure | `SUM`, `SELECTEDVALUE`, `MAX` |
| Filtre ignoré | `CALCULATE` remplace la colonne | `KEEPFILTERS` |
| Variable « non filtrée » | Variable déjà évaluée | Placer l'expression dans `CALCULATE` |
| Référence circulaire | Plusieurs colonnes calculées avec `CALCULATE` dans une table sans clé | Ajouter une clé, ou créer la colonne en amont |

**À retenir** : (1) le contexte de ligne ne filtre pas ; (2) `CALCULATE` le transforme en filtre ; (3) une mesure = `CALCULATE` implicite ; (4) une variable est figée.

---

<a id="s15"></a>
## 15. Time Intelligence

### 15.1 Principe

**Fonctionnement** : ces fonctions renvoient un **ensemble de dates**, que `CALCULATE` applique à la place du filtre courant. Elles exigent une table de dates conforme ([11.2](#s11)).

⚠️ Deux approches coexistent : la time intelligence **classique** (décrite ici, disponible de façon générale) et la time intelligence **par calendriers** (*calendar-based*), qui gère les calendriers personnalisés et les semaines (`TOTALWTD`), **encore en préversion** selon les informations disponibles fin 2026. Vérifiez son statut avant de l'utiliser en production.

### 15.2 Fonctions

| Fonction | Renvoie | Syntaxe |
|---|---|---|
| `DATESMTD / QTD / YTD` | Dates du début de période à la dernière date du contexte | `DATESYTD(dates [, fin_année])` |
| `TOTALMTD / QTD / YTD` | Raccourci `CALCULATE(expr, DATES…)` | `TOTALYTD(expr, dates [, filtre] [, fin_année])` |
| `SAMEPERIODLASTYEAR` | Mêmes dates un an avant | `(dates)` |
| `DATEADD` | Dates décalées de n intervalles | `(dates, n, DAY\|MONTH\|QUARTER\|YEAR)` |
| `PARALLELPERIOD` | **Période(s) entière(s)** décalée(s) | `(dates, n, MONTH\|QUARTER\|YEAR)` |
| `PREVIOUSMONTH` | Mois entier précédant la première date | `(dates)` |
| `PREVIOUSYEAR` | Année entière précédente | `(dates [, fin_année])` |

```dax
CA MTD = TOTALMTD ( [CA], DimDate[Date] )
CA QTD = TOTALQTD ( [CA], DimDate[Date] )
CA YTD = TOTALYTD ( [CA], DimDate[Date] )
CA YTD Fiscal = TOTALYTD ( [CA], DimDate[Date], "6/30" )      -- exercice clos le 30 juin

CA MTD (dates) = CALCULATE ( [CA], DATESMTD ( DimDate[Date] ) )
CA QTD (dates) = CALCULATE ( [CA], DATESQTD ( DimDate[Date] ) )
CA YTD (dates) = CALCULATE ( [CA], DATESYTD ( DimDate[Date] ) )

CA N-1          = CALCULATE ( [CA], SAMEPERIODLASTYEAR ( DimDate[Date] ) )
CA N-1 (add)    = CALCULATE ( [CA], DATEADD ( DimDate[Date], -1, YEAR ) )
CA M-1          = CALCULATE ( [CA], DATEADD ( DimDate[Date], -1, MONTH ) )
CA Année Préc.  = CALCULATE ( [CA], PREVIOUSYEAR ( DimDate[Date] ) )
CA Mois Préc.   = CALCULATE ( [CA], PREVIOUSMONTH ( DimDate[Date] ) )
CA Trim. Préc.  = CALCULATE ( [CA], PARALLELPERIOD ( DimDate[Date], -1, QUARTER ) )
```

**`DATEADD` vs `PARALLELPERIOD`** : si le contexte est « 1–15 février 2026 », `DATEADD(-1, MONTH)` renvoie une plage **comparable** de janvier ; `PARALLELPERIOD(-1, MONTH)` renvoie **tout** janvier.

### 15.3 Résultats sur le jeu fil rouge

| Mois | CA | CA YTD | CA N-1 | YoY % | CA M-1 | MoM % |
|---|---|---|---|---|---|---|
| 2025-01 | 8 300 | 8 300 | | | | |
| 2025-02 | 4 000 | 12 300 | | | 8 300 | −51,8 % |
| 2026-01 | 10 000 | 10 000 | 8 300 | +20,5 % | | |
| 2026-02 | 7 500 | 17 500 | 4 000 | +87,5 % | 10 000 | −25,0 % |

### 15.4 YoY, MoM, croissance

$$\text{Croissance} = \frac{V_t - V_{t-1}}{V_{t-1}}$$

```dax
YoY % =
VAR Préc = [CA N-1]
RETURN IF ( NOT ISBLANK ( [CA] ) && NOT ISBLANK ( Préc ), DIVIDE ( [CA] - Préc, Préc ) )

MoM % =
VAR Préc = [CA M-1]
RETURN IF ( NOT ISBLANK ( [CA] ) && NOT ISBLANK ( Préc ), DIVIDE ( [CA] - Préc, Préc ) )
```

⚠️ **Périodes incomplètes** : comparer 2026 (à fin février) à toute l'année 2025 est trompeur. Limitez la référence à la dernière date disponible :

```dax
CA N-1 Comparable =
VAR DernièreVente = CALCULATE ( MAX ( FactSales[OrderDate] ), REMOVEFILTERS () )
VAR Dates =
    FILTER ( VALUES ( DimDate[Date] ), DimDate[Date] <= DernièreVente )  -- borne l'année N
RETURN
    CALCULATE ( [CA], SAMEPERIODLASTYEAR ( Dates ) )
```

⚠️ Avec une base faible ou négative, le pourcentage est trompeur : affichez aussi l'**écart absolu**. Une différence entre deux taux s'exprime en **points** (de 20 % à 25 % : +5 points, soit +25 % relatif).

### 15.5 Cumul total

```dax
CA Cumulé =
VAR DateMax = MAX ( DimDate[Date] )                 -- fin de la période affichée
RETURN
CALCULATE (
    [CA],
    FILTER ( ALL ( DimDate ), DimDate[Date] <= DateMax )   -- tout l'historique jusque-là
)
```

Résultats : 8 300 → 12 300 → 22 300 → **29 800**. Pour masquer les mois futurs, ajoutez un test sur la première date du contexte : `IF ( MIN ( DimDate[Date] ) <= CALCULATE ( MAX ( FactSales[OrderDate] ), REMOVEFILTERS () ), … )`.

### 15.6 Moyenne mobile

$$MM_3(t) = \frac{1}{3}\sum_{k=0}^{2} V_{t-k}$$

```dax
CA Moyenne Mobile 3M =
VAR Fenêtre =
    DATESINPERIOD ( DimDate[Date], MAX ( DimDate[Date] ), -3, MONTH )  -- 3 mois glissants
RETURN
CALCULATE (
    AVERAGEX ( VALUES ( DimDate[YearMonth] ), COALESCE ( [CA], 0 ) ),  -- mois sans vente = 0
    Fenêtre
)
```

En février 2026 : (0 + 10 000 + 7 500) / 3 = **5 833,33**. Sans `COALESCE`, `AVERAGEX` ignore décembre (vide) et renvoie **8 750**. Choisir est une **décision métier**. Les premiers mois d'historique ont une fenêtre incomplète : masquez-les.

Équivalent SQL (sur une table mensuelle **sans mois manquant**) :

```sql
SELECT month_start, ca,
       AVG(ca) OVER (ORDER BY month_start
                     ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS mm3,  -- fenêtre de 3 lignes
       SUM(ca) OVER (ORDER BY month_start)                    AS cumul, -- total courant
       LAG(ca) OVER (ORDER BY month_start)                    AS ca_m1  -- mois précédent
FROM   monthly_sales;
```

**Erreurs fréquentes** : utiliser la colonne date du fait au lieu de `DimDate` ; table de dates trouée ; « mois précédent » affiché en total annuel sans savoir qu'il désigne le mois avant le **premier** du contexte.

---

<a id="s16"></a>
## 16. Mesures KPI avec DAX

| KPI | Logique métier | Résultat sur le jeu |
|---|---|---|
| Chiffre d'affaires | Valeur vendue, nette des remises selon la définition | 29 800 |
| Commandes | Actes d'achat, pas lignes | 6 |
| Panier moyen | Valeur d'une commande | 4 966,67 |
| Marge brute | CA − coût des ventes | 7 720 |
| Taux de marge | Rentabilité relative | 25,9 % |
| Clients acheteurs | Clients ayant au moins un achat dans le contexte | 3 |
| Clients actifs | Achat sur une fenêtre définie | 3 à fin février 2026 |
| Taux de conversion | Commandes / visites | 1,03 % en 2026 |
| Écart à l'objectif | Réalisé − cible | −500 en 2026 |
| Atteinte | Réalisé / cible | 97,2 % en 2026 |

```dax
Panier Moyen = DIVIDE ( [CA], [Nb Commandes] )
-- ≠ AVERAGE(FactSales[SalesAmount]) = 4 257,14, qui est une moyenne par LIGNE

Nb Clients Référencés = COUNTROWS ( DimCustomer )                 -- 4
Nb Clients Acheteurs  = DISTINCTCOUNT ( FactSales[CustomerKey] )  -- 3

Clients Actifs 90j =
VAR Fin =
    MIN ( MAX ( DimDate[Date] ),                                    -- fin du contexte
          CALCULATE ( MAX ( FactSales[OrderDate] ), REMOVEFILTERS () ) ) -- bornée aux données
RETURN
CALCULATE (
    DISTINCTCOUNT ( FactSales[CustomerKey] ),
    REMOVEFILTERS ( DimDate ),                                      -- oublie la période affichée
    DATESBETWEEN ( DimDate[Date], Fin - 89, Fin )                   -- 90 jours inclus
)

Visites = SUM ( FactVisits[Visitors] )

Taux Conversion =
VAR CommandesSuivies =
    CALCULATE (
        [Nb Commandes],
        FILTER ( VALUES ( DimDate[YearMonth] ), [Visites] > 0 )     -- mois avec trafic mesuré
    )
RETURN DIVIDE ( CommandesSuivies, [Visites] )

Objectif = SUM ( FactTarget[TargetAmount] )

Écart Objectif = IF ( NOT ISBLANK ( [Objectif] ), [CA] - [Objectif] )

Atteinte % = DIVIDE ( [CA], [Objectif] )

Croissance Annuelle Comparable % =
VAR Préc = [CA N-1 Comparable]
RETURN DIVIDE ( [CA] - Préc, Préc )
```

**Pièges du modèle** :

- Sans filtre d'année, `Atteinte %` compare un CA 2025+2026 à un objectif 2026. Version robuste : appliquer au numérateur le même filtre de mois que les objectifs.

```dax
Atteinte % Robuste =
DIVIDE (
    CALCULATE ( [CA], FILTER ( VALUES ( DimDate[YearMonth] ), [Objectif] > 0 ) ),
    [Objectif]
)
```

- Objectifs et visites sont au grain **mois × magasin** : affichés par jour ou par produit, ils seront faux ou répétés. Masquez-les :

```dax
Objectif Affichable =
IF ( NOT ISFILTERED ( DimProduct ) && NOT ISFILTERED ( DimDate[Date] ), [Objectif] )
```

- Le taux de conversion suppose que commandes et visites couvrent le **même périmètre** (magasins physiques, ici).

| 2026 | Janvier S1 | Janvier S2 | Février S1 | Février S2 |
|---|---|---|---|---|
| CA | 2 000 | 8 000 | 1 500 | 6 000 |
| Objectif | 2 500 | 7 500 | 2 000 | 6 000 |
| Atteinte | 80 % | 106,7 % | 75 % | 100 % |

---

<a id="p6"></a>
# PARTIE 6 — KPI et indicateurs de performance

<a id="s17"></a>
## 17. Fondamentaux des KPI

### 17.1 Définition

**Définition** : un *Key Performance Indicator* mesure la progression vers un **objectif important**, avec une cible et un responsable.
**Objectif** : concentrer l'attention et déclencher des actions.
**Fonctionnement** : valeur → comparaison (cible, historique, pair) → interprétation → action.
**Limites** : réducteur ; manipulable ; optimiser un seul KPI peut dégrader le reste.
**À retenir** : sans cible ni décision possible, ce n'est qu'une métrique.

### 17.2 KPI, métrique, mesure

| Terme | Sens | Exemple |
|---|---|---|
| **Mesure** (données) | Valeur quantifiable brute ou agrégée ; en DAX, un calcul dynamique | Somme des ventes |
| **Métrique** | Mesure mise en forme pour suivre un phénomène | Visites par jour |
| **KPI** | Métrique clé liée à un objectif et une cible | Atteinte du CA trimestriel ≥ 100 % |

### 17.3 Typologies

| Distinction | A | B |
|---|---|---|
| Niveau | **Stratégique** : marge annuelle | **Opérationnel** : commandes en retard du jour |
| Temporalité | **Leading** (avancé) : pipeline qualifié, présence aux formations | **Lagging** (retardé) : CA, turnover |
| Nature | **Quantitatif** : délai en heures | **Qualitatif** : satisfaction, codée par enquête |

Un bon pilotage associe des indicateurs avancés (sur lesquels agir) et retardés (le résultat). Ajoutez des **garde-fous** (*guardrail metrics*) : réduire la durée d'appel sans faire monter le taux de rappel.

### 17.4 SMART

| Lettre | Question | Exemple |
|---|---|---|
| **S**pécifique | Quoi exactement ? | Résiliation des abonnés postpayés |
| **M**esurable | Comment ? | Résiliés / abonnés au début du mois |
| **A**tteignable | Réaliste ? | Passer de 1,8 % à 1,5 % |
| **R**elevant (pertinent) | Lié à la stratégie ? | Protège le revenu récurrent |
| **T**emporel | Pour quand ? | D'ici le 30 juin 2027 |

### 17.5 Objectifs et seuils

- **Cible** : valeur visée. **Seuils** : frontières d'alerte. **Référence** : historique, budget, benchmark.
- **Sens** : plus haut est mieux (CA), plus bas est mieux (délai), plage optimale (stock).
- Seuils statistiques pour éviter de réagir au bruit (cartes de contrôle) :

$$LC = \bar{x} \pm 3\sigma$$

Approximation usuelle : la carte de contrôle des valeurs individuelles estime $\sigma$ à partir de l'étendue mobile moyenne ($\hat\sigma = \overline{MR}/1{,}128$), pour éviter qu'une tendance ou une anomalie ne gonfle les limites.

### 17.6 KPI par fonction

| Fonction | KPI | Formule |
|---|---|---|
| Finance | Marge d'EBITDA | $EBITDA / CA$ |
| Finance | DSO (délai client) | $\frac{Créances}{CA\ TTC} \times jours$ |
| Commercial | Taux de transformation | Affaires gagnées / affaires closes |
| Marketing | CAC | Dépenses d'acquisition / nouveaux clients |
| Marketing | ROAS | CA attribué / dépense publicitaire |
| RH | Turnover | Départs / effectif moyen |
| Opérations | OTIF | Commandes à l'heure **et** complètes / commandes |
| Opérations | Rotation des stocks | Coût des ventes / stock moyen |

---

<a id="s18"></a>
## 18. Conception des KPI

### 18.1 Méthode en huit étapes

| Étape | Question clé | Exemple |
|---|---|---|
| 1. Objectif métier | Quelle décision ? | Réduire les départs de clients |
| 2. Définition | Qui est inclus/exclu ? | « Résilié » = ligne postpayée fermée, hors portabilité interne |
| 3. Formule | Numérateur, dénominateur, fenêtre | Résiliés du mois / actifs au 1er |
| 4. Sources | Système de référence, clés, qualité | CRM + facturation |
| 5. Fréquence | À quel rythme peut-on agir ? | Hebdomadaire, clôture mensuelle |
| 6. Seuils | Quand alerter ? | Cible 1,5 % ; alerte > 1,8 % |
| 7. Visualisation | Quelle comparaison montrer ? | Carte + tendance 13 mois + segments |
| 8. Interprétation | Quelle action ? | Rétention sur le segment dégradé |

**Fiche KPI à conserver** (dictionnaire) :

```text
Nom | Objectif | Formule | Unité | Grain et filtres | Fréquence | Source
Propriétaire métier | Cible et seuils | Sens favorable | Exclusions
Version et date de la définition | Mesure DAX associée
```

### 18.2 Exemples sectoriels

Les valeurs d'interprétation sont **illustratives**, ce ne sont pas des normes de marché.

#### Banque

| Champ | Taux de créances douteuses (NPL) | Coefficient d'exploitation |
|---|---|---|
| Objectif | Qualité du portefeuille | Efficience |
| Formule | $\frac{Encours\ douteux}{Encours\ brut\ total}$ | $\frac{Charges\ d'exploitation}{Produit\ net\ bancaire}$ |
| Unité / fréquence | % / mensuelle | % / trimestrielle |
| Source | Système de crédit, risques | Comptabilité |
| Interprétation | 4 % → 5 % : +1 point, analyser secteurs et millésimes | 62 % → 58 % : meilleure efficience |
| Risque | Baisse apparente due à des cessions ou à une forte croissance du crédit neuf | Baisse due à un produit exceptionnel |

#### Télécommunications

| Champ | Churn mensuel | ARPU |
|---|---|---|
| Objectif | Fidélisation | Monétisation |
| Formule | $\frac{Résiliations}{Abonnés\ au\ début}$ | $\frac{Revenu\ des\ services}{Abonnés\ moyens}$ |
| Unité / fréquence | % / mensuelle | MAD par abonné / mensuelle |
| Source | CRM, facturation | Facturation |
| Interprétation | 1,8 % : environ 18 départs pour 1 000 | Hausse possible par montée en gamme |
| Risque | Définition différente prépayé/postpayé ; cohortes mélangées | Monte si les petits clients partent |

#### E-commerce

| Champ | Taux de conversion | Abandon de panier |
|---|---|---|
| Objectif | Efficacité du parcours | Friction avant paiement |
| Formule | $\frac{Sessions\ avec\ achat}{Sessions}$ | $1 - \frac{Paniers\ convertis}{Paniers\ créés}$ |
| Unité / fréquence | % / quotidienne | % / hebdomadaire |
| Source | Web analytics + commandes | Événements web |
| Interprétation | 2,0 % → 1,7 % : vérifier trafic, mobile, paiement | 70 % : analyser l'étape de sortie |
| Risque | Robots, consentement aux cookies, mix de trafic | Panier utilisé comme liste de souhaits |

#### Retail

| Champ | Vente au m² | Taux de rupture |
|---|---|---|
| Objectif | Productivité de surface | Disponibilité |
| Formule | $\frac{CA}{Surface\ de\ vente}$ | $\frac{Références\ en\ rupture}{Références\ suivies}$ |
| Unité / fréquence | MAD/m² / mensuelle | % / quotidienne |
| Source | Caisse, référentiel magasins | Stocks |
| Interprétation | Comparer des formats semblables | 8 % sur le top 100 : urgent |
| Risque | Travaux, saisonnalité ; utiliser le **like-for-like** | Stock informatique ≠ stock en rayon |

#### Ressources humaines

| Champ | Turnover | Délai de recrutement |
|---|---|---|
| Objectif | Rétention | Efficacité du recrutement |
| Formule | $\frac{Départs}{(E_{début}+E_{fin})/2}$ | Médiane(date d'acceptation − date d'ouverture) |
| Unité / fréquence | % / mensuelle, glissante 12 mois | jours / mensuelle |
| Source | SIRH | Outil de recrutement |
| Interprétation | 12 départs / 150 = 8 % | 52 jours contre cible 45 |
| Risque | Mélanger volontaires et involontaires ; petits effectifs | Moyenne tirée par quelques postes rares ; postes non pourvus ignorés |

**Erreurs fréquentes** : trop de KPI ; dénominateur non précisé ; définition qui change sans versionnage ; taux sans volume (50 % de 2 cas).

---

<a id="p7"></a>
# PARTIE 7 — Data Visualization

<a id="s19"></a>
## 19. Fondamentaux de la visualisation

### 19.1 Définition et objectifs

**Définition** : représentation de données par des formes, positions, longueurs et couleurs.
**Objectifs** : **explorer** (comprendre), **expliquer** (communiquer), **surveiller** (détecter).
**Pourquoi** : des jeux aux mêmes moyennes et corrélations peuvent avoir des formes totalement différentes (quartet d'Anscombe) : il faut **voir** les données.

### 19.2 Encodage visuel et perception

**Encodage** : associer une variable à un canal visuel. Précision de lecture approximative (d'après Cleveland et McGill, pour des valeurs quantitatives) :

```text
Plus précis
  1. Position sur une échelle commune   (barres, points)
  2. Position sur des échelles alignées (petits multiples)
  3. Longueur
  4. Angle, pente
  5. Aire                               (bulles, treemap)
  6. Intensité ou saturation de couleur (heatmap)
Moins précis
```

La **teinte** sert à distinguer des catégories, pas à exprimer une quantité.

### 19.3 Attributs pré-attentifs

Perçus en une fraction de seconde, avant toute lecture consciente : couleur, intensité, taille, orientation, forme, position, mouvement.

✅ Un seul élément coloré sur fond gris attire immédiatement l'œil. ❌ Dix couleurs vives : plus rien ne ressort.

### 19.4 Principes de la Gestalt

| Principe | Effet | Application |
|---|---|---|
| Proximité | Les éléments proches forment un groupe | Rapprocher titre, carte et tendance |
| Similarité | Même apparence = même famille | Une couleur par entité partout |
| Enclos | Une zone délimite un groupe | Fond léger pour les filtres |
| Continuité | L'œil suit les alignements | Grille alignée |
| Fermeture | On complète les formes | Bordures inutiles |
| Connexion | Les éléments reliés sont associés | Ligne entre points d'une série |
| Figure/fond | On distingue premier et arrière-plan | Fond neutre, contraste suffisant |

### 19.5 Charge cognitive et hiérarchie

**Charge cognitive** : effort mental requis. On réduit la charge *extrinsèque* (celle de la présentation) : supprimer grilles lourdes, effets 3D, légendes éloignées, décimales inutiles. C'est l'idée du rapport **données/encre** de Tufte.

**Hiérarchie visuelle** : l'information principale en haut à gauche (en lecture de gauche à droite), plus grande et plus contrastée.

```text
Niveau 1 : la réponse      (CA 17 500 · 97 % de l'objectif)
Niveau 2 : le contexte     (tendance, comparaison)
Niveau 3 : l'explication   (par magasin, par produit)
Niveau 4 : le détail       (table, extraction)
```

### 19.6 Couleurs et accessibilité

| Palette | Usage | Exemple |
|---|---|---|
| Catégorielle | Catégories sans ordre (6 à 8 max.) | Magasins |
| Séquentielle | Du faible au fort | Densité |
| Divergente | Écarts autour d'un centre significatif | Réalisé − objectif |
| Sémantique | État | Alerte |

Le daltonisme touche environ 8 % des hommes d'ascendance nord-européenne (moins de 1 % des femmes) ; la confusion rouge/vert est la plus fréquente.

- ✅ Palette sûre (Okabe-Ito) : `#0072B2` `#E69F00` `#009E73` `#CC79A7` `#56B4E9` `#D55E00`.
- ✅ Ne jamais coder l'information **par la couleur seule** : ajouter signe, icône, libellé ou motif.
- ✅ Contraste WCAG : 4,5:1 pour le texte courant, 3:1 pour le grand texte et les éléments graphiques essentiels.
- ✅ Texte alternatif, ordre de tabulation, tableau de données accessible.
- ✅ Tester en niveaux de gris.

**Lisibilité** : unités explicites, tri signifiant, libellés horizontaux, précision utile (17,5 k plutôt que 17 500,00).

---

<a id="s20"></a>
## 20. Types de graphiques

### 20.1 Choisir selon la question

| Question métier | Graphique recommandé | Alternative |
|---|---|---|
| Qui est le plus grand ? | Barres triées | Table |
| Comment cela évolue-t-il ? | Courbe | Colonnes (peu de périodes) |
| Quelle part du total ? | Barres à 100 % | Donut (2–3 parts) |
| Comment les valeurs sont-elles distribuées ? | Histogramme | Box plot |
| Deux variables sont-elles liées ? | Nuage de points | Heatmap (données denses) |
| Qu'est-ce qui explique l'écart ? | Cascade | Barres d'écart |
| Où perd-on les prospects ? | Entonnoir | Barres par étape |
| Où cela se passe-t-il ? | Carte | Barres par région |
| Valeur actuelle vs cible ? | Carte KPI | Bullet chart |
| Valeurs exactes ? | Table, matrice | — |

### 20.2 Comparaison et évolution

#### Bar Chart (barres horizontales)
- **Objectif / données** : comparer une valeur entre catégories (1 dimension, 1 mesure).
- **Usage / exemple** : CA par produit : Laptop 16 000, Écran 12 000, Souris 1 800.
- **Avantages** : très précis, libellés longs lisibles.
- **Limites** : encombré au-delà d'une vingtaine de catégories (utiliser Top N + « Autres »).
- **Erreurs** : axe ne commençant pas à zéro ; ordre alphabétique sans raison.

#### Column Chart (colonnes)
- **Objectif / données** : comparer peu de catégories ou de périodes.
- **Usage / exemple** : CA mensuel janvier et février, 2025 contre 2026, en colonnes groupées.
- **Avantages** : intuitif.
- **Limites** : libellés longs ; les segments empilés intermédiaires se comparent mal.
- **Erreurs** : axe tronqué ; trop de séries.

#### Line Chart (courbe)
- **Objectif / données** : tendance sur un axe **ordonné** (temps).
- **Usage / exemple** : CA sur 24 mois avec ligne d'objectif.
- **Avantages** : tendance, saisonnalité, ruptures.
- **Limites** : illisible au-delà de 4–5 séries (petits multiples).
- **Erreurs** : relier des catégories non ordonnées ; cacher les périodes sans données. L'axe peut ne pas partir de zéro si c'est clairement indiqué.

#### Area Chart (aires)
- **Objectif / données** : évolution d'un volume, ou composition empilée dans le temps.
- **Usage / exemple** : abonnés par offre.
- **Avantages** : souligne le volume.
- **Limites** : occlusion ; seules la base et le total se lisent bien.
- **Erreurs** : empiler des taux ou des valeurs négatives.

### 20.3 Composition

#### Pie Chart (secteurs)
- **Objectif / données** : part d'un tout, valeurs positives et exclusives.
- **Usage / exemple** : Informatique 94 % / Accessoires 6 % du CA.
- **Avantages** : message « partie du tout » immédiat.
- **Limites** : angles peu précis.
- **Erreurs** : plus de 3–4 parts ; 3D ; total différent de 100 %.

#### Donut Chart (anneau)
- **Objectif / données** : comme le camembert, avec un total au centre.
- **Usage / exemple** : répartition CDI/CDD et effectif total.
- **Avantages** : place pour le chiffre clé.
- **Limites** : lecture encore moins angulaire.
- **Erreurs** : comparer plusieurs donuts entre eux.

#### Treemap
- **Objectif / données** : composition **hiérarchique** à nombreuses feuilles, valeurs positives.
- **Usage / exemple** : CA Catégorie → Produit.
- **Avantages** : dense.
- **Limites** : aires difficiles à comparer ; petites cases illisibles.
- **Erreurs** : utiliser la couleur sans légende ; montrer une évolution.

#### Waterfall (cascade)
- **Objectif / données** : décomposer le passage d'une valeur initiale à finale.
- **Usage / exemple** : CA 2025 12 300 → Casablanca −4 800 (8 300 → 3 500) → Rabat +10 000 (4 000 → 14 000) → CA 2026 17 500.
- **Avantages** : explique un écart.
- **Limites** : effets d'ordre et d'interaction (prix × volume).
- **Erreurs** : contributions qui ne ferment pas au total.

### 20.4 Distribution et relation

#### Histogram
- **Objectif / données** : distribution d'**une** variable continue découpée en classes.
- **Usage / exemple** : montants des transactions.
- **Avantages** : forme, asymétrie, pics multiples.
- **Limites** : dépend de la largeur des classes. ⚠️ Pas de visuel dédié natif : créez des **classes** (*Nouveau groupe → compartiments*) puis des colonnes.
- **Erreurs** : le confondre avec un graphique en barres (catégories).

#### Box Plot
- **Objectif / données** : comparer des distributions (médiane, quartiles, valeurs extrêmes).
- **Usage / exemple** : délais de traitement par agence.
- **Avantages** : compact.
- **Limites** : masque la multimodalité ; peu connu des métiers. ⚠️ Pas natif dans Power BI : visuel AppSource, Python/R ou construction avec barres d'erreur.
- **Erreurs** : supprimer les valeurs extrêmes sans enquête.

$$IQR = Q_3 - Q_1,\qquad \text{valeur atypique si } x < Q_1 - 1{,}5\,IQR \text{ ou } x > Q_3 + 1{,}5\,IQR$$

#### Scatter Plot
- **Objectif / données** : relation entre deux variables numériques, une marque par entité.
- **Usage / exemple** : surface × CA par magasin.
- **Avantages** : corrélation, groupes, atypiques.
- **Limites** : superposition des points ; échantillonnage possible sur gros volumes.
- **Erreurs** : conclure à la causalité ; oublier le champ « détails », qui agrège tout en un point.

#### Bubble Chart
- **Objectif / données** : nuage + 3ᵉ variable en **aire** de bulle.
- **Usage / exemple** : volume × marge %, taille = CA.
- **Avantages** : trois dimensions en une vue.
- **Limites** : tailles peu précises, chevauchements.
- **Erreurs** : taille représentant une valeur négative ; trop de bulles.

#### Heatmap
- **Objectif / données** : motifs dans un croisement de deux dimensions.
- **Usage / exemple** : appels par jour × heure.
- **Avantages** : repère les pics.
- **Limites** : valeurs peu précises. Dans Power BI : **matrice** avec mise en forme conditionnelle.
- **Erreurs** : dégradé rouge-vert ; échelle dominée par une valeur extrême.

### 20.5 Processus, état, détail, géographie

#### Funnel (entonnoir)
- **Objectif / données** : volumes à des étapes **séquentielles** d'un même ensemble.
- **Usage / exemple** : 1 000 visites → 200 paniers → 60 paiements → 45 achats.
- **Avantages** : pertes visibles.
- **Limites** : suppose un parcours linéaire.
- **Erreurs** : étapes non incluses les unes dans les autres ; cohortes différentes.

#### Gauge (jauge)
- **Objectif / données** : une valeur sur une plage avec cible.
- **Usage / exemple** : atteinte 97 %.
- **Avantages** : familier.
- **Limites** : beaucoup d'espace pour un seul chiffre ; pas de tendance.
- **Erreurs** : plusieurs jauges côte à côte ; bornes arbitraires.

#### KPI Card
- **Objectif / données** : un chiffre clé avec référence.
- **Usage / exemple** : « CA 2026 : 17 500 MAD · +42 % vs N-1 comparable ».
- **Avantages** : lecture instantanée.
- **Limites** : sans contexte, ininterprétable.
- **Erreurs** : dix cartes ; période non indiquée.

#### Table
- **Objectif / données** : valeurs exactes et listes d'actions.
- **Usage / exemple** : commandes en retard.
- **Avantages** : précision, export.
- **Limites** : tendances invisibles.
- **Erreurs** : des milliers de lignes non filtrées.

#### Matrix
- **Objectif / données** : tableau croisé hiérarchique avec sous-totaux.
- **Usage / exemple** : magasin × mois.
- **Avantages** : drill-down et mise en forme.
- **Limites** : dense ; totaux à expliquer pour les mesures non additives.
- **Erreurs** : trop de niveaux développés.

#### Cartes (Map Visualizations)
- **Objectif / données** : phénomène dont la **localisation** importe.
- **Usage / exemple** : bulles de CA par ville ; choroplèthe de taux par région.
- **Avantages** : motifs spatiaux.
- **Limites** : les grandes surfaces dominent visuellement ; géocodage ambigu.
- **Erreurs** : colorer des **volumes bruts** (préférer des taux) ; catégorie de données non renseignée (ville, pays). ⚠️ Utilisez **Azure Maps** ; des paramètres d'administration peuvent s'appliquer et les données sont traitées par un service cartographique.

**À retenir** : position et longueur avant angle et aire ; le graphique découle de la **question**.

---

<a id="s21"></a>
## 21. Principes de conception des dashboards

### 21.1 Définition et types

**Définition** : vue d'ensemble permettant de surveiller des objectifs et de repérer où agir.

| | Opérationnel | Analytique | Stratégique |
|---|---|---|---|
| Public | Équipes | Analystes, managers | Direction |
| Fraîcheur | Proche temps réel | Jour, semaine | Mois, trimestre |
| Contenu | Alertes, files | Segmentation, drill | 4–6 KPI, tendances |
| Interaction | Faible, rapide | Forte | Limitée |

### 21.2 Structure efficace

```text
┌───────────────────────────────────────────────────────────────┐
│ Titre explicite · période · fraîcheur des données    [Filtres]│
├──────────────┬──────────────┬──────────────┬──────────────────┤
│ KPI 1 + écart│ KPI 2 + écart│ KPI 3 + écart│ KPI 4 + écart    │
├──────────────┴──────────────┴──────────────┼──────────────────┤
│ Tendance principale vs objectif            │ Écart par entité │
├────────────────────────────────────────────┼──────────────────┤
│ Explication (produits, causes)             │ Actions / détail │
└────────────────────────────────────────────┴──────────────────┘
```

Règle : **vue d'ensemble d'abord, zoom et filtres ensuite, détail à la demande** (Shneiderman).

### 21.3 Règles de conception

| Sujet | Recommandation |
|---|---|
| Disposition | Grille, marges régulières, lecture en Z ou F |
| Densité | Environ 5 à 8 visuels principaux par page |
| Couleurs | Gris pour le contexte, une couleur d'accent, sens constant |
| Titres | Porteurs de message : « Rabat tire la croissance 2026 » |
| Annotations | Expliquer les ruptures (promo, changement de système) |
| Filtres | Peu, visibles, avec état par défaut pertinent |
| Cohérence | Mêmes positions, formats, couleurs et vocabulaire sur toutes les pages |
| Responsive | Power BI ne réorganise pas librement : créer la **mise en page mobile** dédiée |
| Accessibilité | Texte alternatif, ordre de tabulation, contraste |
| Performance | Chaque visuel = requêtes ; limiter segments et cartes |

⚠️ Un titre rédigé en dur (« Rabat tire la croissance ») devient faux au refresh : utilisez un **titre dynamique** pour les constats chiffrés.

```dax
Titre Tendance =
VAR v = [Croissance Annuelle Comparable %]
RETURN
IF ( ISBLANK ( v ), "Chiffre d'affaires",
     "CA " & IF ( v >= 0, "en hausse de ", "en baisse de " )
          & FORMAT ( ABS ( v ), "0.0 %", "fr-FR" ) & " vs N-1" )
```

La chaîne de format dépend de la culture : vérifiez le rendu dans votre environnement.

### 21.4 UX

Concevoir pour une **personne** et une **tâche** : qui, quand, sur quel écran, pour quelle décision ? Tester en demandant à un utilisateur : « Que faut-il faire aujourd'hui ? ». S'il ne répond pas en une dizaine de secondes, revoir la page.

### 21.5 Méthode pas à pas

1. **Interviewer** : décisions, questions, fréquence.
2. **Rédiger** les questions et le dictionnaire KPI.
3. **Vérifier** la disponibilité et la qualité des données.
4. **Maquetter** sur papier ou en fil de fer ; faire valider.
5. **Modéliser** (étoile) et écrire les mesures ; les tester dans une matrice.
6. **Construire** : KPI, tendance, explication, détail.
7. **Harmoniser** thème, formats, titres.
8. **Tester** : exactitude, filtres extrêmes, vide, sécurité, mobile, performance.
9. **Publier**, former, documenter.
10. **Mesurer l'usage** et supprimer ce qui ne sert pas.

---

<a id="p8"></a>
# PARTIE 8 — Data Storytelling

<a id="s22"></a>
## 22. Fondamentaux du Data Storytelling

### 22.1 Définition

**Définition** : combiner données, visualisation et récit pour faire comprendre un constat et conduire à une décision.

| Data Visualization | Data Storytelling |
|---|---|
| Montre les données | Dit ce qu'elles signifient pour une décision |
| Souvent exploratoire | Orienté vers un message |
| L'utilisateur cherche | L'auteur guide |

### 22.2 De la donnée à l'action

```text
Donnée      : CA Casablanca 2026 = 3 500
Information : −58 % par rapport à 2025 (8 300)
Insight     : le recul vient surtout de l'absence de vente de Laptop (8 000 en 2025)
Action      : vérifier disponibilité, prix et suivi des clients IT à Casablanca
Suivi       : CA Laptop Casablanca, revue dans 4 semaines
```

Sur 7 lignes de vente, ce constat est **anecdotique** : une seule vente le renverse. Dire la taille de l'échantillon fait partie de l'histoire.

### 22.3 Structure du récit

**Contexte** (objectif, périmètre) → **Tension** (écart, problème) → **Analyse** (causes, preuves) → **Résolution** (recommandation) → **Suivi**.

Pour un décideur, inversez : **conclusion d'abord** (principe de la pyramide), preuves ensuite.

### 22.4 Tendances, anomalies, écarts

- **Tendance** : direction durable. Comparer à la saisonnalité (N-1), lisser, éviter de conclure sur deux points.
- **Anomalie** : écart inhabituel. Vérifier dans l'ordre : **la donnée** (doublon, chargement partiel, définition), puis le **métier** (événement), puis seulement conclure.
- **Écart** : décomposer par dimension, ou en volume / prix / mix :

$$\Delta CA = \underbrace{(Q_1 - Q_0)P_0}_{\text{effet volume}} + \underbrace{(P_1 - P_0)Q_1}_{\text{effet prix}}$$

Cette identité est exacte pour un produit unique ; avec plusieurs produits, ajoutez un **effet mix**.

### 22.5 Adapter à l'audience

| Audience | Veut savoir | Format |
|---|---|---|
| Direction | Impact, risque, décision | Une page, 3 messages |
| Manager | Causes et leviers | Dashboard + plan d'action |
| Opérationnel | Quoi traiter | Liste priorisée |
| Pair technique | Méthode, limites | Notebook, annexes |

### 22.6 Éviter les interprétations abusives

| Piège | Exemple | Parade |
|---|---|---|
| Corrélation ≠ causalité | Glaces et noyades | Test, variables de confusion |
| Paradoxe de Simpson | La tendance globale s'inverse par segment | Segmenter |
| Biais de survie | N'étudier que les clients restés | Inclure les partis |
| Petits effectifs | +100 % de 1 à 2 | Montrer les volumes |
| Période choisie | Départ sur un creux | Fenêtre justifiée et plus longue |
| Régression vers la moyenne | « La formation a redressé les pires agences » | Groupe témoin |
| Axe tronqué, double axe | Écart exagéré, fausse corrélation | Axes honnêtes, deux graphiques |

---

<a id="s23"></a>
## 23. Présentation des résultats

### 23.1 Présenter à un manager

Modèle en cinq phrases : **conclusion** → **chiffre clé avec référence** → **cause la plus probable** (et niveau de certitude) → **recommandation** → **décision attendue**.

> « Nous sommes à 97 % de l'objectif à fin février (17 500 pour 18 000 MAD). L'écart vient de Casablanca, à 78 % (3 500 pour 4 500), alors que Rabat dépasse (104 %). Je recommande de revoir le suivi commercial de Casablanca ; pouvons-nous y affecter deux jours cette semaine ? »

### 23.2 Expliquer un KPI qui diminue

1. Confirmer que la baisse est **réelle** (données, définition, calendrier : nombre de jours ouvrés).
2. Mesurer l'ampleur en absolu et en relatif, et la comparer à la variabilité habituelle.
3. Décomposer : temps, région, produit, segment, numérateur/dénominateur.
4. Formuler des hypothèses et dire ce qui les confirmerait.
5. Proposer action, responsable, date de revue.

> « Le taux de conversion passe de 2,0 % à 1,7 %. Le numérateur est stable, le trafic a augmenté de 18 % avec une campagne : il s'agit probablement d'un changement de mix. À confirmer en isolant le trafic hors campagne. »

### 23.3 Communiquer une tendance

Horizon, point de départ, pente, saisonnalité, incertitude.
> « Sur 12 mois, le délai médian de livraison augmente d'environ 0,2 jour par mois, hors pic de décembre. Sans action, la cible de 3 jours serait dépassée au printemps — projection linéaire, donc indicative. »

### 23.4 Présenter une anomalie

Quoi, quand, combien, vérifications faites, hypothèses, urgence.
> « Le 14, les virements de l'agence Centre sont six fois supérieurs à la normale. Aucun doublon détecté. Une opération de paie d'entreprise est plausible mais non confirmée : à vérifier aujourd'hui avec l'agence. Ce n'est pas une preuve de fraude. »

### 23.5 Formuler des recommandations

| Élément | Exemple |
|---|---|
| Action | Relancer les paniers abandonnés sur mobile |
| Preuve | 70 % des abandons à l'étape paiement mobile |
| Impact attendu | Fourchette, avec hypothèses |
| Coût / risque | 5 jours de développement |
| Responsable / échéance | Équipe web, fin de mois |
| Mesure de succès | Test A/B sur la conversion |

### 23.6 Construire une présentation analytique

```text
1. Synthèse : la réponse et la décision demandée
2. Contexte et objectif
3. Trois constats, un graphique par message
4. Causes et limites
5. Options et recommandation
6. Plan et indicateurs de suivi
Annexes : méthode, définitions, détails
```

**Test** : lire uniquement les titres des diapositives doit raconter toute l'histoire.

---

<a id="p9"></a>
# PARTIE 9 — Performance et bonnes pratiques

<a id="s24"></a>
## 24. Optimisation Power BI

### 24.1 VertiPaq

**Définition** : moteur de stockage **en colonnes, en mémoire**, des modèles Import.
**Fonctionnement** : chaque colonne est encodée puis compressée, par **segments** (environ un million de lignes par défaut dans Power BI).

| Technique | Principe | Favorisée par |
|---|---|---|
| Encodage par valeur | Stocke des entiers dérivés de la valeur | Entiers à plage réduite |
| Encodage par dictionnaire (*hash*) | Dictionnaire des valeurs distinctes + index | Texte, peu de valeurs distinctes |
| *Run-Length Encoding* | « Rabat × 10 000 » au lieu de 10 000 répétitions | Longues suites identiques |

**À retenir** : la **cardinalité** (nombre de valeurs distinctes) pèse souvent plus que le nombre de lignes.

### 24.2 Storage Engine vs Formula Engine

```text
Requête DAX ─► Formula Engine (FE) : planifie, logique complexe, principalement mono-thread
                    │  demandes de données simples (xmSQL)
                    ▼
               Storage Engine (SE) : scans et agrégations, multi-thread, avec cache
                    │  VertiPaq (mémoire)  ou  SQL vers la source (DirectQuery)
                    ▼
               « datacaches » renvoyés au FE ─► résultat
```

✅ Viser un travail fait surtout par le SE, avec peu de requêtes et des datacaches petits.
❌ Signaux d'alerte : `CallbackDataID` (le SE rappelle le FE ligne par ligne), milliers de requêtes SE, matérialisation de millions de lignes.

### 24.3 Optimiser le modèle

| Action | Effet |
|---|---|
| Supprimer les colonnes inutiles (GUID, commentaires, audit) | Fort |
| Filtrer l'historique inutile | Fort |
| Séparer date et heure ; arrondir les horodatages | Réduit la cardinalité |
| Décimal fixe ou entier plutôt que flottant | Meilleure compression |
| Schéma en étoile, dimensions textuelles | Requêtes plus simples |
| Désactiver date/heure automatique | Supprime des tables cachées |
| Colonnes calculées en amont (source, M) | Meilleure compression, refresh plus simple |
| Agréger le grain si le détail est inutile | Très fort |
| Désactiver *Disponible dans MDX* pour certaines colonnes masquées à forte cardinalité | Économise des structures (avancé ; vérifier l'usage Excel) |

### 24.4 Optimiser le DAX

```dax
-- ❌ Recalcule [CA N-1] et filtre une table de faits entière
Lent =
IF (
    CALCULATE ( [CA], FILTER ( FactSales, FactSales[StoreKey] = "S1" ) ) > 0,
    CALCULATE ( [CA], FILTER ( FactSales, FactSales[StoreKey] = "S1" ) )
)

-- ✅ Filtre de colonne + variable
Rapide =
VAR v = CALCULATE ( [CA], KEEPFILTERS ( DimStore[StoreKey] = "S1" ) )
RETURN IF ( v > 0, v )
```

Règles : filtrer des **colonnes**, pas des tables ; `DIVIDE` pour les dénominateurs incertains ; `VAR` pour réutiliser ; éviter `IF`/`FORMAT`/transitions de contexte dans les itérateurs volumineux ; itérer sur la plus petite granularité nécessaire (`VALUES(colonne)` et non la table de faits) ; éviter de remplacer les vides par zéro sans besoin.

### 24.5 Mesurer avant d'optimiser

**Performance Analyzer** (Desktop) : *Optimiser → Analyseur de performances → Démarrer → Actualiser les visuels*.

| Durée | Signification | Piste |
|---|---|---|
| Requête DAX | Temps du moteur | Mesures, modèle |
| Affichage visuel | Rendu | Moins de points |
| Autre | Attente des autres visuels, préparation | Moins de visuels |
| DirectQuery | Temps à la source | Index, agrégations |

**DAX Studio** (outil communautaire gratuit) : exécuter la requête copiée, activer **Server Timings** et **Query Plan** (FE/SE, requêtes), **VertiPaq Analyzer** (taille et cardinalité par colonne). Videz le cache pour comparer à froid. **Best Practice Analyzer** (Tabular Editor) détecte des anti-motifs. La vue Requêtes DAX de Desktop permet de tester sans outil externe.

**Méthode** : mesurer → isoler le visuel le plus lent → analyser FE/SE → modifier **une** chose → remesurer → vérifier que le résultat est identique.

### 24.6 Gros volumes

Import avec incrémental → agrégations → modèles composites → Direct Lake → DirectQuery optimisé. ⚠️ Format de stockage de grand modèle : PPU ou capacité.

<a id="incremental"></a>
### 24.7 Incremental Refresh

**Définition** : partitionnement automatique d'une table par date ; seules les périodes récentes sont rechargées.
**Fonctionnement** :

1. Créer deux paramètres **date/heure** nommés exactement `RangeStart` et `RangeEnd`.
2. Filtrer la table avec ces paramètres (une borne inclusive, l'autre exclusive).
3. Définir la politique : période archivée (ex. 5 ans) et période actualisée (ex. 10 jours).
4. Publier et lancer un premier refresh (long : il crée les partitions).

```m
Filtre = Table.SelectRows(Source,
    each [OrderDateTime] >= RangeStart      // inclusif
     and [OrderDateTime] <  RangeEnd)       // exclusif : pas de doublon aux frontières
```

⚠️ Disponible en Pro, PPU, Premium et Embedded ; la partition **temps réel** DirectQuery exige Premium/PPU/capacité adaptée. Le pliage est fortement nécessaire : sans lui, chaque partition peut relire toute la source. Les corrections anciennes, hors fenêtre, ne sont pas reprises (option de détection des changements ou refresh ciblé par XMLA). Un modèle modifié et republié peut nécessiter un rechargement complet.

### 24.8 Checklist performance

- [ ] Colonnes et historique strictement nécessaires
- [ ] Étoile, pas de bidirectionnel inutile
- [ ] Cardinalités élevées traitées
- [ ] Mesures lentes identifiées et mesurées
- [ ] Peu de visuels et de segments par page
- [ ] Refresh surveillé, incrémental si utile

---

<a id="s25"></a>
## 25. Sécurité et gouvernance

### 25.1 Rôles et permissions

| Couche | Contrôle |
|---|---|
| Tenant | Paramètres d'administration (export, partage externe) |
| Workspace | Viewer, Contributor, Member, Admin |
| Élément | Lecture, partage, **Build** (créer sur le modèle) |
| Données | RLS (lignes), OLS (objets) |
| Source | Droits SQL, OneLake |

✅ Moindre privilège, groupes Entra ID, revue périodique des accès, retrait à la sortie d'un salarié.

### 25.2 Row-Level Security

**Définition** : rôles dont les expressions DAX filtrent les lignes visibles par utilisateur.
**Fonctionnement** : le filtre s'ajoute à **toute** requête et se propage par les relations ; `REMOVEFILTERS` ne le supprime pas.
**Mise en place** : Modélisation → Gérer les rôles → publier → ajouter les membres dans le Service → tester avec *Afficher en tant que*.

**Statique** :

```dax
-- Rôle « Rabat », table DimStore
DimStore[City] = "Rabat"
```

**Dynamique** :

```text
SecUserStore (UserEmail, StoreKey)  *──1  DimStore  1──*  FactSales
```

```dax
-- Filtre du rôle sur DimStore
DimStore[StoreKey]
    IN CALCULATETABLE (
        VALUES ( SecUserStore[StoreKey] ),                        -- magasins autorisés
        SecUserStore[UserEmail] = USERPRINCIPALNAME ()            -- identité connectée
    )
```

Filtrez aussi `SecUserStore` (`SecUserStore[UserEmail] = USERPRINCIPALNAME()`) et masquez-la, pour ne pas exposer la liste des droits.

⚠️ Points critiques :

- La RLS ne s'applique **pas** aux rôles Admin, Member et Contributor du workspace : les lecteurs doivent être **Viewer** ou utiliser l'application.
- Plusieurs rôles attribués à un même utilisateur se **cumulent** (union).
- La RLS propage en sens unique par défaut, sauf activation explicite du filtre de sécurité bidirectionnel.
- En Live Connection sur Analysis Services, la sécurité se définit dans le modèle source.
- Les principaux de service ne peuvent pas être ajoutés aux rôles RLS.
- Tester avec un utilisateur sans droit : il doit voir **rien**, pas tout.

### 25.3 Object-Level Security

**Définition** : masque des **tables ou colonnes** (et leurs métadonnées) à un rôle, par exemple le salaire.
**Fonctionnement** : se définit par un outil externe (Tabular Editor) ou les métadonnées du modèle (TMDL), pas dans l'éditeur de rôles classique.
**Limites** : les mesures et visuels dépendant d'un objet masqué échouent pour ce rôle ; prévoyez des pages distinctes. La combinaison de rôles RLS et OLS doit être conçue avec soin (certaines combinaisons provoquent des erreurs).
❌ Masquer une colonne (*Hide*) n'est **pas** une sécurité.

### 25.4 Sensitivity Labels

Étiquettes **Microsoft Purview Information Protection** (Public, Interne, Confidentiel…), pouvant suivre les données dans certains exports et appliquer un chiffrement. ⚠️ Licences et configuration d'administration requises. Une étiquette **classifie et protège des fichiers** ; elle ne remplace pas RLS ou les droits.

### 25.5 Gouvernance

| Élément | Pratique |
|---|---|
| Rôles humains | Propriétaire métier, *data steward*, équipe technique |
| Certification | Modèles **promus** ou **certifiés** |
| Catalogue et lignage | Vue de lignage, analyse d'impact, Purview |
| Cycle de vie | Git (projets PBIP), environnements séparés, revue ; ⚠️ intégration Git de workspace et pipelines selon capacité/licence |
| Conformité | Données personnelles : au Maroc, loi 09-08 et CNDP ; RGPD si personnes dans l'UE |
| Supervision | Métriques d'usage, journaux d'audit, alertes de refresh |

### 25.6 Documentation d'un modèle

```text
Finalité et périmètre · Propriétaire · Sources et fréquence · Grain de chaque fait
Schéma · Dictionnaire des mesures (définition métier + DAX) · Règles de sécurité
Contrôles qualité · Limites connues · Historique des versions
```

Renseignez la propriété **Description** des tables, colonnes et mesures : elle s'affiche à l'utilisateur et sert aux assistants IA.

### 25.7 Qualité et fiabilité

| Dimension | Contrôle |
|---|---|
| Exactitude | Rapprochement avec la référence |
| Complétude | Taux de valeurs manquantes |
| Cohérence | Mêmes totaux entre rapports |
| Unicité | Clés sans doublon |
| Validité | Formats, bornes |
| Fraîcheur | Âge de la dernière donnée |

```dax
Dernière Donnée = CALCULATE ( MAX ( FactSales[OrderDate] ), REMOVEFILTERS () )

Lignes Sans Produit =
CALCULATE ( COUNTROWS ( FactSales ),
            FILTER ( FactSales, ISBLANK ( RELATED ( DimProduct[ProductKey] ) ) ) ) + 0
```

`Lignes Sans Produit` doit rester à 0. La date du dernier **refresh** et la date de la dernière **donnée** sont deux informations différentes : affichez la seconde.

---

<a id="p10"></a>
# PARTIE 10 — Cas pratiques complets

Les données et résultats d'interprétation de ces projets sont **fictifs** et servent à illustrer la démarche.

<a id="projet1"></a>
## Projet 1 — Dashboard commercial (niveau débutant → intermédiaire)

### 1. Contexte
Une enseigne veut suivre ses ventes mensuelles ; les données arrivent en CSV par magasin.

### 2. Structure des données

| Fichier | Colonnes |
|---|---|
| `sales_YYYY_MM.csv` | order_id, line_no, order_date, customer_code, product_code, store_code, qty, unit_price, discount_rate |
| `products.xlsx` | product_code, name, category, unit_cost |
| `customers.csv` | customer_code, name, segment, city |
| `stores.xlsx` | store_code, city, region |

### 3. Problématique
*Où et sur quoi la performance commerciale progresse ou recule, et que faire ?*

### 4. Étapes
Cadrage → profilage → ETL → modèle → mesures → recette → pages → publication.

### 5. Power Query

```m
let
    Fichiers = Folder.Files(pDossierVentes),                       // tous les fichiers
    Csvs = Table.SelectRows(Fichiers, each Text.Lower([Extension]) = ".csv"
                                      and Text.StartsWith([Name], "sales_")),
    Lire = Table.AddColumn(Csvs, "T", each Table.PromoteHeaders(
              Csv.Document([Content], [Delimiter=";", Encoding=65001]))),
    Empiler = Table.Combine(Lire[T]),                              // append
    Types = Table.TransformColumnTypes(Empiler,
              {{"order_id", type text}, {"line_no", Int64.Type}, {"order_date", type date},
               {"customer_code", type text}, {"product_code", type text},
               {"store_code", type text}, {"qty", Int64.Type},
               {"unit_price", Currency.Type}, {"discount_rate", type number}}, "fr-FR"),
    Uniques = Table.Distinct(Types, {"order_id", "line_no"}),      // clé du grain
    Valides = Table.SelectRows(Uniques, each [qty] <> null and [qty] > 0),
    Montant = Table.AddColumn(Valides, "sales_amount",
              each [qty] * [unit_price] * (1 - ([discount_rate] ?? 0)), Currency.Type)
in
    Montant
```

Ajoutez le coût unitaire par fusion avec les produits, puis `cost_amount = qty * unit_cost`. ⚠️ Un coût qui varie dans le temps doit être **historisé**. Les retours (quantités négatives) sont ici exclus : en réel, traitez-les explicitement plutôt que de les jeter.

### 6. Modèle
`Sales` (fait) — `Date`, `Product`, `Customer`, `Store` (dimensions), étoile 1:\*.

### 7. Mesures DAX

```dax
CA = SUM ( Sales[sales_amount] )
Marge = [CA] - SUM ( Sales[cost_amount] )
Marge % = DIVIDE ( [Marge], [CA] )
Commandes = DISTINCTCOUNT ( Sales[order_id] )
Panier = DIVIDE ( [CA], [Commandes] )
Clients Acheteurs = DISTINCTCOUNT ( Sales[customer_code] )
CA YTD = TOTALYTD ( [CA], 'Date'[Date] )
CA N-1 = CALCULATE ( [CA], SAMEPERIODLASTYEAR ( 'Date'[Date] ) )
YoY % = DIVIDE ( [CA] - [CA N-1], [CA N-1] )

Remise Moyenne Pondérée =
VAR Brut = SUMX ( Sales, Sales[qty] * Sales[unit_price] )   -- CA avant remise
RETURN DIVIDE ( Brut - [CA], Brut )
```

### 8. Visualisations

| Page | Visuels |
|---|---|
| Synthèse | Cartes CA, Marge %, Commandes, YoY ; courbe N vs N-1 ; barres par région |
| Produits | Barres Top N ; nuage CA × Marge % ; matrice catégorie/produit |
| Clients | Segment × mois ; top clients |
| Détail | Extraction par magasin |

### 9. Interprétation (exemple)
CA +8 % mais marge % de 27 % à 24 % : la croissance est achetée par les remises, concentrées sur une catégorie.

### 10. Recommandations
Plafonner les remises par catégorie avec validation ; tester sur quelques magasins ; suivre marge en valeur **et** volume pour vérifier que les ventes résistent.

<a id="projet2"></a>
## Projet 2 — Dashboard bancaire (niveau intermédiaire)

### 1. Contexte
Une banque de détail pilote ses agences.

### 2. Structure

| Table | Grain | Colonnes |
|---|---|---|
| `FactTransaction` | Une transaction | tx_id, datetime, account_key, branch_key, product_key, channel, type, amount, fee, status |
| `FactBalance` | Compte × fin de mois | account_key, date, balance |
| `DimBranch`, `DimCustomer`, `DimProduct`, `DimAccount`, `DimDate` | — | Attributs |

### 3. Problématique
*Quelles agences sur/sous-performent, comment évoluent les usages, quelles opérations sont inhabituelles ?*

### 4. Étapes
Gouvernance et anonymisation d'abord → ETL → modèle à deux faits → mesures → règles d'anomalies → récit.

### 5. Power Query

```m
let
    Src = Sql.Database(pServeur, pBase){[Schema="bi", Item="vw_Transactions"]}[Data],
    Cols = Table.SelectColumns(Src, {"tx_id","datetime","account_key","branch_key",
                                     "product_key","channel","type","amount","fee","status"}),
    Ok = Table.SelectRows(Cols, each [status] = "COMPLETED"),       // exclut les rejets
    D = Table.AddColumn(Ok, "date", each Date.From([datetime]), type date),  // clé calendrier
    F = Table.RemoveColumns(D, {"datetime", "status"})              // baisse la cardinalité
in
    F
```

Aucun nom ni numéro de compte en clair dans le modèle analytique.

### 6. Modèle

```text
DimDate ─┬─► FactTransaction ◄─┬─ DimBranch
         └─► FactBalance     ◄─┘
DimAccount ─► FactTransaction, FactBalance        DimProduct ─► les deux (via clé ou attribut)
```

### 7. Mesures

```dax
Volume Transactions = SUM ( FactTransaction[amount] )
Nb Transactions = COUNTROWS ( FactTransaction )
Commissions = SUM ( FactTransaction[fee] )
Part Digitale % =
DIVIDE ( CALCULATE ( [Nb Transactions],
                     KEEPFILTERS ( FactTransaction[channel] IN { "WEB", "MOBILE" } ) ),
         [Nb Transactions] )

Encours Fin Période =                                   -- semi-additif
CALCULATE (
    SUM ( FactBalance[balance] ),
    LASTNONBLANK ( DimDate[Date], CALCULATE ( COUNTROWS ( FactBalance ) ) )
)

Volume Moyen Réseau =
AVERAGEX ( ALL ( DimBranch ), [Volume Transactions] )

Indice Agence = DIVIDE ( [Volume Transactions], [Volume Moyen Réseau] ) * 100

Z Score Jour =
VAR Jour = SELECTEDVALUE ( DimDate[Date] )
VAR Historique =
    CALCULATETABLE (
        ADDCOLUMNS ( VALUES ( DimDate[Date] ), "v", [Volume Transactions] ),
        DATESBETWEEN ( DimDate[Date], Jour - 90, Jour - 1 )   -- 90 jours AVANT le jour testé
    )
VAR Moy = AVERAGEX ( Historique, [v] )
VAR Ecart = STDEVX.S ( Historique, [v] )
RETURN
IF ( NOT ISBLANK ( Jour ) && NOT ISBLANK ( [Volume Transactions] ),
     DIVIDE ( [Volume Transactions] - Moy, Ecart ) )
```

$$z = \frac{x - \mu}{\sigma}$$

Un |z| > 3 est un **signal à examiner**, pas une preuve de fraude. Les montants sont asymétriques et saisonniers : comparez à des jours équivalents, ou utilisez médiane et MAD. Les jours sans transaction sont ici ignorés.

Équivalent SQL (robuste pour le traitement en amont) :

```sql
WITH daily AS (                                   -- un total par agence et par jour
    SELECT branch_key, tx_date, SUM(amount) AS total
    FROM   transactions
    GROUP  BY branch_key, tx_date
),
stats AS (
    SELECT d.*,
           AVG(total)    OVER w AS moy,           -- moyenne des 30 lignes précédentes
           STDDEV(total) OVER w AS ecart          -- STDEV sous SQL Server
    FROM   daily d
    WINDOW w AS (PARTITION BY branch_key ORDER BY tx_date
                 ROWS BETWEEN 30 PRECEDING AND 1 PRECEDING)
)
SELECT *, (total - moy) / NULLIF(ecart, 0) AS z   -- évite la division par zéro
FROM   stats;
```

La clause `WINDOW` nommée n'existe pas dans tous les moteurs (ni dans les anciennes versions de SQL Server) ; `ROWS` compte des lignes, pas des jours calendaires.

### 8. Visualisations
Cartes (volume, commissions, part digitale) ; courbe par canal ; barres de l'indice agence ; nuage clients actifs × commissions ; courbe quotidienne avec anomalies marquées ; table d'investigation.

### 9. Interprétation et data storytelling
« La part digitale passe de 48 % à 57 % en un an. Les agences au guichet majoritaire ont moins de commissions par client. Un pic isolé à l'agence Centre correspond à un jour de paie : à confirmer avant de le classer. »

### 10. Recommandations
Accompagner la migration digitale des agences en retard ; comparer les agences **à profil égal** (urbain/rural, taille) ; instaurer un circuit d'examen des alertes avec retour sur les faux positifs.

<a id="projet3"></a>
## Projet 3 — Dashboard RH (niveau avancé)

### 1. Contexte
La direction veut comprendre départs et recrutements.

### 2. Structure

| Table | Grain | Colonnes |
|---|---|---|
| `Employee` | Un employé (hypothèse : une seule période d'emploi) | emp_id, dept_key, gender, birth_date, hire_date, exit_date, exit_type |
| `Recruitment` | Une demande de poste | req_id, dept_key, open_date, accept_date, source |
| `Salary` | Employé × mois | emp_id, month, gross_salary |
| `Department`, `Date` | — | Attributs |

### 3. Problématique
*Où le turnover menace-t-il l'activité, et le recrutement compense-t-il ?*

### 4. Étapes
Cadrage confidentialité → ETL → modèle → mesures semi-additives → sécurité → dashboard.

### 5. Power Query

```m
let
    Src = Excel.Workbook(File.Contents(pFichierRH), null, true)
             {[Item="tblEmployes", Kind="Table"]}[Data],
    T = Table.TransformColumnTypes(Src,
          {{"emp_id", type text}, {"hire_date", type date}, {"exit_date", type date},
           {"birth_date", type date}}, "fr-FR"),
    Controle = Table.SelectRows(T, each [hire_date] <> null and
                 ([exit_date] = null or [exit_date] >= [hire_date]))  // cohérence temporelle
in
    Controle
```

Créez une requête de rejets avec la condition inverse et faites-la corriger dans le SIRH.

### 6. Modèle

```text
Department ─► Employee ─► Salary ◄─ Date
Department ─► Recruitment
Date ┄► Employee[hire_date], Employee[exit_date]   (inactives)
Date ──► Recruitment[accept_date]                  (active) ; open_date (inactive)
```

### 7. Mesures

```dax
Effectif =
VAR d = MAX ( 'Date'[Date] )                         -- photo à la fin de la période
RETURN
CALCULATE (
    COUNTROWS ( Employee ),
    REMOVEFILTERS ( 'Date' ),
    Employee[hire_date] <= d,                         -- déjà embauché
    FILTER ( VALUES ( Employee[exit_date] ),
             ISBLANK ( Employee[exit_date] ) || Employee[exit_date] > d )   -- pas encore parti
)

Embauches =
CALCULATE ( COUNTROWS ( Employee ),
            USERELATIONSHIP ( Employee[hire_date], 'Date'[Date] ) )

Départs =
CALCULATE ( COUNTROWS ( Employee ),
            USERELATIONSHIP ( Employee[exit_date], 'Date'[Date] ),
            KEEPFILTERS ( NOT ISBLANK ( Employee[exit_date] ) ) )

Départs Volontaires =
CALCULATE ( [Départs], KEEPFILTERS ( Employee[exit_type] = "Volontaire" ) )

Effectif Moyen =
AVERAGEX ( VALUES ( 'Date'[YearMonth] ), [Effectif] )  -- moyenne des fins de mois

Turnover % = DIVIDE ( [Départs], [Effectif Moyen] )

Turnover 12M % =
CALCULATE ( [Turnover %],
            DATESINPERIOD ( 'Date'[Date], MAX ( 'Date'[Date] ), -12, MONTH ) )

Délai Recrutement Médian =
MEDIANX (
    FILTER ( Recruitment, NOT ISBLANK ( Recruitment[accept_date] ) ),  -- postes pourvus
    DATEDIFF ( Recruitment[open_date], Recruitment[accept_date], DAY )
)

Masse Salariale = SUM ( Salary[gross_salary] )
```

Bornez la table `Date` ou le visuel à la dernière date connue pour ne pas afficher un effectif sur des mois futurs.

### 8. Visualisations
Cartes (effectif, turnover 12M, embauches, départs) ; courbe embauches/départs ; cascade effectif initial → +embauches → −départs → final ; barres de turnover par département avec effectif en info-bulle ; pyramide des âges (barres) ; heatmap ancienneté × département.

### 9. Interprétation
Un turnover de 14 % en IT, concentré sur les moins de deux ans d'ancienneté, suggère un problème d'intégration ou de rémunération d'entrée ; les entretiens de sortie doivent trancher.

### 10. Recommandations
Parcours d'intégration à 90 jours ; revue salariale ciblée ; suivi par cohorte d'embauche.

**Confidentialité** : RLS par département, OLS sur les salaires, ne pas afficher de groupes de très petite taille (seuil d'anonymat, par exemple < 5) :

```dax
Salaire Moyen Protégé =
IF ( DISTINCTCOUNT ( Salary[emp_id] ) >= 5,
     AVERAGEX ( VALUES ( Salary[emp_id] ), CALCULATE ( AVERAGE ( Salary[gross_salary] ) ) ) )
```

Ce masquage d'affichage ne suffit pas seul contre la déduction par différence : limitez aussi l'accès au modèle et les exports.

---

<a id="p11"></a>
# PARTIE 11 — Préparation aux entretiens techniques

<a id="qr"></a>
## Questions et réponses

Format : **R** réponse · **Pourquoi** raisonnement · **Ex.** exemple professionnel · **❌** erreur de débutant.

### Power BI

**Q1. Différence entre rapport, dashboard et modèle sémantique ?**
- **R** : le modèle contient données, relations et mesures ; le rapport est un ensemble de pages sur un modèle ; le dashboard est une page de tuiles du Service pouvant provenir de plusieurs rapports.
- **Pourquoi** : séparer la logique de la présentation permet la réutilisation.
- **Ex.** : un modèle « Ventes » certifié alimente dix rapports.
- **❌** : appeler « dashboard » un fichier `.pbix`.

**Q2. Import ou DirectQuery ?**
- **R** : Import par défaut ; DirectQuery si la fraîcheur ou le volume l'impose et que la source tient la charge.
- **Pourquoi** : arbitrage vitesse/fraîcheur.
- **Ex.** : supervision de production en DirectQuery, reporting financier en Import.
- **❌** : choisir DirectQuery « pour avoir du temps réel » sans besoin.

**Q3. Qu'est-ce que Direct Lake ?**
- **R** : mode Fabric qui charge à la demande des tables Delta de OneLake ; la variante sur point de terminaison SQL peut se replier en DirectQuery, pas la variante sur OneLake.
- **Pourquoi** : éviter la copie complète d'un Import.
- **Ex.** : faits volumineux dans un lakehouse.
- **❌** : le confondre avec DirectQuery.

**Q4. Quand faut-il un gateway ?**
- **R** : quand le Service doit atteindre une source sur site ou en réseau privé.
- **Pourquoi** : le cloud ne peut pas y accéder directement.
- **Ex.** : SQL Server interne, mode standard en cluster.
- **❌** : installer le mode personnel pour un besoin d'équipe.

### Power Query

**Q5. Qu'est-ce que le query folding ?**
- **R** : la traduction des étapes M en requête exécutée à la source.
- **Pourquoi** : moins de transfert et de calcul local.
- **Ex.** : un filtre de date devient un `WHERE`, rendant l'incrémental efficace.
- **❌** : ajouter un index avant de filtrer.

**Q6. Merge ou Append ?**
- **R** : Merge = jointure (colonnes) ; Append = union (lignes).
- **Pourquoi** : l'un enrichit, l'autre empile.
- **Ex.** : empiler les fichiers mensuels puis joindre le référentiel.
- **❌** : ne pas contrôler la multiplication des lignes après un Merge.

**Q7. Le refresh échoue depuis ce matin. Que faites-vous ?**
- **R** : lire le message d'historique ; vérifier identifiants, gateway, schéma source, délais, mémoire ; reproduire dans Desktop.
- **Pourquoi** : isoler la couche fautive.
- **Ex.** : colonne renommée dans un fichier métier.
- **❌** : relancer en boucle sans lire l'erreur.

### DAX

**Q8. Colonne calculée ou mesure ?**
- **R** : la colonne est calculée au refresh ligne par ligne et stockée ; la mesure à la requête selon le contexte.
- **Pourquoi** : un ratio doit suivre les filtres.
- **Ex.** : tranche d'âge en colonne, taux de marge en mesure.
- **❌** : moyenner une colonne de pourcentages.

**Q9. Que fait CALCULATE ?**
- **R** : évalue une expression dans un contexte de filtre modifié et déclenche la transition de contexte.
- **Pourquoi** : c'est le seul moyen général de changer les filtres (`CALCULATETABLE` pour les tables).
- **Ex.** : part d'un magasin dans le total.
- **❌** : croire qu'il ajoute toujours un filtre ; il remplace souvent.

**Q10. ALL, ALLSELECTED, REMOVEFILTERS ?**
- **R** : `ALL` ignore les filtres (et peut renvoyer une table) ; `REMOVEFILTERS` est le modificateur explicite ; `ALLSELECTED` respecte la sélection externe au visuel.
- **Pourquoi** : choisir le dénominateur d'un pourcentage.
- **Ex.** : part parmi les magasins sélectionnés.
- **❌** : `ALL(FactSales)` qui efface aussi les dates.

**Q11. SUM ou SUMX ?**
- **R** : `SUM` additionne une colonne ; `SUMX` évalue une expression par ligne puis additionne.
- **Pourquoi** : `quantité × prix` doit être multiplié avant la somme.
- **Ex.** : CA à partir de qty et unit_price.
- **❌** : `SUM(qty) * SUM(price)`.

**Q12. Qu'est-ce que la transition de contexte ?**
- **R** : la conversion du contexte de ligne en filtre par `CALCULATE`.
- **Pourquoi** : agréger « pour la ligne courante ».
- **Ex.** : CA par client dans une colonne ou un `AVERAGEX`.
- **❌** : ignorer le `CALCULATE` implicite d'une mesure.

**Q13. Pourquoi mon total n'est-il pas la somme des lignes ?**
- **R** : le total est évalué dans son propre contexte.
- **Pourquoi** : distinct count, ratios et conditions ne sont pas additifs.
- **Ex.** : un client présent dans deux magasins compte une fois au total.
- **❌** : « corriger » un distinct count en additionnant.

### Modélisation et schémas

**Q14. Qu'est-ce que le grain ?**
- **R** : la signification d'une ligne de fait.
- **Pourquoi** : il détermine les analyses possibles et l'additivité.
- **Ex.** : « une ligne de commande ».
- **❌** : mêler en-têtes et lignes, et compter les frais de port plusieurs fois.

**Q15. Étoile ou flocon ?**
- **R** : étoile en BI Power BI ; flocon si la normalisation amont le justifie.
- **Pourquoi** : moins de relations, DAX plus simple.
- **Ex.** : fusionner catégorie et sous-catégorie dans `DimProduct`.
- **❌** : reproduire le schéma OLTP tel quel.

**Q16. Comment gérer deux dates sur un même fait ?**
- **R** : relation active + inactive avec `USERELATIONSHIP`, ou deux dimensions date.
- **Pourquoi** : un seul chemin actif.
- **Ex.** : commande et livraison.
- **❌** : forcer deux relations actives.

**Q17. Pourquoi éviter le filtrage bidirectionnel ?**
- **R** : ambiguïtés, coût, résultats et sécurité moins prévisibles.
- **Pourquoi** : plusieurs chemins de filtres.
- **Ex.** : remplacer par `CROSSFILTER` dans une mesure.
- **❌** : l'activer jusqu'à ce que « ça marche ».

**Q18. Qu'est-ce qu'une SCD de type 2 ?**
- **R** : une ligne par version avec dates de validité et clé de substitution.
- **Pourquoi** : garder l'attribution historique.
- **Ex.** : vente rattachée à l'ancienne région du commercial.
- **❌** : compter les clients sur la clé de substitution.

**Q19. Dimension conforme ?**
- **R** : dimension partagée avec mêmes clés et définitions.
- **Pourquoi** : comparer plusieurs faits.
- **Ex.** : `DimDate` pour ventes et budget.
- **❌** : deux listes de magasins différentes.

### KPI et dashboards

**Q20. KPI ou métrique ?**
- **R** : un KPI est une métrique liée à un objectif avec cible et responsable.
- **Pourquoi** : priorité.
- **Ex.** : pages vues (métrique) vs conversion (KPI).
- **❌** : tout appeler KPI.

**Q21. Deux équipes annoncent deux CA différents.**
- **R** : comparer définitions (HT/TTC, avoirs, devise), date de référence, filtres, fraîcheur, sources ; arbitrer avec le métier et publier une mesure certifiée.
- **Pourquoi** : le problème est souvent sémantique.
- **Ex.** : date de commande contre date de facture.
- **❌** : chercher seulement un bug.

**Q22. Comment concevoir un dashboard pour la direction ?**
- **R** : partir des décisions, peu de KPI avec cible et tendance, détail en extraction.
- **Pourquoi** : attention limitée.
- **Ex.** : une page, quatre indicateurs.
- **❌** : livrer vingt visuels.

**Q23. Quand éviter un camembert ?**
- **R** : beaucoup de parts, valeurs proches, évolution, valeurs négatives.
- **Pourquoi** : les angles se comparent mal.
- **Ex.** : barres triées.
- **❌** : multiplier les donuts.

### Performance

**Q24. Un rapport met 30 secondes. Méthode ?**
- **R** : Performance Analyzer → visuel lent → DAX Studio (FE/SE) → modèle, mesure ou visuel → remesurer.
- **Pourquoi** : mesurer avant d'agir.
- **Ex.** : remplacer un `FILTER` sur le fait par un filtre de colonne.
- **❌** : acheter une capacité plus grosse d'emblée.

**Q25. Comment réduire la taille d'un modèle ?**
- **R** : supprimer colonnes et historique inutiles, réduire la cardinalité, désactiver date/heure automatique.
- **Pourquoi** : compression colonne.
- **Ex.** : séparer date et heure.
- **❌** : ne supprimer que des lignes et garder un identifiant unique inutile.

**Q26. SE vs FE ?**
- **R** : le SE lit et agrège en parallèle ; le FE orchestre la logique complexe.
- **Pourquoi** : pousser le travail vers le SE.
- **Ex.** : éviter une condition complexe évaluée par ligne.
- **❌** : optimiser sans regarder la répartition.

### SQL vs DAX

**Q27. Quand calculer en SQL plutôt qu'en DAX ?**
- **R** : SQL pour préparer des colonnes stables et partagées ; DAX pour les agrégations dépendant du contexte.
- **Pourquoi** : *le plus en amont possible*.
- **Ex.** : marge de ligne en SQL, marge % en DAX.
- **❌** : pré-agréger en SQL un ratio qui doit se recalculer.

**Q28. Équivalent SQL de `CALCULATE([CA], ALL(DimStore))` ?**
- **R** : une fonction de fenêtre `SUM(SUM(ca)) OVER ()` sur un résultat groupé par magasin.
- **Pourquoi** : total sans le groupement.

```sql
SELECT store_key,
       SUM(sales_amount) * 1.0 / SUM(SUM(sales_amount)) OVER () AS part  -- part du total
FROM   fact_sales
GROUP  BY store_key;
```

- **Ex.** : poids de chaque agence.
- **❌** : croire l'équivalence parfaite : `ALL(DimStore)` conserve les autres filtres.

**Q29. `COUNT(DISTINCT)` en SQL et `DISTINCTCOUNT` diffèrent. Pourquoi ?**
- **R** : SQL ignore les `NULL` ; `DISTINCTCOUNT` compte le vide comme une valeur (`DISTINCTCOUNTNOBLANK` l'exclut).
- **Ex.** : ventes sans client identifié.
- **❌** : ne pas tester les vides.

### Situations d'entreprise

**Q30. Le métier demande un export Excel de 2 millions de lignes.**
- **R** : comprendre l'usage ; proposer une vue filtrée, un accès gouverné à la source ou un flux dédié.
- **Pourquoi** : un rapport n'est pas un extracteur ; des limites d'export s'appliquent.
- **❌** : contourner la sécurité pour satisfaire la demande.

**Q31. Un manager voit toutes les régions malgré la RLS.**
- **R** : vérifier son rôle de workspace (Admin/Member/Contributor contournent la RLS), ses rôles RLS cumulés, la table de droits.
- **❌** : ne tester qu'avec son propre compte.

**Q32. On vous demande « un chiffre qui montre que ça marche ».**
- **R** : présenter les faits complets, les limites et le critère de succès défini à l'avance.
- **Pourquoi** : la crédibilité est le principal actif d'un analyste.
- **❌** : choisir la période qui arrange.

<a id="exercices"></a>
## Exercices DAX avec corrections

Utilisez le [jeu fil rouge](#dataset). Cherchez avant de lire la correction. Mesures de base supposées : `CA`, `Coût`, `Marge Brute`, `Nb Commandes`.

### Ex. 1 — CA de Casablanca, quel que soit le magasin sélectionné

```dax
CA Casa = CALCULATE ( [CA], DimStore[City] = "Casablanca" )
```
Le filtre remplace celui sur `City`. **Résultat : 11 800.**

### Ex. 2 — Part de chaque catégorie

```dax
Part Catégorie = DIVIDE ( [CA], CALCULATE ( [CA], REMOVEFILTERS ( DimProduct ) ) )
```
**Informatique 94,0 %, Accessoires 6,0 %.**

### Ex. 3 — Panier moyen par magasin

```dax
Panier = DIVIDE ( [CA], [Nb Commandes] )
```
Casablanca : 11 800 / 3 = **3 933,33** ; Rabat : 18 000 / 3 = **6 000** ; total **4 966,67**.

### Ex. 4 — Nombre de commandes contenant un accessoire

```dax
Commandes Accessoires =
CALCULATE ( [Nb Commandes], DimProduct[Category] = "Accessoires" )
```
O1 et O5 : **2**.

### Ex. 5 — CA des clients dont le CA total dépasse 10 000

```dax
CA Grands Clients =
SUMX (
    FILTER ( VALUES ( DimCustomer[CustomerKey] ), [CA] > 10000 ),  -- transition par client
    [CA]
)
```
C1 (10 300) + C3 (14 000) = **24 300**.

### Ex. 6 — Clients sans achat

```dax
Clients Sans Achat =
COUNTROWS ( FILTER ( DimCustomer, ISBLANK ( [CA] ) ) )
```
**1** (Nadia). Sous un filtre Année = 2025 : **2** (Youssef et Nadia).

### Ex. 7 — Meilleur produit

```dax
Meilleur Produit =
CONCATENATEX (
    TOPN ( 1, VALUES ( DimProduct[Product] ), [CA], DESC ),  -- garde les ex æquo
    DimProduct[Product], ", " )
```
**Laptop** (16 000).

### Ex. 8 — Taux de marge par catégorie

```dax
Taux Marge = DIVIDE ( [Marge Brute], [CA] )
```
Informatique 7 000 / 28 000 = **25 %** ; Accessoires 720 / 1 800 = **40 %** ; global **25,9 %** (et non la moyenne 32,5 %).

### Ex. 9 — Croissance 2026 contre 2025 par magasin

```dax
Croissance 2026 =
VAR a = CALCULATE ( [CA], DimDate[Year] = 2026 )
VAR b = CALCULATE ( [CA], DimDate[Year] = 2025 )
RETURN DIVIDE ( a - b, b )
```
Casablanca (3 500 vs 8 300) : **−57,8 %** ; Rabat (14 000 vs 4 000) : **+250 %** ; total **+42,3 %**.

### Ex. 10 — CA expédié en mars 2026

```dax
CA Expédié = CALCULATE ( [CA], USERELATIONSHIP ( FactSales[ShipDate], DimDate[Date] ) )
```
Avec le contexte mars 2026 : **6 000** (la mesure `CA` y est vide).

### Ex. 11 — Cumul depuis le début de l'historique

Voir la mesure `CA Cumulé` ([15.5](#s15)). En janvier 2026 : **22 300**.

### Ex. 12 — Déboguer : pourquoi cette mesure affiche-t-elle le même chiffre partout ?

```dax
Bug = CALCULATE ( [CA], ALL ( DimProduct ) )
```
Placée par catégorie, elle affiche 29 800 sur chaque ligne : `ALL` retire le filtre de la catégorie. Correct si c'est un **dénominateur**, faux sinon.

### Ex. 13 — Valeur moyenne des commandes avec un itérateur

```dax
Panier Iter = AVERAGEX ( VALUES ( FactSales[OrderID] ), [CA] )
```
**4 966,67**, identique à `Panier`. La version `DIVIDE` est plus simple et généralement plus rapide.

---

<a id="fiche"></a>
# Fiche de révision synthétique

```text
CHAÎNE BI    Source → ETL → Modèle (étoile) → Mesures → Visuels → Décision
MODÈLE       Grain d'abord · Faits = chiffres · Dimensions = contexte · 1:* à sens unique
STOCKAGE     Import (défaut) · DirectQuery (fraîcheur) · Direct Lake (Fabric) · Live (modèle existant)
POWER QUERY  Filtrer tôt · typer · préserver le folding · Merge = colonnes, Append = lignes
M            let…in · {liste} · [record] · #table · (x) => … · try…otherwise
DAX          Contexte de ligne ≠ filtre · CALCULATE modifie · mesure = CALCULATE implicite
             VAR = constante · DIVIDE · SUMX pour « ligne puis somme »
TEMPS        Table de dates complète et marquée · comparer des périodes comparables
KPI          Objectif · formule · cible · propriétaire · action
DATAVIZ      Question → graphique · position > longueur > angle > aire · couleur avec parcimonie
RÉCIT        Conclusion → preuve → cause → action → suivi
PERF         Mesurer · moins de colonnes · moins de cardinalité · SE plutôt que FE
SÉCURITÉ     RLS = lignes · OLS = objets · Viewer pour que la RLS s'applique
```

<a id="tableau-dax"></a>
# Tableau récapitulatif des fonctions DAX

| Fonction | Famille | Rôle | Piège principal |
|---|---|---|---|
| `SUM`, `AVERAGE`, `MIN`, `MAX` | Agrégation | Agréger une colonne | Moyenne de ratios |
| `COUNT`, `COUNTA`, `COUNTROWS` | Comptage | Valeurs ou lignes | Lignes ≠ commandes |
| `DISTINCTCOUNT` | Comptage | Valeurs distinctes | Compte le vide |
| `SUMX`, `AVERAGEX`, `MEDIANX`, `RANKX` | Itérateurs | Calcul par ligne | Coût sur grandes tables |
| `DIVIDE` | Maths | Division protégée | — |
| `IF`, `SWITCH` | Logique | Conditions | Ordre des tests |
| `AND`, `OR`, `NOT`, `COALESCE` | Logique | Combiner, remplacer le vide | `AND`/`OR` : 2 arguments |
| `CALCULATE`, `CALCULATETABLE` | Filtre | Modifier le contexte | Remplacement de filtres |
| `FILTER` | Filtre/table | Filtrer par itération | Filtrer tout un fait |
| `ALL`, `REMOVEFILTERS` | Filtre | Retirer des filtres | Portée trop large |
| `ALLEXCEPT`, `ALLSELECTED` | Filtre | Retirer sélectivement | Comportement subtil |
| `KEEPFILTERS` | Filtre | Intersecter | — |
| `VALUES`, `DISTINCT`, `SELECTEDVALUE` | Table/valeur | Valeurs visibles | Plusieurs valeurs |
| `SUMMARIZE`, `SUMMARIZECOLUMNS` | Table | Grouper | Colonnes calculées dans `SUMMARIZE` |
| `ADDCOLUMNS`, `SELECTCOLUMNS` | Table | Ajouter, projeter | Transition de contexte |
| `TOPN` | Table | Meilleurs N | Ex æquo, pas de tri |
| `UNION`, `INTERSECT` | Table | Ensembles | Colonnes par position, doublons |
| `RELATED`, `RELATEDTABLE` | Relation | Traverser | Contexte requis |
| `USERELATIONSHIP`, `CROSSFILTER` | Relation | Modifier les liens | Dans `CALCULATE` |
| `FORMAT`, `LEFT`, `RIGHT`, `MID` | Texte | Mettre en forme, extraire | Résultat texte |
| `YEAR`, `MONTH`, `DAY`, `TODAY`, `DATEDIFF` | Date | Parties et écarts | `TODAY` en UTC |
| `TOTALYTD/QTD/MTD`, `DATESYTD/QTD/MTD` | Time intelligence | Cumuls de période | Table de dates |
| `SAMEPERIODLASTYEAR`, `DATEADD`, `PARALLELPERIOD` | Time intelligence | Décalages | Plage comparable ou période entière |
| `PREVIOUSMONTH`, `PREVIOUSYEAR` | Time intelligence | Période précédente | Basé sur la première date |
| `DATESINPERIOD`, `DATESBETWEEN` | Dates | Fenêtres | Mois vides |
| `USERPRINCIPALNAME` | Sécurité | Identité | Format de l'UPN |

<a id="glossaire"></a>
# Glossaire français / anglais

| Français | English | Définition courte |
|---|---|---|
| Actualisation | Refresh | Mise à jour des données |
| Agrégation | Aggregation | Résumé de plusieurs valeurs |
| Entrepôt de données | Data Warehouse | Stockage intégré et historisé |
| Magasin de données | Data Mart | Sous-ensemble métier |
| Lac de données | Data Lake | Stockage brut multiformat |
| Modèle sémantique | Semantic Model | Modèle métier interrogeable |
| Table de faits | Fact Table | Événements mesurables |
| Dimension | Dimension | Axe d'analyse |
| Grain | Grain | Sens d'une ligne |
| Schéma en étoile | Star Schema | Fait entouré de dimensions |
| Schéma en flocon | Snowflake Schema | Dimensions normalisées |
| Clé de substitution | Surrogate Key | Identifiant technique |
| Cardinalité | Cardinality | Nombre de valeurs distinctes ; type de relation |
| Contexte de filtre | Filter Context | Filtres actifs |
| Contexte de ligne | Row Context | Ligne courante |
| Transition de contexte | Context Transition | Ligne convertie en filtre |
| Mesure | Measure | Calcul à la requête |
| Colonne calculée | Calculated Column | Valeur stockée par ligne |
| Pliage de requête | Query Folding | Exécution à la source |
| Passerelle | Gateway | Accès aux sources privées |
| Espace de travail | Workspace | Zone collaborative |
| Segment | Slicer | Filtre visible |
| Extraction | Drill-through | Aller au détail sur une autre page |
| Exploration | Drill-down | Descendre une hiérarchie |
| Info-bulle | Tooltip | Détail au survol |
| Signet | Bookmark | État mémorisé |
| Sécurité au niveau des lignes | Row-Level Security | Filtrage par utilisateur |
| Gouvernance | Data Governance | Règles et responsabilités |
| Lignage | Data Lineage | Origine et transformations |
| Indicateur clé | KPI | Mesure liée à un objectif |
| Récit par les données | Data Storytelling | Message guidant une décision |
| Taux d'attrition | Churn Rate | Part des clients perdus |

<a id="erreurs"></a>
# Erreurs et confusions fréquentes

| Confusion ou erreur | Réalité |
|---|---|
| BI = Power BI | Power BI est un outil ; la BI est une démarche |
| « Dataset » et « modèle sémantique » sont deux objets | C'est le même objet, renommé |
| Page de rapport = dashboard | Objets distincts dans Power BI |
| Power Query = DAX | Préparation au refresh vs calcul analytique |
| Merge = Append | Colonnes vs lignes |
| Duplication = référence | Copie indépendante vs réutilisation |
| `null` = 0 = texte vide | Trois sens différents |
| Lignes = commandes | Compter les identifiants distincts |
| Moyenne des taux = taux global | Recalculer numérateur / dénominateur |
| Stock sommable sur le temps | Mesure semi-additive |
| Colonne calculée réagit aux segments | Non, figée au refresh |
| Contexte de ligne filtre le modèle | Non, sans `CALCULATE` |
| Masquer = sécuriser | Utiliser RLS/OLS |
| RLS appliquée à tous | Pas aux Admin, Member, Contributor |
| Étiquette de sensibilité = droits d'accès | Classification et protection, pas RLS |
| Date du refresh = fraîcheur des données | Vérifier la dernière donnée |
| `DATEADD` = `PARALLELPERIOD` | Plage décalée vs période entière |
| Points de pourcentage = pourcentage | 20 % → 25 % : +5 points, +25 % |
| Corrélation = causalité | Tester avant de conclure |
| Plus de visuels = plus d'information | Plus de charge et de requêtes |

<a id="essentiels"></a>
# Points essentiels à maîtriser

**Niveau 1 — Fondations**
- [ ] OLTP/OLAP, warehouse/mart/lake
- [ ] Importer, typer et nettoyer des données
- [ ] Construire une étoile et une table de dates
- [ ] Écrire `SUM`, `DIVIDE`, `DISTINCTCOUNT`
- [ ] Choisir un graphique à partir d'une question

**Niveau 2 — Professionnel**
- [ ] Expliquer contexte de ligne, de filtre et transition
- [ ] Maîtriser `CALCULATE` et les modificateurs
- [ ] Time intelligence avec périodes comparables
- [ ] Vérifier le query folding
- [ ] Publier, planifier un refresh, configurer RLS
- [ ] Rédiger un dictionnaire de KPI
- [ ] Présenter un constat et une recommandation

**Niveau 3 — Avancé**
- [ ] SCD2, many-to-many, faits multiples
- [ ] Analyser FE/SE avec DAX Studio
- [ ] Incrémental, agrégations, modèles composites, Direct Lake
- [ ] Déploiement versionné et gouvernance

**Plan d'entraînement suggéré** : semaines 1–2 jeu fil rouge et exercices ; 3–4 projet 1 ; 5–6 projet 2 ; 7–8 projet 3 avec sécurité ; puis révision mensuelle de la fiche.

<a id="biblio"></a>
# Bibliographie

### Documentation officielle Microsoft Learn
- [Documentation Power BI](https://learn.microsoft.com/fr-fr/power-bi/)
- [Guidance Power BI : schéma en étoile](https://learn.microsoft.com/fr-fr/power-bi/guidance/star-schema)
- [Référence DAX](https://learn.microsoft.com/fr-fr/dax/)
- [Référence Power Query M](https://learn.microsoft.com/fr-fr/powerquery-m/)
- [Calculs temporels dans Power BI](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-time-intelligence)
- [Vue d'ensemble de Direct Lake](https://learn.microsoft.com/en-us/fabric/fundamentals/direct-lake-overview)
- [Fonctionnement de Direct Lake](https://learn.microsoft.com/en-us/fabric/fundamentals/direct-lake-how-it-works)
- [Actualisation incrémentielle](https://learn.microsoft.com/power-bi/connect-data/incremental-refresh-overview)
- [Sécurité au niveau des lignes](https://learn.microsoft.com/power-bi/create-reports/desktop-rls)
- [Fonctionnalités par type de licence](https://learn.microsoft.com/en-us/power-bi/fundamentals/service-features-license-type)
- [Licences et capacités Fabric](https://learn.microsoft.com/en-us/fabric/enterprise/licenses)
- [Power BI Report Server](https://learn.microsoft.com/en-us/power-bi/report-server/get-started)
- [Consolidation des services de reporting](https://learn.microsoft.com/en-us/sql/reporting-services/reporting-services-consolidation-faq)

### Annonces produit
- [Retrait de Q&A](https://powerbi.microsoft.com/en-us/blog/deprecating-power-bi-qa/)
- [Fonctions DAX définies par l'utilisateur](https://community.fabric.microsoft.com/t5/Power-BI-Updates-Blog/DAX-User-Defined-Functions-Generally-Available/ba-p/5185738)

### Références complémentaires
- Ralph Kimball et Margy Ross, *The Data Warehouse Toolkit*
- Marco Russo et Alberto Ferrari, *The Definitive Guide to DAX* ; [SQLBI](https://www.sqlbi.com/) ; [DAX Guide](https://dax.guide/)
- Stephen Few, *Information Dashboard Design*
- Edward Tufte, *The Visual Display of Quantitative Information*
- Cole Nussbaumer Knaflic, *Storytelling with Data*
- [Règles d'accessibilité WCAG](https://www.w3.org/WAI/standards-guidelines/wcag/)
- [DAX Studio](https://daxstudio.org/)
