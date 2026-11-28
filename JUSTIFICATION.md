# JUSTIFICATION — which route, and why

## 1. What was held identical

**What I wrote and what was supplied.** I wrote three functions: `bellman_backup` (Part 2a), `epsilon_greedy` and `q_update` (Part 2b). The shop, the drivers (`run_value_iteration`, `run_q_learning`, the sweep), the scoring (`score_policy`) and the comparison harness (`compare_strategies`) were supplied in `lab07_core.py`, pasted unchanged. `check_bellman_backup` passed all three tests and `check_q_learning` passed all tests; the final cell reported "nothing missing in the notebook itself". These checks test my functions on small cases (including one computed from the shop's own day-by-day rules). They do not prove that the learner reaches a good policy on the full shop; that is what the runs in Parts 3 and 4 measure.

**What was the same for all three routes.**
- Shop: the lecture shop (fee 0) in Part 3, and the same shop with `order_fixed_cost` = 200 tenge in Part 4b and 4c (`SHOP_K`).
- γ = 0.95 (`GAMMA`).
- Scoring rule: `score_policy`, the exact expected discounted return from a starting stock of 5 units in an endless shop. It contains no simulation noise.
- Seeds: `SEEDS = range(10)`, the same ten seeds for the two routes that use randomness.
- Q-learning settings (unchanged defaults): step size alpha / (1 + n / 50) with alpha = 0.5 and half-life 50, ε = 0.2. I did not change them.

**What was not the same.** The routes used different amounts of experience in Parts 3 and 4b: the sweep used 33,000 simulated days (30 episodes of 1,100 days), value iteration used 0 days, and Q-learning used 100,000 days. Part 4c equalised the days between Q-learning and the sweep (see section 3), but the sweep needs at least 2,200 days, so at the 1,000-day budget it used 2,200 days.

## 2. Why each route behaves as it does

**Order-up-to sweep.** The principle is search inside a one-parameter family of policies ("top the shelf up to S"): it finds the best member of that family, which is not necessarily the best policy. At fee 0 the optimal policy is "order up to 4 when stock ≤ 3", which is exactly order-up-to-4, so I expected zero regret, and the run confirmed it (sweep and value iteration both scored 8,460.2; the sweep picked level 4). With a fee, the optimal policy has the form "order only when stock is low, then order up to a higher level" (value iteration gave "order up to 6 when stock ≤ 2" at fee 200), which is outside the family, because order-up-to orders every day the stock is below S and pays the fee each time. So I expected a regret that grows with the fee, and the 4a table showed it: 0.0, 54.3, 352.1, 983.3, 1,896.2 and 2,864.5 tenge for fees 0, 50, 100, 200, 300 and 400. The regret does not shrink with more days either (about 983 from 29,700 to 99,000 days at fee 200), because the limit is the policy family, not the data. The sweep stops applying when the optimal policy lies outside the family, which is the case once the fee is positive. It also needs a simulator, and a simulator already encodes the demand model.

**Value iteration.** The principle is that the Bellman optimality backup is a contraction (factor γ), so repeating it converges to a unique fixed point, and the greedy policy for that fixed point is optimal. I therefore expected an exact optimum with zero sd across runs, and that is what I saw: 8,460.2 tenge at fee 0 (386 sweeps, 25,476 backups) and 6,065.5 tenge at fee 200 (24,882 backups), with 0 days of experience. It stops applying when the transition table P and rewards R are not available, or are wrong, or when the state space is too large to hold the table. Then there is no table to back up.

**Q-learning.** The principle is stochastic approximation: each sampled day nudges one table entry towards a one-step target, and with a decaying step size and every (state, order) pair visited often enough, the table approaches the optimal Q. Because it uses sampled days, I expected a near-optimal but noisy policy, and the run agreed: regret 39.2 at fee 0 and 86.2 at fee 200, with sd 41.5 and 108.2 across seeds. Because ε = 0.2 is fixed, the learner keeps exploring, and the greedy policy is read from the table. More days did not give a monotone improvement (section 3). It stops applying when days are very costly: it needs thousands of days of experience, and a day in a real shop is a day.

## 3. What was measured

**Conditions.** All numbers: endless-shop exact score, γ = 0.95, start stock 5, seeds 0 to 9 (10 seeds), Q-learning with alpha = 0.5, half-life 50, ε = 0.2. Part 3 and Part 4b used 100,000 Q-learning days and 30 sweep episodes. Everything is reproducible by running the notebook top to bottom (results are also in `results.json`). Regret = optimum (value iteration's score) minus a route's score, in tenge.

**Lecture shop (fee 0), 10 seeds, 100,000 days for Q-learning.**

| Route | Score mean | sd | Min | Max | Regret mean | Env steps | Backups |
|---|---|---|---|---|---|---|---|
| Order-up-to sweep | 8,460.2 | 0.0 | 8,460.2 | 8,460.2 | 0.0 | 33,000 | 0 |
| Value iteration | 8,460.2 | 0.0 | 8,460.2 | 8,460.2 | 0.0 | 0 | 25,476 |
| Q-learning | 8,421.0 | 41.5 | 8,341.5 | 8,460.2 | 39.2 | 100,000 | 100,000 |

**Fee K = 200 tenge, 10 seeds, 100,000 days for Q-learning.**

| Route | Score mean | sd | Min | Max | Regret mean | Env steps | Backups | sec/run |
|---|---|---|---|---|---|---|---|---|
| Order-up-to sweep | 5,082.2 | 0.0 | 5,082.2 | 5,082.2 | 983.3 | 33,000 | 0 | 0.68 |
| Value iteration | 6,065.5 | 0.0 | 6,065.5 | 6,065.5 | 0.0 | 0 | 24,882 | 0.03 |
| Q-learning | 5,979.3 | 108.2 | 5,691.6 | 6,044.3 | 86.2 | 100,000 | 100,000 | 4.56 |

**Why K = 200.** In the 4a table (value iteration vs the best order-up-to rule, endless shop), fee 200 gives a regret of 983.3 against an optimum of 6,065.5 (about 16%), so the sweep loses clearly while the score stays positive. A fee of 100 (regret 352.1) loses less clearly. 200 tenge also equals one unit's margin, so it is a plausible real cost.

**Same days for Q-learning and the sweep (fee 200, 10 seeds).**

| Days | Q-learning regret mean | sd | max | Sweep days used | Sweep regret mean | max |
|---|---|---|---|---|---|---|
| 1,000 | 641.8 | 355.3 | 1,424.8 | 2,200 | 1,004.2 | 1,192.5 |
| 3,000 | 351.4 | 221.3 | 747.6 | 2,200 | 1,004.2 | 1,192.5 |
| 10,000 | 204.6 | 203.2 | 687.3 | 9,900 | 1,004.2 | 1,192.5 |
| 30,000 | 46.2 | 40.5 | 135.5 | 29,700 | 983.3 | 983.3 |
| 100,000 | 86.2 | 108.2 | 373.9 | 99,000 | 983.3 | 983.3 |

Q-learning's mean regret was below the sweep's at every budget. But more days did not mean a better policy: the mean regret fell until 30,000 days (46.2) and was higher at 100,000 days (86.2), with a larger sd.

**Why regret, and why the same seeds.** With a fee the scores can fall below zero, and a percentage of a negative number means nothing, so regret in tenge is the comparable quantity. The same ten seeds for every randomised route mean that differences come from the method, not from different random draws, and the spread across seeds (sd, min, max) tells how far one run can be trusted.

## 4. The choice, and what would reverse it

**Recommendation.** For a shop manager who knows the demand distribution (so that the transition table P and the rewards can be written down or estimated from past sales), I recommend **value iteration**. It gave the exact optimum with no days of experience: regret 0.0 at both fees, against 983.3 for the sweep and 86.2 for Q-learning (mean of 10 seeds) at fee 200, and it ran in 0.03 sec against 4.56 sec for Q-learning. For a manager who has only the days that have passed, Q-learning is the only route that can improve beyond the sweep, but its days are not free: it needs thousands of days (at 1,000 days its mean regret was 641.8, with a worst seed of 1,424.8, which is worse than the sweep's worst, 1,192.5), and in a real shop a day is a day (1,000 days is about 2.7 years; the README puts 100,000 days at about 274 years). In practice such a manager would first estimate the demand from sales history and then run value iteration on that estimate.

**What would reverse it.**
- **No fee (or a very small one).** At fee 0 the sweep reached the optimum (regret 0.0) with no table, so the simplest route is enough; value iteration's extra requirement (a model) buys nothing there.
- **No model and no simulator.** Then value iteration and the sweep are not available, and Q-learning (or collecting data to estimate a model) is the only option.
- **Table too large.** If the number of states or orders made the table too big to hold, value iteration would stop being usable and a sample-based route would be chosen.
- **Budget in days.** Only with a budget of about 30,000 simulated days or more did Q-learning's regret become small and its worst seed (135.5) clearly better than the sweep's (983.3); with less than that, a single run is risky.

## 5. What this comparison cannot settle

- **One shop, two fees.** Everything is on one synthetic shop (capacity 10, one demand distribution) at fees 0 and 200 for the three-route comparison; the fee range in 4a compares only value iteration and the sweep. I did not vary demand, capacity or γ.
- **Ten seeds and one learner setting.** Q-learning used alpha = 0.5, half-life 50 and ε = 0.2 throughout. A different step size or ε could change its ranking and its non-monotone behaviour with days; I did not test this.
- **Differences smaller than the spread.** Q-learning at 30,000 days (46.2) against 100,000 days (86.2) differs by an amount comparable to the sd across seeds (40.5 and 108.2), so I do not treat the rise as a finding, only as a warning that more days does not guarantee a better policy. At the 1,000-day budget the difference between Q-learning (641.8, sd 355.3) and the sweep (1,004.2) is also not clear, since the worst Q-learning seed was worse than the worst sweep seed. At fee 200 with 100,000 days, the gap between Q-learning (86.2) and the sweep (983.3) is far larger than the spread, so I trust that one.
- **The sweep's sd of 0.0.** It picked level 4 for all ten seeds at 33,000 days, but at smaller budgets its mean regret (1,004.2) and max (1,192.5) were higher than 983.3, which suggests that some seeds picked another level. I did not print which.
- **Value iteration's optimality is only as good as the table.** It is optimal for this simulator; if the table did not match a real shop's demand, its advantage would shrink.

This tempers section 4: the strong claims are "value iteration is exact when the model is known" and "the sweep loses clearly once there is a fee"; the claim about Q-learning's usefulness at small budgets is weak.

## 6. AI-use declaration

I used Claude (Anthropic's chat assistant) during this assignment. It helped me to (1) plan the order of work (fork, commit DECOMPOSITION.md first, then the notebook); (2) draft DECOMPOSITION.md, which I read and committed before opening the notebook; (3) write `bellman_backup`, `epsilon_greedy` and `q_update`, with explanations of the equations; (4) point out which numbers to note from each output; and (5) draft this document from the numbers my notebook printed. I ran every cell myself, and every number quoted above comes from my own notebook outputs and `results.json`. I checked the principles cited in section 2 (contraction of the Bellman backup, stochastic approximation for Q-learning, the limit of the order-up-to family) against the notebook text and my own runs.
