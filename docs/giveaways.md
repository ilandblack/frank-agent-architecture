# Giveaways with a fair, verifiable draw

A partner business gives a prize, and Frank runs the giveaway himself. A giveaway launches only after the owner's "ok".

## Growth through reposts

A participant joins with one button from a link, gets a participant number and a post to forward with their own link. Every invited friend adds a chance, friends invite their own, and the invitation tree with everyone's place in it is visible in a Telegram mini app. So the bot grows through reposts, not through ads.

## A draw nobody can tune

- At the end, the list of numbers with their chances is frozen and published with a hash.
- The winner is picked with public [drand](https://drand.love/) randomness that nobody can tune, including the organiser.
- Anyone can recount the result in the browser on the giveaway page.

The results reach every participant at once, with a photo of the prize, and the partner gets the winner's contact.

```mermaid
flowchart TB
    L[Join by link] --> T[Invitation tree<br/>each friend adds a chance]
    T --> H[List of chances frozen<br/>and published with a hash]
    H --> R[Public drand randomness<br/>picks the winner]
    R --> V[Anyone can recount<br/>in the browser]
```
