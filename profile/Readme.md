<div align="center">

# 🎓 EduFlowAI

**AI-assisted admissions, with humans in control of every decision.**

Application · Document verification · Human review · Communication — in one workflow.

![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-512BD4?logo=dotnet&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?logo=angular&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?logo=rabbitmq&logoColor=white)
![Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?logo=googlegemini&logoColor=white)

</div>

---

## ✨ What is EduFlowAI?

Admission teams spend most of their time checking documents, chasing missing files, and answering status questions. **EduFlowAI** automates the repetitive part and keeps people in charge of the rest.

Applicants submit their application and documents. **Gemini** extracts and verifies the data. Anything uncertain goes to a **human reviewer**. The applicant is notified at every step.

> **Design principle:** AI assists, the application decides. Workflow state, authorization, and final business decisions always live in the ASP.NET Core backend, never in the model.

The current implementation targets **ITI Admission**, but the architecture is built to be reused by other institutions.

## 🚀 Features

| 🎓 Applicant | 💼 Operations Manager | ⚙️ Administration |
|---|---|---|
| Registration & authentication | Human review queue | Admission configuration |
| Application & preference management | Document review details | Application & workflow visibility |
| Eligibility status | AI vs. extracted data comparison | Operational dashboards |
| Required document upload | Approve, reject, or request replacement | |
| Live verification progress | Review dashboard | |
| Replacement & re-verification flow | | |
| Status tracking & notifications (in-app + email) | | |

Also: 🌍 Arabic & English localization · 🌗 light/dark themes · 📱 responsive UI

## 🧱 Architecture

A **Modular Monolith** API plus a separate **Background Worker** for async workloads. Messaging is used only where it pays off: background processing, retries, and failure isolation.

```mermaid
flowchart LR
    UI["Angular Web App<br/>(NgRx · i18n)"] --> API

    subgraph Backend["ASP.NET Core API (Modular Monolith)"]
        API["API"] --- ID[Identity]
        API --- AD[Admission]
        API --- DOC[Documents]
        API --- AI[AI]
        API --- COM[Communication]
    end

    API --> DB[("PostgreSQL")]
    API -- "Wolverine + Outbox" --> MQ{{"RabbitMQ"}}
    MQ --> W["Background Worker"]
    W --> G["Google Gemini"]
    W --> DB
```

**Reliability:** Outbox/Inbox patterns, durable messaging, retries, and dead-letter handling.

## 🧰 Tech Stack

| Layer | Technologies |
|---|---|
| **Backend** | ASP.NET Core, Entity Framework Core, ASP.NET Core Identity, Serilog |
| **Data & Messaging** | PostgreSQL, RabbitMQ, pgvector |
| **AI** | Google Gemini API, RAG, n8n|
| **Frontend** | Angular, TypeScript, NgRx, RxJS, Angular Router |
| **DevOps & Cloud** | Docker, AWS, S3 storage, Amazon MQ, EC2 |

## 📦 Repositories

| Repo | Description |
|---|---|
| [**EduFlowAI-Backend**](https://github.com/EduFlowAI/EduFlowAI-Backend) | API, domain modules, and background worker |
| [**Evalura-Frontend**](https://github.com/AbdoHalem/Evalura-Frontend) | Angular web app for applicants, reviewers, and admins |

## 🏁 Getting Started

### Prerequisites

- **Backend:** .NET SDK, PostgreSQL, RabbitMQ, Gemini API key
- **Frontend:** Node.js, npm, Angular CLI

### 1. Backend

```bash
git clone https://github.com/EduFlowAI/EduFlowAI-Backend.git
cd EduFlowAI-Backend

dotnet restore
dotnet build

# Apply migrations
dotnet ef database update --project EduFlowAI.Persistence --startup-project EduFlowAI.Api

# Run the API
dotnet run --project EduFlowAI.Api

# Run the Worker (separate terminal)
dotnet run --project EduFlowAI.Worker
```

Configure via environment variables, user secrets, or deployment secrets. **Never commit secrets.**

```text
ConnectionStrings:DefaultConnection
ConnectionStrings:RabbitMq
Messaging:Enabled
Gemini credentials
```

### 2. Frontend

```bash
git clone https://github.com/AbdoHalem/Evalura-Frontend.git
cd Evalura-Frontend

npm install
npm start        # or: ng serve
```

Point the app at your API in the Angular environment file:

```ts
export const environment = {
  apiUrl: 'YOUR_API_URL'
};
```

Open the URL printed by Angular CLI and you're in.

## 🤝 Contributing

Contributions are welcome. To keep things smooth:

1. **Fork** the relevant repo and create a branch: `feature/short-description` or `fix/short-description`.
2. **Keep changes focused.** One concern per pull request.
3. **Respect the boundaries:** business rules and authorization stay in the backend; the frontend handles presentation and state.
4. **Write clear commits**, ideally [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`).
5. **Test before pushing:** make sure the solution builds and existing tests pass.
6. **Open a pull request** describing what changed and why, with screenshots for UI changes.

Found a bug or have an idea? Open an issue in the matching repository.

---

<div align="center">

Built to make admissions faster, fairer, and easier to follow.

</div>



> **ITI Graduation Project**
