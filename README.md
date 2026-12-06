# T1.4 · Local Model Deployment

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Testing on an 8 GB VRAM / 32 GB RAM laptop whether local LLM deployment delivers real daily utility or is mostly hardware flexing**

## The idea

There is plenty of hype around running open-weight LLMs locally, along with confusing quantization charts and benchmarks. On a regular consumer laptop (8 GB VRAM + 32 GB RAM), the practical question is much simpler: **compared with calling a cloud API, where do local models genuinely help real engineering workflows and everyday life — and where are they just slow, fragile novelty?**

Rather than assuming local models should replace the cloud, this study tests both on actual day-to-day workloads (structured JSON / tool calling, offline codebase & document Q&A, privacy-sensitive notes, bilingual writing and vision):

1. **Pure-VRAM dense tier (4B–9B):** models that stay completely inside 8 GB VRAM to test their speed and quality ceiling.
2. **Offloaded MoE tier (26B–35B):** sparse models split across GPU and 32 GB RAM to test whether better reasoning offsets memory overhead and slower throughput.
3. **Practicality verdict vs cloud APIs:** record latency, failure modes, setup friction and genuine offline/privacy payoff so each workload gets an honest verdict on whether local deployment actually pulls its weight.

## Status

Hardware ceiling profiling and initial candidate matrix completed; repeatable fixed-task benchmark suite is queued to run, and raw local configs stay private. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

If you have run into the same problem, I would like to hear where you got stuck: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 6 December 2026. An independent personal study, not affiliated with or endorsed by any vendor named here.

© 2026 Local Model Deployment. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
