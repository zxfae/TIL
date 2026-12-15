# Who really protects Arbitrum? A game theory analysis

`game theory` · `inspection game` · `mixed strategy` · `indifference` · `volunteer's dilemma` · `optimistic rollups`

> [!IMPORTANT]
> **TL;DR**: on Arbitrum, a single honest party acting with a bond is enough to beat a cheater.
> Everything therefore rests on one question: will there always be someone to act? Game theory
> answers with two traps: the bond does not reduce cheating, and the more watchers there are, the
> more each one counts on the others.

---

Arbitrum is an "optimistic rollup": someone publishes the state of the chain by posting a bond,
and anyone has about a week to challenge it. If nobody challenges, the state is accepted. That is
the mechanism I wanted to study with game theory.

I started by modeling the situation as a matrix.

The setup:

There are 2 players: the publisher and the watcher.

- the publisher can be honest or cheat;
- the watcher can verify (at a cost) or sleep.

If the publisher cheats and gets caught, they lose their bond, and the watcher collects a reward.

The numbers:

- the theft: €100 (what the publisher gains by cheating without getting caught);
- the bond: €50 (what they lose if caught);
- the cost of verifying: €10 (paid by the watcher every time they verify);
- the reward: €30 (collected by the watcher when they catch a cheater).

Normal behavior is the zero point: an honest publisher neither gains nor loses anything, and
neither does a watcher who sleeps.

The matrix (publisher payoff, watcher payoff):

| Publisher \ Watcher | Verify | Sleep |
|---|---|---|
| **Honest** | (0, −10) | (0, 0) |
| **Cheat** | (−50, 20) | (100, 0) |

Concretely, follow the choices one at a time:

1. If the watcher sleeps, the publisher gets €100 by cheating instead of €0 by being honest, so they cheat.
2. If the publisher cheats, the watcher gets €20 by verifying (€30 reward minus €10 cost) instead of €0 by sleeping, so they verify.
3. If the watcher verifies, the publisher loses €50 by cheating (their bond) instead of €0 by being honest, so they stay honest.
4. If the publisher is honest, the watcher loses €10 by verifying for nothing instead of €0 by sleeping, so they sleep.

So we are stuck in an endless loop:

Sleep → Cheat → Verify → Honest → Sleep…

No cell is stable: whatever the situation, one of the two players wants to switch. So there is no
pure Nash equilibrium, meaning no cell where nobody gains by switching alone.

I had met this loop before: it is the family of "cat and mouse" games.

| Game | The one who wants to match | The one who wants to avoid |
|---|---|---|
| Penalty kick | the goalkeeper | the shooter |
| Police and fugitive | the police | the fugitive |
| Holmes and Moriarty | Moriarty | Holmes |
| Arbitrum | the watcher | the cheating publisher |

The solution is the same as in the penalty kick: be unpredictable.

## The mix: how often should the watcher verify?

We are looking for the verification frequency that makes cheating pointless, that is, one that
leaves the cheater with **€0 on average**, the same as honesty. This is the **indifference** method.

First try, the watcher verifies **1 time in 2**:

```
0.5 × (−50) + 0.5 × 100 = −25 + 50 = +€25
```

The cheater still makes €25 on average: not enough.

Second try, **2 times in 3**:

```
2/3 × (−50) + 1/3 × 100 = −33.33 + 33.33 = €0
```

Cheating no longer pays: the threshold is found.

Same reasoning on the other side: the publisher cheats just enough that the watcher no longer
prefers verifying or sleeping. With cheating **1 time in 3**:

```
verify: 1/3 × 20 + 2/3 × (−10) = €0
sleep:  €0
```

So the equilibrium is: **the watcher verifies 2 times in 3, the publisher cheats 1 time in 3.**

I had my engine, `equilibre-core`, check it, with a counter-test to make sure it does not say yes
to everything:

```rust
// game: the matrix above (rows: publisher, columns: watcher)
pure_nash(&game) // []: no pure equilibrium

// publisher: honest 2/3, cheat 1/3; watcher: verify 2/3, sleep 1/3
is_mixed_equilibrium(&game, &[2./3., 1./3.], &[2./3., 1./3.]) // true

// counter-test: the watcher only verifies 1 time in 2
is_mixed_equilibrium(&game, &[2./3., 1./3.], &[0.5, 0.5]) // false
```

## In general

Numbers only prove one case. With letters, the same calculation gives two rules.

One ingredient is missing. In my matrix, the watcher loses nothing if the publisher cheats while
they sleep: their payoff is 0. But if they have money of their own on the chain, they lose their
share of the theft. Let's call that number the **stake**.

```
verification frequency = theft / (theft + bond)
cheating frequency     = cost / (reward + stake)
```

I found the first one by comparing two calculations: 100 / (100 + 50) = 2/3, and
100 / (100 + 900) = 1/10. For the second, with a zero stake: 10 / (30 + 0) = 1/3.

## The paradox

Look closely at the two formulas: **each player is set by the other's numbers.**

- The verification frequency depends only on the publisher (theft and bond).
- The cheating frequency depends only on the watcher (cost, reward, stake).

Counter-intuitive consequences:

1. **In this model, raising the bond does not reduce cheating.** It only reduces the monitoring
   needed: with a €900 bond, verifying 1 time in 10 is enough.
2. **What brings cheating down is a watcher with something to lose.** If the €100 stolen is their
   own, cheating drops from 1 in 3 to 1 in 13 (10 / (30 + 100) = 1/13). My engine confirms this too.

Careful: this is a result **of the mixed model**. In reality, the bond plays other roles: the
Arbitrum docs justify it mainly as a way to make delay attacks and spam expensive.

## What about Arbitrum? The real numbers

On Arbitrum One, with the BoLD dispute protocol, the challenge window lasts 6.4 days.

An important point first: as long as **a single** honest party acts, that is, puts a bond on the
correct state, the cheater is bound to lose the dispute. They cannot steal, only **delay** the
chain (up to 14 days in the worst case). Being online is not enough: a "watchtower" node raises
the alarm, but takes no onchain action and commits no funds. The "theft" in my matrix is therefore
the scenario where **nobody acts with a bond**.

My toy numbers against reality:

| In my matrix | Toy | Arbitrum One |
|---|---|---|
| Bond | €50 | 3,600 ETH (about $9M at the price used in the docs) |
| Possible theft (if nobody acts) | €100 | about $2.4B in the bridge (DefiLlama, December 12, 2026) |
| Cost | €10 | watching: almost nothing; acting: thousands of ETH locked |
| Reward | €30 | small: a proposed 1% bounty |
| Stake | €0 | the money you have on the chain yourself |

The details:

- **Acting**: posting the correct state with 3,600 ETH (alone or pooled), then sub-challenge
  bonds (555 ETH at the "big-step" level, 79 ETH at the "small-step" level; the FAQ mentions
  1,110 ETH for a full dispute). They are refunded, but locked during the dispute.
- **Costs**: about $2.50 of offchain compute, not refunded; gas reimbursement by the Foundation
  is planned, through a procedure to be published.
- **The bounty**: 1% of the confiscated funds (about 36 ETH out of 3,600), for those who posted a
  sub-challenge bond, only if their assertion is confirmed, proportional to their deposit,
  computed offchain and then voted by the DAO.
- **The bridge**: $3.4B in the docs in October 2024, about $2.4B in December 2026. This number
  moves every day.

My first formula gives:

```
theft / (theft + bond) ≈ 2.4 billion / (2.4 billion + 9 million) ≈ 99.6%
```

So monitoring has to be **permanent**. Good news: simply watching costs almost nothing (a node that
raises the alarm). What costs is **acting**: the bottleneck is not attention, it is the
**capital locked** in bonds.

## The surprise: the confiscated bond does not go to the watcher

When a cheater loses, their bond goes to the **DAO treasury**, not to whoever caught them. Only a
1% bounty is proposed. The reward is therefore small compared to the stake, and my second formula
almost loses a lever:

```
cheating = cost / (reward + stake) ≈ cost / stake
```

Everything rests on the **stake**: the money the watcher has on the chain themselves.

This is not a mistake, it is a choice, for two reasons:

1. **Avoiding a race.** If 3,600 ETH went to the first challenger, watchers would fight to be
   first (gas auctions, bots) instead of protecting the chain.
2. **Avoiding self-challenge.** If the bond went to the watcher, the cheater could challenge
   themselves from another address: they would lose their bond on one side and get it back on the
   other. Cheating would cost nothing. The docs mention this kind of perverse strategy, where the
   attacker posts the "honest" bonds themselves.

The rule of thumb: **a reward the cheater can collect themselves is no longer a punishment.**

So Arbitrum keeps the "reward" lever very weak and relies mostly on the "stake" lever. That is
Arbitrum's security assumption: **at least one honest party is always there to act.** And my
model says who has a reason to be that party: those with a lot of money on the chain (exchanges,
protocols, the Arbitrum Foundation). They do not act for a reward, but to avoid being robbed.

## What if there are several? The volunteer's dilemma

My model has only **one** watcher. In reality there are many, and that is where the assumption
"at least one honest party acts" can break.

Two watchers, Alice and Bob, each have **€100** on the chain. Watching, and acting if needed by
locking a bond, costs **€10**. A **single** watcher is enough for nobody to be robbed. If nobody
watches, the cheater gets through and each of them loses their €100.

| Alice \ Bob | Watch | Sleep |
|---|---|---|
| **Watch** | (−10, −10) | (−10, 0) |
| **Sleep** | (0, −10) | (−100, −100) |

Each one does the opposite of the other:

1. If Bob watches, Alice gets €0 by sleeping instead of −€10: she sleeps (free rider).
2. If Bob sleeps, Alice loses €10 by watching instead of €100: she watches.

This time there are **two** stable cells: "Alice watches, Bob sleeps" and the reverse. The problem
is no longer the absence of an equilibrium, it is **which one**: each prefers the one where the
other pays. And if they do not talk to each other, they may both end up sleeping.

Without coordination, each one mixes. If Bob sleeps **1 time in 10**, Alice, if she sleeps, loses
on average:

```
(1/10) × (−100) + (9/10) × 0 = −€10
```

The same as watching: she is indifferent. At equilibrium, **each sleeps 1 time in 10**, and both
sleep at the same time 1/10 × 1/10 = **1%** of the time.

My engine confirms it:

```rust
// rows: Alice, columns: Bob; each mix: [watch, sleep]
pure_nash(&game) // [(0, 1), (1, 0)]: two pure equilibria

// each sleeps 1 time in 10
is_mixed_equilibrium(&game, &[0.9, 0.1], &[0.9, 0.1]) // true

// counter-test: each sleeps 1 time in 2
is_mixed_equilibrium(&game, &[0.5, 0.5], &[0.5, 0.5]) // false
```

**The trap: the more watchers, the worse it gets.** With N watchers, each one stays indifferent
when the N − 1 others all sleep together 1 time in 10 (the same calculation as with two:
−€10 = probability that all the others sleep × (−€100)). Calculated by hand (my engine only
handles 2 players for now):

| Watchers | Each sleeps… | Nobody watches |
|---|---|---|
| 2 | 10% of the time | 1% |
| 3 | 32% of the time | 3.2% |
| 10 | 77% of the time | 7.7% |
| 100 | 98% of the time | 9.8% |

The more eyes, the more each one relies on the others, and they all relax a little too much: the
risk that **nobody** watches climbs toward 10%. It is the bystander effect: the more witnesses to
an accident, the less likely each one is to call for help.

The fix: **appoint a volunteer**, someone who acts no matter what. The game then settles on a pure
equilibrium, and the risk disappears. On Arbitrum's side, the service fee page states that the
Foundation runs its own proposer node, with funds allocated by the DAO (which can revoke it),
**without earning service fees**: it is run as a public good. (The dispute economics page still
describes it in the future tense, as a plan.) This unpaid node plays exactly the role of the
appointed volunteer. Service fees (about 3 to 4% per year, after KYC) are there to incentivize
the other proposers.

My result matches the research cited by Arbitrum, "Incentive Schemes for Rollup Validators":
without incentives for honest parties, there is no pure equilibrium, only a mixed one; a pure
equilibrium appears if checking is rewarded. This is the "verifier's dilemma", and the docs
mention future "attention challenges" to address it.

One point works in BoLD's favor: claims are about the history of the chain, not about an address.
Honest parties who do not know each other can therefore cooperate without talking, and any of
them can take over an abandoned challenge. That softens the dilemma without removing it: someone
still has to act, with the necessary capital.

## Limits

- The matrix numbers are toys: the model shows a structure, not a real probability of attack.
- My model is played in a single move, with both players choosing at the same time. The real
  dispute is sequential: a bisection over three nested levels (up to 2^26 blocks, then 2^19 big
  steps, then 2^23 small steps), which splits the disagreement in two until it finds the single
  disputed instruction. By my count, that is on the order of 26 + 19 + 23 ≈ 68 bisection moves in
  the worst case (the docs do not give this total), with incomplete information. The
  next step would be a sequential game, solved backward from the end.
- The real BoLD game, when an honest party acts, is a war of attrition over delay, not a theft:
  according to the docs, the attacker spends $6.46 for every $1 spent by the defender. I did not
  model it.
- 3,600 ETH is a lot: honest parties can pool their funds to post the bond together, which raises
  the same question (who puts up the money?).
- An active honest publisher earns service fees (about 3 to 4% per year on their bond): in the
  real matrix, honesty pays a little more than 0.
- Outside the game: a 12-member Security Council can act in an emergency with 9 signatures out of
  12 (it has done so before, for example in October 2025 to fix a bug). My model does not include it.

## Takeaways

In a cat and mouse game, you do not set a player's behavior with their own parameters: you set it
with the other player's. To reduce cheating, punishing the cheater harder is not enough: you need
watchers with something to lose. And watch the reward: if the cheater can collect it themselves,
it protects nothing. Finally, "many watchers" does not mean "at least one who acts": without an
appointed volunteer, everyone waits for someone else to do it.

Sources:
[BoLD: a technical deep dive](https://docs.arbitrum.io/bold/concepts/bold-technical-deep-dive),
[BoLD economics of disputes](https://docs.arbitrum.io/how-arbitrum-works/bold/bold-economics-of-disputes),
[BoLD FAQ](https://docs.arbitrum.io/how-arbitrum-works/bold/bold-faq),
[Reimbursing challenge bonds](https://docs.arbitrum.foundation/arbitrum-bold-economics/bold-reimbursing-challenge-bonds),
[Reimbursing service fees](https://docs.arbitrum.foundation/arbitrum-bold-economics/bold-reimbursing-service-fees),
[Incentive Schemes for Rollup Validators](https://arxiv.org/abs/2308.02880),
[Security Council Emergency Action, October 2025](https://forum.arbitrum.foundation/t/security-council-emergency-action-10-13-2025/30093),
[DefiLlama: Arbitrum Bridge](https://defillama.com/protocol/arbitrum-foundation) (value as of December 12, 2026).
