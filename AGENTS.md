# AGENTS.md

## Mandatory development checklist
- Run the relevant verification commands before claiming completion.
- Required quick check: `cd socops && ./mvnw test`
- Required release check: `cd socops && ./mvnw clean package`
- Required lint/style pass if the repo adds linting rules or imports are touched.
- Local app run: `cd socops && ./mvnw spring-boot:run`

## Project overview
- Spring Boot app for a social bingo game in [socops](socops).
- Main entry point: [socops/src/main/java/com/socops/SocOpsApplication.java](socops/src/main/java/com/socops/SocOpsApplication.java)
- Core board logic: [socops/src/main/java/com/socops/service/BoardAssembler.java](socops/src/main/java/com/socops/service/BoardAssembler.java)
- Prompt data: [socops/src/main/java/com/socops/data/IcebreakerPrompts.java](socops/src/main/java/com/socops/data/IcebreakerPrompts.java)
- View layer: [socops/src/main/resources/templates/game.html](socops/src/main/resources/templates/game.html)
- Styling utilities: [socops/src/main/resources/static/css/app.css](socops/src/main/resources/static/css/app.css)
- Reference docs: [README.md](README.md), [workshop/GUIDE.md](workshop/GUIDE.md)

## Working conventions
- Keep changes small and focused; avoid unrelated refactors.
- Prefer deterministic Java logic and reuse existing model classes.
- Preserve the free center tile; it stays selected and is never toggled off.
- Winning streak checks must consider rows, columns, and both diagonals.
- Prefer real behavior tests over mocks.

## Agent tips
- The app runs locally on port 8080 during development.
- Most game logic is in [socops/src/main/java/com/socops/service/BoardAssembler.java](socops/src/main/java/com/socops/service/BoardAssembler.java), with tests in [socops/src/test/java/com/socops/service/BoardAssemblerTests.java](socops/src/test/java/com/socops/service/BoardAssemblerTests.java).
- For frontend changes, follow the CSS utility conventions in [.github/instructions/css-utilities.instructions.md](.github/instructions/css-utilities.instructions.md).
