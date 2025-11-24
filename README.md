# Guia de Uso de Arquivos de Ambiente no APIM-CLI

Este guia explica como usar arquivos de configuração por ambiente no Axway API-Management CLI (apim-cli).

## Visão Geral

O APIM-CLI suporta dois tipos de arquivos de configuração por ambiente:

1. **Arquivos de Propriedades de Ambiente** (`env.properties` e `env.<stage>.properties`)
   - Contêm configurações de conexão e parâmetros globais
   - Usados com o parâmetro `-s` ou `--stage`

2. **Arquivos de Configuração de API/App/Org por Ambiente** (`config.yaml` e `config.<stage>.yaml`)
   - Contêm configurações específicas da entidade (API, Application, Organization)
   - Permitem diferentes configurações para diferentes ambientes
   - O APIM-CLI suporta tanto YAML quanto JSON, mas este guia usa YAML

## Arquivos de Propriedades de Ambiente

### Estrutura de Arquivos

O CLI procura arquivos de propriedades na seguinte ordem:

1. **Arquivo Base**: `env.properties`
   - Configurações comuns a todos os ambientes
   - Localização (em ordem de precedência):
     - Se `-apimCLIHome` for fornecido no comando: `{apimCLIHome}/conf/env.properties`
     - Se `AXWAY_APIM_CLI_HOME` estiver definido: `$AXWAY_APIM_CLI_HOME/conf/env.properties`
     - Caso contrário: classpath ou `env.properties` no diretório atual (não em `conf/`)
   
   **Importante**: O CLI **NÃO** procura automaticamente em `conf/` do diretório atual. Você deve definir `AXWAY_APIM_CLI_HOME` ou usar `-apimCLIHome`. Veja [COMO_FUNCIONA_LOCALIZACAO.md](COMO_FUNCIONA_LOCALIZACAO.md) para detalhes.

2. **Arquivo Específico do Stage**: `env.<stage>.properties`
   - Configurações específicas do ambiente
   - Sobrescreve propriedades do arquivo base
   - Exemplo: `env.prod.properties`, `env.dev.properties`, `env.qa.properties`

### Propriedades Principais

As propriedades mais comuns nos arquivos de ambiente são:

```properties
# Conexão com API Manager
host=api-manager.example.com
port=8075
username=apiadmin
password=changeme

# Comportamento do CLI
force=false
ignoreQuotas=false
clientAppsMode=add
clientOrgsMode=add
quotaMode=add

# Proxy (opcional)
httpProxyHost=proxy.example.com
httpProxyPort=8080
httpProxyUsername=proxyuser
httpProxyPassword=proxypass

# Configurações avançadas
apiBasepath=/api/portal/v1.4
retryDelay=1000
rollback=true
validateRemoteHost=true
zeroDowntimeUpdate=false
```

Para uma descrição detalhada de todos os parâmetros, consulte [PARAMETROS_CONFIGURACAO.md](PARAMETROS_CONFIGURACAO.md).

### Uso de Variáveis de Ambiente do Sistema Operacional

Você pode usar variáveis do sistema operacional nos arquivos de propriedades:

```properties
# Exemplo usando variável do sistema
host=${API_MANAGER_HOST}
username=${API_MANAGER_USER}
password=${API_MANAGER_PASSWORD}

# Exemplo combinando texto e variável
host=api-${ENVIRONMENT}.example.com
```

### Comandos com Arquivos de Ambiente

#### Listar APIs

```bash
# Usando ambiente 'dev'
apim api get -s dev

# Usando ambiente 'prod' com saída JSON
apim api get -s prod -o json

# Usando ambiente 'qa' com filtro
apim api get -s qa -n "PetStore*"
```

#### Importar API

```bash
# Importar API usando ambiente 'dev'
apim api import -c api-config.yaml -s dev

# Importar API usando ambiente 'prod'
apim api import -c api-config.yaml -s prod
```

#### Gerenciar Aplicações

```bash
# Listar aplicações no ambiente 'dev'
apim app get -s dev

# Importar aplicação no ambiente 'prod'
apim app import -c app-config.yaml -s prod
```

#### Gerenciar Organizações

```bash
# Listar organizações no ambiente 'qa'
apim org get -s qa

# Importar organização no ambiente 'dev'
apim org import -c org-config.yaml -s dev
```

## Arquivos de Configuração por Ambiente

### Estrutura de Arquivos

Além dos arquivos de propriedades, você pode ter arquivos de configuração específicos por ambiente:

1. **Arquivo Base**: `config.yaml`
   - Configuração base da entidade (API, App, Org)

2. **Arquivo Específico do Stage**: `config.<stage>.yaml`
   - Configurações específicas do ambiente
   - Mescla com o arquivo base (sobrescreve propriedades)

> **Nota**: O APIM-CLI suporta tanto YAML quanto JSON. Este guia usa YAML por ser mais legível e fácil de manter.

### Exemplo: Configuração de API por Ambiente

**Arquivo Base**: `api-config.yaml`
```yaml
name: Minha API
path: /api/v1
version: 1.0.0
state: unpublished
organization: API Development
apiSpecification:
  resource: petstore.json
```

**Arquivo para Produção**: `api-config.prod.yaml`
```yaml
name: Minha API - Produção
state: published
image: api-icon.jpg
```

**Comando para importar em produção**:
```bash
apim api import -c api-config.yaml -s prod
```

O CLI automaticamente:
1. Carrega `api-config.yaml` (base)
2. Carrega `api-config.prod.yaml` (sobrescreve propriedades)
3. Usa `env.prod.properties` para conexão

### Especificando Arquivo de Configuração Manualmente

Você também pode especificar o arquivo de configuração do stage manualmente:

```bash
apim api import -c api-config.yaml -s prod -stageConfig api-config-prod-override.yaml
```

## Exemplos Práticos

### Exemplo 1: Configuração Básica Multi-Ambiente

**Estrutura de diretórios:**
```
projeto/
├── conf/
│   ├── env.properties          # Configuração base
│   ├── env.dev.properties       # Configuração desenvolvimento
│   ├── env.qa.properties        # Configuração QA
│   └── env.prod.properties      # Configuração produção
├── apis/
│   ├── petstore-api.yaml        # Configuração base da API
│   ├── petstore-api.dev.yaml    # Override para dev
│   └── petstore-api.prod.yaml   # Override para prod
└── apps/
    ├── myapp.yaml
    └── myapp.prod.yaml
```

**Comandos:**
```bash
# Desenvolvimento
apim api import -c apis/petstore-api.yaml -s dev

# QA
apim api import -c apis/petstore-api.yaml -s qa

# Produção
apim api import -c apis/petstore-api.yaml -s prod
```

### Exemplo 2: Usando Variáveis de Ambiente

**Arquivo `env.properties`:**
```properties
# Configuração base
port=8075
force=false
```

**Arquivo `env.prod.properties`:**
```properties
# Produção usa variáveis do sistema
host=${API_MANAGER_PROD_HOST}
username=${API_MANAGER_PROD_USER}
password=${API_MANAGER_PROD_PASS}
force=false
```

**Arquivo `env.dev.properties`:**
```properties
# Desenvolvimento usa valores fixos
host=localhost
username=apiadmin
password=changeme
force=true
```

### Exemplo 3: Configuração de API com Overrides por Ambiente

**Arquivo `api-config.yaml` (base):**
```yaml
name: PetStore API
path: /petstore/v1
version: 1.0.0
state: unpublished
organization: API Development
apiSpecification:
  resource: petstore.json
securityProfiles:
  - name: _default
    isDefault: true
    devices:
      - name: API Key
        type: apiKey
```

**Arquivo `api-config.prod.yaml` (produção):**
```yaml
name: PetStore API - Produção
state: published
image: petstore-icon.jpg
vhost: api.prod.example.com
```

**Arquivo `api-config.dev.yaml` (desenvolvimento):**
```yaml
name: PetStore API - Dev
state: unpublished
vhost: api.dev.example.com
```

## Ordem de Precedência

Quando o CLI carrega configurações, a ordem de precedência é:

1. **Propriedades de Ambiente**:
   - `env.<stage>.properties` (sobrescreve)
   - `env.properties` (base)

2. **Configuração de Entidade**:
   - `config.<stage>.yaml` (sobrescreve)
   - `config.yaml` (base)

3. **Parâmetros de Linha de Comando**:
   - Qualquer parâmetro passado via CLI tem a maior precedência

## Variáveis de Ambiente do Sistema

O CLI também suporta variáveis de ambiente do sistema operacional diretamente nos arquivos YAML de configuração:

**Exemplo em `api-config.yaml`:**
```yaml
name: API ${ENVIRONMENT}
description: API rodando em ${ENVIRONMENT}
vhost: api.${ENVIRONMENT}.example.com
```

As variáveis são resolvidas usando:
1. Propriedades dos arquivos `env.properties`
2. Variáveis de ambiente do sistema operacional
3. Propriedades do sistema Java

## Dicas e Boas Práticas

1. **Nunca commite senhas**: Use variáveis de ambiente do sistema para credenciais
2. **Use arquivos `.sample`**: Mantenha templates sem valores sensíveis
3. **Organize por ambiente**: Mantenha arquivos de ambiente separados por diretório ou prefixo
4. **Documente variáveis**: Mantenha um README listando todas as variáveis necessárias
5. **Validação**: Sempre valide configurações antes de aplicar em produção

## Troubleshooting

### Arquivo de ambiente não encontrado

Se o CLI não encontrar o arquivo de ambiente:

1. Verifique se `AXWAY_APIM_CLI_HOME` está definido corretamente
2. Verifique se o arquivo está no diretório `conf/` relativo ao `AXWAY_APIM_CLI_HOME`
3. Verifique se o arquivo está no diretório atual
4. Verifique se o nome do arquivo está correto: `env.<stage>.properties`

### Variáveis não resolvidas

Se variáveis não estão sendo resolvidas:

1. Verifique se a variável está definida no sistema operacional
2. Verifique se a sintaxe está correta: `${VARIAVEL}`
3. Verifique se a variável está definida no arquivo `env.properties` correspondente

### Configuração não aplicada

Se configurações do stage não estão sendo aplicadas:

1. Verifique se o parâmetro `-s` está correto
2. Verifique se o arquivo `config.<stage>.yaml` existe
3. Verifique se as propriedades no arquivo de stage estão corretas

## Documentação Adicional

- **[PARAMETROS_CONFIGURACAO.md](PARAMETROS_CONFIGURACAO.md)** - Documentação completa de todos os parâmetros de configuração
- **[CICLO_VIDA_API.md](CICLO_VIDA_API.md)** - Guia completo sobre gerenciamento do ciclo de vida de APIs (deprecated, retired, deleted)
- **[IDENTIFICACAO_API.md](IDENTIFICACAO_API.md)** - Como o CLI identifica APIs únicas e evita sobrescrever APIs existentes
- **[COMO_FUNCIONA_LOCALIZACAO.md](COMO_FUNCIONA_LOCALIZACAO.md)** - Como o CLI localiza arquivos de configuração
- **[VARIAVEIS_AMBIENTE.md](VARIAVEIS_AMBIENTE.md)** - Guia de variáveis de ambiente do sistema
- **[COMANDOS.md](COMANDOS.md)** - Exemplos práticos de comandos
- **[INICIO_RAPIDO.md](INICIO_RAPIDO.md)** - Guia rápido de início

## Arquivos de Exemplo

Esta documentação inclui arquivos YAML de exemplo organizados por categoria:

### APIs (`apis/`)
- **Identificação de APIs**: Exemplos demonstrando como versão, vhost e apiRoutingKey afetam a identificação
  - [api-identificacao-v1.yaml](apis/api-identificacao-v1.yaml), [api-identificacao-v2.yaml](apis/api-identificacao-v2.yaml)
  - [api-identificacao-vhost.yaml](apis/api-identificacao-vhost.yaml), [api-identificacao-vhost2.yaml](apis/api-identificacao-vhost2.yaml)
  - [api-identificacao-routingkey.yaml](apis/api-identificacao-routingkey.yaml), [api-identificacao-routingkey-v2.yaml](apis/api-identificacao-routingkey-v2.yaml)
- **Ciclo de Vida**: Exemplos de diferentes estados
  - [api-ciclo-vida-exemplo.yaml](apis/api-ciclo-vida-exemplo.yaml) (unpublished)
  - [api-ciclo-vida-exemplo.published.yaml](apis/api-ciclo-vida-exemplo.published.yaml)
  - [api-ciclo-vida-exemplo.deprecated.yaml](apis/api-ciclo-vida-exemplo.deprecated.yaml)
  - [api-ciclo-vida-exemplo.retirementDate.yaml](apis/api-ciclo-vida-exemplo.retirementDate.yaml)
- **Migração**: Exemplos para migração de versão
  - [api-migracao-v1.yaml](apis/api-migracao-v1.yaml), [api-migracao-v2.yaml](apis/api-migracao-v2.yaml)
- **Configuração por Ambiente**: Exemplos com overrides
  - [petstore-api.yaml](apis/petstore-api.yaml) + [petstore-api.dev.yaml](apis/petstore-api.dev.yaml), [petstore-api.qa.yaml](apis/petstore-api.qa.yaml), [petstore-api.prod.yaml](apis/petstore-api.prod.yaml)
- **Exemplo Completo**: [api-completa-exemplo.yaml](apis/api-completa-exemplo.yaml) - Referência completa de todos os campos
- **Documentação**: [apis/README.md](apis/README.md) - Guia completo dos exemplos de APIs

### Aplicações (`apps/`)
- [myapp.yaml](apps/myapp.yaml), [myapp.prod.yaml](apps/myapp.prod.yaml) - Exemplo básico com override
- [app-simples-com-api.yaml](apps/app-simples-com-api.yaml) - Aplicação com acesso a uma API
- [app-multiplas-apis.yaml](apps/app-multiplas-apis.yaml) - Aplicação com acesso a múltiplas APIs
- [app-completa-com-apis.yaml](apps/app-completa-com-apis.yaml) - Aplicação completa com APIs, credenciais e quotas
- [app-com-oauth-e-apis.yaml](apps/app-com-oauth-e-apis.yaml) - Aplicação com OAuth e APIs
- [app-com-quotas-por-api.yaml](apps/app-com-quotas-por-api.yaml) - Aplicação com quotas específicas por API
- **Documentação**: [apps/EXEMPLOS_APIS.md](apps/EXEMPLOS_APIS.md) - Guia de aplicações com acesso a APIs

### Organizações (`orgs/`)
- [partner-org.yaml](orgs/partner-org.yaml), [partner-org.prod.yaml](orgs/partner-org.prod.yaml) - Exemplo de organização com override

### Configurações (`conf/`)
- [env.properties.sample](conf/env.properties.sample) - Template base de propriedades
- [env.dev.properties.sample](conf/env.dev.properties.sample), [env.qa.properties.sample](conf/env.qa.properties.sample), [env.prod.properties.sample](conf/env.prod.properties.sample) - Templates por ambiente

## Referências

- [Documentação Oficial do APIM-CLI](https://github.com/Axway-API-Management-Plus/apim-cli/wiki)
- [Wiki: Environment Property Files](https://github.com/Axway-API-Management-Plus/apim-cli/wiki/8.2.-Environment-property-files)
- [Exemplos no Repositório](https://github.com/Axway-API-Management-Plus/apim-cli/tree/develop/examples)

