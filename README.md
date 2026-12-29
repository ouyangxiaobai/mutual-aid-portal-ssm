# 爱心互助与物品回收系统 · 门户版

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/51021) · [GitHub](https://github.com/ouyangxiaobai/mutual-aid-portal-ssm) · [Gitee](https://gitee.com/asdfasdasdfe/mutual-aid-portal-ssm)

该版本与 [爱心互助系统](https://github.com/ouyangxiaobai/mutual-aid-recycling) 共享主要后端逻辑，保留这一套独立的前台 HTML 页面和 Vue 管理端。系统围绕求助、援助、物品回收与公告组织内容。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 物品详情与互动

![物品详情与互动](docs/1.png)

### 登录入口

![登录入口](docs/2.png)

### 后台物品列表

![后台物品列表](docs/3.png)

### 后台编辑窗口

![后台编辑窗口](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 19 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE ssmx24z8 CHARACTER SET utf8mb4;
USE ssmx24z8;
SOURCE schema.sql;
~~~

## 部署应用

使用 JDK 8 和 Maven，在 [config.properties](src/main/resources/config.properties) 填写 jdbc_username 与 jdbc_password。运行 `mvn clean package`，将 target/ssmx24z8.war 放入 Tomcat 8.5 的 webapps 目录。

用户端从 [门户首页](src/main/webapp/front/index.html) 进入。核对 front/js/config.js 中的后台链接，部署时保持上下文与管理端接口前缀一致。

### Vue 管理端

进入 [src/main/webapp/admin](src/main/webapp/admin/package.json) 所在目录，检查 src/utils/base.js 和 vue.config.js 的服务地址。建议在隔离的 Node.js 14 开发环境执行以下命令，浏览器打开终端打印的本地地址。

~~~sh
npm install
npm run serve
~~~

管理端发布前可执行 `npm run build`。地图密钥留空，使用地图时需配置自有密钥。公开版已关闭固定口令重置接口，空库需自行配置测试账号和角色。

若 Tomcat 使用 8080 端口，部署上下文设为 `/ssmx24z8`，访问 `http://localhost:8080/ssmx24z8/`。
请勿将本机数据库口令提交到仓库。

## 功能检查

先用虚构账号发布一条求助，再以另一账号登记援助。对照 qiuzhuxinxi、yuanzhu 表查看关联。物品回收可单独检查 wupinhuishou；演示时请勿填写真实捐款或受助信息。

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
