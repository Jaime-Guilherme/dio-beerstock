# 🚀 Como Fazer Upload para o GitHub

Guia passo a passo para fazer upload desta versão modernizada para o GitHub.

## 📋 Pré-requisitos

- Git instalado
- Conta no GitHub
- Repositório criado no GitHub (ou use o fork do rpeleias-v1/beer_api_digital_innovation_one)

## 🔧 Passos para Upload

### 1. Inicializar Git (se ainda não estiver)

```bash
cd "c:\Users\guilh\OneDrive\Desktop\Java iniciante\beer_api_digital_innovation_one"
git init
```

### 2. Configurar Git (se necessário)

```bash
git config user.name "Seu Nome"
git config user.email "seu.email@exemplo.com"
```

### 3. Adicionar todos os arquivos

```bash
git add .
```

### 4. Fazer commit com mensagem descritiva

```bash
git commit -m "Upgrade: Java 21 LTS + Spring Boot 3.3.5 + Jakarta EE + SpringDoc OpenAPI"
```

### 5. Adicionar remote do GitHub

Substitua `USERNAME` e `REPO` pelos seus dados:

```bash
git remote add origin https://github.com/USERNAME/REPO.git
```

Ou se já existe:

```bash
git remote set-url origin https://github.com/USERNAME/REPO.git
```

### 6. Fazer push para o GitHub

```bash
git branch -M main
git push -u origin main
```

## 📝 Mensagens de Commit Sugeridas

### Commit Principal
```
Upgrade: Java 21 LTS + Spring Boot 3.3.5 + Jakarta EE + SpringDoc OpenAPI

- Atualizado Java runtime de 14 para 21 LTS
- Atualizado Spring Boot de 2.3.0 para 3.3.5
- Migrado SpringFox (Swagger 2.x) para SpringDoc OpenAPI 3.0
- Atualizado todos os namespaces javax.* para jakarta.*
- Atualizado todas as anotações Swagger para OpenAPI 3.0
- Todos os testes passando (21/21)
- Compilação com sucesso
```

### Se fazer commits separados

```bash
# 1. Atualizar versões
git add pom.xml
git commit -m "chore: atualizar versões - Java 21, Spring Boot 3.3.5"

# 2. Migrar Jakarta
git add src/main/java
git commit -m "refactor: migrar javax.* para jakarta.* EE"

# 3. Atualizar Swagger
git add src/main/java/one/digitalinnovation/beerstock/config/
git commit -m "refactor: migrar SpringFox para SpringDoc OpenAPI 3.0"

# 4. Adicionar documentação
git add *.md
git commit -m "docs: adicionar documentação do upgrade Java 21"
```

## 📌 Estrutura de Branches

Se quiser manter histórico, crie branches:

```bash
# Criar branch de upgrade
git checkout -b upgrade/java21-springboot3

# Fazer commits
git add .
git commit -m "Upgrade Java 21 LTS"

# Push da branch
git push -u origin upgrade/java21-springboot3

# Criar Pull Request no GitHub UI
```

## 🏷️ Tags Recomendadas

Para marcar versões:

```bash
# Tag para versão modernizada
git tag -a v1.0.0-java21 -m "Release: Java 21 LTS + Spring Boot 3.3.5"

# Push das tags
git push origin --tags
```

## 📊 Arquivo .gitignore (se necessário)

```
# Maven
target/
.m2/
*.jar

# IDE
.idea/
*.iml
*.iws
*.ipr

# OS
.DS_Store
.env
.env.local

# Logs
*.log
logs/

# Cache
*.class
__pycache__/
```

## ✅ Checklist Antes do Push

- [ ] Todos os testes passando: `mvn test`
- [ ] Projeto compila: `mvn clean compile`
- [ ] Nenhum arquivo de configuração local incluído
- [ ] Documentação atualizada
- [ ] Versões corretas no pom.xml
- [ ] .gitignore configurado
- [ ] Commit message descritiva

## 🔍 Verificar Antes de Fazer Push

```bash
# Ver status
git status

# Ver commits não pushados
git log origin/main..main

# Ver arquivos que serão enviados
git diff --cached --name-status
```

## 📋 Estrutura do PR (Pull Request)

Se for fazer um PR para o repositório original:

**Título:**
```
feat: Upgrade para Java 21 LTS com Spring Boot 3.3.5
```

**Descrição:**
```markdown
## 📝 Descrição
Atualização completa do projeto Beer Stock API para as versões mais recentes do Java e Spring.

## 🎯 Mudanças
- ✅ Java 14 → 21 LTS
- ✅ Spring Boot 2.3.0 → 3.3.5
- ✅ SpringFox → SpringDoc OpenAPI
- ✅ javax.* → jakarta.*

## ✅ Testes
- [x] Compilação: BUILD SUCCESS
- [x] Testes: 21/21 PASSED
- [x] Sem erros ou warnings

## 📚 Documentação
- UPGRADE_SUMMARY.md
- EXECUTIVE_REPORT.md
- MODIFIED_FILES.md
- VERIFICATION_GUIDE.md

## 🔗 Referências
- #123 (número da issue, se existir)
```

## 🚀 Alternativa: GitHub CLI

Se tiver GitHub CLI instalado:

```bash
# Fazer login
gh auth login

# Criar repositório
gh repo create beer-api-java21 --public --source=. --remote=origin --push

# Ou fazer push para repositório existente
git push -u origin main

# Criar PR se necessário
gh pr create --title "Upgrade Java 21" --body "Descrição completa aqui"
```

## 📞 Troubleshooting

### "Permission denied (publickey)"

```bash
# Gerar SSH key
ssh-keygen -t ed25519 -C "seu.email@exemplo.com"

# Adicionar ao ssh-agent (Windows PowerShell)
Get-Service ssh-agent | Set-Service -StartupType Manual
Start-Service ssh-agent
ssh-add $env:USERPROFILE\.ssh\id_ed25519

# Adicionar a chave pública no GitHub Settings
```

### "fatal: 'origin' does not appear to be a 'git' repository"

```bash
# Remover e adicionar remote novamente
git remote remove origin
git remote add origin https://github.com/USERNAME/REPO.git
```

### Push rejeitado

```bash
# Puxar changes primeiro
git pull origin main

# Depois fazer push
git push origin main
```

## 💡 Dicas

1. **Use commits atômicos** - Cada commit deve fazer uma coisa
2. **Mensagens descritivas** - Explique o quê e por quê
3. **Rebase antes de push** - Mantenha histórico limpo: `git rebase origin/main`
4. **Revise antes de confirmar** - Use `git diff` antes do commit
5. **Use branches** - Mantenha main limpo

## 📚 Recursos

- [GitHub Docs - Pushing commits](https://docs.github.com/en/github/using-git/pushing-commits-to-a-remote-repository)
- [Git Documentation](https://git-scm.com/doc)
- [GitHub Flow Guide](https://guides.github.com/introduction/flow/)

---

**Dúvidas?** Consulte a documentação do projeto em `README_UPGRADE.md`
