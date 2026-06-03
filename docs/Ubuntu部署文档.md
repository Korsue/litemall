# Litemall 项目部署文档（Ubuntu 22.04）

> **部署人**：[鲁尔浩]
> **部署日期**：2026-05-03
> **项目地址**：https://github.com/linlinjava/litemall

---

## 一、环境信息

| 项目 | 版本/说明 |
|------|-----------|
| 操作系统 | Ubuntu 22.04（VMware 虚拟机） |
| CPU / 内存 | 2 核 / 4 GB（VM 配置） |
| 网络 | NAT 模式，IP 192.168.50.128 |
| Java | OpenJDK 1.8.0_492 |
| Maven | Apache Maven 3.6.3 |
| MySQL | MySQL Community Server 8.0.46 |
| Node.js | v12.22.12（通过 nvm 管理） |
| npm | 6.14.16 |

---

## 二、项目架构概览

```
litemall（Maven 多模块项目）
├── litemall-db          — 数据访问层（MyBatis + 26 张表）
├── litemall-core        — 基础设施（存储、短信、物流、通知）
├── litemall-wx-api      — 用户端 REST API（/wx/*，JWT 鉴权）
├── litemall-admin-api   — 管理后台 REST API（/admin/*，Shiro 鉴权）
├── litemall-all         — 聚合打包（含管理后台 + H5 前端）
├── litemall-all-war     — WAR 部署版本
├── litemall-admin       — 管理后台前端（Vue + Element UI）
├── litemall-vue         — 移动端 H5 商城（Vue + Vant）
├── litemall-wx          — 微信小程序
└── renard-wx            — 备用微信小程序
```

---

## 三、部署步骤

### 3.1 安装 Java 8 JDK

```bash
sudo apt update
sudo apt install openjdk-8-jdk -y
```

验证：
```bash
java -version   # openjdk version "1.8.0_492"
javac -version  # javac 1.8.0_492
```

> **说明**：litemall 根 pom.xml 中 `<java.version>` 指定为 1.8，使用更高版本 JDK 将导致编译失败。

### 3.2 安装 Maven

```bash
sudo apt install maven -y
mvn -version    # Apache Maven 3.6.3
```

### 3.3 安装 MySQL

```bash
sudo apt install mysql-server -y
sudo systemctl start mysql
sudo systemctl enable mysql
sudo systemctl status mysql   # 确认 active (running)
```

### 3.4 安装 Node.js（通过 nvm）

```bash
# 安装 curl（Ubuntu 最小化安装默认不带）
sudo apt install curl -y

# 安装 nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash

# 加载 nvm（或重新打开终端）
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"

# 安装 Node 12
nvm install 12
node -v   # v12.22.12
npm -v    # 6.14.16
```

> **说明**：选择 Node 12 是因为 litemall 前端基于 Vue CLI 4.x，高版本 Node（≥14）可能导致依赖安装失败。

### 3.5 安装 Git + 克隆项目

```bash
sudo apt install git -y
git --version    # git version 2.34.1

cd ~
git clone https://github.com/linlinjava/litemall.git
```

### 3.6 初始化数据库

查看建库脚本中的用户密码：
```bash
cat ~/litemall/litemall-db/sql/litemall_schema.sql
```

按顺序执行 SQL：
```bash
# 创建数据库和用户
sudo mysql < ~/litemall/litemall-db/sql/litemall_schema.sql

# 创建表结构（34 张表）
sudo mysql litemall < ~/litemall/litemall-db/sql/litemall_table.sql

# 导入初始数据（分类、品牌、商品、管理员等）
sudo mysql litemall < ~/litemall/litemall-db/sql/litemall_data.sql
```

验证：
```bash
sudo mysql -e "USE litemall; SHOW TABLES;"
```

> **配置信息**：数据库名 `litemall`，用户 `litemall`，密码 `litemall123456`

### 3.7 编译项目

```bash
cd ~/litemall
mvn clean package -DskipTests
```

编译时间约 5-7 分钟（首次需下载 Maven 依赖），输出 `BUILD SUCCESS` 即可。

模块编译顺序：`db → core → wx-api → admin-api → all → all-war`

### 3.8 启动后端服务

```bash
java -Dfile.encoding=UTF-8 -jar \
  ~/litemall/litemall-all/target/litemall-all-0.1.0-exec.jar
```

看到 `Started Application in XX seconds` 表示启动成功。

### 3.9 启动管理后台前端

```bash
cd ~/litemall/litemall-admin
npm install
npm run dev -- --host 0.0.0.0
```

启动后访问（Windows 宿主机浏览器）：`http://<虚拟机IP>:9527`

默认账号：`admin` / `admin123`

### 3.10 启动移动端 H5 商城（可选）

```bash
cd ~/litemall/litemall-vue
npm install
npm run serve
```

---

## 四、遇到的问题与解决方案

### 问题 1：`curl: command not found`

**现象**：
```
找不到命令 "curl"
```

**原因**：Ubuntu 22.04 最小化安装不包含 curl 工具。

**解决**：
```bash
sudo apt install curl -y
```

**排查思路**：遇到 `command not found` 时，先用 `apt search <命令名>` 查找所属包，再安装。

---

### 问题 2：`npm run dev` 默认仅监听 localhost，宿主机无法访问

**现象**：VM 内 `curl localhost:9527` 正常，但 Windows 浏览器访问 `http://192.168.50.128:9527` 显示"拒绝连接"。

**原因**：Vue CLI 开发服务器（webpack-dev-server）默认绑定 `127.0.0.1`（本地回环），不接受外部网络请求。

**解决**：
```bash
npm run dev -- --host 0.0.0.0
```
`0.0.0.0` 表示监听本机所有网络接口，这样 VMware NAT 网络下的宿主机也能访问。

**排查思路**：
1. `ip addr` 确认虚拟机 IP
2. 确认后端 8080 可访问 → 说明网络本身没问题
3. 对比后端和前端启动日志，发现 `Local: http://localhost:9527` 没有 `Network` 行
4. 加 `--host 0.0.0.0` 参数重新启动

---

### 问题 3：MySQL 用户认证报 bash 特殊字符错误

**现象**：
```bash
mysql -u litemall -plitemall123456 -e "SELECT '连接成功!' AS result;"
# bash: !': event not found
```

**原因**：`!'` 被 bash 解释为历史扩展。

**解决**：
```bash
mysql -u litemall -p   # 交互式输入密码
```

---

### 问题 4：后端根路径 `/` 返回 Whitelabel Error Page

**现象**：浏览器访问 `http://192.168.50.128:8080` 显示 404 错误页。

**原因**：这是一个 API 服务，没有配置根路径的欢迎页，属于正常现象。

**验证**：访问 `/wx/home/index` 等具体 API 路径，可正常返回 JSON 数据。

---

## 五、验证清单

| 序号 | 检查项 | 预期结果 | 状态 |
|------|--------|---------|------|
| 1 | MySQL 服务运行 | `systemctl status mysql` 显示 active | ✅ |
| 2 | 数据库表完整 | `SHOW TABLES` 返回 34 张表 | ✅ |
| 3 | 后端编译 | `mvn clean package` 输出 BUILD SUCCESS | ✅ |
| 4 | 后端启动 | 日志显示 `Started Application` | ✅ |
| 5 | 后端 API 可达 | `http://IP:8080/wx/home/index` 返回 JSON | ✅ |
| 6 | 管理后台登录 | `http://IP:9527` 可用 admin/admin123 登录 | ✅ |
| 7 | 管理后台 CRUD | 新建类目成功 | ✅ |
| 8 | H5 商城启动 | 移动端页面可访问 | ⬜ |

---

## 六、常用命令速查

```bash
# MySQL
sudo systemctl start mysql            # 启动 MySQL
sudo systemctl status mysql           # 查看状态
sudo mysql -e "USE litemall; SHOW TABLES;"  # 查看所有表

# 后端
cd ~/litemall
mvn clean package -DskipTests         # 编译（跳过测试）
java -Dfile.encoding=UTF-8 -jar litemall-all/target/litemall-all-0.1.0-exec.jar  # 启动

# 管理后台
cd ~/litemall/litemall-admin
npm install                           # 安装依赖
npm run dev -- --host 0.0.0.0         # 启动（开放外网访问）

# 移动端 H5
cd ~/litemall/litemall-vue
npm install
npm run serve

# 端口占用排查
lsof -i :8080                         # 查看哪个进程用了 8080
kill -9 <PID>                         # 杀掉进程
```

---

## 七、部署架构图

```
┌──────────────────────────────────────────┐
│              Windows 宿主机                │
│  ┌────────────────────────────────────┐  │
│  │  浏览器 (Chrome)                    │  │
│  │  ┌──────────────────────────────┐  │  │
│  │  │ 管理后台: http://IP:9527     │  │  │
│  │  │ H5 商城: http://IP:端口       │  │  │
│  │  └──────────────────────────────┘  │  │
│  └──────────────┬─────────────────────┘  │
│                 │ HTTP 请求               │
└─────────────────┼────────────────────────┘
                  │
     VMware NAT 网络 (192.168.50.x)
                  │
┌─────────────────┼────────────────────────┐
│         Ubuntu 22.04 虚拟机               │
│                 │                         │
│  ┌──────────────▼──────────────────────┐ │
│  │  java -jar litemall-all (8080)      │ │
│  │  ├── /admin/* → 管理后台 API        │ │
│  │  └── /wx/*    → 用户端 API          │ │
│  └─────────────────────────────────────┘ │
│                     │                     │
│  ┌──────────────────▼─────────────────┐  │
│  │  MySQL 8.0 (3306)                  │  │
│  │  └── litemall 数据库 (34 张表)     │  │
│  └────────────────────────────────────┘  │
│                                          │
│  ┌─────────────────────────────────────┐ │
│  │  Vue CLI Dev Server (9527)          │ │
│  │  └── 管理后台前端页面               │ │
│  └─────────────────────────────────────┘ │
└──────────────────────────────────────────┘
```
