# AGENTS.md

## Project
PHP CLI toolkit (`joepdooper/ivy-cultivate`) for developing/maintaining Ivy. Bash entrypoint `bin/cultivate` orchestrates Docker/Podman containers.

## Commands (`./bin/cultivate`)
- `run` — start dev stack (containers + Composer + Vite)
- `build <template|plugin>:<name>` — build assets
- `package` — zip distributable package
- `stop` / `restart` — manage containers

## Requirements
- Docker or Podman
- `.env` with `APP_ENV=development`
- Free ports: 8080, 3306, 5173, 8025, 1025
