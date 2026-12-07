# Professional AI Email Assistant

AAI 530 Final Project | Group 9

The Professional AI Email Assistant helps students and employees turn rough notes into professional email drafts. The sender provides notes, a recipient, a tone, and a purpose. Gemini drafts the email, then Claude evaluates it against the brief. The sender reviews the draft and decides whether to send it.

## Project files

| File | Contents |
| --- | --- |
| [Final notebook](AAI_530_LLM_Final_Project_Group_9%20-%20Notebook.ipynb) | Implementation, baseline comparison, final prompts, and saved outputs |
| [Prompt and testing appendix](AAI_530_LLM_Final_Project_Group_9%20-%20Appendix.ipynb) | Prompt revisions, test cases, rubric, selected outputs, and human review scores |
| [Project report](AAI%20530%20Final%20Project%20Report%20-%20Group%209.docx) | System design, results, limitations, and AI use and ethical reflection |
| [Saved results](results/) | CSV and JSON files used to reproduce the saved-result displays |

The recorded presentation and notebook demonstration are submitted separately.

## Review the saved results

Open the final notebook and appendix on GitHub to read the saved outputs and scoring tables. This review requires no API credentials.

To replay the saved-result displays locally, download or clone the repository with the **results/** folder next to the notebooks. Open the final notebook in JupyterLab or VS Code with a Python 3 kernel and use the repository root as the working directory. Keep the **RUN_** flags set to **False** for offline review. Work in a copy if you want to preserve the submitted notebook's exact cell outputs.

## Run a live experiment

1. Set **GEMINI_API_KEY** and **ANTHROPIC_API_KEY** in the notebook kernel's environment or in a private **.env** file beside the notebook. Keep the file and keys out of GitHub.
2. Run the setup, prompt definitions, workflow functions, and test case definitions. The API calls use Python's standard library.
3. Enable the **RUN_** flag for the experiment you want and run that cell. Gemini generation and Claude evaluation can incur API charges. Live experiments save timestamped results in **results/**.
4. For the standalone Claude v3 rescore, keep the original and fresh Gemini v12 JSON files in **results/**. The rescore cell names those files explicitly so it can evaluate the same saved drafts.

## Workflow and evaluation

The notebook masks SSN-like patterns locally before sending a brief to either model. Gemini 3.1 Flash-Lite uses the final v12 prompt to return a structured draft with a subject, body, warnings, and a scope flag. For unrelated requests, it leaves the subject and body empty and asks for an email brief. For in-scope drafts, Claude Haiku 5.5 uses the final v3 rubric prompt to return five scores, a pass/fail verdict, and a rationale.

Human review scored factual fidelity, intent, audience and tone, clarity, and responsible handling. On the seven original cases, the baseline scored **148/175** and Gemini v12 scored **173/175**. On the four-case retest, v12 scored **71/75** across three email drafts and passed the separate scope check. Claude's three prompt versions evaluated the same ten saved v12 email drafts. Claude v3 passed nine and flagged the refund draft's unauthorized follow-up promise.

## Limitations and responsible use

The tests used a small synthetic set. The four retest briefs were reused from v11, and the final comparisons used one run per prompt version. Local masking covers a limited SSN-like pattern. Drafts can still contain unsupported details or commitments, and Claude can disagree with human reviewers. The sender should verify facts, commitments, and sensitive information before sending.

## Recorded presentation and demo

[Watch the presentation and notebook demo on YouTube](https://youtu.be/Z14kXoGx9M8)
