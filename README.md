<div align="center">

# 🎲 Soc Ops

**Social Bingo for in-person mixers — powered by GitHub Copilot Agent Mode**

*Find people who match the prompts. Get 5 in a row. Break the ice.*

[![Java 21](https://img.shields.io/badge/Java-21-orange?logo=openjdk&logoColor=white)](https://adoptium.net/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4-brightgreen?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![GitHub Copilot](https://img.shields.io/badge/GitHub%20Copilot-Agent%20Mode-8957e5?logo=github&logoColor=white)](https://github.com/features/copilot)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

</div>

---

## ✨ What Is This?

**Soc Ops** is a hands-on workshop app that doubles as a fully playable **Social Bingo** game.  
You bring a room of people. Soc Ops hands everyone a unique bingo card filled with conversation prompts — *"Has lived in another country"*, *"Can name 3 jazz musicians"*, *"Codes at night"* — and the mixer begins.

But it's also a **learning lab**: you'll build on this app using **VS Code Agent Mode + GitHub Copilot** to explore the future of AI-assisted development.

---

## 🚀 Quick Start

> **Requirements:** Java 21 JDK · Apache Maven 3.9+ (or use the included wrapper)

```bash
# 1 — Clone and move into the app directory
git clone <this-repo> copilot-dev-days && cd copilot-dev-days/socops

# 2 — Run the app
./mvnw spring-boot:run

# 3 — Open in your browser
open http://localhost:8080
```

Other useful commands:

```bash
./mvnw clean package   # Build a JAR
./mvnw test            # Run the test suite
```

> ☁️ Pushes to `main` deploy automatically to **GitHub Pages**.

---

## 🗺️ Lab Guide

This repo ships with a four-part workshop. Work through it at your own pace or follow along with a facilitator.

| Part | Title | Skills You'll Practice |
|:----:|-------|----------------------|
| [**00**](workshop/00-overview.md) | Overview & Checklist | Orientation, prerequisites |
| [**01**](workshop/01-setup.md) | Setup & Context Engineering | `.github/copilot-instructions.md`, custom context |
| [**02**](workshop/02-design.md) | Design-First Frontend | UI iteration with Copilot, CSS design systems |
| [**03**](workshop/03-quiz-master.md) | Custom Quiz Master Agent | Writing custom Copilot agents |
| [**04**](workshop/04-multi-agent.md) | Multi-Agent Development | TDD agents, background agents, agent coordination |

📖 **[Open the full Lab Guide →](workshop/GUIDE.md)**

> All guides also live in [`workshop/`](workshop/) for comfortable offline reading.

---

## 🧠 What You'll Learn

| Concept | Description |
|---------|-------------|
| **Context Engineering** | Teach Copilot about your codebase with instructions files |
| **Agentic Primitives** | Background agents, cloud agents, and custom workflows |
| **Design-First Development** | Let AI iterate on UI while you steer the creative vision |
| **Test-Driven Development** | Ship features reliably with TDD-focused agents |

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Runtime | Java 21 |
| Framework | Spring Boot 3.4 + Thymeleaf |
| Build | Apache Maven 3.9 |
| Styling | Custom CSS utilities (see `src/main/resources/static/css/app.css`) |
| CI/CD | GitHub Actions → GitHub Pages |

---

## 🤝 Contributing

Contributions, bug reports, and workshop feedback are welcome!  
Please read [CONTRIBUTING.md](CONTRIBUTING.md) and follow our [Code of Conduct](CODE_OF_CONDUCT.md).

---

<div align="center">

Made with ☕ and 🤖 — happy hacking!

</div>
