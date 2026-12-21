# T1.4 · Local Model Deployment

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Testing on an 8 GB VRAM / 32 GB RAM laptop whether local LLM deployment delivers real daily utility or is mostly hardware flexing**. **Research**: nothing has been benchmarked yet.

| | |
|---|---|
| **Problem** | There is a lot of hype about running open-source AI models on your own laptop, and little that says which everyday jobs it genuinely helps with and which it only makes slower and more fiddly. |
| **What I built** | So far, a survey of my own laptop's hardware and a shortlist of open-source models that fit it, using Ollama (an existing tool that downloads and runs open-source models). The side-by-side comparison with a cloud API, with one verdict per kind of task, is the plan and has not started. |
| **Key choice** | I count only the 8 GB of real graphics memory, not the extra memory Windows borrows from the system and also lists, because counting it would pick models that fit on paper and run slowly in practice. I also do not assume local should replace the cloud: each kind of task gets its own verdict. |
| **Results** | No benchmark results yet: 0 comparison runs on this laptop as of 14 December. What exists is a measured hardware profile (8 GB graphics memory, 32 GB RAM) and a shortlist drawn from 11 outside articles, whose speed figures come from other people's machines. |
| **My part, AI's part** | AI coding agents (Antigravity, Claude Code) keep the project files and notes up to date. I set the question and the rules, redirected the goal on 6 December, and accept or reject every change. Nothing has been benchmarked yet, so there is no output to check. |
| **What went wrong, and limits** | The first goal only asked whether a model runs at all; on 6 December I redirected it to whether it beats a cloud API for real work. Limits: no benchmark has been run yet, and the speed figures in the survey come from other people's laptops and must be re-checked here. |
| **Tools** | Ollama · Antigravity · Claude Code |

> [!IMPORTANT]
> **Want the full project materials?** Design notes, diagrams, data and selected code. If you have my résumé, click “Project notes” in it to read them; or leave your email and I'll open them for you.
>
> [![Ask for the materials](https://img.shields.io/badge/Ask%20for%20the%20materials-f0b44c?style=for-the-badge)](https://invite.evanh.dev/request/) [![Already have access? Sign in →](https://img.shields.io/badge/Already%20have%20access%3F%20Sign%20in%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/t1-4/)

## The idea

There is plenty of hype around running open-weight LLMs locally, along with confusing quantization charts and benchmarks. On a regular consumer laptop (8 GB VRAM + 32 GB RAM), the practical question is much simpler: **compared with calling a cloud API, where do local models genuinely help real engineering workflows and everyday life — and where are they just slow, fragile novelty?**

Rather than assuming local models should replace the cloud, this study tests both on actual day-to-day workloads so each workload gets an honest verdict on whether local deployment actually pulls its weight.

## Status

Hardware ceiling profiling completed; the fixed-task benchmark is queued to run, and raw local configs stay private. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

If you have run into the same problem, I would like to hear where you got stuck: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 13 December 2026. An independent personal study, not affiliated with or endorsed by any vendor named here.

© 2026 Local Model Deployment. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
