# CLAUDE.md — AI 协作者工作手册

> 这份文档是给 AI 编码助手（Claude / Cursor / 其他 AI agent）看的，目的是新会话开始时不用重新贴需求。
> 如果你是人，看 [`README.md`](./README.md) 即可。

---

## 沟通约定

- **始终使用简体中文**。
- 编码前先说思路，完成后说明改动和验证结果。
- 涉及多文件改动、跨模块重构、架构变化时，**先和用户确认方案**，不要直接动手。
- 信息不足或需求模糊时，**先提问**，不要擅自假设。
- 不要自动 `git commit`。
- 不要过度设计，不要为可能不需要的扩展提前抽象。
- 优先用 librime 现成能力，不要去改 librime 源码。

---

## 项目是什么

基于 librime 的全新 macOS 中文输入法（代号 Qime），替代 Squirrel。个人自用、长期迭代。

---

## 已锁定的决策（不要重新讨论）

1. **内核** = librime，作为依赖引入，**不 fork、不改源码**。
2. **不**基于 rime/squirrel 二次开发；Squirrel 仅作参考实现。
3. **不**基于 neolee/sct。
4. **前端** = Swift + SwiftUI + IMKit，从零搭建。
5. **配置层**：自家数据模型为主，对外兼容 `~/Library/Rime`（直接复用现有方案与词库）。
6. **配置 UI 化**：常用配置必须有 UI，用户不应该需要手写 YAML。
7. **librime 接入路线**：MVP 用源码自构建产出 dylib → 跑通后立刻包成 XCFramework + SPM（长期方案）。
   - 详细对比见 [`docs/librime-integration.md`](./docs/librime-integration.md)。
8. **目录结构**：`apps/` + `packages/` + `vendor/` 三层划分。
   - 详见 [`docs/architecture.md`](./docs/architecture.md)。
9. **不**用 Tuist / XcodeGen，直接 `.xcodeproj`。
10. **不**把 `~/Library/Rime` 的内容拷进仓库（用户态数据）。

---

## 阶段路线（按顺序，不要跳）

| 阶段 | 重点 | 不要做 |
|---|---|---|
| **MVP** | 打通 IMKit → librime → 候选 → 上屏 | 不追求好看；不做主题/动画/菜单栏；快捷键最简 |
| **UX 重做** | 光标旁中英标识 / 菜单栏 / 候选窗主题 / 快捷键体系 | 不动配置 UI |
| **配置 UI 化** | 设置 App / 自家数据模型 / 写回 yaml / 一键 deploy | 不做词语管理 |
| **词语管理与新功能** | 删词 / 学习开关 / 用户词查看 / 黑名单 | 词频可视化最后做 |

**当前阶段**：MVP。任务清单见 [`tasks/todo.md`](./tasks/todo.md)。

---

## 用户对当前 Squirrel 不满意的点（新项目要做得更好）

> 这些**不是 MVP 范围**，是 UX 阶段及之后的目标。MVP 阶段不要被这些带跑。

- 几乎只能靠手改 YAML
- 中/英文切换没有像 macOS/百度那样的光标旁小提示
- 菜单栏状态展示弱
- 快捷键交互不顺手（特别是 ascii_mode 切换体验）
- 候选窗交互单一
- 没有词语管理 UI（删词、自动学习开关、用户词查看等）

---

## 工作流（来自用户的 always-applied 规则）

### 1. Plan First
- 任何非平凡任务（3+ 步或有架构决策）先进入 plan 模式。
- 出现意外，立刻**停下来重新规划**，不要硬推。
- 把详细 plan 写到 `tasks/todo.md` 并和用户确认后再开工。

### 2. Subagent Strategy
- 大胆使用子 agent 做研究、探索、并行分析，保持主上下文窗口干净。
- 一个子 agent 做一件事。

### 3. Self-Improvement Loop
- 每次被用户纠正后，**必须**把模式写入 [`tasks/lessons.md`](./tasks/lessons.md)。
- 写自我约束规则，避免重复犯错。
- 会话开始时先看 `tasks/lessons.md`。

### 4. Verification Before Done
- 不证明能跑就不能标完成。
- 跑测试 / 看日志 / 演示正确性。
- 自问："Staff engineer 会通过这个 PR 吗？"

### 5. Demand Elegance（克制）
- 非平凡改动：暂停问"有更优雅的写法吗？"
- 修复感觉 hacky 时，重做成优雅方案。
- 简单显然的修复**不要**过度工程化。

### 6. Autonomous Bug Fixing
- 拿到 bug 报告：直接定位 + 修复，不要问怎么改。
- 指着日志/错误/失败测试说话。

---

## 文档地图

| 文档 | 用途 |
|---|---|
| [`README.md`](./README.md) | 项目门面（给人看） |
| [`CLAUDE.md`](./CLAUDE.md) | 这份 — AI 协作手册 |
| [`docs/architecture.md`](./docs/architecture.md) | 目录结构与模块职责 |
| [`docs/librime-integration.md`](./docs/librime-integration.md) | librime 接入方式选型 + 坑表 |
| [`tasks/todo.md`](./tasks/todo.md) | 当前阶段任务清单 |
| [`tasks/lessons.md`](./tasks/lessons.md) | 被纠正后的经验积累 |

---

## 用户的现有资产（重要上下文）

- `~/Library/Rime`：完整可用的 Rime 配置目录
  - `default.yaml`、多个 `*.schema.yaml`（双拼 flypy/mspy/sogou/abc/ziguang/...）
  - `dicts/*.dict.yaml`、`opencc/`、`lua/`、`melt_eng.userdb/`
  - **MVP 必须保证它能继续被加载并正常输入**
- 开发机：macOS 26.1 / Apple Silicon / Swift 6.2.3 / Homebrew + cmake 已装
- 还**没装**：Xcode.app（CLT 不够）、librime、boost

---

## 常见命令（占位，等脚本写出来后填）

```bash
# 拉依赖 + 构建 librime（待写）
./scripts/bootstrap.sh

# 编译并安装输入法到 ~/Library/Input Methods（待写）
./scripts/install-ime.sh

# 部署 Rime 配置（待写）
./scripts/deploy.sh
```

---

## 红线（绝对不要做）

- ❌ 修改 librime 源码
- ❌ 把 `~/Library/Rime` 内容提交到仓库
- ❌ 自动 `git commit`
- ❌ 把 `librime.dylib` 直接链到 `/opt/homebrew/lib/...`（必须 `@rpath` 化进 `.app/Contents/Frameworks/`）
- ❌ 在 `IMKInputController` 主回调里做磁盘 IO 或长耗时操作
- ❌ 跳阶段（MVP 没跑通别去做候选窗主题）
- ❌ 引入 Tuist / XcodeGen / Bazel 等额外构建系统
- ❌ 为"未来可能用到"提前抽象（YAGNI）
