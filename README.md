# Hintor 🎓

> **Hint + Tutor** —— 基于启发式教学与自适应引导的智能教育 Agent（Socratic AI Educational Agent）

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

---

## 📖 项目简介 (Introduction)

**Hintor** 是一款专为自主学习者打造的**教育伴学智能体（Educational Agent）**。

其名称取自 **Hint（启发 / 提示）** 与 **Tutor（导师 / 助教）** 的结合。与传统直接给出标准答案的答题工具不同，Hintor 贯彻**苏格拉底式教学法（Socratic Method）**与**脚手架理论（Scaffolding Theory）**——不剥夺学习者的思考过程，而是通过渐进式线索、启发式提问与认知诊断，引导学习者一步步推导出解题路径，真正实现“授人以渔”。

---

## 🌟 核心理念 (Core Philosophy)

* **💡 引导而非替代（Guide, Don't Solve）**：杜绝“答案喂到嘴边”的被动吸收，通过多阶提示激发学习者的主动推导能力。
* **🪜 动态认知支架（Cognitive Scaffolding）**：根据学习者的反馈动态调节提示的抽象度与颗粒度，在舒适区边缘提供恰到好处的帮助。
* **📱 离线与跨平台伴学（Offline-First & Cross-Platform）**：面向多终端与离线场景（结合 Flutter），保障流畅交互与学习隐私。

---

## ✨ 核心特性 (Key Features)

### 1. 梯级提示系统 (Progressive Hint Engine)
提供多层级、可递进的提示阶梯，由学习者自主决定获取提示的深浅：
* **Level 1 · 方向启示**：定位知识模块，点拨解题切入点与宏观思路。
* **Level 2 · 考点与公式**：梳理核心定义、关键定理及推导所需前置条件。
* **Level 3 · 步骤与陷阱**：指出当前步骤的隐性约束或易错点，指引破局关键。
* **Level 4 · 总结与迁移**：在掌握后生成变式思考与举一反三练习。

### 2. 苏格拉底式反思交互 (Socratic Inquiry)
* **错因诊断**：当学习者得出错误结论时，不直接判错，而是通过追问引导其发现逻辑矛盾。
* **思维链追溯**：鼓励学习者表达解题思路，针对卡壳点给予精准反馈。

### 3. 多端离线架构 (Offline-Ready)
* 探索结合 Flutter 跨平台架构与端侧小型语言模型（SLM / On-device AI），打造开箱即用、低延迟、无网络也能专注沉浸的离线学习伴侣。

---

## 🗺️ 发展路线 (Roadmap)

- [x] 项目定位与 Agent 教学引导体系设计
- [ ] 启发式提示状态机（Hint State Machine）实现
- [ ] 错因诊断与追问交互 Prompt 模板优化
- [ ] 基于 Flutter 的交互式伴学界面原型开发
- [ ] 本地轻量化推理引擎接入与离线化探索

---

## 📄 开源协议 (License)

本项目采用 [MIT License](LICENSE) 开源协议。
