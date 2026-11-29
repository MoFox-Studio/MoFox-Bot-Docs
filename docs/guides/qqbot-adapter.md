---
title: QQ Bot 适配器接入
description: 从 QQ 开放平台创建机器人，到用启动器或插件市场安装并配置 qqbot_adapter 社区插件
outline: [2, 3]
---

# QQ Bot 适配器接入

本教程介绍如何把腾讯 QQ 官方机器人接入 Neo-MoFox，完整流程是：**注册 QQ Bot → 保存 AppID/AppSecret → 安装 `qqbot_adapter`（启动器或插件市场）→ 填写配置 → 启动验证**。

`qqbot_adapter` 是社区插件，直连 QQ 官方机器人开放平台，不需要 NapCat、OneBot 等协议端。插件由社区开发者独立维护，不属于 Neo-MoFox 核心内置组件：

- [插件市场中的 `qqbot_adapter`](https://market.mofox.chat/plugin/qqbot_adapter)
- [插件源代码仓库](https://github.com/qingfeng66640/qqbot_adapter)

::: warning 安全提醒
AppSecret 是机器人凭据。不要把它发到群聊、提交到公开仓库、写进公开截图或日志。本文中的注册截图已对机器人名称、AppID、AppSecret、账号名和地址栏做脱敏处理。
:::

::: tip 这和 OneBot 适配器有什么区别？
本教程接入的是 QQ 官方机器人（小龙虾 Bot），认证方式是 AppID + AppSecret。若你使用的是普通 QQ 账号和 NapCat 等协议端，请改看 [OneBot 适配器文档](/docs/builtin_plugins/onebot/)。两种适配器不要同时为同一条消息配置路由。
:::

## 接入前准备

开始前确认：

1. Neo-MoFox 已经部署，并且能够正常启动；
2. 你能访问 Bot 根目录下的 `plugins/` 和 `config/`（启动器用户可以在「管理实例 → 更多」里直接打开这两个文件夹）；
3. 已准备一个可以登录 QQ 开放平台的 QQ 账号；
4. 计划先在沙箱环境测试，还是直接使用正式环境；
5. 使用的 Neo-MoFox Core 满足插件要求。当前插件仓库列出的要求是 Python 3.11 及以上、Neo-MoFox Core `1.2.0-rc` 及以上，以及 `websockets`、`httpx`、`h2` 等依赖。依赖通常由 Neo-MoFox 自动处理；
6. 想用启动器安装的话，把 **Neo-MoFox 启动器更新到最新 nightly**——「QQ Bot 适配器」是较新版本才加入的平台选项。

## 一、在 QQ 开放平台创建机器人

### 1. 打开机器人管理后台

浏览器打开 [QQ 机器人管理后台](https://q.qq.com/qqbot/dashboard/)，登录后进入左侧的「**我的机器人**」。在机器人列表右上角点击「**创建机器人**」。

![QQ 机器人管理后台的“我的机器人”页面，右上角有“创建机器人”按钮](/guide/qqbot-adapter/01-bot-list.png)

### 2. 填写机器人基本信息

在「创建机器人账号」页面填写：

- **机器人头像**：可使用官方头像，也可以上传自定义图片；
- **机器人昵称**：必填，按页面显示的字数限制填写；这个昵称可能会公开显示在 QQ 中；
- **机器人简介**：选填，用一句话说明机器人能做什么。

确认信息后点击「**创建机器人**」。

![QQ 机器人创建页面，需要填写头像、昵称和简介](/guide/qqbot-adapter/02-create-bot.png)

创建完成后，回到机器人列表，点击刚创建的机器人进入它的设置页面。

## 二、取得 AppID 和 AppSecret

### 1. 进入“其他机器人服务”

在机器人设置页找到「**设置 AI 服务**」区域，选择「**其他机器人服务**」。这里的选项不是让你选择 Neo-MoFox，而是进入第三方机器人服务的手动接入说明。

![QQ 机器人“设置 AI 服务”页面，箭头指向“其他机器人服务”](/guide/qqbot-adapter/03-other-service.png)

### 2. 展开手动连接参数

在「其他机器人服务」页面的底部，找到「**查看手动连接参数**」并点击展开。

![“其他机器人服务”页面底部的“查看手动连接参数”入口](/guide/qqbot-adapter/04-manual-connection.png)

展开后记录以下两项：

- **AppID**：机器人应用 ID；
- **AppSecret**：机器人应用密钥。

![展开后的 AppID 和 AppSecret 区域，凭据值已脱敏](/guide/qqbot-adapter/05-credentials-redacted.png)

::: danger AppSecret 只能安全保存一次
页面会提示 AppSecret 不支持明文保存，再次查看可能会强制重置。请在当前页面把新生成的 AppSecret 保存到密码管理器或其他安全位置。若 AppSecret 曾经出现在公开截图、日志或聊天记录中，应立即在 QQ 开放平台重置，并使用新值更新 Neo-MoFox 配置。
:::

## 三、安装 `qqbot_adapter`

`qqbot_adapter` 是社区插件，安装方式和普通插件一样。按你的使用习惯选一种：

<MethodTabs dimension="qqbot-install" :options="[
  { value: 'launcher', label: '启动器安装', icon: 'mdi:rocket-launch', desc: '新建实例时直接选「QQ Bot 适配器」，插件包和凭据配置一起装好' },
  { value: 'market', label: '插件市场安装', icon: 'mdi:store', desc: '已有实例或不使用启动器：按插件市场教程安装 qqbot_adapter' },
]">

<MethodTab value="launcher">

用 **Neo-MoFox 启动器** 新建实例时，把 `qqbot_adapter` 直接当作平台安装即可，不需要另外下载插件包：

1. 打开启动器，点左侧「**实例**」→ 加号（+）→「**新鲜安装**」，按向导填到「**配置**」阶段的「**平台与网络**」区块。
2. 在「**安装平台**」下拉框里选择「**QQ Bot 适配器**」。它是插件型适配器，会随 Bot 本体加载，不需要 NapCat、SnowLuma 等协议端。

   ![启动器新建实例向导的「平台与网络」区块，安装平台下拉框已选择 QQ Bot 适配器，并展开 AppID、AppSecret 等安装参数](/guide/qqbot-adapter/launcher-platform.png)

3. 选中后下方会出现「平台安装参数」，按页面提示填写：
   - **AppID**、**AppSecret**：必填，填第二步从 QQ 开放平台取得的值；
   - **机器人名称**：可留空，留空时使用向导里的机器人昵称；
   - **运行环境**：第一次测试选「沙箱环境」，正式使用再改「正式环境」；
   - **事件掩码（intents）**：保持默认 `33554432`；
   - **GitHub 仓库地址 / 发行资产名正则**：高级选项，留空使用内置默认值即可。
4. 继续完成安装。启动器会自动下载 `qqbot_adapter` 的 `.mfp` 包放进 Bot 根目录的 `plugins/`，把 AppID、AppSecret 等写进 `config/plugins/qqbot_adapter/config.toml`，并停用 `onebot_adapter`，避免两套 QQ 接入产生路由冲突。
5. 装好后直接跳到[第五步：启动并验证](#五-启动并验证)。

::: tip 启动器只在新建实例时安装平台
如果实例已经装好、想补上 QQ Bot 适配器，请用下面的「插件市场安装」先装插件，再到启动器「**管理实例 → 更多 → 修改实例信息**」把「平台种类」改成「QQ Bot 适配器」。平台路径可以留空或指向插件包所在目录，主要用于启动器显示状态和检查更新。
:::

</MethodTab>

<MethodTab value="market">

已有实例、或者不用启动器的用户，按[插件市场使用](/docs/guides/plugins)安装即可。这里只列和 `qqbot_adapter` 有关的关键点：

1. **WebUI 安装（推荐）**：打开 WebUI 的「插件市场」，搜索 `qqbot_adapter`，进入详情页点「安装」。
2. **手动安装**：从[插件详情页](https://market.mofox.chat/plugin/qqbot_adapter)下载最新 `.mfp` 包，放进 Bot 根目录的 `plugins/` 文件夹，重启 Neo-MoFox。
3. 下载前核对：插件 ID 是 `qqbot_adapter`，作者、版本和更新时间符合预期，并且与你当前的 Neo-MoFox 版本兼容。它是社区插件，不是内置插件。
4. 插件第一次加载后会生成 `config/plugins/qqbot_adapter/config.toml`，接下来按第四步填写凭据即可。

具体的市场浏览、下载、安装和更新步骤，以[插件市场使用](/docs/guides/plugins)为准；插件配置的通用规则见[插件配置怎么改](/docs/guides/plugin-config)。

</MethodTab>

</MethodTabs>

::: danger AppSecret 不要外泄
AppSecret 是机器人凭据。不要把它发到群聊、提交到公开仓库、写进公开截图或日志。启动器和 WebUI 都会把凭据以明文写进配置文件，请保护好自己的 Bot 目录。
:::

## 四、配置 `qqbot_adapter`

启动器安装时已经写好凭据，可以直接跳到[第五步](#五-启动并验证)；想核对或修改时，再用下面任意一种方式。

两种方式改的是同一份配置：直接编辑 `config/plugins/qqbot_adapter/config.toml`，或者在 WebUI 的「插件配置」里填表单。

<MethodTabs dimension="config" :options="[{ value: 'file', label: '配置文件', icon: 'mdi:file-document-outline' }, { value: 'webui', label: 'WebUI', icon: 'mdi:monitor-dashboard' }]">

<MethodTab value="file">

1. 停止 Neo-MoFox，用文本编辑器打开 `config/plugins/qqbot_adapter/config.toml`。
2. 确认或修改以下字段：

   ```toml
   [plugin]
   enabled = true

   [bot]
   app_id = "你的 AppID"
   app_secret = "你的 AppSecret"
   bot_name = "你的机器人名称"

   [connection]
   env = "sandbox"     # 首次测试建议使用 sandbox；正式运行改为 production
   intents = 33554432  # 默认接收普通群聊 @ 消息和 C2C 私聊消息
   shard_count = 1     # 当前版本使用单分片

   [features]
   enable_group_message = true
   enable_c2c_message = true
   markdown_support = false
   media_upload_mode = "chunked"
   streaming = false

   [http]
   http2 = true
   ```

   ![config.toml 中需要重点填写的 app_id、app_secret 与 bot_name 三行（已高亮）](/guide/qqbot-adapter/config-editor.png)

3. 最少需要正确填写 `[bot]` 下的三项：
   - `app_id` 填 QQ 开放平台取得的 AppID；
   - `app_secret` 填与这个 AppID 属于同一个机器人应用的 AppSecret；
   - `bot_name` 填一个便于在日志中识别的名称。
4. 选择运行环境和消息权限：
   - **沙箱测试**：保留 `env = "sandbox"`，适合先验证连接和收发消息；
   - **正式环境**：改成 `env = "production"`，并按照 QQ 开放平台要求配置服务器 IP 白名单；
   - **普通群聊和 C2C 私聊**：保留 `intents = 33554432` 即可；
   - **额外事件**：如果要接收入群申请、群成员事件或互动事件，先在 QQ 开放平台开通对应权限，再按插件 README 的 intents 说明调整数值，不要随意填写未经授权的事件掩码。
5. 保存文件，重启 Neo-MoFox。

::: warning 检查配置中的空格
上面代码中的 `enable_c2c_message` 行前面不应有多余缩进。请以插件自动生成的配置格式为准，确保 TOML 能正常解析。
:::

`shard_count` 当前固定为 `1`，一般不需要修改。群聊默认需要 @ 机器人才能触发回复；私聊则直接向机器人发送消息。

</MethodTab>

<MethodTab value="webui">

1. 打开 WebUI 的「**插件配置**」页面（WebUI 本身怎么装见 [WebUI 指南](/docs/guides/webui)），在左侧插件列表里选择 `qqbot_adapter`。

   ![WebUI 的「插件配置」页：左侧插件列表中选中 qqbot_adapter，右侧显示按 config.toml 生成的配置表单](/guide/qqbot-adapter/webui-config.png)

   ::: tip 列表里没有 `qqbot_adapter`？
   说明插件没有加载成功。先回第三步确认 `.mfp` 已放进 Bot 根目录的 `plugins/`，然后重启 Neo-MoFox；仍不出现时检查日志里的插件加载错误和版本要求。
   :::

2. 右侧表单会按插件的 `config.toml` 自动生成字段。至少填写 `bot` 分组的：
   - **AppID**：QQ 开放平台取得的 AppID；
   - **AppSecret**：与 AppID 同属一个机器人应用的 AppSecret；
   - **机器人名称**：便于在日志中识别的名称。

   然后在 `connection` 分组里确认：
   - **运行环境**：首次测试选 `sandbox`，正式使用改 `production`；
   - **事件掩码 / intents**：保持 `33554432`。

   `features` 和 `http` 分组保持默认即可。字段名称和分组以你安装的插件版本实际生成的表单为准。

3. 点右上角「**保存**」，然后重启 Neo-MoFox 让配置生效。插件配置在启动时读取，保存后不重启不会生效。

</MethodTab>

</MethodTabs>


## 五、启动并验证

保存配置后启动 Neo-MoFox，在最新日志中确认插件完成连接。不同版本的日志前缀可能略有差异，但应能看到类似这些关键内容：

```text
QQ Bot 适配器正在启动...
QQ Bot access_token 获取成功，有效期 7200 秒
获取网关地址成功: wss://...
Ready! Bot: 我的机器人 (id=xxx)
QQ Bot 适配器已就绪
```

看到 `Ready` 或「适配器已就绪」后，可以按当前环境进行测试：

1. 在 QQ 官方机器人允许的沙箱或正式使用范围内找到机器人；
2. 私聊机器人发送一条文本；
3. 在群聊中 @机器人发送一条文本；
4. 查看 Neo-MoFox 日志，确认收到消息并产生回复。

适配器只负责 QQ 消息的接收和发送，回复内容仍需要 Neo-MoFox 的模型和核心配置正常工作。模型没有配置好时，连接可能是正常的，但机器人不会生成有效回复。

## 常见问题

### 插件市场下载后没有加载

确认 `.mfp` 文件位于 Bot 根目录的 `plugins/` 文件夹，而不是 `config/plugins/`；然后完全重启 Neo-MoFox。若仍未加载，检查日志中的插件依赖错误和包结构错误。

### 没有生成 `config.toml`

这通常表示插件尚未成功加载。先确认插件包完整、文件后缀没有被浏览器改成 `.mfp.zip`，再检查 Neo-MoFox Core 版本和 Python 依赖是否满足要求。

### AppID 或 AppSecret 无效

确认两项凭据来自同一个 QQ 机器人应用，且没有复制多余空格。若你在 QQ 开放平台重新查看或重置了 AppSecret，旧值会失效，必须把新值同步到 `config.toml` 后重启。

### 能连接但收不到消息

依次检查：

1. QQ 开放平台是否已经给机器人开通对应的消息事件权限；
2. `connection.intents` 是否包含并且只包含已授权的事件；
3. 群聊消息是否 @ 了机器人；
4. 当前机器人是否被添加到允许使用的沙箱、群聊或私聊范围；
5. `[features]` 中 `enable_group_message` 和 `enable_c2c_message` 是否被关闭。

### 连接反复重试或无法获取 Token

检查服务器网络、DNS、TLS、代理和防火墙。正式环境还要检查 QQ 开放平台的 IP 白名单。先切回 `sandbox` 验证凭据和网络，再排查正式环境配置。

### 与 OneBot 适配器同时使用时回复异常

`qqbot_adapter` 和 OneBot 适配器都可能使用统一的 QQ 平台标识。若同一个 Neo-MoFox 实例同时启用了两套 QQ 接入，可能出现路由冲突。只使用 QQ 官方机器人时，建议不要同时启用另一套 QQ 适配器；确实需要并行接入时，应额外配置明确的路由归属。

## 相关文档

- [插件市场使用](/docs/guides/plugins)：下载、安装、更新和卸载 `.mfp` 插件；
- [插件配置怎么改](/docs/guides/plugin-config)：通过配置文件或 WebUI 修改插件配置；
- [OneBot 适配器文档](/docs/builtin_plugins/onebot/)：使用普通 QQ 账号协议端的另一种接入方式；
- [QQ 机器人管理后台](https://q.qq.com/qqbot/dashboard/)：注册机器人并管理凭据；
- [`qqbot_adapter` 源代码仓库](https://github.com/qingfeng66640/qqbot_adapter)：查看插件版本说明、完整配置和故障排查文档。
