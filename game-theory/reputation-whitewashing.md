# Reputation systems and whitewashing

`game theory` · `mechanism design` · `proof of stake` · `security audit`

> [!IMPORTANT]
> **TL;DR** — If a new identity starts with a better reputation than a bad one, punishing
> bad behavior is useless: cheaters just leave and come back. At equilibrium, the
> reputation system stops working. Fix: make new identities start low, and lock the stake
> when leaving. But every fix has a cost.

For years, I've been building a post-quantum blockchain for myself,
studying how protocols work, game theory, consensus...
This is a test for myself, because I'm not the kind of guy who likes school (wasting my time sitting on a chair.. lmao).

---

## Context

My chain is inspired by proof of stake. Validators propose blocks and vote on
other validators' blocks. Each validator has a reputation score from 0 to 10,000,
starting at 5,000. Its voting weight is:

```
weight = stake × reputation / 10,000
```

| Event | Reputation |
|---|---|
| Block produced | **+50** |
| Missed block | **−200** |
| Skipped vote | **−100** |
| Double-signing | **→ 0** |

The idea: unreliable validators lose influence.

> [!NOTE]
> I found the flaw below while auditing my own pre-testnet project (no real funds).

---

## The flaw: whitewashing

A brand-new validator starts at 5,000 points. So a validator whose score dropped
below 5,000 can simply leave and come back with a new address: the network
cannot link the new address to the old one. He instantly gets a fresh 5,000,
and his slashing history (repeat-offense counter) is reset too.

```mermaid
flowchart LR
    A["Validator<br/>reputation 5,000"] -->|misbehaves| B["reputation 2,000<br/>weight 200"]
    B -->|stays| C["slowly earns<br/>reputation back"]
    B -->|leaves + new address| D["fresh identity<br/>reputation 5,000<br/>weight 500"]
    D -.->|misbehaves again| B
```

This is a classic problem of every reputation system (marketplaces, P2P networks...),
called **whitewashing**: wiping your bad history by changing identity.

---

## The numbers

A validator has a stake of 1,000 and a reputation of 2,000.

| | Reputation | Weight |
|---|---|---|
| Stays | 2,000 | 1,000 × 2,000 / 10,000 = **200** |
| New address | 5,000 | 1,000 × 5,000 / 10,000 = **500** |

Changing identity multiplies his influence by **2.5**.

**First fix: an unbonding period.** When a validator leaves, his stake stays locked
for 30 days, so he can't re-stake it right away under a new address.
Assume rewards scale with weight (1 token per day per unit of weight):

| Day | Stays (200/day) | Leaves (0 for 30 days, then 500/day) |
|---|---|---|
| 30 | 6,000 | 0 |
| 40 | 8,000 | 5,000 |
| **50** | **10,000** | **10,000** |
| 60 | 12,000 | 15,000 |
| 365 | 73,000 | **167,500** |

Break-even:

```
200 × t = 500 × (t − 30)  →  t = 50 days
```

After 50 days, the cheater is ahead. Over one year, he earns more than twice as much.

---

## Game theory takeaway

> [!TIP]
> A **best response** is the choice that pays the most to a player, given the rules
> and what the others do. An **equilibrium** is a situation where everyone plays
> their best response: nobody gains by changing alone.

- A new address gives 5,000 points and a weight of 500, instead of 200.
  So the **best response** of any validator below 5,000 is to create a new address.
- Every validator below 5,000 has the same best response, so they all do it.
- A lower score doesn't scare anyone anymore: you can just come back with a new address.

> [!WARNING]
> **At equilibrium, the reputation system doesn't work.** The punishment can be erased
> for free, so it no longer changes anyone's behavior. Each validator's individual
> interest destroys a tool that was built for the group.

---

## Fixes and their cost

### 1. Unbonding period: not enough alone

It works like a waiting period: the cheater loses 30 days of rewards. But after 50 days
he is ahead again. It slows cheating down; it doesn't make it a losing move.
It is still useful: while the stake is locked, a fault discovered later can still be punished.

### 2. Lower the starting score

If newcomers start at 1,000 instead of 5,000:

| | Reputation | Weight |
|---|---|---|
| Stays | 2,000 | **200** |
| New address | 1,000 | **100** |

Changing identity now *loses* influence, so the best response becomes: stay and earn
your score back honestly. Whitewashing only pays for validators already below 1,000,
whose weight is tiny anyway.

**But it has a price.** An honest newcomer also starts at 1,000: less weight, fewer
rewards at first, so joining the network is less attractive. Start everyone at 0 and
the loophole is gone, but nobody wants to join. In mechanism design, this is the
**participation constraint**: the game must stay worth playing for honest players.

| Starting score | Whitewashing | Honest newcomers |
|---|---|---|
| 5,000 | pays for anyone below 5,000 | welcome |
| 1,000 | pays only below 1,000 | slower start |
| 0 | never pays | nobody joins |

> [!IMPORTANT]
> **Every mechanism has a cost.** There is no perfect rule: the designer's job is to
> choose which cost to accept. In practice, you combine both fixes: a lower starting
> score so that changing identity doesn't pay, and an unbonding period so that
> leaving doesn't erase punishments.

---

## References

- E. Friedman, P. Resnick, *The Social Cost of Cheap Pseudonyms*, Journal of Economics
  & Management Strategy, 2001. The classic paper on whitewashing: when new identities
  are free, newcomers must start with a "dues" period.
- J. R. Douceur, *The Sybil Attack*, IPTPS 2002. Why a decentralized network can't
  tell that two identities belong to the same person.
- Cosmos SDK staking module: unbonding period (21 days by default on Cosmos Hub).
