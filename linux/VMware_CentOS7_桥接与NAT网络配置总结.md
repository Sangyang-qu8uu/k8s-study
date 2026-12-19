# VMware Workstation 网络配置问题总结：桥接模式与 NAT 模式

## 一、实验环境说明

本文档基于以下环境整理：

  项目             环境
  ---------------- ----------------------------------------------
  虚拟化软件       VMware Workstation
  Linux 系统       CentOS 7 x86_64
  Linux 网卡       ens33
  Windows 宿主机   Windows
  网络配置文件     `/etc/sysconfig/network-scripts/ifcfg-ens33`
  网络管理服务     NetworkManager、network
  涉及网络模式     Bridged（桥接）、NAT

本文中的静态 IP 示例为 `192.168.200.131`。NAT 网关示例为
`192.168.200.2`，实际使用前必须以 VMware「虚拟网络编辑器 → VMnet8 → NAT
设置」显示的网关为准。

## 二、桥接模式（Bridged）

### 1. 工作原理

桥接模式相当于让虚拟机直接接入 Windows 所连接的物理局域网。

``` text
             物理路由器
             192.168.1.1
                  |
          +-------+-------+
          |               |
     Windows 宿主机    VMware 虚拟机
     192.168.1.x       CentOS 7
                       192.168.1.x
```

桥接模式下： - CentOS 与 Windows 所在物理局域网处于同一网络。 - CentOS
可以从物理路由器获取 DHCP 地址。 - 默认网关通常是物理路由器，例如
`192.168.1.1`。 - VMnet8 不负责桥接网络通信；VMnet0 通常用于桥接。

### 2. 遇到的问题

#### 问题一：虚拟机未获取到 IP

使用以下命令查看网卡：

``` bash
ip addr show ens33
```

可以使用 DHCP 客户端主动请求地址：

``` bash
dhclient -v ens33
```

`dhclient` 用于 DHCP 自动获取地址，不适合在静态 IP 排查过程中随意执行。

#### 问题二：VMnet0 缺失

曾在 VMware 虚拟网络编辑器中看到 VMnet1、VMnet8，但没有看到 VMnet0。

排查思路： 1. 以管理员身份打开 Virtual Network Editor。 2. 检查 VMnet0
是否存在。 3. 必要时考虑 Restore Defaults 恢复 VMware 默认虚拟网络。 4.
将 VMnet0 桥接到 Windows 实际使用的物理网卡。

注意：Restore Defaults 可能重置已有虚拟网络配置，操作前先记录现有设置。

#### 问题三：网卡同时出现 DHCP 和静态 IP

曾观察到类似输出：

``` text
inet 192.168.1.75/24 scope global dynamic ens33
inet 192.168.1.123/24 scope global secondary ens33
```

含义： - `192.168.1.75`：DHCP 动态获取的地址。 -
`192.168.1.123`：网卡上的另一个地址，表现为 secondary。 - `dynamic`
表示动态地址；`secondary` 表示辅助地址。

执行 `systemctl restart network` 后，曾观察到 DHCP
地址仍在，而静态地址消失。这提示需要检查 NetworkManager
实际使用的连接配置，不能只看 ifcfg 文件。

## 三、CentOS 7 网卡配置

### 1. 配置文件位置

``` bash
/etc/sysconfig/network-scripts/ifcfg-ens33
```

查看：

``` bash
cat /etc/sysconfig/network-scripts/ifcfg-ens33
```

### 2. 常见配置项

  配置项        含义
  ------------- ------------------------
  `TYPE`        网卡类型
  `BOOTPROTO`   IP 获取方式
  `NAME`        连接名称
  `DEVICE`      网卡设备名称
  `ONBOOT`      系统启动时是否启用网卡
  `IPADDR`      静态 IP 地址
  `NETMASK`     子网掩码
  `GATEWAY`     默认网关
  `DNS1`        DNS 服务器

### 3. DHCP 配置示例

``` ini
TYPE=Ethernet
BOOTPROTO=dhcp
NAME=ens33
DEVICE=ens33
ONBOOT=yes
```

`BOOTPROTO=dhcp` 表示通过 DHCP 自动获取 IP。

### 4. 静态 IP 配置示例

桥接模式示例：

``` ini
TYPE=Ethernet
BOOTPROTO=none
NAME=ens33
DEVICE=ens33
ONBOOT=yes

IPADDR=192.168.1.123
NETMASK=255.255.255.0
GATEWAY=192.168.1.1
DNS1=192.168.1.1
```

曾经出现过网关拼写错误：

``` ini
GATEWAY=192,168.1.1
```

正确写法：

``` ini
GATEWAY=192.168.1.1
```

IP 地址各段之间必须使用英文句点 `.`，不能使用逗号。

## 四、NetworkManager 与 network 服务排查

### 1. 查看服务状态

``` bash
systemctl is-active NetworkManager
systemctl is-active network
```

此前两个服务都显示
`active`。这只能说明服务处于运行状态，不代表配置一定一致或没有冲突。

### 2. 查看 NetworkManager 连接

``` bash
nmcli connection show
```

曾看到活动连接：

``` text
NAME        UUID                                  TYPE      DEVICE
有线连接 1  f15224be-c96d-3a63-aa4b-29a415f6e7c9  ethernet  ens33
```

这说明 NetworkManager 当前有一个名为"有线连接 1"的连接配置绑定到
`ens33`。

### 3. 查看连接实际 IPv4 配置

``` bash
nmcli connection show "有线连接 1" | grep -E 'ipv4.method|ipv4.addresses|ipv4.gateway'
```

也可以查看更完整的信息：

``` bash
nmcli -f connection.id,connection.uuid,connection.interface-name,ipv4.method,ipv4.addresses,ipv4.gateway,ipv4.dns connection show "有线连接 1"
```

重点检查： - `ipv4.method`：`auto` 表示 DHCP，`manual`
表示手动静态配置。 - `ipv4.addresses`：实际配置的地址。 -
`ipv4.gateway`：实际配置的网关。

### 4. 重新加载配置

``` bash
nmcli connection reload
```

该命令用于重新加载 NetworkManager
连接配置；它不等于重新激活连接，也不保证地址已经切换。

网络配置修改前，建议先检查 NetworkManager 连接配置与 ifcfg
文件是否对应。避免同时用多套配置管理同一块网卡。

## 五、NAT 模式（VMnet8）

### 1. 工作原理

NAT 模式下，CentOS 接入 VMware 创建的 VMnet8 虚拟网络，再通过 VMware NAT
服务访问外部网络。

``` text
                 物理路由器
                192.168.1.1
                     |
               Windows 宿主机
                     |
               VMware NAT 服务
                     |
                VMnet8 网络
              192.168.200.0/24
                     |
                  CentOS 7
               192.168.200.131
```

NAT 模式下： - CentOS 使用 VMnet8 所在网段的地址。 - 默认网关应为 VMware
NAT 网关。 - 不应继续使用桥接模式的物理路由器网关 `192.168.1.1`。

### 2. VMnet8 网络规划

为了让 CentOS 使用 `192.168.200.131`，VMnet8 应配置为：

  配置项           示例值
  ---------------- -------------------
  子网 IP          `192.168.200.0`
  子网掩码         `255.255.255.0`
  NAT 网关         `192.168.200.2`
  CentOS 静态 IP   `192.168.200.131`

说明： - `192.168.200.0` 是子网地址，不是子网掩码。 - `255.255.255.0`
才是子网掩码。 - `192.168.200.2` 是常见示例，必须以 VMware NAT
设置中的实际网关为准。

### 3. CentOS NAT 静态 IP 示例

确认 VMnet8 子网、掩码和 NAT 网关后，`ifcfg-ens33` 可以配置为：

``` ini
TYPE=Ethernet
BOOTPROTO=none
NAME=ens33
DEVICE=ens33
ONBOOT=yes

IPADDR=192.168.200.131
NETMASK=255.255.255.0
GATEWAY=192.168.200.2
DNS1=192.168.200.2
```

前提： - VMnet8 子网确实为 `192.168.200.0/24`。 - NAT 网关实际为
`192.168.200.2`。 - `192.168.200.131` 未被其他设备占用。 - VMware NAT
服务正常工作。

### 4. NAT 模式下遇到的问题

切换到 NAT 后，CentOS 使用目标地址 `192.168.200.131`，路由表显示：

``` text
default via 192.168.200.2 dev ens33 proto static metric 100
```

这说明系统中存在默认路由，下一跳为 `192.168.200.2`。

但默认路由存在，不代表网关一定可达。随后测试发现： - 无法 ping 通
`192.168.200.2`。 - 无法正常访问外部网络。

排查重点转向 VMware VMnet8 虚拟网络及 VMware NAT 服务。

## 六、VMware NAT / DHCP 服务检查

在 Windows 宿主机上：

1.  按 `Win + R`。
2.  输入 `services.msc`。
3.  检查以下服务：

  服务                  作用
  --------------------- --------------------------------------------
  VMware NAT Service    为 VMnet8 提供 NAT 地址转换
  VMware DHCP Service   为 VMware 虚拟网络中的客户端分配 DHCP 地址

如果 NAT 服务没有正常运行，虚拟机即使配置了正确的静态 IP
和默认路由，也可能无法通过 NAT 访问外网。

本次排查最终将问题定位到 VMware NAT
服务异常。修复后应重新测试网关和外网连通性。

注意：静态 IP 不依赖 DHCP 服务分配地址，但 NAT 转发仍依赖 NAT 服务。DHCP
服务异常与 NAT 服务异常不是同一件事。

## 七、常用网络排查命令清单

### 1. 查看网卡地址

``` bash
ip addr
ip addr show ens33
```

### 2. 查看路由表

``` bash
ip route
```

重点看：

``` text
default via 网关地址 dev ens33
```

桥接模式示例：

``` text
default via 192.168.1.1 dev ens33
```

NAT 模式示例：

``` text
default via 192.168.200.2 dev ens33
```

### 3. 查看 ifcfg 配置

``` bash
cat /etc/sysconfig/network-scripts/ifcfg-ens33
```

### 4. 查看网络服务

``` bash
systemctl status NetworkManager
systemctl status network
systemctl is-active NetworkManager
systemctl is-active network
```

### 5. 查看 NetworkManager 连接

``` bash
nmcli connection show
```

### 6. 测试默认网关

桥接模式示例：

``` bash
ping -c 4 192.168.1.1
```

NAT 模式示例：

``` bash
ping -c 4 192.168.200.2
```

### 7. 测试外部 IP 连通性

``` bash
ping -c 4 223.5.5.5
```

### 8. 测试 DNS 解析

``` bash
ping -c 4 www.baidu.com
```

### 9. 请求 DHCP 地址

``` bash
dhclient -v ens33
```

仅在使用 DHCP 自动获取地址时使用。

### 10. 重新加载 NetworkManager 配置

``` bash
nmcli connection reload
```

### 11. 重启传统 network 服务

``` bash
systemctl restart network
```

注意：重启网络可能中断 SSH 或远程连接。建议通过 VMware
控制台操作，并在确认配置正确后再执行。

## 八、桥接模式与 NAT 模式对比

  -----------------------------------------------------------------------
  对比项                  桥接模式                NAT 模式
  ----------------------- ----------------------- -----------------------
  虚拟机接入网络          物理局域网              VMware VMnet8

  IP 来源                 物理路由器 DHCP         VMware DHCP 或手动配置
                          或手动配置              

  IP 网段示例             `192.168.1.0/24`        `192.168.200.0/24`

  默认网关示例            `192.168.1.1`           `192.168.200.2`

  外网访问方式            通过物理局域网          通过 VMware NAT 转发

  常见排查点              VMnet0                  VMnet8、NAT 网关、NAT
                          桥接网卡、物理网络 DHCP 服务
  -----------------------------------------------------------------------

### 适合使用桥接模式的场景

-   希望虚拟机直接加入物理局域网。
-   希望局域网其他设备直接访问虚拟机。
-   需要模拟服务器直接部署在局域网中的情况。

### 适合使用 NAT 模式的场景

-   虚拟机主要需要访问互联网。
-   不希望虚拟机直接接入物理局域网。
-   希望由 VMware 管理虚拟网络和 NAT 转发。

## 九、最终配置参考

### 桥接模式示例

``` ini
TYPE=Ethernet
BOOTPROTO=none
NAME=ens33
DEVICE=ens33
ONBOOT=yes

IPADDR=192.168.1.123
NETMASK=255.255.255.0
GATEWAY=192.168.1.1
DNS1=192.168.1.1
```

前提：桥接到正确的物理网卡，地址未被占用，网关与实际局域网一致。

### NAT 模式示例

``` ini
TYPE=Ethernet
BOOTPROTO=none
NAME=ens33
DEVICE=ens33
ONBOOT=yes

IPADDR=192.168.200.131
NETMASK=255.255.255.0
GATEWAY=192.168.200.2
DNS1=192.168.200.2
```

前提：VMnet8 子网为 `192.168.200.0/24`，NAT 网关确实为
`192.168.200.2`，地址没有冲突，VMware NAT 服务正常。

## 十、本次学习总结与排查顺序

本次主要掌握了：

1.  桥接模式与 NAT 模式的区别。
2.  VMnet0、VMnet1、VMnet8 的基本用途。
3.  CentOS 7 使用 `ifcfg-ens33` 配置静态 IP。
4.  通过 `ip addr` 查看网卡地址。
5.  通过 `ip route` 查看默认路由。
6.  通过 `nmcli connection show` 查看 NetworkManager 实际连接配置。
7.  DHCP 地址与静态地址同时存在时的排查思路。
8.  VMware NAT 服务异常会影响 NAT 网络转发。

建议以后按以下顺序排查：

``` text
1. 检查 VMware 虚拟机网络适配器模式
             |
2. 检查 VMnet0 或 VMnet8 网络配置
             |
3. 检查 VMware NAT / DHCP 服务状态
             |
4. 检查 CentOS 网卡 IP 和子网掩码
             |
5. 检查 CentOS 默认路由
             |
6. ping 默认网关
             |
7. 测试外部 IP
             |
8. 测试 DNS 域名解析
```

**核心经验：切换网络模式后，不能只修改 CentOS 的
IP。必须同时核对虚拟网络子网、子网掩码、默认网关、DNS，以及 VMware
对应的虚拟网络服务。**

桥接模式使用物理局域网的地址和网关；NAT 模式使用 VMnet8 的地址和 VMware
NAT 网关。
