# our-time 进度追踪

## 2026-07-03
- 项目启动，确认为纯前端单 HTML 文件方案（localStorage 存储，双击即用）
- 创建项目文件夹 `our-time/`
- 完成第一阶段（核心框架 + 倒计时）：`our-time-v1.html`
  - 功能1：恋爱天数大卡片，根据 localStorage 中纪念日自动计算，含柔和脉动动画
  - 功能2：下一个纪念日倒计时，内置15个里程碑（1/7/30/50/99/100/200/300/365/500/520/730/1000/1314/2000天），自动找最近的一个
  - 功能3：纪念日设置面板，首次访问自动弹出引导，之后点击⚙️按钮修改，日期选择器
  - 功能4：页面底部实时时钟，每秒更新日期+时间
  - 当天如果是纪念日，卡片变为庆祝模式（金色边框、🎉图标、"就是今天！"）
  - 设计：白色系 + 柔和玫瑰色点缀(#d99898)，圆角卡片，响应式（桌面居中480px/移动端全宽）
  - 文件：`our-time-v1.html`（19KB，670行，零依赖）
- 后续阶段：第二阶段（时间轴+相册）、第三阶段（日记留言+日期提醒）

- 完成第二阶段（重要日期 + 故事时间轴）：`our-time-v2.html`
  - 新增Tab导航栏：🏠首页 / 📅重要日期 / 📖我们的故事，三个标签页切换
  - 功能1 — 重要日期提醒：
    - 添加重要日期（名称、日期、图标、每年重复开关），弹窗表单
    - 按"最近的在最上面"排序，自动计算距今多少天
    - 每年重复类型（生日/节日）自动调整年份到下一次发生
    - 7天内到期显示橙色强调，当天显示🎉庆祝标记
    - 支持编辑和删除（删除前确认弹窗）
  - 功能2 — 我们的故事时间轴：
    - 竖向时间线设计，左侧连接线+圆点，右侧故事卡片
    - 每条记录含标题、日期、描述文字，按时间正序排列
    - 支持编辑和删除
  - 保留首页全部功能（恋爱天数、里程碑倒计时、纪念日设置、实时时钟）
  - 数据全存 localStorage，三个模块数据独立
  - 设计保持一致：白色系+玫瑰色主题，响应式布局，文件39KB/1005行

- **Bug修复 + 功能增强**：`our-time-v3.html`
  - 🐛 Bug修复：
    - 修复故事表单 ID 冲突（`storyFormTitle` 被 modal 标题 div 和 input 共用 → 改为 `storyFormModalTitle` + `storyFormTitleInput`）
    - 修复重要日期卡片无法编辑（已添加 onclick 点击编辑）
    - 修复 × 删除按钮无效（增大按钮尺寸，添加 `event.stopPropagation()` 防止冒泡）
  - 🌙 农历/节气/节假日引擎（纯 JS 实现，离线可用）：
    - 内置 1900-2100 年农历数据表（201条编码记录），支持公历→农历转换
    - 24节气自动计算（小寒/大寒/立春…冬至）
    - 法定节假日（元旦/春节/清明/劳动节/端午/中秋/国庆等）+ 传统节日（元宵/七夕/重阳/除夕）
    - 所有日期下方显示农历日期，法定节假日/节气橙色标签，双休日粉色标签
    - 日期选择器下方实时预览农历+节假日
    - 节假日日期卡片有特殊背景色（橙底）+ 双休日卡片有粉色背景
  - ↕️ 重要日期排序：
    - 每个日期卡片右侧新增 ▲▼ 上下移动按钮
    - 点击可在列表中调整顺序，首尾自动禁用
  - 文件：`our-time-v3.html`（48KB，785行，零依赖）

- **Bug修复版**：`our-time-v4.html`
  - 🐛 确认并修复 3 个关键 Bug：
    1. **删除功能失效**：确认对话框的 `closeConfirm()` 函数会先将回调变量设为 `null`，然后才判断 `if(confirmCallback)`——永远是 null，无法执行删除。
       → 修复：先保存回调到局部变量 `var fn = _confirmCallback`，清空后执行 `if(typeof fn==='function')fn()`
    2. **故事保存失败**：改用独立 ID `storyTitle`/`storyDate`/`storyContent`/`storyEditId`，避免与任何其他元素 ID 冲突；`saveStoryForm()` 增加了元素存在性检查
    3. **排序箭头无效**：重构为 `moveDateUp()`/`moveDateDn()` 两个独立函数，用 `for` 循环替代 `Array.findIndex` 提高兼容性
  - 🌙 农历改为简化方案：
    - 24节气数据改为 2025-2027 年硬编码（精确匹配，无浮动误差），`getHolidayTags()` 统一返回标签
    - 日期输入框下方显示一行灰色小字（农历 + 节气/节假日），`onchange` 实时更新
  - 🔧 架构修复：移除了错误的 IIFE 包装（导致 onclick 属性找不到全局函数），改用 `'use strict'` 顶层声明
  - 所有删除流程测试通过：× 按钮 → 确认弹窗 → 删除按钮 → 数据写回 localStorage → 界面刷新
  - 文件：`our-time-v4.html`（47KB，921行，零依赖）

- **Bug修复 + 自定义日历组件**：`our-time-v5.html`
  - 🐛 Bug 1 — 排序箭头修复：
    -  根本原因：`swapDateItems` 交换原始数组中的位置，但 `renderDates` 总是按 `daysRemaining` 重新排序，交换位置被覆盖
    -  修复方案：每条数据增加 `sortOrder` 字段，`moveUp`/`moveDn` 改为交换两个条目的 `sortOrder` 值，`renderDates` 第一关键字按 `sortOrder` 排序
  - 🐛 Bug 2 — undefined 修复：
    -  根本原因：`solarToLunar` 对部分边界日期返回 `month:0` / `day:0` / `day:32`，`LMON[0]` 和 `LDAY[0]` 是空字符串 `''`，某些中文名称数组缺项为 `undefined`
    -  修复方案：`getLunarStr` 增加多层守卫——先 try/catch 包住，检查 month 1-12 范围、day 1-30 范围，检查 `LMON[m]` 和 `LDAY[d]` 非空才拼接，否则返回 `''`
  - ✨ 功能改进 — 自定义日历组件：
    -  替换所有 `<input type="date">` 为自定义弹出日历
    -  当月日期网格（7×6），顶部 ◀ 年/月 ▶ 导航
    -  每个日期格下方小字显示对应农历日（初一到三十/廿九），月初显示月名（如"正月"）
    -  节假日（元旦、春节等）→ 红色标注；节气（小暑、冬至等）→ 绿色标注
    -  非当月日期灰色显示，今日有圆点标记，选中日期粉色高亮
    -  内置 2025-2027 年精确节气数据（72条），所有日期均可离线显示
    -  点击日历外部或选择日期后自动关闭
    -  4 个日期字段共享同一套日历组件（设置页、重要日期、故事表单）
  - 文件：`our-time-v5.html`（约 920 行，零依赖）

- 🐛 日历截断 + 阴历修复：`our-time-v6.html`
  - 📍 日历弹窗定位：`.cal-popover` 从 `position:absolute` 改为 `position:fixed`，`calOpen` 中用 JS 计算屏幕坐标（下方空间不够时自动翻转到上方），`z-index:160` 高于 modal sheet
  - 🌙 阴历引擎：v6 第二版彻底废弃自研 bitfield 算法，改为引入成熟开源库 [lunar-javascript](https://github.com/6tail/lunar-javascript)（6tail），CDN 加载 `lunar.js`
    - 调用方式：`Lunar.fromDate(new Date())` → `.getMonthInChinese()` / `.getDayInChinese()` / `.getJieQi()`
    - 自研代码全部移除：`LDATA`（201条bitfield）、`lYDays`/`lLeap`/`lMDays`/`solarToLunar`、2025-2027节气硬编码 `TMAP`
    - 节气检测改用 library 的 `.getJieQi()`，精确且自动覆盖所有年份
    - 日历单元格优先显示节气名（如"小暑"），其次显示农历日（"初二"），初一日显示月名（"五月"）
  - 文件：`our-time-v6.html`（47KB，698行，依赖 CDN lunar.js）

- 📅 日历架构重写：`our-time-v7.html`
  -  问题：v6 的 `position:fixed` 内联 popover 在 modal sheet 滚动容器内坐标计算出错 → 日历空白
  -  方案：彻底废弃内联 popover，改为**单一独立日历 overlay**（`z-index:300`，`position:fixed;inset:0`，flexbox 居中）
  -  所有日期字段（首页设置 / 设置页 / 重要日期 / 故事）共用一个日历 overlay
  -  `calOpen()` 自动检测当前打开的 modal 来推断目标 hidden input
  -  日历支持 ◀▶ 月导航、点击选日高亮、底部「取消」「✓ 确定」按钮
  -  阴历库 lunar-javascript 不变，增加 `typeof Lunar==='undefined'` 守卫防止 CDN 加载失败时崩溃
  - 文件：`our-time-v7.html`（47KB，657行，依赖 CDN lunar.js）

## 2026-07-04

- 🎉 **第一阶段正式完成**，v7 为稳定版
  - 项目初始化：更新 `CLAUDE.md`（以 v7 为基准）、写入永久记忆、清理 v1-v6 旧文件
  - 当前文件：`our-time-v7.html` + `CLAUDE.md` + `progress.md`
  - 保留功能：3 Tab（首页 / 重要日期 / 故事）、自定义居中日历 overlay、lunar-javascript CDN 农历
  - v7 核心架构：单一独立日历 overlay（z-index:300）、calOpen() 自动检测 modal、sortOrder 排序、确认对话框先保存回调再执行
  - 后续方向：第二阶段（时间轴 + 相册）、第三阶段（日记留言 + 日期提醒）

- 📅 日历日期选择器双模式改造（方式一：键盘输入 + 方式二：日历点选，数据互通）
  - **方式一 — 直接输入文字**：
    - 4 个日期字段从 `<div>` 改为 `<input type="text">` 文本框，支持键盘直接输入
    - 智能解析 `parseDateInput()`：识别 8 位连续数字（`19991020` → 1999年10月20日）、中文格式（`1999年10月20日`）、横线格式（`1999-10-20`）、斜线格式（`1999/10/20`）
    - `validateDate()` 校验年月日合法性（年1900-2100、月1-12、日按当月天数）
    - 失焦或按回车时自动触发 `handleDtInput()` → 解析 → 格式化显示 → 更新 hidden input → 刷新农历/节假日提示
    - 非法日期（如 `0230`）输入框变红 + 下方显示红色错误提示 "日期不合法，请输入如 19991020"
  - **方式二 — 点击日历图标展开日历**：
    - 日历标题 "YYYY年MM月" 改为可点击按钮 `cal-title-btn`
    - 点击标题 → 年份列表视图 `calRenderYears()`（当前年为中心 ±10年，4列网格，选中年高亮）
    - 选中年 → 月份视图 `calRenderMonths()`（12个月，4列网格）
    - 选中月 → 回到日期视图 `calRenderDays()`
    - ◀▶ 箭头根据当前视图自动切换行为（days: 翻月、years: 翻21年、months: 翻年）
    - 新增后退按钮 `calBack()`，在年份/月份视图显示，可逐级返回
  - **两种方式数据互通**：
    - 日历打开时优先读取文本框内容（`parseDateInput`），自动定位到对应年月
    - 日历确认后同步写入文本框 + hidden input + 农历提示
    - 文本框输入后打开日历时自动跳转到输入的年月
  - **代码架构**：
    - `DT_MAP` 映射表统一管理 4 组日期字段（input / prefix / hidden / hint / err）的对应关系
    - `dtInfo()` 根据 input 元素 ID 自动查找映射
    - `calUpdateDisplay(prefix, date)` 统一更新文本框值 + 农历/节气提示
    - 所有旧版 `dt-field`/`dt-val`/`dt-arrow`/`DtVal` 引用全部清理，零残留
  - 文件：修改 `our-time-v7.html`、同步 `index.html`

- 📅 日历导航与布局优化：
  - **问题一：年月选择视图布局重写**
    - 年份列表：3列 × 3行可见（共21年可滚动），字体 1.1rem，选中高亮粉色背景，当前年加粗边框
    - 月份视图：4列均匀分布（1-4月/5-8月/9-12月），字体 1.05rem，等宽居中
    - `.cal-yr-grid` `grid-template-columns:repeat(3,1fr)` + `max-height:210px;overflow-y:auto`
    - `.cal-mo-grid` 保持 4 列，item padding 加大至 18px
  - **问题二：顶部按钮统一为左右各两个**
    - 新结构：`[◀◀] [◀] [标题] [▶] [▶▶]`，全部使用 `.cal-nav-btn`（32×32 圆形，统一风格）
    - 日历视图（days）：◀◀=上一年、◀=上一月、▶=下一月、▶▶=下一年，全部可用
    - 年份视图（years）：◀◀/▶▶=翻页（±21年），◀/▶=disabled（`opacity:.25`）
    - 月份视图（months）：◀◀/▶▶=切换年份，◀/▶=disabled
    - 标题点击：days→years、months→days、years 不可点击
  - **代码清理**：
    - 移除 `calPrev()`/`calNext()`/`calBack()`，替换为 `calPrevYear()`/`calPrevMonth()`/`calNextMonth()`/`calNextYear()` 四个上下文感知函数
    - `calRender()` 统一管理按钮 disabled 状态 + title 提示文字
    - 移除 `.cal-back` CSS 类
  - 文件：修改 `our-time-v7.html`、同步 `index.html`

- 📅 年份/月份视图宽度修复 + 翻页优化：
  - **根因**：年份/月份视图首次渲染为 `<div class="cal-yr-grid">` wrapper 嵌套在 `#calGrid` 内，而 `#calGrid` CSS 为 `grid-template-columns: repeat(7,1fr)`，导致 wrapper 被压缩在 1/7 列宽中
  - **修复**：彻底移除 `.cal-yr-grid` / `.cal-mo-grid` wrapper 类，年份/月份 item 直接作为 `#calGrid` 子元素渲染
  - `calRender()` 根据视图动态设置 `#calGrid` 内联 `grid-template-columns`：days→`repeat(7,1fr)`、years→`repeat(3,1fr)`、months→`repeat(4,1fr)`
  - 年份视图：从 21 条可滚动 → 9 条每页（3×3），去掉滚动条，◀◀/▶▶ 按 ±9 翻页
  - `.cal-yr-item`/`.cal-mo-item` 增加 `display:flex;align-items:center;justify-content:center` 确保文字完美居中
  - 文件：修改 `our-time-v7.html`、同步 `index.html`
