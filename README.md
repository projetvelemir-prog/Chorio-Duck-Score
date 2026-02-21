# 🦆 Chorio Duck Score

A mobile-first, bedside clinical calculator for the **Chorio Duck Score** — a CTG-based scoring tool for peripartum chorioamnionitis diagnosis.

## About

The Chorio Duck Score (0–10) enables timely diagnosis of fetal systemic inflammatory response syndrome (FIRS) based on CTG features. A score ≥ 5 requires urgent clinical review and potential emergency caesarean section.

> **Reference:** Chandraharan E, Bolten M. *Recognition of Chorioamnionitis on the Cardiotocograph (CTG): The role of the "Chorio Duck Score".* Eur J Med Health Sci. 2024;6(1). doi:[10.24018/ejmed.2024.6.1.1994](https://doi.org/10.24018/ejmed.2024.6.1.1994)

## Features

- 📋 5-item wizard interface — one question at a time
- 🔁 Smart auto-escalation for meconium & myometrial irritability items
- ❓ Contextual clinical help for each question (drawn from the published article)
- ⚠️ Urgent alert when score ≥ 5
- 📱 Mobile-first, no scroll required, works offline
- 🏥 Single HTML file — no dependencies, no backend

## Scoring Items

| # | Parameter | Max |
|---|-----------|-----|
| 1 | Baseline FHR (metabolic rate) | 2 |
| 2 | Neuroinflammation signs (ZigZag, cycling, sinusoidal) | 2 |
| 3 | Meconium-stained amniotic fluid | 2 |
| 4 | Myometrial irritability | 2 |
| 5 | Maternal parameters (tachycardia, pyrexia) | 2 |

**Score ≥ 5 → Urgent clinical review + consider emergency caesarean section**

## Clinical Note

Chorioamnionitis is a **fetal disease**. Maternal tachycardia and pyrexia may be absent until very late — only 30% of mothers showed these signs at time of poor perinatal outcome in the medico-legal series.

## Deployment

This is a single static HTML file. It can be deployed anywhere static files are served.

### Vercel (recommended)
See deployment instructions below or connect this repo directly in the Vercel dashboard.

### Local
```bash
open index.html
```

## Disclaimer

This tool is intended to support — not replace — clinical judgment. Always consider the full clinical picture including parity, cervical dilatation, and presence of meconium.
