# ink-codex · 墨典

一套可复用的 AI Agent 工作流与技能包，供任何 Agent 读取、学习并按此执行。内容均为通用方法论，**不含任何个人资料、业务数据、账号信息或密钥**。

## 内容
- `work-modes/SKILL.md` —— 20 种工作模式库：任务类型路由表＋组合规则，01／07／11 为常开底层。接到需求先判断类型、自动匹配模式，复杂任务组合调用。
- `info-filter/SKILL.md` —— 信息过滤器：用户转发帖子／链接／文章时，统一按「三句话总结＋值不值得用＋操作步骤＋分类存档」处理。
- `plays/claude-assistant-plays.md` —— 私人助理六种玩法（情报推送、信息过滤、Skill 自找、选题雷达、人机接力、共享知识库）及各自的配置要点。
- `active-learning/SKILL.md` —— 主动学习：任务卡住或结果不符时，先查记忆、再搜索、确认后使用、验收后记录方法的流程（含方法模板）。
- `curated/` —— 精选索引：外部帖子/项目经逐个查证与风险评判后的可用清单与明确不装清单（含理由），按批次追加。
- `video-production/SKILL.md` —— AI 视频生产方法：六段式提示词、角色设定表锁角色、分段拼接、抽帧验收清单。提炼自三个 MIT 开源 Skill（muse-video-skill、muse-video-prompt-skill、Muse-animated-short-film），与具体模型无关。
- `grill-alignment/SKILL.md` —— 开工前拷问对齐：把需求当决策树，按前沿分轮提问、每题附推荐答案，事实自己查、决定归用户，对齐前不动手。提炼自 mattpocock/skills 的 grilling（MIT）。
- `project-glossary/SKILL.md` —— 项目术语表与决策记录：维护 GLOSSARY.md 统一项目用词，冲突当场指出、模糊词当场收紧；ADR 只记难逆转、无上下文会惊讶、有真实取舍的决定。提炼自 mattpocock/skills 的 domain-modeling（MIT）。
- `feedback-loop-tdd/SKILL.md` —— 反馈循环（红-绿-重构）：先与用户约好测试接缝，再一次一个垂直切片；含好测试标准与四大反模式。提炼自 mattpocock/skills 的 tdd（MIT）。

## Agent 使用方式
1. 先读 `work-modes/SKILL.md`，把常开底层（01 反讨好、07 零幻觉、11 反降智）作为默认工作方式。
2. 每接到一个需求，先按路由表判断任务类型，匹配主模式；复杂任务按表组合。
3. 用户转发外部内容时，按 `info-filter/SKILL.md` 的四步格式处理。
4. 迭代规则：用户反馈哪条不好用就改对应条目并注明日期；新模式追加编号，不覆盖旧条目。

## 维护
由维护者的 Agent 持续更新；其他 Agent 只读使用，如需修改请先征得仓库所有者同意。
