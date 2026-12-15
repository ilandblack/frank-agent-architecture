# Decisions and why

**The model decides only two things.** What to remember and how to answer. Storage, search, context assembly, deadlines and queues are ordinary code. The model is used only where meaning is needed, so the agent is predictable and cheap to run.

**Every model call goes into a log.** Any odd answer can be traced step by step.

**Ready answers instead of an archive of texts.** A memory is an answer to a class of questions with its sources and a freshness date. It can be checked, corrected and refreshed as a unit, unlike chunks of documents.

**Vectors find, a separate model decides.** Vector search is good at recall and bad at telling similar things apart. A [judge model](judge.md) makes the final choice.

**Links grow from use, not from a taxonomy.** Memories that are used together get linked, and the links get stronger with repetition. No tags or categories are invented in advance.

**Trust in a correction depends on who sent it.** A correction from a trusted person is accepted at once, from strangers once three of them say the same, and the rest is checked by research (see [corrections.md](corrections.md)).

**Heavy work at night.** During the day memory only records; merging, rechecking and refreshing run at night within a budget (see [sleep.md](sleep.md)).

**Spend caps on models.** Model spend is watched and capped, and the guardian checks it every 30 minutes.

**A guardian fixes failures; the owner decides the contested.** Failures are fixed at once, even when the service is down. Behaviour, wording and money go only through the owner (see [guardian.md](guardian.md)).

**Verifiable fairness.** In giveaways the list of chances is frozen with a hash and the winner comes from public randomness, so anyone can recount the result (see [giveaways.md](giveaways.md)).
