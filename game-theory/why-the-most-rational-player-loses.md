# Why the most rational player loses

`game theory` · `Nash equilibrium` · `level-k reasoning` · `mechanism design`

> [!IMPORTANT]
> **TL;DR** — In the "guess ⅔ of the average" game, pure logic says everyone should play 0:
> that's the Nash equilibrium. In a real office, the player who picks 0 almost always loses.
> Not because 0 is wrong, but because the others don't reason all the way down. The winner is
> not the most rational player: it's the one who is **exactly one step ahead of the group**.

Honestly, the first time I saw this game, my answer was 0. Pure logic, done, I win.
Then I ran the numbers on a group of normal people... and 0 was one of the worst answers.
That's what got me hooked: being "right" and winning are not the same thing.

---

## The game

Take an office of 10 people. Everyone writes a number between 0 and 100, without seeing the
others. The rule is simple:

```
target = ⅔ × average of all numbers
```

The closest number to the target wins. In case of a tie, all the closest players win.

It's called the **Keynesian beauty contest**. In 1936, John Maynard Keynes compared the stock
market to a newspaper contest where readers had to pick the prettiest faces, and won if they
matched the most popular choices. To win, you don't pick the faces you find prettiest: you pick
the ones you think the *others* will pick. Then you realize they are thinking the same thing...

---

## An example game

I wrote a small command-line tool, [`keynes`](https://github.com/zxfae/equilibre), that computes
the result and the reasoning level of each player. Here is an example office, ten guesses:

```
Players  10
Average  26.00
Target   17.33   (0.67 x average)
Winner   Farid

Player  Choice  Distance  Level
Alice     50.0      32.7  level 0
Bruno     67.0      49.7  dominated
Chloe     33.0      15.7  level 1
David     22.0       4.7  level 2
Elise     22.0       4.7  level 2
Farid     15.0       2.3  level 3
Gina      10.0       7.3  level 4
Hugo       1.0      16.3  equilibrium
Ines      40.0      22.7  level 1
Jules      0.0      17.3  equilibrium
```

Jules played 0, the "perfect" answer. He finished second to last.
Poor Jules. That was me.

---

## Levels of reasoning

Everyone naturally lands on a different level:

| Level | Reasoning | Choice |
|---|---|---|
| 0 | "People will pick at random, the average will be about 50." | 50 |
| 1 | "If everyone thinks that, the target is ⅔ × 50." | 33 |
| 2 | "But the others will do that too, so ⅔ × 33." | 22 |
| 3 | "And they know that I know..." | 15 |
| 4 | ... | 10 |

Each level assumes that the others **stopped one step above**. Each level is a
**best response** to the level below: the choice that pays the most, given what the others do.

---

## The Nash equilibrium, step by step

Now forget about real people and use pure logic. Start from the worst case:

1. Even if everyone plays 100, the target can't be above ⅔ × 100 = **66.67**.
   So any number above 66.67 can never win: it is **dominated**. Nobody rational plays it.
2. If nobody plays above 66.67, the target can't be above ⅔ × 66.67 = **44.44**.
   Now everything above 44.44 is dominated.
3. And again: 29.63, 19.75, 13.17...

```
100 → 66.67 → 44.44 → 29.63 → 19.75 → 13.17 → ... → 0
```

This is called **iterated elimination of dominated strategies**. Only one number survives: **0**.

> [!TIP]
> A **Nash equilibrium** is a situation where no player gains by changing their choice alone.
> If everyone plays 0, the target is 0, everyone wins together, and nobody wants to move.
> It is the only equilibrium of this game.

In the game above, Bruno played 67: dominated by just 0.33.

---

## Why the most rational player loses

Every round of elimination needs one more layer of "I know that you know":

- round 1: "I am rational";
- round 2: "I know that *you* are rational";
- round 3: "I know that you know that *I* am rational"...

To reach 0, this has to hold **forever**. Economists call it **common knowledge of rationality**.

> [!WARNING]
> Playing the equilibrium is a bet that everyone is perfectly rational, and that everyone
> knows that everyone is. In a real office, this bet is almost always lost.

So 0 isn't wrong: Jules's logic was perfect. His **assumption about the others** was wrong.

This is why the winning level depends on the group. With a naive group (high average), level 2
wins. With a sharper group, like this office, the average drops, the target drops, and level 3
wins. You don't win by being the smartest in the room. You win by being **one step ahead of the
room**: one step behind and you aim too high, too many steps ahead and you aim too low.

It's not enough to reason well. You have to reason well **about the others**.

And that's exactly why I love speculative moments (token launches, airdrops, hype cycles):
nobody wins by being right about the "true value". You win by guessing what the crowd will
do, one step before the crowd does it. Keynes said it about the stock market in 1936, and
it still works.

---

## Takeaway for designers

> [!IMPORTANT]
> When you design a protocol, an auction or a reward system, **never assume that everyone
> reasons forever.** Prefer rules where the right behavior is **dominant**: the best choice
> whatever the others do. One round of reasoning is then enough.

The classic example is the **second-price auction** (Vickrey): the highest bidder wins but pays
the second-highest bid. In this auction, bidding your true value is dominant. Nobody needs to
guess what the others will do.

A useful audit question follows: **how many rounds of reasoning does my system need before the
honest behavior is the only one left?** One round is robust. Five rounds means the system
quietly assumes a room full of Jules.

---

## Try it

```sh
git clone https://github.com/zxfae/equilibre
cd equilibre
cargo run -p keynes-cli -- examples/office.csv
```

Write your own file (`name,choice`, one per line), run a game with your team, and look at the
level map.

---

## References

- J. M. Keynes, *The General Theory of Employment, Interest and Money*, 1936, chapter 12.
  The newspaper beauty contest.
- R. Nagel, *Unraveling in Guessing Games: An Experimental Study*, American Economic Review,
  1995. The first lab experiments: real players stop after one or two levels.
- W. Vickrey, *Counterspeculation, Auctions, and Competitive Sealed Tenders*, Journal of
  Finance, 1961. The second-price auction.
