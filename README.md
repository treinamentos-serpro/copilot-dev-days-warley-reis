🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

# Soc Ops

**A fast, social bingo game for in-person mixers and team events.**

Break the ice with a live board of prompts, find people who match each square, and race to 5 in a row.

[Get Started](#quick-start) | [Workshop Guide](workshop/GUIDE.md) | [Docs Site](docs/index.html)

---

## Why Soc Ops

- Turn awkward intros into fun conversations
- Run lightweight social games with no complex setup
- Use a practical Spring Boot project for learning and workshops

## What You Can Do

- Generate and play a social bingo board in the browser
- Track progress toward winning streaks (rows, columns, diagonals)
- Keep the center tile as a free, always-selected cell
- Extend prompts and gameplay as a coding exercise

## Quick Start

### Prerequisites

- [Java 21 JDK](https://adoptium.net/) or higher
- [Apache Maven 3.9+](https://maven.apache.org/) (or use the included Maven Wrapper)

### Run Locally

```bash
cd socops
./mvnw spring-boot:run
```

Open http://localhost:8080

### Test

```bash
cd socops
./mvnw test
```

### Build

```bash
cd socops
./mvnw clean package
```

## Workshop Path

Follow the step-by-step lab content:

| Part | Title |
|------|-------|
| [**00**](workshop/00-overview.md) | Overview & Checklist |
| [**01**](workshop/01-setup.md) | Setup & Context Engineering |
| [**02**](workshop/02-design.md) | Design-First Frontend |
| [**03**](workshop/03-quiz-master.md) | Custom Quiz Master |
| [**04**](workshop/04-multi-agent.md) | Multi-Agent Development |
| [**05**](workshop/05-complete.md) | Complete & Wrap-Up |

Lab guides are also available in the [workshop/](workshop/) folder for offline reading.

## Project Structure

- [socops/](socops/) - Spring Boot app source
- [docs/](docs/) - static workshop/documentation site
- [workshop/](workshop/) - markdown guides and exercises

## International Versions

- [README.pt_BR.md](README.pt_BR.md)
- [README.es.md](README.es.md)

---

Deploys automatically to GitHub Pages on push to `main`.
