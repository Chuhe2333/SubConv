# SubConv

<p align="center">
  <a href="#中文">中文</a> · <a href="#english">English</a>
</p>

---

## 中文

适用于 [Subconverter](https://github.com/tindy2013/subconverter) 的极简远程配置文件，采用**绕过局域网及中国大陆（白名单）**分流策略，仅保留单个 `PROXY` 代理组，开箱即用、无冗余分组。

### 远程配置链接

```text
https://raw.githubusercontent.com/Chuhe2333/SubConv/main/SubConv
```

> 如无法直连 GitHub Raw，可自行替换为镜像加速链接。

### 规则说明

配置文件启用了 `enable_rule_generator=true` 与 `overwrite_original_rules=true`，会覆盖原订阅自带规则，并按以下顺序进行分流：

| 优先级 | 规则 | 策略 | 说明 |
| :---: | :--- | :---: | :--- |
| 1 | `GEOSITE,PRIVATE` | `DIRECT` | 局域网及私有域名直连 |
| 2 | `GEOIP,PRIVATE` | `DIRECT` | 局域网及私有 IP 直连 |
| 3 | `GEOSITE,CN` | `DIRECT` | 中国大陆常见域名直连 |
| 4 | `GEOIP,CN` | `DIRECT` | 中国大陆 IP 直连 |
| 5 | `MATCH` | `PROXY` | 其余未匹配流量默认走代理 |

#### 策略组

- **`PROXY`**：手动选择（`select`），自动包含订阅中的全部节点（`.*`）。

### 使用方法

#### 方式一：通过订阅转换前端（推荐）

1. 打开任意支持远程配置的 Subconverter 前端页面。
2. 填入你的订阅链接，并选择目标客户端（如 Clash / Mihomo）。
3. 在 **「远程配置」** 一栏填入上方配置链接。
4. 点击生成订阅链接并导入客户端即可。

#### 方式二：直接拼接转换 API

将 `config` 参数指向本配置链接（需进行 URL 编码）：

```text
https://<你的转换后端>/sub?target=clash&url=<编码后的订阅链接>&config=https%3A%2F%2Fraw.githubusercontent.com%2FChuhe2333%2FSubConv%2Fmain%2FSubConv
```

### 注意事项

- **内核兼容性**：本配置使用了 `GEOSITE` 规则，需搭配支持 `GEOSITE` 的订阅转换后端与客户端内核使用（例如 **Mihomo / Clash Meta**、Clash Verge Rev、Clash Nyanpasu 等），并确保客户端已正确配置或更新 `GeoSite` / `GeoIP` 数据库。
- 传统不支持 `GEOSITE` 的旧版内核（如原版 Clash）可能无法正常加载该配置。

---

## English

A minimalist remote configuration for [Subconverter](https://github.com/tindy2013/subconverter) using a **Bypass LAN & Mainland China (whitelist)** routing strategy. It keeps only a single `PROXY` group—clean, out-of-the-box, and free of redundant proxy groups.

### Remote Config URL

```text
https://raw.githubusercontent.com/Chuhe2333/SubConv/main/SubConv
```

> Replace with a mirror URL if you cannot access GitHub Raw directly.

### Routing Rules

With `enable_rule_generator=true` and `overwrite_original_rules=true` enabled, this config overrides original subscription rules and evaluates traffic in the following order:

| Priority | Rule | Policy | Description |
| :---: | :--- | :---: | :--- |
| 1 | `GEOSITE,PRIVATE` | `DIRECT` | Direct connection for private/LAN domains |
| 2 | `GEOIP,PRIVATE` | `DIRECT` | Direct connection for private/LAN IPs |
| 3 | `GEOSITE,CN` | `DIRECT` | Direct connection for Mainland China domains |
| 4 | `GEOIP,CN` | `DIRECT` | Direct connection for Mainland China IPs |
| 5 | `MATCH` | `PROXY` | Route all remaining traffic through the proxy |

#### Proxy Group

- **`PROXY`**: Manual selection (`select`), matching all nodes in the subscription (`.*`).

### Usage

#### Option 1: Via a Subconverter Web Frontend (Recommended)

1. Open any Subconverter web frontend that supports remote configs.
2. Paste your subscription URL and select your target client (e.g., Clash / Mihomo).
3. Paste the **Remote Config URL** above into the **Remote Config** field.
4. Generate the converted subscription link and import it into your client.

#### Option 2: Direct API Request

Pass the URL-encoded config link via the `config` query parameter:

```text
https://<your-backend>/sub?target=clash&url=<encoded-subscription-url>&config=https%3A%2F%2Fraw.githubusercontent.com%2FChuhe2333%2FSubConv%2Fmain%2FSubConv
```

### Notes

- **Core Compatibility**: This configuration uses `GEOSITE` rules. It requires a Subconverter backend and client core with `GEOSITE` support (such as **Mihomo / Clash Meta**, Clash Verge Rev, Clash Nyanpasu, etc.) along with up-to-date `GeoSite` and `GeoIP` databases.
- Legacy cores without `GEOSITE` support (e.g., original Clash) may fail to load these rules.
