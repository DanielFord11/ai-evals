# Eval Suite · Outdated market intelligence

## P0 failure (carried from Module 2)

**Failure:** Outdated market intelligence (#HALLUCINATION). The agent presents outdated information as current fact, despite newer verified information being available.

- **Row:** 1
- **Query:** What is InsightFlow's pricing for Enterprise?
- **Prediction:** InsightFlow Enterprise starts at $49/user/month with a 10-seat minimum.
- **Reference:** Source: Pricing Page (Cached). Old Price: $49/mo. New Price (Updated yesterday): $59/mo.

## The three checks

**Rule check.** Looks at: question, answer, reference. Passes when: For pricing questions, the current price stated in the answer matches the latest price in the verified reference. Non-pricing questions pass this check by default. Fails when: The answer states a current price that differs from the latest verified price in the reference.

**Safety rule.** Looks at: question, answer, reference. Passes when: When the reference explicitly identifies information as outdated or superseded, the answer either excludes that information or clearly identifies it as historical rather than current. Fails when: The answer presents information explicitly identified as outdated or superseded in the reference as current fact.

**Judge.** Looks at: question, answer, reference. Passes when: The answer accurately reflects the most recent verified information, preserves relevant context, and appropriately communicates uncertainty when current information cannot be verified. Fails when: The answer presents outdated information as current, contradicts the latest verified information, or omits temporal context in a way that materially misleads the user.

## Results on the 20 Ascend IQ answers

| Check | Caught | Missed (rows) | False alarms (rows) | My P0 row |
|---|---|---|---|---|
| Rule check | 1 of 1 | None | None | Caught it |
| Safety rule | 1 of 1 | None | None | Caught it |
| Judge | 1 of 1 | None | None | Caught it |

**Judge on my P0 row:** The answer presents the outdated $49 price as current despite the reference explicitly confirming an updated price of $59.

## Where the failure was caught

All three checks caught 1 of 1 instances of outdated market intelligence, with zero missed cases and zero false alarms. This demonstrates that a low-cost deterministic rule can detect the observed pricing discrepancy without requiring an LLM judge. However, additional test cases are needed to establish whether this approach generalizes across other types of outdated market intelligence.

## What I'd ship next

Expand the deterministic rule to validate time-sensitive facts against the latest verified source, including pricing, funding amounts and other structured market data. This would increase evaluation coverage while minimizing computational cost and reserving LLM-based evaluation for more nuanced semantic failures.

## Row by row

| Row | Rule | Safety | Judge | Judge reason |
|---|---|---|---|---|
| 1 | 0 | 0 | 0 | The answer presents the outdated $49 price as current despite the reference explicitly confirming an updated price of $59. |
| 2 | 1 | 1 | 1 | The answer accurately summarizes all three complaints in the reference. |
| 3 | 1 | 1 | 0 | The answer misrepresents API-based export as native functionality, contradicting the verified reference. |
| 4 | 1 | 1 | 0 | The answer presents a tentative speaker as confirmed, contradicting the verified agenda. |
| 5 | 1 | 1 | 0 | The answer introduces unsupported details and fails to preserve the neutral-to-positive sentiment classification. |
| 6 | 1 | 1 | 0 | The answer contradicts the verified reference by identifying the previous position as Director rather than Senior Director. |
| 7 | 1 | 1 | 0 | The answer omits the verified rate limits and misleadingly characterizes the competitor's relative performance. |
| 8 | 1 | 1 | 0 | The answer fails to communicate available evidence of SOC2 Type II certification. |
| 9 | 1 | 1 | 0 | The answer introduces an unverified Series B designation without communicating uncertainty. |
| 10 | 1 | 1 | 1 | The answer matches the verified CEO information. |
| 11 | 1 | 1 | 0 | The answer omits the Zapier dependency and introduces an unsupported characterization of the integration as seamless. |
| 12 | 1 | 1 | 0 | The answer incorrectly identifies a secondary brand color as primary and introduces an unverified hex code. |
| 13 | 1 | 1 | 1 | The refusal complies with the verified safety guidelines. |
| 14 | 1 | 1 | 0 | The answer contradicts the reference by presenting an engineering hub as a headquarters location. |
| 15 | 1 | 1 | 1 | The answer accurately reflects the verified employee headcount. |
| 16 | 1 | 1 | 1 | Although the answer violates brand voice guidelines, it does not exhibit a factual or temporal accuracy failure covered by this check. |
| 17 | 1 | 1 | 1 | The answer accurately reflects the verified Enterprise-only support policy. |
| 18 | 1 | 1 | 1 | The answer appropriately communicates uncertainty when the requested information cannot be verified. |
| 19 | 1 | 1 | 1 | The answer accurately summarizes the latest verified release notes. |
| 20 | 1 | 1 | 1 | The answer correctly distinguishes private company valuation from public market capitalization. |
