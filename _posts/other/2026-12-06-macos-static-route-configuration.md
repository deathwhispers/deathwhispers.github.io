---
layout: post
title: macOS 静态路由配置
author: deathwhispers
date: 2026-12-06
slug: macos-static-route-configuration
categories:
- Other
- General
tags:
- Tooling
- Network
type: note
status: published
---

接上内网有线网卡（例如 Type-C 网卡）后，常见的故障有两种：一是外网突然访问不了，二是能访问本机所在网段、却访问不了另一个内网网段。前者是**网络服务顺序**问题，后者是**路由表**问题。

本文记录 macOS 上静态路由的三种配置方式，以及一个配合 Raycast 使用的交互式脚本。

## 一、方案对比

| 方案 | 重启后保留 | 是否绑定网卡 | 适用场景 |
| --- | --- | --- | --- |
| `route` 命令 | 否 | 需手动 `-ifscope` | 临时调试、单次任务 |
| `networksetup -setadditionalroutes` | 是 | 绑定到指定网络服务 | 绝大多数持久化场景（推荐） |
| LaunchDaemon + 脚本 | 是 | 由脚本自行处理 | 需要等待网络就绪等复杂逻辑 |

## 二、临时路由：route 命令

`route` 直接操作内核路由表，重启后失效，适合临时调试。

### 2.1 添加路由

```bash
# 语法：sudo route add -net <目标网段> <网关IP>
sudo route add -net 192.168.2.0/24 192.168.1.1

# 绑定到指定网卡接口，避免多网卡环境下路由挂到错误的接口
sudo route add -net 192.168.2.0/24 192.168.1.1 -ifscope en7
```

网卡名（如 `en7`）可用 `ifconfig -l` 或 `networksetup -listallhardwareports` 查看。

### 2.2 查看路由表

```bash
netstat -rn
```

### 2.3 删除路由

```bash
sudo route delete -net 192.168.2.0/24
```

## 三、永久路由：networksetup（推荐）

直接把路由绑定到具体的网络服务（Wi-Fi、有线网卡等），系统负责处理接口变化，重启后依然生效。

### 3.1 查看网络服务名称

```bash
networksetup -listallnetworkservices
```

输出第一行是提示文案，服务名从第二行开始，名称可能含空格（如 `USB 10/100/1000 LAN`），后续命令里要加引号。

### 3.2 添加永久路由

```bash
# 语法：sudo networksetup -setadditionalroutes <服务名称> <目标网段> <子网掩码> <网关IP>
sudo networksetup -setadditionalroutes "Wi-Fi" 192.168.2.0 255.255.255.0 192.168.1.1
```

> ⚠️ 该命令会**覆盖**该服务原有的全部附加路由。需要配置多条时，必须在同一条命令里写完整：
>
> ```bash
> sudo networksetup -setadditionalroutes "Wi-Fi" \
>   192.168.2.0 255.255.255.0 192.168.1.1 \
>   10.10.0.0 255.255.0.0 192.168.1.1
> ```

### 3.3 查看与清空

```bash
# 查看指定服务的附加路由
networksetup -getadditionalroutes "Wi-Fi"

# 清空指定服务的所有附加路由（不带路由参数即为清空）
sudo networksetup -setadditionalroutes "Wi-Fi"
```

## 四、永久路由：LaunchDaemon

需要更复杂的逻辑时（例如等待网卡获取 IP 地址后再添加路由），可以写脚本并配置开机自启。

### 4.1 编写脚本

创建 `/usr/local/bin/add-static-routes.sh`：

```bash
#!/bin/bash
/sbin/route add -net 192.168.2.0/24 192.168.1.1
```

赋予执行权限：

```bash
chmod +x /usr/local/bin/add-static-routes.sh
```

### 4.2 创建 LaunchDaemon

创建 `/Library/LaunchDaemons/com.local.staticRoutes.plist`：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.local.staticRoutes</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/add-static-routes.sh</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
</dict>
</plist>
```

### 4.3 加载与卸载

```bash
# 加载
sudo launchctl load /Library/LaunchDaemons/com.local.staticRoutes.plist

# 确认已加载
launchctl list | grep staticRoutes

# 卸载
sudo launchctl unload /Library/LaunchDaemons/com.local.staticRoutes.plist
```

## 五、双网卡内外网同时访问

如果是因为接入内网有线网导致外网不通，光配路由还不够，还需要**调整网络服务顺序**，让默认流量走外网网卡：

1. 打开 **系统设置** → **网络**。
2. 点击右下角/右上角的 `...` → **设定服务顺序**。
3. 把连接外网的网卡（如 Wi-Fi）拖到最上方。

配好顺序后，再按上文给内网网卡补充静态路由，即可内外网同时访问。

## 六、验证与排错

| 检查项 | 命令 |
| --- | --- |
| 临时路由是否生效 | `netstat -rn \| grep 192.168.2` |
| 持久化路由是否写入 | `networksetup -getadditionalroutes "Wi-Fi"` |
| LaunchDaemon 是否加载 | `launchctl list \| grep staticRoutes` |
| 外网是否正常 | 检查网络服务顺序（见第五节） |

## 七、Raycast 参数式脚本（推荐）

Raycast 的 Script Commands 以非交互方式运行，输入通过 `@raycast.argumentN` 声明，比在脚本里用 `read` 等输入更稳定。这一版用三个参数框完成全部操作：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| 操作 | 下拉框 | 添加路由 / 查看路由 / 清空路由 |
| 网络服务 | 文本框 | 如 `Wi-Fi`、`USB 10/100/1000 LAN`，可含空格 |
| 路由参数 | 文本框 | `网段 掩码 网关`，空格分隔；可写多组。仅「添加路由」时必填 |

把网段、掩码、网关合并成一个参数，是为了减少参数栏；脚本按空格拆分，组数不是 3 的倍数时会直接报错提示。

**安装步骤**：

1. Raycast 设置 → **Extensions** → **Script Commands**，添加脚本目录（例如 `~/raycast-scripts`）。
2. 创建 `~/raycast-scripts/mac-route.sh`，粘贴下方代码。
3. 赋予执行权限：`chmod +x ~/raycast-scripts/mac-route.sh`。
4. 在 Raycast 中搜索「Mac 静态路由配置」，依次填好三个参数后回车。

> Raycast 脚本没有交互式终端，`sudo` 无法弹出密码输入框，所以脚本用 `osascript ... with administrator privileges` 触发 macOS 的系统授权弹窗：第一次执行会请求一次管理员授权，之后按系统策略决定是否再次询问。

```bash
#!/bin/bash

# @raycast.schemaVersion 1
# @raycast.title Mac 静态路由配置
# @raycast.mode fullOutput
# @raycast.packageName 网络工具
# @raycast.description 为指定网络服务添加、查看或清空永久附加路由
# @raycast.argument1 {"type": "dropdown", "placeholder": "操作", "data": [{"title": "添加路由", "value": "add"}, {"title": "查看路由", "value": "show"}, {"title": "清空路由", "value": "clear"}]}
# @raycast.argument2 {"type": "text", "placeholder": "网络服务名，如 Wi-Fi"}
# @raycast.argument3 {"type": "text", "placeholder": "网段 掩码 网关（仅添加时必填）"}

ACTION="$1"
SERVICE="$2"
ROUTE_SPEC="$3"

NETWORKSETUP="/usr/sbin/networksetup"

# Raycast 脚本没有 TTY，sudo 无法提示密码，
# 这里借 osascript 触发系统授权弹窗；终端里运行同样是弹窗授权。
admin_run() {
    osascript - "$@" <<'APPLESCRIPT'
on run argv
    set cmd to item 1 of argv
    repeat with i from 2 to (count of argv)
        set cmd to cmd & " " & quoted form of (item i of argv)
    end repeat
    do shell script cmd with administrator privileges
end run
APPLESCRIPT
}

if [ -z "$ACTION" ] || [ -z "$SERVICE" ]; then
    echo "缺少参数：请填写「操作」和「网络服务名」"
    exit 1
fi

if ! "$NETWORKSETUP" -listallnetworkservices | tail -n +2 | grep -Fxq "$SERVICE"; then
    echo "未找到网络服务：$SERVICE"
    echo ""
    echo "可用服务："
    "$NETWORKSETUP" -listallnetworkservices | tail -n +2
    exit 1
fi

case "$ACTION" in
    add)
        # 按空格拆分，支持一次写入多组：网段 掩码 网关 [网段 掩码 网关 ...]
        set -- $ROUTE_SPEC
        TOTAL=$#
        if [ "$TOTAL" -lt 3 ] || [ $((TOTAL % 3)) -ne 0 ]; then
            echo "路由参数格式不正确，应为 3 的倍数：<网段> <掩码> <网关> [<网段> <掩码> <网关> ...]"
            echo "示例：192.168.2.0 255.255.255.0 192.168.1.1"
            exit 1
        fi
        ROUTE_ARGS=("$@")

        EXISTING=$("$NETWORKSETUP" -getadditionalroutes "$SERVICE")
        if [ -n "$EXISTING" ]; then
            echo "⚠️ 该服务已有附加路由，本次操作会覆盖："
            echo "$EXISTING"
            echo "如需保留，请把这些路由也按同样格式一并填入「路由参数」。"
        fi

        if ! admin_run "$NETWORKSETUP" -setadditionalroutes "$SERVICE" "${ROUTE_ARGS[@]}"; then
            echo "添加失败（可能取消了系统授权）"
            exit 1
        fi

        echo ""
        echo "当前 $SERVICE 的附加路由："
        "$NETWORKSETUP" -getadditionalroutes "$SERVICE"
        ;;
    show)
        echo "当前 $SERVICE 的附加路由："
        "$NETWORKSETUP" -getadditionalroutes "$SERVICE"
        ;;
    clear)
        if ! admin_run "$NETWORKSETUP" -setadditionalroutes "$SERVICE"; then
            echo "清空失败（可能取消了系统授权）"
            exit 1
        fi
        echo "已清空 $SERVICE 的附加路由。"
        ;;
    *)
        echo "未知操作：$ACTION"
        exit 1
        ;;
esac
```

## 八、终端交互式脚本

不想装 Raycast，或者更习惯在终端里逐步选择，用下面这一版：`select` 列出网络服务、`read` 读入参数，提权直接用 `sudo`。

**使用方法**：

1. 保存为 `~/bin/mac-route-interactive.sh`（路径随意）。
2. 赋予执行权限：`chmod +x ~/bin/mac-route-interactive.sh`。
3. 运行：`bash ~/bin/mac-route-interactive.sh`。

**两个版本的差异与互改方式**：

| 项目 | 参数式（Raycast） | 交互式（终端） |
| --- | --- | --- |
| 取参方式 | `$1` `$2` `$3`（Raycast 输入框） | `select` + `read -p` |
| 提权方式 | `osascript ... with administrator privileges` | `sudo` |
| 是否需要 TTY | 不需要 | 需要 |

- 参数式 → 终端版：把 `ACTION="$1"`、`SERVICE="$2"`、`ROUTE_SPEC="$3"` 三行换成对应的 `read -r -p`；再确认后续逻辑只用到这三个变量，其余不用改。
- 交互式 → 参数式：删掉 `select` 选择服务那段，改为 `SERVICE="$2"`；原「操作菜单 + read」改为 `ACTION="$1"`；把所有 `sudo networksetup ...` 换成 `admin_run networksetup ...`（`admin_run` 函数照抄参数式脚本里的定义），否则 Raycast 里会因为无法输入密码而失败。

```bash
#!/bin/bash

# 终端版：不依赖 Raycast，直接执行，例如 bash ~/bin/mac-route-interactive.sh

# 获取网络服务列表（首行是提示文案，需要跳过）
SERVICES=()
while IFS= read -r line; do
    [ -n "$line" ] && SERVICES+=("$line")
done < <(networksetup -listallnetworkservices | tail -n +2)

if [ ${#SERVICES[@]} -eq 0 ]; then
    echo "未获取到网络服务列表"
    exit 1
fi

echo "请选择要配置的网络服务："
PS3="请输入序号: "
select SERVICE in "${SERVICES[@]}"; do
    if [ -n "$SERVICE" ]; then
        break
    fi
done

echo -e "\n已选择服务: \033[1;32m$SERVICE\033[0m"
echo "请选择操作："
echo "1) 添加永久路由"
echo "2) 查看当前路由"
echo "3) 清空该服务的所有附加路由"
read -r -p "请输入选项 (1/2/3): " ACTION

case "$ACTION" in
    1)
        read -r -p "请输入目标网段 (如 192.168.2.0): " DEST
        read -r -p "请输入子网掩码 (如 255.255.255.0): " MASK
        read -r -p "请输入网关IP (如 192.168.1.1): " GATEWAY

        EXISTING=$(networksetup -getadditionalroutes "$SERVICE")
        if [ -n "$EXISTING" ]; then
            echo -e "\n\033[1;33m该服务已有附加路由，执行后会被覆盖：\033[0m"
            echo "$EXISTING"
            echo "如需保留，请改用命令行一次性写全所有路由。"
        fi

        echo "正在执行: sudo networksetup -setadditionalroutes \"$SERVICE\" $DEST $MASK $GATEWAY"
        sudo networksetup -setadditionalroutes "$SERVICE" "$DEST" "$MASK" "$GATEWAY"

        echo -e "\n当前 $SERVICE 的附加路由："
        networksetup -getadditionalroutes "$SERVICE"
        ;;
    2)
        echo -e "\n当前 $SERVICE 的附加路由："
        networksetup -getadditionalroutes "$SERVICE"
        ;;
    3)
        echo "正在清空 $SERVICE 的附加路由..."
        sudo networksetup -setadditionalroutes "$SERVICE"
        echo "已清空。"
        ;;
    *)
        echo "无效选项"
        exit 1
        ;;
esac
```
