# 方块硬度修改（Block Hardness）

把**玻璃、玻璃板以及全部 16 种染色变体**的硬度改成石头级别（1.5），让镐挖玻璃真正"像挖石头一样"，同时也让雪块可以用镐挖。

只要装 Fabric API 就能用，不需要别的模组。

| 项目 | 内容 |
| --- | --- |
| 模组 ID | `block-hardness` |
| 运行环境 | Fabric，客户端 + 服务端 |
| 前置 | Fabric Loader ≥ 0.16.13、Fabric API、Java 21（最低 21，更高的 22/23/24/25 也能跑） |
| 适用版本 | Minecraft 1.21.1 – 1.21.11（构建于 1.21.6） |
| 许可证 | MIT |

## 它到底改了什么

玻璃硬度从 0.3 改成 1.5（石头级）。拿镐挖按镐的速度算，镐越好越快；空手和拿着别的物品仍然约 0.45 秒，照样能挖下来。

具体做了什么：

- **硬度**：`glass`、`glass_pane` 及全部 16 种 `*_stained_glass` / `*_stained_glass_pane` 的硬度由原版 0.3 改为 1.5（等于石头）。
- **镐识别**：以上方块加入 `minecraft:mineable/pickaxe` 标签统计，镐会被正常识别为这类方块的工具，Tweakeroo 之类"自动换正确工具"的模组会直接换镐。
- **速度保底**：空手和非镐物品挖玻璃固定 9 tick，避免"玻璃变硬后连手挖都变慢"。
- **雪块**：镐对雪块也有挖掘速度加成（原版只有铲子有），空手或非铲物品挖雪块固定 6 tick。掉落仍然是原版规则（雪块掉雪球）。
- 客户端与服务端判定一致，单人、联机表现相同。

## 安装

1. 安装 Fabric Loader 与 Fabric API。
2. 把 `block-hardness-1.0.0.jar` 放进 `mods` 文件夹。
3. 启动游戏即可，没有需要配置的选项。

## 注意

- 玻璃仍然需要**精准采集**才会掉落方块本身，本模组不改变掉落规则。
- 不包含**遮光玻璃**（`tinted_glass`）。
- 联机时建议客户端与服务端安装**同一版本**，否则两端看到的挖掘速度可能不一致。

## 从源码构建

需要 JDK 21。

```bash
./gradlew build
```

产物在 `build/libs/block-hardness-1.0.0.jar`。

## 反馈

发现 bug 或有建议请开 issue：<https://github.com/hutaolgljs37-beep/block-hardness/issues>

## 许可证

[MIT](LICENSE)
