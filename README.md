# Gestão de Senhas

Uma aplicação web desenvolvida para centralizar e organizar contas pessoais numa única plataforma privada.

O projeto permite aos utilizadores gerir diferentes titulares e as respetivas contas, mantendo as informações organizadas num único local. Cada utilizador tem acesso às suas próprias informações através de um sistema de autenticação.

> [!WARNING]
> Este é um **projeto de aprendizagem**. As palavras-passe das contas guardadas ficam **em texto simples** na base de dados. Não o uses com credenciais reais.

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
- Cookie de sessão com validade de 30 minutos.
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
- Consulta das palavras-passe guardadas (escondidas por omissão).
- Pesquisa de contas por entidade.
- Eliminação de contas.

### Base de dados
- Armazenamento de utilizadores, titulares e contas.
- Gestão de relações entre as diferentes entidades.
- Utilização de MySQL para persistência dos dados.

## Estrutura

```text
GestaoSenhas/
├── DB/
│   ├── dbContas.sql          # Script de criação da base de dados
│   └── dbGestaoContas.mwb    # Modelo do MySQL Workbench
├── backend/
│   ├── main.py               # API, autenticação e sessões
│   ├── connect.py            # Ligação ao MySQL
│   ├── infdotenv.py          # Leitura das variáveis de ambiente
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/
│   ├── paginasHTML/          # Páginas, scripts e estilos
│   ├── vite.config.js
│   └── Dockerfile
└── compose.yaml
```

### Organização do código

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

## Como executar com Docker

Precisas do [Docker](https://docs.docker.com/get-docker/) com Docker Compose.

**1. Clonar o repositório**

```bash
git clone https://github.com/Raph40/GestaoSenhas.git
cd GestaoSenhas
```

**2. Criar os ficheiros `.env`**

`.env` (na raiz), usado pelo Docker Compose:

```env
password=escolhe_uma_password
database=gestaoContas
```

`backend/.env`, usado pela API:

```env
host=127.0.0.1
user=root
password=escolhe_uma_password
database=gestaoContas
```

A `password` e a `database` têm de ser iguais nos dois ficheiros. O nome `gestaoContas` não deve ser alterado, porque também está escrito no script SQL e no código.

O `host=127.0.0.1` é usado sem Docker. Com Docker, o `compose.yaml` substitui-o por `db`, o nome do serviço MySQL.

**3. Arrancar**

```bash
docker compose up --build
```

| Serviço | Endereço |
|---|---|
| Aplicação | http://localhost:3000 |
| API | http://localhost:8081 |
| Documentação da API | http://localhost:8081/docs |

**4. Parar**

```bash
docker compose down
```

Para apagar também os dados da base de dados, usa `docker compose down -v`.

## Como executar sem Docker

Precisas de Python 3.13, Node.js 22 e MySQL 8. No MySQL, ativa `lower_case_table_names=1` (tem de ser definido quando o servidor é inicializado).

```bash
# Base de dados
mysql -u root -p < DB/dbContas.sql

# Backend (com o backend/.env criado)
cd backend
pip install -r requirements.txt
python main.py

# Frontend (noutro terminal, a partir da raiz)
cd frontend
npm install
npm run dev
```

## API

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/emailExistente` | Verifica se um email já está registado |
| `POST` | `/registar` | Cria um utilizador |
| `POST` | `/login` | Inicia sessão |
| `DELETE` | `/sairConta` | Termina a sessão |
| `GET` | `/paginaContas` | Dados do utilizador e dos titulares |
| `GET` | `/contas` | Lista todas as contas |
| `GET` | `/contasTitular` | Lista as contas de um titular |
| `GET` | `/senhaConta` | Obtém a palavra-passe de uma conta |
| `POST` | `/criarDono` | Cria um titular |
| `PUT` | `/editarTitular` | Edita um titular |
| `DELETE` | `/deleteTitular` | Elimina um titular |
| `POST` | `/adicionarConta` | Cria uma conta |
| `PUT` | `/editarConta` | Edita uma conta |
| `DELETE` | `/deleteConta` | Elimina uma conta |

## Limitações conhecidas

- As palavras-passe das contas não são cifradas.
- A API não valida no servidor se a sessão expirou.
- A API não confirma se o titular indicado numa conta pertence ao utilizador.
- Não é possível eliminar um titular que ainda tenha contas.
- O botão de copiar a palavra-passe ainda não funciona.

## Próximos passos

- [ ] Cifrar as palavras-passe das contas
- [ ] Validar a sessão e a sua expiração em todas as rotas privadas
- [ ] Validar o dono do titular ao criar e editar contas
- [ ] Implementar o botão de copiar
- [ ] Acrescentar testes

## Licença

Este repositório não contém um ficheiro `LICENSE`. Não está, por isso, especificada uma licença para a utilização, modificação ou distribuição do código-fonte.
