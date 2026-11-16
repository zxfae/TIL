# The other player is the weather

`game theory` · `payoff matrix` · `dominant strategy` · `prisoner's dilemma`

> [!IMPORTANT]
> **TL;DR** — To know if one of my options beats another, I only read **my own** payoffs, one
> number per cell, and I treat the other player like the weather: something I can't control.

## The table

Two bakeries on the same street. Each one decides whether to open on Sunday, without knowing
what the other will do. Weekly profit, first number for me, second for my competitor:

|                  | He opens | He closes |
|------------------|----------|-----------|
| **I open**       | (3, 3)   | (6, 1)    |
| **I close**      | (1, 6)   | (4, 4)    |

## My mistake

At first, I compared the two numbers inside the same cell: mine against the "shadow" one, the
other player's. But (1, 6) only says who does better in one situation. It doesn't help me choose.

## What unblocked me

Thinking of the other player as the **weather**. I don't control his choice, so I fix it, and I
compare **my** number when I open with **my** number when I close:

- If he opens: I open → 3, I close → 1.
- If he closes: I open → 6, I close → 4.

Opening is better in every case: it's a **dominant strategy**. One number per cell, never the
shadow one.

My choice does change his payoffs (if I open, he loses customers). But it doesn't change his
decision: he reads his own numbers, the second ones, the same way.

One more thing that confused me: in real life, you would have to test the market to know these
numbers. In the model, the table is assumed to be known. The only unknown is what the other
will choose. Finding realistic numbers is the hard, real-world part.

## What it gives

Both bakers do the same reasoning, so both open, and they end up at **(3, 3)**. Yet if both
closed, each would get **(4, 4)**. Each one makes the best choice for himself, and the result
is not the best one for anyone. That's the paradox of the **prisoner's dilemma**, outside of
any prison.

## Try it

The domination check is in
[`equilibre`](https://github.com/zxfae/equilibre/blob/main/crates/core/src/normal_form.rs),
a small game theory library in Rust.
