# The judge: vectors find, a separate model decides

Search by meaning finds similar answers but can't always tell the right one. To a vector search the «ZV» and «VC» certificates look almost the same, and a question about Limassol brings up answers about other cities and other visas.

So the search runs in two steps:

1. **Vector search** (PostgreSQL with pgvector) brings the nearest memories, including similar but wrong ones.
2. **A separate judge model** decides which of them actually fit the question. Only fitting answers reach the conversation.

In the example on the site, the judge drops the answers about Limassol and the D visa: they are similar, but they are not what was asked. Links then bring along what is usually needed with the answer (see [memory.md](memory.md)).

A judge also works in matchmaking: a stroller won't match a car seat, and the judge knows it (see [matchmaking.md](matchmaking.md)).

Vectors confuse similar things; the judge doesn't.
