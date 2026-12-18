# Week 3 Progress - C++ CRUD, Testing, and CI

## Completed

- Implemented the C++ command-line interface for adding, listing, updating,
  and deleting student records
- Connected the application to PostgreSQL using libpqxx
- Added input validation, parameterized SQL statements, and transaction
  handling
- Added unit tests and PostgreSQL integration tests
- Updated the GitHub Actions workflow to install PostgreSQL on the runner
  instead of pulling a PostgreSQL service image from Docker Hub
- Merged [PR #18](https://github.com/esmanurgurleyen/student_information_system/pull/18)
  into `main`
- Added presentation slides, a live-demo runbook, and presenter Q&A in
  [PR #27](https://github.com/esmanurgurleyen/student_information_system/pull/27)
- Fixed the Windows Git Bash startup path in
  [PR #28](https://github.com/esmanurgurleyen/student_information_system/pull/28)
- Restored the remote `develop` branch from the latest `main` commit

## Validation

- CMake build and unit tests passed
- PostgreSQL integration tests passed
- ShellCheck passed
- The post-merge Week 3 GitHub Actions run
  [completed successfully](https://github.com/esmanurgurleyen/student_information_system/actions/runs/49906666164)
- The presentation/docs PR checks
  [passed successfully](https://github.com/esmanurgurleyen/student_information_system/actions/runs/50301272741)
- The Git Bash startup fix passed its PR checks and was verified locally

## Release

- Docker Hub `v1.0` and `latest` application tags are published:
  https://hub.docker.com/r/esmanurgurleyen/sis-project-app
- GitHub release
  [v1.0.1](https://github.com/esmanurgurleyen/student_information_system/releases/tag/v1.0.1)
  contains the startup fix

## Presentation Materials

- [PowerPoint slides](https://github.com/esmanurgurleyen/student_information_system/blob/main/docs/WEEK3_PRESENTATION.pptx)
- [Demo runbook and presenter Q&A](https://github.com/esmanurgurleyen/student_information_system/blob/main/docs/WEEK3_PRESENTATION.md)

## Remaining Work

- Submit the project ZIP to Blackboard using the required student-number filename

See the [repository](https://github.com/esmanurgurleyen/student_information_system)
for the source code, installation guide, and user manual.
