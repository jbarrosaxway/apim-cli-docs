# Comandos de Exemplo - APIM-CLI com Arquivos de Ambiente

Este arquivo contém exemplos práticos de comandos usando os arquivos de ambiente configurados.

## Pré-requisitos

1. Configure as variáveis de ambiente do sistema (para QA e Produção):
```bash
# Windows PowerShell
$env:QA_API_MANAGER_HOST="qa-api.example.com"
$env:QA_API_MANAGER_USER="apiadmin"
$env:QA_API_MANAGER_PASSWORD="senha-qa"

$env:PROD_API_MANAGER_HOST="prod-api.example.com"
$env:PROD_API_MANAGER_USER="apiadmin"
$env:PROD_API_MANAGER_PASSWORD="senha-prod"

# Linux/Mac
export QA_API_MANAGER_HOST="qa-api.example.com"
export QA_API_MANAGER_USER="apiadmin"
export QA_API_MANAGER_PASSWORD="senha-qa"

export PROD_API_MANAGER_HOST="prod-api.example.com"
export PROD_API_MANAGER_USER="apiadmin"
export PROD_API_MANAGER_PASSWORD="senha-prod"
```

2. Configure o `AXWAY_APIM_CLI_HOME` (opcional):
```bash
# Windows PowerShell
$env:AXWAY_APIM_CLI_HOME="C:\caminho\para\workspace\exemplos-ambiente"

# Linux/Mac
export AXWAY_APIM_CLI_HOME="/caminho/para/workspace/exemplos-ambiente"
```

## Comandos para APIs

### Listar APIs

```bash
# Desenvolvimento
apim api get -s dev

# QA
apim api get -s qa

# Produção
apim api get -s prod

# Com saída JSON
apim api get -s dev -o json

# Com filtro por nome
apim api get -s prod -n "PetStore*"

# Lista ampla (wide) com mais detalhes
apim api get -s prod -wide
```

### Importar API

**Arquivos de exemplo disponíveis**:
- [apis/petstore-api.yaml](apis/petstore-api.yaml) - Exemplo básico com configuração por ambiente
- [apis/api-completa-exemplo.yaml](apis/api-completa-exemplo.yaml) - Exemplo completo com todos os campos
- Veja [apis/README.md](apis/README.md) para todos os exemplos disponíveis

```bash
# Importar API em desenvolvimento
apim api import -c apis/petstore-api.yaml -s dev

# Importar API em QA
apim api import -c apis/petstore-api.yaml -s qa

# Importar API em produção
apim api import -c apis/petstore-api.yaml -s prod

# Importar com arquivo de especificação externo
apim api import -a petstore.json -c apis/petstore-api.yaml -s dev

# Importar com override manual do stage config
apim api import -c apis/petstore-api.yaml -s prod -stageConfig apis/petstore-api-prod-custom.yaml
```

### Exportar API

```bash
# Exportar API de desenvolvimento
apim api export -s dev -n "PetStore API*" -o json

# Exportar API de produção para arquivo
apim api export -s prod -n "PetStore API*" -t ./exported-apis -o json

# Exportar todas as APIs
apim api get -s prod -o json -t ./exported-apis
```

### Deletar API

```bash
# Deletar API por nome
apim api delete -s dev -n "PetStore API*"

# Deletar API por ID
apim api delete -s prod -id 518b15c9-350c-47d8-9ad6-16ce02ef9dfe
```

## Comandos para Aplicações

### Listar Aplicações

```bash
# Desenvolvimento
apim app get -s dev

# QA
apim app get -s qa

# Produção
apim app get -s prod

# Com saída JSON
apim app get -s dev -o json

# Com filtro por nome
apim app get -s prod -n "Minha Aplicação*"
```

### Importar Aplicação

**Arquivos de exemplo disponíveis**:
- [apps/myapp.yaml](apps/myapp.yaml), [apps/myapp.prod.yaml](apps/myapp.prod.yaml) - Exemplo básico
- [apps/app-simples-com-api.yaml](apps/app-simples-com-api.yaml) - Aplicação com uma API
- [apps/app-multiplas-apis.yaml](apps/app-multiplas-apis.yaml) - Aplicação com múltiplas APIs
- [apps/app-completa-com-apis.yaml](apps/app-completa-com-apis.yaml) - Aplicação completa
- Veja [apps/EXEMPLOS_APIS.md](apps/EXEMPLOS_APIS.md) para todos os exemplos

```bash
# Importar aplicação em desenvolvimento
apim app import -c apps/myapp.yaml -s dev

# Importar aplicação em produção
apim app import -c apps/myapp.yaml -s prod

# Importar com override do stage config
apim app import -c apps/myapp.yaml -s prod -stageConfig apps/myapp-prod-custom.yaml
```

### Exportar Aplicação

```bash
# Exportar aplicação
apim app get -s prod -n "Minha Aplicação*" -o json -t ./exported-apps
```

### Deletar Aplicação

```bash
# Deletar aplicação por nome
apim app delete -s dev -n "Minha Aplicação*"

# Deletar aplicação por ID
apim app delete -s prod -id 16378192
```

## Comandos para Organizações

### Listar Organizações

```bash
# Desenvolvimento
apim org get -s dev

# QA
apim org get -s qa

# Produção
apim org get -s prod

# Com saída JSON
apim org get -s dev -o json

# Com filtro por nome
apim org get -s prod -n "Parceiro*"
```

### Importar Organização

**Arquivos de exemplo disponíveis**:
- [orgs/partner-org.yaml](orgs/partner-org.yaml), [orgs/partner-org.prod.yaml](orgs/partner-org.prod.yaml) - Exemplo com override

```bash
# Importar organização em desenvolvimento
apim org import -c orgs/partner-org.yaml -s dev

# Importar organização em produção
apim org import -c orgs/partner-org.yaml -s prod
```

### Exportar Organização

```bash
# Exportar organização
apim org get -s prod -n "Organização Parceira*" -o json -t ./exported-orgs
```

### Deletar Organização

```bash
# Deletar organização por nome
apim org delete -s dev -n "Organização Parceira*"

# Deletar organização por ID
apim org delete -s prod -id f6106454-1651-430e-8a2f-e3514afad8ee
```

## Comandos para Usuários

### Listar Usuários

```bash
# Desenvolvimento
apim user get -s dev

# QA
apim user get -s qa

# Produção
apim user get -s prod

# Com saída JSON
apim user get -s dev -o json

# Com filtro por nome
apim user get -s prod -n "João*"

# Com filtro por role
apim user get -s prod -role admin
```

### Importar Usuário

```bash
# Importar usuário
apim user import -c users/user.json -s dev
```

### Deletar Usuário

```bash
# Deletar usuário por nome
apim user delete -s dev -n "João Silva*"

# Deletar usuário por ID
apim user delete -s prod -id f6106454-1651-430e-8a2f-e3514afad8ee
```

## Comandos para Configurações do API Manager

### Exportar Configuração

```bash
# Exportar configuração completa
apim setup get -s prod -o json

# Exportar apenas configuração
apim setup get -s prod -type config -o json

# Exportar apenas alertas
apim setup get -s prod -type alerts -o json

# Exportar remote hosts
apim remotehosts get -s prod -o json
```

### Importar Configuração

```bash
# Importar configuração do API Manager
apim config import -c config/manager-config.json -s prod
```

## Exemplos de Workflow Completo

### Workflow: Publicar API em Múltiplos Ambientes

```bash
# 1. Desenvolvimento - Criar e testar
apim api import -c apis/petstore-api.yaml -s dev

# 2. Verificar em desenvolvimento
apim api get -s dev -n "PetStore API*"

# 3. QA - Promover para teste
apim api import -c apis/petstore-api.yaml -s qa

# 4. Verificar em QA
apim api get -s qa -n "PetStore API*"

# 5. Produção - Publicar
apim api import -c apis/petstore-api.yaml -s prod

# 6. Verificar em produção
apim api get -s prod -n "PetStore API*" -wide
```

### Workflow: Exportar de Produção e Importar em Dev

```bash
# 1. Exportar API de produção
apim api export -s prod -n "PetStore API*" -t ./backup -o json

# 2. Ajustar configuração se necessário
# Editar arquivo em ./backup/...

# 3. Importar em desenvolvimento
apim api import -c ./backup/petstore-api.yaml -s dev
```

### Workflow: Gerenciar Aplicação com Acesso a API

```bash
# 1. Criar aplicação
apim app import -c apps/myapp.yaml -s dev

# 2. Verificar APIs disponíveis
apim api get -s dev

# 3. Conceder acesso da aplicação à API (via configuração YAML)
# Editar apps/myapp.yaml para incluir a API

# 4. Atualizar aplicação
apim app import -c apps/myapp.yaml -s dev
```

## Dicas de Uso

### Usando múltiplos stages

Você pode especificar múltiplos stages para mesclar configurações:

```bash
# Carrega env.prod.properties mas usa override de api-env
apim api import -c apis/petstore-api.yaml -s prod -s api-env
```

### Modo verbose

Para ver mais detalhes sobre o que o CLI está fazendo:

```bash
apim api import -c apis/petstore-api.json -s dev -v
```

### Validar sem aplicar

Alguns comandos suportam modo dry-run (verificar antes de aplicar):

```bash
# Verificar o que seria importado
apim api import -c apis/petstore-api.yaml -s prod -v
```

### Retornar códigos de saída

O CLI retorna códigos de saída que podem ser usados em scripts:

```bash
# Em script bash
if apim api import -c apis/petstore-api.yaml -s prod; then
    echo "Importação bem-sucedida"
else
    echo "Erro na importação"
    exit 1
fi
```

## Troubleshooting

### Verificar arquivo de ambiente carregado

O CLI mostra qual arquivo está sendo usado quando há problemas. Verifique os logs:

```bash
apim api get -s dev -v
```

### Testar conexão

```bash
# Tentar listar APIs é uma boa forma de testar conexão
apim api get -s dev
```

### Verificar variáveis de ambiente

```bash
# Windows PowerShell
Get-ChildItem Env: | Where-Object Name -like "*API_MANAGER*"

# Linux/Mac
env | grep API_MANAGER
```

## Gerenciamento de Ciclo de Vida de APIs

Para informações completas sobre gerenciamento do ciclo de vida de APIs (deprecated, retired, deleted), consulte [CICLO_VIDA_API.md](CICLO_VIDA_API.md).

### Exemplo: Depreciar uma API

**Arquivo de exemplo**: [apis/api-ciclo-vida-exemplo.deprecated.yaml](apis/api-ciclo-vida-exemplo.deprecated.yaml) ou [apis/api-ciclo-vida-exemplo.retirementDate.yaml](apis/api-ciclo-vida-exemplo.retirementDate.yaml)

```bash
apim api import -c apis/api-ciclo-vida-exemplo.deprecated.yaml -s prod -force
```

**Arquivo de configuração** (`apis/api-ciclo-vida-exemplo.deprecated.yaml`):
```yaml
name: API Exemplo Ciclo de Vida
path: /api/v1/exemplo
state: deprecated
retirementDate: "2025-12-31"
version: 1.0.0
organization: Minha Organização
```

### Exemplo: Migrar Clientes para Nova Versão

**Arquivos de exemplo disponíveis**:
- [apis/api-migracao-v1.yaml](apis/api-migracao-v1.yaml) - API v1.0 (antiga)
- [apis/api-migracao-v2.yaml](apis/api-migracao-v2.yaml) - API v2.0 (nova)

```bash
# 1. Criar nova versão
apim api import -c apis/api-migracao-v2.yaml -s prod

# 2. Migrar clientes e depreciar API antiga
apim api upgrade-access -s prod \
  -n "*Minha API v2.0*" \
  -refAPIName "*Minha API v1.0*" \
  -refAPIDeprecate true \
  -refAPIRetire true \
  -refAPIRetireDate "31.12.2025"
```

### Exemplo: Remover Depreciação

```bash
apim api import -c apis/minha-api.yaml -s prod
```

**Arquivo de configuração** (`apis/minha-api.yaml`):
```yaml
name: Minha API
path: /api/v1/minha-api
state: published  # Volta para publicada
version: 1.0.0
organization: Minha Organização
```

## Referências

- [Documentação Oficial do APIM-CLI](https://github.com/Axway-API-Management-Plus/apim-cli/wiki)
- [Wiki: Environment Property Files](https://github.com/Axway-API-Management-Plus/apim-cli/wiki/8.2.-Environment-property-files)
- [CICLO_VIDA_API.md](CICLO_VIDA_API.md) - Guia completo sobre ciclo de vida de APIs

