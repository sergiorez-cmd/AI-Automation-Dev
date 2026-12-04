# Antigravity + n8n MCP + n8n Ngrok

## 1° Faça o download do Antigravity para Linux no link oficial do Google 

https://antigravity.google/download

## 2° Crie uma pasta chamada de Antrigravity no diretório `/home/seu_user` e descompacte o arquivo dentro
```bash
tar -xvzf Antigravity.tar.gz 
```
## 3° Acessar o diretório do `/home/seu_user/Antigravity/Antigravity-x64` e executar
```bash
./antigravity
```
https://antigravity.google/docs/getting-started

## 4° Faça autenticação com uma conta de Gmail

## 5° Agora vá para Workspace e crie uma pasta para seus projetos

## 6° Crie uma conta no Ngrok e configure o n8n

https://ngrok.com

https://ngrok.com/docs/gateway/examples/n8n

https://ngrok.com/use-cases/share-localhost

__Obs:__ Criar os arquivos abaixo na pasta de projetos do Antigravity e alterar as configurações de domínio, senhas, api-keys, tokens conforme seu ambiente.

Modelo de arquivo `docker-compose.yaml`
```yaml
services:
  # SQL DATABASE MANAGER
  postgres:
    image: postgres:17-alpine
    container_name: stack_postgres
    restart: unless-stopped
    command: ["postgres", "-c", "max_connections=1000"]
    environment:
      TZ: ${TZ:-America/Sao_Paulo}
      POSTGRES_USER: ${POSTGRES_USER:-postgres}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_N8N_DB:-n8n}
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init-db.sql:/docker-entrypoint-initdb.d/init-db.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-postgres} -d ${POSTGRES_N8N_DB:-n8n}"]
      interval: 5s
      timeout: 5s
      retries: 10
    networks:
      - stack_net

  # NOSQL CACHE
  redis:
    image: redis:7-alpine
    container_name: stack_redis
    restart: unless-stopped
    command: ["redis-server", "--appendonly", "yes"]
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 5s
      retries: 10
    networks:
      - stack_net

  # WORKFLOW AUTOMATION PLATAFORM
  n8n:
    image: n8nio/n8n:latest
    container_name: stack_n8n
    restart: unless-stopped
    ports:
      - "5678:5678"
    environment:
      TZ: ${TZ:-America/Sao_Paulo}
      GENERIC_TIMEZONE: ${TZ:-America/Sao_Paulo}
      DB_TYPE: postgresdb
      DB_POSTGRESDB_HOST: postgres
      DB_POSTGRESDB_PORT: 5432
      DB_POSTGRESDB_DATABASE: ${POSTGRES_N8N_DB:-n8n}
      DB_POSTGRESDB_USER: ${POSTGRES_USER:-postgres}
      DB_POSTGRESDB_PASSWORD: ${POSTGRES_PASSWORD}
      N8N_ENCRYPTION_KEY: ${N8N_ENCRYPTION_KEY}
      N8N_HOST: ${N8N_HOST:-localhost}
      N8N_WEBHOOK_URL: ${N8N_WEBHOOK_URL:-https://seu-dominio.ngrok-free.app/}
      N8N_EDITOR_BASE_URL: ${N8N_EDITOR_BASE_URL:-https://seu-dominio.ngrok-free.app/}
      N8N_SECURE_COOKIE: "false"
      N8N_PROXY_HOPS: 1
      # Task Runners (modo externo)
      N8N_RUNNERS_MODE: ${N8N_RUNNERS_MODE:-external}
      N8N_RUNNERS_BROKER_LISTEN_ADDRESS: ${N8N_RUNNERS_BROKER_LISTEN_ADDRESS:-0.0.0.0}
      N8N_RUNNERS_AUTH_TOKEN: ${N8N_RUNNERS_AUTH_TOKEN}
      N8N_NATIVE_PYTHON_RUNNER: ${N8N_NATIVE_PYTHON_RUNNER:-true}
      # Community Nodes
      N8N_COMMUNITY_PACKAGES_ENABLED: "true"
      N8N_VERIFIED_PACKAGES_ENABLED: "true"
      N8N_UNVERIFIED_PACKAGES_ENABLED: "true"
      N8N_COMMUNITY_PACKAGES_ALLOW_TOOL_USAGE: "true"
      # Opcional: para usar Redis em modo fila (exige adicionar um container worker)
      # EXECUTIONS_MODE: queue
      # QUEUE_BULL_REDIS_HOST: redis
      # QUEUE_BULL_REDIS_PORT: 6379
    volumes:
      - n8n_data:/home/node/.n8n
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - stack_net

  task-runners:
    image: n8nio/runners:latest
    container_name: n8n-runners
    restart: unless-stopped
    environment:
      N8N_RUNNERS_TASK_BROKER_URI: http://n8n:5679
      N8N_RUNNERS_AUTH_TOKEN: ${N8N_RUNNERS_AUTH_TOKEN}
      N8N_RUNNERS_AUTO_SHUTDOWN_TIMEOUT: 15
    depends_on:
      - n8n
    networks:
      - stack_net

  # REST API for WhatsApp
  evolution-api:
    image: evoapicloud/evolution-api:v2.3.7
    container_name: stack_evolution_api
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      TZ: ${TZ:-America/Sao_Paulo}
      SERVER_PORT: 8080
      SERVER_URL: ${EVOLUTION_SERVER_URL:-http://localhost:8080}
      AUTHENTICATION_API_KEY: ${EVOLUTION_API_KEY}
      # Banco de dados (PostgreSQL)
      DATABASE_ENABLED: "true"
      DATABASE_PROVIDER: postgresql
      DATABASE_CONNECTION_URI: postgresql://${POSTGRES_USER:-postgres}:${POSTGRES_PASSWORD}@postgres:5432/${POSTGRES_EVOLUTION_DB:-evolution}?schema=public
      DATABASE_SAVE_DATA_INSTANCE: "true"
      DATABASE_SAVE_DATA_NEW_MESSAGE: "true"
      DATABASE_SAVE_MESSAGE_UPDATE: "true"
      DATABASE_SAVE_DATA_CONTACTS: "true"
      DATABASE_SAVE_DATA_CHATS: "true"
      # Cache (Redis)
      CACHE_REDIS_ENABLED: "true"
      CACHE_REDIS_URI: redis://redis:6379/0
      CACHE_REDIS_PREFIX_KEY: evolution
      CACHE_REDIS_SAVE_INSTANCES: "false"
      CACHE_LOCAL_ENABLED: "false"
      # Comportamento
      DEL_INSTANCE: "false"
    volumes:
      - evolution_instances:/evolution/instances
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - stack_net

  # SECURE TUNNELING
  ngrok:
    image: ngrok/ngrok:latest
    container_name: stack_ngrok
    restart: unless-stopped
    env_file: .env
    command: http --url=${NGROK_DOMAIN} n8n:5678
    ports:
      - "4040:4040"
    depends_on:
      - n8n
      - evolution-api
    networks:
      - stack_net

volumes:
  postgres_data:
  redis_data:
  n8n_data:
  evolution_instances:

networks:
  stack_net:
    driver: bridge
```
Modelo de arquivo `.env`
```md
# ==========================================
# Geral
# ==========================================
TZ=America/Sao_Paulo
GENERIC_TIMEZONE="America/Sao_Paulo"

# ==========================================
# PostgreSQL (compartilhado entre n8n e Evolution API)
# ==========================================
POSTGRES_USER=postgres
# Gere um senha segura (https://1password.com/pt/password-generator)
POSTGRES_PASSWORD=sua-senha-segura-aqui
POSTGRES_N8N_DB=n8n
POSTGRES_EVOLUTION_DB=evolution

# ==========================================
# Redis
# ==========================================
# Gere um senha segura (https://1password.com/pt/password-generator)
REDIS_PASSWORD=sua-senha-segura-aqui

# ==========================================
# n8n
# ==========================================
# Gere uma chave aleatória com: openssl rand -hex 24
N8N_ENCRYPTION_KEY=sua-chave-aqui
# Atualize com a URL HTTPS gerada pelo ngrok (ex: https://seu-dominio.ngrok-free.app/)
N8N_HOST=seu-dominio.ngrok-free.app
N8N_WEBHOOK_URL="https://seu-dominio.ngrok-free.app/"
N8N_EDITOR_BASE_URL="https://seu-dominio.ngrok-free.app/"
N8N_RUNNERS_ENABLED=true
N8N_RUNNERS_MODE=external
N8N_RUNNERS_BROKER_LISTEN_ADDRESS=0.0.0.0
# Gere uma chave aleatória com: openssl rand -base64 32
N8N_RUNNERS_AUTH_TOKEN=sua-chave-aqui
N8N_NATIVE_PYTHON_RUNNER=true
      
# ==========================================
# Evolution API (v2)
# ==========================================
# Gere uma chave aleatória com: openssl rand -hex 32
EVOLUTION_API_KEY=sua-chave-aqui
EVOLUTION_SERVER_URL=http://localhost:8080

# ==========================================
# ngrok
# ==========================================
# Obtenha seu token em: https://dashboard.ngrok.com/get-started/your-authtoken
NGROK_DOMAIN=seu-dominio.ngrok-free.app
NGROK_AUTHTOKEN=seu-token-ngrok-aqui
```
Modelo de arquivo `init-db.sql`
```sql
-- Cria o banco de dados separado para a Evolution API
-- (O banco 'n8n' já é criado automaticamente via POSTGRES_DB)
CREATE DATABASE evolution;
```

Executar o stack no Docker: 
```shell
sudo docker compose up -d
```
## 7° Agora gere uma API-Key do n8n e utilize o prompt do Antigravity para configurar o n8n-MCP

* Acesse a interface do n8n e gere uma api-key (https://seu-dominio.ngrok-free.app/settings/api)

* No Antrigravity digite o seguinte prompt
  
```text
Me ajude a configurar este MCP https://github.com/czlonkowski/n8n-mcp
```
* Forneça o link e chave API do seu n8n

  Link n8n "https://seu-dominio.ngrok-free.app"

  API-Key n8n = "sua-API-Key-n8n-aqui"
 
* Permita as configurações automatizadas até finalizar a configuração

* Para confirmar digite o prompt
```text
Gostaria de saber se a conexão do n8n está OK, se há algum servidor MCP disponível e qual diretório esta alocado?
```
* Ou verifique em na interface do Antigravity `Customizations >> Installed`

---
### Exemplo de resposta se tudo estiver OK

Sim, atualmente há **1 servidor MCP** configurado e disponível:

### **`n8n-mcp`**
Permite interagir diretamente com instâncias do **n8n**, automatizando o ciclo de vida de fluxos e nós. 

**Principais capacidades disponíveis:**
* **Gestão de Workflows:** Criar, obter, atualizar, validar, testar e deletar workflows (`n8n_create_workflow`, `n8n_update_full_workflow`, `n8n_validate_workflow`, `n8n_test_workflow`, etc.).
* **Exploração de Nós e Templates:** Pesquisar nós, templates oficiais e da comunidade (`search_nodes`, `get_node`, `search_templates`, `get_template`).
* **Execuções e Auditoria:** Consultar histórico de execuções (`n8n_executions`), verificar a saúde da instância (`n8n_health_check`) e auditar boas práticas (`n8n_audit_instance`).
* **Credenciais e Pastas:** Gerenciar credenciais e organização de pastas (`n8n_manage_credentials`, `n8n_manage_folders`).

---

Ran list MCP server directory
Ran list n8n-mcp contents
Ran find files in antigravity appData
Ran check n8n-mcp binary link · Exited with code 2
Ran list workspace contents
Ran check .gemini directory
Ran check config directory
Ran check config subdirectories
Ran read project configs

O servidor MCP **`n8n-mcp`** está alocado nos seguintes diretórios do seu sistema:

### 1. Definições e Schemas das Ferramentas (Metadados do Antigravity)
* **Caminho:** `/home/seu_user/.gemini/antigravity/mcp/n8n-mcp/`
* **Conteúdo:** Contém os schemas JSON de cada ferramenta disponibilizada pelo servidor (ex.: `n8n_create_workflow.json`, `search_nodes.json`, `n8n_test_workflow.json`, etc.).

### 2. Binário / Executável
* **Link no Antigravity:** `/home/seu_user/.gemini/antigravity/bin/n8n-mcp`
* **Origem da instalação (Node/npm):** `/home/seu_user/.local/share/node/bin/n8n-mcp`

Caso precise de outros servidores MCP (como GitHub, Postgres, SQLite, Slack, Figma, etc.), eles podem ser configurados nas configurações de 
plugins/MCP ou através do Agent Marketplace. Se quiser configurar um novo, é só avisar!

---

* Para conferir sua cota semanal vá `Settings >> Models`

---

## 8° Criar um Atalho para o Antigravity

Criar um arquivo Antigravity.desktop e copiar para pasta de aplicações do Debian 13
```desktop
[Desktop Entry]
Version=1.0
Type=Application
Name=Antigravity
Comment=Executa o Antigravity
Exec=/home/seu_user/Antigravity/Antigravity-x64/antigravity
Icon=utilities-terminal
Terminal=true
Categories=Utility;
```
```bash
chmod +x Antigravity.desktop
sudo cp -a Antigravity.desktop /usr/share/applications/
```
## 9° Criar Credenciais para Google Gmail, Drive, Docs, Sheets, etc

1° Acessar Google Cloud Console com sua conta Gmail https://cloud.google.com/

2° Criar um novo projeto chamado "n8n"

3° Ativar APIs Google (Drive, Gmail, Docs, etc)

4° Criar permissão OAuth (adicione seu gmail, público alvo externo)

5° Adicionar usuário de teste com seu gmail

6° Criar ID do cliente OAuth (Aplicativo Web, adicionar URL de redirecionamento fornecida pelo n8n)

7° Acessar área do cliente e copiar ID e Secret Key para autenticação OAuth via n8n

## 10° Gerar API-Keys de IA

https://aistudio.google.com

https://groq.com
