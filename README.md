# SwimSpeedMultiplier — Ravenfield 游泳速度倍率 Mutator

版本：1.0.0 ｜ 仓库：<https://github.com/Faker1147/SwimSpeedMultiplier> ｜ 许可：MIT

`SwimSpeedMultiplier` 是一个 Ravenfield（战地模拟器）的 **Ravenscript 脚本式 Mutator 源码**：
它通过游戏内的 Mutator 配置页面读取参数，在角色进入游泳状态时临时调整
`Actor.speedMultiplier`，离开水域、死亡或切换角色后恢复原始值，并可选择同时影响 Bot。

> **仅提供源码，不是可直接安装的 `.rfc` 模组。**
> 需要按 [docs/接入与参数设置.md](docs/接入与参数设置.md) 在 Unity 2020.3 + Ravenfield Tools 中
> 注册为 `MutatorCotentMod` 后导出内容模组；把 TXT 直接放进 `Mods` 文件夹不会生效。
>
> **当前源码尚未在 Unity / Ravenfield / MoonSharp 中实机验证**，并存在静态分析发现的
> 已知问题（可能导致脚本不生效），详见下文「已知问题」。本仓库发布的 `SwimSpeedMultiplier.txt`
> 与原始附件保持字节一致。

---

## 已知问题（静态分析，未实机验证）

> 以下结论来自对当前游戏程序集（EA41 的 `Assembly-CSharp.dll` 与
> `Assembly-CSharp-firstpass.dll`）的静态反编译分析，**没有经过实机运行验证**。
> 如果你准备使用或继续维护本项目，请先阅读并在游戏中确认。

### 1. 玩家自身的游泳速度很可能不受影响

- 脚本的核心做法是修改 `actor.speedMultiplier`。
- 反编译 `FirstPersonController.GetInput` 可见：玩家处于水中时，移动速度直接取自私有字段
  `m_SwamSpeed`；该字段在游戏程序集中只被读取，未被写入。
- `FpsActorController.UpdateGameplay` 只把 `actor.speedMultiplier` 写入 `m_WalkSpeed` 与
  `m_RunSpeed`，并不会改写 `m_SwamSpeed`。
- 因此对**玩家**而言，修改 `actor.speedMultiplier` 预计不会改变实际游泳速度。
- 对 **Bot** 而言，`AiActorController.UpdateMovementSpeed` 在水中的分支会把移动速度再乘以
  `actor.speedMultiplier`，所以开启 `affectBots` 后 Bot 的游泳速度可能按倍率变化。

### 2. `Start()` 中的 `coroutine.yield` 可能导致脚本初始化失败

- 脚本的 `SwimSpeedMultiplier:Start()` 第一行执行 `coroutine.yield(WaitForSeconds(0.2))`。
- 从游戏程序集 IL 看：`ScriptedBehaviour.Start` 通过 `CallBuiltInMethod` →
  `LuaClass.Method.Call` → `ScriptEngine.Call` → MoonSharp `Script.Call` 直接调用，
  调用期间 `Processor` 会把 `m_CanYield` 置为 `false`，此处并不是协程上下文。
- 在非协程上下文中 `yield` 会被 MoonSharp 拒绝并抛出运行时异常；异常被 `ScriptEngine.Call`
  捕获并写入日志后，`readConfig(self)` 不会执行，`configReady` 保持为 `false`，
  之后 `Update()` 每次都会提前 `return`，脚本整体不生效。
- 可能的方向：移除 `Start()` 中的等待、直接读取配置，或把等待逻辑放到独立函数中并通过
  `self:StartCoroutine(...)` 启动；玩家游泳速度问题则需要改用其他实现方式
  （例如 BepInEx 插件补丁，或游戏实际读取的字段 / API）。

以上问题均**未在本仓库中修改**（源码与原始附件字节一致）。修复前请以实机测试结果为准。

---

## 仓库内容

| 路径 | 说明 |
| --- | --- |
| `SwimSpeedMultiplier/SwimSpeedMultiplier.txt` | 核心 Ravenscript 源码（原始附件逐字节副本，SHA-256 `F676103BF32A2F76553D434848290C19904E51AE598BC7160F82445D43C4A7E3`） |
| `docs/接入与参数设置.md` | 接入、Unity 注册、导出与游戏内设置的完整步骤（由原附件说明整理） |
| `CHANGELOG.md` | 更新日志 |
| `LICENSE` | MIT 许可证 |

本仓库不包含：

- 已导出的 `.rfc` 内容模组；
- Unity 工程、Prefab、场景或 `RFTools.unitypackage`；
- 原始生成过程中的测试脚本与调试产物。

---

## 功能概览（设计目标）

- 仅在 `Actor.isSwimming == true` 且角色存活时修改 `actor.speedMultiplier`。
- 目标倍率 = 入水前保存的原始 `speedMultiplier` × 游泳倍率；不会每帧重复相乘。
- 离水、死亡、切换玩家角色、禁用或销毁脚本时恢复接管前的倍率。
- 可选同时影响 Bot，并按 Bot 分别保存原始倍率；Bot 离水、死亡或被移除时恢复。
- 支持平滑过渡（`transitionSpeed`）、入水提示（`showMessage`）和热键重读配置（`reloadHotkey`）。
- 不修改游戏文件、不强制位移、不直接设置角色速度向量。

> 以上为脚本的设计逻辑；受上文「已知问题」影响，实际生效情况需实机验证。

---

## 参数说明

所有参数都在游戏内 Mutator 配置页面中生成，配置 ID 必须与 `MutatorCotentMod` 组件上逐字一致。

| 配置 ID | 类型 | 显示名称（示例） | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `swimSpeedMultiplier` | Range / 滑动条 | 游泳速度倍率 | `1` | 有效范围 `0.1`～`10`，允许小数；`1` 为原速，`2` 为两倍，`0.5` 为一半 |
| `transitionSpeed` | Float / 浮点数 | 过渡速度（0 为立即生效） | `6` | 有效范围 `0`～`50`；越大越快接近目标，`0` 立即应用；**不是**过渡秒数。只控制入水过渡，离水恢复是立即执行 |
| `affectBots` | Bool / 复选框 | 同时影响 Bot | `false` | 开启后对 `ActorManager.actors` 中的 Bot 同样应用倍率 |
| `showMessage` | Bool / 复选框 | 显示游泳倍率提示 | `true` | 进入游泳状态时在屏幕显示 `[SwimSpeed] x倍率` 提示 |
| `reloadHotkey` | String / 字符串 | 重读配置热键（留空禁用） | `f8` | Unity 支持的字符串键名，脚本会转为小写；推荐 `f8`，避免 `r` 与换弹键冲突。只重新读取当前配置，不会打开配置窗口 |

- 配置缺失或越界时脚本使用内置安全值回退（倍率 `0.1`～`10`，过渡 `0`～`50`，默认 `1` / `6`）。
- 热键只重新读取当前配置对象，不是修改倍率的快捷键；通常应在开局配置页改好参数再开始对局。
- "2 倍"指 `speedMultiplier` 的目标倍率，实际位移速度仍受游戏状态、碰撞、载具等因素影响。

---

## 快速开始

### 1. 从源码导出内容模组

完整步骤见 [`docs/接入与参数设置.md`](docs/接入与参数设置.md)，摘要如下：

1. 安装官方 Modding 页面要求的 **Unity 2020.3（普通 3D 模板，不要使用 URP/HDRP）** 及
   **Ravenfield Tools**：<https://ravenfieldgame.com/modding.html>。
2. 导入 `RFTools.unitypackage`，配置游戏可执行文件与 Layer Names。
3. 新建空 GameObject（如 `SwimSpeedMultiplier`），添加 `ScriptedBehaviour` 组件：
   - Source：`SwimSpeedMultiplier/SwimSpeedMultiplier.txt`
   - Behaviour：`SwimSpeedMultiplier`（大小写必须一致）
   - 保存为 `SwimSpeedMultiplier.prefab`。
4. 新建或复制一个用于导出的内容对象，添加 `Mutator Content Mod` 组件
   （工具包内部类型通常名为 `MutatorCotentMod`，以 Inspector 实际显示为准）：
   - 新增条目，Name 填 `Swim Speed Multiplier`，Description 可填
     `Adjust swimming speed without changing land movement speed.`，Prefab 指向上一步的 Prefab；
   - 在该条目的 Configuration 中按上表创建 5 个字段（ID 必须逐字一致）。
5. 使用 Ravenfield Tools 的 **Test Map or Content Mod** 在带水域的地图测试，
   再用内容模组导出功能生成 `.rfc`，并安装到游戏支持的 Mods 目录或按工具流程发布。

### 2. 游戏内调整参数

1. 进入对局配置界面 → **MUTATORS / 脚本列表**。
2. 启用 **Swim Speed Multiplier** → 点击该条目的齿轮 → 修改"游泳速度倍率"等参数。
3. 开始对局；修改配置后可按 `reloadHotkey`（默认 `F8`）重读，或重新开始对局。

---

## 实机验证清单

原包说明仅完成了 Lua 语法检查和 27 项纯 Lua 逻辑模拟测试，
**未在 Unity / Ravenfield / MoonSharp 中运行，也未生成或验证 `.rfc`**。建议按以下清单验证：

- [ ] 在 Unity 中注册 `ScriptedBehaviour` 与 `MutatorCotentMod`，配置页能看到 5 个参数。
- [ ] 查看 `LogOutput.log` / 脚本控制台是否出现 `Start()` 中 `yield` 相关异常，以及
      `[SwimSpeedMultiplier] Config loaded: ...` 日志。
- [ ] 带水域地图中，倍率 `1` / `2` / `0.5` 下对比**玩家**游泳速度是否变化（静态分析预计不变）。
- [ ] 开启 `affectBots` 后对比 **Bot** 游泳速度是否随倍率变化。
- [ ] 离水后陆地移动速度恢复正常；禁用或销毁脚本后无残留倍率。
- [ ] 导出 `.rfc` 并在正常启动游戏（非编辑器测试模式）下加载成功。

---

## 工作原理（源码结构）

- `SwimSpeedMultiplier.txt` 通过 `behaviour("SwimSpeedMultiplier")` 声明行为。
- `Start()`：等待 0.2 秒后读取 Mutator 配置，并记录当前玩家的 `speedMultiplier`。
- `Update()`：处理热键重读；在 `dt > 0`（非暂停）时分别更新玩家与 Bot。
- `updatePlayer(dt)`：玩家游泳时保存原始倍率，并写入
  `Mathf.Lerp(当前值, 原始值 × 倍率, Clamp01(transitionSpeed × dt))`；离水或死亡时恢复。
- `updateBots(dt)`：遍历 `ActorManager.actors` 中 `isBot == true` 的角色，按 Bot 保存与恢复原始倍率。
- `OnDisable()` / `OnDestroy()`：恢复玩家与所有已跟踪 Bot 的速度倍率。
- 配置读取优先使用 `mutator.configuration`（`ConfigurationData` 的
  `HasRange` / `GetRange` / `HasFloat` / `GetFloat` / `HasBool` / `GetBool` / `HasString` / `GetString`），
  并在缺失时回退到旧的 `GetConfiguration*` 方法或内置默认值。

---

## 参考资料

- 官方 Actor API（`isSwimming` / `speedMultiplier`）：<https://ravenfieldgame.com/ravenscript/api/Actor.html>
- 官方 ConfigurationData API（Has / Get 配置读取）：<https://ravenfieldgame.com/ravenscript/api/ConfigurationData.html>
- 官方脚本挂载与测试教程：<https://ravenfieldgame.com/ravenscript/getting-started.html>
- 官方 Modding 工具安装：<https://ravenfieldgame.com/modding.html>

---

## 许可证

[MIT](LICENSE) © 2026 Faker1147
