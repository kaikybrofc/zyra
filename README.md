# Zyra System

[![Tests](https://github.com/kaikybrofc/zyra/actions/workflows/test.yml/badge.svg)](https://github.com/kaikybrofc/zyra/actions/workflows/test.yml)
[![CodeQL](https://github.com/kaikybrofc/zyra/actions/workflows/codeql.yml/badge.svg)](https://github.com/kaikybrofc/zyra/actions/workflows/codeql.yml)
[![Node.js](https://img.shields.io/badge/node-%3E%3D20-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![PM2 Ready](https://img.shields.io/badge/pm2-ready-2B037A?logo=pm2&logoColor=white)](https://pm2.keymetrics.io/)
[![Docker](https://img.shields.io/badge/docker-compose-2496ED?logo=docker&logoColor=white)](docker-compose.yml)

**Motor de bot para WhatsApp** construído com [Baileys](https://github.com/WhiskeySockets/Baileys), com foco em operação **multi-instância**, **persistência híbrida** (MySQL + Redis + disco), **observabilidade** e execução segura em produção.

O Zyra foi desenhado para manter sessões resilientes, auditar eventos do WhatsApp, processar comandos modulares e operar com múltiplas conexões isoladas por `connection_id` — do uso local simples, com uma única sessão, até cenários distribuídos com vários processos compartilhando a mesma infraestrutura.

> **Em uma frase:** o Zyra transforma uma ou várias contas de WhatsApp em uma plataforma programável — com comandos no chat, API REST, dashboard web, webhooks de entrada e saída, auditoria completa em banco de dados e ferramentas operacionais de produção (PM2, Docker, backfill, métricas e health checks).

---

## Aviso legal

Este projeto não possui qualquer afiliação, associação, autorização, endosso ou vínculo oficial com o WhatsApp ou com a Meta Platforms, Inc. O Zyra é um projeto open source criado para fins de estudo, pesquisa e experimentação técnica.

Não incentivamos, apoiamos ou autorizamos o uso deste software para spam, abuso, fraude, violação de privacidade, automação indevida, evasão de limites, engenharia social ou qualquer atividade ilegal. O uso do projeto é de responsabilidade exclusiva de quem o executa, devendo respeitar leis aplicáveis, termos de serviço das plataformas envolvidas e boas práticas de segurança.

---

## Sumário

- [Visão geral](#visão-geral)
- [Para quem é o Zyra](#para-quem-é-o-zyra)
- [Principais capacidades](#principais-capacidades)
- [Stack tecnológica](#stack-tecnológica)
- [Arquitetura](#arquitetura)
  - [Fluxo principal](#fluxo-principal)
  - [Camadas e módulos](#camadas-e-módulos)
  - [Perfis de runtime](#perfis-de-runtime)
  - [Multi-instância e isolamento por `connection_id`](#multi-instância-e-isolamento-por-connection_id)
  - [Estratégia de persistência](#estratégia-de-persistência)
  - [Identidade unificada: JID, PN, LID e aliases](#identidade-unificada-jid-pn-lid-e-aliases)
  - [Eventos do WhatsApp](#eventos-do-whatsapp)
  - [Router, filas e backpressure](#router-filas-e-backpressure)
  - [Proteção antiban](#proteção-antiban)
  - [Newsletters e canais](#newsletters-e-canais)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Pré-requisitos](#pré-requisitos)
- [Início rápido](#início-rápido)
- [Instalação](#instalação)
- [Configuração](#configuração)
  - [Estratégia de startup das conexões](#estratégia-de-startup-das-conexões)
  - [Referência de variáveis de ambiente](#referência-de-variáveis-de-ambiente)
- [Como executar](#como-executar)
- [Comandos do bot](#comandos-do-bot)
- [API REST](#api-rest)
- [Webhooks](#webhooks)
- [Dashboard web](#dashboard-web)
- [Docker](#docker)
- [Produção com PM2](#produção-com-pm2)
- [Banco de dados e manutenção](#banco-de-dados-e-manutenção)
- [Scripts disponíveis](#scripts-disponíveis)
- [Testes, qualidade e CI](#testes-qualidade-e-ci)
- [Observabilidade](#observabilidade)
- [Segurança](#segurança)
- [Troubleshooting e FAQ](#troubleshooting-e-faq)
- [Contribuição](#contribuição)
- [Documentação complementar](#documentação-complementar)
- [Contribuidores](#contribuidores)
- [Licença](#licença)

---

## Visão geral

O Zyra combina seis responsabilidades principais em uma única plataforma:

1. **Conexão e autenticação** de sessões WhatsApp via Baileys, com QR code, reconexão com backoff e shutdown gracioso;
2. **Persistência de estado e auditoria** em MySQL, Redis e disco — mensagens, chats, contatos, grupos, eventos, labels, blocklist, stickers, newsletters e métricas operacionais;
3. **Execução de comandos** modulares, desacoplados do transporte, com contexto estável (`CommandContext`) e moderação embutida (antilink, boas-vindas);
4. **API REST e dashboard web** para operações remotas e automação externa: criar instâncias, conectar, ler QR, enviar mensagens, administrar grupos e consultar dados auditados;
5. **Webhooks** de saída (eventos do WhatsApp para sistemas externos, com assinatura HMAC, retentativas e outbox) e de entrada (comandos administrativos assinados por HMAC);
6. **Suporte operacional de produção**: backfill contínuo de consistência, logs estruturados com rotação diária, métricas Prometheus do antiban, health checks HTTP, Docker Compose e ecossistema PM2 com processos separados.

A aplicação suporta tanto o uso local simples (uma sessão, sem banco) quanto cenários distribuídos, com múltiplas instâncias e processos especializados compartilhando MySQL e Redis.

## Para quem é o Zyra

- **Desenvolvedores** que querem uma base sólida e auditável para bots de WhatsApp, sem reinventar sessão, store, reconexão e persistência;
- **Operadores** que precisam gerenciar várias contas/números ao mesmo tempo, com isolamento entre elas e controle remoto via API/dashboard;
- **Integradores** que querem conectar o WhatsApp a sistemas externos (CRM, e-commerce, notificações) via API REST e webhooks assinados;
- **Estudantes e pesquisadores** interessados em arquitetura orientada a eventos, identidade LID/PN, filas por chat e observabilidade aplicada.

## Principais capacidades

- **Boot multi-conexão nativo** — várias sessões ativas no mesmo processo, com isolamento total por `connection_id` e reconexão independente por conexão;
- **Persistência híbrida** — auth com prioridade MySQL → Redis → disco; estado operacional com leitura memória → Redis → MySQL e escrita em fan-out oportunista;
- **Arquitetura modular de comandos** — runtime dedicado, `CommandContext` estável, fila serializada por chat, timeout de execução e auditoria de cada comando;
- **Store de alta performance** — cache em memória para chats, contatos, grupos e mensagens, com expansão opcional para Redis e MySQL;
- **Identidade unificada** — reconciliação entre JID, PN (número), LID e aliases, com detecção e isolamento de conflitos de identidade;
- **Auditoria completa** — eventos, mensagens, comandos, grupos, newsletters, labels, blocklist e falhas persistidos com payload bruto (JSON) + colunas derivadas consultáveis;
- **Backfill contínuo** — worker que completa colunas derivadas, reconcilia identidades e repara consistência histórica após evolução de schema ou gravações parciais;
- **Proteção antiban** — warm-up persistente, limites por minuto/hora/dia, detector de sessão "surda", canonicalização LID/PN, guard de operações de grupo, sinais de legitimidade e endpoint de métricas Prometheus;
- **Moderação de grupos** — antilink com domínios permitidos e exceção para o convite do próprio grupo, mensagens de boas-vindas configuráveis, comandos administrativos completos;
- **Mídia e stickers** — geração e conversão de figurinhas (imagem/vídeo → sticker, sticker → PNG/GIF), download automático opcional de mídias recebidas com limites de tamanho e retenção, templates de sticker persistidos;
- **Suporte a newsletters/canais** — snapshot, participantes, eventos (reações, views, settings), refresh de metadados e retry de mídia;
- **API REST operacional** — health checks, perfil de runtime, dashboard web, gerenciamento remoto de conexões, envio idempotente de mensagens, upload de mídia, administração de grupos e consultas de dados auditados (`/data/*`);
- **Webhooks robustos** — destinos em allowlist, assinatura HMAC, filtros por evento/grupo, retentativas com backoff, outbox transacional e histórico de entregas;
- **Pronto para produção** — Dockerfile multi-stage, Docker Compose completo (app + API + backfill + MySQL + Redis), PM2 com três processos, logs estruturados com rotação e CI com typecheck, lint, build, testes e build de imagem.

## Stack tecnológica

| Camada | Tecnologia | Uso no projeto |
| --- | --- | --- |
| Runtime | Node.js ≥ 20 (CI testa 20.x e 22.x) | Execução da aplicação (ESM) |
| Linguagem | TypeScript 5.x | Código-fonte em `src/`, compilado para `dist/` |
| WhatsApp | [Baileys](https://github.com/WhiskeySockets/Baileys) (`@whiskeysockets/baileys`) | Socket, protocolo e eventos do WhatsApp |
| Antiban | `baileys-antiban` | Warm-up, limites, detector de sessão surda, métricas |
| Banco relacional | MySQL 8 + `mysql2` | Persistência durável, auditoria, auth, backfill |
| Cache | Redis 6/7 + `redis` | Cache quente de store/auth e estado operacional |
| Logs | Winston + `winston-daily-rotate-file` | Logs estruturados com rotação diária |
| HTTP | Servidor nativo do Node (`src/api/`) | API REST e dashboard, sem framework externo |
| Processos | PM2 | Produção com processos separados (conexões, API/webhook, backfill) |
| Testes | Vitest | Suíte por subsistema em `tests/` (56 arquivos de teste) |
| Qualidade | ESLint + Prettier + `tsc --noEmit` | Lint, formatação e typecheck (incl. typecheck dos testes) |
| Containers | Docker + Docker Compose | Imagem multi-stage Alpine e stack completa |
| CI/CD | GitHub Actions | Testes, CodeQL, publicação npm/GitHub Packages e sync da wiki |

Dependências de runtime relevantes: `@hapi/boom` (erros do Baileys), `dotenv` (ambiente), `fflate`, `libsignal` (criptografia Signal), `link-preview-js`/`linkifyjs` (links e previews), `logform`, `qrcode-terminal` (QR no terminal) e `pm2`.

> O projeto instala **inteiramente a partir de dependências públicas** do npm. Se `npm install`/`npm ci` falhar, trate como falha local de rede, cache ou resolução de dependências.

---

## Arquitetura

### Fluxo principal

```mermaid
flowchart TD
    A[src/index.ts<br/>carrega .env e valida configuração] --> B[src/bootstrap/start.ts<br/>schema MySQL, seleção de conexões,<br/>ciclo de socket/reconexão]
    B --> C[src/core/connection/socket.ts<br/>socket Baileys + auth + store + antiban]
    C --> D[src/events/register.ts<br/>handlers centrais de eventos]
    D --> E[src/router/index.ts<br/>fila serializada por chat]
    E --> F[src/core/command-runtime/processor.ts<br/>regras transversais, antilink,<br/>CommandContext, auditoria]
    F --> G[src/commands/*<br/>comandos modulares]
    D --> H[Store / Persistência<br/>memória → Redis → MySQL]
    D --> I[Webhooks de saída<br/>dispatcher + retry + outbox]
    J[API REST + Dashboard<br/>src/api/] --> B
    J --> H
    K[Webhook de entrada HMAC<br/>POST /webhooks/connections] --> B
    L[Backfill worker<br/>src/core/db/backfill.ts] --> H
```

1. `src/index.ts` carrega o ambiente, valida a configuração e inicia o bootstrap;
2. `src/bootstrap/start.ts` garante o schema MySQL, resolve quais conexões devem subir e gerencia o ciclo de socket/reconexão por conexão (com controle de geração para substituir sockets com segurança);
3. `src/core/connection/socket.ts` cria o socket Baileys com auth, store, antiban e shutdown gracioso;
4. `src/events/register.ts` registra os handlers centrais dos eventos do WhatsApp e alimenta store/auditoria/webhooks;
5. `src/router/index.ts` enfileira o processamento por chat (`connectionId:chatId`);
6. `src/core/command-runtime/processor.ts` aplica regras transversais (incl. antilink), cria o `CommandContext`, executa o comando e registra a auditoria.

### Camadas e módulos

| Módulo | Responsabilidade |
| --- | --- |
| `src/bootstrap/` | Boot da aplicação: carregamento/validação de ambiente e orquestração de startup |
| `src/config/` | Configuração central tipada a partir das variáveis de ambiente |
| `src/core/connection/` | Criação do socket, manager de conexões, pairing (QR), antiban, cleanup de sessão e sync de histórico |
| `src/core/auth/` | Estratégias de auth state: MySQL, Redis e disco (`useMultiFileAuthState`), com debounce de credenciais |
| `src/core/command-runtime/` | Motor de comandos: envelope normalizado, `CommandContext`, processor e regras de admin |
| `src/core/db/` | Schema/init, verificação, backfill, delete-session, reparo de participantes e relatório de nulos |
| `src/core/redis/` | Cliente Redis e prefixos de chave por conexão |
| `src/core/webhooks/` | Dispatcher do outbox de eventos administrativos de webhook |
| `src/events/` | Registro central dos eventos do Baileys e QR no terminal |
| `src/router/` | Fila serializada por chat com limite de pendências e timeout |
| `src/commands/` | Comandos do bot (menu, ping, sticker, play, admin, antilink, welcome etc.) |
| `src/store/` | Stores: memória (`baileys-store`), Redis, SQL (auditoria/domínio), cache, features de grupo e admin de conexões |
| `src/api/` | Servidor HTTP, dashboard e rotas (conexões, mensagens, grupos, dados, webhooks, health, runtime) |
| `src/webhook/` | Webhooks de saída: eventos, dispatcher, entrega, retry worker, store e validação de URL |
| `src/observability/` | Logger estruturado, adapter de log do Baileys e métricas Prometheus do antiban |
| `src/utils/` | Utilidades: mensagens, mídia, stickers, domínios antilink, resolução de play, display name |

### Perfis de runtime

O mesmo binário pode rodar em perfis diferentes, conforme o papel do processo. O perfil ativo é exposto em `GET /system/runtime`:

| Perfil | Como subir | O que faz |
| --- | --- | --- |
| `full` | `npm run dev` / `npm run start:prod` com API e bootstrap habilitados | Conexões + API + dashboard + workers de webhook no mesmo processo |
| `connections-only` | `npm run start:connections` | Apenas sockets/conexões WhatsApp (usado pelo serviço `zyra` no Compose) |
| `api-webhook` | `npm run start:api-webhook` | API REST, dashboard e workers de webhook, **sem** gerenciar sockets locais |
| `stateless` | `npm run start:stateless` | Processo sem bootstrap de conexões, para cenários de control-plane |

O launcher `scripts/start-runtime.mjs` aplica os defaults de cada perfil (por exemplo, `api-webhook` força `WA_API_ENABLED=true`, `WA_BOOTSTRAP_CONNECTIONS_ENABLED=false` e liga os workers de webhook).

> **Importante:** no perfil `api-webhook`, endpoints que dependem de socket local (`connect`, `disconnect`, `restart`, pairing) retornam `409`. O caminho recomendado para iniciar uma sessão a partir do control-plane é `POST /connections/:id/webhook/start`, que despacha um comando assinado para o processo de conexões.

### Multi-instância e isolamento por `connection_id`

O sistema inteiro é orientado por `connection_id`. Isso afeta:

- sessão autenticada (credenciais e chaves Signal);
- chaves Redis (prefixadas por conexão);
- dados e auditoria no MySQL;
- checkpoints do backfill;
- configuração por grupo (antilink, boas-vindas);
- mapeamento de identidade (JID/PN/LID).

Recursos novos devem preservar esse isolamento: nada deve assumir uma única sessão global do bot.

### Estratégia de persistência

O projeto separa claramente dois tipos de persistência:

- **Sessão/Auth** — credenciais e chaves do Signal para manter a conta conectada (`src/core/auth/*`);
- **Domínio/Auditoria** — mensagens, chats, grupos, eventos, labels, blocklist, stickers, newsletters e métricas operacionais (`src/store/*`, principalmente `sql-store.ts`).

**Prioridade de auth:**

1. MySQL
2. Redis
3. Disco local (`WA_AUTH_DIR`, via `useMultiFileAuthState`)

Se a resolução centralizada de auth falhar, o boot do socket faz fallback para auth em disco, para o bot conseguir subir mesmo assim. A persistência de credenciais é debounced (`WA_CREDS_DEBOUNCE_MS`) e pode ser forçada antes de restart/shutdown; o shutdown gracioso persiste credenciais e o estado de warm-up do antiban de todos os sockets ativos.

**Estado operacional (store):**

- Leitura: memória → Redis → MySQL;
- Escrita: fan-out oportunista para Redis/MySQL quando habilitados;
- O banco guarda **payload bruto em JSON** (flexibilidade e auditoria) **e colunas derivadas/relações** (consultabilidade) — esse dual-write é intencional e sustenta analytics e backfill.

### Identidade unificada: JID, PN, LID e aliases

A reconciliação de identidade do WhatsApp é uma preocupação central do projeto:

- Mapeamentos PN ↔ LID são rastreados em memória, Redis e MySQL (`users`, `user_identifiers`, `user_aliases`, `lid_mappings`);
- O `sql-store` detecta e isola conflitos quando mapeamentos PN/LID implicam identidades conflitantes;
- O store também colhe mapeamentos LID/PN do histórico de mensagens e dos metadados de grupos;
- O antiban pode canonicalizar JIDs de saída (`WA_ANTIBAN_LID_CANONICAL`, normalmente `pn`);
- Remetentes, menções, mensagens citadas e participantes são ligados automaticamente às tabelas relacionais.

### Eventos do WhatsApp

`src/events/register.ts` é o hub de eventos: enumera explicitamente os eventos do Baileys ouvidos e liga os handlers a partir de um único lugar. Destaques:

- `messages.upsert` é o caminho principal de mensagens ao vivo: eventos `notify` vão para o router/comandos, disparam refresh de mídia de newsletter e registram falhas de processamento;
- Na abertura da conexão, há sync de blocklist, grupos e comunidades;
- Newsletters/canais têm integração completa nesse módulo (snapshot, participantes, settings, reações, views, refresh de metadados e retry de mídia);
- Exemplos de payloads por evento estão documentados em [`src/events/events.md`](src/events/events.md).

### Router, filas e backpressure

- A fila é serializada **por chat** (chave `connectionId:chatId`): chats diferentes processam em paralelo, mensagens do mesmo chat em ordem;
- Cada fila tem teto de pendências (`WA_ROUTER_MAX_PENDING_PER_QUEUE`, padrão 100) para proteger a memória sob backpressure;
- A execução de comandos pode ser interrompida por timeout (`WA_COMMAND_TIMEOUT_MS`, padrão 30000; `0` desativa) para um handler travado não bloquear o chat para sempre;
- A reconexão usa backoff exponencial com jitter (`WA_RECONNECT_BASE_DELAY_MS`, `WA_RECONNECT_MAX_DELAY_MS`, `WA_RECONNECT_MAX_ATTEMPTS`).

### Proteção antiban

A integração com `baileys-antiban` é opcional (`WA_ANTIBAN_ENABLED`) e configurável em detalhe:

- **Presets** (`conservative`, `moderate`, `aggressive`, `high-volume`) e limites finos por minuto/hora/dia, delays, burst allowance e limite de mensagens idênticas;
- **Warm-up persistente** em disco (`WA_ANTIBAN_STATE_DIR`), com crescimento gradual de limites ao longo de dias;
- **Detector de sessão "surda"** — conectada, mas sem receber eventos de mensagem — com reconexão automática opcional;
- **Canonicalização LID/PN** dos JIDs de saída;
- **Guard de operações de grupo** — limita add/remove/create/invite em janelas de tempo;
- **Sinais de legitimidade** — pausas de digitação, read gaps e typos controlados;
- **Instance coordinator** — pool compartilhado que limita o envio agregado em cenários multi-conexão/multi-processo;
- **Pausa automática** por nível de risco (`WA_ANTIBAN_AUTO_PAUSE_AT`);
- **Métricas Prometheus** em endpoint próprio (porta padrão `9108`, caminho `/metrics`).

> O antiban reduz risco operacional, mas **não é garantia** contra restrições da plataforma. Use com responsabilidade e respeite os termos do WhatsApp.

### Newsletters e canais

O suporte a newsletters é de primeira classe, não um acessório. O sistema persiste snapshots, participantes/papéis/status, eventos (reações, views, settings), estado de refresh de metadados com TTL/retry e retries de mídia para conteúdos que chegam sem material suficiente para download imediato.

---

## Estrutura do projeto

```text
zyra/
├── src/
│   ├── index.ts                  # Entrypoint: carrega .env, valida config, inicia bootstrap
│   ├── bootstrap/                # Startup e orquestração de conexões
│   ├── config/                   # Configuração central a partir do ambiente
│   ├── api/                      # API REST + dashboard (server, http e routes/)
│   │   └── routes/               # connections, messages, groups, data, webhooks,
│   │                             # webhooks-global, connection-webhook, runtime,
│   │                             # health, dashboard
│   ├── commands/                 # Comandos do bot (menu, ping, sticker, play,
│   │                             # playvid, admin, antilink, welcome, ...)
│   ├── core/
│   │   ├── auth/                 # Auth state: MySQL, Redis e disco
│   │   ├── command-runtime/      # Processor, CommandContext e regras de admin
│   │   ├── connection/           # Socket, manager, pairing, antiban, cleanup
│   │   ├── db/                   # Init, verify, backfill, delete-session, reparos
│   │   ├── redis/                # Cliente Redis e prefixos
│   │   └── webhooks/             # Dispatcher do outbox administrativo
│   ├── events/                   # Registro central de eventos do Baileys
│   ├── observability/            # Logger, logger do Baileys, métricas antiban
│   ├── router/                   # Fila serializada por chat
│   ├── store/                    # Stores: memória, Redis, SQL, cache, grupos
│   ├── utils/                    # Mensagens, mídia, stickers, antilink, play
│   └── webhook/                  # Webhooks de saída: entrega, retry, validação
├── tests/                        # Suíte Vitest por subsistema (+ queries SQL)
├── docs/
│   ├── README-API.md             # Guia de referência da API REST
│   ├── README-COMMANDS.md        # Arquitetura de comandos e modelo de dados
│   ├── README-WEBHOOKS.md        # Guia de webhooks
│   ├── zyra-api.postman_collection.json
│   └── wiki/                     # Wiki do projeto espelhada no repositório
├── scripts/
│   └── start-runtime.mjs         # Launcher dos perfis de runtime
├── .github/workflows/            # CI: testes, CodeQL, publish, sync da wiki
├── Dockerfile                    # Imagem multi-stage (Node 20 Alpine)
├── docker-compose.yml            # Stack: zyra + api-webhook + backfill + MySQL + Redis
├── ecosystem.config.cjs          # Processos PM2 de produção
├── .env.example                  # Referência completa de variáveis de ambiente
├── CLAUDE.md                     # Guia de arquitetura para agentes/devs
├── CODE_OF_CONDUCT.md
├── LICENSE                       # MIT
└── README.md                     # Este arquivo
```

## Pré-requisitos

| Requisito | Versão | Obrigatório? | Observação |
| --- | --- | --- | --- |
| Node.js | 20 ou superior | Sim | `engines: >=20`; CI testa 20.x e 22.x |
| npm | Compatível com o Node | Sim | Gerenciador padrão; `package-lock.json` versionado |
| MySQL | 8.0+ | Recomendado | Persistência durável, auditoria, descoberta de conexões e backfill |
| Redis | 6.0+ (Compose usa 7) | Recomendado | Cache quente de store/auth e performance |
| Docker + Compose | Recentes | Opcional | Para subir a stack completa sem instalar MySQL/Redis locais |
| PM2 | Via dependência do projeto | Opcional | Produção sem containers (`npm run pm2:*`) |

Sem MySQL e Redis, o Zyra ainda sobe com auth e estado em disco/memória — suficiente para testar localmente, mas sem auditoria durável nem descoberta automática de conexões.

## Início rápido

### Opção A — Docker Compose (stack completa)

Sobe app, API/dashboard, backfill, MySQL 8 e Redis 7 de uma vez:

```bash
cp .env.example .env
docker compose up -d --build
docker compose logs -f zyra
```

Dashboard em `http://localhost:3000/dashboard`. Detalhes em [Docker](#docker).

### Opção B — Local completo (bot + API + dashboard + webhooks)

Este fluxo sobe tudo no mesmo processo. Use em desenvolvimento, homologação ou instalação simples:

```bash
cp .env.example .env
npm install
```

Edite o `.env` com os valores mínimos:

```env
WA_CONNECTION_ID=default
MYSQL_URL=mysql://user:pass@127.0.0.1:3306/zyra
WA_REDIS_URL=redis://127.0.0.1:6379

WA_API_ENABLED=true
WA_API_HOST=0.0.0.0
WA_API_PORT=3000
WA_API_KEY=sua-chave-secreta
WA_BOOTSTRAP_CONNECTIONS_ENABLED=true

WA_WEBHOOK_SHARED_SECRET=troque-este-segredo
WA_WEBHOOK_ALLOWED_TARGETS=https://seu-sistema.com/webhook
WA_WEBHOOK_RETRY_ENABLED=true
WA_WEBHOOK_OUTBOX_ENABLED=true
```

Inicialize o schema e suba em modo desenvolvimento:

```bash
npm run db:init
npm run dev
```

Depois acesse o dashboard em `http://localhost:3000/dashboard` e faça o fluxo mínimo pela API:

```bash
BASE="http://localhost:3000"
TOKEN="sua-chave-secreta"
ID="default"

# Criar a instância
curl -s -X POST "$BASE/connections" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d "{\"connectionId\":\"$ID\",\"label\":\"Bot Principal\"}"

# Iniciar a conexão (gera o QR)
curl -s -X POST "$BASE/connections/$ID/connect" \
  -H "Authorization: Bearer $TOKEN"

# Ler o QR atual e escanear com o WhatsApp
curl -s "$BASE/connections/$ID/qr" \
  -H "Authorization: Bearer $TOKEN"

# Acompanhar o status até ficar "open"
curl -s "$BASE/connections/$ID/status" \
  -H "Authorization: Bearer $TOKEN"
```

Quando o status estiver `open`, envie uma mensagem:

```bash
curl -s -X POST "$BASE/connections/$ID/messages/send" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "type": "text",
    "to": "5511999999999@s.whatsapp.net",
    "text": "Mensagem enviada via API do Zyra."
  }'
```

### Opção C — Local mínimo (só o bot, sem banco)

Para experimentar rapidamente, sem MySQL/Redis:

```bash
cp .env.example .env   # ajuste WA_CONNECTION_ID se quiser
npm install
npm run dev
```

O QR aparece no terminal (`WA_PRINT_QR=true`) e a sessão fica em `data/auth`. Envie `!ping` para o número conectado e o bot responde `pong`; `!menu` lista os comandos.

## Instalação

### 1. Clonar o repositório

```bash
git clone https://github.com/kaikybrofc/zyra.git
cd zyra
```

### 2. Instalar dependências

```bash
npm install
```

Para reproduzir o ambiente da CI com mais fidelidade:

```bash
npm ci
```

### 3. Configurar o ambiente

```bash
cp .env.example .env
```

Edite o `.env` conforme a seção [Configuração](#configuração). O `.env.example` é a referência completa e comentada de todas as variáveis.

### 4. Inicializar o banco (se usar MySQL)

```bash
npm run db:init
npm run db:verify
```

### 5. Subir a aplicação

```bash
npm run dev        # desenvolvimento com watch
# ou
npm run build && npm run start:prod
```

---

## Configuração

Toda a configuração é feita por variáveis de ambiente (arquivo `.env` na raiz, carregado no boot). Nenhum segredo deve ser commitado: o `.env` real fica fora do Git e o `.env.example` traz apenas exemplos.

### Estratégia de startup das conexões

O processo principal resolve quais conexões devem subir nesta ordem:

1. `WA_CONNECTION_IDS` — override explícito em CSV;
2. descoberta automática no MySQL via `auth_creds`;
3. fallback legado para `WA_CONNECTION_ID`.

Além disso, `WA_CONNECTION_CONTROL_MODE` controla o modo de controle do boot:

| Modo | Comportamento |
| --- | --- |
| `legacy` | Comportamento legado (env / `auth_creds` / fallback) |
| `managed` | Sobe apenas conexões gerenciadas (`desired_state=running` e `enabled=true`) |
| `hybrid` (padrão do exemplo) | Prioriza managed e importa sessões legadas de `auth_creds` quando necessário |

Isso permite operar de três formas:

- **simples**: uma sessão fixa com `WA_CONNECTION_ID=default`;
- **multi-conexão explícita**: uma lista como `WA_CONNECTION_IDS=default,loja1,loja2`;
- **descoberta automática**: com `MYSQL_URL` configurado e sem `WA_CONNECTION_IDS`, o bootstrap recupera os `connection_id` já persistidos em `auth_creds`.

### Referência de variáveis de ambiente

Os padrões abaixo são os do `.env.example`. Variáveis comentadas no exemplo são opcionais e só precisam ser definidas para fugir do comportamento padrão da biblioteca correspondente.

#### Geral e sessão

| Variável | Padrão (exemplo) | Descrição |
| --- | --- | --- |
| `WA_CONNECTION_ID` | `default` | Identificador da conexão em boot simples; fallback legado |
| `WA_CONNECTION_IDS` | — | Lista CSV de conexões para subir no mesmo processo (prioridade máxima) |
| `WA_CONNECTION_CONTROL_MODE` | `hybrid` | `legacy` \| `managed` \| `hybrid` |
| `WA_AUTH_DIR` | `data/auth` | Diretório local de fallback para sessão |
| `WA_AUTH_PERSIST_KEYS` | `false` | Persistir chaves do Signal também em disco |
| `WA_SIGNAL_KEYS_CHUNK` | `100` | Chunk de operações em lote de `signal_keys` no MySQL |
| `WA_AUTH_DISK_CONCURRENCY` | `4` | Concorrência de leitura/escrita em disco do auth |
| `WA_COMMAND_PREFIX` | `!` | Prefixo dos comandos do bot |
| `WA_PRINT_QR` | `true` | Imprimir o QR de pareamento no terminal |
| `LOG_LEVEL` | `info` | `trace` \| `debug` \| `info` \| `warn` \| `error` \| `fatal` |
| `WA_ACCEPT_OWN_MESSAGES` | `false` | Aceitar mensagens da própria conta |
| `WA_IGNORE_STATUS_BROADCAST` | `true` | Ignorar `status@broadcast` para reduzir ruído |
| `WA_HISTORY_SYNC_INITIAL_BOOTSTRAP` | `true` | Sync técnico inicial LID/PN sem importar mensagens antigas |
| `WA_HISTORY_SYNC_ON_NEW_LOGIN` | `true` | Sync técnico em novo login |
| `WA_HISTORY_IMPORT_ENABLED` | `false` | Importar histórico de mensagens |
| `WA_GROUP_SYNC_ON_CONNECT` | `false` | Sincronizar grupos ao conectar |
| `WA_APPEND_MESSAGE_IMPORT_ENABLED` | `false` | Importar mensagens `append` |
| `WA_MAX_CACHED_MESSAGES` | `1000` | Limite de mensagens em cache na memória (`0` = ilimitado) |

#### MySQL e Redis

| Variável | Padrão (exemplo) | Descrição |
| --- | --- | --- |
| `MYSQL_URL` | `mysql://user:password@localhost:3306/zyra` | Persistência SQL, auditoria e descoberta via `auth_creds` |
| `WA_DB_URL` | — | Alias legado de `MYSQL_URL` |
| `WA_REDIS_URL` | `redis://localhost:6379` | Cache quente de store/auth (no Compose: `redis://redis:6379`) |
| `WA_REDIS_PREFIX` | `zyra:conexao` | Prefixo das chaves Redis |
| `WA_MYSQL_RETRY_MS` | `60000` | Intervalo para retentar o MySQL após falha |
| `WA_MYSQL_CONNECTION_LIMIT` | `5` | Tamanho do pool MySQL (perfil leve) |
| `WA_MYSQL_MAX_IDLE` | `2` | Conexões ociosas máximas no pool |
| `WA_MYSQL_IDLE_TIMEOUT_MS` | `60000` | Timeout de ociosidade do pool |
| `WA_MYSQL_QUEUE_LIMIT` | `100` | Limite da fila do pool |
| `WA_SQL_STORE_CONCURRENCY` | `2` | Concorrência de escrita da SQL store |
| `WA_SQL_EVENT_LOG_ENABLED` | `false` | Log detalhado de eventos em SQL (desligar reduz escrita) |
| `WA_SQL_MESSAGE_EVENTS_ENABLED` | `false` | Eventos de mensagem detalhados em SQL |

#### Mídia

| Variável | Padrão (exemplo) | Descrição |
| --- | --- | --- |
| `WA_MEDIA_AUTO_DOWNLOAD` | `false` | Baixar automaticamente mídias recebidas para disco |
| `WA_MEDIA_DOWNLOAD_DIR` | `data/media` | Diretório base das mídias baixadas |
| `WA_MEDIA_MAX_BYTES` | `536870912` (512 MB) | Limite máximo de armazenamento local de mídia |
| `WA_MEDIA_RETENTION_DAYS` | `2` | Retenção em dias; arquivos mais antigos são removidos |
| `WA_NEWSLETTER_METADATA_SYNC_TTL_MS` | `900000` | TTL de sync de metadados de newsletter |
| `WA_NEWSLETTER_METADATA_RETRY_TTL_MS` | `120000` | TTL de retry de metadados de newsletter |
| `WA_NEWSLETTER_MEDIA_RETRY_BASE_MS` | `30000` | Backoff base do retry de mídia de newsletter |
| `WA_NEWSLETTER_MEDIA_RETRY_MAX_ATTEMPTS` | `2` | Tentativas máximas de retry de mídia de newsletter |

#### Runtime, filas e reconexão

| Variável | Padrão (exemplo) | Descrição |
| --- | --- | --- |
| `WA_COMMAND_TIMEOUT_MS` | `30000` | Timeout de execução de comando (`0` desativa) |
| `WA_ROUTER_MAX_PENDING_PER_QUEUE` | `100` | Máximo de mensagens pendentes por fila de chat |
| `WA_RECONNECT_BASE_DELAY_MS` | `5000` | Delay base do backoff de reconexão |
| `WA_RECONNECT_MAX_DELAY_MS` | `120000` | Delay máximo do backoff |
| `WA_RECONNECT_MAX_ATTEMPTS` | `20` | Tentativas máximas de reconexão |
| `WA_SHUTDOWN_TIMEOUT_MS` | `10000` | Timeout do shutdown gracioso |
| `WA_CREDS_DEBOUNCE_MS` | `1500` | Debounce da persistência de credenciais |
| `WA_DELETE_SESSION_TIMEOUT_MS` | `15000` | Timeout do script `db:delete-session` |
| `WA_DELETE_SESSION_REDIS_MAX_MS` | `60000` | Tempo máximo de limpeza no Redis ao deletar sessão |

#### Antiban

| Variável | Padrão (exemplo) | Descrição |
| --- | --- | --- |
| `WA_ANTIBAN_ENABLED` | `false` (Compose/Docker: `true`) | Ativa a proteção antiban no envio |
| `WA_ANTIBAN_PRESET` | — | `conservative` \| `moderate` \| `aggressive` \| `high-volume` |
| `WA_ANTIBAN_LOGGING` | `false` | Logs internos da lib antiban no console |
| `WA_ANTIBAN_STATE_DIR` | `data/antiban` | Persistência do warm-up |
| `WA_ANTIBAN_STATE_SAVE_MS` | `300000` | Intervalo para salvar o estado do antiban |
| `WA_ANTIBAN_AUTO_PAUSE_AT` | `high` | Nível de risco para pausa automática |
| `WA_ANTIBAN_MAX_PER_MINUTE` / `_PER_HOUR` / `_PER_DAY` | — | Limites de envio por janela |
| `WA_ANTIBAN_MIN_DELAY_MS` / `WA_ANTIBAN_MAX_DELAY_MS` | — | Delays entre envios |
| `WA_ANTIBAN_NEW_CHAT_DELAY_MS` | — | Delay extra para chat novo |
| `WA_ANTIBAN_MAX_IDENTICAL_MESSAGES` / `WA_ANTIBAN_IDENTICAL_WINDOW_MS` | — | Limite de mensagens idênticas por janela |
| `WA_ANTIBAN_BURST_ALLOWANCE` | — | Tolerância a rajadas |
| `WA_ANTIBAN_WARMUP_DAYS` / `_DAY1_LIMIT` / `_GROWTH_FACTOR` | — | Curva de warm-up |
| `WA_ANTIBAN_INACTIVITY_THRESHOLD_HOURS` | — | Limiar de inatividade |
| `WA_ANTIBAN_GROUP_PROFILES_ENABLED` / `WA_ANTIBAN_GROUP_MULTIPLIER` | — | Perfis e multiplicador para grupos |
| `WA_ANTIBAN_DEAF_SESSION_ENABLED` | `true` | Detector de sessão "surda" |
| `WA_ANTIBAN_DEAF_SESSION_TIMEOUT_MS` | `300000` | Tempo sem atividade para considerar surda |
| `WA_ANTIBAN_DEAF_SESSION_MIN_UPTIME_MS` | `120000` | Uptime mínimo antes de ativar o detector |
| `WA_ANTIBAN_DEAF_SESSION_AUTO_RECONNECT` | `true` | Reconectar automaticamente ao detectar sessão surda |
| `WA_ANTIBAN_JID_CANONICALIZER_ENABLED` | `true` | Canonicalização LID/PN de JIDs |
| `WA_ANTIBAN_LID_CANONICAL` | `pn` | Forma canônica: `pn` (recomendado) ou `lid` |
| `WA_ANTIBAN_LID_MAX_ENTRIES` | `10000` (lib) | Limite de mapeamentos em memória |
| `WA_ANTIBAN_GROUP_OP_GUARD_ENABLED` | `true` | Guard de operações administrativas de grupo |
| `WA_ANTIBAN_GROUP_ADD_MAX` / `_REMOVE_MAX` / `_CREATE_MAX` / `_INVITE_MAX` (+ janelas `_WINDOW_MS`) | — | Limites do guard por operação |
| `WA_ANTIBAN_LEGITIMACY_SIGNALS_ENABLED` | `true` | Sinais de legitimidade (pausas, read gaps, typos) |
| `WA_ANTIBAN_LEGITIMACY_TYPOS_ENABLED` / `_TYPO_PROBABILITY` | — | Typos controlados e probabilidade |
| `WA_ANTIBAN_LEGITIMACY_READ_GAPS_ENABLED` / `_TYPING_PAUSES_ENABLED` | — | Read gaps e pausas de digitação |
| `WA_ANTIBAN_INSTANCE_COORDINATOR_ENABLED` | automático se >1 conexão | Pool compartilhado multi-conexão/processo |
| `WA_ANTIBAN_INSTANCE_COORDINATOR_PATH` | `data/antiban/instance-pool.json` | Arquivo do pool compartilhado |
| `WA_ANTIBAN_INSTANCE_POOL_MAX_PER_MINUTE` / `_PER_HOUR` | — | Limites agregados do pool |
| `WA_ANTIBAN_METRICS_ENABLED` | `false` (Docker: `true`) | Endpoint Prometheus de métricas do antiban |
| `WA_ANTIBAN_METRICS_PORT` / `_HOST` / `_PATH` | `9108` / `0.0.0.0` / `/metrics` | Bind e caminho das métricas |

#### API REST e health

| Variável | Padrão (exemplo) | Descrição |
| --- | --- | --- |
| `WA_API_ENABLED` | `false` | Habilita o servidor HTTP da API REST |
| `WA_BOOTSTRAP_CONNECTIONS_ENABLED` | `true` | Se este processo gerencia sockets/conexões |
| `WA_API_HOST` / `WA_API_PORT` | `0.0.0.0` / `3000` | Bind da API |
| `WA_API_KEY` | — | Se definida, exige `Authorization: Bearer <chave>` |
| `WA_API_MEDIA_DIR` | `data/api-media` | Diretório de uploads via `POST /media` |
| `WA_API_MEDIA_MAX_BYTES` | `5242880` (5 MB) | Tamanho máximo por upload |
| `WA_HEALTH_ENABLED` | `true` | Healthcheck HTTP |
| `WA_HEALTH_HOST` / `WA_HEALTH_PORT` | `0.0.0.0` / `9109` | Bind do healthcheck |

#### Webhooks

| Variável | Padrão (exemplo) | Descrição |
| --- | --- | --- |
| `WA_WEBHOOK_SHARED_SECRET` | — | Segredo HMAC do ingress `POST /webhooks/connections`; habilita `POST /connections/:id/webhook/start` |
| `WA_WEBHOOK_MAX_BODY_BYTES` | `65536` | Limite do body do webhook de entrada |
| `WA_WEBHOOK_TIMESTAMP_TOLERANCE_MS` | `300000` | Janela de tolerância anti-replay |
| `WA_WEBHOOK_ALLOWED_TARGETS` | — | CSV de URLs permitidas; a URL cadastrada precisa existir exatamente na lista |
| `WA_WEBHOOK_RETRY_ENABLED` | `false` | Worker legado de retry (`webhook_deliveries`) |
| `WA_WEBHOOK_OUTBOX_ENABLED` | `false` | Worker/outbox de eventos administrativos |
| `WA_WEBHOOK_TIMEOUT_MS` | `5000` | Timeout por entrega |
| `WA_WEBHOOK_MAX_ATTEMPTS` | `2` | Tentativas máximas por entrega |
| `WA_WEBHOOK_OUTBOX_BATCH_SIZE` | `10` | Eventos por ciclo do worker de outbox |
| `WA_WEBHOOK_OUTBOX_RETRY_BASE_MS` | `10000` | Backoff base do outbox |
| `WA_WEBHOOK_OUTBOX_RETRY_MAX_MS` | `120000` | Backoff máximo do outbox |

#### Backfill

| Variável | Padrão (exemplo) | Descrição |
| --- | --- | --- |
| `WA_BACKFILL_INTERVAL_MS` | `300000` | Intervalo entre ciclos do worker |
| `WA_BACKFILL_ONCE` | `false` | Rodar uma única passada e encerrar |
| `WA_BACKFILL_BATCH_SIZE` | `100` | Tamanho do lote |
| `WA_BACKFILL_MAX_PASSES` | `5` | Máximo de passadas por ciclo |
| `WA_BACKFILL_MAX_FAILURES` | `3` | Falhas consecutivas máximas antes de encerrar (`0` desativa) |
| `WA_BACKFILL_FAILURE_BACKOFF_MS` | `120000` | Espera entre ciclos com falha |
| `WA_BACKFILL_LOG_SAMPLE` | `100` | Amostragem de logs do backfill |
| `WA_BACKFILL_GROUP_LOG_EVERY` / `_PARTICIPANT_LOG_EVERY` / `_MESSAGE_LOG_EVERY` | `100` / `500` / `5000` | Frequência de logs de progresso |

---

## Como executar

### Desenvolvimento local

```bash
npm run dev
```

Com `WA_API_ENABLED=true`, o mesmo processo expõe API e dashboard em `http://localhost:<WA_API_PORT>`. Com `WA_BOOTSTRAP_CONNECTIONS_ENABLED=true`, ele também gerencia os sockets WhatsApp em memória.

### Execução simples sem watch

```bash
npm run start
```

### Build e produção manual

```bash
npm run build
npm run start:prod
```

O build compila o TypeScript para `dist/` e copia o `dashboard.html` para `dist/api/`.

### Perfis separados

```bash
npm run build
npm run start:connections   # só sockets/conexões
npm run start:api-webhook   # só API, dashboard e workers de webhook
npm run start:stateless     # control-plane sem bootstrap de conexões
```

O perfil `api-webhook` aplica por padrão:

```env
WA_API_ENABLED=true
WA_BOOTSTRAP_CONNECTIONS_ENABLED=false
WA_WEBHOOK_RETRY_ENABLED=true
WA_WEBHOOK_OUTBOX_ENABLED=true
```

### Parear uma nova conta pelo terminal

```bash
npm run session:pair -- --connection loja2
```

Escaneie o QR exibido. Depois, reinicie o processo principal (ou o PM2) para o boot redescobrir a nova sessão via `auth_creds` — para esse fluxo dinâmico, deixe `WA_CONNECTION_IDS` ausente.

### Exemplos de topologia

#### 1. Uma conexão explícita

```env
WA_CONNECTION_ID=default
MYSQL_URL=mysql://user:pass@127.0.0.1:3306/zyra
WA_REDIS_URL=redis://127.0.0.1:6379
```

#### 2. Múltiplas conexões no mesmo processo

```env
WA_CONNECTION_IDS=default,loja1,loja2
MYSQL_URL=mysql://user:pass@127.0.0.1:3306/zyra
WA_REDIS_URL=redis://127.0.0.1:6379
```

O processo sobe todas as conexões listadas, com reconexão e isolamento por `connection_id`. Com mais de uma conexão, o instance coordinator do antiban é ligado automaticamente como fallback.

#### 3. Descoberta automática via `auth_creds`

```env
MYSQL_URL=mysql://user:pass@127.0.0.1:3306/zyra
WA_REDIS_URL=redis://127.0.0.1:6379
# WA_CONNECTION_IDS ausente
# WA_CONNECTION_ID apenas como fallback se nenhuma sessão for encontrada
```

#### 4. Control-plane separado (produção)

Um processo `zyra` (conexões) + um processo `zyra-api-webhook` (API/dashboard/webhooks) + um worker `zyra-backfill` — é exatamente a topologia do PM2 e do Docker Compose descritos abaixo.

---

## Comandos do bot

Os comandos são acionados no chat com o prefixo configurado (`WA_COMMAND_PREFIX`, padrão `!`). O runtime normaliza a mensagem, aplica moderação (antilink) antes da execução, impõe timeout e registra auditoria de cada comando. Comandos consomem o `CommandContext` (`ctx`) em vez do socket bruto — veja [`docs/README-COMMANDS.md`](docs/README-COMMANDS.md) para o contrato completo e como criar um comando novo.

### Gerais

| Comando | Descrição |
| --- | --- |
| `!menu` | Mostra os comandos disponíveis |
| `!ping` | Responde `pong` para verificar se o bot está ativo |

### Mídia e figurinhas

| Comando | Descrição |
| --- | --- |
| `!sticker` (aliases `!s`, `!st`) | Converte mídia (imagem/vídeo, própria ou citada) em figurinha; suporta template salvo e ajuda com `!s -h` |
| `!toimg` | Converte figurinha (WebP) para imagem PNG |
| `!togif` | Converte figurinha (WebP) para GIF |
| `!play` | Busca um áudio por nome ou URL e envia o MP3 no chat |
| `!playvid` | Busca um vídeo por nome ou URL e envia o MP4 no chat |

A fonte da mídia do sticker pode ser a própria mensagem, a mensagem citada, mensagens recentes em memória ou mídia baixada localmente e registrada no SQL. Templates e stickers gerados são persistidos para reuso.

### Administração de grupo

| Comando | Descrição |
| --- | --- |
| `!add` | Adiciona um ou mais participantes |
| `!kick` | Remove um ou mais participantes |
| `!ban` | Bane (remove) um ou mais participantes |
| `!promote` | Promove participantes a admin |
| `!demote` | Remove o cargo de admin de participantes |
| `!grupo` | Abre ou fecha o grupo para envio de mensagens |
| `!lock` | Trava ou destrava a edição das informações do grupo |
| `!assunto` | Atualiza o assunto (nome) do grupo |
| `!descricao` | Atualiza ou limpa a descrição do grupo |
| `!linkgrupo` | Mostra o link de convite atual |
| `!revogarlink` | Revoga o link atual e gera um novo |
| `!ephemeral` | Controla as mensagens temporárias do grupo |
| `!antilink` | Anti-link do grupo: `on`/`off`, `allow add\|remove\|list` e `invite on\|off` |
| `!welcome` | Boas-vindas do grupo: `on`/`off`, `text`, `media`, `status` |

### Antilink em detalhe

O antilink não é só um toggle de comando: ele é imposto dentro do processor, antes da execução de qualquer comando.

- A configuração por grupo (ativado, domínios permitidos, exceção do próprio convite) persiste com fallback em camadas: MySQL (`group_config`) → Redis → arquivo local `.zyra-data/group-features.json`;
- Quando ativo, o processor inspeciona o texto em busca de links, ignora domínios aprovados e, opcionalmente, o link de convite do próprio grupo;
- Violações resultam em remoção do participante, tentativa de remoção em cascata nos grupos da comunidade vinculada e exclusão das mensagens recentes do remetente.

---

## API REST

A API REST é o plano de controle do Zyra: gerencia instâncias/conexões, envia mensagens, administra grupos, cadastra webhooks e expõe dados auditados. O guia completo, com payloads e respostas, está em [`docs/README-API.md`](docs/README-API.md); há também uma [coleção Postman](docs/zyra-api.postman_collection.json) pronta para importar.

### Base, dashboard e autenticação

Habilite a API no `.env`:

```env
WA_API_ENABLED=true
WA_API_HOST=0.0.0.0
WA_API_PORT=3000
WA_API_KEY=sua-chave-secreta
```

Base local: `http://localhost:3000` · Dashboard: `http://localhost:3000/dashboard`

Quando `WA_API_KEY` estiver definida, os endpoints protegidos exigem:

```http
Authorization: Bearer sua-chave-secreta
```

Exceções:

- `GET /health/*` — health checks operacionais;
- `POST /webhooks/connections` — ingress de comandos com autenticação HMAC própria.

> **Nunca exponha a API sem `WA_API_KEY`** em rede pública. Prefira bind em `127.0.0.1` atrás de um proxy reverso com TLS.

### Endpoints

#### Sistema e saúde

| Método | Rota | Uso |
| --- | --- | --- |
| `GET` | `/` ou `/dashboard` | Interface web (conexões, QR, mensagens, webhooks) |
| `GET` | `/system/runtime` | Perfil do processo (`full`, `connections-only`, `api-webhook`, `stateless`) e capacidades |
| `GET` | `/health/live` | Liveness para orquestradores |
| `GET` | `/health/ready` | Readiness de MySQL, Redis e control-plane |
| `GET` | `/health/connections` | Resumo de estados por `connection_id` |

#### Conexões / instâncias

| Método | Rota | Uso |
| --- | --- | --- |
| `POST` | `/connections` | Criar instância |
| `GET` | `/connections` | Listar instâncias |
| `GET` | `/connections/:id` | Detalhar instância |
| `PATCH` | `/connections/:id` | Atualizar label |
| `DELETE` | `/connections/:id` | Deletar instância (soft) |
| `DELETE` | `/connections/:id/hard` | Hard delete da instância e dos dados da sessão |
| `POST` | `/connections/:id/connect` | Iniciar conexão no processo atual (gera QR) |
| `POST` | `/connections/:id/disconnect` | Desconectar instância |
| `POST` | `/connections/:id/pause` | Pausar instância |
| `POST` | `/connections/:id/resume` | Retomar instância pausada |
| `POST` | `/connections/:id/restart` | Reiniciar conexão |
| `GET` | `/connections/:id/qr` | Ler o QR atual |
| `GET` | `/connections/:id/status` | Estado resumido (`created`, `connecting`, `qr`, `open`, `closed`, `error`) |
| `GET` | `/connections/:id/diagnostics` | Diagnóstico ampliado da conexão |
| `GET` | `/connections/:id/profile-picture` | Foto de perfil da conta conectada |
| `POST` | `/connections/:id/pairing/start` | Iniciar pairing remoto |
| `GET` | `/connections/:id/pairing` | Consultar estado do pairing |
| `POST` | `/connections/:id/pairing/cancel` | Cancelar pairing |
| `POST` | `/connections/:id/webhook/start` | Iniciar conexão via ingress HMAC (requer `WA_WEBHOOK_SHARED_SECRET`) |
| `GET` | `/connections/:id/events` | Eventos administrativos da conexão |
| `GET` | `/connections/:id/commands` | Comandos webhook da conexão |
| `GET` | `/connections/commands/:commandId` | Detalhe de um comando webhook |

#### Mensagens e mídia

| Método | Rota | Uso |
| --- | --- | --- |
| `POST` | `/connections/:id/messages/send` | Enviar texto, mídia ou payload Baileys bruto (idempotente) |
| `GET` | `/connections/:id/messages` | Histórico de mensagens enviadas pela API |
| `GET` | `/connections/:id/messages/:messageId` | Status de uma mensagem enviada pela API |
| `POST` | `/media` | Upload de mídia (JSON/base64) para reutilizar via `mediaId` |

#### Grupos

| Método | Rota | Uso |
| --- | --- | --- |
| `GET` | `/connections/:id/groups` | Listar grupos da instância |
| `POST` | `/connections/:id/groups/:groupJid/admin` | Ações administrativas em grupo |

#### Dados auditados

Consultas somente-leitura sobre o que foi persistido (requerem MySQL):

| Método | Rota | Uso |
| --- | --- | --- |
| `GET` | `/data/chats` | Chats auditados |
| `GET` | `/data/contacts` | Contatos e identidades |
| `GET` | `/data/groups` | Grupos e participantes |
| `GET` | `/data/messages` | Mensagens persistidas |
| `GET` | `/data/events` | Eventos registrados |
| `GET` | `/data/commands` | Logs de comandos executados |
| `GET` | `/data/audit` | Trilha de auditoria |
| `GET` | `/data/antiban` | Dados/métricas do antiban |

#### Webhooks (gerenciamento)

| Método | Rota | Uso |
| --- | --- | --- |
| `POST` | `/connections/:id/webhooks` | Criar webhook da instância |
| `GET`/`PATCH`/`DELETE` | `/connections/:id/webhooks/:webhookId` | Consultar, atualizar ou deletar webhook da instância |
| `GET` | `/connections/:id/webhooks/:webhookId/deliveries` | Histórico de entregas |
| `POST` | `/connections/:id/webhooks/:webhookId/deliveries/:deliveryId/retry` | Retentar uma entrega manualmente |
| `POST` | `/webhooks` | Criar webhook global (todas as instâncias) |
| `GET`/`PATCH`/`DELETE` | `/webhooks/:webhookId` | Consultar, atualizar ou deletar webhook global |
| `GET` | `/webhooks/:webhookId/deliveries` | Histórico de entregas do webhook global |
| `POST` | `/webhooks/:webhookId/deliveries/:deliveryId/retry` | Retentar entrega do webhook global |
| `POST` | `/webhooks/connections` | Ingress de comandos administrativos assinados por HMAC |

### Fluxo de conexão via API

```bash
BASE="http://localhost:3000"
TOKEN="sua-chave-secreta"
ID="minha-sessao"

curl -s -X POST "$BASE/connections" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d "{\"connectionId\":\"$ID\",\"label\":\"Bot Principal\"}"

curl -s -X POST "$BASE/connections/$ID/connect" \
  -H "Authorization: Bearer $TOKEN"

curl -s "$BASE/connections/$ID/qr" \
  -H "Authorization: Bearer $TOKEN"

curl -s "$BASE/connections/$ID/status" \
  -H "Authorization: Bearer $TOKEN"
```

O QR pode ser lido pela API ou pelo dashboard. Depois que a conexão ficar `open`, envie mensagens.

### Envio de mensagens e idempotência

```bash
curl -s -X POST "$BASE/connections/$ID/messages/send" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Idempotency-Key: pedido-123" \
  -d '{
    "type": "text",
    "clientMessageId": "pedido-123",
    "to": "5511999999999@s.whatsapp.net",
    "text": "Olá! Mensagem enviada pela API."
  }'
```

- A idempotência aceita `clientMessageId` no body ou `Idempotency-Key` no header: repetir a mesma chave com o mesmo payload retorna o resultado já registrado e **evita envio duplicado**;
- Tipos atalho suportados incluem `text`, `image`, `video`, `audio`, `document`, `sticker`, `contacts`, `location`, `react`, `poll`, `event`, `forward` e `delete`, além de `type: "raw"` para payloads nativos do Baileys;
- JIDs: `5511999999999@s.whatsapp.net` (contatos), `120363000000000000@g.us` (grupos) e `status@broadcast` (status).

Histórico e status:

```bash
curl -s "$BASE/connections/$ID/messages?to=5511999999999@s.whatsapp.net&status=sent&limit=20" \
  -H "Authorization: Bearer $TOKEN"

curl -s "$BASE/connections/$ID/messages/pedido-123" \
  -H "Authorization: Bearer $TOKEN"
```

### Upload de mídia

Para enviar mídia sem depender de URL externa, faça upload em JSON/base64 e use o `mediaId` retornado:

```bash
curl -s -X POST "$BASE/media" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "fileName": "foto.png",
    "mimetype": "image/png",
    "base64": "iVBORw0KGgo..."
  }'

curl -s -X POST "$BASE/connections/$ID/messages/send" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "type": "image",
    "to": "5511999999999@s.whatsapp.net",
    "mediaId": "media_xxxxx",
    "caption": "Arquivo enviado via POST /media"
  }'
```

Os arquivos ficam em `WA_API_MEDIA_DIR`, respeitando `WA_API_MEDIA_MAX_BYTES` por upload.

### Modo API/Webhook separado do processo de conexões

Com `WA_BOOTSTRAP_CONNECTIONS_ENABLED=false`, o processo atende API, dashboard e webhooks, mas não controla sockets localmente. Nesse perfil:

- CRUD de `/connections` opera sobre o registro persistido;
- `connect`, `disconnect`, `restart` e pairing retornam `409`;
- `POST /connections/:id/webhook/start` é o caminho recomendado para pedir o início da sessão ao processo de conexões;
- `GET /system/runtime` mostra o perfil atual e as capacidades habilitadas.

No PM2/Compose, esse é o papel do processo/serviço `zyra-api-webhook` / `api-webhook`; o processo `zyra` fica responsável pelos sockets.

---

## Webhooks

O Zyra tem webhooks nos dois sentidos. O guia completo está em [`docs/README-WEBHOOKS.md`](docs/README-WEBHOOKS.md).

### Webhooks de saída (eventos → seu sistema)

Notificam sistemas externos quando eventos do WhatsApp ou do ciclo administrativo acontecem. Configure os destinos permitidos **antes** de cadastrar webhooks:

```env
WA_WEBHOOK_ALLOWED_TARGETS=https://seu-sistema.com/webhook,https://hooks.exemplo.com/zyra
WA_WEBHOOK_TIMEOUT_MS=10000
WA_WEBHOOK_MAX_ATTEMPTS=4
WA_WEBHOOK_RETRY_ENABLED=true
WA_WEBHOOK_OUTBOX_ENABLED=true
```

Por segurança (anti-SSRF), a URL enviada na API precisa existir **exatamente** em `WA_WEBHOOK_ALLOWED_TARGETS`.

Criar webhook para uma conexão:

```bash
curl -s -X POST "$BASE/connections/$ID/webhooks" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "url": "https://seu-sistema.com/webhook",
    "eventsFilter": ["messages.upsert", "connection.update"],
    "secret": "segredo-do-receptor"
  }'
```

Criar webhook global (todas as conexões):

```bash
curl -s -X POST "$BASE/webhooks" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "url": "https://hooks.exemplo.com/zyra",
    "eventsFilter": ["*"]
  }'
```

**Eventos suportados:** `connection.update`, `messages.upsert`, `messages.update`, `messages.delete`, `message-receipt.update`, `messages.reaction`, `groups.upsert`, `groups.update` e `group-participants.update`. O `eventsFilter` aceita eventos específicos, grupos (`connection`, `messages`, `groups`) ou `["*"]`.

**Envelope entregue ao receptor:**

```json
{
  "event": "messages.upsert",
  "connectionId": "minha-sessao",
  "timestamp": 1716768000000,
  "data": {}
}
```

**Assinatura:** quando o webhook tem `secret`, o Zyra envia `x-webhook-signature: sha256=<hmac-hex>`, calculado sobre o body bruto. Verifique a assinatura no receptor antes de confiar no payload.

**Entrega e retentativas:** timeout e tentativas são configuráveis (`WA_WEBHOOK_TIMEOUT_MS`, `WA_WEBHOOK_MAX_ATTEMPTS`); o worker legado processa `webhook_deliveries` e o outbox processa eventos administrativos com backoff exponencial limitado. O histórico de entregas e o retry manual estão disponíveis na API (ver tabela de endpoints).

### Webhook de entrada (comandos → Zyra)

`POST /webhooks/connections` recebe comandos administrativos assinados por HMAC. É útil para automações externas e também é usado internamente pelo dashboard e por `POST /connections/:id/webhook/start`.

```env
WA_WEBHOOK_SHARED_SECRET=troque-este-segredo
WA_WEBHOOK_MAX_BODY_BYTES=262144
WA_WEBHOOK_TIMESTAMP_TOLERANCE_MS=300000
```

Headers obrigatórios:

- `x-zyra-timestamp` — epoch em segundos ou milissegundos;
- `x-zyra-signature` — HMAC SHA-256 de `${timestamp}.${rawBody}`;
- `x-zyra-delivery-id` — ID único da entrega no sistema chamador (deduplicação).

Payload base:

```json
{
  "event": "connection.command",
  "version": "2026-05-27",
  "command_id": "uuid-unico",
  "sent_at": "2026-05-29T18:00:00.000Z",
  "connection": {
    "id": "minha-sessao",
    "display_name": "Bot Principal"
  },
  "action": {
    "type": "start",
    "reason": "motivo-opcional"
  },
  "options": {
    "force": false
  }
}
```

Ações aceitas (`action.type`): `register`, `start`, `reconnect`, `disconnect`, `pause`, `resume`, `delete_soft`, `delete_hard`, `sync_status`, `pairing_start` e `pairing_cancel`.

Para iniciar sem montar a assinatura manualmente, use o endpoint protegido por Bearer:

```bash
curl -s -X POST "$BASE/connections/$ID/webhook/start" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"label":"Bot Principal"}'
```

Ele exige `WA_WEBHOOK_SHARED_SECRET`, cria ou atualiza a conexão e despacha internamente um comando `start` assinado para `/webhooks/connections`.

## Dashboard web

Com a API habilitada, o dashboard fica em `/dashboard` (a raiz `/` também o serve). É uma página única (`src/api/dashboard.html`, copiada para `dist/api/` no build) para operar sem terminal:

- listar e criar conexões/instâncias;
- iniciar conexão e escanear o QR;
- acompanhar status das sessões;
- enviar mensagens de teste;
- gerenciar webhooks.

O dashboard usa a mesma API REST e respeita a `WA_API_KEY` quando definida.

---

## Docker

O repositório inclui `Dockerfile` multi-stage (Node 20 Alpine, usuário não-root `zyra`, volume `/app/data`, portas `3000` API, `9108` métricas antiban e `9109` health) e `docker-compose.yml` com cinco serviços:

| Serviço | Papel | Comando |
| --- | --- | --- |
| `zyra` | Processo de conexões/sockets | `npm run start:connections` |
| `api-webhook` | API REST, dashboard e workers de webhook (sem sockets) | `npm run start:api-webhook` |
| `backfill` | Worker contínuo de backfill | `node dist/core/db/backfill.js` |
| `mysql` | MySQL 8.0 com healthcheck | imagem `mysql:8.0` |
| `redis` | Redis 7 com healthcheck | imagem `redis:7-alpine` |

### Build da imagem

```bash
DOCKER_BUILDKIT=1 docker build -t zyra:local .
```

### Subir a stack

```bash
cp .env.example .env
docker compose up -d --build
```

### Logs, status e parada

```bash
docker compose ps
docker compose logs -f zyra
docker compose logs -f api-webhook
docker compose logs -f backfill
docker compose down
```

### Observações

- Sessões e mídias persistem no volume `zyra-data`; banco e cache têm volumes próprios (`mysql-data`, `redis-data`);
- A API e o dashboard ficam em `http://localhost:3000` pelo serviço `api-webhook`;
- O serviço `zyra` sobe uma sessão com `WA_CONNECTION_ID` ou várias com `WA_CONNECTION_IDS` (defina no `.env`); sem a lista, pode descobrir conexões em `auth_creds`;
- O `api-webhook` roda com `WA_BOOTSTRAP_CONNECTIONS_ENABLED=false`;
- Na imagem, antiban e métricas vêm habilitados por padrão (`WA_ANTIBAN_ENABLED=true`, `WA_ANTIBAN_METRICS_ENABLED=true` na porta `9108`); no Compose, as métricas do serviço `zyra` vêm desligadas e podem ser ligadas no `.env`/override;
- O Compose traz um perfil leve de MySQL/SQL store (pool pequeno, logs SQL detalhados desligados) — ajuste conforme a carga;
- **Troque as senhas padrão do MySQL do Compose** (`rootpassword`/`zyra`) antes de qualquer uso fora de desenvolvimento local, e defina `WA_API_KEY` e `WA_WEBHOOK_SHARED_SECRET` fortes.

## Produção com PM2

Sem containers, o `ecosystem.config.cjs` sobe três processos:

| Processo | Script | Papel | Porta da API |
| --- | --- | --- | --- |
| `zyra` | `dist/index.js` | Conexões/sockets (bootstrap habilitado) | `127.0.0.1:3021` |
| `zyra-api-webhook` | `dist/index.js` | Control-plane HTTP, dashboard e workers de webhook | `127.0.0.1:3020` |
| `zyra-backfill` | `dist/core/db/backfill.js` | Worker contínuo de backfill | — |

Todos com `autorestart` e `max_memory_restart` de 5 GB. As portas são sobrescritas no ecossistema para evitar conflito com serviços que já usam `3000`; demais valores vêm do `.env`.

```bash
npm run pm2:start            # build + sobe zyra e zyra-api-webhook
npm run pm2:start:backfill   # build + sobe o backfill
npm run pm2:logs
npm run pm2:restart
npm run pm2:restart:backfill
npm run pm2:stop
npm run pm2:delete
```

Fluxo recomendado para manter o serviço persistente no servidor:

```bash
npm run pm2:start
npm run pm2:start:backfill
npm run pm2:save
npm run pm2:startup
```

Notas operacionais:

- O processo `zyra` pode manter múltiplas sessões ativas ao mesmo tempo;
- Prefira `WA_CONNECTION_IDS` para controle explícito do conjunto de sessões, ou descoberta via MySQL quando `auth_creds` for a fonte de verdade;
- Para parear uma nova conta via QR no terminal: `npm run session:pair -- --connection <id>`; depois reinicie o PM2 para o boot redescobrir a sessão;
- Logs e métricas representam o runtime agregado do processo, com snapshots por `connection_id`.

---

## Banco de dados e manutenção

Scripts utilitários (todos via `tsx`, sem precisar de build):

```bash
npm run db:init                          # cria/atualiza o schema MySQL
npm run db:verify                        # verifica integridade e contagens
npm run db:delete-session -- --connection loja2   # remove os dados persistidos da sessão (MySQL/Redis)
npm run db:backfill                      # worker de backfill
npm run db:repair-group-participants     # repara dados de participantes de grupo
npm run db:nulls                         # relatório de nulos/inconsistências
```

### Modelo de dados (visão geral)

O MySQL guarda, sempre isolado por `connection_id`:

- **Auth**: credenciais (`auth_creds`) e chaves Signal;
- **Domínio**: chats, contatos, grupos e participantes, labels, blocklist, newsletters (snapshot, participantes, eventos);
- **Mensagens e mídia**: mensagens com payload bruto + colunas derivadas, metadados de mídia baixada, stickers e templates;
- **Identidade**: `users`, `user_identifiers`, `user_aliases`, `lid_mappings`;
- **Auditoria**: `events_log`, `message_events`, logs de comandos, falhas de mensagem, sessões do bot;
- **Operação**: configuração por grupo, checkpoints do backfill (`backfill_checkpoints`), webhooks e entregas, outbox administrativo.

O desenho tolera que parte dos dados derivados seja completada de forma assíncrona pelo backfill. Detalhes em [`docs/README-COMMANDS.md`](docs/README-COMMANDS.md) e na [wiki de Banco de Dados](docs/wiki/Banco-de-Dados.md).

### Backfill

O backfill é parte importante da arquitetura operacional — um worker de manutenção de longa duração, não um script descartável. Ele:

- preenche colunas derivadas e relacionamentos após evolução de schema ou gravações parciais;
- reconcilia identidades e completa vínculos de usuários, display names, grupos/chats, labels, eventos de newsletter, metadados de mídia e referências de eventos;
- mantém checkpoints por etapa em `backfill_checkpoints`, então pode ser interrompido e retomado;
- roda continuamente em produção (PM2/Compose) ou uma única vez:

```bash
WA_BACKFILL_ONCE=true npm run db:backfill
```

Falhas consecutivas, backoff, tamanho de lote e passadas por ciclo são configuráveis (ver [variáveis de backfill](#backfill-1)).

---

## Scripts disponíveis

| Script | Comando | Descrição |
| --- | --- | --- |
| `npm run dev` | `tsx watch src/index.ts` | Desenvolvimento com watch |
| `npm run start` | `tsx src/index.ts` | Executa o entrypoint TypeScript uma vez |
| `npm run build` | `tsc` + copia dashboard | Compila para `dist/` |
| `npm run start:prod` | `node dist/index.js` | Produção a partir do build |
| `npm run start:connections` | launcher `connections-only` | Só sockets/conexões |
| `npm run start:api-webhook` | launcher `api-webhook` | Só API/dashboard/workers de webhook |
| `npm run start:stateless` | launcher `stateless` | Control-plane sem bootstrap |
| `npm run session:pair` | `tsx src/core/connection/pair.ts` | Pareia uma conta via QR no terminal |
| `npm run db:init` | `tsx src/core/db/init.ts` | Cria/atualiza o schema MySQL |
| `npm run db:verify` | `tsx src/core/db/verify.ts` | Verifica integridade/contagens |
| `npm run db:delete-session` | `tsx src/core/db/delete-session.ts` | Remove dados persistidos de uma sessão |
| `npm run db:backfill` | `tsx src/core/db/backfill.ts` | Worker de backfill |
| `npm run db:repair-group-participants` | `tsx src/core/db/repair-group-participants.ts` | Repara participantes de grupo |
| `npm run db:nulls` | `tsx src/core/db/null-report.ts` | Relatório de nulos/inconsistências |
| `npm run typecheck` | `tsc --noEmit` + Vitest typecheck | Checagem de tipos do código e dos testes |
| `npm run lint` / `lint:fix` | ESLint | Lint (com autofix na variante `:fix`) |
| `npm test` | `vitest run` | Suíte completa, uma passada |
| `npm run test:watch` | `vitest` | Testes em watch |
| `npm run pm2:start` | build + PM2 | Sobe `zyra` e `zyra-api-webhook` |
| `npm run pm2:start:backfill` | build + PM2 | Sobe `zyra-backfill` |
| `npm run pm2:restart` / `pm2:restart:backfill` | build + PM2 | Reinicia os processos |
| `npm run pm2:logs` | `pm2 logs` | Logs dos três processos |
| `npm run pm2:stop` / `pm2:delete` | PM2 | Para/remove os processos |
| `npm run pm2:save` / `pm2:startup` | PM2 | Persistência e boot com o sistema |

> O `postinstall` executa `patch-package`, aplicando patches locais de dependências quando existirem.

## Testes, qualidade e CI

### Rodar localmente

```bash
npm run typecheck
npm run lint
npm run build
npm test
```

Testes específicos:

```bash
npx vitest run tests/router.test.ts
npx vitest run tests/router.test.ts -t "nome do teste"
npx vitest watch tests/router.test.ts
```

A suíte é ampla e organizada por subsistema (56 arquivos em `tests/`): auth (MySQL/Redis/disco), router e runtime de comandos, registro de eventos, stores (Baileys/Redis/SQL/cache), API (conexões, mensagens, grupos, webhooks, health), webhooks (entrega, dispatcher, store, validação de URL), antiban e métricas, stickers/mídia, history sync, backfill/outbox e fixtures de queries SQL em `tests/queries/`.

Ao mexer em store/eventos/auth, rode primeiro o arquivo de teste do subsistema mais próximo e depois a suíte completa se a mudança for ampla.

### O que a CI executa

| Workflow | Gatilho | O que faz |
| --- | --- | --- |
| `test.yml` (Tests) | push/PR na `master` | Matriz Node 20.x/22.x: `npm ci` → `typecheck` → `lint` → `build` → `test`; depois build da imagem Docker |
| `codeql.yml` (CodeQL Analysis) | push/PR na `master` + semanal | Análise estática de segurança |
| `publish-npm.yml` | release/tag | Publica `@kaikybrofc/zyra` no npm |
| `publish-github-packages.yml` | release/tag | Publica no GitHub Packages |
| `wiki-agent-dispatch.yml` (Wiki Auto Sync) | push na `master` + semanal | Sincroniza a wiki do projeto |
| `summary.yml` | novas issues | Resume issues automaticamente |

Se a alteração for ampla, a sequência da CI é o melhor smoke test local.

## Observabilidade

Observabilidade é um subsistema embutido, não apenas `console.log`:

- **Logs estruturados** (Winston): console colorizado e legível; arquivos JSON com rotação diária em `logs/` — `aplicacao-YYYY-MM-DD.log` (20 MB, 14 dias) e `erro-YYYY-MM-DD.log` (20 MB, 30 dias). Nível via `LOG_LEVEL`;
- **Logs do Baileys** adaptados para o logger da aplicação (`src/observability/baileys-logger.ts`);
- **Auditoria em banco**: execuções de comandos, falhas de mensagem, sessões do bot e classes de eventos persistidas no MySQL para troubleshooting;
- **Health checks HTTP** (`WA_HEALTH_ENABLED`, porta padrão `9109`) e endpoints `/health/live`, `/health/ready`, `/health/connections` na API;
- **Métricas Prometheus do antiban** em endpoint próprio (porta padrão `9108`, `/metrics`), separadas do health;
- **Perfil de runtime** consultável em `GET /system/runtime` e dados operacionais em `/data/*`.

## Segurança

- **API**: defina sempre `WA_API_KEY` fora de ambiente local; prefira bind em `127.0.0.1` atrás de proxy reverso com TLS;
- **Webhooks de saída**: destinos restritos à allowlist `WA_WEBHOOK_ALLOWED_TARGETS` (comparação exata, anti-SSRF) e assinatura HMAC opcional por webhook;
- **Webhook de entrada**: HMAC SHA-256 com timestamp e tolerância anti-replay, limite de tamanho de body e deduplicação por delivery ID;
- **Segredos**: nunca commite `.env`, credenciais de sessão (`data/auth`), estado do antiban ou mídias baixadas; troque todas as senhas padrão do Compose em produção;
- **Sessões**: credenciais e chaves Signal são sensíveis — proteja MySQL, Redis e o volume `zyra-data` como segredos;
- **Dependências**: o projeto usa `overrides` no `package.json` para forçar versões corrigidas de dependências transitivas e é monitorado por alertas de segurança do GitHub e CodeQL;
- **Uso responsável**: respeite os termos do WhatsApp e a legislação aplicável; o antiban não autoriza spam nem abuso (ver [Aviso legal](#aviso-legal)).

Encontrou uma vulnerabilidade? Abra uma issue privada/relato de segurança no GitHub em vez de expor detalhes publicamente.

---

## Troubleshooting e FAQ

Diagnóstico recomendado, nesta ordem:

```bash
npm run build
npm run db:verify
npm run pm2:logs        # ou: docker compose logs -f zyra
```

Depois verifique logs estruturados, conectividade com MySQL/Redis, estado do backfill e a configuração ativa (`WA_CONNECTION_ID(S)`, prefixo, métricas, health). O runbook completo está em [docs/wiki/Troubleshooting.md](docs/wiki/Troubleshooting.md).

### A sessão não estabiliza ou reconecta sem parar

- Confira se `WA_CONNECTION_ID` está correto e não conflita com outra instância/processo usando a mesma sessão;
- Verifique a disponibilidade do backend de auth (MySQL/Redis/disco) e a conectividade com ambos;
- Olhe os logs de `connection.update` e os parâmetros de backoff (`WA_RECONNECT_*`);
- Políticas antiban agressivas ou conta restrita também causam instabilidade.

### O comando não responde

- Confira o prefixo (`WA_COMMAND_PREFIX`, padrão `!`) e se a mensagem chegou como `messages.upsert` do tipo `notify`;
- Verifique saturação da fila do chat e o timeout de execução (`WA_COMMAND_TIMEOUT_MS`);
- Procure erros no processor/runtime e, em grupo, valide o papel do executor (admin/comum);
- `WA_ACCEPT_OWN_MESSAGES=false` faz o bot ignorar mensagens da própria conta.

### O QR não aparece ou expira

- Confirme `WA_PRINT_QR=true` (terminal) ou leia `GET /connections/:id/qr` / dashboard;
- Garanta que o processo de conexões está rodando — no perfil `api-webhook`, `connect` retorna `409` e o início deve ser via `POST /connections/:id/webhook/start`;
- QRs expiram rápido: gere um novo com `connect`/`restart` e escaneie em seguida.

### A API retorna 401/403 ou 409

- `401/403`: falta o header `Authorization: Bearer <WA_API_KEY>` ou a chave está errada;
- `409`: operação de socket chamada em processo sem bootstrap de conexões (perfil `api-webhook`/`stateless`) — use o fluxo de webhook ou chame o processo de conexões.

### Webhook de saída não é entregue

- A URL precisa existir **exatamente** em `WA_WEBHOOK_ALLOWED_TARGETS`;
- Confira `WA_WEBHOOK_RETRY_ENABLED`/`WA_WEBHOOK_OUTBOX_ENABLED`, timeout e tentativas;
- Consulte o histórico de entregas na API e tente o retry manual da entrega.

### Webhook de entrada retorna erro de assinatura

- A assinatura é HMAC SHA-256 de `${timestamp}.${rawBody}` com `WA_WEBHOOK_SHARED_SECRET` — assine o body **bruto**, sem re-serializar o JSON;
- Confira os headers `x-zyra-timestamp`, `x-zyra-signature` e `x-zyra-delivery-id` e a tolerância de timestamp (relógio do chamador).

### Preciso de MySQL e Redis para rodar?

Não para testar: sem eles, auth e estado ficam em disco/memória. Para produção, auditoria, multi-instância e descoberta automática de conexões, MySQL é fortemente recomendado; Redis melhora o cache quente e a performance da store.

### Posso rodar várias contas ao mesmo tempo?

Sim. Use `WA_CONNECTION_IDS=default,loja1,loja2` no mesmo processo ou descoberta automática via `auth_creds`, sempre com isolamento por `connection_id`.

### Como atualizo o projeto?

```bash
git pull
npm ci
npm run db:init
npm run build
npm run pm2:restart   # ou: docker compose up -d --build
```

O `db:init` é idempotente e o backfill completa dados derivados após evoluções de schema.

---

## Contribuição

Contribuições são bem-vindas. Para manter a qualidade do projeto:

1. Faça um fork e crie uma branch descritiva (`feat/...`, `fix/...`, `docs/...`, `chore/...`);
2. Preserve o isolamento por `connection_id` em qualquer recurso novo — nada deve assumir uma única sessão global;
3. Comandos novos devem usar o `CommandContext` (`ctx`) em vez do socket bruto e ser registrados em `src/commands/index.ts`;
4. Ao adicionar colunas/tabelas derivadas, pense também no caminho de backfill, não só na escrita ao vivo;
5. Adicione ou ajuste testes do subsistema afetado em `tests/`;
6. Rode a sequência da CI localmente antes de abrir o PR:

```bash
npm ci
npm run typecheck
npm run lint
npm run build
npm test
```

7. Descreva no PR o que mudou, por quê e como validar (incl. impacto em sessão/migração, se houver).

Leia também o [Código de Conduta](CODE_OF_CONDUCT.md). O arquivo [`CLAUDE.md`](CLAUDE.md) traz um guia de arquitetura detalhado, útil para humanos e agentes de IA trabalhando no repositório.

## Documentação complementar

### Wiki do projeto (espelhada em `docs/wiki/`)

- [Home da Wiki](docs/wiki/Home.md)
- [Instalação](docs/wiki/Instalação.md)
- [Configuração](docs/wiki/Configuração.md)
- [Comandos](docs/wiki/Comandos.md) e [Referência de Comandos](docs/wiki/Comandos-Referencia.md)
- [Eventos](docs/wiki/Eventos.md)
- [API e Webhooks](docs/wiki/API-e-Webhooks.md)
- [Banco de Dados](docs/wiki/Banco-de-Dados.md)
- [Persistência](docs/wiki/Persistência.md)
- [Backfill](docs/wiki/Backfill.md)
- [Produção](docs/wiki/Produção.md)
- [Troubleshooting](docs/wiki/Troubleshooting.md)

### Guias técnicos

- [Guia da API REST — endpoints, payloads e fluxo completo](docs/README-API.md)
- [Guia de Webhooks — filtros, assinaturas e retentativas](docs/README-WEBHOOKS.md)
- [Arquitetura de comandos e modelo de dados](docs/README-COMMANDS.md)
- [Exemplos de payloads de eventos do Baileys](src/events/events.md)
- [Coleção Postman da API](docs/zyra-api.postman_collection.json)
- [Relatório de gerenciamento de conexões via webhook](docs/RELATORIO-WEBHOOK-GERENCIAMENTO-CONEXOES.md)
- [Guia de arquitetura para devs/agentes](CLAUDE.md)

## Contribuidores

- **@kaikybrofc** — mantenedor do projeto
- **@grazionale** — apoio no sistema de API
- **@kobie3717** — integração do `baileys-antiban`

## Licença

Este projeto está licenciado sob a **MIT License**.

Consulte [LICENSE](LICENSE) para detalhes.
