# 路线 D：EDuke32 / BUILD 引擎 CON 模块（Ion Fury 实例）

适用于能通过 `-mx <file.con>` 动态加载 CON 模块的 EDuke32/BUILD 系游戏。Ion Fury: Aftershock 2.0.1.9（GOG，`fury.exe` r10514-03a39f4d6，x64）实测可用。

## 为什么走 CON 而不是覆盖层

- CON 模块直接运行在游戏脚本虚拟机里，能读 `player[]` / `sprite[]` / `tiledata[]` / `actorvar[]`，也能用游戏原生 HUD 绘制 API 画文字；不需要注入 DLL、读进程内存或改 `fury.grp`/`fury.exe`。
- 外部覆盖层拿不到游戏摄像机的投影矩阵与 FOV，只能靠内存扫描反推；EDuke32 游戏有 `-mx` 就优先走 CON。
- CON 的边界也要先认清：没有通用字符串变量、不能直接绑定任意键、不能方便地模拟键鼠；F8 这类开关只能复用游戏已有输入位（见下）。

## 启动、加载与调试

- 加载命令：`fury.exe -mx "<绝对路径>\ifradar.con"`。**路径带空格必须给 `-mx` 后路径加双引号**，bat 里用 `start "" "%GAME%" -mx "%MOD%"`。
- 测试用启动参数：`-nosetup -nologo -v 0 -l 0 -s 2 -mx C:\IonFuryTest\ifradar.con`。`-v`、`-l`、`-s` 与数值必须**分开写**；粘连写法（如 `-v0`）会报 `Map E4L64 not defined!`。正常游玩不需要这些参数。
- 编译/加载日志看游戏目录 `fury.log`：成功时有 `CON| Including: <路径>ifradar.con` 与 `CON| Compiled <N> bytes`；语法错误或变量顺序错误会在日志/弹窗中出现。
- 模块是**追加**到游戏脚本的，不是替换：入口事件用 `appendevent EVENT_* ... endevent`，不要覆盖原事件。
- 交付前把源码里 `var ifr_debug 0` 之类的调试开关关掉；HUD 的 `DBG ...` 行只用于实机核对。

## 开发前必避的 CON 坑

1. **所有 `define` / `var` / `array` 声明放在任何 `defstate` 与 `appendevent` 之前**（文件顶部统一声明）。把全局变量声明插在 `defstate` 之后，本机实测会让游戏启动时弹 **“Incompatible modifications detected”**；把声明全部移到顶部后加载正常。这是本次最容易复发的坑。
2. `defstate <name>` 是子程序：调用写 `state <name>`，结尾 `ends`，没有参数/返回值；结果通过全局变量传递。嵌套 `state` 调用时各子程序会共用同一批全局变量，**外层循环变量和临时变量要分开命名**（例如外层 `ifr_i`/`ifr_t`，被调子程序只动 `ifr_tmp*`/独立结果变量），否则内层把外层游标改掉，排查很痛苦。
3. `array name N GAMEARRAY_INT16` / `GAMEARRAY_INT8` 声明在顶部；读写用 `name[idx]` 与 `setarray name[idx] value`（索引从 0 开始）。数组容量用 `define` 常量，扫描前清零计数器并初始化 `-1` 哨兵。
4. 字符串只能走 quote：`redefinequote <id> <文本>` 定义模板，`qsprintf <dest> <fmt> <args...>` 填入变量（`%ld`、`%s`），绘制时设置 `hudx_quote <id>`。颜色码是 `^` + 十进制调色板号：红 `^15`、蓝 `^62`、黄 `^90`、紫 `^87`、白 `^92`、灰 `^80`。
5. 数值只有整数与定点习惯；距离用 `calchypotenuse`，角度用 `getangle(dx,dy)`（2048 单位一圈）；角度差先 `sub rel player[].ang`，再 `and rel 2047`，最后 `ifg rel 1024 → sub rel 2048` 归一到 `[-1024,1024]`。

## 数据读取速查（Ion Fury）

| 用途 | CON 写法 |
| --- | --- |
| 玩家位置/朝向 | `player[].posx`、`player[].posy`、`player[].ang` |
| 是否在游戏内 | `player[].gm MODE_GAME` |
| 秘密总数 | `player[].max_secret_rooms`（用它核对扫描到的秘密数量） |
| 已有钥匙位 | `player[].got_access` 位：蓝 1、红 2、黄 4、紫 8 |
| 精灵字段 | `sprite[idx].x/y/picnum/pal/extra/statnum` |
| 精灵扩展变量 | `getav[<sprite idx>].se_lotag` |
| 贴图属性 | `tiledata[<picnum>].gameflags`（敌人位 `& 32`） |
| 遍历活跃/待机精灵 | `for <var> sprofstat STAT_ACTOR { ... }` 与 `for <var> sprofstat STAT_ZOMBIEACTOR { ... }` |
| 已移除/已死精灵 | `sprite[idx].statnum == 1024`（`killit` 后引擎移入该 statnum） |
| 当前输入位 | `getinput[].bits <var>` 然后 `and <var> INPUT_CENTER_VIEW` |

判定细节（Ion Fury 版）：

- **敌人**：`tiledata[sprite[i].picnum].gameflags & 32` 且 `sprite[i].extra > 0`；每 6 tics 全量扫 `STAT_ACTOR`/`STAT_ZOMBIEACTOR` 取 2D 最近者。
- **秘密**：`A_SECRET`（`sprite.picnum`）且 `sprite.pal != 9`（`pal==9` 是 mega secret，不计入 `max_secret_rooms` 口径）；另外把 `getav[].se_lotag == 32767` 的秘密物品也算作秘密。全部按出生点距离升序排固定队列，只用一个推进游标 `ifr_sec_cur`；发现条件是 `statnum==1024`、`picnum` 变化、`pal==9` 或 `se_lotag` 改变。
- **钥匙卡**：`sprite.picnum == I_ACCESSCARD`，按 `sprite.pal` 对应 `PAL_KEYCARD_1..4` 分蓝/红/黄/紫；持卡看 `player[].got_access` 位。
- **门禁锁**：`sprite.picnum` 为 `A_ACCESSCARDSWITCH_OFF` / `A_ACCESSCARDSWITCH_SPAWN` / `A_ACCESSCARDSWITCH2_OFF` 之一时，按 `sprite.pal` 分色；持对应卡且场上仍有同色 OFF 开关 → 进入 `LOCK` 阶段并锁定一扇门；同色 OFF 开关全部消失 → 该颜色完成。门禁开关变 ON 后 `picnum` 会变为其他常量，所以必须每次按当前 `picnum` 复核（`statnum` 也可能还是原值）。
- **钥匙顺序**：扫描到的颜色 + 该颜色是否存在卡/开关组成固定颜色队列；按“卡到出生点距离（无卡时用最近开关距离）”升序排序，之后阶段只沿这个队列推进，不按玩家当前位置重选颜色。

## 事件、扫描节奏与 HUD

```con
appendevent EVENT_PREWORLD
    set ifr_pending 1
endevent

appendevent EVENT_LOADGAME
    set ifr_pending 1
endevent

appendevent EVENT_WORLD
    ife ifr_pending 1
    {
        state ifr_scan
        set ifr_pending 0
        set ifr_tick 0
        state ifr_update
    }
    else
    {
        add ifr_tick 1
        ifge ifr_tick 6
        {
            set ifr_tick 0
            state ifr_update
        }
    }
endevent
```

- `EVENT_PREWORLD`（切关）和 `EVENT_LOADGAME`（读档）只置 `pending` 标志并清空旧状态；首个 `EVENT_WORLD` 里执行一次 `ifr_scan`，之后每 6 tics 调一次 `ifr_update`。不要把全图扫描放进 `EVENT_DISPLAYREST` 或每帧执行。
- 扫描时从 `player[].posx/posy` 记录出生点锚点；敌人和当前秘密的实时距离/方向用玩家当前位置重算，顺序队列只由出生点距离决定。
- HUD 在 `EVENT_DISPLAYREST` 里画，先判断 `player[].gm MODE_GAME`（避免菜单/控制台阶段画字）；绘制模板：

```con
defstate ifr_draw_left
    state ResetText
    set hudx_x ifr_dxpx
    set hudx_y ifr_dypx
    set hudx_scale 49152
    set hudx_tilenum STARTALPHANUM
    set hudx_shade 0
    set hudx_pal 0
    set hudx_orientation 16
    set hudx_quote 115
    set hudx_txtflags 0
    state DrawText640x480Screen_WithShadow
ends
```

- 坐标系是 640×480 逻辑像素；左上三行用 `(8,8)`、`(8,28)`、`(8,48)`，缩放 `49152`；顶部方向标记 `hudx_txtflags 2`（水平居中）、缩放 `40960`，x 由相对角度映射到 `255..385` 并 `clamp`，y 与三行对应。
- 顶部方向标记用 `E/S/K/L` 前缀 + 距离；K/L 的颜色随当前钥匙颜色切换；AHEAD/BEHIND 阈值用 `|rel|<=24` 和 `>=985`，其余 `|rel|*45/256` 取整显示 `R/L` 角度。
- 玩家进场/自动存档瞬间可能短暂出现 `ENEMY --` 或旧值，一帧后恢复即可；README 如实写明。

## F8 开关：复用 `Center_View` 的代价

- CON 无法直接绑定/读取任意键。可靠做法是改写 `%APPDATA%\Ion Fury\settings.cfg`，把 F8 绑到游戏已有功能 `gamefunc_Center_View`：先备份 `.before_ifradar.bak`，只替换 `^\s*bind\s+"F8"\s` 这一行，其他键位不动；提供 `-Restore` 恢复备份（无备份时只删 F8 行）。
- 轮询 `getinput[].bits` 的 `INPUT_CENTER_VIEW` 位，用 `ifr_toggle_hold` 做上升沿检测（按住只切一次），切 `ifr_enabled`，并设 90 tics 的提示计时器显示 `RADAR ON/OFF (F8)`。
- **必须在 README 写明副作用**：按 F8 会同时触发 `Center_View` 把纵向视角回正；原小键盘 5（Kpad5）也会切换雷达。
- 自动化测试 F8 时 `keybd_event` 瞬时按下可能因游戏轮询采样而丢失，实测长按 160ms（窗口置前）才稳定触发；这是测试注入的限制，不是玩家按键限制。
- 开关状态只保存在内存里的 `ifr_enabled`，没有独立配置文件；需要持久化就在源码里改默认值（`var ifr_enabled 1`）。

## 交付与验证清单（Ion Fury 实测口径）

- 目录：`src\<Name>.con`（唯一源码，约 25.7 KB）、`bin\<Name>.con`（启动脚本实际加载的副本）、`启动<游戏>雷达.bat`（同目录找 `fury.exe`，否则回退 `G:\Ion Fury\fury.exe`，找不到给提示）、`安装F8按键.bat` + `设置F8按键.ps1`、`screenshots\`、`preview.png`、`build.ps1`、`README.md`、zip（zip 不入 Git 仓库）。
- `build.ps1` 不需要编译 CON：复制 `src` → `bin`，可选 `-Install` 调用 F8 设置，然后用 `System.IO.Compression.ZipFile` 打 zip；zip 根目录包含 `bin\ifradar.con` 与脚本/README。
- README 两个表要写实：
  - 已验证：`fury.log` 显示 `CON| Including` + `CON| Compiled ... bytes`；开局 `DBG` 行核对 `S0/7 M7 K1 C60`（7 个秘密与 `max_secret_rooms` 一致、1 个黄开关、60 存活敌人）；敌人 `ENEMY 6m R149` 随移动更新；敌人死亡 `C60→C59`；F8 隐藏/恢复截图；正式版关闭 `ifr_debug` 无 `DBG`。
  - 未验证：拾卡→LOCK→开门推进、秘密逐个发现推进、多色关卡换色、其他关卡/读档、当前最近敌人死亡后的即时切换截图、`/400` 距离换算与官方标尺核对、mega secret 处理、F8 视角回正副作用已在 README 写明但未作为 bug 修复。
- 临时测试文件（`C:\IonFuryTest\` 下的 `smoke*.con`、截图、日志）不复制进交付目录。

完整可运行实例：`C:\Users\GUGU\Documents\CE\Ion Fury 雷达Mod\src\ifradar.con`（GitHub 仓库 `ion-fury-radar-and-trainer/radar-mod/src/ifradar.con`）。