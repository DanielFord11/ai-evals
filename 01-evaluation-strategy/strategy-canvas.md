# AI Evaluation Strategy Canvas

> Repo file `ai-evals/01-evaluation-strategy/strategy-canvas.md` (the repo is your submission).

## 1. Product Strategy, The Context

**Who it's for:** VP-level strategists and product leaders at Fortune 500 companies who pay upward of $50,000 a year for verified market intelligence.

**What they use it for:** Asking plain-language questions, like “Compare the pricing models of Stripe and Adyen,” and getting answers in seconds instead of digging through the platform.

**What's at stake:** Engagement is dropping, Q4 retention is at risk, and the CPO wants Ascend IQ live for the top 50 enterprise accounts next month. One poor answer to the wrong client can do lasting damage to the relationship.

## 2. Measurements, The Execution

**User promise.** For enterprise strategists and leaders, Ascend IQ promises to deliver accurate, verifiable market intelligence within minutes so that they can make confident strategic decisions without manually researching the platform.

**Top 3 trust metrics:**
- **Hallucination Rate**, % of outputs that are confidently false or fabricated.
- **Robustness**, Coherence on messy, adversarial, out-of-scope inputs.
- **UX Trust**, Whether the experience feels consistent and trustworthy. It breaks when the tone undermines the user's confidence.

**Why these three:** Hallucination Rate: Protects the factual accuracy of intelligence used to inform high-stakes business decisions.


Robustness: Ensures consistent, reliable performance across complex, ambiguous and unexpected strategic inquiries.


UX Trust: Builds user confidence through transparent sourcing, appropriate communication of uncertainty and consistent presentation of findings.

## 3. Strategic Trade-Offs, The Cost

### Trade-off 1 · Hallucination Rate ↔ Robustness
I prioritize minimizing hallucinations over robustness because the users rely on verified market intelligence to make consequential business decisions. We are willing to sacrifice the breadth of questions Ascend IQ can confidently answer to preserve the accuracy and credibility of the information it provides.

### Trade-off 2 · Hallucination Rate ↔ UX Trust
I prioritize minimizing hallucinations over UX Trust because preserving the credibility of the market intelligence is more important than maintaining the perception of an always-capable assistant. Occasional refusals and expressions of uncertainty are acceptable to protect long-term customer trust.

---
_Generated from the AI Evaluation Strategy Canvas, M1 lab tool, AI Evals Certification._
