# Paper.io 2: Hybrid-Casual LiveOps & Monetization Simulator

A single-page product-management case study. It models what a LiveOps package could do to the revenue of a hybrid-casual mobile game, sizes the A/B test that would prove it, and writes the spec for the event that carries it. One set of assumptions runs through all three tools.

![The KPI simulator](screenshot.png)

**Live demo:** https://tomomandickg-droid.github.io/paperio-2-simulator/ (live once the repository is published, see [Run it and host it](#run-it-and-host-it))

> **Unofficial case study.** Not affiliated with, endorsed by or sponsored by Voodoo. Paper.io 2 is a trademark of its owner and is used here only to name the example game. Every number in this tool is an illustrative assumption, not real game data.

## What is in it

| Tool | What it answers |
| --- | --- |
| **KPI simulator** | What do three LiveOps features do to 30-day revenue, ARPDAU and LTV, and which one carries the result? |
| **A/B calculator** | How many players and how many days does it take to prove the effect at 95% confidence? |
| **Spec generator** | What does the 7-day "Territory War" event spec look like when it uses the numbers above? Copy it as Markdown. |

Every chart has a table view, tooltips on hover and tap, and keyboard access. The page makes no network requests and has no dependencies: charts are hand-written SVG.

## The three LiveOps hypotheses

| Toggle | Feature | Assumed effect |
| --- | --- | --- |
| **A** | Weekly Asynchronous Leagues | +2.5 on D7 retention, +12% matches per session |
| **B** | Monthly Conquer Pass, $4.99 | +1.8 on IAP conversion, +$0.04 ARPPU |
| **C** | No-Ads + Starter Skin Bundle, $2.99, offered at Silver League | +1.2 on IAP conversion, -30% interstitial revenue on the players who buy it |

**Absolute or relative?** "+2.5% D7 retention" can mean +2.5 percentage points (14% to 16.5%) or +2.5% of 14% (14% to 14.35%). The simulator defaults to **absolute points**, the visible and optimistic reading. A switch changes it, and the other reading is always shown next to the headline number. With the defaults, LTV30 rises 31.8% when read as points and 12.6% when read as relative percentages. Toggles B and C nearly vanish under the relative reading, because a relative lift on a 2% conversion rate is tiny.

## Default assumptions

All inputs are sliders or number boxes. Replace them with your own game's numbers.

| Input | Default | Note |
| --- | --- | --- |
| Daily active users | 500,000 | Steady state |
| D1 / D7 / D30 retention | 38% / 14% / 5% | Plausible shape for a casual game, not a benchmark |
| Interstitials per DAU per day | 6 | |
| Rewarded views per DAU per day | 1.2 | |
| Blended eCPM | $6.00 | One rate for both ad types |
| IAP conversion | 2% | Share of DAU that buys at least once in 30 days |
| Average IAP price | $4.99 | |
| Purchases per payer in 30 days | 1.5 | Under "Advanced" |

With these defaults the baseline earns $722,850 in 30 days ($648,000 from ads, $74,850 from purchases). With all three toggles on, it earns $890,183 (+23.1%), ARPDAU goes from $0.0482 to $0.0576, and LTV30 per install from $0.204 to $0.269.

## How the model works

A 30-day projection, one row per day. Retention uses D1, D7 and D30 only.

**Retention curve.** `R(0) = 1`. Between D1 and D7, `R(d) = D1 · d^s1` with `s1 = ln(D7/D1) / ln 7`. After D7, `R(d) = D7 · (d/7)^s2` with `s2 = ln(D30/D7) / ln(30/7)`. The curve passes through D1, D7 and D30 exactly, never rises, and continues the D7 to D30 slope out to day 180.

**Installs.** Constant daily installs that produce the DAU you entered: `I0 = DAU / Σ R(d)` for d = 0 to 180. At the defaults that is about 64,500 installs a day.

**Ad revenue per day.** `DAU × impressions per DAU × eCPM / 1000`, once for interstitials and once for rewarded views.

**Purchase revenue.** The 30-day payer share is spread evenly across the 30 days. Baseline purchases are `DAU × conversion × price × purchases per payer`.

**Toggle A, matches per session.** Multiplies interstitial and rewarded impressions for every player from day 1.

**Toggle A, retention.** Applies to **new installs only**. Players who installed before day 0 are unchanged. The new D7 is `D7 + lift` (points) or `D7 × (1 + lift)` (relative), kept below D1. A new cohort's retention multiplier rises linearly from 1 on day 0 to `D7_new / D7` on day 7 and then stays flat. Extra DAU on day t is `I0 × Σ (R'(age) - R(age))` over the ages reached so far. So the retention effect builds up through the month: day-30 DAU ends 5.5% above baseline at the defaults.

**Toggle B.** Extra payers are `DAU × conversion lift`, each paying the pass price. The ARPPU lift is added to every payer's 30-day spend (baseline, pass and bundle payers).

**Toggle C.** Extra payers are `DAU × conversion lift`, each paying the bundle price. The share of players who have bought it grows linearly over the 30 days, and those players see 30% less interstitial revenue: `loss(t) = cut × converted share(t) × interstitial revenue(t)`. At the defaults the bundle adds $17.9K in purchases and costs $1,004 in ads, so it is net positive (+$16.9K), about $0.17 of lost ad revenue per player who buys.

**Outputs.**

```
30-day revenue   = Σ daily revenue, days 1 to 30
ARPDAU           = 30-day revenue / Σ DAU
LTV30 per install = ARPDAU × Σ R(d), d = 0 to 30   (expected active days)
LTV uplift       = LTV30(LiveOps) / LTV30(baseline) - 1
```

**Standalone effects do not add up.** The "Each toggle on its own" chart runs every toggle alone against the baseline. At the defaults those are +$102.7K, +$45.7K and +$16.9K ($165.3K), while all three together give +$167.3K. They differ because the toggles interact: more DAU from A means more payers for B and C.

## A/B calculator

A two-sided two-proportion z-test. Players per variant:

```
n = ( z(1 - α/2) · √(2 · p̄ · (1 - p̄))  +  z(power) · √(p1(1 - p1) + p2(1 - p2)) )²  /  (p2 - p1)²
```

`p1` is the baseline rate, `p2` is the rate after the effect, and `p̄` is their mean. The effect can be entered as relative % or absolute points. With more than one variant against control, α is divided by the number of comparisons (Bonferroni).

```
players in test per day = daily cohort × share of traffic in the test
days = ceil(total players / players per day) + days for the metric to mature
recommended runtime = days rounded up to whole weeks
```

The metric needs time to mature: 7 days for D7 retention, 30 for a 30-day conversion. Worked examples:

| Baseline | Effect | Confidence, power | Per variant |
| --- | --- | --- | --- |
| 14% | +10% relative (to 15.4%) | 95%, 80% | 10,042 |
| 14% | +2.5 points (to 16.5%) | 95%, 80% | 3,245 |
| 10% | +10% relative (to 11%) | 95%, 80% | 14,751 |

"Load a hypothesis from the simulator" copies the baseline and the lift of Toggle A, B or C into the calculator.

## Spec generator

Writes a 7-day "Territory War" LiveOps event spec: summary and hypothesis, core loop hook, reward track, monetization sinks, success metrics, guardrail metrics, experiment plan, rollout plan, kill criteria, and risks. The numbers come from the simulator (toggle state, lifts, prices, baselines) and from the A/B calculator (sample size, runtime, confidence, power). Edit the event name and the D1 guardrail tolerance, then **Copy Spec as Markdown** or **Download .md**.

## Limits of the model

- A 30-day horizon. No seasonality, no discounting, no user-acquisition cost, no ROAS.
- LTV30 uses the blended ARPDAU for every install, so it does not separate payers from non-payers.
- Ad revenue grows linearly with impressions. There is no ad fatigue and no churn caused by ad load.
- Only the Toggle C ad cut links purchases to ads. There is no other cannibalization.
- The payer share is a fixed share of DAU. It does not respond to price or to novelty decay.
- The A/B maths assumes independent players and a fixed analysis date. There is no sequential-testing correction.

In a real project these would be replaced by measured cohort retention, impressions and eCPM by placement, payer behaviour by segment, and the decay of event novelty seen in earlier events.

## Self-tests

The footer shows "10 of 10 model self-tests passed", computed in your browser on load:

1. The inverse normal gives z(0.975) ≈ 1.95996.
2. 10% baseline, +10% relative needs about 14,750 players per variant.
3. The computed n gives 80% power when run backwards.
4. Sample size falls as the effect size grows.
5. The retention curve hits D1, D7 and D30 and never rises.
6. Installs × retention reproduces DAU.
7. With all toggles off, revenue and LTV do not change.
8. Ad revenue plus purchase revenue equals total revenue.
9. Toggle C alone is net positive at the defaults.
10. The relative reading of the lifts is more conservative than the absolute one.

## Run it and host it

Open `index.html` in any browser. There is no build step and no server.

**GitHub Pages.** Create a public repository named `paperio-2-simulator`, upload `index.html`, `README.md` and `screenshot.png` to the root, then go to *Settings → Pages*, choose *Deploy from a branch*, select `main` and `/ (root)`, and save. The site appears at `https://tomomandickg-droid.github.io/paperio-2-simulator/` after a minute. A different repository name gives a different address, so the live-demo link above would need to change with it.

**Vercel.** Import the same repository, leave the framework as *Other*, leave the build command empty, and deploy.

## How it was made

The product brief and the three LiveOps hypotheses (Toggles A, B and C) were supplied by Tomo Mandić. The model, the charts, the spec text, the interface and the default inputs that are not in the brief were produced with Claude Code from that brief. The model is checked by the self-tests above.
