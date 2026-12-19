---
name: instagram-growth-suite
slug: instagram-growth-suite
description: "Instagram 增长运营套件：13 个技能覆盖选题、Reels 脚本与钩子评分、文案、轮播、Story、主页优化、周计划、竞品 viral 研究、去 AI 味、评论区/私信回复、内容复用与复盘。当用户要做 Instagram 内容、写 Reel/短视频脚本、写 caption、优化主页、找爆款选题、规划一周内容、去 AI 味、回复评论私信、复盘数据，或提到 ig-reel / ig-caption / ig-viral / ig-human / Instagram 运营 / 涨粉 / 爆款钩子时使用。所有技能只生成可复制内容，绝不代替用户发布（Instagram 自动发布违反其条款）。"
version: 1.0.0
displayName: Instagram 增长运营套件 · IG Growth Suite
summary: "基于 26 个实测钩子公式与 74 条真实短视频语料的 Instagram 全链路运营套件：13 个技能、5 个本地脚本，覆盖从爆款研究到 Reel 脚本、文案、主页评分、去 AI 味到复盘的完整闭环。"
tags: [Instagram, 社交媒体运营, 短视频脚本, 文案, 涨粉, 去AI味]
license: MIT
homepage: https://github.com/Jakeschincariol/instagram-agent-skill
agent_created: true
allowed-tools: Read,Write,Bash
---

> **署名与授权**：本套件移植自 [Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill)，作者 **Jake Schincariol**（opusjake.ai），许可 **MIT**（见 [LICENSE.md](./LICENSE.md)）。MIT 允许修改与商用，须保留版权声明。移植仅做平台适配与中文入口编排，13 个子技能内容未改动。

# Instagram 增长运营套件

一个账号从「发什么」到「发完怎么复盘」的完整工具箱。**先研究、再创作、后润色、终复盘**——按用户所处环节选择对应技能，不要一次全跑。

## 技能路由

| 用户需求 | 调用技能 | 位置 |
|---|---|---|
| 写一个 Reel / 短视频脚本 / 钩子 | `ig-reel` | `skills/ig-reel/SKILL.md` |
| 找本赛道正在爆的内容、建 swipe 库 | `ig-viral` | `skills/ig-viral/SKILL.md` |
| 写文案 caption（含前 125 字截断预览） | `ig-caption` | `skills/ig-caption/SKILL.md` |
| 做轮播图 / 瀑布流帖子 | `ig-carousel` | `skills/ig-carousel/SKILL.md` |
| 规划每日 Story 序列与贴纸 | `ig-story` | `skills/ig-story/SKILL.md` |
| 主页评分（100 分）与改写 | `ig-profile` | `skills/ig-profile/SKILL.md` |
| 排一周内容计划与互动名单 | `ig-plan` | `skills/ig-plan/SKILL.md` |
| 去 AI 味 / 清理隐形字符 / 检测 | `ig-human` | `skills/ig-human/SKILL.md` |
| 在别人帖子下写评论 | `ig-comment` | `skills/ig-comment/SKILL.md` |
| 写自己帖子下的评论区回复 | `ig-reply` | `skills/ig-reply/SKILL.md` |
| 关键词自动回复 / 首条私信 / 合作邀约 | `ig-dm` | `skills/ig-dm/SKILL.md` |
| 一条素材复用成一整周内容 | `ig-repurpose` | `skills/ig-repurpose/SKILL.md` |
| 复盘已发内容的数据 | `ig-audit` | `skills/ig-audit/SKILL.md` |

## 执行前必读

1. **声音档案**：读 `~/.claude/instagram/voice.md`（Gemini/Antigravity 下为对应 config 目录）。不存在时，向用户要 **3 条他自己的 Reel**，转写后推断语气并写入。没有声音档案就不要写脚本——用户得把这些话说出口，语气错了整条不可用。
2. **swipe 库**：若 `~/.claude/instagram/swipe.md` 存在则读它（`/ig-viral` 生成），它是用户所在赛道当下有效的钩子证据，优先于默认公式。
3. **先读子技能全文**：上表只是路由。选定后必须完整读取对应 `SKILL.md` 再执行，里面有脚本用法、结构模板和边界。

## 五个会真正运行的脚本（本地，无网络、无上传）

| 脚本 | 作用 | 调用 |
|---|---|---|
| hookscore.py | 五项钩子打分，抓烂钩子 AUC 0.83 | `python3 skills/ig-reel/hookscore.py --hook "钩子"` |
| beats.py | 脚本转带时间码的分镜表，标注四大致命节奏问题 | `python3 skills/ig-reel/beats.py script.txt --target 30` |
| caption.py | 显示信息流实际可见的前 125 字 + 文案体检 | `python3 skills/ig-caption/caption.py caption.txt` |
| humanize.py / detect.py | 清理隐形字符与陈词滥调 / 五项人味检测 | `python3 skills/ig-human/humanize.py draft.txt --report` |
| swipe.py | 按账号自身中位数计算爆款倍数，命名公式 | `python3 skills/ig-viral/swipe.py captured.tsv` |

脚本仅用 Python 标准库，无第三方依赖，无网络请求。数据文件：`hooks.json`（26 公式）、`slop.json`（154 陈词 + 18 类隐形字符）、`rubric.json`（主页 100 分）。

## 硬性边界

- **绝不发布**：所有技能输出「可复制内容块」，用户自己发。自动发布/批量互动违反 Instagram 条款并会导致账号受限。这是设计，不是事后补充。
- **不抓取**：`/ig-viral` 是「读」不是「爬」——人类速度、用户自己驾驶浏览器、不要密码、不代登录。
- **不编造**：缺数字就写 `{{your number}}` 并标记，绝不编造指标、客户或成果。
- **诚实声明**：钩子评分能抓烂钩子（AUC 0.83），但**不能选赢家**（AUC 0.56，接近抛硬币）。别向用户承诺「必爆」或「不可检测」。
- **平台数字会过期**：话题标签上限 2025-12 已从 30 改为 5；若与 Instagram 当前行为冲突，以 Instagram 为准。

## 商业化提示

MIT 允许商用。若做成付费 Skill，付费点建议放在「钩子评分 + swipe 爆款研究 + 全套去 AI 味」这组真正有脚本支撑、且用户肉眼难替代的能力上；不要为「必爆」「过检测」等无法兑现的承诺定价。
