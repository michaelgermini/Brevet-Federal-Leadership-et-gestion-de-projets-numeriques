# Chapitre 11 : Budgétisation et contrôle des coûts

## 🎯 Objectifs d'apprentissage

À l'issue de ce chapitre, vous serez capable de :
- Élaborer un budget IT complet et structuré
- Utiliser les outils de contrôle de gestion IT
- Optimiser les coûts IT (FinOps et rationalisation)
- Suivre la rentabilité et créer des tableaux de bord financiers

---

## 11.1 Élaboration du budget IT

### 11.1.1 Structure du budget IT

#### Les deux grandes catégories

**CAPEX (Capital Expenditure)** :
- Investissements durables (>1 an)
- Amortis sur plusieurs années
- Exemples : Serveurs, licences perpétuelles, développements sur-mesure

**OPEX (Operational Expenditure)** :
- Dépenses de fonctionnement (récurrentes)
- Passées en charges immédiatement
- Exemples : Abonnements SaaS, maintenance, salaires, électricité

💡 **Point clé** : Tendance actuelle = CAPEX → OPEX (cloud, SaaS) pour plus de flexibilité

#### Postes budgétaires types

🔧 **Outil** : Structure de budget IT

| Catégorie | Poste | Type | % typical |
|-----------|-------|------|-----------|
| **Personnel** | Salaires équipe IT interne | OPEX | 40-50% |
| | Formations | OPEX | 2-3% |
| | Recrutement | OPEX | 1-2% |
| **Infrastructure** | Serveurs, stockage, réseau | CAPEX | 10-15% |
| | Cloud (IaaS, PaaS) | OPEX | 10-20% |
| | Maintenance matérielle | OPEX | 3-5% |
| **Logiciels** | Licences perpétuelles | CAPEX | 5-10% |
| | Abonnements SaaS | OPEX | 10-15% |
| | Développements sur-mesure | CAPEX | 5-10% |
| **Télécommunications** | Internet, téléphonie | OPEX | 2-3% |
| **Sécurité** | Outils cybersécurité | OPEX | 5-8% |
| | Audits, pentests | OPEX | 1-2% |
| **Projets** | Projets de transformation | CAPEX/OPEX | 10-15% |
| **Prestations externes** | Consultants, freelances | OPEX | 5-10% |
| **Autres** | Support, fournitures | OPEX | 2-3% |

📊 **Exemple pratique : Budget IT TechVision SA 2025**

**Chiffre d'affaires** : CHF 24M
**Budget IT** : CHF 1'200K (5% du CA - benchmark PME)

| Catégorie | Détail | Montant | % |
|-----------|--------|---------|---|
| **Personnel interne** | 5 personnes (Sophie, Marc, Lucas, Sarah, Kevin) | CHF 600K | 50% |
| **Formations** | Certifications, conférences, e-learning | CHF 22K | 1,8% |
| **Infrastructure cloud** | Azure (VMs, stockage, bases de données) | CHF 150K | 12,5% |
| **Matériel** | Renouvellement postes de travail (15/an) | CHF 45K | 3,8% |
| **Licences SaaS** | Microsoft 365, Salesforce, outils divers | CHF 120K | 10% |
| **Sécurité** | EDR, SIEM externalisé, firewall | CHF 50K | 4,2% |
| **Télécommunications** | Internet, mobile, VPN | CHF 30K | 2,5% |
| **Projets** | Refonte architecture, nouveaux développements | CHF 120K | 10% |
| **Prestations externes** | Consultants, freelances (ponctuel) | CHF 50K | 4,2% |
| **Divers** | Support éditeurs, imprévus | CHF 13K | 1% |
| **TOTAL** | | **CHF 1'200K** | **100%** |

**Répartition CAPEX/OPEX** :
- **CAPEX** : CHF 165K (14%) - Matériel + Licences perpétuelles + Développements
- **OPEX** : CHF 1'035K (86%) - Salaires + Cloud + SaaS + Maintenance

### 11.1.2 Processus d'élaboration du budget

#### Les 6 étapes

**1. Analyse de l'historique (N-1, N-2)**
- Réalisé vs budgété
- Tendances
- Écarts significatifs

**2. Recueil des besoins métier**
- Nouveaux projets prévus
- Évolution des effectifs
- Nouvelles réglementations

**3. Proposition budgétaire IT**
- Budget run (maintien en conditions opérationnelles)
- Budget build (projets de transformation)
- Hypothèses et justifications

**4. Négociation avec la direction**
- Présentation du budget au CODIR/CFO
- Justification ROI des investissements
- Arbitrages et ajustements

**5. Validation**
- Budget approuvé et figé
- Communication à l'équipe IT

**6. Suivi mensuel/trimestriel**
- Réalisé vs budget
- Analyse des écarts
- Actions correctives si nécessaire

📊 **Exemple pratique : Négociation budget TechVision SA**

**Budget demandé par Sophie** : CHF 1'350K

**Contre-proposition CFO** : CHF 1'100K (réduction de CHF 250K)

**Négociation** :

| Poste | Demandé | Proposé CFO | Justification Sophie | Décision finale |
|-------|---------|-------------|----------------------|-----------------|
| Personnel | CHF 650K | CHF 600K | Recrutement data scientist (CHF 50K) | ❌ CHF 600K (report recrutement 2026) |
| Projets | CHF 180K | CHF 120K | 3 projets critiques | ✅ CHF 150K (abandon projet intranet) |
| Cloud | CHF 150K | CHF 120K | Migration en cours, volumétrie croissante | ✅ CHF 150K (CFO convaincu par ROI) |
| Formations | CHF 35K | CHF 20K | Montée compétences Cloud+IA | ✅ CHF 25K (certifications prioritaires) |
| Sécurité | CHF 75K | CHF 50K | SIEM externalisé (obligation) | ✅ CHF 65K (négociation fournisseur) |

**Budget final approuvé** : CHF 1'200K (compromis)

### 11.1.3 Benchmark et ratios IT

#### Budget IT en % du CA

**Benchmark par secteur** :

| Secteur | Budget IT / CA | Commentaire |
|---------|----------------|-------------|
| **Services financiers** | 7-10% | IT = cœur de métier |
| **Télécommunications** | 8-12% | Infrastructure intensive |
| **E-commerce** | 5-8% | IT critique pour le business |
| **Industrie** | 3-5% | IT support, pas cœur de métier |
| **Distribution** | 2-4% | IT encore souvent vue comme support |
| **Santé** | 3-5% | Digitalisation en cours |
| **Administration publique** | 4-6% | Transformation digitale |

💡 **Point clé** : TechVision SA (5%) est dans la moyenne pour une entreprise de services B2B.

#### Autres ratios

**Coût IT par employé** :
```
Coût IT par employé = Budget IT / Nombre d'employés

TechVision : CHF 1'200K / 150 employés = CHF 8'000/employé/an
Benchmark PME suisse : CHF 6'000 - CHF 12'000/employé/an
```

**Répartition Run vs Build** :
- **Run** (maintenir) : 60-70% du budget
- **Build** (innover) : 30-40% du budget

TechVision : Run 70% (CHF 840K), Build 30% (CHF 360K) → Conforme

---

## 11.2 Outils de contrôle de gestion IT

### 11.2.1 Suivi budgétaire mensuel

#### Tableau de bord budgétaire

🔧 **Outil** : Reporting budgétaire mensuel (exemple novembre 2025)

| Poste | Budget annuel | Budget cumulé (11 mois) | Réalisé cumulé | Écart | % réalisé | Projection fin d'année |
|-------|---------------|--------------------------|----------------|-------|-----------|------------------------|
| Personnel | CHF 600K | CHF 550K | CHF 545K | -CHF 5K | 91% | CHF 595K |
| Cloud | CHF 150K | CHF 138K | CHF 152K | +CHF 14K | 101% | CHF 165K ⚠️ |
| SaaS | CHF 120K | CHF 110K | CHF 108K | -CHF 2K | 90% | CHF 118K |
| Projets | CHF 150K | CHF 138K | CHF 125K | -CHF 13K | 83% | CHF 140K |
| Sécurité | CHF 65K | CHF 60K | CHF 58K | -CHF 2K | 89% | CHF 63K |
| Autres | CHF 115K | CHF 106K | CHF 102K | -CHF 4K | 89% | CHF 111K |
| **TOTAL** | **CHF 1'200K** | **CHF 1'102K** | **CHF 1'090K** | **-CHF 12K** | **91%** | **CHF 1'192K** ✅ |

**Analyse** :
- ✅ **Conforme globalement** : -CHF 12K à fin novembre
- ⚠️ **Attention Cloud** : Dépassement de CHF 14K → Projection CHF 165K (vs CHF 150K budgété)
  - **Cause** : Volumétrie supérieure à prévu (succès migration)
  - **Action** : Optimisation FinOps (arrêt ressources dev/test le soir)
- ✅ **Sous-consommation Projets** : Retard projet refonte architecture (ressources)
  - **Action** : Report CHF 10K sur 2026

### 11.2.2 Analyse des écarts

#### Méthode d'analyse

**Pour chaque écart significatif (>10%)** :

1. **Identifier la cause** : Volume, prix, périmètre, timing ?
2. **Évaluer l'impact** : Ponctuel ou récurrent ? Risque de dépassement annuel ?
3. **Actions correctives** : Que faire pour corriger ? Ou demander budget complémentaire ?

📊 **Exemple pratique : Analyse écart Cloud**

**Écart** : +CHF 14K sur 11 mois (+ 10% vs budget)

**Analyse des causes** :

| Cause | Impact | % de l'écart |
|-------|--------|--------------|
| **Volumétrie VM supérieure** | +CHF 8K | 57% |
| Migration réussie → Plus de services migrés que prévu | | |
| **Environnements de test non arrêtés** | +CHF 4K | 29% |
| Dev/test tournent 24/7 au lieu d'heures ouvrées | | |
| **Stockage sous-estimé** | +CHF 2K | 14% |
| Croissance données plus rapide | | |

**Actions** :
1. ✅ **Auto-shutdown dev/test** (économie : CHF 4K/an) → Implémenté
2. ✅ **Right-sizing 3 VMs** (économie : CHF 3K/an) → Fait
3. 🔄 **Lifecycle policy stockage** (archive données anciennes) → En cours
4. 💬 **Demande budget complémentaire** CHF 10K pour 2025 → Validée

**Résultat** : Écart réduit à +CHF 5K projeté (acceptable)

### 11.2.3 TCO (Total Cost of Ownership)

#### Définition

**TCO** : Coût total de possession d'un actif IT sur toute sa durée de vie (acquisition + exploitation + fin de vie).

**Formule** :
```
TCO = Coût d'acquisition + Coûts opérationnels (n années) + Coût de décommissionnement
```

#### Calcul du TCO

📊 **Exemple pratique : TCO serveur physique vs Cloud (3 ans)**

**Option A : Serveur physique on-premise**

| Poste | Année 1 | Année 2 | Année 3 | Total 3 ans |
|-------|---------|---------|---------|-------------|
| **Acquisition** | | | | |
| Serveur Dell PowerEdge | CHF 15'000 | - | - | CHF 15'000 |
| Installation, config | CHF 2'000 | - | - | CHF 2'000 |
| **Exploitation** | | | | |
| Électricité (1'500W) | CHF 2'000 | CHF 2'000 | CHF 2'000 | CHF 6'000 |
| Climatisation | CHF 1'000 | CHF 1'000 | CHF 1'000 | CHF 3'000 |
| Maintenance HW | CHF 1'500 | CHF 1'500 | CHF 1'500 | CHF 4'500 |
| Licences Windows Server | CHF 1'200 | CHF 1'200 | CHF 1'200 | CHF 3'600 |
| Personnel (maintenance) | CHF 3'000 | CHF 3'000 | CHF 3'000 | CHF 9'000 |
| **Fin de vie** | | | | |
| Décommissionnement | - | - | CHF 500 | CHF 500 |
| **TOTAL** | **CHF 25'700** | **CHF 8'700** | **CHF 9'200** | **CHF 43'600** |

**Option B : VM Cloud Azure**

| Poste | Année 1 | Année 2 | Année 3 | Total 3 ans |
|-------|---------|---------|---------|-------------|
| VM Standard D4s v5 | CHF 12'000 | CHF 12'000 | CHF 12'000 | CHF 36'000 |
| Stockage (1 TB) | CHF 1'200 | CHF 1'200 | CHF 1'200 | CHF 3'600 |
| Sauvegardes Azure | CHF 600 | CHF 600 | CHF 600 | CHF 1'800 |
| Monitoring | CHF 300 | CHF 300 | CHF 300 | CHF 900 |
| Personnel (gestion) | CHF 1'000 | CHF 1'000 | CHF 1'000 | CHF 3'000 |
| **TOTAL** | **CHF 15'100** | **CHF 15'100** | **CHF 15'100** | **CHF 45'300** |

**Comparaison** :

| Critère | On-premise | Cloud Azure | Gagnant |
|---------|------------|-------------|---------|
| **TCO 3 ans** | CHF 43'600 | CHF 45'300 | On-premise (-3,8%) |
| **Investissement initial** | CHF 17'000 | CHF 0 | ✅ Cloud |
| **Coûts annuels** | CHF 8'700-9'200 | CHF 15'100 | On-premise |
| **Scalabilité** | Limitée | ✅ Immédiate | ✅ Cloud |
| **Haute disponibilité** | 98% (1 serveur) | ✅ 99,95% (SLA) | ✅ Cloud |
| **Maintenance** | ✅ À charge | Gérée par Azure | ✅ Cloud |
| **Flexibilité** | Faible (HW figé 5 ans) | ✅ Élevée | ✅ Cloud |

**Décision** : ✅ **Cloud** malgré TCO légèrement supérieur (+3,8%)

**Justification** : Bénéfices qualitatifs (scalabilité, HA, pas d'investissement, agilité) > Économie marginale on-premise

💡 **Point clé** : Le TCO ne doit pas être le seul critère ! Intégrer les bénéfices qualitatifs.

---

## 11.3 Optimisation des coûts : FinOps et rationalisation

### 11.3.1 FinOps (Financial Operations)

#### Principes FinOps appliqués

**1. Visibilité (Inform)** :
- Dashboards de coûts en temps réel
- Allocation par projet / équipe / environnement
- Tagging des ressources (Project: CRM, Environment: Prod)

**2. Optimisation (Optimize)** :
- Right-sizing (dimensionner correctement)
- Reserved Instances / Savings Plans
- Spot Instances (charges non-critiques)
- Auto-shutdown (dev/test)

**3. Gouvernance (Operate)** :
- Politiques d'utilisation (qui peut créer quoi ?)
- Budgets et alertes par équipe
- Validation coûts avant déploiement (FinOps gate)

#### Tableau de classification des économies FinOps

| Catégorie | Économie typique | Effort | Délai réalisation | KPI suivi |
|-----------|------------------|--------|-------------------|-----------|
| **Auto-shutdown** | 50-70% (dev/test) | Faible | 1-2 semaines | % ressources éteintes |
| **Right-sizing** | 20-40% | Moyen | 2-4 semaines | % VMs sur-dimensionnées |
| **Reserved Instances** | 30-50% | Faible | 1 mois | % couverture RI |
| **Spot Instances** | 70-90% | Moyen | 2-3 semaines | % charges spot |
| **Tagging optimisé** | 10-20% | Faible | 1 semaine | % ressources taggées |

⚠️ **Attention** : Les économies Spot Instances ne sont valables que pour les charges non-critiques (pas de SLA strict).

💡 **Conseil** : Commencez par l'auto-shutdown (impact rapide) puis right-sizing (plus complexe mais rentable).

✅ **Bonne pratique** : Mettez en place des "FinOps gates" : validation automatique des coûts avant déploiement.

🔧 **Outil** : Actions FinOps prioritaires

| Action | Économie potentielle | Effort | ROI |
|--------|----------------------|--------|-----|
| **Arrêter ressources non utilisées** | 10-30% | Faible | ⭐⭐⭐⭐⭐ |
| **Right-sizing (réduire taille VM)** | 20-40% | Moyen | ⭐⭐⭐⭐⭐ |
| **Reserved Instances (engagement 1-3 ans)** | 30-50% | Faible | ⭐⭐⭐⭐ |
| **Auto-shutdown dev/test (soir/weekend)** | 50-70% (dev/test) | Moyen | ⭐⭐⭐⭐ |
| **Spot Instances (charges batch)** | 70-90% | Moyen | ⭐⭐⭐⭐ |
| **Optimisation stockage (tiers cold/archive)** | 40-60% (stockage) | Faible | ⭐⭐⭐ |

📊 **Exemple pratique : Programme FinOps TechVision SA (Q4 2025)**

**Objectif** : Réduire facture Azure de 30% (CHF 150K → CHF 105K)

**Actions implémentées** :

| # | Action | Économie | Date |
|---|--------|----------|------|
| 1 | Suppression 5 VMs de test oubliées | -CHF 12K/an | Oct 2025 |
| 2 | Right-sizing 8 VMs (sur-dimensionnées) | -CHF 18K/an | Oct-Nov |
| 3 | Reserved Instances (production, 1 an) | -CHF 22K/an | Nov 2025 |
| 4 | Auto-shutdown 15 VMs dev/test (20h→12h/j) | -CHF 15K/an | Nov 2025 |
| 5 | Lifecycle policy stockage (archive >1 an) | -CHF 8K/an | Nov 2025 |
| 6 | Spot Instances pour jobs batch | -CHF 5K/an | Déc 2025 |

**Total économies** : CHF 80K/an (53% !)

**Nouvelle facture Azure** : CHF 70K/an (vs CHF 150K avant, -53%)

**Effort total** : 60h (Sophie 30h + Marc 30h) = CHF 6K en coût interne

**ROI** : (CHF 80K économies / CHF 6K effort) = **1'333%** 🚀

### 11.3.2 Rationalisation du portefeuille applicatif

#### Audit du portefeuille

**Objectif** : Identifier les applications redondantes, peu utilisées ou obsolètes pour les éliminer.

🔧 **Outil** : Matrice d'évaluation des applications

| Application | Utilisateurs | Coût annuel | Criticité | Satisfaction | Modernité | Décision |
|-------------|--------------|-------------|-----------|--------------|-----------|----------|
| **ERP Odoo** | 45 | CHF 28K | Critique | 8/10 | Moderne | ✅ Conserver |
| **CRM Salesforce** | 25 | CHF 18K | Élevée | 9/10 | Moderne | ✅ Conserver |
| **Ancien CRM (Excel)** | 3 (legacy) | CHF 0 | Faible | 3/10 | Obsolète | ❌ Éliminer |
| **Outil de facturation custom** | 5 | CHF 12K (maintenance) | Moyenne | 6/10 | Ancien | 🔄 Migrer vers ERP |
| **Outil de ticketing maison** | 8 | CHF 5K | Moyenne | 5/10 | Ancien | 🔄 Remplacer par Jira Service Mgmt |
| **Slack** | 150 | CHF 8K | Élevée | 9/10 | Moderne | ✅ Conserver |
| **Skype Entreprise** | 10 (legacy) | CHF 2K | Faible | 3/10 | Obsolète | ❌ Éliminer (migration Teams) |

**Résultats de la rationalisation** :
- ❌ **Élimination** : 2 applications (Ancien CRM, Skype) → Économie CHF 2K/an
- 🔄 **Migration/Remplacement** : 2 applications → Économie CHF 10K/an (réduction maintenance custom)
- **Total économies** : CHF 12K/an + Simplification (moins de complexité)

💡 **Point clé** : La rationalisation réduit non seulement les coûts, mais aussi la complexité et les risques (moins de systèmes = moins de vulnérabilités, moins de maintenance).

### 11.3.3 Négociation fournisseurs

#### Leviers de négociation

**1. Volume / Engagement** :
- Engagement pluriannuel (1-3 ans) → -10 à -30%
- Volume (nombre d'utilisateurs) → Remises par paliers

**2. Mise en concurrence** :
- Obtenir plusieurs offres
- Utiliser la concurrence pour négocier

**3. Timing** :
- Fin de trimestre/année fiscale du fournisseur → Pression commerciale
- Renouvellement → Moment de négociation (pas de captif)

**4. Bundling** :
- Grouper plusieurs produits → Remise globale

📊 **Exemple pratique : Négociation Microsoft TechVision SA**

**Contexte** : Renouvellement licences Microsoft 365 (150 licences)

**Offre initiale fournisseur** :
- 150 × Microsoft 365 Business Standard à CHF 186/user/an = CHF 27'900/an
- Contrat 1 an

**Négociation** :

| Levier | Argument | Résultat |
|--------|----------|----------|
| **Engagement 3 ans** | Stabilité pour Microsoft | -10% (CHF 2'790/an) |
| **Volume** | Croissance prévue à 180 users | -5% supplémentaire (CHF 1'255/an) |
| **Bundling** | Ajout Azure (déjà client) | -3% supplémentaire (CHF 698/an) |
| **Timing** | Fin de trimestre fournisseur | Geste commercial CHF 500 |

**Offre finale négociée** :
- 150 × CHF 155/user/an = CHF 23'250/an
- Contrat 3 ans
- **Économie** : CHF 4'650/an (17% de réduction)
- **Économie 3 ans** : CHF 13'950

---

## 11.4 Suivi de la rentabilité et tableaux de bord

### 11.4.1 Mesure de la rentabilité IT

#### Indicateurs de rentabilité

**ROI (Return On Investment)** :
```
ROI = (Bénéfices - Coûts) / Coûts × 100
```

**VAN (Valeur Actuelle Nette)** :
```
VAN = Σ [Flux année n / (1 + taux)^n] - Investissement initial
```

**Payback (Délai de récupération)** :
```
Payback = Investissement / Bénéfice annuel
```

📊 **Exemple pratique : ROI projet CRM TechVision SA (calculs détaillés)**

**Investissement initial (CAPEX)** :
- Licences Salesforce (3 ans) : CHF 54K
- Consultant externe : CHF 50K
- Temps interne (valorisé à CHF 80/h) : CHF 30K
- Formation : CHF 6K
- **Total CAPEX** : CHF 140K

**Bénéfices annuels (OPEX économisé + CA généré)** :

| Bénéfice | Montant/an | Calcul détaillé | Justification |
|----------|------------|-----------------|---------------|
| **Augmentation ventes** | CHF 300K | CA actuel 2.2M × 13.6% marge × 15% croissance | +15% de closing rate (meilleur suivi) |
| **Gain productivité commerciaux** | CHF 40K | 2h/semaine × 20 commerciaux × 50 semaines × CHF 80/h × 50% valorisation | -2h/semaine de tâches admin |
| **Réduction perte d'opportunités** | CHF 50K | 5% du CA × 2.2M × 45% marge | Moins d'oublis de relance |
| **TOTAL bénéfices** | **CHF 390K/an** | | |

**Calcul ROI détaillé** :

**Formule générale** : ROI = (Bénéfices cumulés - Investissement) / Investissement × 100

**Calcul VAN (Valeur Actuelle Nette)** avec taux d'actualisation 8% :
VAN = Σ [Bénéfice année n / (1 + 0.08)^n] - Investissement

| Année | Coûts | Bénéfices | Flux net | Coefficient actualisation | VAN |
|-------|-------|-----------|----------|---------------------------|-----|
| **0** | CHF 140K | - | -CHF 140K | 1.000 | -CHF 140K |
| **1** | CHF 18K | CHF 390K | +CHF 372K | 0.926 | +CHF 344K |
| **2** | CHF 18K | CHF 390K | +CHF 372K | 0.857 | +CHF 319K |
| **3** | CHF 18K | CHF 390K | +CHF 372K | 0.794 | +CHF 295K |

**VAN (3 ans)** : -140K + 344K + 319K + 295K = **+CHF 818K**

**ROI sur 3 ans** : (818K / 140K) × 100 = **584%**

**Payback (délai de récupération)** :
- Cash-flow annuel moyen : 390K - 18K = CHF 372K/an
- Payback = 140K / 372K × 12 mois = **4,3 mois**

**Analyse de sensibilité** :
- Si bénéfices -20% : VAN = CHF 654K (ROI 466%)
- Si coûts +10% : VAN = CHF 787K (ROI 561%)
- Si taux actualisation 10% : VAN = CHF 781K (ROI 557%)

**Conclusion** : Projet très rentable ! VAN positive dès la 1ère année.

### 11.4.2 Tableaux de bord financiers IT

#### Dashboard financier mensuel (pour la direction)

🔧 **Outil** : Template dashboard financier IT

**TABLEAU DE BORD FINANCIER IT - NOVEMBRE 2025**

**📊 Synthèse budgétaire**

| Indicateur | Réalisé (11 mois) | Budget (11 mois) | Écart | Projection annuelle | Budget annuel |
|------------|-------------------|------------------|-------|---------------------|---------------|
| **Total dépenses IT** | CHF 1'090K | CHF 1'102K | -1% ✅ | CHF 1'192K | CHF 1'200K |
| **Run** | CHF 780K | CHF 770K | +1% | CHF 850K | CHF 840K |
| **Build (projets)** | CHF 310K | CHF 332K | -7% ⚠️ | CHF 342K | CHF 360K |

**Analyse** : Globalement conforme. Sous-consommation projets (retards).

**💰 Top 5 postes de dépenses**

| Poste | Réalisé | % du total |
|-------|---------|------------|
| 1. Personnel IT | CHF 545K | 50% |
| 2. Cloud Azure | CHF 152K | 14% |
| 3. Projets (build) | CHF 125K | 11% |
| 4. Licences SaaS | CHF 108K | 10% |
| 5. Sécurité | CHF 58K | 5% |

**📈 Évolution sur 3 ans**

| Année | Budget IT | % vs CA | CA |
|-------|-----------|---------|-----|
| 2023 | CHF 950K | 4,3% | CHF 22M |
| 2024 | CHF 1'100K | 4,8% | CHF 23M |
| 2025 | CHF 1'200K | 5,0% | CHF 24M |

**Tendance** : Investissement IT en croissance (+26% en 3 ans) pour soutenir la transformation digitale.

**🎯 Rentabilité des projets**

| Projet | Investissement | ROI attendu | Statut |
|--------|----------------|-------------|--------|
| **CRM Salesforce** | CHF 140K | 584% (3 ans) | ✅ Livré, bénéfices réalisés |
| **Migration Cloud** | CHF 85K | 53% (3 ans) | ✅ En cours, économies confirmées |
| **Refonte architecture** | CHF 120K | 25% (3 ans) | 🔄 En cours (retard 1 mois) |

**⚠️ Points d'attention**

1. **Dépassement Cloud** (+CHF 14K) : Actions FinOps en cours
2. **Retard projets** : Refonte architecture décalée d'1 mois (manque ressources)
3. **Négociation fournisseurs** : Renouvellement Microsoft → Économie CHF 4,6K/an confirmée

**✅ Décisions requises**

1. Valider budget complémentaire Cloud +CHF 10K pour 2025
2. Approuver report budget projet CHF 10K sur 2026

---

## 💡 Points clés à retenir

1. **Budget IT = 3-8% du CA** (selon secteur) - TechVision 5% = Conforme PME

2. **Structure budget** : Personnel (40-50%), Infrastructure (10-20%), Logiciels (15-25%), Projets (10-15%)

3. **CAPEX vs OPEX** : Tendance cloud = CAPEX → OPEX pour plus de flexibilité

4. **TCO** : Coût total de possession (acquisition + exploitation + fin de vie) - Intégrer bénéfices qualitatifs, pas que les coûts !

5. **FinOps** : Optimisation cloud (arrêt ressources inutilisées, right-sizing, reserved instances) peut économiser 40-70%

6. **Rationalisation** : Éliminer applications redondantes/obsolètes → Économies + Simplification

7. **Négociation fournisseurs** : Engagement pluriannuel, volume, timing, bundling → Économies 15-30%

8. **Suivi mensuel** : Réalisé vs budget, analyse écarts, actions correctives

9. **ROI projets** : Justifier les investissements (ROI, VAN, Payback) - CRM TechVision : ROI 584% !

10. **Dashboard financier** : Vue synthétique mensuelle pour la direction (budget, top postes, projets, alertes)

---

## 📝 Exercices d'application

### Exercice 1 : Élaboration d'un budget IT

**Contexte** : PME 100 personnes, CA CHF 15M, secteur services

**Équipe IT actuelle** : 4 personnes (1 IT Manager, 1 admin sys, 2 dev)

**Consigne** : Élaborez le budget IT 2026

1. **Déterminez le budget global** (% du CA adapté au secteur)

2. **Répartition par poste** :
   - Personnel (salaires + charges)
   - Infrastructure (cloud ou on-premise ?)
   - Logiciels (licences, SaaS)
   - Sécurité
   - Télécommunications
   - Projets prévus (listez 3 projets)
   - Formations
   - Prestations externes

3. **Présentez sous forme de tableau** avec montants et %

4. **Justifiez** les postes principaux (top 5)

5. **CAPEX vs OPEX** : Répartition

### Exercice 2 : TCO comparatif

**Contexte** : Vous devez choisir entre on-premise et cloud pour héberger une application critique.

**Option A : Serveurs physiques on-premise**
- 2 serveurs Dell (redondance) : CHF 25'000
- Installation : CHF 3'000
- Électricité : CHF 3'000/an
- Maintenance HW : CHF 2'500/an
- Licences Windows : CHF 2'000/an
- Personnel IT : CHF 5'000/an

**Option B : Cloud Azure**
- 2 VMs (redondance) : CHF 18'000/an
- Stockage : CHF 2'000/an
- Sauvegardes : CHF 1'000/an
- Personnel IT : CHF 2'000/an

**Consigne** :

1. **Calculez le TCO sur 5 ans** pour chaque option

2. **Tableau comparatif** : TCO, investissement initial, coûts annuels

3. **Analyse qualitative** : Avantages/inconvénients de chaque option (min. 5 critères)

4. **Recommandation** : Quelle option choisir ? Justifiez

5. **Sensibilité** : Et si le coût cloud augmente de 20% ? Votre recommandation change-t-elle ?

### Exercice 3 : Programme FinOps

**Contexte** : Facture Azure actuelle = CHF 80'000/an. Direction demande de réduire de 30%.

**Audit révèle** :
- 10 VMs de dev/test tournent 24/7 (CHF 20'000/an)
- 5 VMs production sur-dimensionnées (utilisées à 20% CPU)
- Aucun Reserved Instances (tout en pay-as-you-go)
- Stockage : 10 TB dont 4 TB de données >2 ans non archivées

**Consigne** :

1. **Identifiez 8 actions FinOps** concrètes (avec économies estimées)

2. **Priorisez** : Effort (Faible/Moyen/Élevé) vs Économie

3. **Planning** : Quelles actions en priorité (Q1, Q2, Q3, Q4) ?

4. **Calculez** : Économies totales (en CHF et %)

5. **Atteignez-vous l'objectif de -30%** ? Si non, quelles actions supplémentaires ?

### Exercice 4 : Dashboard financier IT

**Contexte** : Vous êtes IT Manager. Créez le dashboard financier mensuel pour le CODIR.

**Données** (octobre 2025, 10 mois écoulés) :
- Budget annuel : CHF 900'000
- Réalisé 10 mois : CHF 720'000
- Personnel : CHF 420'000 (budget : CHF 450'000)
- Cloud : CHF 110'000 (budget : CHF 90'000) ⚠️
- Projets : CHF 95'000 (budget : CHF 120'000)
- SaaS : CHF 70'000 (budget : CHF 75'000)
- Autres : CHF 25'000 (budget : CHF 30'000)

**Consigne** :

1. **Créez le dashboard** (format Excel ou PowerPoint - 1 page) :
   - Synthèse budgétaire globale
   - Écarts par poste (avec statut 🟢🟡🔴)
   - Top 5 postes de dépenses
   - Projection fin d'année

2. **Analysez les écarts** :
   - Cloud : Pourquoi +CHF 20K ? (3 causes possibles)
   - Projets : Pourquoi -CHF 25K ? (2 causes possibles)

3. **Actions correctives** :
   - 3 actions pour le Cloud
   - 2 actions pour les Projets

4. **Communication** : Rédigez le commentaire d'accompagnement du dashboard (200 mots max)

---

## 📖 Pour aller plus loin

### Lectures recommandées

- **"IT Financial Management"** - Ken Moskowitz
- **"Cloud FinOps"** - J.R. Storment et Mike Fuller
- **"The CFO's Guide to IT Value Creation"** - David Axson

### Outils

- **Azure Cost Management** : Suivi coûts cloud Microsoft
- **AWS Cost Explorer** : Suivi coûts cloud Amazon
- **CloudHealth / CloudCheckr** : Outils FinOps multi-cloud
- **Excel / Google Sheets** : Templates budget IT (nombreux en ligne)

---

**Prochain chapitre** : [Chapitre 12 — Indicateurs de performance IT](./chapitre_12.md)

**Retour à la table des matières** : [README](../README.md)

