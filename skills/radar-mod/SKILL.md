---
name: radar-mod
description: 为游戏制作或修改 HUD 雷达 / 顺序指引 Mod 时使用（标记距离玩家最近的敌人、按顺序标记当前任务目标 / 钥匙 / 秘密 / 关键地点、多目标同标、屏幕外方向箭头、圆形雷达、F8 开关与配置文件）。覆盖 Unity Mono（BepInEx 5）、Unity IL2CPP（BepInEx 6 + 混淆，含不可见 Unicode 类名按方法名识别）、EDuke32/BUILD CON 模块（-mx 加载，Ion Fury 实例）与原生引擎外部只读覆盖层四条路线，以及顺序判定规则、高 DPI、性能、实机验证与打包交付惯例。当用户说“做雷达 Mod”“HUD 指引”“标记最近敌人/任务目标/钥匙/秘密”“按任务顺序标记”“参考之前的 CULTIC/DUSK/Quake/Agent 64/Ion Fury 雷达 Mod”时触发。
---

# 游戏 HUD 雷达 / 顺序指引 Mod

把已做过的 CULTIC、DUSK、Quake Enhanced、Agent 64、Ion Fury 五个雷达 Mod 的经验固化成流程。先选路线，再按 7 步走，不要一上来写代码。

## 0. 先选路线

| 游戏运行时 | 判断依据 | 路线 |
| --- | --- | --- |
| Unity Mono（Unity ≤ 2021） | `<游戏>_Data\Managed\Assembly-CSharp.dll` 存在，无 `GameAssembly.dll` | BepInEx 5.4.23.6 + `BaseUnityPlugin`（必要时 Harmony） |
| Unity IL2CPP | 有 `GameAssembly.dll` + `*_Data\il2cpp_data\Metadata\global-metadata.dat` | BepInEx 6（be.794 IL2CPP）+ interop + `il2cpp_*` 运行时 API |
| EDuke32 / BUILD 引擎（Ion Fury 等） | 有 `*.con` 脚本，游戏支持 `-mx <file.con>` 动态加载模块 | 路线 D：单文件 CON 模块 `-mx` 加载 + CON 原生 HUD 绘制，不注入 DLL |
| 原生引擎 / 无 Mod 接口（不能加载脚本） | 无 Unity/无 BepInEx 可挂钩，也不能 `-mx` 加载 CON | 路线 C：外部 WinForms 透明覆盖层 + `ReadProcessMemory`（只读，不注入） |

- 先验证“官方 SDK / Mod 接口”是否真的能加载脚本再下结论（DUSK 的 SDK 只看文档像能用，实测 `NewBlood.dll` 没有动态加载入口 → 还是走 BepInEx）。
- EDuke32/BUILD 游戏（Ion Fury 等）先查 `-mx` / CON 模块支持；能加载 CON 就优先走路线 D（直接读 `player[]`/`sprite[]`/`tiledata[]`，比外部覆盖层可靠），配方见 `references/eduke32-con.md`。
- 只读优先：原生游戏不要 `WriteProcessMemory`；Unity 路线也不要改原版游戏文件。
- 若用户其实要的是 CE 修改器 / .CT 表，改用 `cheat-engine-trainer` skill。

## 1. 固定工作流

1. **侦察**：exe 与模块名、Unity 版本、Managed/IL2CPP、是否有 CON 脚本与 `-mx` 加载能力、进程权限（带 RUNASADMIN 兼容性标记时用 `__COMPAT_LAYER=RunAsInvoker` 启动）、显示缩放/DPI、已装 BepInEx 版本。
2. **拿数据**（→ `references/engine-recipes.md`）：反编译拿类、字段、偏移；确定玩家、敌人、目标（触发器/拾取物/门/秘密区）怎么在运行时找到。EDuke32 路线改走 CON：查 `player[]`/`sprite[]`/`tiledata[]`/`actorvar[]`、事件与 `defstate` 子程序，详见 `references/eduke32-con.md`。反编译/关键词搜不到「秘密收集」时：查本地化文本表（如 `TranslationFile.tsv`）拿游戏内叫法 → 反射 interop `Assembly-CSharp.dll` 找含关键词的方法名 → 运行时用**方法名**找被混淆成不可见 Unicode 字符的类（Agent 64 的 Face 就是这么定位的；存档字段却叫 `StageData.Figurine`）。
3. **定规则**（→ `references/ordered-guidance-patterns.md`）：
   - 敌人：按距离取最近且存活的一个。
   - 顺序目标：按游戏自身的任务列表（`ObjectiveSet` 之类）优先；没有就用固定队列 / 关卡顺序表 / 阶段状态机。
   - 隐藏收集物 / 秘密：按固定队列逐个指引，或者有几个标几个（Agent 64 的 Face 每关 1 个 → 全部同时标紫色）；被射击/拾取销毁后缓存 `Transform` 变 null 要触发重扫，标记才消失。
   - 写清楚：当前目标怎么选、何时推进、何时跳过、多目标怎么同标、难度/条件怎么过滤。
4. **写 HUD**（→ `references/hud-implementation.md`）：屏幕内标记 + 距离、屏幕外方向环/边缘箭头、左上摘要或 `TASK n/m` 行、可选右下圆形雷达、F8 开关写回配置、暂停/过场/死亡隐藏、高 DPI 换算。EDuke32 路线用 CON 原生 HUD（`hudx_*` + `DrawText640x480Screen_WithShadow`，不是 IMGUI）。
5. **性能自检**（硬性）：禁止周期性全场景 `FindObjectsOfType`；`OnGUI` 只处理 `EventType.Repaint`；任务状态节流 0.25 秒；字符串只在变化时重建；场景切换用 `Scene.handle` 而不是 `scene.name`。CON 路线只在切关/读档后全量扫描一次，之后按 tic 节流（Ion Fury 每 6 tics）。详情见 hud-implementation.md 与 eduke32-con.md。
6. **实机验证**（→ `references/verification-testing.md`）：写临时 Probe/Harness 插件直接加载关卡、改字段推进状态；EDuke32 看 `fury.log` 的 `CON| Including`/`Compiled` 与临时 HUD `DBG` 行；截图 + 日志逐项核对；README 写「已验证 / 未验证」两表。
7. **打包交付**：按下面目录结构与 README 章节出 zip；从游戏 `plugins` 删除 Probe；确认游戏里只留正式插件。

## 2. 交付目录与 README 惯例

位置：`C:\Users\GUGU\Documents\CE\<游戏名> 雷达Mod\`

```
<游戏名> 雷达Mod\
├── src\<Name>.cs               单文件源码
├── bin\<Name>.dll 或 .exe      编译产物（多版本游戏分 bin\classic、bin\hd 等）
├── screenshots\*.png           实机截图（至少：主界面、顺序切换、离屏指示）
├── build.ps1                   重新编译脚本（-Install 可复制到游戏目录）
├── preview.png                 预览图
├── README.md
└── <游戏名> 雷达Mod vX.Y.Z.zip  可解压到游戏根目录的安装包
```

EDuke32 CON 路线（Ion Fury 实例）：`src\<Name>.con`（单文件源码）+ `bin\<Name>.con`（实际加载副本）+ `启动<游戏>雷达.bat`（`-mx "%MOD%"`）+ `安装F8按键.bat` + `设置F8按键.ps1`（备份/恢复 `settings.cfg`）+ `screenshots\` + `preview.png` + `build.ps1` + `README.md` + zip；详见 `references/eduke32-con.md`。

README 必含章节：功能 / 判定规则（写清数据来源、字段、优先级）/ 安装与卸载 / 配置项表 / 实机验证记录 / 未验证与已知限制 / 重新编译 / 文件结构。

zip 结构：
- **EDuke32 CON（路线 D）**：不注入 DLL、不改游戏数据；`bin\<Name>.con` 放进游戏根目录（或 `radar-mod\` 整目录），`启动<游戏>雷达.bat` 用 `fury.exe -mx "%MOD%"` 加载（路径带空格必须加双引号）；附 `安装F8按键.bat` + `设置F8按键.ps1`（备份并写 `settings.cfg` 的 F8 → `gamefunc_Center_View`）、README、preview、screenshots；`build.ps1` 只复制 `src → bin` 并打 zip，不编译。
- **BepInEx 5（Mono）**：`winhttp.dll`、`doorstop_config.ini`、`BepInEx\core\*`、`BepInEx\config\<插件>.cfg`、`BepInEx\plugins\<Name>.dll`、`README.md`、`preview.png`
- **BepInEx 6（IL2CPP）**：`winhttp.dll`、`doorstop_config.ini`、`.doorstop_version`、`dotnet\`、`BepInEx\core\`、`BepInEx\config\BepInEx.cfg`、`BepInEx\plugins\<Name>.dll`、`README.md`、`preview.png`；**排除**自动生成的 `BepInEx\interop\`（约 85 MB）和 `BepInEx\unity-libs\`；本机 `BepInEx.cfg` 已是 `[Logging.Console] Enabled = false`
- **外部覆盖层**：exe + ini + 启动 bat（普通/管理员）+ README + preview

## 3. 红线

- **推断 ≠ 已验证**：规则是从反编译字段或数据分布推断时，README 必须写明并列入「未验证」。
- **测试插件不交付**：Probe / Harness 验证完从 `BepInEx\plugins\` 删除，zip 里不能有。
- **顺序类不要用“离玩家最近”动态切换**（多钥匙、多门、密集秘密会来回跳，用户明确反馈是干扰）→ 用固定队列 / 阶段状态机 / 游戏任务列表。
- **顺序表要用实际关卡数据导出**（遍历场景对象导出坐标/数量），不要照抄攻略：DUSK E1M6 实测只有红蓝两把，与攻略不符。
- **类名是空白/不可见 Unicode 字符时不要硬编码类名**（源码里写不出来、抄错一个码位就找不到）：用 `il2cpp_class_get_methods` 按特征方法名（如 `FaceDestroy`）认类并缓存类名，每个类只查一次。
- **CON 路线声明顺序**：所有 `define`/`var`/`array` 放文件顶部、任何 `defstate`/`appendevent` 之前；插在 `defstate` 之后会弹 **“Incompatible modifications detected”**。改完先看 `fury.log` 的 `CON| Including` / `Compiled`。
- **CON `-mx` 路径与参数**：`-mx` 后路径带空格必须加双引号；`-v 0`、`-l 0`、`-s 2` 等参数必须分开写（粘连会报 `Map E4L64 not defined!`）；临时 `smoke*.con` 与调试 `DBG` 行不交付。
- **F8 复用 `Center_View` 的副作用必须写进 README**：按 F8 同时把纵向视角回正，原小键盘 5 也会切换；自动化 `keybd_event` 要长按过轮询周期（实测 160ms）。
- 文件操作严格限定在用户给的范围内，不做多余改动；回复直接给结论，不要开场白。

## 4. 参考文件

- `references/engine-recipes.md` — 四条路线的注入/反编译/读数配方，含 BepInEx 5/6 插件骨架、IL2CPP 混淆名处理、原生 RVA/progs 解析、EDuke32 CON 入口与编译脚本要点。
- `references/eduke32-con.md` — 路线 D 完整配方：`-mx` 加载与 `fury.log`、变量/`defstate` 声明顺序坑、`player[]`/`sprite[]`/`tiledata[]`/`actorvar[]` 速查、事件与每 6 tics 节流、CON 原生 HUD/quote 颜色、`Center_View` 复用 F8 的做法与副作用、Ion Fury 验证口径。
- `references/ordered-guidance-patterns.md` — 五类指引模型（最近敌人 / 固定队列 / 阶段状态机 / 任务列表顺序 / 优先级型）与五个 Mod 的规则原文。
- `references/hud-implementation.md` — IMGUI 绘制、高 DPI 换算、字体、标签避让、圆形雷达、开关与配置、隐藏条件、性能清单；含 EDuke32 CON HUD 入口指引。
- `references/verification-testing.md` — Probe/Harness 插件、直接加载场景、改字段推进、截图、验证表模板与诚实报告写法；含 CON 路线 `fury.log`/`DBG`/F8 注入验证。
- `references/worked-examples.md` — 五个已交付 Mod 的速查（路径、关键类/字段/偏移、踩过的坑），写新 Mod 前先读对应路线那一行。