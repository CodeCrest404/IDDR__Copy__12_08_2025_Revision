# Response to Reviewers

**Manuscript Title:** A Congestion Severity-Driven Framework for Adaptive Traffic Control in Vehicular Ad Hoc Networks (VANETs)  
**Journal:** International Journal of Intelligent Transportation Systems Research  
**Decision:** Major Revision

We thank the Editor and the Reviewers for the careful reading of our manuscript and for the constructive suggestions. The comments were very helpful in identifying places where the presentation could be made clearer, especially in the methodology, simulation setup, and results discussion. We have revised the manuscript accordingly and provide our point-by-point responses below.

## Reviewer #1

We sincerely thank the reviewer for the detailed and thoughtful comments. We appreciate the positive overall assessment of the contribution, and we found the specific suggestions especially useful for improving the clarity and reproducibility of the paper. We address each point below.

### Comment 1

Eq. (5) is duplicated from Eq. (1). A similar issue also appears in Eq. (16). Moreover, some definitions (e.g., road segment length) have also been introduced multiple times, which is unnecessary.

### Response

We agree with this comment. In revising the manuscript, we noticed that a few expressions had indeed been repeated unnecessarily. We have now removed duplicated equations and replaced those repetitions with references to the original definitions. We also cleaned up repeated symbol explanations so that the notation is introduced once and then used consistently throughout the methodology section.

### Changes Made in Manuscript

- In the congestion-detection subsection, the repeated road-capacity expression was removed and replaced by a reference to the original capacity equation.
- In the dynamic weight-update subsection, the normalized density expression was also replaced with a cross-reference to the previously defined density equation.
- Repeated variable definitions were streamlined across the methodology section.

---

### Comment 2

In Algorithm 2, the calculations related to the current distances from the sender, D_0 and D_5, are not mentioned in the main text. Moreover, in Eq. (12), the second and third conditions for determining R are represented only by two arrows, whose meanings are only implicitly revealed later in Algorithm 2. This may cause confusion for readers. It is recommended that the complete conditional determination of the relative score R should be at least briefly clarified as well.

### Response

We agree that this part was underexplained in the earlier version. In the revised manuscript, we now define \(D_0\) explicitly as the current Euclidean distance between sender and receiver, and \(D_5\) as the Euclidean distance between the sender and the receiver's fifth-last recorded position. We also explain directly in the text that \(D_0 < D_5\) means that the receiver is moving toward the sender, while \(D_0 \geq D_5\) means that it is moving away.

We have also replaced the arrow-only notation in the relevance equation with explicit mathematical conditions. In addition, the surrounding discussion has been expanded so that the reader can understand the full logic of the relevance score without depending only on the pseudocode. The revised text now explains the three main cases:

- vehicles traveling on the same road obtain the highest relevance,
- vehicles on converging trajectories obtain an intermediate relevance,
- vehicles moving away from the sender or along nearly parallel irrelevant roads obtain the lowest relevance.

This revision is also consistent with the relevance interpretation used in the cited VRDD-based dissemination framework, which helped us make this section more explicit.

### Changes Made in Manuscript

- Added textual definitions of \(D_0\) and \(D_5\) in the relevance-based dissemination subsection.
- Replaced the symbolic arrow conditions in the relevance equation with explicit conditions involving \(D_0\) and \(D_5\).
- Expanded the prose around Eq. (12) and Algorithm 2 to explain the full logic of the relevance score.

---

### Comment 3

In Algorithm 3, the context-aware weights \(\omega_i\) are computed with the Urgency Level U and the Time Factor T as inputs. However, the definitions of these two variables are not clearly described in this paper. Since the authors explicitly consider the time-of-day factor, does it imply that the traffic demands in the simulation are also time-varying? Alternatively, is the value of the Time Factor determined by traffic density? At present, these aspects remain unclear.

### Response

We agree that these variables needed to be defined much more clearly.

- The urgency level \(U \in [0,1]\) is now defined as a normalized function of the assigned TTL level, specifically \(U = TTL/4\), so that greater congestion severity corresponds to greater dissemination urgency.
- The time factor \(T \in [0,1]\) is now explicitly described as a policy-context variable used to bias forwarding preference during peak versus off-peak periods, with \(T=1\) for peak windows and \(T=0\) for off-peak windows.

We have also clarified that \(T\) does not itself generate time-varying demand in the simulator. Rather, it is used only to modulate forwarding behavior under a given traffic-density condition.

### Changes Made in Manuscript

- Added explicit definitions of \(U\) and \(T\) in the context-aware weighting subsection.
- Clarified the role of time factor \(T\) relative to traffic demand generation.

---

### Comment 4

The authors use traffic density to represent different congestion levels in the road networks. How are these traffic demands distributed across the network? In addition, I would like to confirm whether this definition means that the total travel demand (i.e., the number of trips) can be directly obtained by multiplying the network area by the vehicle density.

### Response

We thank the reviewer for pointing this out. We agree that the earlier description was too brief. In the revised manuscript, we now explain that density is used as a scenario-control variable corresponding to the average number of active vehicles per square kilometer during a simulation run. It is therefore not meant to represent a literal area-times-trip-count calculation.

We also added a clearer description of demand generation. For each density level, traffic demand was generated randomly through a Python-based SUMO trip-generation workflow, with origin-destination pairs sampled over the admissible road network and regenerated across random seeds. This produces different congestion realizations under the same target density level.

### Changes Made in Manuscript

- Expanded the simulation-setup subsection to define how density is interpreted.
- Added explicit text that density represents active-vehicle occupancy rather than a direct trip-count formula.
- Added a description of the random SUMO-based trip-generation workflow.

---

### Comment 5

If the authors assume that all vehicles have access to V2V communication, this should be explicitly stated in the experimental settings. Otherwise, the penetration rate should be reported. In addition, the placement strategy and density of RSUs are not disclosed in the paper. It is recommended to provide these necessary experimental details to improve the reproducibility of the study.

### Response

We agree with this comment and have made these experimental assumptions explicit.

In the revised manuscript, we now state clearly that the study assumes full communication availability, meaning that all vehicles are equipped with GPS and IEEE 802.11p OBUs and therefore participate in both V2V and V2I communication.

We have also clarified the RSU deployment strategy. In both Manhattan and New Delhi, RSUs were placed manually with an approximately uniform spacing of 800 m across the network. In other words, the reported deployment is a fixed equal-spacing design and not the result of an RSU-placement optimization method.

### Changes Made in Manuscript

- Added an explicit full-participation communication assumption in the simulation setup.
- Added a clear description of the RSU placement method and spacing.

---

### Comment 6

In section "B. Selection of Parameters", although experiments are conducted on two different networks, only one figure is presented for the sensitivity analyses of w_1 and w_th, respectively. Are these results obtained from experiments on a single network or averaged across both networks? It is recommended to present the parameter selection results for both networks to better demonstrate the generalizability of the chosen parameter settings.

### Response

We thank the reviewer for this helpful observation. In the revised manuscript, we clarified the role of these parameter-selection plots more carefully. The \((w_1,w_2,w_3)\) and \(w_{th}\) plots are now described as representative sensitivity analyses used to identify a stable operating point, rather than as evidence of separately optimized tuning for each network.

We also added text stating that the selected values were then kept unchanged in both Manhattan and New Delhi so that the comparative evaluation reflects how well a single operating configuration transfers across both topologies.

For the \(k\)-selection study, separate results for Manhattan and New Delhi were already included, and we retained that distinction in the revised version.

### Changes Made in Manuscript

- Revised the wording in the parameter-selection subsection to describe the \((w_1,w_2,w_3)\) and \(w_{th}\) figures as representative sensitivity analyses.
- Added text stating that the chosen values were reused unchanged in both evaluated networks.

---

### Comment 7

Although the authors claim that an excessively small w_th introduces additional communication burden, it also results in an increase in average travel time. Generally speaking, if communication overhead is ignored, more accurate and timely routing weights would allow travelers to make more informed routing decisions, thereby improving network efficiency, or at least achieving performance comparable to the case of w_th=0.2. However, the results shown in Fig. 5 do not reflect this expectation. The authors are encouraged to provide further discussion and interpretation.

### Response

We agree that this point required a better explanation. In the revised manuscript, we now discuss more clearly why an excessively small \(w_{th}\) can hurt performance even though it makes the system more reactive.

When \(w_{th}\) is too small, even minor fluctuations in traffic conditions trigger repeated weight updates. This increases control traffic, causes repeated route recomputation, and can redirect many vehicles at nearly the same time toward newly preferred links. As a result, the system becomes overly reactive and may exhibit route oscillation and higher channel contention. Therefore, the extra responsiveness does not necessarily translate into better network-level travel time.

We now describe this explicitly as a stability-versus-reactivity trade-off, which is why the intermediate value \(w_{th}=0.2\) gives the best overall balance in our experiments.

### Changes Made in Manuscript

- Expanded the discussion of \(w_{th}\) in the parameter-selection subsection.
- Added the explanation of route oscillation, repeated recomputation, and control-instability effects for very small thresholds.

---

### Comment 8

In the subsection "Estimation of k", the authors claim that the evaluation metrics include average travel time, distribution of congestion, and routing stability. However, the results for the latter two metrics are not presented in the paper.

### Response

We agree with this comment. The previous wording was broader than the evidence actually presented in that subsection. We have therefore revised the text so that the \(k\)-selection discussion is now described primarily in terms of average travel time, while reroute-count trends are mentioned only as a qualitative indicator of route stability. The unsupported reference to directly presented congestion-distribution results in that subsection has been removed.

### Changes Made in Manuscript

- Revised the wording in the \(k\)-selection subsection so that the claimed evaluation basis matches the results actually shown.

---

### Comment 9

In section "C. Analysis and Discussion", the arrangement order of the figures presenting the results is inconsistent with the order of the corresponding discussions in the text. For example, the discussion on Environmental Impact appears at the end of the section, while the corresponding figures are presented in the third position. Unless this arrangement is intentional, it is recommended to reorganize either the figures or the subsection order to improve consistency and readability.

### Response

We agree. In the revised manuscript, we reorganized the discussion order so that it follows the figure sequence more closely. In particular, the Environmental Impact discussion has been moved earlier in the results discussion so that it aligns better with the placement of the CO\(_2\) figures and improves readability.

### Changes Made in Manuscript

- Reordered the discussion subsections in the Analysis and Discussion section for better alignment with figure order.

---

## Reviewer #2

We sincerely thank the reviewer for the positive assessment of the manuscript and for recognizing the novelty and clarity of the proposed ICDDR framework. We appreciate the encouraging feedback.

Although no specific technical revisions were requested in this report, the manuscript has been improved further in the revised version, particularly in response to the methodological and presentation-related comments raised by Reviewer #1. These improvements include:

- clearer definitions of dissemination and weighting variables,
- improved reproducibility details for simulation assumptions and RSU deployment,
- reduced duplication in the methodology,
- better alignment between figures and discussion.

---

## Closing Note

We once again thank the Editor and the Reviewers for their time, care, and constructive feedback. We believe that the revised manuscript is now clearer, better organized, and more reproducible, and we hope it will be found suitable for reconsideration.
