I spent the first hours of the new year, right after midnight, wiring up the agent work setup I designed yesterday. Yesterday I got as far as "when the main agent runs low on its limit, hand off to the next one." Actually wiring it up, what happens after the handoff turned out to be the harder part.

## Results that arrive late

1. **Fencing tokens (generation numbers)**. Say I swap the agent in charge for another one, and then the old agent finishes what it was doing and hands in a result late. Now two agents both think they own the job. It's the same thing distributed systems call split brain.

The fix was simpler than I expected. Every time ownership changes, bump a number by one and stamp it on every result. The receiving side just drops anything with a number lower than the current one. Apparently this is how you stop a process that held a lock, froze, woke up, and kept writing as if the old lock were still valid. Filtering late results on the receiving end felt much more reliable than trying to make sure the old agent is really dead.

2. **One file, one writer**. If two sessions edit the same file at once, whoever saves last overwrites the other. A classic race condition. I thought about building a locking tool, but just made it a rule: only one task edits a given file at a time. When handing over, the handoff note has to say whether the previous owner has stopped writing.

## Logs only grow

3. **Append-only log**. The file that records which agent was picked and how it went is JSONL, one JSON object per line. Nothing gets edited or deleted, only appended. If a result changes later, you don't fix the old line; you add a new one saying "line N turned out like this." Same idea as a database's write-ahead log (WAL) or event sourcing. If something crashes mid-write only the last line breaks, and you can replay every decision in order.

4. **If you can't hand off, stop**. We talked about what happens when the next agent is out of limit too. Instead of forcing the work onto a weaker option, we chose to stop taking new work and wait. It's like load shedding, where a server rejects some requests so the whole thing doesn't fall over. A short pause is easier to clean up after than something half-working.

```mermaid
flowchart LR
  A[Owner changes] --> B[Generation +1]
  B --> C[New owner reads handoff note]
  D[Late result from old owner] --> E{Number lower than current?}
  E -->|Yes| F[Drop]
  E -->|No| G[Accept and append a line]
```

Pretty solid stuff for something started at midnight. That's the new year so far.
