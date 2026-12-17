# HelloSafe Travel Insurance for Claude

This plugin pairs the HelloSafe Travel Insurance connector with two skills.

- **travel-insurance-quote**: which details a travel insurance quote needs (country of residence, destination, travellers' ages, travel dates), what has a default, what trip cancellation cover needs, and the trips the comparison cannot quote.
- **bank-card-travel-cover**: how to check what the travel insurance of a bank card covers, from the terms of that exact card, and how to find the insurance that fills its gaps.

## What it does

Ask Claude what travel insurance costs for a trip, or whether your bank card is enough to travel. Claude calls the HelloSafe connector, which returns priced offers from the insurers whose policies HelloSafe distributes, side by side, with the offer HelloSafe recommends for the trip.

## What it does not do

Nothing is bought in the conversation. A policy is bought by the user on hellosafe.com, after reading the offer. The connector cannot change or cancel a policy, nor handle a claim.

## Data sent

The plugin runs no code on your device and has no hooks or scripts. Its only network destination is the HelloSafe server below. A quote sends the trip details given in the conversation: country of residence (and state for a US resident), destinations, travel dates, travellers' ages, trip purpose, and the trip cost and booking date when cancellation cover is asked. A card check sends the card name, its bank and the destination. When the user asks for a policy that includes a given cover (for example pregnancy or pre-existing conditions), that filter is sent to select the offers; health-related filters are not stored. No name, email, phone number or payment detail is sent, and nothing is sent to any other service. HelloSafe keeps each quote so that the link shown in the comparison opens it on hellosafe.com.

## About HelloSafe

HelloSafe is an insurance broker registered in France with ORIAS, the national register of insurance intermediaries, under no. 21 008 038 (category COA, verifiable at https://www.orias.fr), supervised by the ACPR (Autorité de contrôle prudentiel et de résolution), and authorised to distribute insurance across the European Economic Area under the freedom to provide services. It is paid a commission by the insurers whose policies it distributes. Privacy policy: https://hellosafe.com/privacy-policy

## Connector

The plugin uses the remote MCP server `https://hellosafe.com/api/mcp-travel`, the same server as the HelloSafe Travel Insurance connector of the Claude directory. No account and no sign-in are needed.
