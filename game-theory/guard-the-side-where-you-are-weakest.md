# Guard the side where you are weakest

`game theory` · `mixed strategy` · `expected payoff` · `indifference` · `zero-sum`

> [!IMPORTANT]
> **TL;DR** — In a penalty kick there is no "best" side: whatever the shooter does, the
> goalkeeper wants to switch, and the other way round. So both must randomize. At equilibrium the
> goalkeeper dives most often to the side where his dive is the *least* useful, because that side
> needs the most cover. The test is simple: against the right mix, every side scores the same, and
> the shooter has nothing left to exploit.

---

## The game

The shooter picks a side, the goalkeeper dives. Each cell is the shooter's chance of scoring;
the game is zero-sum, so the goalkeeper loses what the shooter scores.

One detail makes it interesting: a shot to the left still scores half the time when the goalkeeper
guesses it (say it is the shooter's strong side). Center and right are stopped every time they are
guessed.

| Shooter \ Goalkeeper | Left | Center | Right |
|---|---|---|---|
| **Left** | 0.5 | 1 | 1 |
| **Center** | 1 | 0 | 1 |
| **Right** | 1 | 1 | 0 |

## No cell is stable

Pick any cell and one of the two players wants to move. If the goalkeeper always dives left, the
shooter goes center. If he always dives center, the shooter goes to either side and always scores. There is no pure Nash
equilibrium: being predictable is how you lose.

So each player randomizes: a **mixed strategy** is a list of frequencies, one per side, adding up
to 1.

## Expected payoff, on paper

I worked it out with 8 penalties. The goalkeeper dives left 4 times, center 2 times, right 2 times
(½, ¼, ¼). The shooter always shoots left. Reading only the "Left" row:

| Goalkeeper dives | Times | Chance of scoring | Goals |
|---|---|---|---|
| left | 4 | 0.5 | 2 |
| center | 2 | 1 | 2 |
| right | 2 | 1 | 2 |
| **total** | 8 | | **6** |

6 goals out of 8, so 0.75. With fractions, no need to pick a number of shots:

```
½ × 0.5 + ¼ × 1 + ¼ × 1 = 0.75
```

That is the **expected payoff**: each frequency times the payoff of its cell, added up.

## The equilibrium: every side pays the same

Against that same mix, shooting center gives ½ × 1 + ¼ × 0 + ¼ × 1 = 0.75, and shooting right
gives 0.75 too. Every side scores three times out of four. The shooter is **indifferent**: no
choice beats another, so there is nothing to exploit.

That indifference is what a mixed equilibrium is made of. The shooter's mix is also ½, ¼, ¼, and
it makes the goalkeeper indifferent in turn: whatever he does, he concedes 0.75.

## The counter-intuitive part

The goalkeeper dives left twice as often as anywhere else, yet the left is where his dive helps
the least: he only stops half of those shots. My first intuition was the opposite ("go where you
are good"). But that is exactly why the left needs more cover: a dive there is worth less, so it
takes more of them to bring the left down to the same 0.75 as the other sides.

## Deviating has a price

Say the goalkeeper moves one dive out of eight from left to center: 3, 3, 2 out of 8.

```
0.375 × 0.5 + 0.375 × 1 + 0.25 × 1 = 0.8125
```

Shooting left now scores 81% of the time instead of 75%. A shooter who notices the habit takes
the difference. This is the same skeleton as any seeker against a hider: a patrol against an
intruder, a scanner against an attacker choosing which server to hit, an auditor choosing what to
check. The side you defend best still gets attention; the side you defend worst gets the most.

Real players are not far off: a well-known study of professional penalty kicks (Palacios-Huerta,
2003) found shooters and goalkeepers mixing close to the equilibrium predictions.

## In code

The function went into [Équilibre](https://github.com/zxfae/equilibre), my game theory library in
Rust. It refuses a mix that makes no sense instead of returning a number that looks right:

```rust
let keeper = [0.5, 0.25, 0.25];
assert_eq!(expected_payoff(&game, Player::Row, 0, &keeper), Ok(0.75));

// Three frequencies adding up to 11: rejected, not computed.
assert_eq!(
    expected_payoff(&game, Player::Row, 0, &[3.0, 6.0, 2.0]),
    Err(MixError::NotSummingToOne { sum: 11.0 })
);
```

## What I got wrong on the way

- **Changing rows mid-calculation.** The shooter's choice is fixed: you read one row and only the
  goalkeeper's frequencies vary. I kept drifting to other rows.
- **Forgetting the sign.** From the goalkeeper's side every payoff is negative. "0.75" and "−0.75"
  are not the same answer.
- **Using a symmetric game to test both players.** My first tests could not tell rows from
  columns, because the penalty table is symmetric. An asymmetric 2×2 game caught it.
- **Off by one.** With 3 strategies numbered 0, 1, 2, the check is `own >= 3`, not `own > 3`.
  Testing with 3 instead of 4 is what showed it.

## Next

Here I checked a mix I already knew. Next step: compute it from the table, by solving for the
frequencies that make the other player indifferent.
