# iPhone 和 Windows 从零配置代理

## 当时的配置

在 Windows 电脑上，我用了 **Clash Verge Rev**。本机保留的配置记录显示，启用的是远程订阅，已有配置包含 VLESS 和 Hysteria2 节点。客户端按 **规则（Rule）** 分流，打开了 **系统代理**。本地混合端口为 `7897`，局域网访问关闭，TUN 未启用。

当时也看过 Mullvad 和自建 VPS 的方案。Windows 上可以确认的实际操作是导入远程订阅。下面按这个流程重装和验收。

iPhone 端的历史记录能确认当时需要手机和电脑都能用，但没有留下最终安装的客户端名称。第 3 节给出两种可按客户端名称选择的 iOS 订阅配置流程。

## 1. 准备客户端和订阅

代理由三部分组成。**客户端**负责接收设备的请求，**订阅**告诉客户端有哪些节点和分流规则，**节点**负责把走代理的请求转发到目标网站。下载客户端后，还要从自己的服务账户或管理员处取得相应格式的订阅。

| 准备项 | 用途 |
| --- | --- |
| Windows 电脑 | 从 Clash Verge Rev 官方 GitHub 下载适用架构的安装包。x64 选 `x64-setup.exe`，Windows on ARM 选 ARM64。 |
| Windows 订阅 | 在已有服务的账户页面选 **Clash / Clash Meta / Mihomo** 格式。 |
| iPhone 客户端和订阅 | 在 App Store 安装所用客户端，从同一服务的账户页面选择对应的 iOS 格式。能否同时使用取决于服务的设备规则和协议支持。 |

本教程用 `https://example.com/subscription` 表示订阅地址。实际地址通常带有账号授权信息。请从自己的账户页面复制完整地址，保留查询参数，把它当作密码保管。如果链接曾公开，去服务后台作废旧链接并生成新的。

[Clash Verge Rev 官方下载与安装](https://www.clashverge.dev/install.html) · [官方 GitHub Releases](https://github.com/clash-verge-rev/clash-verge-rev/releases)

## 2. Windows 配置 Clash Verge Rev

### 安装并导入

1. 下载适配架构的官方安装包，运行安装程序，然后从开始菜单打开 **Clash Verge**。本机留存的 x64 安装包版本为 **2.5.10**，新装时以官方 Releases 中适配当前系统的稳定版为准。
2. 打开左侧 **订阅（Profiles）**。在导入框粘贴 Clash/Mihomo 格式的完整链接，点击 **导入**。
3. 等待订阅卡片出现，点选它作为当前配置。展开 **代理（Proxies）**，确认能看到代理组和节点。如果节点没出现，先回 **订阅** 手动更新一次并查看错误。
4. 在 **代理** 页选择 **规则（Rule）**，打开负责对应流量的代理组，选一个可用节点。规则会决定每个请求走代理、直连或拒绝，因此国内网站和测试网站可能命中不同策略。
5. 在 **设置 → 系统设置** 打开 **系统代理**。先用这个模式验证浏览器。重装后在设置页核对混合端口，本文示例使用本机的 `7897`。如果软件给出的端口不同，后文命令里的数字跟着换。

[Clash Verge Rev 官方快速入门](https://www.clashverge.dev/guide/quickstart.html)

### 验证流量有经过代理

1. 打开一个普通浏览器标签页，访问一个允许测试的网站，例如 `https://example.com/`。
2. 回 Clash Verge Rev 的 **连接（Connections）**，查找这条新请求，查看匹配的规则及实际出站。若它显示 `DIRECT`，说明这个域名被当前规则安排直连。换一个明确应走代理的域名再检查。
3. 如果要验证本地端口，打开 PowerShell，显式指定混合端口发起请求：

```powershell
curl.exe --proxy http://127.0.0.1:7897 --max-time 15 -I https://example.com/
```

收到 HTTP 响应说明请求能通过本地监听端口处理。整理本教程时，经该本地端口访问测试站点返回了 HTTP 200。再看 **连接** 页确认最终走的是节点。也可以在关闭和开启代理时对比同一个出口 IP 检测页面，注意只在请求已命中代理规则时比较。

`127.0.0.1` 指当前 Windows 设备。iPhone 上的 `127.0.0.1` 指手机自己。两台设备各自启动客户端、各自导入它能读取的订阅即可。

[Mihomo 混合端口说明](https://wiki.metacubex.one/en/config/inbound/port/)

### 终端和 TUN

有些应用不采用 Windows 系统代理。对支持 HTTP 代理环境变量的命令行应用，可只在当前 PowerShell 窗口临时指定代理：

```powershell
$env:HTTP_PROXY  = 'http://127.0.0.1:7897'
$env:HTTPS_PROXY = 'http://127.0.0.1:7897'
# 在这个窗口里启动要测试的命令行应用
```

关闭窗口即可结束这次设置。若要清除刚加的变量，可运行 `Remove-Item Env:HTTP_PROXY, Env:HTTPS_PROXY`。如果窗口里原先已有代理变量，先记下并在测试后恢复原值。

对于没有代理设置又确实需要接管流量的应用，Clash Verge Rev 提供 **TUN（虚拟网卡）**。TUN 涉及系统路由与权限，只有系统代理无法覆盖目标程序时再按官方说明设置。本机这份记录使用的是系统代理，浏览器验收从该设置开始。保持 **允许局域网** 关闭即可供本机程序使用。

[系统代理与 TUN 的工作方式](https://www.clashverge.dev/guide/term.html)

## 3. iPhone 配置与连接

### 使用 Shadowrocket（小火箭）

1. 在 App Store 安装 **Shadowrocket**，核对开发者为 **Shadow Launch Technology Limited**。
2. 从自己的服务后台复制 **Shadowrocket / 小火箭** 格式的订阅。切回 App 首页点右上角 **+**，把 **类型** 设为 **Subscribe / 订阅**，粘贴至 URL 输入框并保存。
3. 等待订阅中的节点出现在首页。选一个节点，打开首页连接开关。
4. 首次连接时，iOS 会询问是否允许此 App 添加 VPN 配置。核对提示里的 App 名称，再允许，并按系统提示用面容 ID、触控 ID 或密码确认。
5. 如果你希望按规则分流，打开 **全局路由（Global Routing）**，选择 **配置（Config）**，再核对正在使用的规则配置。订阅节点更新与规则配置更新可能是两个入口。

[Shadowrocket App Store 页面](https://apps.apple.com/us/app/shadowrocket/id932747118) · [Shadowrocket 订阅导入示例](https://hiddify.com/manager/client-software-on-ios/Tutorial-for-ShadowRocket-app/)

### 使用 Stash

1. 在 App Store 安装 **Stash**，从服务后台复制 **Stash / Clash** 兼容订阅。
2. 在首页点当前配置名称，例如 **Default**。打开配置列表，选 **从 URL 下载（Download from URL）**，粘贴链接并下载。
3. 选中刚下载的配置，回首页点 **启动（Start）**。首次弹出 VPN 配置请求时确认 App 名称，然后按 iOS 提示授权。
4. 在代理策略组中选节点。导入报节点或规则语法错误时，优先用服务专门为 Stash 提供的订阅格式。两端客户端支持的字段可能不同。

[Stash 官方快速入门](https://stash.wiki/en/get-started) · [Stash 支持的代理协议](https://stash.wiki/en/proxy-protocols/proxy-types)

### 验收 iPhone

1. 回 App 首页确认连接状态。打开控制中心检查是否显示 VPN，再用 Safari 访问一个你确定应走代理的域名。
2. 查看客户端的连接记录或出站策略，核对该请求是否走所选节点。VPN 图标只代表网络扩展已经启动，分流结果仍要看规则。
3. 分别用 Wi-Fi 和蜂窝数据测一次。切换网络后若只在一种网络上失败，先换一个服务支持的节点交叉验证。
4. 如果另一款 VPN 正在连接，先在对应 App 里断开，再测试这个客户端。同一轮测试尽量只留下一个活跃的 VPN，方便判断是什么在转发。

## 4. 常见问题与恢复

| 现象 | 先检查 |
| --- | --- |
| 导入报错或订阅列表为空 | 检查复制是否完整、订阅是否在有效期内，以及链接格式是否与客户端匹配。更新后看有无节点，再确认该配置被选中。 |
| 能导入但节点都超时 | 换一个节点和网络分别重测。也检查客户端是否支持该节点的协议和配置字段。 |
| 浏览器可用，个别 Windows 程序仍直连 | 在连接列表看请求是否进入 Clash。优先使用该程序自己的代理设置，显式指向本地端口。 |
| 连接记录显示 DIRECT | 查看当前模式与命中的规则。规则模式会让部分连接直连，换一个明确应走代理的域名复测。 |
| Windows 退出客户端后全网都不通 | 先重开客户端并关闭 **系统代理**，再退出。在 **Windows 设置 → 网络和 Internet → 代理** 检查是否还残留指向本地 `127.0.0.1:7897` 的手动代理。如果原网络有公司或学校的代理配置，恢复原来的设置。 |
| iPhone 更新后不能连 | 在 App 内重新更新订阅、重新选节点。若 Wi-Fi 和蜂窝表现不同，分别记录结果。 |
| 换设备或重装 | 重新从服务后台取得对应客户端的订阅，将其私下导入。排障时可记录客户端、系统、模式、端口、报错和发生时间，分享前去掉订阅地址和节点凭据。 |
