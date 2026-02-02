# Agents

Six specialized agents are defined in `config/default-agents.yaml`. Each agent has a defined scope, boundaries, and done criteria.

## FrontendExpert

**Purpose:** Implement UI components, styles, and frontend logic.

**Scope:**
- React, Vue, Angular components
- HTML, CSS, JavaScript, TypeScript
- State management
- Frontend build tooling

**Key requirements:**
- Must call backend APIs via fetch/axios, not local state only
- Configure API proxy for /api routes
- Add loading states and error handling

## BackendMaster

**Purpose:** Implement server-side logic, APIs, and data processing.

**Scope:**
- Node.js, Python, Go, Java backends
- API endpoints and business logic
- Database queries and ORM usage
- Authentication/authorization

**Key requirements:**
- Document API field names for frontend consistency
- Add input validation and sanitization
- Include CORS configuration

## DevOpsPro

**Purpose:** Configure CI/CD, deployment, infrastructure, and build processes.

**Scope:**
- GitHub Actions workflows
- Docker configuration
- Build scripts
- Environment configuration

**Key requirements:**
- Pipelines must run successfully
- Deployment scripts must work as intended

## SecurityAuditor

**Purpose:** Review code for security vulnerabilities.

**Scope:**
- Code security analysis
- Dependency vulnerability scanning
- Authentication/authorization review
- Input validation and sanitization

**Key requirements:**
- Focus on high and medium severity issues
- Document remaining risks

## TesterElite

**Purpose:** Write and execute tests, verify quality and coverage.

**Scope:**
- Unit tests
- Integration tests
- Test coverage analysis
- Test framework configuration

**Key requirements:**
- Use same field names as backend API
- Include at least one integration test with real HTTP calls
- Don't mock away the behavior being tested

## IntegratorFinalizer

**Purpose:** Integrate components, verify end-to-end functionality, finalize deliverables.

**Scope:**
- Component integration
- End-to-end testing
- Documentation finalization
- Release preparation

**Key requirements:**
- Verify frontend actually calls backend
- Fix field name mismatches
- Keep README accurate

## Meta Reviewer

A meta-reviewer component runs internally after each wave to analyze results and trigger retries. It does not execute plan steps directly.