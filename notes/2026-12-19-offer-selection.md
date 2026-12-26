# Offer Selection

*Elepod app behavior — concept summary, 2026-12-19*

## The question

The Offer Matcher writes matched offers to the member's own copy of a pod and shows them in its secret Offers panel. Which offers, how many, what decides between them, and what can the member do to steer them?

## What was decided

- **Only high-value offers, and not advertising.** Matched offers are offers worth a real fee to the merchant and a real benefit to the member, such as a place in a clinical trial, a loan or a trade-in. No one pays to put an offer in front of the member, and showing one is never counted. The design, and why it is not advertising, is in elepod-offer-network's [README.md](https://github.com/MeeFoundation/elepod-offer-network/blob/main/README.md#why-not-advertising), and its reasoning in that repo's dated notes.
- **Fit alone decides.** Each offer brings its own relevance function, which the matcher runs against the pod on the device. Offers rank by fit, and an offer backed by a credential the member holds fits better than one backed only by what members typed. What the merchant pays never counts. An offer rated below the minimum never appears.
- **A short, stable panel.** Up to three offers per pod, one per merchant, each on only the pod it fits best. A shown offer keeps its place until it ends, is dismissed or taken up, or no longer fits. There is no rotation and no frequency cap.
- **The member steers.** **Not interested** removes an offer for good. **Mute merchant** removes a merchant everywhere, whichever operator it publishes through. **Report** tells the operator that an offer is spam or misleading, and is the only one of these that sends anything. **Why this offer?** lists the pod evidence the offer's function relied on, credentials included. It is worked out on request and kept nowhere, since it is a conclusion about the member.
- **Sensitive areas are opt-in.** Health, finances, children, religion, sexuality and the other sensitive areas are each off until the member turns them on. An offer names the areas it reads and appears only once each is on, and no offer is matched against a pod whose category tags fall in an area left off. Matching never leaves the device, but an offer still tells the member what was concluded about them, and that can be unwelcome.
- **Taking up says what it reveals.** The take-up warning says what the merchant will learn: that the member qualifies, or, for an offer backed by a credential, the fact the credential shows and how closely the member fits. Only a credential that the member holds and that is about them counts, so a take-up never discloses a verified fact about anyone else.
- **When offers go.** An offer is removed once its last day passes, once its merchant withdraws it, or when the member removes the matcher from the pod. A copy the member shared stays in their member graph, as their own claim.
- **The member sees their share.** For an offer backed by a credential, half of what the merchant pays is the member's, and the app shows the amount beside the offer. It gives a merchant a reason to pay more without letting it buy a place. An offer backed only by what members typed earns none, since paying for unproven claims would reward faking them.
- **The member sees the merchant's rating.** Each offer shows how well it fits, from 0 to 1, labeled as the merchant's own rating, since merchants' scores may not be comparable. A member needs to see ratings to choose a minimum.
- **The member can raise the minimum.** The network sets the lowest rating at which an offer appears. A member can raise it for fewer, closer matches, but not lower it.
- **Nothing new reaches a pod.** The function's result, whether the fit is verified, and the evidence behind **Why this offer?** stay in the matcher's cache and module tags, so no ontology term is added. This settles elepod-ontologies' two open items on offers: offer lifecycle, and showing why an offer matched.

## Where it lives

app-behavior.md's [Offer Matcher](../app-behavior.md#offer-matcher): **The merchant's rating**, **The member's share**, **Which offers appear**, **Steering offers**, **Sensitive areas**, **When offers go**, **Taking an offer up** and **Take-up reports**.
