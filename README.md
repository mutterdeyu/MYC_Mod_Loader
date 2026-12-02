# MYC 模组加载器 1.0.0

给 **Mayday Airways Demo**（中文名：求救航班）装模组用。

进游戏后主菜单会多出一个「模组管理器」按钮，点开就能添加、开关、删除模组。

---

# 已停更
## 一、怎么用

### 构建并部署

在 `MYC` 目录下运行：

```powershell
powershell -ExecutionPolicy Bypass -File .\build.ps1
```

这个脚本一次做完三件事：

1. 编译 `MYC.dll`
2. 把注入层（`version.dll` + `doorstop_config.ini`）放到游戏根目录
3. 把 `MYC.dll` 放到 `Mods\`

**之后直接启动游戏就行**，不需要再运行任何 exe。

如果游戏装在别处，加参数：

```powershell
.\build.ps1 -Game "你的游戏目录"
```

### 用完的效果

启动游戏后，主菜单的「开始游戏」和「角色」之间会多一个「模组管理器」：

```
▶ 开始游戏
  模组管理器     ← 新增
  角色
  设置
  退出
```

点它打开管理面板，可以：

- 添加 MOD（选 `.mamod` 文件或文件夹）
- 启用 / 关闭已有模组
- 删除模组

界面语言跟随游戏语言（中文 / English）。

---

## 二、项目结构

```
MYC\
├─ MYC.csproj              项目文件（纯净，所有组件在此）
├─ build.ps1               构建 + 部署脚本
├─ src\                    全部源代码
│   ├─ MYCMod.cs           主入口（MelonMod）
│   ├─ ModManagerMenu.cs   主菜单按钮与面板绘制
│   ├─ PackageStore.cs     模组包扫描/导入/启停
│   ├─ Loc.cs              界面语言
│   └─ NativeDialogs.cs    系统文件选择框
├─ resources\
│   ├─ app.ico             图标
│   └─ inject\             注入层（部署到游戏根目录）
│       ├─ version.dll     doorstop 注入代理
│       ├─ doorstop_config.ini
│       └─ .doorstop_version
├─ locales\                界面语言文件
│   ├─ schinese.json
│   └─ en.json
└─ docs\                   API 与格式规范
    ├─ api-list.json
    └─ api-schema.json
```

**所有代码都在 `MYC\` 一个项目里**，不再分散在多个子项目。

---

## 三、部署后游戏目录的样子

```
Mayday Airways Demo\
├─ MaydayAirways.exe
├─ version.dll                 ← MYC 注入层（必须存在）
├─ doorstop_config.ini         ← 指向 MelonLoader
├─ .doorstop_version
├─ MelonLoader\                ← 模组宿主运行时
├─ Mods\
│  └─ MYC.dll                  ← 加载器本体
└─ UserData\
   └─ MaydayLoader\Loader.log  ← 日志
```

---

## 四、装模组

有两种方式：

### 方式一：游戏内添加

主菜单 →「模组管理器」→「添加 MOD」→ 选 `.mamod` 文件。

### 方式二：手动放

```
Mods\MaydayPkg.<模组id>\
├─ manifest.json          ← 存在表示已启用
└─ Mods\
   └─ 你的模组.dll
```

关闭某个模组：把 `manifest.json` 改名为 `package.disabled.json`。

删除某个模组：把 `manifest.json` 改名为 `package.removed.json`，下次启动自动清理。

### `.mamod` 格式

其实就是一个 ZIP，根目录放 `manifest.json`：

```json
{
  "schemaVersion": 1,
  "id": "my-mod",
  "name": "我的模组",
  "version": "1.0.0"
}
```

限制：

- `id` 必须匹配 `[a-z][a-z0-9-]{2,47}`
- 最多 128 个文件
- 总大小不超过 256 MiB
- 只接受 `Mods\` / `Plugins\` / `UserLibs\` 下的 DLL
- DLL 文件名必须和程序集名一致

---

## 五、日志

出问题时看这个文件：

```
<游戏目录>\UserData\MaydayLoader\Loader.log
```

每次启动会轮转，上一次的存为 `Loader.prev.log`。

---

## 六、常见问题

**问：按钮没出现？**

检查这三样是否都在游戏根目录：

- `version.dll`
- `doorstop_config.ini`
- `MelonLoader\` 目录

然后看 `MelonLoader\Logs\` 下最新的日志，搜 `MYC` 有没有 "2 Mods loaded"。

**问：游戏启动崩溃？**

把 `version.dll` 改名为 `version.dll.bak` 就能恢复原样。

**问：界面语言是英文？**

游戏语言改成中文后重启即可。加载器跟随游戏语言。

**问：我的模组列表里没看到自己？**

加载器自身放在 `Mods\MYC.dll`，列表里会排除 `myc-loader` 这个 id。

---

## 七、技术说明

### 为什么用 MelonLoader

Il2Cpp 游戏里，Unity 的 `MonoBehaviour` 必须在 il2cpp 域初始化后才能创建。自己从零实现这套注入需要处理大量时序问题（试过，卡在 `ClassInjector` 应该调用的时机上）。

MelonLoader 已经把这些解决了，所以 MYC 用它作为**模组宿主**，自己专注做模组管理功能。

### 为什么用 version.dll 而不是 winhttp.dll

MelonLoader 常见做法是用 `winhttp.dll` 做 doorstop 代理。但实测在本机：

- `UnityPlayer.dll` 确实导入了 `WINHTTP.dll`
- 但进程实际加载的是 `C:\Windows\SYSTEM32\WINHTTP.dll`

因为 `SafeDllSearchMode` 默认为 1（系统目录优先），游戏目录的 `winhttp.dll` 抢不到。

`version.dll` 没有这个问题，所以 MYC 用 `version.dll` 作为注入点。
