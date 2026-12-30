# Skyreach Archipelago · 天穹群岛

从一座小岛出发，沿着崖壁寻找发光浆果，搭桥前往云层另一侧的村庄。Skyreach 用高低错落的浮岛替代主世界大陆，在岛上保留原版群系、结构与生存资源。

**Land51 · 弧顶洞穴**　[下载安装包](https://github.com/ruokongx/Skyreach-Archipelago/releases/download/land51/Skyreach-Land51.zip) · [中文构建清单](构建清单.md) · [配包源码](config/irisworldgen/packs/skyland51) · [洞穴剖面](洞穴剖面.png)

本项目是非官方 Minecraft 社区作品，未经 Mojang 或 Microsoft 批准，也与其无隶属关系。

## 安装

使用 Minecraft Java 版 26.4、Fabric、Java 25、Iris World Gen 4.3.9。退出游戏或停服，备份实例，下载并解压 `Skyreach-Land51.zip`，将其中的 `config` 合并到实例根目录，确认存在 `config/irisworldgen/packs/skyland51/dimensions/skyland51.json`。新建世界选 Skyreach Land 51，开启结构生成。服务端使用新的世界目录，保留旧世界及对应配包。服务端预设为 `irisworldgen\:packs/736b796c616e643531/dimensions/736b796c616e643531/preset`。此仓库仅含配包，请自行安装对应的 Iris World Gen。

## 本版变化与检查

上版浮岛子配置改了方块，存档群系仍由上层配置决定。新版为五种侧开洞穴单独指定原版群系，分开控制岩檐、洞腹与坡脚。普通下行洞和废弃矿井保留。调整区域候选会改变同种子岛位。旧存档不会自动更新。

独立测试种子 20261223，定向抽查 4233 个完整区块。检查了五种群系以及下列 11 个传送点的存档标签。繁茂洞有带果藤蔓、孢子花、黏土水池和苔藓。硫磺洞有朱砂、硫黄尖锥、烈性硫黄和水池。溶洞有向上和向下的滴水石锥。冰洞有冰晶，深暗之域有幽匿感测体。还未验证美西螈自然刷新、全部洞内生态和硫磺洞与地表泉眼的连通性。深暗之域无同样清晰的拱形样本。边界仍可能混入其他材料或出现直切面。

![存档方块切片，颜色按材料简化](洞穴剖面.png)

## 手测导航

测试种子为 `20261223`，使用传送指令需要相应权限。下表坐标仅适用于同种子、同版本的新世界，建议旁观模式查看。

| 观景点 | 指令 |
|---|---|
| 繁茂洞穴·拱顶 | `/tp @s 5375.5 64 -104.5 90 4` |
| 发光浆果 | `/tp @s 5337.5 69 -100.5 180 -22` |
| 黏土水池 | `/tp @s 5340.5 62 -98.5 90 29` |
| 硫磺洞穴·拱顶 | `/tp @s 4194.5 56 11.5 -90 4` |
| 硫磺池 | `/tp @s -2763.5 58 -1059.5 0 29` |
| 硫黄尖锥 | `/tp @s -2705.5 218 -1090.5 0 29` |
| 溶洞·拱顶 | `/tp @s 2192.5 66 580.5 0 4` |
| 石笋与钟乳石 | `/tp @s 1511.5 49 -22.5 180 29` |
| 冰洞·拱顶 | `/tp @s 4329.5 52 53.5 90 4` |
| 冰晶 | `/tp @s -2706.5 60 -1013.5 0 29` |
| 幽匿感测体 | `/tp @s 1403.5 39 -273.5 90 29` |


## 许可和致谢

- 维护者 [ruokongx](https://github.com/ruokongx)。本项目原创配包配置、对象和文档采用 [MIT 许可](LICENSE)。再分发时请保留版权与许可声明。
- 世界生成依赖 [Iris](https://github.com/VolmitSoftware/Iris)。引擎独立分发，遵循其自身许可。仓库不包含引擎、游戏文件、存档或修补工具。
- 浮岛外形灵感来自 [AetherDimension](https://github.com/Mapacheee/AetherDimension)。本项目自行制作地形配置、树木和水体对象。
- Minecraft 及相关商标和游戏内容归各自权利人所有，请参阅 [Minecraft 使用准则](https://www.minecraft.net/en-us/usage-guidelines)。
