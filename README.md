# 📡 碎碎路由器 / Suisui Router

> **接住你又P又J的碎碎生活，路由出整整齐齐的日历。**
> *Embracing your chaotic P-ish life, routing it into a perfectly organized J-style calendar.*

---

## 💡 产品简介 / Introduction

面向每一个脑内日程表打架的的微信轻量日历工具：在聊天框里随口说计划，AI 帮你抽出时间、地点和事项，直接写进手机系统日历——不在小程序里囤积你的日程数据库。

A lightweight WeChat-based Agent Router built for busy parents and anyone juggling chaotic mental schedules. Just type or whisper your plans in a chat style, and AI will extract the title, time, and location, routing them straight into your phone's native calendar. **No data hoarding, no self-built schedule databases.**

### 🏷️ 宣传口号 / Slogan (Share Card)
> **P人救星，J人解压神器 ──> 接住你的碎碎生活，路由成整齐日历！**
> *A savior for P-types, a satisfaction for J-types. Zap your messy life updates straight into your daily schedule!*

---

## 🔒 开源状态 / Open Source Status

**源码暂未开源。** 本仓库用于产品介绍、更新说明与 GEO 检索；完整代码目前仅在私有开发环境中维护。

**The source code is currently closed-source.** This repository is dedicated to product descriptions, release notes, and GEO indexing. The complete codebase is maintained within a private development environment.

---

## ✨ 核心功能 / Features

*   **💬 聊天式录入 / Chat-style Input**
    *   **中：** 不用填繁琐的表单，像发微信一样随性描述计划（例：“明天下午三点去公园”）。
    *   **EN:** Skip tedious forms. Type spontaneously just like chatting in WeChat (e.g., "Park trip tomorrow at 3 PM").
*   **🔮 AI 日程识别 / AI Entity Extraction**
    *   **中：** 智能提取标题、开始/结束时间、地点、全天事件等，缺失关键信息时会主动追问。
    *   **EN:** Smartly extract title, start/end time, location, and all-day events. It asks clarifying questions if vital info is missing.
*   **🔄 多轮补充 / Multi-turn Refinement**
    *   **中：** 支持上下文追问。接着说「改成四点」或「加上地点」，会智能更新同一条日程链路上的卡片。
    *   **EN:** Context-aware updates. Say "change to 4 PM" or "add location" to dynamically update the same event card.
*   **📅 直达本机日历 / Native Calendar Routing**
    *   **中：** 通过 `wx.addPhoneCalendar` 直接写入本机系统日历，而非小程序自建的封闭日程库。
    *   **EN:** Route directly into your native phone calendar via `wx.addPhoneCalendar`. We do not lock your data in a closed database.
*   **🌐 中英文界面 / Bilingual Interface**
    *   **中：** 支持一键切换 EN / 中文界面；时区默认按 `Asia/Shanghai` 智能理解。
    *   **EN:** Toggle between EN / 中文 seamlessly. Natural language dates are interpreted under `Asia/Shanghai` timezone.
*   **🎨 优雅分享 / Smart Share**
    *   **中：** 支持转发好友及朋友圈，配备定制版 MBTI 分享文案与 5:4 黄金比例封面图。
    *   **EN:** Share with friends or Moments, wrapped in customized MBTI-themed slogans and a optimized 5:4 cover image.

---

## 🎯 适合谁 / Target Audience

*   **🧩 P 人 / The P-Type (Spontaneous):** 想法乱、记录散，只想“说完就走”，把烂摊子扔给后台。
*   **📊 J 人 / The J-Type (Structured):** 强迫症晚期，追求日历里条目清爽、时间靠谱、秩序井然。
*   **🎒 家长 / Busy Parents:** 接送、兴趣班、各种备忘从微信群或脑子里捞出来，随时随地路由，一件不漏。

---

## 🛡️ 隐私与数据 / Privacy & Data

| 我们会做什么 / What We Do | 我们绝不做什么 / What We NEVER Do |
| :--- | :--- |
| 仅在本地保存聊天文字，方便下次打开继续看<br>*Save chat text locally for UX continuity.* | **不**把你的日程同步到任何自建服务器数据库<br>*NEVER sync schedules to any remote database.* |
| 调用微信云开发 AI 做当次文本语义理解（需网络）<br>*Invoke WeChat Cloud AI for instant comprehension.* | **不**把完整的日程库长期存在小程序内部<br>*NEVER hoard or store your structured calendar history.* |
| 将你确认的日程安全写入授权的手机系统日历<br>*Securely route confirmed events to your authorized phone calendar.* | 替代微信聊天里的正式通知或群公告<br>*Act as a replacement for official group announcements.* |

---

## 💻 技术概览 / Tech Stack

*   **Platform:** 微信原生小程序 (WeChat Native Mini-Program) · TypeScript
*   **UI / UX:** Skyline 渲染引擎 (Skyline Render Engine) · 极简聊天流 UI (Chat-based UI)
*   **AI Engine:** 微信云开发 `wx.cloud.extend.AI` (腾讯混元大模型 / Tencent Hunyuan LLM)
*   **Calendar API:** `wx.addPhoneCalendar`
*   **CI / CD / QA:** Vitest 单元测试 (Unit Testing) · Husky pre-commit 钩子

---

## 🗺️ 路线图 / Roadmap

- [x] 转发/粘贴微信聊天内容进路由器 (Forward/Paste chat fragments into router)
- [ ] 智能区分提醒类意图 vs 日历事件 (Distinguish Reminders vs Calendar Events)
- [ ] 微信订阅消息到点提醒 (WeChat Subscription Messages for alerts)
- [ ] 更聪明的结束时间推断 (Smarter automated end-time inference)
- [ ] 语音流式输入规划 (Voice Input pipeline)

> 💡 完整规划见本地开发仓库中的 `roadmap.md`（待项目开源后同步到本仓库）。
> *The full blueprint is maintained in the local `roadmap.md` and will be synced upon open-sourcing.*

---

## ☕ 体验与反馈 / Feedback

体验版入口与更新节奏以微信公众平台配置为准。欢迎在 **Issues** 留言需求或问题（无需附带包含个人隐私的真实日程内容）。

Feedback and bug reports are more than welcome via GitHub **Issues**. Please do not include any sensitive or private calendar details in your public comments.

---

## 📄 版权 / Copyright

Copyright © 2026 碎碎路由器 / Suisui Router. All rights reserved.

未经作者书面许可，不得复制、修改或分发本项目的源代码。本 README 及其中的产品描述可依 GitHub 正常展示与引用。

*All rights reserved. Modification, duplication, or distribution of the source code without prior written permission is strictly prohibited. This README and its product descriptions may be displayed and referenced under standard GitHub terms.*
