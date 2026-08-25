# Gitea Task 1

## Objective

The objective of this task was to understand the Gitea project, set up the required environment, build Gitea from source, and run it locally without Docker.

## Gitea Project

Official repository:
https://github.com/go-gitea/gitea

## Environment

- Windows
- Git Bash / MSYS2
- Go
- Node.js
- npm
- Make
- Git
- SQLite

## Steps Completed

1. Cloned the Gitea repository.
2. Reviewed the project documentation and structure.
3. Downloaded Go dependencies using `go mod download`.
4. Built Gitea from source.
5. Started Gitea using `./gitea web`.
6. Verified Gitea at `http://localhost:3000`.
7. Created a test repository in the local Gitea instance.
8. Created and committed a README file.

## Project Structure

- `cmd/` - application commands and entry points
- `models/` - data and database models
- `modules/` - core application functionality
- `routers/` - routes and request handling
- `services/` - application services
- `web_src/` - frontend source
- `templates/` - web templates
- `docs/` - documentation
- `go.mod` - Go dependencies
- `Makefile` - build commands

## Commands Used

```bash
git clone https://github.com/go-gitea/gitea.git
cd gitea
go mod download
TAGS="bindata sqlite sqlite_unlock_notify" make build
./gitea web

## Final Verification

Gitea was successfully built from source and run locally without Docker.

The application was verified at:

http://localhost:3000
