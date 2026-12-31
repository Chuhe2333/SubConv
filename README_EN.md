<h1 align="center">SubConv</h1>

<p align="center"><a href="./README.md">简体中文</a> | <strong>English</strong></p>

A minimalist remote configuration for **Subconverter**, using a **Bypass LAN & Mainland China (whitelist)** routing strategy.

This configuration keeps only a single `PROXY` manual selection group and relies on `GeoSite` / `GeoIP` rules for clean, lightweight routing without redundant proxy groups or heavy external rulesets.

## Features

- **Minimalist Proxy Group**: Keeps only one `PROXY` (`select`) group matching all nodes in the subscription (`.*`).
- **Whitelist Routing**: Direct connection for LAN and Mainland China traffic; all other traffic routes through the proxy.
- **Built-in Geo Rules**: Uses native `GEOSITE` and `GEOIP` rules directly without pulling large third-party rulesets.
- **Rule Override**: Enables `enable_rule_generator=true` and `overwrite_original_rules=true` to replace original subscription rules cleanly.

## Remote Config URL

```text
https://raw.githubusercontent.com/Chuhe2333/SubConv/main/SubConv
```

> Replace with a mirror URL if you cannot access GitHub Raw directly.

## Routing Rules

Traffic is evaluated top-to-bottom in the following order:

| Rule | Policy | Description |
| :--- | :--- | :--- |
| `GEOSITE,PRIVATE` | `DIRECT` | Direct connection for private/LAN domains |
| `GEOIP,PRIVATE` | `DIRECT` | Direct connection for private/LAN IPs |
| `GEOSITE,CN` | `DIRECT` | Direct connection for Mainland China domains |
| `GEOIP,CN` | `DIRECT` | Direct connection for Mainland China IPs |
| `MATCH` | `PROXY` | Route all remaining traffic through the proxy |

## Usage

- **Web Frontend**: Open any Subconverter web frontend that supports remote configs, paste your subscription URL and the **Remote Config URL** above, then generate and import the converted link into your client.
- **Direct API**: Pass the URL-encoded config link via the `config` query parameter:
  ```text
  https://<your-backend>/sub?target=clash&url=<encoded-subscription-url>&config=https%3A%2F%2Fraw.githubusercontent.com%2FChuhe2333%2FSubConv%2Fmain%2FSubConv
  ```

## Notes

- This configuration uses `GEOSITE` rules. It requires a Subconverter backend and client core with `GEOSITE` support (such as **Mihomo / Clash Meta**, Clash Verge Rev, Clash Nyanpasu, etc.) along with up-to-date `GeoSite` and `GeoIP` databases.
- Legacy cores without `GEOSITE` support (e.g., original Clash) may fail to load these rules.
