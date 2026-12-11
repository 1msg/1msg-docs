---
title: Criar um segmento
description: "Como montar o público da campanha: lista fixa, CSV, seleção do Inbox ou segmento dinâmico."
---

Um segmento é quem recebe a campanha. A lista pode ser escrita uma vez ou montada pelas regras do Inbox no momento do envio.

## Lista fixa

Você adiciona as pessoas. Enquanto a lista não mudar, a campanha vai exatamente para elas.

**À mão.** Em [New segment](https://platform.1msg.io/messaging/campaigns/segments/new) escolha **Fixed list** e a aba **Manually**. Para cada pessoa, informe um nome e um telefone ou um BSUID. O número e o BSUID são o endereço do destinatário; um dos dois basta.

**Atributos.** São campos pessoais que entram no template: um pedido, um status, um endereço. O campo de pedido da Ana é 1234, e a mensagem sai assim: "Ana, seu pedido #1234 está a caminho." Se não houver valor, a pessoa não recebe uma mensagem com um espaço vazio.

![Adicionar pessoas à mão, e atributos](./assets/segment-manual.png)

**Envio de CSV.** Na aba **Via CSV**, envie um arquivo. As colunas são nome, telefone ou BSUID, e atributos se você precisar. Um modelo é baixado com **Download template**. O arquivo substitui a lista atual e não passa de 500 pessoas.

![Envio de CSV](./assets/segment-csv.png)

**Uma seleção do Inbox.** Na aba **By rules**, defina uma condição, por exemplo todos os diálogos abertos do canal. A prévia mostra quem o sistema encontrou e não altera a lista sozinha. Essas pessoas entram no segmento depois de **Save and update list** e são somadas a quem já estava lá. Depois disso a lista é uma lista fixa comum: ela não se remonta sozinha.

![Condição da seleção do Inbox](./assets/segment-by-rules.png)

![Prévia de quem a seleção vai adicionar](./assets/segment-preview.png)

## Lista dinâmica

Escolha **Dynamic**. Acima das condições está escrito: este tipo de segmento usa só diálogos do Inbox.

**Condições.** **All conditions (AND)** mantém quem atende a todas as regras ao mesmo tempo. **Any condition (OR)** mantém quem atende a qualquer uma delas. Por exemplo, o canal é igual ao seu canal e o status do diálogo é **Open**. Uma condição pode ser adicionada e removida.

![Condições da lista dinâmica](./assets/segment-dynamic.png)

A lista não fica guardada de antemão. Quando a campanha é enviada, ela é tirada do Inbox de novo e fixada. O segmento funciona só para quem usa o Inbox.

Antes de salvar, abra a prévia e veja quem estaria na lista agora. Na hora do envio o conjunto pode ser outro: ele é tirado de novo.

## Quem já está no segmento

Abra o segmento: a lista que está nele agora aparece ali. Dá para editar uma pessoa à parte, mudar os atributos dela ou tirá-la do segmento. **Download CSV** baixa esta lista.

![A lista atual do segmento](./assets/segment-members.png)

## O que vem depois

O segmento está pronto. Dá para seguir para a criação da campanha. Como fazer isso está em [Criar uma campanha](./create.pt.md).

[Platform → Campaigns](https://platform.1msg.io/messaging/campaigns). Abra a [lista de campanhas](https://platform.1msg.io/messaging/campaigns) agora.
