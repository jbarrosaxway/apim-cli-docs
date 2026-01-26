# Exemplos de Configuração de APIs

Esta pasta contém exemplos práticos de configuração de APIs em YAML para uso com o APIM-CLI.

## Estrutura dos Arquivos

### Exemplos por Tema

#### 1. Identificação de APIs

Demonstram como o CLI identifica APIs únicas e quando cria novas APIs vs atualiza existentes:

- **`api-identificacao-v1.yaml`** - API v1.0 (base)
- **`api-identificacao-v2.yaml`** - API v2.0 (mesmo path, versão diferente = nova API)
- **`api-identificacao-vhost.yaml`** - API com vhost definido
- **`api-identificacao-vhost2.yaml`** - API com vhost diferente (mesmo path/version, vhost diferente = nova API)
- **`api-identificacao-routingkey.yaml`** - API com apiRoutingKey (query string versioning)
- **`api-identificacao-routingkey-v2.yaml`** - API com apiRoutingKey diferente

**Uso**: Demonstra que versão, vhost ou apiRoutingKey diferentes criam novas APIs.

#### 2. Ciclo de Vida de APIs

Demonstram os diferentes estados do ciclo de vida:

- **`api-ciclo-vida-exemplo.yaml`** - API base (unpublished)
- **`api-ciclo-vida-exemplo.published.yaml`** - API publicada
- **`api-ciclo-vida-exemplo.deprecated.yaml`** - API depreciada
- **`api-ciclo-vida-exemplo.retirementDate.yaml`** - API depreciada com data de aposentadoria

**Uso**: Demonstra como gerenciar estados (unpublished, published, deprecated) e retirementDate.

#### 3. Migração de APIs

Demonstram como criar novas versões e migrar clientes:

- **`api-migracao-v1.yaml`** - API v1.0 (antiga)
- **`api-migracao-v2.yaml`** - API v2.0 (nova, com instruções de migração)

**Uso**: Demonstra processo de migração de versão usando `upgrade-access`.

#### 4. Configuração por Ambiente

Demonstram configuração base com overrides por ambiente:

- **`petstore-api.yaml`** - Configuração base
- **`petstore-api.dev.yaml`** - Override para desenvolvimento
- **`petstore-api.qa.yaml`** - Override para QA
- **`petstore-api.prod.yaml`** - Override para produção

**Uso**: Demonstra como usar arquivos de stage para diferentes ambientes.

#### 5. Exemplo Completo

- **`api-completa-exemplo.yaml`** - API com todos os campos principais documentados

**Uso**: Referência completa de todos os campos disponíveis.

#### 6. Tags em Métodos

- **`api-metodos-com-tags-exemplo.yaml`** - API com tags configuradas em métodos individuais

**Uso**: Demonstra como incluir tags em métodos específicos da API para categorização e organização.

## Como Usar

### Exemplo 1: Importar API com Versão Diferente

```bash
# Importar v1.0
apim api import -c apis/api-identificacao-v1.yaml -s prod

# Importar v2.0 (cria nova API, não sobrescreve v1.0)
apim api import -c apis/api-identificacao-v2.yaml -s prod
```

### Exemplo 2: Gerenciar Ciclo de Vida

```bash
# Criar API não publicada
apim api import -c apis/api-ciclo-vida-exemplo.yaml -s dev

# Publicar API
apim api import -c apis/api-ciclo-vida-exemplo.published.yaml -s dev

# Depreciar API
apim api import -c apis/api-ciclo-vida-exemplo.deprecated.yaml -s dev -force

# Depreciar com data de aposentadoria
apim api import -c apis/api-ciclo-vida-exemplo.retirementDate.yaml -s dev -force
```

### Exemplo 3: Migrar Versão

```bash
# 1. Criar nova versão (não sobrescreve v1.0)
apim api import -c apis/api-migracao-v2.yaml -s prod

# 2. Migrar clientes e depreciar v1.0
apim api upgrade-access -s prod \
  -n "Minha API v2.0" \
  -refAPIName "Minha API v1.0" \
  -refAPIDeprecate true \
  -refAPIRetire true \
  -refAPIRetireDate "2025-12-31"
```

### Exemplo 4: Usar Configuração por Ambiente

```bash
# Desenvolvimento (usa petstore-api.yaml + petstore-api.dev.yaml)
apim api import -c apis/petstore-api.yaml -s dev

# Produção (usa petstore-api.yaml + petstore-api.prod.yaml)
apim api import -c apis/petstore-api.yaml -s prod
```

## Campos de Identificação

**Importante**: O CLI identifica APIs únicas usando:
- `path` (basepath)
- `vhost` (virtual host, pode ser null)
- Versão (determinada por `apiRoutingKey` se existir, senão `version`)

**O campo `name` NÃO é usado para identificação!**

### Exemplo 5: Tags em Métodos

```bash
# Importar API com tags em métodos
apim api import -c apis/api-metodos-com-tags-exemplo.yaml -s prod

# Exportar API incluindo métodos e tags
apim api export -s prod -n "API com Métodos e Tags" -exportMethods true
```

## Referências

- [IDENTIFICACAO_API.md](../IDENTIFICACAO_API.md) - Como o CLI identifica APIs
- [CICLO_VIDA_API.md](../CICLO_VIDA_API.md) - Gerenciamento de ciclo de vida
- [TAGS_EM_METODOS.md](../TAGS_EM_METODOS.md) - Como incluir tags em métodos
- [README.md](../README.md) - Documentação principal






