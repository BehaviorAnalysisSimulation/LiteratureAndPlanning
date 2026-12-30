# History: 00 - About

**TODO:** Work in progress ...

What historical factors contributed to the behavioral simulations of Donahoe, et al., either directly or indirectly? What historical events, areas of research, etc., did contribute, and which did not (but are logically related).

This is my attempt to organize a few threads, dispel a few myths and misunderstandings that trip me up. I hope to reduce my own confusions and WTF moments.

# The Threads 

**LLM:** at the moment much of this is the result of a discussion with Claude. **Lot of references to check out, so reader beware.**

Threads related to behavior analysis, selectionism.

| Thread        | References                                                                                                                                                                    | Comments                                                   |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| Behavioral    | Thorndike, Pavlov, Skinner, Kamin, Rescorla-Wagner                                                                                                                            | Laws of behavior, experiments, data.                       |
| Computational | [Turing (1948/69)](../References.md#turing-1969)<br>[Turing (1950)](../References.md#turing-1950)<br>Klopf, <br>[Sutton and Barto (2018)](../References.md#sutton-barto-2018) | Reward/reinforcement learning                              |
| Neural        | Hebb, then dopamine (???)                                                                                                                                                     | Structures and mechanisms underlying change and selection. |
```mermaid
flowchart LR
    T["Thorndike 1898<br/>Law of effect"] --> S["Skinner 1938<br/>Operant analysis"]
    P["Pavlov 1927<br/>Respondent conditioning"] --> RW["Rescorla–Wagner 1972<br/>Discrepancy"]
    K["Kamin 1968<br/>Blocking"] --> RW
    TU["Turing 1948, 1950<br/>Pleasure–pain, child machine"] --> KL["Klopf 1972–1988<br/>Hedonistic neuron"]
    H["Hebb 1949<br/>Coactivity"] --> KL
    RW --> SB["Sutton & Barto 1981–1998<br/>TD learning"]
    KL --> SB
    SB --> SC["Schultz 1997<br/>Dopamine error signal"]
    S --> D["Donahoe et al. 1993<br/>Unified reinforcement principle"]
    RW --> D
    H --> D
    SC -.->|"confirms"| D
```

# Behavioral Thread

# Computational Thread
### The Wasted (?) Years

There appears to be a very long gap between the behavioral science oriented computational proposals of Turing ([1948/69](../References.md#turing-1969), [1950](../References.md#turing-1950)) and the uptake of these notions by Klopf in the early 1970s *(**TODO:** Important ref: Klopf. This is where Hebb's reward comes in. Klopf was a major influence on Sutton and Barto who dedicate their book on reinforcement learning to Klopf)*

As far as I can tell, the two decades between Turing and Klopf the work on learning machines was based on cognitive psychology to the degree it was based on anything. Turing died in June of 1954, and [McCarthy](https://en.wikipedia.org/wiki/John_McCarthy_(computer_scientist)) coined the term "AI" in August 1955. And yes McCarthy was familiar with Turing's work (ref: https://www.degruyterbrill.com/document/doi/10.1515/9781400882618/html).

Turing favored educating an "unorganized" machine using reward and punishment based on observed laws of behavior. McCarthy took the rule governed "symbolic" approach. We cannot ever know how work on intelligent machines would be different had Turing lived, but there probably would have been a significant alternative to the cognitive approach from the beginning.

# Neural Thread



