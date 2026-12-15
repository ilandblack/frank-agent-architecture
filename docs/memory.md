# Memory: ready answers instead of an archive

Frank doesn't keep the text of sites and chats. He keeps ready answers to common questions, each with several phrasings of the question, its sources and a date until which it counts as fresh. Sites, chats and web search are only the material these answers are built from.

Each memory is a ready answer to a class of questions. That makes the answer to a new question fast and checkable: it is either a memory with its sources, or it isn't there yet.

## Links come from experience

When research relies on several answers at once, they become linked, and the link grows stronger each time it happens again. Memories that were useful together get linked as well. A new question brings up the closest answers and everything linked to them, so a person gets not only the direct answer but also what usually sits next to it.

There are no tags or categories invented in advance: the structure of memory grows out of how it is used.

```mermaid
flowchart LR
    Q[Question] --> A1[Closest memory]
    A1 --- A2[Linked memory]
    A1 --- A3[Linked memory]
    A2 -. link grows stronger<br/>each time they are used together .-> A3
```

Search over memory is described in [judge.md](judge.md). How memory is kept fresh is described in [sleep.md](sleep.md).
