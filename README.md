# Hi, I'm Karen See

I build AI-assisted Trust & Safety tools that help human reviewers decide faster **without** automating consequential actions.

My focus: fraud and account-abuse investigation, AI incident judgement, and measuring whether AI assistance actually improves reviewer productivity — speed *and* decision quality.

I investigate abuse as a system: I look for patterns across accounts, test innocent explanations, measure mistakes, protect legitimate users, and keep humans responsible for consequential decisions.

## Featured projects

### [Referral Ring Scorecard](https://github.com/seemanting-code/referral-ring-scorecard)
When referral accounts look connected, which groups should an investigator review first? A synthetic end-to-end investigation that scores **payout evidence only** for manual-review priority — device evidence stays unscored, because households share devices legitimately. Tiers were frozen on development groups, then tested once on a holdout: at 3/4 or higher, 10 of 25 planted rings were queued, along with 2 of 46 non-ring groups. The score sets review priority; it is not a finding of fraud.

### [AI Incident Casebook](https://github.com/seemanting-code/ai-incident-casebook)
How I prioritise fictional AI safety incidents by severity, confidence, and urgency (P0–P3), including what evidence would change each decision. Missing evidence does not automatically mean nothing happened, and escalation does not require confirmed harm.

### [Fraud Triage Agent](https://github.com/seemanting-code/fraud-triage-agent)
Rule-based prioritisation of risky transactions in the simulated PaySim dataset. The system builds evidence packets for the top alerts — labels kept separate, so reviewers never see the answer key — and drafts AI-assisted case notes for human review.

- 500 alerts reviewed, 493 fraud-labelled (98.6% precision, 6.0% recall at that queue size)
- Documented a failed direction (chain/ring clustering) and the decision to switch approach
- Limitations stated plainly: simulated data, and AI notes are drafts, not verified decisions

### [ATO-to-Mule Withdrawal Detection](https://github.com/seemanting-code/ato-mule-demo)
Detecting when a compromised crypto-exchange account is quickly emptied to a new or shared mule destination, so the withdrawal can be held for step-up verification. Scores recent security changes, country mismatch, first-time destinations, and destinations shared by multiple accounts, tested against hard negatives that look like takeover but behave like customers. The threshold is treated as a balance of security, customer friction, and analyst capacity.

## How I work with AI

- AI prepares evidence and drafts; a person owns the decision.
- Every claim in an AI output should trace to evidence in the packet.
- Productivity claims need measurement: review time, edit rate, unsupported-claim rate, and cases where AI made the decision worse.
- False positives matter — legitimate users are part of the safety equation.
- Synthetic data only in public demos; secrets in environment variables, never in source.

## Background

Translation, coding, and tutoring — including English/Chinese work, which informs my interest in multilingual policy review and appeals quality.
