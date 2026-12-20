# Offer Selection

*Elepod app behavior — concept summary, 2026-12-19*

## The question

The Offer Matcher writes offers to the member's own copy of a pod and shows them in its secret Offers panel. Which offers, how many, how much the merchant's bid counts, and what can the member do to steer them?

## What was decided

- **Fit comes first, then the bid.** An offer below a minimum relevance never appears, whatever its merchant bids. Among those that fit, offers rank by bid × the predicted chance the member takes it up, so a higher bid wins more often but cannot buy a slot. The ranking is in elepod-ad-network's [Selection](https://github.com/MeeFoundation/elepod-ad-network/blob/main/README.md#selection), and its reasoning in that repo's `notes/2026-12-19-offer-selection.md`.
- **A short, stable panel.** Up to three offers per pod, one per merchant, each on only the pod it fits best. An offer stays at least a day unless it expires, is dismissed or is taken up.
- **The member steers.** **Not interested** removes an offer and teaches the matcher, on the device, to show fewer like it. **Mute merchant** removes a merchant everywhere. **Why this offer?** lists the pod evidence that matched. It is worked out on request and kept nowhere, since it is an inference about the member. The bid is never shown.
- **Sensitive areas are opt-in.** Health, finances, children, religion, sexuality and the other sensitive areas of the IAB Audience Taxonomy are each off until the member turns them on, and while one is off the matcher draws nothing in it from any pod. Matching never leaves the device, but an offer still tells the member what was concluded about them, and that can be unwelcome.
- **When offers go.** An offer is removed once its last day passes, once its merchant withdraws it, or when the member removes the matcher from the pod. A copy the member shared stays in their member graph, as their own claim.
- **Nothing new reaches a pod.** The bid, the relevance, the score and the evidence behind **Why this offer?** stay in the matcher's cache and module tags, so no ontology term is added. This settles elepod-ontologies' two open items under *Private advertising*: offer lifecycle, and showing why an offer matched.

## Where it lives

app-behavior.md's [Offer Matcher](../app-behavior.md#offer-matcher): **Which offers appear**, **Steering offers**, **Sensitive areas** and **When offers go**.
