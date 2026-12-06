# Decision record

Name: Kazi Shamil Akram
Roll: 1518
Repository URL: https://github.com/Rudra-iit/Agentic-Assignment-4

## Baseline

```
questions 50   Recall@10 0.76   MRR 0.67   no-answer 0.60   stale 0.07   0.1 ms/query

slice              n   recall      MRR
bangla             6     1.00     0.83
bangla→english     6     0.00     0.00
banglish           5     0.60     0.50
course_code        5     1.00     0.77
date               5     0.40     0.27
english            8     1.00     1.00
permission         3     1.00     1.00
stale              3     1.00     1.00
table              4     1.00     0.88

recall = share of questions whose notice is in the top 10.  MRR = how near the top (1.0 = always first).
no-answer = share of no-answer questions where search returned nothing.  stale = an old, replaced notice came first.
```

## D1. Tokenizer

| Option | Recall@10 | MRR | Slices that changed |
|--------|----------:|----:|---------------------|
| split (baseline) |0.76 |0.67 |-(no-answer 0.60   stale 0.07   0.1 ms/query) |
| words |0.77 (+0.01) |0.67 (-0.00) |date recall +0.10/ MRR +0.02; table MRR -0.06; no_answer 0.20 (-0.40) |
| stem |0.77 (+0.01) |0.67 (-0.00) |date recall = +0.10/ MRR = +0.02; table MRR = -0.06; no_answer 0.20 (-0.40) |
| ngrams |0.77 (+0.01) |0.71 (+0.04) |bangla MRR +0.08; course_code MRR +0.13; date recall +0.10/ MRR +0.17; table MRR -0.07; no_answer 0.00 (-0.60) |

I chose: *ngrams*
Because: *It improves MRR in bangla, course_code, and date, thus making finding relevant answers easy.*
What it costs: *The no_answer is 0.00, so even when an answer isn't desired, it returns something.*

## D2. Chunking

| Option | Recall@10 | MRR | Slices that changed |
|--------|----------:|----:|---------------------|
| whole (my D1) |0.77 (+0.01) |0.71 (+0.04) |bangla MRR +0.08; course_code MRR +0.13; date recall +0.10/ MRR +0.17; table MRR -0.07 |
| heading |0.79 (+0.03) |0.68 (+0.01) |bangla MRR +0.08; course_code MRR +0.13; date recall +0.10/ MRR +0.17; table MRR -0.07 |
| heading + add_title |0.79 (+0.03) |0.67 (-0.00) |banglish recall +0.20; course_code MRR +0.03; date recall +0.10 / MRR +0.23; stale MRR -0.27; table MRR -0.17 |

I chose: *heading*
Because: *It gives much better handling of up-to-date date results due to stale being better.*
What it costs: *It sacrifices higher MRR for date-based quaries due to date MRR increasing less in heading (+0.17) compared to heading + add_title (+0.23).*

## D3. Retriever

| Option | Recall@10 | MRR | ms / query | bangla→english recall |
|--------|----------:|----:|-----------:|----------------------:|
| bm25 |0.79 (+0.03) |0.68 (+0.01) |0.1 |0.00 (+0.00) |
| dense |0.78 (+0.02) |0.71 (+0.04) |19.4 |0.33 (+0.33) |
| hybrid |0.78 (+0.02) |0.70 (+0.03) |17.4 |0.17 (+0.17) |

I chose: *hybrid*
Because: *It shows higher recall for date query, leading to more relvant results.*
What it costs: *It sacrifices some MRR, leading to them not being ranked the highest.*

## D4. Old notices

| drop_superseded | Recall@10 | stale | Questions that changed (from --misses) |
|-----------------|----------:|------:|----------------------------------------|
| false |0.76 |stale 0.07 |11 misses (q015, q016, q017, q018, q019, q020, q023. q024, q032, q033) |
| true |0.73 (-0.02) |0.66 (-0.01) |13 misses (q015, q016, q017, q018, q019, q020, q023. q024, q031, q032, q033, q036) |

I chose: *false*
Because: *It misses fewer questions.*

## The club notice (IIT-2026-155)

## My 10 new test questions

| qid | question | must find | slice | my final config finds it? |
|-----|----------|-----------|-------|---------------------------|
| s001 | | | | |

The one(s) my final config still gets wrong, and why:

## My own test

Which test I wrote in `tests/test_examples.py`, and did it fail before the change?

## Final result

```
paste the output of: python -m retrieval.report --compare baseline   (final config)
```

## Agent log

| What I asked the agent for | Test or number I checked first | What I checked after |
|----------------------------|--------------------------------|----------------------|
| | | |
