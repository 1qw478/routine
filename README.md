# 日常作息仪表盘（Routine）

一个单文件网页 App，给手机浏览器用。核心是**必要时间计时器**：吃饭、通勤、洗漱这些必需但没产出的时间先记下来，剩下多少时间，再按固定比例分给工作 / 社交 / 变帅 / 运动 / 休息。

## 打开

**线上（任何网络都能开，推荐）**

```
https://1qw478.github.io/routine/
```

**局域网（电脑开着时，同 WiFi）**

```
http://10.201.117.129:8787
```

加到手机桌面：浏览器右上角 `☰` → 「添加到桌面」。之后从桌面图标点开，全屏无地址栏，**断网也能用**（Service Worker 已缓存整个 App）。

## 时间怎么分

一天 **16 小时**（24h 减 8h 睡眠），再减去「必要时间」，剩下的按比例分：

| 项目 | 比例 | 说明 |
|---|---|---|
| 工作 | 6 / 12 | 主项 |
| 社交 | 0.75 / 12 | 约 45 分钟档 |
| 变帅研究 | 0.75 / 12 | 约 45 分钟档 |
| 运动 | 1 / 12 | 1 小时档 |
| 休息 | 3.5 / 12 | 兜底，含发呆、娱乐、无产出时间 |

**睡觉固定 8 小时，不参与分配。**

举例：必要时间记了 2 小时 → 可分配 14 小时 → 工作 7h、社交 53m、变帅 53m、运动 1h10m、休息 4h5m。

必要时间每记一笔，上面所有目标就实时重算——不用手动改任何数字。

## 七张卡

1. **必要时间**（虚线边框）— 吃饭 / 通勤 / 洗漱。点「开始」就走表，点「暂停」停下。它不设目标，只显示「今日已用」和「可分配」。
2. **睡觉** — 固定 8h，想记就记，不记也不影响别的。
3. **工作**
4. **社交**
5. **变帅研究**
6. **运动**
7. **休息**

每张卡：大号计时、进度条、「目标 / 还差多少」、开始-暂停、`+15m` `+1h` 补录、清零。

## 计时怎么算

- 用**绝对时间戳**，不是 `setInterval` 累加。锁屏、切后台、关页面、刷新，时间都不会丢。
- 只在页面打开时走。关掉就停，回来接着算（超过 16 小时的残留不恢复，避免第二天串时间）。
- 忘了计时就用 `+15m` / `+1h` 补录。
- 关页面时会自动存盘；每 30 秒也会存一次。

## 统计

- **今日时间轴**：24 列 × 7 行热力块，看一天的时间落在哪几个小时。
- **近 14 天**：每格数字 = 当天该项目分钟数。
- **近 7 天完成率**：柱状图。
- **连续达标天数**：单个项目达到目标 80% 就算当天达标。
- **导出 / 导入**：JSON 备份，换手机或清缓存前先导出。

## 快捷键（电脑上）

`1`–`7` 开始 / 暂停对应卡片，`空格` 全部暂停。

## 数据存在哪

浏览器 `localStorage`，只在本机，不上传任何服务器。

注意：**不同网址是不同的存储空间**。`1qw478.github.io` 和 `10.201.117.129:8787` 各自独立，数据不互通。搬家用「导出」存一份，到新地址「导入」。

换浏览器或清缓存会丢，重要的话用「导出」存一份。

## 文件

- `index.html` — 整个 App，无外部依赖
- `sw.js` — Service Worker，离线缓存
- `manifest.json` + `icon-192.png` / `icon-512.png` / `apple-touch-icon.png` — 添加到桌面用的图标
- `start-server.vbs` — 局域网版：无窗口启动本地服务（端口 8787）

## 部署

仓库 `1qw478/routine`，GitHub Pages 自动构建，分支 `main`、根目录。改完 push 即可上线，约 1 分钟生效。

离线缓存策略：页面导航走 network-first（保证拿到新版），图标等静态资源走 cache-first。改图标要同时改 `sw.js` 里的 `CACHE` 版本号。

## 局域网服务管理（可选）

启动：

```powershell
Start-Process -WindowStyle Hidden "D:\program files\com.tencent.pcgame.workbuddy\versions\5.12.3\resources\vendor\python\python.exe" `
  -ArgumentList "-m","http.server","8787","--bind","0.0.0.0","--directory","C:\Users\ZhuanZ1\Documents\deepseek-harness\default-workspace\routine"
```

停止：

```powershell
Get-CimInstance Win32_Process -Filter "Name='python.exe'" |
  Where-Object { $_.CommandLine -like '*http.server*8787*' } |
  ForEach-Object { Stop-Process -Id $_.ProcessId -Force }
```

开机自启：`start-server.vbs` 已放到
`%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup\routine-timer-server.vbs`

注意：必须用 `python.exe` 而不是 `pythonw.exe`（后者启动会静默失败）。这个 exe 已带防火墙入站放行规则。