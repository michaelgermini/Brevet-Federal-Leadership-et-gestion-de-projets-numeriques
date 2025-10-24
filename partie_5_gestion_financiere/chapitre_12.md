# Chapitre 12 : Indicateurs de performance IT

## 🎯 Objectifs d'apprentissage

À l'issue de ce chapitre, vous serez capable de :
- Mesurer la valeur de l'IT pour l'entreprise
- Définir et suivre des KPIs techniques et stratégiques pertinents
- Utiliser l'IT-Balanced Scorecard
- Créer des reportings efficaces pour la direction

---

## 12.1 Mesurer la valeur de l'IT pour l'entreprise

### 12.1.1 Pourquoi mesurer la performance IT ?

**Objectifs** :
- **Démontrer la valeur** créée par l'IT (vs perception de "centre de coûts")
- **Piloter** l'activité IT (ce qui se mesure s'améliore)
- **Justifier** les investissements IT
- **Identifier** les axes d'amélioration
- **Communiquer** avec la direction dans un langage business

💡 **Point clé** : "You can't manage what you can't measure" - Peter Drucker

### 12.1.2 Les dimensions de la valeur IT

**1. Valeur financière** :
- Réduction des coûts (automatisation, optimisation)
- Augmentation du CA (nouveaux canaux digitaux)
- Amélioration de la rentabilité

**2. Valeur client** :
- Amélioration de la satisfaction client
- Expérience client optimisée
- Nouveaux services digitaux

**3. Valeur opérationnelle** :
- Gains de productivité
- Qualité améliorée (moins d'erreurs)
- Agilité accrue (time-to-market)

**4. Valeur stratégique** :
- Avantage compétitif
- Innovation
- Capacité d'adaptation

**5. Valeur organisationnelle** :
- Compétences développées
- Culture digitale
- Engagement des collaborateurs

📊 **Exemple pratique : Valeur IT de TechVision SA (2025)**

| Dimension | Indicateurs | Valeur |
|-----------|-------------|--------|
| **Financière** | ROI projet CRM | 584% sur 3 ans |
| | Économies migration Cloud | CHF 16K/an |
| **Client** | NPS (satisfaction clients) | +16 points (42→58) |
| | Taux de rétention clients | +7% (85%→92%) |
| **Opérationnelle** | Temps admin commerciaux | -20% (10h→8h/sem) |
| | Disponibilité systèmes | +1,5% (98%→99,5%) |
| **Stratégique** | Time-to-market nouveaux services | -40% (3 mois→1,8 mois) |
| **Organisationnelle** | Satisfaction employés IT | 8,5/10 |
| | Compétences cloud/agile | 100% équipe formée |

---

## 12.2 KPIs techniques et stratégiques

### 12.2.1 Typologie des KPIs IT

#### Les 4 niveaux de KPIs

```
STRATÉGIQUE (Direction générale)
    ↓
TACTIQUE (IT Manager)
    ↓
OPÉRATIONNEL (Équipes IT)
    ↓
TECHNIQUE (Systèmes)
```

### 12.2.2 KPIs stratégiques

**Objectif** : Démontrer la contribution de l'IT aux objectifs business

| KPI | Définition | Cible type | Exemple TechVision |
|-----|------------|------------|-------------------|
| **Budget IT / CA** | Part du budget IT dans le CA | 3-8% selon secteur | 5% (CHF 1,2M / CHF 24M) |
| **ROI projets IT** | Retour sur investissement des projets | >15% | CRM: 584%, Cloud: 53% |
| **Satisfaction métiers** | Score de satisfaction des utilisateurs IT | >85% | 87% |
| **Contribution IT au CA** | CA généré par initiatives IT (ex: e-commerce) | Variable | Potentiel: CHF 2M (e-commerce futur) |
| **Time-to-market** | Délai de mise sur le marché de nouveaux services | -20% /an | -40% en 2 ans |
| **Taux d'adoption digitale** | % processus digitalisés | 70-80% | 65% (en cours) |

### 12.2.3 KPIs tactiques

**Objectif** : Piloter l'activité IT au quotidien

**A. Disponibilité et fiabilité**

| KPI | Formule | Cible | Exemple |
|-----|---------|-------|---------|
| **Uptime** | (Temps actif / Temps total) × 100 | >99% | 99,5% |
| **MTBF** (Mean Time Between Failures) | Temps moyen entre pannes | >30 jours | 45 jours |
| **MTTR** (Mean Time To Repair) | Temps moyen de réparation | <4h | 3,2h |
| **Nombre d'incidents majeurs** | Incidents critiques/mois | <3 | 2 |

**B. Performance**

| KPI | Cible | Exemple |
|-----|-------|---------|
| **Temps de réponse applications** | <3s (P95) | 1,8s |
| **Utilisation ressources (CPU, RAM)** | <70% (moyenne) | 55% |
| **Taux d'erreur applicatif** | <1% | 0,3% |

**C. Support et service**

| KPI | Formule | Cible | Exemple |
|-----|---------|-------|---------|
| **FCR** (First Call Resolution) | Tickets résolus N1 / Total tickets | >70% | 75% |
| **Respect des SLA** | Tickets dans SLA / Total tickets | >95% | 97% |
| **Satisfaction support** | Score enquête post-incident | >85% | 89% |
| **Volume tickets/utilisateur** | Tickets/mois / Nb utilisateurs | <0,5 | 0,4 |

**D. Projets**

| KPI | Cible | Exemple |
|-----|-------|---------|
| **% projets livrés à temps** | >80% | 85% |
| **% projets dans le budget** | >85% | 90% |
| **Vélocité (Agile)** | Story Points livrés/sprint | Stable ou ↗ | 21 SP/sprint |

**E. Sécurité**

| KPI | Cible | Exemple |
|-----|-------|---------|
| **Vulnérabilités critiques ouvertes** | 0 | 0 |
| **Temps de patch critique** | <48h | 36h |
| **Incidents de sécurité avérés** | 0 | 0 |
| **Taux de réussite phishing tests** | <5% | 3,5% |

### 12.2.4 KPIs opérationnels/techniques

**Tableau de classification des KPIs opérationnels par domaine**

| Domaine | KPI | Formule | Cible typique | Fréquence mesure |
|---------|-----|---------|---------------|------------------|
| **Infrastructure** | Utilisation CPU moyenne | Σ CPU%/nb serveurs | <70% | 5 min |
| | Espace disque disponible | (Disque libre/total) × 100 | >20% | Quotidienne |
| | Bande passante réseau | Trafic/heure | <80% capacité | Temps réel |
| | Température datacenter | °C moyenne | <25°C | Temps réel |
| **Applications** | TPS (Transactions/seconde) | Transactions/temps | Variable par app | 1 min |
| | Temps de réponse moyen | Σ temps réponses/nb | <2s (P95) | 5 min |
| | Taille queue (files d'attente) | Nb messages en attente | <100 | Temps réel |
| | Taux cache hit | (Hits/(Hits+Misses)) × 100 | >85% | 1 min |
| **Base de données** | Temps exécution requête | Temps moyen/requête | <500ms | 5 min |
| | Taux verrous (deadlocks) | Deadlocks/minute | <1 | 1 min |
| | Utilisation connexion | Connexions actives/max | <80% | 1 min |

⚠️ **Attention** : Les KPIs techniques doivent être corrélés aux KPIs business. Un serveur à 90% CPU peut être OK si les temps de réponse sont <2s.

💡 **Conseil** : Commencez par 5-7 KPIs clés par domaine, ajoutez progressivement.

✅ **Bonne pratique** : Utilisez des seuils avec 3 niveaux : Vert (< cible), Jaune (cible-10%), Rouge (> cible).

**Exemple mathématique : Calcul du coût d'indisponibilité**

```
Coût d'indisponibilité = (CA annuel / 365 jours) × nb jours indispo × impact (%)
```

**TechVision SA** :
- CA annuel : CHF 24M
- Indisponibilité ERP : 2 jours/an (cible < 4h = 0.17 jours)
- Impact : 60% (activité paralysée)
- **Coût** : (24M / 365) × 2 × 0.6 = **CHF 79K/an**

💡 **Point clé** : Ne pas surcharger de KPIs ! Maximum 15-20 KPIs clés, sinon dilution du message.

---

## 12.3 IT-Balanced Scorecard

### 12.3.1 Le concept de Balanced Scorecard

**Balanced Scorecard** (Kaplan & Norton, 1992) : Cadre de pilotage stratégique selon 4 perspectives équilibrées.

**Appliqué à l'IT** : IT-Balanced Scorecard

```
┌────────────────────────┬────────────────────────┐
│   PERSPECTIVE          │   PERSPECTIVE          │
│   FINANCIÈRE           │   CLIENT/MÉTIER        │
│                        │                        │
│  Comment l'IT          │  Comment les métiers   │
│  contribue-t-elle à la │  perçoivent-ils l'IT ? │
│  performance financière│                        │
└────────────────────────┴────────────────────────┘
┌────────────────────────┬────────────────────────┐
│   PERSPECTIVE          │   PERSPECTIVE          │
│   PROCESSUS INTERNES   │   APPRENTISSAGE        │
│                        │                        │
│  Quels processus IT    │  Comment l'IT évolue-  │
│  maîtriser pour        │  t-elle et se          │
│  satisfaire clients ?  │  développe-t-elle ?    │
└────────────────────────┴────────────────────────┘
```

### 12.3.2 IT-Balanced Scorecard : Les 4 perspectives

#### 1. Perspective Financière

**Question** : Comment l'IT contribue-t-elle à la performance financière de l'entreprise ?

**KPIs** :
- Budget IT / CA
- ROI des projets IT
- Coût IT par utilisateur
- Économies réalisées (optimisations)
- Contribution IT au CA (ex: ventes e-commerce)

**Objectifs** :
- Optimiser les coûts IT
- Maximiser le ROI des investissements
- Créer de la valeur business

#### 2. Perspective Client/Métier

**Question** : Comment les métiers perçoivent-ils l'IT ? Sommes-nous un partenaire business ?

**KPIs** :
- Satisfaction des utilisateurs/métiers
- Respect des SLA
- Temps de réponse aux demandes métier
- Taux d'adoption des nouvelles solutions
- NPS (Net Promoter Score) interne IT

**Objectifs** :
- Satisfaire les besoins métier
- Être perçu comme partenaire (pas centre de coûts)
- Livrer de la valeur

#### 3. Perspective Processus Internes

**Question** : Quels processus IT maîtriser pour satisfaire les clients et être efficace ?

**KPIs** :
- Disponibilité des systèmes (uptime)
- Performance des applications
- Taux de résolution au premier contact (FCR)
- Temps de déploiement (CI/CD)
- Nombre d'incidents/problèmes

**Objectifs** :
- Excellence opérationnelle IT
- Processus efficaces et robustes
- Qualité de service élevée

#### 4. Perspective Apprentissage et Croissance

**Question** : Comment l'IT évolue-t-elle et se développe-t-elle pour rester performante ?

**KPIs** :
- Compétences clés couvertes (matrice de compétences)
- Taux de formation (heures/personne/an)
- Satisfaction et engagement de l'équipe IT
- Turnover IT
- Innovation (nombre de POCs, nouvelles technos adoptées)

**Objectifs** :
- Développer les compétences
- Innover et rester à jour technologiquement
- Attirer et retenir les talents

### 12.3.3 IT-Balanced Scorecard de TechVision SA

🔧 **Outil** : IT-Balanced Scorecard 2025

| Perspective | Objectif stratégique | KPI | Cible 2025 | Réalisé Q4 2025 | Statut |
|-------------|---------------------|-----|------------|-----------------|--------|
| **FINANCIÈRE** | Optimiser les coûts IT | Budget IT / CA | 5% | 5% | 🟢 |
| | Maximiser ROI projets | ROI moyen projets | >30% | 420% (CRM+Cloud) | 🟢 |
| | Réduire coûts infrastructure | Économies cloud | CHF 15K | CHF 16K | 🟢 |
| **CLIENT/MÉTIER** | Satisfaire les métiers | Satisfaction métiers | >85% | 87% | 🟢 |
| | Livrer rapidement | Respect SLA projets | >80% | 85% | 🟢 |
| | Adoption solutions | Taux d'adoption CRM | >90% | 95% | 🟢 |
| **PROCESSUS** | Garantir disponibilité | Uptime systèmes critiques | >99% | 99,5% | 🟢 |
| | Résoudre rapidement | MTTR incidents | <4h | 3,2h | 🟢 |
| | Déployer fréquemment | Déploiements/mois | >8 | 12 | 🟢 |
| **APPRENTISSAGE** | Développer compétences | Couverture compétences clés | 100% | 85% | 🟡 |
| | Former l'équipe | Heures formation/pers/an | 40h | 35h | 🟡 |
| | Retenir les talents | Turnover IT | <10% | 0% | 🟢 |
| | Innover | POCs nouvelles technos/an | 3 | 2 | 🟡 |

**Analyse** :
- ✅ **Perspectives Financière, Client, Processus** : Excellentes performances
- 🟡 **Perspective Apprentissage** : Points d'amélioration
  - Gaps de compétences identifiés (cybersécurité avancée, Kubernetes)
  - Heures de formation légèrement en dessous de la cible
  - Actions : Budget formation 2026 augmenté, plan de formation structuré

### 12.3.4 Liens de causalité entre perspectives

💡 **Point clé** : Les 4 perspectives sont liées par des relations de cause à effet.

```
APPRENTISSAGE (Formation, compétences)
    ↓ permet
PROCESSUS (Disponibilité, qualité)
    ↓ améliore
CLIENT (Satisfaction, adoption)
    ↓ génère
FINANCIÈRE (ROI, valeur business)
```

**Exemple** :
1. Formation de l'équipe DevOps (Apprentissage)
2. → Amélioration du processus de déploiement (Processus : +50% déploiements)
3. → Livraison plus rapide de nouvelles fonctionnalités (Client : satisfaction ↗)
4. → Time-to-market réduit → CA accru (Financier)

---

## 12.4 Reporting pour la direction

### 12.4.1 Principes du reporting efficace

**1. Adapter l'audience** :
- **Direction générale** : Synthétique, orienté business, 1-2 pages
- **CODIR** : Équilibré (business + technique), 5-10 pages
- **Équipe IT** : Détaillé, technique

**2. Focus sur l'essentiel** :
- Maximum 10-15 KPIs
- Mettre en avant les messages clés
- Alerter sur les points d'attention

**3. Visualisation claire** :
- Graphiques > Tableaux > Texte
- Code couleur (🟢🟡🔴)
- Tendances (↗↘→)

**4. Contextualiser** :
- Comparer avec cible, période précédente
- Expliquer les écarts
- Proposer actions

**5. Actionnable** :
- Chaque alerte → Action proposée
- Décisions requises clairement identifiées

### 12.4.2 Report mensuel pour la direction

🔧 **Outil** : Template report mensuel IT (Direction Générale)

---

**RAPPORT MENSUEL IT — NOVEMBRE 2025**

**TechVision SA — Présenté par Sophie Martinet, IT Manager**

---

**🎯 SYNTHÈSE EXÉCUTIVE**

- ✅ Performance globale IT : **Excellente** (11/12 KPIs au vert)
- ✅ Budget IT : **Conforme** (-1% vs budget)
- ✅ Projets stratégiques : **En ligne** (CRM livré, Cloud 75% avancé)
- ⚠️ 1 point d'attention : Dépassement Cloud (+10%), actions correctives en cours

---

**📊 INDICATEURS CLÉS DE PERFORMANCE**

| Dimension | Indicateur | Nov 2025 | Oct 2025 | Cible | Statut |
|-----------|------------|----------|----------|-------|--------|
| **Financière** | Budget IT / CA | 5,0% | 5,0% | 5,0% | 🟢 |
| | ROI projets | 420% | - | >30% | 🟢 |
| **Client** | Satisfaction métiers | 87% | 87% | >85% | 🟢 |
| | Adoption CRM | 95% | 92% | >90% | 🟢 |
| **Opérationnelle** | Disponibilité systèmes | 99,5% | 99,4% | >99% | 🟢 |
| | MTTR incidents | 3,2h | 3,8h | <4h | 🟢 |
| **Stratégique** | Time-to-market | -40% | - | -20%/an | 🟢 |

---

**💰 BUDGET IT (Cumul 11 mois)**

| Poste | Réalisé | Budget | Écart | Statut |
|-------|---------|--------|-------|--------|
| **TOTAL IT** | CHF 1'090K | CHF 1'102K | **-1%** | 🟢 |
| Personnel | CHF 545K | CHF 550K | -1% | 🟢 |
| Cloud | CHF 152K | CHF 138K | +10% | 🟡 |
| Projets | CHF 125K | CHF 138K | -9% | 🟡 |

**Commentaire** : Globalement conforme. Dépassement Cloud compensé par sous-consommation Projets.

---

**🚀 PROJETS STRATÉGIQUES**

| Projet | Avancement | Budget | Délai | ROI | Statut |
|--------|------------|--------|-------|-----|--------|
| **CRM Salesforce** | 100% | ✅ | ✅ Livré | 584% (3 ans) | 🟢 Succès |
| **Migration Cloud** | 75% | ✅ | ✅ | 53% (3 ans) | 🟢 En ligne |
| **Refonte architecture** | 40% | ✅ | ⚠️ +1 mois | 25% (3 ans) | 🟡 Retard léger |

**Highlight** : CRM Salesforce livré avec succès. Adoption excellente (95%), satisfaction commerciaux 9/10.

---

**⚠️ POINTS D'ATTENTION ET DÉCISIONS REQUISES**

**1. Dépassement Cloud (+CHF 14K, +10%)**
- **Cause** : Volumétrie supérieure à prévu (migration réussie → plus de services en cloud)
- **Actions** : Programme FinOps lancé (auto-shutdown dev/test, right-sizing) → Économies CHF 20K/an
- **Décision requise** : ✅ Valider budget complémentaire CHF 10K pour 2025

**2. Retard projet Refonte architecture (+1 mois)**
- **Cause** : Disponibilité Lucas réduite (support CRM post-lancement)
- **Impact** : Livraison décalée fin janvier 2026 (vs fin décembre)
- **Action** : Priorisation claire, ressources externes si nécessaire

---

**📈 VALEUR CRÉÉE PAR L'IT (2025)**

- 💰 **ROI moyen projets** : 420% → **CHF 1,2M de valeur créée**
- 📈 **Augmentation CA** : +9% (CHF 2M) dont part attribuable au CRM
- 😊 **Satisfaction clients** : NPS +16 points (42→58)
- ⚡ **Productivité** : -20% temps admin commerciaux = **CHF 40K/an économisés**
- 🛡️ **Sécurité** : 0 incident de sécurité, 0 jour d'indisponibilité

---

**✅ RÉUSSITES DU MOIS**

1. 🏆 Projet CRM clôturé avec succès : adoption 95%, ROI 584%
2. 💰 Négociation Microsoft : Économie CHF 4,6K/an (17% de réduction)
3. 🔐 Audit sécurité : 0 vulnérabilité critique
4. 🚀 12 déploiements ce mois (record, vs 2 déploiements/mois en 2023)

---

**🎯 PRIORITÉS MOIS PROCHAIN (DÉCEMBRE)**

1. Finaliser migration Cloud (objectif 90% fin décembre)
2. Clôturer année fiscale (budget conforme)
3. Préparer roadmap IT 2026
4. Audits de fin d'année (sécurité, licences)

---

**Préparé par** : Sophie Martinet, IT Manager
**Date** : 1er décembre 2025
**Prochaine revue** : 10 janvier 2026

---

### 12.4.3 Fréquence et formats de reporting

**Mensuel** : Synthèse pour la direction (1-2 pages, exemple ci-dessus)
**Trimestriel** : Revue détaillée au comité de pilotage (10-20 pages)
**Annuel** : Bilan annuel et présentation de la roadmap N+1 (30-50 pages)
**Temps réel** : Dashboard en ligne (consultation à la demande)

**Formats** :
- **PowerPoint** : Présentation visuelle, idéal pour réunions
- **PDF** : Document formel, archivable
- **Dashboard interactif** : Power BI, Tableau, Grafana (consultation temps réel)

---

## 💡 Points clés à retenir

1. **Mesurer la valeur IT** : Financière + Client + Opérationnelle + Stratégique + Organisationnelle

2. **KPIs à 3 niveaux** : Stratégique (direction), Tactique (IT Manager), Opérationnel (équipes)

3. **Règle du 15-20** : Maximum 15-20 KPIs clés (sinon dilution du message)

4. **IT-Balanced Scorecard** : 4 perspectives équilibrées (Financière, Client, Processus, Apprentissage)

5. **Liens de causalité** : Apprentissage → Processus → Client → Financière

6. **KPIs stratégiques clés** : Budget IT/CA, ROI projets, Satisfaction métiers, Time-to-market

7. **KPIs opérationnels clés** : Uptime >99%, MTTR <4h, FCR >70%, Respect SLA >95%

8. **Reporting adapté** : Direction (synthétique, 1-2 pages) vs Équipe (détaillé, technique)

9. **Visualisation** : Graphiques, couleurs (🟢🟡🔴), tendances (↗↘→) > Tableaux > Texte

10. **Actionnable** : Chaque alerte → Action proposée, décisions requises identifiées

---

## 📝 Exercices d'application

### Exercice 1 : Définir les KPIs d'une équipe IT

**Contexte** : Équipe IT de 6 personnes (1 manager, 1 admin sys, 2 dev, 1 support, 1 data analyst)

**Consigne** :

1. **Sélectionnez 15 KPIs pertinents** répartis en :
   - 3 KPIs stratégiques
   - 6 KPIs tactiques (opérationnels)
   - 6 KPIs techniques

2. **Pour chaque KPI, définissez** :
   - Nom du KPI
   - Formule de calcul (si applicable)
   - Cible
   - Fréquence de mesure
   - Responsable du suivi

3. **Justifiez** : Pourquoi ces 15 KPIs (et pas d'autres) ?

### Exercice 2 : IT-Balanced Scorecard

**Contexte** : Vous êtes IT Manager. La direction vous demande de créer l'IT-Balanced Scorecard 2026.

**Consigne** :

1. **Pour chaque perspective**, définissez :
   - 2 objectifs stratégiques
   - 3 KPIs par objectif (6 KPIs par perspective, 24 KPIs total)
   - Cible pour 2026

2. **Identifiez les liens de causalité** :
   - Comment Apprentissage → Processus ?
   - Comment Processus → Client ?
   - Comment Client → Financière ?

3. **Priorisez** : Quels sont les 5 KPIs les plus critiques ?

4. **Visualisez** : Créez un schéma de l'IT-Balanced Scorecard (4 quadrants avec objectifs et KPIs)

### Exercice 3 : Analyse de dashboard IT

**Contexte** : Vous recevez le dashboard mensuel suivant (octobre 2025)

| KPI | Réalisé | Cible | Mois précédent | Statut |
|-----|---------|-------|----------------|--------|
| Uptime | 97,5% | >99% | 99,2% | 🔴 |
| MTTR | 6,5h | <4h | 3,8h | 🔴 |
| Satisfaction support | 72% | >85% | 88% | 🔴 |
| Budget IT | CHF 920K (10 mois) | CHF 900K | CHF 830K (9 mois) | 🟡 |
| Projets livrés à temps | 60% | >80% | 75% | 🔴 |

**Consigne** :

1. **Analysez** : Quels sont les problèmes majeurs ?

2. **Hypothèses** : Identifiez 3 causes possibles pour chaque problème (🔴)

3. **Corrélations** : Y a-t-il des liens entre les KPIs dégradés ?

4. **Actions correctives** : Proposez 5 actions concrètes (priorités, délais, responsables)

5. **Communication** : Rédigez le message d'accompagnement de ce dashboard pour le CODIR (200 mots max)

### Exercice 4 : Report pour la direction

**Contexte** : Créez le rapport mensuel IT pour la direction générale (format 1-2 pages)

**Données** (novembre 2025) :
- Budget IT : CHF 1'050K réalisé (11 mois), budget CHF 1'080K
- Uptime : 99,8%
- Satisfaction métiers : 91%
- Projet A : Livré avec succès, ROI 120%
- Projet B : Retard 2 semaines (problème fournisseur)
- Incident sécurité mineur : Tentative de phishing déjouée
- Négociation cloud : Économie CHF 25K/an
- Turnover : Départ d'un développeur (démission)

**Consigne** :

1. **Créez le rapport** (format Word ou PowerPoint) :
   - Synthèse exécutive (3 lignes)
   - KPIs clés (tableau)
   - Budget (statut)
   - Projets (statut)
   - Points d'attention (2-3)
   - Réussites (3)
   - Décisions requises (si nécessaire)

2. **Visualisez** : Utilisez graphiques, couleurs, icônes

3. **Ton** : Professionnel, factuel, orienté business

---

## 📖 Pour aller plus loin

### Lectures recommandées

- **"The Balanced Scorecard"** - Robert S. Kaplan et David P. Norton
- **"Measuring and Managing Information Risk"** - Jack Freund
- **"The IT Scorecard"** - Gary Cokins
- **"Key Performance Indicators (KPI): The 75 measures every manager needs to know"** - Bernard Marr

### Outils

- **Power BI / Tableau** : Dashboards interactifs
- **Grafana** : Dashboards techniques (infrastructure, applications)
- **ServiceNow / Jira** : Reporting intégré (tickets, projets)
- **Excel / Google Sheets** : Templates KPIs et dashboards

---

---

## 🔍 Synthèse et évaluation du chapitre

### 🎯 Compétences acquises

Après ce chapitre, vous maîtrisez :
- ✅ Mesure de la valeur IT (financière, client, opérationnelle, stratégique)
- ✅ Hiérarchie des KPIs (stratégique → tactique → opérationnel)
- ✅ IT-Balanced Scorecard (4 perspectives équilibrées)
- ✅ Reporting pour la direction (mensuel/trimestriel/annuel)
- ✅ Calculs mathématiques : coût d'indisponibilité, ROI, VAN, payback

### 📊 Tableau récapitulatif : KPIs stratégiques clés

| Perspective | KPIs principaux | Cibles typiques | Exemples TechVision |
|-------------|----------------|-----------------|-------------------|
| **Financière** | Budget IT/CA, ROI projets, coût IT/utilisateur | 3-8%, >30%, <CHF 10K | 5%, 420%, CHF 8K |
| **Client** | Satisfaction métiers, respect SLA, adoption | >85%, >95%, >90% | 87%, 97%, 95% |
| **Processus** | Uptime, MTTR, temps déploiement | >99%, <4h, <2 semaines | 99.5%, 3.2h, 2 sem |
| **Apprentissage** | Couverture compétences, formation, turnover | 100%, 40h/an, <10% | 85%, 35h, 0% |

### 📈 Évaluation de maturité

**Auto-évaluation** : Cochez vos acquis (✓)

- [ ] Je sais mesurer la valeur IT sur 5 dimensions
- [ ] Je définis des KPIs stratégiques, tactiques et opérationnels
- [ ] Je calcule ROI, VAN et payback de projets IT
- [ ] Je construis un IT-Balanced Scorecard équilibré
- [ ] Je crée des reportings adaptés à l'audience

**Score** : ___/5 → **Niveau** : Débutant (1-2), Intermédiaire (3), Avancé (4-5)

### 💡 Points clés à retenir

1. **Valeur IT** : Mesurer au-delà du coût (ROI, adoption, uptime, compétences)
2. **KPIs 3 niveaux** : Stratégique (direction), Tactique (IT), Opérationnel (équipes)
3. **IT-BSC** : 4 perspectives équilibrées (Financière, Client, Processus, Apprentissage)
4. **Reporting** : Synthétique pour direction, actionnable, visuel
5. **Mathématiques** : Coût indisponibilité = (CA/365) × jours × impact

### 📝 Exercices d'auto-évaluation

1. **Calculez** le coût d'une indisponibilité de 8h pour votre SI
2. **Définissez** 3 KPIs stratégiques et 3 opérationnels pour votre contexte
3. **Construisez** un mini IT-BSC (4 perspectives, 3 KPIs chacune)
4. **Rédigez** un reporting mensuel synthétique (300 mots)

---

**Prochain chapitre** : [Partie VI - Chapitre 13 — Fondamentaux de la sécurité informatique](../partie_6_cybersecurite/chapitre_13.md)

**Chapitre précédent** : [Chapitre 11 — Budgétisation et contrôle des coûts](./chapitre_11.md)

**Retour à la table des matières** : [README](../README.md)

