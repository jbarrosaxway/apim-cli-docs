# Ciclo de Vida de APIs no APIM-CLI

Este documento explica como gerenciar o ciclo de vida completo de uma API usando o APIM-CLI, incluindo estados como **deprecated** (depreciada), **retired** (aposentada) e **deleted** (removida).

## Estados do Ciclo de Vida

O API Manager suporta os seguintes estados para APIs:

| Estado | Descrição | Comportamento |
|--------|-----------|--------------|
| **`unpublished`** | API não publicada | API existe mas não está disponível para consumo |
| **`published`** | API publicada | API disponível e ativa para consumo |
| **`deprecated`** | API depreciada | API ainda funciona mas está marcada como obsoleta |
| **`undeprecated`** | Remover depreciação | Volta API depreciada para publicada |
| **`deleted`** | API removida | API completamente removida do sistema |
| **`pending`** | Aguardando aprovação | API criada mas aguardando aprovação de admin |

### Transições de Estado Permitidas

O CLI valida transições de estado. As seguintes transições são permitidas:

```
unpublished → published, deleted
published → unpublished, deprecated
deprecated → unpublished, undeprecated
undeprecated → published, unpublished
pending → deleted
```

**Importante**: Transições que requerem `-force`:
- `published` → `unpublished` ou `deleted`
- `deprecated` → `unpublished` ou `deleted`

## Gerenciando Estados via Arquivo de Configuração

### Estado Básico

O estado da API é definido no arquivo de configuração YAML ou JSON:

```yaml
name: Minha API
path: /api/v1/minha-api
state: published  # ou unpublished, deprecated
version: 1.0.0
organization: Minha Organização
```

### Estado Depreciado com Data de Aposentadoria

Para marcar uma API como depreciada com data de aposentadoria:

```yaml
name: Minha API
path: /api/v1/minha-api
state: deprecated
retirementDate: "2025-12-31"  # Data de aposentadoria
version: 1.0.0
organization: Minha Organização
```

**Formatos de data suportados**:
- `yyyy-MM-dd` (ex: `2025-12-31`)
- `dd.MM.yyyy` (ex: `31.12.2025`)
- `dd/MM/yyyy` (ex: `31/12/2025`)
- `dd-MM-yyyy` (ex: `31-12-2025`)

**Nota**: A data de aposentadoria só é aplicada quando o estado é `deprecated`. Se a API não estiver depreciada, a data será ignorada.

## Comandos para Gerenciar Estados

### 1. Publicar uma API

**Arquivo de exemplo**: [apis/api-ciclo-vida-exemplo.published.yaml](apis/api-ciclo-vida-exemplo.published.yaml)

```bash
apim api import -c apis/api-ciclo-vida-exemplo.published.yaml -s prod
```

**Arquivo de configuração** (`apis/api-ciclo-vida-exemplo.published.yaml`):
```yaml
name: API Exemplo Ciclo de Vida
path: /api/v1/exemplo
state: published
version: 1.0.0
organization: Minha Organização
```

### 2. Depreciar uma API

**Arquivo de exemplo**: [apis/api-ciclo-vida-exemplo.deprecated.yaml](apis/api-ciclo-vida-exemplo.deprecated.yaml)

```bash
apim api import -c apis/api-ciclo-vida-exemplo.deprecated.yaml -s prod -force
```

**Arquivo de configuração** (`apis/api-ciclo-vida-exemplo.deprecated.yaml`):
```yaml
name: API Exemplo Ciclo de Vida
path: /api/v1/exemplo
state: deprecated
version: 1.0.0
organization: Minha Organização
```

**Nota**: O parâmetro `-force` é necessário porque depreciar uma API publicada é considerado uma mudança breaking.

### 3. Depreciar com Data de Aposentadoria

**Arquivo de exemplo**: [apis/api-ciclo-vida-exemplo.retirementDate.yaml](apis/api-ciclo-vida-exemplo.retirementDate.yaml)

```bash
apim api import -c apis/api-ciclo-vida-exemplo.retirementDate.yaml -s prod -force
```

**Arquivo de configuração** (`apis/api-ciclo-vida-exemplo.retirementDate.yaml`):
```yaml
name: API Exemplo Ciclo de Vida
path: /api/v1/exemplo
state: deprecated
retirementDate: "2025-12-31"
version: 1.0.0
organization: Minha Organização
```

### 4. Remover Depreciação (Voltar para Publicada)

```bash
apim api import -c apis/minha-api.yaml -s prod
```

**Arquivo de configuração** (`apis/minha-api.yaml`):
```yaml
name: Minha API
path: /api/v1/minha-api
state: published  # ou usar "undeprecated"
version: 1.0.0
organization: Minha Organização
```

### 5. Despublicar uma API

```bash
apim api import -c apis/minha-api.yaml -s prod -force
```

**Arquivo de configuração** (`apis/minha-api.yaml`):
```yaml
name: Minha API
path: /api/v1/minha-api
state: unpublished
version: 1.0.0
organization: Minha Organização
```

### 6. Remover uma API

```bash
apim api import -c apis/minha-api.yaml -s prod -force
```

**Arquivo de configuração** (`apis/minha-api.yaml`):
```yaml
name: Minha API
path: /api/v1/minha-api
state: deleted
version: 1.0.0
organization: Minha Organização
```

**Atenção**: Remover uma API é uma operação irreversível!

## Migração de APIs (Upgrade Access)

Quando você cria uma nova versão de uma API e quer migrar clientes da versão antiga para a nova, use o comando `upgrade-access`.

### Comando Básico

```bash
apim api upgrade-access -s prod -n "*Nova-API*" -refAPIName "*API-Antiga*"
```

Este comando:
1. Encontra a API de referência (antiga)
2. Encontra as APIs que devem receber os clientes (novas)
3. Migra todas as assinaturas de aplicações da API antiga para as novas
4. Migra organizações clientes concedidas
5. Migra quotas configuradas

### Depreciar API Antiga Durante Migração

```bash
apim api upgrade-access -s prod \
  -n "*Nova-API*" \
  -refAPIName "*API-Antiga*" \
  -refAPIDeprecate true
```

Isso marca a API antiga como depreciada após a migração.

### Aposentar API Antiga Durante Migração

```bash
apim api upgrade-access -s prod \
  -n "*Nova-API*" \
  -refAPIName "*API-Antiga*" \
  -refAPIRetire true
```

Isso marca a API antiga como aposentada após a migração.

### Aposentar com Data Específica

```bash
apim api upgrade-access -s prod \
  -n "*Nova-API*" \
  -refAPIName "*API-Antiga*" \
  -refAPIRetire true \
  -refAPIRetireDate "31.12.2025"
```

**Formatos de data suportados**:
- `dd.MM.yyyy` (ex: `31.12.2025`)
- `dd/MM/yyyy` (ex: `31/12/2025`)
- `yyyy-MM-dd` (ex: `2025-12-31`)
- `dd-MM-yyyy` (ex: `31-12-2025`)

### Usar ID da API de Referência

```bash
apim api upgrade-access -s prod \
  -id <UUID-DA-NOVA-API> \
  -refAPIId <UUID-DA-API-ANTIGA> \
  -refAPIDeprecate true
```

### Exemplo Completo de Migração

**Cenário**: Migrar clientes da API v1.0 para v2.0

**Arquivos de exemplo disponíveis**:
- [apis/api-migracao-v1.yaml](apis/api-migracao-v1.yaml) - API v1.0 (antiga)
- [apis/api-migracao-v2.yaml](apis/api-migracao-v2.yaml) - API v2.0 (nova, com instruções)

```bash
# 1. Importar nova versão da API
apim api import -c apis/api-migracao-v2.yaml -s prod

# 2. Migrar clientes e depreciar API antiga
apim api upgrade-access -s prod \
  -n "Minha API v2.0" \
  -refAPIName "Minha API v1.0" \
  -refAPIDeprecate true \
  -refAPIRetire true \
  -refAPIRetireDate "31.12.2025"
```

## Depreciar/Aposentar Durante Importação

⚠️ **IMPORTANTE**: Os parâmetros `-refAPIDeprecate`, `-refAPIRetire` e `-refAPIRetireDate` **só funcionam em condições muito específicas**.

### Como Funciona o Processo de Recriação

Quando uma API precisa ser recriada (mudanças breaking ou `-forceUpdate`), o CLI:

1. **SEMPRE cria uma NOVA API** (com novo ID)
2. **Migra clientes** da API antiga para a nova (se a antiga estiver `published`)
3. **Decide o que fazer com a API antiga**:
   - **SEM os parâmetros**: **DELETA** a API antiga
   - **COM os parâmetros**: **DEPRECIA/APOSENTA** a API antiga (não deleta)

### Quando Funcionam

Estes parâmetros **só são aplicados** quando **TODAS** as condições abaixo são verdadeiras:

1. ✅ **Uma API existente precisa ser RECRIADA** (não quando uma API completamente nova é criada)
   - Isso acontece quando há mudanças breaking que requerem recriação
   - OU quando você usa `-forceUpdate` para forçar recriação
   - OU quando `zeroDowntimeUpdate=true` e a API está published

2. ✅ **A API antiga está PUBLISHED** (obrigatório para depreciação/aposentadoria!)
   - Se a API antiga estiver `unpublished` ou `deprecated`, os parâmetros são parcialmente ignorados
   - O método `upgradeAccess` (que deprecia/aposenta) só é chamado se `actualAPI.getState().equals(Constants.API_PUBLISHED)`

### Comportamento Detalhado

#### Com os Parâmetros (`-refAPIDeprecate` ou `-refAPIRetire`)

**Se a API antiga está `published`**:
1. ✅ Cria nova API (novo ID)
2. ✅ Migra clientes da antiga para nova
3. ✅ Deprecia/aposenta a API antiga (com `retirementDate` se fornecido)
4. ✅ **NÃO deleta** a API antiga

**Se a API antiga está `unpublished` ou `deprecated`**:
1. ✅ Cria nova API (novo ID)
2. ❌ NÃO migra clientes (porque `upgradeAccess` não é chamado)
3. ❌ NÃO deprecia/aposenta (porque `upgradeAccess` não é chamado)
4. ✅ **NÃO deleta** a API antiga (comportamento diferente do padrão)

#### Sem os Parâmetros

**Independente do estado da API antiga**:
1. ✅ Cria nova API (novo ID)
2. ✅ Migra clientes (se a antiga estiver `published`)
3. ❌ NÃO deprecia/aposenta
4. ✅ **DELETA** a API antiga

### Quando NÃO Funcionam

Estes parâmetros **NÃO funcionam** quando:

- ❌ Você está criando uma API completamente nova (sem API existente com mesmo path/version/vhost)
- ❌ As mudanças podem ser aplicadas diretamente na API existente (sem recriação)
- ❌ Você está apenas atualizando propriedades não-breaking da API existente
- ❌ A API antiga não existe (primeira importação)

**Nota sobre API antiga não-publicada**: Se a API antiga não estiver `published`, os parâmetros evitam a deleção, mas não deprecia/aposenta porque `upgradeAccess` não é chamado.

### Exemplo de Uso Correto

```bash
# Cenário: API v1.0 existe e está published
# Você faz mudanças breaking que requerem recriação (ex: mudar path, security, etc.)
# OU usa -forceUpdate para forçar recriação

apim api import -c apis/nova-api.yaml -s prod \
  -forceUpdate \
  -refAPIDeprecate true \
  -refAPIRetire true \
  -refAPIRetireDate "31.12.2025"
```

**Parâmetros**:
- `-forceUpdate`: Força recriação da API (necessário se não houver mudanças breaking)
- `-refAPIDeprecate true`: Marca API antiga como depreciada
- `-refAPIRetire true`: Marca API antiga como aposentada
- `-refAPIRetireDate "31.12.2025"`: Define data de aposentadoria

### Recomendação

**Para a maioria dos casos, use o comando `upgrade-access` separadamente** após criar a nova API:

```bash
# 1. Criar nova API (com versão diferente para não sobrescrever)
apim api import -c apis/nova-api-v2.yaml -s prod

# 2. Migrar clientes e depreciar API antiga (mais confiável)
apim api upgrade-access -s prod \
  -n "*Nova-API*" \
  -refAPIName "*API-Antiga*" \
  -refAPIDeprecate true \
  -refAPIRetire true \
  -refAPIRetireDate "31.12.2025"
```

Esta abordagem é mais confiável e funciona independentemente do estado da API antiga.

## Exemplos Práticos

### Exemplo 1: Ciclo de Vida Completo

```bash
# 1. Criar API não publicada
apim api import -c apis/minha-api.yaml -s dev
# state: unpublished

# 2. Publicar API
apim api import -c apis/minha-api.yaml -s dev
# state: published

# 3. Depreciar API
apim api import -c apis/minha-api.yaml -s dev -force
# state: deprecated
# retirementDate: "2025-12-31"

# 4. Remover depreciação
apim api import -c apis/minha-api.yaml -s dev
# state: published

# 5. Despublicar
apim api import -c apis/minha-api.yaml -s dev -force
# state: unpublished

# 6. Remover API
apim api import -c apis/minha-api.yaml -s dev -force
# state: deleted
```

### Exemplo 2: Migração de Versão

```bash
# API antiga (v1.0) está publicada e em uso

# 1. Criar nova versão (v2.0)
apim api import -c apis/minha-api-v2.yaml -s prod
# state: published

# 2. Migrar clientes e depreciar v1.0
apim api upgrade-access -s prod \
  -n "Minha API v2.0" \
  -refAPIName "Minha API v1.0" \
  -refAPIDeprecate true \
  -refAPIRetireDate "2025-12-31"

# 3. Após período de transição, remover v1.0
apim api import -c apis/minha-api-v1.yaml -s prod -force
# state: deleted
```

### Exemplo 3: Configuração por Ambiente

**`apis/minha-api.yaml`** (base):
```yaml
name: Minha API
path: /api/v1/minha-api
state: published
version: 1.0.0
organization: Minha Organização
```

**`apis/minha-api.dev.yaml`** (desenvolvimento):
```yaml
state: unpublished  # Não publicar em dev
```

**`apis/minha-api.prod.yaml`** (produção):
```yaml
state: deprecated
retirementDate: "2025-12-31"  # Marcar para aposentadoria
```

## Comportamento Especial

### Estado Depreciado

Quando uma API é marcada como `deprecated`:
- O estado real no API Manager continua sendo `published`
- O campo `deprecated` é definido como `true`
- A API continua funcionando normalmente
- Consumidores são notificados que a API está obsoleta

### Data de Aposentadoria

- Só é aplicada quando `state: deprecated`
- Se a API não estiver depreciada, a data é ignorada
- A data pode ser atualizada a qualquer momento
- Formatos de data são flexíveis (vários formatos suportados)

### Migração de Quotas

Durante `upgrade-access`:
- Quotas **configuradas** são migradas para a nova API
- Quotas de **runtime** (uso atual) são perdidas
- Métodos de API são mapeados automaticamente quando possível

## Validações e Restrições

### Validações Automáticas

1. **Transições de estado**: O CLI valida se a transição é permitida
2. **Data de aposentadoria**: Deve ser no futuro
3. **API de referência**: Deve ser única e publicada
4. **APIs para upgrade**: Devem estar publicadas

### Requisitos para Upgrade Access

- API de referência deve estar **publicada**
- APIs que receberão upgrade devem estar **publicadas**
- API de referência deve ser **única** (filtros devem retornar apenas uma API)

### Mudanças Breaking

As seguintes transições requerem `-force`:
- `published` → `unpublished`
- `published` → `deleted`
- `deprecated` → `unpublished`
- `deprecated` → `deleted`

## Troubleshooting

### Erro: "Status change is not possible"

**Causa**: Tentativa de transição de estado inválida.

**Solução**: Verifique o diagrama de transições permitidas acima.

### Erro: "is breaking. Enforce change with option: -force"

**Causa**: Tentativa de mudança breaking sem `-force`.

**Solução**: Adicione `-force` ao comando ou configure `force=true` no `env.properties`.

### Erro: "Reference API for upgrade is missing"

**Causa**: Filtros não encontraram uma API de referência única.

**Solução**: 
- Verifique se os filtros (`-refAPIName`, `-refAPIId`, etc.) estão corretos
- Certifique-se de que a API de referência está publicada
- Use filtros mais específicos para garantir unicidade

### Data de Aposentadoria Ignorada

**Causa**: API não está no estado `deprecated`.

**Solução**: Defina `state: deprecated` antes de definir `retirementDate`.

### Upgrade Access Não Funciona

**Causa**: API de referência ou APIs alvo não estão publicadas.

**Solução**: Certifique-se de que todas as APIs envolvidas estão no estado `published`.

## Referências

- [Documentação Oficial do APIM-CLI](https://github.com/Axway-API-Management-Plus/apim-cli/wiki)
- [Comando upgrade-access](https://github.com/Axway-API-Management-Plus/apim-cli/wiki/8.1.-API-Export#upgrade-access)
- [Estados de API](https://github.com/Axway-API-Management-Plus/apim-cli/wiki/8.1.-API-Import#api-state)

