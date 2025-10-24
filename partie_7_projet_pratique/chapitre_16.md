# Chapitre 16 : Étude de cas complète

## 🎯 Objectifs d'apprentissage

À l'issue de ce chapitre, vous serez capable de :
- Conduire une étude de cas de bout en bout sur un contexte d’entreprise
- Décliner cahier des charges, plan projet, budget, KPIs et gouvernance
- Produire les livrables finaux et capitaliser les leçons apprises

---

## 16.1 Contexte d’entreprise fictif — TechVision SA (rappel synthétique)

- PME suisse (150 collaborateurs), logiciels B2B pour l’industrie
- Objectifs 2026–2028 : croissance internationale, SaaS, excellence opérationnelle
- Défis : modernisation SI (cloud), CRM, cybersécurité, data & analytics

---

## 16.2 Cahier des charges et plan projet — "Plateforme Client 360°"

### 16.2.1 Besoin

Fournir aux équipes (ventes, support, finance) une vision 360° des clients : données consolidées (ERP, CRM, support, facturation), KPIs, alertes (churn, impayés), et workflows (onboarding client, renouvellement).

### 16.2.2 Exigences principales

- Consolidation quotidienne (J+1) de 4 sources (ERP, CRM, support, web)
- 10 dashboards Power BI (ventes, NPS, churn, MRR, impayés, tickets)
- Rôles et droits (RBAC) ; MFA ; traçabilité
- SLA disponibilité 99,5% ; RPO 4h ; RTO 4h
- Conformité nLPD/RGPD (registre, AIPD, DPA fournisseurs)

### 16.2.3 Plan projet (macro)

| Phase | Durée | Livrables |
|-------|-------|-----------|
| Cadrage | 3 semaines | Cadrage, business case, plan qualité |
| Conception | 4 semaines | DAT, modèle de données, sécurité |
| Implémentation | 10 semaines | Pipelines ETL/ELT, DW, dashboards |
| Recette & formation | 3 semaines | UAT, formation, docs |
| Mise en service | 1 semaine | Go-live, support renforcé |

Budget : CHF 180K (interne 60K, externe 100K, licences 20K)

Gouvernance : COPIL mensuel (CEO, CFO, IT, ventes), COMOP hebdo (IT + métiers)

Risques majeurs : qualité données (mitigation : data profiling), sécurité (DLP, Key Vault), planning (ressources critiques, buffer 2 semaines)

---

## 16.3 Plan budgétaire et stratégie de gestion

### 16.3.1 CAPEX / OPEX

- CAPEX : développement ETL/ELT et DW (CHF 120K)
- OPEX : licences Power BI + cloud (CHF 20K/an), support (CHF 20K/an)

### 16.3.2 KPIs de valeur

- Adoption : ≥ 80% des utilisateurs cibles actifs mensuels
- Réduction temps reporting : -60% (3j → 1j)
- Diminution churn : -3 points (prédictif + actions)
- CA récurrent (MRR) : +10% en 12 mois

### 16.3.3 Tableaux de bord et suivi

- Dashboard projet (planning, risques, budget, actions)
- Dashboard valeur (NPS, churn, MRR, délais support)

---

## 16.4 Livrables finaux et leçons apprises

### 16.4.1 Livrables

- Rapport final (structure chap. 15.3)
- Dossier d’architecture et sécurité (Threat Model, RACI, RTO/RPO)
- Procédures (runbooks, sauvegarde, DR)
- Docs utilisateur et formation (guides, vidéos courtes)

### 16.4.2 Leçons apprises (exemples)

- Impliquer tôt les métiers (co-conception) → adoption ≥ 90%
- Data quality : prévoir 20–30% du temps pour nettoyage/MDM
- Changer peu mais souvent (itératif) → valeur rapide, risques limités
- FinOps dès le départ (tagging, budgets) → pas de surprise de facture
- Sécurité & conformité by design → aucun rework coûteux en fin de projet

### 16.4.3 Passage à l’échelle

- Roadmap 12–24 mois : temps réel (streaming), prédictif avancé (ML), self-service data
- Gouvernance data (comité, rôles data owner/steward, catalogue)

---

**Fin de la Partie VII** — Prochaine étape : Annexes et outils pratiques

**Retour à la table des matières** : [README](../README.md)


