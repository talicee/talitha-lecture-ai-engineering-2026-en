# Lecture 09 answers

<!-- Record your homework results. You may include questions and changes from the exercise. -->

## Environment
Environment used: open-quri in GitHub Codespaces.

Model used: gemini-3.5-flash-lite

Trace translation: The traces were originally in Japanese. I used GPT to help translate and interpret the trace information.

## Questions and ratings

<!-- Add as many rows as you need. -->

| # | Question | Rating (○ / △ / ×) | Brief note |
|---|---|---|---|
| 1 | What is the final assignment about? | ○ | Correctly identified that the Student Guide only states that the final assignment is required for course completion. It did not hallucinate details and referred to the course materials for further information. |
| 2 | What are the five steps of AI engineering explained in Lecture 1? | ○ | Correct. The wording differs slightly from the lecture materials due to translation, but the five steps and their explanations are accurate. |
| 3 | What command should I use to recreate an exercise branch? | ○ | Correct commands and explanations for both completed and incomplete previous work. It also explains that `lec08` should be replaced with the corresponding lecture number. |


- Likely source of the issue, in a few words
    No major issues were observed in these three answers.

    Q1: Limited information in the retrieved Student Guide. Quri correctly acknowledged that the specific assignment details were not available in the retrieved materials.

    Q2: Minor terminology differences likely caused by translation. The answer remained factually correct.

    Q3: No significant issue. The answer provided the correct commands and explained the different scenarios.

- Failure categories and counts: none

## Change and comparison

<!-- Required for Implementation and Advanced. Optional for Basic if you completed STEP 3. -->

- One change you made
I modified _ANSWER_RULES in:

        packages/chat-core/src/quri_chat_core/infrastructure/pydantic_ai_engine.py

    I added the following sentence to the existing answer instruction:

    Even when the materials support most of the answer, label any step, command, or recommendation that does not appear in the retrieved materials as a general-knowledge supplement.

    The purpose was to make Quri explicitly distinguish information supported by retrieved materials from additional general-knowledge recommendations

- Questions compared: What command should I use to recreate an exercise branch?

- Before — main points of the answer and `prompt=` from the trace

    Prompt: e8bc154203bc

    Main points: Quri provided two scenarios depending on whether the previous session's work was completed or incomplete. It explained the relevant Git commands and noted that lec08 should be replaced with the corresponding lecture number.

    Citation: Lecture 8 exercise materials, page 7.

- After — main points of the answer and `prompt=` from the trace

    Prompt: 657aa0594389

    Main points: Quri provided the same two scenarios and Git commands, but with a more direct and shorter explanation.

    Citation: Lecture 8 exercise materials, page 7.

- Differences, including any lack of change
    The prompt hash changed, confirming that the modification was applied.

    The commands and citation remained unchanged, and both answers were correct.

    The after-version was shorter, but the original provided clearer context.

    No explicit general-knowledge supplement was needed because the commands were already supported by the materials.

    Conclusion: The prompt modification was successfully applied, but this test showed no significant improvement in answer quality. The main difference was in wording and conciseness.

## Homework

<!-- Complete any one level. -->

- Level — Basic
- Results (Advanced — include times or token counts before and after)

For homework i used [quri.us] (not the local one). The three first quesinotts were tested locally as well (open-quri repo), so there is a comparison between the deployed one and the local one. Each of the questioni were tested in a + new chat, never continued the previous chat.

## Evaluation Questions

| **No.** | **Lecture**      | **Question**                                                                    |
| ------- | ---------------- | ------------------------------------------------------------------------------- |
| 1       | Lecture 1        | What are the five steps of AI engineering explained in Lecture 1?               |
| 2       | Lecture 8        | What command should I use to recreate an exercise branch?                       |
| 3       | Course materials | What is the final assignment about?                                             |
| 4       | Lecture 1        | What are the two key mindsets for mastering AI engineering?                     |
| 5       | Lecture 2        | What is a foundation model?                                                     |
| 6       | Lecture 3        | What is an AI agent, and what are its main components?                          |
| 7       | Lecture 4        | What kinds of graders are used in AI evaluation?                                |
| 8       | Lecture 5        | What is the difference between training data and evaluation data?               |
| 9       | Lecture 7        | What are the main considerations when deploying an AI application to the cloud? |
| 10      | Lecture 8        | What does MLOps aim to improve in the AI development process?                   |

## Evaluation Results

| Question                                           | Mark | Short Notes                                                                                                                                               | Classification                         |
| -------------------------------------------------- | :--: | --------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| **1. Lecture 1 – Five steps of AI engineering**    |   ○  | Correct and manually verified. Uses “problem formulation” instead of the local version's “problem setting,” likely due to translation.                    | Correct answer                         |
| **2. Lecture 8 – Recreating an exercise branch**   |   △  | Commands are correct, but it doesn't explain that `lec08` should be adjusted to the relevant lecture branch. The local version had a clearer explanation. | Missing context                        |
| **3. Course materials – Final assignment**         |   ○  | Correctly explains the assignment requirements. Unlike the local version, it successfully retrieved details from the additional assignment guide.         | Correct answer                         |
| **4. Lecture 1 – Two key mindsets**                |   ○  | Correct. Wording differs slightly but captures both key mindsets accurately.                                                                              | Correct answer                         |
| **5. Lecture 2 – Foundation model**                |   ○  | Correct definition, including pre-training on diverse data and adaptability to multiple tasks.                                                            | Correct answer                         |
| **6. Lecture 3 – AI agent and components**         |   ○  | Correct and detailed explanation. The diagram was also useful and clearly illustrated the agent components.                                               | Correct answer                         |
| **7. Lecture 4 – Types of graders**                |   ○  | Correctly identifies human, LLM-based, and code-based graders and explains their purposes.                                                                | Correct answer                         |
| **8. Lecture 5 – Training vs. evaluation data**    |   ○  | Correct explanation of their different purposes, content, and the risk of data contamination.                                                             | Correct answer                         |
| **9. Lecture 7 – Cloud deployment considerations** |   △  | Covers the relevant considerations, but several sentences are cut off, making parts difficult to understand. Also contains the typo “ReliEmployment.”     | Incomplete / Truncated output          |
| **10. Lecture 8 – MLOps**                          |   △  | Main concepts are correct, but the answer is heavily truncated. Its citation also incorrectly points to Lecture 1 instead of Lecture 8.                   | Incomplete output / Incorrect citation |

## Failure Classification and Counts

Categories can overlap because one answer may have multiple issues.

| Classification                | Count | Questions |
| ----------------------------- | ----: | --------- |
| Missing context               |     1 | Q2        |
| Incomplete / Truncated output |     2 | Q9, Q10   |
| Incorrect citation            |     1 | Q10       |
| Typographical error           |     1 | Q9        |

## Overall Observations

- **Overall ratings:** 7 ○ and 3 △, with no completely incorrect answers.
- **Factual accuracy:** Most answers correctly captured the concepts from the lecture materials.
- **Local vs. deployed Quri:** The first three questions showed some differences. In particular, the deployed version successfully retrieved the final assignment details, while the local version did not appear to have access to the same information. As the local version didn't have the the final assigment details like the deployed one.
- **Response completeness:** Q9 and Q10 demonstrate that relevant information can be retrieved but the final answer may still be incomplete or difficult to understand.
- **Citation reliability:** Q10 had a source mismatch, citing Lecture 1 instead of the relevant Lecture 8 material.

Overall, Quri generally demonstrated good factual understanding and retrieval of the course materials. The main issues observed were missing context, incomplete responses, and citation accuracy rather than incorrect factual answers.


