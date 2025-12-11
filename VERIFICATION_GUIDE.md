# Guia de Verificação - Atualização Java 21

## Verificação de Versão

### 1. Verificar versão do Java
```powershell
java -version
```

**Saída esperada:**
```
openjdk version "21.0.9" 2025-10-21 LTS
OpenJDK Runtime Environment Corretto-21.0.9.10.1
OpenJDK 64-Bit Server VM Corretto-21.0.9.10.1 (build 21.0.9+10-LTS, mixed mode)
```

---

## Verificação da Compilação

### 2. Compilar o projeto
```powershell
cd "c:\Users\guilh\OneDrive\Desktop\Java iniciante\beer_api_digital_innovation_one"
.\mvnw clean compile
```

**Resultado esperado:** `BUILD SUCCESS`

---

## Verificação dos Testes

### 3. Executar todos os testes
```powershell
.\mvnw test
```

**Resultado esperado:**
```
Tests run: 21, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

---

## Verificação da Aplicação

### 4. Executar a aplicação
```powershell
.\mvnw spring-boot:run
```

**Resultado esperado:**
- Aplicação inicia na porta 8080 (padrão)
- Logs indicam Spring Boot 3.3.5
- Swagger UI disponível em `http://localhost:8080/swagger-ui.html`

### 5. Testar endpoints

#### Listar Cervejas
```bash
curl http://localhost:8080/api/v1/beers
```

#### Criar Cerveja
```bash
curl -X POST http://localhost:8080/api/v1/beers \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Heineken",
    "brand": "Heineken",
    "type": "LAGER",
    "max": 100,
    "quantity": 50
  }'
```

#### Buscar Cerveja por Nome
```bash
curl http://localhost:8080/api/v1/beers/Heineken
```

---

## Checklist de Verificação

- [ ] Java 21 LTS está instalado e configurado
- [ ] Projeto compila sem erros
- [ ] Todos os 21 testes passam
- [ ] Aplicação inicia corretamente
- [ ] Swagger UI está acessível
- [ ] Endpoints da API respondem corretamente
- [ ] Não há avisos de deprecation
- [ ] Logs não mostram erros de dependências

---

## Possíveis Problemas e Soluções

### Problema: "Maven not found"
**Solução:** Use o Maven Wrapper incluído no projeto
```powershell
.\mvnw clean compile
```

### Problema: "Java 21 not found"
**Solução:** Instale Java 21 ou configure `JAVA_HOME`
```powershell
[Environment]::SetEnvironmentVariable("JAVA_HOME", "C:\Program Files\Java\jdk-21", "User")
```

### Problema: Testes falhando
**Solução:** Limpe o cache Maven e tente novamente
```powershell
.\mvnw clean test
```

### Problema: Porta 8080 já em uso
**Solução:** Modifique a porta em `application.properties`
```properties
server.port=8081
```

---

## Informações de Debugging

### Ver dependências do projeto
```powershell
.\mvnw dependency:tree
```

### Verificar configuração Maven
```powershell
.\mvnw help:active-profiles
```

### Gerar relatório de dependências
```powershell
.\mvnw site
```

---

## Documentação da API

Após iniciar a aplicação, acesse:
- **Swagger UI:** http://localhost:8080/swagger-ui.html
- **OpenAPI JSON:** http://localhost:8080/v3/api-docs
- **OpenAPI YAML:** http://localhost:8080/v3/api-docs.yaml

---

## Performance

Melhorias esperadas com Java 21:
- ⚡ **GC Aprimorado:** G1GC mais eficiente
- 🚀 **Performance:** ~5-10% mais rápido em operações gerais
- 💾 **Memória:** Uso mais eficiente de heap
- 🔒 **Segurança:** Patches de segurança mais recentes

---

## Próximas Etapas

1. ✅ Atualizar dependências (já feito)
2. ✅ Validar compilação (já feito)
3. ✅ Executar testes (já feito)
4. 📋 Deploy em ambiente de teste
5. 📋 Validação em produção
6. 📋 Monitoramento de performance

---

## Contato e Suporte

Para dúvidas sobre a atualização, consulte:
- Documentação do Spring Boot 3.3.x: https://spring.io/projects/spring-boot
- Guia de migração Jakarta EE: https://jakarta.ee/
- Documentação OpenAPI: https://springdoc.org/

---

**Última atualização:** 11 de dezembro de 2025
**Status:** ✅ Atualização concluída com sucesso
