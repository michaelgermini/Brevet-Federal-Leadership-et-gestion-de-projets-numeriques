# Chapitre 2 : Les systèmes d'information

## 🎯 Objectifs d'apprentissage

À l'issue de ce chapitre, vous serez capable de :
- Identifier les composants d'un système d'information et leurs interactions
- Comprendre les différentes architectures fonctionnelles et techniques
- Appliquer les principes de gouvernance et d'alignement stratégique du SI
- Maîtriser le cycle de vie d'un système d'information
- Utiliser les outils modernes de supervision et de monitoring

---

## 2.1 Composants d'un système d'information

### 2.1.1 Définition du système d'information

Un **système d'information (SI)** est l'ensemble organisé de ressources (matériel, logiciel, personnel, données, procédures) permettant d'acquérir, de traiter, de stocker et de diffuser l'information au sein d'une organisation.

💡 **Point clé** : Le SI n'est pas qu'un ensemble de technologies. C'est un système socio-technique qui inclut les processus, les personnes et l'organisation.

#### Les trois dimensions du SI

```
┌─────────────────────────────────────────────┐
│         SYSTÈME D'INFORMATION               │
├─────────────────────────────────────────────┤
│                                             │
│  ┌────────────┐   ┌──────────┐   ┌──────┐ │
│  │ Dimension  │   │Dimension │   │Dimen-│ │
│  │Organisation│◄──┤Fonction- │◄──┤sion  │ │
│  │            │   │nelle     │   │Tech- │ │
│  │(Processus, │   │          │   │nique │ │
│  │ Rôles)     │   │(Fonctions│   │(Infra│ │
│  └────────────┘   │ métier)  │   │-str.)│ │
│                   └──────────┘   └──────┘ │
│                                             │
└─────────────────────────────────────────────┘
```

**Dimension organisationnelle** :
- Processus métier et workflows
- Rôles et responsabilités
- Politiques et procédures
- Culture d'entreprise

**Dimension fonctionnelle** :
- Fonctionnalités métier
- Applications et logiciels
- Données et informations
- Services IT

**Dimension technique** :
- Infrastructure (serveurs, réseaux, stockage)
- Plateformes et middleware
- Sécurité et haute disponibilité
- Architectures et standards

### 2.1.2 Les composants matériels (Hardware)

#### A. Infrastructure serveurs

**Serveurs physiques** :
- Serveurs de fichiers et de données
- Serveurs d'applications métier
- Serveurs web et de messagerie
- Serveurs de virtualisation

**Serveurs virtuels et Cloud** :
- Machines virtuelles (VM)
- Conteneurs (Docker, Kubernetes)
- Infrastructure as a Service (IaaS)
- Platform as a Service (PaaS)

📊 **Exemple pratique : Infrastructure de TechVision SA**

| Type | Quantité | Localisation | Usage |
|------|----------|--------------|-------|
| Serveur physique Dell PowerEdge | 3 | Datacenter local | Virtualisation, base de données |
| Serveurs virtuels | 18 | Sur site | Applications métier, fichiers |
| Azure VMs | 5 | Cloud Microsoft | Site web, CRM, dev/test |
| Conteneurs Docker | 12 | Azure Container Instances | Microservices, APIs |

**Coût mensuel total** : CHF 6'200 (physique: CHF 2'100, cloud: CHF 4'100)

#### B. Infrastructure réseau

**Composants réseau** :
- Routeurs et switches
- Points d'accès WiFi
- Pare-feu (firewall)
- VPN et accès distants
- Load balancers

**Connectivité** :
- Liens Internet (fibre, backup 4G/5G)
- Interconnexions sites (MPLS, SD-WAN)
- Connectivité cloud (ExpressRoute, Direct Connect)

#### C. Postes de travail et mobilité

**Équipements utilisateurs** :
- Ordinateurs portables et fixes
- Smartphones et tablettes
- Périphériques (imprimantes, scanners)
- Équipements spécialisés (terminaux industriels, lecteurs)

✅ **Bonne pratique** : Standardisation du parc informatique

Limiter à 2-3 modèles par catégorie pour :
- Faciliter la maintenance et le support
- Optimiser les achats (volumes)
- Simplifier la gestion des stocks
- Réduire les coûts de formation

#### D. Stockage et sauvegarde

**Solutions de stockage** :
- NAS (Network Attached Storage)
- SAN (Storage Area Network)
- Stockage objet cloud (S3, Azure Blob)

**Stratégie de sauvegarde** :
- Règle 3-2-1 : 3 copies, 2 supports différents, 1 copie hors site
- Sauvegarde incrémentielle quotidienne
- Sauvegarde complète hebdomadaire
- Archivage mensuel/annuel

### 2.1.3 Les composants logiciels (Software)

#### A. Systèmes d'exploitation

**Serveurs** :
- Windows Server
- Linux (RedHat, Ubuntu, Debian)
- Unix (AIX, Solaris)

**Postes de travail** :
- Windows 10/11
- macOS
- Linux (pour profils techniques)

#### B. Applications métier (ERP, CRM, etc.)

**Progiciels de gestion intégrés** :

| Catégorie | Exemples | Usage |
|-----------|----------|-------|
| **ERP** | SAP, Microsoft Dynamics, Odoo | Gestion globale (finance, achats, stocks, production) |
| **CRM** | Salesforce, HubSpot, Microsoft Dynamics | Gestion de la relation client |
| **SIRH** | Workday, SAP SuccessFactors | Gestion des ressources humaines |
| **SCM** | Oracle SCM, SAP S/4HANA | Gestion de la chaîne logistique |
| **BI/Analytics** | Power BI, Tableau, Qlik | Analyse et reporting |

📊 **Exemple pratique : Applications chez TechVision SA**

| Application | Éditeur | Utilisateurs | Coût annuel | Mode |
|-------------|---------|--------------|-------------|------|
| ERP Odoo | Odoo SA | 45 | CHF 28'000 | SaaS |
| CRM Salesforce | Salesforce | 25 | CHF 18'000 | SaaS |
| Microsoft 365 | Microsoft | 150 | CHF 28'000 | SaaS |
| Application métier sur-mesure | Développement interne | 35 | CHF 15'000 (maintenance) | On-premise |

**Total coûts logiciels** : CHF 89'000/an

#### C. Middleware et intégration

**Composants d'intégration** :
- ESB (Enterprise Service Bus)
- APIs et microservices
- ETL (Extract, Transform, Load)
- Message queuing (RabbitMQ, Kafka)

💡 **Point clé** : L'intégration entre applications est un enjeu majeur. Dans une entreprise moyenne, on compte 50 à 100 applications qui doivent communiquer entre elles.

#### D. Outils de développement et DevOps

**Chaîne de développement** :
- IDE (Visual Studio Code, IntelliJ)
- Gestion de code source (Git, GitHub, GitLab)
- CI/CD (Jenkins, GitLab CI, Azure DevOps)
- Gestion de tests (Selenium, JUnit)
- Conteneurisation (Docker, Kubernetes)

### 2.1.4 Les données et l'information

#### A. Les bases de données

**Types de bases de données** :

| Type | Exemples | Usage typique |
|------|----------|---------------|
| **Relationnelles (SQL)** | PostgreSQL, MySQL, SQL Server, Oracle | Applications transactionnelles (ERP, CRM) |
| **NoSQL - Document** | MongoDB, CouchDB | Applications web, contenus non structurés |
| **NoSQL - Clé-valeur** | Redis, DynamoDB | Cache, sessions, données temps réel |
| **NoSQL - Colonnes** | Cassandra, HBase | Big Data, analytique |
| **Graphes** | Neo4j, ArangoDB | Réseaux sociaux, recommandations |

#### B. Gestion des données (Data Management)

**Concepts clés** :

- **Master Data Management (MDM)** : Gestion des données de référence (clients, produits, fournisseurs)
- **Data Quality** : Assurer la qualité, la cohérence et la fiabilité des données
- **Data Governance** : Politiques et processus de gestion des données
- **Data Lifecycle** : De la création à l'archivage/suppression des données

🔧 **Outil** : Les 6 dimensions de la qualité des données

| Dimension | Définition | Exemple |
|-----------|------------|---------|
| **Exactitude** | Données correctes et conformes à la réalité | Adresse client valide |
| **Complétude** | Toutes les données requises sont présentes | Tous les champs obligatoires remplis |
| **Cohérence** | Données cohérentes entre systèmes | Même nom client dans ERP et CRM |
| **Actualité** | Données à jour | Coordonnées récentes |
| **Validité** | Données conformes aux règles | Email au bon format |
| **Unicité** | Pas de doublons | Un seul enregistrement par client |

#### C. Big Data et analytics

**Les 5 V du Big Data** :

- **Volume** : Quantités massives de données (téraoctets, pétaoctets)
- **Vélocité** : Génération et traitement en temps réel
- **Variété** : Données structurées, semi-structurées, non structurées
- **Véracité** : Qualité et fiabilité des données
- **Valeur** : Création de valeur business par l'analyse

**Technologies Big Data** :
- Hadoop et écosystème (HDFS, MapReduce, Spark)
- Data Lakes (Azure Data Lake, AWS S3)
- Data Warehouses cloud (Snowflake, BigQuery, Synapse)
- Outils d'analyse (Python, R, Jupyter)

### 2.1.5 Les processus et les personnes

#### A. Les processus IT

**Processus de gestion des services (ITIL)** :

| Catégorie | Processus clés |
|-----------|----------------|
| **Service Strategy** | Gestion du portefeuille, gestion financière |
| **Service Design** | Gestion des niveaux de service (SLA), gestion de la capacité |
| **Service Transition** | Gestion des changements, gestion des mises en production |
| **Service Operation** | Gestion des incidents, gestion des problèmes |
| **Continual Service Improvement** | Amélioration continue |

#### B. Les acteurs du SI

**Équipe IT interne** :
- Directeur/Manager IT
- Administrateurs systèmes et réseaux
- Développeurs et architectes
- Support utilisateurs (Helpdesk)
- Chef de projet IT
- Responsable sécurité (RSSI)

**Parties prenantes externes** :
- Fournisseurs et éditeurs de logiciels
- Intégrateurs et consultants
- Prestataires cloud (Azure, AWS, Google Cloud)
- Auditeurs et autorités de régulation
- Utilisateurs finaux (collaborateurs, clients)

📊 **Exemple pratique : Organigramme IT de TechVision SA**

```
Sophie Martinet - IT Manager
│
├── Marc Durand - Admin Systèmes Senior
│   ├── Infrastructure on-premise
│   ├── Cloud Azure
│   └── Sécurité
│
├── Lucas Bernard - Développeur Full-Stack
│   ├── Applications web
│   └── APIs et intégrations
│
├── Sarah Müller - Développeuse
│   ├── Application métier sur-mesure
│   └── Maintenance ERP Odoo
│
└── Kevin Rossier - Support IT
    ├── Helpdesk N1
    ├── Gestion du parc
    └── Onboarding utilisateurs

+ 2 consultants externes (projets)
```

---

## 2.2 Architecture fonctionnelle et technique

### 2.2.1 Architecture fonctionnelle

L'architecture fonctionnelle décrit les fonctions du SI indépendamment de la technologie.

#### Cartographie fonctionnelle type

```
┌────────────────────────────────────────────────┐
│          SYSTÈMES FRONT-OFFICE                 │
│  (Relation client, ventes, marketing)          │
│  • CRM  • E-commerce  • Portail client         │
└───────────────┬────────────────────────────────┘
                │
┌───────────────▼────────────────────────────────┐
│          SYSTÈMES BACK-OFFICE                  │
│  (Gestion interne, production, finance)        │
│  • ERP  • SIRH  • Gestion stocks  • Compta     │
└───────────────┬────────────────────────────────┘
                │
┌───────────────▼────────────────────────────────┐
│          SYSTÈMES D'AIDE À LA DÉCISION         │
│  (Analyse, reporting, décisionnel)             │
│  • BI  • Data Warehouse  • Analytics           │
└───────────────┬────────────────────────────────┘
                │
┌───────────────▼────────────────────────────────┐
│          SYSTÈMES D'INFRASTRUCTURE             │
│  (Socle technique, communication)              │
│  • Annuaire  • Messagerie  • Réseau  • Cloud   │
└────────────────────────────────────────────────┘
```

#### Les domaines fonctionnels

**Fonctions de gestion** :
- Gestion commerciale (prospects, devis, commandes)
- Gestion financière (comptabilité, trésorerie, contrôle de gestion)
- Gestion des achats et approvisionnements
- Gestion des ressources humaines
- Gestion de la production

**Fonctions de pilotage** :
- Reporting et tableaux de bord
- Analyse de données (BI, analytics)
- Planification stratégique
- Gestion de la performance

**Fonctions de support** :
- Communication et collaboration
- Gestion documentaire (GED)
- Workflows et processus
- Support et assistance

### 2.2.2 Architecture technique

L'architecture technique décrit les composants technologiques et leur organisation.

#### A. Architecture en couches (N-tier)

**Modèle classique 3-tier** :

```
┌─────────────────────────────────────────┐
│    COUCHE PRÉSENTATION (Tier 1)         │
│  • Interface utilisateur                │
│  • Web browser, applications mobiles    │
└──────────────┬──────────────────────────┘
               │ HTTPS/REST
┌──────────────▼──────────────────────────┐
│    COUCHE APPLICATION (Tier 2)          │
│  • Logique métier                       │
│  • Serveurs d'applications              │
│  • APIs et microservices                │
└──────────────┬──────────────────────────┘
               │ SQL/NoSQL
┌──────────────▼──────────────────────────┐
│    COUCHE DONNÉES (Tier 3)              │
│  • Bases de données                     │
│  • Systèmes de stockage                 │
│  • Data lakes                           │
└─────────────────────────────────────────┘
```

✅ **Bonne pratique** : Cette séparation en couches permet :
- Indépendance et évolutivité de chaque couche
- Répartition de la charge (scalabilité)
- Sécurité renforcée (isolation des données)
- Maintenance facilitée

#### B. Architecture monolithique vs microservices

**Architecture monolithique** :
- Application unique et compacte
- Tous les composants dans le même processus
- Déploiement global (tout ou rien)

**Avantages** : Simplicité initiale, performances
**Inconvénients** : Difficile à faire évoluer, risque de pannes globales

**Architecture microservices** :
- Découpage en services indépendants
- Chaque service a sa propre base de données
- Déploiement indépendant

**Avantages** : Évolutivité, résilience, agilité technologique
**Inconvénients** : Complexité, gestion des communications, monitoring

📊 **Exemple pratique : Évolution chez TechVision SA**

**2018 - Application monolithique** :
- Application métier développée en .NET
- Base de données SQL Server unique
- Déploiement mensuel (risqué)
- Scalabilité limitée

**2025 - Migration progressive vers microservices** :
- Module gestion commerciale → API indépendante
- Module facturation → Service autonome
- Frontend React découplé du backend
- Déploiements continus (CI/CD)

**Résultats** :
- Temps de déploiement : 4h → 15 minutes
- Disponibilité : 98% → 99,6%
- Vélocité de développement : +40%

#### C. Architecture cloud

**Modèles de services cloud** :

| Modèle | Définition | Exemples | Usage |
|--------|------------|----------|-------|
| **IaaS** (Infrastructure as a Service) | Infrastructure virtuelle à la demande | AWS EC2, Azure VMs, Google Compute | Contrôle total, flexibilité maximale |
| **PaaS** (Platform as a Service) | Plateforme de développement clé en main | Azure App Service, Heroku, Google App Engine | Développement rapide, focus sur le code |
| **SaaS** (Software as a Service) | Applications prêtes à l'emploi | Microsoft 365, Salesforce, Dropbox | Utilisation immédiate, pas de maintenance |

**Modèles de déploiement** :

- **Cloud public** : Infrastructure partagée (AWS, Azure, Google Cloud)
- **Cloud privé** : Infrastructure dédiée (on-premise ou hébergée)
- **Cloud hybride** : Mix public/privé avec interconnexion
- **Multi-cloud** : Utilisation de plusieurs fournisseurs cloud

💡 **Point clé** : Le cloud hybride est de plus en plus courant. 85% des entreprises utilisent une stratégie multi-cloud (source : Flexera 2024).

#### D. Architecture de sécurité

**Modèle de sécurité en profondeur (Defense in Depth)** :

```
┌─────────────────────────────────────────────┐
│  Périmètre : Firewall, IDS/IPS              │
│  ┌───────────────────────────────────────┐  │
│  │ Réseau : Segmentation, VPN            │  │
│  │ ┌─────────────────────────────────┐   │  │
│  │ │ Hôte : Antivirus, patchs, EDR   │   │  │
│  │ │ ┌───────────────────────────┐   │   │  │
│  │ │ │ Application : WAF, SAST   │   │   │  │
│  │ │ │ ┌─────────────────────┐   │   │   │  │
│  │ │ │ │ Données : Chiffrem.,│   │   │   │  │
│  │ │ │ │ contrôle d'accès    │   │   │   │  │
│  │ │ │ └─────────────────────┘   │   │   │  │
│  │ │ └───────────────────────────┘   │   │  │
│  │ └─────────────────────────────────┘   │  │
│  └───────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
```

**Principes de sécurité** :
- **Zero Trust** : Ne faire confiance à personne par défaut
- **Least Privilege** : Accès minimum nécessaire
- **Defense in Depth** : Sécurité multicouche
- **Separation of Duties** : Séparation des responsabilités

---

## 2.3 Gouvernance et alignement stratégique

### 2.3.1 Principes de gouvernance du SI

#### Définition de la gouvernance IT

La **gouvernance IT** est l'ensemble des structures, processus et mécanismes qui garantissent que le SI soutient et étend la stratégie et les objectifs de l'organisation.

💡 **Point clé** : Gouvernance ≠ Management
- **Gouvernance** : Définir les orientations, contrôler (Board, CODIR)
- **Management** : Exécuter, piloter au quotidien (IT Manager, équipe)

#### Les 5 domaines de la gouvernance IT (COBIT)

| Domaine | Description | Exemples |
|---------|-------------|----------|
| **Alignement stratégique** | Aligner l'IT avec le business | Roadmap IT, business case |
| **Valeur ajoutée** | Optimiser la valeur créée par l'IT | ROI, bénéfices réalisés |
| **Gestion des risques** | Identifier et mitiger les risques | Analyse de risques, PCA/PRA |
| **Gestion des ressources** | Optimiser les ressources IT | Budget, compétences, capacité |
| **Mesure de la performance** | Piloter par les indicateurs | KPI, tableaux de bord |

### 2.3.2 Alignement stratégique IT/Business

#### Le modèle d'alignement stratégique (SAM)

Le modèle SAM (Strategic Alignment Model) de Henderson et Venkatraman définit 4 domaines interconnectés :

```
EXTERNE                    INTERNE
┌──────────────────┐    ┌──────────────────┐
│   Stratégie      │    │  Infrastructure  │
│    Business      │◄───┤  organisationnelle
└────────┬─────────┘    └──────────────────┘
         │ Alignement
         │ stratégique
┌────────▼─────────┐    ┌──────────────────┐
│   Stratégie IT   │────┤  Infrastructure  │
│                  │    │  IT (SI)         │
└──────────────────┘    └──────────────────┘
```

#### Les 4 perspectives d'alignement

**1. Strategy Execution (la plus courante)** :
- Stratégie business → Stratégie IT → Infrastructure IT
- L'IT suit et exécute la stratégie business
- Exemple : Développer un CRM pour soutenir la croissance commerciale

**2. Technology Transformation** :
- Stratégie business → Stratégie IT → Infrastructure IT
- Transformation IT pour servir la stratégie
- Exemple : Migration Cloud pour réduire les coûts et gagner en agilité

**3. Competitive Potential** :
- Stratégie IT → Stratégie business → Infrastructure org.
- L'IT propose de nouvelles opportunités business
- Exemple : IA prédictive pour anticiper les besoins clients

**4. Service Level** :
- Infrastructure IT → Infrastructure org.
- L'IT optimise les services internes
- Exemple : Amélioration du helpdesk pour augmenter la productivité

📊 **Exemple pratique : Alignement chez TechVision SA**

**Objectif stratégique business** :
Devenir le leader suisse des solutions logicielles pour l'industrie 4.0 d'ici 2028.

**Déclinaison en objectifs IT** :
1. Développer une plateforme IoT cloud-native (2025-2026)
2. Implémenter des capacités d'IA/ML dans les produits (2026-2027)
3. Garantir la scalabilité pour gérer 10x plus de clients (2025-2028)
4. Assurer la conformité et la sécurité niveau industriel (continu)

**Traduction en projets IT** :
- Migration vers Azure avec architecture microservices
- Recrutement d'un Data Scientist
- Partenariat avec un expert IoT
- Certification ISO 27001

### 2.3.3 Structure de gouvernance

#### A. Instances de gouvernance

**Comité stratégique IT** :
- Fréquence : Trimestriel
- Participants : Direction générale, IT Manager, directeurs métier
- Rôle : Définir les orientations stratégiques IT, valider les investissements majeurs

**Comité de pilotage des projets** :
- Fréquence : Mensuel
- Participants : IT Manager, chefs de projet, sponsors métier
- Rôle : Suivre l'avancement des projets, arbitrer les priorités, gérer les risques

**Comité opérationnel IT** :
- Fréquence : Hebdomadaire
- Participants : Équipe IT, IT Manager
- Rôle : Coordination opérationnelle, résolution de problèmes

#### B. Rôles et responsabilités

🔧 **Outil** : Matrice RACI des rôles IT

| Activité | CEO | CFO | IT Manager | Admin Sys | Métiers |
|----------|-----|-----|------------|-----------|---------|
| Stratégie IT | A | C | R | I | C |
| Budget IT | A | A/R | R | I | C |
| Choix d'un ERP | A | C | R/C | C | R/C |
| Gestion incidents | I | I | A | R | I |
| Projets IT | C | C | A | R | R/C |
| Sécurité IT | I | C | A/R | R | I |

**Légende** : R = Responsable, A = Autorité (décide), C = Consulté, I = Informé

---

## 2.4 Cycle de vie d'un SI

### 2.4.1 Les phases du cycle de vie

Un système d'information évolue selon un cycle de vie typique :

```
1. PLANIFICATION
   ↓
2. ANALYSE DES BESOINS
   ↓
3. CONCEPTION
   ↓
4. DÉVELOPPEMENT / ACQUISITION
   ↓
5. DÉPLOIEMENT
   ↓
6. EXPLOITATION ET MAINTENANCE ←┐
   ↓                            │
7. ÉVOLUTION / AMÉLIORATION ────┘
   ↓
8. DÉCOMMISSIONNEMENT
```

### 2.4.2 Phase 1 : Planification

**Objectif** : Définir la vision et les objectifs du SI.

**Activités clés** :
- Analyse de la stratégie d'entreprise
- Identification des besoins métier
- Étude de faisabilité (technique, financière, organisationnelle)
- Business case et calcul du ROI
- Définition du planning global

**Livrables** :
- Note de cadrage
- Business case
- Planning macro
- Budget prévisionnel

### 2.4.3 Phase 2 : Analyse des besoins

**Objectif** : Recueillir et formaliser les besoins détaillés.

**Techniques de recueil** :
- Interviews des utilisateurs clés
- Ateliers collaboratifs (workshops)
- Observation sur le terrain
- Analyse de l'existant (as-is)
- Benchmarking

**Livrables** :
- Cahier des charges fonctionnel
- Spécifications des besoins
- Maquettes et wireframes
- Processus cibles (to-be)

💡 **Point clé** : Un besoin mal exprimé ou mal compris en phase d'analyse coûte 10 à 100 fois plus cher à corriger en phase d'exploitation.

### 2.4.4 Phase 3 : Conception

**Objectif** : Définir l'architecture et la solution technique.

**Conception fonctionnelle** :
- Modélisation des processus (BPMN)
- Maquettes détaillées (mockups)
- Règles de gestion
- Scénarios d'utilisation (use cases)

**Conception technique** :
- Architecture applicative
- Modèle de données (diagrammes ER)
- Interfaces et APIs
- Infrastructure technique
- Plan de sécurité

**Livrables** :
- Dossier d'architecture technique (DAT)
- Dossier de conception détaillée
- Prototypes
- Plan de tests

### 2.4.5 Phase 4 : Développement / Acquisition

#### Option A : Développement sur-mesure

**Activités** :
- Développement du code (sprints agiles)
- Tests unitaires et d'intégration
- Revues de code (code reviews)
- Gestion de versions (Git)

**Avantages** :
- Solution parfaitement adaptée
- Propriété intellectuelle
- Flexibilité totale

**Inconvénients** :
- Coût élevé
- Délais longs
- Maintenance à assurer

#### Option B : Acquisition de progiciel (COTS)

**Activités** :
- Sélection de l'éditeur (RFI, RFP)
- Négociation contractuelle
- Paramétrage et configuration
- Développements complémentaires

**Avantages** :
- Mise en œuvre rapide
- Coût initial maîtrisé
- Maintenance par l'éditeur
- Meilleures pratiques intégrées

**Inconvénients** :
- Adaptation aux processus de l'éditeur
- Dépendance au fournisseur
- Coûts de licences récurrents
- Limitations fonctionnelles

📊 **Exemple pratique : Décision Make vs Buy chez TechVision SA**

**Besoin** : Nouveau CRM

| Critère | Développement sur-mesure | Salesforce (COTS) | Décision |
|---------|--------------------------|-------------------|----------|
| Coût initial | CHF 180'000 | CHF 45'000 | ✅ COTS |
| Coût 3 ans | CHF 230'000 | CHF 120'000 | ✅ COTS |
| Délai | 12 mois | 3 mois | ✅ COTS |
| Adéquation besoins | 100% | 85% | ⚠️ Sur-mesure |
| Risque | Élevé | Faible | ✅ COTS |
| Évolutivité | Moyenne | Excellente | ✅ COTS |

**Décision** : Acquisition de Salesforce avec quelques développements complémentaires (15%).

### 2.4.6 Phase 5 : Déploiement

**Objectif** : Mettre en production le système.

**Activités clés** :
- Tests d'acceptation utilisateurs (UAT)
- Préparation des environnements de production
- Migration des données
- Formation des utilisateurs
- Communication et accompagnement du changement
- Mise en production (Go-Live)

**Stratégies de déploiement** :

| Stratégie | Description | Avantages | Inconvénients |
|-----------|-------------|-----------|---------------|
| **Big Bang** | Déploiement complet en une fois | Rapide, coûts uniques | Risque élevé |
| **Pilote** | Test sur un périmètre restreint | Risque limité, apprentissage | Durée prolongée |
| **Phasé** | Déploiement progressif par module | Risques maîtrisés | Complexité, coûts |
| **Parallèle** | Nouveau et ancien systèmes en parallèle | Sécurité maximale | Coûts doubles |

✅ **Bonne pratique** : Check-list de mise en production

- [ ] Tests UAT validés et signés
- [ ] Données migrées et contrôlées
- [ ] Sauvegardes effectuées
- [ ] Plan de rollback préparé
- [ ] Utilisateurs formés
- [ ] Support renforcé (équipe en alerte)
- [ ] Communication envoyée
- [ ] Monitoring en place
- [ ] Go/No-Go validé par le comité de pilotage

### 2.4.7 Phase 6 : Exploitation et maintenance

**Objectif** : Garantir le fonctionnement optimal du SI au quotidien.

#### Types de maintenance

**Maintenance corrective** :
- Correction de bugs et anomalies
- Résolution d'incidents
- Temps de réponse selon criticité (SLA)

**Maintenance évolutive** :
- Nouvelles fonctionnalités
- Adaptations aux évolutions métier
- Améliorations ergonomiques

**Maintenance adaptative** :
- Mises à jour techniques (OS, frameworks)
- Compatibilité avec nouveaux navigateurs/appareils
- Évolutions réglementaires

**Maintenance préventive** :
- Optimisation des performances
- Sécurisation (patchs, mises à jour)
- Refactoring du code

📊 **Exemple pratique : Budget maintenance chez TechVision SA**

Application métier sur-mesure développée en 2020 (coût initial : CHF 250'000)

**Budget maintenance annuel 2025** : CHF 45'000
- Maintenance corrective : 40% (CHF 18'000)
- Maintenance évolutive : 35% (CHF 16'000)
- Maintenance adaptative : 15% (CHF 7'000)
- Maintenance préventive : 10% (CHF 4'000)

**Ratio** : 18% du coût initial (dans la norme 15-20%)

### 2.4.8 Phase 7 : Évolution / Amélioration

**Objectif** : Faire évoluer le SI pour maintenir sa valeur.

**Drivers d'évolution** :
- Évolution des besoins métier
- Nouvelles opportunités technologiques
- Retours d'expérience utilisateurs
- Obsolescence technique
- Évolutions réglementaires

**Méthode d'amélioration continue (PDCA)** :
```
PLAN (Planifier)
   ↓
DO (Faire)
   ↓
CHECK (Vérifier)
   ↓
ACT (Agir) ────┐
   ↑           │
   └───────────┘
```

### 2.4.9 Phase 8 : Décommissionnement

**Objectif** : Retirer proprement un système obsolète.

**Activités** :
- Décision de décommissionnement (analyse coûts/bénéfices)
- Plan de décommissionnement
- Archivage des données historiques
- Migration vers le nouveau système
- Arrêt progressif des services
- Désinstallation et suppression
- Libération des licences et ressources

⚠️ **Attention** : Obligations légales de conservation des données (10 ans pour les documents comptables en Suisse).

---

## 2.5 Outils modernes de supervision et monitoring

### 2.5.1 Pourquoi superviser le SI ?

La supervision permet de :
- **Détecter les incidents** avant qu'ils n'impactent les utilisateurs
- **Optimiser les performances** (temps de réponse, disponibilité)
- **Planifier la capacité** (anticiper les besoins en ressources)
- **Mesurer la qualité de service** (SLA, satisfaction)
- **Identifier les tendances** (évolution, anomalies)

💡 **Point clé** : "You can't manage what you can't measure" - La supervision est indispensable pour piloter efficacement le SI.

### 2.5.2 Les niveaux de supervision

#### Supervision infrastructure

**Éléments supervisés** :
- Disponibilité des serveurs et services
- Utilisation des ressources (CPU, RAM, disque, réseau)
- État des équipements réseau (switches, routeurs)
- Température et alimentation (datacenters)

**Outils** :
- **Zabbix** : Open source, très complet
- **Nagios** : Historique, extensible
- **PRTG** : Commercial, interface intuitive
- **Datadog** : Cloud, moderne, APM intégré

#### Supervision applicative (APM)

**Éléments supervisés** :
- Temps de réponse des applications
- Taux d'erreurs et exceptions
- Transactions et requêtes lentes
- Expérience utilisateur réelle

**Outils** :
- **Dynatrace** : Leader APM, IA intégrée
- **New Relic** : Cloud-native, analytique
- **AppDynamics** : Cisco, orienté business
- **Application Insights** : Microsoft Azure

#### Supervision réseau

**Éléments supervisés** :
- Bande passante et latence
- Disponibilité des liens
- Trafic et analyse de flux
- Détection d'anomalies

**Outils** :
- **SolarWinds** : Suite complète
- **PRTG** : Monitoring réseau avancé
- **Wireshark** : Analyse de paquets
- **NetFlow Analyzer** : Analyse de flux

#### Supervision sécurité (SIEM)

**Éléments supervisés** :
- Logs de sécurité (firewall, antivirus, IDS/IPS)
- Tentatives d'intrusion et attaques
- Anomalies comportementales
- Conformité et audit

**Outils** :
- **Splunk** : Leader SIEM, très puissant
- **Elastic Stack (ELK)** : Open source, flexible
- **Microsoft Sentinel** : SIEM cloud Azure
- **IBM QRadar** : Entreprise, complet

### 2.5.3 Les indicateurs clés (KPI) de supervision

🔧 **Outil** : Tableau de bord de supervision IT

| Catégorie | Indicateur | Cible | Valeur actuelle | Statut |
|-----------|------------|-------|-----------------|--------|
| **Disponibilité** | Uptime serveurs production | >99,5% | 99,7% | 🟢 |
| | Uptime applications métier | >99% | 98,2% | 🟡 |
| **Performance** | Temps réponse site web | <2s | 1,4s | 🟢 |
| | Temps réponse ERP | <3s | 3,8s | 🟡 |
| **Capacité** | Utilisation CPU moyenne | <70% | 52% | 🟢 |
| | Espace disque disponible | >20% | 35% | 🟢 |
| **Incidents** | MTTR (temps résolution) | <4h | 4,2h | 🟡 |
| | Nombre incidents majeurs | <3/mois | 2 | 🟢 |
| **Sécurité** | Tentatives d'intrusion | 0 succès | 0 | 🟢 |
| | Vulnérabilités critiques | 0 | 1 | 🔴 |

**Légende** : 🟢 Vert (OK), 🟡 Jaune (Attention), 🔴 Rouge (Critique)

### 2.5.4 Architecture de supervision moderne

#### Stack de monitoring recommandée

```
┌──────────────────────────────────────────┐
│       VISUALISATION & DASHBOARDS         │
│         Grafana, Kibana, Power BI        │
└───────────────┬──────────────────────────┘
                │
┌───────────────▼──────────────────────────┐
│       ANALYSE & ALERTING                 │
│    Prometheus, ElasticSearch, Splunk     │
└───────────────┬──────────────────────────┘
                │
┌───────────────▼──────────────────────────┐
│       COLLECTE DE DONNÉES                │
│  Telegraf, Filebeat, Agents monitoring   │
└───────────────┬──────────────────────────┘
                │
┌───────────────▼──────────────────────────┐
│       SOURCES DE DONNÉES                 │
│  Serveurs, Apps, Réseau, Logs, Métriques │
└──────────────────────────────────────────┘
```

#### Exemple : Stack Prometheus + Grafana

**Prometheus** :
- Collecte des métriques (time-series database)
- Système d'alertes intégré
- Langage de requête puissant (PromQL)
- Open source et largement adopté

**Grafana** :
- Visualisation des données (dashboards)
- Multi-sources (Prometheus, InfluxDB, Elasticsearch)
- Alertes et notifications
- Partage et collaboration

📊 **Exemple pratique : Mise en place chez TechVision SA**

**Objectif** : Supervision moderne de l'infrastructure Azure et on-premise

**Solution déployée (Q3 2025)** :
- **Prometheus** pour la collecte de métriques (serveurs, apps, conteneurs)
- **Grafana** pour les dashboards et alertes
- **Loki** pour l'agrégation de logs
- **Azure Monitor** pour les ressources Azure natives

**Coût** : CHF 8'000 (mise en place) + CHF 2'400/an (hébergement + licences Grafana Cloud)

**Bénéfices** :
- Visibilité complète sur l'infrastructure
- Détection proactive des incidents (3 pannes évitées en 2 mois)
- Réduction du MTTR de 30% (4,2h → 2,9h)
- Tableaux de bord pour le CODIR

### 2.5.5 Gestion des alertes

#### Bonnes pratiques d'alerting

✅ **Do's** :
- Définir des seuils pertinents (pas trop sensibles)
- Alerter uniquement sur ce qui nécessite une action
- Contextualiser les alertes (description, impact, actions)
- Escalader selon la criticité
- Intégrer avec les outils de communication (Slack, Teams, email, SMS)

❌ **Don'ts** :
- Trop d'alertes → fatigue et ignorance (alert fatigue)
- Alertes non actionnables
- Pas de priorisation
- Pas de documentation associée

#### Niveaux de criticité

| Niveau | Description | Délai de réponse | Exemples |
|--------|-------------|------------------|----------|
| **🔴 Critique** | Service métier indisponible | Immédiat (24/7) | ERP down, site web inaccessible |
| **🟠 Majeur** | Dégradation significative | <30 min | Performance très dégradée, service secondaire down |
| **🟡 Moyen** | Problème à surveiller | <4h | Espace disque <20%, CPU >80% |
| **🟢 Mineur** | Information | Prochaine intervention | Mise à jour disponible, certificat expire dans 30j |

📊 **Exemple pratique : Règles d'alerting chez TechVision SA**

**Alerte critique - ERP indisponible** :
- Déclenchement : 3 échecs de health-check consécutifs (30s)
- Notification : SMS + appel automatique à l'astreinte
- Escalade : Si pas d'acquittement en 10 min → Manager IT
- Action : Diagnostic immédiat, redémarrage si nécessaire

**Alerte moyenne - CPU élevé** :
- Déclenchement : CPU >80% pendant 15 minutes
- Notification : Email + message Slack
- Escalade : Aucune
- Action : Surveillance, analyse si récurrent

---

## 💡 Points clés à retenir

1. **Le SI est un système socio-technique** : Hardware + Software + Données + Processus + Personnes

2. **Architecture multicouche** : Présentation, Application, Données - pour la flexibilité et l'évolutivité

3. **Gouvernance IT** : 5 domaines (Alignement, Valeur, Risques, Ressources, Performance)

4. **Alignement stratégique IT/Business** : Le SI doit soutenir et étendre la stratégie d'entreprise

5. **Cycle de vie du SI** : 8 phases de la planification au décommissionnement

6. **Supervision essentielle** : "You can't manage what you can't measure" - monitoring infrastructure, applicatif, réseau, sécurité

7. **Outils modernes** : Stack Prometheus/Grafana, APM, SIEM pour une visibilité complète

---

## 📝 Exercices d'application

### Exercice 1 : Cartographie du SI

**Consigne** : Réalisez la cartographie fonctionnelle et technique du SI de votre entreprise (ou TechVision SA).

1. Listez les applications par domaine fonctionnel (Front-office, Back-office, Décisionnel)
2. Identifiez les composants techniques (serveurs, bases de données, réseau)
3. Représentez les flux de données entre applications
4. Identifiez les dépendances critiques

**Livrables** :
- Schéma de cartographie fonctionnelle
- Schéma d'architecture technique
- Liste des dépendances et points de risque

### Exercice 2 : Alignement stratégique

**Contexte** : Votre entreprise de distribution veut se lancer dans l'e-commerce pour doubler son chiffre d'affaires en 3 ans.

**Questions** :
1. Quels sont les objectifs IT découlant de cette stratégie business ?
2. Quels projets IT proposez-vous pour soutenir cette stratégie ?
3. Comment allez-vous mesurer la contribution de l'IT à cet objectif ?
4. Quel budget IT estimez-vous nécessaire (en % du CA) ?

### Exercice 3 : Plan de supervision

**Consigne** : Concevez un plan de supervision pour TechVision SA.

1. Identifiez les 10 éléments prioritaires à superviser
2. Définissez 3 KPI par catégorie (Disponibilité, Performance, Capacité, Incidents)
3. Proposez une architecture de supervision (outils, dashboards)
4. Définissez les règles d'alerting pour 5 cas critiques
5. Estimez le budget nécessaire (outils + temps de mise en œuvre)

---

## 📖 Pour aller plus loin

### Lectures recommandées

- **"The Practice of System and Network Administration"** - Thomas A. Limoncelli
- **"Site Reliability Engineering"** - Google (disponible gratuitement en ligne)
- **"Architecting Modern Data Platforms"** - Jan Kunigk et al.
- **"Enterprise Architecture as Strategy"** - Jeanne W. Ross et al.

### Frameworks et standards

- **COBIT 2019** : Gouvernance IT (ISACA)
- **TOGAF** : Architecture d'entreprise (The Open Group)
- **ISO/IEC 38500** : Gouvernance IT
- **ITIL 4** : Gestion des services IT

### Ressources en ligne

- **AWS Architecture Center** : Bonnes pratiques architecture cloud
- **Microsoft Azure Architecture Center** : Patterns et guides
- **The Twelve-Factor App** : Méthodologie applications cloud-native
- **Monitoring and Observability** : Blog Honeycomb.io

---

**Prochain chapitre** : [Chapitre 3 — Gouvernance IT](./chapitre_03.md)

**Chapitre précédent** : [Chapitre 1 — Le rôle du manager IT](./chapitre_01.md)

**Retour à la table des matières** : [README](../README.md)

