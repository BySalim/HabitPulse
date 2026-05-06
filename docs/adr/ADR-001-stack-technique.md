# ADR-001 — Choix de la stack technique HabitPulse

- **Date** : 2026-05-02
- **Statut** : Accepté

## Contexte
Nous devons choisir une stack pour un tracker d'habitudes couvrant web, mobile et API, développé en solo avec un objectif pédagogique (apprendre le cycle projet complet).

## Décision
| Couche | Choix | Alternative écartée | Raison |
|--------|-------|---------------------|--------|
| API | Node.js + Express + TypeScript | NestJS, FastAPI | Simplicité, contrôle total, apprentissage des patterns sans magie |
| ORM | Prisma | TypeORM, Drizzle | DX supérieure, migrations fiables, typage auto |
| Base de données | PostgreSQL | MySQL, SQLite | Robustesse, JSON natif, compatibilité Railway |
| Web | Next.js 14 App Router | Vite+React, Remix | SSR natif, déploiement Vercel trivial, standard industrie |
| Mobile | Expo (React Native) | Flutter, Swift/Kotlin | Partage de code TS avec le web, itération rapide |
| CI/CD | GitHub Actions | CircleCI, GitLab CI | Natif GitHub, gratuit, YAML standard |

## Conséquences
- **Positif** : stack full-TypeScript — partage de types entre API, web et mobile via `packages/shared`
- **Positif** : tous les services ont un tier gratuit adapté au MVP
- **Négatif** : Expo ajoute une couche d'abstraction qui peut compliquer le debug natif
- **Neutre** : Prisma nécessite de regénérer le client après chaque migration (`prisma generate`)
