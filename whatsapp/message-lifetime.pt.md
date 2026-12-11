---
title: Tempo de vida da mensagem (TTL)
description: Por quanto tempo o WhatsApp tenta entregar um template depois do envio e quais valores cabem em templates de utilidade, marketing e autenticação.
---

O tempo de vida da mensagem é por quanto tempo o WhatsApp continua tentando entregar a mensagem quando o telefone do destinatário está indisponível. A contagem começa depois do envio. Quando o prazo acaba, o WhatsApp para de tentar, e a pessoa não vê essa mensagem.

Na campanha, isso é o campo **Delivery window (seconds)** na etapa **Message**. O valor é em segundos. Se o campo ficar vazio, o WhatsApp usa o prazo habitual da categoria do template.

| Template | Campo vazio | Valor próprio | Exemplo |
|---|---|---|---|
| Utilidade | 30 dias | de 30 segundos a 12 horas (`30`–`43200`) | `7200` — 2 horas |
| Marketing | 30 dias | de 12 horas a 30 dias (`43200`–`2592000`) | `86400` — um dia |
| Autenticação | 10 minutos | de 30 segundos a 15 minutos (`30`–`900`) | `300` — 5 minutos |

Em um template de utilidade ou de autenticação, `-1` significa os mesmos 30 dias de um campo vazio. Um template de marketing não aceita `-1`.

O Schedule na etapa Schedule é o momento em que a campanha começa. Delivery window é por quanto tempo a mensagem continua válida depois desse início.

## Exemplos

**Lembrete, template de utilidade.** Uma clínica escreve sobre uma consulta daqui a duas horas. Mais tarde, a mensagem já não serve. Na campanha «Lembrete de consulta» escolhem um template de utilidade, por exemplo `visit_reminder`, e colocam `7200` em Delivery window. São 2 horas. Se o lembrete ainda puder chegar amanhã, deixe o campo vazio: o WhatsApp tenta por até 30 dias.

**Desconto só hoje, template de marketing.** Uma loja envia uma oferta que acaba amanhã. Na campanha «Desconto só hoje» escolhem um template de marketing, por exemplo `sale_today`, em um número com mensagens de marketing do WhatsApp, e colocam `86400`. São 24 horas. Uma semana é `604800`. Uma hora não cabe: o prazo próprio de um template de marketing começa em 12 horas.

## O que dá errado

Uma campanha com um número fora do intervalo não começa. O WhatsApp não arredonda o número para um valor permitido.

- Um template de utilidade recebeu um dia, `86400`. O máximo dele é 12 horas, `43200`. Um dia só cabe em um template de marketing.
- Um template de marketing recebeu uma hora, `3600`. O prazo próprio dele nunca é menor que 12 horas, `43200`. Um prazo curto, como uma ou duas horas, cabe em um template de utilidade.
- O campo tem zero, uma fração ou um sinal de menos. É preciso um número inteiro de segundos. O único menos permitido é `-1`, em template de utilidade ou de autenticação, e isso significa 30 dias.
- Um código de autenticação recebeu um prazo maior do que a vida do próprio código. A pessoa recebe um código que já não pode usar. Deixe o prazo no máximo igual à vida do código, no máximo 15 minutos, `900`.

## Como preencher

1. Abra [Campaigns](https://platform.1msg.io/messaging/campaigns) e clique em **New campaign**.
2. Na etapa **Message**, escolha o canal e o template. A categoria está no template: utilidade, marketing ou autenticação.
3. Em **Delivery window (seconds)**, escreva os segundos ou deixe o campo vazio.
4. Siga como de costume: público, agenda, revisão e envio.

## Para desenvolvedores

No método [sendTemplate](/br/docs/reference/whatsapp/send-template), o parâmetro `messageSendTtlSeconds` segue para o WhatsApp como `message_send_ttl_seconds`. Sem o parâmetro, fica o prazo padrão da categoria.

```json
{
  "template": "visit_reminder",
  "language": { "policy": "deterministic", "code": "pt_BR" },
  "phone": "5511999999999",
  "messageSendTtlSeconds": 7200
}
```

Os limites são os mesmos do campo da campanha.

| Categoria | `messageSendTtlSeconds` | Para onde vai |
|---|---|---|
| `UTILITY` | `30`–`43200`, ou `-1` (30 dias) | `messages` |
| `AUTHENTICATION` | `30`–`900`, ou `-1` (30 dias) | `messages` |
| `MARKETING` | `43200`–`2592000` | só Marketing Messages API, MM Lite |

`MARKETING` não aceita `-1`. Se a categoria estiver vazia ou `UNKNOWN`, um TTL preenchido é recusado. Um número fora do intervalo não é cortado: esse envio não começa.

Se um envio de marketing não passar pelo MM Lite e sair pelo caminho reserva `messages`, o TTL próprio é removido. `UTILITY` e `AUTHENTICATION` mantêm o TTL nesse caminho.
