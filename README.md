# Plateforme de Business Intelligence SEO

Plateforme web qui remplace une analyse SEO manuelle sur tableur : elle **collecte automatiquement** les données de Google Search Console et d'une API SERP, **calcule des KPIs décisionnels**, **qualifie les mots-clés avec un LLM (Gemini)** et restitue le tout dans des **dashboards React**.

Projet de fin d'études de Licence (PFE), réalisé chez **WAOO Digital** (agence de marketing digital), de février à juin 2026, en équipe de 3, en **Scrum** (4 sprints, sprint reviews avec le Product Owner).

> Le code source appartient à l'entreprise et reste privé. Ce dépôt présente le projet ; je peux en faire une démonstration en entretien.

## Le besoin

L'expert SEO de l'agence suivait les positions et les opportunités de ses clients à la main dans un tableur. Après l'analyse de l'existant et le recueil des besoins (méthode NAOMIE), le cahier des charges a fixé l'objectif : **une plateforme BI qui unifie 2 sources de données** et **priorise automatiquement les actions SEO**.

## Architecture

```mermaid
flowchart LR
GSC[Google Search Console API] --> N1[Workflow n8n<br>ingestion GSC]
SERP[SERP API] --> N2[Workflow n8n<br>suivi des positions]
N1 --> API[API REST<br>Express / TypeScript]
N2 --> API
API --> DB[(PostgreSQL<br>Neon)]
API --> K[Moteur de KPIs]
K --> DB
API --> LLM[LLM Gemini<br>réponses JSON]
LLM --> DB
DB --> UI[Dashboards React]
```

## Ce que j'ai construit

**Pipelines de données (ETL avec n8n).** 2 workflows n8n automatisés : ingestion quotidienne de Google Search Console, et enrichissement / suivi des positions via l'API SERP. Nettoyage et normalisation, puis chargement **sans doublons (upsert)** dans PostgreSQL.

**Modèle de données.** Modélisation UML, 9 tables PostgreSQL (projets, mots-clés, données GSC et SERP quotidiennes, scores, enrichissement NLP, clusters…), indexées par projet et par date.

**Moteur de KPIs décisionnels**, recalculés à chaque collecte :

| KPI | Ce qu'il mesure |
|---|---|
| CTR Gap | Écart entre le CTR attendu pour la position (benchmark par position) et le CTR réel |
| Opportunity Score | Potentiel de gain (0 à 1) : position améliorable (4 à 50), marge de CTR, volume (échelle log), concurrence |
| Competition Score | Difficulté estimée depuis la position, enrichie par la SERP (People Also Ask, AI Overview) |
| Performance Drift | Variation de position par rapport à la collecte précédente |
| Long Tail Indicator | Requête longue traîne (bonus d'opportunité) |
| Quick Win | Mots-clés proches du top 3 avec un fort potentiel |
| Priority Level | Priorité d'action (haute, moyenne, basse) |

**IA générative (Gemini).** Qualification sémantique des mots-clés (intention de recherche, marque ou non, priorité, libellé « Quick Win », « High Potential »…, action SEO conseillée), clustering sémantique des mots-clés, et plan d'action de 5 actions prioritaires généré à partir des KPIs. Prompts structurés avec **sortie JSON imposée**, enregistrée en base pour le dashboard.

**API REST et front.** Environ 25 routes Express / TypeScript (authentification JWT, projets, ingestion, calcul des KPIs, opportunités, qualification NLP, clusters, plan d'action, calendrier éditorial, déclenchement des workflows n8n), documentées et testées avec **Swagger**. Front **React** : tableau de bord, opportunités, suivi des mots-clés, projets, calendrier.

## Stack

`n8n` · `PostgreSQL (Neon)` · `SQL` · `Node.js` · `Express` · `TypeScript` · `React` · `Recharts` · `Google Gemini API` · `Google Search Console API` · `SERP API` · `JWT` · `Swagger` · `Git`

## Auteure

**Hela Agrebi**, élève ingénieure en Génie Informatique à CY Tech, à la recherche d'une alternance Data & IA à partir de septembre 2027.
LinkedIn : [hela-agrebi](https://www.linkedin.com/in/hela-agrebi-934a85334)
