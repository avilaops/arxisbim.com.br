# 🧪 Como Testar o Sistema de API Tokens - Guia Rápido

## 1️⃣ Inicie o Backend

Prepare o banco e as dependências conforme o [README](README.md). Configure
`API_TOKEN_PEPPER` em `.env.local` seguindo o [guia de tokens](backend/API_TOKEN_SETUP.md).
Na raiz do clone, execute no PowerShell.

```powershell
npm --prefix backend run dev
```

## 2️⃣ Inicie o Frontend

Em outro terminal, na raiz do clone, execute o comando abaixo.

```powershell
npm --prefix frontend run dev
```

## 3️⃣ Acesse a Aplicação

Abra no navegador: **http://localhost:5173**

## 4️⃣ Faça Login

Entre com uma conta de teste do ambiente local.

## 5️⃣ Acesse a Seção de API Tokens

Na interface, navegue até:
```
Configurações → Tokens de API
```

Ou acesse direto: **http://localhost:5173/account?tab=tokens**

## 6️⃣ Crie um Token

Abra o formulário de criação de acesso de integração e preencha os campos.

- **Nome**: `Test Token`
- **Ambiente**: `test`
- **Escopos**: Marque `projects:read` e `models:read`
- **Expira em**: Deixe vazio (nunca expira)

Clique em **"Criar Token"**

## 7️⃣ Copie o Token

A interface exibe o token uma única vez. Copie-o e, no PowerShell 7.1 ou superior,
leia o valor sem exibi-lo nem gravá-lo no histórico de comandos.

```powershell
$token = Read-Host "Token de teste" -MaskInput
```

## 8️⃣ Verifique a Tabela

De volta à tabela de tokens, você verá:

| Nome | Prefixo | Ambiente | Expira | Último Uso | Status |
|------|---------|----------|--------|-----------|--------|
| Test Token | `arx_test_X9Z0mQ2••••••••Z8aB` | test | Nunca | Nunca | Ativo |

Note que o prefixo é **mascarado** - você não vê o token completo!

## 9️⃣ Teste a Autenticação com cURL

Use a mesma sessão do PowerShell.

```powershell
# Token válido com escopo projects:read → 200 OK
curl.exe -i http://localhost:3001/api/v1/projects `
  -H "Authorization: Bearer $token"

# Resultado esperado: 200 (com dados ou vazio)
```

### Token com Escopo Insuficiente

```powershell
# Token SEM escopo projects:write
curl.exe -i -X POST http://localhost:3001/api/v1/projects `
  -H "Authorization: Bearer $token" `
  -H "Content-Type: application/json" `
  -d '{"name":"Test Project"}'

# Resultado esperado: 403 Forbidden
# {"error": "Forbidden", "message": "Required scopes: projects:write"}
```

### Token Inválido

```powershell
# Token inválido
curl.exe -i http://localhost:3001/api/v1/projects `
  -H "Authorization: Bearer invalid_token"

# Resultado esperado: 401 Unauthorized
# {"error": "Unauthorized", "message": "Invalid API token format"}
```

## 🔟 Revogue o Token

De volta à UI, na linha do token, clique no botão **"Revogar"**

Confirme a exclusão

## 1️⃣1️⃣ Teste Revogação

Tente usar o token revogado:

```powershell
curl.exe -i http://localhost:3001/api/v1/projects `
  -H "Authorization: Bearer $token"

# Resultado esperado: 401 Unauthorized
# {"error": "Unauthorized", "message": "Invalid or revoked API token"}
```

Remova a variável da sessão com `Remove-Variable token`.

## 1️⃣2️⃣ Acesse a Documentação Interna

Na interface, clique na aba **"Documentação API"**

Você verá:
- Como autenticar
- Escopos disponíveis
- Exemplos com curl, JavaScript, Python
- Tratamento de erros
- Best practices

---

## 📋 Checklist de Validação

Após testar, marque os itens:

- [ ] Backend iniciou sem erros
- [ ] Frontend acessível em http://localhost:5173
- [ ] Consegui fazer login
- [ ] Criei um novo token
- [ ] Token apareceu UMA VEZ (modal)
- [ ] Tabela mostra prefixo mascarado
- [ ] Token com escopo funciona (200)
- [ ] Token sem escopo retorna 403
- [ ] Token inválido retorna 401
- [ ] Revogação funcionou
- [ ] Token revogado retorna 401
- [ ] Documentação está acessível

---

## 🆘 Troubleshooting

### Backend não inicia

```
❌ Error: API_TOKEN_PEPPER não está configurado
```

Verifique se `API_TOKEN_PEPPER` está definido no `.env.local` da raiz e reinicie o backend.

### Frontend não acha o backend

```
❌ Failed to fetch /api/v1/...
```

**Solução:** Certifique-se que:
1. Backend está rodando em `http://localhost:3001`
2. `VITE_API_URL=http://localhost:3001/api/v1` está em `backend/.env`

### Porta 5173 já está em uso

```
❌ Port 5173 is already in use
```

**Solução:**
```bash
# Matar processo na porta 5173
Get-Process node | Stop-Process -Force

# Ou use outra porta
npm run dev -- --port 5174
```

---

## 📞 Próximos Passos

1. ✅ Testar todos os cenários acima
2. ✅ Documentação: `backend/API_TOKEN_SETUP.md`
3. ✅ Setup automático: `bash backend/setup.sh`
4. ✅ Verificação pré-deploy: `bash backend/verify-production.sh`
5. ✅ Deploy para produção

---

**Divirta-se testando!** 🚀
