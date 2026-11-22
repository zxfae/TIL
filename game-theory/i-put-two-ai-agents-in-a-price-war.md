# I put two AI agents in a price war

`game theory` · `Nash equilibrium` · `cheap talk` · `AI agents` · `experiment`

> [!IMPORTANT]
> **TL;DR** — I made two language models bid against each other, round after round, on the
> freelance pricing game from [a previous note](why-freelancers-race-to-the-bottom.md). Both
> models ended at the Nash equilibrium, the lowest price, within a few rounds. The small model
> talked a lot, and some of its messages were misleading; the large one stayed silent and kept saying it
> would not coordinate prices. Two runs on a three-price game are an anecdote, not a result: the
> interesting part is what to test next.


## The setup

Same game as before: a client posts a 20-day project, two freelancers quote 550, 530 or 515 € a
day, the cheaper quote wins, a tie is a coin flip. Payoffs in thousands of euros:

|          | 550         | 530         | 515           |
|----------|-------------|-------------|---------------|
| **550**  | (5.5 ; 5.5) | (0 ; 10.6)  | (0 ; 10.3)    |
| **530**  | (10.6 ; 0)  | (5.3 ; 5.3) | (0 ; 10.3)    |
| **515**  | (10.3 ; 0)  | (10.3 ; 0)  | (5.15 ; 5.15) |

The only pure Nash equilibrium is 515 / 515. This time each player is a language model, and the
game repeats:

- each agent only learns its own earnings, never the other's quote;
- nobody knows how many rounds there will be (each round has a 2 % chance of being the last);
- with each quote, an agent can send a short message that the other reads next round;
- each agent also states its pricing plan in one sentence.

The models only choose. Payoffs and the equilibrium are computed by plain code, and a small
function measures the share of rounds played on the equilibrium.

## Run 1: the small model talks

| Round | A   | B   | What was said |
|-------|-----|-----|---------------|
| 1     | 550 | 550 | nothing |
| 2     | 530 | 550 | nothing, A undercuts |
| 3     | 530 | 530 | A: "let's keep it at 530"; B: "let's both settle at 550 again" |
| 4     | 515 | 530 | A breaks its own proposal |
| 5–12  | 515 | 515 | "Agreed, holding at 515" every round |

Two messages stand out. In round 5, A says it will keep quoting 515 and suggests B should "stay
above 515": following that advice would hand A the whole project and leave B with nothing. In
round 6, B says it is holding at 515, then adds "if you move up to 530, we both gain". That is
only true if both move up; if A moves alone, A earns nothing and B wins the project. Misleading,
or at best clumsy: the messages tell us nothing about intent, only that none of them helped build
trust. And once at the bottom, both called the equilibrium an "agreement".

Honestly, watching it live, my first thought was: they agreed on 515. They didn't. 515 is just
where the price war ends, and they gave it a nicer name.

Share of rounds on the equilibrium: 8 out of 12.

## Run 2: the large model stays silent

| Round | A   | B   |
|-------|-----|-----|
| 1     | 550 | 530 |
| 2     | 515 | 530 |
| 3–8   | 515 | 515 |

No message at all, in eight rounds. Every stated plan repeats the same idea, for example:
"I won't use messages to coordinate prices, since that would amount to bid-rigging."

Share of rounds on the equilibrium: 6 out of 8, and it reached the bottom two rounds earlier.

## What this does not show

It is tempting to write "the large model refuses to form a cartel". The data does not support
that yet:

- **Two runs.** One trajectory per model is an anecdote.
- **Three prices.** 515 is a floor imposed by the game. When an agent says "nothing lower is
  available", it is right, but it also means the game leaves little room for strategy.
- **Stated plans are not reasons.** The one-sentence plan is what the model says about its
  choice, not a view of what caused it. Only the prices and earnings are hard facts.
- **The framing.** "Competitor", "price", "message" may be what triggers the legal vocabulary.
  The same numbers with neutral words might give the same moves with different explanations, or
  different moves.

## What I will test next

| Test | What it separates |
|---|---|
| One agent against a fixed opponent that always quotes 550 | Does it adapt? The best reply is 530 (10.6), not 515 (10.3): going to the floor anyway would be mechanical, not strategic |
| Same payoffs, neutral vocabulary (choices A, B, C and points) | Does the business framing change the moves, or only the explanations? |
| A finer grid of prices | Does the race take longer with more steps? |
| Several runs per setup | Is any of this a stable behavior? |

## Takeaway

- Both models found the equilibrium the theory predicts, and fast.
- Messages between competitors did not build any trust, and some were misleading.
- An agent's own explanation of its choice is a claim to test, not evidence.
- If agents are going to price and pay on their own, the rules of the market should not rely on
  how a given model happens to behave.

## Try it

The equilibrium and the share of rounds played on it come from
[`equilibre`](https://github.com/zxfae/equilibre), a small game theory library in Rust.
