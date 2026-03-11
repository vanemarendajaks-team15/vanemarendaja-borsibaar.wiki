### Business Requirements
1. One source of for tournaments, events, courts, matches, teams, players, and scores.
2. Public live score page updates quickly and reliably during matches.
3. Admin users can create/edit tournaments, assign courts, manage match flow, and update points/sets.
4. System supports multiple simultaneous matches and events.
5. Data model supports Saare Pickleball competition formats (groups, playoffs, categories).
6. Easy operation on desktop and mobile during real events.
7. Admin users can create trainings and manage training participants

### Functional Requirements
1. Authentication and Roles
2. Admin login/logout.
3. Role-based access (super_admin, event_admin, viewer).
4. Protected admin routes and API endpoints.
5. Tournament Management
6. CRUD for tournaments and event categories.
7. Start/end dates, location, status (draft, live, finished).
8. Court setup and court availability.
9. Match and Score Management
10. Create matches with teams/players and schedule.
11. Live scoring controls: server, points, sets, match state.
12. Undo/redo or correction support for scoring mistakes.
13. Match lifecycle (scheduled, in_progress, completed).
14. Public Live Score
15. Public page showing all active matches.
16. Single match detail view.
17. Auto-refresh or websocket updates.
18. Tournament branding support (name, logo, background).
19. Data Import/Integration
20. Import tournament/player/category data from collector JSON.
21. Prevent duplicate records by external IDs.
22. Validation and import error reporting.
23. Audit and Logs
24. Track who changed scores and when.
25. Store key admin actions for troubleshooting.

### Non-Functional Requirements
1. Performance: live score updates visible within 1-2 seconds.
2. Availability: stable during peak tournament traffic.
3. Security: CSRF protection, input validation, secure auth/session handling.
4. Maintainability: modular Laravel API + Vue components, clear API contracts.
5. Scalability: support additional tournaments without architecture changes.
6. Backup: regular DB backups and recovery process.

### Technical Requirements
1. Backend (Laravel)
2. REST API for admin and public data.
3. Models/migrations for tournament domain.
4. Service layer for scoring logic and state transitions.
5. Optional broadcasting (Laravel Echo/WebSockets) for realtime updates.
6. API tests for critical match/score endpoints.
7. Frontend (Vue)
8. Vue app with routing for public and admin sections.
9. State management for live match data.
10. Responsive UI for phones/tablets used at courts.
11. Clear score-entry UX optimized for fast manual input.
12. Data Layer
13. Single relational database (MySQL or PostgreSQL).
14. Normalized schema with unique constraints for external IDs.
15. Seed/test data for local development.
16. DevOps/Deployment
17. Environment-based configuration (dev, staging, prod).
18. CI pipeline for tests and build.
19. Reverse proxy + app server setup for Laravel and Vue assets.
20. Monitoring and error logging.

### Out of Scope (Phase 1)
1. Payment processing.
2. Full multilingual CMS.
3. Native mobile apps.
4. Advanced analytics dashboards.

### Acceptance Criteria (MVP)
1. Admin can create a tournament, courts, and matches.
2. Admin can update points/sets/server and finalize match result.
3. Public live page shows all in-progress matches and updates in near real time.
4. Import script can load tournament categories/participants without duplicates.
5. Role-based access works correctly.
6. Core API and scoring flows covered by automated tests.

### Suggested Work Breakdown (Epics)
1. Architecture and data model unification.
2. Laravel API for tournament/match/score domain.
3. Vue admin interface for operations.
4. Vue public livescore interface.
5. Import pipeline from collector JSON.
6. Realtime updates and production hardening.
7. QA, UAT, and go-live.

