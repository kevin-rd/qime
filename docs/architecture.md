# Architecture

> 仓库目录结构与模块职责。决策见 [`../CLAUDE.md`](../CLAUDE.md)。

---

## 目录树

```
qime/
├── README.md
├── CLAUDE.md
├── .gitignore
├── Qime.xcworkspace/                       # 总入口（在阶段 P2 创建）
│
├── apps/
│   ├── QimeIME/                            # IMKit 输入法主 .app
│   │   ├── QimeIME.xcodeproj
│   │   └── Sources/
│   │       ├── QimeIMEApp.swift            # NSApplicationMain
│   │       ├── QimeInputController.swift   # IMKInputController 子类
│   │       ├── KeyTranslator.swift         # NSEvent → librime keysym 映射
│   │       ├── CandidateWindow/            # SwiftUI 候选窗
│   │       └── Resources/Info.plist        # InputMethodConnectionName 等
│   └── QimeSettings/                       # 设置 App（第三阶段才填充）
│       └── .gitkeep
│
├── packages/
│   ├── RimeKit/                            # librime C API → Swift 封装
│   │   ├── Package.swift
│   │   ├── Sources/CRime/                  # 头文件 + module.modulemap
│   │   ├── Sources/RimeKit/                # RimeEngine / RimeSession / Candidate
│   │   └── Tests/
│   └── QimeCore/                           # 配置模型 + Rime yaml 读写
│       ├── Package.swift
│       ├── Sources/QimeCore/
│       │   ├── Config/                     # 自家数据模型
│       │   └── RimeBridge/                 # 模型 ⇄ ~/Library/Rime/*.yaml
│       └── Tests/
│
├── vendor/
│   └── librime/
│       ├── build.sh                        # 拉源 + 编 dylib
│       ├── make-xcframework.sh             # 包成 XCFramework
│       └── output/                         # 产物（不进 git）
│
├── scripts/
│   ├── bootstrap.sh                        # 检查 Xcode、装依赖、构建 librime
│   ├── install-ime.sh                      # cp .app → ~/Library/Input Methods
│   └── deploy.sh                           # 调 librime deploy
│
├── docs/
│   ├── architecture.md                     # 本文件
│   └── librime-integration.md
│
└── tasks/
    ├── todo.md
    └── lessons.md
```

---

## 模块职责

### `apps/QimeIME/`
**IMKit 输入法主 .app**，被 macOS 注册为输入源。

- `QimeInputController` 继承 `IMKInputController`，负责：
  - 接收按键 → 转给 `RimeKit.RimeSession`
  - 拿到候选 → 给候选窗
  - 上屏 → 调 IMKit 的 `client().insertText(...)`
- `KeyTranslator` 把 `NSEvent`（macOS keyCode + modifierFlags）翻译成 librime 期望的 X11 keysym + modifier mask。
- `CandidateWindow/` 是一个 `NSPanel`（nonactivating） + SwiftUI 视图。

**约束**：
- 必须是 `.app` bundle，不能是命令行可执行。
- **不能开 App Sandbox**（与读 `~/Library/Rime` 冲突）。
- 主回调线程（IMKit 的 `inputText:` / `didCommandBySelector:`）**不能做磁盘 IO 或重活**，长耗时操作丢后台队列。

---

### `apps/QimeSettings/`
**配置 App（第三阶段才动）**。

- 用 `QimeCore` 暴露的数据模型驱动 SwiftUI。
- 改动后通过 `QimeCore` 写回 `~/Library/Rime/*.yaml`，再调 `scripts/deploy.sh` 让 librime 重新部署。
- 提供"高级模式"直接看底层 YAML（不强求屏蔽）。

**MVP 阶段不要建这个工程**，只放 `.gitkeep` 占位。

---

### `packages/RimeKit/`
**librime C API → Swift 的最小封装**。

- `Sources/CRime/`：systemLibrary（或 binaryTarget XCFramework）暴露 librime 的 `<rime_api.h>`。
- `Sources/RimeKit/`：Swift 层薄封装
  - `RimeEngine`：进程级单例，`start() / finalize() / deploy()`
  - `RimeSession`：每个 IMKit client 一个 session，`processKey() / getContext() / getCommit() / clearComposition()`
  - `Candidate`：候选项数据结构

**约束**：
- 这层**不**做 IMKit 的事，不依赖 AppKit；要能脱离 IME 在命令行 demo 中跑。
- C 字符串都用 `withCString { ... }` 包裹，避免悬垂指针。

---

### `packages/QimeCore/`
**IME 主进程和 Settings App 共享的"非 IMKit"业务层**。

- `Config/`：自家数据模型（开关、快捷键映射、候选窗主题、词语管理偏好等）
- `RimeBridge/`：自家模型 ⇄ `~/Library/Rime/*.yaml` 的双向映射
  - 读：解析 yaml → 自家模型
  - 写：自家模型 → 序列化 yaml（保留注释和未识别字段，**不要**整个文件覆写）

**约束**：
- 不依赖 AppKit / IMKit / SwiftUI（纯逻辑层，可单元测试）。
- yaml 写回必须**无损保留用户原有的注释和未知字段**——这是和 Squirrel 的关键差异点。

---

### `vendor/librime/`
**librime 的构建产物存放区**。

- `build.sh`：clone librime（指定 commit）→ 跑它官方的 `install-boost.sh` + `build.sh` → 把产物拷到 `output/`
- `make-xcframework.sh`：把 dylib + headers 包成 XCFramework
- `output/`：dylib / headers / XCFramework，**不进 git**

**约束**：
- 不修改 librime 源码。
- 只通过 `build.sh` 与它交互。

---

### `scripts/`
顶层运维脚本。

- `bootstrap.sh`：检查 Xcode.app、装 brew 依赖（boost、cmake）、调 `vendor/librime/build.sh`
- `install-ime.sh`：把 build 出来的 `QimeIME.app` 拷到 `~/Library/Input Methods/`，触发系统注册
- `deploy.sh`：让 librime 重新部署用户配置（用于 Settings App 改动后或手动调用）

---

## 模块依赖图

```
                 ┌──────────────────┐
                 │   apps/QimeIME   │   IMKit + 候选窗
                 └────────┬─────────┘
                          │ 用
                          ▼
        ┌───────────────────────────────────┐
        │  packages/QimeCore (业务/配置)    │ ──┐
        └────────┬──────────────────────────┘   │
                 │ 用                            │共用
                 ▼                               ▼
        ┌──────────────────┐         ┌────────────────────┐
        │ packages/RimeKit │         │ apps/QimeSettings  │
        └────────┬─────────┘         └────────────────────┘
                 │ 用
                 ▼
        ┌──────────────────┐
        │  vendor/librime  │   C 库
        └──────────────────┘
```

**箭头方向 = "依赖于"**。下层不知道上层存在。

---

## 单线性原则

- `RimeKit` 不依赖 `QimeCore`。
- `QimeCore` 不依赖 `RimeKit`（配置层不需要直接调 librime 的 session API）。
- `QimeIME` 同时依赖 `RimeKit`（按键/候选）和 `QimeCore`（配置）。
- `QimeSettings` 只依赖 `QimeCore`。

这样未来如果想换内核（不太可能但保留可能性），只要换 `RimeKit` 一层。

---

## 不做的事

- ❌ Plugin / Extension 框架（YAGNI，等真有第二个使用场景再抽）
- ❌ 主题引擎抽象（候选窗主题第二阶段直接写死几套）
- ❌ Localization 框架（先简体中文一种语言够用）
- ❌ Tuist / XcodeGen
- ❌ 在 `RimeKit` 之上再套一层"协议适配"——直接 Swift class 即可
