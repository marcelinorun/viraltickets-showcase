<p align="center">
  <img src="assets/cover.svg" width="100%" alt="Viral Tickets — da descoberta do evento à entrada do público. Showcase por Marcelino.run.">
</p>

<p align="center">
  <strong>Uma plataforma de eventos que conecta o participante à operação.</strong><br>
  Site, painéis web e três aplicativos para Cliente, Produtor e Check-in.
</p>

<p align="center">
  <a href="docs/estudo-de-caso.md">Estudo de caso</a> ·
  <a href="docs/telas.md">Galeria com 43 telas</a> ·
  <a href="docs/arquitetura.md">Visão técnica</a> ·
  <a href="docs/aplicativos.md">Aplicativos</a>
</p>

## Do ingresso à entrada

Comprar um ingresso é uma parte da experiência. Por trás dela, o produtor precisa organizar eventos e acompanhar vendas; a administração precisa coordenar a plataforma; e a equipe de entrada precisa entender o resultado de cada leitura.

O **Viral Tickets** reúne essas jornadas em interfaces próprias para cada público, conectadas por uma API e uma base de dados compartilhada.

Este repositório apresenta o produto, as decisões de interface e minha atuação no desenvolvimento. **O código-fonte da plataforma é privado.** O showcase contém documentação e imagens selecionadas para o portfólio.

**Desenvolvimento:** [Marcelino Gustavo · Marcelino.run](https://marcelino.run)

**Atuação:** interfaces web, aplicativos, API, integrações, banco de dados e infraestrutura.

## Uma experiência para cada público

| Quem usa | O que precisa resolver | Interfaces |
| --- | --- | --- |
| Cliente | Encontrar eventos, comprar e acessar os ingressos. | Site, área do cliente e app Cliente. |
| Produtor | Organizar eventos e acompanhar vendas, entradas e financeiro. | Painel web e app Produtor. |
| Administração | Gerenciar a plataforma, eventos, produtores, equipe e solicitações. | Painel Admin web. |
| Equipe de entrada | Conferir o ingresso e entender o resultado da validação. | App Check-in, portaria e check-in web. |

### O produto no celular

<p align="center">
  <a href="docs/telas/cliente.md"><img src="docs/images/cliente-inicio.png" width="245" alt="App Cliente: início com conta de demonstração"></a>
  <a href="docs/telas/produtor-app.md"><img src="docs/images/app-produtor-inicio.png" width="245" alt="App Produtor: resumo de um evento de teste"></a>
  <a href="docs/telas/operacao.md"><img src="docs/images/app-checkin-leitura.png" width="245" alt="App Check-in: leitura em evento de teste"></a>
</p>

<p align="center"><sub>Cliente · Produtor · Check-in — interfaces com dados de demonstração e teste.</sub></p>

### A operação no navegador

<a href="docs/telas/produtor-web.md"><img src="docs/images/produtor-dashboard.jpg" width="100%" alt="Painel do Produtor renderizado localmente, sem dados de operação"></a>

O painel reúne o contexto do evento e os caminhos para vendas, compras, ingressos impressos, borderô, portarias, entradas e financeiro. [Explorar o painel do produtor](docs/telas/produtor-web.md).

## A jornada conectada

1. **Descobrir:** encontrar o evento e entender suas informações.
2. **Comprar:** escolher o ingresso e acompanhar o estado do pedido.
3. **Acessar:** consultar a carteira e apresentar o ingresso.
4. **Validar:** conferir o acesso e receber a confirmação do servidor.
5. **Acompanhar:** consultar a operação nas áreas do produtor e da administração.

Cada etapa tem uma interface e regras próprias. A [visão técnica](docs/arquitetura.md) explica como elas se conectam, sem expor a configuração interna.

## Decisões de produto e interface

| Decisão | Aplicação no produto |
| --- | --- |
| Organizar por público | Cliente, produtor, administração e entrada têm navegações voltadas às suas tarefas. |
| Manter o contexto do evento | Seleção de evento e dia de acesso orienta consultas e leituras. |
| Explicar o estado da operação | Compra, recebimento e validação têm estados visíveis para apoiar a próxima ação. |
| Tratar conexão incerta | O check-in apresenta uma pendência quando não há confirmação suficiente do servidor. |
| Oferecer alternativas de entrada | Leitura por câmera e código digitado apoiam cenários distintos de operação. |
| Conectar web e mobile | As interfaces compartilham as regras do produto por meio da API. |

[Ler o estudo de caso completo](docs/estudo-de-caso.md).

## Base tecnológica

| Camada | Tecnologias |
| --- | --- |
| Interfaces web | PHP, JavaScript, HTML e CSS |
| Aplicativos | Flutter e Dart para Android e iOS |
| Serviços e dados | API PHP e MariaDB |
| Integrações | Pagamentos, autenticação, email e notificações |
| Operação | Infraestrutura, publicação, configuração de ambientes e acompanhamento técnico |

O painel Admin é web. Os três aplicativos são Cliente, Produtor e Check-in. Detalhes de implementação, endpoints, banco e ambientes permanecem no projeto privado.

## Conheça as telas

| Galeria | Capturas |
| --- | ---: |
| [Cliente](docs/telas/cliente.md) | 10 |
| [App Produtor](docs/telas/produtor-app.md) | 5 |
| [Administração web](docs/telas/admin.md) | 11 |
| [Painel do Produtor](docs/telas/produtor-web.md) | 9 |
| [Check-in e Portaria](docs/telas/operacao.md) | 7 |
| [Site público](docs/telas/site.md) | 1 |

As imagens registram interfaces de agosto e setembro de 2026. Dados de demonstração, valores simulados e templates vazios estão identificados nas legendas; não representam resultados comerciais. A galeria reúne as capturas disponíveis, sem cobrir todas as variações e estados do produto.

## App Cliente

**[Baixar na App Store](https://apps.apple.com/br/app/viral-tickets/id6807254590)** · **[Baixar no Google Play](https://play.google.com/store/apps/details?id=br.com.viraltickets.viral_tickets_cliente)**

As lojas distribuem o aplicativo separadamente deste showcase. Veja o [guia dos aplicativos](docs/aplicativos.md) para entender o papel de cada um.

---

## Seu negócio precisa conectar site, aplicativo e operação?

Desenvolvo soluções que ligam a experiência do cliente aos processos da empresa. Podemos partir do seu cenário para definir as interfaces, integrações e etapas do projeto.

**[Conheça meu trabalho](https://marcelino.run)** · **[Solicitar uma proposta](https://marcelino.run/#contact)** · [Enviar um email](mailto:marcelino.rundev@gmail.com)

<sub>Marcelino Gustavo · Desenvolvimento full-stack, aplicativos e infraestrutura.</sub>
