# 参考

这是策略管理器构建代码及其源文件的实用参考。函数签名来自当前的 `common.eai` 与 `races.eai`。

## 策略管理器控件

| 控件 | 作用 |
| --- | --- |
| 版本 / 种族 | 选择正在编辑的源表格。 |
| 策略 / 个性档案 | 在种族策略与版本全局个性之间切换。 |
| 新建 / 复制 / 移除 | 管理条目。 |
| 编辑 | 打开各源表格与策略代码。 |
| 导出 / 插入 | 导出/导入 `.ais` 策略与 `.aip` 档案。 |
| 锁定 / 解锁 | 测试时强制选定某个条目，或恢复正常选择。 |
| 编辑种族建造 | 编辑该种族所有策略共用的目标。 |
| 编辑全局 / 种族设置 | 编辑所选的设置表。 |
| 编译版本 / 全部 | 构建单个版本并输出优化版，或运行 `MakeAll.bat`。 |

## 目标与优先级

建造调用描述的是期望总量，而非顺序命令。AMAI 会把它们插入按优先级排序的数组，并根据版本数据补充前置条件。

当数量大于 1 时，较早的副本会在最终优先级之上逐份递增 `prio_q_inc`。
取默认值 `2` 时，`BuildUnit(4, uRIFLEMAN, 50)` 得到优先级 56、54、52 和 50。
这让权重相近的目标得以交错进行。自定义种族设置可以更改该递增值。

## 基础建造

```jass
function BuildUnit takes integer qty, integer unitid, integer prio returns nothing
function BuildUpgr takes integer qty, integer unitid, integer prio returns nothing
function BuildItem takes integer qty, integer unitid, integer prio returns nothing
function BuildExpa takes integer qty, integer unitid, integer prio returns nothing
```

- `BuildUnit` 维持单位/建筑的总量。主基地升级会推进种族高级建筑的修建和科技升级。
- `BuildUpgr` 研究科技到指定等级。
- `BuildItem` 在AI所有英雄的物品栏凑齐请求的符合条件物品总量。
- `BuildExpa` 请求开设分矿，非普通的主基地建造。

```jass
call BuildUnit(8, uRIFLEMAN, 60)
call BuildUpgr(2, uUPG_RANGED, 45)
call BuildItem(1, uHEALING_POTION, 80)
```

请使用当前生成的 `u` 标识符。有效名称因版本而异，源自 `StandardUnits.txt` 等表格。

## 专用建造

```jass
function SetBuildUnitIfAvailable takes integer qty, integer unitid, integer prio returns nothing
function SetBuildUnitExAM takes integer easy, integer med, integer hard, integer unitid, integer prio returns nothing
function SetBuildUpgrExAM takes integer easy, integer med, integer hard, integer unitid, integer prio returns nothing
function SecondaryTownAM takes integer town, integer qty, integer unitid, integer prio returns nothing
function BuildFront takes integer qty, integer unitid, integer prio returns nothing
function BuildAtMine takes integer qty, integer unitid, integer prio returns nothing
```

`SetBuildUnitIfAvailable` 会跳过不可用的目标。`ExAM` 系列调用分别为简单、普通和困难难度选择数量。
`SecondaryTownAM` 指定建造的基地，有分基地时可以使用该功能在不同基地进行建造；
`BuildFront` 与 `BuildAtMine` 请求特殊的位置摆放，如建造在基地前方或金矿旁边。

### 反应性构成

```jass
function SetBuildReact takes integer food, integer min1, integer unit1, integer min2, integer unit2, real enemy_strength, real strength1, real strength2, integer prio returns nothing
```

满足最低数量之后，`food` 会在这些单位类型之间分配。不高于 `strength1` 时偏向 `unit1`；不低于 `strength2` 时偏向 `unit2`；中间值线性插值。可用人口数量会被计入，且两组结果都会交错进行。

```jass
call SetBuildReact(20, 3, uFOOTMAN, 5, uRIFLEMAN, enemy_unarmored + enemy_air * 2 - enemy_normal * 2, 4, 25, 70)
```

若某一侧的结果为零，则不会发布该侧的单位及其前置条件的建造指令。

### 升级缩放

```jass
function BuildAdvUpgr takes integer qty, integer unitid, integer starttier, integer unitcount, integer maxunits, integer tierprio, integer prio returns nothing
function BuildAdvUpgr2 takes integer qty, integer upgid, integer starttier, integer unitcount, real unitper, integer max, integer prio returns nothing
```

`BuildAdvUpgr` 按相关单位数量缩放优先级，并在更高科技等级追加 `tierprio`。
`BuildAdvUpgr2` 随单位数量增长发出基于概率的重复请求，上限为 `max` 百分比。请以当前的种族文件为示例，因为它们的行为是有意设计成不同的。

## 阻断与科技节奏

```jass
function SetTierBlock takes integer tier, real unitper, integer foodlimit, boolean expansionblock returns nothing
function AddBlock takes integer req_qty, integer req_type, boolean only_done, integer allow_qty, integer allow_type, integer expire_time returns nothing
function AddRBlock takes integer req_gold, integer req_wood, integer req_food, integer allow_qty, integer allow_type, integer expire_time returns nothing
```

- `SetTierBlock` 会延迟训练指定单位、建造指定建筑或升级指定科技，直到足够多的早期单位完成训练或建造修建完成；人口上限可绕过它，而 `expansionblock` 还可用于延迟开设分矿。
- `AddBlock` 限制 `allow_type`，直到 `req_type` 已开始训练/建造/研究（`only_done=false`）或已完成（`true`）。
- `AddRBlock` 限制某个目标，直到囤积的金币、木材与已用人口达到阈值。
- 过期时间以 5 秒的 AI 周期计：`60` 约为五分钟。

```jass
call AddBlock(1, uBLACKSMITH, false, 1, uHOUSE, 60)
call AddRBlock(360, 160, 0, 0, uAVIARY, 60)
```

阻断应写在全局或各策略的初始化中，而不是会被反复求值的科技等级代码里。

## 骚扰

```jass
function AddHarass takes integer groupnum, integer qty, integer unitid returns nothing
function Harass takes integer groupnum, integer harass_target, boolean avoid_towers, real strength_limit, real flee_percent, integer flee_number, boolean cond, integer min_time, integer time returns nothing
```

`AddHarass` 在初始化期间分配单位。`Harass` 在其条件、初始时间与重复间隔允许时发动。时间以 5 秒的 AI 周期计。骚扰目标为工人、分基地、主基地，常量对应 `HARASS_TARGET_PEONS`、`HARASS_TARGET_EXPANSION` 和 `HARASS_TARGET_MAIN_HALL`。

```jass
call AddHarass(1, 2, uFOOTMAN)
call Harass(1, HARASS_TARGET_PEONS, true, 5, 0.75, 0, GetPlayerRace(nearest_enemy) != RACE_UNDEAD, 50, 80)
```

此例会避开防御塔，遇到强度 5 即撤退，队伍生命低于 75% 或没有单位时中止，首次发动在 400 秒之后，之后至少等待 250 秒。`distraction_group` 会选择一个已配置的编组用于牵制性攻击。

## 城镇与种族辅助函数

```jass
function DefendTowns takes integer qty, integer unitid, integer prio returns nothing
function DefendTownsDone takes integer qty, integer unitid, integer prio returns nothing
function DefendTownsFront takes integer qty, integer unitid, integer prio returns nothing
function DefendTownsFrontDone takes integer qty, integer unitid, integer prio returns nothing
function basic_melee takes integer food, integer prio returns nothing
```

`DefendTowns*` 在符合条件的分矿处请求相应数量。`Done` 只统计已完成的副本；`Front` 在基地前方的位置进行建造，也适用于主基地。
`basic_melee` 在种族所配置的简单与高级近战单位之间分配人口。

## 强度与条件

```text
enemy_air          enemy_casters       enemy_towers
enemy_piercing     enemy_normal        enemy_siege
enemy_magic        enemy_unarmored     enemy_lightarmor
enemy_mediumarmor  enemy_heavyarmor
```

这些值可以在表达式中加权。常用条件包括：

```jass
TownCountDone(uFOOTMAN) >= 5
TownCount(uBARRACKS) > 0
GetPlayerRace(nearest_enemy) != RACE_UNDEAD
GetPlayerUnitTypeCount(Player(0), 'hfoo') > 0
Min(TownCountDone(uFOOTMAN) / 5, 1)
```

`TownCountDone` 只统计已完成的单位/建筑；`TownCount` 还包含在建的。只有在 AI 脚本中安全时才使用魔兽原生函数——避免使用会产生额外线程的原生函数，因为 AI 的线程数量上限是固定的。

## 源码布局

| 路径 | 角色 |
| --- | --- |
| `common.eai` | 共享引擎、构建 API、聊天解析与策略选择。 |
| `races.eai` | 共享的种族辅助函数。 |
| `Blizzard.eai` | 可编辑的控制台/地图集成。 |
| `Jobs\*.eai`、`Jobs.txt` | 计划任务行为及其注册。 |
| `REFORGED`、`TFT`、`ROC` | 版本表格、策略、设置与兼容性输入。 |
| `Languages`、`Languages.txt` | 翻译与语言元数据。 |
| `Commands.txt` | 控制台定义。 |
| `Scripts` | 生成的输出；不要直接编辑。 |
| `Electron` | 安装器源码与打包。 |

`Common.j`、`Natives.j` 和 `Blizzard.j` 是魔兽的参考/运行时文件，不得修改。AMAI 可编辑的控制台源码是 `Blizzard.eai`。

## JASS/eJASS 规则

- 在函数开头声明所有局部变量。
- 在调用前定义或导入函数；顺序很重要。
- 保持制表符分隔的表结构与小写布尔值。
- 复用公共辅助函数与任务调度器。
- 重新构建受影响的版本并测试生成的输出。

## 安装器模式

| 值 | 模式 |
| --- | --- |
| `0` | 无控制台 |
| `1` | 控制台 |
| `2` | AMAI 对抗暴雪 AI |

更底层的 `InstallVERToMap.bat` 还包含内部使用的标签对标签模式 `3`，普通安装器不会暴露该模式。

## 延伸阅读

- [[教程|zh-CN-教程]]
- [[语言和翻译|zh-CN-语言和翻译]]
- [[自定义内容|zh-CN-自定义内容]]
- [源码](https://github.com/SMUnlimited/AMAI)



