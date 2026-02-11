<div align="center">

# ATRC_Zre

**智能化等保测评与安全检测工具**

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Go Version](https://img.shields.io/badge/Go-1.25-00ADD8?logo=go)](go.mod)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey)]()
[![AI Powered](https://img.shields.io/badge/AI-DeepSeek%20V3-orange)]()

ATRC_Zre专业等保测评工具，集成 DeepSeek AI 智能分析，自动生成专业测评报告。

[核心功能](#-核心功能) • [快速开始](#-快速开始) • [AI 报告](#-ai-智能报告生成) • [使用文档](#-使用文档)

</div>

---

## 📋 目录

- [核心功能](#-核心功能)
- [快速开始](#-快速开始)
- [等保测评](#-等保测评功能)
- [AI 智能报告生成](#-ai-智能报告生成)
- [安全扫描](#-安全扫描功能)
- [使用文档](#-使用文档)
- [编译构建](#-编译构建)
- [常见问题](#-常见问题)
- [免责声明](#-免责声明)

---

## ✨ 核心功能

### 🎯 等保测评（核心功能）

基于 **GB/T 22239-2019** 信息安全技术网络安全等级保护基本要求，提供全面的等保三级测评能力。

#### 支持的测评对象

| 类型 | 系统/服务 | 测评方式 | 检查项 |
|------|----------|---------|--------|
| **操作系统** | CentOS/RHEL | SSH 远程/本地 | 60+ 项 |
| | Windows Server | 本地运行 | 70+ 项 |
| | Ubuntu/Debian | SSH 远程/本地 | 60+ 项 |
| **数据库** | MySQL/MariaDB | 远程/本地 | 50+ 项 |
| | Oracle | 远程/本地 | 55+ 项 |
| | PostgreSQL | 远程/本地 | 45+ 项 |
| | SQL Server | 远程/本地 | 50+ 项 |
| | Redis | 远程/本地 | 30+ 项 |
| **网络设备** | H3C 交换机/路由器 | SSH 远程 | 40+ 项 |
| | 华为交换机/路由器 | SSH 远程 | 40+ 项 |

#### 测评维度

- ✅ **身份鉴别** - 密码策略、账户管理、登录控制
- ✅ **访问控制** - 权限管理、最小权限原则
- ✅ **安全审计** - 日志配置、审计策略
- ✅ **入侵防范** - 防火墙、端口管理、服务加固
- ✅ **恶意代码防范** - 病毒防护、安全更新
- ✅ **数据完整性** - 数据保护、备份策略
- ✅ **数据保密性** - 加密传输、敏感数据保护
- ✅ **数据备份恢复** - 备份配置、恢复能力

### 🤖 AI 智能分析（特色功能）

集成 **DeepSeek-V3/R1** 大模型，提供专业的 AI 驱动报告生成能力。

#### AI 功能特性

- 🎯 **智能分析** - 自动分析安全配置问题，识别风险点
- 📊 **风险评估** - 基于等保标准进行风险等级评定
- 💡 **整改建议** - 生成具体可执行的整改方案
- 📄 **专业报告** - 符合等保测评规范的专业报告
- 📝 **Word 导出** - 一键导出专业排版的 Word 文档
- 🔄 **双报告模式** - AI 分析报告 + 原始检查数据

#### 报告质量

- ✅ 包含执行摘要、详细分析、整改建议
- ✅ 风险等级分类（高危/中危/低危/信息）
- ✅ 提供加固脚本和配置示例
- ✅ 支持自定义报告元数据

---

## 🚀 快速开始

### 安装

#### 下载预编译版本（推荐）

从 [Releases](https://github.com/Zre0x1c/ATRC_Zre/releases) 页面下载对应平台的可执行文件。

```bash
# Linux/macOS
chmod +x ATRC_Zre
./ATRC_Zre -h

# Windows
ATRC_Zre.exe -h
```

#### 从源码编译

```bash
git clone https://github.com/Zre0x1c/ATRC_Zre.git
cd ATRC_Zre
go build -ldflags="-s -w" -o ATRC_Zre main.go
```

### 配置 AI 功能（推荐）

```bash
# 1. 配置 API Key（获取方式见下文）
ATRC_Zre ai-config --key sk-your-api-key-here --enable

# 2. 测试连接
ATRC_Zre ai-config --test

# 3. 查看配置
ATRC_Zre ai-config --show
```

### 快速测评

```bash
# Linux 系统测评（本地）
ATRC_Zre linux

# Linux 系统测评（远程）
ATRC_Zre linux --ssh 192.168.1.100 -u root -p password

# MySQL 数据库测评
ATRC_Zre mysql -h 192.168.1.100 -u root -p password

# Windows 系统测评（本地）
ATRC_Zre windows
```

测评完成后会生成两个报告：
- `linux_report.html` - 原始检查数据
- `linux_report_ai.html` - AI 智能分析报告（需配置 AI）

---

## 🎯 等保测评功能

### Linux 系统测评

```bash
# 本地测评
ATRC_Zre linux

# 远程测评（SSH）
ATRC_Zre linux --ssh 192.168.1.100 -u root -p password
ATRC_Zre linux --ssh 192.168.1.100 -u root -k /path/to/key

# 使用 AI 生成报告
ATRC_Zre linux --ai

# 禁用 AI（仅生成原始报告）
ATRC_Zre linux --no-ai
```

#### 检查项目示例

<details>
<summary>点击查看 Linux 检查项（60+ 项）</summary>

**身份鉴别**
- 密码复杂度策略
- 密码有效期设置
- 密码重复使用限制
- 登录失败锁定策略
- 空密码账户检查
- 默认账户检查

**访问控制**
- sudo 权限配置
- 文件权限检查
- SUID/SGID 文件检查
- 关键文件权限审计

**安全审计**
- 审计日志配置
- 日志远程传输
- 日志保留时间
- 系统日志完整性

**入侵防范**
- 防火墙状态
- 开放端口检查
- 不必要服务检查
- SSH 安全配置

**其他**
- 系统更新状态
- 内核参数安全配置
- 时间同步配置
- 资源限制配置

</details>

### Windows 系统测评

```bash
# 本地测评（需管理员权限）
ATRC_Zre windows

# 使用 AI 生成报告
ATRC_Zre windows --ai
```

#### 检查项目示例

<details>
<summary>点击查看 Windows 检查项（70+ 项）</summary>

**身份鉴别**
- 密码策略配置
- 账户锁定策略
- 密码历史记录
- 管理员账户重命名
- Guest 账户状态

**访问控制**
- 用户权限分配
- 共享文件夹权限
- 注册表权限
- 服务权限配置

**安全审计**
- 审计策略配置
- 事件日志设置
- 日志大小和保留
- 安全日志访问控制

**入侵防范**
- Windows 防火墙状态
- Windows Defender 状态
- 自动更新配置
- 远程桌面安全配置

**其他**
- 系统补丁状态
- 不必要服务检查
- 共享资源检查
- 安全选项配置

</details>

### 数据库测评

#### MySQL/MariaDB

```bash
# 远程测评
ATRC_Zre mysql -h 192.168.1.100 -u root -p password

# 本地测评
ATRC_Zre mysql -h localhost -u root -p password

# 指定端口
ATRC_Zre mysql -h 192.168.1.100 -P 3307 -u root -p password
```

**检查项目**：用户权限、密码策略、日志配置、网络安全、数据加密、备份策略等 50+ 项

#### Oracle

```bash
# 远程测评
ATRC_Zre oracle -h 192.168.1.100 -u system -p password

# 指定 SID
ATRC_Zre oracle -h 192.168.1.100 -u system -p password --sid ORCL
```

**检查项目**：用户管理、权限控制、审计配置、密码策略、网络加密、备份恢复等 55+ 项

#### PostgreSQL

```bash
# 远程测评
ATRC_Zre postgres -h 192.168.1.100 -u postgres -p password

# 指定数据库
ATRC_Zre postgres -h 192.168.1.100 -u postgres -p password -d mydb
```

**检查项目**：角色权限、认证配置、日志审计、连接安全、数据加密等 45+ 项

#### SQL Server

```bash
# 远程测评
ATRC_Zre sqlserver -h 192.168.1.100 -u sa -p password

# Windows 认证
ATRC_Zre sqlserver -h 192.168.1.100 --windows-auth
```

**检查项目**：登录安全、权限管理、审计配置、加密设置、备份策略等 50+ 项

#### Redis

```bash
# 远程测评
ATRC_Zre redis -h 192.168.1.100

# 带密码
ATRC_Zre redis -h 192.168.1.100 -p password

# 指定端口
ATRC_Zre redis -h 192.168.1.100 -P 6380
```

**检查项目**：认证配置、网络绑定、危险命令、持久化配置、日志审计等 30+ 项

### 网络设备测评

#### H3C 设备

```bash
# SSH 远程测评
ATRC_Zre h3c --ssh 192.168.1.1 -u admin -p password
```

#### 华为设备

```bash
# SSH 远程测评
ATRC_Zre huawei --ssh 192.168.1.1 -u admin -p password
```

**检查项目**：账户管理、访问控制、日志审计、SNMP 配置、端口安全、路由安全等 40+ 项

---

## 🤖 AI 智能报告生成

### 获取 API Key

1. 访问 [SiliconFlow 官网](https://cloud.siliconflow.cn/)
2. 注册/登录账号
3. 进入控制台，创建 API Key
4. 复制 API Key（格式：`sk-xxxxxx`）

💰 **费用说明**：
- 新用户通常有免费额度（约 20 元）
- DeepSeek-V3：¥0.42/百万 tokens（输入），¥1.26/百万 tokens（输出）
- 一份完整报告约消耗 2000-5000 tokens，成本约 ¥0.003-0.008

### 配置 AI

#### 方式一：命令行配置（推荐）

```bash
# 交互式配置
ATRC_Zre ai-config

# 直接设置
ATRC_Zre ai-config --key sk-your-api-key-here --enable

# 测试连接
ATRC_Zre ai-config --test

# 查看当前配置
ATRC_Zre ai-config --show
```

#### 方式二：手动编辑配置文件

配置文件位置：
- Windows: `C:\Users\你的用户名\.golin\ai_config.json`
- Linux/Mac: `~/.golin/ai_config.json`

```json
{
  "enabled": true,
  "provider": "siliconflow",
  "api_key": "sk-your-api-key-here",
  "base_url": "https://api.siliconflow.cn",
  "model": "deepseek-ai/DeepSeek-V3",
  "timeout": 120,
  "max_retry": 3
}
```

### 使用 AI 报告

#### 自动模式（推荐）

配置完成后，正常执行测评命令即可自动生成 AI 报告：

```bash
# 会自动生成 AI 报告
ATRC_Zre linux
ATRC_Zre mysql -h 192.168.1.100 -u root -p password
ATRC_Zre windows
```

#### 手动控制

```bash
# 强制启用 AI（覆盖配置文件）
ATRC_Zre linux --ai
ATRC_Zre mysql -h 192.168.1.100 -u root -p password --ai

# 强制禁用 AI（覆盖配置文件）
ATRC_Zre linux --no-ai
ATRC_Zre mysql -h 192.168.1.100 -u root -p password --no-ai
```

**优先级**：命令行参数 > 配置文件 > 默认（禁用）

### AI 报告内容

生成的 AI 报告包含以下部分：

#### 1. 执行摘要
- 整体安全状况评估
- 关键风险点汇总
- 核心整改建议
- 合规性评价

#### 2. 详细分析报告
- **身份鉴别** - 密码策略、账户管理问题分析
- **访问控制** - 权限配置、最小权限原则检查
- **安全审计** - 日志配置、审计策略评估
- **入侵防范** - 防火墙、端口、服务安全分析
- **数据保护** - 加密、备份、完整性检查
- **其他安全** - 补丁管理、配置加固等

每个维度包含：
- 发现的问题
- 风险等级（高危/中危/低危/信息）
- 影响分析
- 整改建议
- 加固示例

#### 3. 整改建议
- 优先级排序
- 具体操作步骤
- 配置示例
- 加固脚本
- 验证方法

#### 4. 原始检查数据
- 完整的检查项列表
- 检查结果详情
- 系统配置信息
- 可切换查看


### 模型选择

#### DeepSeek-V3（推荐）

```bash
ATRC_Zre ai-config --model v3
```

- ✅ 速度快，响应迅速（通常 10-30 秒）
- ✅ 性能强大，准确度高
- ✅ 价格实惠（¥0.42/百万 tokens）
- 📝 适合：日常测评报告生成

#### DeepSeek-R1

```bash
ATRC_Zre ai-config --model r1
```

- ✅ 推理能力更强
- ✅ 分析更深入详细
- ⚠️ 速度稍慢（通常 30-60 秒）
- ⚠️ 价格稍高
- 📝 适合：重要系统的详细分析

### AI 报告示例

查看示例报告：[examples/](examples/) 目录

---

## 🔍 安全扫描功能

除了等保测评，ATRC_Zre 还提供强大的安全扫描能力。

### 资产扫描

```bash
# 自动扫描本地网段
ATRC_Zre scan

# 扫描指定 C 段
ATRC_Zre scan -i 192.168.1.0/24

# 快速扫描特定主机端口
ATRC_Zre scan -i 192.168.1.100:8080

# 扫描网站
ATRC_Zre scan -i http://www.example.com:8080

# FOFA 联动扫描
ATRC_Zre scan --fofa 'app="nps" && port="8080"' --fofasize 200
```

### 扫描参数

```bash
# 基础参数
-i, --ip          目标 IP/域名/CIDR（支持多种格式）
-p, --port        端口范围（如：80,443,8000-9000）
-c, --concurrent  并发数（默认 100）
-t, --timeout     超时时间（默认 5 秒）

# 功能开关
--noping          跳过存活探测
--nocrack         禁用弱口令检测
--nopoc           禁用漏洞扫描
--noimg           禁用网站截图
--random          随机打乱主机顺序

# 高级功能
--web             仅扫描 Web 端口
--dbs             仅扫描数据库端口
--risk            仅扫描高危端口
--fofa            使用 FOFA 数据源
--fofasize        FOFA 结果数量（默认 100）
```

### Web 目录扫描

```bash
# 基础扫描
ATRC_Zre dirsearch -u https://example.com

# 自定义字典
ATRC_Zre dirsearch -u https://example.com -f dict.txt

# 指定状态码
ATRC_Zre dirsearch -u https://example.com --code 200,404

# 设置并发
ATRC_Zre dirsearch -u https://example.com -c 50
```

### 弱口令检测

支持 50+ 种服务的弱口令/未授权访问检测：

SSH、RDP、FTP、MySQL、PostgreSQL、Redis、MSSQL、SMB、Telnet、Tomcat、MongoDB、Elasticsearch、Oracle、ZooKeeper、Dubbo、NPS、Druid、ActiveMQ、CouchDB、Hadoop、Spark、Swagger、Kibana、Kafka、Jenkins、Nacos、Docker Registry、Prometheus、Zabbix、JupyterLab、XXL-JOB、Apache APISIX、Sentinel、DataEase、Solr、EasyCVR、Gerapy、Mongo Express、Rsync、XUI、Flink 等

### 实用工具

```bash
# 键盘记录器（Windows，仅授权测试）
ATRC_Zre keylogger

# 读取 Navicat 连接信息
ATRC_Zre navicat

# 读取 Xshell 连接信息
ATRC_Zre xshell

# 读取 WiFi 密码（Windows）
ATRC_Zre wifi

# 获取用户信息（检测影子账户）
ATRC_Zre users

# 检查更新
ATRC_Zre update
```

---

## 📚 使用文档

### 完整文档

- [AI 报告使用指南](AI_USAGE_CN.md) - AI 功能完整教程
- [AI 命令行参数](AI_CLI_FLAGS.md) - AI 相关参数说明
- [Word 导出指南](WORD_EXPORT_USAGE.md) - Word 文档导出详细说明
- [Word 快速开始](WORD_QUICK_START.md) - Word 导出快速入门
- [编译构建指南](BUILD_GUIDE.md) - 从源码编译的完整流程
- [Linux SSH 指南](LINUX_SSH_GUIDE.md) - Linux 远程测评配置
- [安装指南](AI_INSTALL.md) - 详细的安装说明

### 命令参考

```bash
# 查看帮助
ATRC_Zre -h
ATRC_Zre linux -h
ATRC_Zre mysql -h
ATRC_Zre scan -h

# AI 配置
ATRC_Zre ai-config -h
ATRC_Zre ai export -h

# 查看版本
ATRC_Zre --version
```

---

## 🛠️ 编译构建

### 快速编译

```bash
# Windows
go build -ldflags="-s -w" -o ATRC_Zre.exe main.go

# Linux/macOS
go build -ldflags="-s -w" -o ATRC_Zre main.go
```

### 交叉编译

```bash
# 在 Windows 上编译 Linux 版本
set GOOS=linux
set GOARCH=amd64
go build -ldflags="-s -w" -o ATRC_Zre main.go

# 在 Linux 上编译 Windows 版本
GOOS=windows GOARCH=amd64 go build -ldflags="-s -w" -o ATRC_Zre.exe main.go
```

### 批量编译

```bash
# 使用提供的脚本
chmod +x build_all.sh
./build_all.sh

# 或使用 Makefile
make all
```

详细编译说明请参考 [BUILD_GUIDE.md](BUILD_GUIDE.md)

---

## ❓ 常见问题

### 等保测评相关

<details>
<summary><b>Q: 测评报告是否符合等保标准？</b></summary>

是的。报告基于 GB/T 22239-2019《信息安全技术 网络安全等级保护基本要求》标准编制，涵盖等保三级的主要技术要求。AI 生成的报告会进一步按照等保测评规范进行组织和分析。
</details>

<details>
<summary><b>Q: 可以用于等保正式测评吗？</b></summary>

本工具主要用于：
- 等保测评前的自查自纠
- 日常安全配置检查
- 整改后的验证测试

正式的等保测评需要由具有资质的测评机构进行。本工具可以帮助您提前发现问题，提高正式测评的通过率。
</details>

<details>
<summary><b>Q: 支持等保二级吗？</b></summary>

目前主要基于等保三级标准。等保三级的要求包含了等保二级的要求，因此也适用于等保二级的测评。
</details>

### AI 报告相关

<details>
<summary><b>Q: AI 报告生成失败怎么办？</b></summary>

请检查：
1. API Key 是否正确：`ATRC_Zre ai-config --show`
2. 网络连接是否正常：`ATRC_Zre ai-config --test`
3. API 配额是否充足（登录 SiliconFlow 查看）
4. 尝试增加超时时间（编辑配置文件中的 `timeout` 字段）
</details>

<details>
<summary><b>Q: AI 报告质量如何保证？</b></summary>

- 使用 DeepSeek-V3/R1 先进模型
- 基于等保标准的专业提示词
- 结合原始检查数据进行分析
- 提供双报告模式，可对比查看
- 建议重要系统使用 R1 模型进行深度分析
</details>

<details>
<summary><b>Q: 如何降低 AI 使用成本？</b></summary>

- 使用 DeepSeek-V3 而不是 R1（速度快、价格低）
- 只对重要系统使用 AI 报告
- 合理设置超时和重试次数
- 利用新用户免费额度
</details>

### 使用相关

<details>
<summary><b>Q: 远程测评需要什么权限？</b></summary>

- Linux：需要 root 权限或具有 sudo 权限的账户
- 数据库：需要具有查询系统表权限的账户（如 root、system、sa 等）
- 网络设备：需要管理员权限账户
</details>

<details>
<summary><b>Q: 如何配置 FOFA API？</b></summary>

设置环境变量：
```bash
# Windows
set FOFA_EMAIL=your@email.com
set FOFA_KEY=your_fofa_key

# Linux/macOS
export FOFA_EMAIL=your@email.com
export FOFA_KEY=your_fofa_key
```
</details>

---

## ⚠️ 免责声明

本工具仅面向**合法授权**的企业安全建设和等保测评行为。

### 使用要求

- ✅ 在使用本工具前，请确保已获得目标系统的**书面授权**
- ✅ 请在**合法合规**的前提下使用本工具
- ✅ 建议在**隔离的测试环境**中进行安全测试
- ✅ 用于**等保测评前的自查自纠**
- ✅ 用于**日常安全配置检查**

### 禁止行为

- ❌ 禁止对**未授权目标**进行扫描和测试
- ❌ 禁止将本工具用于**非法用途**
- ❌ 禁止用于**攻击或破坏**系统

### 法律责任

**如您在使用本工具的过程中存在任何非法行为，您需自行承担相应的法律责任。**

本工具作者和贡献者不对因使用本工具而产生的任何直接或间接损失承担责任。

---

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

### 贡献方向

- 增加更多系统/数据库的测评支持
- 优化 AI 提示词，提升报告质量
- 增加更多检查项
- 改进报告格式和样式
- 完善文档和示例

---

## 📊 Star History

[![Star History Chart](https://api.star-history.com/svg?repos=Zre0x1c/ATRC_Zre&type=Date)](https://star-history.com/#Zre0x1c/ATRC_Zre&Date)

---

## 💖 支持项目

如果这个项目对你有帮助，欢迎 Star ⭐ 支持一下！

你也可以请作者喝杯咖啡 ☕

<img src="images/vx.jpg" width="200" alt="微信赞赏码">

---

## 📞 联系方式

- **项目主页**: https://github.com/Zre0x1c/ATRC_Zre
- **问题反馈**: [GitHub Issues](https://github.com/Zre0x1c/ATRC_Zre/issues)
- **作者**: Zre0x1c_Err0r

---

## 📄 许可证

本项目采用 [MIT License](LICENSE) 开源协议。

---

<div align="center">

**Made with ❤️ by Zre0x1c_Err0r**

专注于等保测评 • AI 驱动分析 • 专业报告生成

[⬆ 回到顶部](#atrc_zre)

</div>
