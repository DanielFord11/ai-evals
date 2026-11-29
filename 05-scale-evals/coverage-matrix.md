# Module 5 · Coverage Matrix · AI Voice Agent

## Coverage Row

| Product | Hallucination Rate | Fairness | Latency | UX Trust | Robustness |
|---|---|---|---|---|---|
| AI Voice Agent | ⚠️ Partial | ✅ Covered | ❌ Gap | ⚠️ Partial | ✅ Covered |

## What Runs Today

- An eval gate tests its answers to 300 billing questions before every release.
- A supervisor listens to 10 random calls a week for tone.
- A drift monitor alerts when callers start asking about things the agent wasn’t tested on.

## Accepted Gap

**Latency.** Fairness is what I would choose but I'd focus on quality for the most common cases and work our way out

We’ll look again: 

## Critical Gap

We’ve flagged Latency as the most critical gap for AI Voice Agent because conversational flow is very important UX for voice agents. Significant latency would make it unusable 

## After the Pressure Test

keeping answers! Latency and robustness are the most important for this use case 
