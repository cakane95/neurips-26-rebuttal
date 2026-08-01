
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

Across compliance regimes, exploiting the executed-action label helps in the intermediate regime: under medium compliance, `ETC-real` lowers regret over `ETC-rec`, which credits rewards to recommendations the farmer may have overridden. `ETC-adjusted` does not improve on `ETC-real` in Scenario 3 (Figure 1), where the short horizon leaves $\hat{\kappa}$ noisily estimated. The same pattern holds in Scenario 1 (Figure 2), where wider reward gaps make the estimation difference easier to detect and the benefit is more pronounced. Consistently with the paper's main findings, the gap between algorithms narrows under low compliance, where the farmer's fallback increasingly overrides recommendations and drives all learners toward similar realized behavior.

<figure align="center">
  <img src="scenario_3_adj.png" alt="Figure 1" width="85%">
  <figcaption><b>Figure 1:</b> Compliance-aware learning on Scenario 3 (hard deterministic). The three panels report cumulative pseudo-regret under full, medium, and low compliance, respectively.</figcaption>
</figure>

<br>

<figure align="center">
  <img src="scenario_1_adj.png" alt="Figure 2" width="85%">
  <figcaption><b>Figure 2:</b> Compliance-aware learning on Scenario 1 (easy deterministic). The three panels report cumulative pseudo-regret under full, medium, and low compliance, respectively.</figcaption>
</figure>

We stress that these are deliberately simple learners. Notably, even this minimal use of the recommendation/execution interface is sufficient to shift learning outcomes: the interface carries information that principled algorithms could exploit. Designing such algorithms is exactly the research the benchmark is built to enable, and which would be hidden by a folded corrupted kernel.

