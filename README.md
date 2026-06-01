# ⚖️ AdvocaSys

[![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=.net&logoColor=white)](https://dotnet.microsoft.com/)
[![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38BDF8?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

---

O **AdvocaSys** é um ecossistema jurídico de alta performance, projetado para advogados e escritórios modernos. Transformado de uma base legada para uma arquitetura moderna e escalável, o projeto utiliza as tecnologias mais recentes para entregar uma experiência fluida, segura e resiliente.

---

## 💡 Sobre o Projeto

O AdvocaSys nasceu da necessidade de modernizar a gestão jurídica, unindo robustez no backend com uma interface intuitiva no frontend. Com uma arquitetura focada em **DDD (Domain-Driven Design)**, **Clean Architecture** e **Multi-tenancy**, o sistema garante escalabilidade e isolamento de dados entre escritórios.

---

## 🚀 Funcionalidades Principais

- 🔒 **Segurança Robusta:** Autenticação JWT com ASP.NET Core Identity.
- 🏢 **Multi-tenancy:** Isolamento de dados nativo por escritório/advogado.
- ⚙️ **Alta Performance:** Estratégia híbrida EF Core + Dapper.
- 🔔 **Real-time:** Notificações instantâneas via SignalR.
- 📊 **Auditoria:** Rastreabilidade completa de alterações (Rich Audit Logging).
- 🌍 **Internacionalização:** Suporte multi-idioma (pt/en/es).
- 🐳 **Pronto para Docker:** Implantação facilitada em ambientes de desenvolvimento e produção.

---

## Stack Tecnológica

### 🛠️ Backend (`AdvocaSys.Server`)
*   **Framework:** ASP.NET Core Web API (C#) com foco em DDD e Result Pattern.
*   **Segurança:** Autenticação JWT com ASP.NET Core Identity.
*   **Acesso a Dados:** Estratégia híbrida (EF Core para CRUD + Dapper para performance extrema).
*   **Validação:** FluentValidation.
*   **Funcionalidades:** Multi-tenancy nativo, Rich Audit Logging (via EF Core), Serilog para logs estruturados, SignalR para real-time e abstração de armazenamento de arquivos.

### 💻 Frontend (`AdvocaSys.Client`)
*   **Core:** React com Vite.
*   **Estilização:** Tailwind CSS + shadcn/ui.
*   **Estado:** TanStack Query (Servidor) + Zustand (Global com padrão HOC).
*   **Formulários:** React Hook Form + Zod.
*   **Internacionalização:** react-i18next.

### 🧪 Testes (`AdvocaSys.Tests`)
*   **Framework:** xUnit com FluentAssertions.
*   **Escopo:** Testes unitários (domínio/serviços) e integração (API/banco).
*   **Isolamento:** Moq para Mocks.

---

## 📂 Estrutura do Projeto

```text
AdvocaSys/
├── AdvocaSys.Server/         # 🚀 Backend (ASP.NET Core API)
├── AdvocaSys.Client/         # ⚛️ Frontend (React SPA)
├── AdvocaSys.Tests/          # 🧪 Testes Automatizados (xUnit)
└── docker-compose.yml        # 🐳 Orquestração via Docker
```

---

## ⚙️ Como rodar o projeto

### Pré-requisitos
*   [Docker](https://www.docker.com/) e [Docker Compose](https://docs.docker.com/compose/) instalados.

### Execução
1. Clone este repositório:
   ```bash
   git clone https://github.com/seu-usuario/AdvocaSys.git
   cd AdvocaSys
   ```
2. Inicie a infraestrutura e a aplicação:
   ```bash
   docker-compose up -d --build
   ```
3. Acesse a aplicação em: `http://localhost:8081`

---

## 🧪 Testes

Os testes automatizados cobrem a lógica de domínio, serviços e endpoints da API. Para executar:

```bash
dotnet test
```

---

## 📜 Licença
Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.
