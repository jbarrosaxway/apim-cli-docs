# Parâmetros de Configuração do APIM-CLI

Este documento descreve todos os parâmetros que podem ser configurados nos arquivos `env.properties` e `env.<stage>.properties`.

## Conexão com API Manager

### `host`
**Tipo**: String  
**Obrigatório**: Sim (para ambientes específicos)  
**Padrão**: Nenhum

Hostname ou endereço IP do servidor API Manager.

```properties
host=api-manager.example.com
```

### `port`
**Tipo**: Integer  
**Obrigatório**: Não  
**Padrão**: `8075`

Porta na qual o API Manager está escutando.

```properties
port=8075
```

### `username`
**Tipo**: String  
**Obrigatório**: Sim (para autenticação)  
**Padrão**: Nenhum

Nome de usuário para autenticação no API Manager. Pode ser um usuário Admin ou OrgAdmin.

```properties
username=apiadmin
```

**Recomendação**: Use variáveis de ambiente para produção:
```properties
username=${API_MANAGER_USER}
```

### `password`
**Tipo**: String  
**Obrigatório**: Sim (para autenticação)  
**Padrão**: Nenhum

Senha para autenticação no API Manager.

```properties
password=changeme
```

**Recomendação**: **SEMPRE** use variáveis de ambiente para produção:
```properties
password=${API_MANAGER_PASSWORD}
```

## Comportamento do CLI

### `force`
**Tipo**: Boolean  
**Obrigatório**: Não  
**Padrão**: `false`

Controla como mudanças breaking (que quebram compatibilidade) são aplicadas.

- **`false`** (padrão): Mudanças breaking requerem confirmação explícita ou uso do parâmetro `-force` no comando
- **`true`**: Permite aplicar mudanças breaking automaticamente sem confirmação adicional

**Uso típico**:
- **Desenvolvimento**: `force=true` (permite mudanças mais agressivas)
- **Produção**: `force=false` (requer confirmação explícita)

```properties
# Desenvolvimento
force=true

# Produção
force=false
```

### `ignoreQuotas`
**Tipo**: Boolean  
**Obrigatório**: Não  
**Padrão**: `false`

Ignora completamente as quotas configuradas nos arquivos de configuração de API.

- **`false`** (padrão): Quotas configuradas são aplicadas
- **`true`**: Quotas configuradas são ignoradas, mesmo que estejam definidas no arquivo de configuração

**Nota**: Diferente de `quotaMode=ignore`, que apenas não modifica quotas existentes.

```properties
ignoreQuotas=false
```

### `clientAppsMode`
**Tipo**: String (`add`, `replace`, `ignore`)  
**Obrigatório**: Não  
**Padrão**: `add`

Controla como aplicações clientes (Client Applications) configuradas são tratadas durante a importação de APIs.

**Valores possíveis**:

- **`add`** (padrão): Adiciona novas aplicações à lista existente. Aplicações já existentes não são removidas.
- **`replace`**: Substitui completamente a lista de aplicações. Remove acesso de aplicações que não estão na configuração.
- **`ignore`**: Ignora completamente as aplicações configuradas. Não adiciona nem remove aplicações.

**Exemplo**:
```properties
# Adicionar aplicações sem remover existentes
clientAppsMode=add

# Substituir completamente (remover aplicações não configuradas)
clientAppsMode=replace

# Ignorar aplicações configuradas
clientAppsMode=ignore
```

**Cenários de uso**:
- **`add`**: Quando você quer apenas adicionar novas aplicações sem afetar as existentes
- **`replace`**: Quando você quer garantir que apenas as aplicações configuradas tenham acesso
- **`ignore`**: Quando as aplicações são gerenciadas manualmente ou por outro processo

### `clientOrgsMode`
**Tipo**: String (`add`, `replace`, `ignore`)  
**Obrigatório**: Não  
**Padrão**: `add`

Controla como organizações clientes (Client Organizations) configuradas são tratadas durante a importação de APIs.

**Valores possíveis**:

- **`add`** (padrão): Adiciona novas organizações à lista existente. Organizações já existentes não são removidas.
- **`replace`**: Substitui completamente a lista de organizações. Remove acesso de organizações que não estão na configuração.
- **`ignore`**: Ignora completamente as organizações configuradas. Não adiciona nem remove organizações.

**Exemplo**:
```properties
# Adicionar organizações sem remover existentes
clientOrgsMode=add

# Substituir completamente (remover organizações não configuradas)
clientOrgsMode=replace

# Ignorar organizações configuradas
clientOrgsMode=ignore
```

### `quotaMode`
**Tipo**: String (`add`, `replace`, `ignore`)  
**Obrigatório**: Não  
**Padrão**: `add`

Controla como quotas são gerenciadas durante a importação de APIs.

**Valores possíveis**:

- **`add`** (padrão): Adiciona novas quotas à lista existente. Quotas existentes não são removidas.
- **`replace`**: Substitui completamente as quotas. Remove quotas existentes que não estão na configuração.
- **`ignore`**: Não modifica quotas existentes. Quotas configuradas são ignoradas.

**Exemplo**:
```properties
# Adicionar quotas sem remover existentes
quotaMode=add

# Substituir completamente (remover quotas não configuradas)
quotaMode=replace

# Não modificar quotas existentes
quotaMode=ignore
```

**Diferença entre `ignoreQuotas` e `quotaMode=ignore`**:
- **`ignoreQuotas=true`**: Ignora completamente qualquer quota configurada
- **`quotaMode=ignore`**: Não modifica quotas existentes, mas pode adicionar novas se necessário

## Proxy (Opcional)

### `httpProxyHost`
**Tipo**: String  
**Obrigatório**: Não  
**Padrão**: Nenhum

Hostname do servidor proxy HTTP/HTTPS.

```properties
httpProxyHost=proxy.example.com
```

### `httpProxyPort`
**Tipo**: Integer  
**Obrigatório**: Não (mas recomendado se `httpProxyHost` estiver definido)  
**Padrão**: Nenhum

Porta do servidor proxy.

```properties
httpProxyPort=8080
```

### `httpProxyUsername`
**Tipo**: String  
**Obrigatório**: Não  
**Padrão**: Nenhum

Nome de usuário para autenticação no proxy (se necessário).

```properties
httpProxyUsername=proxyuser
```

**Recomendação**: Use variáveis de ambiente:
```properties
httpProxyUsername=${PROXY_USER}
```

### `httpProxyPassword`
**Tipo**: String  
**Obrigatório**: Não  
**Padrão**: Nenhum

Senha para autenticação no proxy (se necessário).

```properties
httpProxyPassword=proxypass
```

**Recomendação**: **SEMPRE** use variáveis de ambiente:
```properties
httpProxyPassword=${PROXY_PASSWORD}
```

**Exemplo completo de configuração de proxy**:
```properties
httpProxyHost=proxy.example.com
httpProxyPort=8080
httpProxyUsername=${PROXY_USER}
httpProxyPassword=${PROXY_PASSWORD}
```

## Configurações Avançadas

### `apiBasepath`
**Tipo**: String  
**Obrigatório**: Não  
**Padrão**: `/api/portal/v1.4`

Caminho base da API REST do API Manager. Use este parâmetro se o endpoint da API REST não estiver no local padrão.

**Cenários de uso**:
- API Manager instalado em um contexto customizado
- API Manager atrás de um reverse proxy com path rewriting
- Versões diferentes do API Manager

```properties
# Padrão
apiBasepath=/api/portal/v1.4

# Exemplo com contexto customizado
apiBasepath=/fr/apim/v13/portal
```

### `retryDelay`
**Tipo**: Integer (milissegundos)  
**Obrigatório**: Não  
**Padrão**: `1000` (1 segundo)

Delay entre tentativas quando o CLI recebe respostas inesperadas da API REST do API Manager.

**Quando usar**:
- Ambiente com muitas APIs, aplicações ou organizações
- Latência de rede alta
- API Manager sob carga pesada
- Erros intermitentes de "Unknown API" logo após criar uma API

O CLI automaticamente tenta novamente requisições que falharam com respostas inesperadas. Este parâmetro controla o tempo de espera entre tentativas.

```properties
# Padrão: 1 segundo
retryDelay=1000

# Exemplo: 2 segundos
retryDelay=2000

# Exemplo: 3 segundos (para ambientes com alta latência)
retryDelay=3000
```

### `rollback`
**Tipo**: Boolean  
**Obrigatório**: Não  
**Padrão**: `true`

Controla se o CLI deve fazer rollback (reverter) mudanças em caso de erro.

- **`true`** (padrão): Em caso de erro, APIs criadas ou modificadas são revertidas para manter o API Manager em estado limpo
- **`false`**: APIs criadas ou modificadas são mantidas mesmo em caso de erro

**Quando desabilitar**:
- Debugging de problemas
- Quando você quer inspecionar o estado parcial após um erro
- Em ambientes de desenvolvimento onde rollback não é crítico

```properties
# Padrão: rollback habilitado
rollback=true

# Desabilitar rollback (não recomendado em produção)
rollback=false
```

### `validateRemoteHost`
**Tipo**: Boolean  
**Obrigatório**: Não  
**Padrão**: `true`

Controla se o CLI deve validar se um Remote Host configurado existe no API Manager.

- **`true`** (padrão): Valida se o Remote Host existe antes de criar/atualizar a API
- **`false`**: Não valida, permite criar APIs mesmo se o Remote Host não existir

**Quando desabilitar**:
- Remote Hosts são criados dinamicamente
- Você tem certeza que o Remote Host existe
- Ambientes de desenvolvimento onde validação não é crítica

```properties
# Padrão: validação habilitada
validateRemoteHost=true

# Desabilitar validação
validateRemoteHost=false
```

### `zeroDowntimeUpdate`
**Tipo**: Boolean  
**Obrigatório**: Não  
**Padrão**: `false`

Controla a estratégia de atualização de APIs publicadas.

**Comportamento padrão (`false`)**:
- APIs publicadas são despublicadas, atualizadas e republicadas
- Processo rápido (alguns segundos), mas causa breve downtime
- **Vantagem**: Preserva o API-ID e quotas de runtime das aplicações

**Com `zeroDowntimeUpdate=true`**:
- CLI sempre cria uma nova API, configura conforme a antiga e migra clientes
- Zero downtime, mas a nova API terá um novo ID
- **Desvantagem**: Quotas de runtime são perdidas (quotas configuradas são transferidas)

**Quando usar**:
- **`false`** (padrão): Maioria dos casos, especialmente quando preservar IDs é importante
- **`true`**: Quando zero downtime é crítico e perda de quotas de runtime é aceitável

```properties
# Padrão: atualização rápida com breve downtime
zeroDowntimeUpdate=false

# Zero downtime (nova API criada)
zeroDowntimeUpdate=true
```

## Parâmetros Apenas via Linha de Comando

Alguns parâmetros **não podem ser configurados via arquivo de propriedades** e devem ser passados diretamente na linha de comando.

### `overrideSpecBasePath`
**Tipo**: Boolean (flag)  
**Disponível**: Apenas via linha de comando  
**Padrão**: `false`

**⚠️ IMPORTANTE**: Este parâmetro **não pode ser configurado** em arquivos `env.properties`. Ele deve ser passado diretamente na linha de comando usando a flag `-overrideSpecBasePath`.

Controla como o `backendBasePath` do arquivo de configuração interage com a especificação da API (Swagger/OpenAPI).

**Comportamento padrão (`false` ou não especificado)**:
- O `backendBasePath` do arquivo de configuração atualiza o **ServiceProfile** da API
- A especificação (Swagger/OpenAPI) mantém seus valores originais ou é complementada apenas se faltar informação
- O `resourcePath` (parte da especificação) não é incluído no `backendBasePath` exportado

**Com `-overrideSpecBasePath` (flag ativada)**:
- O `backendBasePath` do arquivo de configuração **sobrescreve** os valores na especificação:
  - **Swagger 2.x**: Sobrescreve `host`, `schemes` e `basePath`
  - **OpenAPI 3.x**: Sobrescreve a URL na seção `servers`
- O **ServiceProfile** não é atualizado com o `backendBasePath` do arquivo (usa o valor da especificação)
- Na exportação, o `backendBasePath` inclui o `resourcePath` se presente
- Na comparação de ServiceProfiles, usa `contains` em vez de `equals`

**Restrições**:
- **Não funciona** para WSDL e WADL (o CLI automaticamente desabilita para esses tipos)
- Funciona apenas para **Swagger 2.x** e **OpenAPI 3.x**

**Quando usar**:
- Quando o `resourcePath` (definido na especificação) deve ser gerenciado pela especificação em vez do arquivo de configuração
- Quando você quer que o `backendBasePath` do arquivo de configuração sobrescreva completamente os valores da especificação
- Para resolver o issue [#354](https://github.com/Axway-API-Management-Plus/apim-cli/issues/354)

**Exemplo de uso**:
```bash
# Importar API com overrideSpecBasePath ativado
apim api import -c apis/petstore-api.yaml -s prod -overrideSpecBasePath

# Exportar API (o parâmetro afeta como o backendBasePath é exportado)
apim api export -n "PetStore API" -s prod -overrideSpecBasePath
```

**Nota**: Este parâmetro foi introduzido para resolver o issue [#354](https://github.com/Axway-API-Management-Plus/apim-cli/issues/354), permitindo que o `resourcePath` (parte da especificação) seja gerenciado pela especificação em vez do arquivo de configuração.

## Resumo dos Parâmetros

| Parâmetro | Tipo | Padrão | Categoria | Via Arquivo |
|-----------|------|--------|-----------|-------------|
| `host` | String | - | Conexão | ✅ |
| `port` | Integer | `8075` | Conexão | ✅ |
| `username` | String | - | Conexão | ✅ |
| `password` | String | - | Conexão | ✅ |
| `force` | Boolean | `false` | Comportamento | ✅ |
| `ignoreQuotas` | Boolean | `false` | Comportamento | ✅ |
| `clientAppsMode` | String | `add` | Comportamento | ✅ |
| `clientOrgsMode` | String | `add` | Comportamento | ✅ |
| `quotaMode` | String | `add` | Comportamento | ✅ |
| `httpProxyHost` | String | - | Proxy | ✅ |
| `httpProxyPort` | Integer | - | Proxy | ✅ |
| `httpProxyUsername` | String | - | Proxy | ✅ |
| `httpProxyPassword` | String | - | Proxy | ✅ |
| `apiBasepath` | String | `/api/portal/v1.4` | Avançado | ✅ |
| `retryDelay` | Integer | `1000` | Avançado | ✅ |
| `rollback` | Boolean | `true` | Avançado | ✅ |
| `validateRemoteHost` | Boolean | `true` | Avançado | ✅ |
| `zeroDowntimeUpdate` | Boolean | `false` | Avançado | ✅ |
| `overrideSpecBasePath` | Boolean | `false` | Avançado | ❌ (apenas CLI) |

## Exemplo de Configuração Completa

```properties
# Conexão com API Manager
host=api-manager.example.com
port=8075
username=${API_MANAGER_USER}
password=${API_MANAGER_PASSWORD}

# Comportamento do CLI
force=false
ignoreQuotas=false
clientAppsMode=add
clientOrgsMode=add
quotaMode=add

# Proxy (opcional)
httpProxyHost=${PROXY_HOST}
httpProxyPort=8080
httpProxyUsername=${PROXY_USER}
httpProxyPassword=${PROXY_PASSWORD}

# Configurações avançadas
apiBasepath=/api/portal/v1.4
retryDelay=1000
rollback=true
validateRemoteHost=true
zeroDowntimeUpdate=false
```

## Configuração por Ambiente

Você pode ter diferentes valores para cada ambiente:

**`env.dev.properties`**:
```properties
host=localhost
username=apiadmin
password=changeme
force=true
validateRemoteHost=false
```

**`env.prod.properties`**:
```properties
host=${PROD_API_MANAGER_HOST}
username=${PROD_API_MANAGER_USER}
password=${PROD_API_MANAGER_PASSWORD}
force=false
validateRemoteHost=true
zeroDowntimeUpdate=true
clientAppsMode=ignore
clientOrgsMode=ignore
```

## Referências

- [Documentação Oficial do APIM-CLI](https://github.com/Axway-API-Management-Plus/apim-cli/wiki)
- [Exemplos no Repositório](https://github.com/Axway-API-Management-Plus/apim-cli/tree/develop/examples)






