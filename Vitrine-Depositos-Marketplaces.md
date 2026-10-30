# Vitrine ↔ Depósitos (marketplaces e estoque por canal)

## Problema

Na ficha do produto (`product-details/{id}/Estoque`) o saldo é **por depósito** (ex.: Geladeiras, Freezer, Casa).

Nos marketplaces (Mercado Livre, iFood, shop próprio, etc.) o **mesmo anúncio** pode vender a partir de **vários pontos**:

| Origem física / lógica | Exemplo |
|------------------------|---------|
| Full / fulfillment do canal | 2 un. no Full ML |
| Casa | 4 un. em casa |
| Depósito próprio | 10 un. no depósito |

Tudo isso pode estar **disponível para venda no canal**, mas no ERP continua separado por depósito.

## Modelo no Controle Online

- **Marketplace / canal de venda** = **Vitrine** (`ProductShowcase`)
  - Campo `integrationKey`: `mercadolivre`, `ifood`, `shop`, `99food`, …
  - `name`: rótulo amigável (ex.: "ML Full", "ML Padrão", "Loja site")
- **Depósito** = `Inventory` (ex.: Geladeiras, Freezer, Casa, Depósito)
- **Saldo do produto no depósito** = `ProductInventory` (disponível, mín, máx, …)

### Associação

**N:N** `ProductShowcase` ↔ `Inventory` (tabela `product_showcase_inventory`).

Uma vitrine declara **quais depósitos alimentam a disponibilidade daquele canal**.

## Diagrama — entidades

```mermaid
erDiagram
  ProductShowcase ||--o{ ProductShowcaseInventory : has
  Inventory ||--o{ ProductShowcaseInventory : has
  Product ||--o{ ProductInventory : has
  Inventory ||--o{ ProductInventory : stores

  ProductShowcase {
    int id
    string name
    string integrationKey
    bool active
  }
  Inventory {
    int id
    string inventory
    string type
  }
  ProductShowcaseInventory {
    int product_showcase_id
    int inventory_id
  }
  ProductInventory {
    int id
    int product_id
    int inventory_id
    decimal available
  }
```

## Diagrama — fluxo mental (exemplo ML)

```mermaid
flowchart TB
  subgraph Canais["Canais / Vitrines"]
    MLF["Vitrine ML Full<br/>integrationKey=mercadolivre"]
    MLP["Vitrine ML Padrão<br/>integrationKey=mercadolivre"]
    SHOP["Vitrine Shop<br/>integrationKey=shop"]
  end

  subgraph Depositos["Depósitos Inventory"]
    FULL["Full"]
    CASA["Casa"]
    DEP["Depósito"]
    GEL["Geladeiras"]
  end

  MLF --> FULL
  MLP --> CASA
  MLP --> DEP
  SHOP --> CASA
  SHOP --> DEP

  subgraph Produto["Produto #1147 — Água Buonavita"]
    PI_FULL["ProductInventory Full = 2"]
    PI_CASA["ProductInventory Casa = 4"]
    PI_DEP["ProductInventory Depósito = 10"]
    PI_GEL["ProductInventory Geladeiras = 1"]
  end

  FULL --- PI_FULL
  CASA --- PI_CASA
  DEP --- PI_DEP
  GEL --- PI_GEL
```

## Diagrama — disponibilidade por canal

```mermaid
flowchart LR
  V[Vitrine V] --> D1[Depósito A]
  V --> D2[Depósito B]
  D1 --> S1["available A"]
  D2 --> S2["available B"]
  S1 --> SUM["disponivel V,P = A + B"]
  S2 --> SUM
  SUM --> SYNC["Push estoque marketplace<br/>ex. ML available_quantity"]
```

### Regra

Para um produto **P** e vitrine **V**:

```text
disponivel(V, P) = soma de ProductInventory.available
                   nos depósitos vinculados a V
                   (mesma company; só vínculos ativos)
```

O sync de estoque para o marketplace (ex.: `pushItemStock` no ML) deve usar **essa soma** (ou o depósito explícito configurado na vitrine), não um único depósito arbitrário.

## Exemplo de configuração (owner)

| Vitrine | integrationKey | Depósitos vinculados |
|---------|----------------|----------------------|
| ML Full | mercadolivre | Full |
| ML Padrão | mercadolivre | Casa + Depósito |
| Shop site | shop | Casa + Depósito |
| iFood | ifood | Geladeiras / balcão |

Produto #1147:

- **Geladeiras** disponível 1 → chips das vitrines que incluem Geladeiras
- **Freezer** disponível 0 → chips das vitrines vinculadas ao Freezer

## UX — aba Estoque do produto

Por card de depósito:

1. Nome do depósito + métricas (disponível, vendas, pedidos, …)
2. **Ícones / chips das vitrines** cujo N:N inclui aquele depósito
   - Badge por `integrationKey` (ML, iFood, shop, …)
   - Tooltip / nome da vitrine ("ML Full" vs "ML Padrão")

Implementação UI: `ui-products` — `ProductStockForm` + `showcaseChannelMeta`.

## API

- `ProductShowcase.inventories` — coleção de `/inventories/{id}` (`product_showcase:read|write`)
- `Inventory.showcases` — vitrines que usam o depósito (`inventory:read`)

Escrita: PUT da vitrine com lista de inventories **da mesma company**.

## Segurança

- Associação só entre vitrine e depósito da **mesma empresa**
- Operações com `ROLE_HUMAN` e filtros de company

## Issue

[ControleOnline/app-community#1251](https://github.com/ControleOnline/app-community/issues/1251)


## MCP vs Integração (regra de arquitetura)

O **MCP não consulta marketplaces diretamente** (Mercado Livre, Shopee, Amazon, Magalu, etc.).

| Camada | Responsabilidade |
|--------|------------------|
| **Integração HTTP** (`api-platform-integration`) | OAuth, import de produtos/pedidos, push de estoque, webhooks → grava **local** |
| **Domínio local** | `Product`, `ProductInventory`, `Order`, ExtraData com ids do marketplace, Vitrine↔Depósito |
| **MCP** | Lê/escreve **apenas** dados locais (produtos, estoques, pedidos) já vinculados aos números do canal |

Fluxo:

```mermaid
flowchart LR
  MP[Marketplace API] -->|sync integration-only| LOC[Product / Inventory / Order]
  LOC --> MCP[MCP tools]
  MCP -.->|proibido| MP
```

Exemplos MCP legítimos:
- `query_business_data` dataset `products` / `inventory` / `orders`
- `mercadolivre_status` (só Config local + endpoints de integração informativos)
- `mercadolivre_get_item` → produto **local** pelo id ExtraData `MercadoLivre`
- `mercadolivre_search_orders` → pedidos **locais** `app=MercadoLivre`

Import remoto continua em:
- `POST /marketplace/integrations/mercadolivre/products/import`
- `POST /marketplace/integrations/mercadolivre/orders/import`
