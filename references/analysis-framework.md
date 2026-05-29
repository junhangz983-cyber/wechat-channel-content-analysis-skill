# 方比比视频号内容数据分析框架

This reference is distilled from the Feishu document `#方比比先生 视频号内容数据分析`.

## Prime Directive

Data analysis exists to feed back into 方比比 content iteration: topic selection, operation planning, editing, title, cover, and comment-area strategy.

Never analyze metrics as cold numbers. Ask which audience reaction created the number.

The target user is the运营策划 team. The output must help decide:

- 为什么爆
- 为什么没爆
- 下一条怎么拍

## Input Checklist

The current data source is manually pasted material. Ask for or infer as much as possible:

- Post identifier, title, publish date, topic, script/transcript, cover, opening line, ending line.
- Views, likes, comments, shares, favorites, completion, average watch duration, follower growth, click-through if available.
- Comment samples, especially repeated phrases and disagreements.
- Comparison set: previous post, same topic, same title pattern, same time period, or account average.

If some data is missing, proceed with what exists and mark confidence as high/medium/low.

Do not block analysis just because spreadsheet fields are missing.

## Abnormal Value Map

| Signal | Usually Means | Check |
|---|---|---|
| High share, ordinary like | The post helps audience express identity or send a message to someone else | Does the line sound like "I want my child/mom/friend to see this"? |
| High like, low comment | Emotional agreement without debate | Is the conclusion warm but not open-ended? |
| High comment | Identity conflict, disagreement, self-reporting, or a question people can answer | Are comments telling their own story? |
| High views, weak interaction | Title/cover clicked, content did not deepen the promise | Is the opening stronger than the body? |
| Low views, strong interaction | Packaging problem, not necessarily topic problem | Could title/cover/opening make the audience recognize itself faster? |
| Strong completion | Narrative tension holds | Where is the reversal, reveal, or emotional payoff? |

## Motive Prompts

### 转发动机

Ask:

- Who would forward this, and to whom?
- What sentence does the forwarder want the receiver to understand without saying directly?
- Is the post a blessing, apology, reminder, proof, or emotional proxy?

### 爱心动机

Ask:

- Which moment made the viewer feel warm, proud, guilty, grateful, or protected?
- Is the like for the speaker, for the mother/family figure, or for the viewer's own memory?
- Is there a specific scene or object carrying the feeling?

### 评论动机

Ask:

- What can the audience answer from personal experience?
- Does the post invite self-reporting, disagreement, confession, blessing, or comparison?
- Did any wording trigger resistance because it sounded like accusation rather than empathy?

### 选题命中

Name the audience's bottom desire in one sentence:

- `被孩子理解、被看见、被爱`
- `希望妈妈先爱自己`
- `想证明自己没有忘本`
- `想把妈妈重新养一遍`
- `想让家人知道自己的亏欠和感谢`
- `想祝福、转运、讨好彩头`

## 方比比 / 妈妈粉 Content Heuristics

- Use specific actions:打钱、送礼物、发消息、回家、夸妈妈、陪外婆、备忘录、红包、康乃馨、排骨汤.
- Use identity anchors when useful: `年入百万00后`, `潮汕00后`, `妈妈粉`, `外婆`, `家`.
- Strong emotional pieces usually move from a small real scene to a larger emotional truth.
- Avoid starting from moral instruction. Start from the child's guilt, gratitude, protection, or wanting to repay.
- If teaching mothers to love themselves, soften the angle through "孩子心疼妈妈", not "妈妈你应该".

## 爆 / 没爆 Diagnosis

### 为什么爆

Look for a repeatable structure, not a vague feeling:

- Identity hook: `年入百万00后` makes the speaker worth hearing.
- Family relation: mother, father,外婆,孩子 creates instant recognition.
- Specific scene: money transfer, message, gift, homecoming, soup, note, red packet.
- Emotional reversal: child receives love -> child wants to repay; mother sacrifices -> child sees it.
- Shareable sentence: the viewer can send it to express gratitude, guilt, blessing, or longing.

### 为什么没爆

Check these failure points:

- Recognition is slow: audience cannot identify "this is about me/my family" in the first seconds.
- Emotion is abstract: too much conclusion, not enough object/action/scene.
- Tone is accusatory: it sounds like judging mothers or children instead of understanding them.
- Title gives away the answer: no curiosity gap.
- Topic is correct but packaging is weak: low view with good interaction usually means title/cover/opening failed.
- Topic is too internal: meaningful to the creator, but not a public emotional trigger.

### 下一条怎么拍

Convert analysis into a shootable brief:

- `题眼`: one sentence naming the content opportunity.
- `开场问题`: one question that immediately identifies the audience.
- `核心场景`: one concrete memory/action/object.
- `情绪转折`: the moment where audience understanding deepens.
- `金句/收束`: one shareable line, not a moral lecture.
- `评论钩子`: one question that invites viewers to tell their own story.

## Iteration Menu

Choose only the useful items; do not dump all of them.

### Topic

- Continue the proven emotional engine with a new concrete scene.
- Reframe the same topic from opposite identity: child, mother, father,外婆, viewer.
- Create a test pair: one stronger empathy version vs one stronger information version.

### Title

- Preserve the account/IP anchor if it improves recognition.
- Put the audience's emotional question in the second half.
- Avoid giving the whole answer in the title; leave a clean curiosity gap.

### Script

- Strengthen the opening with a question or contradiction.
- Add one physical detail before the conclusion.
- Replace abstract praise with a lived scene.
- Remove blame-like phrasing if comments show resistance.

### Editing / Cover

- Put the highest-recognition phrase on the cover.
- Make the first 3 seconds match the title promise.
- Keep emotional pauses where the viewer needs time to feel the turn.

### Comment Area

- Pin a comment that invites stories, not just agreement.
- Ask a low-barrier question: "你妈妈最常说的一句话是什么？"
- Collect repeated comments as next topic evidence.

## Manual Paste Template

When the user asks what to provide, request this compact format:

```text
标题：
播放：
点赞：
评论：
转发：
收藏：
文案/逐字稿：
封面文字：
评论区原话：
对比对象：
我想判断：
```

If the user only has title + text + rough performance, still analyze with `置信度：低/中`.

## Final Answer Rules

- Use the `事实-归因-迭代` output frame by default.
- Do not create extra top-level sections unless the user explicitly asks for a broader report.
- Use exact evidence from the post when available.
- Separate confirmed data from inference.
- Put all next-shoot and operation planning actions under `③迭代`.
- Actions must be useful to运营策划, not generic content theory.
