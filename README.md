# SubConv — 极简订阅转换配置

适用于 [Subconverter](https://github.com/tindy2013/subconverter) 的极简远程配置文件，采用**绕过局域网及中国大陆（白名单）**分流策略，仅保留单个 `PROXY` 代理组，开箱即用、无冗余分组。

## 远程配置链接

```text
https://raw.githubusercontent.com/Chuhe2333/SubConv/main/SubConv
```

> 如无法直连 GitHub Raw，可自行替换为镜像加速链接。

## 规则说明

配置文件启用了 `enable_rule_generator=true` 与 `overwrite_original_rules=true`，会覆盖原订阅自带规则，并按以下顺序进行分流：

| 优先级 | 规则 | 策略 | 说明 |
| :---: | :--- | :---: | :--- |
| 1 | `GEOSITE,PRIVATE` | `DIRECT` | 局域网及私有域名直连 |
| 2 | `GEOIP,PRIVATE` | `DIRECT` | 局域网及私有 IP 直连 |
| 3 | `GEOSITE,CN` | `DIRECT` | 中国大陆常见域名直连 |
| 4 | `GEOIP,CN` | `DIRECT` | 中国大陆 IP 直连 |
| 5 | `MATCH` | `PROXY` | 其余未匹配流量默认走代理 |

### 策略组

- **`PROXY`**：手动选择（`select`），自动包含订阅中的全部节点（`.*`）。

## 使用方法

### 方式一：通过订阅转换前端（推荐）

1. 打开任意支持远程配置的 Subconverter 前端页面。
2. 填入你的订阅链接，并选择目标客户端（如 Clash / Mihomo）。
3. 在 **「远程配置」** 一栏填入上方配置链接。
4. 点击生成订阅链接并导入客户端即可。

### 方式二：直接拼接转换 API

将 `config` 参数指向本配置链接（需进行 URL 编码）：

```text
https://<你的转换后端>/sub?target=clash&url=<编码后的订阅链接>&config=https%3A%2F%2Fraw.githubusercontent.com%2FChuhe2333%2FSubConv%2Fmain%2FSubConv
```

## 注意事项

- **内核兼容性**：本配置使用了 `GEOSITE` 规则，需搭配支持 `GEOSITE` 的订阅转换后端与客户端内核使用（例如 **Mihomo / Clash Meta**、Clash Verge Rev、Clash Nyanpasu 等），并确保客户端已正确配置或更新 `GeoSite` / `GeoIP` 数据库。
- 传统不支持 `GEOSITE` 的旧版内核（如原版 Clash）可能无法正常加载该配置。
