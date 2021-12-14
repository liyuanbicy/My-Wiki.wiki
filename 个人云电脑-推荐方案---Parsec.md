

# Parsec

## 安利原文

[局域网游戏串流：让我们都做一回「云」玩家](https://sspai.com/post/62402)

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/ef864a73e9f04286ab46de53d3deb5e0~tplv-k3u1fbpfcp-zoom-1.image)

Parsec 是游戏串流工具中的新秀。与其他不同的是，Parsec 推荐 PC-PC 间云游戏，不论是局域网还是公网通吃，这就是 Parsec 比较厉害的地方。

两台设备之间的流量不通过 Parsec 云服务器，而是 Peer to Peer，Parsec 自己宣称自己使用了很多技术来保证玩家的联机体验。但国内的家庭宽带一般都是 NAT 环境（部分运营商可以通过打电话要到公网IP地址），运气好点家里有公网IP地址，或者有 FullConeNAT，运气不好的话可能碰到 SymmetricNAT。

至于解决方法，试试在路由器中配置吧，如果运营商限制死了那也没辙了。

首先你需要一个 Parsec 客户端和 Parsec 账号。客户端和账号的相关问题这里不再赘述，只需点击 [这里](https://parsecgaming.com/) 一键搞定。

然后打开。我认为 Parsec 的界面是这几款串流工具中的一流。

让我着重讲讲设置部分，允许连接肯定是要打开的。

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/165b7ed7ef884c93b8be8d76c13a303e~tplv-k3u1fbpfcp-zoom-1.image)

允许连接

带宽限制一定要量力而行，根据自己的宽带上传速度设置。我的宽带是 300M 下行/ 30M 上行，所以这里填入 30Mbps。大部分路由器带有 UPnP 功能，推荐打开，对内网穿透有奇效。至于端口号不用去调整。

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/48858302ab7a4599ac48a095286dbc36~tplv-k3u1fbpfcp-zoom-1.image)

另外，H.265 也可以显著降低串流数据量，提高画面效果。但是如果你的设备不支持H.265硬件编码，就不推荐打开。

在手机或另一台电脑上登陆 Parsec 就能愉快地串流玩游戏了。那么，这样看来即便是 Chromebook 也能流畅游戏。

## 演示视频

https://www.bilibili.com/video/BV1xp4y1i7C6?share_source=copy_web


![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/575c51f070964211bd5fd107a25bb26d~tplv-k3u1fbpfcp-zoom-1.image)

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/8ce6bf32fe0e432eab63a88b65057175~tplv-k3u1fbpfcp-zoom-1.image)

## 下载地址

https://parsec.app/



## 个人见解：

1.  感觉比moonlight简单了不少，
1.  不用设置端口号映射
1.  不用折腾
1.  需要注册账号
1.  需要把光猫改为桥接模式：用路由器拨号上网（不然会报错）
1.  局域网使用一点压力没有
1.  支持即使查看延迟随时改变分辨率设置等（moonlight需要退出设置）
1.  额外支持多人一起联机单机游戏（拳皇类）

# Fastlink 新手推荐（可以游戏的远程相当于高配向日葵）

官网：https://fastlink.icloud.cn/

安装包：

不支持在 Docs 外粘贴 block

使用界面

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/f842e3296cc143a18687e0bc6ae0e702~tplv-k3u1fbpfcp-zoom-1.image)

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/a2f52a1509af4750a938317bfefa4bce~tplv-k3u1fbpfcp-zoom-1.image)

直接远程主机就可以了，码率，FPS那些可以右上角齿轮里面修改。

比较简单，但网络环境最好还是有公网ip。会更稳定些。

实测不太好截图大家可以自己使用一下：

直连内网：6ms

直连外网: 10ms

中转：76ms

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/fe4988285e284f17be3fc9129de33ee2~tplv-k3u1fbpfcp-zoom-1.image)

| 软件       | 被控端占用率    | 优化        | 备注         | 声音    | 网络                             |
| -------- | --------- | --------- | ---------- | ----- | ------------------------------ |
| parsec   | 1%不到可忽略不计 | 支持鼠标侧键映射  | 被控端双屏可以无感知 | 复制主控端 | 外网稳定性不如后者（若一端没有公网ip容易波动）       |
| fastlink | 30%       | 不支持鼠标侧键映射 |            | 虚拟声卡  | 稳定性较高，几乎不波动。若双端网络不支持会走中转延迟100+ |
|          |           |           |            |       |                                |
|          |           |           |            |       |                                |
|          |           |           |            |       |                                |

Parsec

延迟和帧率

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/3349450c782243cb8472ec395c0df6f0~tplv-k3u1fbpfcp-zoom-1.image)

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/55191aefb8b74bc2812ec69757972fe9~tplv-k3u1fbpfcp-zoom-1.image)

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/f12dd695220844f6a08bc80be8d2a7c5~tplv-k3u1fbpfcp-zoom-1.image)