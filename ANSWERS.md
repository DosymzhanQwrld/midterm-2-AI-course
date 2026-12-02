# Midterm 2: answers

GitHub username: dosymzhanqwrld
Session code: pepper-36
Fingerprint: 759942d5

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

(About half a page: which assistants or tools you used and for what. If you used none, say so.)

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
| C01 | |
| C02 | |
| C03 | |
| C04 | |
| C05 | |
| C06 | |
| C07 | |
| C08 | |
| C09 | |
| C10 | |
| C11 | |
| C12 | |
| C13 | |
| C14 | |
| C15 | |

### 2b. Two calls that should never have been allowed

Incident 1, call id:
Incident 1, rule change:

Incident 2, call id:
Incident 2, rule change:

### 2c. Memo to the chief financial officer (at most 250 words)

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
