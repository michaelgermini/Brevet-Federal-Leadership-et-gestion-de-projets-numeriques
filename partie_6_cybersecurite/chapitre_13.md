# Chapitre 13 : Fondamentaux de la sécurité informatique

## Plan du chapitre
- [13.1 Principes de sécurité (Confidentialité, Intégrité, Disponibilité)](#131-principes-de-sécurité-confidentialité-intégrité-disponibilité)
- [13.2 Politique de sécurité IT et sensibilisation des employés](#132-politique-de-sécurité-it-et-sensibilisation-des-employés)
- [13.3 Gestion des accès, des identités et des privilèges](#133-gestion-des-accès-des-identités-et-des-privilèges)
- [13.4 Outils et audits de sécurité](#134-outils-et-audits-de-sécurité)
- [💡 Points clés](#-points-clés-à-retenir)
- [📝 Exercices](#-exercices-dapplication)

## 🎯 Objectifs d'apprentissage

À l'issue de ce chapitre, vous serez capable de :
- Expliquer les principes clés de la sécurité (CIA)
- Définir une politique de sécurité et un programme de sensibilisation
- Mettre en place IAM/PAM et la gestion des secrets
- Choisir des outils et organiser des audits de sécurité

---

## 13.1 Principes de sécurité (Confidentialité, Intégrité, Disponibilité)

### 13.1.1 Le triptyque CIA
- Confidentialité: empêcher l’accès non autorisé (MFA, chiffrement, DLP)
- Intégrité: garantir l’exactitude (hash, signatures, contrôles)
- Disponibilité: garantir l’accès (HA, PCA/PRA, supervision)

### 13.1.2 Principes structurants
- Traçabilité (journaux, audit), authenticité, non-répudiation
- Moindre privilège, séparation des tâches, Zero Trust

### 13.1.3 Threat Modeling (STRIDE)
1) Périmètre et actifs 2) Menaces (STRIDE) 3) Risque (prob×impact) 4) Contrôles (préventifs/détectifs/correctifs)

---

## 13.2 Politique de sécurité IT et sensibilisation des employés

### 13.2.1 Politique de sécurité (PSI) – contenu type
- Objectif et périmètre, rôles, classification, accès/mots de passe (MFA)
- Sécurité postes et mobiles, cloud et données, incidents, conformité

Bonne pratique: validation CODIR, publication intranet, accusé de lecture.

### 13.2.2 Sensibilisation sécurité (programme annuel)
- Formation obligatoire (1–2h), phishing tests trimestriels (<5% clics)
- Capsules 5 min, affiches, formation renforcée admins/dev (OWASP Top 10)

KPIs: participation >95%, échec phishing <5%, maturité ↑.

---

## 13.3 Gestion des accès, des identités et des privilèges

### 13.3.1 IAM
- Processus JML (Joiner-Mover-Leaver), MFA, SSO (Azure AD), RBAC, revue d’accès trimestrielle

### 13.3.2 PAM
- Comptes privilégiés séparés, coffre-fort, rotation, sessions enregistrées

### 13.3.3 Secrets management
- Key Vault/KMS/Vault, rotation périodique, jamais de secrets dans le code

---

## 13.4 Outils et audits de sécurité

### 13.4.1 Stack sécurité PME (référence)
- Endpoint: EDR/XDR; Email: anti-phishing + DMARC/DKIM/SPF
- Réseau: NGFW, IPS/IDS, segmentation, VPN
- App: WAF, SAST/DAST; IAM: Azure AD/MFA/Conditional Access
- SIEM/SOC (interne/MSSP); Sauvegardes immuables 3-2-1

### 13.4.2 Audits et tests périodiques
- Conformité (ISO 27001, nLPD/RGPD), revue posture cloud (CIS)
- Scans mensuels (Qualys/Nessus), pentest annuel (int./ext., boîte grise)
- Rapport: findings (Crit./Élevé/Moyen/Faible), preuves, recommandations, plan d’action

---

## 💡 Points clés à retenir
1. CIA guide les décisions; Security by Design et Zero Trust comme standards
2. IAM/PAM + MFA: incontournables
3. Sensibilisation continue: 1re défense contre les attaques
4. Sauvegardes 3-2-1 testées = assurance-vie

---

## 📝 Exercices d’application
1) Rédigez une PSI (3 pages) + plan de déploiement
2) Conception d’un programme phishing (KPIs, calendrier)
3) Threat Modeling d’une API exposée (diagramme + table STRIDE)
4) Plan IAM/PAM (JML, revues d’accès, coffre-fort)
5) Plan d’audit annuel (scans, pentest, revue cloud)

---

**Chapitre suivant** : [Chapitre 14 — Cadres légaux et conformité](./chapitre_14.md)

**Retour** : [README](../README.md)
