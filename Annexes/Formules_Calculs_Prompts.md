# 📊 Annexe : Formules et calculs pour l'évaluation des prompts

## 🎯 Métriques d'évaluation quantitative

### 1. Précision et pertinence

```
Précision = (Informations_correctes / Informations_totales) × 100
Pertinence = (Informations_utiles / Informations_correctes) × 100
Score_global = (Précision × Pertinence) / 100
```

**Exemple** :
- Prompt : "Explique l'IA en 3 paragraphes"
- Informations totales : 15 faits mentionnés
- Informations correctes : 13 (87% précision)
- Informations utiles : 11 (85% pertinence du contexte demandé)
- **Score global** : (87 × 85) / 100 = **74%**

### 2. Efficacité temporelle

```
Efficacité_temporelle = (Amélioration_qualité × 100) / Temps_implémentation_minutes
```

**Exemple** :
- Amélioration qualité : +35%
- Temps implémentation : 12 minutes
- **Efficacité** : (35 × 100) / 12 = **292% par minute**

### 3. Score de cohérence (0-10)

```
Cohérence = 10 - (Nombre_contradictions × 2) - (Incohérences_mineures × 0.5)
```

**Facteurs déduits** :
- Contradiction majeure : -2 points
- Incohérence mineure : -0.5 point
- Ton instable : -1 point

### 4. Score de structure (0-10)

```
Structure = (Clarté_organisation × 0.4) + (Hiérarchie_titres × 0.3) + (Transitions_logiques × 0.3)
```

**Sous-scores** :
- Organisation claire : 0-4 points
- Hiérarchie appropriée : 0-3 points
- Transitions fluides : 0-3 points

## 📈 Métriques ROUGE pour génération de texte

### ROUGE-1 (Unigrams)

```
ROUGE-1 = (Nombre_mots_communs) / (Total_mots_référence)
```

**Exemple** :
- Texte généré : "L'IA transforme notre façon de travailler"
- Référence : "L'intelligence artificielle change notre travail quotidien"
- Mots communs : "L'", "notre", "de" = 3 mots
- Total référence : 6 mots
- **ROUGE-1** : 3/6 = **50%**

### ROUGE-2 (Bigrams)

```
ROUGE-2 = (Nombre_bigrams_communs) / (Total_bigrams_référence)
```

**Exemple** :
- Généré : "L'IA transforme notre façon de travailler"
- Bigrams généré : ["L'IA", "IA transforme", "transforme notre", "notre façon", "façon de", "de travailler"]
- Référence : "L'intelligence artificielle change notre travail quotidien"
- Bigrams référence : ["L'intelligence", "intelligence artificielle", "artificielle change", "change notre", "notre travail", "travail quotidien"]
- Bigrams communs : Aucun
- **ROUGE-2** : 0/6 = **0%** (vocabulaire trop différent)

### ROUGE-L (Longest Common Subsequence)

```
ROUGE-L = (Longueur_LCS) / (Longueur_référence)
```

**Exemple** :
- Généré : "L'IA aide les entreprises"
- Référence : "L'intelligence artificielle aide les entreprises modernes"
- LCS : "L'IA aide les entreprises" (5 mots)
- Longueur référence : 6 mots
- **ROUGE-L** : 5/6 = **83%**

## 🧠 Métriques psycholinguistiques

### 5. Score de lisibilité Flesch

```
Score_Flesch = 206.835 - (1.015 × Mots_moyens_phrase) - (84.6 × Syllabes_moyennes_mot)
```

**Interprétation** :
- **90-100** : Très facile (5ème année)
- **80-89** : Facile (6ème année)
- **70-79** : Plutôt facile (7ème année)
- **60-69** : Standard (8-9ème année)
- **50-59** : Difficile (10-12ème année)
- **0-49** : Très difficile (université+)

**Exemple** :
- Mots moyens par phrase : 12
- Syllabes moyennes par mot : 1.8
- **Score** : 206.835 - (1.015 × 12) - (84.6 × 1.8) = 206.835 - 12.18 - 152.28 = **42.375** → Très difficile

### 6. Diversité lexicale (TTR)

```
TTR = (Nombre_mots_uniques / Nombre_mots_total) × 100
```

**Exemple** :
- Texte : "L'IA est utile. L'IA aide beaucoup. L'IA transforme le travail."
- Mots uniques : 9 (L', IA, est, utile, aide, beaucoup, transforme, le, travail)
- Mots total : 12
- **TTR** : (9/12) × 100 = **75%**

## 🎯 Métriques de performance IA

### 7. Perplexité (qualité langage)

```
Perplexité = exp(Entropie_moyenne)
```

**Interprétation** :
- **< 10** : Excellent (langage très naturel)
- **10-20** : Bon
- **20-50** : Acceptable
- **> 50** : Médiocre

**Exemple** :
- Entropie moyenne : 2.5 bits
- **Perplexité** : exp(2.5) = **12.18** → Bon

### 8. Score de similarité sémantique

```
Similarité = cosinus(vecteur_prompt, vecteur_réponse)
```

**Plage** : 0 (orthogonale) à 1 (identique)
**Exemple** : 0.87 (très similaire sémantiquement)

## 📊 Benchmarks comparatifs

### Performance par modèle (2024)

| Modèle | ROUGE-1 moyen | Perplexité | TTR | Score Flesch | Efficacité patterns |
|--------|----------------|------------|-----|--------------|-------------------|
| **GPT-4** | 78% | 8.5 | 68% | 65 | 92% |
| **Claude 3** | 76% | 9.2 | 71% | 68 | 89% |
| **Gemini 1.5** | 74% | 10.1 | 69% | 63 | 87% |
| **GPT-3.5** | 71% | 12.3 | 65% | 60 | 78% |

### Impact des patterns sur les métriques

| Pattern appliqué | Δ ROUGE-1 | Δ Perplexité | Δ TTR | Δ Efficacité globale |
|-----------------|-----------|--------------|-------|----------------------|
| **Baseline** | 0% | 0 | 0% | 0% |
| **Rôle** | +8% | -5% | +3% | +15% |
| **Few-shot** | +15% | -12% | +8% | +28% |
| **CoT** | +22% | -18% | +12% | +35% |
| **Chaînage** | +28% | -25% | +15% | +42% |

## 🧮 Calculateurs pratiques

### Calculateur d'efficacité globale

```python
def efficacite_prompt(amelioration_qualite, temps_minutes, complexite=1):
    """
    Calcule l'efficacité globale d'un prompt

    Args:
        amelioration_qualite: Pourcentage d'amélioration (0-100)
        temps_minutes: Temps d'implémentation
        complexite: Facteur complexité (1-5)

    Returns:
        Efficacité en % par minute ajustée complexité
    """
    efficacite_base = (amelioration_qualite * 100) / temps_minutes
    ajustement_complexite = 1 + (complexite - 1) * 0.2
    return efficacite_base / ajustement_complexite
```

**Exemple d'usage** :
```python
# Few-shot pattern
eff_fewshot = efficacite_prompt(28, 10, 2)  # 280% / 1.2 = 233%
```

### Calculateur de score composite

```python
def score_composite(precision, pertinence, coherence, structure):
    """
    Calcule un score composite sur 100

    Args:
        precision: 0-100
        pertinence: 0-100
        coherence: 0-10
        structure: 0-10

    Returns:
        Score composite 0-100
    """
    poids = {'precision': 0.3, 'pertinence': 0.3, 'coherence': 0.2, 'structure': 0.2}

    coherence_100 = (coherence / 10) * 100
    structure_100 = (structure / 10) * 100

    score = (precision * poids['precision'] +
             pertinence * poids['pertinence'] +
             coherence_100 * poids['coherence'] +
             structure_100 * poids['structure'])

    return min(100, max(0, score))  # Clamp 0-100
```

## 📋 Tableaux de référence

### Seuils d'évaluation par niveau

| Métrique | Débutant (<70) | Intermédiaire (70-85) | Expert (>85) |
|----------|----------------|------------------------|--------------|
| **Précision** | 70-80% | 80-90% | >90% |
| **ROUGE-1** | 60-70% | 70-80% | >80% |
| **Perplexité** | >15 | 10-15 | <10 |
| **Efficacité temporelle** | <150%/min | 150-250%/min | >250%/min |

### Facteurs de correction

| Facteur | Impact sur score | Exemple |
|---------|------------------|---------|
| **Longueur réponse** | +5% si optimale | 200-300 mots |
| **Contexte culturel** | +10% si adapté | Expressions locales |
| **Ton cohérent** | +8% si uniforme | Professionnel constant |
| **Erreurs factuelles** | -15% par erreur | Faits vérifiables |
| **Originalité** | +5% si créatif | Non copié |

---

**Utilisation** : Ces formules permettent d'évaluer objectivement l'efficacité de vos prompts et de comparer différentes approches de prompt engineering.

**Références** : Basé sur les métriques standard NLP (ROUGE, BLEU, perplexité) et benchmarks de recherche en prompt engineering (2024).
