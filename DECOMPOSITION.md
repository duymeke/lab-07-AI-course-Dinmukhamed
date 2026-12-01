# DECOMPOSITION

The task: get an ordering policy for the shop in three ways (order-up-to sweep, value iteration,
Q-learning), score all three the same way, change one thing about the shop, and say which way I
would recommend.

## 1. The subproblems

I split the task into six parts.

1. **The shop and the score.** The shop itself (stock levels, which orders fit, demand, prices,
   delivery fee) and one rule for scoring any policy: its expected discounted return from the
   starting stock, γ = 0.95. Regret = best possible score − this score. This part is given to me,
   but I list it because everything else uses it.
2. **Sweep.** Try every "order up to S" level in the simulator and keep the one with the best
   average return.
3. **Value iteration.** Use the transition table P and rewards R, repeat the Bellman backup until
   the values stop changing, take the best action in each state.
4. **Q-learning.** Learn from days in the shop only (stock, order, reward, next stock), with
   ε-greedy choices and the Q-learning update, then take the best action in each state.
5. **Comparison.** Score the three policies with the rule from part 1, on the same shop, same γ,
   same ten seeds. Look at regret, its spread over seeds, and how many days / backups each used.
6. **What-if and choice.** Repeat part 5 with a delivery fee and with the same number of days for
   the sweep and Q-learning, then write the recommendation.

**Is anything missing or doubled?** Each piece of the task sentence goes to one part: three routes
→ 2, 3, 4; one scoring rule → 1 and 5; change a condition → 6; recommend → 6. The routes only
*make* policies; none of them scores itself. Scoring happens only in part 5.

**Why not fewer parts?** I could put the three routes into one part, but they need different
things (a simulator, a model, only experience), and that difference is the point of the lab, so I
keep them apart.

## 2. Inputs, outputs and data flow

n = number of stock levels, m = number of possible orders.

- **Part 1** in: shop settings. Out: `P` (m × n × n, probability of next stock), `R` (n × m,
  expected reward), `mask` (n × m, True if the order fits), a simulator, and `score(policy)` in
  tenge.
- **Part 2** in: simulator, γ, number of episodes, seed. Out: the best level S as a policy (n × m).
- **Part 3** in: `P`, `R`, `mask`, γ. Out: values `V` (n), `Q` (n × m), the greedy policy, number
  of sweeps.
- **Part 4** in: simulator, `mask`, γ, number of days, seed, α = 0.5 (halving after 50 visits),
  ε = 0.2. Out: `Q` (n × m) and the greedy policy.
- **Part 5** in: the three policies, `score`, ten seeds. Out: a table of regret (mean, sd, min,
  max), days, backups, time for each route.
- **Part 6** in: tables from part 5 for the new conditions. Out: the written choice.

Flow: part 1 → (simulator to 2 and 4, `P`/`R` to 3) → three policies → part 5 → part 6. For the
what-if I change only the fee in part 1 or the day budget in parts 2 and 4, and run the rest again.

**When something goes wrong:**
- value iteration does not settle, or returns a wrong shape → stop with an error, don't use it;
- Q-learning must never pick an order that doesn't fit (the mask stops it); a bad policy just shows
  up as high regret;
- the sweep can pick the wrong level because of noise; I report that instead of fixing it;
- if two routes differ by less than the spread over seeds, I don't call it a difference.

## 3. Constraints, assumptions and why this split

**Constraints.** The sweep may only simulate. Value iteration may use `P` and `R`, but no days.
Q-learning may only use days, never `P` or `R`. All three get the same shop, γ, score and seeds;
the number of days is *not* the same, and I report it. Every policy may only choose orders that
fit. In the write-up I only quote numbers my notebook printed.

**Assumptions.**
- Demand is the same every day and does not depend on yesterday (matters for all routes).
- The shop never closes: cutting an episode at 100 days is not an end, so the next stock still has
  value (matters for Q-learning and for the score).
- γ < 1, so the return is finite and value iteration converges.
- `P` and `R` are the true shop.
- Ten seeds are enough to see real differences.

**Why this split.** It follows what each route is allowed to know, and it keeps the scoring in one
place, so all routes are judged by exactly the same rule.

**Split I rejected.** One block per route that does everything: build, run and score. I rejected
it because then each route would score itself, maybe in a different way (simulated return for one,
exact value for another), and the comparison would be unfair.

**Most dangerous assumption.** That `P` and `R` match the real shop. If they don't, value
iteration's "best" policy isn't the best, the regret of every route is measured against the wrong
number, and only the two routes that learn from real days would still be right.
