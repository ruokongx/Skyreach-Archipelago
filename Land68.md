# 天穹群岛 Land68 · haven

[下载 Land68 配包](https://github.com/ruokongx/Skyreach-Archipelago/releases/download/land68/Skyreach-Land68.zip) · [SHA-256](https://github.com/ruokongx/Skyreach-Archipelago/releases/download/land68/SHA256.txt) · [Iris](https://github.com/VolmitSoftware/Iris)

Iris 5 预发行版，从 Land64 dell 直接派生，保留细雪、村庄小湖、地形和结构配置。未合入 Land65–67 的岛形实验。GitHub 上的 Land60 与本版使用不同的配包标识。

## 修复内容

过去一部分普通浮岛下的陆地和水域会被划进硫磺洞穴或繁茂洞穴，导致硫磺怪和美西螈出现在不合适的地方。现在这两类洞穴从三个区域的默认地下列表移出，只保留明确配置的特色洞穴和岩廊。生物的原有生成规则仍在，未添加清怪指令。洞口、相邻洞穴和多层岛交界仍可能见到越界个体。

## 使用

实测环境为 Minecraft Java 版 26.4、Java 25、Fabric 与项目本地适配的 Iris World Gen 5.0.0。ZIP 只含配包。未验证其他 Iris 构建。

1. 退出游戏或关服，备份原实例。将 ZIP 解压到安装了对应 Iris 的游戏实例或服务端根目录，确认存在 `config/irisworldgen/packs/skyland68/dimensions/skyland68.json`。
2. 单人新建世界选择 `Skyreach Land 68`，开启结构。服务端改用未使用过的世界名，在 `server.properties` 中设置下方预设后启动。

```properties
level-type=irisworldgen\:packs/736b796c616e643638/dimensions/736b796c616e643638/preset
```

**请用新世界测试。** 新包与旧版可以放在不同目录，不会自动迁移 Land60 或 Land64 的存档、重写旧区块群系或清掉已生成的生物。请保留原配包，不要直接覆盖旧世界或套用 Iris 4 的冷启动补丁。

## 快速复查

使用种子 `20261223` 和旁观模式。以下坐标经过服务端方块或群系查询，视角仅供参考。生物会移动和消失。

| 地点 | 传送命令 |
|---|---|
| 繁茂洞穴黏土池 | `/tp @s -2563 71 -171 0 20` |
| 硫磺洞穴 | `/tp @s -1202 68 -147 0 20` |
| 细雪斑块 | `/tp @s 2175 181 -1095 180 47` |

种子相同的隔离服对照中，旧版普通岛下的石室和石底池都出现过异常生物。Land68 六次采样均未发现这两种生物，真正洞穴内仍能见到。尚未做多种子或长期联机验证。

## 已知限制

- 部分村庄可能相互重叠，个别村民可能卡进房屋或积雪中。
- 极低处的矿石稀少，样本中 Y≤7 未见矿石。部分农田下方可能漏水。
- 硫磺岩层与群系边界仍有偏差，附近可能出现硫磺怪。沼泽的部分洞穴参数可能未生效。
