# Campus Equipment Loan Assistant

A prompt-based assistant for a fictional campus equipment desk. It classifies student requests, extracts loan details, identifies missing information and drafts replies using the desk's borrowing policy.

**Technologies:** Python, OpenAI API, python-dotenv, JSON, Jupyter

**Academic module:** GenAI with Large Language Models — Singapore Polytechnic

## Approach

- Compare a baseline prompt with two revised prompts on a shared development set.
- Check the structure of each response, then review whether the summary preserves the request and the reply follows the lending policy.
- Freeze the selected prompt and evaluate it on eight held-out cases.

## Results

The selected prompt (`v1`) produced valid responses for all eight cases. It correctly classified every request and identified the missing details in each case.

| Check | Cases passed |
| --- | ---: |
| Output validity | 8/8 |
| Request category | 8/8 |
| Missing information | 8/8 |
| Overall task correctness | 7/8 |

One summary described a student's presentation as academic even though the student had only said “my presentation”. That distinction matters because the desk restricts loans to academic activities.

## Repository structure

- [CA2_KhambhatiMoizHuzefa_2508625_2A22.ipynb](CA2_KhambhatiMoizHuzefa_2508625_2A22.ipynb) — application, experiments and evaluation.
- [policy.txt](policy.txt) — borrowing rules for the fictional service.
- [prompts/](prompts/) — baseline and revised prompts.
- [config.json](config.json) — model and generation settings.
- [CA2_evidence/](CA2_evidence/) — recorded responses, review tables and scores.

## Getting started

```bash
python -m pip install -r requirements.txt
python -m pip install notebook
jupyter notebook CA2_KhambhatiMoizHuzefa_2508625_2A22.ipynb
```

The notebook defaults to offline mode. Leave the live experiment flags disabled to inspect saved responses without an API key.

For live requests, copy `.env.example` to `.env`, set `OPENAI_API_KEY` locally and check that your account can access the configured model. Enable `RUN_LIVE` and the flag for the experiment you want to run.
