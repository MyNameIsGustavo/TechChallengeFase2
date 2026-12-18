# Chronos - Backend (Tech Challenge Fase 2)

API REST do **Chronos**, uma plataforma de postagens de conteúdo acadêmico voltada para docentes, estudantes e equipe de suporte. Este repositório corresponde à **Fase 2 do Tech Challenge** da pós-graduação em Full Stack Development da FIAP.

Para quem ainda não conhece: o Chronos centraliza informações acadêmicas em postagens. Docentes publicam e editam postagens (com imagem), estudantes leem e buscam o conteúdo, e todos os perfis autenticados podem comentar e curtir. A API também oferece dados para dashboards, controle de acesso por papel de usuário, documentação Swagger e monitoramento com Prometheus.

## Funcionalidades

- **Autenticação:** login com geração de token JWT. As demais rotas exigem o token e verificam o papel do usuário.
- **Usuários:** criação, listagem, consulta por ID, consulta das informações do usuário logado, edição, alteração do próprio perfil e exclusão, com upload de imagem.
- **Papéis de usuário:** cadastro, consulta, edição e exclusão dos papéis (Docente, Estudante e Suporte).
- **Postagens:** criação e exclusão por docentes, edição por docentes e suporte, listagem, consulta por ID e busca por palavra-chave. A criação e a edição aceitam imagem, que pode ser enviada ao ImgBB.
- **Comentários:** criação, consulta, edição e exclusão de comentários em uma postagem.
- **Curtidas:** curtir e descurtir uma postagem.
- **Dashboard:** indicadores de usuários por papel, usuários por postagem, curtidas por postagem, comentários por postagem e postagens por mês.
- **Documentação:** Swagger UI em \`/api-docs\`.
- **Monitoramento:** endpoint \`/metrics\` com métricas no formato Prometheus.

## Controle de acesso

| Papel | Principais permissões |
| :--- | :--- |
| Docente | Cria e exclui postagens, edita postagens, gerencia usuários e papéis, acessa o dashboard |
| Suporte | Edita postagens, gerencia usuários e papéis, acessa o dashboard |
| Estudante | Lê e busca postagens, altera o próprio perfil |
| Todos os autenticados | Comentários e curtidas |

## Tecnologias

| Área | Tecnologias |
| :--- | :--- |
| Linguagem e runtime | Node.js 20, TypeScript |
| API | Express 5, CORS, Zod, Multer (upload de arquivos), Axios e form-data (envio de imagens ao ImgBB) |
| Autenticação | JSON Web Token (JWT), bcrypt |
| Banco de dados | PostgreSQL 15, Prisma ORM |
| Documentação | swagger-jsdoc, swagger-ui-express |
| Testes | Jest, ts-jest, Supertest |
| Monitoramento | prom-client, Prometheus, Grafana |
| Infraestrutura | Docker, Docker Compose, pgAdmin |
| CI/CD | GitHub Actions, Docker Hub |

## Arquitetura

A aplicação é organizada em camadas:

- **Controllers** (\`src/http/controller\`): rotas HTTP, validação da entrada e respostas.
- **Middlewares** (\`src/middleware\`): autenticação JWT, autorização por papel e upload de imagens.
- **Use cases** (\`src/use-cases\`): regras de negócio, cada uma com sua fábrica (\`factory\`).
- **Repositories** (\`src/repositories\`): acesso ao PostgreSQL por meio do Prisma.
- **Entities** (\`src/entities\`): entidades e modelos do domínio.

## Estrutura do projeto

\`\`\`text
.
├── .github/workflows/
│   ├── integracaoContinua.yaml   # CI: instala dependências, gera o Prisma Client e roda os testes
│   └── entregaContinua.yaml      # CD: build e push das imagens Docker para o Docker Hub
├── coverage/                     # Relatório de cobertura dos testes
├── grafana/                      # Imagem Docker do Grafana
├── prisma/
│   ├── migrations/               # Migrações do banco
│   └── schema.prisma             # Modelos: usuário, papel, postagem, curtidas e comentário
├── prometheus/                   # Imagem e configuração do Prometheus
├── src/
│   ├── entities/                 # Entidades e interfaces
│   ├── enums/                    # Papéis de usuário
│   ├── http/controller/          # Rotas de usuário, papel, postagem, comentário, curtida, dashboard e Prometheus
│   ├── lib/pg/                   # Conexão com o banco
│   ├── middleware/               # Autenticação, autorização e upload
│   ├── repositories/             # Repositórios Prisma/PostgreSQL
│   ├── tests/                    # Testes automatizados
│   ├── uploads/                  # Imagens enviadas
│   ├── use-cases/                # Casos de uso
│   ├── app.ts                    # Ponto de entrada
│   ├── servidor.ts               # Configuração do Express e porta
│   ├── swagger.ts                # Configuração do Swagger
│   └── prometheus.ts             # Métricas
├── .envExemplo                   # Exemplo de variáveis de ambiente
├── docker-compose.dev.yaml
├── docker-compose.prod.yaml
├── dockerfile
├── jest.config.ts
└── package.json
\`\`\`

## Endpoints

| Recurso | Método e rota | Acesso |
| :--- | :--- | :--- |
| Login | \`POST /login\` | Público |
| Usuários | \`POST /usuarios\` | Docente, Suporte |
| Usuários | \`GET /usuarios\` | Docente, Suporte |
| Usuários | \`GET /usuarios/buscaInformacoes\` | Docente, Estudante, Suporte |
| Usuários | \`GET /usuarios/:id\` | Docente, Estudante, Suporte |
| Usuários | \`PUT /usuarios/:id\` | Docente, Suporte |
| Usuários | \`PUT /usuarios\` | Docente, Suporte, Estudante |
| Usuários | \`DELETE /usuarios/:id\` | Docente, Suporte |
| Papéis | \`POST /papelUsuario\`, \`GET /papelUsuario\`, \`GET /papelUsuario/:id\`, \`PUT /papelUsuario/:id\`, \`DELETE /papelUsuario/:id\` | Docente, Suporte |
| Postagens | \`POST /postagem\` | Docente |
| Postagens | \`PUT /postagem/:id\` | Docente, Suporte |
| Postagens | \`DELETE /postagem/:id\` | Docente |
| Postagens | \`GET /postagem\`, \`GET /postagem/:id\`, \`GET /postagem/palavraChave\` | Docente, Estudante, Suporte |
| Comentários | \`POST /postagem/:postagemID/comentario\` | Autenticados |
| Comentários | \`GET /postagem/:postagemID/comentario/:comentarioID\` | Autenticados |
| Comentários | \`PUT /postagem/:postagemID/comentario/:comentarioID\` | Autenticados |
| Comentários | \`DELETE /postagem/:postagemID/comentario/:comentarioID\` | Autenticados |
| Curtidas | \`POST /postagem/:postagemID/curtida\`, \`DELETE /postagem/:postagemID/curtida\` | Docente, Estudante, Suporte |
| Dashboard | \`GET /dashboard/usuarioPorPapel\`, \`GET /dashboard/usuarioPorPostagem\`, \`GET /dashboard/curtidaPorPostagem\`, \`GET /dashboard/comentarioPorPostagem\`, \`GET /dashboard/postagemPorMes\` | Docente, Suporte |
| Métricas | \`GET /metrics\` | - |
| Documentação | \`GET /api-docs\` | - |

## Como executar

### Pré-requisitos

- Node.js 20 ou superior e npm
- PostgreSQL (ou Docker e Docker Compose)

### Variáveis de ambiente

Use o arquivo \`.envExemplo\` como base. Em desenvolvimento a aplicação lê \`.env.local\`; em produção (\`NODE_ENV=PRODUCTION\`), lê \`.env.prod\`.

- **Desenvolvimento:** \`NODE_ENV\`, \`POSTGRES_USER_DEV\`, \`POSTGRES_PASSWORD_DEV\`, \`POSTGRES_DB_DEV\`, \`POSTGRES_HOST_DEV\`, \`POSTGRES_PORT_DEV\`, \`SSL_MODE_DEV\`, \`DATABASE_URL\`, \`API_PORT_DEV\`, \`PGADMIN_DEFAULT_EMAIL_DEV\`, \`PGADMIN_DEFAULT_PASSWORD_DEV\`, \`BCRYPT_SALT_ROUNDS\` e \`SECRET_KEY\`.
- **Produção:** \`NODE_ENV\`, \`POSTGRES_USER\`, \`POSTGRES_PASSWORD\`, \`POSTGRES_DB\`, \`POSTGRES_HOST\`, \`POSTGRES_PORT\`, \`SSL_MODE\`, \`API_PORT\`, \`DATABASE_URL\`, \`BCRYPT_SALT_ROUNDS\`, \`SECRET_KEY\`, \`GRAFANA_USER\`, \`GRAFANA_PASSWORD\` e \`IMGBB_API_KEY\`.

### Execução local

\`\`\`bash
npm install
npx prisma generate
npx prisma migrate deploy
npm run dev
\`\`\`

Por padrão, o servidor escuta na porta definida em \`API_PORT_DEV\` ou na porta 3000.

### Execução com Docker Compose

\`\`\`bash
# Desenvolvimento (API, PostgreSQL e pgAdmin em http://localhost:8080)
docker compose -f docker-compose.dev.yaml up --build

# Produção
docker compose -f docker-compose.prod.yaml up --build
\`\`\`

### Scripts disponíveis

| Script | Descrição |
| :--- | :--- |
| \`npm run dev\` | Inicia a API em desenvolvimento com recarga automática |
| \`npm run build\` | Compila o TypeScript |
| \`npm start\` | Inicia a API em modo produção |
| \`npm test\` | Executa os testes com Jest e gera o relatório de cobertura |

## Integração e entrega contínuas

- **CI** (\`integracaoContinua.yaml\`): em push ou pull request na \`main\`, instala as dependências, gera o Prisma Client e roda os testes.
- **CD** (\`entregaContinua.yaml\`): em push na \`main\`, faz login no Docker Hub e publica as imagens da aplicação e do monitoramento.

## Projetos relacionados

- [TechChallengeFase3](https://github.com/MyNameIsGustavo/TechChallengeFase3): frontend web do Chronos.
- [TechChallengeFase4](https://github.com/MyNameIsGustavo/TechChallengeFase4): aplicativo mobile do Chronos.

## Autor

Gustavo Rocha - RM365401 (Grupo 52).
