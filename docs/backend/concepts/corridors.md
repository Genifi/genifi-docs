---
description: Where you can send, how routes are chosen, and why the recipient always gets fiat.
---

# Corridors

A **corridor** is a route from a send currency to a destination country and its
local currency.

```json
{ "corridor": { "to": "VND", "destinationCountry": "VN" } }
```

The send currency is not part of the `corridor` object: it comes from
`sendAmount.currency`. JET assembles the full corridor (`from` → `to` →
`destinationCountry`) from the two.

## Destination country is required, and it is not decorative

`destinationCountry` is a two-letter ISO country code and it is mandatory. The
same currency can be payable in more than one place under different rules, and
the payout partner, the compliance treatment, and the legality of the route all
depend on the country, not just the currency.

## What is available

Ask your environment rather than hard-coding a list:

```bash
curl "$JET_API/capabilities"
```

```json
"corridors": [
  { "from": "USDC", "to": "VND", "destinationCountry": "VN", "ownedRail": false, "instant": false },
  { "from": "USDC", "to": "NGN", "destinationCountry": "NG", "ownedRail": false, "instant": false },
  { "from": "USDC", "to": "IDR", "destinationCountry": "ID", "ownedRail": false, "instant": false },
  { "from": "USDC", "to": "INR", "destinationCountry": "IN", "ownedRail": false, "instant": false }
]
```

| Field | Meaning for you |
|---|---|
| `ownedRail` | JET operates this corridor end to end, rather than handing the crossing to a partner. Usually the better price. |
| `instant` | Always `false` today. Instant payout would need money pre-positioned in the destination country, and JET holds none. |

An unsupported corridor fails cleanly, before any money moves.

## Your corridors

`/capabilities` is what the environment serves. Your account uses the corridors JET
has enabled for it, each at the price agreed with you for that corridor:

```bash
curl "$JET_API/corridors" -H "Authorization: Bearer $JET_API_KEY"
```

A quote, payment or batch on a corridor that is not enabled for you is refused
before anything is priced or moved:

```json
{
  "error": "corridor_not_enabled",
  "message": "USDC to NGN (NG) is not enabled for your account. Contact your account manager to request it.",
  "corridor": "USDC->NGN@NG"
}
```

A price change on a corridor applies to new quotes and payments. A payment already
under way keeps the price it started with.

## Bangladesh (BDT)

A BDT payment credits a Bangladeshi bank account through BEFTN, Bangladesh Bank's
electronic funds transfer network. BEFTN addresses an account by its **branch**, so
the beneficiary carries more than most corridors, and JET checks it against
Bangladesh's own banking standards before anything moves.

```json
"beneficiary": {
  "name": "Rahim Uddin",
  "account": "1051100012345",
  "bankName": "Dutch-Bangla Bank PLC",
  "bankCode": "090261183",
  "bic": "DBBLBDDH",
  "branchName": "Dhanmondi",
  "country": "BD",
  "addressLine": "House 12, Road 5, Dhanmondi",
  "city": "Dhaka",
  "state": "Dhaka",
  "postalCode": "1205",
  "phone": { "callingCode": "880", "number": "1712345678" }
}
```

| Field | Rule |
|---|---|
| `name` | The account holder's name as the bank holds it. Letters, no digits |
| `account` | The account number: 13 to 17 digits, no spaces or dashes |
| `bankCode` | The branch's 9-digit Bangladesh Bank **routing number**: bank code (3) + district code (2) + branch code (3) + check digit (1). It is printed on the cheque leaf. The bank code must be a scheduled bank, the district a Bangladesh district, and the check digit must verify |
| `bic` | The bank's SWIFT BIC: 8 or 11 characters, country `BD`, and the **same bank** as the routing number |
| `bankName` | The **same bank** as the routing number. Its official name or a common short form (`Dutch-Bangla Bank PLC`, `DBBL`) |
| `branchName` | The branch, as the bank writes it |
| `phone` | A Bangladeshi mobile: `callingCode` `880`, `number` the 10 digits after it (`1712345678`, not `01712345678`) |
| `addressLine`, `city` | The recipient's address |
| `state` | One of the eight divisions: Barishal, Chattogram, Dhaka, Khulna, Mymensingh, Rajshahi, Rangpur, Sylhet |
| `postalCode` | A 4-digit post code |

A missing field is a `400 beneficiary_incomplete`. A field that breaks a rule
above is a `400 beneficiary_invalid`, which lists every problem at once:

```json
{
  "error": "beneficiary_invalid",
  "message": "…",
  "corridor": "USDC->BDT@BD",
  "errors": [
    { "field": "bankCode", "message": "routing number 090261184 fails its check digit (the 9th digit). Check it against the cheque leaf for a typo" },
    { "field": "bic", "message": "BRAKBDDH is not the SWIFT BIC of Dutch-Bangla Bank PLC (DBBLBDDH), the bank routing number 090261183 belongs to" }
  ]
}
```

BDT goes to bank accounts only. Mobile wallets (bKash, Nagad) are not available.

## How a route is chosen

You do not pick a route. For each payment, JET prices every rail that can serve
the corridor and can be funded from your balance. Where a corridor has a
preferred rail and that rail can serve your payment, it is used first; otherwise
the best price wins. The others stand behind it as fallbacks.

A [batch payout](../api/batches.md) is the exception: you name its rail, because
the whole batch is funded at one provider.

The [quote](../api/quotes.md) tells you which one won:

```json
{ "provider": "tazapay", "routeKind": "orchestrator", "estimatedSeconds": 300 }
```

`routeKind` is `owned` or `orchestrator`. Treat `provider` as an opaque label for
support and reconciliation, not as something to branch on: the set of routes
changes as corridors mature.

## The recipient always receives local fiat

This is a hard constraint, not a product preference.

In several destination markets, Vietnam most sharply, holding a stablecoin is
legal but *using one as a means of payment* is not. So the stablecoin leg of every
payment stays offshore, and the last mile into the destination is always local
fiat, disbursed by a licensed local partner.

There is no mode, flag, or endpoint that delivers a stablecoin to a recipient in
a destination country. If your product needs that, JET is not the right rail
for it.

## Adding a corridor

Corridors are opened by JET, not self-served: each one needs a licensed local
payout partner and a compliance review of the route. Talk to your account contact
about a destination you need. A new destination appears in `/capabilities` when it
is live, and in `GET /corridors` once it is enabled for your account.
