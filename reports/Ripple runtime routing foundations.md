# Ripple beyond the 2026 alpha: foundations for a runtime routing tool

**Status:** internal strategy and evidence review  
**Reviewed:** 25 October 2026, from the repository on main at 357e109  
**Purpose:** identify what the competition alpha established, what it did not establish, and the work required before Ripple could recommend broadly useful routes during a live incident.

## Executive judgment

Ripple's alpha demonstrated a coherent idea: turn bilingual incident reports into structured events, compare response plans in a traffic model, and withhold a recommendation when the plans do not separate. It also preserved source data, seeded runs, and model outputs for inspection. Those are useful assets.

It did **not** establish that Ripple can improve real traffic at runtime. Its two demonstrations are archived scenarios. The detector poller is not a live state-estimation and routing loop. The tested network, demand, incident reconstruction, route choices, driver compliance, and in one case signal control contain assumptions that are consequential to the ranking. The model validation gate can pass even when observed queue behavior is wrong. No field trial measured what drivers did after receiving Ripple advice.

The next phase should therefore be framed as a new product and measurement program under the Ripple name. The central challenge is to estimate the state and demand of a partially observed road network, choose a safe routing policy under uncertain compliance, deliver it before it expires, and prove against credible alternatives that it helped. An LLM can interpret notices and explain a decision; the routing advantage must come from validated traffic estimation, optimization, and measured outcomes.

**Priority order:** (1) choose the user and decision authority, (2) secure enough observations to reconstruct network state and demand, (3) establish physical and out-of-sample validity, (4) build and time a live decision loop, (5) test actual uptake and outcome. A richer interface or a more fluent model does not resolve any of these gates.

## 1. Define the future claim before building it

The 2026 product was an **operator co-pilot**, explicitly excluding a consumer navigation app and direct control of signs or signals ([competition brief](../docs/00-brief.md), [project status](../PROJECT_STATUS.md)). The future ambition in this report is broader: a tool that produces a better routing strategy while an incident is unfolding. That is a new phase, not an unannounced extension of the alpha's evidence.

A testable claim could be:

> For a specified corridor, incident class, vehicle population, information channel, and decision time, Ripple proposes legal route shares that reduce realized network-wide person-delay against a defined current-practice baseline, without unacceptable harm to protected streets, emergency access, or the worst affected travelers.

Every ambiguity in “better routing” must become a decision. Is the product for a traffic operator, a fleet dispatcher, or individual drivers? Does it optimize total person-delay, vehicle-delay, travel-time reliability, emissions, or some weighted combination? Are public-transport passengers counted? Who can change a signal, post a sign, or send a route to a driver? Is the alternative a “no new advice” policy, a conventional fastest-route engine, existing official advice, or all three? What is an unacceptable outcome for residential roads or any individual route?

A route is not inherently better because the model predicts a lower number. A **routing policy** must state which travelers are eligible, which alternatives are legal for their vehicle and destination, how many are advised to use each route, when advice begins and ends, and how the policy changes when measured conditions contradict the prediction. The policy needs a delivery channel and an expected adoption model. These definitions determine both the software architecture and the evidence required.

## 2. What the alpha actually gives us

| Asset | Demonstrated value | Limit of the evidence |
|---|---|---|
| Bilingual incident Reader | Parses archived Special Traffic News into a fixed incident schema, with source and model logs ([Reader evaluation](../data/labelled_incidents/LABELLING.md)). | A live notice may be late, incomplete, or ambiguous; fresh held-out performance and critical-error rates remain unproven. |
| Detector and incident loaders | Ingest real Hong Kong feeds and handle several documented feed quirks ([data notes](../docs/02-data.md)). | Detector readings cover strategic and major roads, not every alternative link or travelers' destinations. |
| SUMO twin and evaluator | Reproducible, seeded comparisons of P0/P1/P2 over specified scenarios ([two-case pack](../docs/demo-two-incidents-2026-10-16.md)). | A ranking is conditional on the modeled network, demand, response, and measurement definitions. |
| Plan validation and recommendation rule | Screens some unsafe or implausible plan features and can return HOLD ([validator](../src/plans/validator.py), [ranking rule](../src/evaluator/ranking.py)). | The screen is only as complete as its supplied geography and constraints; it does not validate the real effect of advice. |
| Console and audit trail | Makes results and operator approval visible ([console](../src/console/app.py)). | It replays archived measurements and completed result files; it does not update a live recommendation from outcomes. |

The preserved competition snapshot is [judge-facing-2026-10-18](https://github.com/f1ymango/ripple/tree/judge-facing-2026-10-18). Its slides, media, and saved results should remain historical evidence. A future system may reuse parts of the code or rebuild from scratch without changing what the alpha claimed.

## 3. Where the current evidence stops

### 3.1 Two incident demonstrations are not geographic or operational generality

The final pack covers one Aberdeen crash and one Tuen Mun crash ([case descriptions](../docs/demo-two-incidents-2026-10-16.md)). The scenario grids vary seeds, compliance, timing, and selected inputs around those incidents. They are valuable sensitivity tests, but they are **not** independent incidents, new corridors, or real deployments. Their 95% simulation intervals describe variation inside the chosen model and grid, not uncertainty about real-world benefit across Hong Kong.

In Tuen Mun, the 18 counting cells place the targeted Castle Peak Road plan ahead of no new advice by a mean **4.31% modeled delay**, with a reported interval of **3.03–5.59%** under the team's paired rule ([saved ranking](../results/demo-oct16/tuen-mun/rankings/lead-capacity-oct15.json)). That is a clear result **within the frozen experiment**. The [technical final call](../docs/tuen-mun-simulation-final-call-2026-10-15.md) simultaneously records that the baseline's simulated queue moved roughly **41–43 km/h** where the observed queue was roughly **20.6 km/h**, its lane-speed gap was roughly **36–37 km/h** versus about **6 km/h observed**, recovery was early, and post-reopening discharge was too high. No tested baseline cleared both the count and physical-queue checks. The claimed percentage must not be promoted to a road saving.

In Aberdeen, the final grid counted **30 of 33** cells and held P0 and P2 statistically tied under the team's rule, so the console withheld a recommendation ([saved ranking](../results/demo-oct16/aberdeen/rankings/lead-draft-20261013-b.json), [case pack](../docs/demo-two-incidents-2026-10-16.md)). That HOLD behavior is a strength. It is also informative that P2's signal action used a guessed signal setting; removing that action changed the ordering ([no-signal ablation](../results/rankings/lead-p2-nosignal-oct13.json)). The ablation tests a different plan definition, not the causal effect of a real signal change.

### 3.2 Passing the formal gate did not mean the traffic was physically right

The alpha's version-2 validation gate checks the proportion of acceptable detector count bins, free-flow speed error, congested-state agreement, and wrong-lane teleport conditions ([targets](../src/validation_targets.py)). Extra Aberdeen baseline checks were **reported but not enforced** by the ranking, briefing, or console ([P0 check implementation](../src/evaluator/p0_checks.py)). In the saved **33** Aberdeen baseline cells, the formal gate passed **33/33**; closure flow passed **0/33**, queue onset **18/33**, and queue recovery **1/33** ([check summary](../results/evaluator-lead-draft-20261013-b/p0-checks.json)).

This is not a hidden violation of the alpha's stated version-2 rule; the extra checks were deliberately diagnostic. It is a decisive **future acceptance gap**. A model can match aggregate count bins and a coarse congestion indicator while getting spillback, discharge, queue duration, or alternative-route conditions wrong. Those are exactly the processes that can flip a diversion ranking. The [FHWA dynamic traffic assignment guidance](https://ops.fhwa.dot.gov/publications/fhwahop13015/sec8.htm) likewise calls for volumes, speeds, travel times, queue length and duration, route choice, and validation on data distinct from calibration data.

The rebuild needs an incident-specific physical validity gate. A plan comparison should be blocked when the no-action replay misses observed closure flow, queue onset and recovery, or alternative-route travel times beyond predefined tolerances. Tolerances should be calibrated to sensor uncertainty and the operational decision, then frozen before the holdout evaluation. “Passes GEH” alone is insufficient.

### 3.3 Demand and control are only partly observed

The official [Hong Kong detector dataset](https://data.gov.hk/en-data/dataset/hk-td-sm_4-traffic-data-strategic-major-roads) reports volume, speed, and occupancy on strategic or major roads at one- or two-minute update intervals. The [Special Traffic News dataset](https://data.gov.hk/en-data/dataset/hk-td-tis_19-special-traffic-news-v2) reports incident notices. Those feeds are useful, but their published scope does not itself reveal every driver's destination, uninstrumented route conditions, diversion behavior, or the exact signal state. That last conclusion is an inference from what the datasets contain, not a claim that such information cannot be acquired elsewhere.

The Tuen Mun reconstruction removed **1,141 drivers** as a detector-balancing residual without measured destinations or detour paths; the final note also records assumed Castle Peak Road entrants, rejoining behavior, and signal control ([technical final call](../docs/tuen-mun-simulation-final-call-2026-10-15.md)). A future optimizer cannot use an unexplained disappearance of demand as though it were observed diversion. It must carry a complete flow ledger and distinguish measured inputs, inferred inputs, and explicit assumptions. For each alternative route, it also needs a legal network graph, current travel time, capacity or spillback estimate, and vehicle-class restrictions. The [FHWA data requirements](https://ops.fhwa.dot.gov/publications/fhwahop13015/sec5.htm) specifically call for geometry, control, demand, multiple days, and observed travel times on alternative routes.

### 3.4 The current computation is not a runtime decision service

The [live loader](../src/loaders/live.py) polls and stores feed snapshots. The [console](../src/console/app.py) displays an archived playback and precomputed evaluator files. The [batch runner](../src/evaluator/batch.py) runs plan scenarios sequentially. These components do not yet form an always-on loop that detects an incident, estimates the present network, optimizes routes, publishes advice, measures compliance, and revises the policy.

Saved representative plan reports recorded wall times of **203.7, 211.7, and 202.8 seconds** for Aberdeen P0/P1/P2 and **397.9, 325.8, and 330.1 seconds** for Tuen Mun P0/P1/P2 ([Aberdeen reports](../results/demo-oct16/aberdeen/evaluator/), [Tuen Mun reports](../results/demo-oct16/tuen-mun/evaluator/)). Their sequential sums are about **10.3** and **17.6 minutes** respectively, before ingestion, model setup, review, and delivery. Those are historical runs on an unspecified environment, **not** a benchmark of a production implementation. They show why latency needs measurement as a first-class requirement. A fast surrogate, mesoscopic model, parallel evaluation, reduced network, precomputed policies, or another method may be appropriate; choose by a measured speed-versus-fidelity comparison, not by branding.

### 3.5 The outcome accounting has boundary and horizon risks

The saved runs finish at a fixed simulation horizon, while vehicles can still be in motion or waiting to enter. For example, the representative Tuen Mun P0 reports **19,323 vehicles loaded and inserted**, with **631 still running at the end**; Aberdeen P0 reports **33,505 loaded**, **422 still running**, and **61 waiting to enter** ([Tuen Mun P0 report](../results/demo-oct16/tuen-mun/evaluator/2026-04-15_TMR_P0_c50_t59_p0x-merge-at-site-s2029_lead-capacity-oct15.report.json), [Aberdeen P0 report](../results/demo-oct16/aberdeen/evaluator/2026-05-15_ABD_P0_c50_t66_replay-v3-1_lead-draft-20261013-b.report.json)). The “complete” flag means the run reached its configured end; it does not mean every trip ended.

The [metric definitions](../src/evaluator/metrics.py) combine modeled in-network time loss and entry waiting with assumed extra time for some vehicles outside the network. The emergency-travel-time figure is estimated from general-traffic speeds, not an observed emergency response. CO2 uses default emission assumptions, and outside-network waiting has no emissions. These metrics were disclosed in the alpha; the risk is interpreting them as complete person-journey or environmental outcomes. SUMO's [TripInfo documentation](https://sumo.dlr.de/docs/Simulation/Output/TripInfo.html) notes that trip information is normally written when vehicles arrive, which makes unfinished-trip treatment important.

For a future routing claim, each candidate needs the same demand cohort and horizon, with vehicles conserved across network boundaries. Report completed trips, still-running vehicles, rejected or delayed entry, diverted exits, and remaining queue separately. Either continue the evaluation until queues dissipate, or assign a justified terminal cost and show that the ordering survives reasonable terminal-cost choices. Count harms displaced to side streets or outside the modeled area.

### 3.6 Parsing quality and user value need fresh tests

The Reader's first genuinely held-out score was **50% all-fields exact match citywide** and **75% on the corridor subset**. After labels and prompt changes informed by those errors, the saved v2 scores were **75%** and **85%**, respectively; the [labelling history](../data/labelled_incidents/LABELLING.md) explicitly calls v2 a development result, not a new held-out score. Known errors include lane-count and landmark interpretation. A runtime system needs new geography- and time-held-out notices, critical-field error rates, uncertainty calibration, and a human-review or abstention path when closure, lane, direction, or location is unclear. A model confidence score alone is not a safety guarantee.

The repository has [one structured interview with an Aberdeen green-minibus driver](../evidence/interviews/2026-09-26-minibus-driver.md). It is useful design input, not evidence of general adoption. The participant wanted current conditions on alternatives and distrusted unsupported time-saving numbers; the concept figures shown during the interview were hypothetical. Before a broad public product, interview and observe several user groups and the actual decision authority. Adoption, route suitability, information timeliness, and trust determine whether an optimized share can be delivered.

### 3.7 Reproducibility is good in parts, incomplete in others

Saved results contain run IDs, scenario parameters, and code hashes, and the project keeps historical materials distinct ([two-case pack](../docs/demo-two-incidents-2026-10-16.md)). The [README](../README.md) also states that some original Aberdeen simulation inputs are missing, so the published pack cannot be reproduced fully from this checkout. A future benchmark should be buildable from pinned code, data snapshots with rights recorded, model versions, scenario definitions, and a single replay command. External, licensed, or private inputs need an explicit availability statement rather than an invented substitute.

## 4. Target system: a closed decision loop

| Stage | Required behavior | Evidence to save |
|---|---|---|
| Observe | Ingest official notices, detector/probe data, road graph and restrictions; timestamp every observation and mark gaps. | Raw snapshot, feed age, quality flags, provenance. |
| Reconstruct | Map the incident to the affected links; estimate current queues, demand by origin/destination and time, control state, and confidence. | State estimate plus observed-versus-inferred ledger. |
| Generate | Produce legal route-share policies by traveler group and destination; include no-new-advice and ordinary fastest-route baselines. | Policy, eligible population, constraints, assumptions. |
| Predict | Estimate consequences over several demand, clearance, compliance, and data-quality scenarios; expose downside risk and displaced queues. | Per-policy predictions, uncertainty, model version, latency. |
| Decide | Recommend only when validated improvement clears a predeclared margin and safety limits; otherwise HOLD or use a conservative fallback. | Decision rationale, counterfactual baseline, human approval. |
| Deliver | Send advice through the chosen operator/fleet/public channel; show a route's current status and update or withdraw stale advice. | Who received what, when, and whether they acted. |
| Learn | Compare predicted and observed speeds, travel times, queues, uptake, and outcomes; recalibrate off-line and audit failures. | Outcome record, data-quality alarms, model drift, rollback history. |

The LLM should help with bilingual incident interpretation, candidate explanation, and user-facing wording. It should not invent traffic quantities. A conventional route engine can supply feasible paths; it does not by itself allocate flow for network-wide benefit. SUMO can remain a detailed **offline** laboratory for calibration and stress tests even if the live policy scorer uses a faster model. The model used for live decisions must be measured against the detailed model **and** unseen field data.

## 5. Rebuild sequence with exit gates

These are proposed gates for the next phase, **not retroactive standards for the 2026 submission**. Numeric targets below are initial design hypotheses to revise after a data and stakeholder review.

### Gate 0 — Product, permissions, and observability

Choose one initial decision-maker and corridor. A controlled fleet or operator pilot with known routes may be a tractable first setting; a general consumer app adds distribution, destination, compliance, and liability questions at once. Define the optimization objective, protected links, vehicle classes, advice authority, time window, and baseline policies. Audit feed coverage, historical depth, alternative-route travel-time observations, signal data, routing rights, privacy, and data licenses. The [Hong Kong Road Network dataset](https://data.gov.hk/en-data/dataset/hk-td-tis_15-road-network-v2) can be evaluated for network geometry and restrictions, but it is not a substitute for current congestion or OD demand.

**Exit:** a written product contract and data inventory; a reproducible sample of several incident days; measured coverage and missingness for every link that matters to the candidate routes. If alternatives cannot be observed, narrow the initial geography or secure another data source before optimizing.

### Gate 1 — Truthful historical replay

Build an “as known at decision time” archive. Every input must have an arrival timestamp so later closure facts cannot leak into an earlier recommendation. Split development and evaluation by **incident and time**, preferably with unseen corridors; do not treat seeds on one incident as independent test cases. A practical first collection target might be **10–20 distinct incidents across at least two corridors**, but that is a planning target, not a statistically sufficient proof. Include ordinary days and false/ambiguous incidents.

Reconstruct P0 using observed queue onset, extent, recovery, closure flow, route travel times, and demand conservation. Freeze acceptance tolerances before evaluation. Compare the candidate against current practice and a conventional dynamic fastest-route policy, including the cost of a wrong or delayed incident interpretation. Keep the model selection, calibration, and final holdout datasets separate as the [FHWA calibration guide](https://ops.fhwa.dot.gov/publications/fhwahop13015/sec8.htm) advises.

**Exit:** a reproducible replay suite with independently held-out incidents, documented physical error and missingness, honest unfinished-trip accounting, and no recommendation when the baseline is invalid. If performance is unstable, diagnose the model or data before tuning plan shares.

### Gate 2 — Live shadow system

Run continuously without sending advice. For each incident and update, record the frozen input snapshot, state estimate, route policy, prediction, decision, and elapsed time. Establish an operational service-level target by observing the chosen user workflow. **A candidate** is source-arrival-to-reviewable-policy p95 within **120 seconds** on specified hardware and feed conditions; change it if the stakeholder's real decision window demands otherwise. Measure input staleness and the rate of HOLD decisions. Fall back when a detector fails, an incident cannot be mapped, route restrictions are uncertain, or predicted upside is below the error bound.

**Exit:** several weeks of stable shadow operation, latency and uptime distributions, drift alerts, and a retrospective comparison of predictions with observed outcomes. The operator should be able to see why a policy was withheld.

### Gate 3 — Controlled intervention

Start where advice can be delivered and uptake measured: an opt-in fleet, dispatch desk, or authorized operator workflow. Validate legal routes and human factors with the affected users. Use a pre-registered comparison design—randomization by eligible group or incident where feasible, otherwise a carefully matched design that accounts for incident severity, day, weather, and network interference. Measure **realized** travel time and queue spillback for both advised and non-advised users; rerouting one group can harm another, so individual ETA improvement is not the whole result. Track adoption and contamination from other apps or official messages.

**Exit:** field evidence that the policy improves the predeclared primary outcome against the chosen baseline, with confidence and practical effect size reported at the incident or cluster level, and that safety/equity guardrails hold. Stop or roll back if outcomes deteriorate or the advice channel cannot be trusted.

### Gate 4 — Broader coverage

Only then expand corridors, incident types, vehicle classes, and channels. Each expansion needs new detector coverage, road-graph and turn-restriction validation, model calibration, representative users, and a fresh holdout or shadow period. “Generally applicable” should mean the product has an explicit **coverage map, unsupported-case detection, and safe fallback**, not that it generates advice for every road.

## 6. What to keep, rebuild, and resist

| Keep as an asset | Rebuild or add for the new phase |
|---|---|
| Incident schema, source provenance, bilingual parsing experiments, and audit logs. | Fresh held-out Reader evaluation; input freshness, critical-field abstention, and production monitoring. |
| SUMO scenarios as historical cases and a candidate offline laboratory. | Independent network and demand calibration, physically meaningful validation, live state estimation, fast policy scoring, and outcome feedback. |
| Seeded evaluator/ranking structure and HOLD semantics. | Pre-registered real-world objective and baselines; terminal-cost sensitivity; protected-link and worst-case guardrails. |
| Plan constraints as a starting checklist. | Complete legal/vehicle-class routing, current route capacities, adoption limits, and operator authority checks. |
| Console interaction patterns and archived demo. | A timed, observable shadow-to-pilot workflow with real delivery and uptake telemetry. |

Avoid repeating four mistakes: calibrating and selecting a policy on essentially the same incident; reporting a conditional simulation interval as field confidence; accepting a baseline that matches aggregate detectors while missing the physical queue; and treating advice as effective without knowing who received or followed it. Also avoid polishing a public UI before the data and measurement gates can support its claims.

## 7. First concrete work package

The most useful next artifact is **a frozen historical replay benchmark**, not another pitch deck. Create an incident inventory and select the initial user/corridor; retain raw feed snapshots and their arrival times; inventory alternative-route sensors and travel-time sources; define P0 and conventional-routing baselines; and implement the physical/flow ledger checks as decision gates. Re-run Aberdeen and Tuen Mun as regression cases, clearly labeling them development cases. Then collect distinct unseen incidents before evaluating a new optimizer.

At the end of this package, Ripple should be able to answer a hard question plainly: “At the moment the advice would have been sent, what was actually known, how wrong could our state estimate be, and did our proposed routing policy still beat current practice under that uncertainty?” If the answer is no, HOLD is the right product behavior.

## Review limits and source basis

This is a repository and documentation audit, not a new SUMO run, deployment test, security review, or field evaluation. It does not diagnose why the competition judges made their decision. The case facts above are grounded in the linked saved results and notes; proposed architecture, sample sizes, and exit gates are recommendations for a future phase. The primary external references used for traffic-model practice are the [FHWA Dynamic Traffic Assignment data requirements](https://ops.fhwa.dot.gov/publications/fhwahop13015/sec5.htm) and [calibration guidance](https://ops.fhwa.dot.gov/publications/fhwahop13015/sec8.htm), together with the linked Hong Kong government datasets and SUMO documentation.
