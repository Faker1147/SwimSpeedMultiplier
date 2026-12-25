# 更新日志

## v1.0.0（2026-12-25）

- 首个公开版本：发布原始源码包中的 `SwimSpeedMultiplier` Ravenscript 源码与接入文档。
- 源码 `SwimSpeedMultiplier/SwimSpeedMultiplier.txt` 与原始附件保持逐字节一致。
- 不包含已导出的 `.rfc`；尚未在 Unity / Ravenfield / MoonSharp 中实机验证。
- 已知问题（静态分析，待实机验证）：
  - 玩家游泳速度很可能不受 `actor.speedMultiplier` 影响；
  - `Start()` 中的 `coroutine.yield` 可能导致配置读取未执行、脚本整体不生效。

  详见 [README 的「已知问题」](README.md#已知问题静态分析未实机验证)。
