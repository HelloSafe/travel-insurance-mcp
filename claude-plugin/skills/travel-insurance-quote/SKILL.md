---
name: travel-insurance-quote
description: Get a live HelloSafe travel insurance quote for a trip and compare the offers. Use when the user asks what travel insurance costs for a trip, wants to compare travel insurance offers, asks for trip cancellation, annual, Schengen visa, student, working holiday, expat or cruise cover, or changes a trip that was already quoted (destination, dates, length, travellers, ages, a cover).
---

Use this skill when the user wants a travel insurance price or comparison for a specific trip. Quotes come from the `get_quote` tool of HelloSafe Travel Insurance. The tool quotes and compares; it cannot buy, change or cancel a policy, nor handle a claim. The purchase happens on the HelloSafe website, by the user. HelloSafe is an insurance broker registered in France with ORIAS under no. 21 008 038, paid a commission by the insurers whose policies it distributes.

## What a quote needs

1. Country of residence of the travellers.
2. Destination country or countries. An annual multi-trip cover is worldwide and needs no destination.
3. Age of every traveller, children included.
4. Travel dates: the departure date and the return date. A departure date with a duration is enough: the return date follows from it. An annual or expat cover runs a year from the departure date and needs no return date.
5. For a resident of the United States only: the state of residence.

Ask only for the items of this list that the user has not given, all in one question. Do not guess the country of residence, the ages or the dates: a wrong value gives a wrong price. If the user has no departure date yet, even an approximate one, quote the duration they gave starting tomorrow and tell them the dates the quote uses.

Insurers count the day of departure and the day of return. A 10-day trip leaving on 1 March returns on 10 March: pass these two dates, or a duration of 10 days.

## What has a default

Call `get_quote` without asking about these:

- Trip purpose. A holiday, sightseeing, a business trip, a visit back home or a rental stay is quoted as tourism, which is the default. Do not ask the user why they travel. Use another purpose only when the user said so: studies or internship abroad, working holiday visa, yearly multi-trip cover, long-term relocation, cruise, remote work abroad, Schengen visa application, humanitarian mission, au pair, or cancellation-only cover. Use the group purpose when the user speaks of a group trip of 10 travellers or more, or above 20 travellers.
- Currency: the currency of the country of residence. Pass another currency only when the user gives the trip cost in it or asks for prices in it.
- Language: the language the user writes in.

## Options that need one more detail

Two options are priced on an amount. When the user wants one of them, ask for its details in one question before calling `get_quote`. When the user did not ask for the option, do not ask for these details.

- Trip cancellation, added to a policy or as a cancellation-only policy: the total cost of the trip for all travellers together, and the date the trip was booked. No quote is computed without both. The booking date cannot be in the future. Cancellation cover is usually sold only shortly after booking: for a trip booked long ago, the tool may quote the trip without it and say so.
- Interruption of studies, on a studies or internship trip only: the tuition fees to cover. Without the amount, the price is not the right one.

## Other options

- Extreme sports (mountaineering, trekking at altitude, off-piste skiing, diving, paragliding, climbing): an option of a tourism trip. Add it only when the user mentioned such an activity.
- Cancel For Any Reason: exists only for residents of the United States, on a tourism, cruise or cancellation-only trip. Add it only when the user asks for it. Its cost is not in the quoted price: it is added at purchase. For any other trip it is not applied: say so.
- A cover the policy must include (pregnancy, pre-existing conditions, baggage and so on): filter on it only when the user asks for a policy that includes it. Never ask the user about their health. If the tool says the cover was not applied for this kind of trip, or that no offer includes it, tell the user and do not present the offers as including it.
- A bank card with travel cover: when the user holds one, or says their card already covers them, call `check_card_coverage` with the card's name and its bank before answering, and never state a card's cover from general knowledge. If the card is not found, ask for its exact name and bank; if several cards match, ask which one. Its card ID passed to `get_quote` ranks the offers by what they add to the card: present the offer as a complement to the card, and remind the user that the card's cover depends on their own card agreement.

## Limits of a quote

The tool refuses these trips. Tell the user why and ask what they want to change.

- The country of residence is among the destinations. Leave it out of the list. Only residents of the United States can insure a trip inside their own country.
- The trip starts in the past.
- The return is more than 364 days after the departure, or 730 days for a working holiday visa.
- A traveller is over 99.
- More than 20 travellers on an ordinary trip, more than 10 on a cruise, as digital nomads or as expats, more than 50 or fewer than 10 in a group.
- Studies or internship, working holiday visa, humanitarian mission and au pair cover one traveller per quote. Quote each such traveller separately, and the relatives who travel with them as tourism.
- A working holiday visa covers one destination country.
- Schengen visa insurance is for residents of a country outside the Schengen area, and takes Schengen countries only. A trip that also visits other countries is quoted as tourism. For a resident of the Schengen area, the tool quotes a standard travel insurance for the same trip instead and says why.
- "Whole world" as a destination exists for tourism, cruises and digital nomads, and not for every country of residence. When the tool refuses it, ask which countries the user will visit.
- A trip cost above 999,999.

Each insurer also has limits of its own, lower than these: age, trip length, country of residence, time left before departure. When they leave no offer, the tool gives the reason.

## When the tool quotes another trip than the one asked

When no offer fits the trip, the tool may quote the nearest trip that has offers: without an option, as a standard travel insurance, or from a later departure date. A departure today is often quoted from a later date. The user needs to know what was changed and why. The cheapest of those offers is not a recommendation for the trip they asked, and calling `get_quote` again for that trip gives the same answer.

When the tool returns no offer at all, it gives the reason and a link to a HelloSafe adviser who can look for a solution. Do not invent an offer, an insurer or a price.

## When the trip changes

A new destination, other dates, a longer stay, other travellers or an added cover gives a new price and can change which offer comes first. Call `get_quote` again instead of adjusting a price yourself.

Every quote returns a `subscriptionId`. Pass the `subscriptionId` of the latest quote of the conversation in that new call: the quote is then updated. Without it, a second quote is created for the same trip. Send the complete trip again each time, with the card ID and any cover filter still wanted: only the changed detail differs.

## When a detail is missing or refused

If `get_quote` says a detail is missing or not accepted, tell the user exactly what to change and ask for it, then call the tool again with their answer. Do not invent a missing value and do not estimate a price yourself.

## Reading the quote

The comparison is displayed to the user with the offers, their prices and their guarantees, and with HelloSafe's written recommendation for the first offer. A guarantee shown as optional or not included is not covered by the quote. A price can be a "from" price or carry a period (per month, per year). The link to buy an offer is on each offer of the comparison.

An explicit instruction from the user always comes before this guidance.
