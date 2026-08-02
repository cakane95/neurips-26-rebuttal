# NeurIPS 2026 Rebuttal Additional Results

This anonymous repository provides the additional figures referenced in our rebuttal. It is intended only to help reviewers inspect the outcomes of the diagnostic and additional-configuration experiments that cannot be fully conveyed in the rebuttal text.

The repository is organized as follows.

1. **Compliance-aware learning.**  
   Figures 1 and 2 compare `ETC-rec`, `ETC-real`, and `ETC-adjusted` on Scenarios 3 and 1, respectively. These experiments test whether the recommendation/execution interface carries usable information.

2. **Fully contextual learning scope.**  
   Figures 3 and 4 report additional results in the fully contextual setting, where context affects both rewards and transitions. Figure 3 covers the four scenarios under full compliance, while Figure 4 repeats the compliance-aware evaluation on Scenario 3.

3. **Dynamic contexts.**  
   Figures 5 and 6 report additional results with dynamic contexts, where contexts are resampled within the episode. Figure 5 covers the four scenarios under full compliance, while Figure 6 repeats the compliance-aware evaluation on Scenario 3.

These results support the two main rebuttal points: the recommendation/execution interface changes learning outcomes, and the benchmark behavior is not limited to the reward-contextual static setting used in the main paper.

## Compliance Aware Learning

To test whether the recommendation/execution interface carries usable information, we ran an additional diagnostic experiment on Scenarios 1 and 3. We compare the original recommendation-update ETC (`ETC-rec`) with two variants: `ETC-real`, which updates on the executed action $a^{\mathrm{real}}$, and `ETC-adjusted`, which additionally estimates $\hat{\kappa}(a^{\mathrm{real}} \mid a^{\mathrm{rec}})$ and selects the recommendation with the best expected realized value.

### ETC-adjusted

During exploration, the learner records the recommendation--execution pairs returned by the environment. For each recommended action $a^{\mathrm{rec}}$ and executed action $a^{\mathrm{real}}$, it increments a count:

$$N(a^{\mathrm{rec}}, a^{\mathrm{real}}) \leftarrow N(a^{\mathrm{rec}}, a^{\mathrm{real}}) + 1$$

The empirical compliance matrix is then obtained by normalizing each row:

$$\hat{\kappa}(a^{\mathrm{real}} \mid a^{\mathrm{rec}}) = \frac{N(a^{\mathrm{rec}}, a^{\mathrm{real}})}{\sum_b N(a^{\mathrm{rec}}, b)}$$

If a recommendation has never been observed, we use the identity row as a defensive default. In our ETC setting, this rarely matters because forced exploration plays every admissible recommendation before commitment. At commitment time, the learner first estimates the value of actions as actually executed:

$$Q_{\mathrm{exec}}(s, a) = \hat{r}(s, a) + \gamma \hat{P}(s, a)^\top V$$

These estimates are learned from the executed action $a^{\mathrm{real}}$, not from the recommendation. The learner then evaluates recommendations by their expected realized value after the compliance channel:

$$Q_{\mathrm{rec}}(s, a^{\mathrm{rec}}) = \sum_{a^{\mathrm{real}}} \hat{\kappa}(a^{\mathrm{real}} \mid a^{\mathrm{rec}}) Q_{\mathrm{exec}}(s, a^{\mathrm{real}})$$

The committed policy selects the admissible recommendation with the largest $Q_{\mathrm{rec}}$. Updating on the executed action corrects credit assignment, while the $\hat{\kappa}$-based step additionally plans over the empirical recommendation--execution mapping.

---

Across compliance regimes, exploiting the executed-action label helps in the intermediate regime: under medium compliance, `ETC-real` lowers regret over `ETC-rec`, which credits rewards to recommendations the farmer may have overridden. `ETC-adjusted` does not improve on `ETC-real` in Scenario 3 (**Figure 1**), where the short horizon leaves $\hat{\kappa}$ noisily estimated. The same pattern holds in Scenario 1 (**Figure 2**), where wider reward gaps make the estimation difference easier to detect and the benefit is more pronounced. Consistently with the paper's main findings, the gap between algorithms narrows under low compliance, where the farmer's fallback increasingly overrides recommendations and drives all learners toward similar realized behavior.

<figure align="center">
  <img src="scenario_3_adj.png" alt="Figure 1" width="85%">
  <figcaption><b>Figure 1:</b> Compliance-aware learning on Scenario 3 (hard deterministic). The three panels report cumulative pseudo-regret under full, medium, and low compliance, respectively.</figcaption>
</figure>

<br>

<figure align="center">
  <img src="scenario_1_adj.png" alt="Figure 2" width="85%">
  <figcaption><b>Figure 2:</b> Compliance-aware learning on Scenario 1 (easy deterministic). The three panels report cumulative pseudo-regret under full, medium, and low compliance, respectively.</figcaption>
</figure>

<br>

Notably, even this minimal use of the recommendation/execution interface is sufficient to shift learning outcomes: the interface carries information that principled algorithms could exploit. Designing such algorithms is exactly the research the benchmark is built to enable, and which would be hidden by a folded corrupted kernel.

## Additional Configurations

### Fully Contextual

Our main study focuses on the reward-contextual learning scope, where soil heterogeneity enters through immediate returns while transition dynamics are shared. To assess whether the reported behavior is specific to that assumption, we additionally evaluate the four difficulty scenarios in the *fully contextual* learning scope, in which the context governs both rewards and transitions. Here the coupling between land productivity and tree-cutting risk is active: more productive contexts carry a higher cutting probability $p^{c}_{\mathrm{cut}}$, so contextual variation affects the delayed-return dynamics rather than the immediate rewards alone. **Figure 3** reports cumulative pseudo-regret under full compliance across the four scenarios.

<figure align="center">
  <img src="fully_contextual_scenarios.png" alt="Figure 3" width="85%">
  <figcaption><b>Figure 3:</b> 
  Cumulative pseudo-regret under full compliance across the four benchmark scenarios in the fully contextual learning scope. The top row shows easy scenarios with larger action and context gaps and lower reward noise; the bottom row shows hard scenarios with tighter gaps and higher noise. The left column corresponds to deterministic tree dynamics ($p_{\mathrm{cut}}=0$), while the right column introduces stochastic cutting risk ($p_{\mathrm{cut}}=0.15$).</figcaption>
</figure>

<br>

The results are qualitatively consistent with the reward-contextual regime. The algorithm rankings are preserved: **IMED-RL** variants remain competitive across scenarios, **ETC** performance depends on the chosen exploration budget, while **UCRL3** trails as its slower elimination of sub-optimal actions is
costly over the short horizon. The same compression pattern also holds: performance differences widen in the easy deterministic scenario and narrow under the combined pressure of tight reward gaps and stochastic cutting risk (hard stochastic), where all learners are pushed toward similar regret. That these trends persist even when the context is allowed to drive the transition dynamics indicates that the paper's findings are not an artifact of the reward-contextual assumption.

#### Compliance-aware evaluation.
We repeat the compliance-aware evaluation of Scenario~3 (hard deterministic) in the *fully contextual* learning scope. **Figure 4** reports cumulative pseudo-regret across compliance regimes. We observe the same pattern as in the reward-contextual scope: the ranking is largely preserved under medium compliance, and performance differences compress under low compliance as the `baseline` fallback increasingly overrides restorative recommendations. This confirms that the effect of farmer compliance on realized performance is not specific to the reward-contextual learning scope.

<figure align="center">
  <img src="compliance_fully_contextual.png" alt="Figure 4" width="85%">
  <figcaption><b>Figure 4:</b> 
  Compliance-aware evaluation on Scenario 3 (hard deterministic) in the fully contextual learning scope. The three panels report cumulative pseudo-regret under full, medium, and low compliance, respectively. Since tree-cutting risk is absent in this scenario, differences across panels isolate the effect of farmer compliance on realized performance.</figcaption>
</figure>

<br>

### Dynamic Contexts

The main study samples the context once per episode to reflect immutable soil properties. To probe the other end of the context-dynamics axis, we evaluate the four difficulty scenarios under full compliance with *dynamic* contexts, where the context is resampled within the episode to model transient conditions. **Figure 5** reports cumulative pseudo-regret across the four scenarios.

<figure align="center">
  <img src="dynamic_contexts_scenarios.png" alt="Figure 5" width="85%">
  <figcaption><b>Figure 5:</b> 
  Cumulative pseudo-regret under full compliance across the four benchmark scenarios with dynamic context. The top row shows easy scenarios with larger action and context gaps and lower reward noise; the bottom row shows hard scenarios with tighter gaps and higher noise. The left column corresponds to deterministic tree dynamics ($p_{\mathrm{cut}}=0$), while the right column introduces stochastic cutting risk ($p_{\mathrm{cut}}=0.15$).</figcaption>
</figure>

<br>

The dynamic-context setting yields results that are broadly consistent with the static setting, while revealing one important difference. **ETC** remains sensitive to the choice of exploration budget. **UCRL3** continues to lag behind the other methods, as its wide confidence sets lead to slow elimination of suboptimal actions, a limitation that is amplified by the short horizon. As in the static setting, performance differences are compressed when tight reward gaps are combined with stochastic cutting risk.

The main difference concerns the contextual variants of IMED-RL. **GlobalIMED-RL**, which pools samples across contexts, remains robust under context resampling. In contrast, **SemiLocalIMED-RL**, which learns context-conditioned reward estimates, loses the advantage it had in the static setting. When contexts are resampled within an episode, each context-specific estimate receives fewer observations; under the short horizon considered here, these estimates become too noisy to provide a reliable benefit. Thus, the dynamic-context setting does not merely reproduce the static results: it changes which contextual assumptions are useful. This confirms that the context-dynamics axis introduces a meaningful source of variation in the benchmark.

#### Compliance-aware evaluation.

We repeat the compliance-aware evaluation of Scenario 3 (hard deterministic) under dynamic contexts. **Figure 6** reports cumulative pseudo-regret across compliance regimes. The results are consistent with the static-context setting: under medium compliance, the relative ranking of algorithms is largely preserved, while under low compliance performance differences become smaller. This compression occurs because the `baseline` fallback is executed more often, reducing the effective influence of restorative recommendations. These results indicate that the impact of farmer compliance on realized performance is not an artifact of static contexts, but persists when parcel contexts are resampled over time.

<figure align="center">
  <img src="compliance_dynamic_contexts.png" alt="Figure 6" width="85%">
  <figcaption><b>Figure 6:</b> 
  Compliance-aware evaluation on Scenario 3 (hard deterministic) with dynamic contexts. The three panels report cumulative pseudo-regret under full, medium, and low compliance, respectively. Since tree-cutting risk is absent in this scenario, differences across panels isolate the effect of farmer compliance on realized performance.</figcaption>
</figure>

<br>
