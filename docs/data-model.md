# Modelo de Dados - move-tech-orders-api

Documentação do esquema de banco de dados baseado no mapeamento O/RM (SQLAlchemy).

## Diagrama de Relacionamento (ERD)

```mermaid
erDiagram
    orders ||--o{ items : "possui"

    orders {
        string id PK
        string customer
        string status
        datetime created_at
    }

    items {
        string id PK
        string order_id FK
        string sku
        string description
        int quantity
    }
```

## Dicionário de Dados

### 1. Tabela: `orders`
Armazena as informações gerais dos pedidos.

| Campo | Tipo | Atributos | Descrição |
| :--- | :--- | :--- | :--- |
| `id` | String | PK, Default (UUIDv4) | Identificador único do pedido. |
| `customer` | String | Required (Not Null) | Nome ou identificação do cliente. |
| `status` | String | Default ('open') | Status atual do pedido. |
| `created_at` | DateTime | Default (Now UTC) | Data e hora de criação do registro. |

### 2. Tabela: `items`
Armazena os itens específicos que compõem cada pedido.

| Campo | Tipo | Atributos | Descrição |
| :--- | :--- | :--- | :--- |
| `id` | String | PK, Default (UUIDv4) | Identificador único do item. |
| `order_id` | String | FK (`orders.id`), Not Null | Código de associação com o pedido pai. |
| `sku` | String | Required (Not Null) | Código de estoque do produto. |
| `description` | String | Required (Not Null) | Descrição ou nome do produto. |
| `quantity` | Integer | Required (Not Null) | Quantidade solicitada do item. |

## Relacionamentos e Regras de Negócio

* **Orders 1:N Items**: Um pedido (`orders`) pode conter múltiplos itens (`items`). Um item está estritamente vinculado a um único pedido.
* **Exclusão em Cascata (Cascade Delete)**: A remoção de um registro na tabela `orders` remove automaticamente todos os registros dependentes na tabela `items` (`cascade="all, delete-orphan"`).
