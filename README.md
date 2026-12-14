# Hi, I'm Riza Bachtiar 👋

**Software Engineer** · 5+ years · Full-stack & AI · Surabaya, Indonesia (WIB, UTC+7)
📫 [riza.bachtiar.rb@gmail.com](mailto:riza.bachtiar.rb@gmail.com)

### I turn complicated systems into things people can actually use.

My bachelor's project let people build neural networks by connecting boxes on a screen. Today I build AI that answers business questions, where the hard part isn't getting an answer but **getting one you can trust**.

I work across the whole stack: the screen you click, the API behind it, the data underneath and the AI on top.

🔭 **Currently:** building AI analytics and agent tooling on Google Cloud.

---

## 🧪 Chapter 1: Letting AI write code, safely

**The problem:** an AI that reads every result and retypes the numbers can get them wrong. An AI that runs its own code can do something it shouldn't.

**What I built:** a runner that lets the model write a short program, then gives it a very small room to run in. It can only call approved tools, every call is permission-checked, and it *points* to numbers instead of typing them.

```mermaid
flowchart LR
  Agent[AI agent] -- program --> Sandbox[Typecheck + isolated interpreter]
  Sandbox -- tool calls --> Broker[Permission-checked broker]
  Broker --> Tools[Business data tools]
  Sandbox --> Ledger[Values with provenance]
  Ledger --> Answer[Answer]
```

`TypeScript` `QuickJS` `MCP` `Cloud Run`

## 📊 Chapter 2: From dashboards to conversations

A dashboard answers the questions someone thought of in advance. I'm one of the engineers building an analytics platform that makes room for the next one: ask in plain language, and AI services work from the data behind the charts.

<details>
<summary><b>Architecture at a glance</b></summary>

```mermaid
flowchart LR
  Web[Web apps] --> GW[API gateway]
  Web --> API[Analytics API]
  Web --> AI[AI service]
  Sources[Data sources] --> Ingest[Ingestion pipeline]
  Ingest --> DB[(PostgreSQL + pgvector)]
  GW --> DB
  API --> DB
  AI --> DB
  AI --> LLM[Gemini on Vertex AI]
```

</details>

`Next.js` `FastAPI` `Laravel` `PostgreSQL` `Vertex AI`

## ⚙️ How I work

- **Tests where it matters:** the code-mode runner is tested for isolation, limits, typing and performance.
- **Automated delivery:** CI/CD with GitHub Actions and Cloud Build.
- **Infrastructure as code:** Terraform on Google Cloud.

## 🧱 Also on my desk

- **Freelance game top-up storefront:** from catalogue and flash sales to payment and order history. `Next.js` `TypeScript`
- **Internship management system:** clean architecture and the repository pattern, so it stays easy to change. `.NET 8` `Blazor` `PostgreSQL`
- **Large business application:** steady work on a big, long-lived codebase, where reading carefully matters as much as writing. `Laravel` `Vue 3` `Inertia.js`
- **RAG platform:** documents go in, a knowledge graph comes out, and you can chat with it. `Python` `Google Cloud Storage`

*Professional projects live in private repositories.*

---

## 🎓 Where it started: DL-Graph (bachelor's degree, 2022)

Building a neural network usually starts with code. For my bachelor's final project, I worked on a tool where it starts with a blank canvas: drag in layers, connect them, pick a dataset, press train and watch the curves move.

| 1. Build the model | 2. Watch it learn |
|---|---|
| ![Adding and configuring layers in the DL-Graph editor](assets/build_model.gif) | ![Training loss and accuracy charts in DL-Graph](assets/results.gif) |

<details>
<summary><b>How it works under the hood</b></summary>

```mermaid
flowchart LR
  UI[React node editor] --> Auth[Auth service]
  UI --> Schema[Schema service]
  UI --> Translator[Translator service]
  Translator -- job --> Queue[(Redis queue)]
  Queue --> Translator
  Translator --> Keras[Keras training]
  Keras -- metrics over MQTT --> UI
  Keras -- metrics over MQTT --> Schema
```

A node editor built on `litegraph.js`, FastAPI microservices, a translator that turns the graph into a Keras model, a Redis job queue and live metrics over MQTT.

</details>

`React` `Redux` `FastAPI` `Keras` `MongoDB` `Redis` `MQTT` `Docker`

---

## 🌐 Try the code yourself

- 💌 [**My own wedding invitation**](https://github.com/rizabach29/invitation): I built it and shared it with friends, with animated scrolling, guest messages, an admin guest list and QR code scanning. `Next.js` `Supabase` `Framer Motion`

## 🛠️ Toolbox

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-087EA4?style=flat-square&logo=react&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

---

*If you're building something where AI has to be right, not just fluent, [I'd enjoy comparing notes](mailto:riza.bachtiar.rb@gmail.com).*
