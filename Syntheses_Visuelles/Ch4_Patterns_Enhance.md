# 🎨 Synthèse visuelle : Chapitre 4 - Patterns de prompts

## 🧠 Mind Map : Les 12 patterns fondamentaux

```mermaid
mindmap
  root((Patterns de Prompts))
    Complexité Faible
      Rôle
        ::icon(fa fa-user)
        Simulation persona
        +15-25% efficacité
        2 min implémentation
      Format
        ::icon(fa fa-list)
        Structurer sortie
        +10-20% efficacité
        3 min implémentation
    Complexité Moyenne
      Contexte
        ::icon(fa fa-info-circle)
        Background fourni
        +20-35% efficacité
        5 min implémentation
      Exemples
        ::icon(fa fa-graduation-cap)
        Few-shot learning
        +30-45% efficacité
        10 min implémentation
      Contraintes
        ::icon(fa fa-ban)
        Limiter scope
        +25-40% efficacité
        8 min implémentation
    Complexité Élevée
      Étapes
        ::icon(fa fa-sitemap)
        Tâches séquentielles
        +35-50% efficacité
        15 min implémentation
      Feedback
        ::icon(fa fa-refresh)
        Itération améliorative
        +40-60% efficacité
        20 min implémentation
      Multi-modal
        ::icon(fa fa-images)
        Texte + image
        +45-65% efficacité
        25 min implémentation
    Complexité Expert
      Chaînage
        ::icon(fa fa-link)
        Prompt chaining
        +50-70% efficacité
        30 min implémentation
      Meta-prompting
        ::icon(fa fa-brain)
        Auto-amélioration
        +55-75% efficacité
        45 min implémentation
      Few-shot CoT
        ::icon(fa fa-lightbulb)
        Raisonnement complexe
        +60-80% efficacité
        60 min implémentation
      Prompt Engineering Avancé
        ::icon(fa fa-rocket)
        Optimisation maximale
        +65-85% efficacité
        90 min implémentation
```

## 📊 Matrice de sélection : Pattern vs Use Case

| Use Case ↓ / Pattern → | Rôle | Few-shot | CoT | Chaînage | Recommandation |
|------------------------|------|----------|-----|----------|----------------|
| **Génération simple** | 🟢 | 🟡 | 🔴 | 🔴 | Rôle + Format |
| **Classification** | 🟡 | 🟢 | 🟡 | 🔴 | Few-shot |
| **Raisonnement logique** | 🔴 | 🟡 | 🟢 | 🟡 | CoT |
| **Workflow complexe** | 🔴 | 🔴 | 🟡 | 🟢 | Chaînage |
| **Créativité pure** | 🟢 | 🟡 | 🔴 | 🔴 | Rôle + Contraintes |
| **Optimisation SEO** | 🟡 | 🟢 | 🟡 | 🟢 | Chaînage + Few-shot |

**Légende** : 🟢 Optimal, 🟡 Bon, 🔴 Non recommandé

## 📈 Graphique : Efficacité vs Complexité

```mermaid
lineXY
    title Efficacité des patterns selon complexité
    x-axis Complexité (1-10)
    y-axis Efficacité (% amélioration)
    line Pattern Rôle [1, 20]
    line Pattern Few-shot [3, 37]
    line Pattern CoT [5, 45]
    line Pattern Chaînage [7, 60]
    line Pattern Meta [9, 70]
    line Pattern Avancé [10, 75]
```

## 🔄 Flowchart : Chaînage de prompts optimisé

```mermaid
flowchart TD
    A[Phase 1: Analyse] --> B{Qualité output?}
    B -->|Oui| C[Phase 2: Synthèse]
    B -->|Non| D[Révision Phase 1]
    D --> A
    C --> E{Structure cohérente?}
    E -->|Oui| F[Phase 3: Optimisation]
    E -->|Non| G[Révision Phase 2]
    G --> C
    F --> H{Objectifs atteints?}
    H -->|Oui| I[Output final]
    H -->|Non| J[Révision Phase 3]
    J --> F

    style A fill:#e1f5fe
    style C fill:#f3e5f5
    style F fill:#e8f5e8
    style I fill:#fff3e0
```

## 📋 Check-list visuelle : Évaluation pattern

### ✅ **Critères de qualité**

- [ ] **Pertinence** : Adéquation tâche/objectif
- [ ] **Efficacité** : Amélioration mesurable
- [ ] **Simplicité** : Facilité implémentation
- [ ] **Robustesse** : Fonctionne variations
- [ ] **Évolutivité** : Adaptable changements

### 📊 **Score radar : Pattern idéal**

```mermaid
radar
    title Profil pattern idéal
    axes Pertinence, Efficacité, Simplicité, Robustesse, Évolutivité
    pattern1 [9, 8, 7, 8, 9]
    pattern2 [7, 9, 5, 6, 7]
    pattern3 [8, 6, 9, 9, 8]
```

**Légende** :
- Pattern1 : Few-shot CoT (équilibré)
- Pattern2 : Chaînage (efficace mais complexe)
- Pattern3 : Rôle + Format (simple et robuste)

## 🎯 Exemple visuel : Before/After pattern

### **Avant : Prompt basique**
```
Explique l'IA de manière simple.
```
**Résultat** : Texte linéaire, jargon technique, 85% compréhension

### **Après : Pattern optimisé**
```
Tu es un professeur d'université expliquant à des lycéens.
Explique l'intelligence artificielle en 3 parties :
1. Concepts de base (analogies)
2. Fonctionnement technique (simplifié)
3. Impacts quotidiens (exemples concrets)

Utilise un ton encourageant et des questions rhétoriques.
```
**Résultat** : Structure claire, analogies accessibles, 95% compréhension

### **Métriques visuelles d'amélioration**

```mermaid
bar
    title Amélioration par dimension
    x-axis Dimension
    y-axis Score (/10)
    bar Avant [6.5, 7.2, 5.8, 6.9]
    bar Après [9.2, 9.1, 8.7, 9.3]
```

**Dimensions** : Clarté, Structure, Engagement, Efficacité pédagogique

## 🏆 Badge de compétence : Maître des patterns

### **Niveau Débutant** ⭐
- Connait 5 patterns de base
- Applique 1-2 patterns simples
- Amélioration moyenne : +20%

### **Niveau Intermédiaire** ⭐⭐
- Maîtrise 8 patterns
- Combine 2-3 patterns
- Amélioration moyenne : +40%
- Utilise métriques d'évaluation

### **Niveau Expert** ⭐⭐⭐
- Maîtrise les 12 patterns
- Construit des chaînes complexes
- Amélioration moyenne : +60%
- Enseigne et optimise pour autrui

### **Niveau Maître** ⭐⭐⭐⭐
- Innove de nouveaux patterns
- Automatise l'optimisation
- Amélioration moyenne : +80%
- Publie des benchmarks

---

## 🔗 Liens connexes

- **[Chapitre 3](../Partie_I_Bases/Chapitre_3_Outils_affinage.md)** : Outils pour implémenter les patterns
- **[Chapitre 6](../Partie_II_Techniques/Chapitre_6_Optimisation_evaluation.md)** : Métriques détaillées d'évaluation
- **[Guide complet](../Guides_Chapitres/Guide_Chapitre_4_Complet.md)** : Exercices pratiques
- **[Exemples concrets](../Exemples_Prompts_Concrets.md)** : Applications réelles

**Créé avec** : Mermaid diagrams, émojis pédagogiques, structure modulaire
**Objectif** : Apprentissage visuel accéléré et mémorisation durable
