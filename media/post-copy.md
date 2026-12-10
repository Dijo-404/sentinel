# Post copy

Every statement below is in `media/video/CLAIMS.md`.

## X (under 280 characters)

Sentinel: payment ops where models propose and the server decides.

Exact supervisor approval. One dispatcher write. A case closes only on confirmed credit.

Sandbox-ready: mock payment simulator, synthetic data, a fixture check you can run.

github.com/Dijo-404/sentinel

## YouTube: pitch

**Title:** Sentinel in 90 seconds: every refund, from complaint to confirmed credit

**Description:**
Sentinel is a payment operations system built on one rule: a model may propose a refund, but it never authorizes money.

In this video:
- A case moving through five stages in the app's landing-page simulator
- Six role portals behind one login
- What the server refuses: an edited amount after approval, a fresh refund ID on retry
- What `main` proves today: the sandbox, against a mock payment simulator, with synthetic data

Every screen is the app running locally in fixture mode. Scenes are labelled as real screens, real output, or animated. Not shown and not claimed: live payment rails, live models, or an external pilot.

Built for the Paytm Build for India AI Hackathon, Chennai (PS 3: Autonomous AI Teammates).
Code: https://github.com/Dijo-404/sentinel

## YouTube: explainer

**Title:** How Sentinel works: six steps to authorize a refund, with the proof

**Description:**
Refunds fail quietly: a timeout becomes a double payout, an approval gets reused for a different amount, a pending status closes the ticket. Sentinel is built so none of those can happen without a check failing.

Chapters:
0:00 The hard part of a refund
0:11 How refunds fail quietly
0:31 One rule: models propose, they never authorize money
0:44 A case in the simulator, stage by stage
1:16 Breaking it: provider timeout, edited amount, stale evidence, duplicate click
1:44 The six authorization steps
2:12 Proof: the repository's assembly check (129 tests, 18 report checks, fixture mode)
2:40 Proof: nine redacted Paytm staging observations
2:54 Why trust it: it fails closed
3:16 Portals, analytics, merchant views
3:31 The stack
3:40 Sandbox-ready today

Every screen is the app running locally in fixture mode with synthetic data; payments go to a mock simulator. The assembly report itself states it is not an assembled release.

Built for the Paytm Build for India AI Hackathon, Chennai (PS 3: Autonomous AI Teammates).
Code: https://github.com/Dijo-404/sentinel
