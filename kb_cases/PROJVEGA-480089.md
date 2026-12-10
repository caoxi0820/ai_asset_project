---
id: PROJVEGA-480089
type: feature
title: 独立打造设备端触摸轨迹工具 TouchTrace，用「新触摸即清屏」让 Echo 多模态设备上的 ghost touch 现形，并留下坐标和时间戳对齐设备日志
platform: [Miramar, Brioche]
soc_display: Miramar：meta-azma；Brioche：MediaTek MT8169（引自本库 DEE-766885）；本工具是 Vega OS 用户态 RN app
components: [VegaUIReact-TouchTraceApp（com.amazondeveloper.touchtraceapp）, VegaUIReact-SVG（react-native-svg）, VegaUIReact-GestureHandler, VegaUIReact-Reanimated, RN PanResponder, inputd-cli, screenshooter, vpm / vlcm, journalctl]
subsystem: [touch, input, graphics, react-native, test-tooling]
keywords:
  - ghost touch / ghost touch stress test / 幽灵触摸 / 鬼触 / 屏幕自己乱点
  - touch subjective test / accuracy / linearity / 跟手性 / touch latency
  - show touches / pointer location / 触摸轨迹 / 划线轨迹
  - PanResponder / Gesture.Pan / runOnJS(true) / minDistance(0) / maxPointers(1)
  - react-native-svg 显式 width/height + onLayout / 换 Svg key 清屏（generation）
  - TraceMode consistent（累积）/ inconsistent（单笔）
  - dt / step / lastTs / 采样间隔 / 跳点 / 断线
  - touchtraceapp_armv7.vpkg / orpheus://com.amazondeveloper.touchtraceapp.main
  - vpm install --force / vlcm launch-app / inputd-cli swipe / screenshooter -r / journalctl -o short-precise
  - VodkaSysrootArtifactsArmv7-mm / armv7 multimodal
role: Owner（JIRA assignee = Xi Cao / caoxicz，09-08 建票起至 09-17 交回需求方验证；需求方 / reporter = Ben Sun / bensun，Hardware - Emerging Optics）
status: 设计 = 完成（方案 A：RN + react-native-svg）；实现 = 完成（5 个 commit 在 mainline）；交付 = 09-16 交付 vpkg 和代码仓库，未进任何 version set；验证 = 本地 brazil-build + Miramar 实机，需求方 09-17 确认可用；JIRA = resolution Done（09-17），12-09 迁移后状态显示 Created
solution_nature: 长期可用的测试工具；局限是 RN 绘制自身多约 1 帧延迟，严谨评估跟手延迟的方向是原生 VUI 版本（方案 B，未做）
period: 2026-09-08 建票、出方案文档 -> 09-09 第一版 -> 09-16 澄清场景、加单笔模式并交付 -> 09-17 需求方确认、关票 -> 09-18 加触摸时间戳 -> 12-09 迁移为 PROJVEGA-480089
jira: https://issues.labcollab.net/browse/PROJVEGA-480089
---

> 资料截至 2026-12-10：JIRA 票面与 changelog、代码仓库 VegaUIReact-TouchTraceApp（5 个 commit、源码、README、package.json、Config、manifest）、本地方案文档、本地构建日志均已直接读取。本包没有 CR；Slack 没有读取；本地没有找到 Kiro spec 文件。

## Asset Links

- **JIRA**
  - https://issues.labcollab.net/browse/PROJVEGA-480089
    - 原票号：MIRAMAR-1499（Miramar 项目，12-09 由本人迁到 Project Vega）
- **设计文档**
  - Miramar (Vega OS) 觸摸劃線軌跡顯示方案
    - 路径：`~/workspace/vml/repo1/Miramar-Touch-軌跡顯示方案.md`
    - 版本：2026-09-08 06:09 UTC（建票后约 20 分钟），之后未更新
    - 内容：方案 A / B / C 对比，建议 A
  - Kiro spec
    - 路径：本地未找到（包目录下没有 `.kiro/`；`~/workspace/vml/repo1/.kiro/specs/` 里只有 vega-recipes-display-pipeline）【待确认】
- **CR / Gerrit**
  - 无 CR
    - 说明：新包，5 个 commit 直接推到 mainline，没有评审记录
  - VegaUIReact-TouchTraceApp（代码仓库）
    - 链接：https://code.amazon.com/packages/VegaUIReact-TouchTraceApp/trees/mainline
    - 本地：`~/workspace/vml/repo1/repo1/src/VegaUIReact-TouchTraceApp`
    - 内容：完整 app，见「设计与实现」
    - 状态：2026-09-09 20:39 PDT 建包，09-15 首次推送代码（仓库备份记录），最后一个 commit 在 09-18（UTC）；Package Builder 没有构建记录，没有 version set 消费
- **关联**
  - VegaUIReact-TextureViewEmbeddedApp
    - 内容：`src/js/DrawingComponent.tsx`，Gesture.Pan + SVG Path 的画线范例
    - 关系：本 app 的起点
  - VegaUIReact-SVG
    - 内容：PanResponder 范例
    - 关系：参考
  - KPI Collector（UPS Performance team）
    - 链接：https://w.amazon.com/bin/view/Vega-UPS-Performance/OE/KPICollector/
    - 关系：客观量测搭配（README 推荐）
  - Vega EFD Touch Response Cookbook
    - 链接：https://w.amazon.com/bin/view/Wiki/VegaTriage/VegaTouchResponseCookbook/
    - 关系：客观量测搭配，按 Inputd → Weston/GWSI → UIFramework 分层定位触摸延迟（README 推荐）

## 背景与目标 (Background & Goals)

- **需求来源**：
  - 2026-09-08，Hardware - Emerging Optics 的 Ben Sun（bensun，JIRA 显示名 JEN YI SUN，Sr. Touch HW Engineer，台北；经理是 Display Engg. 的 Nag Tadepalli / tadepall）在 Miramar 项目建票 MIRAMAR-1499。建票时描述只有一句 "Please help to address this task as our discussion"，具体需求来自此前的讨论，讨论内容没有留档【待确认】。本人当天把票加进 sprint EFD-CN-NPI-Sep2-Sep15 并转为 Open，09-09 转为 In Progress。
  - 本人口述：外部团队的计划外请求，请我帮忙调查 Echo 多模态设备上的 ghost touch 问题。本人属于 Alexa Customers & Tech（经理 James Su / sujames），需求方属于另一个组织【本地验证：phonetool】。
- **需求演变**（票面）：
  - 09-09 需求方评论：轨迹保留到下一次触摸，新触摸时清掉之前的轨迹。
  - 09-16 需求方把这条要求写进描述，同时删掉了一条评论（changelog 记录），内容是「1. 需要支持多点触控；2. 原来的画线工具画不到边缘区域，请帮忙修」。这条评论的发布时间、「原来的画线工具」指哪个工具、删除原因，票面都没有写【待确认】。
  - 09-16 本人追问测试场景，需求方说明两个用途：
    - touch 主观测试，评估 Accuracy 和 Linearity："We primarily rely on this drawing app to conduct Touch Subjective tests."
    - 「新触摸清屏」专门用于 ghost touch 压测：画一个图案留在屏幕上，压测结束后图案还在，说明没有额外触摸；图案消失，说明有新触摸发生，可能是 ghost touch。
- **为什么要做**：
  - Vega OS 没有 Android 开发者选项里那种「显示触摸 / 指针位置」的内建开关；TV 上的 `animated_pointer` 只是盖在内容上的指针指示层，不是轨迹工具（方案文档、首个 commit）。
  - 本人口述：这些设备上没有任何 app 能检测 ghost touch，工程师没有可靠的办法捕获 ghost touch 发生的时间、落点，以及当时系统在做什么。
- **不做会怎样**：触控团队没法在设备上做划线类的主观触控测试和 ghost touch 压测；ghost touch 的定位只能依靠难复现的用户报告（本人口述）。
- **目标**：
  - 在设备上实时画出手指的触摸轨迹（需求描述）。
  - 轨迹保留到下一次触摸；新触摸到来时清掉之前所有轨迹，只留当前这一笔（需求描述）。
  - 记录 ghost touch 的坐标和对应日志，加快 ghost touch 的根因定位（本人口述）。
  - 工具自身的延迟要尽量小并且可量化，能区分「轨迹断了」和「整体延迟」（方案文档、首个 commit）。
- **验收标准**：票面没有成文的验收标准，以需求方确认为准（09-17 "The drawing app can work properly"）。
- **非目标**：
  - 原生 VUI / Kepler C++ 版本（方案 B）：方案文档把它列为严谨评估平台跟手延迟的方向，本次不做。
  - 客观量测：README 推荐搭配 KPI Collector 和 Touch Response Cookbook，不放进本 app。
  - 多点触控：需求方提过后删除，本次不做。

## 技术难点与约束 (Challenges & Constraints)

- **没有 Echo 开发经验**（本人口述）：靠 AI 工具补上，见「方案选型」。
- **平台没有现成能力**：Vega OS 没有内建的触摸可视化，只能自己写画线 app（方案文档）。
- **测量工具不能污染测量**：RN 画线多一层 JS bridge，会额外带来约 1 帧以上的绘制延迟。主观看到的跟手性 = 平台真实延迟 + app 自身延迟，容易把 app 的问题误读成平台的问题（方案文档、README）。
- **react-native-svg 在 Vega 上的两个行为**（首个 commit，实机复现）：
  - `<Svg>` 只给 `style={{flex: 1}}` 时拿不到尺寸，`<Path>` 更新后不触发 native 重绘：画完的线屏幕上没有，要等下一次触摸才出现，看起来像「渲染慢一拍」。
  - 从 React 树里删掉 `<Path>`，state 确实空了，屏幕上的线却还在。
  - 两个问题只在「先画线、再点清除」的顺序下暴露，第一轮测试按相反顺序做，全部漏掉。
- **手势库的线程模型**：GestureHandler 2.x 在装了 Reanimated 的项目里会把回调当 worklet 在 UI 线程执行，那里调 `setState` 不安全（首个 commit）。
- **起笔不能被吞**：手势的位移阈值会吃掉一段起笔（首个 commit）。
- **画线后按钮点不动**：PanResponder 不放出 responder 时，画过线之后控制条按钮就点不动了（`TraceCanvas.tsx` 注释）。
- **两个后端的采样密度差别很大**：同一条 inputd-cli 合成 swipe，PanResponder 只有 2–4 个采样点，GestureHandler 有 70 个，PanResponder 会把轨迹退化成几段直线（README；合成事件，真实手指可能不同）。
- **长轨迹的性能**：每个采样点都要立刻重绘，path 字符串如果每帧整条重建，长轨迹会退化成 O(n²)（README、`useTraceRecorder.ts`）。
- **纯触摸设备**：反复对比同一条线时，每次都要伸手点「清除」，忘了点还会留下旧线（commit 70c81b3）。
- **屏幕尺寸**：控制条 7 个按钮在 480 宽的屏上放不下一行（commit 70c81b3）。
- **部署约束**（README）：rootfs 在 user / userdevsigned 构建上是只读 overlay，vpkg 要推到 `/tmp` 或 `/data`；`vlcm launch-app` 的 URI 必须带 `orpheus://`，否则静默失败，设备日志里查不到任何记录。
- **合成事件不能当性能读数**：inputd-cli 注入的事件间隔本身不均匀，它产生的 dt / step 只能用来验证功能（README）。

## 方案选型与设计决策 (Design Decisions)

> 本人口述的主线：外部团队临时请我帮忙调查 Echo 多模态设备上的 ghost touch，而设备上没有能检测 ghost touch 的 app。我决定做一个在设备上检测 ghost touch、记录坐标和对应日志的工具。没有 Echo 开发经验，就用 AI 工具补：在 Kiro IDE 里用 spec 功能建项目、写全需求，三天生成可用的第一版；之后一周在真机上调试、优化，和需求方反复迭代，直到检测行为、坐标捕获和日志采集满足他们的要求。下面的细节按方案文档、commit 和票面整理，顺序请本人校订。

1. **建票当天出方案对比**（方案文档，09-08）：
   - A. VegaUIReact（RN）画线 app：易，半天到 1 天。内部范例 `VegaUIReact-TextureViewEmbeddedApp/src/js/DrawingComponent.tsx` 用 `Gesture.Pan()` 抓坐标、用 `react-native-svg` 的 `<Path>` 即时画线，改改就能用。
   - B. 原生 VUI / Kepler C++ 画线 app：中，1 到 2 天。用 `VegaUIFramework` / `VegaUIComponentKit` 的 `Pointer` 事件 + `Canvas.drawPath`，延迟最低。
   - C. `getevent` / `evtest` 抓原始坐标：易，1 小时，只在 host 端输出 x/y，没有画面。
   - **选 A**：目标是看得到轨迹、快速上手，投入产出比最高；观察轨迹是否连续、有没有跳点和断线，A 完全够用。
   - **B 留作后续**：要严谨评估平台跟手延迟时，用原生版把 app 自身延迟降到最低。
   - **否掉 C**：没有画面，不能做主观划线观察，只适合当客观数据对照。
2. **用 Kiro spec 建项目，三天出可用的第一版**（本人口述）：第一个 commit 在 09-09（UTC），基于 DrawingComponent 范例，在 Miramar 实机上跑通。
3. **为了让测量可信做的取舍**（首个 commit）：
   - **两个采集后端，可在 app 内切换**：PanResponder 链路最短，app 自身附加延迟最低，作为默认；GestureHandler 和内部范例同路径，用来对照。两者只在采集环节不同，渲染共用一套代码。README 提醒一轮测试中途不要切后端，两边的 dt 和采样点数不可比。
   - **数据面板**：显示采样间隔 dt（当前 / 最大）和相邻采样点的最大位移 step。dt 明显超过一帧说明采样被卡住，主观上就是「线跟不上手」；step 偏大说明跳点。只靠肉眼分不出「轨迹断了」和「只是整体延迟大」，这两个数字把它们拆开。
   - **落点叠加层**：给每个采样点画一个小圆点，看跳点和断线。
   - **起笔和线程**：GestureHandler 回调强制 `runOnJS(true)` 走 JS 线程，`.minDistance(0)` 加 `onBegin` 让按下即出线；PanResponder 侧对应 `onStartShouldSetPanResponder: () => true`。
4. **绕开 react-native-svg 的两个行为**（首个 commit）：
   - 用 `onLayout` 实测画布尺寸，显式传给 `<Svg>` 的 width / height，不用 `flex: 1`。
   - 「清除」不靠清空数组，而是给 `<Svg>` 换 key（`generation` 自增），强制整棵重建。清除是低频操作，重建开销可以忽略。
5. **先问清场景，再加单笔模式**（09-16）：本人追问测试场景，需求方说明 ghost touch 压测方法后约两小时，单笔模式提交（commit 70c81b3），当天交付：
   - `consistent`（累积，默认）：沿用原行为，所有笔画保留，手动「清除」才消失。
   - `inconsistent`（单笔）：新触摸落笔的瞬间清掉之前所有轨迹，抬手后这一笔保留，直到下一次触摸。压测前画好的图案，只要有任何触摸落下就会被清掉，ghost touch 由此现形。
   - 实现要点：`begin()` 里必须同时清空数组和 bump `generation`，只清数组的话旧线留在屏幕上；模式通过 ref 读取，因为 `begin()` 是依赖为空的 `useCallback`，直接闭包会拿到切换前的旧值；切换模式本身不清屏。
   - 当前模式同时显示在数据面板上，截图能看出结果是哪种模式下得到的。
6. **需求变更**（09-16，票面）：需求方删掉了「多点触控、边缘区域画不到」那条评论，改为在描述里写入「保留到下一次触摸、新触摸清屏」。改前改后见「背景与目标」，原因【待确认】。
7. **加最近一次触摸的时间戳**（09-18，关票后，commit e9baa21）：数据面板第三行显示最近一次 touch 事件的时间。用 `toLocaleTimeString()` 跟随设备的 locale 和时区，显示的就是系统时间；毫秒单独补，因为 Hermes 的 `Intl` 不保证支持 `fractionalSecondDigits`。面板上的时间因此能直接和设备日志的时间戳对上【推断：用途按本人口述的「记录对应日志」理解，commit message 只有标题】。

**被否掉的方案及理由**：
- 方案 C（getevent / evtest）：没有画面，不能做主观划线观察。
- 方案 B（原生 VUI）：工作量更大，本次目标是快速看到轨迹；留作严谨延迟评估的方向。
- 只用 GestureHandler：多一层手势识别开销，所以默认用链路最短的 PanResponder；但 PanResponder 的采样点少得多，所以两个后端都保留、可切换（README 建议看连续性时用 GestureHandler）。
- `<Svg>` 只用 `flex: 1`：拿不到尺寸，不重绘。
- 清空 stroke 数组来清屏：屏幕上的旧线不会消失。
- 一直累积、靠手动清除：纯触摸设备上不方便，也支撑不了 ghost touch 压测，所以加了单笔模式。

## 设计与实现 (Design & Implementation)

- **包**：`VegaUIReact-TouchTraceApp`，React Native 0.72 + `@amzn/react-native-kepler`；app id `com.amazondeveloper.touchtraceapp`，组件 `com.amazondeveloper.touchtraceapp.main`，manifest 标题 "Touch trace viewer for subjective touch latency testing"。构建目标 armv7，build-tools 带 multimodal sysroot `VodkaSysrootArtifactsArmv7-mm`，产物 `build/armv7-release/touchtraceapp_armv7.vpkg`。依赖 VegaUIReact-SVG 13.x、VegaUIReact-GestureHandler 2.x、VegaUIReact-Reanimated 3.x（GestureHandler 的 worklet 依赖）。
- **代码结构**（`src/js/`）：
  - `App.tsx`：设置状态（颜色、线宽、落点、数据面板、后端、模式），组装三层 UI；切换后端前先收掉手上的笔画，避免残留半截轨迹。
  - `TraceCanvas.tsx`：两种后端的触摸采集 + SVG 渲染。所有触摸由外层 View 接收，SVG 层 `pointerEvents="none"`，坐标始终相对同一个 View，不会因为命中不同子节点而漂移。PanResponder 允许其他 view 夺取 responder，画过线之后控制条按钮照样能点。GestureHandler 设了 `maxPointers(1)`，只画单指轨迹。
  - `useTraceRecorder.ts`：轨迹数据、增量拼接 path、dt / step 统计、`generation`、单笔模式的清屏逻辑。
  - `ControlBar.tsx`：顶部控制条，按钮放不下一行时自动折行。
  - `StatsPanel.tsx`：底部数据面板，`pointerEvents="none"`。
  - `types.ts`：类型和颜色、线宽常量。
- **界面**：画布铺满全屏，隐藏状态栏；顶部是常驻的作者行 "Author: caoxicz (Cao, Xi)" 和控制条，容器 `pointerEvents="box-none"`，空白处照样能划线；底部是数据面板。
  - 控制条：清除、累积 | 单笔、色块（绿 / 黄 / 红 / 白 / 青）、线宽（1 / 2 / 4 / 8 px）、落点、数据、PanResp | Gesture。
  - 数据面板：后端、模式、笔画数、采样点数；最近落点的坐标、dt 当前 / 最大、step 最大；最近一次触摸的时间（系统时间，精确到毫秒）。
- **性能**：path 的 `d` 增量拼接，不每帧整条重建；采样点在 ref 里就地 push，不每帧复制数组；数据面板 200 ms 节流刷新，轨迹本身不节流。
- **和本人口述的对应**：
  - 「检测 ghost touch」：单笔模式下任何新触摸（包括 ghost touch）都会清掉之前的图案，图案消失就说明发生过触摸；数据面板同时留下这次触摸的坐标和时间【本地验证：源码；判定方法来自需求方的描述】。
  - 「记录坐标」：数据面板实时显示最近一个采样点的坐标；采样点保存在内存里，app 不写文件【本地验证：源码】。
  - 「日志采集」：包里提供 `brazil-build device:log`（`adb shell journalctl -o short-precise -f`），在 host 端跟随设备日志，配合面板上的毫秒时间戳对齐 ghost touch 发生的时刻；app 本身不写日志【本地验证：package.json、源码】。
- **辅助脚本**（package.json）：`device:run`（停旧进程 → 推包安装 → 启动）、`device:shot`（screenshooter 截图并拉回本地）、`device:log`（跟随设备日志）。
- **评审**：没有 CR，没有评审记录。

commit 记录（全部由本人提交，直接推到 mainline）：

| 日期（UTC） | commit | 内容 |
|---|---|---|
| 09-09 | df8a558 | 第一版：双后端、数据面板、清除 / 颜色 / 线宽 / 落点，绕开 react-native-svg 的两个行为 |
| 09-15 | f13332f | README：从拿代码、从零建 workspace 到只用 vpkg 安装的完整步骤 |
| 09-16 | 70c81b3 | 轨迹保留模式（累积 / 单笔），控制条自动折行，模式显示在数据面板上 |
| 09-16 | 2f097c0 | 控制条上方加作者行，控制条改为跟随布局，不再依赖硬编码偏移 |
| 09-18 | e9baa21 | 数据面板显示最近一次触摸的时间戳 |

## 验证 (Verification)

| 项目 | 方法 / 结果 | 验证状态 |
|---|---|---|
| 构建 | 每个 commit 的 [Test] 写明 `brazil-build release` 通过（lint、tsc、vpkg 打包）；09-18 03:26 UTC 的本地构建日志 exit_code 为 0 | 本地验证 |
| 画线、清除、颜色、线宽、落点、后端切换 | Miramar（armv7l、Vega OS 1.1、1280x720）上用 vpm / vlcm 安装，inputd-cli 注入合成触摸，screenshooter 逐帧确认；两个后端都能采集和渲染 | 实机验证（首个 commit） |
| react-native-svg 的两个问题 | 按「先画线、再清除」的顺序复测：画完立即显示，清除后能继续画 | 实机验证（首个 commit） |
| 累积 / 单笔模式 | Miramar 上 4 步：累积画 2 笔都保留（笔画 2）→ 切单笔画 1 笔，旧的消失（笔画 1）→ 单笔再画一笔，替换上一笔（笔画 1）→ 切回累积画 2 笔（笔画 3），同时确认切换模式本身不清屏 | 实机验证（commit 70c81b3） |
| 作者行 | 能渲染，那一带能划线，控制条在新位置能点 | 实机验证（commit 2f097c0） |
| 触摸时间戳 | commit 只有标题，没有测试记录；提交前 2 分钟的本地构建通过 | 本地验证（构建）；实机待确认 |
| 需求方验收 | 09-17 Ben Sun："The drawing app can work properly" | 实机验证（需求方执行，用例细节未记录） |
| 真实手指的 dt / step | README 说明合成事件的读数不能当平台性能，要用手指划；没有手指实测的数据记录 | 待确认 |
| Miramar 以外的设备 | JIRA Devices Affected 有 Brioche；本人口述可在全部 Echo 多模态设备上运行；仓库没有其他设备的实测记录 | 待确认 |
| ghost touch 压测实战 | 没有压测结果、抓到的 ghost touch 或对应日志的记录 | 待确认 |
| 多点触控、边缘区域 | 需求方提过后删除，没有测 | 未覆盖 |

## 交付与发布 (Rollout)

- **交付方式**：09-16 在 JIRA 上通知需求方按代码仓库 README 安装，抄送 James Su（sujames，本人经理）、Qian Han（hanqian，本组 TPM）、Nag Tadepalli（tadepall，需求方经理）。09-17 本人把 assignee 转给需求方验证，需求方确认后把票置为 Resolved / Done。
- **安装路径**（README）：
  - 有 Brazil workspace：`brazil-build release`，再 `brazil-build device:run`。
  - 只有 vpkg：三条 adb 命令，`adb push` 到 `/tmp`，`vpm install --force`，`vlcm launch-app orpheus://com.amazondeveloper.touchtraceapp.main`。
  - 先 `terminate-app` 再启动，避免 `launch-app` 只把旧进程切到前台、看到的还是旧 bundle。
- **发布通道**：不进设备镜像，没有 version set 或 pipeline，Package Builder 没有构建记录，靠侧载使用。
- **兼容与回滚**：独立 app，不改系统组件，卸载即回滚【推断】。
- **票的迁移**（12-09）：本人把 MIRAMAR-1499 迁到 Project Vega，成为 PROJVEGA-480089：类型改为 New Feature，组件从 Touch 改为 Graphics & Display，Devices Affected 设为 Brioche、Miramar，去掉标题里的 [Miramar] 前缀。迁移时工作流从 AuCC Workflow 换成 DEVICE OS Workflow，状态随之从 Resolved 变成 Created，resolution 仍是 Done。

## 影响 (Impact)

- **本人口述**：工具已在使用；可在全部 Echo 多模态设备上运行，任何调查 ghost touch 报告的团队，都能在问题发生的那一刻拿到触摸坐标和周边日志，不再依赖难复现的用户报告。
- **需求方的使用**（票面）：主要靠这个 app 做 touch 主观测试（Accuracy、Linearity）；单笔模式用于 ghost touch 压测；09-17 确认可用。
- **补上平台空白**：Vega OS 没有内建的触摸可视化（方案文档）；本人口述此前这些设备上没有能检测 ghost touch 的 app，本工具补上了这块空白。
- **设备覆盖**：构建目标 armv7，链接 multimodal sysroot，同一 sysroot 的 Echo 多模态设备都能装同一个 vpkg【推断】；实机记录只有 Miramar【待确认：补充实测过的设备】。
- **交付速度**：本人口述三天出可用版本、约十天交付；票面上建票（09-08）到交付（09-16）8 天，到需求方确认（09-17）9 天，到最后一个 commit（09-18）10 天。
- **跨组织支持**：需求方在 Hardware - Emerging Optics，本人在 Alexa Customers & Tech，这是计划外的跨组织支持（本人口述 + phonetool）。
- **量化数据**（使用人数、抓到的 ghost touch 数量、定位提速）：待确认。

## 遗留与后续 (Open Items)

1. **README 过期**：仍写着「这个包目前还没进 GitFarm」。这句话写于 09-15 09:46 UTC，半小时后代码就推到了 GitFarm（仓库备份记录），之后一直没改【本地验证：README 与 repo-info】。
2. **JIRA 状态**：迁移后显示 Created，和 resolution Done 对不上，需要重新流转到 Resolved / Closed【本地验证：changelog】。
3. **多点触控、边缘区域画不到**：需求方提过又删掉，是否还要做、边缘问题是否存在【待确认】。
4. **方案 B（原生 VUI 版本）没做**：严谨评估平台跟手延迟时，RN 自身约 1 帧的绘制延迟仍会混进结果。
5. **设备覆盖**：Miramar 以外的实测记录待补。
6. **没有 version set / pipeline**：每次更新都要手动重新打包、分发。
7. **时间戳改动没有实机测试记录**（commit e9baa21）。
8. **Kiro spec 文件位置待确认**，找到后补进 Asset Links。

## Lessons Learned

> agent 起草，待本人定稿。

- 先确认平台有没有现成能力（Vega OS 没有「显示触摸」开关），再找内部范例改。从范例出发，能很快在真机上跑起来。
- 动手前问清测试场景。「新触摸清屏」这一句需求背后是 ghost touch 压测的判定方法，问清之后两小时就做完，当天交付。
- 做测量工具，先证明工具本身不污染测量：把 app 的附加延迟和采样密度显式暴露出来（dt / step 面板、双后端对照），否则会把工具的问题误读成平台的问题。
- Vega 上 react-native-svg 的两个坑：`<Svg>` 要显式尺寸；删除 `<Path>` 不会擦掉屏幕上的线，要换 key 重建。两个都只在「先画、再清除」的顺序下暴露，测试顺序要覆盖真实的操作顺序。
- 用 inputd-cli + screenshooter 可以不碰屏幕地验证 UI，但合成事件只用来验证功能，不能当性能读数。
- 交付给外部团队的工具，要让没有 Brazil workspace 的人也能用：README 里写清只用 vpkg、三条 adb 命令的安装路径。

## 简历要点 (Resume)

> 已脱敏：设备代号改为通用表述，不含 JIRA / CR 编号和内部包名。STAR，中英各一。

- **中文**：外部触控硬件团队临时求助排查 Amazon Echo 智能屏设备上的 ghost touch，而平台没有内建的触摸可视化，也没有能检测 ghost touch 的工具。我此前没有 Echo 开发经验，借助 AI 规格驱动开发 3 天做出可用版本、约 10 天独立交付设备端触摸轨迹工具：「新触摸即清屏」让压测中的 ghost touch 一眼现形，同时记录触摸坐标和毫秒级时间戳并配套设备日志采集，需求方已将它用于 ghost touch 压测和触控准确度、线性度验证。
- **English**: When an external touch hardware team asked for help chasing ghost touches on Amazon Echo smart display devices, which had no built-in touch visualization and no tool that could detect ghost touches, I ramped up with no prior Echo experience using AI spec-driven development and single-handedly delivered an on-device touch trace tool in about ten days, with a working version in three. Its clear-on-new-touch mode makes any ghost touch visible during stress tests while recording the touch coordinates and a millisecond timestamp alongside device log capture, and the requesting team now uses it for ghost touch stress testing and touch accuracy and linearity validation.
