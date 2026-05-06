# Commit Convention — HabitPulse

Nous suivons la spécification [Conventional Commits](https://www.conventionalcommits.org/).

## Format

```
type(scope): description courte

[corps optionnel]

[footer optionnel — ex: BREAKING CHANGE, Closes HP-42]
```

## Types

| Type | Usage |
|------|-------|
| `feat` | Nouvelle fonctionnalité |
| `fix` | Correction de bug |
| `chore` | Maintenance (deps, config, scripts) |
| `docs` | Documentation uniquement |
| `test` | Ajout ou modification de tests |
| `refactor` | Refactoring sans impact fonctionnel |
| `ci` | Modification des workflows CI/CD |
| `perf` | Amélioration de performance |

## Scopes

| Scope | Zone |
|-------|------|
| `auth` | Authentification |
| `habits` | Gestion des habitudes |
| `streaks` | Calcul des streaks |
| `dashboard` | Vue graphique |
| `api` | Backend général |
| `web` | Frontend Next.js |
| `mobile` | App Expo |
| `db` | Base de données / Prisma |
| `ci` | GitHub Actions |
| `infra` | Docker, Railway, Vercel |

## Exemples

```bash
feat(auth): add JWT refresh token endpoint
fix(streaks): correct calculation across timezone changes
chore(deps): upgrade prisma to v5.14
test(habits): add unit tests for habit creation service
ci: add lint and test jobs to PR workflow
docs(api): document authentication endpoints
```

## Lien Jira

Ajouter en footer pour lier le commit au ticket :
```
Closes HP-42
```
