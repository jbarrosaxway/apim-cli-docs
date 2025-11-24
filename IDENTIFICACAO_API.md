# Como o APIM-CLI Identifica APIs Únicas

Este documento explica como o APIM-CLI identifica se uma API já existe e decide entre atualizar uma API existente ou criar uma nova.

## Campos Usados para Identificação

O APIM-CLI identifica uma API única usando a combinação dos seguintes campos:

1. **`path`** (basepath) - O caminho da API (ex: `/api/v1/petstore`)
2. **`vhost`** (virtual host) - O host virtual (opcional, pode ser `null`)
3. **Versão** - Determinada pela seguinte prioridade:
   - Se `apiRoutingKey` (query string version) estiver definido, ele é usado
   - Caso contrário, `version` é usado

**Fórmula de Identificação**: `path + "###" + vhost + "###" + versão`

Onde `versão` = `apiRoutingKey` (se existir) OU `version` (se `apiRoutingKey` não existir)

**Importante**: 
- O campo `name` (nome da API) **NÃO** é usado para identificar APIs únicas!
- `apiRoutingKey` tem **prioridade** sobre `version` quando ambos estão definidos

## Comportamento do CLI

### Quando Atualiza uma API Existente

O CLI **atualiza** uma API existente quando **TODOS** os campos de identificação são iguais:

- Mesmo `path`
- Mesmo `vhost` (ou ambos `null`)
- Mesma versão (determinada por `apiRoutingKey` se existir, senão `version`)

**Nota**: Se `apiRoutingKey` estiver definido, ele é usado em vez de `version` para identificação.

### Quando Cria uma Nova API

O CLI **cria uma nova API** quando **QUALQUER** campo de identificação é diferente:

- `path` diferente
- **OU** `vhost` diferente
- **OU** versão diferente (se `apiRoutingKey` estiver definido, compara `apiRoutingKey`; senão, compara `version`)

**Nota**: Se uma API tem `apiRoutingKey` e outra não tem, elas são consideradas diferentes, mesmo que tenham o mesmo `version`.

## Exemplos Práticos

### Exemplo 1: Mesmo Path, Versão Diferente → Nova API

**API v1.0**:
```yaml
name: Minha API
path: /api/v1/minha-api
version: 1.0.0
```

**API v2.0**:
```yaml
name: Minha API
path: /api/v1/minha-api
version: 2.0.0
```

**Resultado**: ✅ **Cria uma nova API** (versão diferente)

### Exemplo 2: Mesmo Path, Mesma Versão → Atualiza API

**API Original**:
```yaml
name: Minha API
path: /api/v1/minha-api
version: 1.0.0
```

**API Atualizada**:
```yaml
name: Minha API Nova
path: /api/v1/minha-api
version: 1.0.0
```

**Resultado**: ⚠️ **Atualiza a API existente** (mesmo path e versão, mesmo que o nome seja diferente)

### Exemplo 3: Path Diferente → Nova API

**API Original**:
```yaml
name: Minha API
path: /api/v1/minha-api
version: 1.0.0
```

**API Nova**:
```yaml
name: Minha API
path: /api/v2/minha-api
version: 1.0.0
```

**Resultado**: ✅ **Cria uma nova API** (path diferente)

### Exemplo 4: VHost Diferente → Nova API

**Arquivos de exemplo disponíveis**:
- [apis/api-identificacao-vhost.yaml](apis/api-identificacao-vhost.yaml) - API com vhost
- [apis/api-identificacao-vhost2.yaml](apis/api-identificacao-vhost2.yaml) - API com vhost diferente

**API Original**:
```yaml
name: Minha API
path: /api/v1/minha-api
version: 1.0.0
vhost: api.example.com
```

**API Nova**:
```yaml
name: Minha API
path: /api/v1/minha-api
version: 1.0.0
vhost: api2.example.com
```

**Resultado**: ✅ **Cria uma nova API** (vhost diferente)

### Exemplo 5: apiRoutingKey vs Version

**Arquivos de exemplo disponíveis**:
- [apis/api-identificacao-routingkey.yaml](apis/api-identificacao-routingkey.yaml) - API com apiRoutingKey
- [apis/api-identificacao-routingkey-v2.yaml](apis/api-identificacao-routingkey-v2.yaml) - API com apiRoutingKey diferente

**API com Version**:
```yaml
name: Minha API
path: /api/v1/minha-api
version: 1.0.0
```

**API com apiRoutingKey**:
```yaml
name: Minha API
path: /api/v1/minha-api
version: 1.0.0
apiRoutingKey: v1
```

**Resultado**: ✅ **Cria uma nova API** (apiRoutingKey tem prioridade sobre version, então são consideradas diferentes)

**Nota**: Se ambas tiverem `apiRoutingKey`, elas são comparadas pelo `apiRoutingKey`, não pelo `version`.

## Como Evitar Sobrescrever uma API

### Opção 1: Usar Versão Diferente (Recomendado)

A forma mais comum de evitar sobrescrever é usar uma versão diferente:

```yaml
# API v1.0
name: Minha API
path: /api/v1/minha-api
version: 1.0.0

# API v2.0 (não sobrescreve v1.0)
name: Minha API
path: /api/v1/minha-api
version: 2.0.0
```

### Opção 2: Usar Path Diferente

Você pode usar paths diferentes para diferentes versões:

```yaml
# API v1.0
name: Minha API
path: /api/v1/minha-api
version: 1.0.0

# API v2.0 (não sobrescreve v1.0)
name: Minha API
path: /api/v2/minha-api
version: 2.0.0
```

### Opção 3: Usar VHost Diferente

Se você tem múltiplos virtual hosts, pode usar isso para diferenciar:

```yaml
# API no vhost 1
name: Minha API
path: /api/v1/minha-api
version: 1.0.0
vhost: api.example.com

# API no vhost 2 (não sobrescreve)
name: Minha API
path: /api/v1/minha-api
version: 1.0.0
vhost: api2.example.com
```

### Opção 4: Usar Query String Version (apiRoutingKey)

Você pode usar query string versioning. **Importante**: `apiRoutingKey` tem prioridade sobre `version`:

```yaml
# API com query string v1
name: Minha API
path: /api/v1/minha-api
version: 1.0.0
apiRoutingKey: v1

# API com query string v2 (não sobrescreve)
name: Minha API
path: /api/v1/minha-api
version: 1.0.0
apiRoutingKey: v2
```

**Atenção**: Se uma API tem `apiRoutingKey` e outra não tem (mesmo que tenham o mesmo `version`), elas são consideradas diferentes:

```yaml
# API sem apiRoutingKey
name: Minha API
path: /api/v1/minha-api
version: 1.0.0

# API com apiRoutingKey (mesmo version, mas cria nova API)
name: Minha API
path: /api/v1/minha-api
version: 1.0.0
apiRoutingKey: v1
```

**Resultado**: ✅ Cria uma nova API (presença/ausência de `apiRoutingKey` faz diferença)

## Cenários Comuns

### Cenário 1: Publicar Nova Versão sem Sobrescrever

**Objetivo**: Ter v1.0 e v2.0 coexistindo

**Solução**: Use versões diferentes

**Arquivos de exemplo disponíveis**:
- [apis/api-identificacao-v1.yaml](apis/api-identificacao-v1.yaml) - API v1.0
- [apis/api-identificacao-v2.yaml](apis/api-identificacao-v2.yaml) - API v2.0 (versão diferente)

```yaml
# apis/api-identificacao-v1.yaml
name: Minha API
path: /api/v1/minha-api
version: 1.0.0

# apis/api-identificacao-v2.yaml
name: Minha API
path: /api/v1/minha-api
version: 2.0.0
```

```bash
# Importar v1.0
apim api import -c apis/api-identificacao-v1.yaml -s prod

# Importar v2.0 (cria nova API, não sobrescreve v1.0)
apim api import -c apis/api-identificacao-v2.yaml -s prod
```

### Cenário 2: Atualizar API Existente

**Objetivo**: Atualizar configuração da API v1.0

**Solução**: Use o mesmo path e versão

```yaml
# apis/minha-api.yaml (mesmo path e versão)
name: Minha API Atualizada
path: /api/v1/minha-api
version: 1.0.0
# ... outras mudanças
```

```bash
# Atualiza a API existente
apim api import -c apis/minha-api.yaml -s prod
```

### Cenário 3: Migrar de v1.0 para v2.0

**Objetivo**: Criar v2.0 e migrar clientes de v1.0

**Solução**: Use `upgrade-access` após criar v2.0

```bash
# 1. Criar v2.0 (não sobrescreve v1.0)
apim api import -c apis/minha-api-v2.yaml -s prod

# 2. Migrar clientes e depreciar v1.0
apim api upgrade-access -s prod \
  -n "Minha API v2.0" \
  -refAPIName "Minha API v1.0" \
  -refAPIDeprecate true \
  -refAPIRetireDate "2025-12-31"
```

## Verificando APIs Existentes

Antes de importar, você pode verificar quais APIs já existem:

```bash
# Listar todas as APIs
apim api get -s prod

# Filtrar por nome
apim api get -s prod -n "Minha API*"

# Filtrar por path
apim api get -s prod -a "/api/v1/minha-api"
```

## Resumo

| Situação | Path | VHost | Versão* | Resultado |
|----------|------|-------|---------|-----------|
| Atualizar | Igual | Igual | Igual | ✅ Atualiza |
| Nova API | Diferente | - | - | ✅ Cria nova |
| Nova API | Igual | - | **Diferente** | ✅ Cria nova |
| Nova API | Igual | **Diferente** | - | ✅ Cria nova |

\* **Versão** = `apiRoutingKey` (se existir) OU `version` (se `apiRoutingKey` não existir)

**Regras Importantes**:
- Se `apiRoutingKey` estiver definido, ele é usado em vez de `version` para identificação
- Se uma API tem `apiRoutingKey` e outra não tem, elas são consideradas diferentes (mesmo que `version` seja igual)
- `vhost` pode ser `null` - APIs sem vhost são agrupadas separadamente de APIs com vhost

## Importante

⚠️ **O nome da API (`name`) NÃO é usado para identificação!**

Mesmo que você mude o nome, se o `path`, `vhost` e versão forem iguais, o CLI vai atualizar a API existente.

```yaml
# API Original
name: API Antiga
path: /api/v1/minha-api
version: 1.0.0

# API "Nova" (mesmo path, vhost e versão)
name: API Nova
path: /api/v1/minha-api
version: 1.0.0
```

**Resultado**: ⚠️ Atualiza a API existente (muda o nome, mas é a mesma API)

## Comportamento Especial: Múltiplas APIs com Mesmos Critérios

Se houver múltiplas APIs que correspondem aos mesmos critérios de identificação (path, vhost, versão), o CLI usa a seguinte lógica de fallback:

1. **Primeiro**: Tenta encontrar uma API única baseada na chave completa (`path + "###" + vhost + "###" + versão`)
2. **Se múltiplas APIs encontradas com a mesma chave**: Prefere a API com estado `published` (se houver)
3. **Se nenhuma única ou nenhuma published**: Lança erro `No unique API found`

**Recomendação**: Sempre garanta que suas APIs tenham identificação única usando `path`, `vhost` e `version`/`apiRoutingKey`.

## Casos Especiais Importantes

### Caso 1: VHost Null vs VHost Definido

APIs sem `vhost` (null) são tratadas separadamente de APIs com `vhost` definido:

```yaml
# API sem vhost
path: /api/v1/minha-api
version: 1.0.0
# vhost não definido (null)

# API com vhost (mesmo path e version)
path: /api/v1/minha-api
version: 1.0.0
vhost: api.example.com
```

**Resultado**: ✅ São APIs diferentes (vhost null ≠ vhost definido)

### Caso 2: apiRoutingKey vs Version

Quando `apiRoutingKey` está definido, ele **substitui** `version` para identificação:

```yaml
# API 1: Sem apiRoutingKey, usa version
path: /api/v1/minha-api
version: 1.0.0

# API 2: Com apiRoutingKey, usa apiRoutingKey (ignora version)
path: /api/v1/minha-api
version: 1.0.0
apiRoutingKey: v1
```

**Resultado**: ✅ São APIs diferentes (uma usa `version`, outra usa `apiRoutingKey`)

### Caso 3: Quando Não Especifica vhost ou apiRoutingKey

Se você não especificar `vhost` ou `apiRoutingKey` na configuração, o CLI busca APIs que também não tenham esses campos:

```yaml
# Sua configuração
path: /api/v1/minha-api
version: 1.0.0
# vhost não especificado
# apiRoutingKey não especificado
```

O CLI buscará APIs com:
- Mesmo `path`
- `vhost` = `null`
- `version` = `1.0.0` (e `apiRoutingKey` = `null`)

**Importante**: Se existir uma API com o mesmo path mas com `vhost` ou `apiRoutingKey` definidos, ela **não** será considerada a mesma API.

### Caso 4: Múltiplas APIs Publicadas

Se houver múltiplas APIs publicadas com os mesmos critérios, o CLI lançará erro:

```
No unique API found. Found 2 APIs based on filter: ...
```

**Solução**: Use `vhost` ou `apiRoutingKey` para diferenciar, ou garanta que apenas uma API tenha esses critérios.

## Referências

- [CICLO_VIDA_API.md](CICLO_VIDA_API.md) - Gerenciamento de ciclo de vida
- [Documentação Oficial do APIM-CLI](https://github.com/Axway-API-Management-Plus/apim-cli/wiki)

