---
创建时间: 2026-12-20T03:45:55+08:00
修改时间: 2026-12-20T04:08:00+08:00
---

#AIGC

我想把几个编程工具的用量放在一起看，就把 MiniMax Code（MCode）也接到了自己的 CLI Proxy API（CPA）网关，用的是 M Plan 的 API Key。

网关终于能统计到这部分请求了。可我打开 MiniMax 官网一看，同一个账号、同一个 M4，用量却分成了两行。直接在 MCode 里登录时，网页上显示的来源是「MiniMax Code」，通过网关的 API Key 调用时，显示的则是「订阅 API 调用」。

按当时的 [M Plan 错峰优惠规则](https://platform.minimax.cn/docs/m-plan/off-peak-offer)，北京时间晚上 11 点到次日早上 9 点，在 MiniMax Code 里使用 M4，消耗的套餐额度减半。DeepSeek 用订阅 API Key 调用也能享受优惠，M4 对调用来源有要求。

能不能让请求经过自己的网关，官网也照样认作 MiniMax Code？

## 让网关自己登录 MiniMax

我挑了一个当时没在用的模型 M3 做实验。MCode 里仍然选自定义 Provider，上游地址换成 MCode 原生登录时用的接口，再用已有的 OAuth 访问令牌发了一次请求。几分钟后，官网多出了一行 M3 的用量，来源正是「MiniMax Code」。

这样一来，MCode 只要把请求发给 CPA，网关就能接手登录和转发。这里有个容易踩的坑，直接把电脑上的登录凭证复制给网关，两个程序就会用同一份刷新令牌。一边续期拿到新令牌，另一边手里的旧令牌可能就失效了。让网关单独登录一次，两边就能各自续期。

正准备自己写插件时，我找到了 [ThomasJLasky/cpa-minimax-code](https://github.com/ThomasJLasky/cpa-minimax-code)。作者已经做好了设备码登录、自动续期、请求转发和每日签到，主要用来花掉签到领的积分。当时它支持的模型最高到 M3.1 Flash，而我平时用得最多的是套餐里的 M4 和 DeepSeek Flash。

我把项目 [Fork 了一份](https://github.com/enihsyou/cpa-minimax-code)，加上这两个模型，沿用原来 API Key 渠道的模型名。这样切换渠道时，各个客户端都不用改模型配置。原先在 Oh My CPA 里只能查积分，现在还能看到套餐档位、5 小时和每周各剩多少额度，以及什么时候重置。

写这篇时，这些改动只部署在我自己的网关上，公开的 Fork 里还没有。

实际用起来，只需要在网关上登录 MiniMax。先在 CPA 的 OAuth 页面选 MiniMax，按提示完成设备授权。再在 MCode 里添加自定义 Provider，选 Anthropic Messages 协议，填入 CPA 的地址和网关密钥。MiniMax 的 OAuth 令牌留在网关上，由插件自动续期。

## 怎么确认请求走对了

如果网关上同时配了 API Key 和 OAuth，两个渠道又用了相同的模型名，光看模型能不能回答，很难知道它走了哪条路。

我的办法是挑一个暂时没在用的模型，先从 MiniMax 官网导出一份用量明细 CSV。通过网关发一次请求，等大约 5 分钟再导出一份，比较同一时段里哪一行多了用量。对照时要留意，网页上的「订阅 API 调用」在导出的 CSV 里写作 `-`，而「MiniMax Code」原样保留。

我用 DeepSeek Flash 和 M3.1 Flash 各试了一次。两次请求都能在网关里查到，官网新增的用量也都落在「MiniMax Code」名下，连缓存读取的 Token 数都对得上。后来从 T3 Code 里调用 MCode，结果也一样。确认来源后，我就停用了原来的两条 API Key 渠道。至于 M4 在夜间实际扣了多少套餐额度，我还没单独测过。

## 接上网关后，1M 上下文选项去哪了

我在 T3 Code 里通过 ACP 使用 MCode。原版 MCode 的 M4 可以在 400K 和 1M 之间切换，换成自定义 Provider 以后，模型选得到，切换窗口的选项却没了。

这个选项由 MCode 提供。在 `~/.minimax/config.yaml` 里，给自定义模型填 `limit.context` 只能设定一个窗口大小。想让 T3 Code 显示可选项，还得在 `contextWindowOptions` 里列出 400K 和 1M。思考强度同理，配置项叫 `thinking.effortOptions`。

有个细节值得留意。原版 MCode 会在 1M 旁边提醒用量较高，自定义模型即使配好了窗口选项，也看不到这句提醒。
