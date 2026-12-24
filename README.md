# ShortURL

**Português** · [English](README.en.md)

Encurtador de URLs com contagem de cliques: uma API REST em Node.js e TypeScript, com MongoDB para os dados, Redis como cache e uma interface web simples.

[![CI](https://github.com/maria-brito15/shorturl-express/actions/workflows/ci.yml/badge.svg)](https://github.com/maria-brito15/shorturl-express/actions/workflows/ci.yml)
![Node.js](https://img.shields.io/badge/Node.js-20-339933?logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-7-47A248?logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-7-FF4438?logo=redis&logoColor=white)

## Funcionalidades

- Gera códigos curtos de 6 caracteres com [nanoid](https://github.com/ai/nanoid)
- Redireciona a partir do cache em Redis, com validade de 10 minutos
- Conta os cliques com incremento atômico no MongoDB
- Valida as URLs recebidas com [Zod](https://zod.dev) antes de chegar ao controller
- Lista, consulta e remove links pela API
- Inclui uma interface web servida pelo próprio servidor

## Tecnologias

| Camada | Escolha |
|---|---|
| Linguagem | TypeScript 5 em Node.js 20 |
| Framework | Express 4 |
| Banco de dados | MongoDB 7, com Mongoose 8 |
| Cache | Redis 7 |
| Validação | Zod 3 |
| Infraestrutura | Docker, Docker Compose e GitHub Actions |

## Como executar

```bash
git clone https://github.com/maria-brito15/shorturl-express.git
cd shorturl-express
cp .env.example .env
```

**Com Docker (recomendado):** sobe a API, o MongoDB e o Redis.

```bash
docker compose up
```

**Sem Docker:** requer Node.js 20+, MongoDB e Redis em execução na máquina.

```bash
npm install
npm run dev
```

A aplicação fica em `http://localhost:3000`.

### Variáveis de ambiente

| Variável | Descrição | Valor no `.env.example` |
|---|---|---|
| `PORT` | Porta do servidor | `3000` |
| `MONGO_URL` | Conexão com o MongoDB | `mongodb://localhost:27017/shorturl` |
| `REDIS_URL` | Conexão com o Redis | `redis://localhost:6379` |
| `BASE_URL` | Base usada para montar o link curto | `http://localhost:3000` |

### Scripts

| Comando | O que faz |
|---|---|
| `npm run dev` | Inicia com hot reload |
| `npm run typecheck` | Verifica os tipos |
| `npm run build` | Compila para `dist/` |
| `npm start` | Executa a versão compilada |

## Estrutura do projeto

```
index.html                  # interface web
src/
├── server.ts               # inicializa o Express, o MongoDB e o Redis
├── db.ts                   # conexão com o MongoDB
├── routes/urlRoutes.ts     # rotas da API
├── controllers/urlController.ts  # criar, redirecionar, listar, buscar e remover
├── middleware/validateUrl.ts     # validação do corpo da requisição
├── models/Url.ts           # schema do Mongoose
└── lib/redis.ts            # cliente Redis
```

### Fluxo de redirecionamento

```
GET /:code
├─ está no Redis      → 302 (o clique é contado no MongoDB em segundo plano)
└─ não está no Redis  → busca no MongoDB e conta o clique
   ├─ não encontrado  → 404
   └─ encontrado      → grava no Redis → 302
```

## API

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/api/urls` | Cria um link curto |
| `GET` | `/api/urls` | Lista os links, do mais recente ao mais antigo |
| `GET` | `/api/urls/:code` | Retorna os dados de um link, sem redirecionar |
| `DELETE` | `/api/urls/:code` | Remove o link e limpa o cache |
| `GET` | `/:code` | Redireciona para a URL original |

Exemplo de criação:

```bash
curl -X POST http://localhost:3000/api/urls \
  -H "Content-Type: application/json" \
  -d '{"url": "https://exemplo.com/minha-url-longa"}'
```

Resposta `201`:

```json
{
  "id": "664f...",
  "originalUrl": "https://exemplo.com/minha-url-longa",
  "shortUrl": "http://localhost:3000/aB3xYz",
  "code": "aB3xYz",
  "clicks": 0,
  "createdAt": "2026-05-15T17:44:11.229Z"
}
```

URLs inválidas retornam `400`, e códigos inexistentes retornam `404`.

## Solução de problemas

**A porta 27017 está ocupada ou o MongoDB Compass mostra a coleção vazia.** Provavelmente há um MongoDB instalado na máquina usando a mesma porta do container. Pare o serviço local e suba os containers de novo:

```bash
sudo systemctl stop mongod      # Linux
Stop-Service -Name MongoDB      # Windows (PowerShell como administrador)
docker compose down && docker compose up
```

Para ver os dados no Compass, conecte em `mongodb://localhost:27017` e abra a coleção `urls` do banco `shorturl`.

---

Desenvolvido por [Maria Brito](https://dudabrito.netlify.app/)
