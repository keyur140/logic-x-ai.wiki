# Live progress of the confirmatory run

*This page updates itself a few times a day. Last update: 25 December 2026, 15:10 UTC.*

**87% of all answers are in** (185,674 of 211,288). **20 of 28 models are complete.**

## Still running

| Model | Size | Runs on | Answers saved | Share | Counted (UTC) |
|---|---|---|---|---|---|
| mistral-nemo-12b | 12.2B | GitHub | 6,908 of 7,546 | █████████░ 91% | 25 Dec, 03:35 |
| falcon3-10b | 10.3B | GitHub | 6,841 of 7,546 | █████████░ 90% | 25 Dec, 08:57 |
| olmo2-13b | 13.7B | GitHub | 5,430 of 7,546 | ███████░░░ 71% | 25 Dec, 08:57 |
| qwen2.5-14b | 14.7B | GitHub | 5,278 of 7,546 | ██████░░░░ 69% | 25 Dec, 14:20 |
| phi4-14b | 14.7B | GitHub | 4,730 of 7,546 | ██████░░░░ 62% | 25 Dec, 14:20 |
| gpt-oss-20b | 21B | Groq (free API) | 2,184 of 7,546 | ██░░░░░░░░ 28% | 25 Dec, 15:10 |
| allam-2-7b | 7B | Groq (free API) | 2,164 of 7,546 | ██░░░░░░░░ 28% | 25 Dec, 15:10 |
| qwen3.8-27b | 27B | Groq (free API) | 1,230 of 7,546 | █░░░░░░░░░ 16% | 25 Dec, 15:10 |

Counted at the end of each model's last finished job, so the real number is a little higher.

## Complete

| Model | Size | Ran on | Answers saved |
|---|---|---|---|
| smollm2-360m | 0.36B | GitHub | 7,537 of 7,546 (9 cut off by Ollama, see below) |
| qwen2.5-0.5b | 0.5B | GitHub | 7,546 of 7,546 |
| llama3.2-1b | 1.2B | GitHub | 7,546 of 7,546 |
| qwen2.5-1.5b | 1.5B | GitHub | 7,546 of 7,546 |
| smollm2-1.7b | 1.7B | GitHub | 7,546 of 7,546 |
| gemma2-2b | 2.6B | GitHub | 7,544 of 7,546 (2 cut off by Ollama, see below) |
| granite3.1-2b | 2.5B | GitHub | 7,546 of 7,546 |
| qwen2.5-3b | 3.1B | GitHub | 7,546 of 7,546 |
| llama3.2-3b | 3.2B | GitHub | 7,546 of 7,546 |
| falcon3-3b | 3.2B | GitHub | 7,546 of 7,546 |
| phi3.5-3.8b | 3.8B | GitHub | 7,546 of 7,546 |
| qwen2.5-7b | 7.6B | GitHub | 7,546 of 7,546 |
| mistral-7b | 7.2B | GitHub | 7,546 of 7,546 |
| olmo2-7b | 7.3B | GitHub | 7,546 of 7,546 |
| falcon3-7b | 7.5B | GitHub | 7,546 of 7,546 |
| llama3.1-8b | 8B | GitHub | 7,546 of 7,546 |
| granite3.1-8b | 8.2B | GitHub | 7,546 of 7,546 |
| gemma2-9b | 9.2B | GitHub | 7,546 of 7,546 |
| mistral-small-24b | 23.6B | Kaggle GPU | 7,546 of 7,546 |
| gemma-4-26b | 26B | Google (free API) | 7,546 of 7,546 |

## How to read this

- Each model gets 7,621 questions. 75 of them send exactly the same request as another question, so 7,546 saved answers make a model complete.
- **This page counts answers. It never shows a score.** Scores are made once, in the final run, after the last answer is in.
- *Cut off by Ollama:* the model repeated itself without end, and Ollama stopped it on all 6 registered tries. The final run asks for these answers once more.
- Where the models run, what sets the pace and when it should finish: [Confirmatory run](Confirmatory-run).

*Made by [`fullrun/progress.py`](https://github.com/keyur140/logic-x-ai/blob/main/fullrun/progress.py) from the public job logs. Author: KEYUR SHAILESHKUMAR PATEL.*
