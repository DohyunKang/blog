I spent most of today cleaning up my computer. There were a lot of old work folders, and at first I thought, "If I push everything to Git first, deleting is fine, right?" That was half right. In the evening I set up how work gets handed to several AI agents and how each one picks a model. Writing both down.

## I thought pushing kept everything

1. **What a push actually protects**. A Git remote only keeps committed work on the branches you pushed. Everything else disappears the moment you delete the folder.

- Untracked files: files you never `git add`ed
- Files caught by `.gitignore`: environment files, API keys, build output
- Changes sitting in a stash
- Local branches you never pushed, and commits ahead of the remote

So before deleting I had to check those four with `git status`, `git stash list` and `git branch -vv`. The funny one is the key file. Keys aren't supposed to go into the repo at all, so "it's pushed, so it's safe to delete" never applies to them. Move the keys somewhere else first, then delete.

2. **What's in use is a separate question**. Even after pushing, a work folder that's open right now shouldn't be deleted. Having a copy on the remote and having a running program point at that path are different problems. I needed a separate step of searching code and docs for anything that still references the folder.

3. **Cache versus originals**. A cache can be rebuilt, so deleting it only makes things slower for a while. An original is gone for good. Same size, very different risk, so it was easier to split the two first and clear caches before anything else. I still deleted one original by mistake and had to pull it back out of the trash. Lucky there was a way back.

## Picking who does the work needs a record too

4. **A choice log instead of fixed rules**. When handing work to an agent, someone has to decide which model to use and how hard it should think. At first I considered a rule: start low, raise it on failure. But locking that in means even a hard task has to fail once first. So whoever gets the work picks freely, and "start low, go up" is only the default response when something fails.

In exchange, every choice gets written down: the task, the agent and model, the thinking depth, the result and the feedback. Once that piles up, "this kind of task went well with this combo" comes from records, not gut feeling.

5. **Failover by priority**. I also set a rule to hand off to the next agent in line when the main one's usage limit runs low. It's the same idea as routing around a server that hit a rate limit. If you wait until the limit is fully used, the work gets cut off mid-way, so the switch has to happen before that.

```mermaid
flowchart LR
  A[Work comes in] --> B[Check the log, pick model and depth]
  B --> C[Run]
  C -->|Success| D[Write it down]
  C -->|Failure| E[Raise depth or switch agent]
  E --> C
  F[Main agent low on limit] --> G[Hand off to next in line]
  G --> B
```

This is what people call a harness: a frame so a person doesn't have to say "do this one with that" every time. Cleanup or harness, today was about checking before deleting and reading the log before choosing.
