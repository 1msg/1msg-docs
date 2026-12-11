---
title: Análise da campanha
description: Entrega, leituras, respostas, erros e o custo real de uma campanha enviada.
---

![Estatísticas na lista de campanhas](./assets/analytics-list.png)

Abra uma campanha enviada em [Campaigns](https://platform.1msg.io/messaging/campaigns).

Nos detalhes da campanha, logo abaixo do título, aparecem o selo de status, a hora do envio, o canal, o template, o idioma e o segmento.

## Overview

Os cartões **Delivery** montam o funil. Cada um mostra uma quantidade e a fatia de todos os destinatários.

- **Recipients** — quantos destinatários há neste envio
- **Sent** — quantas mensagens foram enviadas
- **Delivered** — quantas das enviadas foram entregues
- **Read** — quantas das entregues foram lidas
- **Replied** — quantos destinatários responderam
- **Failed** — quantas não puderam ser enviadas
- **Skipped** — quantos destinatários foram pulados e não receberam mensagem
- **Unsubscribed** — quantos cancelaram a inscrição

As barras ao lado dos números mostram a mesma coisa de relance. Por exemplo, a mensagem foi para três pessoas e chegou às três, e uma pessoa leu.

**Actual cost** já não é a previsão do passo de revisão. É o valor que foi cobrado. Abaixo está o detalhe: país, categoria do template, quantas de quantas foram entregues e o valor da linha. Na tela fica assim: país RU, categoria UTILITY, entregues 3 de 3.

![Resumo da entrega e custo real](./assets/analytics-overview.png)

## Recipients

A aba **Recipients** é uma lista de pessoas, não um total só. Cada linha tem nome, telefone, status, a hora em **Sent**, a hora do descadastro em **Unsubscribed at** e o texto em **Error** quando há um. Um status pode ser **Delivered** ou **Read**: a mensagem chegou e, para alguém, também foi aberta. O filtro à direita começa em **All**.

![Lista de destinatários](./assets/analytics-recipients.png)

## Replies

A aba **Replies** mostra quem respondeu e com o quê. A coluna **Type** é **text** quando a pessoa escreveu uma mensagem, e **button** quando tocou em um botão. Ao lado estão o texto da resposta e a hora em **Received**. Por exemplo, um destinatário escreveu “Sim, obrigado”, e a Ana tocou em “Sim”. No topo você vê quantas respostas há e de quantas pessoas.

![Respostas por texto e por botão](./assets/analytics-replies.png)

## Errors

A aba **Errors** reúne os motivos pelos quais uma mensagem não saiu. O texto vem da Meta, junto com um código, e abaixo estão as pessoas a quem aquele motivo se aplicou. Os filtros **All**, **Failed** e **Skipped** separam erros de envio de quem foi pulado.

Por exemplo, a Meta pode escrever que a mensagem não foi entregue para manter um engajamento saudável, código 131049. O texto está na tela, então não é preciso procurar à parte.

![Erro de envio](./assets/analytics-errors.png)

## Unsubscribed e Skipped

As abas **Unsubscribed** e **Skipped** reúnem quem cancelou a inscrição e quem a campanha pulou. Os mesmos números já aparecem como cartões em **Overview**.
