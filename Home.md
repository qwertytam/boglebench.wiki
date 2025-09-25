# Holding Level Attribution

## Holding Absolute Performance

### Assumptions (explicit)

* You buy 100 shares of AAA and 100 shares of BBB at the start of Day 1.
* Day 0 is just a reference point for start-of-day prices and weights.
* Starting prices on Day 0: AAA = \$100, BBB = \$100.
* Daily returns (Day 1 … Day 10):

  * AAA: **+15%** each day
  * BBB: **–10%** each day
* No additional trades, no fees, no dividends.
* Attribution uses start-of-day weights: $c_{i,t}=w_{i,t}^{\text{BOD}}\cdot r_{i,t}$.

### Prices (Day 0 → Day 10) – path for AAA & BBB and Daily Returns

Date | AAA: Price | BBB: Price | AAA: Return | BBB: Return
-- | -- | -- | -- | --
1/2/2025 | 100 | 100 | 0 | 0
1/3/2025 | 115 | 90 | 0.15 | -0.1
1/6/2025 | 132.25 | 81 | 0.15 | -0.1
1/7/2025 | 152.0875 | 72.9 | 0.15 | -0.1
1/8/2025 | 174.900625 | 65.61 | 0.15 | -0.1
1/9/2025 | 201.135719 | 59.049 | 0.15 | -0.1
1/10/2025 | 231.306077 | 53.1441 | 0.15 | -0.1
1/13/2025 | 266.001988 | 47.82969 | 0.15 | -0.1
1/14/2025 | 305.902286 | 43.046721 | 0.15 | -0.1
1/15/2025 | 351.787629 | 38.7420489 | 0.15 | -0.1
1/16/2025 | 404.555774 | 34.867844 | 0.15 | -0.1

### Start-of-Day Market Values & Weights

* Shows $MV_{i,t-1}$, total NAV, weights each day.

Date | MV (BOD) | MV (BOD) | Weight (BOD) | Weight (BOD)
-- | -- | -- | -- | --
  | AAA | BBB | AAA | BBB
1/2/2025 | 10000 | 10000 | 0.5 | 0.5
1/3/2025 | 10000 | 10000 | 0.5 | 0.5
1/6/2025 | 11500 | 9000 | 0.56097561 | 0.43902439
1/7/2025 | 13225 | 8100 | 0.62016413 | 0.37983587
1/8/2025 | 15208.75 | 7290 | 0.675982 | 0.324018
1/9/2025 | 17490.0625 | 6561 | 0.7272054 | 0.2727946
1/10/2025 | 20113.5719 | 5904.9 | 0.7730497 | 0.2269503
1/13/2025 | 23130.6077 | 5314.41 | 0.81316904 | 0.18683096
1/14/2025 | 26600.1988 | 4782.969 | 0.84759445 | 0.15240555
1/15/2025 | 30590.2286 | 4304.6721 | 0.87663894 | 0.12336106
1/16/2025 | 35178.7629 | 3874.20489 | 0.90079615 | 0.09920385

### Per-Day Step-by-Step Calculations

* AAA start price, shares, MV (BOD), weight (BOD), return, contribution $w\cdot r$, dollar P\&L $MV\cdot r$
* Same for BBB
* Portfolio daily return (sum of contributions)
* Cumulative portfolio return (chain-linked)

Date | AAA: Start Price | AAA: Shares | AAA: MV (BOD) | AAA: Weight (BOD) | AAA: Return | AAA: Contribution | AAA: Dollar P&L | BBB: Start Price | BBB: Shares | BBB: MV (BOD) | BBB: Weight (BOD) | BBB: Return | BBB: Contribution | BBB: Dollar P&L | Portfolio: Daily Return | Portfolio: Cumulative Return
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
1/3/2025 | 100 | 100 | 10000 | 0.5 | 0.15 | 0.075 | 1500 | 100 | 100 | 10000 | 0.5 | -0.1 | -0.05 | -1000 | 0.025 | 0.025
1/6/2025 | 115 | 100 | 11500 | 0.56097561 | 0.15 | 0.08414634 | 1725 | 90 | 100 | 9000 | 0.43902439 | -0.1 | -0.0439024 | -900 | 0.0402439 | 0.06625
1/7/2025 | 132.25 | 100 | 13225 | 0.62016413 | 0.15 | 0.09302462 | 1983.75 | 81 | 100 | 8100 | 0.37983587 | -0.1 | -0.0379836 | -810 | 0.05504103 | 0.1249375
1/8/2025 | 152.0875 | 100 | 15208.75 | 0.675982 | 0.15 | 0.1013973 | 2281.3125 | 72.9 | 100 | 7290 | 0.324018 | -0.1 | -0.0324018 | -729 | 0.0689955 | 0.20255312
1/9/2025 | 174.900625 | 100 | 17490.0625 | 0.7272054 | 0.15 | 0.10908081 | 2623.50937 | 65.61 | 100 | 6561 | 0.2727946 | -0.1 | -0.0272795 | -656.1 | 0.08180135 | 0.30092359
1/10/2025 | 201.135719 | 100 | 20113.5719 | 0.7730497 | 0.15 | 0.11595745 | 3017.03578 | 59.049 | 100 | 5904.9 | 0.2269503 | -0.1 | -0.022695 | -590.49 | 0.09326242 | 0.42225088
1/13/2025 | 231.306077 | 100 | 23130.6077 | 0.81316904 | 0.15 | 0.12197536 | 3469.59115 | 53.1441 | 100 | 5314.41 | 0.18683096 | -0.1 | -0.0186831 | -531.441 | 0.10329226 | 0.56915839
1/14/2025 | 266.001988 | 100 | 26600.1988 | 0.84759445 | 0.15 | 0.12713917 | 3990.02982 | 47.82969 | 100 | 4782.969 | 0.15240555 | -0.1 | -0.0152406 | -478.2969 | 0.11189861 | 0.74474504
1/15/2025 | 305.902286 | 100 | 30590.2286 | 0.87663894 | 0.15 | 0.13149584 | 4588.53429 | 43.046721 | 100 | 4304.6721 | 0.12336106 | -0.1 | -0.0123361 | -430.46721 | 0.11915973 | 0.95264839
1/16/2025 | 351.787629 | 100 | 35178.7629 | 0.90079615 | 0.15 | 0.13511942 | 5276.81444 | 38.7420489 | 100 | 3874.20489 | 0.09920385 | -0.1 | -0.0099204 | -387.42049 | 0.12519904 | 1.19711809

### Holding-Level Summary

Ticker | Arithmetic Contribution (sum of daily   c_{i,t}) | Cumulative Standalone Return (Stock) | Dollar P&L (sum of MV*ret)
-- | -- | -- | --
AAA | 1.09433631 | 3.04555774 | 30455.5774
BBB | -0.2704425 | -0.6513216 | -6513.2156
TOTAL | 0.82389385 |   | 23942.3618

* Arithmetic contribution (sum of daily $w\cdot r$)
* Standalone cumulative return of each stock ($\prod(1+r)-1$, not a contribution)
* Dollar P\&L (sum of $MV \cdot r$)

### Portfolio Summary & Reconciliation

* Initial NAV, final NAV, chain-linked portfolio return, and arithmetic sum of daily portfolio returns.

Description  | Value
-- | --
Initial NAV (Day 1 BOD) | 20000
Final NAV (Day 10 EOD) | 43942.3618
Chain-Linked Portfolio Return (Day1..10) | 1.19711809
Arithmetic Sum of Daily Portfolio Returns | 0.82389385

### How each number is computed (formulas)

For day $t$ and holding $i\in\{\text{AAA, BBB}\}$:

* Start-of-day market value:
  $\text{MV}_{i,t-1} = \text{Shares}_i \times P_{i,t-1}$
* Start-of-day weight:
  $w_{i,t-1} = \dfrac{\text{MV}_{i,t-1}}{\sum_j \text{MV}_{j,t-1}}$
* Daily return:
  $r_{i,t} = \dfrac{P_{i,t}}{P_{i,t-1}}-1$
  (AAA = +0.15, BBB = –0.10 each day)
* Daily contribution (to portfolio return):
  $c_{i,t} = w_{i,t-1}\, r_{i,t}$
* Dollar P\&L:
  $$\Delta\$_{i,t} = \text{MV}_{i,t-1}\, r_{i,t}$$
* Portfolio daily return:
  $R_{p,t} = \sum_i c_{i,t}$
* Cumulative portfolio return (Day 1..T):
  $\displaystyle R^{\text{cum}}_{p,1:T}=\prod_{t=1}^{T}\left(1+R_{p,t}\right)-1$

### Quick “Day 1” example (with these assumptions)

* Start-of-day MV: AAA = $$100\times100=\$10{,}000$$, BBB = \$10,000 → Total NAV = \$20,000
* Weights: AAA = 50%, BBB = 50%
* Returns: AAA = +15%, BBB = –10%
* Contributions:

  * AAA: $0.50 \times 0.15 = +0.075 = +7.50\%$
  * BBB: $0.50 \times (-0.10) = -0.050 = -5.00\%$
* Portfolio daily return Day 1: $+7.50\% - 5.00\% = +2.50\%$
* Dollar P\&L Day 1:

  * AAA: \$10,000 × 15% = +\$1,500
  * BBB: \$10,000 × (–10%) = –\$1,000
  * Total P\&L = +\$500 → $+500/20{,}000 = +2.5\%$

Repeat this calculation for each day. As AAA rises, its weight grows; as BBB falls, its weight shrinks—so AAA’s daily contribution gets larger over time even though the return rate stays at +15%.

### Why there are three “views”

* Arithmetic contribution (bps): $\sum_t w_{i,t-1}r_{i,t}$. Add these to say “AAA added X% over the period.”
* Dollar P\&L: $\sum_t \text{MV}_{i,t-1}r_{i,t}$. Adds perfectly in dollars to total portfolio P\&L.
* Standalone stock return: $\prod_t(1+r_{i,t})-1$. This is the stock’s own performance, not a contribution.

## Holding Relative Performance

Comparing the AAA/BBB portfolio to a benchmark that rises 2% per day.

### Assumptions

* Same 10-day setup as before (AAA +15%/day, BBB –10%/day; 100 shares each bought at Day-1 BOD).
* Construct a constant-weight benchmark over the *same two names* such that its daily return is exactly +2%:
  * Solve $w_{\text{AAA}}\cdot 0.15 + w_{\text{BBB}}\cdot(-0.10)=0.02$ with $w_{\text{AAA}}+w_{\text{BBB}}=1$ →
  $w_{\text{AAA}}=0.48,\; w_{\text{BBB}}=0.52$.

### Benchmark Weights and Daily Return

* Benchmark Weights and Daily Return – confirms $w_{\text{AAA}}=0.48$, $w_{\text{BBB}}=0.52$, daily $R_b=+2\%$.

Date | w_AAA | w_BBB | R_b_daily
-- | -- | -- | --
1/3/2025 | 0.48 | 0.52 | 0.02
1/6/2025 | 0.48 | 0.52 | 0.02
1/7/2025 | 0.48 | 0.52 | 0.02
1/8/2025 | 0.48 | 0.52 | 0.02
1/9/2025 | 0.48 | 0.52 | 0.02
1/10/2025 | 0.48 | 0.52 | 0.02
1/13/2025 | 0.48 | 0.52 | 0.02
1/14/2025 | 0.48 | 0.52 | 0.02
1/15/2025 | 0.48 | 0.52 | 0.02
1/16/2025 | 0.48 | 0.52 | 0.02

### Portfolio Weights, Absolute Return and Active Returns

* Brinson (requiring benchmark weights) and Scaler approaches (**doesn't** require benchmark weights)
* Per-Day Active Contribution by Holding – shows, for each day:
  * Brinson security-level active contribution: $(w_{p,i,t-1}-w_{b,i})\,r_{i,t}$ for AAA and BBB.
  * Scalar excess contribution: $w_{p,i,t-1}\,(r_{i,t}-R_{b,t})$ for AAA and BBB.
  * Portfolio active return $R_{p,t}-R_{b,t}$ for reconciliation.

Date | AAA w_p (BOD) | BBB w_p (BOD) | AAA w_b | BBB w_b | AAA r | BBB r | AAA Active (Brinson) | BBB Active (Brinson) | AAA Active (w_p*(r - R_b)) | BBB Active (w_p*(r - R_b)) | Portfolio Active (R_p - R_b)
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
1/3/2025 | 0.5 | 0.5 | 0.48 | 0.52 | 0.15 | -0.1 | 0.003 | 0.002 | 0.065 | -0.06 | 0.005
1/6/2025 | 0.56097561 | 0.43902439 | 0.48 | 0.52 | 0.15 | -0.1 | 0.01214634 | 0.00809756 | 0.07292683 | -0.0526829 | 0.0202439
1/7/2025 | 0.62016413 | 0.37983587 | 0.48 | 0.52 | 0.15 | -0.1 | 0.02102462 | 0.01401641 | 0.08062134 | -0.0455803 | 0.03504103
1/8/2025 | 0.675982 | 0.324018 | 0.48 | 0.52 | 0.15 | -0.1 | 0.0293973 | 0.0195982 | 0.08787766 | -0.0388822 | 0.0489955
1/9/2025 | 0.7272054 | 0.2727946 | 0.48 | 0.52 | 0.15 | -0.1 | 0.03708081 | 0.02472054 | 0.0945367 | -0.0327354 | 0.06180135
1/10/2025 | 0.7730497 | 0.2269503 | 0.48 | 0.52 | 0.15 | -0.1 | 0.04395745 | 0.02930497 | 0.10049646 | -0.027234 | 0.07326242
1/13/2025 | 0.81316904 | 0.18683096 | 0.48 | 0.52 | 0.15 | -0.1 | 0.04997536 | 0.0333169 | 0.10571197 | -0.0224197 | 0.08329226
1/14/2025 | 0.84759445 | 0.15240555 | 0.48 | 0.52 | 0.15 | -0.1 | 0.05513917 | 0.03675944 | 0.11018728 | -0.0182887 | 0.09189861
1/15/2025 | 0.87663894 | 0.12336106 | 0.48 | 0.52 | 0.15 | -0.1 | 0.05949584 | 0.03966389 | 0.11396306 | -0.0148033 | 0.09915973
1/16/2025 | 0.90079615 | 0.09920385 | 0.48 | 0.52 | 0.15 | -0.1 | 0.06311942 | 0.04207961 | 0.1171035 | -0.0119045 | 0.10519904

### Portfolio and Benchmark Returns

* Daily Reconciliation of Active Return – verifies both methods sum to the daily active return.

Date | Portfolio Daily | Benchmark Daily | Active Daily (R_p - R_b) | Sum Active (Brinson security) | Sum Active (scalar excess)
-- | -- | -- | -- | -- | --
1/2/2025 | 0 | 0 | 0 | 0 | 0
1/3/2025 | 0.025 | 0.02 | 0.005 | 0.005 | 0.005
1/6/2025 | 0.0402439 | 0.02 | 0.0202439 | 0.0202439 | 0.0202439
1/7/2025 | 0.05504103 | 0.02 | 0.03504103 | 0.03504103 | 0.03504103
1/8/2025 | 0.0689955 | 0.02 | 0.0489955 | 0.0489955 | 0.0489955
1/9/2025 | 0.08180135 | 0.02 | 0.06180135 | 0.06180135 | 0.06180135
1/10/2025 | 0.09326242 | 0.02 | 0.07326242 | 0.07326242 | 0.07326242
1/13/2025 | 0.10329226 | 0.02 | 0.08329226 | 0.08329226 | 0.08329226
1/14/2025 | 0.11189861 | 0.02 | 0.09189861 | 0.09189861 | 0.09189861
1/15/2025 | 0.11915973 | 0.02 | 0.09915973 | 0.09915973 | 0.09915973
1/16/2025 | 0.12519904 | 0.02 | 0.10519904 | 0.10519904 | 0.10519904

### Summary Statistics

* Totals & Reconciliation (10 days) – gives chain-linked active return and arithmetic sums.

Description | Value
-- | --
Cumulative Portfolio Return   (chain-linked) | 1.19711809
Cumulative Benchmark Return   (chain-linked) | 0.21899442
Cumulative Active Return (chain-linked) | 0.80240209
Sum of Daily Active (arith) | 0.62389385
Sum Active (Brinson security) (arith) | 0.62389385
Sum Active (scalar excess) (arith) | 0.62389385

### Two valid holding-level methods

#### A) Brinson at the security level (needs benchmark weights)

For each stock $i$ and day $t$:

$$
\boxed{C^{\text{active}}_{i,t}=(w_{p,i,t-1}-w_{b,i})\;r_{i,t}}
$$

* At the security level, selection/interaction terms vanish because the benchmark security has the same return $r_{i,t}$.
* Summing across holdings gives $R_{p,t}-R_{b,t}$ exactly.
* Use this when you have a real benchmark **composition**.

#### B) Scalar benchmark excess contribution (only needs the benchmark return)

$$
\boxed{C^{\text{excess}}_{i,t}=w_{p,i,t-1}\,\big(r_{i,t}-R_{b,t}\big)}
$$

* Requires only the **scalar** benchmark return $R_{b,t}=+2\%$.
* Also sums to the daily active return because $\sum_i w_{p,i,t-1}=1$.
* Useful when the benchmark composition is unknown or not aligned with your names.

### How the roll-ups work

* **Daily active return**: $R_{p,t}-R_{b,t}=\sum_i C^{\text{active}}_{i,t}=\sum_i C^{\text{excess}}_{i,t}$.
* **Cumulative active return**: chain-link daily actives
  $\displaystyle \prod_t(1+R_{p,t})/\prod_t(1+R_{b,t})-1$.
* If you want period contributions that **sum to the chain-linked** active return, apply a geometric linking method (e.g., **Carino/Menchero**) to the **daily** holding-level contributions.

### Geometric-Linked Contribution Table (Holdings)

* **Arithmetic Contribution to Portfolio Return**: $\sum_t w_{i,t-1} r_{i,t}$
* **Geometric-Linked Contribution to Portfolio Return**: $\sum_t \big(w_{i,t-1} r_{i,t}\big)\,W_t$ with
  $W_t=\prod_{u>t}(1+R_{p,u})$. These sum **exactly** to the **chain-linked portfolio return**.
* **Arithmetic Active Contribution (sum of daily)** using **Brinson security-level**: $\sum_t (w_{p,i,t-1}-w_{b,i})\,r_{i,t}$.
* **Geometric-Linked Active Contribution**: a proportional link so that the holdings sum to the **chain-linked active** return.

Ticker | Arithmetic Contribution to Portfolio Return | Geometric-Linked Contribution to Portfolio   Return | Arithmetic Active Contribution (sum of daily) | Geometric-Linked Active Contribution
-- | -- | -- | -- | --
AAA | 1.09433631 | 1.67843007 | 0.37433631 | 0.48144125
BBB | -0.2704425 | -0.481312 | 0.24955754 | 0.32096084
TOTAL | 0.82389385 | 1.19711809 | 0.62389385 | 0.80240209

### Final “Geometrically Linked” Table

Description | Value
-- | --
Chain-Linked Portfolio Return (target) | 1.19711809
Sum Geometric-Linked Portfolio   Contributions | 1.19711809
Arithmetic Active Sum (R_p - R_b) | 0.62389385
Chain-Linked Active (target) | 0.80240209
Scalar s used for Active Linking | 1.28611957
Sum Geometric-Linked Active Contributions | 0.80240209

### Linking Reconciliation

* `Chain-Linked Portfolio Return (target)` matches `Sum Geometric-Linked Portfolio Contributions`.
* `Chain-Linked Active (target)` matches `Sum Geometric-Linked Active Contributions` (via a single scalar).

### Formulas used

#### A) Exact geometric linking for **portfolio** return

For each day $t$ in the horizon:

* Daily portfolio return: $R_{p,t}=\sum_i w_{i,t-1} r_{i,t}$
* Forward multiplier: $W_t=\prod_{u>t}(1+R_{p,u})$

Then

$$
\sum_t R_{p,t}\,W_t \;=\; \prod_t(1+R_{p,t})-1
$$

and per-holding linked contribution:

$$
C^{\text{geom, port}}_i \;=\; \sum_t \big(w_{i,t-1} r_{i,t}\big)\,W_t.
$$

#### B) Geometric linking for **active** return (proportional policy)

Daily active return: $R^{\text{act}}_t=R_{p,t}-R_{b,t}$.

* Arithmetic sum: $S^{\text{act}}_{\text{arith}}=\sum_t R^{\text{act}}_t$
* Chain-linked active (target):

$$
R^{\text{act}}_{\text{geom}}=\frac{\prod_t(1+R_{p,t})}{\prod_t(1+R_{b,t})}-1
$$

* **Scaler**: $s=\dfrac{R^{\text{act}}_{\text{geom}}}{S^{\text{act}}_{\text{arith}}}$

Per-holding (Brinson security-level) daily active contributions:

$$
c^{\text{act}}_{i,t}=(w_{p,i,t-1}-w_{b,i})\,r_{i,t}.
$$

Linked active contribution per holding:

$$
C^{\text{geom, act}}_i \;=\; s \sum_t c^{\text{act}}_{i,t}.
$$

This keeps each holding’s **relative share** of arithmetic active intact while making the **sum equal the chain-linked active**.
Alternative is to switch the active-linking from proportional to a **Carino** or **Menchero** scheme.
