# Chapitre 6 : Gestion des risques et qualité

## 🎯 Objectifs d'apprentissage

À l'issue de ce chapitre, vous serez capable de :
- Identifier et analyser les risques IT de manière systématique
- Élaborer un plan de mitigation et des plans de secours
- Mettre en place une assurance qualité, des audits et une validation efficaces
- Gérer les changements selon les meilleures pratiques (Change Management)

---

## 6.1 Identification et analyse des risques IT

### 6.1.1 Qu'est-ce qu'un risque projet ?

#### Définition

Un **risque** est un événement incertain qui, s'il se produit, a un effet (positif ou négatif) sur les objectifs du projet.

**Composantes d'un risque** :
- **Événement** : Ce qui pourrait se produire
- **Probabilité** : Chance que l'événement se produise (faible, moyenne, élevée / %)
- **Impact** : Conséquence si l'événement se produit (faible, moyen, élevé / coût)
- **Exposition au risque** : Probabilité × Impact

💡 **Point clé** : Un risque n'est pas un problème. Un **problème** est certain et présent, un **risque** est incertain et futur.

#### Risque négatif vs opportunité

- **Risque négatif (menace)** : Événement qui nuirait au projet
  - Exemple : "Le développeur clé pourrait quitter l'entreprise"
- **Risque positif (opportunité)** : Événement qui bénéficierait au projet
  - Exemple : "Un nouveau framework pourrait accélérer le développement"

⚠️ **Attention** : On parle souvent de "risque" pour désigner uniquement les menaces, mais les opportunités doivent aussi être gérées !

#### Types de risques IT

| Catégorie | Exemples |
|-----------|----------|
| **Risques techniques** | Technologie immature, complexité sous-estimée, problèmes de performance, bugs critiques |
| **Risques de ressources** | Départ de collaborateur clé, compétences manquantes, surcharge de l'équipe |
| **Risques organisationnels** | Changement de priorités, résistance au changement, conflits entre départements |
| **Risques externes** | Fournisseur défaillant, changement réglementaire, cyberattaque |
| **Risques de planning** | Dépendances non tenues, estimation erronée, effet tunnel |
| **Risques financiers** | Dépassement de budget, gel des investissements, coûts cachés |
| **Risques de périmètre** | Dérive du scope (scope creep), besoins mal compris, demandes de changement excessives |

### 6.1.2 Identification des risques

#### Techniques d'identification

**A. Brainstorming d'équipe**
- Réunir l'équipe projet et les parties prenantes
- Identifier librement tous les risques possibles (pas de censure)
- Utiliser des catégories pour stimuler la réflexion

**B. Analyse de la WBS**
- Passer en revue chaque élément de la WBS
- Identifier les risques spécifiques à chaque tâche/livrable

**C. Retour d'expérience (lessons learned)**
- Consulter les registres de risques de projets similaires passés
- Interviewer les chefs de projet ayant mené des projets comparables

**D. Check-lists de risques standards**
- Utiliser des check-lists sectorielles ou organisationnelles
- Adapter au contexte du projet

**E. Entretiens avec des experts**
- Consulter des experts techniques ou métier
- Technique Delphi : plusieurs tours d'estimation par des experts

**F. Analyse SWOT**
- **Strengths** (Forces) : Atouts du projet
- **Weaknesses** (Faiblesses) : Vulnérabilités internes
- **Opportunities** (Opportunités) : Événements positifs externes
- **Threats** (Menaces) : Risques négatifs externes

📊 **Exemple pratique : Identification des risques - Projet CRM TechVision SA**

**Atelier de brainstorming (2h, équipe projet + parties prenantes)**

**Risques identifiés (extrait)** :
1. Résistance au changement des commerciaux (adoption faible)
2. Migration des données plus complexe que prévu
3. Départ de Lucas (développeur clé) pendant le projet
4. Intégration avec l'ERP pose des problèmes techniques
5. Salesforce impose des limites techniques bloquantes
6. Budget insuffisant (coûts de licences sous-estimés)
7. Formation des utilisateurs inadéquate
8. Directeur commercial change de priorités
9. Panne prolongée de Salesforce (service cloud)
10. Données clients non conformes RGPD

**Total** : 23 risques identifiés lors de l'atelier

#### Formulation d'un risque

Une bonne formulation suit le format : **"Si [cause], alors [événement risque], avec pour conséquence [impact]"**

❌ **Mauvaise formulation** : "Problème de données"
✅ **Bonne formulation** : "Si la qualité des données actuelles est mauvaise (doublons, erreurs), alors la migration des données pourrait échouer ou nécessiter un nettoyage manuel important, avec pour conséquence un retard de 2-4 semaines et un surcoût de CHF 15-25K"

### 6.1.3 Analyse et évaluation des risques

#### Analyse qualitative

**Évaluation de la probabilité** :

| Niveau | Probabilité | Description |
|--------|-------------|-------------|
| **Très faible** | < 10% | Événement très improbable |
| **Faible** | 10-30% | Événement peu probable |
| **Moyenne** | 30-50% | Événement possible |
| **Élevée** | 50-70% | Événement probable |
| **Très élevée** | > 70% | Événement très probable |

**Évaluation de l'impact** :

| Niveau | Impact | Description |
|--------|--------|-------------|
| **Très faible** | < CHF 5K | Impact négligeable |
| **Faible** | CHF 5-15K | Impact mineur |
| **Moyen** | CHF 15-30K | Impact modéré |
| **Élevé** | CHF 30-60K | Impact important |
| **Très élevé** | > CHF 60K | Impact critique |

**Matrice de criticité (Probabilité × Impact)** :

```
Impact
  ↑
  │
VÉ├─────┬─────┬─────┬─────┬─────┐
  │  M  │  M  │  É  │  É  │  C  │
 É├─────┼─────┼─────┼─────┼─────┤
  │  F  │  M  │  M  │  É  │  C  │
 M├─────┼─────┼─────┼─────┼─────┤
  │  F  │  F  │  M  │  M  │  É  │
 F├─────┼─────┼─────┼─────┼─────┤
  │ VF  │  F  │  F  │  M  │  M  │
VF├─────┼─────┼─────┼─────┼─────┤
  │ VF  │ VF  │  F  │  F  │  M  │
  └─────┴─────┴─────┴─────┴─────┘→ Probabilité
   VF    F     M     É    VÉ

Légende :
VF = Très Faible, F = Faible, M = Moyen, É = Élevé, C = Critique
```

**Criticité** :
- **Critique** : Action immédiate requise
- **Élevée** : Surveillance étroite et plan de mitigation
- **Moyenne** : Surveillance et plan de contingence si possible
- **Faible** : Surveillance passive
- **Très faible** : Accepter

#### Analyse quantitative

Pour les projets importants, une analyse quantitative affine l'évaluation.

**Méthodes** :
- **Valeur monétaire attendue (EMV - Expected Monetary Value)** : Probabilité × Impact financier
- **Simulation Monte Carlo** : Milliers de simulations pour estimer la distribution des résultats
- **Arbre de décision** : Analyse des différents scénarios et de leurs probabilités

📊 **Exemple pratique : Analyse quantitative**

**Risque** : Migration des données complexe

**Scénarios** :
| Scénario | Probabilité | Impact (coût) | EMV |
|----------|-------------|---------------|-----|
| **Optimiste** : Migration fluide | 30% | CHF 5K | CHF 1,5K |
| **Probable** : Nettoyage manuel nécessaire | 50% | CHF 20K | CHF 10K |
| **Pessimiste** : Échec, re-conception | 20% | CHF 50K | CHF 10K |

**EMV total** : CHF 1,5K + CHF 10K + CHF 10K = **CHF 21,5K**

**Décision** : Provisionner CHF 22K dans la réserve de contingence pour ce risque.

### 6.1.4 Le registre des risques

Le **registre des risques** (Risk Register) est le document central de gestion des risques.

🔧 **Outil** : Template de registre des risques

| Champ | Description |
|-------|-------------|
| **ID** | Identifiant unique (ex: R-001) |
| **Catégorie** | Technique / Ressources / Organisationnel / Externe / etc. |
| **Description** | Formulation claire du risque |
| **Cause** | Cause racine du risque |
| **Conséquence** | Impact si le risque se matérialise |
| **Probabilité** | Très faible / Faible / Moyenne / Élevée / Très élevée |
| **Impact** | Très faible / Faible / Moyen / Élevé / Très élevé |
| **Criticité** | Calcul Probabilité × Impact |
| **Stratégie** | Éviter / Mitiger / Transférer / Accepter |
| **Actions de mitigation** | Actions préventives pour réduire la probabilité ou l'impact |
| **Propriétaire** | Personne responsable du suivi du risque |
| **Date d'identification** | Quand le risque a été identifié |
| **Statut** | Actif / Matérialisé / Clos |
| **Dernière mise à jour** | Date de la dernière révision |

📊 **Exemple pratique : Extrait du registre des risques CRM TechVision SA**

| ID | Catégorie | Description | Prob. | Impact | Crit. | Stratégie | Actions de mitigation | Propriétaire |
|----|-----------|-------------|-------|--------|-------|-----------|----------------------|--------------|
| **R-001** | Organisationnel | Résistance au changement des commerciaux → adoption faible → objectifs non atteints | Élevée | Élevé | **CRITIQUE** | Mitiger | (1) Impliquer commerciaux dès le début (co-conception), (2) Formation approfondie, (3) Support intensif post-lancement, (4) Champions utilisateurs | Pascal (Dir. Com) |
| **R-002** | Technique | Migration données complexe → retard 2-4 semaines, surcoût CHF 20K | Moyenne | Moyen | **MOYENNE** | Mitiger | (1) Audit qualité données en amont, (2) Nettoyage proactif, (3) Tests migration sur échantillon, (4) Prévoir budget contingence CHF 22K | Sarah |
| **R-003** | Ressources | Départ Lucas (dev clé) → retard majeur, perte compétences | Faible | Élevé | **MOYENNE** | Mitiger | (1) Entretien rétention avec Lucas, (2) Documentation du code, (3) Transfert compétences à Sarah, (4) Contact consultant backup | Sophie |
| **R-004** | Technique | Intégration ERP bloquée par limitations techniques → fonctionnalité manquante | Moyenne | Moyen | **MOYENNE** | Mitiger | (1) POC intégration dès Sprint 1, (2) Plan B : saisie manuelle avec export/import | Lucas |
| **R-005** | Externe | Panne Salesforce prolongée (>8h) → commerciaux bloqués | Faible | Moyen | **FAIBLE** | Accepter | (1) Vérifier SLA Salesforce (99,9%), (2) Communication aux utilisateurs si panne, (3) Procédure dégradée (Excel temporaire) | Sophie |

💡 **Point clé** : Le registre des risques est un document vivant, à mettre à jour régulièrement (hebdomadaire ou au minimum mensuel).

---

## 6.2 Plan de mitigation et plans de secours

### 6.2.1 Stratégies de réponse aux risques

Il existe 4 stratégies principales pour les **risques négatifs** (menaces) :

#### 1. Éviter (Avoid)

**Principe** : Éliminer la cause du risque en changeant le plan du projet.

**Exemples** :
- Retirer une fonctionnalité trop risquée du périmètre
- Choisir une technologie éprouvée plutôt qu'une technologie nouvelle
- Ajouter du temps au planning pour réduire la pression

**Quand l'utiliser** : Risques critiques avec probabilité élevée

📊 **Exemple** : Risque d'échec d'intégration avec un système legacy complexe
- **Éviter** : Ne pas intégrer, maintenir saisie manuelle

#### 2. Mitiger / Réduire (Mitigate)

**Principe** : Réduire la probabilité et/ou l'impact du risque.

**Actions de mitigation** :
- **Réduire la probabilité** : Formation, prototypes, tests précoces
- **Réduire l'impact** : Sauvegardes, redondance, plans de contingence

**Quand l'utiliser** : La plupart des risques moyens à élevés

📊 **Exemple** : Risque de résistance au changement
- **Mitiger** : 
  - Communication continue (réduire probabilité)
  - Formation intensive (réduire impact)
  - Support post-lancement renforcé (réduire impact)

#### 3. Transférer (Transfer)

**Principe** : Faire porter le risque (ou une partie) à un tiers.

**Mécanismes** :
- **Assurance** : Assurance projet, cyber-assurance
- **Contrats** : Clauses de pénalités, garanties fournisseurs
- **Sous-traitance** : Confier les parties risquées à des spécialistes

**Quand l'utiliser** : Risques financiers ou techniques spécialisés

📊 **Exemple** : Risque de dépassement de coûts de développement
- **Transférer** : Contrat au forfait avec un intégrateur (risque de coût transféré)

⚠️ **Attention** : Transférer le risque ne signifie pas l'éliminer complètement ! Le risque de défaillance du fournisseur demeure.

#### 4. Accepter (Accept)

**Principe** : Reconnaître le risque et décider de ne rien faire (ou simplement le surveiller).

**Types d'acceptation** :
- **Active** : Créer une réserve de contingence (budget, temps)
- **Passive** : Ne rien faire, gérer si le risque se matérialise

**Quand l'utiliser** : Risques faibles ou coût de mitigation > coût du risque

📊 **Exemple** : Risque de panne cloud (probabilité très faible, SLA 99,9%)
- **Accepter** : Ne rien faire, communiquer si panne

#### Stratégies pour les opportunités (risques positifs)

- **Exploiter** : Faire en sorte que l'opportunité se réalise (équivalent d'Éviter)
- **Améliorer** : Augmenter la probabilité ou l'impact positif (équivalent de Mitiger)
- **Partager** : Partager avec un partenaire (équivalent de Transférer)
- **Accepter** : Ne rien faire de spécial, bénéficier si l'opportunité se présente

### 6.2.2 Plan de mitigation

Un **plan de mitigation** détaille les actions préventives pour chaque risque identifié.

🔧 **Outil** : Template de plan de mitigation

**Risque R-001 : Résistance au changement des commerciaux**

| Élément | Description |
|---------|-------------|
| **Propriétaire** | Pascal Renaud (Directeur Commercial) |
| **Stratégie** | Mitiger |
| **Objectif** | Réduire la probabilité de résistance de 70% à 30% |
| **Actions préventives** | |
| Action 1 | **Implication précoce** : Co-conception du CRM avec 3 commerciaux représentatifs (2h/semaine pendant analyse) |
| Action 2 | **Communication transparente** : Newsletter mensuelle sur l'avancement, bénéfices attendus |
| Action 3 | **Formation personnalisée** : 1 jour de formation par commercial + 2h de coaching individuel |
| Action 4 | **Champions utilisateurs** : Identifier 2 ambassadeurs CRM parmi les commerciaux |
| Action 5 | **Quick wins** : Livrer d'abord les fonctionnalités à forte valeur perçue (dashboards) |
| **Budget alloué** | CHF 12'000 (temps formation + consultante change management) |
| **Indicateurs de suivi** | Taux de participation aux ateliers, feedback des commerciaux, taux d'utilisation du CRM (post-lancement) |
| **Révision** | Mensuelle lors du comité de pilotage |

### 6.2.3 Plan de contingence (Plan B)

Un **plan de contingence** (ou plan de secours) définit les actions à mener SI le risque se matérialise.

**Structure d'un plan de contingence** :
1. **Trigger** (déclencheur) : Événement ou seuil qui active le plan
2. **Actions de réponse** : Que faire concrètement ?
3. **Responsables** : Qui fait quoi ?
4. **Ressources nécessaires** : Budget, temps, personnes
5. **Critères de succès** : Comment savoir si la réponse est efficace ?

📊 **Exemple pratique : Plan de contingence**

**Risque R-003 : Départ de Lucas (développeur clé)**

**Trigger** : Lucas donne sa démission

**Actions de réponse** :

| Étape | Action | Responsable | Délai |
|-------|--------|-------------|-------|
| **Immédiat (J+0)** | Réunion de crise IT Manager + Lucas + RH | Sophie | Même jour |
| **J+1** | Évaluer transfert de connaissances possible pendant préavis | Sophie | 1 jour |
| **J+1** | Lancer recherche développeur remplacement (interne/externe) | Sophie + RH | 1 jour |
| **J+2** | Ajuster planning projet (allongement de 3 semaines) | Sophie | 2 jours |
| **J+3** | Communication au comité de pilotage et demande budget consultant | Sophie | 3 jours |
| **J+5** | Si besoin, contacter consultant externe de backup (pré-identifié) | Sophie | 5 jours |
| **Pendant préavis** | Sessions de transfert de connaissances Lucas → Sarah | Lucas + Sarah | 3 semaines |
| **Pendant préavis** | Documentation complète du code et de l'architecture | Lucas | 3 semaines |

**Budget contingence** : CHF 35'000 (consultant externe 4 semaines)

**Critères de succès** : Projet redémarre dans les 2 semaines après le départ, pas de perte de fonctionnalités

### 6.2.4 Réserves de contingence et management

#### Réserve de contingence

**Réserve de contingence** (Contingency Reserve) : Budget ou temps alloué pour couvrir les risques identifiés (known unknowns).

**Calcul** : Somme des EMV (Expected Monetary Value) de tous les risques, ou % du budget (10-20% typiquement).

📊 **Exemple** : Projet CRM budget CHF 120K

**Risques financiers identifiés** :
- R-002 (Migration données) : EMV = CHF 21K
- R-003 (Départ Lucas) : EMV = CHF 7K (20% × CHF 35K)
- R-004 (Intégration ERP) : EMV = CHF 6K
- Autres risques : EMV = CHF 8K

**Réserve de contingence** : CHF 21K + CHF 7K + CHF 6K + CHF 8K = **CHF 42K**

**Budget total avec contingence** : CHF 120K + CHF 42K = **CHF 162K**

#### Réserve de management

**Réserve de management** (Management Reserve) : Budget pour couvrir les risques inconnus (unknown unknowns), les changements de périmètre majeurs.

**Calcul** : Généralement 5-10% du budget base.

**Contrôle** : Accessible uniquement avec validation de la direction.

📊 **Exemple** : 
- Budget base : CHF 120K
- Réserve contingence : CHF 42K
- Réserve management : CHF 12K (10% du budget base)
- **Budget total** : CHF 174K

### 6.2.5 Suivi et mise à jour des risques

**Fréquence de revue** : 
- **Hebdomadaire** : Revue rapide des risques critiques (réunion d'équipe)
- **Mensuelle** : Revue complète du registre des risques (comité de pilotage)
- **À chaque jalon** : Revue approfondie et identification de nouveaux risques

**Indicateurs de suivi** :
- **Exposition aux risques** : Somme des EMV de tous les risques actifs (tend vers 0 en fin de projet)
- **Nombre de risques** : Par criticité (doit diminuer au fil du projet)
- **Risques matérialisés** : Nombre de risques devenus des problèmes
- **Efficacité des mitigations** : % de risques dont la criticité a diminué

**Actions de mise à jour** :
- Réévaluer la probabilité et l'impact (évolution)
- Identifier de nouveaux risques (émergents)
- Clore les risques obsolètes ou passés
- Ajuster les plans de mitigation si nécessaire

💡 **Point clé** : Un risque géré n'est pas un risque oublié ! Le suivi régulier est essentiel.

---

## 6.3 Assurance qualité, audit et validation

### 6.3.1 La qualité dans les projets IT

#### Définition de la qualité

**Qualité** : Aptitude d'un produit ou service à satisfaire les besoins exprimés ou implicites (ISO 9000).

**Deux dimensions** :
- **Qualité du produit** : Le livrable répond-il aux exigences ? (Do the right thing)
- **Qualité du processus** : Le projet est-il bien géré ? (Do the thing right)

#### Les coûts de la qualité

**Coûts de conformité** (investissements qualité) :
- **Coûts de prévention** : Formation, revues de conception, outils qualité
- **Coûts d'évaluation** : Tests, audits, inspections, revues de code

**Coûts de non-conformité** (coûts des défauts) :
- **Coûts internes** : Corrections de bugs, retravail, retards
- **Coûts externes** : Support post-lancement, perte de clients, atteinte à la réputation

💡 **Point clé** : Investir dans la prévention coûte moins cher que de corriger les défauts plus tard (règle du facteur 10).

```
Coût de correction d'un défaut :

Analyse des besoins :      1x
Conception :                5x
Développement :             10x
Tests :                     20x
Production :                100x à 1000x
```

### 6.3.2 Assurance qualité (QA)

#### Définition

**Assurance qualité** (Quality Assurance - QA) : Ensemble des activités planifiées et systématiques pour garantir que le projet satisfera les standards de qualité.

**QA vs QC** :
- **QA (Assurance)** : **Préventif**, focus sur le processus (comment on travaille)
- **QC (Contrôle)** : **Détectif**, focus sur le produit (inspection du résultat)

#### Activités d'assurance qualité

**Définition des standards** :
- Standards de codage (conventions, style)
- Standards de documentation
- Processus de développement (méthodologie)
- Critères d'acceptation (Definition of Done)

**Revues et audits** :
- Audits de processus
- Revues de conception
- Revues de code (code reviews)
- Inspections de documents

**Formation et amélioration continue** :
- Formation de l'équipe aux bonnes pratiques
- Partage de connaissances (knowledge sharing)
- Rétrospectives et lessons learned
- Mise à jour des processus

📊 **Exemple pratique : Programme QA du projet CRM TechVision SA**

| Activité QA | Fréquence | Responsable | Description |
|-------------|-----------|-------------|-------------|
| **Definition of Done** | Début de projet | Équipe | Critères clairs pour qu'une User Story soit "Done" |
| **Code Reviews** | Continue (chaque commit) | Développeurs | Relecture du code par un pair avant merge |
| **Tests automatisés** | Continue (CI/CD) | Développeurs | Tests unitaires (>70% couverture) + tests d'intégration |
| **Sprint Review** | Fin de chaque Sprint | Product Owner | Validation fonctionnelle de l'incrément |
| **Audit sécurité** | Mi-projet | RSSI externe | Audit de sécurité de l'application |
| **Tests de charge** | Avant mise en prod | Lucas | Tests de performance (50 utilisateurs simultanés) |
| **Audit qualité code** | Avant mise en prod | Consultant | SonarQube : analyse qualité et dette technique |

**Definition of Done** :
✅ Code développé et testé en local
✅ Code reviewed et approuvé par un pair
✅ Tests unitaires écrits et passants (couverture > 70%)
✅ Tests d'intégration passants
✅ Documentation technique mise à jour
✅ Demo validée par le Product Owner
✅ Aucun bug bloquant ou critique ouvert

### 6.3.3 Tests et validation

#### Stratégie de tests

**Pyramide des tests** :

```
       /\
      /  \        Tests E2E (End-to-End)
     /____\       - Peu nombreux
    /      \      - Lents
   /  Tests \     - Coûteux
  / Intégration\  
 /____________\   
/              \  Tests unitaires
/______________\  - Nombreux
                  - Rapides
                  - Peu coûteux
```

**Niveaux de tests** :

| Niveau | Objectif | Qui ? | Exemples |
|--------|----------|-------|----------|
| **Tests unitaires** | Valider chaque composant isolément | Développeurs | Tester une fonction, une méthode |
| **Tests d'intégration** | Valider l'interaction entre composants | Développeurs | Tester l'API avec la base de données |
| **Tests système** | Valider le système complet | Équipe QA | Tester un workflow de bout en bout |
| **Tests d'acceptation (UAT)** | Valider que le système répond aux besoins métier | Utilisateurs finaux | Scénarios métier réels |

**Types de tests** :

- **Tests fonctionnels** : Le système fait-il ce qu'il doit faire ?
- **Tests de performance** : Temps de réponse, charge, stress
- **Tests de sécurité** : Vulnérabilités, penetration testing
- **Tests d'ergonomie (UX)** : Facilité d'utilisation, parcours utilisateur
- **Tests de compatibilité** : Navigateurs, OS, devices
- **Tests de régression** : Vérifier que les nouvelles fonctionnalités n'ont pas cassé l'existant

#### Tests d'acceptation utilisateurs (UAT)

**Objectif** : Valider que le système répond aux besoins métier avant la mise en production.

**Organisation** :
- **Qui ?** : Utilisateurs finaux représentatifs (3-5 personnes)
- **Quand ?** : En fin de développement, avant le déploiement
- **Durée ?** : 1-3 semaines typiquement
- **Environnement** : Environnement de recette (clone de la production)

**Démarche** :
1. **Préparation** : Scénarios de test basés sur les User Stories et processus métier
2. **Exécution** : Utilisateurs exécutent les scénarios et reportent les anomalies
3. **Correction** : Équipe de développement corrige les anomalies
4. **Retest** : Utilisateurs valident les corrections
5. **Sign-off** : Utilisateurs valident formellement (Go / No-Go pour la production)

🔧 **Outil** : Template de scénario de test UAT

**Scénario UAT-003 : Créer une opportunité et suivre son avancement**

| Élément | Description |
|---------|-------------|
| **Objectif** | Valider le processus complet de gestion d'une opportunité |
| **Préconditions** | Utilisateur connecté en tant que commercial, au moins 1 prospect existant dans le système |
| **Étapes** | |
| 1 | Se connecter au CRM Salesforce |
| 2 | Naviguer vers "Opportunités" → Cliquer "Nouvelle opportunité" |
| 3 | Remplir le formulaire :<br>- Nom: "Projet ERP Client XYZ"<br>- Prospect: Sélectionner "Client XYZ SA"<br>- Montant: CHF 50'000<br>- Probabilité: 60%<br>- Date clôture: 31/12/2025<br>- Produits: "Odoo ERP" |
| 4 | Cliquer "Sauvegarder" |
| 5 | Vérifier que l'opportunité apparaît dans "Mes opportunités" avec le statut "Qualification" |
| 6 | Ouvrir l'opportunité → Changer le statut vers "Analyse des besoins" |
| 7 | Ajouter une note : "RDV prévu le 15/11 pour analyser les besoins" |
| 8 | Vérifier que la note est sauvegardée et visible |
| **Résultats attendus** | - Opportunité créée avec succès<br>- Opportunité visible dans le pipeline<br>- Changement de statut fonctionne<br>- Ajout de note fonctionne<br>- Notification envoyée au manager |
| **Résultat réel** | ☐ Conforme ☐ Non-conforme |
| **Anomalies** | (Si non-conforme, décrire l'anomalie) |
| **Testeur** | Nom, Date |
| **Statut** | ☐ À tester ☐ En cours ☐ Validé ☐ Rejeté |

#### Critères d'acceptation et Go/No-Go

**Critères d'acceptation** typiques pour la mise en production :

✅ **Fonctionnel** :
- 100% des User Stories prioritaires (Must) validées en UAT
- 0 bug critique ou bloquant ouvert
- < 5 bugs majeurs ouverts (avec workaround)

✅ **Performance** :
- Temps de réponse < 2s (95e percentile)
- Support de 50 utilisateurs simultanés sans dégradation

✅ **Sécurité** :
- Audit de sécurité passé
- 0 vulnérabilité critique ou élevée non corrigée

✅ **Documentation** :
- Manuel utilisateur finalisé
- Documentation technique complète
- Procédures de support documentées

✅ **Formation** :
- 100% des utilisateurs formés
- Supports de formation disponibles

✅ **Infrastructure** :
- Environnement de production prêt et testé
- Sauvegardes configurées et testées
- Monitoring en place

**Décision Go / No-Go** :
- **Go** : Tous les critères essentiels sont remplis → Déploiement en production
- **No-Go** : Un ou plusieurs critères critiques non remplis → Report du déploiement

📊 **Exemple pratique : Réunion Go/No-Go CRM TechVision SA**

**Date** : 5 mars 2026
**Participants** : CEO, Directeur Commercial (PO), IT Manager, Équipe projet

**Critères évalués** :

| Critère | Statut | Commentaire |
|---------|--------|-------------|
| UAT complétée | ✅ | 18 scénarios testés, 18 validés |
| Bugs critiques | ✅ | 0 |
| Bugs majeurs | ⚠️ | 3 (avec workarounds documentés) |
| Performance | ✅ | Tests de charge OK (60 users, <1,5s) |
| Sécurité | ✅ | Audit passé, 0 vuln. critique |
| Formation | ✅ | 22/22 utilisateurs formés |
| Documentation | ✅ | Manuel utilisateur validé par PO |
| Infrastructure | ✅ | Prod prête, sauvegardes testées |

**Décision** : **GO pour mise en production le 8 mars 2026** ✅

**Conditions** :
- Correction des 3 bugs majeurs dans le Sprint suivant (post-lancement)
- Support intensif les 2 premières semaines (Sophie + Lucas disponibles)

### 6.3.4 Audits qualité

#### Types d'audits

**Audit de processus** :
- Vérifier que les processus définis sont suivis
- Identifier les écarts et les opportunités d'amélioration
- Réalisé par une équipe QA interne ou externe

**Audit de produit** :
- Vérifier que le produit respecte les standards et exigences
- Code review, analyse statique du code, tests de sécurité
- Réalisé par des experts techniques

**Audit de conformité** :
- Vérifier la conformité aux normes et réglementations
- ISO 27001 (sécurité), RGPD, normes sectorielles
- Réalisé par des auditeurs certifiés

#### Déroulement d'un audit

1. **Planification** : Définir le périmètre, les critères, l'équipe d'audit
2. **Préparation** : Collecter les documents, préparer les check-lists
3. **Audit sur site** : Entretiens, revue de documents, observations
4. **Analyse** : Identifier les écarts (non-conformités)
5. **Rapport d'audit** : Constats, recommandations, plan d'action
6. **Suivi** : Vérifier la mise en œuvre des actions correctives

**Classification des écarts** :
- **Majeur** : Non-conformité grave, risque élevé → Action corrective immédiate
- **Mineur** : Écart non critique → Action corrective sous 3 mois
- **Observation** : Point d'amélioration → Recommandation

📊 **Exemple pratique : Audit qualité code du projet CRM**

**Outil** : SonarQube (analyse statique de code)

**Résultats** :

| Métrique | Valeur | Cible | Statut |
|----------|--------|-------|--------|
| **Couverture de tests** | 73% | >70% | ✅ |
| **Bugs** | 12 | <20 | ✅ |
| **Vulnérabilités** | 2 (mineures) | 0 critiques | ✅ |
| **Code Smells** | 87 | <100 | ✅ |
| **Dette technique** | 8 jours | <15 jours | ✅ |
| **Duplication** | 3,2% | <5% | ✅ |
| **Complexité cyclomatique** | 8,5 | <10 | ✅ |

**Constats** :
- ✅ Qualité globale satisfaisante
- ⚠️ 2 vulnérabilités mineures à corriger (XSS potentiel dans formulaire)
- 💡 Opportunité d'amélioration : Réduire la duplication de code dans les modules de reporting

**Recommandations** :
1. Corriger les 2 vulnérabilités avant la mise en production (Priorité élevée)
2. Refactoriser le module de reporting pour réduire la duplication (Priorité basse, Sprint suivant)

---

## 6.4 Gestion des changements (Change Management)

### 6.4.1 Change Management IT (technique)

#### Définition

Le **Change Management IT** (gestion des changements IT) est le processus de contrôle des modifications apportées à l'infrastructure IT pour minimiser les risques et les perturbations.

💡 **Point clé** : À ne pas confondre avec le "Change Management organisationnel" (gestion du changement humain), que nous verrons au chapitre 7.

#### Objectifs

- **Minimiser les risques** : Éviter les pannes dues à des changements mal contrôlés
- **Maximiser la valeur** : Déployer rapidement les changements bénéfiques
- **Assurer la traçabilité** : Historique complet des modifications
- **Optimiser les ressources** : Planifier les changements pour éviter les conflits

#### Types de changements (ITIL)

| Type | Description | Processus | Exemples |
|------|-------------|-----------|----------|
| **Standard** | Changement pré-approuvé, faible risque, procédure documentée | Approbation implicite | Ajout d'un utilisateur, installation logiciel standard |
| **Normal** | Changement standard nécessitant évaluation et approbation | CAB (Change Advisory Board) | Migration serveur, mise à jour application |
| **Urgent** | Changement d'urgence (incident majeur, sécurité) | Processus accéléré, approbation Emergency CAB | Correction critique de sécurité, restauration après panne |

#### Processus de gestion des changements

```
1. DEMANDE DE CHANGEMENT (RFC - Request For Change)
   ↓
2. ENREGISTREMENT ET CLASSIFICATION
   ↓
3. ÉVALUATION (Impact, Risque, Coût, Planning)
   ↓
4. APPROBATION (CAB ou autorité déléguée)
   ↓
   ├→ REJETÉ → Informer le demandeur → FIN
   └→ APPROUVÉ
      ↓
5. PLANIFICATION (Fenêtre de maintenance, ressources)
   ↓
6. DÉVELOPPEMENT / CONFIGURATION
   ↓
7. TESTS (En environnement de pré-production)
   ↓
8. IMPLÉMENTATION (Déploiement en production)
   ↓
9. REVUE POST-IMPLÉMENTATION (PIR - Post Implementation Review)
   ↓
10. CLÔTURE
```

#### Change Advisory Board (CAB)

**Composition** :
- IT Manager (président)
- Représentants techniques (admin sys, dev, réseau)
- Représentants métier (utilisateurs clés)
- Représentant sécurité
- Chef de projet (si applicable)

**Fréquence** : Hebdomadaire ou bimensuelle (+ Emergency CAB au besoin)

**Rôle** : Évaluer et approuver/rejeter les demandes de changement normales

🔧 **Outil** : Template de demande de changement (RFC)

| Champ | Description |
|-------|-------------|
| **ID** | Numéro unique (ex: CHG-2025-042) |
| **Date de demande** | Date de soumission |
| **Demandeur** | Nom, service |
| **Type** | Standard / Normal / Urgent |
| **Titre** | Résumé du changement |
| **Description détaillée** | Quoi, pourquoi, comment |
| **Justification business** | Bénéfices attendus |
| **Systèmes impactés** | Applications, serveurs, services concernés |
| **Utilisateurs impactés** | Qui sera affecté ? Combien ? |
| **Impact** | Très faible / Faible / Moyen / Élevé / Très élevé |
| **Risque** | Évaluation des risques |
| **Plan de backout** | Procédure de rollback en cas de problème |
| **Date souhaitée** | Quand le changement doit-il être effectué ? |
| **Fenêtre de maintenance** | Créneau proposé (ex: Samedi 6h-10h) |
| **Charge estimée** | Temps nécessaire (en heures) |
| **Tests réalisés** | Tests en pré-production |
| **Décision CAB** | Approuvé / Rejeté / Différé |
| **Date de décision** | Date de la décision CAB |
| **Commentaires CAB** | Remarques et conditions |

📊 **Exemple pratique : RFC pour migration CRM**

**CHG-2025-052 : Migration CRM Salesforce en production**

- **Demandeur** : Sophie Martinet (IT Manager)
- **Type** : Normal (changement majeur)
- **Description** : Déploiement du CRM Salesforce en production après 6 mois de développement et UAT réussie
- **Justification** : Améliorer la gestion commerciale, augmenter les ventes de 15%, centraliser les données clients
- **Systèmes impactés** : Salesforce (nouveau), ERP Odoo (intégration), Outlook (intégration)
- **Utilisateurs impactés** : 22 commerciaux + 3 managers + 8 support
- **Impact** : Élevé (changement majeur de processus)
- **Risque** : Moyen (migration données, courbe d'apprentissage)
- **Plan de backout** : 
  - Conserver ancien système Excel 2 semaines
  - Possibilité de désactiver intégrations ERP/Outlook sans impact
  - Rollback complet possible si échec critique (4h)
- **Date souhaitée** : 8 mars 2026
- **Fenêtre** : Dimanche 7 mars, 10h-16h (6h)
- **Charge** : 8h (déploiement config finale, migration données, tests de validation)
- **Tests** : UAT complétée (18/18 scénarios validés), tests de charge OK

**Décision CAB (5 mars 2026)** : **APPROUVÉ** ✅

**Conditions** :
- Support intensif les 2 premières semaines (Sophie + Lucas)
- Communication à tous les utilisateurs (email J-2)
- Session Q&A lundi matin 8 mars (9h)
- Revue post-implémentation (PIR) prévue après 2 semaines

### 6.4.2 Change Management organisationnel (humain)

#### Définition

Le **Change Management organisationnel** (ou gestion du changement) est le processus d'accompagnement des personnes et de l'organisation lors d'une transformation.

**Objectif** : Maximiser l'adoption et minimiser la résistance au changement.

#### La courbe du changement (modèle de Kübler-Ross adapté)

```
Performance
    ↑
    │     
    │                        ┌─────── 5. Intégration
    │                   ┌────┘
    │              ┌────┘ 4. Acceptation
    │         ┌────┘
 ───┼────────┘ 3. Exploration
    │ 1. Déni
    │    └──┐
    │       └──┐ 2. Résistance
    │          └──┐
    │             └──────────────────────────> Temps
```

**Phases** :
1. **Déni** : "Cela ne me concerne pas", "Ce n'est pas nécessaire"
2. **Résistance** : "Je ne veux pas", "C'était mieux avant", baisse de performance
3. **Exploration** : "Comment cela fonctionne ?", "Que puis-je en tirer ?"
4. **Acceptation** : "Je comprends et j'utilise le nouveau système"
5. **Intégration** : "C'est devenu naturel", performance retrouvée ou augmentée

💡 **Point clé** : La résistance est normale et prévisible ! Le rôle du Change Manager est d'accompagner les personnes à travers ces phases.

#### Le modèle ADKAR (Prosci)

**ADKAR** : 5 étapes pour réussir un changement individuel

| Étape | Description | Actions |
|-------|-------------|---------|
| **A**wareness | **Prise de conscience** de la nécessité du changement | Communication sur le pourquoi du changement |
| **D**esire | **Désir** de participer et soutenir le changement | Adresser le "What's in it for me?", impliquer |
| **K**nowledge | **Connaissance** de comment changer | Formation, documentation |
| **A**bility | **Capacité** à mettre en œuvre le changement | Pratique, coaching, support |
| **R**einforcement | **Renforcement** pour maintenir le changement | Reconnaissance, suivi, corrections |

📊 **Exemple pratique : Plan ADKAR pour le CRM TechVision SA**

| Phase ADKAR | Objectif | Actions concrètes |
|-------------|----------|-------------------|
| **Awareness** | 100% des commerciaux comprennent pourquoi le CRM est nécessaire | - Présentation CODIR du projet (pourquoi, bénéfices)<br>- Newsletter mensuelle pendant le projet<br>- Réunion commerciale : "Pourquoi un CRM ?" |
| **Desire** | 80%+ des commerciaux veulent utiliser le CRM | - Co-conception avec 3 commerciaux<br>- Focus sur les quick wins (dashboards, automatisation)<br>- Champions utilisateurs (ambassadeurs)<br>- Adresser les craintes (confidentialité, contrôle) |
| **Knowledge** | Tous les commerciaux savent utiliser le CRM | - Formation 1 jour + 2h coaching individuel<br>- Manuel utilisateur simplifié<br>- Vidéos tutoriels (5-10 min)<br>- FAQ et base de connaissances |
| **Ability** | Tous les commerciaux utilisent le CRM quotidiennement | - Support intensif 2 premières semaines<br>- Helpdesk dédié CRM<br>- Sessions Q&A hebdo le premier mois<br>- Coaching individuel si besoin |
| **Reinforcement** | Le CRM devient l'outil de référence | - Reporting uniquement depuis le CRM (plus d'Excel)<br>- Reconnaissance des "power users"<br>- Intégration dans évaluation de performance<br>- Célébration des succès (objectifs atteints) |

#### Tactiques de gestion de la résistance

**Identifier les sources de résistance** :
- **Peur** : De l'inconnu, de perdre son emploi, de ne pas être capable
- **Perte de contrôle** : Changement imposé sans consultation
- **Perte de statut** : Expertise actuelle devient obsolète
- **Effort supplémentaire** : Courbe d'apprentissage, double saisie temporaire
- **Scepticisme** : Doute sur la valeur du changement, "effet de mode"

**Stratégies de réponse** :

| Résistance | Stratégie |
|------------|-----------|
| **Peur de l'inconnu** | Communication transparente, démonstrations, pilots |
| **Perte de contrôle** | Implication dans la conception, co-création |
| **Perte de statut** | Reconnaissance de l'expertise, rôles d'ambassadeurs |
| **Effort supplémentaire** | Formation, support intensif, quick wins |
| **Scepticisme** | Preuves (ROI, benchmarks), pilots avec résultats mesurés |

#### Communication du changement

**Plan de communication** :

| Phase | Audience | Message clé | Canal | Fréquence |
|-------|----------|-------------|-------|-----------|
| **Avant** | Tous | Pourquoi le changement ? Vision, bénéfices | Réunion, Email, Intranet | Mensuelle |
| **Pendant** | Tous | Avancement, prochaines étapes | Newsletter | Mensuelle |
| **Pendant** | Utilisateurs | Formation, support disponible | Email, Sessions | Hebdo |
| **Après** | Utilisateurs | Succès, remerciements, support continu | Email, Réunion | Mensuelle puis trimestrielle |

💡 **Point clé** : Sur-communiquer ! On ne communique jamais trop lors d'un changement.

**Règle 7×7** : Une personne doit entendre le message 7 fois, de 7 manières différentes, pour l'intégrer.

---

## 💡 Points clés à retenir

1. **Risque = Événement incertain** avec probabilité et impact. Un problème est certain, un risque est incertain.

2. **4 stratégies de réponse aux menaces** : Éviter, Mitiger (le plus courant), Transférer, Accepter

3. **Registre des risques** : Document central à mettre à jour régulièrement (hebdo/mensuel)

4. **Plan de contingence** : Définir à l'avance quoi faire SI le risque se matérialise (trigger → actions)

5. **Réserve de contingence** : Budget pour les risques identifiés (known unknowns). Réserve de management pour les risques inconnus (unknown unknowns).

6. **Qualité = Prévention** : Investir dans la qualité en amont coûte moins cher que de corriger plus tard (facteur 10)

7. **Pyramide des tests** : Beaucoup de tests unitaires (rapides, peu coûteux), moins de tests E2E (lents, coûteux)

8. **UAT = Validation métier** : Tests d'acceptation par les utilisateurs finaux avant mise en production (Go/No-Go)

9. **Change Management IT** : Processus de contrôle des changements techniques (CAB, RFC)

10. **Change Management organisationnel** : Accompagnement humain du changement (ADKAR, communication, formation)

---

## 📝 Exercices d'application

### Exercice 1 : Analyse et gestion des risques

**Contexte** : Vous lancez un projet de migration de 200 serveurs vers le cloud Azure (durée 12 mois, budget CHF 500K).

**Consigne** :
1. **Identifiez 15 risques** (utilisez différentes techniques : brainstorming, catégories, SWOT)
2. **Évaluez chaque risque** :
   - Probabilité (Très faible à Très élevée)
   - Impact (Très faible à Très élevé, avec estimation financière)
   - Criticité (matrice Probabilité × Impact)
3. **Créez le registre des risques** avec les 5 risques les plus critiques :
   - Description complète (cause → événement → conséquence)
   - Stratégie de réponse (Éviter / Mitiger / Transférer / Accepter)
   - Actions de mitigation détaillées
   - Propriétaire
4. **Élaborez un plan de contingence** pour les 2 risques les plus critiques :
   - Trigger (déclencheur)
   - Actions de réponse (étapes détaillées)
   - Responsables et délais
   - Budget contingence
5. **Calculez les réserves** :
   - Réserve de contingence (EMV des risques)
   - Réserve de management (% du budget)
   - Budget total avec réserves

### Exercice 2 : Programme d'assurance qualité

**Contexte** : Vous êtes chef de projet d'un développement d'application web e-commerce (6 mois, équipe de 6 développeurs, Scrum).

**Consigne** :
1. **Définissez la "Definition of Done"** pour une User Story (minimum 8 critères)
2. **Élaborez la stratégie de tests** :
   - Pour chaque niveau (unitaire, intégration, système, UAT) :
     - Objectif
     - Responsable
     - Outils utilisés
     - Couverture cible
   - Créez 2 scénarios de tests UAT détaillés (template fourni)
3. **Créez le plan QA du projet** :
   - Liste de 10 activités QA (revues, audits, tests)
   - Pour chaque activité : fréquence, responsable, livrables
4. **Définissez les critères Go/No-Go** pour la mise en production :
   - Critères fonctionnels (bugs, UAT)
   - Critères de performance
   - Critères de sécurité
   - Critères de documentation et formation
5. **Simulez une décision Go/No-Go** :
   - Situation : 2 bugs critiques résolus, 5 bugs majeurs ouverts (avec workarounds), UAT 95% validée, performance OK
   - Quelle est votre décision ? Justifiez.

### Exercice 3 : Gestion des changements IT

**Contexte** : Vous êtes IT Manager. Votre administrateur systèmes veut migrer tous les serveurs de fichiers vers un nouveau NAS (5 To de données, 150 utilisateurs impactés).

**Consigne** :
1. **Rédigez la RFC (Request For Change)** complète :
   - Tous les champs du template
   - Description détaillée
   - Analyse d'impact et de risque
   - Plan de backout
2. **Préparez la réunion du CAB** :
   - Composition du CAB (6 personnes minimum)
   - Ordre du jour de la réunion (1h)
   - Présentation PowerPoint (5 slides) pour défendre la RFC
3. **Planifiez le changement** :
   - Étapes détaillées de la migration
   - Planning (Gantt simplifié)
   - Fenêtre de maintenance recommandée (jour, heure)
   - Communication aux utilisateurs (draft d'email)
4. **Préparez la revue post-implémentation (PIR)** :
   - Questions à se poser après la mise en œuvre
   - Métriques de succès
   - Template de rapport PIR

### Exercice 4 : Plan de gestion du changement organisationnel

**Contexte** : Votre entreprise déploie Microsoft Teams pour remplacer Skype et plusieurs outils de collaboration (250 utilisateurs, changement majeur des habitudes).

**Consigne** :
1. **Analysez la résistance au changement** :
   - Identifiez 5 sources de résistance probables
   - Pour chaque source, proposez une stratégie de réponse
2. **Élaborez le plan ADKAR** :
   - Pour chaque phase (Awareness, Desire, Knowledge, Ability, Reinforcement)
   - Objectif mesurable
   - 3-5 actions concrètes
3. **Créez le plan de communication** :
   - Matrice de communication (qui, quoi, quand, comment)
   - Rédigez 2 communications :
     - Email d'annonce du projet (à tous)
     - Newsletter d'avancement (pendant le projet)
4. **Planifiez la formation** :
   - Différents profils d'utilisateurs (débutants, avancés)
   - Formats de formation (présentiel, e-learning, vidéos)
   - Planning de déploiement (par vagues ? big bang ?)
   - Budget estimatif (formation + temps utilisateurs)
5. **Définissez les indicateurs de succès** :
   - Adoption (taux d'utilisation)
   - Satisfaction
   - Compétence
   - Méthode de mesure pour chaque indicateur

---

## 📖 Pour aller plus loin

### Lectures recommandées

**Gestion des risques** :
- **"The Risk Management Handbook"** - PMI
- **"Managing Risk in Projects"** - David Hillson
- **"Waltzing with Bears: Managing Risk on Software Projects"** - Tom DeMarco et Timothy Lister

**Qualité** :
- **"Clean Code"** - Robert C. Martin
- **"The Art of Software Testing"** - Glenford J. Myers
- **"Continuous Delivery"** - Jez Humble et David Farley

**Change Management** :
- **"Leading Change"** - John P. Kotter
- **"Switch: How to Change Things When Change Is Hard"** - Chip Heath et Dan Heath
- **"ADKAR: A Model for Change"** - Jeff Hiatt (Prosci)

### Normes et certifications

- **ISO 31000** : Management du risque
- **ISO 9001** : Système de management de la qualité
- **ISTQB** : International Software Testing Qualifications Board (certification tests)
- **Prosci Change Management Certification**

### Outils

**Gestion des risques** :
- **Risk Register templates** (Excel, Notion)
- **Outils GRC** : ServiceNow GRC, Archer, LogicGate

**Qualité et tests** :
- **SonarQube** : Analyse qualité du code
- **Selenium** : Tests automatisés web
- **JMeter** : Tests de charge
- **Postman** : Tests d'API

**Change Management IT** :
- **ServiceNow Change Management**
- **Jira Service Management**
- **Templates RFC** (multiples en ligne)

---

**Prochain chapitre** : [Partie III - Chapitre 7 — Management humain dans les projets IT](../partie_3_leadership/chapitre_07.md)

**Chapitre précédent** : [Chapitre 5 — Planification et organisation des projets](./chapitre_05.md)

**Retour à la table des matières** : [README](../README.md)

