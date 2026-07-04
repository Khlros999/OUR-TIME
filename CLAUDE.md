# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

恋爱纪念日单页应用，`our-time-v7.html` 双击浏览器打开，**依赖 CDN lunar.js + 本地 localStorage**，无服务器。

### 功能模块（3 个 Tab）

| Tab | 功能 |
|---|---|
| 🏠 首页 | 恋爱天数大卡片、里程碑倒计时、纪念日设置（⚙️） |
| 📅 重要日期 | 可排序的日期提醒列表（生日/节日等） |
| 📖 我们的故事 | 竖向故事时间轴 |

## 数据存储

每个 Tab 访问前自动从 localStorage 加载，所有 key 前缀 `ourtime_`：

| key | 内容 |
|---|---|
| `ourtime_startDate` | `"YYYY-MM-DD"` |
| `ourtime_importantDates` | `[{id, name, date, emoji, repeatYearly, sortOrder}, …]` |
| `ourtime_stories` | `[{id, title, date, content}, …]` |

## 农历

CDN 引入 [lunar-javascript](https://github.com/6tail/lunar-javascript)（6tail），`<head>` 中 `<script src="https://cdn.jsdelivr.net/npm/lunar-javascript/lunar.js">`。

核心 wrapper：
```javascript
function getLunar(date){ return Lunar.fromDate(date); }       // 可能为 null
function getLunarStr(date){ return '五月二十'; }              // 完整月+日
function getLunarDayText(date){ return '小暑' or '初二'; }    // 日历格用
```

所有调用农历处需检查 `getLunar()` 返回非 null。节气通过 `.getJieQi()` 获取。

## 日历组件（单一居中 overlay）

架构：所有日期字段共用一个 `<div class="cal-overlay">`（`z-index:300`，`position:fixed; inset:0`，flexbox 居中）。

| 函数 | 作用 |
|---|---|
| `calOpen()` | 自动检测当前打开的 modal 推断目标 hidden input，弹出日历 |
| `calRender()` | 重绘 7×6 日历网格（含 prev/next 月填充） |
| `calPick(y,m,d)` | 点击日期格 → 高亮选中 |
| `calConfirm()` | 确定 → 写入目标 hidden input + 更新字段显示 + 关闭 |
| `calClose()` | 取消 → 直接关闭，不修改 |

`calOpen()` 通过检查 `settingsModal` / `dateFormModal` / `storyFormModal` 哪个 `.active` 来推断目标字段。日历有 ◀▶ 月导航和底部「取消」「✓ 确定」按钮。

## 已知陷阱

1. **确认对话框回调**：必须 `var fn = _cb; hideConfirm(); fn()` —— 先保存再清空再执行。反序会导致回调永远不执行。

2. **重要日期排序**：上下移动交换两个条目的 `sortOrder` 数值字段，不交换数组位置。`renderDates` 主要按 `sortOrder` 排。新条目 `sortOrder = Date.now()`。

3. **CDN 守卫**：`getLunar()` 必须以 `typeof Lunar === 'undefined'` 检查，防止 CDN 加载失败时页面崩溃。

4. **日历不嵌套**：`.cal-overlay` 在 `<body>` 最外层，不在任何 modal 内部。z-index 300 > modal 100 > footer 10。确认对话框 z-index 400。

5. **不创建新版本号**：除非用户明确要求新建文件，否则直接修改 `our-time-v7.html`。
