# PROF YOUNES Academy

**PROF YOUNES Academy** is a bilingual Arabic/French educational platform for Moroccan middle-school students in **1AC, 2AC and 3AC**.

This repository branch is a separate adaptation of the PROF HARTI platform core. The PROF HARTI `main` branch remains untouched.

## Target learning paths

- Enseignement ordinaire / المدرسة العادية
- Écoles Pionnières / مدارس الريادة

The platform must keep these paths separate in student profiles, course publishing and content access. The existing `stream` field remains reserved for genuine streams/branches and must not be reused as a curriculum path.

## Current adaptation

- Arabic/French public copy and identity updated to PROF YOUNES.
- Public landing page now presents both learning paths and 1AC–3AC.
- Official social links are maintained in `src/config/teacher.ts`.
- A temporary PROF YOUNES icon/wordmark is provided; the approved teacher portrait should replace the placeholder when supplied.
- Student authentication, roles, subscriptions, content workflow, lives, assessments and progress are inherited from the tested platform core but must be validated with a separate database before deployment.

## Technical stack

- Next.js 16 / React 19 / TypeScript
- Tailwind CSS
- PostgreSQL / Drizzle ORM
- Node.js 24
- Vercel-compatible deployment

## Critical separation rules

1. Do not change the original PROF HARTI production branch or deployment.
2. Deploy PROF YOUNES with its own repository, environment variables, database, authentication secret, storage and domain.
3. Add a distinct curriculum-path model with stable keys `ORDINARY` and `PIONEER`.
4. Associate students, courses, lives/replays and assessments with the appropriate academic scope.
5. Enforce path and subscription checks server-side; frontend hiding is not authorization.
6. Preserve authentication, subscription entitlement, content publishing and server-side grading protections.
7. Do not seed invented course content, student records, prices, credentials or teacher qualifications.
8. Do not deploy until the separate database and all environment variables have been verified.

## Quality gates

```bash
npm ci
npm run test:qa
npm run typecheck
npm run lint
npm run build
```

See `docs/PROF-YOUNES-MIGRATION-PLAN.md` for the staged implementation plan.
