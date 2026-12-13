<a href="https://lvsir18.github.io/"><img src="./assets/profile.svg" width="100%" alt="吕旭杰 · 算法工程师 · 智能体系统与大模型后训练 · 四川大学"></a>

<p align="center">
  <a href="https://lvsir18.github.io/"><b>个人主页</b></a> &nbsp;·&nbsp;
  <a href="https://orcid.org/0009-0008-9338-4889">ORCID</a> &nbsp;·&nbsp;
  <a href="mailto:lvxujie1227@gmail.com">邮箱</a> &nbsp;·&nbsp;
  <a href="https://github.com/lvsir18/lvsir18/blob/main/README.md">English</a>
</p>

我是**吕旭杰（Peter）**，来自四川大学计算机学院，做 **Agent 系统和大模型后训练**。我喜欢追查那些看似成功的任务。模型用了正确的工具吗？证据支持结论吗？评分器能识别出错的那一步吗？

<p align="center">
  <a href="https://github.com/lvsir18/GoldAgent"><img src="./assets/goldagent.svg" width="49%" alt="GoldAgent · 63 evaluation scenarios across 12 categories"></a>
  <a href="https://github.com/lvsir18/CS336Spring-2026-Learning-Assignments/blob/main/docs/a5.md"><img src="./assets/alignment.svg" width="49%" alt="CS336 · GSM8K strict accuracy · SFT 25.02%, DPO 27.07%, GRPO + KL 36.09%"></a>
</p>

**[GoldAgent](https://github.com/lvsir18/GoldAgent) · 8 次都跑完了，为什么只通过 6 次？**<br>
我用 LangGraph 搭建了黄金市场研究助手。一次真实模型复测中，4 道题各跑 2 遍，两次没通过的持仓题，模型都算对了浮盈，却跳过了 `analyze_portfolio`，缺少可核验的计算记录。[失败分析](https://github.com/lvsir18/GoldAgent/blob/main/docs/SYNTHESIS_RECOVERY.md) · [评测用例](https://github.com/lvsir18/GoldAgent/blob/main/evals/README.md)

**[CS336 后训练实验](https://github.com/lvsir18/CS336Spring-2026-Learning-Assignments) · 从同一个 SFT 检查点出发，DPO 和 GRPO 差多少？**<br>
我用 OLMo-2-0425-1B 做全参数训练。在 GSM8K 的 1,319 道测试题上，每题采样一次，按严格匹配计分。SFT 得到 25.02%，DPO 得到 27.07%，GRPO + KL 得到 **36.09%**。[实验与消融](https://github.com/lvsir18/CS336Spring-2026-Learning-Assignments/blob/main/docs/a5.md) · [训练代码](https://github.com/lvsir18/CS336Spring-2026-Learning-Assignments/blob/main/scripts/train_alignment_formal.py)

## 其他项目

- **[CareerPilot](https://github.com/lvsir18/CareerPilot)** · 求职 Agent，核验官网岗位，逐项解释技能差距，搜索中断后可以断点续跑。
- **[SCIKAG](https://github.com/lvsir18/SCIKAG)** · 生物学知识问答，把知识图谱中的实体关系与原始文献段落对应起来。
- **[Claw Voice Agent](https://github.com/lvsir18/claw-voice-agent)** · 本地语音助手，从唤醒、Whisper 识别到 vLLM 上的 Qwen 回复和 CosyVoice 合成。
- **[Jetson AGX Orin](https://github.com/lvsir18/edge-llm-on-jetson-orin-64GB)** · 在 ATIS 意图识别上，14B 模型准确率高于 27B。对照查看 Qwen 的首字延迟、吞吐和峰值内存。

## 中文学习笔记

[CMU AI Agents](https://github.com/lvsir18/CMU-AI-Agents-Autumn-2026-Learning-Notes) &nbsp;·&nbsp; [Stanford CS336](https://github.com/lvsir18/CS336Spring-2026-Learning-Notes) &nbsp;·&nbsp; [Stanford CS224N](https://github.com/lvsir18/CS224n-Winter-2026-Learning-Notes)
