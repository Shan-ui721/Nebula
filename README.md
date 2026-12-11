# Nebula 星云启动器

Minecraft **Java 版**启动器（Android）。

## 两种形态

| 形态 | 说明 |
|---|---|
| 🌐 **网页版** | 直接打开本站即可使用：浏览所有 MC 版本、解析清单、下载核心与资源、SHA-1 校验 |
| 📦 **Android APK** | [Nebula-Launcher-v1.0.apk](./Nebula-Launcher-v1.0.apk) — 原生启动，可真正拉起游戏进程 |

## 说明

- 数据源：Mojang 官方 `version_manifest_v2` / version JSON / assets index
- 网页版可完成：清单解析、继承合并、规则过滤、classpath 组装、真实下载与校验
- **真正启动游戏进程需要 Native 桥**（`window.NebulaBridge`），所以网页版会提示「核心就绪 · 待 Native」，只有 APK 能真正启动

---
由 ima.copilot 部署
