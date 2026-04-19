# Qime

基于 [librime](https://github.com/rime/librime) 的全新 macOS 中文输入法（个人自用项目，长期迭代）。

目标是替代 [Squirrel](https://github.com/rime/squirrel)，做出接近百度/搜狗的 UX，并加入一些自定义功能。

---

## 关键决策（已锁定，不再讨论）

1. **内核**：直接使用 librime，作为依赖引入，不 fork、不改源码。
2. **不**基于 rime/squirrel 二次开发；Squirrel 仅作"参考实现"。
3. **不**基于 neolee/sct；它只是配置编辑器，不解决 IME 本体的 UX 问题。
4. **前端**：Swift + SwiftUI + IMKit，从零搭建。
5. **配置**：以新项目自己的数据模型为主，对外仍兼容 `~/Library/Rime` 下的 yaml/dict/userdb，保证现有 Rime 方案与词库可以直接复用。
6. **用户日常使用不应该需要手写 YAML**，所有常用配置必须 UI 化。

详细背景与所有决策记录见 [`CLAUDE.md`](./CLAUDE.md)。

---

## 阶段路线

| 阶段 | 目标 | 状态 |
|---|---|---|
| **MVP** | 能跑通整条链路：IMKit → librime → 候选 → 上屏 | 🚧 进行中 |
| **UX 重做** | 光标旁中英标识 / 菜单栏状态 / 候选窗主题 / 快捷键体系 | ⏳ 未开始 |
| **配置 UI 化** | 设置 App，自家数据模型驱动 UI，写回 `~/Library/Rime` | ⏳ 未开始 |
| **词语管理与新功能** | 删词、自动学习开关、用户词查看、黑名单 | ⏳ 未开始 |

---

## 当前阶段（MVP）

任务清单见 [`tasks/todo.md`](./tasks/todo.md)。

MVP 验收点：在 Notes / Safari / Terminal 三个 app 中，用现有 `~/Library/Rime` 配置（任意一个双拼方案），能正常打字上屏中文。

---

## 技术栈

- macOS 26+ / Apple Silicon（先行；Intel 后续打 universal）
- Swift 6 + SwiftUI + IMKit
- librime（C API，源码自构建 → XCFramework + SPM）
- Xcode（必须完整 Xcode.app，CommandLineTools 不够）

---

## 仓库结构

详细见 [`docs/architecture.md`](./docs/architecture.md)。

```
qime/
├── apps/QimeIME/              # IMKit 输入法主 .app
├── apps/QimeSettings/         # 设置 App（第三阶段）
├── packages/RimeKit/          # librime C API → Swift 封装
├── packages/QimeCore/         # 配置数据模型 + Rime yaml 读写
├── vendor/librime/            # librime 源码构建产物
├── scripts/                   # bootstrap / install / deploy
├── docs/                      # 架构与集成文档
└── tasks/                     # 工作流：todo + lessons
```

---

## librime 集成

接入方式对比、坑表、长期路线见 [`docs/librime-integration.md`](./docs/librime-integration.md)。

**当前选型**：MVP 用源码自构建产出 dylib（方式 B）→ 跑通后立刻包成 XCFramework + SPM（方式 D）作为长期方案。

---

## 开发环境要求

| 项 | 要求 |
|---|---|
| macOS | 26.x（开发机） |
| Xcode | 完整 Xcode.app（**不是** CommandLineTools） |
| Homebrew | 已装 |
| `~/Library/Rime` | 已有可用配置（用于 MVP 冒烟测试） |

启动脚本（`scripts/bootstrap.sh`）会在第一阶段写出来，自动检查并安装缺的依赖。

---

## License

待定。
