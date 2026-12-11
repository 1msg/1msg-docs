---
title: Message lifetime (TTL)
description: How long WhatsApp keeps trying to deliver a template after it is sent, and which values you can set for utility, marketing, and authentication templates.
---

Message lifetime is how long WhatsApp keeps trying to deliver a message when the recipient's phone is unavailable. The clock starts after the send. When it runs out, WhatsApp stops trying, and the person never sees that message.

In a campaign this is the **Delivery window (seconds)** field on the **Message** step. You enter seconds. Leave the field empty and WhatsApp uses its usual lifetime for that template category.

| Template | Empty field | Your own value | Example |
|---|---|---|---|
| Utility | 30 days | 30 seconds to 12 hours (`30`–`43200`) | `7200` — 2 hours |
| Marketing | 30 days | 12 hours to 30 days (`43200`–`2592000`) | `86400` — one day |
| Authentication | 10 minutes | 30 seconds to 15 minutes (`30`–`900`) | `300` — 5 minutes |

For a utility or authentication template, `-1` means the same 30 days as an empty field. A marketing template does not accept `-1`.

Schedule on the Schedule step is when the campaign starts. Delivery window is how long the message stays relevant after that start.

## Examples

**A reminder, utility template.** A clinic writes about a visit that is two hours away. Later, the message is no longer useful. In the campaign "Visit reminder" they pick a utility template, for example `visit_reminder`, and set Delivery window to `7200`. That is 2 hours. If the reminder can still arrive tomorrow, leave the field empty: WhatsApp keeps trying for up to 30 days.

**A discount for today only, marketing template.** A shop sends an offer that is over tomorrow. In the campaign "Discount today only" they pick a marketing template, for example `sale_today`, on a number with WhatsApp marketing messages, and set `86400`. That is 24 hours. A week is `604800`. One hour does not fit: a marketing template's own lifetime starts at 12 hours.

## What goes wrong

A campaign with a number outside the range does not start. WhatsApp does not round the number up or down to a permitted value.

- A utility template was given one day, `86400`. Its maximum is 12 hours, `43200`. One day belongs on a marketing template.
- A marketing template was given one hour, `3600`. Its own lifetime is never shorter than 12 hours, `43200`. A short lifetime, such as one or two hours, belongs on a utility template.
- The field contains zero, a fraction, or a minus. It needs a whole number of seconds. The only permitted minus is `-1`, on a utility or authentication template, and that means 30 days.
- An authentication code was given a lifetime longer than the code itself. The person receives a code they can no longer enter. Keep the lifetime no longer than the code, at most 15 minutes, `900`.

## How to fill it in

1. Open [Campaigns](https://platform.1msg.io/messaging/campaigns) and click **New campaign**.
2. On the **Message** step, choose the channel and the template. The category is on the template: utility, marketing, or authentication.
3. In **Delivery window (seconds)**, enter seconds or leave the field empty.
4. Continue as usual: audience, schedule, review, and launch.

## For developers

In [sendTemplate](/docs/reference/whatsapp/send-template), the `messageSendTtlSeconds` parameter is sent to WhatsApp as `message_send_ttl_seconds`. Omit the parameter to keep the category default.

```json
{
  "template": "visit_reminder",
  "language": { "policy": "deterministic", "code": "en" },
  "phone": "12025550123",
  "messageSendTtlSeconds": 7200
}
```

The bounds are the same as in the campaign field.

| Category | `messageSendTtlSeconds` | Where it is sent |
|---|---|---|
| `UTILITY` | `30`–`43200`, or `-1` (30 days) | `messages` |
| `AUTHENTICATION` | `30`–`900`, or `-1` (30 days) | `messages` |
| `MARKETING` | `43200`–`2592000` | Marketing Messages API only, MM Lite |

`MARKETING` does not accept `-1`. If the category is empty or `UNKNOWN`, a filled-in TTL is rejected. A number outside the range is not trimmed: that send does not start.

If a marketing send misses MM Lite and goes out through the `messages` fallback, its custom TTL is removed. `UTILITY` and `AUTHENTICATION` keep their TTL on that fallback.
