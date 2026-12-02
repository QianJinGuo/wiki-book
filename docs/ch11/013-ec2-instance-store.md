# 如何保护 EC2 实例存储（Instance Store）数据不丢失：场景分析与自动化防护实践

> 📊 Level ⭐⭐⭐ | 17.2KB

→ [原文存档](https://aws.amazon.com/cn/blogs/china/how-to-ec2-instance-storage-instance-store)

## 如何保护 EC2 实例存储（Instance Store）数据不丢失：场景分析与自动化防护实践

摘要：Amazon EC2 实例存储（Instance Store）以其极致 I/O 性能被广泛用于分布式存储和缓存场景，但其”实例中断即数据丢失”的特性常被低估。本文系统梳理了 21 种导致 Instance Store 数据丢失的场景，并提供了一套从 Stop/Terminate Protection、SCP 策略到 EventBridge + Lambda 自动化巡检的纵深防御方案（Defense in Depth），附带可直接部署的开源代码。

**目录**

01 一、为什么需要关注 Instance Store 数据保护？

02 二、Instance Store 数据丢失的完整场景梳理

03 三、纵深防御方案

04 四、运维巡检清单

05 五、最佳实践总结

06 六、总结

* * *

## **一、为什么需要关注 Instance Store 数据保护？**

许多高性能工作负载选择 EC2 Instance Store（Local NVMe SSD）作为本地数据存储，以获取极致的 IOPS 和低延迟。典型场景包括：

  * 基于 RocksDB 的分布式存储：如 Apache Kvrocks（Redis 兼容的磁盘 KV 存储）、TiKV 等，RocksDB 本身是磁盘密集型引擎，对 IOPS 和延迟有极高要求，是 Instance Store 的典型用户
  * 消息队列的日志存储：如 Apache Kafka Broker 的 Log Segments，写入吞吐量极大
  * 大数据 Shuffle 和临时计算：如 Apache Spark 的 Shuffle 数据、Presto Worker 本地缓存

这些场景的共同特点是：对磁盘 IOPS/延迟极度敏感，且通过应用层多副本（如 Kafka 的 Replication Factor、Kvrocks 的主从复制）来保障数据可靠性，因此可以接受单节点 Instance Store 的临时性。然而在单可用区部署或多副本尚未完全就绪的阶段，一旦实例生命周期被意外中断（停止、终止、迁移），Instance Store 上的数据将立即且不可逆地丢失。在现代云运维中，中断实例生命周期的方式远超我们的直觉 — 不仅包括人为误操作，还包括 Auto Recovery、ASG 缩容、Karpenter 节点整合等系统自动触发的行为。

## **二、Instance Store 数据丢失的完整场景梳理**

根据 AWS 官方文档和实际运维经验，我们梳理了可能导致 Instance Store 数据丢失的场景，共计 6 大类、21 个子场景：

序号 | 触发来源 | 操作类型 | 数据丢失? | 推荐防护 | 备注

---|---|---|---|---|---

1 | 控制台/API/CLI/SDK | 重启（Reboot） | ✕ | — | 唯一安全的中断操作

2 | OS 内部 | 重启 | ✕ | — | 等同于 API 重启

3 | 用户触发：控制台/API/CLI/SDK | 停止（Stop） | ✓ | 方案 A | 最常见误操作

4 | 用户触发：控制台/API/CLI/SDK | 休眠（Hibernate） | ✓ | 方案 A | 容易被忽视

5 | 用户触发：控制台/API/CLI/SDK | 终止（Terminate） | ✓ | 方案 A | 不可逆

6 | 服务角色（IAM Role）触发 | 停止 | ✓ | 方案 A | 如 SSM Automation

7 | 服务角色（IAM Role）触发 | 终止 | ✓ | 方案 A | 如 Cost Explorer 自动操作

8 | EC2 简化自动恢复 | 实例迁移到新主机 | ✓ | 关闭 Auto Recovery | 默认开启!

9 | CloudWatch 操作型恢复 | 实例恢复 | ✓ | 关闭 CW Alarm Action | 需手动排查

10 | Auto Scaling Group | 缩容终止实例 | ✓ | 方案 B | 集群场景

11 | Karpenter | 节点整合/缩容 | ✓ | do-not-disrupt | K8s 场景

12 | 自定义缩容逻辑 | 缩容 | ✓ | 需自行管控 | 如自研调度器

13 | OS 内部 | shutdown/halt 命令 | ✓ | 需自行管控 | 误操作或脚本触发

14 | OS 内部 | 休眠 | ✓ | 需自行管控 | 罕见但可能

15 | OS 内部 | 内核崩溃（无法重启） | ✓ | 需自行管控 | 系统级故障

16 | AWS 平台 | 底层硬件故障 | ✓ | 多副本多 AZ | 不可控

17 | AWS 平台 | 实例维护事件 | ✓ | 多副本多 AZ | 提前通知

18 | AWS 平台 | Spot 实例回收 | ✓ | 多副本多 AZ | 2分钟警告

19 | AWS 平台 | 账户欠费停机 | ✓ | 需自行管控 | 账单管理

20 | AWS 平台 | 重启失败导致状态异常 | ✓ | 需自行管控 | 极端场景

21 | 其他未穷举 | — | ✓ | 需自行管控 | 无法完全列举
  
### 2.1 关键发现

  * 重启（Reboot）是唯一安全的操作 — 无论通过 API 还是 OS 内部执行
  * 19 种有风险的场景中，约 10 种可以通过 API 层面的保护机制防御（方案 A/B）
  * AWS 平台触发的场景（硬件故障、维护、Spot 回收）无法通过保护 API 阻止，只能依赖多副本 + 多可用区架构
  * 很多团队只关注了”人为误操作”，却忽略了 Auto Recovery、ASG 缩容等系统自动触发的风险

## **三、纵深防御方案**

### 3.1 方案 A：API 层保护（防人为误操作 + 服务角色操作）

适用场景：#3-#9

**3.1.1 第一层：实例级保护**

启用停止保护（Stop Protection）：

    
    
    aws ec2 modify-instance-attribute \

        --instance-id i-xxx \

        --disable-api-stop

启用终止保护（Termination Protection）：

    
    
    aws ec2 modify-instance-attribute \

        --instance-id i-xxx \

        --disable-api-termination

标记需要保护的实例：
    
    
    aws ec2 create-tags \

        --resources i-xxx \

## 深度分析

### 一、"实例即数据"：性能与持久性的架构对价

Instance Store 之所以快，是因为直接暴露宿主机本地 NVMe SSD、绕过 EBS 的网络虚拟化存储栈；代价是数据生命周期与实例所在物理机强绑定，任何让实例"换一台主机"的事件都让本地盘内容不可逆消失。 典型用户是 RocksDB 系存储（Kvrocks、TiKV）、Kafka Log Segments、Spark Shuffle 与 Presto 缓存——共同前提是对 IOPS/延迟极度敏感，且已用应用层多副本兜底。 21 场景清单揭示一个反直觉事实：重启是唯一安全操作，而风险主体不是人的误操作，而是系统自动化——Auto Recovery 默认开启、ASG 缩容、Karpenter 节点整合、Spot 两分钟回收、计划维护事件；很多团队只防"人为误操作"，漏掉这些无确认弹窗、难以追责的自动触发。

### 二、纵深防御四层：各自能挡住什么、挡不住什么

实例级（DisableApiStop/DisableApiTermination + StopForbidden 标签）只拦截控制面请求，挡不住 OS 内 shutdown、计划维护、ASG 缩容；跨 AZ 批量终止时同请求中未保护实例照删，需按可用区分批。 组织级 SCP 按 StopForbidden 标签条件 Deny，对成员账户所有 IAM 主体（含 Admin）生效，紧急角色可豁免。 平台层关闭 Auto Recovery 是 durability 与 availability 的显式对赌：纯 Instance Store 实例本就不支持简化自动恢复，混合实例（c5d/m5d/r5d/g4dn）被自动迁移即丢数据；关闭后硬件故障要靠 StatusCheckFailed_System 告警加人工 stop/start。 集群层：ASG 固定 Min=Max=Desired，Karpenter 用 do-not-disrupt 与 WhenEmpty。 Launch Template 把双保护、AutoRecovery=Disabled、关闭 Hibernation 固化为新建默认值——Hibernate 创建后不可改，只能创建时定死。

### 三、自动化巡检：给防护机制本身再套一层防护

手动配置在数十到数百台规模下必然遗漏与漂移，方案 C 解决的是元问题——保护配置自身会漂移、被遗忘、被新建实例绕过。 实现是双触发 Lambda：EventBridge 监听 running 状态事件实时保护新实例，cron(0 2 * * ? *) 每日定时巡检；判断是否带本地盘不硬编码族列表，而是调 describe_instance_types 查 InstanceStorageSupported 并缓存，新类型自动适配；audit_all_instances 逐项核对 disableApiStop/disableApiTermination，发现漂移即修复，异常经 SNS 推送。 整套 IaC 开源一键部署；巡检清单把人工检查压缩到每周 SCP 完整性、每月多副本一致性。

### 四、适用边界：这是"降低概率"，不是"消除风险"

控制面手段只降低生命周期被意外触发的概率；硬件故障、维护事件、Spot 回收无法被保护 API 阻止，唯一兜底是多副本加多 AZ。 核心原则因此是一个决策序：先质问是否真需要本地盘（io2 Block Express 等持久化存储可能已够用）；必须用时多副本多 AZ 是前提；之后才轮到纵深防御。 这套"防误操作 → 防自动触发 → 防配置漂移 → 兜底灾备"链路是 ephemeral storage 工程的通用范式：本地 SSD、tmpfs、K8s emptyDir/hostPath、Spark shuffle 目录都遵循"用持久性换性能、把可靠性上移到应用层"的同一对价。

## 实践启示

1. 用 `describe_instance_types` 的 `InstanceStorageSupported` 字段动态判断实例是否带本地盘，不要硬编码实例族列表——新类型一发布，硬编码就会漏防护。
2. 在 Launch Template 里固化 DisableApiStop、DisableApiTermination、AutoRecovery=Disabled、关闭 Hibernation，让新实例“创建即受保护”；再配 SCP 按 `StopForbidden` 标签做组织级兜底（对所有 IAM 主体生效，跨 AZ 批量操作需分批）。
3. 混合实例必须显式关闭 Auto Recovery，并接受“硬件故障需人工介入”的代价；同时保留 `StatusCheckFailed_System` 告警作为人工恢复的触发器。
4. 集群场景把管控上移一层：ASG 固定 Min=Max=Desired 或禁用缩容策略，EKS 用 Karpenter `do-not-disrupt` annotation 与 WhenEmpty 合并策略，防止调度器缩容删数据。
5. 手动配置必然漂移：EventBridge 监听 `running` 状态事件做实时保护，定时 cron 巡检检测并自动修复漂移，SNS 推送结果，让防护本身成为有人看护的闭环而非一次性配置。
6. 防护只降概率、不消除风险：先质问是否真需要本地盘（io2 Block Express 等持久化存储可能已够用）；必须用时，多副本 + 多 AZ 是一切控制面措施的前提兜底。
---
## 关联
- 相关概念: [Harness Engineering](https://github.com/QianJinGuo/wiki-public/blob/main/concepts/harness-engineering-framework.md)

---
