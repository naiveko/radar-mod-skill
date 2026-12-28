# radar-mod — 游戏 HUD 雷达 / 顺序指引 Mod Skill

面向 AI Agent 的 Skill：把 **CULTIC、DUSK、Quake Enhanced、Agent 64、Ion Fury** 五个已交付雷达 Mod 的实战经验，整理成一套可复用的「游戏 HUD 雷达 / 顺序指引 Mod」制作流程（`SKILL.md` + 6 个按需加载的 `references`）。

雷达 Mod 指：在游戏 HUD 上实时指引**距离玩家最近的敌人**，并按**顺序**指引**当前任务目标 / 钥匙 / 秘密 / 关键地点**（一个任务多目标同时标、按任务完成推进、不同难度任务数不同也正确），带屏幕外方向箭头、圆形雷达、F8 开关与配置文件的 Mod。

## 覆盖的四条技术路线

| 路线 | 适用游戏 | 代表 Mod |
| --- | --- | --- |
| Unity Mono + BepInEx 5（必要时 Harmony） | Unity 2018–2021 游戏 | CULTIC、DUSK |
| Unity IL2CPP + BepInEx 6（be.794，含混淆） | 64 位 IL2CPP 游戏 | Agent 64 |
| 原生引擎外部只读覆盖层（WinForms + ReadProcessMemory） | 无 Mod 接口的原生引擎 | Quake Enhanced |
| EDuke32 / BUILD CON 模块（`-mx` 加载，不注入） | 支持 `-mx` 的 EDuke32/BUILD 游戏 | Ion Fury |

## 仓库内容

| 路径 | 内容 |
| --- | --- |
| `skills/radar-mod/SKILL.md` | 主文件：选路线表、7 步工作流、交付目录与 README/zip 惯例、红线 |
| `skills/radar-mod/references/engine-recipes.md` | 四条路线实现配方：BepInEx 5/6 插件骨架、Cpp2IL + `il2cpp_*` API 读混淆字段、**按方法名识别不可见 Unicode 类名（Agent 64 Face）**、RVA / `progs.dat` 解析、EDuke32 CON 入口、编译脚本要点 |
| `skills/radar-mod/references/eduke32-con.md` | EDuke32/BUILD 路线完整配方（Ion Fury 实例）：`-mx` 加载与 `fury.log`、变量声明顺序坑、`player[]`/`sprite[]`/`tiledata[]`/`actorvar[]` 速查、事件与每 6 tics 节流、CON 原生 HUD/quote 颜色、`Center_View` 复用 F8 的做法与副作用、实机验证口径 |
| `skills/radar-mod/references/ordered-guidance-patterns.md` | 5 类指引模型（最近敌人 / 固定队列 / 阶段状态机 / ObjectiveSet 任务顺序 / 优先级型）与五个 Mod 的规则对照、踩坑 |
| `skills/radar-mod/references/hud-implementation.md` | IMGUI 绘制、屏幕外方向环、圆形雷达、高 DPI 换算（三种）、F8 与配置、隐藏条件、性能清单；含 EDuke32 CON 原生 HUD 入口 |
| `skills/radar-mod/references/verification-testing.md` | 测试 Probe / Harness 插件、直接加载场景、改字段推进状态、截图核对、`fury.log`/`DBG`/F8 注入验证、README 验证表写法 |
| `skills/radar-mod/references/worked-examples.md` | 五个 Mod 速查（路径、关键类 / 字段 / 偏移、未验证项） |
| `LICENSE` | GNU GPL-3.0 |

## 安装

把 `skills/radar-mod/` 整个目录复制到你的 Agent Skills 目录即可，例如：

- 豆包 / 办公模式：`C:\Users\<你>\AppData\Local\Doubao\User Data\Default\.doubao\agent_mode\workspace\.user_skills\radar-mod\`
- 其他支持 Agent Skills 的工具：放进它的 `skills/` 目录（保持 `SKILL.md` 与 `references/` 的相对位置不变）

Agent 读到 `name` / `description` 后，会在“做雷达 Mod / HUD 指引 / 标记最近敌人 / 按顺序标记任务目标 / 钥匙 / 秘密”等任务时自动加载 `SKILL.md`，再按需读 references。

## 它解决什么问题

- 游戏是 Unity Mono、Unity IL2CPP、EDuke32/BUILD CON 还是原生引擎，分别该怎么加载 / 挂覆盖层 / 读数据？Ion Fury 的 `-mx` 启动、`fury.log`、变量声明顺序坑、`sprite[]`/`tiledata[]` 与 CON 原生 HUD 怎么写？
- “按顺序标记”怎么判定与推进（任务列表、固定队列、钥匙→门阶段状态机），为什么**不能**按“离玩家最近”动态切换？
- 高 DPI（150% 缩放下 `Screen.width` 3840×2160 与 IMGUI 画布 2560×1440 不一致）怎么换算？
- 为什么加了雷达后“越玩越卡”（每 2 秒全场景 `FindObjectsOfType` 4714 个根物体 + OnGUI 每帧多次回调）以及正确做法？
- 不能操作菜单时怎么实机验证（Probe 插件直接 `LoadScene`、改 `Accomplished` / `ActiveDifficulty` 字段推进）？
- 游戏里的隐藏收集物/秘密反编译搜不到、类名还是不可见 Unicode 字符时怎么定位（本地化表拿叫法 → 反射 interop 找方法名 → 运行时按方法名认类）？销毁/拾取后怎么让标记消失（null 检测重扫）？
- 交付目录、README 章节、zip 内容（BepInEx 5 vs 6 差异）、哪些必须老实写进“未验证”？

## 核心原则（摘录）

1. **先选路线再动手**：Unity Mono → BepInEx 5；IL2CPP → BepInEx 6 + interop + `il2cpp_*`；EDuke32/BUILD 有 `-mx` → CON 模块 + 原生 HUD；其余原生 → 只读外部覆盖层。
2. **顺序 = 锁定 + 推进条件**，不是每帧重选最近；同阶段锁定目标，完成/打开/拾取后才推进。
3. **推断 ≠ 已验证**：从反编译或数据分布推出来的规则，README 必须明说并列入「未验证」。
4. **测试插件不交付**：Probe / Harness 验证完从 `BepInEx\plugins\` 删除，zip 里不能有。
5. **性能**：只在切场景时全量扫描（`Scene.handle` 判断）、`OnGUI` 只处理 `EventType.Repaint`、任务状态节流 0.25 秒、字符串只在变化时重建；被销毁/拾取的对象靠缓存 `Transform == null` 触发重扫。CON 路线只在 `EVENT_PREWORLD`/`EVENT_LOADGAME` 置重扫标志、`EVENT_WORLD` 首次全扫、之后每 6 tics 更新。
6. **类名认不出就按方法名认类**：il2cpp 混淆类名可能是空或不可见 Unicode 字符（Agent 64 Face 为 2 字符），用 `il2cpp_class_get_methods` 匹配特征方法名并缓存类名。
7. **CON 声明顺序**：所有 `define`/`var`/`array` 必须在任何 `defstate`/`appendevent` 之前，否则 Ion Fury 会弹 `Incompatible modifications detected`；`-mx` 路径带空格要加双引号，参数 `-v 0` 要分开写。

## 来源：五个已交付的雷达 Mod

| Mod | 运行时 | 注入方式 | 顺序模型 |
| --- | --- | --- | --- |
| CULTIC 雷达 Mod v1.3.0 | Unity Mono + Harmony | BepInEx 5.4.23.6 | 最近 + 优先级（能开的最近锁 > 最近 Key 道具 > 不匹配锁） |
| DUSK HUD Radar v1.1.0（经典版 + HD 版） | Unity Mono | BepInEx 5.4.23.6 | 秘密固定队列 + 29 关钥匙颜色顺序表阶段状态机 |
| Quake Enhanced 雷达 Mod v1.0.0 | Kex 原生引擎 | 外部 WinForms 只读覆盖层 | 秘密固定队列 + 钥匙颜色阶段状态机 |
| Agent 64 雷达 Mod v1.1.0 | Unity 2020.3.49f1 IL2CPP | BepInEx 6.0.0-be.794 | `ObjectiveSet` 顺序 + `Difficulty <= ActiveDifficulty` 过滤 + 同任务多目标同标 + Face 秘密收集全标（紫色） |
| Ion Fury 雷达 Mod v1.0.0 | EDuke32 / BUILD 原生（x64） | CON 模块 `fury.exe -mx ifradar.con`，不注入 | 最近敌人 + 秘密固定队列单游标 + 钥匙卡颜色阶段机（`got_access` 位 + 同色 OFF 开关） |

> 说明：references 中出现的 `C:\Users\GUGU\...`、`C:\Agent64ModTest\...` 等路径是作者本机的工作目录示例，换机器时按对应结构查找即可。

## 许可

[GNU General Public License v3.0](LICENSE)。