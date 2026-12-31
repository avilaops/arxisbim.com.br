# ArxisVR

Plataforma de decisão baseada em modelos BIM, IFC nativo, planejamento 4D e orçamento 5D por cenário.

> **Estado verificado • 16/11/2026:** S12/S18 revalidados e S26 comprovado na
> aplicação publicada, com comparação temporal, reload e celular. Os módulos
> Planejamento 4D e Orçamento 5D estão publicados no menu, com quantitativos IFC,
> preços, comparação financeira e PDF comprovados. S30 agora oferece matriz de
> 2 a 20 cenários, com quatro marcos funcionais comprovados. App/API em
> `apps-noclient`, banco no PostgreSQL de `applications` via rede privada e
> entrada pelo Auth oficial. Consulte o [roadmap atual](documentation/roadmap/ROADMAP.md),
> a [matriz S30](documentation/MATRIZ-FINANCEIRA-S30.md), a [entrega 4D/5D](documentation/MODULOS-4D-5D.md), a [prova do S26](documentation/S26-PROVA-BROWSER.md) e o
> [registro operacional](documentation/REATIVACAO-2026-11-14.md).
> As descrições de infraestrutura de setembro abaixo são históricas e não
> substituem esse registro.

**Produção:** [arxisbim.com.br](https://arxisbim.com.br) · API: `api.arxisbim.com.br`

> **Domínio próprio desde 17/09/2026.** `arxisvr.avilaops.com` e
> `api.arxisvr.avilaops.com` continuam respondendo durante a transição: o site
> antigo redireciona (308) para o canônico, a API antiga serve o mesmo backend
> sem redirecionar (3xx quebraria o preflight do CORS e o plugin do Revit).
> Endereço público novo não se escreve à mão em lugar nenhum: frontend em
> `frontend/src/config/site.config.ts`, backend em
> `backend/src/core/config/domains.ts`. Runbook e pendências de DNS, OAuth,
> webhook e e-mail em
> `documentation/MIGRACAO-2026-09-17-dominio-arxisbim.md`.

---

## Contribuir e executar localmente

O código está em [avilaops/arxisbim.com.br](https://github.com/avilaops/arxisbim.com.br).
Se você tem um clone anterior à limpeza de 31/12/2026, leia o
[guia de sincronização](documentation/CUIDADOS_BEFORE_GIT.md) antes do push.

Use Node.js 24, como no CI, e npm 11. O `.nvmrc` ainda indica Node 20,
abaixo do mínimo declarado no `package.json`. Prepare um banco PostgreSQL
local vazio e instale o cliente `psql`.

```bash
git clone https://github.com/avilaops/arxisbim.com.br.git
cd arxisbim.com.br
npm --prefix backend ci
npm --prefix frontend ci
cp .env.example .env.local
```

Ajuste `DATABASE_URL`, `JWT_SECRET` e `JWT_REFRESH_SECRET` em `.env.local`.
Use valores exclusivos para desenvolvimento. Para preparar o banco vazio,
defina a mesma `DATABASE_URL` na sessão Bash e execute na raiz do clone.

```bash
: "${DATABASE_URL:?Defina a conexão do banco local}"
for arquivo in backend/migrations/*.sql; do
  psql "$DATABASE_URL" -v ON_ERROR_STOP=1 -q -f "$arquivo" || break
done
```

Após concluir todas as migrations, execute `npm --prefix backend run dev` e
`npm --prefix frontend run dev` em terminais separados. Para testes, use um
[banco independente](documentation/CI-CD-ESTRATEGIA.md).

## Variáveis de ambiente

### Frontend

`frontend/.env.production` define `VITE_SITE_URL=https://arxisbim.com.br`.
O [configurador do site](frontend/src/config/site.config.ts) resolve as origens
da API e do WebSocket em execução. Variáveis `VITE_*` ficam visíveis no navegador.

### Backend

O [carregador de desenvolvimento](backend/src/env.ts) lê `.env.local` na raiz.
Em produção, forneça os segredos pelo ambiente do serviço.

| Var | Descrição |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `JWT_SECRET` | Secret para access tokens (HS256) |
| `JWT_REFRESH_SECRET` | Secret para refresh tokens |
| `STORAGE_DRIVER` | `r2` em produção, `local` em dev |
| `R2_ACCOUNT_ID` | Cloudflare R2 |
| `R2_ACCESS_KEY_ID` | Cloudflare R2 |
| `R2_SECRET_ACCESS_KEY` | Cloudflare R2 |
| `R2_BUCKET_NAME` | Bucket de modelos IFC |
| `GOOGLE_CLIENT_ID` | OAuth Google |
| `GITHUB_CLIENT_ID` | OAuth GitHub |
| `BILLING_PROVIDER` | `mercadopago` (padrão) ou `internal` (aprovação manual, sem cobrança) |
| `MP_ACCESS_TOKEN` | Billing, access token da conta Mercado Pago da Avila Ops (assinaturas / preapproval) |
| `MP_WEBHOOK_SECRET` | Billing, segredo da assinatura `x-signature` das notificações do Mercado Pago |
| `BILLING_PROVIDER_SYNC_INTERVAL_MS` | Billing, cadência da sincronização com o Mercado Pago (padrão 6h; a notificação do MP não é garantida) |

---

## Integração e deploy

O [GitHub Actions](https://github.com/avilaops/arxisbim.com.br/actions)
executa a integração contínua e um fluxo separado para produção. O envio
por SSH depende do build e dos segredos configurados. Confira a
[estratégia de CI e publicação](documentation/CI-CD-ESTRATEGIA.md).

## Auth

```
POST /api/v1/auth/register
POST /api/v1/auth/login
POST /api/v1/auth/logout
POST /api/v1/auth/refresh
GET  /api/v1/auth/me
GET  /api/v1/auth/sessions
DELETE /api/v1/auth/sessions/:id
GET  /api/v1/auth/google
GET  /api/v1/auth/github
GET  /api/v1/auth/verify-email
```

Segurança: rate limit 10 req/min · bcrypt rounds 12 · JWT access 15min + refresh 30d · reuse detection.

---

## Multiplayer (WebSocket: signaling-server)

| Client → Server | Campos |
|---|---|
| `join_room` | `roomId, userId, displayName, [accessToken]` |
| `avatar_update` | `avatarConfig: AvatarState` |
| `chat_message` | `content` |

| Server → Client | Campos |
|---|---|
| `room_joined` | `roomId, participantId, members[]` |
| `user_joined` / `user_left` | `participantId, userId` |
| `avatar_update` | `participantId, avatarConfig, timestamp` |
| `chat_message` | `participantId, content, timestamp` |

Testar local: `PORT=3002 node signaling-server/server.js` + `VITE_WS_URL=ws://localhost:3002`

---

## Verificação da API

```bash
curl -fsS https://api.arxisbim.com.br/health/live
```

## Documentação

| Arquivo | Conteúdo |
|---|---|
| [`documentation/vision.md`](documentation/vision.md) | Tese, posicionamento, mercado |
| [`documentation/business.md`](documentation/business.md) | Pricing, competidores, riscos |
| [`documentation/roadmap/ROADMAP.md`](documentation/roadmap/ROADMAP.md) | 32 sprints com critérios de aceite |
| [`documentation/changelog.md`](documentation/changelog.md) | Decisões com data e motivo |
| [`documentation/CI-CD-ESTRATEGIA.md`](documentation/CI-CD-ESTRATEGIA.md) | Pipeline CI/CD + como rodar local |
| [`documentation/CUIDADOS_BEFORE_GIT.md`](documentation/CUIDADOS_BEFORE_GIT.md) | Credenciais, sincronização e limpeza de branches |
