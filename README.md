# macOS 自动路由修复系统（LaunchDaemon + Script）

## 1. 目的

用于解决 macOS 双网卡环境下：

* 路由被系统重建覆盖
* DHCP / 网络切换导致静态路由丢失
* 特定网段未按预期走指定网关

通过 `launchd + shell script` 自动检测并修复路由。

---

## 2. 配置说明（需要替换）

### 2.1 网关

```
TARGET_GW=<GATEWAY_IP>
```

示例：

```
TARGET_GW=192.168.1.1
```

---

### 2.2 需要强制走该网关的网段

```
NET_1=<SUBNET_1>
NET_2=<SUBNET_2>
```

示例：

```
NET_1=10.0.0.0/16
NET_2=192.168.0.0/24
```

---

### 2.3 探测 IP（用于 route get）

```
TEST_IP_1=<IP_IN_NET_1>
TEST_IP_2=<IP_IN_NET_2>
```

示例：

```
TEST_IP_1=10.0.0.1
TEST_IP_2=192.168.0.1
```

---

## 3. 脚本内容

路径示例：

```
/usr/local/bin/route-custom.sh
```

内容：

```bash
#!/bin/bash

ENABLE=1
[ "$ENABLE" -ne 1 ] && exit 0

TARGET_GW="<GATEWAY_IP>"

check_and_fix() {
    NET=$1
    TEST_IP=$2

    CURRENT_GW=$(/sbin/route -n get "$TEST_IP" 2>/dev/null | awk '/gateway:/ {print $2}')

    if [ "$CURRENT_GW" != "$TARGET_GW" ]; then
        /sbin/route -n add -net "$NET" "$TARGET_GW" 2>/dev/null
    fi
}

check_and_fix "<NET_1>" "<TEST_IP_1>"
check_and_fix "<NET_2>" "<TEST_IP_2>"
```

赋权：

```bash
chmod +x /usr/local/bin/route-custom.sh
```

---

## 4. LaunchDaemon 配置

路径：

```
/Library/LaunchDaemons/com.route.fix.plist
```

内容：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
 "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>

    <key>Label</key>
    <string>com.route.fix</string>

    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/route-custom.sh</string>
    </array>

    <key>RunAtLoad</key>
    <true/>

    <key>StartInterval</key>
    <integer>60</integer>

</dict>
</plist>
```

---

## 5. 安装步骤

### 5.1 设置权限

```bash
sudo chown root:wheel /Library/LaunchDaemons/com.route.fix.plist
sudo chmod 644 /Library/LaunchDaemons/com.route.fix.plist
```

---

### 5.2 加载服务

```bash
sudo launchctl bootstrap system /Library/LaunchDaemons/com.route.fix.plist
```

---

### 5.3 重载服务

```bash
sudo launchctl bootout system /Library/LaunchDaemons/com.route.fix.plist
sudo launchctl bootstrap system /Library/LaunchDaemons/com.route.fix.plist
```

---

## 6. 状态检查

```bash
sudo launchctl print system/com.route.fix
```

---

## 7. 验证路由

```bash
netstat -rn | grep <NET_PREFIX>
route -n get <TEST_IP>
```

---

## 8. 开关控制

在脚本中：

```
ENABLE=1  启用
ENABLE=0  禁用
```

---

## 9. 特点

* 自动修复路由漂移
* 不依赖 networksetup
* 不依赖 pf
* root 级 daemon 运行
* 低资源占用
* 可移植配置
