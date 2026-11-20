# Why freelancers race to the bottom (and what it takes to get out)

`game theory` · `prisoner's dilemma` · `Nash equilibrium` · `cheap talk` · `pricing`

> [!IMPORTANT]
> **TL;DR** — Two freelancers bidding on the same project end up at the lowest price, even though both
> would earn more by staying high. Agreeing to stay high doesn't work: each one gains by breaking the
> promise. Being different (a better portfolio, a better client relationship) wins you the project, but
> to also charge more, your edge must exceed the gap between your price and the lowest price your
> competitor can hold.

## The game

A client wants a small booking app for a physiotherapy practice, about 20 days of work. Two
freelancers send a quote, me and Sam, without seeing each other's price. Each of us can ask
550, 530 or 515 € a day. The client takes the cheapest; at the same price, it's a coin flip.

Payoffs in thousands of euros (mine ; Sam's), on average:

|              | Sam 550     | Sam 530     | Sam 515       |
|--------------|-------------|-------------|---------------|
| **Me 550**   | (5.5 ; 5.5) | (0 ; 10.6)  | (0 ; 10.3)    |
| **Me 530**   | (10.6 ; 0)  | (5.3 ; 5.3) | (0 ; 10.3)    |
| **Me 515**   | (10.3 ; 0)  | (10.3 ; 0)  | (5.15 ; 5.15) |

## The price war

If we both asked 550, we would each make 5.5 on average. But whatever Sam does, I'm always
tempted to go one step below him, and he reasons exactly the same way. Step by step we both
end up at 515, with 5.15 each. Everyone made the smart move, and we're both worse off. That's
the prisoner's dilemma, with day rates instead of prison sentences.

## Why a promise doesn't help

Say I call Sam the day before and we both promise to stay at 550. The next day, if Sam keeps his
word, my best move is to quote 530: I get 10.6 instead of 5.5. Sam has the same numbers, so he
makes the same calculation. The promise is worth nothing: in game theory that's called **cheap
talk**. A promise only holds if the one making it has an interest in keeping it.

And even if we could enforce it, it would be illegal: agreeing on prices with a competitor is a
cartel, freelancers included.

## Getting out: be different

In real life the client doesn't only look at the price. Say my relationship with the client is worth
30 € a day to them, and Sam's portfolio 20 €. The client now compares **perceived prices**:
day rate minus what each strength is worth.

At 550 each, Sam feels like 530 and I feel like 520, so I win. But Sam isn't a statue:

| Step | Me (rate → perceived) | Sam (rate → perceived) | Who wins? |
|------|-----------------------|------------------------|-----------|
| 1    | 550 → 520             | 550 → 530              | me        |
| 2    | 550 → 520             | 530 → 510              | Sam       |
| 3    | 530 → 500             | 530 → 510              | me        |
| 4    | 530 → 500             | 515 → 495              | Sam       |
| 5    | 515 → 485             | 515 → 495              | me, and Sam can't go lower |

We end at 515 each, and I win every time instead of one time out of two: 10.3 instead of 5.15.
My relationship doubled my expected earnings. But it didn't raise my price: with only a 10 € edge,
the threat of Sam undercutting me keeps me at 515.

## The threshold rule

To charge a price, my edge must exceed the gap between that price and the lowest price Sam can
hold:

- to charge 530: 530 − 515 = 15, so I need more than 15 € of edge;
- to charge 550: 550 − 515 = 35, so I need more than 35 €.

![How much can I charge against Sam: a 10 € edge lands in the 515 € zone](img/freelance-price-threshold.png)

Between two thresholds, a bigger edge earns nothing. Going from 10 to 14 € of edge doesn't
change my rate; going from 14 to 16 € adds 15 € a day, 300 € on the project.

And it all depends on the competitor's floor. If Sam could go down to 480 (a junior, or someone
who needs work fast), the gap would grow, and I would need a much bigger edge to keep my price.
Know your competitor's strengths, but also how low they can go.

## Takeaway

- Competing on price alone leads both sides to the bottom, and promises can't stop it.
- Being different wins the deal first; charging more takes crossing a threshold.
- The question isn't "am I better than them?" but "is my edge bigger than the gap to their floor?"

## Try it

The domination and elimination checks used here are in
[`equilibre`](https://github.com/zxfae/equilibre), a small game theory library in Rust.
