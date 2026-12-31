# Publicação e sincronização do ArxisVR

O [repositório público](https://github.com/avilaops/arxisbim.com.br) usa
`main` como branch principal. A revisão de 31/12/2026 removeu credenciais
também de versões antigas, mensagens de commit e campos de autoria.

## Se você tem um clone anterior à limpeza

Preserve o trabalho local ainda não enviado. Faça um clone em outra pasta
e transfira apenas diferenças revisadas. Mesclar a branch antiga ou enviar
todas as referências pode reintroduzir os dados removidos.

```bash
git clone https://github.com/avilaops/arxisbim.com.br.git arxisbim-limpo
cd arxisbim-limpo
git switch -c fix/minha-alteracao
```

## Credenciais e arquivos locais

- Guarde as configurações locais em `.env.local`. O modelo `.env.example`
  só deve conter exemplos. Tudo que começa com `VITE_` pode aparecer no
  navegador. O arquivo versionado `frontend/.env.production` contém a URL pública.
- Mantenha exportações de ambiente, configurações locais de MCP e históricos
  de conversas fora do Git. O `.gitignore` não afeta arquivos já rastreados.
- Para [importar dashboards](../observability/dashboards/import-dashboards.ps1),
  forneça `GRAFANA_API_KEY` pelo ambiente ou passe uma variável a `-ApiKey`.
- Se encontrar uma credencial, interrompa o envio. Revogue ou substitua o
  valor no provedor e atualize os serviços dependentes. Revise também
  versões anteriores, mensagens e metadados. Evite copiar valores para issues.

## Antes do push

Confira o destino, o conteúdo preparado e os commits locais. Para a varredura
abaixo, use Gitleaks 8.30.1. Revise os alertas, inclusive exemplos e testes.

```bash
git remote get-url origin
git fetch --prune origin
git status --short --branch
git diff --cached --check
git diff --cached
git log --oneline origin/main..HEAD
gitleaks git --redact --log-opts="HEAD" .
```

A varredura do histórico inclui apenas commits. Revise as alterações locais
antes de adicioná-las e repita a varredura após o commit. Execute as
[verificações de CI](CI-CD-ESTRATEGIA.md) correspondentes às mudanças.

## Mesclar e remover branches

1. Comece com a árvore limpa. Execute `git switch main`, depois
   `git pull --ff-only origin main`. Se houver divergência, revise os dois
   históricos antes de prosseguir.
2. Liste as branches com `git branch -avv`. Integre uma por vez com
   `git merge origin/nome-da-branch` ou use o nome local, conforme a origem.
3. Em caso de conflito, use `git diff --name-only --diff-filter=U`. Revise
   cada arquivo, marque a resolução com `git add -- caminho` e confira
   `git diff --cached --check` antes de `git merge --continue`.
4. Valide o resultado, envie com `git push origin main` e repita
   `git fetch --prune origin`. Compare `git rev-parse main` e
   `git rev-parse origin/main`.
5. O [workflow de limpeza](../.github/workflows/cleanup-merged-branch.yml)
   verifica as branches remotas já integradas após o push na `main`.
   Confira as restantes com `git branch -r --merged origin/main`.
   Para excluir manualmente uma branch remota, confirme que o último
   commit continua integrado. Preserve a branch padrão. Para branches
   locais integradas, use `git branch -d nome-da-branch`.

## Mensagens de commit

Formato: `tipo(escopo): descrição`

| Tipo | Quando usar |
|---|---|
| `feat` | Nova feature |
| `fix` | Correção de bug |
| `docs` | Apenas documentação |
| `refactor` | Refatoração sem mudança de comportamento |
| `test` | Adição ou correção de testes |
| `chore` | Manutenção, deps, config |

Exemplo: `feat(ifc): add property extraction from IfcPropertySet`

---

## Definition of Done (sprints)

Critérios de conclusão de uma sprint

- [ ] Build passa
- [ ] Lint passa
- [ ] Testes passam
- [ ] Sem regressões conhecidas em sprints anteriores
- [ ] Demo de até 5 minutos disponível
