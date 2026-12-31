# 🚀 API Token System - Setup & Deployment Guide

## Visão Geral

O sistema de API tokens do ArxisVR foi implementado seguindo as melhores práticas de segurança para SaaS multiempresa:

- ✅ HMAC-SHA-256 com pepper do servidor
- ✅ Tokens mostrados UMA VEZ
- ✅ Prefixo mascarado na tabela
- ✅ Revogação imediata (soft delete)
- ✅ Auditoria completa (sem expor tokens)
- ✅ Isolamento por tenant
- ✅ Escopos de acesso granulares

---

## 1. Configuração Inicial

### 1.1 Gerar Pepper Seguro

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('base64url'))"
```

Guarde o valor gerado em `API_TOKEN_PEPPER` no `.env.local` da raiz.
Use pelo menos 32 caracteres. O [serviço de tokens](src/modules/api-tokens/utils/generateApiToken.ts)
usa essa chave para calcular o hash. Trocar a chave afeta os tokens existentes.

## 2. Banco de dados

Prepare o banco local conforme o [README](../README.md). Consulte a
[migration dos tokens](migrations/20260625_create_api_tokens_table.sql)
para verificar as tabelas `api_tokens` e `api_token_audit_logs`.

## 3. Build e publicação

Siga o [guia de CI](../documentation/CI-CD-ESTRATEGIA.md).
No servidor, forneça `API_TOKEN_PEPPER` pelo ambiente do backend.
Mantenha o valor fora do Git e do bundle do frontend.

## 4. Testando a API

### 4.1 Criar um Token (Interface)

1. Acesse http://localhost:5173/account (aba "Tokens de API")
2. Abra o formulário de criação de acesso de integração
3. Configure:
   - Nome: `Test Token`
   - Ambiente: `test`
   - Escopos: `projects:read`
   - Expira: deixar em branco
4. Copie o token exibido (aparece UMA VEZ)

No Bash, leia o token de teste sem gravá-lo no histórico do terminal. Ao terminar, execute `unset ARXIS_TOKEN`.

```bash
read -rs -p "Token de teste: " ARXIS_TOKEN
```

### 4.2 Testar Autenticação com curl

Token válido com escopo `projects:read`:

```bash
curl http://localhost:3001/api/v1/projects \
  -H "Authorization: Bearer $ARXIS_TOKEN"

# Resposta esperada: 200 OK
# [lista de projetos]
```

Token válido SEM escopo `projects:write`:

```bash
curl -X POST http://localhost:3001/api/v1/projects \
  -H "Authorization: Bearer $ARXIS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name":"Test Project"}'

# Resposta esperada: 403 Forbidden
# {"error": "Forbidden", "message": "Required scopes: projects:write"}
```

Token inválido:

```bash
curl http://localhost:3001/api/v1/projects \
  -H "Authorization: Bearer invalid_token"

# Resposta esperada: 401 Unauthorized
# {"error": "Unauthorized", "message": "Invalid API token format"}
```

Token revogado:

```bash
# 1. Revogou o token na interface (Database: revoked_at = NOW())
# 2. Tente usar:

curl http://localhost:3001/api/v1/projects \
  -H "Authorization: Bearer $ARXIS_TOKEN"

# Resposta esperada: 401 Unauthorized
# {"error": "Unauthorized", "message": "Invalid or revoked API token"}
```

### 4.3 Testar Isolamento por Tenant

O token de um tenant NÃO acessa dados de outro:

```bash
# Token do Tenant A
curl http://localhost:3001/api/v1/projects \
  -H "Authorization: Bearer arx_test_TOKEN_TENANT_A"

# Retorna: projetos do Tenant A apenas (verificação automática no middleware)

# Token do Tenant B
curl http://localhost:3001/api/v1/projects \
  -H "Authorization: Bearer arx_test_TOKEN_TENANT_B"

# Retorna: projetos do Tenant B apenas (NUNCA vê dados do Tenant A)
```

### 4.4 Testar Expiração

Crie um token que expira amanhã:

```bash
# Interface: configure "Expira em" = [data de hoje]
```

Ao usar:

```bash
curl http://localhost:3001/api/v1/projects \
  -H "Authorization: Bearer arx_test_EXPIRED_TOKEN"

# Resposta esperada: 401 Unauthorized
# {"error": "Unauthorized", "message": "Invalid or revoked API token"}
```

---

## 5. Checklist de Deployment

Antes de subir para produção:

- [ ] O ambiente do backend tem `API_TOKEN_PEPPER` (min 32 chars)
- [ ] `API_TOKEN_PEPPER` NÃO está no git (.gitignore ✓)
- [ ] As migrations foram aplicadas ao banco
- [ ] Backend inicia SEM erros (`npm run build && npm run start`)
- [ ] Testou autenticação com curl (200, 401, 403)
- [ ] Frontend acessa `/account` → aba "Tokens de API"
- [ ] Criou um token, copiar funcionou, prefixo é mascarado
- [ ] Revogar token torna-o inválido imediatamente
- [ ] Audit logs não expõem token plaintext
- [ ] Tenant A não vê dados de Tenant B
- [ ] Rate limit 300 req/min funciona
- [ ] Logs não contêm `plainToken` (grep -r)

---

## 6. Integração com GitHub Actions

Consulte o [workflow de CI](../.github/workflows/ci.yml). Use valores de teste
exclusivos para a integração contínua e mantenha as chaves de produção no ambiente do serviço.

## 7. Monitoramento & Logs

### Quem criou/revogou um token?

```sql
SELECT
  atl.token_id,
  atl.action,
  atl.user_id,
  atl.created_at,
  at.name,
  at.prefix
FROM api_token_audit_logs atl
JOIN api_tokens at ON atl.token_id = at.id
WHERE at.tenant_id = 'seu-tenant-id'
ORDER BY atl.created_at DESC;
```

### Tokens nunca usados (possíveis problemas)

```sql
SELECT name, prefix, created_at, last_used_at
FROM api_tokens
WHERE tenant_id = 'seu-tenant-id'
  AND last_used_at IS NULL
  AND revoked_at IS NULL
  AND created_at < NOW() - INTERVAL '7 days';
```

### Tentativas falhadas de autenticação

```sql
SELECT ip_address, error_message, created_at
FROM api_token_audit_logs
WHERE action = 'failed_auth'
  AND created_at > NOW() - INTERVAL '1 hour'
ORDER BY created_at DESC;
```

---

## 8. Troubleshooting

### API_TOKEN_PEPPER ausente

Confira a configuração da seção 1 e reinicie o backend.

### Erro: "401 Unauthorized - Invalid API token format"

O token não começa com `arx_live_` ou `arx_test_`, ou tem caracteres inválidos.

**Solução:** Copiar token da interface é exato. Não editar manualmente.

### Erro: "403 Forbidden - Required scopes"

O token não tem o escopo para a operação.

**Solução:** Criar novo token com os escopos necessários.

### Tokens antigos ainda funcionam após mudar PEPPER

**Isso é esperado:** O pepper novo HMAC calcula hash diferente.

- Tokens antigos com pepper antigo: funcionam até revogação
- Tokens novos com pepper novo: precisam recalcular

Para renovar tokens em massa:

```sql
-- Revogar todos os tokens antigos
UPDATE api_tokens
SET revoked_at = NOW()
WHERE revoked_at IS NULL
  AND created_at < '2024-06-25'::date;
```

---

## 9. Roadmap Futuro

- [ ] Rotação automática de pepper (com grace period)
- [ ] Rate limiting por token (não apenas por IP)
- [ ] Métricas de uso por token (requests/dia)
- [ ] Webhooks em ações de token (criação, revogação)
- [ ] OAuth2 flow para apps de terceiros
- [ ] Portal público de documentação (swagger/openapi)

---

## 📞 Suporte

- Docs: https://docs.arxisvr.com/api
- Issues: GitHub Issues
- Email: api@arxisvr.com

---

**Última atualização:** 2024-06-25  
**Versão:** 1.0.0
