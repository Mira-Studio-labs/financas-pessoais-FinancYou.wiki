# Como rodar localmente

O passo a passo completo está no README. Em resumo: instale Node.js 20.9 ou superior e Docker Compose, copie os arquivos de exemplo de variáveis de ambiente, suba o PostgreSQL com Docker Compose, instale as dependências e rode o servidor de desenvolvimento.
O banco é criado e a migração inicial é aplicada automaticamente na primeira vez que o volume do Docker sobe.


# Arquitetura
O projeto tem **sete entidades**, e todas seguem o mesmo padrão.
 
### 🧩 Entidades
 
| Entidade | Página | API |
| --- | --- | --- |
| 🏷️ Tipo | `/tipo` | `/api/tipo` |
| 📂 Categoria | `/categoria` | `/api/categoria` |
| 🏦 Fonte de renda | `/fonte-renda` | `/api/fonte-renda` |
| 💰 Renda | `/renda` | `/api/renda` |
| 💳 Forma de pagamento | `/forma-pagamento` | `/api/forma-pagamento` |
| 📅 Gasto previsto | `/gasto-previsto` | `/api/gasto-previsto` |
| 🧾 Gasto | `/gasto` | `/api/gasto` |
 
### ⚙️ O que cada entidade oferece
 
| Ação | Na tela | Na API |
| --- | --- | --- |
| 📋 Listar | Página de listagem | `GET /api/{entidade}` |
| ➕ Cadastrar | Página de novo cadastro | `POST /api/{entidade}` |
| 🔍 Consultar um | Página de edição | `GET /api/{entidade}/{id}` |
| ✏️ Editar | Página de edição | `PUT /api/{entidade}/{id}` |
| 🗑️ Excluir | Ação na listagem | `DELETE /api/{entidade}/{id}` |
 
> ✅ Os handlers CRUD e o caso de uso são testados sem precisar de conexão com o PostgreSQL.
 
Para criar uma nova entidade, copie o padrão de uma já existente, como forma de pagamento, que é uma das mais simples. Mantenha a mesma organização de pastas, os mesmos nomes de arquivos e a mesma estrutura de testes.


### 📁 Estrutura de pastas
 
```text
financyou/
├── 🗄️ database/migrations/
│   └── 001_initial_schema.sql
├── 📦 src/
│   ├── app/                  # Páginas e rotas (App Router)
│   │   ├── _components/
│   │   ├── [resource]/
│   │   ├── api/              # API REST
│   │   ├── categoria/
│   │   ├── fonte-renda/
│   │   ├── forma-pagamento/
│   │   │   ├── [id]/         # Edição
│   │   │   ├── novo/         # Novo cadastro
│   │   │   └── page.jsx      # Listagem
│   │   ├── gasto/
│   │   ├── gasto-previsto/
│   │   ├── renda/
│   │   ├── tipo/
│   │   ├── layout.jsx
│   │   └── page.jsx
│   ├── application/          # Casos de uso
│   │   └── EntityService.js
│   ├── domain/entities/      # Definição das entidades
│   │   └── definitions.js
│   ├── infrastructure/       # Banco de dados
│   │   ├── database.js
│   │   └── PostgresEntityRepository.js
│   └── presentation/         # Interface
│       ├── components/
│       │   ├── EntityForm/
│       │   ├── EntityList/
│       │   ├── FinanceLayout/
│       │   ├── FinanceNav/
│       │   └── shared/
│       └── styles/
│           └── globals.css
├── 🧪 test/integration/       # Uma pasta por entidade
├── .env.example
├── docker-compose.yml
├── jest.config.js
└── jsconfig.json
```