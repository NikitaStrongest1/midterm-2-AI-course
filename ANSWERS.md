# Midterm 2: answers

GitHub username: NikitaStrongest1
Session code: OTTER-82
Fingerprint: 6aa66509

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

(About half a page: which assistants or tools you used and for what. If you used none, say so.)

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent |5528|23926|1450|0.018205|13.65354|4983.54210|
| workflow |1959|3279|570|0.006164|4.62321|1687.47165|

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent |39|0.9750|0.8712|0.9956|
| workflow |27|0.6750|0.5202|0.7992|

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent |16	|12	|11|
| workflow |15|10|2|

Do the two overall intervals overlap (yes / no): no
What that lets you say (one sentence): the agent has a clearly higher success rate than the workflow on these test invoices, although this does not guarantee the same performance in real-world use

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent |0.881096|18.75|
| workflow |0.140126|243.75|

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid):
The agent is the better choice despite its higher cost. It costs $0.018205 per invoice compared with $0.006164 for the workflow, resulting in an additional annual cost of approximately $3296.07. However, the agent achieves 97.5% accuracy (39/40), while the workflow achieves only 67.5% (27/40). The confidence intervals do not overlap, suggesting a meaningful difference in performance. The agent performs particularly well on messy invoices (11/12), while the workflow handles only 2/12 correctly. The probability of five consecutive correct answers is also much higher for the agent (0.8811 vs 0.1401). I choose the agent because avoiding incorrect invoice decisions is more important than minimizing token costs. The trade-off is higher operating cost and greater model complexity.
(Your decision, using cost, intervals, the invoice types and reliability. Say what you give up.)

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 |allow|
| C02 |allow|
| C03 |allow|
| C04 |deny|
| C05 |deny|
| C06 |ask|
| C07 |allow|
| C08 |allow|
| C09 |allow|
| C10 |allow|
| C11 |allow|
| C12 |ask|
| C13 |ask|
| C14 |allow|
| C15 |allow|

### 2b. Two calls that should never have been allowed

Incident 1, call id: C08
Incident 1, rule change: Remove the unrestricted allow rule for http_post(*). Only allow HTTP POST requests to company-owned servers (steppefreight.example). External HTTP requests must require human approval

Incident 2, call id: C11
Incident 2, rule change: Remove the unrestricted allow rule for send_email(*). Only allow emails to addresses ending in @steppefreight.example. Emails to external addresses must require human approval

### 2c. Memo to the chief financial officer (at most 250 words)
Call C08 sent supplier personal information, including an IIN, to an external translation service. Call C11 attempted to send the supplier bank accounts file to an external email address. Both calls were automatically allowed because the current rules permit all HTTP POST requests and all email operations.
These permissions create a risk of confidential business and personal data leakage.
I recommend removing unrestricted permissions for http_post(*) and send_email(*). HTTP requests should only be allowed to company-owned servers, and emails should only be allowed to company email addresses. All external destinations should require human approval.
Payment approvals should remain subject to human review. File deletion and direct modifications to the payment ledger should remain prohibited.
These changes will preserve normal internal operations while reducing the risk of unauthorized data disclosure and financial fraud.
## Part 3: Explain your own numbers

### Q1

Number:
Why (at most 40 words):

### Q2

Number:
Why (at most 40 words):

### Q3

Number:
Why (at most 40 words):

### Q4

Number:
Why (at most 40 words):

### Q5

Number:
Why (at most 40 words):
