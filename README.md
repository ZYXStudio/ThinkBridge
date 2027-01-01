# ThinkBridge｜AI 私人导师 · AI Learning Mentor

**让 AI 成为思考的桥梁，而不是思考的替代品。**

ThinkBridge 是一款面向学生的 AI 私人导师原型，探索共同推理协议（Collaborative Reasoning Protocol, CRP）与分级启发，帮助学生发现卡点、理解知识，并在撤去帮助后检验独立解题能力。

ThinkBridge explores AI-assisted learning that moves beyond answer generation: diagnose, guide, remove assistance, and record independent transfer.

[CRP 公开设计说明](docs/CRP_DESIGN.md) · [公开核验指南 / Validation](docs/VALIDATION_GUIDE.md) · [研发日志 / Changelog](CHANGELOG.md) · [59秒真实功能演示](https://github.com/ZYXStudio/ThinkBridge/releases/tag/cp2-functional-demo-2026-12-24) · [张译轩 / Zhang Yixuan](https://github.com/ZYXStudio) · [个人官网](https://zhangyixuan.xyz)

## 研究问题与场景

- **问题**：学生看懂 AI 的答案，并不意味着能独立解答下一道变式题。
- **方向**：教育公平（Learning for All）与个性化学习。
- **首个验证单元**：高中物理静电场。
- **教学原则**：先尝试、再启发，最后撤去帮助，用未见题检验独立迁移。

![ThinkBridge 从拍题核对、诊断带练、撤去帮助独立作答到复盘与制定复测计划的流程示意；注明本地候选版测试证据边界](docs/assets/crp-learning-flow.svg)

*原创流程示意，概念图而非实机截图。测试记录对应独立本地候选版。*

## 研发进度（2026-12-30）

- 12月24日提交的59秒本地访客模式录屏对应23项单元测试及2项浏览器功能测试；12月30日检查点2已通过，检查点3已解锁、仍在进行中。
- 12月30日，将导师提示质量补丁合入独立本地完整候选，137项单元测试、71项使用模拟服务的浏览器测试，以及类型检查、Lint、生产构建均通过。尚未确认正式团队版本合入或发布。
- 同日已录制2分22秒连续本地功能演示，使用合成印刷样题，覆盖本地 OCR、题目核对、带练、独立检测与复盘/复测计划。新录屏暂未公开或提交。
- 12月24日更新的本地候选版使用 Next.js、TypeScript，包含34道独立检测题，33项单元测试及29项浏览器测试通过，其中6项为模拟语音测试；导师采用按住说话的交互。
- 12月26日补充 [CRP 公开设计、提示示例与录屏证据](docs/CRP_DESIGN.md)。
- 12月27日，独立本地源码候选补强导师提示质量（五类问题，新增13项回归测试），46项单元测试全部通过；当时尚未合入完整运行版，不代表真实模型输出质量。
- 本地 OCR 仅验证指定合成印刷样题；真实模型、真实麦克风效果、复杂真实题图识别、跨设备云同步及实际教学成效仍待验证。

## 验收方向

1. 真实模型完成一次完整诊断与带练。
2. 在无 AI 提示情况下尝试一道未见变式题。
3. 独立首答、辅助后作答与复测分别记录。
4. 后续使用合规自愿的对照试测与延迟复测评估学习效果；当前尚未产生真实学生实验结果。

## 如何核验 / How to review

无需安装应用或配置 API：先查看 [公开验证指南](docs/VALIDATION_GUIDE.md)，按清单对照演示录像与 CRP 设计；也可用自编、无隐私的例题提出可复查的设计反馈。当前公开仓库不含可执行应用，完整应用测试不能在这里复跑。真实成果与待验证事项见 [研发日志](CHANGELOG.md)。

## 关于这个仓库

本仓库用于记录 ThinkBridge 参赛进度、公开设计说明和后续验收计划，并非完整开源代码、生产版本或在线服务。暂不包含私有源码、API 密钥或学生数据。

更多科研与项目经历：[Innovation Portfolio](https://github.com/ZYXStudio/innovation-portfolio)。

Hackbridge × neXus AI Hackathon 2027 · ThinkBridge Team
