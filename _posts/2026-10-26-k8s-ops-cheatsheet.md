---
layout: post
title: 常用的 kubectl 排障命令
slug: k8s-ops-cheatsheet
categories: [运维与工具]
description: 按排障顺序整理的 kubectl 命令
keywords: Kubernetes, kubectl, Pod, 日志
---

尖括号换成真实名字，括号不保留。例如 `-n <ns>` 写成 `-n demo`。

# 一、找资源

看 Pod 状态和就绪数：

```bash
kubectl -n <ns> get pods
```

看有哪些 Deployment 和 StatefulSet：

```bash
kubectl -n <ns> get deploy,sts
```

不知道在哪个命名空间：

```bash
kubectl get pods -A | grep <keyword>
```

# 二、看原因

拉镜像、调度、探活失败，看末尾的 `Events`：

```bash
kubectl -n <ns> describe pod <pod>
```

看最后 200 行日志：

```bash
kubectl -n <ns> logs --tail=200 <pod>
```

容器重启过（如 `CrashLoopBackOff`），看上一次的日志：

```bash
kubectl -n <ns> logs <pod> --previous
```

持续跟踪，`Ctrl+C` 退出：

```bash
kubectl -n <ns> logs -f <pod>
```

删 Pod 前先把日志存下来，删掉后基本拿不回来：

```bash
kubectl -n <ns> logs <pod> > pod.log
```

# 三、进容器和拷文件

进容器，没有 `bash` 就换成 `sh`：

```bash
kubectl -n <ns> exec -it <pod> -- bash
```

只执行一条命令：

```bash
kubectl -n <ns> exec <pod> -- <cmd>
```

先确认文件大小，再拷到本地（`cp` 要求容器里有 `tar`）：

```bash
kubectl -n <ns> exec <pod> -- ls -lh <remote-path>
kubectl -n <ns> cp <pod>:<remote-path> ./<local-file>
```

# 四、访问不通

看端口和标签选择器：

```bash
kubectl -n <ns> get svc -o wide
```

看 `TargetPort` 和 `Endpoints`，`Endpoints` 为空说明没有可用的后端 Pod：

```bash
kubectl -n <ns> describe svc <svc>
```

# 五、查资源和版本

Pod 一直 `Pending` 提示资源不足时，看节点的 `Allocated resources`：

```bash
kubectl describe node <node>
```

查看完整配置：

```bash
kubectl -n <ns> get deploy <deploy> -o yaml
```

核对实际运行的镜像：

```bash
kubectl -n <ns> get pods -o custom-columns='NAME:.metadata.name,IMAGE:.spec.containers[*].image,IMAGE_ID:.status.containerStatuses[*].imageID'
```

# 六、会改动环境的命令

执行前确认集群和命名空间。

按清单创建或更新：

```bash
kubectl -n <ns> apply -f <yaml>
```

改副本数，`0` 表示全部停掉。改之前记下原来的数量：

```bash
kubectl -n <ns> scale deploy <deploy> --replicas=<n>
```

# 参考资料

- [kubectl 速查](https://kubernetes.io/docs/reference/kubectl/quick-reference/)
- [kubectl logs](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/)