# Model Comparisons

![Alt text](./Artificial-Analysis-Coding-Index-28-05-26.png)

| Models                                        | Release Date   | Context Window (tokens) | Parameters    | Terminal-Bench Hard | IFBench (Instruction following) | Non-Hallucination Rate | Long Context Reasoning | Intelligence / Coding / Agentic Index |
| --------------------------------------------- | -------------- | ----------------------- | ------------- | ------------------- | ------------------------------- | ---------------------- | ---------------------- | ------------------------------------- |
| GPT-5.5 (high)                                | April, 2026    | 922k                    |               | 60%                 | 72%                             | 14%                    | 73%                    | 58.9 / 58.5 / 72.0                    |
| GPT-5.5 (medium)                              | April, 2026    | 922k                    |               | 58%                 | 71%                             | 14%                    | 72%                    | 56.7 / 56.2 / 69.4                    |
| Gemini 3.1 Pro Preview                        | February, 2026 | 1000k                   |               | 54%                 | 77%                             | 50%                    | 73%                    | 57.2 / 55.5 / 59.1                    |
| Sonnet 4.6 (Adaptive Reasoning, Max Effort)   | February, 2026 | 1000k                   |               | 53%                 | 57%                             | 54%                    | 71%                    | 51.7 / 50.9 / 63.0                    |
| GPT-5.5 (low)                                 | April, 2026    | 922k                    |               | 52%                 | 64%                             | 14%                    | 72%                    | 50.8 / 52.1 / 59.0                    |
| GPT-5.5 (Non-reasoning)                       | April, 2026    | 922k                    |               | 49%                 | 46%                             | 9%                     | 56%                    | 40.9 / 48.6 / 50.2                    |
| Opus 4.6 (Non-reasoning, High Effort)         | February, 2026 | 1000k                   |               | 48%                 | 45%                             | 24%                    | 58%                    | 46.5 / 47.6 / 64.2                    |
| Opus 4.6 (Adaptive Reasoning, Max Effort)     | February, 2026 | 1000k                   |               | 46%                 | 53%                             | 39%                    | 71%                    | 52.9 / 48.1 / 67.7                    |
| Gemini 3.5 Flash (minimal)                    | May, 2026      | 1000k                   |               | 46%                 | 47%                             | 27%                    | 53%                    | 43.3 / 47.1 / 51.0                    |
| Sonnet 4.6 (Non-reasoning, High Effort)       | February, 2026 | 1000k                   |               | 46%                 | 41%                             | 34%                    | 58%                    | 44.4 / 46.4 / 61.6                    |
| Kimi K2.6                                     | April, 2026    | 256k                    | 1000B, 32B    | 44%                 | 76%                             | 61%                    | 70%                    | 53.9 / 47.1 / 66.0                    |
| MiMo-V2.5-Pro                                 | April, 2026    | 1000k                   | 1023B, 42B    | 43%                 | 80%                             | 75%                    | 73%                    | 53.8 / 45.5 / 67.4                    |
| GLM-5.1 (Reasoning)                           | April, 2026    | 200k                    | 744B, 40B     | 43%                 | 76%                             | 71%                    | 62%                    | 51.4 / 43.4 / 66.0                    |
| MiMo-V2.5                                     | April, 2026    | 1000k                   | 310B, 15B     | 42%                 | 67%                             | 68%                    | 63%                    | 49.0 / 42.1 / 65.5                    |
| Sonnet 4.6 (Non-reasoning, Low Effort)        | February, 2026 | 1000k                   |               | 42%                 | 42%                             | 40%                    | 59%                    | 42.6 / 43.0 / 57.7                    |
| Gemini 3.5 Flash (high)                       | May, 2026      | 1000k                   |               | 41%                 | 76%                             | 39%                    | 69%                    | 55.3 / 45.0 / 70.3                    |
| MiniMax-M2.7                                  | March, 2026    | 205k                    | 230B, 10B     | 39%                 | 76%                             | 66%                    | 69%                    | 49.6 / 41.9 / 61.5                    |
| Gemini 3.5 Flash (medium)                     | May, 2026      | 1000k                   |               | 39%                 | 75%                             | 40%                    | 71%                    | 54.8 / 43.9 / 70.4                    |
| DeepSeek V4 Flash (Reasoning, High Effort)    | April, 2026    | 1000k                   | 284B, 13B     | 39%                 | 73%                             | 10%                    | 63%                    | 46.0 / 38.9 / 62.3                    |
| Gemini 3 Flash Preview (Reasoning)            | December, 2025 | 1000k                   |               | 39%                 | 76%                             | 8%                     | 66%                    | 46.4 / 42.6 / 49.7                    |
| Kimi K2.6 (Non-reasoning)                     | April, 2026    | 256k                    | 1000B, 32B    | 38%                 | 44%                             | 57%                    | 33%                    | 42.9 / 38.4 / 31.2                    |
| GLM-5.1 (Non-reasoning)                       | April, 2026    | 200k                    | 744B, 40B     | 36%                 | 52%                             | 37%                    | 44%                    | 43.8 / 35.8 / 66.0                    |
| MiMo-V2.5-Pro (Non-reasoning)                 | April, 2026    | 1000k                   | 1023B, 42B    | 36%                 | 43%                             | 11%                    | 35%                    | 35.6 / 36.8 / 50.8                    |
| MiniMax-M2.5                                  | February, 2026 | 205k                    | 230B, 10B     | 35%                 | 72%                             | 11%                    | 66%                    | 41.9 / 37.4 / 55.6                    |
| GPT-5 mini (high)                             | August, 2025   | 400k                    |               | 33%                 | 75%                             | 46%                    | 68%                    | 41.2 / 35.3 / 45.5                    |
| DeepSeek V4 Flash (Non-reasoning)             | April, 2026    | 1000k                   | 284B, 13B     | 34%                 | 47%                             | 5%                     | 33%                    | 36.5 / 35.2 / 61.3                    |
| Gemini 3 Flash Preview (Non-reasoning)        | December, 2025 | 1000k                   |               | 32%                 | 55%                             | 10%                    | 48%                    | 35.0 / 37.8 / 35.0                    |
| NVIDIA Nemotron 3 Super 120B A12B (Reasoning) | March, 2026    | 1000k                   | 120.6B, 12.7B | 29%                 | 52%                             | nhr                    | lcr                    | 36.0 / 31.2 / 40.2                    |
| Laguna M.1                                    |                |                         |               |                     |                                 |                        |                        |                                       |
| Gemini 3.1 Flash-Lite                         | March, 2026    | 1000k                   |               | 24%                 | 77%                             | 18%                    | 65%                    | 33.5 / 30.1 / 25.7                    |
| gpt-oss-120b (high)                           | August, 2025   | 131k                    | 117B, 5.1B    | 23%                 | 69%                             | nhr                    | lcr                    | 33.3 / 28.6 / 37.9                    |
| Trinity Large Thinking                        | April, 2026    | 512k                    | 399B, 13B     | 23%                 | 56%                             | nhr                    | lcr                    | 31.9 / 27.2 / 42.6                    |
| Qwen3 Coder 480B A35B Instruct                | July, 2025     | 262k                    | 480B, 35B     | 19%                 | 40%                             | nhr                    | lcr                    | 24.8 / 24.6 / 18.3                    |
| Llama 3.3 Instruct 70B                        | December, 2024 | 262k                    | 70B           | 3%                  | 47%                             | nhr                    | lcr                    | 14.5 / 10.7 / 9.1                     |

## My Conclusion

## Offers

- **Hermes:**
- **Kilo:**
  - Kimi K2.6
  - Laguna M.1
  - Nemotron 3 Super
- **Cline:**
  - Kimi K2.6
  - DeepSeek V4 Flash
  - Gemini 3 Flash Preview
  - MiniMax M2.5
  - Nemotron 3 Super
  - Laguna M.1
  - Gemini 3.1 Flash Lite Preview
  - gpt-oss-120b
  - Trinity Large Thinking
  - Qwen3 Coder 480B A35B
  - Llama 3.3 70B Instruct
- **Pi:**
  - MoonshotAI: Kimi K2.6 (free) (moonshotai/kimi-k2.6:free)
  - Llama 3.3 70B Instruct (meta-llama/llama-3.3-70b-instruct:free)
  - GLM-4.7-Flash (zai-org/GLM-4.7-Flash)
  - GLM-4.7-Flash (zai-org/GLM-4.7-Flash)
  - MiMo V2.5 Free (mimo-v2.5-free)
  - Nemotron 3 Super Free (nemotron-3-super-free)
  - DeepSeek: DeepSeek V4 Flash (free) (deepseek/deepseek-v4-flash:free)
  - MiniMax: MiniMax M2.5 (free) (minimax/minimax-m2.5:free)
  - MoonshotAI: Kimi K2.6 (free) (moonshotai/kimi-k2.6:free)
  - OpenAI: gpt-oss-120b (free) (openai/gpt-oss-120b:free)
  - Poolside: Laguna M.1 (free) (poolside/laguna-m.1:free)
  - Qwen: Qwen3 Coder 480B A35B (free) (qwen/qwen3-coder:free)
- **Poolside:**
  - Laguna M.1
