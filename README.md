# MotionCore

### 具身数据治理平台

**从原始视频到可训练数据，让每个结论都能追溯到具体帧。**

<p align="center">
  <img src="assets/motioncore-cover.jpg" alt="MotionCore 具身数据治理平台" width="100%" />
</p>

MotionCore 是一组各管一件事的专用 AI。标注模型从原始视频算出双手的三维轨迹，质检模型判断数据和标签能不能用，清洗模型把能修的修好、修不了的丢掉，再导出 LeRobot。每个模型单独评测，每个结论都对得回具体的帧。

### 宣传视频

https://github.com/user-attachments/assets/395d79ad-b9dd-4160-b00b-11851f62c4b6

### 工作流程

| 环节 | 处理内容 |
| --- | --- |
| 轨迹标注 | 从第一视角操作视频中生成双手的三维运动轨迹 |
| 数据质检 | 检查数据与标签质量，标记异常及其对应帧 |
| 数据清洗 | 修复可恢复问题，剔除无法修复的片段 |
| 数据导出 | 生成可用于后续训练的 LeRobot 数据 |
| 结果追溯 | 为每项质量判断保留帧级依据，支持复核与评测 |

MotionCore 面向机器人操作数据、具身数据集治理和策略训练前的数据准备。它将标注、质检、清洗和导出组织成可评测、可复核的处理流程，帮助团队建立质量更稳定的数据集。

**产品官网**：[motioncore.tsingtaoai.com](https://motioncore.tsingtaoai.com)

**产品简介**：[下载 MotionCore 简介 PDF](assets/motioncore-intro.pdf)

---

MotionCore 由 TsingtaoAI 研发。
