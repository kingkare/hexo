---
abbrlink: ''
categories:
- 教程
date: '2026-12-17T03:06:38+08:00'
tags:
- Cloudflare
- Workers
- PopVPN
- Clash
title: PopVPN 通用订阅链接：Cloudflare Workers 网页部署教程
updated: '2026-12-17T03:29:52.922+08:00'
---
全程在 Cloudflare 网页后台操作，不用装 wrangler，不用命令行。部署完成后，你会得到一个可以填进 Clash / mihomo、v2ray、sing-box 客户端的通用订阅链接，节点每 6 小时自动更新。

<!-- more -->

## 原理

Cron 定时任务每 6 小时自动登录 PopVPN 拉取节点，并把结果存进 Cloudflare KV；客户端拉订阅链接时只读 KV 缓存，不会触发登录。所以长期只占账号 1 台设备（账号上限 5 台）。

脚本里没有你的账号、密码和 token。邮箱、密码、device_id、订阅令牌都是部署时你自己在 Cloudflare 后台填写的。每个人都应该填自己的、生成自己的，不要共用别人的值。

## 准备工作

- 一个 Cloudflare 账号
- 一个 PopVPN 账号（邮箱或账号 + 密码）
- `worker.js` 脚本文件 [密码：ao2o](https://kingkare.lanzouu.com/itAqK4jzgxzi)
- popVPN支持地区：[密码:1ysb](https://kingkare.lanzouu.com/i29jq4jzh0sj)
- Clash / mihomo 等客户端（验证订阅用）

## 第 0 步：生成两个随机值并记下来

在浏览器任意页面按 `F12` 打开控制台（Console），分别粘贴运行下面两段代码。

> Chrome 第一次往控制台粘贴时可能会弹出防诈骗提示，要求先手动输入 `allow pasting` 并回车，之后才能粘贴，这是正常现象。

生成 `POPVPN_DEVICE_ID`（32 位十六进制）：

```js
[...crypto.getRandomValues(new Uint8Array(16))].map(b=>b.toString(16).padStart(2,'0')).join('')
```

生成一次后永远不要改。改了等于换一台新设备登录，会在账号里多占一个设备名额。

生成 `SUB_TOKEN`（订阅链接令牌，48 位十六进制）：

```js
[...crypto.getRandomValues(new Uint8Array(24))].map(b=>b.toString(16).padStart(2,'0')).join('')
```

两个值都记到密码管理器或备忘录里。`SUB_TOKEN` 是订阅链接的钥匙，自己保管，不要分享。

## 第 1 步：创建 KV 命名空间

1. 登录 Cloudflare 后台，左侧展开「存储和数据库」，点击「Workers KV」。
2. 点击右上角「+ 创建实例」。
3. 名称填写：

```text
popvpn-sub-kv
```

4. 点击「创建」。

建完就放着，不要手动往里面添加键值对。Worker 会自己写入 `state` 和 `cache` 两个键。

## 第 2 步：创建 Worker 并粘贴代码

1. 左侧展开「计算」，点击「Workers 和 Pages」。
2. 点击右上角「创建应用程序」。
3. 选择「从 Hello World 开始」。
4. Worker 名称填写：

```text
popvpn-sub
```

名称会成为网址的一部分，形式为 `popvpn-sub.你的子域.workers.dev`。如果是第一次使用 Workers，系统可能会让你先设置一个 workers.dev 子域，设置好后记下来，后面拼订阅链接要用。

5. 点击「部署」，先把 Hello World 部署出来。
6. 进入这个 Worker，点击「编辑代码」。
7. 把编辑器里的原有代码全选（Ctrl+A）删掉，将 `worker.js` 的内容整段粘贴进去。
8. 点击「部署」。

这时先不要打开订阅链接测试，因为 KV 绑定和变量还没有配置，报错是正常的。等后面几步全部配完再测试。

## 第 3 步：绑定 KV

这是最容易填错的一步。

1. 打开 Worker，进入「绑定」选项卡（也可以在「设置」里找「绑定」）。
2. 点击「+ 添加绑定」。
3. 类型选择「KV 命名空间」。
4. 两个输入框这样填：

```text
变量名称：   POPVPN_KV
KV 命名空间：popvpn-sub-kv（下拉选择第 1 步创建的那个）
```

5. 点击「添加绑定」保存。如果页面提示需要部署才能生效，点击「部署」。

注意区分：`popvpn-sub-kv` 是 KV 命名空间的名字，可以随便起；`POPVPN_KV` 是代码里写死的变量名，必须一字不差、大小写一致。填反或拼错，刷新时会报 KV 相关错误。

## 第 4 步：填写变量

打开 Worker →「设置」选项卡 → 左侧「变量和机密」→ 点击「+ 添加」，逐个添加下面 5 个变量。


| 名称               | 值                           |
| ------------------ | ---------------------------- |
| `POPVPN_EMAIL`     | 你的 PopVPN 邮箱（或账号号） |
| `POPVPN_PASSWORD`  | 你的 PopVPN 密码             |
| `POPVPN_DEVICE_ID` | 第 0 步生成的 32 位十六进制  |
| `SUB_TOKEN`        | 第 0 步生成的订阅令牌        |
| `PLATFORM`         | `windows`                    |

变量类型有两种，按自己的习惯选：

- **机密**：保存后后台看不到原值，只能覆盖重填。更安全，但忘了就只能换新的。`SUB_TOKEN` 忘了换一个就行；`POPVPN_DEVICE_ID` 忘了再换会多占一台设备，所以这个值务必自己记好。
- **文本**：明文存储，之后随时能在后台直接看到。记性不好的话就选文本，不怕忘。代价是任何能登录你 Cloudflare 账号的人都能看到这些值，所以 Cloudflare 账号本身要保管好，最好开启两步验证。

`PLATFORM` 填 `windows` 即可；也可以填 `android`，不填时默认也是 `windows`。

还有两个可选变量，不加也可以：


| 名称           | 示例值        | 说明                                       |
| -------------- | ------------- | ------------------------------------------ |
| `LOCATIONS`    | `JP,HK,SG,DE` | 只拉取这几个地区；不填则使用默认 15 个地区 |
| `NO_FALLBACKS` | `1`           | 不要备用协议节点；不填表示带备用节点       |

全部添加完后，点击页面底部的「部署」。不点击部署，新填的值不会生效。

### 关于 LOCATIONS（地区限制）

`LOCATIONS` 不填时，默认使用下面 15 个地区，都是地理位置较近和常用的，一般足够用了：

```text
JP,HK,TW,SG,KR,US:SanJose,US:Seattle,GB,DE,FR,NL,CA,AU,CH,SE
```

对应地区为：日本、香港、台湾、新加坡、韩国、美国圣何塞、美国西雅图、英国、德国、法国、荷兰、加拿大、澳大利亚、瑞士、瑞典。

其中台湾、韩国、美国圣何塞、澳大利亚是 Premium 地区。免费账号即使填了也拉不到，只会跳过，不影响其他地区，所以免费账号的节点数量少一些是正常的。

你也可以自己选择地区：地区代码用英文逗号连接，建议不要加空格、不要换行；美国按城市填写，格式为 `US:城市名`，例如 `US:Seattle`。

**不建议把支持地区全部选上。** 目前共支持 472 个地区，全选后刷新时间会非常长。而且 Workers 免费版单次刷新最多 50 个子请求，一轮刷新固定消耗约 12 个（账号校验加节点列表分块），每个地区再占 1 个。因此地区总数建议不超过 30 个，28 个是留了重试余量的安全值。

下面是两个现成的 28 地区组合。把整段复制到 `LOCATIONS` 的值里（类型选「文本」），保存并部署，再按第 6 步手动刷新一次即可生效。

含 Premium 的组合，适合有 Premium 订阅的账号：

```text
JP,HK,TW,SG,KR,TH,MY,ID,PH,VN,US:Seattle,US:LosAngeles,US:NewYork,US:SantaClara,GB,DE,FR,NL,CA,AU,CH,SE,ES,IT,PL,TR,IN,NZ
```

全免费组合，一个 Premium 地区都没有，适合没有订阅的账号：

```text
JP,HK,SG,US:Seattle,US:LosAngeles,US:NewYork,US:SantaClara,GB,DE,FR,NL,CA,CH,SE,ES,IT,PL,FI,NO,DK,IE,AT,BE,CZ,PT,RO,SK,HU
```

修改 `LOCATIONS` 后，需要手动刷新一次（见第 6 步），新地区才会进入缓存；不手动刷新的话，等下一次 Cron 自动刷新也可以。刷新完成后，记得在客户端里更新一次订阅。

常用地区代码参考（2026 年 12 月拉取的数据，之后可能变化）：

免费的非美国地区（29 个）：

```text
AT,BE,CA,CH,CZ,DE,DK,EE,ES,FI,FR,GB,HK,HU,IE,IL,IT,JP,LV,MX,NL,NO,PL,PT,RO,RU,SE,SG,SK
```

中文对应：AT 奥地利、BE 比利时、CA 加拿大、CH 瑞士、CZ 捷克、DE 德国、DK 丹麦、EE 爱沙尼亚、ES 西班牙、FI 芬兰、FR 法国、GB 英国、HK 香港、HU 匈牙利、IE 爱尔兰、IL 以色列、IT 意大利、JP 日本、LV 拉脱维亚、MX 墨西哥、NL 荷兰、NO 挪威、PL 波兰、PT 葡萄牙、RO 罗马尼亚、RU 俄罗斯、SE 瑞典、SG 新加坡、SK 斯洛伐克。

Premium 的非美国地区（34 个）：

```text
AR,AU,BD,BG,BR,CL,CO,EG,GR,HR,ID,IN,IS,KH,KR,LK,LT,LU,MD,MY,NG,NP,NZ,PE,PH,RS,TH,TJ,TM,TR,TW,UA,VN,ZA
```

中文对应：AR 阿根廷、AU 澳大利亚、BD 孟加拉国、BG 保加利亚、BR 巴西、CL 智利、CO 哥伦比亚、EG 埃及、GR 希腊、HR 克罗地亚、ID 印度尼西亚、IN 印度、IS 冰岛、KH 柬埔寨、KR 韩国、LK 斯里兰卡、LT 立陶宛、LU 卢森堡、MD 摩尔多瓦、MY 马来西亚、NG 尼日利亚、NP 尼泊尔、NZ 新西兰、PE 秘鲁、PH 菲律宾、RS 塞尔维亚、TH 泰国、TJ 塔吉克斯坦、TM 土库曼斯坦、TR 土耳其、TW 台湾、UA 乌克兰、VN 越南、ZA 南非。

美国常用城市代码：`US:Seattle` 西雅图、`US:LosAngeles` 洛杉矶、`US:NewYork` 纽约、`US:SantaClara` 圣克拉拉、`US:SanJose` 圣何塞、`US:Chicago` 芝加哥、`US:Dallas` 达拉斯、`US:Atlanta` 亚特兰大、`US:Denver` 丹佛、`US:Miami` 迈阿密、`US:WashingtonDC` 华盛顿特区。

## 第 5 步：添加 Cron 定时任务

1. 打开 Worker →「设置」选项卡 → 左侧「触发器」。
2. 找到「Cron 触发器」，点击「+ 添加 Cron 触发器」。
3. 表达式填写：

```text
0 */6 * * *
```

4. 保存。

这个表达式表示每 6 小时自动刷新一次节点。Cron 按 UTC 时间计算，换算成北京时间是每天凌晨 2 点、早上 8 点、下午 14 点、晚上 20 点。

## 第 6 步：第一次刷新

先验证 Worker 是否正常运行。把下面地址中的子域换成你自己的，在浏览器打开：

```text
https://popvpn-sub.<你的子域>.workers.dev/healthz
```

页面显示 `ok` 就正常。然后触发第一次刷新，把子域和令牌都换成你自己的：

```text
https://popvpn-sub.<你的子域>.workers.dev/sub/<SUB_TOKEN>?refresh=1
```

**这个页面会一直转圈 1～2 分钟，这是正常的，不要关闭标签页，也不要反复刷新。** 它需要登录、拉取节点列表、逐个地区获取节点凭证，全部完成后才返回结果；地区选得越多，或者遇到接口限流重试，等待时间还会更长。成功时会显示类似下面的结果：

```text
refresh ok: 36 proxies
```

数字不一定是 36，取决于地区数量和备用节点数量。失败时会直接显示 `refresh failed:` 加失败原因，可以对照文末的排查表处理。

> 为什么手动刷新必须同步等待？如果响应后在后台刷新，Cloudflare 的后台任务在响应后最多续命 30 秒，而一轮刷新需要 1～2 分钟，会被静默砍掉，缓存永远写不进去，订阅就会一直返回 503。Cron 定时刷新没有这个问题，它的上限是 15 分钟，自动运行不用管。

刷新成功后，打开正式订阅链接验证（去掉 `?refresh=1`）：

```text
https://popvpn-sub.<你的子域>.workers.dev/sub/<SUB_TOKEN>
```

**浏览器会自动下载一个 `popvpn.yaml` 文件，这是正常现象。** 代码设置了附件下载，所以配置不会直接显示在网页里。用记事本或文本编辑器打开下载的文件，能搜索到 `proxies:` 和节点列表，就说明订阅生成成功。

实际使用时不需要手动下载，把订阅链接填进 Clash / mihomo 的订阅里即可，客户端会自己拉取并定时更新。之后节点由 Cron 每 6 小时自动刷新，你不用再手动操作。手动 `?refresh=1` 只在排查问题时使用，不要没事反复点击，节点接口有限流。

其他客户端格式使用同一个链接加参数，浏览器打开时同样会自动下载对应文件：

```text
https://popvpn-sub.<你的子域>.workers.dev/sub/<SUB_TOKEN>?format=v2ray
https://popvpn-sub.<你的子域>.workers.dev/sub/<SUB_TOKEN>?format=singbox
```

不加 `format` 参数时默认是 Clash 格式（`popvpn.yaml`）；`format=v2ray` 下载 `popvpn.txt`；`format=singbox` 下载 `popvpn.json`。

导入 Clash 后，建议选择 `PopVPN-Auto` 节点组，它会自动挑选当前延迟最低的可用节点。

## 第 7 步（可选）：绑定自己的域名

进入 Worker →「设置」→「域名和路由」→「+ 添加」→「自定义域名」，填写例如 `sub.example.com`。域名需要在同一个 Cloudflare 账号下。

不绑定自定义域名也完全能用，workers.dev 的链接一样可以填订阅。注意不要使用已经被其他服务占用的子域名。

## 排查对照表


| 现象                                         | 原因                                                                                           | 处理方法                                                                                                                                                                                                                                                                                                     |
| -------------------------------------------- | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 打开订阅链接返回 404                         | 链接里的`SUB_TOKEN` 与后台填写的不一致，或路径少了 `/sub/`                                     | 对照第 4 步检查令牌和完整路径                                                                                                                                                                                                                                                                                |
| refresh 页面转圈超过 3 分钟                  | 地区多或接口限流重试，刷新还没跑完                                                             | 先不要关页面，再等一会儿；若浏览器超时报错，去 KV 页面看有没有`cache` 键，有就直接打开订阅链接验证，没有就看 Worker 的「日志」选项卡                                                                                                                                                                         |
| `refresh failed: login failed`               | PopVPN 邮箱或密码不对                                                                          | 回第 4 步核对`POPVPN_EMAIL` 和 `POPVPN_PASSWORD`，改完记得点击「部署」                                                                                                                                                                                                                                       |
| `refresh failed` 里提到 KV、undefined 或 get | KV 绑定没做对                                                                                  | 检查第 3 步，绑定变量名称必须是`POPVPN_KV`，且指向正确的 KV 命名空间                                                                                                                                                                                                                                         |
| 订阅链接返回 503，提示 nodes not ready       | 缓存还没生成，或首次刷新失败                                                                   | 打开一次`?refresh=1` 链接并等它跑完，看它显示的具体报错                                                                                                                                                                                                                                                      |
| 节点数量很少                                 | `LOCATIONS` 写了不存在的地区代码，或填了多个 Premium 地区但账号是免费的                        | 修正地区代码，或删掉`LOCATIONS` 变量恢复默认 15 个地区，部署后手动刷新一次                                                                                                                                                                                                                                   |
| Cron 没有自动刷新                            | Cron 表达式填错，或触发器没保存                                                                | 检查第 5 步表达式是否为`0 */6 * * *`，并查看 Worker 日志里有没有定时执行记录                                                                                                                                                                                                                                 |
| Clash 里很多节点显示 Timeout / Error         | 批量测速同时测几十个节点，部分地区或协议（尤其带`-fb` 的备用节点）本身不稳定，或测速请求被限流 | 只要一部分节点有延迟数值、`PopVPN-Auto` 能选出节点，就说明部署和订阅是通的。优先用 `PopVPN-Auto`，以实际打开网页为准，不要只看测速；测速前关掉其他 VPN 或代理，避免二次代理。想让列表干净些，可以加 `NO_FALLBACKS=1` 去掉备用节点，或把 `LOCATIONS` 缩减到附近稳定的地区，改完手动刷新一次并在客户端更新订阅 |
| 改了变量但没生效                             | 添加或修改变量后没有点击「部署」                                                               | 回到「变量和机密」页面点击底部「部署」；改了`LOCATIONS` 还需要再手动刷新一次                                                                                                                                                                                                                                 |

其中 `Timeout` 表示等待超时没有响应，`Error` 表示连接直接失败。个别节点测速失败不等于部署失败，自动选择组会避开不可用的节点。

## 安全提醒

- 订阅链接等于你的节点钥匙，拿到链接的人就能使用你的节点，不要公开分享。怀疑泄露时，换一个新的 `SUB_TOKEN` 并重新部署，旧链接会立刻失效，记得同步更新客户端里的订阅地址。
- 不要把 KV 里的 `state`、`cache` 内容发给别人，里面包含 token 和节点凭证。
- 变量选择「文本」明文存储时，Cloudflare 账号就是最后一道门，务必开启两步验证，不要与他人共用账号。
- 分享脚本本身没有问题，因为脚本里没有你的账号信息；对方需要填自己的邮箱密码，并生成自己的 device_id 和 `SUB_TOKEN`。
- 脚本里包含 PopVPN 客户端内置的签名和加密材料（所有官方 App 里都一样，不是按账号生成的）。小圈子分享无所谓，公开大范围传播可能招致官方轮换密钥，届时脚本会一起失效。

## 完成检查清单

- [ ]  KV 命名空间 `popvpn-sub-kv` 已创建
- [ ]  Worker `popvpn-sub` 已粘贴代码并部署
- [ ]  KV 绑定变量名称是 `POPVPN_KV`
- [ ]  5 个变量（邮箱、密码、device_id、SUB_TOKEN、PLATFORM）已填写并点击过「部署」
- [ ]  Cron 表达式 `0 */6 * * *` 已添加
- [ ]  `/healthz` 页面显示 `ok`
- [ ]  `?refresh=1` 显示 `refresh ok: N proxies`
- [ ]  订阅链接能下载 `popvpn.yaml`，或已直接填进客户端并成功更新
- [ ]  Clash 中 `PopVPN-Auto` 能选出可用节点
