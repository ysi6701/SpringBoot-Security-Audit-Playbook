# 🛡️ Security Audit Report: Library Management System (Java Edition)

这是一份针对开源 Java 图书管理系统的安全审计简报，旨在评估其在教学示例背景下的架构安全性。

---

## 1. 项目概览 (Project Overview)

| 维度 | 内容描述                                                                                                                                   |
| :--- |:---------------------------------------------------------------------------------------------------------------------------------------|
| **项目名称** | Library Management System Project In Java With Source Code                                                                             |
| **审计对象** | [Itsourcecode.com 开源版本](https://itsourcecode.com/free-projects/java-projects/library-management-system-java-project-with-source-code/) |
| **审计时间** | 2026-02-23                                                                                                                             |
| **审计人员** | ysi6701                                                                                                                                |
| **风险评级** | 🔴 **Critical (极高风险)**                                                                                                                 |

### 项目简介
本项目是一个基于 **Java Swing/AWT** 构建的典型桌面图书管理系统。主要功能涵盖图书的增删改查（CRUD）、借阅管理及归还流程。系统采用直接连接本地数据库的方式进行数据持久化，设计初衷侧重于功能展示与教学演示。

---

## 2. 技术栈与架构特征 (Technical Architecture)

该项目在实现层面呈现出明显的“胖客户端”特征：

* **UI 层：** 基于 Java 原生 GUI 库构建的本地桌面应用。
* **数据层：** 采用本地数据库（如 MySQL/Derby）进行数据存储。
* **交互模型：** **典型的两层架构（2-Tier）**。业务逻辑与数据访问层（DAO）高度耦合于客户端。
* **安全边界：** **边界下沉至客户端**。系统缺乏独立的服务端逻辑校验，默认运行环境为完全可信状态。

---

## 3. 审计目标与范围 (Audit Scope)

本次审计重点评估“功能驱动开发”模式下被忽视的安全维度：

1.  **输入验证：** 数据库交互过程中的 SQL 注入防御能力。
2.  **凭据管理：** 身份认证逻辑及敏感信息存储的安全性。
3.  **权限控制：** 角色权限划分及越权操作风险。
4.  **抗攻击性：** 系统在面临非正常输入或逆向分析时的稳健性。

---

## 4. 核心审计发现 (Critical Observations)

审计结果显示，系统存在**系统性安全失效**，核心风险点如下：

### 🚨 深度 SQL 注入风险
系统在数据库交互过程中普遍采用字符串拼接构造 SQL 语句，参数化查询使用不规范，导致用户输入可直接影响查询逻辑。

**风险影响**：
- 可绕过身份验证
- 批量获取敏感数据（脱库）
- 任意篡改数据库内容

### 🔑 脆弱的身份认证体系
系统未建立基本的凭据保护机制，敏感信息在存储与使用过程中均处于暴露状态。
- 密码以明文形式存储，未进行哈希或加盐处理
- 凭据在内存与传输过程中缺乏保护

**风险影响**：
- 数据库泄露即导致所有账户密码直接暴露
- 攻击者可轻易接管用户账户

### 🚫 访问控制模型缺失
系统未实现基于角色的访问控制（RBAC），认证与授权未分离。
- 无角色区分（管理员 / 普通用户）
- 权限控制依赖前端 UI，而非后端强制校验
  
**风险影响**：
- 普通用户可执行管理员操作（垂直越权）
- 可修改或访问其他用户数据（水平越权）

### 🏗️ 架构级信任缺陷
系统采用典型的“客户端直连数据库”模式，将安全边界错误地下沉至客户端。
- 客户端持有数据库连接信息及高权限凭据
- 缺乏独立的服务端进行统一校验与控制

**风险影响**：
- 攻击者可绕过应用程序，直接访问数据库
- 所有应用层防护机制在脱离客户端后完全失效

> **关键判断：**
> 本系统的问题核心在于其“默认客户端可信”的设计前提。这种架构导致所有建立在应用层之上的防护机制在面对具备基础技术能力的攻击者时均宣告失效。

---

## 5. 初步审计结论 (Conclusion)

从现代网络安全标准衡量，本项目**不具备任何生产环境下的防护能力**。

其安全性完全取决于物理隔离。由于攻击成本趋近于零，该系统极易受到数据篡改、脱库及完全破坏。

**结论：本项目仅限于 Java 编程基础教学参考，严禁部署于任何真实业务场景或存储真实用户数据。**

---

## 6. 核心漏洞分析
## 6.1 SQL 注入漏洞 (SQL Injection)
**风险等级**：🔴 **Critical (高危)**

### 漏洞概述

在安全审计过程中，通过自定义 **Semgrep** 静态扫描发现，本项目在数据库交互逻辑中广泛存在 SQL 注入风险。漏洞的核心原因在于：系统直接将用户输入的原始字符串拼接入 SQL 指令，导致攻击者可以恶意篡改数据库查询逻辑。

---

### 典型案例分析：身份验证绕过 (`Forgot.java`)

#### 1. 缺陷代码展示

在 `search()` 方法中，程序获取 UI 文本框内容后直接构造查询语句：

```java

// 源代码截取：Forgot.java

public void search() {

    String a1 = txtuname.getText(); // 获取用户输入

    String sql = "select * from account where username='" + a1 + "'"; // 字符串拼接

    try {

        ps = con.prepareStatement(sql); // 虽使用了 PreparedStatement 接口

        rs = ps.executeQuery();

        // ...

    }

}

```

#### 2. 根本原因剖析 (Root Cause)

该漏洞属于典型的 “伪预编译” 误用：

- 结构化失败：虽然代码中调用了 prepareStatement 接口，但在传入该接口之前，SQL 语句已经通过字符串拼接（Concat）完成。

- 参数绑定缺失：未遵循安全规范使用占位符（?），导致 PreparedStatement 退化为普通的 Statement，失去了防御 SQL 注入的天然屏障。

- 信任边界崩溃：程序默认 txtuname.getText() 获取的内容是可信的，未进行任何转义或过滤。

#### 3. 自动化检测证据

通过 Semgrep 扫描，该代码段同时命中多条高可信度规则，验证了该问题的系统性存在：

- 命中规则：java-sqli-prepared-misuse / java-sqli-inline-concat

- 扫描状态：Blocking (拦截级风险)
![img.png](img.png)
#### 4. 攻击场景模拟

攻击者在用户名输入框中构造如下恶意载荷：`' OR '1'='1`

后端拼接后的实际执行语句：

```sql

SELECT * FROM account WHERE username='' OR '1'='1';

```

潜在影响：

- 身份绕过：由于 1=1 永远成立，查询将直接返回数据库中的第一条用户信息。

- 敏感泄露：攻击者无需知道准确用户名即可非法获取密保问题与账户详情。

### 扩展发现：系统性注入风险

审计显示，上述缺陷并非偶然疏忽，而是项目中普遍存在的开发范式。以下为其他典型的注入点：

| 注入点 ID | 对应文件    | 漏洞方法   | 漏洞逻辑简述 |
|----------|------------|------------|--------------|
| Point 2  | Forgot.java | retrive()  | 在密保答案验证处（answer 字段）采用字符串拼接。 |
| Point 3  | Issue.java  | update()   | 在图书库存更新逻辑中，book_id 直接参与语句拼接。 |
| Point 4  | Return.java | update()   | 归还流程中，通过拼接方式更新 book 表，易被篡改库存数据。 |
#### 代码示例 (Update 逻辑中的注入)

```java

// Point 3 & 4：更新操作中同样存在严重拼接问题

String sql = "update book set book_id='" + val1 + "', stock='" + val2 + "' where book_id='" + val1 + "'";

```

### 安全评估总结

本项目中的 SQL 注入属于架构级安全失效。开发者对 PreparedStatement 的理解不完整，导致安全 API 沦为摆设。在该架构下，攻击者只需具备基础编程知识，即可通过低成本手段实现脱库、篡改数据甚至账户接管。

### 修复建议

✅ 短期修复方案 (参数化查询)

立即重构所有 SQL 执行逻辑，使用标准的占位符与参数绑定：

```java

// 修复示例

String sql = "SELECT * FROM account WHERE username = ?";

ps = con.prepareStatement(sql);

ps.setString(1, a1); // 安全绑定：数据库会将 a1 视为纯文本而非指令

rs = ps.executeQuery();

```

✅ 长期治理方案

- 引入数据持久层框架：建议使用 MyBatis 或 Hibernate 等成熟 ORM 框架，通过配置文件或注解强制实现参数化。

- 全局防御策略：建立 DAO (Data Access Object) 层，禁止在业务逻辑层直接编写 SQL。

- 增加全局输入过滤器，对敏感字符进行基础拦截。

- 对开发团队进行安全编程培训，明确 PreparedStatement 的正确用法。

### 6.2 数据库连接与认证安全 (Database Connectivity & Authentication)

**风险等级**：🔴 **Critical (高危)**

---

#### 1. 缺陷代码分析：数据库连接辅助类 (`DatabaseHelper.java`)

**受影响方法**：`getConnection()`

##### 源代码：
```java
public class DatabaseHelper {
    public static Connection getConnection(){
        try {
            Class.forName("com.mysql.jdbc.Driver");
            // [Vulnerability] 硬编码凭据 + 弱口令配置
            Connection con = DriverManager.getConnection("jdbc:mysql://localhost:3306/library_management","root","");
            return con;
        } catch (Exception e) {
            System.err.println("Connection error");
            return null;
        }
    }
}
```
**风险点剖析**：

- 硬编码凭据 (Hardcoded Credentials)：数据库用户名 (root) 和密码 (空字符串) 直接写入代码。一旦源代码泄露（如提交至公共仓库或被逆向），攻击者可直接获取数据库完全控制权。
- 默认高权限账户：系统使用数据库管理员账户 root 进行连接。根据“最小权限原则”，应用应使用受限账户，仅开放必要的 SELECT/INSERT/UPDATE 权限。
- 缺乏传输加密：连接字符串未指定 SSL/TLS 加密（如 useSSL=true）。在网络环境中，客户端与数据库之间的通信可能被监听，导致数据包被拦截。

#### 2. 缺陷代码分析：认证逻辑与明文传输 (Login.java)
**受影响方法**：`btnloginActionPerformed()`

#### 源代码
```java
private void btnloginActionPerformed(java.awt.event.ActionEvent evt) {
    String sql = "select * from account where username=? and password=?";
    try {
        ps = con.prepareStatement(sql);
        // [Vulnerability] 明文获取与传输
        ps.setString(1, txtuname.getText());
        ps.setString(2, txtpassword.getText()); 
        rs = ps.executeQuery();
        if (rs.next()) {
            // 登录成功逻辑...
        }
    }
}
```
**风险点剖析**：

- 明文密码存储与比对：SQL 逻辑表明数据库表 account 中存储的是 明文密码。这是严重的安全禁忌。一旦数据库泄露，所有用户的密码将直接暴露。
- 敏感信息泄露 (Memory Exposure)：使用 txtpassword.getText() 获取密码会返回一个 String 对象。由于 Java 字符串常量池机制，密码字符串会长时间滞留在内存中，可通过内存镜像攻击获取。
    >注：Swing 官方建议使用 getPassword() 返回 char[]，并在使用后立即清空。
- 缺乏加盐哈希 (No Salting & Hashing)：认证过程仅进行简单的字符串匹配，未采用 BCrypt、SCrypt 或 Argon2 等现代加密哈希算法。

#### 3. 攻击场景模拟
- 数据库拖库泄露：攻击者利用前述 SQL 注入漏洞（见 6.1 节）获取 account 表内容，由于密码以明文存储，攻击者可直接获得系统内所有管理员及读者的账号密码。
- 暴力破解：由于缺乏登录失败次数限制和验证码机制，攻击者可针对硬编码的 root 或默认账户进行低成本的自动化暴力破解。

#### 4.修复建议
**A.数据库连接安全 (Database Connection)**
- 配置文件化：将数据库连接信息移至加密的外部属性文件（如 .properties 或 .yaml）或环境变量中。
- 权限最小化：为图书馆系统创建专用数据库用户，严禁使用 root。

启用传输加密：
```java
String url = "jdbc:mysql://localhost:3306/library_management?useSSL=true&verifyServerCertificate=true";
```
**B. 认证机制重构 (Authentication)**
- 密码哈希化：数据库严禁存储明文密码。注册时应对密码进行 加盐哈希 处理。
- 安全认证流程：
  - 根据 username 查询用户信息（包括哈希后的密码及盐值）。 
  - 在应用层调用加密库（如 BCrypt.checkpw）比对输入值与哈希值。
- 使用安全控件：
```java
// 推荐做法
char[] password = txtpassword.getPassword();
// 使用后手动清空
java.util.Arrays.fill(password, '0');
```
>关键判断：该系统的数据库连接与认证逻辑停留在“功能实现”阶段，完全未考虑数据的机密性 (Confidentiality)。硬编码凭据与明文密码存储的组合，使得该系统在面对内网渗透或数据库泄露风险时几乎没有任何抵抗力。

### 6.3 访问控制模型缺失 (Lack of Access Control)

**风险等级**：🔴 **Critical (高危)**

---

#### 1. 数据库维度分析：扁平化账户结构

通过对 `library_management` 数据库表结构的审计，发现账户设计存在严重的权限划分缺失。

##### `account` 表结构截取：
```sql
CREATE TABLE `account` (
  `username` varchar(15) NOT NULL,
  `name` varchar(25) NOT NULL,
  `password` int(10) UNSIGNED NOT NULL,
  `security_ques` varchar(45) NOT NULL,
  `answer` varchar(25) NOT NULL,
  PRIMARY KEY (`username`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;
```
**缺陷诊断**：
- 缺失角色字段 (Missing Role Field)：表中仅包含基础的认证信息，完全缺失如 role、user_type 或 permissions 等关键字段。
- 权限扁平化：在数据库底层，系统无法区分“图书管理员（Admin）”与“学生（Student）”。这意味着系统无法在数据源头实现基于角色的访问控制（RBAC）。

#### 2. 代码维度分析：单一权限认证逻辑
#### 源代码分析：
```java
private void btnloginActionPerformed(java.awt.event.ActionEvent evt) {
    String sql = "select * from account where username=? and password=?";
    try {
        ps = con.prepareStatement(sql);
        // ... 绑定参数 ...
        rs = ps.executeQuery();
        if (rs.next()) {
            // [Vulnerability] 认证成功后直接跳转至加载页面
            // 未进行任何角色获取或权限检查
            rs.close();
            ps.close();
            Loading lod = new Loading();
            lod.setUploading();
            lod.setVisible(true);
        }
        // ...
    }
}
```
**风险点剖析**：
- 无差别授权 (Indiscriminate Authorization)：登录逻辑仅检查“账户是否存在”，一旦 rs.next() 为真，程序便直接打开主功能界面。
- 越权风险 (Privilege Escalation)：由于缺乏权限校验，任何通过`Signup`界面注册的普通用户，在登录后都会获得与管理员完全一致的操作界面（如删除图书、修改他人借阅记录等）。
- 功能模块暴露：系统并未根据用户身份动态显示或隐藏功能组件，所有敏感操作（CRUD）对所有登录用户均处于“可用”状态。

#### 3. 潜在安全影响
- 垂直越权 (Vertical Privilege Escalation)：普通学生可以通过正常的注册流程获得账号，登录后利用管理员界面执行高权限操作。
- 水平越权 (Horizontal Privilege Escalation)：由于查询语句（如`Return.java`中的更新逻辑）往往仅依赖用户传入的 ID，攻击者可以轻易通过修改 ID 来操作其他用户的借阅数据。
- 数据完整性受损：无限制的访问权限意味着任何用户都可以清空`book`表或篡改`issue`表，导致图书馆业务瘫痪。

#### 4. 修复建议
**A. 引入基于角色的访问控制 (RBAC)**
- 修改数据库：在`account`表中增加`role`字段（例如：`0`代表管理员，`1`代表学生）。
- session管理：在登录成功后，将当前用户的`role`信息存入全局会话（Session）或`User Context`对象中。

**B. UI 动态渲染与校验**
- 前端隔离：在主界面初始化时，根据当前用户的角色动态启用/禁用按钮。
```java
if (currentUser.getRole().equals("STUDENT")) {
    btnDeleteBook.setEnabled(false); // 学生禁用删除功能
}
```
- 后端（DAO层）强制校验：在执行每一个数据库操作前，后端逻辑必须再次检查当前会话中的用户是否有权执行该特定操作。

>关键判断：该系统完全忽略了授权（Authorization）这一安全基石。虽然实现了简单的认证（Authentication），但由于缺乏角色区分和权限隔离，系统对内网恶意用户或违规操作几乎处于全开放状态。这属于典型的“全信任模型”设计错误。

### 6.4 架构级信任缺陷 (Architectural Trust Deficiencies)

**风险等级**：🔴 **Critical (高危)**

---

#### 1. 问题描述：信任边界的错误下沉
在本项目采用的 **两层架构（2-Tier Architecture）** 中，系统安全边界被完全放置在客户端（Java GUI 应用）之上。这种设计模式默认了“客户端是可信的”，但在现代安全模型中，客户端处于攻击者的物理控制之下，属于**不可信环境**。

#### 2. 技术实现评估
通过对 `DatabaseHelper.java` 和业务逻辑类的审计，发现以下致命设计：
* **高权限凭据外泄**：客户端代码直接持有数据库的 URL、用户名（`root`）及密码。
* **直接数据库交互**：客户端应用直接驱动数据库连接，并在本地拼接/执行 SQL 指令。
* **逻辑防护脆弱**：所有的权限校验（如登录、按钮隐藏）仅存在于客户端 UI 层，不具备任何后端强制校验能力。

---

#### 3. 🛡️ 关键判断 (Critical Judgment)

> **该系统的问题不在于“存在漏洞”，而在于“没有边界”。**
>
> 系统的安全性完全依赖于用户会“循规蹈矩”地使用 GUI 界面。由于客户端持有了数据库的“通票”（Root 凭据），这意味着**系统的防御能力仅等同于客户端程序的逆向难度**。一旦攻击者脱离 UI 界面，所有的代码层防护（如 SQL 过滤、权限检查）都将瞬间失效。

---

#### 4. 安全影响：脱离 GUI 的直接攻击
由于架构设计的局限，攻击者无需寻找复杂的代码漏洞，即可实现以下攻击：
1.  **凭据提取**：通过简单的反编译（如使用 `jd-gui` 或 `jadx`），攻击者可以在几秒钟内获取 `DatabaseHelper` 中的数据库账号密码。
2.  **绕过 UI 限制**：攻击者无需运行 `.jar` 程序，只需使用 **Navicat**、**DBeaver** 或 **MySQL 命令行** 直接连接数据库。
3.  **完全接管数据**：利用提取的高权限凭据直接连接后，攻击者可以绕过所有的业务逻辑，对 `account`、`book`、`student` 等表进行任意的删改、导出或破坏。

---

#### 5. 修复建议：架构重构 (3-Tier Architecture)

**彻底解决该风险的唯一方案是进行架构升级：**

* **引入后端 API 层**：在客户端与数据库之间增加一个受控的服务端（如 Spring Boot 或 Servlet）。
* **权限上移**：将数据库连接凭据保留在服务端，客户端仅通过 API（如 RESTful）请求数据。
* **零信任客户端**：服务端对每一个来自客户端的请求进行严格的身份认证和权限校验，不依赖客户端传入的任何权限声明。
* **最小化数据库权限**：服务端连接数据库时，使用仅具备业务所需权限的非 root 账号。

---
## 7. 审计总结与最终结论 (Final Summary & Conclusion)

### 7.1 整体风险评估 (Overall Risk Rating)

**综合风险等级**：🔴 **CRITICAL (极高风险)**

经过对本“Java 图书管理系统”的深度安全审计，结论如下：该系统目前**不具备**在任何开放网络或生产环境中运行的安全性。

---

### 7.2 核心发现回顾 (Key Themes)

本次审计揭示了系统性、架构级的安全失效，主要体现在以下三个维度：

1.  **防御机制失效**：虽然使用了 `PreparedStatement` 等安全接口，但由于“伪预编译”的开发模式，SQL 注入风险贯穿全库，攻击者可轻易实现脱库与账号接管。
2.  **认证与加密缺失**：硬编码的数据库管理员凭据、明文存储与传输的密码，使得系统在物理或内网层面的防护几乎为零。
3.  **架构信任错位**：系统安全逻辑完全依赖于客户端（Client-side Security），缺乏独立、健壮的后端校验逻辑，属于典型的“薄弱环节下沉”。

---

### 7.3 整改优先级建议 (Remediation Priority)

由于漏洞分布广泛，建议按以下优先级进行分阶段重构：

| 优先级 | 动作项 | 预期效果 |
| :--- | :--- | :--- |
| **P0 (紧急)** | 修复所有 SQL 拼接逻辑，改为标准参数化查询。 | 封堵目前最高频、最低成本的攻击入口。 |
| **P0 (紧急)** | 数据库账号去 Root 化，并对存储密码进行哈希加盐。 | 防止数据库一旦泄露后导致全线崩溃（防拖库）。 |
| **P1 (高)** | 在数据库中引入角色字段，并在代码中增加权限校验。 | 解决普通用户越权操作管理员功能的问题。 |
| **P2 (中)** | **[战略级]** 将 2-Tier 架构迁移至 3-Tier（Spring Boot 等）。 | 从根本上解决客户端直连数据库带来的安全隐患。 |

---

### 7.4 审计判断(Final Verdict)

> **最终评估意见**：
> 本系统目前仅可作为 **Java GUI 编程基础** 与 **SQL 注入漏洞演示** 的教学案例使用。
>
> **严禁**将此项目部署于任何涉及真实用户数据、学校教务内网或商业运营的环境中。在未完成 P0 级漏洞整改前，该系统对攻击者而言等同于“透明”。

---

**报告签发人**：ysi6701 
**日期**：2026-02-23