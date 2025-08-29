# Nupix Strapi

Uma aplicação Strapi 5 configurada para deployment com Docker no Dokploy.

## Tecnologias

- Strapi 5.23.1
- Node.js 20
- PostgreSQL
- Docker

## Configuração

### Variáveis de Ambiente

Copie o arquivo `.env.example` para `.env` e configure as variáveis necessárias:

```bash
cp .env.example .env
```

### Desenvolvimento Local

```bash
npm install
npm run develop
```

### Build de Produção

```bash
npm run build
npm run start
```

## Docker

### Build da Imagem

```bash
npm run docker:build
```

### Executar Container

```bash
npm run docker:run
```

## Deployment no Dokploy

1. Crie um novo aplicativo no Dokploy
2. Configure as variáveis de ambiente necessárias
3. Aponte para este repositório
4. Configure o Dockerfile path: `infrastructure/Dockerfile`
5. Deploy

### Variáveis de Ambiente Necessárias para Dokploy

- `DATABASE_HOST` - Host do banco PostgreSQL
- `DATABASE_NAME` - Nome do banco de dados
- `DATABASE_USERNAME` - Usuário do banco
- `DATABASE_PASSWORD` - Senha do banco
- `APP_KEYS` - Chaves da aplicação (gerar 4 keys aleatórias)
- `API_TOKEN_SALT` - Salt para tokens da API
- `ADMIN_JWT_SECRET` - Secret para JWT do admin
- `TRANSFER_TOKEN_SALT` - Salt para transfer tokens
- `JWT_SECRET` - Secret para JWT
- `ENCRYPTION_KEY` - Chave de encriptação

## 📚 Learn more

- [Resource center](https://strapi.io/resource-center) - Strapi resource center.
- [Strapi documentation](https://docs.strapi.io) - Official Strapi documentation.
- [Strapi tutorials](https://strapi.io/tutorials) - List of tutorials made by the core team and the community.
- [Strapi blog](https://strapi.io/blog) - Official Strapi blog containing articles made by the Strapi team and the community.
- [Changelog](https://strapi.io/changelog) - Find out about the Strapi product updates, new features and general improvements.

Feel free to check out the [Strapi GitHub repository](https://github.com/strapi/strapi). Your feedback and contributions are welcome!

## ✨ Community

- [Discord](https://discord.strapi.io) - Come chat with the Strapi community including the core team.
- [Forum](https://forum.strapi.io/) - Place to discuss, ask questions and find answers, show your Strapi project and get feedback or just talk with other Community members.
- [Awesome Strapi](https://github.com/strapi/awesome-strapi) - A curated list of awesome things related to Strapi.

---

<sub>🤫 Psst! [Strapi is hiring](https://strapi.io/careers).</sub>
