---
name: wechat-channel-content-analysis
description: Analyze 方比比先生 WeChat Channels / 视频号 content performance for operation planning. Use when Codex needs to review manually pasted 视频号 data, compare爆款/没爆内容, explain why a post exploded or failed, diagnose title/script/cover/editing/comment issues, summarize audience motives, and decide下一条怎么拍、选题怎么迭代、运营策划怎么跟进.
---

# WeChat Channel Content Analysis for 方比比

## Operating Rule

Treat every metric as evidence of a real person's response. Do not stop at "views are high/low"; use the data to improve content decisions.

Default to Chinese output unless the user asks otherwise.

This skill primarily serves the 方比比 account. Optimize for运营策划 decisions: why it exploded, why it did not, and what to shoot next.

## Input Rule

Assume the user currently pastes data manually. Do not require a spreadsheet or API.

Accept rough inputs such as:

- 标题 + 播放/点赞/评论/转发/收藏
- 视频文案/逐字稿
- 评论区原话
- 封面文字、发布时间、同组选题对比

If the user gives incomplete data, proceed with a confidence label instead of blocking:

- `高`: title, script, and at least 3 interaction metrics are present.
- `中`: title/script plus some metrics are present.
- `低`: only title or only broad performance is present.

## Core Workflow

Use the `事实 -> 归因 -> 迭代` chain.

1. **事实**: Identify abnormal values and contrasts.
   - Compare high/low posts, not isolated numbers.
   - Call out unusual shares, likes, comments, completion, follower conversion, title click, or comment sentiment.
   - Name the exact content unit: title, opening question, emotional turn, scene, sentence, cover, editing rhythm, comment prompt.

2. **归因**: Explain why the abnormal value happened.
   - `转发动机`: why someone would forward it.
   - `爱心动机`: why someone would like it.
   - `评论动机`: why someone would comment.
   - `选题命中`: which audience desire, pain, identity, guilt, pride, fear, or blessing was hit.
   - Separate content reasons from distribution noise. If evidence is thin, say so.

3. **迭代**: Convert diagnosis into actions.
   - Give next topic angles, title directions, script adjustments, cover cues, editing notes, and comment-area operations.
   - Keep actions concrete enough to shoot or edit, not just "strengthen empathy".

## When Analyzing 方比比 / 情感口播

Prefer the frame from the source document:

- Mother/family content often wins through being seen, understood, protected, blessed, or repaid.
- Strong posts usually include a specific object/action/scene, not only a moral conclusion.
- Use child-to-mother empathy before teaching mothers what they "should" do.
- If the copy sounds accusatory toward mothers, mark it as a risk and rewrite the angle toward understanding.
- For titles, preserve the IP anchor when useful, such as `年入百万00后，...`, then add a short emotional hook.

## Required Judgment

Every analysis must answer these three questions:

1. `为什么爆`: what audience motive and content structure made it spread.
2. `为什么没爆`: where recognition, emotion, packaging, or distribution likely broke.
3. `下一条怎么拍`: the next shootable topic, opening question, emotional turn, title direction, and comment prompt.

If the user gives only爆款 samples, infer repeatable patterns. If the user gives both爆款 and没爆 samples, explain the contrast before giving actions.

## Output Shape

Default to this exact output frame:

```markdown
## 数据分析框架

【事实-归因-迭代】

### ①事实
看见了什么异常值？

### ②归因
为什么是异常值？

- 转发动机（为什么转发？）：
- 爱心动机（为什么爱心？）：
- 评论动机（为什么评论？）：
- 选题命中（人群的底层渴望）：

### ③迭代
下一步哪个方面可以怎么干/做得更好？
```

Keep the wording close to this frame. Put title, script, cover, editing, comment-area, and next-shoot suggestions under `③迭代` instead of adding new top-level sections.

## Reference

When the task needs a sharper rubric or reusable template, read `references/analysis-framework.md`.
