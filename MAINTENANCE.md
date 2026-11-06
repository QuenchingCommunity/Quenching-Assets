# QMF 当前资源维护目录

## 2026-11-06 描边修复（本地资源同步）

- 更新默认 `shaders/ps/fog.bls`、`volumetricfog.bls`，使用修复输入声明和寄存器拼接后的标准资源。保持增强描边与队伍颜色增强关闭，沿用基础普通描边 2 像素 / 40% 的默认档；未创建 `_manual`。
- 7 个配对 PS 与客户端标准默认资源哈希一致；Latest HD 中队伍色写入器为 0。客户端开关各档资源及实际 core 压缩包/资源清单已同步更新。
- 回滚备份：`D:/Quenching/QM/MOD/QuenChing-Electron-Client/_tmp/shader_resource_sync_20261106/backup/latest`；完整回执在其上级任务目录 `sync_receipt.json`。
- 详细验证：`D:/Quenching/QM/shaders/99_Docs/Outline_Resource_Sync_20261106.md`。本次未发布线上、未修改 `_patch`、版本或 sequence。

## 初始化记录

- 日期：2026-10-04（Asia/Shanghai）。
- 本目录：`D:/Quenching/QM/Latest`。
- 初始来源：`D:/Quenching/QM/3.5/QMF3.5`。原目录保留，作为本次复制来源。
- 资源仓库：`https://github.com/UIZorrot/Quenching-Assets.git`。
- 工作分支：`main`。
- 旧远程起点：`8cc45d7a39040a082f48345caf365d486dd5b5b4`（2024-11-25）。按维护者要求，`main` 重新建立以当前 QMF 资源为起点的历史，不继承旧 2.x 提交。
- 复制范围：全部 23 个资源目录及根目录 `Mac.txt`、`reg.reg`；共 9,025 个来源文件，7,637,721,693 字节。
- 根目录成品 ZIP、构建及上传日志没有复制。历史仓库的 `LICENSE` 和 `README.md` 单独保留。
- 原 `_patch/keep.que` 和官方 3.5 快照原样复制；本次初始化不产生新的发布版本。

## 日常维护

这里保存可编辑的完整 MOD 资源树。相对目录直接对应游戏分支中的资源路径；不要在这里创建 `_retail_` 或 `_ptr_` 外层。

为避免 GitHub 单次推送 2 GiB 的限制，初始化资源按批次提交到 `main`；最终提交包含完整资源树。Git 中直接保存资源文件，未启用 Git LFS。二进制资源保留原字节，只有维护文档采用 LF 换行。

客户端资源源目录是 `D:/Quenching/QM/MOD/QuenChing-Electron-Client/assets/quenching`。按资源职责把确认后的客户端资源复制到本目录，不移动源 assets，不把整个客户端 assets 目录直接覆盖进来。

2026-10-04 初始化时，下列着色器按文件路径及 SHA-256 对比，均与客户端源一致：

| 本目录目标 | 客户端着色器来源 |
| --- | --- |
| `shaders/vs` | `shaders/shaders-300-hd/vs` |
| `shaders/ps` | `shaders/shaders-300-hd/ps/standard` |
| `_manual/_20/shaders` | `shaders/shaders203` |
| `_manual/_30/shaders-hd` | `shaders/shaders-300-hd` |
| `_manual/_30/shaders-de` | `shaders/shaders-300-de` |

PTR 的独立着色器留在客户端 `shaders-ptr-hd`、`shaders-ptr-de` 中，不能混入完整包默认 HD 3.0 布局。初始化没有引入旧仓库的 `scripts` 目录。

## 发布前

本目录是维护树，不等于已发布的新资源包。资源变更后，需要确定新的资源版本和 sequence，再重建 `_patch` 中的官方文件清单；不要把原 3.5 清单当作变更后的清单。

打包输出放到独立产物目录，排除 `.git`、本维护说明和生成日志。A/B 包必须是两份可独立解压的普通 ZIP。制作、上传与更新线上清单时，遵循客户端仓库的 `.agents/skills/quenching-release/SKILL.md`。

## 2026-10-08 本地资源同步（尚未重新打包／发布）

- 本目录是当前完整包维护源，后续同步以此为目标，不再只更新旧 `3.5/QMF3.5` 来源目录。
- 本次地形／悬崖／透明水基线的 14 份对应 SLK 已同步。四套地形保留原版 224 条记录，悬崖保留 45 条及 `overrideTexture` 字段；新增记录继续引用原版资源，已有淬火路径保留。透明水只有 RGB 置黑，其他原版参数保留；默认仍不放活动 `terrainart/water.slk`。T30 仍为直接资源替换的备用内容，不改为活动 SLK。
- 默认 HD 标准、手动 HD 的 standard／melee／rpg 和手动 DE 共更新 20 个着色器文件，均来自当前客户端源；没有混入 PTR 专用着色器。
- `units/destructableskin.txt` 从旧 340 个对象更新为当前 348 个对象；保留已有 39 项 T20 低矮树木路径和两项隐藏平台设置，保留原版新增字段及大小写正确的对象 ID。`RUnits` 中另外保存的皮肤预设没有直接覆盖成默认原版配置。
- 客户端对应的 343 个文件核对一致，重复同步显示差异为 0。DNC、手动切换副本、水面纹理、182 个公共环境文件、unitskin、SLK 和默认 HD 配置验收通过。
- SLK 原文件备份在客户端工作区 `_backup/terrain-slk-alignment-W4YsOY/`；本轮 21 个文件的原件及 SHA-256 记录在 `_backup/latest-resource-sync-xhEfwG/`。客户端 assets 均为复制／读取，未移动源文件。
- `_patch/keep.que`、原 3.5 官方文件清单、线上更新清单及 ZIP 尚未改变。资源发布前仍需冻结新版本／sequence，并生成新的官方清单和分发包，不能把维护树的同步写成已发布。

## 2026-10-08 新增命令按钮图标（尚未重新打包／发布）

- `replaceabletextures/commandbuttons`：9 个正常按钮 DDS，共 656,772 字节。
- `replaceabletextures/commandbuttonsdisabled`：9 个禁用按钮 DDS，共 700,476 字节。
- 两组文件按去掉 `DIS` 前缀后的名称核对，一一配对，共 18 个文件，1,357,248 字节。
- 这两组资源保留在完整包维护树；安装路径直接对应所选游戏分支中的同名相对目录。
- 下次完整包发布时，必须将这 18 个文件纳入新版本官方文件清单及 ZIP，使 MOD 开关能按清单将它们移入／移出 `QMoff`。原 3.5 清单保持原样。
- 这两个目录属于新增可选资源，不加入旧完整包安装识别的必需目录列表。

客户端工作区提供 `scripts/sync-full-package-assets.mjs`（默认只检查，`--write` 才备份并同步）及 `scripts/audit-full-package-hd.mjs`（只读验收）；两者默认目标均为本维护目录。

## 2026-10-08 地形统一 SLK 与 diffuse 基准（替代上文 T30 直接复制方案）

- DE 开放全部地形选择；切换 HD／DE 保留地形选择，进入 DE 默认原版树木的规则保留。
- 新增客户端 `terrain30.slk`、`clifftypes30.slk`，对应副本位于本目录 `t30/terrain.slk`、`t30/clifftypes.slk`。运行时只切换活动 SLK，不再把 T30 贴图复制到 `terrainart`。
- 五套表均以 Warcraft 3.0.1.24342 CASC 为基准，保留 224 条地形、45 条悬崖及其非纹理参数。T30 仅改变 72 条地形和 16 条悬崖的纹理引用，其余保持原版。
- 以现有 diffuse 为准：没有 diffuse 的条目保持原版引用，不提取或生成 diffuse；有 diffuse 才补 normal／orm，DDS 和 TIF 均可。
- T30 中 105 组有 diffuse 的贴图均已配齐，从 DE CASC 补了 23 张 normal／orm。`lordaeronwinter/lords_dirt_orm.dds` 无 diffuse，保持原样且不纳入替换。Felwood 下已有的嵌套 Ashenvale 副本补齐贴图，但不加入 SLK 引用。
- 秋季悬崖原有 diffuse 名称为 `lords_cliff0/1`，SLK 指向实际名称，保留已有定制外观。
- T00／T16／T18 分别恢复 8／20／18 条无 diffuse 的悬崖为原版路径；T00 两张 ORM 和 T20 Village_Rocks normal 从 DE CASC 补齐。对应已有 SLK 副本已同步。
- 验证脚本：`scripts/test-decisive-terrain-assets.mjs GAME_ROOT FULL_PACKAGE_ROOT`；维护脚本：`scripts/prepare-decisive-terrain.mjs --game-root GAME_ROOT --full-package FULL_PACKAGE_ROOT --write`。客户端切换时不运行 CASC 扫描或补图检查。
- 本轮仍为本地维护，原 3.5 官方清单、版本和发布 ZIP 没有更新。

## 2026-10-10 T20 原生外域／黑暗城堡路径修正（发布候选）

- 按维护者确认，将客户端 `assets/quenching/tile/terrain20.slk`、`clifftypes20.slk` 的新版本同步至 `terrainart` 根及 `_setting` 下的四份对应表。
- T20 外域／黑暗城堡地形引用 `TerrainArt/Outland`、`TerrainArt/BlackCitadel`；对应悬崖使用原版 `Outland_Cliff0/1`、`Citadel_Cliff0/1`。其他地形、SLK 非纹理参数和资源未改，客户端源文件仅复制。
- 旧四份表及冻结候选原件备份在客户端工作区 `_irys/releases/v3.6-v3.6.1-20261010-r2/before/`。当前已上传的前一草稿需要替换，不能当最终版发布。
- 资源候选为 3.6.1／sequence 37；新版官方清单、A/B、手动差异包和自动更新 ZIP 在独立发布目录重建。本维护目录 `_patch` 的历史标记和清单仍原样保留，不据此将候选写成已上线。


## 2026-10-27 Fog 实时光向同步（本地维护）

- 客户端源：`D:/Quenching/QM/MOD/QuenChing-Electron-Client/assets/quenching/shaders`。更新 52 个 Fog／VolumetricFog 文件，包含默认包、PTR 对应包、两档 AO／描边和全部 RPG／DE 对战辨识预设；保留现有 HD 材质、配套地形身份写入器及模式映射。
- Latest 更新默认 `shaders/ps` 和 `_manual/_30/shaders-hd` standard／melee、`_manual/_30/shaders-de` 的 8 个 Fog 文件。
- 来自本地已验证的 `v301/outputs/native_light_integrated_production_final_20261027`。从 b1 阴影级联恢复实际光向，验证 b2 相机后投影；数据无效时回退原有拖尾方向。默认描边 0.4／2 像素、增强描边 0.75／3 像素及 AO 配置沿用当前资产。
- 逐文件哈希和来源见 `_reports/fog-native-light-20261027.json`；原件及旧客户端 shader ZIP 的回滚备份见该记录的 `backup` 字段。客户端压缩资源通过自身 `scripts/prepare-shader-bundles.mjs` 重新生成。
- 本次更新本地 assets／Latest 维护树；没有修改线上清单、发布版本、旧版独立 shader 包或游戏安装目录。

本轮验收：60 个 Fog 目标及 177 个 shader ZIP 条目哈希一致；Fog 覆盖、辨识预设组合、Retail／PTR／HD／DE 选择与效果切换三组客户端回归均通过。


## 2026-10-27 战争迷雾描边修正（本地维护）

- 描边按距离雾透射率和原生战争迷雾可见度衰减，保留雾层颜色；修正灰雾中的黑边。
- 可见度从材质阶段已有的原生 t8 调制结果捕获，经现有线性深度通道传递；HD／SD-on-HD／foliage 仅改变配套深度标记，材质 RGB、硬件 Z 和资源绑定保留。
- 同步客户端的全部现代材质／Fog 路径及辨识预设、Latest 默认和手动路径。关闭材质增强时，客户端使用原生颜色的配套可见度写入器。
- 客户端 shader ZIP 及十套辨识索引已核对；四组客户端回归、原生光向回归、战争迷雾载体／雾合成／单像素树枝 GPU 回归通过。详情和回滚备份见 `_reports/fog-visibility-outline-20261027.json`。
- 本轮未发布线上资源、未重打客户端安装包、未修改游戏安装目录；实景观感待用户验证。


## 2026-10-27 完整包默认基准与手动副本退役

- 用户确定 Latest 的默认基准为 HD、魔兽 3.01、标准光照、亮度 3；默认不开启本轮辨识度或增强描边，其他地形／树木／水面布局按完整包既有配置管理。
- 移除整个 `_manual/`（84 个文件），不再保存或重建其它画面／光照的手动切换副本；客户端按所选版本和设置从自身 assets 管理这些资源。上文手动副本同步记录仅为历史。
- 从客户端已确认的标准基准同步 3 个默认 shader 与 12 个 HD DNC 文件。标准 shader、Fog 配套文件和最终亮度 3 的 DNC，已经使用客户端实际应用函数在隔离目录核对。
- 同步及只读验收脚本分别为客户端仓库 `scripts/sync-full-package-assets.mjs`、`scripts/audit-full-package-hd.mjs`；同步工具不再创建 `_manual/`。
- 操作前后路径、大小和 SHA-256 及相对正式 3.6.2 的累计差异，记录在客户端 `output/reports/latest-standard-sync-20261027.*`。
- 本次是本地资源整理，不生成或切换正式版本／sequence、签名清单或线上发布；原有 `_patch` 元数据保留。
