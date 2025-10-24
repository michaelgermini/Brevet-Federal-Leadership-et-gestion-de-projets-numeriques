# Chapitre 3 : Gouvernance IT

## 🎯 Objectifs d'apprentissage

À l'issue de ce chapitre, vous serez capable de :
- Appliquer les principes de gouvernance d'entreprise au contexte IT
- Utiliser les modèles de gouvernance reconnus (COBIT, ITIL, ISO/IEC 38500)
- Mettre en place des politiques IT et assurer la conformité réglementaire
- Piloter la performance IT par les KPI et tableaux de bord

---

## 3.1 Principes de gouvernance d'entreprise appliqués à l'IT

### 3.1.1 Gouvernance d'entreprise : fondements

#### Définition de la gouvernance d'entreprise

La **gouvernance d'entreprise** (Corporate Governance) désigne l'ensemble des processus, règles, normes et institutions qui influencent la manière dont une entreprise est dirigée, administrée et contrôlée.

**Principes fondamentaux** :
- **Responsabilité** : Définition claire des rôles et responsabilités
- **Transparence** : Information claire et accessible aux parties prenantes
- **Équité** : Traitement équitable de toutes les parties prenantes
- **Redevabilité** : Obligation de rendre compte des décisions et actions

💡 **Point clé** : La gouvernance ne concerne pas le "comment faire" (management), mais le "quoi décider" et "qui décide" (direction stratégique).

#### Application à l'IT : la gouvernance IT

La **gouvernance IT** est l'application des principes de gouvernance d'entreprise au domaine des systèmes d'information.

**Définition selon ISO/IEC 38500** :
> "La gouvernance IT est le système par lequel l'utilisation actuelle et future de l'IT est dirigée et contrôlée. Elle implique l'évaluation et l'orientation de l'utilisation de l'IT pour soutenir l'organisation et le suivi de cette utilisation pour réaliser les plans."

### 3.1.2 Les trois niveaux de gouvernance IT

```
┌────────────────────────────────────────┐
│    NIVEAU STRATÉGIQUE                  │
│    Board, CODIR, Comité stratégique IT │
│    • Orientations                      │
│    • Investissements majeurs           │
│    • Contrôle et supervision           │
└───────────────┬────────────────────────┘
                │
┌───────────────▼────────────────────────┐
│    NIVEAU TACTIQUE                     │
│    IT Manager, Comité de pilotage     │
│    • Déclinaison en programmes         │
│    • Allocation des ressources         │
│    • Gestion des risques               │
└───────────────┬────────────────────────┘
                │
┌───────────────▼────────────────────────┐
│    NIVEAU OPÉRATIONNEL                 │
│    Équipes IT, Chefs de projet         │
│    • Exécution des projets             │
│    • Opérations quotidiennes           │
│    • Support et maintenance            │
└────────────────────────────────────────┘
```

### 3.1.3 Les 5 piliers de la gouvernance IT

#### 1. Alignement stratégique

**Objectif** : Garantir que l'IT soutient et étend la stratégie business.

**Questions clés** :
- L'IT est-elle alignée avec les priorités business ?
- Les investissements IT créent-ils de la valeur ?
- La stratégie IT est-elle communiquée et comprise ?

**Mécanismes** :
- Participation du DSI/IT Manager au comité de direction
- Roadmap IT alignée avec le plan stratégique
- Business case pour chaque investissement majeur

📊 **Exemple pratique : TechVision SA**

**Objectif business** : Expansion internationale (pays germanophones)

**Déclinaison IT** :
- Site web et CRM multilingues (DE, EN)
- Infrastructure cloud multi-régions (latence optimale)
- Support multidevise (CHF, EUR)
- Conformité RGPD renforcée

#### 2. Création de valeur

**Objectif** : Maximiser la valeur créée par l'IT pour l'organisation.

**Mesures de la valeur IT** :
- ROI des projets IT
- Contribution au chiffre d'affaires (ex: e-commerce)
- Gains de productivité
- Réduction des coûts
- Satisfaction des utilisateurs

🔧 **Outil** : Matrice de valeur IT

| Projet | Coût | Bénéfices financiers | Bénéfices qualitatifs | Score valeur |
|--------|------|----------------------|----------------------|--------------|
| Migration Cloud | CHF 85K | CHF 45K/an (économies) | Agilité, scalabilité | ⭐⭐⭐⭐ |
| Nouveau CRM | CHF 120K | CHF 200K/an (CA additionnel) | Satisfaction clients | ⭐⭐⭐⭐⭐ |
| Refonte Intranet | CHF 35K | CHF 8K/an (productivité) | Collaboration | ⭐⭐⭐ |

#### 3. Gestion des risques IT

**Objectif** : Identifier, évaluer et mitiger les risques IT.

**Typologie des risques IT** :
- **Risques stratégiques** : Mauvais alignement IT/Business, investissements inadéquats
- **Risques opérationnels** : Pannes, incidents, problèmes de performance
- **Risques de sécurité** : Cyberattaques, pertes de données, violations de confidentialité
- **Risques de conformité** : Non-respect des réglementations (RGPD, licences)
- **Risques projets** : Dépassements de délais/budgets, échecs de projets

**Processus de gestion des risques** :
```
1. IDENTIFICATION
   ↓
2. ÉVALUATION (probabilité x impact)
   ↓
3. TRAITEMENT (mitiger, transférer, accepter, éviter)
   ↓
4. SURVEILLANCE ET REVUE
   ↑__________________________|
```

📊 **Exemple pratique : Registre des risques IT de TechVision SA**

| ID | Risque | Prob. | Impact | Criticité | Mitigation | Owner |
|----|--------|-------|--------|-----------|------------|-------|
| R1 | Cyberattaque ransomware | Moyenne | Très élevé | **CRITIQUE** | EDR, sauvegardes, formation | IT Manager |
| R2 | Départ admin sys | Moyenne | Élevé | **ÉLEVÉE** | Documentation, backup compétence | IT Manager |
| R3 | Panne datacenter | Faible | Élevé | **MOYENNE** | Plan continuité, redondance | Admin Sys |
| R4 | Échec projet CRM | Faible | Moyen | **MOYENNE** | Méthodologie Agile, pilotage | Chef projet |
| R5 | Obsolescence ERP | Élevée | Moyen | **ÉLEVÉE** | Plan migration 2026 | IT Manager |

#### 4. Gestion des ressources IT

**Objectif** : Optimiser l'utilisation des ressources IT (humaines, financières, techniques).

**Ressources à gérer** :
- **Humaines** : Compétences, effectifs, développement
- **Financières** : Budget, investissements, optimisation des coûts
- **Techniques** : Infrastructure, licences, capacité
- **Informationnelles** : Données, connaissances, documentation

**Outils de gestion** :
- Gestion de portefeuille de projets (PPM)
- Gestion des compétences et formations
- Gestion de la capacité (Capacity Management)
- Gestion financière IT (Financial Management)

#### 5. Mesure de la performance

**Objectif** : Piloter l'IT par des indicateurs pertinents.

**Niveaux de mesure** :
- **Stratégique** : Contribution de l'IT aux objectifs business
- **Tactique** : Performance des projets et services IT
- **Opérationnel** : Disponibilité, temps de réponse, incidents

💡 **Point clé** : Ce qui se mesure s'améliore. Les KPI sont essentiels pour piloter efficacement l'IT.

*(Détails sur les KPI dans la section 3.4)*

---

## 3.2 Modèles de gouvernance : COBIT, ITIL, ISO/IEC 38500

### 3.2.1 COBIT (Control Objectives for Information and Related Technologies)

#### Présentation de COBIT

**COBIT** est un framework de gouvernance et de management IT développé par l'ISACA (Information Systems Audit and Control Association).

**Version actuelle** : COBIT 2019

**Objectif** : Fournir un cadre complet pour gouverner et gérer l'IT d'entreprise.

**Public cible** : Dirigeants, managers IT, auditeurs, régulateurs.

#### Les principes de COBIT 2019

COBIT 2019 repose sur **6 principes** :

1. **Fournir de la valeur aux parties prenantes**
2. **Approche holistique** : Vision d'ensemble du système de gouvernance
3. **Système de gouvernance dynamique** : Adaptable au contexte
4. **Distinction gouvernance / management**
5. **Adaptation au contexte de l'entreprise**
6. **Système de gouvernance de bout en bout**

#### Structure de COBIT 2019

**40 processus** organisés en **5 domaines** :

| Domaine | Processus | Focus |
|---------|-----------|-------|
| **EDM** (Evaluate, Direct, Monitor) | 5 processus | **Gouvernance** : Évaluer, orienter, surveiller |
| **APO** (Align, Plan, Organize) | 14 processus | **Planification et organisation** |
| **BAI** (Build, Acquire, Implement) | 11 processus | **Construction et implémentation** |
| **DSS** (Deliver, Service, Support) | 6 processus | **Livraison et support** |
| **MEA** (Monitor, Evaluate, Assess) | 4 processus | **Surveillance et évaluation** |

**Exemple de processus** :
- **EDM01** : Assurer la mise en place et le maintien du cadre de gouvernance
- **APO01** : Gérer le cadre de management IT
- **BAI01** : Gérer les programmes et projets
- **DSS02** : Gérer les demandes et incidents de service
- **MEA01** : Surveiller, évaluer et apprécier la performance et la conformité

#### Application pratique de COBIT

**Étapes de mise en œuvre** :

1. **Diagnostic initial** : Évaluer la maturité actuelle
2. **Définir la cible** : Déterminer le niveau de maturité souhaité
3. **Identifier les gaps** : Écarts entre actuel et cible
4. **Plan d'action** : Prioriser les améliorations
5. **Mise en œuvre** : Déployer les processus
6. **Mesure et amélioration** : Suivre les progrès

**Modèle de maturité COBIT** :
- **Niveau 0** : Inexistant - Processus non existant
- **Niveau 1** : Initial - Processus ad hoc, désorganisé
- **Niveau 2** : Reproductible - Processus suivi mais intuitif
- **Niveau 3** : Défini - Processus documenté et communiqué
- **Niveau 4** : Géré - Processus surveillé et mesuré
- **Niveau 5** : Optimisé - Processus optimisé et amélioration continue

📊 **Exemple pratique : Évaluation COBIT chez TechVision SA**

| Processus | Maturité actuelle | Maturité cible | Gap | Priorité |
|-----------|-------------------|----------------|-----|----------|
| APO01 - Management IT | Niveau 2 | Niveau 4 | -2 | Élevée |
| BAI01 - Gestion projets | Niveau 3 | Niveau 4 | -1 | Moyenne |
| DSS02 - Incidents | Niveau 3 | Niveau 4 | -1 | Élevée |
| MEA01 - Performance | Niveau 2 | Niveau 3 | -1 | Moyenne |

**Plan d'action prioritaire** :
1. Formaliser le cadre de management IT (APO01)
2. Améliorer la gestion des incidents avec ITIL (DSS02)
3. Déployer un tableau de bord de performance (MEA01)

### 3.2.2 ITIL (Information Technology Infrastructure Library)

#### Présentation d'ITIL

**ITIL** est un ensemble de bonnes pratiques pour la gestion des services IT.

**Version actuelle** : ITIL 4 (2019)

**Objectif** : Optimiser la livraison de services IT de qualité.

**Public cible** : Équipes IT, responsables de services, managers IT.

#### Le cycle de vie des services ITIL (v3)

```
      ┌──────────────────────┐
      │ Service Strategy     │ (Centre)
      └──────────────────────┘
              ↑      ↓
    ┌─────────┴──────┴──────────┐
    │                           │
┌───▼──────┐              ┌─────▼──────┐
│ Service  │              │  Service   │
│ Design   │◄────────────►│ Transition │
└───┬──────┘              └─────┬──────┘
    │                           │
    └─────────┬──────┬──────────┘
              ↓      ↑
      ┌──────────────────────┐
      │ Service Operation    │
      └──────────────────────┘
              ↓      ↑
      ┌──────────────────────┐
      │ Continual Service    │
      │ Improvement          │
      └──────────────────────┘
```

#### ITIL 4 : Le système de valeur des services (SVS)

ITIL 4 introduit une approche plus flexible et intégrée.

**Composants du SVS** :
- **Principes directeurs** (7 principes)
- **Gouvernance**
- **Chaîne de valeur des services** (6 activités)
- **Pratiques** (34 pratiques)
- **Amélioration continue**

**Les 7 principes directeurs ITIL 4** :

1. **Focalisez-vous sur la valeur** : Toute activité doit créer de la valeur
2. **Commencez où vous êtes** : Ne partez pas de zéro, valorisez l'existant
3. **Progressez itérativement avec feedback** : Approche agile et incrémentale
4. **Collaborez et promouvez la visibilité** : Transparence et travail d'équipe
5. **Pensez et travaillez de manière holistique** : Vision d'ensemble
6. **Restez simple et pratique** : Éliminer le superflu
7. **Optimisez et automatisez** : Maximiser la valeur des ressources

#### Les pratiques ITIL 4 essentielles

**Pratiques de gestion générale** (14) :
- Gestion de la stratégie
- Gestion du portefeuille
- Gestion financière
- Gestion des risques
- Etc.

**Pratiques de gestion des services** (17) :
- **Gestion des incidents** : Restaurer rapidement le service normal
- **Gestion des problèmes** : Identifier et résoudre les causes racines
- **Gestion des changements** : Contrôler le cycle de vie des changements
- **Service Desk** : Point de contact unique pour les utilisateurs
- **Gestion des niveaux de service (SLA)** : Définir et suivre les engagements
- Gestion des actifs IT
- Gestion de la configuration
- Etc.

**Pratiques de gestion technique** (3) :
- Gestion du déploiement
- Gestion de l'infrastructure et des plateformes
- Développement et gestion logicielle

#### Application pratique d'ITIL

📊 **Exemple pratique : Gestion des incidents ITIL chez TechVision SA**

**Processus de gestion des incidents** :

```
1. DÉTECTION
   ↓
2. ENREGISTREMENT (ticket)
   ↓
3. CATÉGORISATION & PRIORISATION
   ↓
4. DIAGNOSTIC & RÉSOLUTION
   ↓
5. CLÔTURE
   ↓
6. REVUE POST-INCIDENT (si majeur)
```

**Niveaux de support** :

| Niveau | Rôle | Compétences | Exemples |
|--------|------|-------------|----------|
| **N1** | Service Desk | Généralistes, scripts | Réinitialisation mot de passe, installation logiciel |
| **N2** | Support technique | Spécialistes techniques | Problèmes réseau, configuration avancée |
| **N3** | Experts / Éditeurs | Experts pointus | Bug applicatif, problème infrastructure complexe |

**SLA de résolution** :

| Priorité | Délai de réponse | Délai de résolution | Contournement | Escalade |
|----------|------------------|---------------------|---------------|----------|
| **P1 - Critique** | 15 min | 4h | 1h | Immédiate |
| **P2 - Élevée** | 1h | 8h | 4h | 4h |
| **P3 - Moyenne** | 4h | 24h | - | 24h |
| **P4 - Basse** | 1 jour | 5 jours | - | - |

**Résultats après 6 mois d'application ITIL** :
- Taux de résolution N1 : 58% → 73%
- MTTR (temps de résolution moyen) : 6,2h → 4,2h
- Satisfaction utilisateurs : 78% → 87%
- Documentation : 120 articles de base de connaissance créés

### 3.2.3 ISO/IEC 38500 : Gouvernance IT

#### Présentation de la norme ISO/IEC 38500

**ISO/IEC 38500** est une norme internationale pour la gouvernance des technologies de l'information.

**Année de publication** : 2008 (mise à jour 2015)

**Objectif** : Fournir un cadre de principes pour aider les dirigeants à gouverner l'utilisation de l'IT.

**Public cible** : Conseils d'administration, directions générales, comités d'audit.

#### Le modèle Évaluer-Orienter-Surveiller

La norme repose sur un cycle continu en 3 étapes :

```
┌──────────────────────────────────────┐
│  ÉVALUER (Evaluate)                  │
│  • Examiner l'utilisation actuelle   │
│  • Analyser les besoins futurs       │
└──────────┬───────────────────────────┘
           │
           ▼
┌──────────────────────────────────────┐
│  ORIENTER (Direct)                   │
│  • Définir les responsabilités       │
│  • Approuver les propositions        │
│  • Prioriser les investissements     │
└──────────┬───────────────────────────┘
           │
           ▼
┌──────────────────────────────────────┐
│  SURVEILLER (Monitor)                │
│  • Contrôler les performances        │
│  • Vérifier la conformité            │
│  • Mesurer les résultats             │
└──────────┬───────────────────────────┘
           │
           └───────► (retour à Évaluer)
```

#### Les 6 principes de gouvernance ISO 38500

| Principe | Description |
|----------|-------------|
| **1. Responsabilité** | Chacun comprend et accepte ses responsabilités |
| **2. Stratégie** | La stratégie IT soutient la stratégie d'entreprise |
| **3. Acquisition** | Les acquisitions IT sont faites pour de bonnes raisons, de manière appropriée |
| **4. Performance** | L'IT est adaptée aux besoins actuels et futurs |
| **5. Conformité** | L'IT respecte toutes les obligations légales et réglementaires |
| **6. Comportement humain** | L'IT respecte les personnes et leurs besoins |

#### Application pratique

✅ **Bonne pratique** : Check-list de gouvernance ISO 38500

**Responsabilité** :
- [ ] Les rôles et responsabilités IT sont clairement définis (matrice RACI)
- [ ] Un responsable IT est identifié au niveau direction
- [ ] Les responsabilités en matière de sécurité IT sont assignées

**Stratégie** :
- [ ] Une stratégie IT écrite existe et est alignée avec la stratégie business
- [ ] La stratégie IT est revue annuellement
- [ ] Les investissements IT sont priorisés selon la stratégie

**Acquisition** :
- [ ] Un processus d'acquisition IT est documenté
- [ ] Les business case sont systématiquement réalisés pour les investissements majeurs
- [ ] Les fournisseurs IT sont évalués et sélectionnés selon des critères clairs

**Performance** :
- [ ] Des KPI IT sont définis et suivis
- [ ] Un tableau de bord IT est présenté régulièrement à la direction
- [ ] La capacité IT est planifiée pour répondre aux besoins futurs

**Conformité** :
- [ ] La conformité réglementaire IT est vérifiée (RGPD, licences, etc.)
- [ ] Des audits IT réguliers sont réalisés
- [ ] Les politiques IT respectent les obligations légales

**Comportement humain** :
- [ ] Les utilisateurs sont formés à l'utilisation des outils IT
- [ ] L'impact humain est considéré dans les projets IT
- [ ] L'ergonomie et l'accessibilité sont prises en compte

### 3.2.4 Comparaison et complémentarité des frameworks

#### Tableau comparatif

| Critère | COBIT | ITIL | ISO/IEC 38500 |
|---------|-------|------|---------------|
| **Focus** | Gouvernance & management IT | Gestion des services IT | Gouvernance IT de haut niveau |
| **Public** | Managers IT, auditeurs | Équipes IT opérationnelles | Conseil d'administration, CODIR |
| **Portée** | Large (stratégie → opérations) | Services IT | Principes de gouvernance |
| **Niveau de détail** | Très détaillé (40 processus) | Détaillé (34 pratiques) | Principes de haut niveau |
| **Prescriptif** | Oui (processus définis) | Oui (pratiques définies) | Non (principes directeurs) |
| **Certification** | Oui (Foundation, Implementation) | Oui (Foundation, Practitioner, etc.) | Non |

#### Complémentarité des frameworks

💡 **Point clé** : Ces frameworks ne sont pas concurrents mais complémentaires.

**Approche intégrée recommandée** :

```
┌─────────────────────────────────────────┐
│   ISO 38500 (Principes de gouvernance)  │ ← Direction générale
└────────────────┬────────────────────────┘
                 │
┌────────────────▼────────────────────────┐
│   COBIT (Processus de gouvernance      │ ← IT Manager
│          et management IT)              │
└────────────────┬────────────────────────┘
                 │
┌────────────────▼────────────────────────┐
│   ITIL (Pratiques opérationnelles      │ ← Équipes IT
│         de gestion des services)        │
└─────────────────────────────────────────┘
```

📊 **Exemple pratique : Approche intégrée chez TechVision SA**

Sophie utilise une approche combinée :

**Niveau stratégique (ISO 38500)** :
- Présente les 6 principes au CODIR
- Utilise le modèle Évaluer-Orienter-Surveiller pour la gouvernance

**Niveau tactique (COBIT)** :
- Utilise COBIT pour structurer les processus IT
- Évalue la maturité et définit les plans de progrès

**Niveau opérationnel (ITIL)** :
- Implémente les pratiques ITIL pour la gestion des services
- Service Desk, gestion des incidents, des changements

**Résultat** : Une gouvernance cohérente de la stratégie à l'opérationnel.

---

## 3.3 Gestion des politiques IT et conformité réglementaire

### 3.3.1 Les politiques IT essentielles

Une **politique IT** est un document qui définit les règles, principes et directives pour l'utilisation et la gestion des ressources IT.

#### A. Politique de sécurité de l'information

**Objectifs** :
- Protéger la confidentialité, l'intégrité et la disponibilité des informations
- Définir les responsabilités en matière de sécurité
- Établir les règles d'utilisation des systèmes IT

**Contenu type** :
- Classification des informations (publique, interne, confidentielle, secrète)
- Gestion des accès et des mots de passe
- Utilisation acceptable des ressources IT
- Protection contre les malwares
- Sécurité physique
- Gestion des incidents de sécurité
- Sanctions en cas de non-respect

📊 **Exemple pratique : Extrait de la politique de sécurité de TechVision SA**

**3. Gestion des mots de passe**
- Longueur minimale : 12 caractères
- Complexité : majuscules, minuscules, chiffres, caractères spéciaux
- Changement : tous les 90 jours
- Interdiction de réutilisation des 5 derniers mots de passe
- Utilisation d'un gestionnaire de mots de passe recommandée (1Password)
- Authentification multi-facteurs (MFA) obligatoire pour les accès sensibles

**4. Utilisation acceptable**
- Usage professionnel prioritaire
- Usage personnel toléré dans des limites raisonnables
- Interdiction : sites illégaux, téléchargements pirates, contenus inappropriés
- Respect de la confidentialité et de la propriété intellectuelle
- Tout le trafic peut être surveillé pour des raisons de sécurité

#### B. Politique de protection des données personnelles

**Objectifs** :
- Assurer la conformité avec les réglementations (nLPD, RGPD)
- Protéger la vie privée des personnes concernées
- Définir les responsabilités en matière de protection des données

**Contenu type** :
- Principes de traitement des données personnelles
- Bases légales du traitement
- Droits des personnes concernées
- Mesures de sécurité
- Gestion des violations de données
- Transferts internationaux de données

#### C. Politique d'utilisation des équipements

**Objectifs** :
- Définir les règles d'utilisation du matériel IT
- Protéger les actifs de l'entreprise
- Responsabiliser les utilisateurs

**Contenu type** :
- Équipements fournis (PC, smartphone, tablette)
- Responsabilité de l'utilisateur (soin, sécurité)
- Usage personnel autorisé ou non
- BYOD (Bring Your Own Device) : règles et limitations
- Restitution en cas de départ
- Contrôles et audits possibles

#### D. Politique de gestion des changements

**Objectifs** :
- Minimiser les impacts négatifs des changements
- Assurer la traçabilité
- Maintenir la stabilité des systèmes

**Contenu type** :
- Définition d'un changement
- Catégories de changements (standard, normal, d'urgence)
- Processus d'approbation (Change Advisory Board)
- Planning des changements (fenêtres de maintenance)
- Tests et validation
- Procédure de rollback

#### E. Politique de sauvegarde et restauration

**Objectifs** :
- Garantir la disponibilité des données
- Permettre la restauration en cas de sinistre
- Définir les responsabilités

**Contenu type** :
- Périmètre des sauvegardes (quoi, où, quand)
- Fréquence et rétention
- Règle 3-2-1 (3 copies, 2 supports, 1 hors site)
- Tests de restauration
- Procédures de récupération
- Responsables et astreinte

🔧 **Outil** : Matrice de sauvegarde TechVision SA

| Système | Type | Fréquence | Rétention | Localisation | RPO | RTO |
|---------|------|-----------|-----------|--------------|-----|-----|
| ERP | Complète + Incrémentielle | Quotidienne | 90 jours | NAS + Azure | 24h | 4h |
| CRM (Salesforce) | Automatique Salesforce | Quotidienne | Illimitée | Cloud Salesforce | 24h | 2h |
| Fichiers serveur | Incrémentielle | Continue | 30 jours | NAS + Azure | 1h | 2h |
| Postes de travail | Image système | Mensuelle | 3 mois | NAS | 1 mois | 1 jour |

**RPO** (Recovery Point Objective) : Perte de données maximale acceptable
**RTO** (Recovery Time Objective) : Temps de restauration maximal acceptable

### 3.3.2 Conformité réglementaire

#### A. Protection des données en Suisse : nLPD

**nLPD** : Nouvelle Loi fédérale sur la Protection des Données (en vigueur depuis septembre 2023)

**Principes clés** :
- **Licéité** : Traitement conforme à la loi
- **Bonne foi** : Traitement loyal et transparent
- **Proportionnalité** : Données limitées au nécessaire
- **Finalité** : Traitement pour des buts déterminés
- **Exactitude** : Données correctes et à jour
- **Sécurité** : Mesures techniques et organisationnelles appropriées

**Droits des personnes** :
- Droit d'accès
- Droit de rectification
- Droit d'effacement
- Droit à la portabilité
- Droit d'opposition

**Obligations des responsables de traitement** :
- Tenir un registre des activités de traitement
- Réaliser une analyse d'impact (si risque élevé)
- Notifier les violations de données (dans les 72h)
- Désigner un conseiller à la protection des données (si nécessaire)

**Sanctions** : Amendes jusqu'à CHF 250'000 (personnes physiques)

#### B. RGPD (Règlement Général sur la Protection des Données)

**Applicabilité en Suisse** :
- Directement applicable si l'entreprise traite des données de résidents UE
- Très similaire à la nLPD (harmonisation)

**Différences notables avec nLPD** :
- Amendes plus élevées (jusqu'à 4% du CA mondial ou €20M)
- Délégué à la protection des données (DPO) obligatoire dans plus de cas
- Portée extraterritoriale plus large

📊 **Exemple pratique : Conformité chez TechVision SA**

TechVision a des clients en Suisse, Allemagne et Autriche → soumise à nLPD et RGPD.

**Actions de mise en conformité (2023-2024)** :
1. **Audit des traitements de données** : Cartographie complète
2. **Registre des traitements** : Document Excel puis outil GRC
3. **Analyse d'impact (AIPD)** : Pour le CRM et l'application métier
4. **Mise à jour des politiques** : Politique de confidentialité, mentions légales
5. **Contrats DPA** : Data Processing Agreements avec fournisseurs cloud
6. **Formation du personnel** : 2h de formation obligatoire pour tous
7. **Procédure de gestion des violations** : Process et template de notification
8. **Conseiller à la protection des données** : Mandat externe (avocat spécialisé)

**Investissement total** : CHF 42'000
**Coût annuel récurrent** : CHF 8'000 (conseiller externe + outils)

#### C. Autres réglementations applicables

**Licences logicielles** :
- Respect des termes de licence (nombre d'utilisateurs, usage)
- Audits éditeurs (Microsoft, Oracle, SAP)
- Gestion des licences (SAM - Software Asset Management)

**Propriété intellectuelle** :
- Copyright et droits d'auteur
- Brevets
- Marques

**Archivage légal** :
- Conservation des documents comptables (10 ans en Suisse)
- Archives emails (selon secteur et réglementation)
- Destruction sécurisée après expiration

**Secteurs régulés** :
- **Santé** : LPD santé, secret médical
- **Finance** : FINMA, lutte contre le blanchiment
- **Industrie** : ISO 9001, ISO 14001

### 3.3.3 Mise en œuvre de la conformité

#### Processus de gestion de la conformité

```
1. IDENTIFIER les réglementations applicables
   ↓
2. ÉVALUER le niveau de conformité actuel (gap analysis)
   ↓
3. PLANIFIER les actions de mise en conformité
   ↓
4. METTRE EN ŒUVRE les actions
   ↓
5. SURVEILLER et AUDITER la conformité
   ↓
6. AMÉLIORER continuellement
   ↑__________________________|
```

#### Outils et solutions

**GRC (Governance, Risk, Compliance)** :
- Outils intégrés de gestion de la gouvernance, des risques et de la conformité
- Exemples : OneTrust, LogicGate, ServiceNow GRC, Microsoft Compliance Manager

**Fonctionnalités clés** :
- Registre des réglementations
- Évaluation de conformité
- Plans d'action et suivi
- Gestion des risques
- Audits et rapports
- Alertes et notifications

✅ **Bonne pratique** : Check-list annuelle de conformité IT

- [ ] Revue des politiques IT (mise à jour si nécessaire)
- [ ] Audit des licences logicielles (conformité éditeurs)
- [ ] Revue du registre des traitements de données (nLPD/RGPD)
- [ ] Tests de restauration des sauvegardes
- [ ] Audit de sécurité (vulnérabilités, patchs)
- [ ] Revue des accès privilégiés (principe du moindre privilège)
- [ ] Formation sensibilisation sécurité/RGPD du personnel
- [ ] Revue des contrats fournisseurs (DPA, SLA)
- [ ] Test du plan de continuité d'activité (PCA)
- [ ] Évaluation des risques IT (registre des risques)

---

## 3.4 Pilotage de la performance (KPI, tableaux de bord)

### 3.4.1 Les indicateurs de performance IT (KPI)

#### Qu'est-ce qu'un KPI ?

Un **KPI** (Key Performance Indicator) est un indicateur mesurable qui permet d'évaluer la performance d'une activité par rapport à un objectif.

**Caractéristiques d'un bon KPI (critères SMART)** :
- **Spécifique** : Clair et précis
- **Mesurable** : Quantifiable
- **Atteignable** : Réaliste
- **Relevant** : Pertinent pour l'objectif
- **Temporel** : Défini dans le temps

#### Typologie des KPI IT

**KPI stratégiques** :
- Contribution de l'IT au CA (ex: ventes e-commerce)
- ROI des investissements IT
- Part du budget IT / CA (benchmarking)
- Satisfaction globale IT des métiers
- Maturité IT (selon COBIT)

**KPI tactiques** :
- Taux de succès des projets IT (délai, budget, qualité)
- Utilisation des applications (adoption)
- Coût par utilisateur IT
- Time-to-market des nouveaux services

**KPI opérationnels** :
- Disponibilité des systèmes (uptime)
- Temps de réponse des applications
- Nombre d'incidents et temps de résolution (MTTR)
- Taux de résolution au premier contact (FCR)
- Respect des SLA

### 3.4.2 Définir les KPI pertinents

#### Méthode de sélection des KPI

**Étape 1 : Aligner avec la stratégie**
- Partir des objectifs stratégiques de l'entreprise et de l'IT
- Identifier les facteurs clés de succès (CSF - Critical Success Factors)
- Dériver les KPI des CSF

**Étape 2 : Limiter le nombre**
- Maximum 15-20 KPI (risque de "KPI fatigue")
- Prioriser les plus impactants (règle des 80/20)
- Équilibrer les différentes dimensions (balanced scorecard)

**Étape 3 : Définir précisément**
- Formule de calcul
- Source des données
- Fréquence de mesure
- Cible et seuils (vert/orange/rouge)
- Responsable du KPI

📊 **Exemple pratique : Fiche KPI - Disponibilité ERP**

| Élément | Description |
|---------|-------------|
| **Nom** | Taux de disponibilité ERP Odoo |
| **Objectif** | Garantir la disponibilité du système critique pour les opérations |
| **Formule** | (Temps total - Temps d'arrêt) / Temps total × 100 |
| **Source** | Outil de monitoring (Zabbix) |
| **Fréquence** | Mensuelle |
| **Cible** | ≥ 99,5% |
| **Seuils** | 🟢 ≥99,5% │ 🟡 99-99,4% │ 🔴 <99% |
| **Responsable** | Marc Durand (Admin Sys) |
| **Période exclusion** | Maintenances planifiées |

### 3.4.3 Les familles de KPI IT

#### A. KPI de disponibilité et fiabilité

| KPI | Définition | Formule | Cible type |
|-----|------------|---------|------------|
| **Uptime** | Disponibilité du système | (Temps actif / Temps total) × 100 | >99% |
| **MTBF** (Mean Time Between Failures) | Temps moyen entre pannes | Temps total / Nombre de pannes | >720h (1 mois) |
| **MTTR** (Mean Time To Repair) | Temps moyen de réparation | Σ temps de réparation / Nombre de pannes | <4h |
| **MTRS** (Mean Time To Restore Service) | Temps moyen de restauration du service | Σ temps de restauration / Nombre d'incidents | <2h |

#### B. KPI de performance

| KPI | Définition | Cible type |
|-----|------------|------------|
| **Temps de réponse** | Temps moyen de réponse d'une application | <3s (web), <1s (interne) |
| **Throughput** | Nombre de transactions par seconde | Selon dimensionnement |
| **Utilisation ressources** | CPU, RAM, disque, réseau | <70% (moyenne) |
| **Taux d'erreur** | % de transactions en erreur | <1% |

#### C. KPI de support et service

| KPI | Définition | Formule | Cible type |
|-----|------------|---------|------------|
| **FCR** (First Call Resolution) | Résolution au premier contact | Incidents résolus N1 / Total incidents | >70% |
| **Satisfaction utilisateurs** | Score de satisfaction | Enquête post-incident | >85% |
| **Volume de tickets** | Nombre de tickets par période | Comptage | Stable ou ↓ |
| **Respect des SLA** | % de respect des délais SLA | Tickets dans SLA / Total tickets | >95% |

#### D. KPI de projets

| KPI | Définition | Formule | Cible type |
|-----|------------|---------|------------|
| **Respect délais** | % de projets livrés à temps | Projets à l'heure / Total projets | >80% |
| **Respect budget** | % de projets dans le budget | Projets dans budget / Total projets | >85% |
| **Taux de succès** | % de projets réussis (ROI atteint) | Projets réussis / Total projets | >75% |
| **Vélocité** | Vitesse de développement (Agile) | Story points par sprint | Stable ou ↑ |

#### E. KPI de sécurité

| KPI | Définition | Cible type |
|-----|------------|------------|
| **Vulnérabilités critiques** | Nombre de vulnérabilités critiques ouvertes | 0 |
| **Temps de patch** | Délai moyen de déploiement des patchs critiques | <48h |
| **Incidents de sécurité** | Nombre d'incidents de sécurité avérés | 0 |
| **Taux de phishing** | % d'utilisateurs ayant cliqué sur un phishing test | <5% |

#### F. KPI financiers

| KPI | Définition | Cible type |
|-----|------------|------------|
| **Budget IT / CA** | Part du budget IT dans le CA | 3-8% selon secteur |
| **Coût par utilisateur** | Budget IT / Nombre d'utilisateurs | CHF 5'000-15'000/an |
| **ROI projets IT** | Retour sur investissement des projets | >15% |
| **Écart budgétaire** | Écart entre budget et réel | ±5% |

### 3.4.4 Tableaux de bord IT

#### Les niveaux de tableaux de bord

**Tableau de bord stratégique (pour la direction)** :
- Fréquence : Mensuelle ou trimestrielle
- Contenu : KPI stratégiques, projets majeurs, risques critiques
- Format : Synthétique (1-2 pages), orienté business

**Tableau de bord tactique (pour l'IT Manager)** :
- Fréquence : Hebdomadaire ou mensuelle
- Contenu : KPI tactiques et opérationnels, avancement projets, incidents majeurs
- Format : Détaillé (5-10 pages), tableaux et graphiques

**Tableau de bord opérationnel (pour l'équipe IT)** :
- Fréquence : Quotidienne ou temps réel
- Contenu : Métriques techniques, monitoring, tickets en cours
- Format : Dashboards visuels, alertes

#### Structure d'un tableau de bord efficace

✅ **Bonnes pratiques** :

1. **Visualisation claire** :
   - Utiliser des graphiques adaptés (jauge, courbe, barre, camembert)
   - Code couleur (🟢 🟡 🔴) pour identifier rapidement les problèmes
   - Éviter la surcharge d'information

2. **Storytelling** :
   - Raconter une histoire cohérente
   - Mettre en avant les messages clés
   - Commencer par l'essentiel (pyramide inversée)

3. **Actionnable** :
   - Chaque indicateur doit mener à une action
   - Indiquer les tendances (↗ ↘ →)
   - Mentionner les actions correctives en cours

4. **Contextualisé** :
   - Comparer avec la période précédente
   - Comparer avec la cible
   - Expliquer les écarts significatifs

📊 **Exemple pratique : Tableau de bord mensuel IT de TechVision SA (novembre 2025)**

---

**TABLEAU DE BORD IT - NOVEMBRE 2025**

**🎯 Synthèse executive**
- Disponibilité globale : 99,4% (🟡 cible 99,5%)
- 3 projets en cours, tous en statut vert
- 1 incident majeur résolu (panne serveur mail - 2h d'indisponibilité)
- Budget IT : -2% vs prévisionnel (🟢)

---

**📊 Disponibilité et performance**

| Système | Nov 2025 | Oct 2025 | Cible | Statut | Commentaire |
|---------|----------|----------|-------|--------|-------------|
| ERP Odoo | 99,7% ↗ | 98,9% | 99,5% | 🟢 | Amélioration post-upgrade |
| CRM Salesforce | 99,9% → | 99,9% | 99% | 🟢 | Excellent |
| Site web | 99,1% ↘ | 99,6% | 99% | 🟡 | Incident DDoS (30 min) |
| Messagerie | 98,2% ↘ | 99,8% | 99% | 🟡 | Panne serveur (2h) - Action: migration Exchange→M365 planifiée Q1 2026 |

---

**🎫 Support utilisateurs**

| Indicateur | Nov 2025 | Oct 2025 | Cible | Statut |
|------------|----------|----------|-------|--------|
| Tickets traités | 142 | 127 | - | ↗ |
| MTTR | 3,8h ↓ | 4,2h | <4h | 🟢 |
| Résolution N1 | 75% ↗ | 73% | >70% | 🟢 |
| Satisfaction | 89% ↗ | 87% | >85% | 🟢 |

**Commentaire** : Excellente performance du support. Base de connaissances enrichie (15 nouveaux articles).

---

**🚀 Projets en cours**

| Projet | Avancement | Budget | Délai | Statut | Prochaine étape |
|--------|------------|--------|-------|--------|-----------------|
| Migration Cloud Azure | 75% | ✅ | ✅ | 🟢 | Migration base de données (dec) |
| Déploiement CRM Salesforce | 25% | ✅ | ✅ | 🟢 | Formation utilisateurs (dec) |
| Refonte Intranet SharePoint | 10% | ✅ | ✅ | 🟢 | Ateliers design (dec) |

---

**⚠️ Risques et incidents**

- **1 incident majeur** : Panne serveur messagerie (2h) - Cause: disque dur défaillant - Action: remplacement effectué + accélération migration M365
- **2 risques élevés** :
  - Départ possible admin sys (discussions en cours pour rétention)
  - Cybermenace accrue (ransomware) - Formation sensibilisation planifiée Q1

---

**💰 Finance**

- **Dépenses nov 2025** : CHF 87'400
- **Budget mensuel** : CHF 89'000
- **Écart** : -1,8% (🟢)
- **Cumul annuel** : CHF 953'000 / CHF 1'068'000 (budget 2025)
- **Projection fin d'année** : CHF 1'045'000 (-2% vs budget)

**Commentaire** : Économie grâce à la renégociation contrat Microsoft.

---

**📈 Tendances et actions**

✅ **Points positifs** :
- Performance support en hausse continue
- Projets dans les délais et budgets
- Maîtrise des coûts

⚠️ **Points d'attention** :
- Disponibilité messagerie - Migration M365 prioritaire
- Gestion des compétences - Plan de backup admin sys

🎯 **Actions du mois prochain** :
- Finaliser migration bases de données Azure
- Lancer formation Salesforce
- Planifier migration Exchange→Microsoft 365
- Réunion rétention admin sys

---

#### Outils de création de tableaux de bord

**Outils de Business Intelligence** :
- **Microsoft Power BI** : Intégration Microsoft, facile à prendre en main
- **Tableau** : Visualisations avancées, orienté data analysts
- **Qlik Sense** : Exploration associative des données
- **Looker (Google)** : Orienté cloud, data modeling

**Outils de monitoring IT** :
- **Grafana** : Open source, dashboards techniques
- **Datadog** : APM et infrastructure, dashboards prêts à l'emploi
- **Splunk** : Logs et événements, SIEM
- **ELK Stack (Kibana)** : Visualisation de logs

**Outils généralistes** :
- **Excel / Google Sheets** : Simple et accessible
- **Google Data Studio** : Gratuit, intégration Google Workspace
- **Notion / Confluence** : Documentation et rapports

📊 **Exemple pratique : Choix d'outil chez TechVision SA**

**Besoins** :
- Tableau de bord stratégique pour le CODIR
- Dashboards techniques pour l'équipe IT
- Budget limité

**Solution adoptée** :
- **Power BI** pour le tableau de bord direction (licence incluse dans M365)
- **Grafana** (open source) pour les dashboards techniques
- **Excel** pour les rapports détaillés ponctuels

**Coût** : CHF 0 (licences déjà détenues) + temps de développement interne

---

## 💡 Points clés à retenir

1. **Gouvernance ≠ Management** : La gouvernance définit les orientations (quoi, qui), le management exécute (comment)

2. **3 frameworks complémentaires** : ISO 38500 (principes), COBIT (processus), ITIL (pratiques opérationnelles)

3. **5 piliers de gouvernance IT** : Alignement stratégique, Création de valeur, Gestion des risques, Gestion des ressources, Mesure de la performance

4. **Politiques IT essentielles** : Sécurité, Protection des données, Utilisation des équipements, Changements, Sauvegardes

5. **Conformité prioritaire** : nLPD/RGPD (protection des données), licences logicielles, archivage légal

6. **KPI SMART** : Spécifiques, Mesurables, Atteignables, Relevants, Temporels - maximum 15-20 KPI

7. **Tableaux de bord à 3 niveaux** : Stratégique (direction), Tactique (IT Manager), Opérationnel (équipe IT)

---

## 📝 Exercices d'application

### Exercice 1 : Évaluation de maturité COBIT

**Consigne** : Évaluez la maturité de votre organisation sur 5 processus COBIT clés.

Processus à évaluer (échelle 0-5) :
1. **APO01** - Gérer le cadre de management IT
2. **BAI01** - Gérer les programmes et projets
3. **DSS02** - Gérer les demandes et incidents de service
4. **DSS05** - Gérer la sécurité IT
5. **MEA01** - Surveiller, évaluer et apprécier la performance

Pour chaque processus :
- Décrivez brièvement la situation actuelle
- Attribuez un niveau de maturité (0-5)
- Identifiez 3 actions d'amélioration prioritaires
- Définissez le niveau de maturité cible à 2 ans

### Exercice 2 : Création d'une politique IT

**Contexte** : Vous êtes IT Manager d'une PME de 80 personnes qui n'a pas encore de politique de sécurité formelle.

**Consigne** : Rédigez une politique de sécurité IT (4-6 pages) comprenant :
1. Introduction et objectifs
2. Portée et applicabilité
3. Gestion des mots de passe et authentification
4. Utilisation acceptable des ressources IT
5. Sécurité des postes de travail
6. Gestion des incidents de sécurité
7. Responsabilités
8. Sanctions et non-conformité

**Livrables** :
- Document de politique (format adapté à votre entreprise)
- Plan de communication et déploiement
- Quiz de validation de compréhension (10 questions)

### Exercice 3 : Tableau de bord IT

**Consigne** : Concevez le tableau de bord IT mensuel pour la direction de TechVision SA.

1. **Sélectionnez 10 KPI pertinents** répartis en :
   - Disponibilité et performance (3 KPI)
   - Support et satisfaction (2 KPI)
   - Projets (2 KPI)
   - Sécurité (2 KPI)
   - Finance (1 KPI)

2. **Pour chaque KPI, définissez** :
   - Formule de calcul
   - Cible
   - Seuils (vert/orange/rouge)

3. **Créez une maquette** du tableau de bord (format PowerPoint ou Excel)

4. **Simulez les données** de novembre 2025 et rédigez le commentaire d'analyse

### Exercice 4 : Analyse de conformité RGPD

**Contexte** : TechVision SA traite les données suivantes :
- Données clients (nom, email, entreprise, historique achats)
- Données employés (RH, paie, évaluations)
- Données prospects (formulaires web, emails marketing)

**Questions** :
1. Listez les traitements de données personnelles et leurs bases légales
2. Identifiez les risques de non-conformité RGPD/nLPD
3. Proposez 10 actions de mise en conformité prioritaires
4. Estimez le budget et les ressources nécessaires
5. Rédigez une procédure de gestion d'une violation de données

---

## 📖 Pour aller plus loin

### Lectures recommandées

- **"COBIT 2019 Framework: Introduction and Methodology"** - ISACA
- **"ITIL 4: The Basics"** - Axelos
- **"ISO/IEC 38500 Corporate Governance of IT"** - ISO
- **"Measuring and Managing Information Risk"** - Jack Freund et Jack Jones

### Certifications

- **COBIT 5 Foundation** ou **COBIT 2019 Foundation** (ISACA)
- **ITIL 4 Foundation** (Axelos/PeopleCert)
- **CGEIT** (Certified in the Governance of Enterprise IT) - ISACA
- **CISM** (Certified Information Security Manager) - ISACA

### Ressources en ligne

- **ISACA Knowledge Center** : Articles et guides COBIT
- **ITIL Official Website** : Documentation ITIL 4
- **ISO.org** : Normes ISO/IEC IT
- **CNIL** et **PFPDT** : Guides pratiques RGPD et nLPD

---

**Prochain chapitre** : [Partie II - Chapitre 4 — Méthodologies de gestion de projet](../partie_2_gestion_projets/chapitre_04.md)

**Chapitre précédent** : [Chapitre 2 — Les systèmes d'information](./chapitre_02.md)

**Retour à la table des matières** : [README](../README.md)

