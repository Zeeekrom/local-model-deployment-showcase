# T1.4 · Local Model Deployment

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Benchmarking dense and MoE local models within an 8 GB VRAM consumer laptop budget**

## The idea

Privacy-sensitive workflows and offline demonstrations cannot always call cloud APIs. On a consumer laptop (8 GB VRAM + 32 GB system RAM), picking a local model by parameter count alone fails quickly: context spills into system memory, tool calling breaks, or throughput drops too low for interactive use.

This study measures local inference across two tiers on fixed tasks (structured JSON / tool calling, bilingual writing, long-document reading and vision):
1. **Pure-VRAM dense tier:** models that fit wholly inside 8 GB VRAM for responsive interactive use.
2. **Offloaded MoE tier:** sparse Mixture-of-Experts models split between GPU and 32 GB RAM to test whether quality gains justify lower token speeds.

## Status

Hardware ceiling profiling and initial candidate matrix completed; repeatable fixed-task benchmark suite is queued to run, and raw local configs stay private. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

If you have run into the same problem, I would like to hear where you got stuck: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 6 December 2026. An independent personal study, not affiliated with or endorsed by any vendor named here.

© 2026 Local Model Deployment. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
