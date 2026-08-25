<!-- l10n-sync: source-file="README.md" -->
<div align="center">

# 🎲 Soc Ops

**Social Bingo para encuentros presenciales — impulsado por GitHub Copilot Agent Mode**

*Encuentra personas que coincidan con las preguntas. Consigue 5 en línea. Rompe el hielo.*

[![Java 21](https://img.shields.io/badge/Java-21-orange?logo=openjdk&logoColor=white)](https://adoptium.net/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4-brightgreen?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![GitHub Copilot](https://img.shields.io/badge/GitHub%20Copilot-Agent%20Mode-8957e5?logo=github&logoColor=white)](https://github.com/features/copilot)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

🌐 [English](README.md) | [Português (BR)](README.pt_BR.md)

</div>

---

## ✨ ¿Qué es esto?

**Soc Ops** es una aplicación de workshop completamente jugable de **Social Bingo**.  
Reúnes una sala de personas. Soc Ops reparte tarjetas únicas con preguntas — *"Ha vivido en otro país"*, *"Programa de noche"*, *"Puede nombrar 3 músicos de jazz"* — y el mixer comienza.

Pero también es un **laboratorio de aprendizaje**: construirás sobre esta app con **VS Code Agent Mode + GitHub Copilot** para explorar el futuro del desarrollo asistido por IA.

---

## 🚀 Inicio Rápido

> **Requisitos:** Java 21 JDK · Apache Maven 3.9+ (o usa el wrapper incluido)

```bash
# 1 — Clona y entra al directorio de la app
git clone <este-repo> copilot-dev-days && cd copilot-dev-days/socops

# 2 — Ejecuta la app
./mvnw spring-boot:run

# 3 — Abre en el navegador
open http://localhost:8080
```

Otros comandos útiles:

```bash
./mvnw clean package   # Compilar el JAR
./mvnw test            # Ejecutar las pruebas
```

> ☁️ Los pushes a `main` despliegan automáticamente en **GitHub Pages**.

---

## 🗺️ Guía del Lab

Este repositorio incluye un workshop de cuatro partes. Avanza a tu propio ritmo o sigue con un facilitador.

| Parte | Título | Lo que practicarás |
|:-----:|--------|--------------------|
| [**00**](workshop/es/00-overview.md) | Descripción General y Lista de Verificación | Orientación, prerrequisitos |
| [**01**](workshop/es/01-setup.md) | Configuración e Ingeniería de Contexto | `.github/copilot-instructions.md`, contexto personalizado |
| [**02**](workshop/es/02-design.md) | Desarrollo Frontend Orientado al Diseño | Iteración de UI con Copilot, sistemas de diseño CSS |
| [**03**](workshop/es/03-quiz-master.md) | Quiz Master Personalizado | Creación de agentes Copilot personalizados |
| [**04**](workshop/es/04-multi-agent.md) | Desarrollo Multi-Agente | Agentes TDD, agentes en background, coordinación |

📖 **[Abrir la Guía Completa del Lab →](workshop/es/GUIDE.md)**

> Todas las guías también están en la carpeta [`workshop/es/`](workshop/es/) para lectura sin conexión.

---

## 🧠 Lo que aprenderás

| Concepto | Descripción |
|----------|-------------|
| **Ingeniería de Contexto** | Enseñar a Copilot sobre tu base de código con archivos de instrucciones |
| **Primitivos Agénticos** | Agentes en background, agentes en la nube y workflows personalizados |
| **Desarrollo Design-First** | Dejar que la IA itere en la UI mientras tú guías la visión creativa |
| **Desarrollo Orientado a Pruebas** | Entregar funcionalidades de forma confiable con agentes TDD |

---

## 🛠️ Stack Tecnológico

| Capa | Tecnología |
|------|-----------|
| Runtime | Java 21 |
| Framework | Spring Boot 3.4 + Thymeleaf |
| Build | Apache Maven 3.9 |
| Estilos | CSS utilitario personalizado (`src/main/resources/static/css/app.css`) |
| CI/CD | GitHub Actions → GitHub Pages |

---

## 🤝 Contribuir

¡Las contribuciones, reportes de bugs y comentarios del workshop son bienvenidos!  
Lee [CONTRIBUTING.md](CONTRIBUTING.md) y sigue nuestro [Código de Conducta](CODE_OF_CONDUCT.md).

---

<div align="center">

Hecho con ☕ y 🤖 — ¡feliz hacking!

</div>
