# ThinkBridge｜AI 私人导师 · AI Learning Mentor

**让 AI 成为思考的桥梁，而不是思考的替代品。**

ThinkBridge 是一款面向学生的 AI 私人导师原型，探索共同推理协议（Collaborative Reasoning Protocol, CRP）与分级启发，帮助学生发现卡点、理解知识，并在撤去帮助后检验独立解题能力。

ThinkBridge explores AI-assisted learning that moves beyond answer generation: diagnose, guide, remove assistance, and record independent transfer.

[CRP 公开设计说明](docs/CRP_DESIGN.md) · [59秒真实功能演示](https://github.com/zhangyixuan1122/ThinkBridge/releases/tag/cp2-functional-demo-2026-12-24) · [张译轩 / Zhang Yixuan](https://github.com/zhangyixuan1122) · [个人官网](https://zhangyixuan.xyz)

## 研究问题与场景

- **问题**：学生看懂 AI 的答案，并不意味着能独立解答下一道变式题。
- **方向**：教育公平（Learning for All）与个性化学习。
- **首个验证单元**：高中物理静电场。
- **教学原则**：先尝试、再启发，最后撤去帮助，用未见题检验独立迁移。

## 研发进度（2026-12-26）

- 59秒本地访客模式录屏已经提交 Hackbridge × neXus 检查点2，仍待审核；该录屏对应23项单元测试及2项浏览器功能测试。
- 12月24日更新的本地候选版使用 Next.js、TypeScript，包含34道独立检测题，33项单元测试及29项浏览器测试通过，其中6项为模拟语音测试；导师采用按住说话的交互。
- 12月26日补充 [CRP 公开设计、提示示例与录屏证据](docs/CRP_DESIGN.md)。
- 真实模型调用、真实麦克风效果、图像识别、跨设备同步及真实教学效果仍待验证。

## 验收方向

1. 真实模型完成一次完整诊断与带练。
2. 在无 AI 提示情况下尝试一道未见变式题。
3. 独立首答、辅助后作答与复测分别记录。
4. 后续使用合规自愿的对照试测与延迟复测评估学习效果；当前尚未产生真实学生实验结果。

## 关于这个仓库

本仓库用于记录 ThinkBridge 参赛进度、公开设计说明和后续验收计划，并非完整开源代码、生产版本或在线服务。暂不包含私有源码、API 密钥或学生数据。

更多科研与项目经历：[Innovation Portfolio](https://github.com/zhangyixuan1122/innovation-portfolio)。

Hackbridge × neXus AI Hackathon 2027 · ThinkBridge Team
