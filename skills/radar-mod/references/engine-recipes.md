# 四条路线的实现配方

## 目录
- [通用侦察清单](#通用侦察清单)
- [路线 A：Unity Mono + BepInEx 5](#路线-aunity-mono--bepinex-5)
- [路线 B：Unity IL2CPP + BepInEx 6](#路线-bunity-il2cpp--bepinex-6)
- [路线 C：原生引擎外部只读覆盖层](#路线-c原生引擎外部只读覆盖层)
- [路线 D：EDuke32 / BUILD 引擎 CON 模块](#路线-deduke32--build-引擎-con-模块)
- [编译脚本要点](#编译脚本要点)

## 通用侦察清单

开工先记下：exe 完整路径与模块名、PE 位数、Unity 版本（`<游戏>_Data\globalgamemanagers` 或 `Player.log` 首行）、Managed 还是 IL2CPP、窗口尺寸与实际屏幕缩放、进程权限、已装 BepInEx 与否。

- **RUNASADMIN 兼容性标记**：exe 的 AppCompatFlags 带 RUNASADMIN 时，自动化里用 `$env:__COMPAT_LAYER = 'RunAsInvoker'` 再 `Start-Process` 可普通权限启动；否则读内存/注入会被拒或每次都弹 UAC。
- **验证插件是否在跑**：看 `BepInEx\LogOutput.log`，等 `Chainloader startup complete` 之后再做操作。
- **不要在游戏运行时替换 DLL**（文件被占用）；先 `Stop-Process -Name "<进程名>*" -Force`。

## 路线 A：Unity Mono + BepInEx 5

**反编译**：`<游戏>_Data\Managed\Assembly-CSharp.dll` 用 ilspycmd 或 dnSpy 直接出可读 C#，类名、字段、方法都正常可读。

**安装**：BepInEx 5.4.23.6 x64 → 游戏根目录放 `winhttp.dll`、`doorstop_config.ini`、`BepInEx\`。

**插件骨架**：

```csharp
[BepInPlugin("com.gugu.<game>.radar", "<Game> Radar", "1.0.0")]
public class RadarPlugin : BaseUnityPlugin
{
    // Config.Bind("General", "Enabled", true, "...");
    // Update(): 调逻辑；OnGUI(): 画标记；Config.Save() 写回开关
}
```

- CULTIC 的坑：启动阶段会把 `BepInEx_Manager` 销毁，导致普通 `BaseUnityPlugin.Update/OnGUI` 不再执行。解决：`Awake` 里用 Harmony 给 `scrPlayerControl.Update` 加 postfix，首次进关时创建独立的 `Overlay : MonoBehaviour` 并 `DontDestroyOnLoad`，由 Overlay 的 `OnGUI` 画。早期把 Overlay 挂在玩家对象上，暂停恢复后停止绘制——必须独立常驻对象。
- CULTIC 键位：Unity 旧输入系统不可靠时用 `user32!GetAsyncKeyState` + `Application.isFocused` 判 F8。
- DUSK：普通 `BaseUnityPlugin` 即可；经典版与 HD 版是两份 Unity 版本（2018.2 / 2018.4）不同 exe，要分别编译两份 DLL（`bin\classic`、`bin\hd`），引用各自 `Managed` 下的 UnityEngine 程序集。
- 暂停/菜单隐藏：`Time.timeScale <= 0` 或游戏自己的暂停标志。

**数据读取**：直接拿组件字段。例：
- DUSK：`PlayerHealthManagement.godmode`（测试用）、`SecretTag`、`RedKeyTag/BlueKeyTag/YellowKeyTag`、`ButtonScript.buttonstate`、`WeaponAnimator.SelectionScript.haveredkey/havebluekey/haveyellowkey`。
- CULTIC：`scrEnemy`（`isDead/hp`）、`scrSecretZone.isFound`、`scrDoor`（`isLocked/isOpen/keyID/canInteract`）、`scrKeypad`、`scrPickup`、`scrPlaceable` 及 `scrE1M3CrankBox` 等机关类；玩家钥匙从 `gc.gamePlayers[gc.localPlayerID].playerEquipment` 里 `keyID > 0` 的装备收集。

## 路线 B：Unity IL2CPP + BepInEx 6

以 Agent 64（Unity 2020.3.49f1，IL2CPP x64）为准。

**BepInEx 6.0.0-be.794（IL2CPP win-x64）** 安装文件：`winhttp.dll`、`doorstop_config.ini`（`target_assembly = BepInEx\core\BepInEx.Unity.IL2CPP.dll`、`coreclr_path = dotnet\coreclr.dll`、`corlib_dir = dotnet`）、`.doorstop_version`、`dotnet\`、`BepInEx\core\`。
- 首次启动生成 `BepInEx\interop\`（约 85 MB，1–2 分钟；打包时排除）。
- `BepInEx\config\BepInEx.cfg` 把 `[Logging.Console] Enabled = false`（本机 `AllocConsole` 失败导致启动异常）。

**反编译**：
1. Il2CppDumper 自动模式可能失败，不用死磕。
2. Cpp2IL：`Cpp2IL.exe --just-give-me-dlls-asap-dammit --output-root <out>` 产出带 IL 的 `Assembly-CSharp.dll`。
3. ilspycmd `-p` 整包导出（Agent 64 为 2537 个文件，大量方法 `AnalysisFailedException`——不要试图把每个方法看懂，靠运行时探针确认字段就行）。

**插件骨架**：

```csharp
[BepInPlugin("com.gugu.<game>.radar", "<Game> Radar", "1.0.0")]
public class RadarPlugin : BasePlugin            // BepInEx.Unity.IL2CPP.BasePlugin
{
    public override void Load() { RadarBehaviour.InitConfig(Config); AddComponent<RadarBehaviour>(); }
}
public class RadarBehaviour : MonoBehaviour
{
    public RadarBehaviour(IntPtr ptr) : base(ptr) { }   // IL2CPP 必须有这个构造
    public void Start() { }
    public void Update() { }
    public void OnGUI() { }
}
```

**混淆名与裸内存读取**（Agent 64 的核心手法）：

```csharp
// 混淆名在源码里是 _XXXX 转义：Unesc("_2006_2057") -> "\u2006\u2057"
private static string Unesc(string s) { /* _XXXX -> (char)0xXXXX */ }

IntPtr k = mb.ObjectClass;                                  // MonoBehaviour 的 il2cpp class
string cn = IL2CPP.il2cpp_class_get_name_(k);
if (cn != TriggerCls) continue;                             // 按类名匹配组件
var f = IL2CPP.il2cpp_class_get_field_from_name(k, FObjNum); // 运行时拿字段偏移
int off = (int)IL2CPP.il2cpp_field_get_offset(f);
unsafe { byte* p = (byte*)mb.Pointer; int v = *(int*)(p + off); }  // 直接读裸内存
```

- 要在 `csproj`/csc 里开 `-unsafe`。
- 静态单例：`MonoBehaviourPublicBoGaObDoTiInBoLi1CaUnique.prop_Mission_0`（`MonoBehaviour*` 类型的静态属性），取 `ms.ObjectiveSet`（`Il2CppSystem.Collections.Generic.List<Objective>`）再读 `o.Difficulty / o.Accomplished / o.Failed / o.OnlyIfAllOthersAccomplished / o.ObjectiveText`。
- 场景对象：`UnityEngine.Object.FindObjectsOfType<Transform>(true)` / `<MonoBehaviour>(true)` / `<Agent>(true)`；相机 `Camera.main`。
- 场景切换判断用 `SceneManager.GetActiveScene().handle`（int，不分配字符串），不要用 `.name`。
- `Transform.position`、`gameObject.activeInHierarchy` 是 native 调用——少量可以，不要每帧循环几千个。
- 如果 `cn` 是 0–3 字符的不可见 Unicode 名（Agent 64 的 Face 是 2 字符），不要硬编码：见下一节“按方法名识别不可见 Unicode 类名”。

**编译引用**（csc，-nostdlib+）：`BepInEx\core\BepInEx.Core.dll`、`BepInEx.Unity.IL2CPP.dll`、`BepInEx.Unity.Common.dll`、`Il2CppInterop.Runtime.dll`、`Il2CppInterop.Common.dll`、`0Harmony.dll`、`BepInEx\interop\` 下的 `Il2Cppmscorlib.dll`、`Assembly-CSharp.dll`、`UnityEngine.CoreModule.dll`、`UnityEngine.IMGUIModule.dll`、`UnityEngine.InputLegacyModule.dll`、`UnityEngine.TextRenderingModule.dll`，以及 `dotnet\` 下的 `System.Runtime.dll`、`System.Private.CoreLib.dll`、`System.Collections.dll`、`System.Linq.dll`、`netstandard.dll`。
- 编译坑：`-nostdlib+` 同时引用 `dotnet\System.Private.CoreLib.dll` 时，`System.Core` 与它冲突，`HashSet<T>` 等报 **CS0433 二义性** → 改 `List<string>` + `Contains`。
完整可运行模板：`C:\Users\GUGU\Documents\CE\Agent 64 雷达Mod\build.ps1`；测试插件构建：`C:\Agent64ModTest\probe\build_probe.ps1`。

### 按方法名识别不可见 Unicode 类名（Agent 64 的 Face）

症状：反编译 `.cs` 里搜不到秘密收集；本地化表里游戏叫 `Face`（`Face/Face_found`、`UI/Contracts/Synopsis`），但 `StageData.cs` 字段叫 `Figurine`；运行时 `find face` 只命中 12667 个 `polySurface`。真相：对象是根物体 `Face`，挂 MonoBehaviour，真实 il2cpp **类名只有 2 个不可见 Unicode 字符**；interop 类型名是 `MonoBehaviour1PublicVoFaVoevEvVoStVoVoVoUnique` 这种包装名——类名写不进源码、`clsf` 也找不到。

**三步定位法**：

1. **本地化表拿叫法**：`<游戏>\TranslationFile.tsv`、strings 资源等，查 `Face / Secret / Collectible`（存档字段/内部名可能完全不同：`StageData.Figurine`）。
2. **反射 interop 找候选方法名**：PowerShell 加载 `BepInEx\interop\Assembly-CSharp.dll` → `GetTypes()` → `GetMethods()` 过滤名字含关键词的方法（得到 `FaceDestroy(EventProperties)`）。interop 类型名只用于理解结构，运行时**不要**拿它当类名。
3. **运行时按方法名认类**：扫到每个 MonoBehaviour 时遍历 `il2cpp_class_get_methods` 看有没有特征方法；有就缓存**类名字符串**，之后 `cn == _faceClsName` 收集实例。每个类只检查一次（`List<string> _checkedCls`）；场景 317 个类只多一趟遍历，不额外 Find。

```csharp
// 复用扫描 MonoBehaviour 的同一趟循环
if (_faceClsName == null && cn.Length > 0 && !_checkedCls.Contains(cn)) {
    _checkedCls.Add(cn);
    if (ClassHasMethod(k, "FaceDestroy")) {
        _faceClsName = cn;
        LogInfo("[Radar] face class detected by method FaceDestroy (name length " + cn.Length + ")");
    }
}
if (_faceClsName != null && cn == _faceClsName) _faces.Add(mb.transform);

static bool ClassHasMethod(IntPtr klass, string name) {
    IntPtr it = IntPtr.Zero;
    while (true) {
        IntPtr m = IL2CPP.il2cpp_class_get_methods(klass, ref it);
        if (m == IntPtr.Zero) break;
        if ((IL2CPP.il2cpp_method_get_name_(m) ?? "") == name) return true;
    }
    return false;
}
```

配套探针命令（见 `verification-testing.md`）：`classes` 枚举场景内全部 MonoBehaviour 类名与数量（先看有没有 0–3 字符/空白名）、`hasm FaceDestroy` 直接列带该方法的类、实例数、路径、active。

**销毁/拾取后的重扫**：全量扫描只在切场景做一次，但收集物被击毁/拾取后 `Object.Destroy` 让缓存 `Transform` 变 `null`（Unity 伪空）→ 0.25 秒节流 tick 里查 `_faces[i] == null` 就置 `_scanNeeded = true` 重扫；`_scanNeeded` 要能绕开“本场景已扫过”的 handle 判断（否则标记和雷达紫点永远不消失）。

## 路线 C：原生引擎外部只读覆盖层

以 Quake Enhanced（Kex 原生引擎，无 BepInEx 挂点）为准。

- 只 `OpenProcess(PROCESS_VM_READ | PROCESS_QUERY_INFORMATION)` + `ReadProcessMemory`，不注入、不写内存。
- 地址一律 `moduleBase + RVA`，每次附着按当前进程模块基址重算；游戏更新 RVA 变了就在 ini 里改配置项。
- 进程退出后回到等待状态，新进程出现重新附着并重建关卡计划（要有单实例互斥量）。
- 覆盖层：无边框、`TopMost`、鼠标穿透（`WS_EX_TRANSPARENT | WS_EX_LAYERED`）、`TransparencyKey` 透明底的 WinForms 顶层窗口；硬边矩形 + 抗锯齿图形避免紫红描边；托盘图标（双击切换、右键退出）；Per-Monitor V2 DPI 感知（manifest）。

**Quake 数据来源速查**（2026-09-05 Vulkan 版）：

| 用途 | 位置 |
| --- | --- |
| 玩家 origin 指针槽 | RVA `0x16BC1E0`，`playerBase = originPtr - 0x28` |
| 当前地图路径缓冲 | RVA `0x168C500`（`maps/<map>.bsp`） |
| progs.dat | 从游戏目录各 mod 目录的 `*.pak` 中读 `progs.dat`；`version==6`；实体步长 `stride = entityfields*4 + 0xDC`；实体池槽 0 是玩家，按 4096 向下探测可读块 |

实体字段偏移（字节）：`absmin 0x04`、`absmax 0x10`、`solid 0x24`、`origin 0x28`、`velocity 0x40`、`classname 0x70`、`model 0x74`、`mins 0x84`、`maxs 0x90`、`touch 0xA8`、`think 0xB0`、`health 0xC0`、`items 0xE8`（float 位掩码）、`deadflag 0xF4`、`view_ofs 0xF8`、`spawnflags 0x164`、`message 0x18C`。

- 敌人：`solid==3 && health>0 && deadflag==0 && model` 以 `.mdl` 结尾且不是 `progs/v_*` / `progs/player.mdl`。
- 秘密：`message == "$qc_found_secret"` 且 `solid==1 && think==0`，位置取 `mins/maxs` 中心。
- 钥匙：`items & 0x20000` 银、`0x40000` 金。
- 投影：`focal = (W/2) / tan(Fov/2)`（Quake `AngleVectors`，FOV 配置默认 90）；单位换算 `1 unit = 0.0254 m`。
- 隐藏：游戏不在前台 / 最小化 / `health<=0` / `deadflag!=0`。

## 路线 D：EDuke32 / BUILD 引擎 CON 模块

以 Ion Fury: Aftershock 2.0.1.9（`fury.exe` r10514-03a39f4d6，x64）为准。完整踩坑、字段表、HUD/F8 细节见 `references/eduke32-con.md`，这里只给入口配方。

- **加载**：不改游戏文件、不注入 DLL；`fury.exe -mx "<绝对路径>\<name>.con"`，路径带空格必须双引号。测试参数 `-nosetup -nologo -v 0 -l 0 -s 2` 数值要分开写；成功日志在 `fury.log`：`CON| Including: ...`、`CON| Compiled <N> bytes`。
- **模块骨架**：顶部统一放 `define`/`var`/`array` → 再写 `defstate` 子程序 → 最后 `appendevent`。**变量声明若落在 `defstate` 之后，会弹 “Incompatible modifications detected”**。
- **事件**：`EVENT_PREWORLD` / `EVENT_LOADGAME` 只置 `pending`；首个 `EVENT_WORLD` 执行全量 `ifr_scan`，之后每 6 tics 调 `ifr_update`；`EVENT_DISPLAYREST` 在 `player[].gm MODE_GAME` 时用 CON 原生 HUD 画字。
- **核心数据**：`player[].posx/posy/ang/got_access/max_secret_rooms`；`sprite[i].x/y/picnum/pal/extra/statnum`；`tiledata[picnum].gameflags & 32`（敌人）；`getav[i].se_lotag`；`for v sprofstat STAT_ACTOR` / `STAT_ZOMBIEACTOR`。
- **HUD**：`redefinequote` + `qsprintf` 生成文字，`hudx_*` + `ResetText` + `DrawText640x480Screen_WithShadow`；`hudx_orientation 16`，左对齐缩放 49152，居中标记 `hudx_txtflags 2`、缩放 40960。
- **F8**：CON 读不了任意键，复用 `gamefunc_Center_View`：备份并写 `%APPDATA%\Ion Fury\settings.cfg` 的 `bind "F8" "gamefunc_Center_View"`，轮询 `INPUT_CENTER_VIEW` 上升沿切换；副作用是视角回正、小键盘 5 也切换，必须写进 README。
- **模板**：`C:\Users\GUGU\Documents\CE\Ion Fury 雷达Mod\src\ifradar.con`；`build.ps1` 只复制 `src`→`bin` 并打 zip，没有编译步骤。

## 编译脚本要点

- **Roslyn csc 对含空格/中文的路径有缺陷**：先把源码与引用 DLL 复制到无空格临时目录（`$env:TEMP\xxx_build`）再编译。
- `csc` 参数：`-nostdlib+ -nologo -target:library -langversion:latest -optimize+`（IL2CPP 路线加 `-unsafe`）。
- 每份 build.ps1 默认 `-Install` 开关：编译后复制到 `BepInEx\plugins\`。
- 原生 exe 路线用 `C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe`（C# 5）+ WinForms 引用即可，无需第三方运行库。
- 参考实现：`Agent 64 雷达Mod\build.ps1`（IL2CPP）、`DUSK 雷达Mod\build.ps1`（Mono 双版本）、`Quake 雷达Mod\build.ps1`（exe）、`Ion Fury 雷达Mod\build.ps1`（CON 复制 + 打 zip）。