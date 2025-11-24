# Como o APIM-CLI Localiza Arquivos de Configuração

Este documento explica como o APIM-CLI encontra e carrega os arquivos de ambiente (`env.properties`).

## Resposta Rápida

**NÃO**, se você executar o comando `apim` na pasta root do workspace, ele **NÃO vai automaticamente** ler o arquivo `conf/` deste workspace.

Você precisa **explicitamente** indicar onde estão os arquivos de configuração usando uma das opções abaixo.

## Ordem de Busca dos Arquivos de Ambiente

O APIM-CLI procura os arquivos `env.properties` e `env.<stage>.properties` na seguinte ordem:

### 1. Parâmetro `-apimCLIHome` (Maior Precedência)

Se você fornecer o parâmetro `-apimCLIHome` no comando, o CLI usará esse diretório:

```bash
# Windows
apim api get -s dev -apimCLIHome "C:\caminho\para\workspace\exemplos-ambiente"

# Linux/Mac
apim api get -s dev -apimCLIHome "/caminho/para/workspace/exemplos-ambiente"
```

O CLI procurará em: `{apimCLIHome}/conf/env.properties` e `{apimCLIHome}/conf/env.dev.properties`

### 2. Variável de Ambiente `AXWAY_APIM_CLI_HOME`

Se a variável de ambiente estiver definida, o CLI a usará:

```bash
# Windows PowerShell
$env:AXWAY_APIM_CLI_HOME="C:\caminho\para\workspace\exemplos-ambiente"
apim api get -s dev

# Linux/Mac
export AXWAY_APIM_CLI_HOME="/caminho/para/workspace/exemplos-ambiente"
apim api get -s dev
```

O CLI procurará em: `$AXWAY_APIM_CLI_HOME/conf/env.properties`

### 3. Classpath ou Diretório Atual (Última Opção)

Se nenhum dos anteriores estiver definido, o CLI procura:
- No **classpath** (dentro do JAR do CLI)
- No **diretório atual** como `env.properties` (não em `conf/env.properties`)

**Importante**: Neste caso, ele **NÃO** procura em `conf/env.properties` automaticamente.

## Exemplos Práticos

### Cenário 1: Usando Parâmetro no Comando

```bash
# Executando de qualquer lugar
apim api import -c apis/petstore-api.yaml -s dev -apimCLIHome "C:\caminho\para\workspace\exemplos-ambiente"
```

### Cenário 2: Usando Variável de Ambiente

```bash
# Windows PowerShell - Configurar uma vez
$env:AXWAY_APIM_CLI_HOME="C:\caminho\para\workspace\exemplos-ambiente"

# Agora pode executar de qualquer lugar
apim api import -c apis/petstore-api.yaml -s dev
```

```bash
# Linux/Mac - Configurar uma vez
export AXWAY_APIM_CLI_HOME="/caminho/para/workspace/exemplos-ambiente"

# Agora pode executar de qualquer lugar
apim api import -c apis/petstore-api.yaml -s dev
```

### Cenário 3: Executando do Diretório do Workspace

Se você executar do diretório `exemplos-ambiente/`:

```bash
cd exemplos-ambiente

# Isso NÃO vai funcionar (não procura em conf/)
apim api get -s dev

# Isso vai funcionar (especificando o diretório)
apim api get -s dev -apimCLIHome .

# Ou definindo a variável
$env:AXWAY_APIM_CLI_HOME="."
apim api get -s dev
```

## Estrutura Esperada

Quando você define `AXWAY_APIM_CLI_HOME` ou usa `-apimCLIHome`, o CLI espera esta estrutura:

```
{AXWAY_APIM_CLI_HOME}/
└── conf/
    ├── env.properties
    ├── env.dev.properties
    ├── env.qa.properties
    └── env.prod.properties
```

## Verificando Qual Arquivo Está Sendo Usado

Para ver qual arquivo está sendo carregado, use o modo verbose:

```bash
apim api get -s dev -v -apimCLIHome "/caminho/para/workspace/exemplos-ambiente"
```

Os logs mostrarão algo como:
```
DEBUG: Loaded environment properties from file: /caminho/para/workspace/exemplos-ambiente/conf/env.dev.properties
```

## Recomendações

### Opção 1: Variável de Ambiente (Recomendado para Uso Contínuo)

Configure a variável de ambiente permanentemente:

**Windows PowerShell** (adicionar ao `$PROFILE`):
```powershell
$env:AXWAY_APIM_CLI_HOME="C:\caminho\para\workspace\exemplos-ambiente"
```

**Linux/Mac** (adicionar ao `~/.bashrc` ou `~/.zshrc`):
```bash
export AXWAY_APIM_CLI_HOME="/caminho/para/workspace/exemplos-ambiente"
```

### Opção 2: Script Wrapper

Crie um script que sempre inclui o parâmetro:

**Windows** (`apim-dev.bat`):
```batch
@echo off
apim %* -apimCLIHome "C:\caminho\para\workspace\exemplos-ambiente"
```

**Linux/Mac** (`apim-dev.sh`):
```bash
#!/bin/bash
apim "$@" -apimCLIHome "/caminho/para/workspace/exemplos-ambiente"
```

### Opção 3: Usar Caminho Relativo

Se você sempre executar do diretório do workspace:

```bash
cd exemplos-ambiente
apim api get -s dev -apimCLIHome .
```

## Resumo

| Situação | O CLI encontra `conf/env.properties`? |
|----------|--------------------------------------|
| Executar `apim` na root do workspace | ❌ NÃO |
| Com `-apimCLIHome` definido | ✅ SIM |
| Com `AXWAY_APIM_CLI_HOME` definido | ✅ SIM |
| Sem nenhum dos dois | ❌ NÃO (procura apenas no classpath ou `env.properties` no diretório atual) |

## Troubleshooting

### Arquivo não encontrado

Se você receber um erro de arquivo não encontrado:

1. Verifique se o caminho está correto:
```bash
# Windows
dir C:\caminho\para\workspace\exemplos-ambiente\conf\env.properties

# Linux/Mac
ls /caminho/para/workspace/exemplos-ambiente/conf/env.properties
```

2. Verifique se está usando o caminho absoluto ou relativo corretamente

3. Use o modo verbose para ver qual arquivo está sendo procurado:
```bash
apim api get -s dev -v -apimCLIHome "caminho"
```

### Arquivo encontrado mas não carregado

Verifique:
- Permissões de leitura do arquivo
- Formato do arquivo (deve ser `.properties`)
- Nome do arquivo (case-sensitive em Linux/Mac)

