# Chapitre 5 : Planification et organisation des projets

## 🎯 Objectifs d'apprentissage

À l'issue de ce chapitre, vous serez capable de :
- Rédiger un cahier des charges et analyser les besoins
- Créer une Work Breakdown Structure (WBS) et un planning détaillé
- Estimer les charges et allouer les ressources efficacement
- Assurer le suivi, le reporting et la communication du projet

---

## 5.1 Cahier des charges et analyse des besoins

### 5.1.1 L'analyse des besoins : fondement du projet

#### Pourquoi l'analyse des besoins est critique ?

L'analyse des besoins est la phase la plus importante d'un projet. Une erreur ou un oubli à ce stade coûte exponentiellement plus cher à corriger plus tard.

**Coût de correction des erreurs** :
- Analyse des besoins : 1x
- Conception : 5x
- Développement : 10x
- Tests : 20x
- Production : 100x à 1000x

💡 **Point clé** : "Weeks of coding can save you hours of planning" (humour de développeur) - Investir du temps dans l'analyse sauve énormément de temps ensuite !

#### Distinguer besoin, exigence et solution

| Terme | Définition | Exemple |
|-------|------------|---------|
| **Besoin** | Problème ou opportunité à adresser (QUOI et POURQUOI) | "Nous perdons des ventes car nous ne suivons pas bien nos prospects" |
| **Exigence** | Spécification concrète et mesurable (QUOI précisément) | "Le système doit permettre d'enregistrer et de suivre l'état de chaque prospect" |
| **Solution** | Moyen technique de répondre à l'exigence (COMMENT) | "CRM Salesforce avec pipeline configuré" |

⚠️ **Attention** : Ne pas confondre besoin et solution ! Les utilisateurs expriment souvent des solutions ("Je veux Excel") alors qu'il faut comprendre le besoin réel ("Je veux analyser mes données facilement").

### 5.1.2 Techniques de recueil des besoins

#### A. Entretiens individuels

**Principe** : Discussions en face-à-face avec les parties prenantes.

**Quand l'utiliser** :
- Recueil initial des besoins
- Sujets sensibles ou confidentiels
- Compréhension approfondie d'un rôle spécifique

**Bonnes pratiques** :
- ✅ Préparer un guide d'entretien (questions ouvertes)
- ✅ Écouter activement (80% écoute, 20% parole)
- ✅ Reformuler pour valider la compréhension
- ✅ Enregistrer (avec accord) ou prendre des notes détaillées
- ✅ Synthétiser et faire valider

**Questions types** :
- "Pouvez-vous me décrire une journée typique dans votre rôle ?"
- "Quels sont les principaux défis que vous rencontrez ?"
- "Si vous aviez une baguette magique, que changeriez-vous ?"
- "Quels outils utilisez-vous actuellement et qu'en pensez-vous ?"

📊 **Exemple pratique : Entretien pour le projet CRM chez TechVision SA**

**Interviewé** : Marc, Commercial senior

**Extrait** :
- **Q**: "Comment gérez-vous vos prospects actuellement ?"
- **R**: "J'ai un fichier Excel avec mes contacts, mais c'est le bazar. Parfois j'oublie de relancer, et je ne sais pas toujours où en est chaque prospect."
- **Q**: "Qu'est-ce qui serait idéal pour vous ?"
- **R**: "Voir d'un coup d'œil tous mes prospects, savoir quand les relancer, et avoir l'historique des échanges."

**Besoins identifiés** :
- Vue consolidée des prospects
- Rappels automatiques
- Historique des interactions

#### B. Ateliers collaboratifs (Workshops)

**Principe** : Réunir plusieurs parties prenantes pour co-construire les besoins.

**Quand l'utiliser** :
- Alignement entre différents métiers
- Processus transversaux
- Priorisation collective
- Design collaboratif

**Formats d'ateliers** :
- **Brainstorming** : Génération d'idées sans jugement
- **Design Thinking** : Empathie, idéation, prototypage
- **Event Storming** : Modélisation des processus métier
- **User Story Mapping** : Construction de la roadmap utilisateur

**Bonnes pratiques** :
- ✅ Limiter à 8-12 participants
- ✅ Définir un objectif clair
- ✅ Préparer le matériel (post-its, paperboard, templates)
- ✅ Animer avec énergie et gérer le temps
- ✅ Documenter visuellement (photos, schémas)
- ✅ Synthétiser et partager rapidement après

🔧 **Outil** : Déroulé d'un atelier User Story Mapping (3h)

**Objectif** : Construire la roadmap utilisateur du CRM

**Participants** : 3 commerciaux, 1 manager commercial, 1 PO, 1 dev, 1 facilitateur

**Agenda** :
1. **Introduction** (15 min) : Contexte, objectifs, règles
2. **Big Picture** (30 min) : Cartographier le parcours utilisateur à haut niveau
3. **Détailler les activités** (45 min) : Détailler chaque étape avec des User Stories
4. **Prioriser** (45 min) : Organiser en releases/sprints selon la valeur
5. **Identifier les risques** (20 min) : Points d'attention, dépendances
6. **Synthèse et next steps** (25 min) : Actions, responsabilités

**Résultat** : 42 User Stories organisées en 4 releases sur 6 mois

#### C. Observation sur le terrain

**Principe** : Observer les utilisateurs dans leur environnement réel.

**Quand l'utiliser** :
- Processus complexes ou mal documentés
- Écart entre le déclaratif et la réalité
- Identification des "workarounds"
- Ergonomie et UX

**Techniques** :
- **Shadowing** : Suivre un utilisateur pendant une journée
- **Contextual Inquiry** : Observer + questionner en situation
- **Time & Motion Study** : Mesurer les temps de chaque activité

**Bonnes pratiques** :
- ✅ Annoncer et expliquer l'objectif (pas de contrôle, mais compréhension)
- ✅ Être discret et ne pas perturber
- ✅ Noter les détails : gestes, workarounds, frustrations, temps
- ✅ Poser des questions pour comprendre le "pourquoi"

📊 **Exemple pratique : Observation d'un commercial chez TechVision SA**

**Observation** : Suivre Marc pendant 1/2 journée

**Constats** :
- Utilise 5 outils différents : Excel prospects, Outlook, WhatsApp, ERP, site web
- Passe 20 minutes le matin à "synchroniser" manuellement ses données
- Oublie de mettre à jour Excel après un appel → perte d'information
- Workaround : copie-colle d'emails dans Excel pour garder une trace

**Besoins identifiés** :
- **Intégration email** : Synchronisation automatique Outlook ↔ CRM
- **Mobile first** : Besoin de saisir depuis le smartphone (déplacements)
- **Simplification** : Réduire le nombre d'outils utilisés

#### D. Analyse de l'existant (As-Is)

**Principe** : Documenter les processus et systèmes actuels avant de concevoir le futur.

**Quand l'utiliser** :
- Projets de remplacement ou de refonte
- Migrations de systèmes
- Optimisation de processus

**Livrables** :
- Cartographie des processus actuels (BPMN, flowchart)
- Inventaire des applications et données
- Identification des problèmes et inefficacités
- Mesures de performance actuelles (baseline)

**Bonnes pratiques** :
- ✅ Ne pas passer trop de temps sur l'as-is (focus sur le to-be)
- ✅ Identifier ce qui fonctionne bien (à conserver)
- ✅ Quantifier les problèmes (coûts, temps perdus)
- ✅ Impliquer les utilisateurs (ils connaissent les workarounds)

#### E. Benchmarking et analyse de la concurrence

**Principe** : Étudier ce qui se fait ailleurs (concurrents, secteur, best practices).

**Sources** :
- Démonstrations d'éditeurs de logiciels
- Conférences et salons professionnels
- Études de cas publiées
- Visites chez des pairs (si possible)
- Rapports d'analystes (Gartner, Forrester)

💡 **Point clé** : Ne pas copier aveuglément, mais s'inspirer et adapter à son contexte.

### 5.1.3 Le cahier des charges

#### Définition et objectifs

Le **cahier des charges** (CDC) est le document de référence qui définit ce que le projet doit livrer.

**Objectifs** :
- Formaliser les besoins et exigences
- Servir de base contractuelle (fournisseurs, prestataires)
- Permettre l'estimation (charges, coûts, délais)
- Guider la conception et le développement
- Définir les critères d'acceptation

#### Types de cahiers des charges

| Type | Contenu | Destinataire | Usage |
|------|---------|--------------|-------|
| **CDC fonctionnel (CDCF)** | Besoins métier, processus, fonctionnalités (QUOI) | Maîtrise d'ouvrage, utilisateurs | Expression du besoin |
| **CDC technique (CDCT)** | Spécifications techniques, architecture (COMMENT) | Maîtrise d'œuvre, développeurs | Réalisation technique |
| **CDC RFP** (Request For Proposal) | Besoins + critères de sélection fournisseur | Fournisseurs potentiels | Appel d'offres |

#### Structure type d'un cahier des charges fonctionnel

🔧 **Outil** : Template de cahier des charges fonctionnel

**1. Contexte et objectifs** (5-10%)
- Présentation de l'entreprise et du projet
- Problématique et enjeux
- Objectifs du projet (SMART)
- Périmètre (inclus / hors périmètre)

**2. Description de l'existant** (10-15%)
- Situation actuelle (as-is)
- Processus et outils existants
- Problèmes et limites
- Volumétrie et données

**3. Besoins fonctionnels** (40-50%)
- Acteurs et rôles
- Processus cibles (to-be)
- Fonctionnalités détaillées par domaine
- User Stories ou cas d'usage
- Écrans et workflows
- Règles de gestion

**4. Besoins non-fonctionnels** (15-20%)
- Performance (temps de réponse, volumétrie)
- Sécurité (authentification, habilitations, confidentialité)
- Disponibilité et continuité de service
- Ergonomie et accessibilité
- Intégrations avec les SI existants
- Compatibilité (navigateurs, OS, devices)

**5. Contraintes** (5-10%)
- Contraintes techniques (infrastructure, standards)
- Contraintes réglementaires et de conformité
- Contraintes organisationnelles
- Contraintes budgétaires et de planning

**6. Critères d'acceptation et recette** (5-10%)
- Définition du "Done"
- Scénarios de tests
- Procédure de recette
- Critères de validation

**7. Annexes** (5-10%)
- Glossaire
- Maquettes et wireframes
- Schémas de processus
- Matrice de traçabilité exigences

📊 **Exemple pratique : Extrait du CDC CRM TechVision SA**

**3.2 Gestion des opportunités commerciales**

**3.2.1 Créer une opportunité**

**Acteurs** : Commercial

**Description** : Le commercial doit pouvoir créer une nouvelle opportunité de vente à partir d'un prospect existant.

**Informations requises** :
- Nom de l'opportunité (obligatoire)
- Prospect associé (obligatoire, sélection depuis la base)
- Montant estimé (obligatoire, CHF)
- Probabilité de succès (obligatoire, %)
- Date de clôture prévue (obligatoire)
- Produits/services concernés (optionnel, multi-sélection)
- Notes / Contexte (optionnel, texte libre)

**Règles de gestion** :
- RG-OPP-01 : Le montant doit être > 0
- RG-OPP-02 : La probabilité doit être entre 0 et 100%
- RG-OPP-03 : La date de clôture doit être dans le futur
- RG-OPP-04 : Une opportunité est automatiquement créée avec le statut "Qualification"

**Comportement système** :
- Affichage d'un formulaire de saisie
- Validation des champs obligatoires à la sauvegarde
- Message de confirmation après création
- Redirection vers la fiche opportunité créée
- Envoi d'une notification au manager commercial

**Critères d'acceptation** :
- ✅ Je peux créer une opportunité en moins de 2 minutes
- ✅ Le système valide les données saisies
- ✅ L'opportunité apparaît dans mon pipeline immédiatement
- ✅ Mon manager reçoit une notification

#### Rédiger de bonnes exigences

Une bonne exigence est **SMART** :
- **Spécifique** : Claire et non ambiguë
- **Mesurable** : Vérifiable par un test
- **Atteignable** : Techniquement réalisable
- **Relevant** : Utile et nécessaire
- **Testable** : Peut être validée

**Exemples** :

❌ **Mauvaise exigence** : "Le système doit être rapide"
✅ **Bonne exigence** : "Le temps de réponse de l'écran de recherche doit être inférieur à 2 secondes pour 95% des requêtes"

❌ **Mauvaise exigence** : "L'application doit être conviviale"
✅ **Bonne exigence** : "Un utilisateur novice doit pouvoir créer une opportunité sans aide en moins de 5 minutes après une formation de 30 minutes"

#### Gestion des changements d'exigences

Les exigences évoluent pendant le projet. Il faut un processus de gestion des changements.

🔧 **Outil** : Fiche de demande de changement

| Champ | Description |
|-------|-------------|
| **ID** | Numéro unique (ex: CHG-012) |
| **Date** | Date de la demande |
| **Demandeur** | Nom et rôle |
| **Type** | Nouvelle fonctionnalité / Modification / Suppression |
| **Priorité** | Critique / Élevée / Moyenne / Basse |
| **Description** | Description détaillée du changement |
| **Justification** | Pourquoi ce changement est nécessaire |
| **Impact** | Estimation de l'impact (charge, coût, délai, risques) |
| **Décision** | Accepté / Refusé / Différé |
| **Date décision** | Date de la décision |
| **Commentaires** | Justification de la décision |

**Processus de décision** :
1. Demande soumise par une partie prenante
2. Analyse d'impact par l'équipe projet
3. Présentation au comité de pilotage
4. Décision (Accept / Reject / Defer)
5. Si accepté : mise à jour du CDC, du planning et du budget
6. Communication à toutes les parties prenantes

💡 **Point clé** : Ne pas accepter tous les changements ! Évaluer systématiquement l'impact et prioriser.

---

## 5.2 Work Breakdown Structure (WBS) et planning

### 5.2.1 La Work Breakdown Structure (WBS)

#### Définition

La **WBS** (Structure de Décomposition du Travail ou Organigramme des Tâches) est une décomposition hiérarchique du projet en livrables et activités.

**Principe** : Diviser pour mieux régner (divide and conquer)

**Objectif** : Décomposer le projet jusqu'à obtenir des tâches :
- Estimables (effort, coût, durée)
- Assignables (à une personne ou équipe)
- Gérables (suivi d'avancement possible)

#### Structure hiérarchique

```
PROJET
├── PHASE 1 / LIVRABLE MAJEUR 1
│   ├── Sous-livrable 1.1
│   │   ├── Tâche 1.1.1
│   │   ├── Tâche 1.1.2
│   │   └── Tâche 1.1.3
│   └── Sous-livrable 1.2
│       ├── Tâche 1.2.1
│       └── Tâche 1.2.2
├── PHASE 2 / LIVRABLE MAJEUR 2
│   └── ...
└── PHASE 3 / LIVRABLE MAJEUR 3
    └── ...
```

**Niveaux typiques** :
- **Niveau 0** : Projet
- **Niveau 1** : Phases ou livrables majeurs
- **Niveau 2** : Livrables intermédiaires
- **Niveau 3** : Lots de travail
- **Niveau 4** : Tâches élémentaires (work packages)

💡 **Point clé** : S'arrêter à un niveau de détail cohérent avec la phase du projet. Au démarrage, rester haut niveau. Détailler progressivement.

#### Approches de décomposition

**Par phase (chronologique)** :
```
Projet CRM
├── 1. Cadrage
├── 2. Analyse
├── 3. Conception
├── 4. Développement
├── 5. Tests
└── 6. Déploiement
```

**Par livrable (orienté produit)** :
```
Projet CRM
├── 1. Module Gestion des prospects
├── 2. Module Gestion des opportunités
├── 3. Module Reporting
├── 4. Module Administration
└── 5. Intégrations
```

**Hybride** (recommandé) :
```
Projet CRM
├── 1. Cadrage et analyse
├── 2. Module Gestion des prospects
│   ├── 2.1 Conception
│   ├── 2.2 Développement
│   ├── 2.3 Tests
│   └── 2.4 Documentation
├── 3. Module Gestion des opportunités
│   ├── 3.1 Conception
│   ├── ...
└── 4. Déploiement global
```

📊 **Exemple pratique : WBS du projet CRM TechVision SA (extrait)**

```
PROJET CRM SALESFORCE
│
├── 1. CADRAGE ET PRÉPARATION
│   ├── 1.1 Cadrage projet
│   │   ├── 1.1.1 Définir objectifs et périmètre
│   │   ├── 1.1.2 Identifier parties prenantes
│   │   └── 1.1.3 Rédiger note de cadrage
│   ├── 1.2 Sélection solution
│   │   ├── 1.2.1 Analyse comparative (RFI)
│   │   ├── 1.2.2 Démonstrations éditeurs
│   │   ├── 1.2.3 Décision et contractualisation
│   │   └── 1.2.4 Commande licences Salesforce
│   └── 1.3 Préparation projet
│       ├── 1.3.1 Constituer équipe projet
│       ├── 1.3.2 Kickoff meeting
│       └── 1.3.3 Environnements Salesforce (dev, test, prod)
│
├── 2. ANALYSE ET CONCEPTION
│   ├── 2.1 Recueil des besoins
│   │   ├── 2.1.1 Entretiens commerciaux
│   │   ├── 2.1.2 Atelier User Story Mapping
│   │   ├── 2.1.3 Rédaction User Stories
│   │   └── 2.1.4 Validation Product Backlog
│   ├── 2.2 Conception fonctionnelle
│   │   ├── 2.2.1 Processus cibles (to-be)
│   │   ├── 2.2.2 Maquettes écrans
│   │   ├── 2.2.3 Spécifications détaillées
│   │   └── 2.2.4 Validation conception
│   └── 2.3 Conception technique
│       ├── 2.3.1 Modèle de données Salesforce
│       ├── 2.3.2 Architecture d'intégration
│       └── 2.3.3 Plan de migration des données
│
├── 3. DÉVELOPPEMENT (SPRINTS)
│   ├── 3.1 Sprint 1 - Prospects
│   │   ├── 3.1.1 Configuration objets Salesforce
│   │   ├── 3.1.2 Écrans et layouts
│   │   ├── 3.1.3 Workflows et validations
│   │   ├── 3.1.4 Tests fonctionnels
│   │   └── 3.1.5 Sprint Review
│   ├── 3.2 Sprint 2 - Opportunités
│   ├── 3.3 Sprint 3 - Reporting
│   └── ...
│
├── 4. MIGRATION ET INTÉGRATIONS
│   ├── 4.1 Migration données
│   │   ├── 4.1.1 Extraction données existantes
│   │   ├── 4.1.2 Nettoyage et transformation
│   │   ├── 4.1.3 Import dans Salesforce
│   │   └── 4.1.4 Contrôles qualité
│   └── 4.2 Intégrations
│       ├── 4.2.1 Intégration Outlook (emails)
│       └── 4.2.2 Intégration ERP (clients)
│
├── 5. RECETTE ET FORMATION
│   ├── 5.1 Recette utilisateurs (UAT)
│   ├── 5.2 Corrections anomalies
│   ├── 5.3 Formation utilisateurs
│   └── 5.4 Documentation utilisateur
│
├── 6. MISE EN PRODUCTION
│   ├── 6.1 Préparation mise en production
│   ├── 6.2 Déploiement en production
│   ├── 6.3 Support intensif (2 semaines)
│   └── 6.4 Clôture projet
│
└── 7. GESTION DE PROJET (transverse)
    ├── 7.1 Pilotage et suivi
    ├── 7.2 Gestion des risques
    ├── 7.3 Communication
    └── 7.4 Reporting
```

**Total** : 87 tâches identifiées (ici simplifié)

#### Principes de construction de la WBS

✅ **Do's** :
- **Règle des 100%** : La WBS doit couvrir 100% du travail du projet (rien de plus, rien de moins)
- **Orientation livrable** : Focus sur les résultats (livrables) plutôt que les activités
- **Décomposition logique** : Chaque élément parent est la somme de ses enfants
- **Granularité adaptée** : Tâches de 8h à 80h (1 à 10 jours) idéalement
- **Mutually Exclusive** : Pas de chevauchement entre tâches
- **Collectively Exhaustive** : Tout le travail est couvert

❌ **Don'ts** :
- Tâches trop grosses (> 2 semaines) : risque de mauvaise estimation
- Tâches trop petites (< 1/2 journée) : surcharge de gestion
- Mélanger livrables et activités sans logique
- Oublier des tâches transverses (gestion de projet, communication)

### 5.2.2 Planification et diagramme de Gantt

#### Le diagramme de Gantt

Le **diagramme de Gantt** (Henry Gantt, 1910) est une représentation graphique du planning sous forme de barres horizontales.

**Éléments** :
- **Tâches** : Barres horizontales (longueur = durée)
- **Jalons** : Événements clés (losanges)
- **Dépendances** : Liens entre tâches (flèches)
- **Chemin critique** : Séquence de tâches qui détermine la durée du projet
- **Ressources** : Personnes assignées à chaque tâche

```
Tâches             Jan  |  Fév  |  Mar  |  Avr  |  Mai  |
────────────────────────────────────────────────────────
1. Cadrage         ████
   Jalon: CDC validé    ◆
2. Analyse              ████████
3. Conception                    ██████
   Jalon: Conception validée           ◆
4. Développement                       ████████████████
5. Tests                                        ████████
6. Déploiement                                         ████
   Jalon: Mise en prod                                    ◆
────────────────────────────────────────────────────────
Chemin critique    ████─████─██████─█████████████████─████
```

#### Types de dépendances entre tâches

| Type | Code | Description | Exemple |
|------|------|-------------|---------|
| **Fin à Début** | FD (FS) | La tâche B démarre quand A finit (le plus courant) | Conception → Développement |
| **Début à Début** | DD (SS) | B démarre quand A démarre | Documentation // Développement |
| **Fin à Fin** | FF | B finit quand A finit | Tests // Corrections |
| **Début à Fin** | DF (SF) | B finit quand A démarre (rare) | Ancien système s'arrête quand nouveau démarre |

**Délais (lag / lead)** :
- **Lag** (délai positif) : Attente après la tâche A avant de démarrer B
  - Exemple : Conception → *+5 jours* → Développement (temps de validation)
- **Lead** (délai négatif) : Chevauchement, B démarre avant la fin de A
  - Exemple : Développement → *-3 jours* → Tests (commencer les tests avant la fin du dev)

#### Chemin critique et marges

**Chemin critique** : Plus long chemin de tâches sans marge. Toute durée sur ce chemin prolonge le projet.

**Marge totale** (Total Float) : Délai dont on peut retarder une tâche sans impacter la date de fin du projet.

**Marge libre** (Free Float) : Délai dont on peut retarder une tâche sans impacter les tâches suivantes.

💡 **Point clé** : Les tâches du chemin critique ont une marge totale de 0. Ce sont celles à surveiller en priorité !

📊 **Exemple pratique : Calcul du chemin critique**

```
      A (5j)
     /      \
DÉBUT         → FIN
     \      /
      B (3j) → C (4j)

Chemin 1: A = 5 jours
Chemin 2: B → C = 3 + 4 = 7 jours

Chemin critique: B → C (7 jours)
Marge totale de A: 7 - 5 = 2 jours
```

#### Outils de planification

**Microsoft Project** :
- Le plus puissant pour Gantt et gestion des ressources
- Courbe d'apprentissage importante
- Adapté aux grands projets complexes

**GanttProject** :
- Open source et gratuit
- Fonctionnalités de base suffisantes
- Interface simple

**Smartsheet** :
- Cloud, collaboratif
- Interface type Excel
- Intégrations nombreuses

**monday.com, Wrike, Asana** :
- Vues Gantt intégrées
- Orientés collaboration
- Moins puissants que MS Project pour la planification complexe

**Outils Agile (Jira, Azure DevOps)** :
- Roadmaps et timelines
- Moins de gestion des dépendances
- Adapté aux projets Agile

### 5.2.3 Estimation et techniques de planification

#### Techniques d'estimation traditionnelles

**Estimation par analogie** :
- Comparer avec des projets similaires passés
- Simple et rapide
- Nécessite historique de projets

**Estimation paramétrique** :
- Utiliser des ratios (ex: X jours par écran, Y heures par point de fonction)
- Nécessite calibrage sur des projets passés
- Plus précis si les paramètres sont bien choisis

**Estimation bottom-up** :
- Estimer chaque tâche de la WBS puis agréger
- Plus précis mais plus long
- Impliquer les personnes qui feront le travail

**Estimation three-point (PERT)** :
- Estimer 3 valeurs : Optimiste (O), Pessimiste (P), Most Likely (M)
- Calcul : Estimation = (O + 4M + P) / 6
- Donne une estimation probabiliste

📊 **Exemple pratique : Estimation PERT**

**Tâche** : Développer l'écran de création d'opportunité

- **Optimiste** : 3 jours (tout se passe parfaitement)
- **Most Likely** : 5 jours (estimation réaliste)
- **Pessimiste** : 10 jours (problèmes, complexité imprévue)

**Calcul** : (3 + 4×5 + 10) / 6 = 33 / 6 = 5,5 jours

**Écart-type** : (P - O) / 6 = (10 - 3) / 6 = 1,17 jours

**Résultat** : 5,5 jours ± 1,17 (avec 68% de confiance)

#### Techniques d'estimation Agile

**Story Points** :
- Unité relative (pas des heures) mesurant la complexité
- Échelle de Fibonacci : 1, 2, 3, 5, 8, 13, 21, 40, 100
- Focus sur la complexité, l'effort et l'incertitude

**Planning Poker** :
- Technique d'estimation collaborative
- Chaque membre de l'équipe estime simultanément (cartes)
- Discussion si écarts importants
- Consensus sur l'estimation finale

🔧 **Outil** : Déroulé d'une session Planning Poker (2-3h pour 20 User Stories)

1. **Présentation de la User Story** par le Product Owner (2-3 min)
2. **Questions de clarification** de l'équipe (2-3 min)
3. **Estimation individuelle** : Chacun choisit une carte en secret
4. **Révélation simultanée** : Tout le monde montre sa carte
5. **Discussion** si écarts (ex: un 3 et un 13)
   - Personne avec la plus haute valeur explique pourquoi
   - Personne avec la plus basse valeur explique pourquoi
6. **Ré-estimation** jusqu'à consensus (généralement 2 tours suffisent)
7. **Passage à la User Story suivante**

**T-Shirt Sizing** :
- Estimation très rapide en tailles : XS, S, M, L, XL
- Utile en phase initiale de roadmap
- Convertir ensuite en Story Points si besoin

**Vélocité** :
- Nombre de Story Points livrés par Sprint
- Se stabilise après 3-4 Sprints
- Permet de prévoir la capacité future

💡 **Point clé** : En Agile, on n'estime pas en heures mais en complexité relative. La vélocité convertit automatiquement en temps réel.

#### Principes d'estimation

✅ **Bonnes pratiques** :
- **Impliquer ceux qui feront le travail** : Ils connaissent mieux que quiconque
- **Estimer collectivement** : Plusieurs cerveaux valent mieux qu'un
- **Utiliser l'historique** : Apprendre des projets passés
- **Inclure toutes les activités** : Tests, documentation, réunions, imprévus
- **Réestimer régulièrement** : Affiner au fur et à mesure
- **Ajouter des marges** : 10-20% pour les imprévus

❌ **Erreurs courantes** :
- Estimation sous pression (biais optimiste)
- Oublier les activités non-dev (tests, doc, réunions)
- Ne pas tenir compte de la dette technique
- Estimer en heures idéales (sans interruptions)
- Confondre estimation et engagement

⚠️ **Loi de Hofstadter** : "Il faut toujours plus de temps que prévu, même en tenant compte de la Loi de Hofstadter"

---

## 5.3 Estimation des charges et allocation des ressources

### 5.3.1 De l'estimation à la charge

#### Charge vs Durée

**Charge** (Effort) : Quantité de travail nécessaire (en jours-homme, heures-homme)

**Durée** (Duration) : Temps calendaire écoulé (en jours, semaines)

**Relation** : Durée = Charge / Nombre de ressources / Productivité

📊 **Exemple** :
- **Charge** : 20 jours-homme
- **Ressources** : 2 développeurs à 80% sur le projet
- **Calcul** : Durée = 20 / (2 × 0,8) = 12,5 jours calendaires (≈ 2,5 semaines)

💡 **Point clé** : "9 femmes ne font pas un bébé en 1 mois" - Toutes les tâches ne sont pas parallélisables !

#### Loi de Brooks

> "Adding manpower to a late software project makes it later"
> (Ajouter des ressources à un projet en retard le retarde davantage)

**Raisons** :
- Temps de formation des nouveaux arrivants
- Coût de coordination (communication n²)
- Perturbation de l'équipe existante

⚠️ **Attention** : Résister à la tentation d'ajouter des ressources pour rattraper un retard !

### 5.3.2 Allocation des ressources

#### Matrice RACI

La **matrice RACI** clarifie les rôles et responsabilités.

| | R | A | C | I |
|-|---|---|---|---|
| **Responsible** | **R**éalise la tâche | | | |
| **Accountable** | **A**pprouve, décide (un seul A par tâche !) | | | |
| **Consulted** | **C**onsulté, donne son avis | | | |
| **Informed** | **I**nformé des résultats | | | |

📊 **Exemple pratique : RACI du projet CRM TechVision SA**

| Activité | CEO | Dir. Com | IT Manager | Dev | Commerciaux | Consultant |
|----------|-----|----------|------------|-----|-------------|------------|
| **Validation budget** | A | C | R | I | I | - |
| **Définition besoins** | I | A | C | I | R/C | C |
| **Choix solution** | A | C | R | C | C | C |
| **Développement** | I | I | A | R | C | R |
| **Recette fonctionnelle** | I | A | C | C | R | C |
| **Formation utilisateurs** | I | C | A | C | R | R |
| **Mise en production** | I | I | A | R | I | C |

💡 **Point clé** : Une seule personne Accountable (A) par activité. C'est elle qui décide en dernier ressort.

#### Planification des ressources

**Diagramme de charge** (Resource Histogram) :
```
Charge (%)
│
150├─                     ╔══╗     ← Surcharge !
100├─     ╔══╗  ╔══╗     ║  ║
   ├─     ║  ║  ║  ║  ╔══╩══╩══╗
50 ├─  ╔══╩══╩══╩══╩══╩═════════╗
   └──────────────────────────────> Temps
      Jan  Fév  Mar  Avr  Mai
      
      Marc (Admin Sys)
```

**Lissage (Resource Leveling)** :
- Déplacer les tâches non-critiques pour éviter les surcharges
- Peut allonger le projet
- Préserve les ressources

**Nivellement (Resource Smoothing)** :
- Optimiser l'utilisation sans allonger le projet
- Moins efficace que le lissage
- Respecte la date de fin

### 5.3.3 Gestion d'équipe projet

#### Composition de l'équipe

**Rôles typiques** :
- **Chef de projet / Project Manager** : Pilotage global
- **Product Owner** (Agile) : Représente les utilisateurs, définit le produit
- **Scrum Master** (Agile) : Facilitation, suppression des obstacles
- **Architecte technique** : Conception de l'architecture
- **Développeurs** : Réalisation technique
- **Testeurs / QA** : Tests et validation qualité
- **Expert métier / Business Analyst** : Analyse des besoins métier
- **UX/UI Designer** : Conception de l'expérience utilisateur

**Taille d'équipe idéale** :
- **Petite équipe** (3-7 personnes) : Communication fluide, agilité
- **Équipe moyenne** (8-15) : Équilibre entre compétences et coordination
- **Grande équipe** (>15) : Nécessite subdivision en sous-équipes

💡 **Point clé** : "Two-pizza team" (Amazon) - Une équipe qui peut être nourrie avec 2 pizzas (6-8 personnes max).

#### Équipes internes vs externes

**Équipe interne** :
- ✅ Connaissance de l'entreprise et du contexte
- ✅ Disponibilité et engagement long terme
- ✅ Transfert de compétences
- ❌ Peut manquer d'expertise spécifique
- ❌ Capacité limitée

**Consultants / Prestataires externes** :
- ✅ Expertise pointue (spécialistes)
- ✅ Flexibilité (montée en charge rapide)
- ✅ Expérience de projets similaires
- ❌ Coût élevé
- ❌ Risque de dépendance
- ❌ Moins d'engagement sur le long terme

**Modèle hybride** (recommandé) :
- Cœur d'équipe interne (1-3 personnes)
- Renfort externe ponctuel (spécialistes, pics de charge)
- Transfert de compétences organisé

📊 **Exemple pratique : Équipe projet CRM TechVision SA**

| Personne | Rôle | Interne/Externe | Allocation | Durée |
|----------|------|-----------------|------------|-------|
| Pascal Renaud | Product Owner | Interne | 20% | 6 mois |
| Sophie Martinet | Scrum Master & IT Manager | Interne | 30% | 6 mois |
| Lucas Bernard | Développeur | Interne | 80% | 6 mois |
| Sarah Müller | Développeuse | Interne | 60% | 6 mois |
| Jean-Marc (consultant) | Expert Salesforce | Externe | 100% | 4 mois |
| Marie (consultante) | Formation & Change | Externe | 50% | 2 mois |

**Coût total** :
- **Internes** : Temps projet valorisé (pas de coût cash additionnel)
- **Externes** : CHF 95'000 (Jean-Marc: 4 mois × CHF 1'200/j × 20j = CHF 96K, Marie: réduit à 2 mois)

---

## 5.4 Suivi, reporting et communication

### 5.4.1 Suivi d'avancement

#### Indicateurs de suivi

**Avancement des tâches** :
- % d'avancement de chaque tâche
- Tâches terminées / Total tâches
- Jalons atteints / Jalons prévus

**Consommation budgétaire** :
- Dépensé / Budget total
- Reste à dépenser
- Écart budget (Budget - Réel)

**Respect du planning** :
- Écart planning (Prévu - Réel)
- Tâches en retard
- Date de fin projetée vs prévue

**Qualité** :
- Nombre de bugs / anomalies
- Taux de couverture des tests
- Dette technique

📊 **Exemple pratique : Tableau de bord projet CRM (fin Sprint 3)**

| Indicateur | Valeur | Statut |
|------------|--------|--------|
| **Avancement global** | 35% (21/60 SP livrés) | 🟢 |
| **Planning** | Sprint 3/8 terminé | 🟢 Dans les temps |
| **Budget** | CHF 42K / CHF 120K (35%) | 🟢 Conforme |
| **Qualité** | 3 bugs mineurs ouverts | 🟢 |
| **Risques** | 1 risque moyen (migration données) | 🟡 |
| **Satisfaction PO** | 9/10 | 🟢 |

**Projection** :
- Date de fin : 15 mars 2026 (conforme à la prévision)
- Budget final : CHF 118K (économie de CHF 2K)

#### Méthode de la valeur acquise (Earned Value Management)

La **valeur acquise** (EV - Earned Value) est une méthode de suivi qui intègre coût, délai et avancement.

**3 valeurs clés** :
- **PV** (Planned Value) : Valeur planifiée = Budget prévu à ce stade
- **EV** (Earned Value) : Valeur acquise = % réalisé × Budget total
- **AC** (Actual Cost) : Coût réel dépensé à ce jour

**Indicateurs dérivés** :
- **CV** (Cost Variance) = EV - AC
  - Si CV > 0 : Sous budget (bon)
  - Si CV < 0 : Sur budget (mauvais)
- **SV** (Schedule Variance) = EV - PV
  - Si SV > 0 : En avance (bon)
  - Si SV < 0 : En retard (mauvais)
- **CPI** (Cost Performance Index) = EV / AC
  - Si CPI > 1 : Performance coût bonne
  - Si CPI < 1 : Dépassement de coût
- **SPI** (Schedule Performance Index) = EV / PV
  - Si SPI > 1 : En avance
  - Si SPI < 1 : En retard

📊 **Exemple pratique : Valeur acquise du projet CRM**

**Données (fin Sprint 3)** :
- Budget total : CHF 120'000
- Avancement prévu : 40% (Sprint 3/8, mais Sprint 1-2 plus lourds)
- Avancement réel : 35% (21 SP livrés / 60 SP total)
- Coût réel : CHF 42'000

**Calculs** :
- **PV** = 40% × CHF 120K = CHF 48'000
- **EV** = 35% × CHF 120K = CHF 42'000
- **AC** = CHF 42'000

- **CV** = EV - AC = 42K - 42K = CHF 0 (parfait !)
- **SV** = EV - PV = 42K - 48K = CHF -6'000 (léger retard)
- **CPI** = 42K / 42K = 1,0 (coût maîtrisé)
- **SPI** = 42K / 48K = 0,875 (12,5% de retard)

**Interprétation** :
- ✅ Coût parfaitement maîtrisé (CPI = 1)
- 🟡 Léger retard sur le planning (SPI = 0,875)
- **Action** : Analyser les causes du retard (complexité sous-estimée ?) et ajuster le Sprint 4

### 5.4.2 Reporting projet

#### Types de rapports

**Rapport de statut hebdomadaire** (pour l'équipe et le management proche) :
- Fréquence : Hebdomadaire
- Format : 1 page, concis
- Contenu : Avancement, réalisations de la semaine, prochaines étapes, obstacles

**Rapport mensuel pour le comité de pilotage** :
- Fréquence : Mensuelle
- Format : 2-5 pages, slides
- Contenu : Vue d'ensemble, KPI, avancement, budget, risques, décisions requises

**Rapport d'étape (jalon)** :
- Fréquence : À chaque jalon majeur
- Format : 5-15 pages
- Contenu : Bilan de l'étape, livrables, lessons learned, prochaine étape

🔧 **Outil** : Template de rapport hebdomadaire projet

```markdown
# RAPPORT HEBDOMADAIRE PROJET CRM
**Semaine** : 18-22 novembre 2025  
**Rédigé par** : Sophie Martinet  
**Statut global** : 🟢 Vert

## 🎯 Réalisations de la semaine
- ✅ Sprint 3 terminé (21 SP livrés)
- ✅ Sprint Review réussie (feedback très positif du PO)
- ✅ Configuration des workflows Salesforce validée
- ✅ Tests d'intégration Outlook démarrés

## 📊 Avancement
- **Planning** : Sprint 3/8 (38% du projet) - Conforme
- **Budget** : CHF 42K / CHF 120K (35%) - Conforme
- **Qualité** : 3 bugs mineurs en cours de correction

## 🚀 Prochaines étapes (semaine prochaine)
- Sprint Planning Sprint 4 (lundi matin)
- Développement module Reporting (US-010, US-011, US-012)
- Finalisation tests intégration Outlook
- Préparation données de migration

## ⚠️ Obstacles et risques
- **Obstacle** : Accès API ERP retardé (attente équipe ERP)
  - **Impact** : Intégration ERP reportée au Sprint 5
  - **Action** : Sophie relance l'équipe ERP, meeting mardi
- **Risque** : Migration données plus complexe que prévu
  - **Mitigation** : Atelier de travail prévu jeudi avec expert données

## 💬 Besoin de support
- Validation du modèle de droits d'accès (PO, jeudi)

## 📈 Tendances et moral
- Vélocité stable : 20-21 SP par sprint
- Moral de l'équipe : Excellent (8,5/10)
- Collaboration PO/Dev : Très bonne
```

#### Visualisations efficaces

**Diagramme de Gantt** : Vue du planning et de l'avancement

**Burndown Chart** (Agile) : Travail restant au fil du Sprint

**Cumulative Flow Diagram** (Kanban) : Flux de travail et goulots d'étranglement

**RAG Status** (Red-Amber-Green) :
```
PROJET CRM - STATUT GLOBAL
┌──────────────┬────────┐
│ Planning     │   🟢   │
│ Budget       │   🟢   │
│ Qualité      │   🟢   │
│ Risques      │   🟡   │
│ Équipe       │   🟢   │
└──────────────┴────────┘
```

**Dashboard projet** :
- Vue synthétique sur 1 slide/page
- KPI visuels (jauges, courbes)
- Code couleur (vert/orange/rouge)
- Tendances (↗↘→)

### 5.4.3 Communication projet

#### Plan de communication

Un **plan de communication** structure les échanges avec les parties prenantes.

🔧 **Outil** : Matrice de communication projet

| Partie prenante | Information | Format | Fréquence | Responsable |
|-----------------|-------------|--------|-----------|-------------|
| **Comité de pilotage** | Statut global, décisions | Réunion + Slides | Mensuelle | Chef de projet |
| **Product Owner** | Avancement détaillé, démos | Sprint Review | Fin de Sprint | Scrum Master |
| **Équipe projet** | Coordination quotidienne | Daily Standup | Quotidien | Scrum Master |
| **Utilisateurs finaux** | Nouveautés, formation | Newsletter | Mensuelle | Chef de projet |
| **Direction IT** | Statut, risques IT | Email + Dashboard | Hebdo | Chef de projet |
| **Fournisseurs** | Coordination technique | Email + Call | Ad-hoc | Architecte |

#### Principes de communication efficace

✅ **Do's** :
- **Adapter le message à l'audience** : Technique pour les devs, business pour la direction
- **Être transparent** : Communiquer les problèmes tôt (bad news don't age well)
- **Utiliser plusieurs canaux** : Email, réunions, chat, wiki
- **Célébrer les succès** : Reconnaissance et motivation de l'équipe
- **Documenter** : Wiki projet, FAQ, décisions

❌ **Don'ts** :
- Surprendre les parties prenantes (communiquer tôt et souvent)
- Jargon technique avec des non-techniques
- Information overload (trop d'emails, trop de détails)
- Oublier de communiquer (no news is not good news)

#### Gestion des parties prenantes

**Analyse des parties prenantes** :

```
       POUVOIR
          ↑
          │
    GÉRER │ TENIR COMPTE
  ÉTROIT- │ ET SATISFAIRE
   EMENT  │
──────────┼──────────────→ INTÉRÊT
  SUIVRE  │  INFORMER
          │
          │
```

- **Pouvoir élevé + Intérêt élevé** : Gérer étroitement (ex: Sponsor, CODIR)
- **Pouvoir élevé + Intérêt faible** : Tenir compte et satisfaire (ex: DSI)
- **Pouvoir faible + Intérêt élevé** : Informer régulièrement (ex: Utilisateurs)
- **Pouvoir faible + Intérêt faible** : Suivre (ex: Services supports)

📊 **Exemple pratique : Cartographie des parties prenantes CRM**

| Partie prenante | Pouvoir | Intérêt | Stratégie |
|-----------------|---------|---------|-----------|
| CEO | Élevé | Moyen | Tenir compte (valider budget, informer des jalons) |
| Directeur Commercial | Élevé | Élevé | Gérer étroitement (PO actif, décisions fréquentes) |
| IT Manager (Sophie) | Élevé | Élevé | Gérer étroitement (pilotage projet) |
| Commerciaux (8) | Faible | Élevé | Informer (newsletters, démos, formation) |
| Support IT | Faible | Moyen | Suivre (informer pour préparation support post-go-live) |
| Éditeur Salesforce | Moyen | Moyen | Tenir compte (support technique, escalades) |

---

## 💡 Points clés à retenir

1. **Analyse des besoins = fondation** : Investir du temps en amont sauve énormément de temps (et d'argent) plus tard

2. **Cahier des charges** : Document de référence définissant le QUOI (besoins fonctionnels et non-fonctionnels)

3. **WBS** : Décomposition hiérarchique du projet en livrables et tâches estimables

4. **Gantt et chemin critique** : Visualisation du planning et identification des tâches prioritaires (marge = 0)

5. **Estimation** : Impliquer l'équipe, utiliser l'historique, inclure toutes les activités, ajouter des marges

6. **RACI** : Clarifier les rôles (R = Réalise, A = Approuve, C = Consulté, I = Informé) - un seul A par tâche !

7. **Suivi** : Mesurer régulièrement l'avancement (délai, coût, qualité) et ajuster

8. **Communication** : Adapter le message à l'audience, être transparent, communiquer tôt et souvent

---

## 📝 Exercices d'application

### Exercice 1 : Recueil des besoins et cahier des charges

**Contexte** : Votre entreprise veut remplacer son intranet vieillissant par une solution moderne (SharePoint Online ou équivalent).

**Consigne** :
1. Identifiez 5 parties prenantes clés à interviewer
2. Préparez un guide d'entretien (10 questions)
3. Rédigez la section "Besoins fonctionnels" du cahier des charges (2-3 pages)
   - 3 domaines fonctionnels minimum
   - 10 exigences fonctionnelles détaillées minimum
   - Format : ID, Description, Priorité, Critère d'acceptation
4. Rédigez la section "Besoins non-fonctionnels" (1 page)
   - Performance, Sécurité, Disponibilité, Ergonomie

### Exercice 2 : WBS et planification

**Contexte** : Projet de migration de 150 postes de travail vers Windows 11 et Microsoft 365.

**Consigne** :
1. **Créez la WBS** (4 niveaux minimum) :
   - Identifiez les phases/livrables majeurs
   - Décomposez jusqu'aux tâches élémentaires
   - Minimum 50 tâches au total

2. **Estimez les charges** :
   - Pour chaque tâche élémentaire
   - En jours-homme
   - Justifiez vos hypothèses

3. **Créez le planning Gantt** (Excel ou outil) :
   - Définissez les dépendances
   - Identifiez le chemin critique
   - Calculez la durée totale du projet

4. **Allocation des ressources** :
   - Équipe : 1 chef de projet (50%), 2 techniciens IT (100%)
   - Créez le diagramme de charge
   - Identifiez les surcharges éventuelles

### Exercice 3 : Matrice RACI

**Contexte** : Projet de déploiement d'une solution de sauvegarde cloud (Veeam, Acronis ou équivalent).

**Parties prenantes** :
- CEO
- IT Manager
- Administrateur systèmes
- Responsable sécurité (RSSI)
- Chef de projet
- Éditeur / Prestataire
- Utilisateurs (représentants)

**Consigne** :
Créez une matrice RACI pour les activités suivantes :
1. Validation du budget
2. Choix de la solution (RFP et sélection)
3. Définition de la politique de sauvegarde
4. Configuration technique
5. Tests de restauration
6. Formation des utilisateurs
7. Validation de la mise en production
8. Support utilisateurs post-déploiement

### Exercice 4 : Reporting et communication

**Contexte** : Vous êtes chef de projet d'une refonte de site web e-commerce. Projet de 6 mois, CHF 180K, équipe de 5 personnes. Vous êtes à mi-parcours.

**Situation** :
- Planning : 2 semaines de retard
- Budget : CHF 95K dépensés (vs CHF 90K prévu)
- 1 fonctionnalité clé (paiement sécurisé) pose des problèmes techniques
- Moral de l'équipe : moyen (fatigue, pression)

**Consigne** :
1. **Rédigez le rapport mensuel pour le comité de pilotage** (2-3 pages) :
   - Synthèse executive
   - Avancement détaillé (planning, budget, qualité)
   - Analyse des écarts et causes
   - Risques et enjeux
   - Plan d'action et demandes de décision

2. **Créez un dashboard visuel** (1 slide PowerPoint) :
   - KPI principaux
   - RAG status
   - Courbes de tendance

3. **Préparez votre communication** :
   - Message pour l'équipe projet (email court, motivant)
   - Message pour les utilisateurs finaux (newsletter)
   - Agenda de la réunion de comité de pilotage (1h)

---

## 📖 Pour aller plus loin

### Lectures recommandées

- **"A Guide to the Project Management Body of Knowledge" (PMBOK)** - PMI
- **"The Lean Product Playbook"** - Dan Olsen
- **"Sprint: How to Solve Big Problems and Test New Ideas in Just Five Days"** - Jake Knapp
- **"User Story Mapping"** - Jeff Patton

### Outils et templates

- **Templates de cahier des charges** : Nombreux modèles en ligne (AFNOR, PMI)
- **WBS Dictionary** : Documentation détaillée de chaque élément de la WBS
- **Outils de wireframing** : Figma, Sketch, Balsamiq, Miro
- **Outils de gestion** : MS Project, Smartsheet, monday.com

### Normes et standards

- **ISO 21500** : Lignes directrices sur le management de projet
- **PRINCE2** : Méthodologie de gestion de projet structurée
- **PMI-PMP** : Certification Project Management Professional

---

**Prochain chapitre** : [Chapitre 6 — Gestion des risques et qualité](./chapitre_06.md)

**Chapitre précédent** : [Chapitre 4 — Méthodologies de gestion de projet](./chapitre_04.md)

**Retour à la table des matières** : [README](../README.md)

