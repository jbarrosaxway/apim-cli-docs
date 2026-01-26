# Tags em Métodos de API

Este documento explica como incluir tags em métodos individuais de uma API através do APIM-CLI.

## Visão Geral

As tags em métodos permitem categorizar e organizar métodos individuais de uma API para facilitar:
- Gestão e organização de métodos
- Filtragem e busca de métodos específicos
- Controle de acesso baseado em tags
- Classificação por ambiente (dev, qa, prod)
- Categorização por funcionalidade

## Estrutura

As tags em métodos são definidas através do campo `apiMethods` no arquivo de configuração YAML ou JSON.

### Estrutura Básica

```yaml
apiMethods:
  - name: nomeDoMetodo
    summary: Resumo do método (opcional)
    descriptionType: original  # ou "manual", "url", "markdown"
    tags:
      nome-da-tag:
        - valor1
        - valor2
      outra-tag:
        - valor3
```

### Campos do Método

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `name` | string | Sim | Nome do método (deve corresponder ao nome na especificação OpenAPI/Swagger) |
| `summary` | string | Não | Resumo descritivo do método |
| `descriptionType` | string | Não | Tipo de descrição: `original`, `manual`, `url`, `markdown` |
| `tags` | object | Não | Objeto contendo as tags do método |

### Estrutura de Tags

As tags são um objeto onde:
- **Chave**: Nome da tag (ex: `stage`, `category`, `priority`)
- **Valor**: Array de strings com os valores da tag

```yaml
tags:
  stage:          # Nome da tag
    - dev         # Valor 1
    - qa          # Valor 2
  category:       # Outra tag
    - read        # Valor único
```

## Exemplos

### Exemplo 1: Tags Simples

```yaml
name: Minha API
path: /api/v1/minha-api
version: 1.0.0
state: published
organization: Minha Organização

apiMethods:
  - name: createUser
    summary: Criar novo usuário
    descriptionType: original
    tags:
      stage:
        - dev
```

### Exemplo 2: Múltiplas Tags

```yaml
apiMethods:
  - name: createUser
    summary: Criar novo usuário
    descriptionType: original
    tags:
      stage:
        - dev
        - qa
      category:
        - user-management
        - write
      priority:
        - high
```

### Exemplo 3: Exemplo Completo

```yaml
name: API com Métodos e Tags
path: /api/v1/metodos-tags
version: 1.0.0
state: published
organization: Minha Organização

securityProfiles:
  - name: "_default"
    isDefault: true
    devices:
      - name: API Key
        type: apiKey
        order: 0
        properties:
          apiKeyFieldName: KeyId
          takeFrom: HEADER

inboundProfiles:
  _default:
    securityProfile: "_default"
    corsProfile: "_default"
    monitorAPI: true

apiMethods:
  - name: createUser
    summary: Criar novo usuário
    descriptionType: original
    tags:
      stage:
        - dev
      environment:
        - development
        - testing
  
  - name: logoutUser
    summary: Fazer logout do usuário
    descriptionType: original
    tags:
      stage:
        - dev
      category:
        - authentication
  
  - name: getUserById
    summary: Buscar usuário por ID
    descriptionType: original
    tags:
      stage:
        - prod
        - qa
      category:
        - read
        - user-management
      priority:
        - high
  
  - name: updateUser
    summary: Atualizar dados do usuário
    descriptionType: original
    tags:
      stage:
        - prod
      category:
        - write
        - user-management
      priority:
        - medium
```

### Exemplo 4: Formato JSON

```json
{
  "name": "Minha API",
  "path": "/api/v1/minha-api",
  "version": "1.0.0",
  "state": "published",
  "organization": "Minha Organização",
  "apiMethods": [
    {
      "name": "createUser",
      "summary": "Criar novo usuário",
      "descriptionType": "original",
      "tags": {
        "stage": ["dev"],
        "category": ["user-management"]
      }
    },
    {
      "name": "logoutUser",
      "summary": "Fazer logout do usuário",
      "descriptionType": "original",
      "tags": {
        "stage": ["dev"],
        "category": ["authentication"]
      }
    }
  ]
}
```

## Casos de Uso Comuns

### 1. Tags por Ambiente

Organize métodos por ambiente de execução:

```yaml
apiMethods:
  - name: metodoDesenvolvimento
    tags:
      stage:
        - dev
  - name: metodoProducao
    tags:
      stage:
        - prod
        - qa
```

### 2. Tags por Categoria

Categorize métodos por funcionalidade:

```yaml
apiMethods:
  - name: createUser
    tags:
      category:
        - user-management
        - write
  - name: getUserById
    tags:
      category:
        - user-management
        - read
```

### 3. Tags por Prioridade

Classifique métodos por prioridade:

```yaml
apiMethods:
  - name: metodoCritico
    tags:
      priority:
        - critical
        - high
  - name: metodoNormal
    tags:
      priority:
        - medium
```

## Importando API com Tags em Métodos

Para importar uma API com tags em métodos:

```bash
apim api import -c apis/api-metodos-com-tags-exemplo.yaml -s prod
```

## Exportando API com Tags em Métodos

Para exportar uma API incluindo as tags dos métodos:

```bash
apim api export -s prod -n "Minha API" -exportMethods true
```

O parâmetro `-exportMethods true` é necessário para incluir os métodos e suas tags no export.

## Verificando Tags em Métodos

Após importar, você pode verificar as tags exportando a API:

```bash
# Exportar para verificar
apim api export -s prod -n "Minha API" -exportMethods true -o json
```

## Observações Importantes

1. **Nome do Método**: O campo `name` deve corresponder exatamente ao nome do método na especificação OpenAPI/Swagger da API.

2. **Tags são Opcionais**: Você pode definir métodos sem tags, apenas com `name` e outros campos.

3. **Múltiplos Valores**: Cada tag pode ter múltiplos valores (array de strings).

4. **Múltiplas Tags**: Um método pode ter múltiplas tags diferentes.

5. **Export de Métodos**: Para exportar métodos com tags, use `-exportMethods true` no comando de export.

## Arquivos de Exemplo

- **YAML**: [apis/api-metodos-com-tags-exemplo.yaml](apis/api-metodos-com-tags-exemplo.yaml)
- **JSON**: Veja o exemplo no código-fonte do apim-cli em `modules/apis/src/test/resources/com/axway/apim/test/files/apimethods/api_methods_with_tags.json`

## Referências

- [Documentação Oficial do APIM-CLI](https://github.com/Axway-API-Management-Plus/apim-cli/wiki)
- [Exemplo Completo de API](apis/api-completa-exemplo.yaml)
