# Chapitre 14 : Cadres légaux et conformité

## 🎯 Objectifs d'apprentissage

À l'issue de ce chapitre, vous serez capable de :
- Appliquer la nLPD (Suisse) et le RGPD (UE) dans les projets IT
- Intégrer la sécurité contractuelle dans les achats et contrats IT
- Mettre en œuvre une gouvernance éthique et une cybersécurité responsable
- Structurer un programme de conformité opérationnel (registre, AIPD, DPA)

---

## 14.1 Droit suisse de la protection des données (nLPD)

### 14.1.1 Principes et définitions

- Données personnelles : Toute information se rapportant à une personne identifiée ou identifiable
- Données sensibles : Santé, opinions politiques, religion, biométrie, etc.
- Rôles : Responsable de traitement vs Sous-traitant

Principes (nLPD) : licéité, bonne foi, transparence, proportionnalité, finalité, exactitude, sécurité.

Obligations clés :
- Registre des activités de traitement (à jour, par processus)
- Information claire des personnes concernées (avis de confidentialité)
- Analyses d’impact (AIPD) si risque élevé
- Notification des violations de données (sans délai, viser <72h)
- Contrats de sous-traitance (DPA) avec clauses spécifiques

Droits des personnes : accès, rectification, effacement, portabilité, opposition.

### 14.1.2 Registre des traitements

Colonnes minimales : finalité, catégories de données, base légale, durée de conservation, mesures de sécurité, transferts, sous-traitants, pays tiers.

Outil recommandé : tableur partagé ou outil GRC ; revue semestrielle ; owner métier + conseiller externe (si pas de DPO interne).

---

## 14.2 RGPD (UE) et standards internationaux

### 14.2.1 RGPD vs nLPD

- Portée extraterritoriale RGPD (si personnes UE)
- Amendes RGPD : jusqu’à 4% du CA mondial / €20M (nLPD : jusqu’à CHF 250K aux personnes)
- DPO souvent obligatoire au RGPD ; en Suisse : conseiller externe recommandé

### 14.2.2 AIPD (DPIA)

Déclencheurs : traitements à risque (profilage, grande échelle, données sensibles, surveillance systématique).

Contenu : description des traitements, évaluations des risques, mesures de mitigation, consultation DPO.

### 14.2.3 Transferts internationaux

- Évaluer le niveau de protection du pays tiers
- Utiliser Clauses Contractuelles Types (UE) ou décisions d’adéquation
- Évaluer risques (Cloud Act, lois locales) et mesures complémentaires (chiffrement côté client)

---

## 14.3 Sécurité contractuelle et clauses IT

### 14.3.1 Clauses essentielles à négocier

- SLA (disponibilité, performance, délais de support ; pénalités)
- Sécurité (mesures techniques et organisationnelles, audits, certifications)
- Confidentialité et DPA (localisation, sous-traitants ultérieurs)
- Propriété intellectuelle (code, livrables, réutilisation)
- Réversibilité et portabilité des données (format, délais, coûts)
- Continuité d’activité (PCA/PRA, RTO/RPO contractuels)
- Conformité (nLPD/RGPD, ISO 27001, SOC 2)

### 14.3.2 DPA (Data Processing Agreement) — contenu type

Objet, catégories de données, instructions documentées, confidentialité, sécurité, notification de violation, assistance aux droits, audits, sous-traitance, transferts, fin de contrat et effacement/restitution des données.

Check-list signature DPA : données traitées ? base légale ? localisation ? mesures de sécurité ? notification incident ? audit ? sortie de données ?

---

## 14.4 Gouvernance éthique et cybersécurité responsable

### 14.4.1 Principes éthiques appliqués au digital

- Minimisation des données (privacy by design/by default)
- Transparence (information claire et compréhensible)
- Équité et non-discrimination (IA : gestion des biais)
- Explicabilité (modèles IA explicables quand l’impact est élevé)
- Sécurité dès la conception (security by design)

### 14.4.2 Programme de conformité opérationnel (pragmatique)

Étapes :
1) Nommer un responsable et un conseiller externe si besoin
2) Cartographier les traitements (registre)
3) Évaluer les risques (AIPD si nécessaire)
4) Mettre à jour politiques et procédures (PSI, conservation, violations)
5) Contractualiser (DPA, clauses sécurité fournisseurs)
6) Sensibiliser (formation annuelle obligatoire, phishing tests)
7) Mesurer et auditer (revue annuelle, KPIs conformité)

KPIs conformité : % traitements au registre, % DPA signés, % collaborateurs formés, nombre de violations, délais de notification.

---

## 💡 Points clés à retenir

1. nLPD et RGPD partagent des principes : privacy by design/by default
2. Registre, DPA, AIPD, violation reporting : piliers opérationnels
3. Clauses contractuelles solides = maîtrise des risques fournisseurs
4. Transferts internationaux : clauses types + analyse du contexte juridique
5. Gouvernance éthique : transparence, minimisation, équité, explicabilité

---

## 📝 Exercices d’application

1) Construisez un registre des traitements (10 lignes) pour votre SI.
2) Rédigez un DPA simplifié (2 pages) pour un fournisseur cloud.
3) Réalisez une AIPD succincte pour un CRM marketing (profilage).
4) Évaluez un transfert vers un pays tiers (base légale + mesures).
5) Revue d’un contrat SaaS : identifiez 10 clauses critiques à négocier.

---

**Prochain chapitre** : [Partie VII — Chapitre 15 : Préparer le projet de diplôme](../partie_7_projet_pratique/chapitre_15.md)

**Chapitre précédent** : [Chapitre 13 — Fondamentaux de la sécurité informatique](./chapitre_13.md)

**Retour à la table des matières** : [README](../README.md)


