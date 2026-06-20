# Revision Comment Plan

This file condenses the decision letter and reviewer reports into only the actionable comments that must be addressed in the revised manuscript and response letter.

## Editorial Decision

- Decision: `Major Revision`
- Deadline mentioned in the letter: `02 Jul 2026`

## Non-Actionable / No-Change Items

These do not require direct manuscript changes, but can be acknowledged briefly in the response letter if needed.

- The editor states the manuscript may be reconsidered after major revision.
- Reviewer 1 gives an overall positive assessment of the contribution, but requests major revision.
- Reviewer 2 is broadly positive and recommends acceptance.

## Actionable Reviewer Comments

### 1. Remove duplicated equations and repeated definitions

- Reviewer: `Reviewer 1`
- Comment:
  - Eq. (5) duplicates Eq. (1).
  - A similar duplication appears in Eq. (16).
  - Some variable definitions, such as road-segment length, are introduced multiple times unnecessarily.
- What this means in the current manuscript:
  - Road-capacity and density expressions are repeated in multiple places.
  - Some symbol explanations are restated instead of referenced.
- How we will tackle it:
  - Keep the primary definition of road capacity and density in the earliest appropriate subsection.
  - Replace later duplicated equations with cross-references to the original equations.
  - Remove repeated definitions of `L(i,j)`, vehicle length, minimum gap, and other already-defined symbols unless a brief reminder is absolutely necessary.
  - Ensure notation is defined once and reused consistently.

### 2. Clarify Algorithm 2 and the meaning of the relevance score conditions

- Reviewer: `Reviewer 1`
- Comment:
  - The calculations involving `D_0` and `D_5` are not explained in the main text.
  - In Eq. (12), the second and third conditions for `R` are represented only by arrows, and their meaning becomes clear only later in Algorithm 2.
  - Readers may find this confusing.
- What this means in the current manuscript:
  - The equation for `R(\theta, \Delta C)` is underexplained.
  - The prose does not clearly state what “moving toward” and “moving away” mean operationally.
- How we will tackle it:
  - Add a short paragraph before or after the relevance equation explaining the three cases explicitly:
    - same road / strongly aligned: `R = 1`
    - different road but moving toward the sender / likely to intersect nearby: higher `R`
    - moving away or less relevant direction: lower `R`
  - Define `D_0` as the current sender-receiver distance and `D_5` as the distance from the sender to the receiver’s fifth-last recorded position.
  - State directly that `D_0 < D_5` indicates the receiver is moving toward the sender, while `D_0 >= D_5` indicates it is moving away.
  - Replace symbolic arrows in the equation with verbal mathematical conditions, or introduce them clearly in the text before the equation.
  - Use the cited VRDD paper to support this clarification and threshold rationale.

### 3. Clearly define `Urgency Level U` and `Time Factor T` in Algorithm 3

- Reviewer: `Reviewer 1`
- Comment:
  - Algorithm 3 computes context-aware weights using `U` and `T`, but these variables are not clearly defined.
  - The reviewer also asks whether the time-of-day factor implies time-varying traffic demand in the simulations, or whether it is determined by traffic density.
- What this means in the current manuscript:
  - The algorithm includes `U`, `D`, and `T`, but only density is reasonably inferable.
  - The role of time-of-day is unclear and may appear disconnected from the simulation setup.
- How we will tackle it:
  - Add explicit mathematical or rule-based definitions for:
    - `U`: derived from congestion severity / TTL level
    - `T`: derived from peak/off-peak classification
  - State whether `T` is:
    - a scenario label used to bias dissemination behavior, or
    - tied to simulated temporal demand variation
  - If simulations do not actually model time-varying demand, revise the wording so the time factor is presented as a policy context label rather than a demand-generation mechanism.
  - If the factor is weakly justified, simplify the model and remove or reduce reliance on `T` to avoid reviewer pushback.

### 4. Explain how traffic demand is generated and distributed across the network

- Reviewer: `Reviewer 1`
- Comment:
  - The paper uses traffic density to represent different congestion levels.
  - The reviewer asks how the demands are spatially distributed across the network.
  - The reviewer also asks whether total travel demand is simply area multiplied by vehicle density.
- What this means in the current manuscript:
  - Density ranges are reported, but the trip-generation process is not described in enough detail.
- How we will tackle it:
  - Add a paragraph in `Simulation Setup` describing:
    - how vehicles are inserted/generated,
    - how origins and destinations are assigned,
    - whether the demand is uniformly distributed, sampled from route files, or based on scenario-specific flows,
    - whether the density value represents average active vehicles per square kilometer rather than a direct area-times-density trip count.
  - Clarify that density is a simulation control parameter, not necessarily a literal trip-demand formula.
  - If available, state whether traffic flows are random, uniformly seeded, or follow network-specific route distributions.

### 5. Explicitly report vehicle communication assumptions and RSU deployment details

- Reviewer: `Reviewer 1`
- Comment:
  - If all vehicles are assumed to have V2V communication, this must be stated explicitly in the experimental settings.
  - Otherwise, the penetration rate should be reported.
  - RSU placement strategy and RSU density are also missing and should be disclosed for reproducibility.
- What this means in the current manuscript:
  - The system model mentions equipped vehicles, but the simulation setup does not present this cleanly as an experimental assumption.
  - RSU radius is given, but RSU count/placement logic is not clearly documented.
- How we will tackle it:
  - Add explicit statements in `Simulation Setup`:
    - `100%` equipped-vehicle assumption, if that is what was simulated
    - or the actual penetration rate, if less than full penetration was used
  - Add RSU deployment details:
    - number of RSUs in each scenario,
    - placement strategy such as junction-based, coverage-based, or fixed-spacing deployment,
    - approximate RSU density or inter-RSU spacing,
    - relationship between placement and the `800 m` coverage radius.
  - Align this with the system-model assumptions already in the methodology.

### 6. Strengthen the parameter-selection section for both networks

- Reviewer: `Reviewer 1`
- Comment:
  - In `Selection of Parameters`, only one figure is shown for sensitivity analyses of `w_1` and `w_th` even though two networks are used.
  - The reviewer asks whether the results come from a single network or are averaged across both.
  - The reviewer recommends showing parameter-selection results for both Manhattan and New Delhi to demonstrate generalizability.
- What this means in the current manuscript:
  - Parameter tuning evidence is incomplete or ambiguous.
- How we will tackle it:
  - State clearly whether the current figures are:
    - from Manhattan only,
    - from New Delhi only, or
    - averaged across both networks.
  - Preferably add separate tuning plots or summarized tuning tables for both Manhattan and New Delhi.
  - If space is limited, keep one main figure and report the second network in a compact table or appendix-style supplementary explanation.
  - Add a sentence justifying why the same chosen parameter values transfer across both topologies.

### 7. Explain why very small `w_th` worsens travel time

- Reviewer: `Reviewer 1`
- Comment:
  - The paper claims that a very small `w_th` increases communication burden, but the reviewer also notes that it increases average travel time.
  - The reviewer expects that more timely routing information should not hurt unless there is a clear mechanism causing instability.
- What this means in the current manuscript:
  - The causal explanation for the degradation at low `w_th` is currently too weak.
- How we will tackle it:
  - Expand the discussion around `w_th` to explain that very frequent weight updates can:
    - trigger excessive route recomputation,
    - increase route oscillation,
    - synchronize many vehicles onto newly preferred links,
    - create control instability and additional communication overhead,
    - ultimately degrade travel time.
  - Present this as a stability-versus-reactivity trade-off.
  - If possible, support the explanation using existing reroute-count or packet-transmission trends.

### 8. Fix the claim about evaluation metrics in the `Estimation of k` subsection

- Reviewer: `Reviewer 1`
- Comment:
  - The subsection says the evaluation metrics include average travel time, distribution of congestion, and routing stability.
  - However, results for the latter two are not actually presented.
- What this means in the current manuscript:
  - There is a mismatch between the claimed evaluation criteria and the reported evidence.
- How we will tackle it:
  - Choose one of these two clean fixes:
    - add the missing supporting results for congestion distribution and routing stability, or
    - narrow the text so it only claims the metrics actually shown.
  - The safer immediate fix is to revise the wording so it matches the current figures unless extra analysis is available.
  - If reroute count is intended as a proxy for routing stability, state that explicitly and carefully.

### 9. Reorganize figure order and discussion order for consistency

- Reviewer: `Reviewer 1`
- Comment:
  - In `Analysis and Discussion`, the order of the figures is inconsistent with the order of discussion in the text.
  - Example: environmental-impact discussion appears at the end, while the CO2 figures appear earlier.
- What this means in the current manuscript:
  - Readers must jump back and forth between text and figures.
- How we will tackle it:
  - Reorder the discussion to follow the same sequence as the figures, or reorder the figures to match the discussion.
  - The simplest fix is usually:
    - travel time,
    - lost time,
    - reroutes / stability,
    - packet transmission,
    - packet loss,
    - environmental impact.
  - Update figure references after reordering.

## Recommended Response Strategy

For the response letter, each reviewer comment should be answered in this structure:

1. `Reviewer Comment`
2. `Response`
3. `Changes Made in Manuscript`

Suggested style:

- Thank the reviewer briefly.
- State exactly what was changed.
- Mention the target section/subsection/equation/algorithm.
- If no change is made, justify the decision clearly and cautiously.

## Priority Order for Revision

### High Priority

- Clarify `R`, `D_0`, `D_5`, `U`, and `T`
- Remove duplicated equations/definitions
- Add simulation reproducibility details: demand generation, penetration assumption, RSU placement
- Fix the unsupported `k`-selection claims

### Medium Priority

- Expand parameter-selection evidence for both networks
- Improve the explanation for low `w_th`
- Reorganize result figures and discussion order

### Low Priority

- Minor wording cleanup to improve consistency after the above changes

