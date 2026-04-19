# librime 集成指南

> 接入方式选型 + macOS 平台的常见坑。决策见 [`../CLAUDE.md`](../CLAUDE.md)。

---

## 接入方式对比

| 方式 | 做法 | 优点 | 缺点 | 是否采用 |
|---|---|---|---|---|
| **A. Homebrew 二进制** | `brew install librime`，链 `/opt/homebrew/lib/librime.dylib` | 30 秒能跑 | 路径写死在 brew，**不能跟 .app 分发**；版本不可控；Intel 机器无保障 | ❌ |
| **B. 源码自构建** | clone `rime/librime`，跑它官方 `install-boost.sh` + `build.sh` 产出 `librime.x.dylib` | 版本钉死；可做 universal；可放进 `Contents/Frameworks/` 跟随 .app | 首次要管 boost / opencc / yaml-cpp / leveldb / marisa / capnproto 一堆依赖 | ✅ **MVP 起步** |
| **C. git submodule + 自己 CMake** | 把 librime 当 submodule，自己写 CMake 接管 | 源码版本绝对可控 | 等于半接管它的构建系统，工作量大；方式 B 已能做到不改源码 | ❌ |
| **D. XCFramework + SPM** | 把方式 B 的产物打成 XCFramework，做成 binaryTarget 的 Swift Package | Xcode 引用最干净；Swift 6 友好；维护成本最低 | 需要方式 B 已跑通；做 XCFramework 有一次性脚本成本 | ✅ **跑通后立刻切到这个** |

**采用路线**：方式 B 起步打通链路 → 立刻包成方式 D 维护。

---

## 路线 B → D 的具体步骤（待 P1 阶段执行）

### B 阶段（产出 dylib）

```bash
# scripts/bootstrap.sh 大致内容（待写）
brew install boost cmake

# vendor/librime/build.sh 大致内容（待写）
git clone --depth 1 --branch <pinned-tag> https://github.com/rime/librime vendor/librime/src
cd vendor/librime/src
bash install-boost.sh
bash build.sh
# 产物在 dist/lib/librime.x.dylib，dist/include/rime_api.h
cp -R dist/lib  ../output/lib
cp -R dist/include ../output/include
```

`packages/RimeKit/Sources/CRime/module.modulemap`：

```
module CRime {
    header "rime_api.h"
    link "rime"
    export *
}
```

`packages/RimeKit/Package.swift`：

```swift
// 大致结构（待 P1 写）
.systemLibrary(name: "CRime", path: "Sources/CRime", pkgConfig: nil)
```

### D 阶段（XCFramework + SPM）

```bash
# vendor/librime/make-xcframework.sh 大致内容
xcodebuild -create-xcframework \
  -library output/lib/librime.dylib \
  -headers output/include \
  -output output/Rime.xcframework
```

`packages/RimeKit/Package.swift` 改为 binaryTarget：

```swift
.binaryTarget(name: "CRime", path: "../../vendor/librime/output/Rime.xcframework")
```

---

## macOS 接 librime 的 14 个坑（按踩坑频率）

> 这些是项目落地前必须知道的。每一条都别忽略。

### 1. IMKit 必须 .app bundle
命令行可执行不行。Bundle ID 要稳定，否则系统当成新输入法每次重复注册。

### 2. `InputMethodConnectionName` 必须和代码 `IMKServer(name:)` 完全一致
不一致就**安静失败** —— 输入法不上线、控制台无报错。这是新手最常卡的点。Info.plist 里和 Swift 字符串要对齐到一个常量。

### 3. 不能开 App Sandbox
App Sandbox 与读 `~/Library/Rime` 冲突。
签名时 Hardened Runtime 必须给 `com.apple.security.cs.disable-library-validation` entitlement，否则加载 `librime.dylib` 被系统拒绝。

### 4. dylib 必须 `@rpath` 化
放进 `QimeIME.app/Contents/Frameworks/`，Xcode 配 `LD_RUNPATH_SEARCH_PATHS = @executable_path/../Frameworks`。
直接链 `/opt/homebrew/lib/librime.dylib` 在你机器上能跑，换机器必崩。

修 install_name 的命令大致：

```bash
install_name_tool -id "@rpath/librime.1.dylib" librime.1.dylib
```

### 5. `shared_data_dir` vs `user_data_dir`
- `shared_data_dir` → `.app/Contents/SharedSupport/`（系统级方案模板，MVP 可先空着）
- `user_data_dir` → `~/Library/Rime`（用户配置 + userdb）

MVP 第一版**必须沿用 Squirrel 约定**，否则你现有方案找不到。

### 6. 首次部署慢
`RimeStartMaintenance(true)` 要编译方案，十几秒很正常。
**必须丢后台线程**，IMKit 回调阻塞超过 5 秒系统会标记输入法无响应。

### 7. 按键码映射
IMKit 给 `NSEvent`（macOS keyCode + modifierFlags），librime 要 X11 keysym + modifier bitmask。
**这是 Squirrel 里最值得抄思路的一块** —— 看 `SquirrelInputController` 的 key handling，照它的映射表来，但你**自己重写一份**，不复制源码。

### 8. 候选窗必须用 `NSPanel` + `.nonactivatingPanel` style
否则会偷焦点，目标 app 失去键盘。

```swift
let panel = NSPanel(
    contentRect: ...,
    styleMask: [.nonactivatingPanel, .fullSizeContentView, .borderless],
    backing: .buffered,
    defer: false
)
panel.level = .popUpMenu
panel.becomesKeyOnlyIfNeeded = true
```

### 9. 多显示器 / Retina
候选窗位置最容易跨屏算错。用 client 给的 rect 对应的 `NSScreen` 取 frame，**别假定主屏**。

### 10. UTF-8 `const char*` 边界
librime 用 UTF-8 `const char*`。Swift 桥要用 `withCString { ... }` 持有生命周期；
直接 `String → cString → 跨函数` 几乎必出乱码或 use-after-free。

### 11. macOS 26 第一次激活的红色提示
"输入法可读取所有按键"提示 —— 这是系统行为，不是 bug。
在 README 里写清楚，别自己也以为出错了。

### 12. librime 日志
默认在 user_data_dir 下；调试期一定要把 INFO 打开。
通过 `RimeSetNotificationHandler` 接 callback；环境变量 `GLOG_v` 之类按版本调。
否则全是黑盒。

### 13. `RimeFinalize` 必须在 app 退出前显式调
不调会把 userdb（LevelDB）锁文件留下，下次启动报损坏。
在 `applicationWillTerminate` 里调。

### 14. 不要在 InputController 主回调里做磁盘 IO
部署、用户词写入全部丢后台队列。
IMKit 的回调是主线程，阻塞会让目标 app 输入卡顿。

---

## 调试技巧

### 看输入法是否被系统识别
```bash
# 列出系统注册的所有输入源
defaults read com.apple.HIToolbox AppleEnabledInputSources | head -50
```

### 让 macOS 重新扫描 Input Methods
```bash
# 装完 .app 后触发重扫
killall -KILL Dock        # 不影响窗口，只是让系统重读 plist
```

### 看 librime 日志
```bash
# librime 默认日志位置
ls -la ~/Library/Rime/log/
tail -f ~/Library/Rime/log/rime.*.INFO
```

### 实时看输入法崩溃
```bash
log stream --predicate 'process == "QimeIME"' --info
```

---

## 参考资料

- [librime 官方 README](https://github.com/rime/librime)
- [Squirrel 源码](https://github.com/rime/squirrel) — **仅作思路参考**，不复制代码
- [Apple IMKit 文档](https://developer.apple.com/documentation/inputmethodkit)
- [librime API header](https://github.com/rime/librime/blob/master/src/rime_api.h)
