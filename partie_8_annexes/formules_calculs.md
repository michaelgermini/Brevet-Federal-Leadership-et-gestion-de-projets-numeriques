# Annexe : Formules et calculs mathématiques

## 📊 Formules financières IT

### 1. ROI (Return On Investment)

```
ROI = (Bénéfices cumulés - Investissement) / Investissement × 100
```

**Exemple** : Projet CHF 100K, bénéfices CHF 150K sur 3 ans
ROI = (150K - 100K) / 100K × 100 = **50%**

### 2. VAN (Valeur Actuelle Nette)

```
VAN = Σ [Bénéfice année n / (1 + taux)^n] - Investissement initial
```

**Exemple** : Taux 8%, 3 ans, bénéfices annuels CHF 50K, investissement CHF 120K

| Année | Bénéfice | Coefficient | VAN année | Cumulé |
|-------|----------|-------------|-----------|--------|
| 0 | -120K | 1.000 | -120K | -120K |
| 1 | 50K | 0.926 | 46.3K | -73.7K |
| 2 | 50K | 0.857 | 42.85K | -30.85K |
| 3 | 50K | 0.794 | 39.7K | +8.85K |

**VAN** = **+CHF 8.85K** (projet rentable)

### 3. Payback (Délai de récupération)

```
Payback = Investissement / Bénéfice annuel moyen
```

**Exemple** : CHF 100K / CHF 30K/an = **3.33 ans**

### 4. Coût Total de Possession (TCO)

```
TCO = Coût acquisition + Σ (Coûts opérationnels année n) + Coût fin de vie
```

**Exemple** : Serveur CHF 15K + 3 ans × CHF 5K/an + CHF 1K décommissionnement = **CHF 31K**

### 5. Coût d'indisponibilité

```
Coût indispo = (CA annuel / 365) × nb jours indispo × impact (%)
```

**Exemple** : CA 10M€, 1 jour indispo, impact 50% = **€13.7K**

### 6. Économies FinOps

```
Économie auto-shutdown = Heures éteintes × coût horaire × % ressources
```

**Exemple** : 16h/jour × 20 jours × CHF 50/h × 80% = **CHF 12.8K/mois**

## 📈 Formules de performance IT

### 7. Disponibilité (Uptime)

```
Disponibilité = (Temps total - Temps indispo) / Temps total × 100
```

**Exemple** : 8760h/an - 8.76h = 8751.24h → **99.9%**

### 8. MTTR (Mean Time To Repair)

```
MTTR = Σ Temps réparation / Nombre d'incidents
```

**Exemple** : 5 incidents × 4h + 3 incidents × 2h = 26h / 8 incidents = **3.25h**

### 9. FCR (First Call Resolution)

```
FCR = Tickets résolus N1 / Total tickets × 100
```

**Exemple** : 850/1000 = **85%**

### 10. Taux de cache hit

```
Taux cache = (Hits / (Hits + Misses)) × 100
```

**Exemple** : 9500 hits / (9500 + 500) = **95%**

## 🎯 Formules de projet

### 11. Vélocité Agile (Scrum)

```
Vélocité = Story Points livrés / Nombre de sprints
```

**Exemple** : 450 SP / 10 sprints = **45 SP/sprint**

### 12. Earned Value Management (EVM)

```
EV (Valeur acquise) = % avancement physique × Budget total
PV (Valeur planifiée) = Budget prévu pour la période
AC (Coût réel) = Coûts engagés
CV (Variance coût) = EV - AC
SV (Variance planning) = EV - PV
CPI (Indice performance coût) = EV / AC
SPI (Indice performance planning) = EV / PV
EAC (Estimation à terminaison) = AC + (BAC - EV) / CPI
```

**Exemple** : Projet CHF 100K, 50% fait, CHF 60K dépensés
EV = 50% × 100K = CHF 50K
CV = 50K - 60K = **-CHF 10K** (dépassement)
CPI = 50K / 60K = **0.83** (inefficace)

### 13. Productivité équipe

```
Productivité = Valeur livrée / Ressources utilisées
```

**Exemple** : 100 fonctionnalités / 5 FTE × 6 mois = **3.33 fonctionnalités/FTE/mois**

## 📊 Tableaux de référence

### Seuils de performance IT

| Métrique | Excellent | Bon | Moyen | Critique |
|----------|-----------|-----|-------|----------|
| **Disponibilité** | >99.9% | 99.5-99.9% | 99-99.5% | <99% |
| **MTTR** | <1h | <4h | <8h | >8h |
| **Temps réponse** | <500ms | <2s | <5s | >5s |
| **FCR** | >90% | 80-90% | 70-80% | <70% |
| **ROI projet** | >50% | 25-50% | 0-25% | <0% |

### Ratios budgétaires IT

| Ratio | Formule | Benchmark PME |
|-------|---------|---------------|
| **IT/CA** | Budget IT / CA × 100 | 3-8% |
| **Coût IT/utilisateur** | Budget IT / Nb utilisateurs | <CHF 10K/an |
| **Run/Build** | Run / (Run + Build) | 60-70% Run |
| **CAPEX/OPEX** | CAPEX / (CAPEX + OPEX) | 20-30% CAPEX |

## 🧮 Calculatrices pratiques

### Calculateur ROI projet

```python
def calcul_roi(investissement, benefices_annuels, duree, taux_actualisation=0.08):
    van = 0
    for annee in range(1, duree + 1):
        van += benefices_annuels / (1 + taux_actualisation) ** annee
    van -= investissement
    roi = (van / investissement) * 100 if investissement > 0 else 0
    payback = investissement / benefices_annuels if benefices_annuels > 0 else 0
    return van, roi, payback
```

### Calculateur coût indisponibilité

```python
def cout_indisponibilite(ca_annuel, jours_indispo, impact_pourcent):
    cout_journalier = ca_annuel / 365
    cout_indispo = cout_journalier * jours_indispo * (impact_pourcent / 100)
    return cout_indispo
```

---

**Retour aux annexes** : [README](./README.md)
