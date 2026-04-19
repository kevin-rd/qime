# MVP 任务清单

> **当前阶段**：MVP — 打通 IMKit → librime → 候选 → 上屏。
> **验收点**：在 Notes / Safari / Terminal 三个 app 中，用现有 `~/Library/Rime` 配置（任意一个双拼方案），能正常打字上屏中文。
>
> 完成一项后立刻打勾。出现意外停下来更新本文件并和用户对齐。

---

## P0 — 阻塞项（用户负责）

- [ ] 安装 **Xcode.app**（不是 CommandLineTools）+ 接受 license
  - 验证：`xcodebuild -version` 能输出 Xcode 版本号
- [x] 选定 librime 接入方式
  - 决定：**方式 B（源码自构建）起步 → 跑通后切方式 D（XCFramework + SPM）**

---

## P1 — librime 起来

> 目标：拿到一份能在命令行 demo 里跑的 `librime.dylib` + Swift 封装。
> 这一步**不依赖 Xcode.app**，可以并行进行。

- [ ] 写 `scripts/bootstrap.sh`
  - 检查 Xcode.app
  - `brew install boost cmake`
  - 调 `vendor/librime/build.sh`
- [ ] 写 `vendor/librime/build.sh`
  - 拉 librime 源码到 `vendor/librime/src/`（指定一个稳定 tag/commit）
  - 跑 `install-boost.sh` + `build.sh`
  - 拷产物到 `vendor/librime/output/{lib,include}/`
- [ ] 跑通 `bootstrap.sh`，确认 `vendor/librime/output/lib/librime.x.dylib` 存在
- [ ] 建 `packages/RimeKit/`
  - `Package.swift`（systemLibrary 引 `vendor/librime/output/`）
  - `Sources/CRime/module.modulemap` 暴露 `<rime_api.h>`
  - `Sources/RimeKit/RimeEngine.swift`：`start() / finalize() / deploy()`
  - `Sources/RimeKit/RimeSession.swift`：`processKey() / getContext() / getCommit() / clear()`
  - `Sources/RimeKit/Candidate.swift`：候选项数据结构
- [ ] 写一个**命令行 demo**（不带 IMKit），位置：`packages/RimeKit/Sources/rime-cli/`
  - 输入按键序列（如 `nihao`）
  - 输出每一步的候选列表和 commit 文本
  - **验收**：能在终端拿到 `nihao → 你好` 的候选

---

## P2 — IMKit 壳子

> 目标：能在系统输入法列表里看到 Qime，并能切到它。

- [ ] Xcode 用 "Generic Input Method" 模板新建 `apps/QimeIME/QimeIME.xcodeproj`
- [ ] 配 `Info.plist`：
  - `InputMethodConnectionName`（定一个常量，与 Swift `IMKServer(name:)` 同步）
  - `tsInputMethodIconFileKey`
  - `ComponentInputModeDict`
  - `LSBackgroundOnly = YES`
  - `LSUIElement = YES`
- [ ] Bundle ID 锁定（建议 `dev.kevin-rd.qime.ime`，定下来不要再改）
- [ ] 工程里引入本地 SPM `packages/RimeKit/`
- [ ] `QimeIMEApp.swift`：`NSApplicationMain` + `IMKServer` 启动
- [ ] `QimeInputController : IMKInputController`：
  - 创建 / 销毁 `RimeKit.RimeSession`（每 client 一个）
  - `inputText:client:` → `KeyTranslator.translate(...)` → `session.processKey(...)`
  - `commitComposition` → `client().insertText(...)`
- [ ] `KeyTranslator.swift`：NSEvent keyCode + modifierFlags → librime keysym + mask
- [ ] **验收**：编译产出 `QimeIME.app`，cp 到 `~/Library/Input Methods/`，重启 Dock 后系统设置里能看到

---

## P3 — 最简候选窗

> 目标：能看到候选、能选词。**不**做主题、动画、鼠标交互。

- [ ] `CandidateWindow/CandidateWindow.swift`：`NSPanel`（nonactivating）
- [ ] `CandidateWindow/CandidateView.swift`：SwiftUI `List` 展示候选
- [ ] 用 IMKit `attributesForCharacterIndex:lineHeightRectangle:` 取光标位置贴上去
- [ ] 数字键 1–9 选词
- [ ] 空格键上首项
- [ ] Esc 清除 composition
- [ ] **验收**：能在任意文本框输入并看到候选窗，数字键能选词上屏

---

## P4 — 安装与冒烟

> 目标：MVP 总验收。

- [ ] 写 `scripts/install-ime.sh`
  - `xcodebuild` 编译
  - `cp -R QimeIME.app ~/Library/Input\ Methods/`
  - `killall -KILL Dock` 触发系统重扫
- [ ] 系统设置 → 键盘 → 输入法源里添加 Qime
- [ ] 切到 Qime，确认能加载 `~/Library/Rime` 现有方案
- [ ] 用 **flypy 双拼**敲一段中文
- [ ] **MVP 验收**：在 Notes / Safari / Terminal 三个 app 都能正常输入中文

---

## 完成判定

✅ 上述 P0–P4 全部打勾，且验收点通过。
✅ 跑过至少一次"完整冷启动"：杀掉 QimeIME → 切回别的输入法 → 切回 Qime → 能继续输入。

完成后：

1. 在 README.md 把"MVP 进行中" 改为 "MVP 完成"
2. 进入第二阶段（UX 重做）—— 但**先和用户讨论**第二阶段的优先级和顺序

---

## 风险与未决

- ⚠️ 没装 Xcode.app — P2 之前必须解决
- ⚠️ librime 的 commit/tag 选哪个版本 — 待 P1 阶段查官方 release 决定
- ⚠️ Bundle ID 用 `dev.kevin-rd.qime.ime` 还是别的 — 用户拍板
- ⚠️ 签名/公证策略 — MVP 先用 ad-hoc，正式发布再说
