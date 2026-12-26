# SmartCN Privacy Rules

Shadowrocket（小火箭）与 Clash Verge Rev（Mihomo 内核）个人自用智能分流与防 DNS 泄漏配置。

> **安全说明**：本仓库仅包含纯分流规则与加密 DNS 设置，**不含任何代理节点、机场订阅链接、账号密码或个人 IP**。请勿向本仓库提交任何节点或隐私信息。

---

## 1. Shadowrocket（iPhone / iPad）远程一键更新

直接复制下方 **Raw 链接**，在小火箭中进入 **配置 → 右上角 `+` → 从给定的 URL 下载配置**，粘贴并下载，随后点击该远程配置选择 **「使用配置」**：

```text
https://raw.githubusercontent.com/easondsz-collab/SmartCN-Privacy-Rules/main/SmartCN_Privacy.conf
```

- 以后每次仓库更新后，在所有已导入该链接的设备（主号 / 小号）上点一下该远程配置的 **「更新」** 即可同步。
- 如需自动同步，可在小火箭 **设置 → 订阅** 中开启配置自动更新。

---

## 2. Clash Verge Rev（Windows / macOS）全局扩展脚本

源文件：[`SmartCN_Privacy_ClashVerge.js`](./SmartCN_Privacy_ClashVerge.js)  
Raw 链接：

```text
https://raw.githubusercontent.com/easondsz-collab/SmartCN-Privacy-Rules/main/SmartCN_Privacy_ClashVerge.js
```

使用步骤：
1. 打开 Clash Verge Rev → 左侧 **「订阅」** → 右键点击右下角 **「全局扩展脚本（Script）」** → **「编辑文件」**。
2. 全选替换粘贴 `SmartCN_Privacy_ClashVerge.js` 内容并保存。
3. 在 **「设置」** 中关闭 **「DNS 覆写」** 与 **「IPv6」**，避免 GUI 覆写脚本内的防泄漏 DNS 设置。
4. 回到 **「首页」** 保持 **「规则」** 模式并开启 **「系统代理」**（如需电脑端或热点共享给手机使用 **Red Pocket 红包卡 Wi-Fi Calling**，必须开启 **「虚拟网卡模式（TUN）」**，并在左侧 **「代理」** 的 **`🇺🇸 Wi-Fi Calling`** 策略组中选中一个**支持 UDP 的美国节点**）。

---

## 3. 美国 Wi-Fi Calling（Red Pocket 红包卡全三网）说明

- 同时覆盖 **GSMA（AT&T）**、**GSMT（T-Mobile）**、**CDMA（Verizon）** 三大底层网络的 `ePDG` 域名、授权域名与官方 IP 段，精准限定美国 MCC（`310`–`313`）不误伤国内运营商。
- 已自动加入 `fake-ip-filter`（Clash Verge）与 `always-real-ip`（Shadowrocket），确保 IPSec/IKEv2 拿到美国真实 ePDG IP 而非 Fake-IP，并通过美国节点加密 DoH 解析。
- **注意**：Wi-Fi Calling 走 **UDP 500 / 4500**，普通 HTTP/HTTPS 代理节点不支持 UDP，务必选择支持 UDP 转发的美国节点（如 Shadowsocks / VMess / VLESS / Trojan / Hysteria2 / WireGuard 等）。

