# Exemplos de Aplicações com Acesso a APIs

Este documento explica como configurar aplicações com acesso a APIs no APIM-CLI usando arquivos YAML.

## Estrutura Básica

A estrutura básica para definir acesso a APIs em uma aplicação é:

```yaml
apis:
  - apiName: Nome da API
    apiVersion: 1.0.0  # Opcional, mas recomendado
```

## Campos do Acesso a API

### apiName (obrigatório)
Nome da API à qual a aplicação terá acesso. Deve corresponder exatamente ao nome da API no API Manager.

### apiVersion (opcional)
Versão da API. **Recomendado** quando existem múltiplas versões da mesma API com o mesmo nome.

**Importante**: Se houver múltiplas APIs com o mesmo nome e você não especificar a versão, o CLI retornará um erro.

## Exemplos

### Exemplo 1: Aplicação com Acesso a Uma API

```yaml
name: Minha Aplicação
organization: API Development
description: Aplicação com acesso a uma única API
state: approved
enabled: true
email: app@example.com

credentials:
  - credentialType: apikeys
    enabled: true

apis:
  - apiName: PetStore API
    apiVersion: 1.0.0
```

### Exemplo 2: Aplicação com Acesso a Múltiplas APIs

```yaml
name: Aplicação Multi-API
organization: API Development
state: approved
enabled: true

credentials:
  - credentialType: apikeys
    enabled: true

apis:
  - apiName: PetStore API
    apiVersion: 1.0.0
  - apiName: Weather API
  - apiName: Payment API
    apiVersion: 2.1.0
```

### Exemplo 3: API sem Versão (Quando Há Apenas Uma Versão)

Se existe apenas uma versão da API, você pode omitir o `apiVersion`:

```yaml
apis:
  - apiName: Weather API
```

**Atenção**: Se houver múltiplas versões da API "Weather API", você **deve** especificar a versão, caso contrário o CLI retornará um erro.

### Exemplo 4: Aplicação Completa com APIs, Credenciais e Quotas

```yaml
name: Aplicação Completa
organization: API Development
state: approved
enabled: true
email: app@example.com

credentials:
  - credentialType: apikeys
    enabled: true
    corsOrigins:
      - "*"
  - credentialType: oauth
    enabled: true
    type: confidential

apis:
  - apiName: PetStore API
    apiVersion: 1.0.0
  - apiName: Weather API

appQuota:
  restrictions:
    - api: "*"
      method: "*"
      type: throttle
      config:
        messages: 10000
        period: day
        per: 1
```

## Comportamento do CLI

### Resolução de APIs

1. O CLI procura a API pelo nome (`apiName`)
2. Se encontrar múltiplas APIs com o mesmo nome:
   - **Com `apiVersion`**: Usa a versão especificada
   - **Sem `apiVersion`**: Retorna erro e ignora o acesso
3. Se encontrar apenas uma API com o nome:
   - Usa essa API, independente de ter `apiVersion` ou não

### Erros Comuns

#### Erro: "API with name: X not found"
- A API não existe no API Manager
- O nome da API está incorreto (case-sensitive)
- Verifique se a API foi importada antes da aplicação

#### Erro: "Found: N APIs with name: X not providing a version"
- Existem múltiplas versões da API com o mesmo nome
- Você não especificou `apiVersion`
- **Solução**: Adicione `apiVersion` ao acesso da API

## Ordem de Importação

**Importante**: A API deve existir no API Manager **antes** de importar a aplicação que a referencia.

Ordem recomendada:

1. Importar as APIs primeiro:
```bash
apim api import -c apis/petstore-api.yaml -s dev
apim api import -c apis/weather-api.yaml -s dev
```

2. Depois importar a aplicação:
```bash
apim app import -c apps/myapp.yaml -s dev
```

## Exemplos por Ambiente

Você pode ter diferentes APIs por ambiente usando arquivos de override:

**apps/myapp.yaml** (base):
```yaml
name: Minha Aplicação
organization: API Development
apis:
  - apiName: PetStore API
    apiVersion: 1.0.0
```

**apps/myapp.prod.yaml** (produção):
```yaml
apis:
  - apiName: PetStore API
    apiVersion: 1.0.0
  - apiName: Payment API
    apiVersion: 2.1.0
```

Ao importar em produção:
```bash
apim app import -c apps/myapp.yaml -s prod
```

O CLI automaticamente mescla os arquivos, adicionando a Payment API em produção.

## Referências

- [Documentação Oficial do APIM-CLI](https://github.com/Axway-API-Management-Plus/apim-cli/wiki)
- Arquivos de exemplo em `apps/` deste diretório






