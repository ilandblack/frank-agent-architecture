# Research when there is no answer

When there is no ready answer, Frank says what he knows so far and starts research in the background. A separate research agent with its own context and web search looks for official sources and comes back within a couple of minutes with a detailed answer.

The answer is saved as a new memory that extends Frank's picture of the world, and the person gets a follow-up in the same chat without asking again. Everyone who asks later gets the ready answer at once.

```mermaid
sequenceDiagram
    participant P as Person
    participant F as Frank
    participant R as Research agent
    P->>F: A question memory can't answer
    F->>P: What is known so far
    F->>R: Research the question
    R->>R: Web search, official sources
    R->>F: Answer with sources
    F->>F: Save as a new memory
    F->>P: Follow-up in the same chat
```
