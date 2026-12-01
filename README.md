# API REST - Baozi Store

API REST desenvolvida em **Java** com **Spring Boot** para gerenciamento básico de **clientes**, **produtos** e **pedidos** da **Baozi Store**, como Atividade Prática da disciplina de **Desenvolvimento Web Back-End** (UNINTER).

## Tecnologias Utilizadas

- **Java 17**
- **Spring Boot** (Spring Web e Spring Data JPA)
- **Banco de Dados H2** (em memória)
- **Maven**
- **Postman** (testes dos endpoints)

## Arquitetura do Projeto

O projeto segue o padrão arquitetural **MVC**, organizado nos seguintes pacotes:

```text
src/main/java/com/uninter/baozistore
├── controller   # Endpoints REST (ClienteController, ProdutoController, PedidoController)
├── model        # Entidades JPA (Cliente, Produto, Pedido)
└── repository   # Interfaces Spring Data JPA
```

## Diagrama de Casos de Uso

![Diagrama de Casos de Uso - API REST Baozi Store](diagrama-casos-de-uso.png)

## Endpoints da API

### Clientes (`/clientes`)

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `POST` | `/clientes` | Cadastra um novo cliente |
| `GET` | `/clientes` | Lista todos os clientes |
| `GET` | `/clientes/{id}` | Consulta um cliente por ID |
| `DELETE` | `/clientes/{id}` | Remove um cliente por ID |

### Produtos (`/produtos`)

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `POST` | `/produtos` | Cadastra um novo produto |
| `GET` | `/produtos` | Lista todos os produtos |
| `GET` | `/produtos/{id}` | Consulta um produto por ID |
| `DELETE` | `/produtos/{id}` | Remove um produto por ID |

### Pedidos (`/pedidos`)

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `POST` | `/pedidos` | Registra um novo pedido |
| `GET` | `/pedidos` | Lista todos os pedidos |
| `GET` | `/pedidos/{id}` | Consulta um pedido por ID |
| `DELETE` | `/pedidos/{id}` | Remove um pedido por ID |

---

## Como Executar Localmente

1. Clone o repositório:

```bash
git clone [https://github.com/rafael7opes/baozistore](https://github.com/rafael7opes/baozistore)
```

2. Acesse a pasta do projeto e execute com o Maven Wrapper:

```bash
./mvnw spring-boot:run
```

3. A API ficará disponível em `http://localhost:8080`.

---

**Autor:** Rafael da Silva Lopes — Tecnologia em Análise e Desenvolvimento de Sistemas (UNINTER)
