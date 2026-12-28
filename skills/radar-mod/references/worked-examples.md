# 五个已交付雷达 Mod 速查

写新 Mod 时先看对应路线这一行，再去读该目录的 `src\*.cs`（CON 路线读 `src\ifradar.con` 与 `references\eduke32-con.md`）抄骨架（IMGUI、投影、DPI、配置、开关逻辑都可直接复用）。

## 目录
- [对照表](#对照表)
- [CULTIC 雷达Mod](#cultic-雷达mod)
- [DUSK 雷达Mod](#dusk-雷达mod)
- [Quake Enhanced 雷达Mod](#quake-enhanced-雷达mod)
- [Agent 64 雷达Mod](#agent-64-雷达mod)
- [Ion Fury 雷达Mod（CON）](#ion-fury-雷达modcon)

## 对照表

| 项目 | CULTIC | DUSK | Quake Enhanced | Agent 64 | Ion Fury |
| --- | --- | --- | --- | --- | --- |
| 运行时 | Unity Mono + Harmony | Unity Mono | Kex 原生 | Unity 2020.3.49f1 IL2CPP | EDuke32 / BUILD 原生（`fury.exe` x64） |
| 加载方式 | BepInEx 5.4.23.6 | BepInEx 5.4.23.6 | 无（外部 WinForms 只读） | BepInEx 6.0.0-be.794 IL2CPP | `fury.exe -mx "<path>\ifradar.con"`，不注入 |
| 产物 | `CulticRadar.dll` | `DuskNearestGuide.dll` ×2 | `QuakeRadar.exe` | `Agent64Radar.dll` | `ifradar.con`（`src`/`bin` 单文件） |
| HUD | IMGUI 菱形+箭头+摘要+避让 | IMGUI 菱形+箭头+摘要+避让 | GDI+ 透明覆盖层 | IMGUI 方块+方向环+TASK行+圆形雷达 | CON 原生 HUD：左上三行 + 顶部居中方向标记 |
| 顺序模型 | 最近+优先级（非严格） | 秘密固定队列 + 钥匙阶段表 | 秘密固定队列 + 钥匙阶段表 | ObjectiveSet 顺序 + 难度过滤 + 多目标同标；Face 全标 | 最近敌人 + 秘密固定队列 + 钥匙卡颜色阶段机 |
| 游戏目录 | `G:\CULTIC` | `G:\DUSK HD`、`G:\DUSK HD\DLC\DUSK HD` | `F:\Quake - Enhanced\rerelease\quake_x64_steam.exe` | `G:\Agent 64 - Spies Never Die` | `G:\Ion Fury\fury.exe`（Aftershock 2.0.1.9） |
| 交付目录 | `C:\Users\GUGU\Documents\CE\CULTIC 雷达Mod` | `...\CE\DUSK 雷达Mod` | `...\CE\Quake 雷达Mod` | `...\CE\Agent 64 雷达Mod` | `...\CE\Ion Fury 雷达Mod` |
| 源码 | `src\CulticRadar.cs` | `src\DuskGuide.cs` | `src\QuakeRadar.cs` | `src\Agent64Radar.cs` | `src\ifradar.con`（纯文本 CON） |

## CULTIC 雷达Mod

- 版本 v1.3.0；关键类：`scrEnemy`（`isDead/hp`）、`scrSecretZone.isFound`、`scrDoor`（`isLocked/isOpen/keyID/canInteract/doorBlocker`）、`scrKeypad`、`scrPickup`（`canPickup/equipmentID`）、`scrPlaceable`、`scrE1M3CrankBox/scrE1M3GearBox/scrE1M5Plunger/scrE1M7Generator/scrE1M9ValveStand/scrE2M2RollingDoorPanel/scrE2M3Drawbridge/scrE2M4ChemicalValve/scrE2M9TrainTrackKeySlot/scrE2M10FuseBox/scrE2M12ElevatorKeypad`。
- 玩家装备：`gc.gamePlayers[gc.localPlayerID].playerEquipment` 里 `keyID > 0`。
- 不纳入：`scrE2M3Plunger`（`checkForKey()` 未调用，`keyID` 废弃，真实依赖是 `explosives` 上的 `scrPlaceable`，纳入会误报）；`keyID==99` 事件锁门不引导。
- 进入方式：Harmony postfix `scrPlayerControl.Update` → 创建 `DontDestroyOnLoad` 的 `CulticRadarOverlay : MonoBehaviour` 画 OnGUI。
- 高 DPI：`96f / Screen.dpi`（本机 Screen=3840×2160, dpi=144 → 2560×1440）。
- F8：`GetAsyncKeyState` + `Application.isFocused`。
- 测试：游戏自带开发者控制台 `testkeys` 发钥匙；直接加载 E1M3/E1M7/E2M2/E2M3/E2M4/E2M9 统计扫描计数。

## DUSK 雷达Mod

- 版本 v1.1.0；经典版 `bin\classic\DuskNearestGuide.dll` + HD 版 `bin\hd\DuskNearestGuide.dll`（两份 Unity 版本不同，分别编译）。
- 数据：`SecretTag`、`RedKeyTag/BlueKeyTag/YellowKeyTag`、`ButtonScript.buttonstate`、`WeaponAnimator.SelectionScript.haveredkey/havebluekey/haveyellowkey`。
- 顺序：秘密按出生点距离固定队列（新秘密追加队尾）；钥匙→锁按 29 关颜色顺序表（`GetKeyPlanForKey`，未列出关卡按最近钥匙到出生点距离推断；E1M6-2 实测 B→R，与攻略不符）。
- SDK 结论：`G:\DUSK HD\SDK` 不能加载脚本（`NewBlood.dll` 无动态加载入口）→ 走 BepInEx 5；`sdk\description.xml` 仅元数据占位。
- 验证：`DuskTestHarness`（godmode、`-duskseqtest`、`-duskhold rby`、`-duskfreeze`）；29 关导出 `levels.json`。

## Quake Enhanced 雷达Mod

- 版本 v1.0.0；外部只读覆盖层，不注入。
- RVA：玩家 origin 指针槽 `0x16BC1E0`（`playerBase = originPtr - 0x28`）、地图名缓冲 `0x168C500`；progs `stride = entityfields*4 + 0xDC`。
- 秘密 `message == "$qc_found_secret"` + `solid==1 && think==0`；钥匙 `items & 0x20000`（银）/ `0x40000`（金）；门 `solid==4` 带钥匙位 或 `solid==1` 的 `trigger_usekey`。
- 颜色顺序表（id1 9 关强制）写在 `ForcedKeyOrder()`；其余按出生点距离推断。
- 隐藏条件：非前台 / 最小化 / 死亡；托盘图标；单实例互斥；重启进程重附着。
- 高 DPI：manifest Per-Monitor V2；客户区 1024×768 @150% 实机验证。
- 测试：写 `items` 钥匙位、移动玩家到触发体积验证 `trigger_usekey`（`solid` 1→0 被移除）。

## Agent 64 雷达Mod

- 版本 v1.1.0（v1.0.0 为敌人 + 任务目标；v1.1.0 加 Face 秘密收集）；`BepInEx 6.0.0-be.794`；`Agent64Radar.dll`；Unity 2020.3.49f1 IL2CPP。
- 关键类/字段：
  - 玩家：`Agent` 组件（`FindObjectsOfType<Agent>(true)` 里 active 的）；敌人：名字前缀 `"Enemy ("` 且 `activeInHierarchy`（Penthouse 56 个，52 个激活）。
  - 目标触发器：类名 `\u2006\u2057`（`Unesc("_2006_2057")`），`ObjectiveNumber @0x40`（int）、`done @0x54`（bool）。
  - 秘密收集 Face：根物体 `"Face"`，挂 MonoBehaviour，**真实 il2cpp 类名 2 个不可见 Unicode 字符**（interop 名 `MonoBehaviour1PublicVoFa…` ≠ 真实类名，`clsf` 找不到）；唯一特征方法 `FaceDestroy(EventProperties)` → 雷达按方法名认类（见 `engine-recipes.md` 同名小节）。每关 1 个，Penthouse 坐标 `(81.0, 2.9, -83.2)`。
  - 任务：`MonoBehaviourPublicBoGaObDoTiInBoLi1CaUnique.prop_Mission_0` → `ObjectiveSet`（`ObjectiveText / Difficulty / Accomplished / Failed / OnlyIfAllOthersAccomplished`）。
- 规则：
  - 任务：`Difficulty <= ActiveDifficulty`；取第一个未完成有效任务；`OnlyIfAllOthersAccomplished` 等全部完成；同 `ObjectiveNumber` 的触发器全标；`TASK n/m` 的 m 是有效任务数；完成显示 `ALL TASKS COMPLETE`。
  - Face：紫色 `FACE xx m` 标记 + 雷达紫点，配置 `MarkSecrets`（默认 true）；每关一组全部同时标（不是顺序队列）；`_faces[i] == null`（被射击/拾取销毁）→ 0.25 s 节流 tick 置 `_scanNeeded = true` 重扫；Probe `destroy Face` 实测销毁后标记与紫点消失（截图 05/06）。
- 秘密定位过程（反汇编搜不到时复用）：`TranslationFile.tsv` 里 `UI/Contracts/Synopsis → A mysterious hidden Face has been spotted in {0}.`、`Face/Face_found`；存档字段叫 `StageData.Figurine` 不叫 Secret；反射 interop `Assembly-CSharp.dll` 找含 `Face` 的方法 → `FaceDestroy`；Probe `classes` 看到 317 个类里有个 2 字符名，`hasm FaceDestroy` 命中 1 个实例 active、path=`Face`。`find face` 不可用（命中 12667 个 `polySurface`）。
- Penthouse 数据：obj0 两门锁 (30.8,0.2,-105.3)/(30.8,3.1,-105.3)、obj1 (50.3,9.7,-90.5)、obj2 (83.3,18.0,-117.2)、obj3 (55.5,-6.0,-219.7)；diff 0,0,1,0 → 难度 0 时 3 个任务，难度 2 时 4 个。
- 14 关三档任务数表在 `Agent 64 雷达Mod\README.md`；各关 Objective 清单在 `G:\Agent 64 - Spies Never Die\BepInEx\probe_dump.txt`（Campaign 段）。
- 高 DPI：`GetDpiForSystem()` → `k=96/dpi`；`HudScaleOverride` 覆盖。
- 性能修复：见 `hud-implementation.md` 性能清单。
- 工具：Cpp2IL `C:\Agent64ModTest\cpp2il\Cpp2IL.exe`；ilspycmd `...\workspace\tools\ilspy-win\tools\any\win-x64\ilspycmd.exe`；Probe `C:\Agent64ModTest\probe\`（`probe_cmd.txt` 命令文件）。
- 未能验证：菜单流程、敌人死亡判定、F8 物理按键、其他关卡（`snd_elevator` 直接加载会回 Select Profile）、Face 在其他关卡的坐标（只实测 Penthouse 一处）。

## Ion Fury 雷达Mod（CON）

- 版本 v1.0.0；单文件 `ifradar.con`（约 25.7 KB，`src` 与 `bin` 同内容），`-mx` 加载，不改 `fury.grp`/`fury.exe`；源码在 `C:\Users\GUGU\Documents\CE\Ion Fury 雷达Mod\src\ifradar.con`（GitHub `ion-fury-radar-and-trainer`）。
- 数据：玩家 `player[].posx/posy/ang/got_access/max_secret_rooms`；敌人 `tiledata[picnum].gameflags & 32` 且 `sprite.extra > 0`，遍历 `STAT_ACTOR`/`STAT_ZOMBIEACTOR`；秘密 `A_SECRET`（`pal!=9`）或 `se_lotag==32767`，按出生点距离排固定队列（`IFR_MAX_SEC=256`）；钥匙卡 `I_ACCESSCARD` + `pal`（`PAL_KEYCARD_1..4` 蓝/红/黄/紫）与 `got_access` 位 1/2/4/8；门禁 `A_ACCESSCARDSWITCH_OFF/SPAWN`、`A_ACCESSCARDSWITCH2_OFF` 按 `pal` 分色。
- 事件：`EVENT_PREWORLD` / `EVENT_LOADGAME` 置 `ifr_pending`；首个 `EVENT_WORLD` 调 `ifr_scan`（全量扫），之后每 6 tics 调 `ifr_update`；`EVENT_DISPLAYREST` 在 `player[].gm MODE_GAME` 时画 HUD。
- HUD：左上三行 `ENEMY`（红）/`SECRET n/总数`（黄）/`KEY|LOCK 颜色名`（白 + 彩色卡名），顶部居中 `E/S/K/L` 方向标记；quote 颜色 `^15` 红、`^62` 蓝、`^90` 黄、`^87` 紫、`^92` 白、`^80` 灰；`hudx_orientation 16`、`DrawText640x480Screen_WithShadow`，左对齐 scale 49152、居中标记 `txtflags 2` scale 40960。
- 距离/方向：2D 距离 `/400` 取整米；角度 `rel=(getangle(dx,dy)-player[].ang)` 归一到 `[-1024,1024]`，`abs(rel)*45/256` 得度数，`<=24` AHEAD、`>=985` BEHIND。
- F8：`settings.cfg` 写 `bind "F8" "gamefunc_Center_View"`（备份 `.before_ifradar.bak`），轮询 `INPUT_CENTER_VIEW` 上升沿切换 `ifr_enabled`；副作用是纵向视角回正、小键盘 5 也切换；测试注入需长按 160ms。
- 踩过的坑：变量声明放在 `defstate` 后 → `Incompatible modifications detected` 弹窗（全部移到顶部解决）；`-v 0` 粘连写 → `Map E4L64 not defined!`；`-mx` 路径带空格不加引号解析失败；`EVENT_PROCESSINPUT` 的 `input.bits` 与 `getinput[].bits` 双路径，最终以 `EVENT_WORLD`/`EVENT_DISPLAYREST` 轮询为准；`ifr_debug` 交付前关闭。
- 已验证（Wasted Potential 开场）：`fury.log` 显示 `CON| Including`/`Compiled`；`DBG S0/7 M7 K1 C60`（7 秘密 = `max_secret_rooms`、1 黄开关、60 敌人）；`ENEMY 6m R149`、`SECRET 1/7 4m R116`、`KEY YELLOW 49m R85`；敌人死亡 `C60→C59`；F8 隐藏/恢复截图；正式版无 `DBG`。
- 未验证：拾卡→LOCK→开门推进、秘密逐个发现推进、多色关卡换色、其他关卡/读档、当前近敌被击杀后的即时切换截图、`/400` 距离与官方标尺核对、mega secret 不计入规则的实际关卡验证。