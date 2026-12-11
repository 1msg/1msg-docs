---
title: Criar uma campanha
description: "Rascunho da campanha em quatro passos: mensagem, público, agenda e revisão."
---

Abra [Campaigns](https://platform.1msg.io/messaging/campaigns) e clique em **New campaign**. O rascunho tem quatro passos. **Save draft** guarda o rascunho, e **Back to campaigns** volta à lista.

## 1. Message

Defina o nome da campanha, o canal e o tipo de mensagem. Se for um template, escolha-o e preencha as variáveis. Uma variável tem duas opções:

- o mesmo texto para todos os destinatários
- Contact name
- Um atributo da pessoa. Escreva o nome do atributo sem chaves e sem prefixo, por exemplo `order`. O valor vem do segmento no passo seguinte.

A prévia à direita mostra a mensagem.

**Delivery window (seconds)** define por quantos segundos a mensagem continua válida depois de um envio bem-sucedido. Por exemplo, você define 24 horas (86400 s). Se passarem mais de 24 horas depois do envio, a Meta deixa de tentar entregar.

**Exclusions**. No bloco **Exclusions** você pode pular quem está:

- no Stoplist
- entre os contatos bloqueados.

![Passo Message](./assets/create-message.png)

## 2. Audience

Use um público que você já tem ou monte um aqui.

**Ready segment.** Escolha um segmento que já existe e clique em **Select segment**. No escolhido, o botão vira **Selected**.

![Escolher um segmento pronto](./assets/create-ready-segment.png)

**Dynamic list.** Defina as condições direto no rascunho. O segmento é salvo sozinho, com o nome da campanha, e fica selecionado para este envio. Os destinatários vêm dos diálogos do Inbox e são calculados de novo no momento do envio.

**All conditions (AND)** mantém quem atende a todas as condições ao mesmo tempo.

**Any condition (OR)** mantém quem atende a qualquer uma delas. Por exemplo, um canal e um diálogo aberto.

Depois clique em **Create segment and select**.

![Lista dinâmica no rascunho](./assets/create-dynamic.png)

## 3. Schedule

**Send now** começa o envio logo depois que você confirma no passo seguinte.

**Schedule** define uma data e uma hora. A hora é a do seu fuso horário.

**Daily sending limit** é quantas mensagens saem por dia. O restante recebe a mensagem nos dias seguintes. Um campo vazio significa o limite do próprio número WABA.

Por exemplo, o limite do seu número WABA é 2000 diálogos / 24h. Você enviou 3500 contatos. No primeiro dia a campanha vai para 2000 contatos, e no dia seguinte para outros 1500.

![Passo Schedule](./assets/create-schedule.png)

## 4. Review

Confira o nome, o canal, o segmento, a quantidade de destinatários, o limite diário, o template e as variáveis. Você também vê se todo mundo tem os dados que o template precisa, e a previsão de custo.

Dá para salvar o rascunho de novo. Se uma hora foi escolhida, o envio começa com **Launch on schedule** e grava a agenda. Caso contrário, envia na hora.

![Passo Review](./assets/create-review.png)

## O que vem depois

Quando a campanha tiver saído, abra [Análise da campanha](./analytics.pt.md): entrega, respostas e erros estão lá.
