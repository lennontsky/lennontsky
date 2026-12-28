<p align="center">
  <img src="assets/profile.png" alt="Clara Anna (Lennon)" width="170" />
</p>

<h1 align="center">Olá, eu sou Clara Anna 👋</h1>

<p align="center">
  <em>Meus amigos me chamam de <strong>Lennon</strong>.</em><br />
  <br />
  <strong>🇧🇷 Português (BR)</strong> | <a href="README.en.md">🇺🇸 English</a>
</p>

**Engenheira de Software Sênior & Arquiteta** com **8+ anos de experiência** projetando sistemas distribuídos de alta escala, ferramentas internas, pipelines de dados e infraestrutura em nuvem — incluindo integrações backend para apps e jogos em **Unity**.

### Foco Principal
- **Backend Escalável & Sistemas Distribuídos:** APIs resilientes, microsserviços orientados a eventos, decomposição de domínios e integrações tolerantes a falhas.
- **Automação, CI/CD & Observabilidade:** Deploys dockerizados multi-ambiente, pipelines em GitHub Actions, monitoramento/alertas self-hosted e observabilidade em produção (**Datadog**).
- **Cloud, Dados & Ecossistema de Jogos:** Workloads em produção na **AWS** e **GCP**, pipelines analíticos no **BigQuery**, modelagem relacional/NoSQL e serviços backend para clientes **Unity**.

### Stack Principal
- **Linguagens:** Java · Kotlin · TypeScript / Node.js · Python · SQL · Bash
- **Cloud & Infra:** AWS · GCP · Docker · Kubernetes · GitHub Actions (CI/CD)
- **Dados & Mensageria:** PostgreSQL · MySQL · BigQuery · Apache Kafka · Drizzle ORM · Flyway
- **Observabilidade & Integração:** Datadog · OpenAPI / Swagger · Integrações Backend com Unity

### Projetos em Destaque
| Projeto | Stack | Destaques |
| :--- | :--- | :--- |
| **[health-tracker](https://github.com/lennontsky/health-tracker)** | TypeScript · Fastify · PostgreSQL 17 · Docker · GitHub Actions | Monorepo local-first com 4 workflows de CI/CD, Docker multi-ambiente (dev/staging/prod), ETL SQLite→Postgres, ADRs, scripts de backup/restore e 120 arquivos de teste. |
| **[homelab-bot](https://github.com/lennontsky/homelab-bot)** | TypeScript · Discord.js · Docker · Vitest | Bot Discord de observabilidade somente leitura monitorando containers Docker (via socket proxy), métricas do host, heartbeats, logs de backup, alertas com histerese e OCR local. |
| **[finance-tracker](https://github.com/lennontsky/finance-tracker)** | TypeScript · Fastify 5 · Drizzle ORM · PostgreSQL 17 · Docker | Serviço financeiro pessoal (PF) e empresarial (PJ) extraído do `health-tracker` e integrado ao `homelab-bot` via rede Docker privada (`homelab_net`). |
| **[vehicles-api](https://github.com/lennontsky/vehicles-api)** | Java 17 · Spring Boot 3 · Flyway · OpenAPI · Docker | API REST resiliente com arquitetura em camadas, migrations Flyway, fallback automático em API externa, Swagger/OpenAPI, Docker non-root e testes JUnit. |
| **[tab-finder](https://github.com/lennontsky/tab-finder)** | TypeScript · Fastify 5 · JSON Schema · Vitest | Ferramenta local-first com scraping paralelo multi-provider (`Promise.allSettled`), contratos JSON Schema, hardening SSRF/path-traversal e integração cross-platform com o SO. |

> *Grande parte do meu trabalho em produção de alta escala (microsserviços, Kafka, AWS/GCP, Datadog, BigQuery e integrações com Unity) está em repositórios privados corporativos — fico à disposição para detalhar decisões arquiteturais e trade-offs em entrevistas.*

📫 **Contato:** [LinkedIn](https://www.linkedin.com/in/cannamiranda/)
