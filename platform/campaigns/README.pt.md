---
title: Campanhas
description: Envie uma mensagem de WhatsApp para muitos destinatários de uma vez, a partir de um canal conectado.
---

Uma campanha pega uma mensagem de WhatsApp e a envia de uma vez para cada destinatário que você escolheu, a partir de um canal conectado. Você decide quem recebe, qual texto sai e quando. Depois que ela começa, a mesma tela mostra quantas mensagens foram enviadas e entregues, e quanto custou.

> [!NOTE]
> **Para desenvolvedores.** Integre as Campaigns ao seu próprio sistema pela [Campaigns API](/docs/reference/campaigns). Cada recurso e as condições de uso são os mesmos descritos abaixo para a versão da interface.

![Campanhas](./assets/campaign-ui-screencast.gif)

> [!NOTE]
> **O que você precisa para começar**
>
> 1. O canal de WhatsApp precisa estar conectado. Como fazer isso está em [Connect WABA](/docs/whatsapp/connect-waba).
> 2. Uma campanha de marketing ou de serviço precisa de um template aprovado. Texto livre só pode ser enviado dentro de uma [janela de 24 horas](/docs/whatsapp/24-hour-window) aberta. O template pode ser criado na [página do canal conectado](https://platform.1msg.io/channels), pela interface ou pelo método de API [addTemplate](/docs/reference/whatsapp/add-template).

## Início rápido

1. **Crie um segmento.** Abra **Campaigns → Segments → [New segment](https://platform.1msg.io/messaging/campaigns/segments/new)**. Adicione destinatários à mão, por um CSV ou por uma condição do Inbox, e defina os atributos que devem entrar na mensagem.

   Mais: [Criar um segmento](./segment.pt.md).

2. **Crie a campanha.** Para criar, abra [Campaigns](https://platform.1msg.io/messaging/campaigns) e clique em **New campaign**. Escolha o canal e o segmento e preencha o template ou o texto. Confira a prévia, faça um envio de teste e envie agora ou agende.

   Mais: [Criar uma campanha](./create.pt.md).

3. **Veja as estatísticas.** Abra a campanha. O resumo mostra a entrega e o custo real. As abas Recipients, Replies e Errors mostram o detalhe.

   Mais: [Análise da campanha](./analytics.pt.md).

## Recursos

### Segmento

<table>
<tr>
<td><img src="./assets/audience.png" alt="Um público em alguns minutos"></td>
<td><strong>Um público em alguns minutos</strong><br>Adicione destinatários à mão, envie um CSV ou reúna direto do Inbox, por exemplo todos os diálogos de um colega.</td>
</tr>
<tr>
<td><img src="./assets/dynamic.png" alt="Um público que se monta sozinho"></td>
<td><strong>Um público que se monta sozinho</strong><br>Um segmento dinâmico escolhe os destinatários pelas regras do Inbox: diálogos abertos, a janela de 24 horas, o responsável, a última mensagem. Você deixa de exportar e limpar listas à mão.</td>
</tr>
<tr>
<td><img src="./assets/stoplist.png" alt="Stoplist"></td>
<td><strong>Stoplist</strong><br>Quem cancela a inscrição vai para lá automaticamente: mensagens de marketing não são enviadas a essas pessoas, e você não paga por elas.<br>Utility e Auth entram na conta conforme a configuração.<br>Você pode definir as suas próprias palavras de parada.<br>Configurações, listas e palavras de parada são alteradas na seção de informações do canal → Settings.</td>
</tr>
</table>

### Envio

<table>
<tr>
<td><img src="./assets/preview.png" alt="Prévia"></td>
<td><strong>Prévia</strong><br>Veja a mensagem como o destinatário vai ver, antes do envio.</td>
</tr>
<tr>
<td><img src="./assets/test-send.png" alt="Envio de teste"></td>
<td><strong>Envio de teste</strong><br>Envie uma cópia para o seu telefone e confira o texto de verdade.</td>
</tr>
<tr>
<td><img src="./assets/schedule.png" alt="Enviar agora ou agendar"></td>
<td><strong>Enviar agora ou agendar</strong><br>Escolha um horário, e a campanha sai sozinha.</td>
</tr>
<tr>
<td><img src="./assets/personal.png" alt="Uma mensagem que soa pessoal"></td>
<td><strong>Uma mensagem que soa pessoal</strong><br>Envie os dados e defina atributos pessoais. Dá para fazer isso em qualquer canal.<br>“Ana, seu pedido <code>#1234</code> já está <code>a caminho</code>, e o seu desconto é de <code>15%</code>.”<br>Qualquer dado entra no template sozinho, e nenhum destinatário recebe uma mensagem com um espaço em branco.</td>
</tr>
<tr>
<td><img src="./assets/limit.png" alt="O seu limite diário"></td>
<td><strong>O seu limite diário</strong><br>A campanha se divide em partes e fica dentro do limite do seu número.</td>
</tr>
<tr>
<td><img src="./assets/lifetime.png" alt="Tempo de vida da mensagem"></td>
<td><strong>Tempo de vida da mensagem</strong><br>A oferta vale só hoje? Defina por quanto tempo a mensagem continua válida. Se a Meta não entregar nesse prazo, o destinatário não recebe e não vê uma oferta vencida no dia seguinte.</td>
</tr>
<tr>
<td><img src="./assets/control.png" alt="Controle total do envio"></td>
<td><strong>Controle total do envio</strong><br>Uma campanha que já está enviando pode ser pausada e retomada. Uma agendada pode voltar a rascunho para você editar.</td>
</tr>
</table>

### Análise

<table>
<tr>
<td><img src="./assets/cost.png" alt="Custo sem surpresa"></td>
<td><strong>Custo sem surpresa</strong><br>Você vê a previsão de custo antes de enviar e paga só pelas mensagens entregues.</td>
</tr>
<tr>
<td><img src="./assets/result.png" alt="O resultado em uma tela"></td>
<td><strong>O resultado em uma tela</strong><br>Quantas foram enviadas, entregues e lidas, e quantas respostas e erros houve.</td>
</tr>
<tr>
<td><img src="./assets/analytics.png" alt="Análise detalhada"></td>
<td><strong>Análise detalhada</strong><br>Você vê não só o total, mas o detalhe de cada destinatário.<br>Quando a mensagem foi entregue e quando foi lida.<br>Quem respondeu, e quando.<br>Todas as respostas: tanto um toque no botão quanto texto livre.<br>A lista de destinatários para quem a mensagem não chegou, e qual foi o erro.</td>
</tr>
<tr>
<td><img src="./assets/retry.png" alt="Nova tentativa para quem não recebeu"></td>
<td><strong>Nova tentativa para quem não recebeu</strong><br>Em um passo, crie uma nova campanha só com os destinatários para quem a mensagem não chegou.</td>
</tr>
<tr>
<td><img src="./assets/report.png" alt="Relatório de gastos"></td>
<td><strong>Relatório de gastos</strong><br>Reúna o gasto por canal, período ou pelas campanhas que você escolher.</td>
</tr>
</table>

## FAQ

<details>
<summary>Preciso de um template aprovado?</summary>
Sim, se a campanha for de marketing ou de serviço: essa mensagem só sai com um template aprovado. Texto livre, sem template, só pode ser enviado dentro de uma janela de 24 horas aberta.
</details>

<details>
<summary>Quantos destinatários posso adicionar a um segmento?</summary>
O limite, por enquanto, é 500. Escreva para <a href="mailto:hello@1msg.io">hello@1msg.io</a> que aumentamos sob pedido.
</details>

<details>
<summary>Quantas mensagens posso enviar por dia?</summary>
Depende do limite que a Meta define para o número. O limite conta quantos destinatários únicos você pode ser o primeiro a contatar em uma janela móvel de 24 horas: 250, 1.000, 10.000, 100.000 ou ilimitado. Um número novo costuma começar em 250 ou 1.000. Respostas em um diálogo aberto não entram no limite.
</details>

<details>
<summary>Como aumento o limite?</summary>
A Meta aumenta sozinha quando o número está enviando de forma ativa e a qualidade é boa, ou seja, os destinatários não bloqueiam as mensagens nem reclamam. Em geral, isso significa usar cerca de metade do limite atual em 7 dias. O limite atual e a avaliação de qualidade aparecem no Meta Business Manager.
</details>

<details>
<summary>O que acontece se a campanha for maior que o limite?</summary>
As mensagens acima do limite não saem, e a Meta devolve um erro. Para evitar isso, defina um limite diário no passo Schedule: a campanha se divide em dias. Por exemplo, com limite de 1.000 e um segmento de 3.500 destinatários, o envio leva 4 dias.
</details>

<details>
<summary>Por que alguns destinatários não receberam a mensagem?</summary>
Na maior parte das vezes é um de três motivos. A Meta limita quantas mensagens de marketing uma pessoa recebe em um período se ela não as abre (erro 131049). O destinatário cancelou a inscrição ou está no Stoplist. Ou o número não está registrado no WhatsApp. O motivo está na aba Errors.
</details>

<details>
<summary>A campanha afeta a qualidade do número?</summary>
Sim. Se muitos destinatários bloquearem as mensagens ou reclamarem, a avaliação de qualidade cai, e a Meta pode baixar o limite ou pausar o template. Escreva para quem deu consentimento e não envie a mesma coisa com muita frequência.
</details>

<details>
<summary>Quando o custo aparece?</summary>
A previsão aparece no passo Review, e o valor real aparece na análise depois do envio.
</details>

<details>
<summary>Preciso do consentimento do destinatário?</summary>
Sim. A Meta exige, principalmente para mensagens de marketing. A plataforma não guarda nem verifica o consentimento.
</details>

<details>
<summary>Dá para ver quem não recebeu a mensagem?</summary>
Sim. Abra a campanha e vá à aba Errors: lá está a lista de destinatários para quem a mensagem não foi entregue, com o código e a descrição do erro da Meta. Quem foi pulado (quem cancelou a inscrição e quem está no Stoplist) está na aba Skipped. Se precisar enviar de novo, crie uma nova campanha só para quem não recebeu.
</details>

<details>
<summary>Dá para exportar quem respondeu à campanha e o que disse?</summary>
A aba Replies mostra cada destinatário que respondeu, a resposta (em texto ou um toque no botão) e o horário. Dá para exportar para um arquivo. Pela API, esses dados saem em <a href="/docs/reference/campaigns/reply-feed">Replies</a> e <a href="/docs/reference/campaigns/recipient-analytics">Recipients</a>.
</details>
