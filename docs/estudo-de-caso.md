# Viral Tickets · Estudo de caso

[Apresentação](../README.md) · [Galeria de telas](telas.md) · [Visão técnica](arquitetura.md)

## Contexto

Uma plataforma de ingressos atende pessoas com objetivos diferentes no mesmo evento. O participante quer encontrar e acessar seu ingresso. O produtor precisa acompanhar o evento. A administração coordena a plataforma, enquanto a equipe de entrada precisa de uma resposta clara para cada validação.

O desafio de produto é conectar essas tarefas sem exigir que cada público navegue por funções que não pertencem ao seu trabalho.

## Minha atuação

O trabalho de Marcelino Gustavo reúne desenvolvimento das interfaces web, aplicativos, API, integrações, estrutura de dados e infraestrutura. O projeto conecta a apresentação do produto às rotinas de operação, incluindo autenticação, compra, carteira de ingressos e check-in.

## Solução por jornada

### Cliente: da descoberta à carteira

As telas de início e exploração ajudam a localizar eventos. A página do evento apresenta as informações e o caminho de compra. O checkout organiza o pedido e as opções de pagamento; a carteira concentra os ingressos e suas ações.

Meet, conversa e ranking complementam a experiência do participante. Na galeria, contas, nomes e mensagens usados em testes estão identificados como demonstração.

[Ver as telas do Cliente](telas/cliente.md).

### Produtor: contexto do evento e acompanhamento

O painel web organiza vendas, compras, ingressos impressos, borderô, portarias, entradas e financeiro. O aplicativo oferece uma interface voltada à consulta e ao acompanhamento pelo celular.

As áreas financeiras distinguem recebimentos, disponibilidade e solicitações. Números exibidos em telas de teste servem para demonstrar a interface, sem constituir evidência de receita ou saldo real.

[Painel web](telas/produtor-web.md) · [App Produtor](telas/produtor-app.md).

### Administração e mapa de maquininhas

No Admin 2.0, o mapa associa a última posição informada ao terminal e à conta de portaria. O filtro de equipamentos sem localização preserva a visibilidade dos registros que ainda não têm coordenadas. [Ver a demonstração](telas/admin.md#onde-estão-as-maquininhas).

O Admin web reúne cadastro e gestão dos eventos, produtores, equipes, relatórios, campanhas, cupons, financeiro e solicitações de exclusão de conta. As capturas mostram templates locais sem registros de operação.

[Explorar a administração](telas/admin.md).

### Entrada: tornar a resposta compreensível

A equipe seleciona o evento e o dia de acesso antes da leitura. Câmera e código digitado atendem formas diferentes de consultar o ingresso.

O retorno diferencia a confirmação de entrada de um resultado pendente. Uma comunicação incerta não é apresentada como sucesso. Essa distinção ajuda o operador a entender quando precisa aguardar ou conferir o resultado.

O cliente pode apresentar um ingresso já sincronizado no aparelho; isso não significa autorizar validações offline na portaria.

[Ver leitura, confirmação e pendência](telas/operacao.md).

## Decisões de experiência

- **Hierarquia por tarefa:** descoberta e carteira para o cliente; evento e operação para o produtor; leitura e retorno para o check-in.
- **Contexto visível:** evento e dia de acesso permanecem importantes para interpretar as informações.
- **Estados explícitos:** a interface comunica o andamento de uma operação e os próximos passos disponíveis.
- **Ações condicionadas às regras:** transferências, reembolsos e operações financeiras dependem do estado e das permissões retornadas pela plataforma.
- **Web e mobile conectados:** a navegação muda conforme o público e dispositivo, mantendo uma base de regras compartilhada.

## O que este case demonstra

O conjunto evidencia um produto com múltiplos públicos, três aplicativos, painéis web e integrações entre experiência e operação. As telas permitem avaliar organização, abrangência funcional e decisões de interface.

Este material não apresenta métricas de conversão, faturamento, volume de usuários ou ganhos de desempenho, pois essas medidas não fazem parte das evidências publicadas. As capturas também não substituem testes de uma versão atual em produção.

## Aplicação em outros negócios

A experiência desenvolvida neste projeto se aplica a cenários que precisam conectar atendimento ao cliente, aplicativos, painéis de gestão, integrações e operações presenciais. O escopo de cada solução parte das regras e necessidades do negócio.

[Solicitar uma proposta](https://marcelino.run/#contact) · [Voltar ao showcase](../README.md).
