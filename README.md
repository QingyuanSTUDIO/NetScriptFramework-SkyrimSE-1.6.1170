# .NET Script Framework for Skyrim SE 1.6.1170.0

面向 Skyrim Special Edition `1.6.1170.0` 的非官方兼容项目。使用 MO2 和 SKSE 的本机测试已通过框架初始化，独立游戏副本中的探针已验证 `OnFrame` 和 `OnMainMenu` 回调。旧版插件兼容性取决于各插件使用的原生函数、结构和事件。

[1.6.1170 偏移地址表](NSF-1.6.1170-addresses.tsv) 共记录 304 项。`candidate_rva` 是候选地址，`library_rva` 标出本地测试版实际导出的 178 项。`STATIC_MATCH` 的调用仍需运行验证。

首个 MO2 安装包已完成本地构建，公开分发待授权。

## Original project

This is an unofficial compatibility project. The original .NET Script Framework was created by meh321. The address table documents a tested Skyrim SE `1.6.1170.0` layout and separates candidate offsets from entries in the locally tested version library.

[Nexus Mods](https://www.nexusmods.com/skyrimspecialedition/mods/21294) · [Original framework source](https://github.com/meh321/NetScriptFramework) · [Original Skyrim SE bindings](https://github.com/meh321/NetScriptFramework.SkyrimSE)
