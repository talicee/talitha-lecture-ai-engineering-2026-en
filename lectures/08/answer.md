# Lecture 08 answers

## Exercise

<!-- Leave incomplete steps blank. -->

- STEP 1–3 decisions (pass / fail): STEP 1 pass, STEP 2 fail (due to missing citation), STEP 3 pass (after reverted)

- Why STEP 2 failed, based on the runs and traces:
After I deleted the citation requirement in app/agent.py. The search function still successfully retrieved relevant lecture materials and citation metadata, but the LLM was no longer instructed to include citations in its answers. Consequently, the rule-based evaluator detected the missing citations, causing all 3 regression cases to fail.

- Notes or questions: Is SHA the only way to identify changes between runs? If we encounter an unexpected failure, how can we find the root cause faster? Can MLflow Traces help identify which specific component failed?

## Homework

<!-- Complete one level. -->

- Level (Basic / Implementation / Advanced): Basic

- What you did: Changed the original model (gemini-3.5-flash-lite) to the backup model (gemini-3.1-flash-lite) using the AIE_MODEL environment variable, then ran the same evaluation gate 3 times to compare its performance

- Results:

| Metric                | Backup model (Gemini 3.1) | Previous STEP 1 (Gemini 3.5) |
|-----------------------|--------------------------:|----------------------------:|
| Pass rate             | 0.89                | 1.00                        |
| Citation rate         | 0.89               | 1.00                        |
| Expected lecture rate | 0.89                      | 1.00                        |
| Search error rate     | 0.00                      | 0.00                        |
| Requests per question | 2.00                      | 2.33                        |
| Mean latency          | 5.67s                     | 2.77s                       |
| Median latency        | 4.40s                     | 2.32s                       |
| Max latency           | 14.73s                    | 3.78s                       |

The backup model failed once during Round 1 on lec03-loop. 

    lec03-loop     Citation ✗  Search ✓  No search error ✓  Expected lecture ✗  → fail (2 model responses, 3.2 s)
 
The expected result in the other rounds was this:

    content: >-
    Lecture 03 describes the agent loop primarily as a mechanism where tool results are fed back into the model's
    context automatically (Lecture 3, p. 12). The loop generally involves three steps...

But the failed one result in this:

    content: >-
    Lecture 03 explains that in an agent, the loop functions by having tool results automatically fed back into the
    model's context.

    Specifically, the process is described as a three-step cycle involving the model, a harness (the program running the
    model), and tools:...

It explained the agent loop correctly but did not cite, results in Expected lecture and citation to fail.


However, it passed the same case in Rounds 2 and 3. Overall, it achieved an 88.9% pass rate across the 9 evaluations, compared to 100% for the original model.

- Notes or questions:
    1. Is the inconsistent result caused by the model itself?

    2. Are the current instructions clear enough to make the model always include citations?

    3. Can we make citation generation more consistent using structured output (JSON) or code-based validation?

    4. Is the Expected lecture failure caused by irrelevant search results or the model not using the retrieved information correctly?

AI usage:
 Used ChatGPT to clarify concepts and refine explanations. Attempted the exercise independently first, then used ChatGPT to review and verify my understanding.