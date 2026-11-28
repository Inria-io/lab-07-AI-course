# DECOMPOSITION — the task in named parts, before any code

## 1. The subproblems

The task is to obtain an ordering policy for the shop by three routes (order-up-to sweep, value iteration, Q-learning), score all three by one rule, change one condition of the shop, and recommend one route in writing. I split it into seven subproblems.

| # | Subproblem | What it does |
|---|------------|--------------|
| S1 | Shop and scoring rule | Defines the shop (states, orders, demand, prices, delivery fee, γ = 0.95) and `score_policy`, the exact expected discounted return of a policy from a starting stock of 5 units in an endless shop. Every route is judged by this one function. |
| S2 | Order-up-to sweep | Simulates the shop for each candidate level S and keeps the best "top the shelf up to S" rule it tried. Needs only the ability to simulate. |
| S3 | Value iteration | Repeats the Bellman optimality backup over the transition table P and rewards R until V settles, then reads off the greedy policy. Needs a model. |
| S4 | Q-learning | Learns Q(s, a) from sampled days only: ε-greedy action choice, one-step update, no model. |
| S5 | Three-route comparison | Runs S2-S4 on the lecture shop with the same γ, the same scoring rule (S1) and the same ten seeds for the randomised routes, and reports score, regret, env steps, backups and sec/run. |
| S6 | Changed-condition experiment | Chooses a delivery fee K > 0, repeats the comparison there, and gives Q-learning and the sweep the same budget of days (1,000 to 100,000) to see how the answer depends on the budget. |
| S7 | Written justification | Recommends one route for a stated kind of shop manager, argued from measurements and from the principles under each route, with reversal conditions and the limits of the comparison. |

**Overlap and completeness.** Each subproblem owns exactly one kind of work: S1 defines the problem and the measuring stick, S2-S4 each produce one policy, S5-S6 run comparisons, S7 writes. No route computes its own score, and the comparisons do not implement any route. A reader can check completeness by going through the README: the shop, the scoring rule, the three routes, the ten-seed comparison, the fee change, the budget study and the write-up each map to exactly one subproblem, and nothing in the README is left over.

**Smaller set?** S5 and S6 could be merged into one "comparison" step, since S6 reruns S5 under a changed shop. I keep them apart because they answer different questions: S5 asks which route is best on the given shop, S6 asks how that answer changes when a condition changes and when the number of days is limited.

## 2. Inputs, outputs and data flow

| # | Inputs | Outputs |
|---|--------|---------|
| S1 | Shop parameters: prices, demand distribution, `order_fixed_cost` (float), γ (float), start stock (int); a policy `pi` (array of length n_states, int orders) | Transition table P (n_states × n_actions × n_states), reward table R (n_states × n_actions), `score_policy(pi)` (float, tenge) |
| S2 | Simulator of the shop (S1), candidate levels S (list of int), days per level (int), seed (int) | Best level S* (int), its policy `pi_sweep` (array, n_states), days used (int) |
| S3 | P and R from S1, γ, tolerance (float) | Value vector V (length n_states), Q(s, a) (n_states × n_actions), optimal policy `pi_vi` (array, n_states), number of sweeps and backups (int) |
| S4 | Simulator of the shop (S1) used only to draw days, γ, number of days (int), seed (int), α, α half-life, ε (float) | Table Q (n_states × n_actions), greedy policy `pi_q` (array, n_states), env steps and backups (int) |
| S5 | Policies from S2-S4 over ten seeds, `score_policy` from S1 | Table: mean score, regret = score(pi_vi) − score, sd/min/max over seeds, env steps, backups, sec/run |
| S6 | Chosen fee K > 0, the same routes, day budgets (1,000 to 100,000; the sweep needs at least 2,200) | Same table at fee K, plus regret as a function of days |
| S7 | Tables from S5 and S6 (also saved in `results.json`) | `JUSTIFICATION.md` |

**Data flow.**
1. S1 defines the shop and the scoring function.
2. S2 and S4 use the shop only as a simulator; S3 uses its tables P and R.
3. Each of S2-S4 emits a policy (array of orders, one per stock level).
4. S1's `score_policy` scores every policy, and regret is measured against S3's optimum.
5. S5 aggregates these over ten seeds on the lecture shop; S6 repeats steps 1-5 with fee K and with matched day budgets.
6. S5 and S6 write their numbers to `results.json`; S7 quotes only those numbers.

**Implementable from the description alone?** Yes. Each subproblem is specified by its inputs and outputs above, and S2-S4 touch the shop only through the S1 interface, so one can be written without seeing the others.

**Failure handling.**
- Value iteration does not settle within the sweep limit: report it as not converged and do not use its policy as the "optimum"; regret is then undefined for that shop.
- A route returns an illegal order (negative, or above capacity): treat the policy as invalid and check it before scoring.
- A Q-learning run is unstable: report the spread over the ten seeds (sd, min, max) rather than hiding it, and do not call a difference smaller than that spread a finding.
- A budget is too small for a route (for example, below the 2,200 days the sweep needs): mark it as not run, not as zero regret.

## 3. Constraints, assumptions and the reason for the split

**Constraints.**
- All routes must be scored by the same `score_policy` (S1), with the same γ = 0.95 and the same starting stock.
- S3 may use P and R; S2 and S4 may use only simulated days and must not read P or R.
- S2 and S4 use the same ten seeds, and in S6 they get the same number of days, so differences come from the method, not from the budget.
- The notebook is run top to bottom, and every number in the write-up is one my own notebook printed, stated with the shop (the fee), the number of seeds and the number of days.
- DECOMPOSITION.md is committed before the notebook is opened.

**Assumptions.**
- The simulator draws days from the same demand distribution that defines P and R (matters for S3 vs S2/S4: otherwise the comparison is unfair).
- Scoring in an endless shop at γ = 0.95 is a fair stand-in for the manager's real objective (matters for S1 and S5).
- Ten seeds are enough to show the spread of one run (matters for S5 and S6).
- The fee K I choose is representative of a real delivery cost (matters for S6 and S7).
- The Q-learning defaults (α, half-life, ε) are reasonable; if I change them I will say so (matters for S4).

**Why this split.** The split follows the three kinds of information a route can use (a simulator, a model, only experience) plus the shared measuring stick and the two experiments. This keeps the fairness condition, one scoring rule for all, in a single place (S1).

**Rejected alternative.** I considered one subproblem per route that includes its own evaluation and write-up ("sweep end to end", "value iteration end to end", "Q-learning end to end"). I rejected it because each route would then tend to carry its own scoring and reporting code, so the routes could end up measured differently, and a difference in the results could come from the measurement instead of the method. Separating scoring (S1) and comparison (S5-S6) from the routes prevents this.

**The assumption that would hurt most if wrong.** That the simulator and the transition table P describe the same shop. If they differ, the value-iteration policy is no longer the true optimum for the simulated shop, every regret number is measured against the wrong baseline, and the comparison between the model-based route and the sample-based routes would not be meaningful.
