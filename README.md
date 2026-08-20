# 082-Springboot养老院管理系统

## 1. 项目简介

基于 Spring Boot 的养老院信息管理系统，围绕老人档案、入住、宿舍分配、健康档案、用药、护理、膳食、外出、访客、事故和高风险记录实现日常管理。 项目适合作为 Java Web、软件工程或数据库相关课程设计与毕业设计的学习参考。

> 关注微信小程序：南音源码库，获取更多免费源码资源

![南音源码库小程序二维码](./南音源码库小程序二维码.jpg)

运行教程入口见 [需要运行教程请看这里！.txt](./需要运行教程请看这里！.txt)。

### 1.1 主要角色与功能

| 角色 | 主要功能 |
| --- | --- |
| 系统管理员 | 维护管理员、老人和用户档案，管理入住、宿舍、健康、护理、用药、膳食、外出、访客与事故记录 |

### 1.2 技术栈

| 层次 | 技术 |
| --- | --- |
| 后端 | Java、Spring Boot、Spring MVC、MyBatis |
| 页面 | Thymeleaf、Layui |
| 数据库 | MySQL |

### 1.3 项目目录

```text
.
├─ 代码/
│  └─ info-manage-main/        # Spring Boot 后端与页面源码
├─ 数据库/                         # MySQL 初始化脚本
├─ 南音源码库小程序二维码.jpg
└─ 需要运行教程请看这里！.txt
```

## 2. 环境要求

- JDK 8
- Maven
- MySQL

## 3. 本地部署

### 3.1 初始化数据库

数据库脚本包含 `DROP TABLE`，导入时会重建同名表，请勿对已有同名业务库直接执行。

```sql
CREATE DATABASE IF NOT EXISTS `db_yanglaoyuan`
  DEFAULT CHARACTER SET utf8mb4;
```

Linux/macOS 命令行示例：

```bash
mysql -u root -p "db_yanglaoyuan" < "数据库/db_yanglaoyuan.sql"
```

Windows CMD 示例：

```bat
mysql -u root -p "db_yanglaoyuan" < "数据库\db_yanglaoyuan.sql"
```

### 3.2 配置并启动后端

1. 编辑 `代码/info-manage-main/src/main/resources/application-dev.yml`，按本机环境设置数据库连接参数和项目运行配置。
2. 进入后端目录并启动：

```bash
cd "代码/info-manage-main"
mvn spring-boot:run
```

后端启动后访问 `http://localhost:8080`。


## 4. 服务器构建与部署

### 4.1 构建并运行后端

```bash
cd "代码/info-manage-main"
mvn clean package
java -jar target/*.jar
```
