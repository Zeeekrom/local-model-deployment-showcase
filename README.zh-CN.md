# T1.4 · 本地模型部署

[![English](https://img.shields.io/badge/English-9e9e9e?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1B5E20?style=flat-square)](README.zh-CN.md)

**在 8 GB 显存 + 32 GB 内存消费级笔记本预算下建立稳定的本地大模型基线**

## 想法

隐私敏感和完全离线场景不能依赖云端 API。但在 8 GB 显存 + 32 GB 内存的笔记本上，只看参数量选模型很容易踩坑：上下文一长就溢出到内存、JSON 工具调用不稳定，或者吞吐量掉到没法交互。

这项研究在固定测试集（结构化输出与工具调用、中英双语写作、长文档阅读与识图）上对比两档路线：
1. **纯显存稠密档**：完整放进 8 GB 显存，保交互响应速度。
2. **混合专家（MoE）卸载档**：GPU + 32 GB 内存协同，检验质量提升能否抵消速度代价。

## 状态

已完成本机硬件摸底与候选档位梳理；固定测试集的吞吐、显存与工具调用准确率对比尚待实测，本地环境脚本保持私有。属于 T 系列：[T0 · 技术实验室](https://github.com/Zeeekrom/t0-tech-lab/blob/main/README.zh-CN.md)。

你要是碰到过同样的问题，我很想听听你当时卡在哪：[领英私信我](https://www.linkedin.com/in/evan-h-165976301/)，或发邮件到 [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com)。

最后更新于 2026 年 12 月 6 日。这是个人的独立研究，和文中提到的厂商没有关系，也没有得到它们的认可。

© 2026 Local Model Deployment，保留所有权利，见 [LICENSE](LICENSE)。未经书面许可，本仓库的内容不得复制、转载或改编，不得抓取、批量下载，也不得用来训练或评测 AI 模型。欢迎分享链接。条款由 AI 协助起草，未经律师审阅。
