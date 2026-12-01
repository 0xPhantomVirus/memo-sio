---
title : "sql.md"
date: 2026-12-01
draft: false
---

# Interroger une base de données
```sql
SELECT nom,prenom FROM etudiant WHERE classe = 'SIO1' ORDER BY nom;
```
## Ce que je sais faire
- [x] écrire un SELECT
- [x] filtrer avec WHERE
- [x] faire une jointure

### De la page à la base
```mermaid
flowchart LR
A[Formulaire] --> B[Script PHP] --> C[Base de données]
```
