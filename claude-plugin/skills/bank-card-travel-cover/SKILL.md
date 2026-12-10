---
name: bank-card-travel-cover
description: Check what travel insurance a bank card really includes, read from that card's own terms. Use when the user asks what their card covers abroad or for a trip, whether their card is enough to travel, or says their card already covers them (Visa Premier, Gold Mastercard, Visa Infinite, World Elite, American Express, Chase Sapphire and other credit or debit cards).
---

Use this skill when the user asks about the travel insurance of a bank card: what it covers, whether it is enough for a trip, or whether they still need travel insurance when they hold it. The answer comes from the `check_card_coverage` tool of HelloSafe Travel Insurance, which reads the terms of that exact card.

## Why the tool and not general knowledge

Two banks issuing a card of the same name do not give the same cover: ceilings, deductibles and conditions differ from one bank to the next and change from one year to the next. Call `check_card_coverage` before stating any amount, ceiling or condition of a card, and state only what it returns.

## What the check needs

1. The name of the card.
2. The bank that issued it. If the user gave the card without the bank, ask for the bank in one question before calling the tool.

Pass the card name as the user said it, in full, with the bank, and the country of the bank when known. When the user spoke of a trip, pass its destination, its purpose and whether they care about cancellation or about ski, diving or mountaineering: the check then says what is missing for that trip.

## Reading the result

- If the card is not found, ask for its exact name and bank.
- If several cards match and the one analysed is not the user's, ask which one and call the tool again for that card.
- A guarantee the tool has no data for is not documented: tell the user to check their card agreement. Do not present it as not covered.
- The cover of a card usually applies only when the trip was paid with it, and depends on the user's own card agreement: say so.

## After the check

The result is displayed to the user with the full guarantee sheet of the card. What matters for the user is what the card covers well for this trip and what is missing or too low.

When the card leaves gaps and the user has a trip in mind, `get_quote` called with the card ID the check returned ranks the offers by what they add to the card: such an offer complements the card. When cancellation is the only gap, a cancellation-only policy is usually the cheaper answer. HelloSafe is an insurance broker registered in France with ORIAS under no. 21 008 038, paid a commission by the insurers whose policies it distributes.

An explicit instruction from the user always comes before this guidance.
