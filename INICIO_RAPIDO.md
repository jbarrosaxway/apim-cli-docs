# Início Rápido - Arquivos de Ambiente APIM-CLI

Este guia rápido ajuda você a começar a usar arquivos de ambiente no APIM-CLI em 5 minutos.

## Passo 1: Configurar Arquivos de Ambiente

1. Copie os arquivos `.sample` para os arquivos reais:

```bash
# Windows PowerShell
Copy-Item conf\env.properties.sample conf\env.properties
Copy-Item conf\env.dev.properties.sample conf\env.dev.properties
Copy-Item conf\env.qa.properties.sample conf\env.qa.properties
Copy-Item conf\env.prod.properties.sample conf\env.prod.properties

# Linux/Mac
cp conf/env.properties.sample conf/env.properties
cp conf/env.dev.properties.sample conf/env.dev.properties
cp conf/env.qa.properties.sample conf/env.qa.properties
cp conf/env.prod.properties.sample conf/env.prod.properties
```

2. Edite os arquivos copiados com suas configurações:

- `conf/env.properties` - Configurações comuns
- `conf/env.dev.properties` - Configurações de desenvolvimento
- `conf/env.qa.properties` - Configurações de QA (use variáveis de ambiente)
- `conf/env.prod.properties` - Configurações de produção (use variáveis de ambiente)

## Passo 2: Configurar Variáveis de Ambiente (Opcional)

Para QA e Produção, configure variáveis de ambiente:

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

## Passo 3: Configurar AXWAY_APIM_CLI_HOME (Obrigatório)

**IMPORTANTE**: O CLI **NÃO** procura automaticamente em `conf/` do diretório atual. Você **DEVE** configurar uma das opções abaixo:

### Opção A: Variável de Ambiente (Recomendado)

```bash
# Windows PowerShell
$env:AXWAY_APIM_CLI_HOME="C:\caminho\para\workspace\exemplos-ambiente"

# Linux/Mac
export AXWAY_APIM_CLI_HOME="/caminho/para/workspace/exemplos-ambiente"
```

### Opção B: Parâmetro no Comando

```bash
# Sempre incluir -apimCLIHome no comando
apim api get -s dev -apimCLIHome "C:\caminho\para\workspace\exemplos-ambiente"
```

**Nota**: O nome correto da variável é `AXWAY_APIM_CLI_HOME` (não `APIM_CLI_HOME`).

Veja [COMO_FUNCIONA_LOCALIZACAO.md](COMO_FUNCIONA_LOCALIZACAO.md) para mais detalhes.

## Passo 4: Testar Conexão

Teste a conexão com cada ambiente:

```bash
# Desenvolvimento
apim api get -s dev

# QA
apim api get -s qa

# Produção
apim api get -s prod
```

## Passo 5: Usar os Comandos

Agora você pode usar os comandos com os arquivos de ambiente:

```bash
# Importar API em desenvolvimento
apim api import -c apis/petstore-api.yaml -s dev

# Importar API em produção
apim api import -c apis/petstore-api.yaml -s prod

# Listar aplicações em QA
apim app get -s qa
```

## Estrutura de Arquivos

```
exemplos-ambiente/
├── README.md                    # Documentação completa
├── INICIO_RAPIDO.md            # Este arquivo
├── COMANDOS.md                  # Exemplos de comandos
├── VARIAVEIS_AMBIENTE.md       # Guia de variáveis de ambiente
├── conf/                        # Arquivos de propriedades de ambiente
│   ├── env.properties           # Base (criar a partir do .sample)
│   ├── env.dev.properties       # Dev (criar a partir do .sample)
│   ├── env.qa.properties        # QA (criar a partir do .sample)
│   └── env.prod.properties      # Prod (criar a partir do .sample)
├── apis/                        # Configurações de APIs
│   ├── petstore-api.yaml        # Base
│   ├── petstore-api.dev.yaml    # Override para dev
│   ├── petstore-api.qa.yaml     # Override para qa
│   └── petstore-api.prod.yaml   # Override para prod
├── apps/                        # Configurações de Aplicações
│   ├── myapp.yaml               # Base
│   └── myapp.prod.yaml          # Override para prod
└── orgs/                        # Configurações de Organizações
    ├── partner-org.yaml         # Base
    └── partner-org.prod.yaml    # Override para prod
```

## Arquivos de Exemplo

Para facilitar a consulta, todos os arquivos YAML de exemplo estão organizados nas seguintes pastas:

- **APIs**: [apis/](apis/) - Veja [apis/README.md](apis/README.md) para lista completa
- **Aplicações**: [apps/](apps/) - Veja [apps/EXEMPLOS_APIS.md](apps/EXEMPLOS_APIS.md) para exemplos com acesso a APIs
- **Organizações**: [orgs/](orgs/)
- **Configurações**: [conf/](conf/)

## Próximos Passos

1. Leia o [README.md](README.md) para documentação completa
2. Veja [COMANDOS.md](COMANDOS.md) para exemplos práticos
3. Configure [VARIAVEIS_AMBIENTE.md](VARIAVEIS_AMBIENTE.md) para produção
4. Consulte [PARAMETROS_CONFIGURACAO.md](PARAMETROS_CONFIGURACAO.md) para entender todos os parâmetros disponíveis

## Dicas Importantes

- ✅ **SEMPRE** use variáveis de ambiente para credenciais em produção
- ✅ Mantenha arquivos `.sample` como templates
- ✅ **NUNCA** commite arquivos com credenciais reais
- ✅ Use arquivos de override por ambiente para diferentes configurações

## Problemas Comuns

### Arquivo de ambiente não encontrado

Verifique se:
- O arquivo existe no diretório `conf/`
- O nome está correto: `env.<stage>.properties`
- `AXWAY_APIM_CLI_HOME` está configurado corretamente (se usado)

### Variáveis não resolvidas

Verifique se:
- As variáveis de ambiente estão definidas no sistema
- A sintaxe está correta: `${VARIAVEL}`
- Você está usando o stage correto

### Erro de conexão

Verifique se:
- O host está correto
- As credenciais estão corretas
- A porta está acessível
- Não há firewall bloqueando

## Suporte

Para mais informações, consulte:
- [Documentação Oficial do APIM-CLI](https://github.com/Axway-API-Management-Plus/apim-cli/wiki)
- [Wiki: Environment Property Files](https://github.com/Axway-API-Management-Plus/apim-cli/wiki/8.2.-Environment-property-files)

