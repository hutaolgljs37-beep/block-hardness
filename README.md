# Carpet 玻璃（Carpet Glass）

Carpet 的附属模组：把**玻璃、玻璃板以及全部 16 种染色变体**的硬度改成石头级别（1.5），并让镐成为正确挖掘工具。

| 项目 | 内容 |
| --- | --- |
| 模组 ID | `carpet-glass` |
| 运行环境 | Fabric，客户端 + 服务端 |
| 前置 | Fabric Loader ≥ 0.16.13、Fabric API、Carpet ≥ 1.4.176、Java 21 |
| 适用版本 | Minecraft 1.21.1 – 1.21.11（构建于 1.21.6） |
| 许可证 | MIT |

## 功能

- **玻璃硬度**：`glass`、`glass_pane` 以及全部 16 种 `*_stained_glass` / `*_stained_glass_pane` 的硬度从原版 0.3 改成 1.5（与石头相同）。
- **镐是正确工具**：以上方块加入 `minecraft:mineable/pickaxe` 标签，用镐挖掘才有速度加成，配合 Tweakeroo 这类自动换工具的模组会直接换镐。
- **Carpet 规则**（在 `/carpet` 的「硬度修改 / Hardness」分类里，可热改）：

  | 规则 | 默认值 | 说明 |
  | --- | --- | --- |
  | `glassHardness` | `1.5` | 玻璃类方块的目标硬度。改成 `0.3` 即恢复原版手感，改成别的数值就按你给的来 |
  | `snowPickaxe` | `true` | 雪块也能用镐挖掘并获得速度加成；关闭后恢复原版（只有铲子有加成） |

  两条规则都带中文/英文名称与说明。

- 客户端与服务端都走同一套运行时硬度判定，单人/联机表现一致。

## 安装

1. 安装 Fabric Loader 与 Fabric API。
2. 安装前置模组 **Carpet 1.4.176 或更高版本**。
3. 把 `carpet-glass-<版本>.jar` 放进 `mods` 文件夹。

## 注意

- 玻璃仍然需要**精准采集**才会掉落，本模组不改变掉落规则。
- 不包含**遮光玻璃**（`tinted_glass`）。
- 未安装 Carpet 时模组无法启动（硬依赖）。
- 建议客户端与服务端安装**同一版本**，避免两端硬度/挖掘速度不一致。

## 从源码构建

```bash
./gradlew build
```

产物在 `build/libs/carpet-glass-<版本>.jar`。

## 反馈

发现 bug 或有建议请开 issue：<https://github.com/hutaolgljs37-beep/carpet-glass/issues>

## 许可证

[MIT](LICENSE)
