<div align="center">

# PlayerInv LightWeight

**轻量、高效、可高度自定义的 Minecraft 玩家仓库系统**

为玩家提供几乎无限数量的个人仓库 —— 自定义菜单、自动拾取、兑换券、限时仓库权限与管理员离线查询一应俱全。

[![Version](https://img.shields.io/badge/version-7.7.11-blue?style=flat-square)](https://github.com/YXMAX/PlayerInv-Lightweight/releases)
[![Minecraft](https://img.shields.io/badge/Minecraft-1.12.x%20~%2026.x-3fb950?style=flat-square)]()
[![License](https://img.shields.io/badge/License-Apache--2.0-orange?style=flat-square)](https://www.apache.org/licenses/LICENSE-2.0.html)
[![Folia](https://img.shields.io/badge/Folia-Supported-ff6b35?style=flat-square)]()
[![bStats](https://img.shields.io/badge/bStats-20554-ffcc00?style=flat-square)]()

[MineBBS 发布页](https://www.minebbs.com/resources/playerinv-lightweight-x-x.7117/) · [English README](readme_us/README.md) · [开发者 API](https://github.com/YXMAX/playerinv-api) · [问题反馈](https://github.com/YXMAX/PlayerInv-Lightweight/issues)

</div>

---

## 简介

**PlayerInv LightWeight** 是 PlayerInv 系列的轻量版本，专注于把「玩家仓库」这件事做到极致：

- 玩家在任意位置都能打开自己的个人仓库，存储模组物品、带 Lore 的特殊物品或任意自定义物品；
- 仓库菜单、提示文本、音效、仓库数量全部由 YAML 配置驱动，服主无需改代码即可打造自己的仓库界面；
- 内置兑换券、自动拾取、死亡物品收纳、限时仓库权限等开箱即用的玩法；
- 默认使用 SQLite 本地存储、LZ4 压缩物品数据，可一键切换 MySQL，适合单服与群组服。

## 核心特性

### 个人仓库
- 两种规格：**大型仓库（54 格）** 与 **中型仓库（27 格）**
- 仓库数量无硬编码上限，默认大型 36 个、中型 27 个（`Vault.Large_amount` / `Vault.Medium_amount`）
- 基于权限解锁，可配合 LuckPerms 实现限时仓库、跨服权限同步
- 支持自定义仓库名称：在菜单中 `Shift + 右键` 或使用 `/inv alter-name`
- 仓库标题、打开/关闭/切换等音效均可自定义，支持音量与音调随机范围

### 自动拾取
- 通过 Lore 关键词或物品材质黑白名单，将玩家拾取的掉落物直接收纳进仓库
- 每个玩家可用 `/inv pickup toggle`（或在自定义菜单中配置 `pickup-switch` 按钮）单独开关
- 支持 ActionBar 提示拾取去向，拾取规则、检测 Lore、材质列表均可在配置中调整

### 兑换券
- 使用 `/inv give <玩家> <large|medium> [数量]` 发放对应仓库兑换券
- 手持右键即可使用，支持券主绑定、恭喜大标题、全服广播命令
- 仓库已满时自动以掉落物形式返还，不会吞券

### 仓库权限与发放
- 直接发放指定编号仓库：`/inv vault give <large|medium> <编号> <玩家> [天数]`
- 追加发放：`/inv vault append <large|medium> <数量> <玩家> [天数] [true]`
- 开启 `Luckperms-give-permissions` 后通过 LuckPerms API 写入权限节点，支持**限时权限**与多服同步上下文（`Sync-server`）
- 未安装 LuckPerms 时自动退回 Vault 权限接口，保持兼容

### 管理员查询
- `/inv check <玩家|UUID>` 打开仓库查询菜单，可查看**在线或离线**玩家的全部仓库
- 可进入任意仓库查看、取出或放入物品，支持分页浏览
- `/inv open-vault <玩家> <large|medium> <编号>` 直接以管理员身份打开目标仓库
- 操作可输出到控制台日志（`Player_operation_detail_console`）

### 菜单系统
- 仓库主菜单、翻页菜单完全由 `vault_menu/` 下的 YAML 文件定义，写法直观，类似 DeluxeMenus
- 支持自定义物品图标：材质、数量、附魔光效、CustomModelData、头颅贴图、Lore 占位符
- 支持菜单动作：`open-menu` 翻页、`close-menu` 关闭、`pickup-switch` 切换自动拾取
- 支持 `command` / `left-click-commands` / `right-click-commands` / `shift-left-click-commands` / `shift-right-click-commands`

### 数据与安全
- 默认 SQLite 本地数据库，可切换 MySQL（HikariCP 连接池）
- 物品使用 LZ4 压缩序列化，基于 Item-NBT-API，完整保留附魔、NBT 与模组物品数据
- 物品黑名单：按材质（`Inventory.Blacklist`）与 Lore 关键词（`Inventory.Lore_blacklist`）禁止放入
- 反序列化异常策略 `Invalid_item_policy`：`remove` 移除无效附魔 / `skip` 跳过该物品 / `deny` 禁止打开仓库

### 多语言与集成
- 内置 `zh-CN`、`zh-HK`、`zh-TW`、`en-US` 四套配置、语言与菜单文件
- 软依赖：LuckPerms、PlaceholderAPI、MythicMobs、AzureFlow

## 展示

<!--
  截图暂未内置。将图片放入仓库 docs/images/ 目录后，取消下面注释即可在 GitHub 上展示：

  ![仓库主菜单](docs/images/menu.png)
  ![仓库界面](docs/images/vault.png)
  ![管理员查询](docs/images/check.png)
-->

> 截图与更多展示内容可前往 [MineBBS 发布页](https://www.minebbs.com/resources/playerinv-lightweight-x-x.7117/) 查看。

## 兼容性

| 项目 | 说明 |
| --- | --- |
| 服务端版本 | `1.12.X` - `26.X` |
| 服务端核心 | Folia、Purpur、PaperSpigot、Spigot、Arclight、CatServer、Mohist 等 |
| 硬依赖 | [Vault](https://www.spigotmc.org/resources/vault.34315/)（及其权限/经济实现，如 LuckPerms） |
| 软依赖 | LuckPerms、PlaceholderAPI、MythicMobs、AzureFlow |
| Java | 编译目标 Java 8，请使用服务端对应的 Java 版本运行 |

> Folia 已原生支持（`folia-supported: true`），插件内所有调度均通过 MorePaperLib 适配。

## 安装

1. 从 [Releases](https://github.com/YXMAX/PlayerInv-Lightweight/releases) 下载最新版 `PlayerInv-*.jar`，或参照下方 [从源码构建](#从源码构建) 自行编译；
2. 确保服务器已安装 **Vault** 以及至少一个权限管理插件（推荐 LuckPerms）；
3. 将 jar 放入服务端 `plugins/` 目录并重启服务器；
4. 首次启动会在 `plugins/PlayerInv/` 下生成 `config.yml`、`locale/`、`vault_menu/`；
5. 按需修改配置后执行 `/inv reload` 重载。

## 快速上手

```text
# 给予默认玩家打开菜单与直接打开仓库的权限（默认已允许，可按需调整）
/lp group default permission set playerinv.gui.open true
/lp group default permission set playerinv.invopen true

# 用指令直接为玩家解锁 1 号大型仓库（永久）
/inv vault give large 1 <玩家名>

# 为玩家追加 3 个中型仓库，有效期 30 天（需开启 Luckperms-give-permissions）
/inv vault append medium 3 <玩家名> 30

# 或者用权限节点手动解锁
/lp user <玩家名> permission set playerinv.large.inv.1 true
/lp user <玩家名> permission set playerinv.medium.inv.1 true

# 玩家打开仓库主菜单
/inv
```

## 配置说明

`plugins/PlayerInv/config.yml` 常用选项一览：

| 配置项 | 说明 |
| --- | --- |
| `Language` | 语言：`zh-CN` / `zh-HK` / `zh-TW` / `en-US` |
| `Prefix` | 插件提示前缀 |
| `Invalid_item_policy` | 物品反序列化失败策略：`deny` / `remove` / `skip` |
| `Vault.Large_amount` / `Vault.Medium_amount` | 大型 / 中型仓库最大数量 |
| `Vault.Name_change` | 是否允许玩家修改仓库名称 |
| `Vault.Event.Place` / `Vault.Event.Pickup` | 是否允许向仓库放入 / 从仓库取出物品 |
| `Function.Enderchest_open` | 右键末影箱打开仓库菜单 |
| `Function.Auto_return` | 关闭仓库后自动返回菜单 |
| `Menu.Open_main` | `/inv` 打开的首个菜单文件名（不含 `.yml`） |
| `Voucher.*` | 兑换券材质、发光、模型数据、掉落物形式、标题、券主绑定 |
| `Inventory.Blacklist` / `Inventory.Lore_blacklist` | 禁止放入仓库的材质 / Lore 黑名单 |
| `Inventory.Auto_pickup.*` | 自动拾取开关、ActionBar 提示、Lore 关键词、材质黑白名单 |
| `Sound.*` | 菜单、仓库、拾取、兑换券等音效开关与 `音效名:音量:音调` |
| `Send-vault.*` | 发放仓库时执行的命令（支持 `%target%`、`%vault_num%`） |
| `Command.Return_menu` / `Command.Return_command` | 指令打开仓库后的返回菜单 / 返回命令 |
| `Player-death-store.*` | 死亡物品收纳开关与 `ignore-keepInventory` |
| `Luckperms-give-permissions` | 使用 LuckPerms API 写入权限（支持限时、追加） |
| `Luckperms-proxy-support` / `Sync-server` | 群组服权限上下文限制 |
| `DataBases.MySQL` | `false` 使用 SQLite，`true` 使用 MySQL（连接池参数同节配置） |

## 开发者 API

API 模块位于仓库的 [`api/`](api/) 目录，独立仓库见 [playerinv-api](https://github.com/YXMAX/playerinv-api)。

```java
// 获取玩家（可离线）指定类型、指定编号的仓库
VaultUnit vault = PlayerInvAPI.getVault(player, VaultType.LARGE, 1);
Inventory inventory = vault.getInventory();
String name = vault.getCustomVaultName();
vault.setCustomVaultName("我的矿石仓");
vault.updateInventory(); // 保存修改

// 获取某类型下的全部仓库，并自动存入物品（返回未能放入的剩余物品）
VaultUnitMap vaults = PlayerInvAPI.getVaults(player, VaultType.LARGE);
Map<Integer, ItemStack> leftovers = vaults.sendItemToVaults(itemStack);
```

| 接口 | 说明 |
| --- | --- |
| `PlayerInvAPI.getVault(player, vaultType, vaultNum)` | 获取指定仓库 `VaultUnit` |
| `PlayerInvAPI.getVaults(player, vaultType)` | 获取某类型下全部仓库 `VaultUnitMap` |
| `VaultUnit` | `getOfflinePlayer` / `getInventory` / `updateInventory` / `getVaultNumber` / `getVaultType` / `getCustomVaultName` / `setCustomVaultName` |
| `VaultUnitMap` | `getVaultUnit(num)`、`sendItemToVault(...)`、`sendItemToVaults(...)`（自动寻找可用仓库并返回剩余物品） |

**事件**

| 事件 | 说明 |
| --- | --- |
| `com.playerinv.api.event.VaultOpenEvent` | 玩家打开仓库前触发，可取消（`setCancelled(true)`） |
| `com.playerinv.api.event.VaultCloseEvent` | 玩家关闭仓库后触发 |

## 从源码构建

```bash
git clone https://github.com/YXMAX/PlayerInv-Lightweight.git
cd PlayerInv-Lightweight

# Windows
gradlew.bat shadowJar
# Linux / macOS
./gradlew shadowJar
```

构建产物输出至项目根目录的 `OutPut/` 文件夹。

## 许可证

本项目采用 [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0.html) 开源。
