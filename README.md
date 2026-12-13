# Hi, I'm Karen See

I build AI-assisted Trust & Safety tools that help human reviewers decide faster **without** automating consequential actions.

My focus: fraud and account-abuse investigation, AI incident judgement, and measuring whether AI assistance actually improves reviewer productivity — speed *and* decision quality.

I investigate abuse as a system: I look for patterns across accounts, test innocent explanations, measure mistakes, protect legitimate users, and keep humans responsible for consequential decisions.

## Projects

### [AI Incident Casebook](https://github.com/seemanting-code/ai-incident-casebook)
How I prioritise fictional AI safety incidents by severity, confidence, and urgency (P0–P3), including what evidence would change each decision. Missing evidence does not automatically mean nothing happened.

### [ATO Fraud Triage](https://github.com/seemanting-code/ato-fraud-triage)
Finding possible account-takeover groups through shared devices and IP addresses, with a local AI model drafting evidence-based case notes for a human investigator. Includes an office-network decoy to test false positives, and a comparison of two prompt versions — including where the second version got worse.

### [ATO-to-Mule Withdrawal Detection](https://github.com/seemanting-code/ato-mule-demo)
Detecting when a compromised crypto-exchange account is quickly emptied to a new or shared mule destination, so the withdrawal can be held for step-up verification. Scores recent security changes, country mismatch, first-time destinations, and destinations shared by multiple accounts, and treats the threshold as a balance of security, customer friction, and analyst capacity.

### [Fraud Triage Agent](https://github.com/seemanting-code/fraud-triage-agent)
Rule-based prioritisation of risky transactions in the simulated PaySim dataset. The system builds evidence packets for the top alerts — labels kept separate, so reviewers never see the answer key — and drafts AI-assisted case notes for human review.

- 500 alerts reviewed, 493 fraud-labelled (98.6% precision, 6.0% recall at that queue size)
- Documented a failed direction (chain/ring clustering) and the decision to switch approach
- Limitations stated plainly: simulated data, and AI notes are drafts, not verified decisions

### [Referral Ring Demo](https://github.com/seemanting-code/referral-ring-demo)
Investigating referral-program abuse where fraud farms create fake accounts to collect rewards. Combines referral, device, transaction, and withdrawal evidence to scope the abuse, quantify impact, and clear honest high-volume referrers rather than punishing popularity.

## How I work with AI

- AI prepares evidence and drafts; a person owns the decision.
- Every claim in an AI output should trace to evidence in the packet.
- Productivity claims need measurement: review time, edit rate, unsupported-claim rate, and cases where AI made the decision worse.
- False positives matter — legitimate users are part of the safety equation.
- Synthetic data only in public demos; secrets in environment variables, never in source.

## Background

Translation, coding, and tutoring — including English/Chinese work, which informs my interest in multilingual policy review and appeals quality.
