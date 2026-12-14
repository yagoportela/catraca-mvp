# Catraca

MVP de venda de ingressos para eventos pequenos: shows em bar, workshops e meetups. Este repositório implementa as features em waves; no estado atual, a **F01 — foundation-events (Wave 1)** está implementada e os gates estão verdes. A feature ainda **não** foi marcada como `done`: falta a avaliação independente.

## Como rodar

Pré-requisitos:

- Linux, macOS ou WSL.
- Docker com `docker compose` ou Podman com `podman compose`.
- `bash`, `curl` e `git`.
- Node.js LTS (24) é útil para desenvolvimento local, mas o produto roda dentro do Compose.

```bash
./scripts/up.sh      # sobe PostgreSQL 16 + app, aplica migrations, executa a seed e espera /health/ready
./scripts/down.sh    # derruba app e banco do projeto (idempotente; preserva o volume)
./scripts/gates.sh   # typecheck + testes unitários + testes de integração em banco descartável
```

`up.sh` cria `.env` a partir de `.env.example` se necessário. O endereço padrão é `http://localhost:3000`.

## Endereços

| Nome | Endereço |
|---|---|
| `$WEB` | `http://localhost:3000` |
| `$API` | `http://localhost:3000/api/partner` — contrato fixo previsto para a F03; ainda não implementado na F01 |
| Health | `http://localhost:3000/health` e `http://localhost:3000/health/ready` |

Na F01 existem a home, cadastro/login/logout de participante, login de organizador, lista de eventos do organizador, criação/edição/publicação e a página de gestão em `/organizer/events/:id`. A vitrine, “Meus ingressos”, a API de parceiros, o check-in, o painel e o cancelamento entram nas waves seguintes.

## Credenciais da seed

A seed é idempotente: pode ser executada em toda subida e novamente sem duplicar contas. Organizadores não se cadastram pelo produto.

| Papel | E-mail | Senha |
|---|---|---|
| Organizador A | `organizador.a@catraca.local` | `catraca123` |
| Organizador B | `organizador.b@catraca.local` | `catraca123` |
| Participante | `participante@catraca.local` | `catraca123` |

Chave de parceiro: `catraca-partner-key` (também em `.env.example`). Não há chave real de pagamento; o gateway será simulado na F02.

## Mapa dos artefatos

| Caminho | Conteúdo |
|---|---|
| `AGENTS.md` | Porta de entrada dos agentes, stack, comandos, regras e mapa. |
| `docs/brief.md` | Brief normativo da fundadora (R01–R13 e Fluxo do avaliador). |
| `docs/prd.md` | PRD com features, Provides/Consumes, grafo, waves, AC-* e XF-*. |
| `docs/features/F01-foundation-events/` | `spec.md`, `plan.md` e `contract.md` da F01. |
| `docs/features/F02-purchase-gateway/` | Artefatos de planejamento da F02. |
| `docs/features/F03-partner-api/` | Artefatos de planejamento da F03. |
| `docs/features/F04-checkin-dashboard/` | Artefatos de planejamento da F04. |
| `docs/features/F05-event-cancellation/` | Artefatos de planejamento da F05. |
| `reports/` | Relatórios independentes `eval-NNN.md`; ainda não há relatório da F01 (ver `reports/README.md`). |
| `project-state.json` | Memória do projeto: status e relatório mais recente por feature. |
| `scripts/up.sh`, `scripts/down.sh`, `scripts/gates.sh` | Harness oficial. |
| `compose.yml` | PostgreSQL 16 (`db`) e app (`app`). Volume nomeado `catraca_pgdata`. |
| `Dockerfile` | Imagem Node.js LTS do app. |
| `.env.example` | Variáveis públicas de exemplo, incluindo `GATEWAY_DELAY_SCALE=1`. |
| `migrations/001_init.sql` | Schema base versionado: usuários, sessões, chave de parceiro, eventos e ingressos. |
| `seeds/README.md` | Localização e regras da seed idempotente (implementação em `src/seed.ts`). |
| `src/` | Aplicação Fastify/TypeScript/EJS, incluindo `src/seed.ts` (seed idempotente). |
| `tests/` | Testes unitários e de integração executados pelos gates. |

## Decisões de arquitetura

- **Stack:** Node.js LTS, TypeScript `strict`, Fastify, EJS renderizado no servidor e `pg` com SQL explícito. Não há SPA, ORM ou framework de front-end.
- **Banco e subida:** PostgreSQL 16 como serviço `db` do `compose.yml`; o app roda no mesmo Compose. O entrypoint executa migrations, seed e só então abre a porta.
- **Migrations:** runner SQL próprio, forward-only, com advisory lock e checksum em `schema_migrations`. Migration alterada depois de aplicada aborta a subida.
- **Sessão:** token opaco aleatório de 32 bytes; o banco guarda apenas SHA-256. Cookie `catraca_session` com `HttpOnly`, `SameSite=Lax`, `Path=/` e 7 dias.
- **Senha:** `scrypt` (`N=16384`, `r=8`, `p=1`) com salt aleatório e comparação em tempo constante.
- **R03 (piso de lotação):** a edição roda em transação, trava a linha do evento com `SELECT ... FOR UPDATE`, conta `tickets` com status `pending` e `confirmed` e rejeita lotação abaixo do ocupado. Editar preço não toca em `tickets.price_paid_cents`.
- **R13 (isolamento):** toda leitura/escrita de organizador filtra por `organizer_id` da sessão. Evento alheio ou inexistente responde 404 sem dados; participante recebe 403; visitante é enviado ao login.
- **R07 (concorrência):** pertence à F02. O schema de `tickets` e o índice `(event_id, status)` já nascem na F01 para que o motor de compra use o lock da linha do evento.
- **Gateway:** pertence à F02. O ambiente já fixa `GATEWAY_DELAY_SCALE=1`; nenhuma chave real é usada.
- **Avaliação independente:** quem implementou não avalia. A F01 será avaliada por um agente separado contra `docs/features/F01-foundation-events/contract.md`; o relatório gerado em `reports/` é imutável após o commit.

## Testes

`./scripts/gates.sh`:

1. detecta `docker compose` ou `podman compose`;
2. sobe o `db` se necessário;
3. cria o banco descartável `catraca_test`;
4. compila a imagem do app;
5. roda `npm run typecheck` e `npm test` dentro do container;
6. derruba o banco de teste e o serviço efêmero ao final.

A suíte cobre parsers de preço/data/lotação, hash de senha, sessão, guards, migrations/seed, cadastro/login/logout, criação/edição/publicação de eventos, R13, piso de lotação, preço histórico, constraints do schema e concorrência de publicação/cadastro. Os testes de integração usam `TEST_DATABASE_URL` e só rodam no banco descartável.

## Desenvolvimento local

```bash
npm ci
npm run typecheck
npm run build
npm run test        # integração é pulada sem TEST_DATABASE_URL
```

## PRs da wave paralela

A Wave 3 (F03/F04/F05) ainda não foi iniciada; portanto ainda não há PRs dessa wave. A implementação atual está na branch `feat/F01-foundation-events`. Os links serão adicionados ao README quando a Wave 3 for integrada.
