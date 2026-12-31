<h1 align="center">SubConv</h1>

<p align="center"><strong>中文</strong> | <a href="./README_EN.md">English</a></p>

基于 **Subconverter** 的极简远程订阅转换配置，采用 **绕过局域网及中国大陆（白名单）** 分流策略。

本配置仅保留单个 `PROXY` 手动选择组，通过内置的 `GeoSite` 与 `GeoIP` 规则实现简洁高效的分流，无冗余策略组与复杂外部规则集。

## 特性

- **极简策略组**：仅保留一个 `PROXY`（`select`）代理组，自动包含订阅中的全部节点（`.*`）。
- **白名单分流**：局域网与中国大陆流量直连，其余流量默认走代理。
- **内置 Geo 规则**：直接使用 `GEOSITE` 与 `GEOIP` 匹配规则，无需拉取大量第三方规则集。
- **覆盖原有规则**：启用 `enable_rule_generator=true` 与 `overwrite_original_rules=true`，自动替换原订阅自带规则。

## 配置链接

```text
https://raw.githubusercontent.com/Chuhe2333/SubConv/main/SubConv
```

> 如无法直连 GitHub Raw，可自行替换为镜像加速链接。

## 规则说明

配置文件按以下顺序从上至下匹配流量：

| 规则 | 策略 | 说明 |
| :--- | :--- | :--- |
| `GEOSITE,PRIVATE` | `DIRECT` | 局域网及私有域名直连 |
| `GEOIP,PRIVATE` | `DIRECT` | 局域网及私有 IP 直连 |
| `GEOSITE,CN` | `DIRECT` | 中国大陆常见域名直连 |
| `GEOIP,CN` | `DIRECT` | 中国大陆 IP 直连 |
| `MATCH` | `PROXY` | 其余未匹配流量默认走代理 |

## 使用方法

- **订阅转换前端**：打开任意支持远程配置的 Subconverter 前端页面，填入订阅链接并在 **远程配置** 一栏粘贴上方配置链接，生成后导入客户端即可。
- **直接调用 API**：将 URL 编码后的配置链接传入 `config` 参数：
  ```text
  https://<你的转换后端>/sub?target=clash&url=<编码后的订阅链接>&config=https%3A%2F%2Fraw.githubusercontent.com%2FChuhe2333%2FSubConv%2Fmain%2FSubConv
  ```

## 注意事项

- 本配置使用了 `GEOSITE` 规则，需搭配支持 `GEOSITE` 的订阅转换后端与客户端内核使用（例如 **Mihomo / Clash Meta**、Clash Verge Rev、Clash Nyanpasu 等），并确保客户端已配置或更新 `GeoSite` / `GeoIP` 数据库。
- 传统不支持 `GEOSITE` 的旧版内核（如原版 Clash）可能无法正常加载该配置。
