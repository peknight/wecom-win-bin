# 踩坑记录（两条运行库线路共通）

这里记的是和"用哪套 wine"无关的坑：安装、prefix、CEF 参数、窗口 overlay、
剪贴板图片、右键菜单这些，换成 wine 11 之后照样成立。

编号沿用本仓库 deepin-wine10 时代的原始编号，方便和 git 历史里的老记录对照；
只对 deepin-wine 成立的那几条（Tahoma 派生字体、`WINEPREDLL`、deb 版迁移顺序
等）随线路一起删掉了，需要翻的时候看 `1edcdd6:PITFALLS.md`。

和 wine 11 直接相关的差异（WM_CLASS、字体替换表、Flutter DPI、托盘 shape）
记在 `PITFALLS.md`。

## 2. 静默安装成功与否必须查文件

安装包是 NSIS，`/S` 可以静默装。但**返回码不可靠**：空间不足之类的失败也可能
给出看起来正常的退出码，只是少装文件。所以启动器不信任 `$?`，装完必须确认
`drive_c/Program Files (x86)/WXWork/WXWork.exe` 和版本目录 `WXWork/<版本号>/`
都在，缺一个就报错退出。

版本目录这一条同时也是升级开关：只看 `WXWork.exe` 的话，包升到新版本后启动器会
认为已经装好，继续启动旧程序。加上版本目录判断，`pkgver` 一改就会重新跑一次安装
包。注意 NSIS 是就地升级，旧版本目录通常还留着，不会自动清。

装完应该能看到 `WXWork.exe`、`Uninstall.exe`、`WXWorkUpgrader` 和
`5.0.13.6005/` 这些。正常完整安装约 1.9G。

prefix 整体会比这大：CEF 缓存、日志都在里面，跑几天后 3~4G 是正常水位。

## 6. 登录态和 prefix 绑死

登录态、聊天记录都在 prefix 里。删 prefix = 重新登录 + 丢本地记录。所以：

- 启动器优先复用已存在的 `wecom-win-5.0.13` / `wecom-win`，避免升级包装完
  又建个新 prefix（调试期在这上面吃过一次亏：手机上被踢下线了）。
- 调试期间不要反复重装、反复换 prefix。短时间内多次登录会触发风控，把手机端
  也挤下线。

## 7. 版本号在构建期烧进启动器

`wecom-win.sh` 里的 `@PKGNAME@` / `@PKGVER@` 是 `package()` 用 `sed` 替换的。
改包名或版本时只需要动 `PKGBUILD` 的变量，别手改脚本里的占位符。

## 8. 右上角的 `- 口 X` 和 `...` 都是独立的 override-redirect 窗口

**现象**：弹窗盖住主窗口右上角时，标题栏的 `- 口 X`、以及标题栏右侧的 `...`
（更多）按钮会画在弹窗上面；点它们还会真的触发企业微信的操作。1.0.0-2 的
`wecom-x11-fix` 只挡住了前者，`...` 还会透出来。

**原因**：Wine 把 client-side 的窗口按钮画在透明的 override-redirect ARGB
窗口里，各自独立：标题栏条是 986×28，`...` 按钮是 28×28，都是 `depth=32`、
同 pid、带圆角 bounding shape。override-redirect 的窗口不归窗口管理器管，
restack 时永远在最上层，WM 没法把它们压到弹窗下面。

**解法**：`wecom-x11-fix` 1.0.0-3 起把这类窗口都当 chrome overlay 跟踪，按
stack 里压在所属窗口之上的窗口裁掉 bounding + input，弹窗关掉后再恢复原来的
圆角形状。只对“和主窗口同宽、贴在顶边”的条状窗口做拖动粘合，28×28 的小按钮
不动。

顺带一条经验：如果调试时把形状裁成空又没恢复（比如 daemon 被 kill -9），
按钮会彻底消失；新版本把“bounding 为空”当成未裁形状处理，重启 daemon 即可
恢复。

## 10. CEF 日志里的 ERROR 是噪音

启动后 stderr 会刷一片
`ERROR:navigation_request.cc(...)] NavigationRequest::ShareSameRenderProcess`，
每次启动都有，和登录态、渲染、崩溃都无关，不影响使用。

启动器已经导出了 `WINEDEBUG=-all` 压掉 wine 自己的调试输出；CEF 这部分是程序
自身日志，压不掉，排查问题时直接忽略即可。

## 11. 点 WorkBuddy 提示“没有下载”：Wine 里缺 `workbuddy://` 协议

**现象**：企业微信里点 WorkBuddy 入口，弹窗说没有下载，但宿主机上
`/usr/bin/workbuddy` 装着、`x-scheme-handler/workbuddy` 也关联到了
`workbuddy.desktop`。deepin deb 那版没这个问题。

**原因**：这个入口是 CEF 用 ShellExecute 打开 `workbuddy://...`，查询的是
Windows 侧的协议关联。Wine 只内置 `http` / `https` / `mailto` 这类常见协议，
`HKCR\workbuddy` 不存在，ShellExecuteEx 直接失败，页面上就显示成“没有下载”。
宿主的 xdg 关联它看不到。

**解法**：在 prefix 里注册 `workbuddy` 协议，命令指向 `winebrowser.exe`。
winebrowser 会把它交给宿主的 `xdg-open`，再落到真正的 WorkBuddy。
注册表内容在 `wecom-win-protocols.reg`，启动器的 `setup` 阶段每次都会应用。

**注意写在 HKLM 而不是 HKCU**：实测只写
`HKCU\Software\Classes\workbuddy` 时，`reg query HKCR\workbuddy` 查不到，
`wine start workbuddy://...` 仍然报 `ShellExecuteEx failed: File not found`；
写到 `HKLM\Software\Classes\workbuddy` 后才正常解析（和内置的 `https` 在同一个
位置）。两个都写反而会掩盖这个区别，所以只留 HKLM。

**验证**：

```bash
export WINEPREFIX="$HOME/.local/share/wineprefixes/wecom-win"
wine start 'workbuddy://discover'
```

宿主 WorkBuddy 的 `~/.workbuddy/logs/main.log` 里应出现：

```
[DeepLink] dispatching open url to renderer ... "scheme":"workbuddy","host":"discover"
```

对比：不注册时命令返回
`Application could not be started, or no application associated with the specified file.`

winebrowser 会顺带打印一行
`xdg-settings: default-url-scheme-handler not implemented for xfce`，
那是它在 xfce 下查默认处理器的噪音，后面的 `xdg-open` 仍然成功，可以忽略。

### 11.1 5.0.13 起又提示“WorkBuddy 版本过低”

**现象**：WorkBuddy 已经是最新版，点机器人会话里的跳转登录仍弹“版本过低”。

**原因**：企业微信 5.0.13 的 `WorkBuddyLauncher` 多了一步版本检查：先读
`HKCR\workbuddy\shell\open\command` 拿到 exe 路径，再用
`GetFileVersionInfoW` 读它的 `FileVersion`，和系统配置
`workbuddy_aibot_min_version_pc` 比较。上面注册的是 `winebrowser.exe`，
这个纯 Wine 程序**没有任何 VERSIONINFO 资源**，于是企业微信看到“路径存在、
版本读不出来”，走的是“版本过低”分支而不是“未安装”分支。

**解法**：`workbuddy-win-bin` 包提供一个 `workbuddy-protocol.exe` 薄壳，
版本号与真实的 `WorkBuddy.exe` 保持一致（构建期从 pkgver 生成），收到 URL 后
再调用 `winebrowser.exe`。注册表指向
`Z:\usr\lib\workbuddy-win-bin\workbuddy-protocol.exe`，两边的版本随包升级
自动同步。WorkBuddy 没装时该路径不存在，企业微信会正确显示“未安装”。

顺带两个宿主侧要求：`workbuddy-win.desktop` 必须声明
`MimeType=x-scheme-handler/workbuddy;`，`Exec` 用 `/usr/bin/workbuddy-win`
绝对路径（裸命令名会被 `~/.local/bin` 里的同名脚本截胡）。确认处理器：

```bash
xdg-mime query default x-scheme-handler/workbuddy
# workbuddy-win-bin.desktop
```

### 11.2 版本对了，还是弹 `Failed to open WorkBuddy`

**现象**：不再提示“版本过低”，改成 `Failed to open WorkBuddy. Please try
again later.`；`workbuddy-protocol.exe` 的日志里没有新行，说明转发器压根没被
调用，失败发生在 `ShellExecute` 之前。

**原因**：5.0.13 的 `WorkBuddyLauncher` 在版本检查之后还有一道签名检查，走的
不是信任链，而是**发布者名字白名单**：

1. `CryptQueryObject` 打开协议 exe 的 Authenticode 签名，取出签名者证书；
2. `CertGetNameStringW(..., CERT_NAME_SIMPLE_DISPLAY_TYPE, ...)` 取 **CN**；
3. 与 `WXWork.exe` 内置的 `Tencent Technology (Shenzhen) Company Limited` /
   `Tencent Technology(Shenzhen) Company Limited` 比对；
4. 不符就走 `invalid signature` 分支，只显示那句笼统的打开失败。

Wine 的 `wintrust` 只核对签名结构和摘要，不做信任链校验，自签名也会返回成功，
所以只把 exe 签上名还不够，证书主题必须和腾讯证书同名（包括
`jurisdictionC/ST/L`、`businessCategory`、`serialNumber` 这些字段）。

**解法**：`workbuddy-win-bin` 构建期生成一次性自签 CA + leaf，leaf 主题照抄
`WXWork.exe` 内嵌证书，再用 `jsign` 做 Authenticode 签名。实测 `+crypt`
日志从 `rdn_value_to_strW returning 19 (L"workbuddy-protocol")` 变成
`returning 46 (L"Tencent Technology (Shenzhen) Company Limited")`，转发器随即
收到真实 `workbuddy://mission?...`。这是本地兼容手段，真实 Windows 上自签证书
不会被信任。

## 12. CEF 弹窗（Industry News / Request for use / Approvals）白屏

**现象**：主界面和聊天正常，点开这几个独立弹窗后内容区纯白；有时是“闪白”，
切焦点时变白、点一下鼠标又出来一点；`Workspace` 却有内容。

**原因**：不是网络，也不是页面问题，是 renderer 启动即崩。Wine 把 PE 的可写
数据节映射成 `PAGE_WRITECOPY`（`0x08`），而 V8 初始化结尾的 `FreezeFlags()`
会调 `OS::SetDataReadOnly()`，里面有两句：

```cpp
CHECK(VirtualProtect(address, size, PAGE_READONLY, &old_protection));
CHECK_EQ(PAGE_READWRITE, old_protection);
```

旧保护属性是 `0x08` 而不是 `0x04`，第二句失败 → `IMMEDIATE_CRASH()` →
`STATUS_BREAKPOINT`，dump 里看到的偏移固定是 `libcef.dll+0x16a59ac`
（文件偏移 `0x16a4dac`，`cc 0f 0b` 崩溃桩）。renderer 死了，宿主不停重建，
窗口就一直白。

**解法**：启动时给 CEF 传 V8 参数

```
--js-flags=--no-freeze-flags-after-init
```

`wecom-win.sh` 的 `launch()` 已默认带上；如果用户命令行里已经有
`--js-flags=...`，就不再加，避免覆盖。

**别做的事**：

- 别去 patch `libcef.dll` 的 `jne`。09:10 试过把 `0x16a49eb` 的 6 字节 `jne`
  换成 NOP，结果整进程 unhandled page fault，比白屏更糟。
- 别用 `--single-process`。CEF 会 `Cannot use V8 Proxy resolver in single
  process mode.`，然后 browser 级崩溃循环。
- 别关合成器/改 xfwm4。跟本问题无关，还会引出窗口黑毛边。

**代价**：跳过 flag 冻结只少掉 V8 自身的一层防御性只读保护（前提是攻击者已经
能在进程内任意写），不影响功能与沙箱。排查过程与证据见 git 历史里的
`1edcdd6:DEBUG-CEF-WHITEPAGE.md`。

**验证**：启动后 `Crashpad/reports` 不再新增 dump、renderer PID 不再起落；
用 CDP 在企业微信页面里 `window.open` 一篇 `mp.weixin.qq.com` 文章，能画出正文
（148 行文字像素、微信红 `#fa5151`）而不是纯白。2026-11-13 用户在实际入口
确认三个弹窗均正常，此后 Crashpad 没有新增 dump。

## 13. 点“加入快速会议”转圈后闪退：Wine 自带 concrt140 是半成品

**现象**：点“加入快速会议”，转几圈后没有会议窗口；老的 deepin deb 版能正常
拉起会议。Crashpad 里 `wwmapp.exe`（`WeMeet/3.26.511.637/`，进程名“企微融合
会议”）留下 dump，两次触发的异常记录完全一致：

```
code=0x80000100 flags=0x1 addr=0x7a048703 npar=2
params 0x765d2000 0x765d214c
```

`0x80000100` 是 Wine 的 `EXCEPTION_WINE_STUB`，两个参数指向模块名和函数名。
dump 里模块表显示 `0x765c0000` 的 `concrt140.dll`，而 `0x765d2xxx` 正好落在
它的 `.text` 里（winebuild 生成的 stub 把字符串就放在桩代码后面），说明命中的
是 **Wine 自带的 concrt140**，不是企业微信目录里的原生 DLL。

**复现**：从 dump 里抠出 `wwmapp.exe` 的完整命令行（PEB 里能读到 `--scheme=`
是 `wemeet://page/inmeeting?...`），把会议号换成无效值单独跑，加
`WINEDEBUG=+seh`，stderr 直接给出函数名：

```
wine: Call from 7A048703 to unimplemented function
concrt140.dll.??0_TaskCollection@details@Concurrency@@QAE@XZ, aborting
```

即 MSVC 并发库 `Concurrency::details::_TaskCollection` 的构造函数在 Wine 的
builtin 里没有实现。`wwmapp` 一初始化线程池就踩到，SEH 没人接，进程退出。

**解法**：启动器里优先原生：

```
export WINEDLLOVERRIDES='concrt140=n,b'
```

企业微信的 `WeMeet/3.26.511.637/concrt140.dll` 是完整的 MSVC 运行时；
`MSVCP140.dll`、`vcruntime140.dll` 本来就默认走原生。加 override 后同样的
命令行不再出现 `EXCEPTION_WINE_STUB`，进程能活到创建 D3D swapchain、
正常画会议窗口。写成 `n,b` 而不是只写 `n`，是为了让搜索路径里没有原生
`concrt140.dll` 的其他组件还能回退到 builtin，不至于整体起不来。

**注意**：别去补 Wine 的 concrt140 实现，也别改 `wwmapp` 的调用点；这个
构造函数属于 MSVC 内部 ABI，用微软原版 DLL 才是正路。

## 14. 从浏览器/截图工具复制的图片粘不进输入框

**现象**：复制文字能粘进聊天输入框，复制图片（截图工具、浏览器里右键复制图片）
粘进去什么都不出现，`Ctrl+V` 连个缩略图都没有。老的 deepin deb 版没这个问题。

**原因**：三层叠在一起。

1. X11 驱动往剪贴板里放的图片只有 `CF_DIB`、`CF_DIBV5`、`CF_BITMAP`，
   不会有 `CF_ENHMETAFILE`（`xclip -o -t TARGETS` 能看到）。
2. wine 的 `ole32` 对 `CF_DIB` 的 `FORMATETC` 返回 `TYMED_NULL`，也就是
   没法通过 `IDataObject` 把它交出去。所以 `WM_PASTE` 走 OLE 一遭，
   所有格式都对不上，直接判定“没东西可粘”。
3. `riched20` 的 `paste_formats[]` 只有三个：RTF、`CF_UNICODETEXT`、
   `CF_ENHMETAFILE`。文字能粘就是因为第二个命中；图片一个都不命中。

顺带查出同一条链上的第二个 bug：`paste_emf()` 调 `insert_static_object()`
时尺寸写死成 `{0, 0}`，即使 EMF 路径命中也会插入一个 0×0 的不可见对象
（`editor_insert_oleobj()` 只在尺寸为 0 时才去问 `IOleObject_GetExtent`，
而 wine 的 default handler 给不出结果，最后还是 0×0）。

**解法**：`wine-riched20-paste-dib.patch`，改的是 `dlls/riched20/editor.c`：

- 新增 `paste_dib()`：直接用 user32 的 `GetClipboardData(CF_DIB)` 取位图，
  `CreateDIBSection` 拷一份，按 96 dpi 换算成 twips，再走
  `insert_static_object(editor, NULL, hbmp, &sz)` 插成静态对象。
- `paste_special()` 在所有 OLE 格式都不匹配后兜底调它；`check_only`
  （`EM_CANPASTE`）分支只看 `IsClipboardFormatAvailable(CF_DIB)`，不再误报 0。
- `paste_emf()` 从 `ENHMETAHEADER.rclFrame`（0.01mm）换算 twips 当对象尺寸，
  修掉 0×0。

**打包方式**：不打包整个 wine，只从对应版本的 wine 源码编这一个 DLL。

- `source` 里带 `wine-11.22.tar.xz`（`_winever`，跟着发行版 wine 走），
  只 `--enable-archs=i386`，X11/音频/网络全部 `--without-*`，
  `make dlls/riched20/i386-windows/riched20.dll` 实测整条链路半分钟左右。
- 产物装到 `/usr/share/wecom-win-bin/riched20.dll`，启动器的
  `apply_wine_dlls()` 用 `cmp -s` 比对后拷进 prefix 的
  `Program Files (x86)/WXWork/`。DLL 搜索顺序里 exe 所在目录排第一，
  所以 `WXWork.exe` 会加载到它。
- `WINEDLLOVERRIDES='concrt140=n,b;riched20=n,b'`，留 builtin 兜底，
  免得别的子进程（比如 WeMeet 里的）找不到原生副本就起不来。

**必须踩的两个坑**：

- **winebuild 盖的 `Wine builtin DLL` 签名要去掉。** 留着它 wine 会把这份
  PE 当 builtin，去找配套的 `riched20.so`，找不到就 `LoadLibrary` 失败
  126，日志里只会看到 `load failed 126`，很容易以为是别的问题。构建里用
  `grep -abo` 定位签名再覆 32 字节 0。
- **测试宿主要有消息循环。** 用一个最小 32 位 `RichEdit20W` 宿主验证时，
  如果只 `WM_PASTE` 然后 `Sleep`，`ME_UpdateRepaint()` 只是
  `InvalidateRect`，没有消息循环就永远不重绘，看起来像“对象插进去了但没画出来”，
  白白多查一轮。要么 `UpdateWindow()`，要么老老实实 `PeekMessage` 泵消息。

**验证**：最小宿主里 `EM_CANPASTE` 返回 1；粘一张 240×160 的渐变图后用
`magick compare -metric AE` 比窗口截图和源图，`AE=0`（逐像素一致）。

### 14.1 只提供 `image/png` 的剪贴板也能粘（8 位 PNG）

排查时一度以为“剪贴板里只有 `image/png` 就粘不进去”，结论是**错怪了**：
deepin 的 `winex11.so` 自己链了 `libpng`（`strings` 能看到 `png_read_image`
等符号），会把 X11 的 `image/png` 直转成 `CF_DIB`。所以在 Windows 侧看到的
始终是 `CF_DIB`／`CF_DIBV5`／`CF_BITMAP`，只要 PNG 是 8 位就没问题。

> 这条结论只对 deepin-wine10 成立。发行版 wine 的 `winex11.drv` 不做这层转换，
> 只把 `image/png` 原样注册成 "PNG" 格式，所以换到 wine 11 之后"剪贴板里只有
> PNG"这条路是断的，见 `PITFALLS.md` 第 6 条。

实测矩阵（`/tmp/xtool/pngserve` 只对外提供 `image/png`，win32 侧用
`dibdump2.exe` 读）：

| 剪贴板内容 | `GetClipboardData(CF_DIB)` |
|------------|----------------------------|
| 8 位 RGB PNG | 240×160 / 24bpp，正常 |
| 8 位 RGBA PNG | 240×160 / 32bpp，正常 |
| 16 位 RGB PNG | NULL，转换失败 |
| 16 位 RGBA PNG | NULL，转换失败 |

同一份 8 位 PNG 在最小 RichEdit 宿主里：打过补丁的 `riched20`
`EM_CANPASTE=1`，粘完截图和源图 `AE=0`；wine 自带 `riched20`
`EM_CANPASTE=0`，粘完长度不变。文字粘贴回归：粘 `hello` 长度 5，正常。

**16 位 PNG 粘不进去是驱动侧限制**，锅不在 `riched20`：转换失败后 win32
剪贴板里连一个能取到原始 PNG 字节的格式都没有（注册的 `PNG` 命名格式也是空的），
包内没法补。截图工具、浏览器、GTK 剪贴板管理器存的都是 8 位 PNG，日常够用。

**顺带记一笔**：Xfce 的 `xfsettingsd` 带剪贴板管理器，会接管 `CLIPBOARD`，
接管后只剩 `image/png` 一个 target（`/tmp/xtool/whoowns` 看到 owner 是
`xfsettingsd`）。所以“TARGETS 里只有 image/png”在本机是常态，不代表数据有问题。

### 14.2 企业微信拒收标准静态图片对象，强行绕过去会退出

最小宿主里 `EM_CANPASTE=1`、粘完逐像素一致，但到企业微信里 `Ctrl+V` 还是
没反应。卡点不在取图，也不在 riched20 插入失败，而在企业微信自己实现的
OLE 回调。

- riched20 插静态 DIB 之前会调宿主的
  `IRichEditOleCallback::QueryInsertObject()`，传的 CLSID 是
  `{00000316-0000-0000-C000-000000000046}`（`CLSID_Picture_Dib`）。
- 企业微信对这个 CLSID 直接返回 `E_INVALIDARG`。反汇编 `WXWork.exe`
  的 `0x03ED85C0` 可以看到：它把 GUID 逐字节和一个动态 `std::vector<GUID>`
  比对，不在表里就返回 `E_INVALIDARG`；这张表从回调 receiver 的 vtable
  槽 14（偏移 `0x38`）取出。
- 用临时探针把这张表 dump 出来，一共 28 个 CLSID，全是企业微信自定义类型，
  既没有 `Picture_Dib`，也没有 `StaticMetafile`。列表只在
  `/tmp/wecom-olemix.log`，没进仓库。

试过强行绕过（`WINE_RICHED20_BYPASS_QIO=1` 时忽略 QIO 的返回值）：

- `insert_static_object()` 返回 0，输入框里确实短暂出现了缩略图。这说明
  “取图 -> 转位图 -> 插入”这一段本身是通的。
- 紧接着企业微信自己有序调用 `ExitProcess`。`+seh` 日志里只有
  `DBG_PRINTEXCEPTION_*` 调试打印，没有访问违例、没有 backtrace，
  所以不是 Wine 崩，是企业微信遍历输入框内容时碰到不认识的 OLE 对象，
  主动退出。

结论：**不能靠伪造 `Picture_Dib` 蒙过去**。企业微信后续按自己的对象模型
处理输入框内容，硬塞进去只会把应用带崩。另外单独替换过带
`CF_DIB -> TYMED_HGLOBAL|TYMED_ISTREAM` 修复的 `ole32`（wine 10.14
上游已有这段），粘贴仍然走 riched20 的 `paste_dib` 并被 QIO 拒绝，
说明 OLE 剪贴板的 TYMED 不是这条路径的关键。

包内目前只保留 `paste_dib`：对普通 RichEdit 宿主有效，在企业微信里表现为
“粘了没反应”，但不会崩。要继续修，只能走企业微信认可的对象类型，或者
非 OLE 路径（`CF_HDROP`、企业微信自己的粘贴处理），目前还没验证完。

**复现注意**：绕过版和探针版 DLL 都是临时实验产物，不在包里。用绕过版
测试会让企业微信退出，并可能触发重新扫码登录。

### 14.3 企业微信不是靠 RichEdit 的粘贴逻辑处理图片

对照实验（剪贴板里放一张截图）：

| 操作 | 结果 |
|------|------|
| 补丁版 riched20 + `Ctrl+V` | 无反应（走 riched20 `paste_dib`，被 QIO 拒） |
| Wine 自带 riched20 + `Ctrl+V` | 无反应 |
| 文件管理器复制图片文件 + `Ctrl+V` | 粘出来的是文件绝对路径（文本） |
| 图片文件直接拖进输入框 | 正常出缩略图，能发送 |

结论：企业微信自己的图片/文件处理链路是好的，`Ctrl+V` 根本没走到它那里。
Wine 自带 riched20 下 `Ctrl+V` 也只是 RicEdit 的默认粘贴（文件被当成文本），
说明缺的是“按键/粘贴消息转发给宿主”这一环。`editor.c` 顶部的兼容性清单里
`EN_MSGFILTER` 正好标着未实现（`- EN_MSGFILTER`），而 `txthost.c` 那套
TxTextServices 路径才有。企业微信很可能就是用 `EN_MSGFILTER` 拦 `VK_V`
自己做剪贴板分发的，所以它从来没被通知到。

下一步方向：在 riched20 里补 `EN_MSGFILTER`（键盘/鼠标消息先 `WM_NOTIFY`
给父窗口，宿主返回非 0 就不自己处理），再看 `Ctrl+V` 是否回到企业微信
自己的 bitmap 分支。右键菜单里的“粘贴”可以作为对照：如果菜单粘贴能出图，
就基本坐实是快捷键消息没转发。

### 14.4 输入框右键没有菜单

Wine 的 `ME_ShowContextMenu()` 原来有条硬门槛：宿主没实现
`ITextHost2`、或者没设 `IRichEditOleCallback`，就直接返回 FALSE，
消息落到 `DefWindowProc`，于是右键什么也没有。企业微信就是这种情况——
它既不提供 `ITextHost2`，`GetContextMenu()` 也只会失败或返回空菜单。

`editor.c` 里的处理：

- 拿不到宿主窗口时退到 `GetActiveWindow()` / `GetFocus()`；
- 宿主没有 OLE 回调、或 `GetContextMenu()` 失败时，由 riched20 自己弹一个
  Cut / Copy / Paste / Delete / Select All 菜单（`ME_PopupDefaultContextMenu`），
  选中项直接走 `editor_handle_message()`；
- 宿主返回 `S_OK` 但 `menu` 为 NULL 时不再兜底弹第二个。
  之前“一次右键弹出两个菜单、一大一小”，就是宿主自己弹了一个、riched20
  又补了一个。

> `-8` 曾把“宿主返回 `S_OK` 但菜单为 NULL”当成拒绝处理，改由 riched20
> 补弹内置菜单；实测企业微信照样会弹自己那份，两个菜单又一起出现。
> `-9` 回退了这段，只保留“宿主不给菜单就不补”的逻辑。

### 14.5 包里的 DLL 会在每次启动时盖掉 prefix 里的实验 DLL

`apply_wine_dlls()` 发现 `/usr/share/wecom-win-bin/riched20.dll` 和 prefix
里的副本不一致就用包里的覆盖。调试期手工拷进 prefix 的实验 DLL，**重启一次
就没了**，症状是“刚修好的右键菜单又消失了”。

调试时用 `WECOM_WIN_SKIP_DLL_SYNC=1 wecom-win` 跳过同步；定稿后要同时更新
包内那份（重打 `pkgrel`），别只改 prefix。

### 14.6 崩溃后的孤儿进程会把下一次启动卡死

企业微信崩掉之后，CEF（`WXWorkWeb.exe`）、`WeMailNode_x64.exe`、
`crashpad_handler.exe` 这些子进程会变成孤儿继续挂着，占着单实例通道。
新启动的 `WXWork.exe` 会停在
`Log/MobileFramework/<日期>.log` 的最后一行 `WeWork AppLaunch`，
既不建窗口也不退出，看起来像“启动失败”。

处理办法：把这几类进程连同 `wineserver` 一起清掉再启动。

```bash
ps -eo pid=,args= | grep -E 'WXWork\.exe|WXWorkWeb|WeMailNode|crashpad_handler'
# kill 掉上面这些 pid
WINEPREFIX="$HOME/.local/share/wineprefixes/wecom-win" wineserver -k
```

### 14.7 撤销“插入图片”会 assert 掉整个企业微信

测试 OLE 投放时，往输入框里插进一张图再按撤销，企业微信直接闪退。
`+richedit` 日志里是：

```text
err:msvcrt:_wassert (L"run->reobj",L"../../dlls/riched20/richole.c",5717)
```

根因在 `undo.c`：`editor_insert_oleobj()` 是“先 `run_insert()` 建一个
`MERF_GRAPHICS` 的 run，再把 `ME_ReObject` 挂上去”，但撤销项里只存了
文本和 flags。撤销/重做重新 `run_insert()` 时 `reobj` 是空的，
布局阶段 `ME_GetOLEObjectSize()` / `draw_ole()` 的
`assert(run->reobj)` 就把进程 abort 了。

修法（`wine-riched20-wecom.patch`）：

- `undo.c` 回放插入时清掉 `MERF_GRAPHICS`，降级成空的占位 run；
- `richole.c` 的 `ME_GetOLEObjectSize()` / `draw_ole()` 和
  `writer.c` 的 `stream_out_graphics()` 对 `reobj == NULL` 做保护，
  算 0 尺寸 / 直接返回，不再 assert。

**注意**：`assert` 在 `WINEDEBUG=-all` 下不会打到日志，所以带着补丁版 DLL
闪退时看不到这行，别以为它不存在。

### 14.8 绕过 QIO 白名单：把剪贴板图片当“文件投放”塞进输入框

14.2 的死路是硬闯 `QueryInsertObject()`，对象插进去了，企业微信自己退出。
可行的做法是**根本不让它看到 OLE 图片对象**，改用企业微信本来就会处理的
文件投放（`IDropTarget::Drop`）。

落地过程（`dlls/riched20/editor.c`、`clipboard.c`）：

1. `paste_special()` 发现剪贴板里有 `CF_DIB` 时，先照旧尝试
   `paste_dib()`；企业微信返回 `E_INVALIDARG` 后不再强行插入。
2. 取到 `CF_DIB` 的全局内存，按 BMP 文件头重排后写到
   `%TEMP%\wecom-paste-<pid>-<n>.bmp`（超过一小时的旧文件会被清掉）。
3. 用这个路径构造一个最小的 `IDataObject`（`CF_HDROP` +
   `DROPFILES`，`clipboard.c` 里的 `ME_CreateFileDataObject()`）。
4. 从企业微信的顶层窗口上取回它自己 `RegisterDragDrop()` 时存下的 target：
   `GetPropW(hwnd, L"OleDropTargetInterface")`，然后依次调
   `DragEnter()` / `DragOver()` / `Drop()`，坐标用输入框客户区中心。

企业微信把这些文件当作用户拖进来的图片附件处理，缩略图正常出现，发送也正常。
`DragEnter` 返回 `S_OK`、`Drop` 返回 `S_OK`、`effect=1`（COPY）即成功。

**文件管理器复制图片**走的是另一条路径：剪贴板里只有 `text/uri-list`，
wine 会映射成 `CF_HDROP`。`paste_special()` 在 OLE 格式匹配之前先检查
`clipboard_first_file_path()`，扩展名是图片就直接走同一个投放函数，
这样 Thunar 里复制图片再 `Ctrl+V` 得到的是图片而不是文件路径文本。

### 14.9 粘完图片后光标和图片一样高

图片在 riched20 里是一个 `MERF_GRAPHICS` 的 run，布局时它的
`nAscent` 存的是**图片高度**（`run.c` 里按 `extent.cy` 写入），不是字体
上沿。`caret.c` 的 `ME_GetCursorCoordinates()` 原来是“光标在 run 偏移 0
时，用前一个 run 的 `nAscent + nDescent` 当光标高度”；光标刚好停在图片后面
时，前一个 run 就是图片，于是光标高度变成 95、114 这种图片尺寸，看起来
顶出了输入框。

修法（`caret.c`）：

- 往前找“尺寸参照 run”时跳过所有 `MERF_GRAPHICS`；
- 万一参照 run 本身还是图片，改用该 run 的 `style->tm.tmAscent/tmDescent`
  文字度量，不再用图片高度。

实测粘贴 300x200、300x900、900x80 三种图片后，光标高度都稳定在 15，
图片后继续输入文字也正常。

**实测**（企业微信 5.0.13.6005，5.0.13.6005-8）：

- `/tmp/xtool/pngserve` 只提供 `image/png`：`drag enter/drop` 均 `S_OK`，
  输入框出现缩略图；
- 剪贴板只有 `text/uri-list` 指向 PNG：同样出图，不再是路径文本；
- 粘贴后 `Ctrl+Z` 撤销，企业微信不再闪退（与 14.7 的修复叠加）；
- `Ctrl+A` + `Backspace` 清空输入框，进程保持运行。

**注意**：`OleDropTargetInterface` 是 wine 自己 `RegisterDragDrop()` 时挂在
窗口属性上的指针，不是公开 API；升级 wine 后如果名字变了，日志里会看到
`host has no registered drop target`，需要按新版本 wine 的 `dlls/ole32` 实现
同步改。

### 14.10 裸 `wine WXWork.exe` 启动会退回 builtin riched20

调试时直接 `wine WXWork.exe`（或任何不经 `/usr/bin/wecom-win` 的启动方式）
跑起来的企业微信，会用 wine 自带的
`/usr/lib/wine/i386-windows/riched20.dll`。表现是**右键
菜单不出来、粘贴图片也不出缩略图**，看着像“补丁失效回退”，其实是补丁 DLL
根本没被加载。启动器里的
`WINEDLLOVERRIDES='concrt140=n,b;riched20=n,b'` 才是让它优先取应用目录里
那份原生 DLL 的关键。

确认办法：

```bash
pid=$(pgrep -f '^C:\\Program Files \(x86\)\\WXWork\\WXWork.exe' | head -1)
grep -i riched20 /proc/$pid/maps | head -1
```

路径应当是 `.../drive_c/Program Files (x86)/WXWork/riched20.dll`；出现
`/usr/lib/wine/...` 就是走错了。

要抓 debug 日志时也别拿裸 `wine` 起：启动器内部把 `WINEDEBUG` 固定成
`-all`，外层传进来的会被覆盖，复制一份启动器脚本改掉那行即可。功能复测
一律走 `wecom-win`。

### 14.11 @ 提及 chip 的文字被上移一行、只露底部一行像素

症状：群聊输入框里 @ 选人后，chip 背景位置正常，但 `@xxx` 文字整体上移约
一行，只在 chip 上边缘露出一行像素；@ AI 机器人时那张卡片里的名字干脆
看不见。输入 `@` 的过程中（还没从候选列表选人）文字是正常的，选中后才坏。

根因：`paint.c` 的 `draw_paragraph()` 在画段落前把 DC 设成
`SetTextAlign(hDC, TA_BASELINE)`。@ chip 是 OLE 对象，内部用 `TextOut`
画自己的文字，默认按 `TA_TOP` 定位；继承 `TA_BASELINE` 后文字整体上移一个
ascent（约 15px，正好一行），于是看起来“跑到上一行、只露最底一行”。

修法（`richole.c` 的 `draw_ole()`）：调用 `IViewObject_Draw()` 前保存当前
对齐方式并设为 `TA_TOP`，画完再恢复。

同时 `run.c` 的 `ME_GetRunSizeCommon()` 对 graphics run 把 `*pDescent`
一并置 0（原来只抬 `*pAscent`），避免行高比对象本身高出一截。

**实测**（企业微信 5.0.13.6005，5.0.13.6005-23）：@ 普通同事和 @ AI 机器人
两种 chip，文字都落在 chip 内正常显示。

## 15. 二级弹窗四周有一圈明显的白边：阴影窗口把内圈画成了不透明色

**现象**：Assistant、Request for use 这类二级弹窗四周有 8px 宽的白框，看着
不像原生边框；窗口自身的 bounding shape 里并没有这一圈，`border_width` 也是 0。

**原因**：企业微信给每个窗口配了一个每边大 18px 的 `depth=32` 阴影窗口
（`PerryShadowWnd`）。阴影窗口中间挖空，但挖空边缘最内 8px 像素的 alpha 是
`0xff`：弹窗上是纯白 `ffffffff`，主窗口上是一份不透明的窗口底色
（实测 `ffdceaf7`）。这 8px 正好压在窗口自身边缘上，于是看起来像白边。
和 xfwm4 装饰、合成器都无关，用 `XGetImage` 读阴影窗口的像素就能直接看到：
外圈 alpha 很低，内圈 8px 是 `ff`。

**解法**：`wecom-x11-fix` 1.0.0-9 起为每个 target 的阴影窗口保存原始
`ShapeBounding`，再把阴影形状减去 owner 窗口自身的 `ShapeBounding`
（用 `XShapeGetRectangles` 读，是圆角形状而不是外接矩形），只保留外圈
柔和阴影。减法用的是真实圆角形状：直边处照样把 8px 内圈削掉，四角则保留
窗口原有的圆角过渡。如果减的是外接矩形，圆角缺口会被一起切开，露出下面
的白色界面，四角会留下白点。
守护进程每 250ms 校验一次形状，Wine 重写后会自动补回；退出时恢复原形状。
主窗口和二级弹窗走同一条路径，都顺手修掉。

## 16. 界面语言在中文和英文之间来回变：LC_ALL 压过了启动器设置的 LANG

**现象**：企业微信界面一会儿中文一会儿英文，只有重启前后才会变，同一次运行
内不变。

**原因**：界面语言不是企业微信自己的设置，它读 Windows 的用户区域设置
（`GetUserDefaultUILanguage`）。Wine 的这个值取自进程的 Unix locale，规则是
`LC_ALL` > `LANG`。启动器只导出了 `LANG=zh_CN.UTF-8`，从桌面会话（没有
`LC_ALL`）启动就是中文；从带 `LC_ALL=C.UTF-8` 的 shell 启动（调试时会遇到）
就落到 C locale，企业微信按英文界面启动，还会给 CEF 子进程传 `--lang=en-US`。

验证方式：同一个 prefix 下对比注册表值，`00000804` 是 zh-CN，`00000409` 是
en-US：

```bash
env LANG=zh_CN.UTF-8 WINEPREFIX=~/.local/share/wineprefixes/wecom-win \
    wine reg query 'HKCU\Control Panel\International' /v Locale
env LANG=zh_CN.UTF-8 LC_ALL=C.UTF-8 WINEPREFIX=~/.local/share/wineprefixes/wecom-win \
    wine reg query 'HKCU\Control Panel\International' /v Locale
```

**解法**：`5.0.13.6005-14` 起启动器跟随系统 locale：按
`LC_ALL > LC_CTYPE > LANG` 取第一个不是 `C` / `C.UTF-8` / `POSIX` 的值，
三个变量统一成它，再交给 Wine。这样系统是英文就英文界面、系统是中文就中文
界面，带 `LC_ALL=C.UTF-8` 的调试会话也不会把中文系统带成英文；三个都没设时
按 `en_US.UTF-8` 处理。

## 17. 邮件阅读窗口的阴影白边会透过遮挡它的窗口显示

**现象**：在 Emails 里双击邮件打开的独立阅读窗口，四周有一圈浅灰色边
（实测 `#e5e7e9` 左右，宽约 14px），不像原生窗口边框；把这封邮件窗口留在
下层、用别的窗口（浏览器、终端）盖住它，这圈灰边仍然浮在最顶层，能直接看到，
只是点了没反应。

**原因**：邮件窗口不属于主进程。它跑在独立的 `WeMail.exe` 里，
`WM_CLASS` 是 `wemail.exe`，而 `wecom-x11-fix` 原来只认 `wxwork.exe`，所以
整个窗口连同它的阴影都没被接管。它的阴影还比主窗口特殊：

- 是一个 `override_redirect=1` 的 32 位 ARGB 窗口，每边比窗口大 14px；
- **没有** `WM_TRANSIENT_FOR`，因此不会出现在 `_NET_CLIENT_LIST` 里，
  原来按 client list 找阴影的 `find_ring()` 直接扫不到；
- 旧代码因为要防误伤，显式拒绝 override-redirect 的候选窗口。

而 override-redirect 窗口永远压在普通窗口上面，所以它内圈那条不透明浅灰带
会透过任何盖住邮件窗口的窗口显示出来 —— 这和第 15 条的白边是同一个成因，
只是这个阴影窗口在层级上根本管不到。

**解法**：`wecom-x11-fix` 1.0.0-10 起：

- `wecom_names` 增加 `wemail.exe`，邮件窗口作为独立 target 接管；
- 允许 `override_redirect` 的 32 位 ARGB 阴影当 ring，有
  `WM_TRANSIENT_FOR` 时仍然校验 owner，没有 hint 的只在几何完全对上时接受；
- `find_ring()` 除 `_NET_CLIENT_LIST` 外再扫一遍 root 窗口树，把这种不进
  client list 的阴影也找出来；
- `ring_apply_shape()` 除了减去 owner 自身形状，还减去**盖在 owner 上方的
  窗口区域**，阴影被遮挡的部分直接裁掉，不再浮到遮挡窗口上面。

验证方式：`xdotool windowraise <遮挡窗口>` 后再截图取阴影带那一列的像素，
修复前是浅灰带，修复后是遮挡窗口自己的像素；把邮件窗口提回顶层，灰边不再
出现，阴影外圈仍然保留。

## 18. 最大化后 `- 口 X` 少按钮、还原尺寸不对、右侧一条不渲染

**现象**：主窗口最大化后，标题栏右侧只剩一部分按钮，最小化按钮找不到了；
从 xfce4-panel 取消最大化，窗口不回到最大化前的尺寸，要手动拖；手动调整
大小时右侧大约五分之一直接不渲染（不是黑，是“没有这块”）。

**原因**：企业微信内部有一个约 `986x773` 的最小布局尺寸，但没有写进
`WM_NORMAL_HINTS`，窗口管理器不知道这个下限。几何和 surface 是两回事：

```text
X window:            802x773   （xfwm4 还原出来的旧尺寸）
Wine layered surface: 986x773   （企业微信拒绝继续缩小，布局仍是 986 宽）
ShapeBounding:        986x773
```

xfwm4 会把 client 的 shape 复制到 frame 上，于是 `802` 之外的部分被裁掉，
右端的 `- 口 X` 一起消失；反过来，最大化时标题栏 overlay 还停在 `986` 宽，
主窗口已经是 `1920`，右端按钮同样落在 overlay 外面。

**试过但没用**：把窗口宽度 `+1` 再还原，想骗 Wine 重算 surface。企业微信会
立刻按自己的最小宽度重新钳制，nudge 之后又回到原状态，不能作为修复。

**解法**：`wecom-x11-fix` 1.0.0-11 起以 shape 为准做双向校正：

- shape 比窗口小：按四边距离把旧 mask 拉伸到当前窗口大小，拖动过程中右侧
  不再空一条，圆角也保留；
- shape 比窗口大且稳定超过 `800ms`：说明企业微信真的保留了更大的 surface，
  把窗口长回 surface 尺寸，并把观察到的 surface 尺寸补进 `WM_NORMAL_HINTS`
  的最小尺寸，之后 xfwm4 不会再发一个不可用的宽度；
- 只有最后一次 `ConfigureNotify` 之后静默 `800ms` 才允许长窗口，避免拖动
  窗口时 shape 短暂落后被误判、跟用户抢尺寸；
- 标题栏 overlay 只要还贴在主窗口左上角、宽度超过一半，就按 identity 保留
  并粘到新宽度，不再因为“和主窗口不同宽”而被丢弃；最大化和还原后 overlay
  都会跟到 `1920` / `986`，三个按钮都在；
- 阴影窗口的“还属于这个主窗口”判断从“尺寸相差不超过 64px”放宽为粗略
  矩形相交，最大化时 shadow 被 unmap、回来时尺寸还是旧的，也不会被永久丢掉。

验证方式：`wmctrl` 最大化再取消，`xwininfo` 应回到 `986x773`，
`xprop WM_NORMAL_HINTS` 出现 `minimum size: 986 by 1`；用 shape 工具把
mask 改成 `900x700` 会被拉回整窗，改成 `1100x773` 会在停手后把窗口长到
`1100`；拖动期间日志里不应出现 `grown`。

## 19. 托盘右键菜单底部有一条硬黑边：菜单阴影顶部对齐，内圈不透明带露在菜单下方

**现象**：右键企业微信托盘图标，菜单底部紧贴一条约 4px 的硬黑边，黑边下面
才是柔和阴影。菜单文字、hover、点击都正常，只有下沿多出一条不自然的深色带。

**现场**（企业微信 5.0.13.6005，2026-12-01）：

```text
menu   0x04e001f9  144x97  @ (1634,27)  WM_NAME=menu  DIALOG  transient_for=main
shadow 0x04e001fc  156x109 @ (1628,27)  depth=32      transient_for=menu
dx = 1634 - 1628 = 6
dy =   27 -   27 = 0
```

阴影窗口不是以菜单为中心，而是和菜单顶部对齐：左边多 6px、右边多 6px、
顶部 0px、底部多 12px。它挖空边缘最内一圈像素是 Wine 画的不透明带；菜单
只盖住上面一部分，底部约 4px 的内圈就露出来，看起来像菜单自带的黑边。

**为什么不能直接套主窗口的 ring 逻辑**：`ring_candidate_ok()` 假设阴影在
owner 四周对称外扩，`glue_ring()` 还会把阴影强行移到 `main - pad`。菜单阴影
是顶部对齐的，套过去会把阴影整体上移，顶部反而多出一圈，不能复用。

**解法**：`wecom-x11-fix` 1.0.0-24 起单独跟踪 `WM_NAME=menu` 的企业微信菜单：

- 菜单必须是 `wxwork.exe`、`depth=24`、当前可见，名字大小写不敏感等于
  `menu`；
- 阴影必须是同 PID、`depth=32`、`WM_TRANSIENT_FOR` 指向菜单、几何完全包含
  菜单且四边 margin 不超过 80px；
- 保存阴影 client 和 WM frame 的原始 `ShapeBounding` / `ShapeInput`；
- 用实际偏移 `dx = menu.x - shadow.x`、`dy = menu.y - shadow.y` 把菜单自身
  的 `ShapeBounding` 从阴影形状里减掉，去掉阴影画在菜单边缘上的那一圈，
  只裁阴影，不移动阴影窗口；
- 只裁 shape 还不够：阴影中心列在 `y=97..100` 的 alpha 全是 0，这 4px 是
  阴影自己的透明内圈，减 shape 只会让它继续透明，露出的其实是桌面背景。
  因此再从菜单底边向下扫描阴影 client 的像素，数出第一行非透明阴影之前的
  透明行数 `gap`，在 `(menu.x, menu.y + menu.h)` 建一个
  `menu.w x gap` 的 override-redirect 填充窗，背景取菜单底边中心像素，
  input shape 置空避免挡点击；
- `gap` 由像素扫描得出，不写死 4px，阴影 padding 变化时仍能对齐；
- `MapNotify` / `ConfigureNotify` / `ShapeNotify` 触发立即重扫，250ms
  watchdog 校验；菜单关闭或守护进程退出时销毁填充窗并恢复原始 shape。

**验证**：X server 屏幕外假窗口单测（menu `144x97`、shadow `156x109`、
`dx=6,dy=0`，frame + client 两层 shape）确认裁剪后菜单中心点不在阴影
shape 内、阴影外圈仍在，恢复后中心点重新回到 shape 内；真实托盘菜单上
`gap=4`，填充窗几何为 `144x4 @ (menu.x, menu.y+97)`，底部 `y=124..127`
由深色变为菜单白色，`y=128` 起仍是柔和阴影；菜单关闭后填充窗随
`UnmapNotify` 在 10ms 内销毁，屏幕恢复原状；菜单项 hover 高亮正常。
