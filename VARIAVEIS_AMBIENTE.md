# Variáveis de Ambiente Necessárias

Este documento lista todas as variáveis de ambiente do sistema operacional que devem ser configuradas para usar os arquivos de configuração de ambiente.

## Variáveis para Ambiente QA

Configure estas variáveis antes de usar o stage `qa`:

```bash
# Windows PowerShell
$env:QA_API_MANAGER_HOST="qa-api.example.com"
$env:QA_API_MANAGER_USER="apiadmin"
$env:QA_API_MANAGER_PASSWORD="senha-segura-qa"

# Linux/Mac
export QA_API_MANAGER_HOST="qa-api.example.com"
export QA_API_MANAGER_USER="apiadmin"
export QA_API_MANAGER_PASSWORD="senha-segura-qa"
```

## Variáveis para Ambiente Produção

Configure estas variáveis antes de usar o stage `prod`:

```bash
# Windows PowerShell
$env:PROD_API_MANAGER_HOST="prod-api.example.com"
$env:PROD_API_MANAGER_USER="apiadmin"
$env:PROD_API_MANAGER_PASSWORD="senha-segura-prod"

# Linux/Mac
export PROD_API_MANAGER_HOST="prod-api.example.com"
export PROD_API_MANAGER_USER="apiadmin"
export PROD_API_MANAGER_PASSWORD="senha-segura-prod"
```

## Variáveis Opcionais

### Proxy (se necessário)

```bash
# Windows PowerShell
$env:PROD_PROXY_HOST="proxy.example.com"
$env:PROD_PROXY_PORT="8080"
$env:PROD_PROXY_USER="proxyuser"
$env:PROD_PROXY_PASS="proxypass"

# Linux/Mac
export PROD_PROXY_HOST="proxy.example.com"
export PROD_PROXY_PORT="8080"
export PROD_PROXY_USER="proxyuser"
export PROD_PROXY_PASS="proxypass"
```

### APIM CLI Home

Se você quiser especificar um diretório customizado para os arquivos de configuração:

```bash
# Windows PowerShell
$env:AXWAY_APIM_CLI_HOME="C:\caminho\para\workspace\exemplos-ambiente"

# Linux/Mac
export AXWAY_APIM_CLI_HOME="/caminho/para/workspace/exemplos-ambiente"
```

## Configuração Permanente

### Windows (PowerShell)

Adicione ao seu perfil do PowerShell (`$PROFILE`):

```powershell
# Editar perfil
notepad $PROFILE

# Adicionar variáveis
$env:QA_API_MANAGER_HOST="qa-api.example.com"
$env:QA_API_MANAGER_USER="apiadmin"
$env:QA_API_MANAGER_PASSWORD="senha-segura-qa"

$env:PROD_API_MANAGER_HOST="prod-api.example.com"
$env:PROD_API_MANAGER_USER="apiadmin"
$env:PROD_API_MANAGER_PASSWORD="senha-segura-prod"
```

### Linux/Mac

Adicione ao seu `~/.bashrc` ou `~/.zshrc`:

```bash
# Editar arquivo
nano ~/.bashrc

# Adicionar variáveis
export QA_API_MANAGER_HOST="qa-api.example.com"
export QA_API_MANAGER_USER="apiadmin"
export QA_API_MANAGER_PASSWORD="senha-segura-qa"

export PROD_API_MANAGER_HOST="prod-api.example.com"
export PROD_API_MANAGER_USER="apiadmin"
export PROD_API_MANAGER_PASSWORD="senha-segura-prod"
```

### Windows (Variáveis do Sistema)

1. Abra "Variáveis de Ambiente" no Painel de Controle
2. Adicione as variáveis na seção "Variáveis do sistema" ou "Variáveis do usuário"
3. Reinicie o terminal/PowerShell

## Verificar Variáveis Configuradas

### Windows PowerShell

```powershell
# Ver todas as variáveis relacionadas a API Manager
Get-ChildItem Env: | Where-Object Name -like "*API_MANAGER*"

# Ver uma variável específica
$env:PROD_API_MANAGER_HOST
```

### Linux/Mac

```bash
# Ver todas as variáveis relacionadas a API Manager
env | grep API_MANAGER

# Ver uma variável específica
echo $PROD_API_MANAGER_HOST
```

## Segurança

⚠️ **IMPORTANTE**: 

- **NUNCA** commite senhas ou credenciais em arquivos de configuração
- **SEMPRE** use variáveis de ambiente para credenciais em produção
- Use arquivos `.sample` como templates
- Mantenha arquivos com credenciais no `.gitignore`
- Considere usar ferramentas de gerenciamento de segredos (ex: HashiCorp Vault, AWS Secrets Manager)

## Exemplo de Script de Setup

Crie um script para facilitar a configuração:

**setup-env.ps1** (Windows):
```powershell
# Configurar variáveis de ambiente para QA
$env:QA_API_MANAGER_HOST="qa-api.example.com"
$env:QA_API_MANAGER_USER="apiadmin"
$env:QA_API_MANAGER_PASSWORD=Read-Host "Digite a senha do QA" -AsSecureString

# Configurar variáveis de ambiente para Produção
$env:PROD_API_MANAGER_HOST="prod-api.example.com"
$env:PROD_API_MANAGER_USER="apiadmin"
$env:PROD_API_MANAGER_PASSWORD=Read-Host "Digite a senha de Produção" -AsSecureString

Write-Host "Variáveis de ambiente configuradas!"
```

**setup-env.sh** (Linux/Mac):
```bash
#!/bin/bash

# Configurar variáveis de ambiente para QA
export QA_API_MANAGER_HOST="qa-api.example.com"
export QA_API_MANAGER_USER="apiadmin"
read -s -p "Digite a senha do QA: " QA_PASS
export QA_API_MANAGER_PASSWORD="$QA_PASS"

# Configurar variáveis de ambiente para Produção
export PROD_API_MANAGER_HOST="prod-api.example.com"
export PROD_API_MANAGER_USER="apiadmin"
read -s -p "Digite a senha de Produção: " PROD_PASS
export PROD_API_MANAGER_PASSWORD="$PROD_PASS"

echo "Variáveis de ambiente configuradas!"
```

