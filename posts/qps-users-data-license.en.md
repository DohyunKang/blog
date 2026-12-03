Today I helped polish a document for a personal project that deals with AI models. At first I only meant to check whether the writing sounded like AI. But as I read, the numbers that didn't agree with each other caught my eye before the style did. Fixing them made me look again at three concepts, so I'm writing them down.

## Turning requests per second into people

1. **QPS and concurrent users**. QPS is how many requests a server handles per second. But in a document you usually want to say "how many people can use it at once." To convert one into the other you need one more assumption: how often each person sends a request. If everyone sends one a minute, then `concurrent users = QPS × 60`. If the head count in the document doesn't match that math, a reader can't tell whether the assumption changed or the number is just wrong. So it's better to write the formula and the assumption next to it.

The more general version of this is **Little's law**. The average number of things inside a system equals the arrival rate times the time each one stays (L = λ × W). If more requests come in per second, or each one takes longer, you have to hold more of them at once. That's the number to look at when checking whether memory or GPUs can keep up.

```mermaid
flowchart LR
  A[Requests per second] --> C[Requests in flight]
  B[Time per request] --> C
  D[How often one person sends a request] --> E[Concurrent users]
  A --> E
```

## More machines, but not that much faster

2. **Parallel efficiency**. Tie several GPUs together and you'd expect training to speed up by the number of cards, but in practice it's a bit less. The cards spend time passing intermediate results to each other, and some work has to happen in order and can't be split. So when you write "this many times faster," you should also write what efficiency you assumed. Without it, the number just floats there. The idea that the unsplittable part caps the overall speed is the same thought as Amdahl's law.

## Downloading data isn't the same as being allowed to use it

3. **Data licenses and official splits**. Public data doesn't mean you can use it anywhere. A non-commercial license like **CC BY-NC** blocks commercial use, so putting it into training for company work could be a problem. We ended up stating clearly that such data is "for evaluation only." Licenses like MIT or Apache 2.0 are relatively free, but you still keep the attribution.

When splitting data into train, validation and test, if the dataset already has an official split, it's better to use it as is. If I reshuffle it myself, my results can't be compared with anyone else's. I could also get data leakage, where the same conversation lands in both training and test. Only split it yourself when there's no official split.

In the end, writing down a number meant also writing down where it came from. That took longer than polishing the sentences.
