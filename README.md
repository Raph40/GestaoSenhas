# Gestão de Senhas

Uma aplicação web desenvolvida para centralizar e organizar contas pessoais numa única plataforma privada.

O projeto permite aos utilizadores gerir diferentes titulares e as respetivas contas, mantendo as informações organizadas num único local. Cada utilizador tem acesso às suas próprias informações através de um sistema de autenticação.

## Tecnologias utilizadas

| Tecnologia | Utilização |
|---|---|
| Python | Linguagem de programação |
| FastAPI | Desenvolvimento da API e backend |
| JavaScript | Desenvolvimento do frontend |
| Vite | Ferramenta de desenvolvimento do frontend |
| Tailwind CSS | Estilização da interface |
| MySQL | Base de dados relacional |
| MySQL Connector | Ligação entre Python e MySQL |
| Argon2 | Hashing de palavras-passe |
| Pydantic | Validação de dados |
| Uvicorn | Servidor ASGI |
| Docker | Containerização da aplicação |
| Docker Compose | Orquestração dos serviços |

## Funcionalidades principais

### Autenticação e gestão de utilizadores
- Registo de novos utilizadores.
- Autenticação através de email e palavra-passe.
- Verificação de credenciais.
- Gestão de sessões através de cookies.
- Expiração automática das sessões.
- Proteção das palavras-passe de acesso através de Argon2.

### Gestão de titulares
- Criação de titulares associados ao utilizador.
- Consulta dos titulares registados.
- Edição de titulares.
- Eliminação de titulares.

### Gestão de contas
- Registo de contas de diferentes plataformas e serviços.
- Associação de contas a titulares.
- Consulta das contas registadas.
- Filtragem de contas por titular.
- Edição das informações das contas.
- Consulta das palavras-passe guardadas.
- Eliminação de contas.

### Base de dados
- Armazenamento de utilizadores, titulares e contas.
- Gestão de relações entre as diferentes entidades.
- Utilização de MySQL para persistência dos dados.

## Estrutura do projeto

```text
GestaoSenhas/
│
├── DB/
│   └── dbContas.sql
│
├── backend/
│   ├── Dockerfile
│   ├── main.py
│   ├── connect.py
│   └── requirements.txt
│
├── frontend/
│   ├── Dockerfile
│   ├── package.json
│   └── ...
│
├── compose.yaml
└── .env
```

## Organização do código

| Ficheiro | Responsabilidade |
|---|---|
| `backend/main.py` | Implementação da API FastAPI, autenticação, sessões e operações sobre utilizadores, titulares e contas. |
| `backend/connect.py` | Configuração e gestão da ligação à base de dados MySQL. |
| `backend/requirements.txt` | Dependências Python necessárias ao backend. |
| `frontend/` | Interface web e interação com a API. |
| `frontend/package.json` | Dependências e comandos de execução do frontend. |
| `DB/dbContas.sql` | Estrutura da base de dados e definição das relações entre tabelas. |
| `compose.yaml` | Configuração dos serviços e respetiva execução através de Docker Compose. |

## Modelo de dados

A aplicação utiliza uma base de dados relacional MySQL, organizada em quatro tabelas principais:

| Tabela | Descrição |
|---|---|
| `Utilizadores` | Armazena os dados dos utilizadores registados. |
| `Titular` | Guarda os titulares associados a cada utilizador. |
| `Contas` | Armazena as contas associadas aos respetivos titulares. |
| `Sessao` | Gere as sessões de autenticação dos utilizadores. |

## Instalação e execução

### Pré-requisitos

- [Docker](https://www.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)

### 1. Clonar o repositório

```bash
git clone https://github.com/Raph40/GestaoSenhas.git
```

Entrar na pasta do projeto:

```bash
cd GestaoSenhas
```

### 2. Configurar as variáveis de ambiente

Criar e configurar os ficheiros `.env` necessários, de acordo com as configurações do backend e do Docker Compose.

Não utilizar credenciais reais no repositório.

### 3. Executar a aplicação

A partir da pasta principal do projeto:

```bash
docker compose up --build
```

Este comando constrói as imagens e inicia os seguintes serviços:

- **Frontend:** Interface web.
- **Backend:** API desenvolvida com FastAPI.
- **MySQL:** Base de dados relacional.

### 4. Aceder à aplicação

Após iniciar os serviços, a aplicação fica disponível nos seguintes endereços:

| Serviço | Endereço |
|---|---|
| Frontend | http://localhost:3000 |
| Backend | http://localhost:8081 |
| Documentação da API | http://localhost:8081/docs |

### 5. Parar a aplicação

```bash
docker compose down
```

## Licença

Este repositório não contém um ficheiro `LICENSE`. Não está, por isso, especificada uma licença para a utilização, modificação ou distribuição do código-fonte.
