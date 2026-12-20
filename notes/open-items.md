# Open Items

*Elepod app — design questions raised but not yet decided. Remove an item once it is settled; the dated concept notes record the decisions.*

## Space placement

Raised 2026-11-25 when the space-placement rule was written into README.md's [Placing Pods in Spaces](https://github.com/MeeFoundation/elepod-ontologies/blob/main/README.md#placing-pods-in-spaces): a pod sits in the space of the party whose life its category tag describes.

### 1. A proactive mode for the Assistant

Placement coaching (assistant.md's [Coaching and Auto-Filing](../assistant.md#coaching-and-auto-filing)) now reads the user's spaces, which the Assistant instructions list on every turn, and any of the user's pods. Undecided: whether a proactive mode, in which the Assistant reacts to the user's pod actions and not only to their messages, needs an ACR of its own.

## Assistant

Raised 2026-11-28 in a design review of [assistant.md](../assistant.md).

### 1. A fact that bears on another pod's content

Raised 2026-12-10 in the ginger-sneezing-a-lot session. Alice said her vet had found Ginger allergic to chicken, and the Assistant recorded it in his medical history. But the Care & Feeding pod in Ginger's space, which Paula shares and feeds him from, names Purina Pro Plan and wet food, which may well contain chicken. The Assistant read that pod earlier in the session and said nothing. Every fact still has one home; the question is whether the Assistant should point out other content the fact may make wrong. To decide: whether it should flag such a conflict, and if so whether only in pods it has already read or after searching for them; whether to flag it in the reply that proposes the plan or only after it has run, given that the getting-to-know rule keeps anything else out of a reply that proposes a plan; and whether the flag is only a remark, or a plan step that edits the other pod, which reading one pod to change another would require.

### 2. Card and account numbers

Raised 2026-12-15 when government identity numbers were masked ([2026-12-15-masked-identity-numbers.md](2026-12-15-masked-identity-numbers.md)). The fixed list names only a Social Security number, a driver's license number and a passport number. A debit card's number and CVV and a checking account's account and routing numbers still reach the model in full. To decide: whether the CVV counts as a credential and is withheld outright; whether the card and account numbers join the masked list; and whether other numbers that identify a person to an institution (a vehicle's VIN, a marriage license or certificate number, a loyalty program ID) stay unmasked.

## Matched offers

Raised 2026-12-20, when the Offer Matcher was refocused on high-value matched offers (app-behavior.md's [Offer Matcher](../app-behavior.md#offer-matcher)).

### 1. Showing the member the fee

Each offer's band fees, from its operator's schedule, are public in the catalog, so the fee the merchant would pay its operator for this member's take-up, the fee of the band the offer reached on their device, is already on the device. The Offers panel shows only the offer's terms, what the member gets. Undecided: whether the member sees the fee too, beside the terms or under **Why this offer?**, or not at all. Showing it reveals nothing to anyone else, but it tells the member which band they reached, and may change how they weigh an offer. The campaign's budget is never shown.
