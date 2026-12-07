---
title: "SQLite vs PostgreSQL — Benchmark de latence #13"
description: "p50/p95/p99 de lecture sur 100,000 lignes, 50 runs, environnement GitHub Actions 1000002026"
date: "2026-12-07T18:51:07.646Z"
slug: "db-latency-013"
benchmark: "db-latency"
run_number: 13
duration_ms: 2250
engines: ["sqlite"]
tags: ["benchmark", "database", "sqlite", "postgresql", "performance"]
generated: true
---

# SQLite vs PostgreSQL — Benchmark de latence \#13

> Article généré automatiquement · Run du 7 décembre 2026 · Durée : 2.3s · Node.js v22.23.5

## Contexte

Benchmark de latence de lecture sur une table de **100,000 lignes** avec **1,000 user_id distincts**. Chaque mesure est la médiane de **50 runs consécutifs** après 5 runs d'échauffement ignorés.

| Paramètre | Valeur |
|-----------|--------|
| Lignes dans la table | 100,000 |
| user_id distincts | 1,000 |
| Runs mesurés | 50 |
| Warmup ignoré | 5 runs |
| LIMIT (SELECT) | 100 |
| Environnement | GitHub Actions 1000002026 · linux/x64 |

## Résultats

### Lecture par user_id (index)

_SELECT avec filtre sur colonne indexée, ORDER BY, LIMIT 100_

| Moteur | p50 | p75 | p95 | p99 | min | max |
|--------|-----|-----|-----|-----|-----|-----|
| **SQLite** _(sql.js (WebAssembly))_ | 0.14 ms | 0.16 ms | 0.18 ms | 0.19 ms | 0.11 ms | 0.19 ms |

**Distribution p99 (relative) :**

```
SQLite       ████████████████████████ 0.19 ms
```

**Tendance SQLite p50 ↗ régression :**

<svg xmlns="http://www.w3.org/2000/svg" width="200" height="40" viewBox="0 0 200 40">
  <polyline points="4.0,36.0 21.5,9.8 38.9,15.6 56.4,30.2 73.8,30.2 91.3,18.5 108.7,6.9 126.2,6.9 143.6,6.9 161.1,4.0 178.5,24.4 196.0,4.0" fill="none" stroke="#6366f1" stroke-width="1.5" stroke-linejoin="round"/>
  <circle cx="196.0" cy="4.0" r="2.5" fill="#6366f1"/>
</svg>

### Scan complet sans index

_SELECT sans WHERE sur colonne non indexée (worst-case)_

| Moteur | p50 | p75 | p95 | p99 | min | max |
|--------|-----|-----|-----|-----|-----|-----|
| **SQLite** _(sql.js (WebAssembly))_ | 24.48 ms | 24.53 ms | 24.67 ms | 24.78 ms | 24.16 ms | 24.78 ms |

**Distribution p99 (relative) :**

```
SQLite       ████████████████████████ 24.78 ms
```

**Tendance SQLite p50 ↗ régression :**

<svg xmlns="http://www.w3.org/2000/svg" width="200" height="40" viewBox="0 0 200 40">
  <polyline points="4.0,36.0 21.5,7.0 38.9,11.9 56.4,19.6 73.8,19.9 91.3,12.0 108.7,6.2 126.2,8.4 143.6,6.2 161.1,4.0 178.5,19.3 196.0,6.0" fill="none" stroke="#6366f1" stroke-width="1.5" stroke-linejoin="round"/>
  <circle cx="196.0" cy="6.0" r="2.5" fill="#6366f1"/>
</svg>

### Lecture par clé primaire

_SELECT par id (PK lookup, cache-friendly)_

| Moteur | p50 | p75 | p95 | p99 | min | max |
|--------|-----|-----|-----|-----|-----|-----|
| **SQLite** _(sql.js (WebAssembly))_ | 0.01 ms | 0.01 ms | 0.01 ms | 0.03 ms | 0.01 ms | 0.03 ms |

**Distribution p99 (relative) :**

```
SQLite       ████████████████████████ 0.03 ms
```

**Tendance SQLite p50 ↗ régression :**

<svg xmlns="http://www.w3.org/2000/svg" width="200" height="40" viewBox="0 0 200 40">
  <polyline points="4.0,4.0 21.5,28.0 38.9,36.0 56.4,36.0 73.8,36.0 91.3,36.0 108.7,28.0 126.2,28.0 143.6,28.0 161.1,28.0 178.5,36.0 196.0,28.0" fill="none" stroke="#6366f1" stroke-width="1.5" stroke-linejoin="round"/>
  <circle cx="196.0" cy="28.0" r="2.5" fill="#6366f1"/>
</svg>

## Résumé

| Scénario | SQLite p50 | PostgreSQL p50 | Gagnant |
|----------|------------|----------------|---------|
| Lecture par user_id (index) | 0.14 ms | — | **SQLite** |
| Scan complet sans index | 24.48 ms | — | **SQLite** |
| Lecture par clé primaire | 0.01 ms | — | **SQLite** |

## Verdict

- **PK lookup** : SQLite répond en 0.01 ms p50. PostgreSQL non testé dans ce run.
- **Index lookup** : coût de la clause ORDER BY : +13× vs PK pur.
- **Full scan** : 24.48 ms p50 — soit 2448× plus lent qu'un PK lookup. L'index change tout.

---

_Généré par [benchmark-blog](https://github.com/angeawalabj/benchmark-blog) · [Code source du benchmark](https://github.com/angeawalabj/benchmark-blog/blob/main/benchmarks/db-latency.js) · [JSON brut](https://github.com/angeawalabj/benchmark-blog/blob/main/data/history.json)_
