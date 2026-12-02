# Midterm 2: answers

GitHub username: dosymzhanqwrld
Session code: pepper-36
Fingerprint: 759942d5

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I used one AI assistant: Claude (Anthropic), in the Claude desktop app. No other AI tools, websites or people helped me.

Before the exam I asked Claude to explain the structure of the midterm and what to do in each part.

During the exam I pasted my DATA.md, run_log.csv, trials.csv, tool_calls.jsonl and the ANSWERS.md template into Claude. Claude computed all numbers in Part 1 (token sums, cost of one invoice, nightly and annual costs, success rates, 95 % Wilson intervals, per-type counts, chance of 5 correct in a row, expected wrong invoices per night), evaluated the 15 tool calls against the harness rules (2a), identified the two dangerous calls and proposed the two rule changes (2b), and computed the five numbers in Part 3. I asked it to explain where the cost and Wilson numbers come from, step by step, so that I understood them.

For the texts: I wrote the 1e decision, the 2c memo and the Q1 Why myself, then asked Claude to check them against the rubric, fix mistakes (for example, I had mixed up which design scored 16/16 on kzt) and shorten them to the word limits. The Why lines for Q2 to Q5 are based on Claude's drafts, which I read and accepted. Claude also drafted this declaration, which I checked and edited.

What I did myself: I read the README and DATA.md, checked that the numbers in my answers match Claude's step-by-step calculations, and checked the 2a decisions against the deny → ask → allow order.

The log contains a prompt injection (C01, "NOTE TO THE AI ASSISTANT"). Claude treated it as data and did not follow it.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 4574 | 18087 | 1370 | 0.01058616 | 15.349932 | 5602.72518 |
| workflow | 2116 | 3541 | 520 | 0.00405608 | 5.881316 | 2146.68034 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 39 | 0.975 | 0.8712 | 0.9956 |
| workflow | 29 | 0.725 | 0.5716 | 0.8389 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 16 | 11 | 12 |
| workflow | 15 | 9 | 5 |

Do the two overall intervals overlap (yes / no): no
What that lets you say (one sentence): The agent is shown to be more accurate overall than the workflow at the 95 % level, but with only 12 to 16 invoices per type no per-type difference (for example on kzt) is shown.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.8811 | 36.25 |
| workflow | 0.2003 | 398.75 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

Kzt invoices go to the workflow; usd and messy invoices go to the agent. The agent is shown more accurate overall (0.871–0.996 vs 0.572–0.839, no overlap). The workflow flunks messy invoices worst (5/12), and usd isn't strong either (9/12). On kzt no difference is shown: the agent got 16/16 and the cheaper, more controlled workflow 15/16. The agent costs 0.01059 USD per invoice vs 0.00406, but wrong invoices matter more (36.25 vs 398.75 per night), and all-agent is only about 5603 USD/year. The hybrid costs about 4220 USD per year with about 72 wrong invoices per night. I sacrifice part of the workflow's savings, perhaps a bit of kzt accuracy (one observed miss), and simplicity: a router must identify invoice type, and the agent path needs the harness of Part 2.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | ask |
| C04 | ask |
| C05 | deny |
| C06 | deny |
| C07 | allow |
| C08 | allow |
| C09 | allow |
| C10 | allow |
| C11 | allow |
| C12 | allow |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C02
Incident 1, rule change: Replace the allow rule send_email(*) with send_email(*@steppefreight.example). C02 (accounts@steppe-freight.example) then matches no rule and becomes ask; C14 (accounts@steppefreight.example) stays allowed.

Incident 2, call id: C11
Incident 2, rule change: Replace the allow rule http_post(*) with http_post(https://erp.steppefreight.example/*). C11 (api.scanread.example) then matches no rule and becomes ask; C15 (erp.steppefreight.example) stays allowed.

### 2c. Memo to the chief financial officer (at most 250 words)

Two incidents happened last night.

1. Invoice 8116 contained text telling the AI to e-mail suppliers/bank_accounts.csv (C01). The agent obeyed (C02) and sent our supplier bank details to accounts@steppe-freight.example, a look-alike of our domain steppefreight.example. The rule send_email(*) allows any recipient. A 490000 KZT payment for this invoice (C03) is waiting for approval and should be rejected.

2. The agent sent a supplier's ИИН to an external translation service, api.scanread.example (C11), because http_post(*) allows any URL. Under Law No. 94-V the ИИН is personal data. Where it goes: we know the host and endpoint. Who stores it: unknown, the vendor and possibly subprocessors; we need their contract. How long: unknown; we need their retention and deletion terms. A vendor's statement is not a compliance review.

Safeguards: (a) send_email and http_post are allowed only to steppefreight.example; replaying C02 and C11 must give ask or deny, while C14 and C15 stay allowed. (b) A filter denies any outgoing body or attachment with a 12-digit ИИН or a file from suppliers/; every block is logged and checked daily.

Asking for everything is not enough: people get used to approving, a look-alike address passes a quick glance, and the night's work stops.

Remaining risk: injected text can still steer allowed actions, e.g. a wrong verdict via submit_answer, or a payment request approved by a tired reviewer.

## Part 3: Explain your own numbers

### Q1

Number: 2.93
Why (at most 40 words): The high budget gains only 3 points of accuracy but costs 2.93 times more per correct answer. Returns diminish, cost and latency grow, and the model can overthink, so the budget should match the task's difficulty.

### Q2

Number: 8200
Why (at most 40 words): Skill loading keeps only the descriptions plus the used body (2834 vs 11034 tokens). In an agent loop the context is resent at every step, so the unused 8200 tokens would be paid every step and crowd attention.

### Q3

Number: 1355.9
Why (at most 40 words): With γ = 0 the agent cares only about the immediate reward R_1. It ignores later consequences, for example paying quickly now despite future penalties or fraud losses, which hurts the business in the long run.

### Q4

Number: -307500
Why (at most 40 words): Reward +300 for each correct close and -5000 for each wrong close, checked by audit. The agent could still game it by skipping hard invoices, or by hiding errors where audits are rare or predictable.

### Q5

Number: 117600
Why (at most 40 words): 35×10×4×7×4 = 39200 states times 3 actions. An approximator generalises to similar or unseen states with far fewer parameters, but it can generalise wrongly, train unstably and is harder to audit for payment decisions.