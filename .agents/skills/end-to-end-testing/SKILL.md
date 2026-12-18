---
name: end-to-end-testing
description: "Independently verify the hackathon product and detect security, integration or evidence gaps."
---

# end-to-end-testing

Run pytest and targeted smoke tests of three actual agent addresses, ACP, consent/skip, low-evidence hold, wrong or duplicate receipt, insufficient budget, external timeout and customer delivery. Capture actual logs and reproduce problems. Clearly mark mock versus live results. Check public interview route vs protected admin actions, no exposed secrets, and no fake claims. Report severity and minimal fix recommendation.
