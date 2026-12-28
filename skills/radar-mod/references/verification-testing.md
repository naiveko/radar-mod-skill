# 实机验证与测试

## 目录
- [前提：你不能假装在玩](#前提你不能假装在玩)
- [入门方案：临时 Probe / Harness 插件](#入门方案临时-probe--harness-插件)
- [改字段推进状态](#改字段推进状态)
- [截图与日志核对](#截图与日志核对)
- [验证清单与 README 写法](#验证清单与-readme-写法)
- [收尾](#收尾)

## 前提：你不能假装在玩

- 合成键鼠（`keybd_event` / `PostMessage` / `SendKeys` / `mouse_event`）对不少游戏无效；桌面 GUI 自动化工具可能超时。**不要把它当成唯一入口**，直接上测试插件。
- 游戏菜单流程走不通时，用 `SceneManager.LoadScene("<任务场景名>")` 直接进关（Agent 64 用 `snd_apartments` 就是 Penthouse 任务，可绕过标题菜单）。
- 直接加载场景的副作用要写在 README：例如标题菜单的 “Press Any Key” 覆盖层会残留、`ActiveDifficulty` 为默认值、拿不到菜单里设置的难度。

## 入门方案：临时 Probe / Harness 插件

写一个**只用于测试、不随交付**的第二个 BepInEx 插件（`Agent64Probe.dll`、`DuskTestHarness.dll`），自动加载、命令驱动：

- 命令文件机制（Agent 64）：每 0.25 秒轮询 `BepInEx\probe_cmd.txt`，读完执行并清空，结果追加到 `BepInEx\probe_result.txt`。
- 常用命令：
  - `scene <name>`：`SceneManager.LoadScene(name)`（如 `snd_apartments`）
  - `dump`：导出 Mission/ObjectiveSet 等关键对象到 `probe_dump.txt`
  - `objs <类名> [limit=N]`：列出某类 MonoBehaviour / 对象及其字段
  - `scall <类> <方法> [args]` / `invoke <路径> <方法>` / `sfld <类> <字段>`：调静态方法、读静态字段
  - `setacc <idx> <0|1>`、`setaccall <n> <0|1>`：改 `ObjectiveSet[i].Accomplished`
  - `setdiff <int>`：改 `Mission.ActiveDifficulty`
  - `classes [limit]`：枚举场景内全部 MonoBehaviour 的 il2cpp 真实类名与数量（Agent 64：317 类 / 71436 实例；能看到 0–3 字符的不可见 Unicode 混淆名）
  - `hasm <方法名>`：找带该方法的类 → 类名、实例数、active、对象路径（`hasm FaceDestroy` → 1 个实例 active、path=`Face`；找被混淆类/秘密对象用）
  - `destroy <路径>`：`Object.Destroy` 指定对象，测“销毁后标记/雷达点消失”（`destroy Face`）
  - `children` / `clickpath` / `find`：查 UI 层级（菜单自动化用）。`find` 按名字找对象容易被海量同名物体淹没（`find face` 命中 12667 个 `polySurface`），改用 `hasm`。
- 坑：`probe_cmd.txt` 里残留 `quit` 会让新启动的游戏一读到就退出 → 启动前先把它写空；写入偶发丢命令，等 3–4 秒再读 `probe_result.txt`。
- DUSK Harness：自动加载指定关卡、每帧 `PlayerHealthManagement.godmode = true` 防止截图带受击遮罩、`-duskfreeze` 冻结 AI、`-duskseqtest` 依次禁用秘密/发钥匙/开门，`-duskhold rby` 让三色全持有。
- Quake 路线无注入，改用外部测试脚本：向进程写 `items` 钥匙位、把玩家 `origin` 移到触发体积内验证 `trigger_usekey`。
- EDuke32 CON 路线不需要 Probe 插件：在源码里保留调试 `DBG` 行（`ifr_debug=1`）核对扫描计数，游戏目录 `fury.log` 看 `CON| Including: ...` / `CON| Compiled <N> bytes`；测试启动 `fury.exe -nosetup -nologo -v 0 -l 0 -s 2 -mx "<绝对路径>\ifradar.con"`（参数值分开写、路径加引号）。截 HUD 用窗口截图；F8 用 `keybd_event` 长按 160ms（短按会被轮询漏掉），并核对 `%APPDATA%\Ion Fury\settings.cfg` 的 F8 行与 `.before_ifradar.bak` 备份；交付前把 `ifr_debug` 改回 0 重启确认无 `DBG`。
- 运行流程（以 PowerShell 为例）：杀旧进程 → 复制 DLL 到 `plugins` → `$env:__COMPAT_LAYER='RunAsInvoker'` 后启动 → 轮询 `LogOutput.log` 直到 `Chainloader startup complete` → 写 `probe_cmd.txt` → 等（过场动画可能要 30–45 秒）→ 截图。

## 改字段推进状态

- 验证“顺序切换”最直接的办法：调 `setacc 0 1`（完成第 1 个任务）看雷达是否切到 `TASK 2/4`；再 `setacc 1 1` …最后 `ALL TASKS COMPLETE`。
- 验证“难度过滤”：`setaccall 4 0` 清空完成状态 + `setdiff 0` 把难度降为 0 → 确认 `TASK n/3`（有效任务从 4 变 3），并且跳过了 `Difficulty=1` 的任务。
- 每次动作后等 0.3~1 秒再读 `LogOutput.log` 里的 `[Radar] current objective: idx=… pos=… text='…' activeDifficulty=…` 行确认状态变化，并截图确认 HUD 文字。
- 修改字段后记得把内存复原（或重启游戏），避免影响后续截图。

## 截图与日志核对

- 截窗口图脚本示例（`shot.ps1 -Out <jpg> -MaxW 1280`）：用 `GetWindowRect` + `PrintWindow`/`CopyFromScreen` 截当前窗口并缩放；不改游戏分辨率。
- 日志里应能 grep 到：`[Radar] loaded`、`[Radar] trigger fields: ...`、`[Radar] scan: player=... cam=... enemies=N triggers=K | trig#obj=... pos=...`、`[Radar] current objective: ...`、`[Radar] OnGUI first: ... k=...`；秘密收集：`[Radar] face class detected by method FaceDestroy (name length 2)`、`[Radar] scan: ... faces=1 faceCls=found ... face pos=(81.0,2.9,-83.2) act=1`。
- 截图命名放 `screenshots\`：`01_gameplay_task1.png`、`02_task2_...png`、`03_...png`、`04_offscreen_arrow.png`。
- 检查点时注意：若截图里出现旧尺寸/旧字号的 HUD，说明看的是旧图（核对文件时间）。

## 验证清单与 README 写法

README 里写 **「实机验证记录」表格**：项目 / 方法 / 结果。至少覆盖：

| 项目 | 说明 |
| --- | --- |
| 插件加载 / 扫描 | 玩家、相机、敌人数、触发器数、字段偏移日志；CON 路线看 `fury.log` 的 `CON| Including`/`Compiled` 与 `DBG` 计数（秘密总数与 `max_secret_rooms` 对齐） |
| 最近敌人 | 红标 `ENEMY xx m` 位置正确 |
| 多目标同标 | 同一任务 2+ 个触发器 → 同时出 2+ 个黄标 |
| 顺序推进 | 逐个 `setacc` → TASK 1/4 → 2/4 → 3/4 → ALL TASKS COMPLETE |
| 难度过滤（如适用） | `setdiff 0` 后 `TASK n/3`、跳过 diff=1 的任务 |
| 离屏方向 | 转身 180° 后方向环/箭头方位正确 |
| 高 DPI | 日志 k 值 + 截图位置比对 |
| 秘密收集（如适用） | 标记位置/颜色正确（Agent 64：紫色 `FACE xx m` + 雷达紫点）；Probe `destroy` 后标记与雷达点消失（截图 05/06） |
| 开关 | 能自动化就测，不能就写“未验证 F8 物理按键” |
| 性能 | 优化前/后的扫描频率与是否周期性卡顿 |

**「未验证与已知限制」要诚实列**（Agent 64 的例子）：
- 难度过滤与顺序规则是“直接加载场景 + 改字段”验证的，没有通过游戏菜单正常开始任务走完整流程；
- 敌人存活只按 `activeInHierarchy`，未找到血量字段，未实机验证敌人死亡后的行为；
- F8 物理按键未自动化验证；过场动画期间 HUD 仍显示；HUD 文本为英文；
- 其他关卡未逐一验证（试过 `snd_elevator` 直接加载会回到 Select Profile 菜单 → 该场景不能脱离任务上下文加载）。
- 秘密收集 Face 只在 Penthouse 验证了 1 个（销毁前后），其他关卡位置未逐一核对。

## 收尾

1. 杀进程，从 `BepInEx\plugins\` 删除 Probe/Harness DLL（**不能进 zip**），只留正式插件。
2. `Get-ChildItem BepInEx\plugins` 核对；hash 核对正式 DLL 与交付目录 `bin\` 一致。
3. 测试产生的临时文件（`probe_cmd.txt`、`probe_result.txt`、`probe_dump.txt`）留在 BepInEx 目录不影响游戏，可在 README 说明；不要打包。