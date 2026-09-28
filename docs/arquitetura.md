# Arquitetura · Visão de produto

[Apresentação](../README.md) · [Estudo de caso](estudo-de-caso.md) · [Galeria](telas.md)

O Viral Tickets conecta diferentes interfaces a uma camada de serviços e dados. Esta visão explica as responsabilidades de cada parte do produto.

```mermaid
flowchart TB
  subgraph WEB[Interfaces web]
    ClienteWeb[Site e área do cliente]
    ProdutorWeb[Painel do produtor]
    Admin[Administração]
    Portaria[Portaria e check-in web]
  end
  subgraph APPS[Aplicativos Flutter]
    ClienteApp[Cliente]
    ProdutorApp[Produtor]
    CheckinApp[Check-in]
  end
  WEB --> API[API e regras do produto]
  APPS --> API
  API --> Dados[(Dados relacionais)]
  API --> Integracoes[Pagamentos, autenticação e notificações]
  classDef interface fill:#211735,stroke:#9670e1,color:#eee5ff
  classDef service fill:#36204f,stroke:#b592ff,color:#fff
  class ClienteWeb,ProdutorWeb,Admin,Portaria,ClienteApp,ProdutorApp,CheckinApp interface
  class API,Dados,Integracoes service
```

## Responsabilidades

| Parte | Responsabilidade |
| --- | --- |
| Web | Apresentar eventos e oferecer ferramentas de compra, gestão e operação. |
| Apps | Atender Cliente, Produtor e Check-in em interfaces próprias para celular. |
| API | Interpretar solicitações, aplicar regras e permissões e conectar as integrações. |
| Dados | Manter as informações e os estados relacionados às jornadas do produto. |
| Integrações | Conectar a plataforma a serviços de pagamento, acesso e comunicação. |

Os aplicativos acessam a API; o banco permanece na camada de serviços. A apresentação de uma ação na interface não substitui sua autorização no servidor.

## Tecnologias

- **Web:** PHP, JavaScript, HTML e CSS.
- **Apps:** Flutter e Dart, com componentes e domínio compartilhados.
- **API:** PHP.
- **Banco relacional:** MariaDB.

## Exemplo: do pedido à entrada

```mermaid
flowchart LR
  Evento[Escolha do evento] --> Pedido[Criação do pedido]
  Pedido --> Pagamento[Confirmação de pagamento]
  Pagamento --> Carteira[Ingresso na carteira]
  Carteira --> Leitura[Leitura na entrada]
  Leitura --> Confirmacao[Validação pela API]
  Confirmacao --> Resultado[Resultado para o operador]
```

O fluxo é conceitual. Integrações e operações dependem das regras e da configuração do ambiente. Os diagramas não expõem topologia, endpoints, esquema do banco ou configurações internas.
