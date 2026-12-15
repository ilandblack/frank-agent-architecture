# The guardian agent

A separate agent watches over Frank around the clock. It fixes failures at once on its own, even critical ones, and anything contested goes only through the owner.

## What it watches

- **Every hour** it reads Frank's conversations and catches bad answers.
- **Every 30 minutes** it checks Frank's health: errors, queues, model spend and the server.
- **When a complaint comes**, it looks into each one itself.

## How it decides

Then the agent decides whether it is a failure or a contested question.

- **A failure**, even a critical one such as the service being down, it fixes at once without waiting for the owner: it makes the fix, covers it with tests and deploys it, and then keeps watching Frank.
- **Anything contested**, meaning behaviour, wording or money, goes only through the owner: the agent sends the question to Telegram with an example.

```mermaid
flowchart TB
    W1[Every hour:<br/>conversations] --> G((Guardian))
    W2[Every 30 minutes:<br/>health] --> G
    W3[Complaints<br/>from people] --> G
    G --> D{Failure or<br/>contested?}
    D -- failure --> F[Fix, tests, deploy]
    F --> G
    D -- behaviour, wording, money --> O[Question to the owner<br/>in Telegram, with an example]
```

## From the agent's log

These three entries are published on [ai.mysane.org](https://ai.mysane.org/en/):

1. **Failure.** The bot kept crashing on a stale Telegram request. The agent found the cause, fixed it and deployed the fix.
2. **Through the owner.** The owner asked for a simpler way to explain how the giveaway stays fair. The agent drew the odds as raffle tickets, got an "ok" and deployed it.
3. **False alarm.** An alert said a job had failed. The agent looked into it: it was debugging on the test bot, and production was fine. Such jobs no longer raise the alarm.
