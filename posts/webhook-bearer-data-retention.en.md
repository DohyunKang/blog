Today I asked the AI assistant I use what exactly it can do, one question at a time. I told it to say "I don't know" when unsure, and to separate what it confirmed in docs from what it was guessing. Listening to the answers, I noticed almost every question was a basic backend concept, so I'm writing them down.

## Calling an address outside

1. **The Authorization header and bearer tokens**. The most common way to prove who you are when calling another service's API is to put `Authorization: Bearer <token>` in the request header. "Bearer" means whoever holds it, so anyone with the token can make requests with its permissions. Paste it into a chat and it stays in the history. It belongs in a vault where the value is hidden, read back as an environment variable.

2. **How long to wait for a response**. You can't hold a request open forever waiting for the reply. There's a timeout that cuts it off. Long jobs go to the background and you collect the result when they finish. It's the choice between waiting synchronously and handing it off to pick up later.

## How to authenticate a connection

3. **Static tokens and OAuth**. Connecting an external tool server had two options. One is putting a pre-issued API key or token in a fixed header. Simple, but if the key leaks it stays open until you rotate it. The other is OAuth: the user approves on a consent screen and you get a token with a set scope and expiry. If you act on someone else's account, OAuth fits. Between your own servers, a static key seems fine.

## The other way around

4. **Webhooks**. The reverse of calling out: something outside sends a POST to a fixed address and that kicks off work on this side. It wastes less than polling, asking "anything new?" on a schedule. What I learned this time is that a webhook usually just receives a "go" signal and doesn't hand back the result on the spot. It's a different thing from an API that answers right away. If you need the result, it has to come back some other way, like a notification.

```mermaid
flowchart LR
  A[External service] -->|POST| B[Webhook URL]
  B --> C[Job runs]
  C -.->|result later, separately| D[Notification]
  E[API call] -->|request| F[Server]
  F -->|immediate response| E
```

## Training and storage are separate questions

5. **Data retention policy**. "Is the conversation used for training?" and "where is it kept, and for how long?" had to be looked at separately. Even if it isn't used for training, it can sit on a server until you delete it. On the model provider side there's a zero data retention agreement, so requests aren't stored. There's still an exception: anything flagged by abuse checks may be kept. This kind of thing isn't for guessing. You read the docs.

Adding "say you don't know if you don't" to my questions made the answers a lot more useful.
