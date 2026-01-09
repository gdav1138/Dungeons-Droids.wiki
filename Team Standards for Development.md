_Owner: D&D Team | Last updated: 2026-01-09 | Status: Draft_

# Team Standards for Development

Below is a snapshot of how the team is working through the project. Inside you will find details about how code is written, how changes are reviewed and features tested as well as how updates will be shipped. These standards are flexible and may evolve over the course of the project and will be noted here if that occurs.

## Team Communication Standards (461 policy summary)
- Primary channel:
  - Microsoft Teams
- Response expectations:
  - Team members are expected to check in at the beginning of each week to plan. Any blockers that occur should be communicated early. Reasonable expectations for responses to team queries are also expected. 
- Meeting cadence:
  - Meetings are held as needed along with the weekly check-ins. Weekly check-ins can include:
    - Reporting progress on feature/work
    - Setting goals for the week or upcoming sprints
    - Bringing up concerns or potential blockers
- Decision capture:
  - Should there be any disagreement on specific aspects of the project, traditional voting is employed by all members and majority consensus will drive the decision. This will be completed in teams should such an occurrence arise. 

## Coding Standards
- Languages & style guides:
  - Frontend: JavaScript
  - Backend:
    - Python w/ Flask
    - MongoDB w/ PyMongo
- Formatting:
  - Consistent naming conventions
  - Class utilization
  - Reasonably named functions/variables
- Linting:
  - Linting tool assistance via PyCharm 
- Commenting & documentation:
  - Code authors will document functions and any abstract logic
  - README and wiki updated as needed

## Testing Plan & How to Run Tests
### What we test
- Unit tests: TBD
- Integration tests:
  - Request handling tested locally
  - Database saving and loading tested locally and cross-checked via database cluster 
- Manual checks / smoke tests:
  - Starting up the program and playing a session to validate functionality
  - Confirm implemented commands function properly during session (move north, restart, etc.)
  - Confirm consistent character load upon reentering game after an exit. 

### Test data
- Seed data strategy:
  - AI generation driven via a seed to ensure each playthrough falls within that "theme"
- Fixtures strategy: TBD
- Sensitive data policy: 
  - Environment variables stored within .env file for API keys

### How to run tests
```bash
# unit
TBD

# integration
Manually execute program to test new integrations during development

# full suite
TBD (Will likely include a full playthrough test along with potential unit tests)
```

## Branching & Release
- Branch model:
  - GitFlow
- Branch naming: 
  - Main for primary branch
  - Feature branches as needed
- Versioning/tagging:
  - TBD
- Release checklist:
  - [ ] Build
  - [ ] Lint/format
  - [ ] Test suite
  - [ ] Demo script updated
  - [ ] Release notes updated

## Coding Review
- PR required: Yes
- Required approvals: Yes
- Review checklist: correctness, tests, security, maintainability
- When pair-programming is used: As needed for any potential blockers

## CI/CD
- Pipeline triggers: New Feature Implementation
- Stages: build → run → manually test → deploy
- Environments: 
  - Local development environments (PyCharm)
  - Local testing environment (Executed via terminal, login using local IP and play)
- Ownership: D&D Team

