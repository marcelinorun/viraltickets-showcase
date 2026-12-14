<img src="assets/cover.svg" width="100%" alt="Viral Tickets · Do ingresso à entrada. Estudo de caso de Marcelino Gustavo.">

# Viral Tickets

Quem chega à portaria precisa encontrar o ingresso rapidamente. Quem está na entrada precisa saber se já pode liberar a passagem. E o produtor precisa acompanhar o evento sem perder de vista a operação.

Desenvolvi as interfaces web, os aplicativos, a API e as integrações da plataforma, além de trabalhar no banco de dados e na infraestrutura. Este repositório reúne capturas e documentação. O código do produto é privado.

[Estudo de caso](docs/estudo-de-caso.md) · [Arquitetura](docs/arquitetura.md) · [Aplicativos](docs/aplicativos.md) · [Galeria completa](docs/telas.md)

## O site em dezembro de 2026

A página de descoberta apresenta o programa de indicação antes da seleção por categorias. [Ver a abertura no computador](assets/site-desktop.jpg) · [Ver em largura de celular](assets/site-celular.jpg) · [Abrir o site](https://viraltickets.com.br/)

[![Destaque do programa de indicação e acesso aos eventos](assets/site-secao.jpg)](assets/site-secao.jpg)

*Site público em 14/12/2026. O navegador restringiu mídia e recursos externos. A tela documenta a comunicação da campanha, sem demonstrar vendas ou pagamentos.*

## Um ingresso, três momentos

<p align="center">
  <a href="docs/telas/cliente.md#cliente-carteira"><img src="docs/images/cliente-carteira.png" width="30%" alt="Carteira no aplicativo do cliente, em demonstração"></a>
  <a href="docs/telas/operacao.md#app-checkin-leitura"><img src="docs/images/app-checkin-leitura.png" width="30%" alt="Equipe de entrada prepara a leitura em um evento de teste"></a>
  <a href="docs/telas/operacao.md#app-checkin-confirmado"><img src="docs/images/app-checkin-confirmado.png" width="30%" alt="Aplicativo de check-in indica a confirmação da entrada no teste"></a>
</p>

1. **Apresentar.** Na carteira, o participante localiza o ingresso e consulta os detalhes da compra.
2. **Ler.** A equipe confere o evento e o dia da operação antes de usar a câmera ou informar o código.
3. **Confirmar.** O aplicativo exibe o resultado recebido. Se a confirmação ainda não chegou, existe um [estado pendente](docs/telas/operacao.md#app-checkin-pendente).

Essa distinção importa na fila. Ter o ingresso disponível no celular permite apresentá-lo. A autorização da entrada depende da confirmação do servidor.

## O que o produtor acompanha

<a href="docs/telas/produtor-web.md"><img src="docs/images/produtor-dashboard.jpg" width="100%" alt="Painel do produtor em ambiente local de demonstração"></a>

O painel reúne vendas, portarias, entradas e financeiro no contexto de um evento. [Veja as telas do produtor](docs/telas/produtor-web.md) ou [acompanhe a operação pelo aplicativo](docs/telas/produtor-app.md).

**Sobre os aplicativos e o painel.** Os registros da galeria são de agosto e setembro de 2026. Mostram demonstrações, testes e modelos sem dados operacionais, identificados nas páginas da galeria. Os valores simulados não representam resultados comerciais.

## Como as interfaces se conectam

Os aplicativos Cliente, Produtor e Check-in usam Flutter e Dart. O site e os painéis web usam PHP, JavaScript, HTML e CSS. A API em PHP conecta as interfaces ao MariaDB e às integrações de pagamento, autenticação e comunicação.

## Galeria original de 43 telas

| Galeria | Capturas |
| --- | ---: |
| [Cliente](docs/telas/cliente.md) | 10 |
| [App Produtor](docs/telas/produtor-app.md) | 5 |
| [Administração web](docs/telas/admin.md) | 11 |
| [Painel do Produtor](docs/telas/produtor-web.md) | 9 |
| [Check-in e Portaria](docs/telas/operacao.md) | 7 |
| [Site público](docs/telas/site.md) | 1 |

As três capturas da página pública de dezembro ficam separadas desta galeria.

[Conheça meu trabalho](https://marcelino.run) · [Fale comigo](mailto:marcelino.rundev@gmail.com) · [Uso das imagens](NOTICE.md)
