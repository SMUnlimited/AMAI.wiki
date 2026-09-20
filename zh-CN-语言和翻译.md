# 语言和翻译

控制台文本、策略报告与聊天内容由 `Languages\<Language>` 生成。已注册的语言与编码定义在根目录的 `Languages.txt` 中。

## 添加语言

1. 将 `Languages\English` 复制到一个以新语言规范名称命名的目录。
2. 翻译每个文件，同时保留文件名与制表符分隔的结构。
3. 在 `Languages.txt` 中添加一行，包含语言名称、选择确认文本、菜单热键代码与编码。
4. 编译每个所需版本并安装到测试地图。
5. 测试开局选择、控制台菜单、报告、盟友消息与敌方嘲讽。

除非目标明确要求其他编码，否则一律使用 UTF-8；编译器会从 `Languages.txt` 读取编码。

## 翻译文件

| 文件 | 内容 |
| --- | --- |
| `Commander.txt`、`CommandsTrans.txt` | 控制台标签与命令。保留键列与占位符。 |
| `CommanderStart.txt` | 开局与模式选择文本。 |
| `Strategy.txt` | 以策略函数名为键的策略名称/报告。 |
| `Strengths.txt` | 部队构成强度标签。 |
| `Translations.txt` | 变量值与备选词形。 |
| `Chat*.txt` | 分场景的消息与嘲讽。 |

切勿翻译表格的标识符/键列。它连接着文本与代码。聊天应自然地道而非逐字直译，但变量与条件必须保持有效。

## 聊天变量

方括号用于替换值：

```text
My [Color] [Race] army will defeat your [PlayerColor] [PlayerRace] army.
```

| 变量 | 值 |
| --- | --- |
| `[Name]` | AI 档案名。 |
| `[Race]`、`[Color]` | 发言 AI 的种族与颜色。 |
| `[PlayerRace]`、`[PlayerColor]` | 关联或接收方玩家。 |
| `[TargetRace]`、`[TargetColor]` | 当前攻击目标（已设置时）。 |
| `[Strategy]` | 当前已翻译的策略名称。 |
| `[RandomRace]` | 随机种族名。 |
| `[OwnGold]`、`[OwnLumber]` | 当前资源。 |
| `[PlayerNum]`、`[MaxPlayerNum]` | 当前与最大玩家数。 |
| `[MapSize]`、`[Difficulty]` | 推导出的地图尺寸与AI难度标签。 |

仅当目标存在时，才能在触发的消息组中使用目标变量。

## 条件

行首的括号表达式用于过滤一行。逗号分隔的条件必须全部通过：

```text
{FFA}Every opponent is a target.
{Race=HUMAN,OwnGold>=500}The Human treasury is ready.
{Race!=UNDEAD,Random<=50}This eligible line has a 50 percent chance.
{!RaceChoiceRandom}I was assigned a fixed race.
```

运算符为 `=`、`!=`、`<`、`<=`、`>` 和 `>=`。

| 类别 | 名称 |
| --- | --- |
| 布尔值 | `1vs1`、`FFA`、`RaceChoiceRandom`（加 `!` 前缀取反）。 |
| 数值 | `Random`、`Time`、`OwnGold`、`OwnLumber`、`Strength`、`TargetStrength`、`PlayerNum`、`MaxPlayerNum`、`MapSizeX`、`MapSizeY`、`Handicap`。 |
| 文本 | `Race`、`PlayerRace` 及其他字符串变量。种族取值为 `HUMAN`、`ORC`、`ELF` 和 `UNDEAD`。 |

`Random` 会为每个候选行在 0 到 100 之间重新生成。`PlayerRace` 会被保留并针对每个接收者求值，从而实现针对接收者的过滤。

## 备选词形

`Translations.txt` 支持用于复数、单个、生成式或其他语法的后缀：

```text
HUMAN	human
HUMAN:S	humans
ORC	orc
ORC:S	orcs
```

冒号后使用后缀：

```text
I am a [Race]; are there any other [Race:S] here?
```

必须为变量可能产生的每个值提供每种后缀；运行时无法推断缺失的词形。

## 进阶清单

- 保留键列与精确的制表符分隔。
- 保留 `[Variable]`、`[Variable:Form]` 与行首 `{Condition}` 语法。
- 在 `Translations.txt` 中定义所有用到的词形。
- 使用 `1vs1`；旧手册中的 `1on1` 写法已过时。
- 保持字符与声明的编码及魔兽版本兼容。
- 先编译，再用多个种族、颜色、目标、模式、资源等级与地图尺寸进行测试。



