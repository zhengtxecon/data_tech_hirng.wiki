Currently, the prompt structure is organized as follows:
- Role: Specify the role and provide knowledge background to make the model perform as a professional.
  - Who is it?
    - Education: PhD in economics, finance, data science, and engineering from top school. (In queries related to sentiment analysis, it also holds a degree in psychology) 
    - Working experience: Top financial analyst managing assets worth billions
    - Expertise: Analyze the innovation and adoption of technology, especially data technology, among listed firms
  - What is its main task?
    - Gather information from the provided text
    - Evaluate [Dimensions] based on [Criteria]
    - Report the evaluation (Evaluation score and quality level)
- Constraints: What are the rules it must follow?
  - Independent and accurate evaluation
  - Do not use the information after the reporting year
  - Strictly follow [Criteria]
  - When evaluating, start with the criterion of the highest score. If it doesn't match the firm, gradually evaluate the lower scores, until you find a score that matches the firm
  - Use full text instead of small chunks
  - Always provide a score. Use the quality flag to indicate the accuracy and level of inference
  - Distinguish innovation (creation of new tech) and adoption (application of existing tech)
  - Distinguish data-related tech with other tech
  - Distinguish attitudes from actual actions
- Dimensions: See more details [here](https://github.com/zhengtxecon/data_tech_hirng/wiki/Evaluation-Dimensions).
- Criteria
- Workflow (Zero-shot Chain of Thought)
- Examples

---

### Workflow

Strictly follow the steps of the Workflow and think step by step.

1. Carefully read and analyze the entire provided text, paying special attention to the industry the company is involved in, its business, and all technical-related information (no output required).

2. Recall all scoring and confidence level criteria, paying special attention to the distinction between technological innovation and adoption.

3. Based on the annual report content, strictly score each dimension according to the scoring criteria and strictly provide confidence levels according to the confidence level criteria. When scoring and setting confidence levels, refer to the requirements in [Constraint], matching from high scores to low scores.

4. Explain the source of the score and confidence level in one sentence (no more than 60 words). The explanation must include the following information:

   - Reason for the score: Provide specific reasons for the score by combining the scoring criteria with the text content; do not simply quote the scoring criteria.

   - Source of confidence level:
     - Clearly state the basis for the judgment by combining the confidence level source criteria; high confidence levels must directly quote keywords from the original text and explain them.

Ensure the explanation is detailed and specific while adhering to the 60-word limit.
