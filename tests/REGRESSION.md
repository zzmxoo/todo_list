# 回归测试集

本文件是回归用例的**清单**：每个已修复的问题、每条必须长期保持的行为，都要能在这里找到对应的自动化用例。
`tests/integration-page.js` 中的用例名直接带 `[REG-xx]` 编号，方便从失败项反查历史问题。

## 运行

```powershell
powershell -ExecutionPolicy Bypass -File tests\regression.ps1
```

一条命令会：跑备份守卫自测 → 停止常驻程序 → 快照用户注册表自启 → 备份 `data.json` → 构建带 CDP 端口的测试版（`src-tauri/target-test/`，不污染发布版）→ 跑 Rust 纯函数单测 → 启动测试版 → 跑领域/核心单元测试 → 校验名言库数据 → 跑 49 条 UI 集成回归 + 1 条损坏数据端到端回归 → 恢复数据和注册表，并按测试前状态重启发布版。
只想跑 UI 层可加 `-SkipUnits -SkipRust`；只跳过 Rust 可加 `-SkipRust`。集成脚本本身是 `tests/integration-page.js`。分层原则与“该写单元还是集成”的判断见 [`tests/TESTING.md`](TESTING.md)。

## 维护规则（每次修复 bug 必须做）

1. **先补用例**：在 `tests/integration-page.js` 加一条 `[REG-新编号]`，或在对应 `unit-*.js` 加单元用例；用例要在**修复前**能复现失败。
2. **再改代码**：修完后同一条用例必须通过。
3. **登记清单**：在本文件表格补一行：问题、修复提交、用例名/文件、自动化方式。
4. **合入前全量**：日常小改动只跑相关用例；合入 master、打 tag 或发版前跑完整 `tests\regression.ps1`，不允许带着失败用例合并。
5. 编号只增不改；删除旧行为时保留用例并改成断言“该行为已不存在”，不要直接删掉历史用例。

## UI / 集成回归（`tests/integration-page.js`）

| 编号 | 问题 / 行为 | 相关提交 | 用例 |
| --- | --- | --- | --- |
| REG-01 | 模块加载、名言库 1313 条且无重复 | ab2aae8 | 模块与名言库加载 |
| REG-02 | 已完成待办不再出现在列表，计数与列表一致 | 长期行为 | 已完成待办从列表隐藏且计数正确 |
| REG-03 | 新增 / 置顶 / 编辑 / 删除待办 | ab2aae8 | 新增 / 置顶 / 编辑 / 删除待办 |
| REG-04 | 后台跨天刷新不能清空正在输入的待办草稿 | 955503f | 输入中的待办草稿不会被后台重绘清空 |
| REG-05 | 设置分类顺序（极简、日历、置顶、任务栏、开机、导出）、页面切换（含 AI 接入页、设置图标二次点击关闭）、关于版本 | 531a485, c668afd, e684c6c, 53998b6, 2026-11-23 AI 页 | 设置分类顺序、页面切换与关于版本 |
| REG-06 | 设置是右侧浮动面板，不遮挡待办，标题栏可拖动窗口 | e2fdf74 | 设置面板浮动在右侧、不遮挡待办、标题栏可拖动 |
| REG-07 | 设置打开时切换日历/极简不立即改主界面，关闭后生效；日历不消失 | 8979d17, 605faec | 设置打开时切换模式不立即改主界面，关闭后一次性生效 |
| REG-08 | 日历模式打开设置只小幅加宽窗口且不遮挡待办 | 1f73a79 | 日历模式设置面板不遮挡待办且窗口只小幅加宽 |
| REG-09 | 字体 / 字体颜色实时生效；背景图只填充卡片内部，外层画布不渲染 | 4cdc4e3, eca3ca4 | 界面配置：字体 / 颜色 / 背景图填充卡片内部 |
| REG-10 | 透明度按 gamma 2.2 换算并实时生效 | ca1928b | 透明度按 gamma 2.2 实时生效 |
| REG-11 | 自定义天气链接（和风 / 彩云 / uapis）可解析 | 4b376d1 | 自定义天气链接（uapis.cn）可直接解析 |
| REG-12 | 天气展开 / 收起为即时扩缩，不能因尺寸动画卡顿 | bbe5ed2, 249d789, ef5f368 | 天气展开 / 收起为即时扩缩，无尺寸动画卡顿 |
| REG-13 | 极简模式打开天气时，添加入口贴在主界面最下 | eef9737 | 极简模式打开天气时添加入口贴在主界面最下 |
| REG-14 | 日历模式布局、月份导航、回到今天 | ab2aae8 | 日历模式布局与月份导航 |
| REG-15 | 色条最多 3 行、滚轮翻看、+n 统一贴行尾（周日）、双击色条也能添加（含日期格 2px 间隙命中） | a4808e4, f800968, 1fcc771；2026-11-20 补间隙命中 | 日历色条最多 3 行、滚轮翻看、+n 只贴行尾 |
| REG-16 | 双击日期格弹出添加待办 | a4808e4 | 双击日期格弹出添加待办 |
| REG-17 | 右键日期格立即显示农历、名言等信息 | a4808e4, 8c7b30d | 右键立即显示日期信息（含农历与名言） |
| REG-18 | 日期格悬停 3 秒显示，离开 1.2 秒消失 | 8c7b30d | 悬停 3 秒显示，离开 1.2 秒消失 |
| REG-40 | 单击日期格弹出的信息停留时间足够移动到弹框上，悬停期间不消失，拖动窗口不误触发 | 2026-11-23 | 单击日期格弹出信息，停留时间够移动到弹框上 |
| REG-41 | 定位成功后显示城市名而不是「当前位置」 | 2026-11-23 | 定位后显示城市名 |
| REG-42 | IP 定位可独立提供城市名与经纬度 | 2026-11-23 | IP 定位提供城市名与坐标 |
| REG-43 | 定位有多路备用服务（IP 定位 + 逆地理编码） | 2026-11-23 | 定位备用服务链路 |
| REG-44 | 定位失败时设置面板提示，并可手动输入城市 | 2026-11-23 | 定位失败提示与手动输入 |
| REG-19 | 节气当天显示节气名与专属背景 | 61af81b | 节气当天显示节气名与背景 |
| REG-20 | 法定节假日多天假期的每一天都标注假期名，并有假期底色 | 61af81b | 法定节假日每一天都标注假期名与底色 |
| REG-21 | 日历可退回普通模式 | 605faec | 日历退回普通模式 |
| REG-22 | 完成事项记录完成时间，可导出近 30 天（创建时间，完成时间，内容） | 802ed8c | 完成事项写入完成时间并可导出近 30 天 |
| REG-23 | 开机启动开关点击即时反馈，注册表在后台完成写入 | 3d70c65 | 开机启动开关点击即时反馈并最终写入注册表 |
| REG-24 | 窗口拖动后 20px 内靠边吸附 | ff2aa6b | 窗口靠边吸附（20px 内归位） |
| REG-25 | 日历收起只剩一层窄条；左右窄条两端圆弧、宽度 24px | 1067e4e, 5a12eb2, ee59f2a | 日历模式收起时只有一层窄条，左右窄条两端圆弧 |
| REG-26 | 收起过程连续：先收缩淡出，再显示窄条 | 28c6d3c, 280a69c | 收起过程连续：先收缩淡出再变窄条 |
| REG-27 | 左右对称：待办左侧原点/五角星对应的边缘距离移出后才收起，不足时不收起 | 05acba4, a49bcd0；2026-11-24 优化 | 待办原点/五角星移出屏幕才收起 |
| REG-28 | 刚收起时鼠标仍在窄边不会自动弹出；移开再回才唤出 | a8e7a08 | 刚收起时鼠标仍在窄边不会自动弹出，移开再回才唤出 |
| REG-29 | 悬停 0.8 秒唤出、移开 0.7 秒收起、末段不回弹 | 85f17fe, 0524a7d, e19e4d3, 1f24eb0 | 悬停唤出 / 移开收起 / 无回弹 |
| REG-30 | 点击隐藏后的窄边立即弹出，不等待悬停计时 | 46d78fd | 点击窄边立即弹出，不等待悬停 |
| REG-31 | 收起状态下拖动窗口离开边缘即退出隐藏 | a8e7a08 | 收起状态下拖动窗口离开边缘即退出隐藏 |
| REG-32 | 上边缘停留 2 秒收起；松开鼠标不复弹；顶部窄条半宽、两端圆弧 | fac3e7c, 5a12eb2 | 上边缘停留 2 秒收起，松开鼠标不复弹，顶部窄条半宽圆角 |
| REG-33 | 托盘点击唤出边缘收起的主界面，5 秒后自动缩回 | fac7dbc | 托盘唤出后 5 秒自动收起 |
| REG-45 | AI 通过 CLI/MCP 收件箱插入待办，列表显示来源标签 | 2026-11-23 AI 接入 | AI 通过收件箱插入待办并显示来源 |
| REG-34 | 天气拉取失败后重新打开天气卡必须自动重试，不能停在「正在获取天气…」占位文案 | 本次修复 | 天气拉取失败后重新打开天气卡要自动重试，不能停在占位文案 |
| REG-35 | 开机启动写入失败（断网 / 注册表被锁）时开关回滚，界面不能停在与实际不一致的状态 | 本次修复 | 开机启动写入失败时开关回滚，界面不能停在与实际不一致的状态 |
| REG-36 | 保存失败（断网 / 磁盘异常）不能丢待办：内存保留，恢复后自动补写落盘 | 本次修复 | 保存失败不能丢待办：内存状态保留，恢复后下一次保存完整落盘 |
| REG-38 | 天气错误分类：HTTP 4xx 不算断网（不能因此停用日历悬浮信息），网络错误才算并触发重试 | 本次修复 | 天气错误分类：HTTP 4xx 不算断网，网络错误才算 |
| REG-39 | 名言库不含贬义 / 嘲讽 / 粗俗语句 | 本次修复 | 名言库不含贬义 / 嘲讽 / 粗俗语句 |
| REG-37 | 大节日柔和暖色，小节日（清明/端午/中秋）与未知节日低饱和竹青；不用高饱和或阴暗色 | 本次修复 | 见下方单元用例 |
| REG-46 | data.json 损坏时不能静默清空：原文件改名保留为 `data.json.corrupt-*`；重启时检测到该备份仍报错，不当作全新安装；本次不写盘，前端显示告警并停止保存 | 本次修复 | Rust `ai::inbox::tests`（drain 二次调用 / 重启读取 / save 守卫）；`regression.ps1` 端到端用例；前端 `loadFailed` 分支 |
| REG-47 | 回归脚本不能用测试数据覆盖用户数据：残留备份（含另一套脚本的 `.itest`）、空文件、损坏 JSON 一律中止；只恢复本次创建的备份 | 本次修复 | `tests/test-regress-lib.ps1`（6 条） |
| REG-48 | 测试不能假绿：`skip` 单独统计不计 PASS；集成用例数少于 49 判失败；REG-27 右侧断言失败必须冒泡 | 本次修复 | `integration-page.js` 的 `t()` / REG-27；`regression.ps1` / `integration.ps1` 的 `Report-Cases` |
| REG-49 | 后台重绘（AI 收件箱轮询）不能吞掉行内编辑内容，也不能把列表滚动位置清零 | 本次修复 | 后台重绘保留行内编辑与滚动位置 |
| REG-50 | 开机启动 Run 值必须带引号（路径含空格也能启动）；reg 使用 System32 绝对路径并有超时 | 本次修复 | Rust `autostart_add_args_quote_exe_path`、`reg_exe_is_absolute_when_system_root_exists`；超时人工核对 |
| REG-51 | 单实例运行；`data.json` 临时文件名带 PID，双开不共用临时文件 | 本次修复 | 人工：二次启动直接退出；代码审查临时文件名 |
| REG-52 | 选图 / 导出对话框在阻塞线程执行，不再卡住无边框窗口重绘 | 本次修复 | 人工抽查（原生对话框无法 CDP 驱动） |
| REG-53 | `fetch_json` 响应体上限 2MB，异常接口不能拖垮进程 | 本次修复 | 代码审查 + 人工构造大响应 |
| REG-54 | marketplace.json 解析失败时中止且不重写；`--install-mcp --exe x` 不把 flag 当客户端名 | 本次修复 | Rust `corrupt_marketplace_is_not_overwritten`、`take_value_rejects_following_flag` |
| REG-55 | 节假日失败只冷却 10 分钟且 force 可重试；天气数据超过 3 小时标注「可能过期」；x/y 为 null 时窗口不贴左上角 | 本次修复 | 人工抽查（依赖时间 / 网络状态） |
| REG-56 | CDP 连接、发送、接收都有超时；unit-*.js 自动发现；Release 先草稿后统一公开 | 本次修复 | `_dev_cdp.ps1`、脚本自动发现；workflow 人工核对 |
| REG-57 | 只读告警提供「打开数据目录 / 重试」；提示改名而不是删除；设置面板 inert、待办操作禁用；告警条高度计入窗口布局 | 本次修复 | 只读告警提供解除入口，并禁用设置与待办操作 |
| REG-58 | 保存连续失败时顶部明确提示，恢复后自动收起 | 本次修复 | REG-36 + 人工；`save()` 首次失败即提示 |
| REG-59 | REG-46 用临时数据目录 + 预置收件箱条目，不碰用户真实数据；旧实现会在 drain 时写出空壳 | 本次修复 | `regression.ps1` 的 REG-46（`DESKTOP_TODO_DATA_DIR`） |
| REG-60 | 两套回归脚本互斥；集成用例下限 49；守卫自测至少 6 条 | 本次修复 | `regression.ps1` / `integration.ps1` 的命名互斥量与计数断言 |
| REG-61 | MSIX 签名口令优先读环境变量，不再要求写进命令行 | 本次修复 | `build-msix.ps1`（人工核对调用方式） |
| REG-62 | 保存失败态的「重试」不能再整页 reload，必须走 `save()`，不能丢内存里未落盘的改动 | 本次修复 | 人工：连续失败后点重试观察保存；代码审查 |
| REG-63 | 损坏恢复文案给出可走通的路径（修好 JSON 或把 `.corrupt-*` 全部移出目录），不再要求改回坏文件 | 本次修复 | REG-57 文案检查 + 人工走一遍 |
| REG-64 | REG-27 自建待办 fixture、REG-57 try/finally 复位、首次安装回归结束删除测试新建的 data.json | 本次修复 | REG-27 / REG-57；`regression.ps1` / `integration.ps1` 的 `$dataExisted` 清理 |
| REG-65 | `fetch_json` 流式限制 2MB，并拒绝 localhost / 回环 / 私网字面地址 | 本次修复 | Rust `blocks_local_and_private_fetch_hosts` |
| REG-66 | `DESKTOP_TODO_DATA_DIR` 只在测试构建（`test-data-dir` feature）启用；`explorer` 走系统目录；`run.ps1` 同样加互斥锁与条数下限 | 本次修复 | `Cargo.toml` / `build-test-exe.ps1` / `run.ps1` |
| REG-67 | 双击行内按钮只执行一次，不能连带删掉/完成下一条 | 本次修复 | 双击行内按钮只作用一次 |
| REG-68 | 误点完成后可从撤销提示恢复 | 本次修复 | 误点完成后可通过撤销恢复 |
| REG-69 | 磁盘里的天气数据形状异常时丢弃，不能启动即只读 | 本次修复 | 天气数据形状异常时丢弃 |
| REG-70 | 原子写不再用 `fs::copy` 回退；非 UTF-8 内容按损坏隔离；超过 30 天的 `.corrupt-*` 不再永久锁死 | 本次修复 | Rust `stale_corrupt_backup...` 等；人工核对 `write_json_atomic` |
| REG-71 | 回归前快照 `HKCU\...\Run\DesktopTodo`，结束后原样回填（含测试 exe 路径场景）；Rust/JS 单测都有条数下限 | 本次修复 | `regression.ps1` / `integration.ps1` 的注册表快照与 `MIN_*` 断言 |
| REG-72 | MSIX 在 draft Release 生成后打包；`fetch_json` 拒绝重定向与 IPv6 内网；测试 exe 按 src 全目录与端口失效缓存 | 本次修复 | workflow 顺序、Rust 地址过滤用例、`build-stamp.json` |
| REG-73 | `todos` 字段存在但不是数组时停止写入，不能静默当空清单覆盖 | 本次修复 | `core.validateLoadedState` 单元用例 |
| REG-74 | 损坏隔离的 24 小时窗口从隔离时刻起算，旧文件首次隔离不会立刻过期 | 本次修复 | Rust `drain_keeps_corrupt...` 的 mtime 断言 |
| REG-75 | 注册表快照未成功时绝不回填/删除用户自启；CI 与守卫自测都有条数下限 | 本次修复 | `$autostartSnapshotTaken`；`release.yml` / `test-regress-lib.ps1` |
| REG-76 | 自定义天气接口允许本机/内网地址，其余 `fetch_json` 调用仍拦截；上述例外有隐私文档说明 | 本次修复 | Rust 地址过滤用例 + 人工核对 `allowLocal` 调用点 |
| REG-77 | 双击行内按钮不会让下一条进入编辑；同一坐标连续点不同待办不会被误吞 | 本次修复 | REG-67 + 人工快速连点 |
| REG-78 | 窗口关闭（Alt+F4）先 flush 再销毁；系统开关（置顶/自启/任务栏）成功后立即落盘 | 本次修复 | 人工关闭窗口；代码审查 `window-close-request` / `flushSave` |
| REG-79 | `finally` 里的 `Stop-App` 失败不能跳过注册表恢复；进程仍存活时不恢复数据并保留 `.keep` 副本；只有测试前在运行才重启发布版 | 本次修复 | `regression.ps1` / `integration.ps1` 的 `$stillRunning` / `$appWasRunning` |
| REG-80 | `wmoInfo` 返回对象后六个调用点取 `.kind`/`.text`，天气图标与文案不再恒为多云/undefined | 本次修复 | 人工查看天气卡；代码审查 |
| REG-81 | 多屏边界换算为逻辑像素；单屏优先用 `screen.avail*` 工作区 | 本次修复 | REG-24 + 125% 缩放手测 |
| REG-82 | 生产收件箱改到 `%LOCALAPPDATA%\desktoptodo\ai-inbox`，避免 MSIX AppData 虚拟化劈成两个目录；旧收件箱自动迁移 | 本次修复 | REG-45；商店版真机 `--add` 验证 |
| REG-83 | `cargo test` 非零退出码必须失败；注册表读失败不回填；QUOTES/REG-46 也计入内置用例下限 | 本次修复 | 脚本日志 + 代码审查 |
| REG-84 | MSIX 拒绝 major≥1 的映射；测试 exe 缓存包含脚本自身改动 | 本次修复 | `build-msix.ps1` / `build-test-exe.ps1` |
| REG-85 | tray 初始化失败提示、任务栏与托盘换序回滚、capabilities 允许 destroy、自定义天气允许有限跳转、`1:00` 时长、自启路径比对、退出 flush 不超时、悬停 grace 复位、文本强制转字符串、预报首行兜底 | 本次修复 | Rust 时长/地址用例；`unit-core`；人工手测 |
| REG-86 | 天气预报按「本地今天 + 第 i 天」映射日历日期，城市时区与系统不同也不会丢天气图标 | 本次修复 | 人工切换异地城市；代码审查 `localWeatherDayKey` |
| REG-87 | Rust 单测覆盖：收件箱 id 校验与 200 条上限、MCP 50 条上限与去重、时长/日期/闰日边界、`--exe` 参数 | 本次修复 | Rust 单测 53 条 |
| REG-88 | 自启回读整路径编码损坏时退化为文件名匹配，中文安装路径不会恒显示「已关闭」 | 本次修复 | Rust `autostart_output_falls_back_to_ascii_file_name` |
| REG-89 | 损坏备份窗口放宽到 30 天，mtime 刷新失败会打印告警，不会刚隔离就“过期” | 本次修复 | Rust `stale_corrupt_backup...`（31 天）+ 代码审查 |
| REG-90 | 边缘收起期间被跳过的布局，弹出后补跑 `scheduleLayout()` | 本次修复 | 人工：贴边收起时 AI 写入待办 |
| REG-91 | CDP 就绪后校验页面 URL 含 `?test=1`，不把用例送进别人的调试页 | 本次修复 | `regression.ps1` / `integration.ps1` |
| REG-92 | REG-19/20 找不到目标不再 skip；REG-49 不可滚判失败 | 本次修复 | 对应用例 |
| REG-93 | 公开 Release 前校验 `desktop-todo_<ver>-setup.exe` 与 `desktop-todo_<ver>.exe` 两个资产 | 本次修复 | `.github/workflows/release.yml` |
| REG-94 | 任务栏取消不回滚、托盘惰性重建、卸载清理自启项、list_todos 只读不隔离、DSH 配置原子写、旧收件箱迁移兜底、DNS 解析失败报错、`allow_local` 只允许自定义天气 host、双击/非字符串 id/输入法/GPS 竞态/断网悬浮信息 | 本次修复 | Rust 单测 + REG-43 + 人工手测 |
| REG-95 | 拖动主界面进入边缘后开始计时；超时若左键仍按下不收起，松开鼠标后才按最终位置收起 | 本次修复 | Rust `left_button_down`；人工按住鼠标拖到上/左/右边缘验证 |
| REG-96 | 自启快照把「Run 键存在但值不存在」（InvalidArgument）视为未配置；真正读失败直接中止，不留下测试自启项 | 本次修复 | `regression.ps1` / `integration.ps1` 快照分支 |
| REG-97 | `save_state` 拒绝非对象载荷，渲染层回归不能写坏 data.json | 本次修复 | 代码审查 + Rust 命令层 |
| REG-98 | 公网 DNS 多地址一次钉入（不互相覆盖）；自定义天气跳转只允许同 host；BOM JSON 可恢复；mtime 刷不上时复制成新备份 | 本次修复 | Rust 单测/代码审查 |
| REG-99 | 边缘已弹出时布局照常重排；`flushSave` 清防抖并等 `saving`；click 防护使用同坐标时间窗 | 本次修复 | REG-49 / REG-67 / 人工边缘天气卡验证 |
| REG-100 | Publisher 允许完整 DN；REG-38 校验 4xx 真实发生；REG-46 等 `?test=1` 页面和 `#app`；REG-33/49 不转 skip（REG-49 判失败）；MSIX 用脚本返回路径 | 本次修复 | 对应脚本与用例 |
| REG-101 | 已排队的防抖保存落盘前必须再检查 drain，避免覆盖刚合并的 AI 待办 | 本次修复 | 代码审查 + REG-45 |
| REG-102 | 非数组 `todos` 不许被重置；缺 text 的待办不静默丢；未知顶层键/字段保存时保留 | 本次修复 | Rust `drain_rejects_non_array...`；`unit-core` |
| REG-103 | 回归前把真实收件箱（含旧 AppData）移走，结束后原样放回 | 本次修复 | `regression.ps1` / `integration.ps1` |
| REG-104 | `.keep` 残留也会阻止备份；窗口位置只由 savePosition 回写；退出等待有 5 秒上限 | 本次修复 | `test-regress-lib` / 人工启动位置 |
| REG-105 | 数据根统一 `%LOCALAPPDATA%\desktoptodo` 并迁移；自定义天气 IPv6 归一；`normalize_due` 校验日历合法性；`add_minutes` 支持时区；数字 duration 限 1..1440 | 本次修复 | Rust 单测 + MSIX 真机验证 |
| REG-106 | MSIX skip 不再导致 CI 硬失败；集成门禁要求实际执行数；断网 REG-11/38 转 skip；REG-36 断言注入发生；REG-44 还原进 finally | 本次修复 | workflow + 对应用例 |
| REG-107 | 互斥量失败有提示并退 Local；保存前留 `data.json.bak`；收件箱 tmp 带 PID；坏样本带时间戳不覆盖 | 本次修复 | Rust 单测 + 代码审查 |
| REG-108 | 多屏按物理像素选屏再换算逻辑边界；天气按接口日期映射；weatherBusy 脏标记；删除可撤销；只读禁用天气胶囊；节气按本地日期；自定义天气同源校验；测试自启写独立注册表键 | 本次修复 | REG-45/68 + 人工多屏/撤销验证 |
| REG-109 | 迁移失败要上报、成功后写标记且损坏备份存在时不复活旧副本；收件箱搬走失败时不得删除用户目录；AI 合并期间不写盘；退出兜底 8s；save_state 校验 todos/settings；只读瞬时读失败重试 | 本次修复 | Rust 单测 + `regression.ps1` / `integration.ps1` |
| REG-110 | 门禁与文档：实际执行数随 skip 调整；`other` 类名；4xx 测试调用实现；测试 exe 缓存含提交号；changelog 数据路径；REG-04 主动重绘；REG-27 查询失败不 skip | 本次修复 | 对应用例与 workflow |
| REG-111 | `data.json` 缺失但 `.bak` 可解析时进入只读并提示恢复；收件箱搬走/回放失败不得误删或静默滞留；执行数下限不再恒真；测试构建只清理 Test 注册表键 | 本次修复 | Rust `.bak` 用例；脚本与 REG-02/38 |
| REG-112 | 显示器查询失败不再升级为数据只读；退出保存失败三条路径都二次确认；`normalizeTodos` 字符串条目、`parseDue` 非法日期、背景清理跳过当前图 | 本次修复 | REG-38 + 单元用例 |
| REG-113 | 退出确认框弹出前先停掉 Rust 8s 兜底，确认框未决时不再被销毁/退出；定位链路（IP 成功分支与 `useGps`）都带 token 守卫，手动输入城市后迟到的定位结果不覆盖坐标；天气预报日期在归一化层重写为本地今天+i，跨时区不丢「今天」格 | 本次修复 | `unit-weather` 跨时区用例；人工确认退出与定位时序 |
| REG-114 | 极简模式按过渡中的旧宽度算窗口，卡片 412px 而窗口 400px，右侧设置按钮被裁；布局测量期间关闭宽度过渡；极简卡片收窄到 342px，操作区只占图标宽度 86px，超长文字省略 | 本次修复 | REG-114（卡片右边界、按钮可见、文字 232px 处截断与操作区间距） |
| REG-115 | NSIS hooks 不能使用 LogicLib：Tauri 的 installer.nsi 未 include，`${IfNot}` 会让 CI 打包报 `macro "_If" requires 4 parameter(s)`；升级卸载改用 `$UpdateMode` 判断 | 本次修复 | Rust `nsis_hooks_do_not_depend_on_logiclib`；GitHub Actions NSIS 打包 |
| REG-116 | 重启/打开时自动获取一次定位用于显示天气；用户手动填过的城市要保留不被定位覆盖；启动自动定位只用 IP（不弹 GPS 授权），失败时退回已保存的城市/坐标拉天气 | 本次修改 | 启动时无自定义城市自动定位一次，有自定义城市则不覆盖 |
| REG-117 | 边缘弹出后，光标仍在主界面或正在输入/编辑待办时不自动收起；窗口滑出造成的伪 mouseleave 不再触发收起，等光标真正离开且结束编辑后才开始计时 | 本次修复 | REG-117 + `unit-core` isTextEntryElement |
| REG-118 | 普通/日历模式新增字体大小（小/标准/大），字号与卡片、日历列宽、窗口同步放大；极简模式固定紧凑字号不受设置影响 | 本次功能 | REG-118 |
| REG-119 | 待办排序：有结束时间的按结束时间从早到晚排在前面，无结束时间按写入时间（created）升序；置顶优先、已完成靠后 | 本次功能 | `unit-todo.js` sortTodos |

## 单元 / 纯函数回归（`tests/unit-*.js` + Rust `mod tests`）

这些用例由 `tests/regression.ps1` 统一执行，历史问题主要落在“业务规则抽模块”的提交里。

| 范围 | 历史问题 / 规则 | 相关提交 | 用例位置 |
| --- | --- | --- | --- |
| Rust 动画 | 缓动 smoothstep 端点、中点、单调性；位置插值端点 | 1f24eb0, e19e4d3 | `src-tauri/src/main.rs` mod tests |
| Rust 自启动 | `reg add` / `reg delete` 参数指向同一个注册表值 | 3d70c65 | `src-tauri/src/main.rs` mod tests |
| Rust AI | provider 别名与字段归一、日期默认 18:00、会议 start+duration、跨午夜、非法输入 | 2026-11-23 AI 接入 | `src-tauri/src/ai/providers.rs` tests |
| Rust AI | 收件箱去重、坏 JSON 隔离、合并 data.json | 2026-11-23 AI 接入 | `src-tauri/src/ai/inbox.rs` tests |
| Rust AI | MCP initialize / tools/list / tools/call / 通知 | 2026-11-23 AI 接入 | `src-tauri/src/ai/mcp.rs` tests |
| Rust AI | CLI `--add` 参数解析（空格与 = 两种写法） | 2026-11-23 AI 接入 | `src-tauri/src/ai/cli.rs` tests |
| Rust AI | WorkBuddy 本地插件注册幂等、DSH 配置片段、通用 JSON | 2026-11-23 AI 接入 | `src-tauri/src/ai/install.rs` tests |
| 日历模型 | 跨月事项只保留本月片段 | a4808e4 | `unit-core.js` clipSegment、`unit-calendar.js` buildWeekSegments |
| 日历模型 | 重叠事项逐行下排，最多 3 行，滚轮偏移与上下计数 | a4808e4 | `unit-core.js` layoutBands |
| 日历模型 | +n 统一贴周日列，数字取每天隐藏条数的最大值 | f800968, 1fcc771 | `unit-core.js` badgePlacements |
| 导出 | 近 30 天按完成时间排序、格式与边界 | 802ed8c | `unit-core.js` buildExportText |
| 透明度 | gamma 2.2 映射可逆 | ca1928b | `unit-core.js` 透明度 |
| 节气 | 24 节气日期计算 | 61af81b | `unit-core.js` solarTermOn |
| 待办规则 | 截止状态、排序、创建、完成时间 | 705d4d4 | `unit-todo.js` |
| 节假日 / 名言 | 假期合并、脏数据容错、名言不连续重复 | 61af81b | `unit-domain.js` |
| 节日配色（REG-37） | 底色整体偏暖、明度充足，清明节豁免冷色；未知节日回退节庆红 | 本次修复 | `unit-domain.js` |
| 网络错误分类 | Rust 网络错误统一加 `NET_ERR` 前缀；HTTP 4xx 不标记为断网、5xx/429 可重试 | 本次修复 | `src-tauri/src/main.rs` mod tests |
| 天气适配 | 和风 / 彩云 / uapis 链接识别与字段归一 | 4b376d1 | `unit-weather.js` |
| 名言数据 | 1313 条、无重复、长度与出处完整 | ab2aae8 | `regression.ps1` QUOTES 校验 |
| 备份守卫 | 残留备份（含跨脚本 `.itest`）中止、空 / 损坏 JSON 不备份、只恢复本次备份 | 本次修复 | `test-regress-lib.ps1` |

## 无法完全自动化的部分（人工抽查）

- 收起 / 弹出动画的“观感”是否顿挫，自动化只能约束时长、位置、无回弹和单层结构。
- 托盘图标是否真的进入系统托盘溢出区、任务栏按钮是否消失，需要人工看任务栏。
- 开机启动在重启后是否真的拉起程序，需要在 Windows 登录后确认。
- 背景图选择对话框（原生文件选择器）无法在 CDP 中操作，自动化只校验 CSS 填充链路。
