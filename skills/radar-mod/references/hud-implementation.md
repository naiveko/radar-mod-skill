# HUD 实现与性能

## 目录
- [绘制基础（IMGUI）](#绘制基础imgui)
- [屏幕内标记 / 屏幕外方向指示](#屏幕内标记--屏幕外方向指示)
- [左上摘要行 / 任务行](#左上摘要行--任务行)
- [圆形雷达](#圆形雷达)
- [标签避让与描边](#标签避让与描边)
- [高 DPI 换算](#高-dpi-换算)
- [开关、配置与隐藏条件](#开关配置与隐藏条件)
- [性能清单（必做）](#性能清单必做)
- [EDuke32 CON 原生 HUD（路线 D）](#eduke32-con-原生-hud路线-d)

## 绘制基础（IMGUI）

- Unity 插件内：`MonoBehaviour.OnGUI()` 里用 `GUIStyle` + `GUI.Label` + `GUI.DrawTexture(Rect, Texture2D.whiteTexture)`，`GUI.color` 调色。
- 样式只创建一次（`EnsureGui`：`_style.fontSize = 20; _styleBold.fontSize = 26; fontStyle = Bold`）。
- 中文文本：IMGUI 默认字体没有 CJK 字形 → 要么全英文标签（Agent 64 用 `ENEMY 10m`、`TASK 1/4: Destroy door locks`），要么加载系统字体（CULTIC 用动态 `Microsoft YaHei` 字体）。混用会出现方块字。
- 外部覆盖层：WinForms `OnPaint` + GDI+ 画，或用无背景 `Label`；透明背景用 `TransparencyKey`（硬边矩形+抗锯齿图形，避免紫红描边）。

## 屏幕内标记 / 屏幕外方向指示

```csharp
Vector3 sp = cam.WorldToScreenPoint(world);              // Unity 插件
float gx = sp.x * k, gy = (Screen.height - sp.y) * k;     // k = 高 DPI 系数，见下
bool onScreen = sp.z > 0.05f && gx >= 0 && gx <= cw && gy >= 0 && gy <= ch;
if (onScreen) { /* 方块 size≈20 + 右侧距离文字 "xxm" */ }
else {
    Vector3 lp = cam.transform.InverseTransformPoint(world);
    float ang = Mathf.Atan2(lp.x, lp.z);                  // 水平方位
    float R = Mathf.Min(sw, sh) * 0.36f;
    float px = sw/2 + Mathf.Sin(ang) * R, py = sh/2 - Mathf.Cos(ang) * R;
    // 同色方块/箭头 + 标签
}
```

- 距离 = `Vector3.Distance(player.position, target)`，`Mathf.RoundToInt` 取整 + `"m"`。
- 颜色惯例：红 = 敌人，黄 = 秘密 / 当前任务目标，青绿 = 钥匙/机关；文字带深色描边或底衬（Quake 摘要条带描边底）。
- 外部覆盖层（Quake）没有相机矩阵：用游戏 `AngleVectors` 投影 `focal = (W/2)/tan(Fov/2)`，背后或越界按相机空间 `(dx, -dy)` 画屏幕边缘箭头，距离单位换算（Quake 1 unit = 0.0254 m）。

## 左上摘要行 / 任务行

- 多类目标（CULTIC / DUSK / Quake）：一行摘要 `敌人 3.0m  秘密 12m  钥匙 —`。
- 任务制（Agent 64）：`TASK 1/4: Destroy door locks` 或 `ALL TASKS COMPLETE`；字符串在状态更新时拼好缓存，不在 OnGUI 里拼。
- 文字区域给足宽度（1400+ 逻辑像素）防止被裁。

## 圆形雷达

- 右下角圆心 `(sw - radius - 28, sh - radius - 28)`，半径 110 逻辑像素（4K 150% 实机下清晰）。
- 圆盘：半透明黑 `new Color(0,0,0,0.35f)`，用横向条带拼（`dy += 5f`，`hw = sqrt(r²-dy²)`）；圆环：80 个 5px 小方块绕圈。
- 点：玩家白色居中；红点 = 最近敌人；黄点 = 当前任务目标。
- 映射：`rel = target - player`，取相机水平 `forward`/`right`，`dx = rel·right * k`, `dy = -(rel·forward) * k`，`k = radius / RadarRangeMeters`（默认 60 m）；超出 `radius-7` 的按比例钉在圆边。
- 相机朝向变化时点跟着转（以玩家为中心）。

## 标签避让与描边

- 多个标签重叠时按已放置矩形列表逐个下移/上移（CULTIC/DUSK/Quake 都有 `placedLabels` 类逻辑）——2 个以内可省略。

## 高 DPI 换算

Windows 150% 缩放常见：游戏报 `Screen.width/height = 3840×2160`，实际 IMGUI 画布/截图是 2560×1440。

| 路线 | 换算 |
| --- | --- |
| Unity Mono（CULTIC / DUSK） | `k = Mathf.Clamp(96f / Screen.dpi, 0.35f, 2.5f)`，逻辑宽高 = `Screen.width * k` |
| Unity IL2CPP（Agent 64） | `Screen.dpi` 不可靠时用 `[DllImport("user32.dll")] static extern uint GetDpiForSystem();` → `k = 96f / dpi`（=0.667 @150%），只算一次并缓存 |
| WinForms 外部 | manifest 声明 Per-Monitor V2 DPI 感知，按物理客户区算 |

- 面板坐标全部用逻辑尺寸 `_cw = Screen.width * k`、`_ch = Screen.height * k`；世界→屏幕坐标 `sp.x * k`、`(Screen.height - sp.y) * k`。
- 配置留 `HudScaleOverride`（>0 时强制 k），以防换显示器后不对。
- 校准方法：先画 蓝/红/绿 三个已知位置方块 + 日志打印 `screen / guiCanvas / k`，截窗口图比对位置。
- 日志示例：`[Radar] OnGUI first: screen=2560x1440 guiCanvas=2560x1440 k=0.667 targets=2 ...`（打印的是 `_cw x _ch`）。

## 开关、配置与隐藏条件

- 配置项（BepInEx `Config.Bind` 或 ini）：`Enabled`、`MarkNearestEnemy / ShowEnemies`、`MarkCurrentObjective / ShowKeys / ShowSecrets`、`RadarCircle`、`RadarRangeMeters`、`ToggleKey`（KeyCode 名默认 `F8`）、`HudScaleOverride`、`VerboseLog`。
- F8 切换：`Input.GetKeyDown(_key)`（DUSK/Agent 64 可用；CULTIC 用 `GetAsyncKeyState` + `Application.isFocused`）；切换后 `Cfg.Value = _on; Cfg.Save();`。
- 隐藏时机：暂停菜单（`Time.timeScale <= 0` 或游戏暂停标志）、过场、死亡/重生、外部覆盖层失焦或最小化。恢复后自动显示，不重置顺序状态。

## 性能清单（必做）

真实事故：Agent 64 第一版每 2 秒调一次 `FindObjectsOfType<Transform>(true)` + `<MonoBehaviour>(true)`——该场景有 4714 个根物体 → 每 2 秒一次主线程停顿 + 大量 IL2CPP 包装对象垃圾，玩家反馈“越玩越卡、越来越频繁”。修复要点：

1. **只在切换场景时全量扫描**：`SceneManager.GetActiveScene().handle != _lastHandle` 触发（不要用 `.name`，每帧分配字符串）。扫描结果缓存成 `List<Transform>`（敌人）和触发器列表（带偏移读出的 objNum/done）。
2. 玩家/相机/触发器缺失时每 1 秒重试扫描（`_scanNeeded = _playerTr == null || _cam == null || _triggers.Count == 0`），其余时间不扫。
3. 每帧的“存活”过滤用缓存对象上的 `activeInHierarchy`，不重新 Find。
4. 任务状态（`UpdateObjective`）**节流 0.25 秒**；`TASK x/y: ...` 字符串在节流里拼好缓存。
5. **`OnGUI` 顶部：`var ev = Event.current; if (ev != null && ev.type != EventType.Repaint) return;`** —— IMGUI 每帧会对 Layout 和其他事件也调 OnGUI，不拦就会把整套绘制跑 2 次以上。
6. 常量与字符串缓存：DPI 系数只算一次；敌人距离文字只在取整后数字变化时重建；`new Color(...)` 可在字段里预建 static readonly。
7. 绘制次数适度：圆盘条带步长 5px、圆环 80 段足够（别每帧 200+ 次 DrawTexture 还叠加多次 OnGUI）。
8. `LogInfo` 只在状态变化时打（如 `if (_curIdx != _lastCurLogged) LogInfo(...)`），`VerboseLog` 默认关。
9. **缓存对象被销毁/拾取后要重扫**：`Object.Destroy` 后缓存 `Transform` 变 `null`（Unity 伪空），只在 0.25 s 节流 tick 里扫 `_list[i] == null` → 置 `_scanNeeded = true`，让下一次全量扫描绕开“本场景已扫过”的 handle 判断，否则残留标记/雷达点不消失（Agent 64 v1.1.0 的 Face）。
10. 交付前在 README 写"性能"一节，说明查到的原因和改法；能对比帧率就给对比，没有基准就如实说。

## EDuke32 CON 原生 HUD（路线 D）

CON 路线不使用 IMGUI/WinForms，直接写游戏 `hudx_*` 全局变量并调 `DrawText640x480Screen_WithShadow`（坐标固定 640×480 逻辑像素）。完整说明见 `references/eduke32-con.md`，要点：

- 先 `state ResetText`，再设 `hudx_x`、`hudx_y`、`hudx_scale`（左上 49152 / 顶部标记 40960）、`hudx_tilenum STARTALPHANUM`、`hudx_orientation 16`、`hudx_quote <id>`、`hudx_txtflags`（0 左对齐，2 水平居中），最后 `state DrawText640x480Screen_WithShadow`。
- 文本用 `redefinequote <id> <模板>` + `qsprintf <dest> <fmt> <args...>`（`%ld`/`%s`）；颜色码 `^15` 红、`^62` 蓝、`^90` 黄、`^87` 紫、`^92` 白、`^80` 灰。每次刷新先重定义再 `qsprintf`，不要期望 CON 有字符串变量。
- HUD 画在 `EVENT_DISPLAYREST` 且只在 `player[].gm MODE_GAME` 时绘制；全量扫描放 `EVENT_WORLD` 的 pending 分支，之后每 6 tics 更新一次，不要每帧扫 `sprofstat`。
- 顶部方向标记：x = clamp(320 + rel*95/1024, 255, 385)，`rel` 为 `[-1024,1024]` 的相对角度；三行摘要 y 用 8/28/48，提示行 y=100、显示 90 tics。
- F8 只能复用 `gamefunc_Center_View`（`INPUT_CENTER_VIEW`），副作用是纵向视角回正、小键盘 5 也切换；README 必须写明。