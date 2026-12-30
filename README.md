# JurisFlow

[![CI](https://github.com/devpedrocrisostomo/jurisflow/actions/workflows/ci.yml/badge.svg)](https://github.com/devpedrocrisostomo/jurisflow/actions/workflows/ci.yml)

Sistema web para escritórios de advocacia: processos, clientes, prazos, audiências, financeiro e CRM.

**[Ver demonstração](https://devpedrocrisostomo.github.io/jurisflow/)**. Sem a API no ar, o frontend usa dados fictícios salvos no navegador.

Para entrar na demonstração, use `admin@jurisflow.com` com a senha `admin`.

![Painel do JurisFlow com processos, prazos, honorários e atividades recentes](docs/painel.png)

## Funcionalidades

- Cadastro de clientes e processos.
- Controle de prazos e audiências.
- Financeiro e CRM de novos contatos.
- Painel com os números do escritório.
- Login com JWT e instalação como aplicativo (PWA).

## Tecnologias

| Camada | Ferramentas |
| :--- | :--- |
| Frontend | React, TypeScript, Vite, Tailwind CSS, Axios |
| Backend | Node.js, Express, TypeScript, JWT, Bcrypt, Helmet |
| Banco | PostgreSQL com Prisma |

## Estrutura

```text
backend/     API REST, modelo do banco e dados de teste
frontend/    Aplicação React
```

## Como executar

Você precisa de Node.js 22 ou superior e de um PostgreSQL.

### 1. API

Crie `backend/.env` com a conexão do banco e o segredo dos tokens:

```bash
DATABASE_URL="postgresql://usuario:senha@localhost:5432/jurisflow"
JWT_SECRET="troque-por-um-segredo-longo-e-aleatorio"
```

Depois:

```bash
cd backend
npm install
npx prisma generate
npx prisma db push
npx tsx src/seed.ts      # dados fictícios para teste
npm run dev              # http://localhost:4000
```

### 2. Frontend

```bash
cd frontend
npm install
npm run dev              # http://localhost:3000/jurisflow/
```

## Acesso de teste

- E-mail: `admin@jurisflow.com`
- Senha: `admin`

Use essa conta somente em ambiente local.

## Autor

Pedro Crisóstomo · [LinkedIn](https://www.linkedin.com/in/pedro-cris%C3%B3stomo-190191326) · [GitHub](https://github.com/devpedrocrisostomo)
