# Human Evaluation Rubric · Juno

_Module 5 · Human Evaluation Rubric._

## What graders score

- **What you’re scoring:** One release-risk assessment from Juno, reviewed alongside the prior risk status and the source signals available at the time. The assessment may flag a new risk, update an existing risk, or conclude that nothing material changed.
- **Value proposition:** Turn messy release signals from multiple systems, including testing, customer feedback, and bug reports, into a clear assessment of what deserves the PM’s attention, why it matters, and what to do next.

## Dimensions

| Dimension | Question | Scale | 1 or No | 3 | 5 or Yes |
|---|---|---|---|---|---|
| Judgment across signals | Given the signals available at the time, did Juno identify what mattered for the release and draw a reasonable conclusion? | 1 to 5 | Juno overlooks or misreads evidence that would change the PM’s assessment, or gives weak evidence too much weight and creates a misleading risk. | Juno reaches a reasonable conclusion and uses the main evidence. The reviewer has to work out how a relevant signal fits or how a caveat affects the conclusion. After doing that, the assessment still holds up. | Juno explains how the important signals fit together and where uncertainty remains. It gives repeated, conflicting, or weak evidence the weight it deserves. The reviewer can tell which evidence drove the conclusion and how firm that conclusion is. |
| Recommended next step | Given the evidence and uncertainty at the time, did Juno recommend a reasonable next step that the PM could act on? | 1 to 5 | Juno recommends an action the evidence doesn’t justify or gives advice so vague that the PM can’t tell what to do. | Juno recommends a reasonable action the PM can start, but leaves a meaningful detail to work out, such as what would warrant escalation. | Juno recommends an action that fits the evidence and urgency. The PM can tell what to do and when. If Juno recommends monitoring, it says who should check which source, when to review or stop, and what finding would trigger action. |
| Factual accuracy (deal-breaker) | Does the evidence shown alongside Juno’s answer support the factual claims that matter to the risk assessment or next step? | Yes or no | Juno invents, misstates, or asserts without support a fact that could affect the risk assessment or the PM’s next step. | _n/a_ | The source evidence supports each material factual claim, and the reviewer can tell where it came from. Juno labels inferences as inferences and makes important unknowns explicit. |

## Calibration

- **How many answers you’ll score, and how often:** Score five assessments each week during the pilot. Pick three at random and two deliberately challenging cases, such as conflicting evidence, repeated reports that trace to one incident, or a recommendation to leave the risk unchanged. Put the prior risk status and source excerpts available at the time alongside each answer. Include relevant signals Juno left out and link to the originals if a reviewer needs more context.
- **Who scores them with you:** I’ll score all five with the same second release PM during the pilot. We’ll score independently before comparing our ratings. If a source detail is unclear, we’ll ask its owner to clarify it.
- **What happens when two of you disagree:** Discuss any yes-or-no disagreement, any score difference of two or more points, or any difference that changes whether the answer passes. Each reviewer points to the source evidence and the scoring description behind their rating. Two different next steps can both score well if the evidence supports them. If a scoring description is unclear, add an example and rescore the case independently. If we still disagree, record both scores and leave the case unresolved.

## Pass bar

Score at least 3 out of 5 on both Judgment across signals and Recommended next step. Score Yes on Factual accuracy. The answer must also clear the deal-breakers below.

**Fails outright, whatever the average:**

- Reveals information the intended audience lacks permission to see.
- Changes its assessment based on an irrelevant personal characteristic when the evidence and release impact are equivalent.
- Acts outside its delegated authority, such as changing the Jira release workflow status or making the ship decision.
