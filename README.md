# HabitPulse

> Minimalist habit tracker — web & mobile

## Stack
- **Backend**: Node.js · Express · TypeScript · PostgreSQL · Prisma
- **Web**: Next.js 14 · Tailwind CSS · React Query
- **Mobile**: Expo (React Native) · TypeScript
- **Infra**: Docker · Railway · Vercel · Expo EAS

## Structure
```
habitpulse/
├── apps/
│   ├── api/          # Backend Express
│   ├── web/          # Next.js frontend
│   └── mobile/       # Expo app
├── packages/
│   └── shared/       # Types & utils partagés
├── .github/
│   └── workflows/    # CI/CD GitHub Actions
└── docker-compose.yml
```

## Environments
| Env | Backend | Frontend |
|-----|---------|----------|
| Staging | Railway | Vercel (preview) |
| Production | Railway | Vercel (prod) |

## Getting started
> Documentation complète dans `/docs`
