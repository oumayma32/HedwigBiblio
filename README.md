# 📚 Hedwig — AI-Powered University Library Platform

<p align="center">
  <strong>A smarter way to discover, manage, and interact with academic knowledge.</strong>
</p>

<p align="center">
  An intelligent university library platform designed to modernize academic resource management through automation, AI-powered services, and a user-centered experience.
</p>

---

## 🌟 Overview

**Hedwig** is an AI-powered university library platform that aims to transform the traditional library experience into an intelligent, interactive, and personalized digital environment.

The platform combines modern web technologies with intelligent agents to improve library operations, facilitate access to academic resources, and enhance the learning experience.

## ✨ Key Features

- **Smart Library Management** — Manage books, catalogs, loans, and library resources.
- **AI-Powered Assistance** — Intelligent agents designed to assist users and automate library operations.
- **Knowledge Quest** — Interactive learning experiences and gamification.
- **Podcast Studio** — Generate educational podcast content with human validation.
- **Analytics & Insights** — Monitor library activity and generate useful operational insights.
- **Automated Notifications** — Support communication and reminders.
- **Modern User Experience** — Responsive interface with a focus on usability and accessibility.

## 🧠 Artificial Intelligence

Hedwig integrates an agent-oriented architecture to support intelligent services.

The AI capabilities are designed to assist with:
- Library operations.
- Academic knowledge discovery.
- Personalized learning experiences.
- Content generation and podcast production.
- Operational assistance and automation.

## 🛠️ Technology Stack

> Update this section to reflect the exact dependencies and versions used in the final project.

| Layer | Technologies |
|---|---|
| Backend | PHP, Symfony |
| Database | MySQL / MariaDB |
| Frontend | Twig, HTML, CSS, JavaScript |
| AI | AI agents and language-model integrations |
| Testing | PHPUnit |
| Dependency Management | Composer |
| Development | Git, GitHub, VS Code |

## 🏗️ Architecture

Hedwig follows a modular architecture designed to separate application responsibilities.

Main components include:
- User interface and presentation layer.
- Application services and business logic.
- Data access and persistence layer.
- AI agents and intelligent services.
- Security and authentication components.

## 🚀 Getting Started

### Prerequisites

- PHP (compatible with the project's Symfony version)
- Composer
- MySQL or MariaDB
- Symfony CLI (optional)

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/oumayma32/HedwigBiblio.git
   cd HedwigBiblio
   ```

2. Install dependencies:

   ```bash
   composer install
   ```

3. Configure environment variables:

   ```bash
   cp .env .env.local
   ```

   Update the database connection and required environment variables in `.env.local`.

4. Create and migrate the database:

   ```bash
   php bin/console doctrine:database:create
   php bin/console doctrine:migrations:migrate
   ```

5. Start the application:

   ```bash
   symfony server:start
   ```

   Or:

   ```bash
   php -S localhost:8000 -t public
   ```

6. Open:

   http://localhost:8000

## 🔐 Security

Security is an important part of Hedwig's architecture.

- Environment-based configuration.
- Secure password hashing.
- Access control and authentication.
- Protection of sensitive application credentials.
- Secure handling of user data.

**Never commit `.env.local`, passwords, API keys, or private credentials.**

## 🗺️ Roadmap

- [ ] Complete AI agent integration.
- [ ] Enhance intelligent library services.
- [ ] Improve accessibility and responsive design.
- [ ] Strengthen automated testing.
- [ ] Finalize technical documentation.

## 👩‍💻 Author

**Oumayma Aboudi**

Software Engineering Student | AI & Intelligent Systems Enthusiast

GitHub: [@oumayma32](https://github.com/oumayma32)

Portfolio: [oumaymaportflio.netlify.app](https://oumaymaportflio.netlify.app/)

---

<p align="center">
  <strong>Hedwig — Making academic knowledge smarter and more accessible.</strong>
</p>
