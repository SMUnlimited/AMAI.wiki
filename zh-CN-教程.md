# 教程：创建并测试一个自定义 AI

本教程会创建一个个性档案与一个小型人族策略，编译它们并在地图中测试。示例使用 Reforged 的名称，但 TFT 与 ROC 的流程相同。

## 开始之前

安装 [[策略管理器|zh-CN-策略管理器]]"环境要求并启动"一节中所述的 Perl 与 Perl/Tk 模块。请在干净的 AMAI 源码中工作，并在地图副本上测试。

```powershell
perl .\AMAIStrategyManager.pl
```

选择 **REFORGED** 与 **HUMAN**。

## 创建档案

1. 打开**档案**标签页。
2. 选择**新建**，选中新条目，再选择**编辑**。
3. 为它取一个唯一的名字。
4. 有意识地修改几个数值，首次测试时其余保持默认值。

| 字段 | 作用 |
| --- | --- |
| 种族(`Race`) | 将档案限定于一个种族，或允许任意种族。 |
| 侵略性(`Aggression`) | 相对估算敌方实力的攻击意愿。 |
| 不确定性(`Uncertainty`) | 加入敌方情报中的误差。 |
| 最低攻击强度(`Minimum Attack Strength`) | 发动常规攻击前所需的部队强度。 |
| 剩余人口低于该值时建造农场(`Build Farm at left food`) | 触发建造下一座人口建筑的空闲人口阈值。 |
| 开分矿时机(`Expansion times`) | 调整策略的第一、第二开分矿窗口；它们是允许而非强制开分矿。 |
| 策略持久性(`Strategy persistence`) | 更换策略的阻力。 |
| 工厂影响(`Factory influence`) | 随收入增长缩放额外生产建筑。 |
| 嘲讽频率(`Taunt rate`) | 可选的聊天频率。 |
| 开分矿/原生目标值(`Expansion/native target values`) | 影响攻击目标的选择倾向。 |
| 投降值(`Surrender value`) | 落后时认输的倾向。 |
| 偏好英雄/单位(`Favorite heroes/units`) | 种族专属的英雄与策略倾向。 |
| 稀有档案(`Rare profile`) | 降低被选中的频率。 |

选择**确定**。档案存储在 `<VERSION>\Profiles.txt` 中；制表符分隔的行由管理器维护。

## 创建策略

1. 打开**策略**标签页，选择**新建**，选中条目，再选择**编辑**。
2. 为**策略函数名**填写一个不含空格的简短唯一标识符，并填写面向玩家的名称与报告。
3. 允许其作为开局策略，并将其主科技等级设为 `2`。
4. 选择 `uBARRACKS`、`uBLACKSMITH` 和 `uFOOTMAN` 作为代表性关键单位。

策略元数据控制选择：

| 分组 | 用途 |
| --- | --- |
| 关键单位(`Key assets`) | 当 AI 已拥有该策略所需的单位时，会奖励连续性。 |
| 开局/最短时间(`Beginning/minimum time`) | 控制开局资格与最早的替换时机。 |
| 类型/基地优势等级(`Type/main tier`) | 帮助盟友多样化发展，并偏向预期的科技等级。 |
| 基础、模式、种族与盟友加成(`Base, mode, race, and ally bonuses`) | 建立本局的选择优先级。 |
| 反制强度字段(`Anti-strength fields`) | 描述该策略对哪些部队构成克制良好或较差。 |
| 开分矿时机(`Expansion times`) | 最早的常规开分矿窗口，以 5 秒的 AI 周期计。 |
| 英雄加成(`Hero bonuses`) | 影响各获取等级下的英雄选择。 |
| 对敌种族侵略性(`Enemy-race aggression`) | 按对手种族与科技等级调整侵略性。 |

不要把每项评分都设为正数。一个专精对空的策略应在对空时获得优先级，在面对反制时失去优先级；正是这种反差驱动动态选择。

## 添加建造目标

首个策略的初始化留空。在 Tier 1 （一本基地）输入以下内容：

```jass
call BuildUnit(1, hero[1], 140)
call BuildUnit(8, uFOOTMAN, 65)
call BuildUnit(1, uKEEP, 60)
```

Tier 2（二本基地）：

```jass
call BuildUnit(1, hero[1], 140)
call BuildUnit(1, hero[2], 130)
call BuildUnit(8, uFOOTMAN, 60)
call BuildUnit(5, uRIFLEMAN, 58)
call BuildUpgr(2, uUPG_MELEE, 45)
call BuildUpgr(2, uUPG_RANGED, 45)
call BuildUnit(1, uCASTLE, 55)
```

Tier 3（三本基地）：

```jass
call BuildUnit(1, hero[1], 140)
call BuildUnit(1, hero[2], 130)
call BuildUnit(1, hero[3], 120)
call BuildUnit(6, uFOOTMAN, 55)
call BuildUnit(8, uRIFLEMAN, 60)
call BuildUpgr(3, uUPG_MELEE, 45)
call BuildUpgr(3, uUPG_RANGED, 45)
```

这些是期望总量，而非字面队列。AMAI 会自动补足前置条件、工人与人口。若某些总量在后续科技等级仍需保持生效，请在后续等级重复这些目标。优先级较高者先被考虑；同一数量中较早的副本会依据种族的 `prio_q_inc` 设置获得额外优先级。

选择**确定**。

## 编译与测试

选中新策略并选择**锁定**。对档案执行同样操作。调试期间，锁定可消除随机选择。

选择**编译版本**，或运行：

```powershell
.\MakeREFORGED.bat
.\MakeOptREFORGED.bat
```

将重新构建的脚本安装到测试地图。验证锁定的名称、Tier 1（一本基地） 英雄/步兵、升要塞进度、Tier 2（二本基地） 火枪手/升级以及损失补充。若推进停滞，请查阅 [[故障排除|zh-CN-故障排除]]。测试后选择**解锁**。

## 添加反应性配比

```jass
call SetBuildReact(20, 3, uFOOTMAN, 5, uRIFLEMAN, enemy_unarmored + enemy_air * 2 - enemy_normal * 2, 4, 25, 70)
```

这会维持 3 名步兵与 5 名火枪手，然后在两者之间分配额外 20 人口。强度不高于 `4` 时资源池偏向第一种单位；不低于 `25` 时偏向第二种；中间值线性插值。

## 导出与分享

**导出**输出 `.ais` 策略与 `.aip` 档案。**插入**导入它们并避免命名冲突。导入的策略包含会编译进 AMAI 的代码，因此在重复锁定、编译、安装与测试的循环之前，请先审查它们。



