# Skyreach Archipelago · 天穹群岛

**天穹群岛是为 Minecraft Java 版制作的 [Iris World Gen](https://github.com/VolmitSoftware/Iris) 世界生成配包。** 它把主世界大陆拆成悬在虚空中的群岛。每个种子都会生成不同的世界，你可以在一座小岛上安家，沿着岩壁找矿，再搭桥去其他岛寻找村庄和新的生存资源。

[下载配包与查看更新](https://github.com/ruokongx/Skyreach-Archipelago/releases/latest) · [中文构建清单](构建清单.md) · [Iris 生成器仓库](https://github.com/VolmitSoftware/Iris) · [配包源码](config/irisworldgen/packs)

## 在群岛上探索

- **岛与岛之间**　中小岛占多数，山地、湖泊和大型建筑有更宽的落脚处。森林、花海和雪峰散布在不同高度。脚下没有基岩，挖穿岛底就会掉进虚空。
- **从山顶到岩壁**　山坡上的洞口可能一路向下，也可能通向岛侧的悬崖。在弧形岩檐下找发光浆果、硫磺池、钟乳石或冰晶。薄岛矿层有限，裸露的岛壁也值得留意。
- **岛上的海洋**　海洋缩成带沙滩或石岸的湖盆。暖水湖能找到珊瑚，冷水湖有海带，部分深水湖为海底神殿留出空间。河流沿岛面穿过草坡和沙砾岸。
- **村庄与冒险**　村庄沿岛面高低拼接，保留原版道路、房屋和村民。废弃矿井、试炼密室、远古城市和要塞也有各自的生成规则。部分道路和地基可能伸出岛缘。

想查某种资源去哪里找，或了解岛底为什么会收尖，可以看[构建清单](构建清单.md)。它列出了群系、结构、矿物、植被和生物，并区分了生成规则与实际抽样结果。

## 安装前准备

[Iris World Gen（VolmitSoftware/Iris）](https://github.com/VolmitSoftware/Iris) 是负责生成世界的引擎。天穹群岛提供引擎读取的地形、群系、结构和资源配置。**引擎 JAR 放进 `mods`，配包解压到 `config`。** 请使用世界生成器 Iris World Gen，别装成同名的 Iris Shaders 光影模组。

| 组件 | 已测试环境 |
|---|---|
| 游戏与运行环境 | Minecraft Java 版 26.4、Java 25、Fabric |
| 世界生成器 | Iris World Gen 4.3.9，Fabric 26.4 构建 |
| 天穹群岛 | [从发行页下载 Skyreach 开头的 ZIP 附件](https://github.com/ruokongx/Skyreach-Archipelago/releases/latest) |

**请先取得兼容的引擎。** 配包不含 Iris JAR。测试服使用从 [Iris 4.3.9 对应源码](https://github.com/VolmitSoftware/Iris/tree/4.3.9-26.1.2-26.4) 构建的 Fabric 版，构建时关闭了可选的 MythicMobs 和 MythicCrucible 集成。[上游该版本发行页](https://github.com/VolmitSoftware/Iris/releases/tag/4.3.9-26.1.2-26.4) 在核对时没有预编译 JAR。若尚未安装，需要自行构建或取得可信的兼容构建。其他版本的兼容性待验证。

## 单人游戏

1. 退出游戏并备份存档。打开对应 Fabric 实例的游戏目录，找到 `mods` 和 `config` 所在的这一层。
2. 将兼容的 Iris World Gen JAR 放入 `mods`。解压天穹群岛 ZIP，把其中的 `config` 文件夹合并到游戏目录。保留其他模组配置，避免多套一层 `config`。
3. 启动 Fabric，选择「创建新的世界」，在世界类型中选择对应的 Skyreach 预设，开启结构生成后创建世界。
4. 首次使用建议先建测试世界，保存并完全退出游戏，再启动确认能重新读档。若找不到预设，先核对引擎是否已加载和下方的目录示例。

## Fabric 服务端

停服并备份世界，在服务端根目录按上面的方法放置引擎和配包。编辑 `server.properties`，让 `level-name` 指向一个尚未使用的世界目录。启动后检查控制台是否成功加载配包。

<details>
<summary>Land51 的文件路径、世界类型和服务端参数</summary>

单人世界类型选 **Skyreach Land 51**。安装后的目录示例为

```text
游戏或服务端根目录/
├── mods/iris-4.3.9-fabric-26.4.jar
└── config/irisworldgen/packs/skyland51/dimensions/skyland51.json
```

以下为新世界的配置示例。若目录已存在，请换一个名称。

```properties
level-name=skyreach-land51
generate-structures=true
level-type=irisworldgen\:packs/736b796c616e643531/dimensions/736b796c616e643531/preset
```

</details>

已有区块不会自动变成群岛。升级时请保留旧世界和配套版本，优先新建世界体验。各版本的改动、测试种子和观景坐标见[版本更新](https://github.com/ruokongx/Skyreach-Archipelago/releases)。

本项目是非官方 Minecraft 社区作品，未经 Mojang 或 Microsoft 批准，也与其无隶属关系。

## 许可和致谢

- 维护者 [ruokongx](https://github.com/ruokongx)。本项目原创配包配置、对象和文档采用 [MIT 许可](LICENSE)。再分发时请保留版权与许可声明。
- 世界生成依赖 [Iris](https://github.com/VolmitSoftware/Iris)。引擎独立分发，遵循其自身许可。仓库不包含引擎、游戏文件、存档或修补工具。
- 浮岛外形灵感来自 [AetherDimension](https://github.com/Mapacheee/AetherDimension)。本项目自行制作地形配置、树木和水体对象。
- Minecraft 及相关商标和游戏内容归各自权利人所有，请参阅 [Minecraft 使用准则](https://www.minecraft.net/en-us/usage-guidelines)。
