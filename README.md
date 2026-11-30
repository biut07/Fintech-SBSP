# Fintech-SBSP (FlowBank)

Sistema web de simulação bancária desenvolvido como Projeto Integrador, unindo uma interface front-end interativa a uma API REST em Java com Spring Boot. A aplicação permite o cadastro de clientes, autenticação segura, registro de compras/créditos e consulta de saldo e extrato detalhado.

## Funcionalidades

- **Cadastro e consulta de clientes:** criação de contas e listagem geral ou por ID.
- **Autenticação segura:** login por CPF e senha com criptografia via `BCryptPasswordEncoder`.
- **Gestão de transações:** registro de compras/créditos e histórico por cliente.
- **Saldo e extrato:** consulta de saldo atual e extrato detalhado.
- **Armazenamento em memória:** persistência leve via `MemoryStore` com carga inicial automática de usuários para teste.

## Capturas de Tela

### Tela Inicial (Opções)
<img width="1910" height="983" alt="SBSP HOME" src="https://github.com/user-attachments/assets/d919dc91-0d70-42ca-bda6-935fba76c679" />

### Personalização do Plano
<img width="1910" height="981" alt="SBSP PLANO" src="https://github.com/user-attachments/assets/765e35ba-152c-462a-96e8-80c94447155f" />

### Pagamento PIX
<img width="1910" height="979" alt="SBSP PIX" src="https://github.com/user-attachments/assets/ef403146-fe3a-4d56-9e8d-295a9e8430f2" />

## Tecnologias Utilizadas

**Front-end:**
- HTML5
- Tailwind CSS
- JavaScript

**Back-end (API):**
- Java 17+
- Spring Boot (Web & Security Crypto)
- Maven / Maven Wrapper (`mvnw`)

## Arquitetura do Projeto

```text
Fintech-SBSP/
└── SBSP/
    ├── sbsp/               # Aplicação Front-end (interface e lógica do cliente)
    │   └── sbsp-html/      # Páginas HTML, estilização e scripts
    └── sbsp-api/           # API REST em Spring Boot
        └── src/main/java/com/sbsp/api/
            ├── SbspApiApplication.java
            └── micro/
                ├── controller/  # Rotas HTTP (Endpoints)
                ├── service/     # Regras de negócio e cálculo de saldo
                ├── model/       # Entidades (Cliente, Compra)
                └── store/       # Banco de dados em memória (MemoryStore)
```

## Endpoints da API

| Recurso | Método | Rota | Descrição |
| :--- | :--- | :--- | :--- |
| **Clientes** | `POST` | `/api/clientes` | Cadastra um novo cliente |
| **Clientes** | `GET` | `/api/clientes` | Lista todos os clientes |
| **Clientes** | `GET` | `/api/clientes/{id}` | Busca um cliente por ID |
| **Login** | `POST` | `/api/login` | Autentica cliente por CPF e senha |
| **Compras** | `POST` | `/api/compras` | Registra uma compra ou crédito |
| **Compras** | `GET` | `/api/compras?clienteId={id}` | Lista compras de um cliente |
| **Saldo** | `GET` | `/api/saldo/{clienteId}` | Retorna o saldo atual |
| **Saldo** | `GET` | `/api/saldo/detalhado/{clienteId}` | Retorna saldo + extrato detalhado |

## Como Executar o Projeto

### Pré-requisitos
- **Java 17+**
- **Python 3** (para subir o servidor local do front-end)
- **Maven** (opcional, o projeto já inclui o wrapper `mvnw`)

### 1. Clonar o repositório
```bash
git clone https://github.com/biut07/Fintech-SBSP.git
cd Fintech-SBSP
```

### 2. Iniciar a API (Back-end)
No terminal, acesse a pasta da API e execute o Spring Boot:
```bash
cd SBSP/sbsp-api
./mvnw spring-boot:run
```
*(No Windows PowerShell, utilize `.\mvnw spring-boot:run`)*

A API ficará disponível em: `http://localhost:8080`

### 3. Iniciar o Front-end
Em um **segundo terminal**, acesse a pasta do front-end e suba o servidor local:
```bash
cd SBSP/sbsp/sbsp-html
python -m http.server 5500
```

A aplicação ficará acessível em: `http://localhost:5500`

### Dados para Teste
Ao iniciar a API, usuários de teste são carregados automaticamente em memória. Exemplo de acesso:
- **CPF:** `12345678901`
- **Senha:** `joao123`

## Autores

Projeto desenvolvido em equipe:
- **Bruna Izabel Uchechukwu Tony** — Desenvolvimento Front-end (lógica e interface)
- **Fernando Ribeiro Todaro**
- **Miguel Henrique Semensato**
