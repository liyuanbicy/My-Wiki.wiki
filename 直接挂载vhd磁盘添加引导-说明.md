

二、使用CMD设置引导

-   使用**管理员**方式打开cmd 命令提示符

**命令合集**

```
bcdedit /copy {current} /d "VHD Boot"

bcdedit /v

bcdedit /set {GUID} device vhd=[D:]\Win10.vhdx

bcdedit /set {GUID} osdevice vhd=[D:]\Win10.vhdx

bcdedit /set {GUID} description "New Menu Description Goes Here!"

bcdedit /default {GUID}

bcdedit /displayorder {GUID_1} {GUID_2}

bcdedit /timeout 10
```

## 以下为拆分步骤

```
bcdedit /copy {current} /d "VHD Boot"
```

### 复制GUID， 并命名引导为‘’ VHD BOOT‘’

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/a62acffcda3b4956864a7fa3cccf13f0~tplv-k3u1fbpfcp-zoom-1.image)

```
bcdedit /v  
```

### 显示所有启动加载器信息

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/137b79b475b44be1b22c3a086829a8ff~tplv-k3u1fbpfcp-zoom-1.image)

### 指定GUID对应的系统路径(复制标红的GUID)

)

```
bcdedit /set {GUID} device vhd=[D:]\Win10.vhdx
```

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/d3821b7bcf6c46d9b444e71276e94da5~tplv-k3u1fbpfcp-zoom-1.image)

### 指定GUID对应的OS启动路径

```
bcdedit /set {GUID} osdevice vhd=[D:]\Win10.vhdx
```

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/e51baeef9b944d0dbeac4f18e4e5fb38~tplv-k3u1fbpfcp-zoom-1.image)

### 创新新的引导菜单（无需操作）

```
bcdedit /set {GUID} description "New Menu Description

Goes Here!"
```

### 设置默认引导

```
    bcdedit /default {GUID}
```

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/66e67be7cf004b95ad907fc86c23898d~tplv-k3u1fbpfcp-zoom-1.image)

### 设定启动系统显示顺序

```
bcdedit /displayorder {GUID_1} {GUID_2}
```

### 设置引导选择等待时间

```
bcdedit /timeout 10
```

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/5de9abc71a6a4ab7add2cfa5ecc8a126~tplv-k3u1fbpfcp-zoom-1.image)

在msconfig 中也可以修改默认引导选项+菜单时间

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/0ce592ae04d84ae99ac9103157ae2dee~tplv-k3u1fbpfcp-zoom-1.image)

# 开机启动选择

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/9f48b5757eaf423daa8e90b4431735de~tplv-k3u1fbpfcp-zoom-1.image)

# 注意事项

-   > VHDX系统可以直连笔记本硬件设备，所以想要发挥完全功能 还是需要打驱动的!
-   > VHDX启动后的C盘 ，实际存储于 物理机D盘也就是显示的E盘中。
-   > 你的VHDX系统文件增多了，E盘（物理机D盘）空间大小也就增多了。

> ![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/01f7bfc03f9248eea17570adbcd16054~tplv-k3u1fbpfcp-zoom-1.image)