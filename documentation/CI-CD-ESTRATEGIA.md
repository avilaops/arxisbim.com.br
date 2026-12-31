# CI e publicação do ArxisVR

Atualizado em 31/12/2026. Os fluxos ficam em
[GitHub Actions](https://github.com/avilaops/arxisbim.com.br/actions).
Consulte o resultado de cada execução para o commit enviado.

## Verificações de integração

O [workflow de CI](../.github/workflows/ci.yml) usa Node.js 24 e npm.
Ele roda em pull requests para `main` e em pushes para `main`, `chore/**`,
`feat/**`, `fix/**`, `ci/**` e `claude/**`.

| Componente | Verificações |
| --- | --- |
| Frontend | Lint, tipos, testes Vitest e build Vite |
| Backend | Tipos, migrations, testes Vitest, build e resposta de `/health/live` |
| Signaling local | Sintaxe de `server.js` com `node --check` |

O CI usa um serviço PostgreSQL 18.6 descartável. Os testes de backend
precisam de um banco separado. Nunca use a conexão de produção.

## Executar localmente

Na raiz do clone, use Bash com Node.js 24, npm e o cliente `psql`.
Crie um banco vazio para testes e defina `TEST_DATABASE_URL` na sessão.
O bloco aplica as migrations uma vez, em ordem de nome, como no CI.
Se o banco já estiver preparado, pule o laço de migrations.

```bash
set -e
: "${TEST_DATABASE_URL:?Defina a conexão do banco de teste}"
npm --prefix frontend ci
npm --prefix frontend run lint
npm --prefix frontend run typecheck
npm --prefix frontend test
npm --prefix frontend run build

npm --prefix backend ci
npm --prefix backend run type-check
for arquivo in backend/migrations/*.sql; do
  psql "$TEST_DATABASE_URL" -v ON_ERROR_STOP=1 -q -f "$arquivo"
done
npm --prefix backend test
npm --prefix backend run build
node --check signaling-server/server.js
```

O teste de inicialização do backend no CI também define `DATABASE_URL`,
`JWT_SECRET` e `JWT_REFRESH_SECRET` exclusivos para o teste, inicia o
processo e consulta `/health/live`. Veja os passos completos no workflow.

## Publicação e branches

O [workflow de produção](../.github/workflows/deploy-prod.yml) aceita
disparo manual e pushes na `main`. Ele ignora pushes que alteram somente
Markdown, `.gitignore` ou arquivos em `documentation/`. A etapa de SSH
depende do build e dos segredos `PROD_SERVER_HOST`, `PROD_SERVER_USER`
e `PROD_SERVER_SSH_KEY`. Sem eles, a etapa é pulada. Confira a etapa
**Deploy via SSH** e a saúde do serviço antes de anunciar uma publicação.

O [workflow de limpeza](../.github/workflows/cleanup-merged-branch.yml)
processa branches internas de pull requests mesclados e verifica branches
já integradas após pushes na `main`. Consulte o
[guia de sincronização](CUIDADOS_BEFORE_GIT.md) para revisar conflitos,
credenciais e clones anteriores à limpeza do histórico.
