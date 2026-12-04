---
title: "OVS的network构建"
date: 2026-12-04 13:46:00 +0800
categories: [OVS, network构建]
tags: [OVS]
description: 这一篇文章主要介绍了如何在Linux系统上编译和启动OVS（Open vSwitch）。
mermaid: true
---

OVS本身是二层交换机，这里使用network namespace和veth模拟两台主机，并把他们网卡挂到OVS网桥上。结构如图所示：

```bash
   netns h1                     netns h2
  ┌─────────┐                 ┌─────────┐
  │  veth1  │                 │  veth2  │
  │10.0.0.1 │                 │10.0.0.2 │
  └────┬────┘                 └────┬────┘
       │ veth pair                 │ veth pair
  ┌────┴────┐                 ┌────┴────┐
  │  ovs1   │                 │  ovs2   │
  └────┬────┘                 └─────┬───┘
       └──────── br0 (OVS) ─────────┘
```

开启OVS前要先加载内核自带的openvswitch模块，这些指令建议在root用户下执行，即`sudo -i`。

```bash
sudo modprobe openvswitch           # 加载内核自带的 OVS 模块，OVS 的内核转发靠它
lsmod | grep openvswitch            # 确认模块已加载，能列出 openvswitch 即成功
export PATH=$PATH:/usr/local/share/openvswitch/scripts
ovs-ctl start
sudo ovs-vsctl show                 # 查看 OVS 配置，能输出 Open_vSwitch 就说明服务正常
```

![示例一](/assets/img/ovs-sample-network/ovs-sample-network-1.png)

首先建立一个 OVS 网桥 br0。

```bash
sudo ovs-vsctl add-br br0           # 创建 br0 网桥，相当于一台虚拟二层交换机
sudo ip link set br0 up             # 拉起网桥的本地接口，不 up 端口链路就是 down
sudo ovs-vsctl show                 # 确认 br0 已建好、端口状态正常
```

![示例二](/assets/img/ovs-sample-network/ovs-sample-network-2.png)

造两台主机并接入 OVS 网桥 br0。

```bash
sudo ip netns add h1                                       # 创建网络命名空间 h1，模拟一台独立主机（独立网络栈）
sudo ip netns add h2                                       # 创建 h2
sudo ip link add veth1 type veth peer name ovs1            # 建一对 veth 虚拟网线，两端分别叫 veth1 / ovs1
sudo ip link add veth2 type veth peer name ovs2            # 建第二对网线 veth2 / ovs2
sudo ip link set veth1 netns h1                            # 把 veth1 一端放进 h1，成为 h1 的网卡
sudo ip link set veth2 netns h2                            # 把 veth2 一端放进 h2
sudo ovs-vsctl add-port br0 ovs1                           # 把 ovs1 插到 br0 上，成为交换机的一个端口
sudo ovs-vsctl add-port br0 ovs2                           # 把 ovs2 插到 br0 上
sudo ip link set ovs1 up                                   # 拉起 ovs1，端口不 up 交换机收不到包
sudo ip link set ovs2 up                                   # 拉起 ovs2
```

![示例三](/assets/img/ovs-sample-network/ovs-sample-network-3.png)

将架构配置好后，就开始给主机配置IP地址。

```bash
sudo ip netns exec h1 ip link set lo up                    # 在 h1 内拉起回环接口 lo，lo是内核虚拟出来的一个假网卡
sudo ip netns exec h1 ip addr add 10.0.0.1/24 dev veth1    # 给 h1 的 veth1 配 IP 10.0.0.1/24
sudo ip netns exec h1 ip link set veth1 up                 # 拉起 h1 的网卡，否则地址不生效
sudo ip netns exec h2 ip link set lo up                    # h2 拉起 lo
sudo ip netns exec h2 ip addr add 10.0.0.2/24 dev veth2    # 给 h2 配 IP 10.0.0.2/24
sudo ip netns exec h2 ip link set veth2 up                 # 拉起 h2 的网卡
```

![示例四](/assets/img/ovs-sample-network/ovs-sample-network-4.png)

验证是否连通

```bash
sudo ip netns exec h1 ping -c 3 10.0.0.2      # 在 h1 内 ping h2，通即说明 OVS 二层转发成功
```

![示例五](/assets/img/ovs-sample-network/ovs-sample-network-5.png)

使用流表控制转发

```bash
sudo ovs-ofctl add-flow br0 "priority=100,ip,nw_src=10.0.0.1,nw_dst=10.0.0.2,actions=drop"   # 加一条高优先级流：h1→h2 的 IP 包直接丢弃
sudo ip netns exec h1 ping -c 2 10.0.0.2                   # 验证丢包生效，应当不通（包进 br0 先匹配到这条高优先级流，动作是 drop，直接丢了，所以不通）
sudo ovs-ofctl del-flows br0                               # 清空全部流表
sudo ovs-ofctl add-flow br0 "priority=0,actions=NORMAL"    # del-flows清空后连默认转发流都没了，交换机变成全丢，需补一条actions=NORMAL恢复学习交换。
sudo ip netns exec h1 ping -c 2 10.0.0.2                   # 再 ping，验证已恢复通
```

![示例六](/assets/img/ovs-sample-network/ovs-sample-network-6.png)

OVS的主机可以使用VLAN（虚拟局域网）来进行隔离

```bash
sudo ovs-vsctl set port ovs1 tag=10                        # 给 ovs1 端口打 VLAN 10 标签
sudo ovs-vsctl set port ovs2 tag=20                        # 给 ovs2 端口打 VLAN 20 标签（不同 VLAN 互相隔离）
sudo ip netns exec h1 ping -c 2 10.0.0.2                   # 不同 VLAN，应当不通
sudo ovs-vsctl set port ovs2 tag=10                        # 把 ovs2 也改成 VLAN 10
sudo ip netns exec h1 ping -c 2 10.0.0.2                   # 同一 VLAN，应当通
```

![示例七](/assets/img/ovs-sample-network/ovs-sample-network-7.png)

清理环境

```bash
sudo ovs-vsctl del-br br0                                  # 删除 br0 网桥，其下所有端口一并移除
sudo ip netns del h1                                       # 删除命名空间 h1，里面网卡（含 veth1）随之消失
sudo ip netns del h2                                       # 删除命名空间 h2
```

观察OVS内部的状态相关指令

```bash
sudo ovs-vsctl show                   # 查看网桥、端口、控制器等整体配置
sudo ovs-ofctl show br0               # 列出 br0 的端口及端口号（加流表要用端口号）
sudo ovs-ofctl dump-ports br0         # 查看每个端口收发包/字节/错误/丢包统计
sudo ovs-ofctl dump-flows br0         # 查看 OpenFlow 流表，默认只有一条 NORMAL（学习交换机）
sudo ovs-appctl dpif/dump-flows br0   # 查看内核 datapath 实际生效的流及命中计数
```

排查命令

```bash
sudo ovs-vsctl list port                                   # 逐个端口看状态、tag、错误计数
sudo ovs-ofctl dump-flows br0                              # 查看流表，确认流是否生效、命中计数是否增加
sudo ovs-appctl ofproto/trace br0 in_port=1,dl_src=...,dl_dst=...,ip,nw_src=10.0.0.1,nw_dst=10.0.0.2   # 模拟一个包走一遍流水线，看命中哪条流、最终什么动作
sudo ip netns exec h1 ip addr                              # 确认 IP 和网卡 up 状态
sudo dmesg | tail -20                                      # 看内核有没有丢包/模块报错
```
