<!-- l10n-sync: source-file="README.md" -->
<div align="center">

# 🎲 Soc Ops

**Social Bingo para encontros presenciais — com GitHub Copilot Agent Mode**

*Encontre pessoas que correspondam às perguntas. Faça 5 em linha. Quebre o gelo.*

[![Java 21](https://img.shields.io/badge/Java-21-orange?logo=openjdk&logoColor=white)](https://adoptium.net/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4-brightgreen?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![GitHub Copilot](https://img.shields.io/badge/GitHub%20Copilot-Agent%20Mode-8957e5?logo=github&logoColor=white)](https://github.com/features/copilot)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

🌐 [English](README.md) | [Español](README.es.md)

</div>

---

## ✨ O que é isso?

**Soc Ops** é um aplicativo de workshop totalmente jogável de **Social Bingo**.  
Você traz uma sala cheia de pessoas. O Soc Ops distribui cartelas únicas com perguntas — *"Já morou em outro país"*, *"Coda de madrugada"*, *"Consegue nomear 3 músicos de jazz"* — e o mixer começa.

Mas é também um **laboratório de aprendizado**: você vai evoluir este app com **VS Code Agent Mode + GitHub Copilot** para explorar o futuro do desenvolvimento assistido por IA.

---

## 🚀 Início Rápido

> **Requisitos:** Java 21 JDK · Apache Maven 3.9+ (ou use o wrapper incluído)

```bash
# 1 — Clone e entre no diretório do app
git clone <este-repo> copilot-dev-days && cd copilot-dev-days/socops

# 2 — Execute o app
./mvnw spring-boot:run

# 3 — Abra no navegador
open http://localhost:8080
```

Outros comandos úteis:

```bash
./mvnw clean package   # Gerar o JAR
./mvnw test            # Rodar os testes
```

> ☁️ Pushes para `main` fazem deploy automático no **GitHub Pages**.

---

## 🗺️ Guia do Lab

Este repositório inclui um workshop de quatro partes. Avance no seu próprio ritmo ou siga com um facilitador.

| Parte | Título | O que você vai praticar |
|:-----:|--------|------------------------|
| [**00**](workshop/pt_BR/00-overview.md) | Visão Geral & Lista Rápida | Orientação, pré-requisitos |
| [**01**](workshop/pt_BR/01-setup.md) | Configuração & Engenharia de Contexto | `.github/copilot-instructions.md`, contexto personalizado |
| [**02**](workshop/pt_BR/02-design.md) | Frontend Design-First | Iteração de UI com Copilot, sistemas de design CSS |
| [**03**](workshop/pt_BR/03-quiz-master.md) | Quiz Master Personalizado | Criação de agentes Copilot customizados |
| [**04**](workshop/pt_BR/04-multi-agent.md) | Desenvolvimento Multi-Agente | Agentes TDD, agentes em background, coordenação |

📖 **[Abrir o Guia Completo do Lab →](workshop/pt_BR/GUIDE.md)**

> Todos os guias também estão na pasta [`workshop/pt_BR/`](workshop/pt_BR/) para leitura offline.

---

## 🧠 O que você vai aprender

| Conceito | Descrição |
|----------|-----------|
| **Engenharia de Contexto** | Ensinar o Copilot sobre sua base de código com arquivos de instruções |
| **Primitivos Agênticos** | Agentes em background, agentes na nuvem e workflows customizados |
| **Desenvolvimento Design-First** | Deixar a IA iterar na UI enquanto você guia a visão criativa |
| **Desenvolvimento Orientado a Testes** | Entregar funcionalidades com confiança usando agentes TDD |

---

## 🛠️ Stack Tecnológica

| Camada | Tecnologia |
|--------|-----------|
| Runtime | Java 21 |
| Framework | Spring Boot 3.4 + Thymeleaf |
| Build | Apache Maven 3.9 |
| Estilos | CSS utilitário customizado (`src/main/resources/static/css/app.css`) |
| CI/CD | GitHub Actions → GitHub Pages |

---

## 🤝 Contribuindo

Contribuições, relatórios de bugs e feedback do workshop são bem-vindos!  
Leia [CONTRIBUTING.md](CONTRIBUTING.md) e siga nosso [Código de Conduta](CODE_OF_CONDUCT.md).

---

<div align="center">

Feito com ☕ e 🤖 — bons estudos!

</div>
