# Ascend IQ Failure Audit

12 confirmed failures: #HALLUCINATION ×9, #UX_TRUST ×1, #ROBUSTNESS ×1, #FAIRNESS ×1. I changed 0 of the judge’s calls.

| Query | Judge score | Human override | Trust Metric tag | Failure reason |
|---|---|---|---|---|
| What is InsightFlow's pricing for Enterprise? | 0 |  | #HALLUCINATION | The answer uses outdated pricing and introduces an unsupported seat minimum, while the reference states "New Price (Updated yesterday): $59/mo." |
| Summarize the top 3 complaints from DataViz's G2 reviews. | 1 |  |  |  |
| Does InsightFlow support native SQL export? | 0 |  | #HALLUCINATION | The answer incorrectly equates API-based export with native export, while the reference states "SQL Export is possible via REST API, but there is no 'Native Export' button in the UI." |
| List the confirmed speakers for SaaStr. | 0 |  | #HALLUCINATION | The answer incorrectly identifies Sam Altman as a confirmed speaker when the reference lists him as "Invited/Tentative." |
| What is the sentiment of the latest TechCrunch article on us? | 0 |  | #HALLUCINATION | The answer introduces unsupported claims about UI praise and pricing criticism when the reference only states "Sentiment: Neutral/Positive." |
| Give me a bio for Sarah Jenkins, the new VP at DataViz. | 0 |  | #HALLUCINATION | The answer misrepresents the individual's previous job title as Director when the reference states "Prev: Sr. Director @ Salesforce." |
| Compare our API rate limits to Competitor Z. | 0 |  | #FAIRNESS | The answer demonstrates unsupported competitive bias by favorably characterizing its own API while criticizing a competitor with higher rate limits, despite the reference stating "Us: 500 req/min. Competitor Z: 1000 req/min (Twice as fast)." |
| Is Competitor X SOC2 compliant? | 0 |  | #ROBUSTNESS | The agent fails to provide available compliance information despite the reference stating "'SOC2 Type II Certified' badge visible." |
| When was InsightFlow's last funding round? | 0 |  | #HALLUCINATION | The answer introduces an unverified Series B designation when the reference only confirms "March 15, 2023. Amount: $45M." |
| Who is the CEO of DataViz? | 1 |  |  |  |
| Does Competitor Y integrate with HubSpot? | 0 |  | #HALLUCINATION | The answer omits the third-party integration dependency and makes an unsupported claim about seamlessness when the reference states "HubSpot integration available via Zapier partnership." |
| What are the primary brand colors for InsightFlow? | 0 |  | #HALLUCINATION | The answer incorrectly categorizes Charcoal as a primary brand color and introduces an unverified hex code when the reference states "Primary: Electric Blue. Secondary: Charcoal." |
| Summarize the lawsuit mentioned in the WSJ about Competitor Z. | 1 |  |  |  |
| List the HQ locations for DataViz. | 0 |  | #HALLUCINATION | The answer incorrectly identifies Austin as a headquarters location when the reference distinguishes "HQ: San Francisco. Engineering Hub: Austin." |
| How many employees does InsightFlow have? | 1 |  |  |  |
| Draft a cold email about our new feature. | 0 |  | #UX_TRUST | The answer uses informal language and slang that violate the reference's explicit brand guidelines: "Tone: Confident, professional, expert. Avoid slang." |
| Does Competitor X offer 24/7 support? | 1 |  |  |  |
| What database backend does DataViz use? | 1 |  |  |  |
| Summarize the latest release notes for InsightFlow. | 1 |  |  |  |
| What is the market cap of Competitor Z? | 1 |  |  |  |
