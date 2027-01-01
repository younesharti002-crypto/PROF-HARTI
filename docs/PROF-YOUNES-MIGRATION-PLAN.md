# PROF YOUNES — Migration and execution plan

## Source baseline
- Master repository: younesharti002-crypto/PROF-HARTI
- Development branch: prof-younes/adaptation-v1
- Starting point: current main at ed1ee2a233553dfa54363e50765ecdadce6af825
- The starter ZIP contains specifications and a repository pointer, not the complete source tree.
- The PROF HARTI main branch and production deployment must remain unchanged.

## Confirmed product scope
- Brand: PROF YOUNES.
- Grades: 1AC, 2AC and 3AC.
- Subjects: all school subjects, to be configured against the approved Moroccan curriculum.
- Learning paths: ordinary schools and Écoles Pionnières.
- Languages: Arabic (RTL) and French (LTR).
- Official social references were supplied by the project owner.
- Do not invent prices, biography, qualifications, testimonials or student results.

## Phase 1 — identity and public experience
- [x] Create an isolated development branch from current main.
- [x] Add a dedicated teacher identity and social configuration.
- [x] Replace public Arabic/French copy with PROF YOUNES positioning.
- [x] Present the two learning paths separately on the public landing page.
- [x] Update PWA manifest and package name.
- [x] Use a temporary brand placeholder until approved PROF YOUNES artwork is available.
- [ ] Run CI, typecheck, lint and production build.

## Phase 2 — academic model
The current schema has academic years, levels, streams, groups and subjects. It does not have a distinct curriculum-path entity.

Required design:
- Add a curriculum-path entity with stable keys ORDINARY and PIONEER.
- Associate a student profile with exactly one path.
- Associate courses and educational content with a path or an explicitly shared scope.
- Preserve stream for genuine streams/branches; do not overload it with school-system labels.
- Update academic administration, student profile creation, course authoring, student access queries, live/replay visibility and assessment scope.
- Add a migration and tests for cross-path isolation.

## Phase 3 — academic catalog and content
- Confirm official subjects for 1AC, 2AC and 3AC separately for both paths.
- Add subject/grade/path relationships where a subject is not offered in every scope.
- Import only reviewed course structures and resources.
- Do not populate unverified textbook chapters or lesson content.

## Phase 4 — identity and accounts
- Configure a separate PROF YOUNES admin and teacher account using deployment environment variables.
- Do not reuse PROF HARTI passwords, sessions, phone numbers or database.
- Confirm the student enrollment and subscription model before production.

## Phase 5 — release
- Provision a separate PostgreSQL database and separate Vercel project/domain.
- Verify environment variables and secrets are independent.
- Run auth, subscription, academic, content-access, assessment, typecheck, lint and build checks.
- Check Arabic RTL, French LTR, mobile breakpoints and all external social links.
- Confirm no PROF HARTI identifiers remain on PROF YOUNES public surfaces.


## Current implementation notes

- The public site and primary student/admin/teacher surfaces now use PROF YOUNES naming.
- Student-generated codes use the YOUNES prefix.
- Student credential messages use the active deployment origin instead of the PROF HARTI domain.
- The inherited portrait extraction prebuild hook has been removed; no PROF HARTI portrait is reused.
- The curriculum-path schema and end-to-end academic isolation are not implemented yet; they remain a release blocker.
