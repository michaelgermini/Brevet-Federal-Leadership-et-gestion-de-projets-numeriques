# Chapitre 10 : Architecture et infrastructure moderne

## 🎯 Objectifs d'apprentissage

À l'issue de ce chapitre, vous serez capable de :
- Concevoir et gérer une infrastructure cloud et virtualisée
- Intégrer la cybersécurité dans l'architecture IT
- Mettre en œuvre Infrastructure as Code et DevOps
- Élaborer une stratégie de continuité d'activité et de reprise après sinistre

---

## 10.1 Cloud computing et virtualisation

### 10.1.1 Architecture cloud moderne

#### Les principes du cloud-native

**Microservices** :
- Application décomposée en services indépendants
- Chaque service déployable séparément
- Communication via APIs
- Scalabilité granulaire

**Conteneurisation** :
- Applications packagées avec leurs dépendances
- Portabilité (dev → test → prod)
- Légèreté (vs machines virtuelles)
- Technologies : Docker, Kubernetes

**Serverless / FaaS** :
- Code exécuté à la demande
- Pas de gestion de serveurs
- Facturation à l'usage (au millième de seconde)
- Technologies : AWS Lambda, Azure Functions

**Auto-scaling** :
- Adaptation automatique des ressources selon la charge
- Élasticité horizontale (ajouter/retirer des instances)
- Élasticité verticale (augmenter/réduire la puissance)

📊 **Exemple pratique : Architecture cloud TechVision SA (2026)**

**Avant (on-premise, 2024)** :
```
┌─────────────────────────────────────┐
│  Serveur monolithique Windows       │
│  • Application web (.NET)           │
│  • Base de données SQL Server       │
│  • Fichiers                         │
│  • 16 vCPU, 64 GB RAM              │
│  Scalabilité : verticale uniquement │
└─────────────────────────────────────┘
```

**Après (Azure cloud-native, 2026)** :
```
┌─────────────── AZURE ─────────────────┐
│                                        │
│  ┌─────────────┐  ┌──────────────┐   │
│  │  Frontend   │  │   API        │   │
│  │  (React)    │  │  Gateway     │   │
│  │  Azure CDN  │  │              │   │
│  └──────┬──────┘  └───────┬──────┘   │
│         │                 │           │
│  ┌──────▼──────┐  ┌───────▼──────┐   │
│  │  Microservice│  │ Microservice │   │
│  │  Clients    │  │  Produits    │   │
│  │  (Container)│  │  (Container) │   │
│  └──────┬──────┘  └───────┬──────┘   │
│         │                 │           │
│  ┌──────▼─────────────────▼──────┐   │
│  │  Azure SQL Database           │   │
│  │  (PaaS - géré par Azure)      │   │
│  └───────────────────────────────┘   │
│                                        │
│  ┌───────────────────────────────┐   │
│  │  Azure Blob Storage (fichiers)│   │
│  └───────────────────────────────┘   │
└────────────────────────────────────────┘
```

**Bénéfices** :
- ✅ Scalabilité automatique (1→50 instances selon charge)
- ✅ Haute disponibilité (99,95% SLA)
- ✅ Déploiements indépendants (microservice Clients sans impacter Produits)
- ✅ Coûts optimisés (pay-per-use)

### 10.1.2 Stratégies cloud : Public, Privé, Hybride, Multi-cloud

#### Cloud public

**Définition** : Infrastructure partagée, fournie par AWS, Azure, Google Cloud, etc.

**Avantages** :
- ✅ Pas d'investissement initial (OPEX)
- ✅ Scalabilité immédiate
- ✅ Innovation rapide (nouveaux services constamment)
- ✅ Maintenance gérée par le provider

**Inconvénients** :
- ❌ Dépendance au fournisseur
- ❌ Données hors de l'entreprise (souveraineté)
- ❌ Coûts variables (peut exploser si mal géré)

**Quand l'utiliser** : Startups, PME, applications web, dev/test, charges variables

#### Cloud privé

**Définition** : Infrastructure dédiée à une seule entreprise (on-premise ou hébergée)

**Avantages** :
- ✅ Contrôle total (données, sécurité, configuration)
- ✅ Conformité facilitée (données en interne)
- ✅ Pas de dépendance externe

**Inconvénients** :
- ❌ Investissement initial élevé (CAPEX)
- ❌ Maintenance à charge de l'entreprise
- ❌ Scalabilité limitée
- ❌ Innovation plus lente

**Quand l'utiliser** : Grandes entreprises, données très sensibles, secteurs régulés

#### Cloud hybride

**Définition** : Mix de cloud public et privé, interconnectés

**Architecture type** :
```
┌─── CLOUD PRIVÉ (On-premise) ────┐    ┌─── CLOUD PUBLIC (Azure) ────┐
│                                  │    │                              │
│  • Données sensibles             │◄───┤  • Applications web          │
│  • Applications legacy           │    │  • Dev/Test                  │
│  • Base de données production    │    │  • Pics de charge (burst)    │
└──────────────────────────────────┘    └──────────────────────────────┘
        Connexion sécurisée (VPN, ExpressRoute)
```

**Avantages** :
- ✅ Flexibilité (meilleur des deux mondes)
- ✅ Données sensibles en interne, le reste en cloud public
- ✅ Cloud bursting (pic de charge → cloud public temporairement)

**Inconvénients** :
- ❌ Complexité accrue (2 environnements à gérer)
- ❌ Connectivité critique (nécessite liens haut débit)

**Quand l'utiliser** : Grandes entreprises en transition cloud, données mixtes (sensibles + moins sensibles)

#### Multi-cloud

**Définition** : Utilisation de plusieurs fournisseurs cloud (AWS + Azure + Google Cloud)

**Motivations** :
- Éviter le vendor lock-in
- Meilleur service par fournisseur (ex: Azure pour Office 365, AWS pour IA)
- Résilience (pas d'œuf dans le même panier)
- Négociation (mise en concurrence)

**Inconvénients** :
- ❌ Complexité extrême (3 consoles, 3 modèles de facturation, 3 APIs)
- ❌ Compétences multipliées (expertise sur 3 clouds)
- ❌ Coûts de gestion élevés

💡 **Point clé** : Multi-cloud est pertinent surtout pour les grandes entreprises. Les PME devraient rester sur 1 ou 2 clouds maximum.

### 10.1.3 FinOps : Optimisation des coûts cloud

#### Pourquoi le FinOps ?

**Problème** : Le cloud est facile à consommer, mais les coûts peuvent exploser :
- Ressources oubliées (VM de test qui tourne encore)
- Sur-provisionnement (VM trop puissante)
- Pas de visibilité (qui dépense quoi ?)
- Manque de gouvernance

**FinOps** (Financial Operations) : Pratiques pour optimiser les coûts cloud tout en maximisant la valeur business.

#### Principes FinOps

**1. Visibilité** :
- Dashboards de coûts en temps réel
- Allocation par projet, équipe, environnement
- Alertes sur dépassements

**2. Optimisation** :
- Right-sizing (dimensionner correctement les ressources)
- Reserved Instances / Savings Plans (engagement longue durée = -40 à -70%)
- Spot Instances (ressources temporaires = -90%)
- Auto-shutdown (éteindre les ressources non utilisées)

**3. Gouvernance** :
- Politiques d'utilisation (qui peut créer quoi)
- Budgets et quotas par équipe
- Validation des coûts avant déploiement

**4. Culture** :
- Responsabilisation des équipes (coût = métrique de performance)
- Collaboration Finance + IT + Métiers

🔧 **Outil** : Check-list d'optimisation des coûts cloud

| Action | Économie typique | Effort |
|--------|------------------|--------|
| **Arrêter les ressources non utilisées** (VM de test oubliées) | 10-30% | Faible |
| **Right-sizing** (réduire la taille des VM sur-dimensionnées) | 20-40% | Moyen |
| **Reserved Instances** (engagement 1 ou 3 ans) | 30-50% | Faible |
| **Auto-shutdown** (éteindre la nuit et week-end les env. dev/test) | 50-70% (dev/test) | Moyen |
| **Spot Instances** (charges non critiques) | 70-90% | Moyen |
| **Optimisation stockage** (lifecycle policies, tiers cold/archive) | 40-60% (stockage) | Faible |
| **Révision licences** (BYOL - Bring Your Own License) | 20-40% | Élevé |

📊 **Exemple pratique : FinOps chez TechVision SA**

**Situation initiale (T0)** : Facture Azure = CHF 52'000/an

**Audit FinOps (1 mois)** :

| Problème identifié | Coût gaspillé | Action |
|--------------------|---------------|--------|
| 5 VMs de test oubliées (tournent 24/7) | CHF 12'000/an | Suppression |
| VM production sur-dimensionnée (32 vCPU utilisés à 15%) | CHF 8'000/an | Right-sizing (32→8 vCPU) |
| Pas d'engagement Reserved Instances | CHF 15'000/an | Achat RI 1 an |
| Env. dev/test actifs la nuit et week-end | CHF 6'000/an | Auto-shutdown |

**Résultat** :
- **Économies** : CHF 41'000/an (79% de réduction !)
- **Nouvelle facture** : CHF 11'000/an
- **Effort** : 40h d'analyse + configuration automatisations

**ROI FinOps** : Immédiat (économies > coût de l'effort)

---

## 10.2 Gestion de la cybersécurité dans l'architecture IT

### 10.2.1 Security by Design

#### Principe

**Security by Design** : Intégrer la sécurité dès la conception de l'architecture, pas en couche finale.

❌ **Approche classique** (mauvaise) :
```
1. Concevoir l'architecture
2. Développer
3. Ajouter la sécurité (firewall, antivirus)
```
→ Vulnérabilités intégrées, sécurité superficielle

✅ **Security by Design** :
```
1. Modélisation des menaces (Threat Modeling)
2. Conception sécurisée (principe du moindre privilège, défense en profondeur)
3. Développement sécurisé (SAST, DAST, code reviews)
4. Tests de sécurité (pentest)
5. Déploiement sécurisé (secrets management, réseau segmenté)
6. Surveillance continue (SIEM, SOC)
```

### 10.2.2 Architecture de sécurité en couches (Defense in Depth)

#### Les 7 couches de sécurité

```
1. PÉRIMÈTRE (Firewall, IDS/IPS, DMZ)
   ↓
2. RÉSEAU (Segmentation, VPN, NAC)
   ↓
3. HÔTE (Hardening, EDR, Patch Management)
   ↓
4. APPLICATION (WAF, SAST/DAST, OWASP Top 10)
   ↓
5. DONNÉES (Chiffrement, DLP, Masking)
   ↓
6. IDENTITÉ (IAM, MFA, PAM)
   ↓
7. GOUVERNANCE (Politiques, Audit, Formation)
```

💡 **Point clé** : Si une couche est compromise, les autres protègent encore. Pas d'œuf dans le même panier !

#### Composants clés de l'architecture de sécurité

**1. Segmentation réseau (Zero Trust)** :
```
Internet
   ↓ Firewall externe
DMZ (serveurs web publics)
   ↓ Firewall interne
Réseau interne
   ├─ VLAN Utilisateurs
   ├─ VLAN Serveurs
   ├─ VLAN Admin
   └─ VLAN IoT (isolé)
```

**2. Gestion des identités et accès (IAM)** :
- Authentification forte (MFA obligatoire)
- Principe du moindre privilège (least privilege)
- Gestion des comptes privilégiés (PAM - Privileged Access Management)
- Révocation immédiate des accès (départs)

**3. Chiffrement** :
- **En transit** : TLS/SSL (HTTPS, VPN)
- **Au repos** : Chiffrement disques, bases de données, sauvegardes
- **Clés** : Gestion centralisée (Azure Key Vault, AWS KMS)

**4. Surveillance et détection** :
- **SIEM** (Security Information and Event Management) : Centralisation et corrélation des logs
- **EDR** (Endpoint Detection and Response) : Détection sur postes de travail
- **SOC** (Security Operations Center) : Équipe de surveillance 24/7 (interne ou externalisé)

📊 **Exemple pratique : Architecture sécurité TechVision SA**

**Composants déployés** :

| Couche | Solution | Coût annuel | Statut |
|--------|----------|-------------|--------|
| **Périmètre** | Firewall FortiGate | CHF 8'000 | ✅ Déployé |
| **Réseau** | Segmentation VLANs | CHF 0 (config) | ✅ Déployé |
| **Hôte** | EDR SentinelOne | CHF 12'000 | ✅ Déployé (2024) |
| **Application** | WAF Cloudflare | CHF 3'000 | ✅ Déployé |
| **Données** | Chiffrement Azure (natif) | CHF 0 | ✅ Actif |
| **Identité** | Azure AD + MFA | CHF 6'000 | ✅ Déployé |
| **Gouvernance** | SIEM externalisé (MSSP) | CHF 18'000 | 🟡 En cours (2025) |

**Budget sécurité total** : CHF 47'000/an (4,3% du budget IT)

### 10.2.3 Gestion des vulnérabilités

#### Processus de Vulnerability Management

```
1. INVENTAIRE des actifs
   ↓
2. SCAN des vulnérabilités (automatisé)
   ↓
3. PRIORISATION (CVSS score + criticité métier)
   ↓
4. REMEDIATION (patch, mitigation, acceptation)
   ↓
5. VÉRIFICATION (re-scan)
   ↓
6. REPORTING
```

**Cycle continu** : Scan hebdomadaire ou mensuel

#### Priorisation des vulnérabilités

**CVSS Score** (Common Vulnerability Scoring System) : 0 à 10

| Score | Sévérité | Action |
|-------|----------|--------|
| **9.0 - 10.0** | Critique | Corriger immédiatement (< 24h) |
| **7.0 - 8.9** | Élevée | Corriger sous 7 jours |
| **4.0 - 6.9** | Moyenne | Corriger sous 30 jours |
| **0.1 - 3.9** | Faible | Corriger opportunément |

💡 **Point clé** : Croiser CVSS avec la criticité métier. Une vulnérabilité "faible" sur un système critique peut être prioritaire !

🔧 **Outil** : Matrice de priorisation des vulnérabilités

```
Criticité CVSS
    ↑
    │
 10 │  P1  │  P1  │ P1  │ P1
    ├──────┼──────┼─────┼────
  7 │  P2  │  P1  │ P1  │ P1
    ├──────┼──────┼─────┼────
  4 │  P3  │  P2  │ P1  │ P1
    ├──────┼──────┼─────┼────
  0 │  P4  │  P3  │ P2  │ P1
    └──────┴──────┴─────┴────→ Criticité Métier
    Faible Moyenne Élevée Critique

P1 = < 24h, P2 = < 7j, P3 = < 30j, P4 = Opportun
```

---

## 10.3 Infrastructure as Code et DevOps

### 10.3.1 Infrastructure as Code (IaC)

#### Principe

**IaC** : Gérer et provisionner l'infrastructure via du code (fichiers de configuration) plutôt que manuellement.

**Avantages** :
- ✅ **Reproductibilité** : Environnements identiques (dev = test = prod)
- ✅ **Versioning** : Infrastructure dans Git, historique des changements
- ✅ **Automatisation** : Déploiement en minutes vs heures/jours
- ✅ **Documentation** : Le code est la documentation
- ✅ **Scalabilité** : Créer 10 serveurs aussi facilement que 1

#### Technologies IaC

**Terraform** (HashiCorp) :
- Multi-cloud (AWS, Azure, Google Cloud, etc.)
- Langage HCL (déclaratif)
- État de l'infrastructure (state file)
- Très populaire

**Ansible** :
- Configuration management
- Langage YAML
- Agentless (SSH)
- Idempotent

**CloudFormation** (AWS) / ARM Templates (Azure) :
- Spécifiques à un cloud
- Intégration native

**Pulumi** :
- IaC avec langages de programmation (Python, TypeScript, Go)
- Alternative moderne à Terraform

📊 **Exemple pratique : IaC avec Terraform chez TechVision SA**

**Fichier `main.tf`** (simplifié) :

```hcl
# Définition du provider
provider "azurerm" {
  features {}
}

# Resource Group
resource "azurerm_resource_group" "rg" {
  name     = "rg-techvision-prod"
  location = "West Europe"
}

# Virtual Network
resource "azurerm_virtual_network" "vnet" {
  name                = "vnet-prod"
  address_space       = ["10.0.0.0/16"]
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
}

# Virtual Machine
resource "azurerm_virtual_machine" "vm" {
  name                  = "vm-web-prod"
  location              = azurerm_resource_group.rg.location
  resource_group_name   = azurerm_resource_group.rg.name
  network_interface_ids = [azurerm_network_interface.nic.id]
  vm_size               = "Standard_B2s"
  
  storage_image_reference {
    publisher = "Canonical"
    offer     = "UbuntuServer"
    sku       = "18.04-LTS"
    version   = "latest"
  }
  
  # ... configuration détaillée ...
}
```

**Commandes** :

```bash
terraform init      # Initialiser
terraform plan      # Prévisualiser les changements
terraform apply     # Appliquer (créer/modifier l'infrastructure)
terraform destroy   # Détruire l'infrastructure
```

**Bénéfices réalisés** :
- Création d'un environnement complet : **5 minutes** (vs 2 jours manuellement)
- Environnements dev/test/prod identiques
- Changements versionnés dans GitLab
- Rollback facile en cas de problème

### 10.3.2 DevOps : Culture et pratiques

#### Qu'est-ce que DevOps ?

**DevOps** = Development + Operations

**Définition** : Culture, pratiques et outils pour améliorer la collaboration entre les équipes de développement et d'exploitation, accélérer la livraison de logiciels de qualité.

**Principes DevOps** :
- **Culture** : Collaboration, responsabilité partagée, confiance
- **Automatisation** : CI/CD, tests, déploiements
- **Mesure** : Monitoring, métriques, feedback loops
- **Partage** : Transparence, communication, apprentissage

#### Le pipeline CI/CD

**CI (Continuous Integration)** :
- Intégration fréquente du code (plusieurs fois par jour)
- Build automatique
- Tests automatisés
- Détection rapide des bugs

**CD (Continuous Delivery / Deployment)** :
- Déploiement automatisé (ou semi-automatisé) en production
- Releases fréquentes (journalières, hebdomadaires)
- Réduction du time-to-market

**Pipeline type** :

```
CODE (Dev push Git)
   ↓
BUILD (Compilation, packaging)
   ↓
TESTS UNITAIRES
   ↓
TESTS D'INTÉGRATION
   ↓
ANALYSE QUALITÉ (SonarQube)
   ↓
DÉPLOIEMENT STAGING (automatique)
   ↓
TESTS AUTOMATISÉS (smoke tests)
   ↓
VALIDATION MANUELLE (optionnel)
   ↓
DÉPLOIEMENT PRODUCTION (automatique ou manuel)
   ↓
MONITORING & ALERTES
```

📊 **Exemple pratique : Pipeline CI/CD TechVision SA**

**Avant DevOps (2023)** :
- Déploiements manuels (SCP, RDP, scripts)
- Fréquence : 1x/mois
- Durée : 4h (soirée, stress)
- Taux d'échec : 25%
- Rollback : 2h

**Après DevOps (2025)** :
- Pipeline GitLab CI/CD automatisé
- Fréquence : 2-3x/semaine
- Durée : 15 minutes (automatique)
- Taux d'échec : 5%
- Rollback : 5 minutes

**Fichier `.gitlab-ci.yml`** (simplifié) :

```yaml
stages:
  - build
  - test
  - deploy

build:
  stage: build
  script:
    - docker build -t app:$CI_COMMIT_SHA .
    - docker push app:$CI_COMMIT_SHA

test:
  stage: test
  script:
    - npm install
    - npm run test
    - npm run lint

deploy_staging:
  stage: deploy
  script:
    - kubectl set image deployment/app app=app:$CI_COMMIT_SHA
  environment: staging
  only:
    - develop

deploy_production:
  stage: deploy
  script:
    - kubectl set image deployment/app app=app:$CI_COMMIT_SHA
  environment: production
  only:
    - main
  when: manual  # Validation manuelle pour la prod
```

### 10.3.3 Conteneurisation et orchestration

#### Docker : Conteneurisation

**Conteneur** : Package léger contenant une application et toutes ses dépendances.

**Avantages** :
- ✅ Portabilité (run anywhere)
- ✅ Isolation (n'interfère pas avec l'hôte ou autres conteneurs)
- ✅ Légèreté (vs VM : MB vs GB, secondes vs minutes)
- ✅ Cohérence (dev = prod)

**Dockerfile** : Recette pour construire une image Docker

```dockerfile
# Exemple Dockerfile Node.js
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 3000
CMD ["node", "server.js"]
```

**Commandes Docker** :

```bash
docker build -t myapp:1.0 .          # Construire l'image
docker run -p 3000:3000 myapp:1.0    # Lancer le conteneur
docker ps                             # Lister les conteneurs actifs
docker logs <container_id>            # Voir les logs
```

#### Kubernetes : Orchestration de conteneurs

**Problème** : Comment gérer des centaines de conteneurs en production ?
- Déploiement automatique
- Scalabilité (auto-scaling)
- Self-healing (redémarrage automatique si crash)
- Load balancing
- Mises à jour sans interruption (rolling updates)

**Solution** : **Kubernetes** (K8s)

**Concepts clés** :
- **Pod** : Unité de déploiement (1 ou plusieurs conteneurs)
- **Deployment** : Déclaration de l'état désiré (ex: 3 réplicas du pod)
- **Service** : Load balancer interne ou externe
- **Ingress** : Routage HTTP/HTTPS
- **ConfigMap / Secret** : Configuration et secrets

📊 **Exemple pratique : Kubernetes chez TechVision SA (2026)**

**Fichier `deployment.yaml`** :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
spec:
  replicas: 3              # 3 instances de l'app
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
      - name: webapp
        image: webapp:1.2.0
        ports:
        - containerPort: 3000
        resources:
          requests:           # Ressources minimales
            memory: "256Mi"
            cpu: "100m"
          limits:             # Ressources maximales
            memory: "512Mi"
            cpu: "500m"
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: url
---
apiVersion: v1
kind: Service
metadata:
  name: webapp-service
spec:
  type: LoadBalancer
  selector:
    app: webapp
  ports:
  - port: 80
    targetPort: 3000
```

**Bénéfices** :
- Auto-scaling : 3 pods → 20 pods si pic de charge
- Self-healing : Pod crashé → redémarré automatiquement
- Zero-downtime deployments : Rolling update (1 pod à la fois)
- Haute disponibilité : Pods répartis sur plusieurs nodes

---

## 10.4 Stratégie de continuité d'activité et reprise après sinistre (BCP / DRP)

### 10.4.1 Concepts clés

#### Définitions

**BCP (Business Continuity Plan)** : Plan de continuité d'activité
- **Objectif** : Maintenir les opérations critiques pendant et après un sinistre
- **Périmètre** : Toute l'organisation (pas que l'IT)

**DRP (Disaster Recovery Plan)** : Plan de reprise après sinistre
- **Objectif** : Restaurer les systèmes IT après un sinistre
- **Périmètre** : Infrastructure IT

💡 **Point clé** : DRP ⊂ BCP (le DRP est une composante du BCP)

#### Métriques clés

**RTO (Recovery Time Objective)** :
- Temps maximum acceptable pour restaurer un système
- "Dans combien de temps doit-on être de nouveau opérationnel ?"
- Exemple : RTO = 4 heures

**RPO (Recovery Point Objective)** :
- Perte de données maximale acceptable
- "Combien de données peut-on se permettre de perdre ?"
- Exemple : RPO = 1 heure (perte max : 1h de données)

```
         Incident
            ↓
|-------- RPO --------|-------- RTO --------|
Dernière    Point de     Incident   Système   Retour à
sauvegarde  restauration            restauré  la normale
```

📊 **Exemple pratique : Définition RTO/RPO TechVision SA**

| Système | Criticité | RTO | RPO | Justification |
|---------|-----------|-----|-----|---------------|
| **ERP Odoo** | Critique | 4h | 1h | Production arrêtée si indisponible |
| **CRM Salesforce** | Élevée | 8h | 4h | Commerciaux ralentis mais peuvent travailler |
| **Site web** | Élevée | 2h | 24h | Image de marque, pas de transactionnel |
| **Email** | Élevée | 2h | 1h | Communication essentielle |
| **Serveur fichiers** | Moyenne | 24h | 24h | Données moins critiques |
| **Intranet** | Faible | 48h | 1 semaine | Information, pas bloquant |

### 10.4.2 Stratégies de sauvegarde

#### La règle 3-2-1

**3** copies des données :
- 1 production
- 2 sauvegardes

**2** supports différents :
- Disques
- Cloud

**1** copie hors site :
- Géographiquement distant
- Protection contre sinistre physique (incendie, inondation)

#### Types de sauvegardes

**Complète (Full)** :
- Copie de toutes les données
- **Avantages** : Restauration simple et rapide
- **Inconvénients** : Consomme beaucoup de temps et d'espace
- **Fréquence** : Hebdomadaire ou mensuelle

**Incrémentielle** :
- Copie uniquement des modifications depuis la dernière sauvegarde (complète ou incrémentielle)
- **Avantages** : Rapide, peu d'espace
- **Inconvénients** : Restauration plus longue (besoin de toutes les incrémentielles depuis le full)
- **Fréquence** : Quotidienne

**Différentielle** :
- Copie des modifications depuis la dernière sauvegarde complète
- **Avantages** : Restauration plus rapide que incrémentielle (besoin du full + dernière diff)
- **Inconvénients** : Taille croissante au fil de la semaine
- **Fréquence** : Quotidienne

📊 **Exemple pratique : Stratégie sauvegarde TechVision SA**

**Planning** :
```
Dim    Lun    Mar    Mer    Jeu    Ven    Sam
FULL   INCR   INCR   INCR   INCR   INCR   INCR
↓      ↓      ↓      ↓      ↓      ↓      ↓
└──────┴──────┴──────┴──────┴──────┴──────┘
       (toutes les INCR nécessaires pour restaurer)
```

**Technologies** :
- **On-premise** : Sauvegarde sur NAS Synology (12 TB)
- **Cloud** : Réplication vers Azure Backup (3 TB stocké)
- **Rétention** :
  - Quotidiennes : 30 jours
  - Hebdomadaires : 3 mois
  - Mensuelles : 1 an
  - Annuelles : 7 ans (obligations légales)

**Tests de restauration** :
- Trimestriel : Restauration complète sur environnement de test
- Dernière : Q4 2024 → Succès, RTO respecté (3h30 pour ERP)

### 10.4.3 Architectures de haute disponibilité

#### Niveaux de disponibilité

**Calcul de la disponibilité** :

| Disponibilité | Downtime/an | Downtime/mois | Usage |
|---------------|-------------|---------------|-------|
| **90%** (un neuf) | 36,5 jours | 73 heures | Inacceptable |
| **99%** (deux neuf) | 3,65 jours | 7,3 heures | Systèmes peu critiques |
| **99,9%** (trois neuf) | 8,76 heures | 43 minutes | Systèmes importants |
| **99,95%** | 4,38 heures | 22 minutes | Systèmes critiques |
| **99,99%** (quatre neuf) | 52,6 minutes | 4,3 minutes | Très critique |
| **99,999%** (cinq neuf) | 5,26 minutes | 26 secondes | Mission-critical |

#### Architectures redondantes

**Active-Passive (Chaud-Froid)** :
```
┌─── Serveur ACTIF ────┐
│  Traite les requêtes │ ← Trafic
└──────────────────────┘
         ↓ Réplication
┌─── Serveur PASSIF ───┐
│  En attente (standby)│ ← Prend le relais si actif tombe
└──────────────────────┘
```

**Avantages** : Simple, coût modéré
**Inconvénients** : Serveur passif non utilisé (gaspillage), bascule manuelle ou automatique

**Active-Active (Chaud-Chaud)** :
```
┌─── Serveur A ────┐
│  Actif           │ ← 50% trafic
└──────────────────┘
         ↕ Réplication
┌─── Serveur B ────┐
│  Actif           │ ← 50% trafic
└──────────────────┘
```

**Avantages** : Tous les serveurs utilisés, performance élevée, bascule transparente
**Inconvénients** : Plus complexe, coût plus élevé

**Multi-région (Geo-Redundancy)** :
```
┌──── Région Europe (primaire) ────┐
│  Datacenter Zurich               │ ← 100% trafic Europe
└───────────────────────────────────┘
         ↕ Réplication async
┌──── Région USA (backup) ─────────┐
│  Datacenter Virginia             │ ← Prend le relais si Europe tombe
└───────────────────────────────────┘
```

**Avantages** : Protection contre sinistre régional, latence optimisée par région
**Inconvénients** : Complexe, coûteux

📊 **Exemple pratique : HA chez TechVision SA**

**ERP Odoo (critique)** :
- **Avant (2023)** : 1 serveur physique on-premise
  - Disponibilité : ~98% (pannes 2-3x/an)
  - RTO : 8h (restauration depuis sauvegarde)

**Après (2025)** : Azure SQL Database (PaaS) + 2 VMs load-balanced
```
Internet
   ↓
Azure Load Balancer
   ├─→ VM 1 (Active) ─┐
   └─→ VM 2 (Active) ─┤
                      ↓
          Azure SQL Database (HA intégré)
```

- **Disponibilité** : 99,95% (SLA Azure)
- **RTO** : < 1h (basculement automatique)
- **Coût** : CHF 15'000/an (vs CHF 8'000 avant, mais +125% de disponibilité)

### 10.4.4 Élaborer et tester un DRP

#### Contenu d'un DRP

🔧 **Outil** : Structure de DRP

**1. Contexte et périmètre**
- Systèmes couverts
- Scénarios de sinistres (incendie, cyberattaque, panne, etc.)

**2. Rôles et responsabilités**
- Équipe de crise (qui décide ?)
- Équipe technique (qui fait ?)
- Communication (qui informe ?)

**3. Procédures de reprise**
- Par système (étape par étape)
- Ordre de priorité (système critique d'abord)
- Contacts et escalades

**4. Inventaire technique**
- Serveurs, configurations, IP
- Sauvegardes (où, comment restaurer)
- Licences et mots de passe (coffre-fort)

**5. Sites de secours**
- Datacenter de backup
- Cloud (si applicable)
- Bureaux de secours

**6. Plan de communication**
- Interne (employés)
- Externe (clients, fournisseurs, presse)

**7. Annexes**
- Contacts d'urgence
- Check-lists
- Formulaires

#### Tests du DRP

💡 **Point clé** : Un DRP non testé est un DRP inutile !

**Types de tests** :

| Type | Description | Fréquence | Exemple |
|------|-------------|-----------|---------|
| **Test sur table** | Simulation papier, discussion du scénario | Semestriel | "Imaginez que le datacenter brûle, que faites-vous ?" |
| **Test technique** | Restauration réelle sur environnement de test | Trimestriel | Restaurer l'ERP depuis une sauvegarde |
| **Test grandeur nature** | Simulation complète, bascule réelle | Annuel | Basculer sur le site de secours (planifié) |

**Après chaque test** :
- Débriefing (qu'est-ce qui a fonctionné / raté ?)
- Mise à jour du DRP
- Formation si lacunes identifiées

📊 **Exemple pratique : Test DRP TechVision SA (octobre 2024)**

**Scénario** : Ransomware chiffre tous les serveurs de production

**Déroulé** :
1. **T+0** (9h) : Alerte déclenchée
2. **T+15min** : Cellule de crise activée (Sophie, Marc, CEO)
3. **T+30min** : Décision prise → Restauration depuis sauvegardes
4. **T+45min** : Serveurs temporaires créés sur Azure
5. **T+2h** : Restauration ERP depuis backup J-1 (22h la veille)
6. **T+3h** : Tests fonctionnels OK
7. **T+3h30** : Remise en service (communication aux utilisateurs)

**Résultats** :
- ✅ RTO respecté (4h) : 3h30 réel
- ✅ RPO respecté (1h) : Perte de 11h de données (22h→9h), mais acceptable (sauvegarde manuelle faite à 8h30 par chance)
- ❌ Communication client en retard (pas de template prêt)
- ❌ Un mot de passe admin manquant (perte de temps 20 min)

**Actions correctives** :
- Créer templates de communication de crise
- Centraliser tous les mots de passe dans un coffre-fort (1Password)
- Améliorer la sauvegarde (toutes les 4h au lieu de 24h) pour RPO < 4h

---

## 💡 Points clés à retenir

1. **Cloud-native** : Microservices + Conteneurs + Serverless + Auto-scaling = Agilité et scalabilité

2. **FinOps** : Optimiser les coûts cloud (visibilité, right-sizing, reserved instances, auto-shutdown) peut économiser 40-70%

3. **Security by Design** : Intégrer la sécurité dès la conception, pas en couche finale

4. **Defense in Depth** : 7 couches de sécurité (périmètre → gouvernance) - Si une couche tombe, les autres protègent

5. **IaC (Infrastructure as Code)** : Terraform, Ansible → Infrastructure versionnée, reproductible, automatisée

6. **DevOps** : Culture (collaboration Dev+Ops) + Automatisation (CI/CD) + Mesure (monitoring) = Livraison rapide et fiable

7. **Kubernetes** : Orchestration de conteneurs à grande échelle (auto-scaling, self-healing, zero-downtime)

8. **RTO/RPO** : Définir pour chaque système critique - Guide la stratégie de backup et HA

9. **Règle 3-2-1** : 3 copies, 2 supports, 1 hors site - Protection contre tous types de sinistres

10. **DRP testé** : Tester le plan trimestriellement/annuellement - Un DRP non testé est inutile

---

## 📝 Exercices d'application

### Exercice 1 : Architecture cloud

**Contexte** : Application web e-commerce (10'000 users/jour, pics à 50'000 pendant les soldes)

**Consigne** : Concevez l'architecture cloud Azure

1. **Diagramme d'architecture** :
   - Frontend (React)
   - Backend API (Node.js)
   - Base de données (MySQL)
   - Stockage fichiers (images produits)
   - CDN
   - Sécurité (WAF, DDoS protection)

2. **Dimensionnement** :
   - Nombre et taille des VMs / App Services
   - Auto-scaling (règles)
   - Base de données (tier, réplication)

3. **Estimation des coûts** (utiliser Azure Calculator) :
   - Charge normale
   - Charge de pics
   - Coût mensuel moyen

4. **Haute disponibilité** :
   - SLA cible (99,9% ?)
   - Mécanismes de redondance
   - Gestion des pannes

### Exercice 2 : Stratégie de sécurité

**Contexte** : PME 80 personnes, infrastructure hybride (on-premise + Azure)

**Consigne** : Élaborez la stratégie de sécurité

1. **Diagnostic** :
   - Identifier 10 vulnérabilités potentielles
   - Prioriser (matrice criticité)

2. **Architecture de sécurité** :
   - Schéma des 7 couches Defense in Depth
   - Solutions techniques par couche

3. **Politique de sécurité** :
   - Gestion des mots de passe
   - MFA
   - Principe du moindre privilège
   - Patch management

4. **Plan d'action** (18 mois) :
   - 10 actions prioritaires
   - Planning, budget, responsables

5. **Mesure** :
   - KPIs de sécurité (5 minimum)
   - Dashboard de sécurité

### Exercice 3 : Pipeline CI/CD

**Contexte** : Application Node.js déployée manuellement actuellement

**Consigne** : Concevez et implémentez un pipeline CI/CD

1. **Analyse de l'existant** :
   - Processus actuel (manuel)
   - Pain points
   - Fréquence de déploiement actuelle

2. **Design du pipeline** :
   - Étapes du pipeline (build, test, deploy)
   - Outils (GitLab CI, GitHub Actions, Jenkins ?)
   - Environnements (dev, staging, prod)

3. **Fichier de configuration** :
   - Rédigez le fichier `.gitlab-ci.yml` ou équivalent
   - Inclure : build, tests, sécurité (scan), déploiement

4. **Stratégie de déploiement** :
   - Blue/Green ? Canary ? Rolling ?
   - Rollback automatique si échec

5. **Bénéfices attendus** :
   - Réduction du time-to-market
   - Réduction du taux d'erreur
   - Augmentation de la fréquence de déploiement

### Exercice 4 : Plan de continuité (DRP)

**Contexte** : PME, infrastructure critique : ERP, CRM, Email, Fichiers

**Consigne** : Élaborez le DRP complet

1. **Définition des objectifs** :
   - RTO et RPO pour chaque système
   - Justification

2. **Stratégie de sauvegarde** :
   - Type (full, incrémentielle, différentielle)
   - Fréquence
   - Rétention
   - Application de la règle 3-2-1

3. **Architecture de reprise** :
   - Site de secours (où ? cloud ?)
   - Basculement (manuel/automatique)
   - Estimation du coût

4. **Procédures de reprise** :
   - Procédure détaillée pour l'ERP (étape par étape)
   - Rôles et responsabilités
   - Check-lists

5. **Plan de test** :
   - Scénarios de test (3 scénarios)
   - Fréquence des tests
   - Critères de succès

6. **Communication de crise** :
   - Plan de communication interne
   - Plan de communication externe (clients)
   - Templates de messages

---

## 📖 Pour aller plus loin

### Lectures recommandées

**Cloud** :
- **"Cloud Native Transformation"** - Pini Reznik et al.
- **"The Cloud Adoption Playbook"** - Moe Abdula

**DevOps** :
- **"The Phoenix Project"** - Gene Kim (roman sur DevOps)
- **"The DevOps Handbook"** - Gene Kim et al.
- **"Accelerate"** - Nicole Forsgren (recherche sur DevOps)

**Sécurité** :
- **"Practical Cloud Security"** - Chris Dotson
- **"Zero Trust Networks"** - Evan Gilman et Doug Barth

**Infrastructure as Code** :
- **"Terraform: Up & Running"** - Yevgeniy Brikman
- **"Ansible for DevOps"** - Jeff Geerling

### Certifications

**Cloud** :
- AWS Certified Solutions Architect
- Microsoft Azure Administrator (AZ-104)
- Google Cloud Associate Cloud Engineer

**Sécurité** :
- CISSP (Certified Information Systems Security Professional)
- CEH (Certified Ethical Hacker)
- Azure Security Engineer (AZ-500)

**DevOps** :
- Kubernetes Administrator (CKA)
- Docker Certified Associate
- HashiCorp Certified: Terraform Associate

---

**Prochain chapitre** : [Partie V - Chapitre 11 — Budgétisation et contrôle des coûts](../partie_5_gestion_financiere/chapitre_11.md)

**Chapitre précédent** : [Chapitre 9 — Transformation digitale](./chapitre_09.md)

**Retour à la table des matières** : [README](../README.md)

