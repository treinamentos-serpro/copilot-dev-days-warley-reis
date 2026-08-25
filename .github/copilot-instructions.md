# Copilot Instructions for Soc Ops

## Mandatory development checklist
- Run the relevant build/test commands before claiming work is complete.
- Prefer targeted verification: `cd socops && ./mvnw test`
- For release-ready changes, also run: `cd socops && ./mvnw clean package`
- Keep changes small and focused; do not add unrelated refactors.

## Project overview
- This repository contains a Spring Boot app in `socops/` for a social bingo game.
- Main application entry point: `socops/src/main/java/com/socops/SocOpsApplication.java`
- Game board logic lives in `socops/src/main/java/com/socops/service/BoardAssembler.java`
- UI templates live in `socops/src/main/resources/templates/`
- Styling utilities are defined in `socops/src/main/resources/static/css/app.css`

## Working conventions
- Favor small, pure Java methods and deterministic logic.
- Reuse existing model classes and naming patterns rather than introducing new frameworks.
- For frontend work, prefer the existing CSS utility convention from the project instructions.
- Keep tests meaningful and verify real behavior, not mocks.

## Typical commands
```bash
cd socops
./mvnw test
./mvnw clean package
./mvnw spring-boot:run
```

## Notes
- The app is intended to run locally on port 8080 for development.
- The center tile is a free cell and should remain selected.
- Game streak detection should consider rows, columns, and diagonals.
