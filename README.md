# Skyreach Archipelago · 天穹群岛

**天穹群岛是为 Minecraft Java 版制作的 [Iris World Gen](https://github.com/VolmitSoftware/Iris) 世界生成配包。** 它把主世界大陆拆成悬在虚空中的群岛。每个种子都会生成不同的世界，你可以在一座小岛上安家，沿着岩壁找矿，再搭桥去其他岛寻找村庄和新的生存资源。

[Land68 · Iris 5 预发行版](https://github.com/ruokongx/Skyreach-Archipelago/releases/tag/land68) · [Land60](https://github.com/ruokongx/Skyreach-Archipelago/releases/tag/land60) · [Land51 · Iris 4 稳定版](https://github.com/ruokongx/Skyreach-Archipelago/releases/tag/land51) · [Iris 生成器仓库](https://github.com/VolmitSoftware/Iris) · [配包源码](config/irisworldgen/packs)

## 群岛实景

| 云海上的群岛 | 草原上的村庄 |
|:---:|:---:|
| [![云层之间的森林、雪峰与樱花林](previews/land60/clouds.png)](previews/land60/clouds.png) | [![竹林和群岛环绕的草原村庄](previews/land60/village.png)](previews/land60/village.png) |
| **错落的山林** | **从虚空仰望** |
| [![不同高度的针叶林、草坡与樱花林](previews/land60/islands.png)](previews/land60/islands.png) | [![阳光穿过浮岛之间的空隙，照亮收拢的岛底与瀑布](previews/land60/sunlight.png)](previews/land60/sunlight.png) |

*Land60 游戏实拍，点击图片查看原图。光影效果取决于客户端设置。*

## 基岩消失之后

没人记得基岩是什么时候消失的。

托举主世界的底层封印崩解后，完整的大陆随之撕裂。失去锚点的山林与地脉向上浮散，化作高低错落的浮空岛屿——脚下不再有岩底，挖穿最后一层石头，便是无尽虚空。

崩裂之时，无边海洋大多倾泻进虚空，唯有落进盆地的海水缩成岛上湖泊，仍藏着往昔的生机与深邃的海底神殿。被撕开的岩层让洞窟直通悬崖，洞穴与矿脉就那样裸露在弧形岩檐与岛壁之间。

更深的地下遗迹同样没能藏住：远古城市上方的地壳被彻底掀去，幽暗的废墟就此露天，直面云海与天光；废弃矿井与试炼密室也在岩体剥离后露出外壳，与要塞一同随岛漂流。而在天空之下，村民们依旧沿岛面拼起道路与房屋，哪怕地基探出崖边也照常度日——等待着跨越云海的旅人。

## 在群岛上探索

- **岛与岛之间**　中小岛占多数，山地、湖泊和大型建筑有更宽的落脚处。森林、花海和雪峰散布在不同高度。脚下没有基岩，挖穿岛底就会掉进虚空。
- **从山顶到岩壁**　山坡上的洞口可能一路向下，也可能通向岛侧的悬崖。在弧形岩檐下找发光浆果、硫磺池、钟乳石或冰晶。薄岛矿层有限，裸露的岛壁也值得留意。
- **岛上的海洋**　海洋缩成带沙滩或石岸的湖盆。暖水湖能找到珊瑚，冷水湖有海带，部分深水湖为海底神殿留出空间。河流沿岛面穿过草坡和沙砾岸。
- **村庄与冒险**　村庄沿岛面高低拼接，保留原版道路、房屋和村民。废弃矿井、试炼密室、远古城市和要塞也有各自的生成规则。部分道路和地基可能伸出岛缘。

查找生存资源可参考 [Land51 构建清单](构建清单.md)。[Land68 更新说明](Land68.md)包含异常刷怪修复、安装方法与复查坐标。Land60 的地形、结构和验证范围见 [Land60 更新说明](Land60.md)及[分类传送清单](Land60-传送清单.md)。

## 安装前准备

[Iris World Gen（VolmitSoftware/Iris）](https://github.com/VolmitSoftware/Iris) 是负责生成世界的引擎。天穹群岛提供引擎读取的地形、群系、结构和资源配置。**引擎 JAR 放进 `mods`，配包解压到 `config`。** 请使用世界生成器 Iris World Gen，别装成同名的 Iris Shaders 光影模组。

两版均在 Minecraft Java 版 26.4、Fabric、Java 25 环境测试。请按引擎版本选一个发行附件，避免直接解压仓库源码。

| 配包 | 测试使用的 Iris World Gen | 适用场景 |
|---|---|---|
| [Land68 预发行版](https://github.com/ruokongx/Skyreach-Archipelago/releases/download/land68/Skyreach-Land68.zip) | Iris 5.0.0 本地 Fabric 26.4 适配构建 | 修复普通岛下异常刷怪，保留细雪和村庄小湖 |
| [Land60 预发行版](https://github.com/ruokongx/Skyreach-Archipelago/releases/download/land60/Skyreach-Land60.zip) | [5.0.0 源码](https://github.com/VolmitSoftware/Iris/tree/5.0.0-26.1.2-26.4.1)的本地 Fabric 26.4 适配构建 | 新建测试世界，体验分层群系与地下结构适配 |
| [Land51 稳定版](https://github.com/ruokongx/Skyreach-Archipelago/releases/tag/land51) | [4.3.9 源码](https://github.com/VolmitSoftware/Iris/tree/4.3.9-26.1.2-26.4)的 Fabric 26.4 构建 | 继续使用 Iris 4 的玩家 |

**请先取得兼容的引擎。** 各版 ZIP 均不含引擎。Land60 和 Land68 使用的本地构建补充了 26.4 目标和 Fabric API 模块依赖，其他构建及插件端兼容性待验证。Land51 的测试构建关闭了可选的 MythicMobs 和 MythicCrucible 集成。请分开使用两个实例，勿用 Iris 5 打开 Iris 4 的旧世界。

## 单人游戏

1. 退出游戏并备份存档。打开对应 Fabric 实例的游戏目录，找到 `mods` 和 `config` 所在的这一层。
2. 将兼容的 Iris World Gen JAR 放入 `mods`。解压天穹群岛 ZIP，把其中的 `config` 文件夹合并到游戏目录。保留其他模组配置，避免多套一层 `config`。
3. 启动 Fabric，选择「创建新的世界」，在世界类型中选择对应的 Skyreach 预设，开启结构生成后创建世界。
4. 首次使用建议先建测试世界，保存并完全退出游戏，再启动确认能重新读档。若找不到预设，先核对引擎是否已加载和下方的目录示例。

## Fabric 服务端

停服并备份世界，在服务端根目录按上面的方法放置引擎和配包。编辑 `server.properties`，让 `level-name` 指向一个尚未使用的世界目录。启动后检查控制台是否成功加载配包。

<details open>
<summary>Land68 的文件路径、世界类型和服务端参数</summary>

单人世界类型选 **Skyreach Land 68**。确认实例根目录下存在 `config/irisworldgen/packs/skyland68/dimensions/skyland68.json`。服务端新世界可使用以下参数。

```properties
level-name=skyreach-land68
generate-structures=true
level-type=irisworldgen\:packs/736b796c616e643638/dimensions/736b796c616e643638/preset
```

</details>

<details>
<summary>Land60 的文件路径、世界类型和服务端参数</summary>

单人世界类型选 **Skyreach Land 60**。确认实例根目录下存在 `config/irisworldgen/packs/skyland60/dimensions/skyland60.json`。服务端新世界可使用以下参数。

```properties
level-name=skyreach-land60
generate-structures=true
level-type=irisworldgen\:packs/736b796c616e643630/dimensions/736b796c616e643630/preset
```

</details>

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
