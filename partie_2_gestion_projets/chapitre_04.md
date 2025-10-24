# Chapitre 4 : Méthodologies de gestion de projet

## 🎯 Objectifs d'apprentissage

À l'issue de ce chapitre, vous serez capable de :
- Comprendre et appliquer les méthodologies traditionnelles de gestion de projet (Cycle en V, Waterfall)
- Maîtriser les méthodes Agiles (Scrum, Kanban, Lean IT)
- Adopter une approche hybride combinant Agile et classique
- Utiliser les outils de pilotage de projets modernes

---

## 4.1 Cycle en V et gestion traditionnelle

### 4.1.1 Le modèle en Cascade (Waterfall)

#### Présentation

Le **modèle en Cascade** (Waterfall) est la méthodologie de gestion de projet la plus traditionnelle. Développé dans les années 1970, il repose sur une approche séquentielle et linéaire.

**Principe** : Chaque phase doit être complétée avant de passer à la suivante.

```
ANALYSE
   ↓
CONCEPTION
   ↓
DÉVELOPPEMENT
   ↓
TESTS
   ↓
DÉPLOIEMENT
   ↓
MAINTENANCE
```

#### Caractéristiques

**Avantages** :
- ✅ Structure claire et compréhensible
- ✅ Documentation exhaustive à chaque étape
- ✅ Planification précise (délais, coûts, ressources)
- ✅ Adapté aux projets à exigences stables et bien définies
- ✅ Facilite la gestion contractuelle (prix forfaitaire)

**Inconvénients** :
- ❌ Rigidité : difficile de revenir en arrière
- ❌ Découverte tardive des problèmes (souvent en phase de tests)
- ❌ Pas de livrable fonctionnel avant la fin du projet
- ❌ Risque de décalage avec les besoins réels (évolution pendant le projet)
- ❌ Effet tunnel : manque de visibilité pendant le développement

#### Contextes d'utilisation recommandés

Le modèle Waterfall convient particulièrement pour :
- Projets réglementés (industrie, santé, aéronautique)
- Projets à exigences fixes et parfaitement définies
- Projets avec contraintes contractuelles strictes
- Équipes distribuées avec peu d'interactions possibles
- Systèmes critiques nécessitant une documentation complète

💡 **Point clé** : Waterfall fonctionne bien quand on sait exactement ce qu'on veut dès le départ et que les exigences ne changeront pas.

### 4.1.2 Le Cycle en V

#### Présentation

Le **Cycle en V** est une évolution du modèle en Cascade qui met l'accent sur la validation et les tests à chaque étape.

**Principe** : Chaque phase de conception a une phase de validation correspondante.

```
ANALYSE DES BESOINS ←────────────→ VALIDATION / RECETTE
         ↓                                ↑
   CONCEPTION GLOBALE ←──────────→ TESTS D'INTÉGRATION
         ↓                                ↑
   CONCEPTION DÉTAILLÉE ←────────→ TESTS UNITAIRES
         ↓                                ↑
         └──────→ DÉVELOPPEMENT ──────────┘
```

**Phases du Cycle en V** :

**Branche descendante (spécification)** :
1. **Analyse des besoins** : Définition des besoins fonctionnels et non-fonctionnels → Prépare les tests de recette
2. **Conception globale (architecture)** : Définition de l'architecture système → Prépare les tests d'intégration
3. **Conception détaillée** : Spécifications techniques détaillées → Prépare les tests unitaires
4. **Codage / Développement** : Implémentation du code

**Branche ascendante (validation)** :
5. **Tests unitaires** : Validation de chaque composant individuellement
6. **Tests d'intégration** : Validation de l'assemblage des composants
7. **Tests système** : Validation du système complet
8. **Validation / Recette** : Validation par le client (UAT - User Acceptance Testing)

#### Caractéristiques

**Avantages** :
- ✅ Approche rigoureuse avec validation systématique
- ✅ Tests planifiés dès la conception
- ✅ Traçabilité entre exigences et tests
- ✅ Documentation complète et structurée
- ✅ Maîtrise des coûts et délais (si bien planifié)

**Inconvénients** :
- ❌ Manque de flexibilité
- ❌ Découverte tardive des problèmes fonctionnels
- ❌ Effet tunnel prolongé
- ❌ Client impliqué surtout au début et à la fin
- ❌ Difficulté à intégrer les changements

#### Contextes d'utilisation

Le Cycle en V est particulièrement adapté pour :
- Projets avec exigences de traçabilité forte (normes ISO, DO-178, IEC 61508)
- Systèmes embarqués et systèmes critiques
- Projets industriels et d'infrastructure
- Contrats au forfait avec cahier des charges détaillé
- Secteurs réglementés (médical, automobile, aéronautique)

📊 **Exemple pratique : Projet de migration ERP chez TechVision SA (2020)**

**Contexte** : Migration de l'ancien ERP vers Odoo

**Approche** : Cycle en V (durée: 9 mois)

| Phase | Durée | Livrables | Validation |
|-------|-------|-----------|------------|
| **1. Analyse des besoins** | 6 semaines | Cahier des charges fonctionnel (120 pages), processus as-is/to-be | Recette fonctionnelle (3 semaines) |
| **2. Conception globale** | 4 semaines | Architecture technique, plan d'intégration | Tests d'intégration (2 semaines) |
| **3. Conception détaillée** | 3 semaines | Spécifications techniques détaillées, schémas base de données | Tests unitaires (3 semaines) |
| **4. Développement** | 12 semaines | Code source, modules customisés, scripts migration | - |
| **5. Tests unitaires** | 3 semaines | Rapports de tests, corrections | - |
| **6. Tests d'intégration** | 2 semaines | Tests des flux de bout en bout | - |
| **7. Recette utilisateur (UAT)** | 3 semaines | Validation métier, liste des anomalies | - |
| **8. Mise en production** | 1 semaine | Système en production, formation utilisateurs | - |

**Résultats** :
- ✅ Projet livré à temps et dans le budget (CHF 250K)
- ✅ Traçabilité complète exigences → tests
- ❌ 37 demandes de changement pendant le projet (gestion complexe)
- ❌ Frustration des utilisateurs (pas de visibilité avant les tests)

**Leçon apprise** : Pour les prochains projets, Sophie privilégiera une approche Agile pour plus de flexibilité.

### 4.1.3 PRINCE2 (PRojects IN Controlled Environments)

#### Présentation

**PRINCE2** est une méthodologie de gestion de projet structurée, largement utilisée au Royaume-Uni et internationalement.

**Origine** : Développée par le gouvernement britannique dans les années 1980s

**Version actuelle** : PRINCE2 (2017)

**Principe** : Approche par processus et par produits, avec une gouvernance forte.

#### Les 7 principes PRINCE2

1. **Justification continue de l'entreprise (Business Case)** : Le projet doit rester justifié
2. **Apprendre de l'expérience** : Tirer les leçons des projets passés
3. **Rôles et responsabilités définis** : Organisation claire du projet
4. **Management par séquences** : Découpage en étapes gérables
5. **Management par exception** : Délégation avec limites de tolérance
6. **Focus sur les produits** : Orientation résultats plutôt qu'activités
7. **Adapter au contexte** : Proportionner la méthode au projet

#### Les 7 thèmes PRINCE2

1. **Business Case** : Justification économique du projet
2. **Organisation** : Structure de gouvernance et rôles
3. **Qualité** : Critères de qualité et acceptation
4. **Plans** : Planification à plusieurs niveaux
5. **Risques** : Identification et gestion des risques
6. **Changements** : Gestion des demandes de changement
7. **Progrès** : Suivi de l'avancement

#### Les 7 processus PRINCE2

```
ÉLABORER LE PROJET
       ↓
INITIALISER LE PROJET
       ↓
    ┌──────────────────┐
    │ DIRIGER LE PROJET│ (Gouvernance continue)
    └──────────────────┘
       ↓
CONTRÔLER UNE SÉQUENCE
       ↓
GÉRER LA LIVRAISON DES PRODUITS
       ↓
GÉRER UNE LIMITE DE SÉQUENCE
       ↓
CLORE LE PROJET
```

#### Rôles PRINCE2

**Comité de pilotage du projet** :
- **Responsable d'entreprise (Executive)** : Propriétaire du Business Case
- **Responsable utilisateur (Senior User)** : Représente les utilisateurs finaux
- **Responsable fournisseur (Senior Supplier)** : Représente les fournisseurs/développeurs

**Chef de projet (Project Manager)** : Gestion quotidienne du projet

**Chef d'équipe (Team Manager)** : Gestion d'une équipe technique

**Assurance projet (Project Assurance)** : Vérification indépendante

**Support projet (Project Support)** : Assistance administrative

💡 **Point clé** : PRINCE2 est une méthode, pas une méthodologie de développement. Elle peut être combinée avec Agile (PRINCE2 Agile).

---

## 4.2 Méthodes Agiles : Scrum, Kanban, Lean IT

### 4.2.1 Introduction à l'Agilité

#### Le Manifeste Agile (2001)

Le **Manifeste Agile** définit 4 valeurs et 12 principes qui fondent l'approche Agile.

**Les 4 valeurs** :

1. **Les individus et leurs interactions** plus que les processus et les outils
2. **Des logiciels opérationnels** plus qu'une documentation exhaustive
3. **La collaboration avec les clients** plus que la négociation contractuelle
4. **L'adaptation au changement** plus que le suivi d'un plan

💡 **Point clé** : Les éléments à droite ont de la valeur, mais ceux à gauche en ont davantage.

**Les 12 principes Agiles** (sélection) :

- Satisfaire le client en livrant rapidement et régulièrement des fonctionnalités à grande valeur ajoutée
- Accueillir positivement les changements de besoins, même tard dans le projet
- Livrer fréquemment un logiciel opérationnel (de quelques semaines à quelques mois)
- Collaborer quotidiennement entre gens du métier et développeurs
- Mesurer l'avancement du projet à l'aune de l'opérabilité du logiciel
- Simplicité : maximiser la quantité de travail qu'on ne fait pas

#### Agile vs Traditionnel : Comparaison

| Aspect | Traditionnel (Waterfall) | Agile |
|--------|--------------------------|-------|
| **Approche** | Prédictive, planification initiale | Adaptative, itérative |
| **Changements** | Coûteux, évités | Bienvenus, intégrés |
| **Livraisons** | Une seule à la fin | Fréquentes (sprints) |
| **Documentation** | Exhaustive | Juste nécessaire |
| **Client** | Début et fin du projet | Impliqué en continu |
| **Équipe** | Spécialisée, silotée | Pluridisciplinaire, auto-organisée |
| **Planification** | Détaillée dès le départ | Adaptée progressivement |
| **Risques** | Découverts tard | Identifiés tôt |

#### Quand utiliser l'Agile ?

✅ **Agile convient pour** :
- Projets innovants avec incertitude sur les besoins
- Environnements changeants
- Projets complexes nécessitant adaptation continue
- Équipes co-localisées ou avec bonne collaboration
- Client disponible et engagé

❌ **Agile moins adapté pour** :
- Projets à exigences fixes et réglementées
- Contrats au forfait strict sans flexibilité
- Équipes très distribuées sans outils de collaboration
- Client peu disponible
- Projets nécessitant documentation exhaustive (certification, normes)

### 4.2.2 Scrum

#### Présentation de Scrum

**Scrum** est le framework Agile le plus populaire (70% des équipes Agiles utilisent Scrum).

**Principe** : Développement itératif et incrémental par **Sprints** de durée fixe.

**Objectif** : Livrer régulièrement des incréments de produit potentiellement livrables.

#### Les rôles Scrum

**Product Owner (PO)** :
- Responsable de la valeur du produit
- Définit et priorise le Product Backlog
- Accepte ou refuse les fonctionnalités livrées
- Interface avec les parties prenantes

**Scrum Master** :
- Garant de la méthode Scrum
- Facilitateur et coach de l'équipe
- Supprime les obstacles (impediments)
- Protège l'équipe des perturbations externes

**Development Team (Équipe de développement)** :
- Pluridisciplinaire (dev, test, design, etc.)
- Auto-organisée (décide comment faire)
- 3 à 9 personnes idéalement
- Responsable de la livraison de l'incrément

💡 **Point clé** : Pas de chef de projet dans Scrum ! Le rôle est distribué entre PO, Scrum Master et l'équipe.

#### Les artefacts Scrum

**Product Backlog** :
- Liste ordonnée de tout ce qui pourrait être nécessaire dans le produit
- Priorisé par valeur business (méthode MoSCoW, Value/Effort, etc.)
- Éléments sous forme de **User Stories** :
  > "En tant que [rôle], je veux [fonctionnalité] afin de [bénéfice]"

**Sprint Backlog** :
- Ensemble des éléments sélectionnés pour le Sprint en cours
- Plan pour livrer l'incrément de produit
- Propriété de l'équipe de développement

**Incrément** :
- Somme de tous les éléments du Product Backlog complétés pendant le Sprint
- Doit être dans un état utilisable ("Done")
- Potentiellement livrable en production

#### Le Sprint Scrum

**Durée** : 1 à 4 semaines (2 semaines en général)

**Phases du Sprint** :

```
SPRINT PLANNING
      ↓
DAILY SCRUM (quotidien)
      ↓
SPRINT DEVELOPMENT
      ↓
SPRINT REVIEW
      ↓
SPRINT RETROSPECTIVE
      ↓
(Nouveau Sprint)
```

**1. Sprint Planning (4h pour un Sprint de 2 semaines)** :
- **Partie 1** : Quoi ? → Sélection des User Stories du Product Backlog
- **Partie 2** : Comment ? → Décomposition en tâches techniques

**2. Daily Scrum / Stand-up (15 min, chaque matin)** :
- **3 questions** :
  1. Qu'ai-je fait hier ?
  2. Que vais-je faire aujourd'hui ?
  3. Quels obstacles rencontré-je ?
- **Format** : Debout, devant le tableau Scrum
- **Objectif** : Synchronisation, pas de reporting

**3. Sprint Development** :
- L'équipe travaille sur les tâches du Sprint Backlog
- Auto-organisation et collaboration
- Mise à jour du Burndown Chart

**4. Sprint Review (2h pour un Sprint de 2 semaines)** :
- Démonstration de l'incrément de produit
- Recueil du feedback des stakeholders
- Adaptation du Product Backlog si nécessaire

**5. Sprint Retrospective (1h30 pour un Sprint de 2 semaines)** :
- Rétrospective de l'équipe sur le Sprint écoulé
- Identification des améliorations (processus, outils, collaboration)
- Plan d'action pour le prochain Sprint

#### Outils Scrum

**Product Backlog et User Stories** :

📊 **Exemple pratique : User Stories du projet CRM TechVision SA**

| ID | User Story | Priorité | Story Points | Statut |
|----|------------|----------|--------------|--------|
| US-001 | En tant que **commercial**, je veux **voir tous mes prospects dans un tableau de bord** afin de **prioriser mes actions** | Must | 5 | ✅ Done |
| US-002 | En tant que **commercial**, je veux **créer une nouvelle opportunité** afin de **suivre le cycle de vente** | Must | 8 | 🟢 In Progress |
| US-003 | En tant que **manager commercial**, je veux **visualiser le pipeline de ventes** afin de **prévoir le CA** | Should | 13 | ⏳ To Do |
| US-004 | En tant que **commercial**, je veux **envoyer un email directement depuis le CRM** afin de **tracer les communications** | Could | 5 | ⏳ To Do |
| US-005 | En tant que **commercial**, je veux **synchroniser mon calendrier Outlook** afin de **planifier mes rendez-vous** | Won't (Sprint 1) | 8 | ❌ Backlog |

**Priorisation MoSCoW** :
- **Must have** : Indispensable
- **Should have** : Important mais pas vital
- **Could have** : Souhaitable si temps disponible
- **Won't have (this time)** : Reporté

**Burndown Chart** :

Graphique montrant le travail restant (en Story Points ou heures) au fil des jours du Sprint.

```
Story Points restants
^
100|●
90 | ●
80 |  ●
70 |   ●●
60 |     ●
50 |      ●●   ← Courbe réelle
40 |        ●
30 |         ●●
20 |           ●
10 |            ●
0  |_____________●________> Jours
   0  2  4  6  8  10
   
   Ligne grise = Idéal
   Ligne bleue = Réel
```

**Tableau Scrum (Kanban Board)** :

| To Do | In Progress | In Review | Done |
|-------|-------------|-----------|------|
| US-003 | US-002 | - | US-001 |
| US-004 | - | - | - |
| US-005 | - | - | - |

#### Exemple complet : Sprint Scrum chez TechVision SA

📊 **Sprint 3 - Projet CRM Salesforce (2 semaines - Nov 2025)**

**Équipe** :
- **Product Owner** : Directeur commercial (Pascal Renaud)
- **Scrum Master** : Sophie Martinet (IT Manager, temporairement)
- **Dev Team** : Lucas (dev full-stack), Sarah (dev), 1 consultant Salesforce externe

**Sprint Goal** : Permettre aux commerciaux de gérer leurs opportunités de vente

**Sprint Planning (lundi matin, 4h)** :
- Sélection de 3 User Stories : US-002, US-006, US-007
- Total : 21 Story Points (capacité de l'équipe)
- Décomposition en 18 tâches techniques

**Daily Scrums (tous les matins, 15 min)** :
- Exemple jour 4 :
  - Lucas : "Hier j'ai terminé l'écran de création d'opportunité. Aujourd'hui je travaille sur les validations. Pas d'obstacle."
  - Sarah : "Hier j'ai configuré les workflows Salesforce. Aujourd'hui je commence les tests. Je suis bloquée sur les droits admin Salesforce."
  - Sophie (Scrum Master) : "OK je contacte le support Salesforce pour débloquer les droits de Sarah."

**Sprint Review (vendredi semaine 2, après-midi, 2h)** :
- Démonstration en live sur Salesforce de test
- Feedback très positif du directeur commercial
- 2 ajustements mineurs demandés → ajoutés au Product Backlog

**Sprint Retrospective (vendredi semaine 2, fin d'après-midi, 1h30)** :
- ✅ **Ce qui a bien marché** : Bonne collaboration, product owner très disponible
- ❌ **Ce qui doit être amélioré** : Environnement de test pas toujours stable, besoin de meilleures données de test
- 🎯 **Actions** : Créer un jeu de données de test réaliste (Sarah), scripter le rafraîchissement de l'environnement (Lucas)

**Résultats Sprint 3** :
- 21 Story Points livrés (100% du Sprint Backlog)
- Vélocité moyenne de l'équipe : 19 SP par sprint
- Satisfaction équipe : 8/10
- Satisfaction Product Owner : 9/10

### 4.2.3 Kanban

#### Présentation de Kanban

**Kanban** (看板 en japonais = "panneau" ou "carte") est une méthode Agile axée sur la visualisation du flux de travail et la limitation du travail en cours (WIP - Work In Progress).

**Origine** : Système de production Toyota dans les années 1950

**Principe** : Flux tiré (pull) plutôt que poussé (push)

**Différence avec Scrum** :
- Pas de Sprints (flux continu)
- Pas de rôles prescrits
- Pas de cérémonies obligatoires
- Focus sur l'amélioration continue du flux

#### Les 4 principes fondamentaux de Kanban

1. **Commencer par ce que vous faites actuellement** : Pas de révolution, évolution progressive
2. **Accepter de poursuivre avec des changements évolutifs et incrémentiels**
3. **Respecter les processus, rôles, responsabilités et titres actuels**
4. **Encourager le leadership à tous les niveaux**

#### Les 6 pratiques Kanban

**1. Visualiser le flux de travail (Kanban Board)** :

```
┌─────────────┬──────────────┬───────────┬──────────┬────────┐
│   BACKLOG   │   TO DO      │ IN PROGRESS│ IN REVIEW│  DONE  │
│             │              │ (WIP: 3)   │          │        │
├─────────────┼──────────────┼───────────┼──────────┼────────┤
│ [Task 5]    │ [Task 4]     │ [Task 1]  │ [Task 2] │[Task 7]│
│ [Task 6]    │              │ [Task 3]  │          │[Task 8]│
│             │              │           │          │        │
└─────────────┴──────────────┴───────────┴──────────┴────────┘
```

**2. Limiter le travail en cours (WIP Limits)** :

Chaque colonne a une limite maximale de tâches simultanées.

**Exemple** : WIP limit de 3 pour "In Progress"
- Si 3 tâches sont déjà en cours, on ne peut pas en commencer une nouvelle
- Force à finir les tâches en cours avant d'en démarrer de nouvelles
- Réduit le multitasking et améliore le flux

💡 **Point clé** : "Stop starting, start finishing" - Arrêtez de commencer, commencez à finir !

**3. Gérer le flux** :

- Mesurer le **Lead Time** : Temps total de la demande à la livraison
- Mesurer le **Cycle Time** : Temps de début de travail à la livraison
- Optimiser le flux pour réduire ces temps

**4. Rendre les politiques explicites** :

- Définir les critères d'entrée et de sortie de chaque colonne
- Documenter les règles (Definition of Done, critères de qualité)
- Afficher les politiques sur le board

**5. Implémenter des boucles de feedback** :

- Réunions quotidiennes (Daily Standup)
- Revues de flux régulières
- Rétrospectives d'amélioration

**6. Améliorer de façon collaborative, évoluer expérimentalement** :

- Utiliser des modèles et la méthode scientifique
- Expérimenter, mesurer, adapter

#### Métriques Kanban

**Lead Time** : Temps total du début à la fin
**Cycle Time** : Temps de travail actif
**Throughput** : Nombre de tâches livrées par période
**WIP** : Nombre de tâches en cours

**Cumulative Flow Diagram (CFD)** :

Graphique montrant l'évolution du nombre de tâches dans chaque colonne au fil du temps. Permet de détecter les goulots d'étranglement.

#### Scrum vs Kanban : Comparaison

| Aspect | Scrum | Kanban |
|--------|-------|--------|
| **Itérations** | Sprints de durée fixe (1-4 semaines) | Flux continu |
| **Rôles** | PO, Scrum Master, Dev Team | Aucun rôle prescrit |
| **Estimation** | Story Points, Planning Poker | Optionnel |
| **WIP Limit** | Indirectement (capacité du Sprint) | Explicite par colonne |
| **Changements** | Pas pendant le Sprint | Possibles à tout moment |
| **Cérémonies** | Sprint Planning, Daily, Review, Retro | Daily optionnel, revues de flux |
| **Priorisation** | Au Sprint Planning | Continue |
| **Métriques** | Vélocité, Burndown | Lead Time, Cycle Time, Throughput |
| **Tableau** | Réinitialisé à chaque Sprint | Flux continu |

💡 **Point clé** : Scrum convient pour le développement de produit, Kanban pour les opérations et la maintenance.

📊 **Exemple pratique : Support IT chez TechVision SA en Kanban**

L'équipe support utilise Kanban pour gérer les tickets :

**Kanban Board Support** :

```
┌─────────┬─────────┬──────────┬──────────┬────────┐
│  NEW    │ BACKLOG │  TO DO   │IN PROGRESS│ DONE   │
│         │ (WIP:10)│ (WIP: 5) │ (WIP: 3) │(weekly)│
├─────────┼─────────┼──────────┼──────────┼────────┤
│[T-453]  │ [T-442] │ [T-437]  │ [T-434]  │[T-420] │
│[T-454]  │ [T-443] │ [T-438]  │ [T-435]  │[T-421] │
│         │ [T-444] │ [T-439]  │ [T-436]  │  ...   │
│         │ [T-445] │          │          │(+28)   │
│         │  ...    │          │          │        │
└─────────┴─────────┴──────────┴──────────┴────────┘
```

**Politiques explicites** :
- **NEW → BACKLOG** : Ticket complété et priorisé
- **BACKLOG → TO DO** : Si WIP TO DO < 5 et priorisé
- **TO DO → IN PROGRESS** : Si WIP IN PROGRESS < 3 et technicien disponible
- **IN PROGRESS → DONE** : Solution testée et validée par utilisateur

**Métriques (octobre 2025)** :
- Lead Time moyen : 18 heures
- Cycle Time moyen : 4,2 heures
- Throughput : 32 tickets/semaine
- WIP moyen : 17 tickets

**Amélioration identifiée** : Goulot d'étranglement en "IN PROGRESS" → Augmenter WIP limit à 4 (recrutement d'un technicien support prévu Q1 2026)

### 4.2.4 Lean IT

#### Présentation du Lean

**Lean** (Maigre, sans gras) est une philosophie de management visant à maximiser la valeur tout en minimisant le gaspillage.

**Origine** : Toyota Production System (TPS) - années 1950-1970

**Application IT** : Lean Software Development (2003), Lean IT (2000s)

#### Les 5 principes du Lean

1. **Définir la valeur** du point de vue du client
2. **Identifier la chaîne de valeur** (Value Stream Mapping)
3. **Créer un flux tendu** (éliminer les interruptions et attentes)
4. **Produire à la demande** (Pull plutôt que Push)
5. **Viser la perfection** (amélioration continue - Kaizen)

#### Les 7 types de gaspillages (Muda) en IT

| Type | Description | Exemple IT |
|------|-------------|------------|
| **1. Surproduction** | Produire plus que nécessaire | Fonctionnalités non utilisées, documentation excessive |
| **2. Attente** | Temps d'inactivité | Attente de validation, attente de ressources |
| **3. Transport** | Déplacements inutiles | Transferts entre équipes, handoffs excessifs |
| **4. Surprocédés** | Étapes inutiles | Processus bureaucratiques, validations multiples |
| **5. Stock** | Inventaire excessif | Code non déployé, tickets en attente, documentation obsolète |
| **6. Mouvements** | Gestes inutiles | Recherche d'information, contexte switching |
| **7. Défauts** | Erreurs et corrections | Bugs, reprises, dette technique |

(+1 gaspillage moderne : **8. Compétences sous-utilisées** - ne pas exploiter le talent des personnes)

#### Value Stream Mapping (VSM)

Technique de visualisation des flux de valeur pour identifier les gaspillages.

📊 **Exemple pratique : VSM du processus de déploiement chez TechVision SA**

**Situation initiale (2023)** :

```
DÉVELOPPEMENT → CODE REVIEW → TESTS MANUELS → VALIDATION → DÉPLOIEMENT PROD
    ↓              ↓              ↓              ↓               ↓
  2 jours        3 jours        5 jours        2 jours       0,5 jour
  (value)       (value)        (waste)        (waste)       (value)

Lead Time total : 12,5 jours
Value-Added Time : 2,5 jours (20%)
Waste Time : 10 jours (80%)
```

**Améliorations Lean appliquées** :
1. Automatisation des tests (CI/CD) : 5 jours → 2 heures
2. Réduction des validations (autonomie équipe) : 2 jours → 0,5 jour
3. Déploiement automatisé : 0,5 jour → 0,5 heure

**Situation après Lean (2025)** :

```
DÉVELOPPEMENT → CODE REVIEW → TESTS AUTO → VALIDATION → DÉPLOIEMENT AUTO
    ↓              ↓              ↓             ↓              ↓
  2 jours        1 jour        2 heures     0,5 jour       0,5 heure

Lead Time total : 4 jours
Value-Added Time : 3 jours (75%)
Waste Time : 1 jour (25%)
```

**Résultats** :
- Lead Time réduit de 68% (12,5 → 4 jours)
- Déploiements : 2/mois → 3/semaine
- Bugs en production : -45%
- Satisfaction développeurs : +35%

#### Lean et Agile : Complémentarité

💡 **Point clé** : Lean est une philosophie, Agile est une mise en œuvre.

- **Lean** fournit les principes (éliminer le gaspillage, créer du flux)
- **Agile** (Scrum, Kanban) fournit les pratiques concrètes

Beaucoup d'entreprises combinent Lean et Agile (Lean-Agile, SAFe).

---

## 4.3 Hybridation : combiner Agile et classique

### 4.3.1 Pourquoi une approche hybride ?

Dans la réalité, peu de projets sont 100% Agile ou 100% Waterfall.

**Raisons d'adopter une approche hybride** :
- Organisation en transition vers l'Agile
- Contraintes contractuelles (forfait avec jalons fixes)
- Projets complexes avec composants différents
- Réglementations exigeant de la documentation
- Équipes distribuées ou partiellement Agile
- Culture d'entreprise traditionnelle

💡 **Point clé** : L'objectif n'est pas d'être "pur Agile" ou "pur Waterfall", mais d'être **efficace** en adaptant les méthodes au contexte.

### 4.3.2 Modèles hybrides courants

#### A. Water-Scrum-Fall

**Principe** : Waterfall en amont et aval, Agile au milieu.

```
WATERFALL          AGILE (Scrum)         WATERFALL
┌────────────┐    ┌────────────┐    ┌────────────┐
│ Cadrage    │    │ Sprints de │    │ Recette &  │
│ Analyse    │ →  │ développe- │ →  │ Déploiement│
│ Conception │    │ ment       │    │ Global     │
└────────────┘    └────────────┘    └────────────┘
   (2 mois)         (6 mois)           (2 mois)
```

**Avantages** :
- Cadrage traditionnel rassurant pour la direction
- Flexibilité dans le développement
- Documentation initiale et finale complète

**Inconvénients** :
- Perd certains bénéfices de l'Agile (feedback client continu)
- Effet tunnel partiel
- Risque de "faux Agile"

#### B. Agile avec jalons contractuels

**Principe** : Développement Agile avec des jalons fixes pour le client.

```
Sprint 1-2  →  Sprint 3-4  →  Sprint 5-6  →  Sprint 7-8
              ↓ Jalon 1    ↓ Jalon 2      ↓ Jalon 3 (final)
            (Livrable    (Livrable       (Livrable
             partiel)     partiel)        complet)
```

**Avantages** :
- Flexibilité Agile entre les jalons
- Points de validation et paiement pour le client
- Adapté aux contrats au forfait avec jalons

**Inconvénients** :
- Pression pour "finir" à chaque jalon
- Risque de compromettre la qualité pour respecter les jalons

#### C. Dual-track Agile

**Principe** : Deux pistes parallèles (Discovery & Delivery)

```
Track 1: DISCOVERY (Product Owner + UX)
         Recherche utilisateurs → Prototypes → Validation
                                      ↓
Track 2: DELIVERY (Dev Team)
         Sprint 1 → Sprint 2 → Sprint 3 → ...
```

**Avantages** :
- Réduction des risques (validation avant développement)
- Meilleure adéquation produit/marché
- Équipe dev travaille sur du validé

**Inconvénients** :
- Nécessite des ressources dédiées (PO, UX)
- Coordination entre les deux tracks

#### D. SAFe (Scaled Agile Framework)

**Principe** : Framework pour mettre à l'échelle l'Agile dans les grandes organisations.

**Niveaux SAFe** :
- **Team Level** : Équipes Scrum/Kanban
- **Program Level** : ART (Agile Release Train) - 50-125 personnes, 5-12 équipes
- **Large Solution Level** : Coordination de plusieurs ARTs
- **Portfolio Level** : Stratégie et investissements

💡 **Point clé** : SAFe est controversé (certains le voient comme trop lourd et "anti-agile"), mais il est largement adopté dans les grandes entreprises.

### 4.3.3 Adapter la méthode au contexte : le modèle de Cynefin

Le **modèle de Cynefin** (Dave Snowden) aide à choisir l'approche selon la complexité.

```
┌──────────────────┬──────────────────┐
│    COMPLEXE      │   COMPLIQUÉ      │
│                  │                  │
│  → AGILE         │  → Expertise     │
│  Sonder-Réagir-  │  Analyser-Expert-│
│  Adapter         │  Répondre        │
├──────────────────┼──────────────────┤
│    CHAOTIQUE     │    SIMPLE        │
│                  │                  │
│  → Urgence       │  → Processus     │
│  Agir-Réagir-    │  standard        │
│  Adapter         │  Catégoriser-    │
│                  │  Répondre        │
└──────────────────┴──────────────────┘
```

**Simple** : Relations cause-effet claires → Processus standard, best practices, **Waterfall**

**Compliqué** : Relations cause-effet existent mais nécessitent expertise → Analyse d'experts, **Cycle en V**

**Complexe** : Relations cause-effet émergent a posteriori → Expérimentation, **AGILE**

**Chaotique** : Pas de relations cause-effet perceptibles → Action immédiate, gestion de crise

📊 **Exemple pratique : Choix de méthodologie chez TechVision SA**

| Projet | Contexte Cynefin | Méthodologie choisie | Justification |
|--------|------------------|----------------------|---------------|
| Migration ERP (2020) | Compliqué | Cycle en V | Exigences stables, besoin traçabilité |
| CRM Salesforce (2025) | Complexe | Scrum | Besoins évolutifs, innovation |
| Support IT | Simple/Compliqué | Kanban | Opérations récurrentes, flux continu |
| Refonte site web | Complexe | Dual-track Agile | Incertitude UX, besoin validation |
| Incident majeur (panne) | Chaotique | Gestion de crise | Urgence, action immédiate |

### 4.3.4 Conseils pour une hybridation réussie

✅ **Do's** :

1. **Adapter consciemment** : Choisir explicitement ce qui est Agile et ce qui ne l'est pas
2. **Respecter les principes Agile** : Ne pas juste renommer les phases Waterfall
3. **Impliquer les parties prenantes** : Expliquer l'approche hybride et ses bénéfices
4. **Mesurer et ajuster** : Évaluer régulièrement l'efficacité de l'approche
5. **Former les équipes** : S'assurer que tout le monde comprend les méthodes utilisées

❌ **Don'ts** :

1. **"Agile-washing"** : Faire du Waterfall en l'appelant Agile
2. **Mélanger sans réfléchir** : Combiner des pratiques incompatibles
3. **Imposer sans contexte** : Appliquer une méthode parce que c'est "à la mode"
4. **Négliger la culture** : Ignorer la culture d'entreprise et les résistances
5. **Chercher la perfection** : Il n'y a pas de méthode parfaite, itérer !

---

## 4.4 Outils de pilotage (Jira, MS Project, Notion, etc.)

### 4.4.1 Panorama des outils

Les outils de gestion de projet ont considérablement évolué ces dernières années.

#### Typologie des outils

**Outils traditionnels (Waterfall/Gantt)** :
- Microsoft Project
- Smartsheet
- Primavera (grands projets)

**Outils Agile** :
- Jira (Atlassian)
- Azure DevOps (Microsoft)
- Trello
- Asana

**Outils hybrides** :
- Monday.com
- Wrike
- ClickUp

**Outils collaboratifs / All-in-one** :
- Notion
- Confluence + Jira
- Microsoft Teams + Planner

**Outils spécialisés DevOps** :
- GitLab
- GitHub Projects
- Bitbucket

### 4.4.2 Jira (Atlassian)

#### Présentation

**Jira** est l'outil de gestion de projet Agile le plus populaire au monde.

**Origine** : Créé par Atlassian en 2002

**Versions** :
- **Jira Software** : Pour les équipes de développement (Scrum, Kanban)
- **Jira Service Management** : Pour les équipes IT et support
- **Jira Work Management** : Pour les équipes métier

#### Concepts clés

**Projet** : Conteneur pour un ensemble d'issues
**Issue** : Élément de travail (Epic, Story, Task, Bug, etc.)
**Board** : Vue Scrum ou Kanban pour gérer les issues
**Backlog** : Liste priorisée des issues à faire
**Sprint** : Itération de travail (en mode Scrum)
**Workflow** : Cycle de vie d'une issue (To Do → In Progress → Done)

#### Hiérarchie des issues

```
EPIC (très grande fonctionnalité)
  └── STORY (fonctionnalité utilisateur)
      └── SUBTASK (tâche technique)
```

**Exemple** :
- **Epic** : "Gestion des opportunités commerciales"
  - **Story** : "En tant que commercial, je veux créer une opportunité"
    - **Subtask** : "Créer le modèle de données"
    - **Subtask** : "Développer l'écran de saisie"
    - **Subtask** : "Tester la création d'opportunité"
  - **Story** : "En tant que manager, je veux voir le pipeline de ventes"
  - **Bug** : "Erreur lors de la sauvegarde d'une opportunité"

#### Fonctionnalités principales

**Backlog management** :
- Création et priorisation des User Stories
- Estimation (Story Points)
- Affinage du Backlog (Grooming)

**Sprint planning** :
- Création de Sprints
- Sélection des Stories pour le Sprint
- Définition du Sprint Goal

**Boards** :
- Board Scrum (par Sprint)
- Board Kanban (flux continu)
- Personnalisation des colonnes et workflows
- WIP limits

**Reporting** :
- Burndown Chart
- Burnup Chart
- Velocity Chart
- Cumulative Flow Diagram
- Sprint Report

**Intégrations** :
- Confluence (documentation)
- Bitbucket / GitHub (code source)
- Slack / Teams (notifications)
- CI/CD (Jenkins, GitLab CI)

#### Avantages et inconvénients

**Avantages** :
- ✅ Très complet et puissant
- ✅ Largement adopté (écosystème, compétences)
- ✅ Intégrations nombreuses
- ✅ Personnalisable (workflows, champs, automatisations)
- ✅ Reporting avancé

**Inconvénients** :
- ❌ Complexe, courbe d'apprentissage
- ❌ Coûteux (surtout en cloud)
- ❌ Interface parfois lourde
- ❌ Peut devenir bureaucratique si mal utilisé

**Tarification** (2025) :
- **Free** : 10 utilisateurs
- **Standard** : $8.15/utilisateur/mois (1-10'000 utilisateurs)
- **Premium** : $16/utilisateur/mois
- **Enterprise** : Sur devis

📊 **Exemple pratique : Jira chez TechVision SA**

**Utilisation** :
- **Projet "CRM"** : Mode Scrum, sprints de 2 semaines
- **Projet "Support"** : Mode Kanban, flux continu
- **Projet "Infrastructure"** : Mode Kanban

**Équipe** : 7 utilisateurs (4 dev + 1 support + 2 managers)

**Coût** : CHF 680/an (Standard, 10 utilisateurs)

**Bénéfices** :
- Visibilité complète sur les projets et le support
- Reporting automatisé
- Intégration avec GitLab (code reviews liées aux issues)
- Historique et traçabilité

### 4.4.3 Microsoft Project

#### Présentation

**Microsoft Project** est l'outil historique de gestion de projet traditionnel.

**Origine** : 1984 (40 ans d'existence !)

**Versions** :
- **Project Standard** : Version desktop classique
- **Project Professional** : Version desktop avec fonctionnalités avancées
- **Project Online / Project for the web** : Version cloud

#### Fonctionnalités principales

**Planification Gantt** :
- Diagramme de Gantt interactif
- Dépendances entre tâches (FS, SS, FF, SF)
- Chemin critique
- Jalons

**Gestion des ressources** :
- Affectation des ressources aux tâches
- Nivellement des ressources
- Analyse de la charge de travail

**Suivi d'avancement** :
- Courbe en S (avancement vs prévu)
- Valeur acquise (Earned Value Management)
- Écarts de planning et de coût

**Reporting** :
- Rapports prédéfinis
- Tableaux de bord visuels
- Export vers Excel, PowerPoint

#### Avantages et inconvénients

**Avantages** :
- ✅ Très puissant pour la planification complexe
- ✅ Gestion avancée des ressources
- ✅ Intégration Microsoft 365
- ✅ Standard de l'industrie (construction, ingénierie)

**Inconvénients** :
- ❌ Courbe d'apprentissage importante
- ❌ Peu adapté à l'Agile
- ❌ Coûteux
- ❌ Nécessite un chef de projet dédié à la planification

**Tarification** (2025) :
- **Project Standard** : $679.99 (licence perpétuelle)
- **Project Professional** : $1129.99 (licence perpétuelle)
- **Project Plan 3** : $30/utilisateur/mois (cloud)
- **Project Plan 5** : $55/utilisateur/mois (cloud, fonctionnalités avancées)

### 4.4.4 Autres outils populaires

#### Trello (Atlassian)

**Principe** : Simplicité et visualisation Kanban

**Avantages** :
- ✅ Très simple à prendre en main
- ✅ Interface intuitive et visuelle
- ✅ Gratuit pour un usage basique
- ✅ Idéal pour petites équipes et projets simples

**Inconvénients** :
- ❌ Limité pour projets complexes
- ❌ Peu de reporting
- ❌ Pas de gestion de sprints Scrum

**Prix** : Free, Standard ($5/user/mois), Premium ($10/user/mois), Enterprise

#### Notion

**Principe** : All-in-one workspace (wiki + gestion de projets + base de données)

**Avantages** :
- ✅ Très flexible et personnalisable
- ✅ Documentation + gestion de projets intégrées
- ✅ Interface moderne et élégante
- ✅ Collaboration en temps réel

**Inconvénients** :
- ❌ Moins structuré pour la gestion de projets pure
- ❌ Nécessite configuration initiale
- ❌ Pas de reporting Agile natif

**Prix** : Free, Plus ($8/user/mois), Business ($15/user/mois), Enterprise

📊 **Exemple pratique : TechVision SA utilise Notion pour** :
- Documentation technique (wiki)
- Réunions et notes
- Roadmap produit
- Base de connaissances support

#### Monday.com

**Principe** : Plateforme visuelle et flexible pour tous types de projets

**Avantages** :
- ✅ Très visuel et personnalisable
- ✅ Nombreuses vues (Kanban, Gantt, Timeline, Calendrier)
- ✅ Automatisations puissantes
- ✅ Adapté Agile et Waterfall

**Inconvénients** :
- ❌ Coûteux à grande échelle
- ❌ Peut devenir complexe avec la personnalisation

**Prix** : Individual (Free), Basic ($9/user/mois), Standard ($12/user/mois), Pro ($19/user/mois)

#### Azure DevOps (Microsoft)

**Principe** : Suite complète DevOps (code, build, test, deploy, projet)

**Modules** :
- **Azure Boards** : Gestion de projets Agile (Scrum, Kanban)
- **Azure Repos** : Git repositories
- **Azure Pipelines** : CI/CD
- **Azure Test Plans** : Gestion des tests
- **Azure Artifacts** : Gestion des packages

**Avantages** :
- ✅ Suite complète et intégrée
- ✅ Excellent pour les équipes Microsoft
- ✅ CI/CD puissant
- ✅ Prix attractif

**Inconvénients** :
- ❌ Complexe à configurer
- ❌ Interface moins moderne que Jira

**Prix** : Free (5 utilisateurs), Basic ($6/user/mois), Basic + Test Plans ($52/user/mois)

### 4.4.5 Comment choisir son outil ?

#### Critères de sélection

🔧 **Outil** : Grille de sélection d'outil de gestion de projet

| Critère | Poids | Jira | MS Project | Trello | Monday | Azure DevOps |
|---------|-------|------|------------|--------|--------|--------------|
| **Méthodologie Agile** | ⭐⭐⭐ | 10 | 3 | 7 | 8 | 9 |
| **Waterfall / Gantt** | ⭐⭐ | 5 | 10 | 2 | 8 | 6 |
| **Facilité d'utilisation** | ⭐⭐⭐ | 6 | 4 | 10 | 8 | 6 |
| **Reporting** | ⭐⭐ | 9 | 10 | 3 | 7 | 8 |
| **Intégrations** | ⭐⭐⭐ | 10 | 7 | 7 | 8 | 9 (écosystème MS) |
| **Prix** | ⭐⭐ | 6 | 4 | 9 | 6 | 8 |
| **Collaboration** | ⭐⭐ | 8 | 5 | 8 | 9 | 8 |
| **Personnalisation** | ⭐⭐ | 9 | 6 | 5 | 9 | 8 |

**Échelle** : 1 (faible) à 10 (excellent)

#### Recommandations par contexte

**Équipe de développement Agile (5-20 personnes)** :
→ **Jira Software** ou **Azure DevOps**

**Petite équipe flexible (<10 personnes)** :
→ **Trello** ou **Asana** ou **Notion**

**Projet complexe traditionnel (construction, infrastructure)** :
→ **Microsoft Project** ou **Primavera**

**Organisation hybride (Agile + Waterfall)** :
→ **Monday.com** ou **Wrike** ou **Jira + Advanced Roadmaps**

**Startup / petite entreprise** :
→ **Notion** (all-in-one) ou **Trello** (simplicité)

**Grande entreprise Microsoft** :
→ **Azure DevOps** (intégration Microsoft 365)

📊 **Exemple pratique : Choix de TechVision SA (2024)**

**Contexte** :
- Équipe IT : 6 personnes
- Projets : Mix Agile (dev) et Kanban (support)
- Budget limité
- Besoin d'intégrations (GitLab, Slack)

**Outils évalués** :
1. Jira Software
2. Azure DevOps
3. Monday.com
4. Trello

**Décision** : **Jira Software** (Standard, 10 utilisateurs)

**Justification** :
- ✅ Excellent pour Agile (Scrum + Kanban)
- ✅ Intégrations avec GitLab et Slack
- ✅ Reporting avancé
- ✅ Compétences déjà présentes dans l'équipe (Lucas connaît Jira)
- ✅ Prix raisonnable (CHF 680/an)
- ❌ Courbe d'apprentissage (compensée par formation interne)

**Complément** : Notion pour la documentation et la base de connaissances (gratuit)

---

## 💡 Points clés à retenir

1. **Pas de méthodologie parfaite** : Adapter la méthode au contexte (projet, équipe, organisation)

2. **Waterfall / Cycle en V** : Pour projets à exigences stables, réglementés, nécessitant traçabilité complète

3. **Agile (Scrum, Kanban)** : Pour projets complexes et incertains, nécessitant flexibilité et feedback rapide

4. **Scrum** : Itérations fixes (Sprints), rôles définis, cérémonies structurées - idéal pour développement produit

5. **Kanban** : Flux continu, WIP limits, focus sur l'optimisation du flux - idéal pour opérations et maintenance

6. **Lean IT** : Éliminer les gaspillages, créer du flux, amélioration continue - philosophie complémentaire à Agile

7. **Approches hybrides** : Souvent nécessaires dans la réalité (Water-Scrum-Fall, Agile avec jalons, SAFe)

8. **Outils** : Jira (leader Agile), MS Project (Waterfall complexe), Trello (simplicité), Monday (hybride)

---

## 📝 Exercices d'application

### Exercice 1 : Choix de méthodologie

**Consigne** : Pour chacun des projets suivants, choisissez la méthodologie la plus adaptée et justifiez.

**Projets** :
1. Migration de 500 postes de travail vers Windows 11
2. Développement d'une nouvelle application mobile innovante
3. Mise en conformité RGPD du SI
4. Refonte du site web corporate
5. Construction d'un nouveau datacenter
6. Support et maintenance applicative quotidienne

**Pour chaque projet** :
- Méthodologie recommandée : Waterfall / Cycle en V / Scrum / Kanban / Hybride
- 3 raisons justifiant ce choix
- Principaux risques et adaptations nécessaires

### Exercice 2 : Sprint Scrum complet

**Contexte** : Vous êtes Scrum Master d'une équipe de 5 développeurs travaillant sur une application web. Sprint de 2 semaines.

**Consigne** : Simulez un Sprint complet :

1. **Product Backlog** : Créez 10 User Stories (format "En tant que... je veux... afin de...")
2. **Priorisation** : Utilisez MoSCoW pour prioriser
3. **Estimation** : Estimez en Story Points (échelle Fibonacci)
4. **Sprint Planning** : Sélectionnez les Stories pour le Sprint (capacité équipe : 25 SP)
5. **Sprint Backlog** : Décomposez les Stories en tâches techniques
6. **Daily Scrum** : Simulez un Daily (jour 5) avec 3 membres de l'équipe
7. **Sprint Review** : Rédigez le compte-rendu de la Review
8. **Sprint Retrospective** : Identifiez 3 points positifs, 3 points à améliorer, 3 actions

### Exercice 3 : Value Stream Mapping

**Consigne** : Réalisez une Value Stream Map d'un processus IT de votre entreprise.

**Suggestions de processus** :
- Processus de déploiement d'une application
- Processus de traitement d'un ticket support
- Processus de création d'un nouveau compte utilisateur
- Processus d'achat d'un nouveau logiciel

**Livrables** :
1. **Cartographie actuelle (As-Is)** :
   - Étapes du processus
   - Temps de chaque étape (value-added vs waste)
   - Lead Time total
   - % de valeur ajoutée

2. **Identification des gaspillages** :
   - Listez les 7 types de gaspillages identifiés
   - Quantifiez l'impact

3. **Cartographie cible (To-Be)** :
   - Processus optimisé
   - Temps réduit
   - Lead Time cible

4. **Plan d'action** :
   - 5 actions d'amélioration prioritaires
   - Estimation de l'effort et des gains

### Exercice 4 : Sélection d'outil de gestion de projet

**Contexte** : Votre entreprise (80 personnes, 12 personnes IT) veut équiper l'équipe IT d'un outil de gestion de projet. Actuellement, utilisation d'Excel et emails.

**Besoins** :
- Gestion de 3 projets Agile simultanés
- Support IT (30 tickets/semaine)
- 2-3 petits projets infrastructure par an
- Budget : maximum CHF 5'000/an
- Intégrations souhaitées : Teams, GitLab

**Consigne** :
1. Évaluez 4 outils (Jira, Azure DevOps, Monday, Trello)
2. Utilisez une grille de critères pondérés (min. 8 critères)
3. Calculez le score de chaque outil
4. Recommandez un outil avec argumentaire complet
5. Proposez un plan de déploiement (formation, configuration, pilote, généralisation)

---

## 📖 Pour aller plus loin

### Lectures recommandées

- **"Scrum Guide"** - Ken Schwaber et Jeff Sutherland (gratuit en ligne)
- **"Kanban: Successful Evolutionary Change for Your Technology Business"** - David J. Anderson
- **"The Lean Startup"** - Eric Ries
- **"User Stories Applied"** - Mike Cohn
- **"Agile Estimating and Planning"** - Mike Cohn

### Certifications

- **Scrum.org** : Professional Scrum Master (PSM I, II, III)
- **Scrum Alliance** : Certified ScrumMaster (CSM)
- **Kanban University** : Team Kanban Practitioner (TKP)
- **SAFe** : SAFe Agilist (SA), SAFe Scrum Master (SSM)
- **PMI** : PMI-ACP (PMI Agile Certified Practitioner)

### Ressources en ligne

- **Scrum.org** : Guide Scrum officiel et ressources
- **Atlassian Agile Coach** : Guides et bonnes pratiques
- **Mountain Goat Software** (Mike Cohn) : Blog et ressources Agile
- **Kanban University** : Ressources Kanban
- **Scaled Agile Framework (SAFe)** : Documentation complète

---

**Prochain chapitre** : [Chapitre 5 — Planification et organisation des projets](./chapitre_05.md)

**Chapitre précédent** : [Chapitre 3 — Gouvernance IT](../partie_1_fondements/chapitre_03.md)

**Retour à la table des matières** : [README](../README.md)

