---
title: "SQLite vs PostgreSQL — Benchmark de latence #14"
description: "p50/p95/p99 de lecture sur 100,000 lignes, 50 runs, environnement GitHub Actions 1000002037"
date: "2026-12-15T01:02:49.101Z"
slug: "db-latency-014"
benchmark: "db-latency"
run_number: 14
duration_ms: 3296
engines: ["sqlite"]
tags: ["benchmark", "database", "sqlite", "postgresql", "performance"]
generated: true
---

# SQLite vs PostgreSQL — Benchmark de latence \#14

> Article généré automatiquement · Run du 15 décembre 2026 · Durée : 3.3s · Node.js v22.23.5

## Contexte

Benchmark de latence de lecture sur une table de **100,000 lignes** avec **1,000 user_id distincts**. Chaque mesure est la médiane de **50 runs consécutifs** après 5 runs d'échauffement ignorés.

| Paramètre | Valeur |
|-----------|--------|
| Lignes dans la table | 100,000 |
| user_id distincts | 1,000 |
| Runs mesurés | 50 |
| Warmup ignoré | 5 runs |
| LIMIT (SELECT) | 100 |
| Environnement | GitHub Actions 1000002037 · linux/x64 |

## Résultats

### Lecture par user_id (index)

_SELECT avec filtre sur colonne indexée, ORDER BY, LIMIT 100_

| Moteur | p50 | p75 | p95 | p99 | min | max |
|--------|-----|-----|-----|-----|-----|-----|
| **SQLite** _(sql.js (WebAssembly))_ | 0.19 ms | 0.2 ms | 0.22 ms | 0.28 ms | 0.15 ms | 0.28 ms |

**Distribution p99 (relative) :**

```
SQLite       ████████████████████████ 0.28 ms
```

**Tendance SQLite p50 ↘ amélioration :**

<svg xmlns="http://www.w3.org/2000/svg" width="200" height="40" viewBox="0 0 200 40">
  <polyline points="4.0,36.0 20.0,9.8 36.0,15.6 52.0,30.2 68.0,30.2 84.0,18.5 100.0,6.9 116.0,6.9 132.0,6.9 148.0,4.0 164.0,24.4 180.0,4.0 196.0,21.5" fill="none" stroke="#6366f1" stroke-width="1.5" stroke-linejoin="round"/>
  <circle cx="196.0" cy="21.5" r="2.5" fill="#6366f1"/>
</svg>

### Scan complet sans index

_SELECT sans WHERE sur colonne non indexée (worst-case)_

| Moteur | p50 | p75 | p95 | p99 | min | max |
|--------|-----|-----|-----|-----|-----|-----|
| **SQLite** _(sql.js (WebAssembly))_ | 41.92 ms | 42.54 ms | 44.09 ms | 53.01 ms | 41.44 ms | 53.01 ms |

**Distribution p99 (relative) :**

```
SQLite       ████████████████████████ 53.01 ms
```

**Tendance SQLite p50 ↘ amélioration :**

<svg xmlns="http://www.w3.org/2000/svg" width="200" height="40" viewBox="0 0 200 40">
  <polyline points="4.0,36.0 20.0,7.0 36.0,11.9 52.0,19.6 68.0,19.9 84.0,12.0 100.0,6.2 116.0,8.4 132.0,6.2 148.0,4.0 164.0,19.3 180.0,6.0 196.0,18.8" fill="none" stroke="#6366f1" stroke-width="1.5" stroke-linejoin="round"/>
  <circle cx="196.0" cy="18.8" r="2.5" fill="#6366f1"/>
</svg>

### Lecture par clé primaire

_SELECT par id (PK lookup, cache-friendly)_

| Moteur | p50 | p75 | p95 | p99 | min | max |
|--------|-----|-----|-----|-----|-----|-----|
| **SQLite** _(sql.js (WebAssembly))_ | 0.02 ms | 0.02 ms | 0.02 ms | 0.03 ms | 0.02 ms | 0.03 ms |

**Distribution p99 (relative) :**

```
SQLite       ████████████████████████ 0.03 ms
```

**Tendance SQLite p50 ↘ amélioration :**

<svg xmlns="http://www.w3.org/2000/svg" width="200" height="40" viewBox="0 0 200 40">
  <polyline points="4.0,4.0 20.0,28.0 36.0,36.0 52.0,36.0 68.0,36.0 84.0,36.0 100.0,28.0 116.0,28.0 132.0,28.0 148.0,28.0 164.0,36.0 180.0,28.0 196.0,36.0" fill="none" stroke="#6366f1" stroke-width="1.5" stroke-linejoin="round"/>
  <circle cx="196.0" cy="36.0" r="2.5" fill="#6366f1"/>
</svg>

## Résumé

| Scénario | SQLite p50 | PostgreSQL p50 | Gagnant |
|----------|------------|----------------|---------|
| Lecture par user_id (index) | 0.19 ms | — | **SQLite** |
| Scan complet sans index | 41.92 ms | — | **SQLite** |
| Lecture par clé primaire | 0.02 ms | — | **SQLite** |

## Verdict

- **PK lookup** : SQLite répond en 0.02 ms p50. PostgreSQL non testé dans ce run.
- **Index lookup** : coût de la clause ORDER BY : +9× vs PK pur.
- **Full scan** : 41.92 ms p50 — soit 2096× plus lent qu'un PK lookup. L'index change tout.

---

_Généré par [benchmark-blog](https://github.com/angeawalabj/benchmark-blog) · [Code source du benchmark](https://github.com/angeawalabj/benchmark-blog/blob/main/benchmarks/db-latency.js) · [JSON brut](https://github.com/angeawalabj/benchmark-blog/blob/main/data/history.json)_
