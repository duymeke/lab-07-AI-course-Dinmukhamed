# JUSTIFICATION — which route, and why

All numbers below were printed by my notebook (`lab07_three_routes.ipynb`) and are also in
`results.json`. Unless I say otherwise: γ = 0.95, score = exact expected discounted return from
starting stock 5 in the endless shop, ten seeds (0–9), sweep = 30 episodes of 100 days per level
(33,000 days), Q-learning = 100,000 days with α = 0.5 halving after 50 visits of a pair, ε = 0.2.
I did not change α, the half-life or ε.

## 1. What was held identical

**What I wrote and what was supplied.** I wrote value iteration's backup (`bellman_backup`) and
Q-learning's choice (`epsilon_greedy`) and update (`q_update`). The shop, the simulator, the
sweep, the drivers and the scoring were supplied.

**Checks.** `check_bellman_backup` passed all three tests (v = 0 gives R; constant v gives
R + γ·c, so I sum over the next state; a lumpy v matches the average over demand computed from
`day_outcome`). `check_q_learning` passed (ε = 0 picks the best legal order, ε = 1 only legal
orders and spread out, ε = 0.2 picks the greedy one 80–93 % of the time, the update moves
Q(2, 1) from 10 to 18.7 and touches nothing else). What the checks do *not* test: that value
iteration converges on the whole shop or that Q-learning learns a good policy. Those I see only
in the results below (value iteration stopped after 386 sweeps; Q-learning seed 0 reached
regret 0.0).

**Held the same for all three routes:** the shop (`SHOP`, and `SHOP_K` with K = 200 in Part 4),
γ = `GAMMA` = 0.95, the scoring rule `score_policy`, and the seeds `SEEDS = (0..9)`. All of
this is set once in the notebook and passed to `compare_strategies`.

**Not the same:** what each route may use, and how much. Value iteration used 0 days but the
full table P, R. The sweep used 33,000 simulated days, Q-learning 100,000 days. In Part 4c I
gave both the same budget, except that the sweep needs at least 2,200 days, so at 1,000 and
3,000 days it actually used 2,200 (more than Q-learning at 1,000).

## 2. Why each route behaves as it does

**Order-up-to sweep: direct search in a small class of policies.** It tries 11 rules
"order up to S every day" and keeps the best simulated mean. Because the class is tiny and each
level gets 3,000 days, the noise is small: all ten seeds picked S = 4 in both shops (sd 0.0).
*Where it stops working:* when the best policy is not in the class. With a delivery fee the
optimum is an (s, S) rule ("wait until stock ≤ s, then order up to S"), which the sweep cannot
express. The principle predicts a regret that does **not** go down with more days, because it
is bias, not noise. Part 4c confirmed this: the sweep's regret was 1,004.2 at 2,200 days and
stayed at 983.3 at 29,700 and 99,000 days.

**Value iteration: the Bellman optimality equation as a contraction.** Each backup replaces
V(s) with max_a [R(s, a) + γ Σ P(s′|s, a) V(s′)]. This map shrinks the error by a factor γ each
sweep, so it converges to the unique optimal values. With γ = 0.95 and tolerance 1e-6 this took
386 sweeps (25,476 backups, 0.03 s) in the lecture shop. Its policy is optimal *for the model it
is given*, which is why its regret is 0 by definition. *Where it stops working:* when there is no
model (P, R unknown), or when the model is wrong (then it is optimal for the wrong shop), or when
the state space is too large for a table.

**Q-learning: sample-based (stochastic) approximation of the same Bellman equation.** Each day
it moves Q(s, a) a step α toward r + γ max Q(s′, ·). It is off-policy: it learns the greedy
policy while acting ε-greedily. It needs every (s, a) to be tried many times and a step size
that shrinks. The principle predicts that it can reach the optimum in any shop (it is not
limited to a class), but slowly and with noise, since every update uses one random day. That is
what I saw: at K = 0 it averaged regret 39.2 (sd 41.5) after 100,000 days, while the sweep had
0.0; at K = 200 it beat the sweep at every budget. *Where it stops working:* when days are
expensive or few (at 1,000 days its regret was 641.8, sd 355.3, worst seed 1,424.8), and its
final policy can flip between nearly equal actions, so more days do not always help (30,000 days:
46.2; 100,000 days: 86.2, within the spread).

## 3. What was measured

**Lecture shop, K = 0** (10 seeds; days as stated):

| route | regret mean | sd | worst score | days | backups | s/run |
|---|---|---|---|---|---|---|
| sweep | 0.0 | 0.0 | 8,460.2 | 33,000 | 0 | 0.71 |
| value iteration | 0.0 | – | 8,460.2 | 0 | 25,476 | 0.04 |
| Q-learning | 39.2 | 41.5 | 8,341.5 | 100,000 | 100,000 | 5.03 |

Optimum 8,460.2 tenge; value iteration's policy "order up to 4 when stock ≤ 3", the same as
the sweep's level 4.

**Shop with fee K = 200** (10 seeds):

| route | regret mean | sd | worst score | days | backups | s/run |
|---|---|---|---|---|---|---|
| sweep | 983.3 | 0.0 | 5,082.2 | 33,000 | 0 | 0.67 |
| value iteration | 0.0 | – | 6,065.5 | 0 | 24,882 | 0.03 |
| Q-learning | 86.2 | 108.2 | 5,691.6 | 100,000 | 100,000 | 5.32 |

Optimum 6,065.5 tenge; value iteration's policy "order up to 6 when stock ≤ 2".

**Same days, K = 200** (10 seeds): Q-learning regret mean 641.8 / 351.4 / 204.6 / 46.2 / 86.2
at 1,000 / 3,000 / 10,000 / 30,000 / 100,000 days; the sweep 1,004.2 (2,200 days), 1,004.2
(2,200), 1,004.2 (9,900), 983.3 (29,700), 983.3 (99,000). Q-learning's mean regret was lower
at every budget.

**Why K = 200.** In Part 4a the sweep's regret was 54.3 at K = 50 (about the size of
Q-learning's seed spread at K = 0, so not a clear effect), 352.1 at K = 100 and 983.3 at K = 200.
I chose 200 because the sweep's regret is then far larger than any seed spread, and the shop is
still clearly profitable (optimum 6,065.5), unlike K = 300–400.

**Why regret and not score.** The optimum is different in each shop (8,460.2 vs 6,065.5), so
raw scores cannot be compared across shops; regret measures every route against the best
possible policy for that same shop, and it stays meaningful when scores get small or negative.

**Why the same seeds.** With the same seeds, every route faces the same demand streams, so a
difference between routes comes from the route, not from luck in the demand. Everything is
reproducible by re-running the notebook top to bottom.

## 4. The choice, and what would reverse it

**Recommendation: value iteration, for a shop manager who knows (or can estimate) the demand
distribution.** That is the typical small shop: prices and costs are known, and daily sales
records give the demand probabilities. From that, P and R can be written down, and value
iteration gives the exact optimum (regret 0.0 in both shops) with no days of experience at all,
in 0.03 s.

**Against the alternatives:**
- *Sweep:* equally good at K = 0 (regret 0.0), but at K = 200 it loses 983.3 tenge of
  discounted return (about 16 % of the optimum 6,065.5), and more days do not fix it.
- *Q-learning:* at K = 200 it loses 86.2 on average and up to 373.9 on the worst seed, and it
  needs 100,000 days. For a real shop one day of experience is one real day of trading:
  100,000 days is about 274 years, and even the 30,000-day budget (regret 46.2) is over 80 years.
  In practice it could only be trained in a simulator, and anyone who can build a simulator of
  this shop already has the model that value iteration needs.

**Conditions that would reverse the choice:**
- *No model can be written down* (demand depends on things the manager cannot describe, or the
  shop is too complicated for a table), but a simulator or a lot of cheap experience exists →
  Q-learning, given at least ~30,000 days.
- *No delivery fee (K = 0) and only a simulator* → the sweep: it matched the optimum with
  regret 0.0 and sd 0.0 using 33,000 days, fewer than Q-learning, and it gives a simple rule
  that is easy to explain to staff.
- *The state space becomes too large for a table* (many products, long lead times) → neither
  tabular value iteration nor tabular Q-learning; that needs approximation, which I did not test.

## 5. What this comparison cannot settle

- **One shop, two fees.** I tested only the lecture shop with K = 0 and K = 200 (plus the
  sweep-only table for K = 0–400 in 4a). Other capacities, demand shapes or prices could change
  the ranking between the sweep and Q-learning.
- **Ten seeds.** Some differences are smaller than the spread: at K = 0 Q-learning's regret 39.2
  vs. the sweep's 0.0 is about one sd (41.5), and several Q-learning seeds reached the optimum
  (best score 8,460.2). Q-learning at 30,000 days (46.2, sd 40.5) vs. 100,000 days (86.2,
  sd 108.2) is also within the spread, so I do not claim that fewer days are better.
- **Learner settings not varied.** I used only α = 0.5, half-life 50, ε = 0.2. A decaying ε or
  another step size could make Q-learning more stable; I did not measure this.
- **The model is assumed correct.** Value iteration's advantage depends on P and R being the
  true shop. Here the shop *is* the model, so this is guaranteed; in a real shop the demand
  would be estimated from limited sales data, and I did not test how much a wrong estimate
  costs.

**Next step to make it more reliable:** estimate the demand from, say, 100–365 simulated days,
run value iteration on that estimated model and score its policy on the true shop. That would
show directly whether "estimate a model, then plan" beats Q-learning for the same number of
days, which is the claim my recommendation really rests on. Until then, the recommendation in
§4 is strongest for a manager whose demand distribution is well known.

## 6. AI-use declaration

I used Claude (Anthropic), an AI assistant, during this whole assignment.

- **DECOMPOSITION.md:** the text was written by Claude from the task description. I read it,
  asked for a simpler version, checked that it matched the task and committed it before opening
  the notebook.
- **Notebook:** Claude wrote the code of the three functions I had to write (`bellman_backup`,
  `epsilon_greedy`, `q_update`) and explained what each line does. Claude suggested the fee
  K = 200 from the Part 4a table. I ran every cell in Colab myself, fixed a mistake I made
  in the fee cell, re-ran the whole notebook top to bottom after the runtime restarted, and
  uploaded the notebook and `results.json`.
- **JUSTIFICATION.md:** the text was written by Claude, using only the numbers my notebook printed,
  which I sent to it, and which are in `results.json`.

All numbers in this document come from my own notebook run. I have read the explanations of the
principles (Bellman backup as a contraction, off-policy Q-learning, bias of a restricted policy
class versus noise) and I can explain them.
