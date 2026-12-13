# 📱➡️💻 手机免点复制：短信验证码 & 剪贴板全自动同步到电脑指南

> 一套基于 **SyncClipboard + 自建 VPS（Docker + Caddy 自动 HTTPS）+ Shizuku** 的跨平台剪贴板与短信验证码全自动同步方案。
>
> **最终效果**：
> - 📩 手机放在桌上收到短信验证码，**不用点复制**，自动提取 6 位验证码并同步到电脑，电脑直接 `Ctrl + V` 粘贴！
> - 📋 手机微信/浏览器任意复制文字、截图，**不用切回 SyncClipboard App**，1 秒内后台自动同步到电脑！
> - 🕒 电脑随时按 `Alt + V` 呼出跨设备剪贴板历史记录（默认保存最近 1000 条）。
> - 🔒 全程走自己的服务器 + Let's Encrypt 正式 HTTPS 加密，数据不经第三方，零月费、不限速。

```mermaid
flowchart LR
    A["📱 安卓手机<br/>收到短信 / 复制文字"] -->|Shizuku 后台监听<br/>StaticSmsReceiver| B["SyncClipboard Mobile"]
    B -->|HTTPS 加密推送| C["☁️ 自建 VPS<br/>Caddy (自动 SSL) + Docker"]
    C -->|实时同步| D["💻 Windows / macOS<br/>Ctrl+V 秒贴 / Alt+V 查历史"]
```

---

## 📦 所需工具与官方下载链接

| 组件 | 用途 | 官方地址 / 下载链接 |
| :--- | :--- | :--- |
| **SyncClipboard 服务端** | VPS 中转服务（Docker 镜像，仅占 ~50MB 内存） | `jericx/syncclipboard-server:latest` · [GitHub 仓库](https://github.com/Jeric-X/SyncClipboard) |
| **SyncClipboard 电脑端** | Windows / macOS / Linux 桌面客户端 | [Releases 下载页](https://github.com/Jeric-X/SyncClipboard/releases)（Windows 选 `win_x64_installer.exe`） |
| **SyncClipboard 手机端** | Android 移动端（内置 Shizuku 监听与自动抓短信验证码） | [Releases 下载页](https://github.com/Jeric-X/syncclipboard-mobile/releases)（常规安卓机选 `arm64-v8a.apk`） |
| **Shizuku** | 免 Root 给 SyncClipboard 提供后台读取剪贴板权限 | [Releases 下载页](https://github.com/RikkaApps/Shizuku/releases) |
| **Android Platform Tools** | （可选）仅在需要电脑 ADB 排障时使用 | [Google 官方下载](https://developer.android.com/tools/releases/platform-tools) |

---

## 第一步：在 VPS 上部署 SyncClipboard 服务端（带自动 HTTPS）

> ⚠️ **强烈建议开启 HTTPS**：剪贴板经常包含密码、验证码与隐私截图，切勿在公网长期裸奔 HTTP。下面使用 **Caddy** 自动申请并续期 Let's Encrypt 免费证书。
>
> 💡 **没有自己的域名？** 可以直接使用免费的 `sslip.io`（例如服务器 IP 为 `1.2.3.4`，直接用 `clip.1-2-3-4.sslip.io` 即可自动解析到你的服务器并正常签发 HTTPS 证书）。

### 1. 准备目录与配置文件

```bash
mkdir -p /opt/syncclipboard/data
cd /opt/syncclipboard
```

创建 `/opt/syncclipboard/data/appsettings.json`（⚠️ 最新版服务端必须挂载 `/app/data` 目录，且账号密码直接配置在此文件中）：

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "Kestrel": {
    "Endpoints": {
      "http": {
        "Url": "http://*:5033"
      }
    }
  },
  "AppSettings": {
    "UserName": "your_username",
    "Password": "your_strong_password",
    "MaxSavedHistoryCount": 1000,
    "ProtectTaggedRecords": true,
    "ProtectTitledRecords": true,
    "HistoryRetentionMinutes": 0
  }
}
```

保护配置文件权限：

```bash
chmod 600 /opt/syncclipboard/data/appsettings.json
```

### 2. 创建 `docker-compose.yml` 与 `Caddyfile`

仓库根目录已提供完整模板文件：[docker-compose.yml](./templates/docker-compose.yml) 和 [Caddyfile](./templates/Caddyfile)。

- 如果你的 `443` 端口已被其它服务占用，可将 Caddy HTTPS 映射至 `8443`（需保持 `80` 端口开放用于 Let's Encrypt HTTP-01 自动验证证书）。
- 启动服务：

```bash
docker compose up -d
```

### 3. 验证服务端是否正常

```bash
# 1. 不带账密访问（预期返回 HTTP 401，确保安全）
curl -s -o /dev/null -w "HTTP %{http_code}\n" https://clip.your-domain.com:8443/SyncClipboard.json

# 2. 带正确账密访问（预期返回 HTTP 200 及 JSON 数据）
curl -s -u "your_username:your_strong_password" -w "\nHTTP %{http_code}\n" https://clip.your-domain.com:8443/SyncClipboard.json
```

---

## 第二步：电脑端配置与全局历史快捷键

1. 下载并安装 [SyncClipboard 桌面端](https://github.com/Jeric-X/SyncClipboard/releases)。
2. 打开软件 → **剪贴板同步**：
   - 服务端类型选 **SyncClipboard**；
   - 填入地址（如 `https://clip.your-domain.com:8443`）、用户名和密码，打开同步开关。
3. 左侧 **历史记录**：打开 **「历史记录」** 和 **「同步历史记录」**。
4. **强烈推荐绑定全局快捷键**（随时查看跨设备历史）：
   - 左侧点 **「快捷键」** → 展开 **「系统」** 折叠栏 → 找到 **「打开/隐藏历史记录面板」** → 绑定为你顺手的键（例如 `Alt + V`）。
   - 以后随时按 `Alt + V` 弹出历史面板，按 `Ctrl + 1~9` 可直接粘贴对应条目。

---

## 第三步：安卓手机免 Root 激活 Shizuku

Android 10+ 系统出于隐私限制禁止后台 App 读取剪贴板。通过 **Shizuku**（无需 Root，利用系统自带无线调试）即可让 SyncClipboard 在后台静默读取剪贴板。

1. 安装 [Shizuku](https://github.com/RikkaApps/Shizuku/releases) 并确保手机连着 **Wi-Fi**。
2. **开启开发者选项**：手机「设置 → 关于手机 → 连续点击版本号 7 次」。
3. 打开 **Shizuku** → 点「通过无线调试启动」下方的 **「配对」** → 允许通知权限 → 跳转「开发者选项」。
4. 开启 **「无线调试」** → 点进「无线调试」→ 点 **「使用配对码配对设备 / 输入配对码配对设备」**，屏幕上会出现 6 位数字配对码。
5. **不要关闭弹窗**，直接下拉通知栏，在 Shizuku 通知里输入这 6 位数字 → 提示配对成功后返回 Shizuku 点 **「启动」**，显示「Shizuku 正在运行」即成功。

> ⚠️ **避坑提示**：
> - 如果手机开着 **VPN**，无线调试 IP 可能会变成虚拟网卡地址导致配对/启动失败，**配对前请先暂时关闭 VPN**，启动成功后再打开。
> - 非 Root 设备**重启手机后**，务必第一时间重新打开 Shizuku 点一次「启动」（无需重新配对）。否则 Shizuku 未运行会导致系统与 SyncClipboard “抢键盘”，典型表现为**打字时刚输入的一些字会自动消失**。

---

## 第四步：手机端 SyncClipboard 全自动配置（含免点复制验证码）

安装 [SyncClipboard Mobile](https://github.com/Jeric-X/syncclipboard-mobile/releases)，先在「设置 → 服务器配置」填入与电脑端相同的地址与账密，然后**逐项核对以下开关**：

### 1. 后台任务设置（最容易漏开！）
进入 **设置 → 后台任务**：
- ✅ **启用后台任务**（总开关）
- ✅ **后台下载远程剪贴板**
- ✅ **后台上传本地剪贴板**（弹窗点「确认开启」）
- ✅ **通过 Shizuku 读取剪贴板**（第一次点会弹出 Shizuku 授权框，点「始终允许」后**再手动点一次开关把它打开**）
- ❌ **通过悬浮窗读取剪贴板**：**务必关闭**（开启 Shizuku 读取剪贴板后若同时开着此项，同样会与系统“抢键盘”，导致打字时输入的文字自动消失）
- ✅ **常驻通知** + **常驻通知自动恢复**
- ✅ **通过 Shizuku 恢复**（防止被杀后台）

### 2. 开启短信验证码自动上传 & 历史同步
进入 **设置 → 同步和历史记录**：
- ✅ **历史记录同步**（与电脑端 1000 条历史互通）
- ✅ 滑到底部打开 **「自动上传短信验证码」**（按提示授予短信接收权限）

---

## 🛠️ 国产手机实战避坑清单（以 vivo / OriginOS 为例）

很多时候「配好了但还是要手动点复制」或「息屏收不到、亮屏才传」，都是被国产系统的后台与短信保护策略拦住了，按下面 6 条逐一放行即可彻底跑通：

| 常见现象 | 真正原因 | 解决办法 |
| :--- | :--- | :--- |
| **1. Shizuku 首页一直显示「已授权 0 个应用」** | OriginOS 隐藏了第三方应用列表，导致 Shizuku 首页统计不到，其实底层早已授权生效 | **无需处理，不影响使用**（只要 SyncClipboard 里「通过 Shizuku 读取剪贴板」能打开即可） |
| **2. 收到验证码短信，但必须手动点复制才同步** | 静态短信广播 `StaticSmsReceiver` 在后台唤醒 SyncClipboard 时被系统拦截 | 长按 SyncClipboard → 应用信息 → 权限 → 查看所有权限 → 打开 **「自启动（后台启动）」** 和 **「关联启动」** |
| **3. 短信权限已开，但依然读不到验证码正文** | 系统默认开启了「验证码安全保护」或「空白信息授权」 | ① 打开系统「信息」App → 设置 → 关闭 **「验证码安全保护」**<br/>② SyncClipboard 短信权限设为「允许」且关闭「空白信息授权」 |
| **4. 息屏/黑屏收不到，一点亮屏幕就立刻传过去了** | 息屏后系统冻结了 App 的后台联网与唤醒 | ① SyncClipboard 应用信息 → 电量 → 后台耗电管理 → 设为 **「允许后台高耗电」**<br/>② 查看所有权限 → 打开 **「锁屏显示」** 和 **「后台弹出界面」**<br/>③ 多任务界面将 SyncClipboard 下拉**加锁**<br/>④ 系统设置 → 通知与状态栏 → 开启 **「通知亮屏提醒」** |
| **5. 个别网站验证码偶尔不触发自动上传** | 该验证码走了 **5G 消息 / RCS** 通道（不发传统 `SMS_RECEIVED` 广播），或被 Android 15/16 安全策略延迟 | 可在短信 App 设置中关闭「5G 消息 / RCS」；日常也可直接点通知栏「复制验证码」，靠 Shizuku **1 秒内**秒传到电脑 |
| **6. 打字时刚输入的文字突然自动消失（抢键盘）** | ① 非 Root 设备重启后 Shizuku 服务停止，未重新启动<br/>② 使用 Shizuku 读取剪贴板时，未关闭「通过悬浮窗读取剪贴板」 | ① 重启手机后打开 **Shizuku** 点击「启动」（无需重新配对）<br/>② 进入 SyncClipboard「设置 → 后台任务」，**关闭「通过悬浮窗读取剪贴板」** |

---

## 🙏 致谢

- [Jeric-X/SyncClipboard](https://github.com/Jeric-X/SyncClipboard) — 优秀的开源跨平台剪贴板同步项目
- [Jeric-X/syncclipboard-mobile](https://github.com/Jeric-X/syncclipboard-mobile) — SyncClipboard Android 客户端
- [RikkaApps/Shizuku](https://github.com/RikkaApps/Shizuku) — 免 Root 系统 API 代理工具
