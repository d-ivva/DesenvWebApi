# Cenário 2 — Docker Desktop no Windows

**Disciplina:** Desenvolvimento de Sistemas Web  
**Professor:** Matheus Cataneo

> Use este guia se você vai rodar o PostgreSQL e o pgAdmin via Docker Desktop no Windows.  
> O PostgreSQL **não será instalado** — ele rodará como container.

---

## O que você vai instalar

| Ferramenta | Finalidade |
|---|---|
| WSL 2 | Subsistema Linux exigido pelo Docker Desktop no Windows |
| Docker Desktop | Plataforma para rodar containers |

---

## 1. Instalando o WSL 2

O Docker Desktop no Windows exige o WSL 2 (Windows Subsystem for Linux versão 2).

### Passo 1: Verifique a versão do Windows

Pressione `Win + R`, digite `winver`, pressione **Enter**. O WSL 2 exige Windows 10 versão 1903 ou superior, ou qualquer versão do Windows 11.

### Passo 2: Instale o WSL 2

Abra o **PowerShell como Administrador** e execute:

```powershell
wsl --install
```

Este comando habilita os componentes necessários, instala o WSL 2 e o Ubuntu como distribuição padrão.

**Reinicie o computador quando solicitado.**

### Passo 3: Configure o Ubuntu (primeira vez após reiniciar)

O Ubuntu abrirá automaticamente pedindo:
- Um nome de usuário Linux (ex: `aluno`)
- Uma senha para esse usuário

> Essa senha é só para o ambiente Ubuntu — não tem relação com o PostgreSQL.

### Passo 4: Confirme o WSL 2

```powershell
wsl --list --verbose
```

A coluna VERSION deve mostrar **2** para o Ubuntu. ✅

---

## 2. Instalando o Docker Desktop

### Passo 1: Baixe

Acesse: **https://www.docker.com/products/docker-desktop/**

Clique em **"Download Docker Desktop for Windows"**.

### Passo 2: Instale

Execute o instalador. Na tela de configuração, mantenha marcado:
- ✅ Use WSL 2 instead of Hyper-V

**Reinicie o computador quando solicitado.**

### Passo 3: Inicie o Docker Desktop

Abra pelo menu Iniciar ou atalho na área de trabalho. Na primeira abertura aceite os termos de uso e aguarde o Docker inicializar — o ícone na bandeja ficará **verde** quando estiver pronto.

### Passo 4: Verifique

```powershell
docker --version
docker compose version
```

Ambos devem retornar versões. ✅

> **O Docker Desktop precisa estar aberto e com o ícone verde** para os containers funcionarem. Sempre verifique antes de começar a trabalhar.

---

## 3. Criando o docker-compose.yml

### Passo 1: Crie uma pasta para o arquivo

```powershell
mkdir C:\ProjetosWeb
cd C:\ProjetosWeb
code .
```

### Passo 2: Crie o arquivo

No VS Code, crie um novo arquivo chamado `docker-compose.yml` com o seguinte conteúdo:

```yaml
# docker-compose.yml
# PostgreSQL + pgAdmin para ambiente de desenvolvimento

services:

  postgres:
    image: postgres:16-alpine
    container_name: postgres-aula
    restart: unless-stopped
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres123
      POSTGRES_DB: produtosdb
      # O banco "produtosdb" é criado automaticamente na primeira vez.
    ports:
      - "5432:5432"
      # Expõe a porta 5432 do container para o Windows.
      # A API .NET conecta via localhost:5432.
    volumes:
      - dados-postgres:/var/lib/postgresql/data
      # Persiste os dados mesmo ao parar/reiniciar o container.
    networks:
      - rede-db

  pgadmin:
    image: dpage/pgadmin4:latest
    container_name: pgadmin-aula
    restart: unless-stopped
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@admin.com
      PGADMIN_DEFAULT_PASSWORD: admin123
    ports:
      - "8080:80"
      # Acesse o pgAdmin em: http://localhost:8080
    depends_on:
      - postgres
    networks:
      - rede-db

volumes:
  dados-postgres:

networks:
  rede-db:
    driver: bridge
```

### Passo 3: Suba os containers

No PowerShell, dentro da pasta `C:\ProjetosWeb`:

```powershell
docker compose up -d
```

Na primeira execução o Docker baixa as imagens — pode demorar alguns minutos dependendo da internet. Saída esperada:

```
[+] Running 3/3
 ✔ Network projetosweb_rede-db    Created
 ✔ Container postgres-aula        Started
 ✔ Container pgadmin-aula         Started
```

### Passo 4: Verifique se os containers estão rodando

```powershell
docker compose ps
```

```
NAME              STATUS          PORTS
postgres-aula     Up              0.0.0.0:5432->5432/tcp
pgadmin-aula      Up              0.0.0.0:8080->80/tcp
```

Ambos com status **Up**. ✅

---

## 4. Acessando o pgAdmin

Abra no navegador: **http://localhost:8080**

**Login:**
- Email: `admin@admin.com`
- Password: `admin123`

### Conecte ao servidor PostgreSQL

1. Clique com botão direito em **Servers** → **Register → Server...**
2. Aba **General** → **Name:** `PostgreSQL Docker`
3. Aba **Connection**:
   - **Host:** `postgres` ← ⚠️ escreva `postgres`, não `localhost`
   - **Port:** `5432`
   - **Username:** `postgres`
   - **Password:** `postgres123`
4. Clique em **Save**

> O campo Host deve ser `postgres` (nome do serviço no compose). Dentro da rede Docker os containers se enxergam pelo nome do serviço. Se digitar `localhost`, o pgAdmin tentará conectar a si mesmo.

### Confirme o banco

**Servers → PostgreSQL Docker → Databases** — o banco `produtosdb` deve aparecer criado automaticamente. ✅

---

## 5. Connection string para a API

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Port=5432;Database=produtosdb;Username=postgres;Password=postgres123"
  }
}
```

> A API roda no Windows e conecta ao container via `localhost:5432`, que foi exposto pelo mapeamento de portas no compose.

---

## 6. Comandos do dia a dia

```powershell
# Subir os containers
docker compose up -d

# Parar os containers (dados são mantidos)
docker compose stop

# Iniciar containers parados
docker compose start

# Ver status
docker compose ps

# Ver logs do PostgreSQL (útil para depurar erros de conexão)
docker compose logs postgres

# Remover containers — os dados do volume são MANTIDOS
docker compose down

# Remover containers E volume — APAGA TODOS OS DADOS do banco
docker compose down -v
```

> ⚠️ `docker compose down -v` apaga os dados permanentemente. Use só se quiser recomeçar do zero.

---

## 7. Solução de problemas comuns

**"port 5432 is already in use"**  
Você tem o PostgreSQL instalado localmente rodando na mesma porta. Abra `services.msc`, encontre o serviço `postgresql-x64-16` e pare-o. Depois suba os containers novamente.

**Docker Desktop não inicia / ícone vermelho**  
Confirme que o WSL 2 está instalado: `wsl --list --verbose` (VERSION deve ser 2). Tente reiniciar o Docker Desktop clicando com botão direito no ícone da bandeja → Restart Docker Desktop.

**pgAdmin não conecta ao PostgreSQL**  
Confirme que o campo Host está como `postgres` (nome do serviço), não `localhost`.

**Containers somem após reiniciar o Windows**  
O Docker Desktop não sobe os containers automaticamente ao reiniciar. Execute `docker compose up -d` na pasta do `docker-compose.yml` sempre que for trabalhar.

---

## Resumo

```
PostgreSQL 16  → container Docker (postgres-aula)
pgAdmin 4      → container Docker, acesse em http://localhost:8080
Banco          → produtosdb (criado automaticamente)
Host           → localhost (para a API) / postgres (dentro do Docker)
Porta          → 5432
Usuário        → postgres
Senha          → postgres123
Dados          → persistidos no volume Docker "dados-postgres"
```
