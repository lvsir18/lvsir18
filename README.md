<a href="https://lvsir18.github.io/"><img src="./assets/profile.svg" width="100%" alt="Xujie Lv · Algorithm Engineer · Agent Systems and LLM Post-Training · Sichuan University"></a>

<p align="center">
  <a href="https://lvsir18.github.io/"><b>Personal site</b></a> &nbsp;·&nbsp;
  <a href="https://orcid.org/0009-0008-9338-4889">ORCID</a> &nbsp;·&nbsp;
  <a href="mailto:lvxujie1227@gmail.com">Email</a> &nbsp;·&nbsp;
  <a href="https://github.com/lvsir18/lvsir18/blob/main/README.zh-CN.md">简体中文</a>
</p>

I’m **Xujie (Peter) Lv** from Sichuan University. I build **AI agents** and work on **LLM post-training**. My favorite bugs hide in successful runs. Did the model call the right tool, use the evidence correctly, and earn its score?

<p align="center">
  <a href="https://github.com/lvsir18/GoldAgent"><img src="./assets/goldagent.svg" width="49%" alt="GoldAgent · 63 evaluation scenarios across 12 categories"></a>
  <a href="https://github.com/lvsir18/CS336Spring-2026-Learning-Assignments/blob/main/docs/a5.md"><img src="./assets/alignment.svg" width="49%" alt="CS336 · GSM8K strict accuracy · SFT 25.02%, DPO 27.07%, GRPO + KL 36.09%"></a>
</p>

**[GoldAgent](https://github.com/lvsir18/GoldAgent) · Eight runs finished. Why did only six pass?**<br>
I built a LangGraph agent for gold market research. In a live retest of four tasks run twice each, the model got the math right both times it failed. It skipped `analyze_portfolio`, so there was no tool output to verify the result. [Failure analysis](https://github.com/lvsir18/GoldAgent/blob/main/docs/SYNTHESIS_RECOVERY.md) · [Eval suite](https://github.com/lvsir18/GoldAgent/blob/main/evals/README.md)

**[CS336](https://github.com/lvsir18/CS336Spring-2026-Learning-Assignments) · DPO or GRPO from the same SFT checkpoint?**<br>
I fine-tuned OLMo-2-0425-1B and evaluated each method with one sample per question. On 1,319 GSM8K test questions, strict accuracy was 25.02% for SFT, 27.07% for DPO and **36.09% for GRPO + KL**. [Experiments](https://github.com/lvsir18/CS336Spring-2026-Learning-Assignments/blob/main/docs/a5.md) · [Training code](https://github.com/lvsir18/CS336Spring-2026-Learning-Assignments/blob/main/scripts/train_alignment_formal.py)

## More projects

- **[CareerPilot](https://github.com/lvsir18/CareerPilot)** · A job search agent that verifies listings on company sites, explains skill gaps and resumes interrupted searches.
- **[SCIKAG](https://github.com/lvsir18/SCIKAG)** · A biology QA system that links knowledge graph answers back to the passages that support them.
- **[Claw Voice Agent](https://github.com/lvsir18/claw-voice-agent)** · A local voice assistant with a wake word, Whisper, Qwen on vLLM and CosyVoice.
- **[Jetson AGX Orin](https://github.com/lvsir18/edge-llm-on-jetson-orin-64GB)** · I benchmarked Qwen models from 2B to 27B on edge hardware. The 14B model led on ATIS intent accuracy.

## My course notes in Chinese

[CMU AI Agents](https://github.com/lvsir18/CMU-AI-Agents-Autumn-2026-Learning-Notes) &nbsp;·&nbsp; [Stanford CS336](https://github.com/lvsir18/CS336Spring-2026-Learning-Notes) &nbsp;·&nbsp; [Stanford CS224N](https://github.com/lvsir18/CS224n-Winter-2026-Learning-Notes)
