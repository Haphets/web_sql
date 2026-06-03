
## 🔧 webSql 核心介绍

**webSql** 支持动态配置 `多数据源`、`权限控制`、在线 `执行SQL`、跨库 `查询`、数据`开发`、 AI` Text2Sql、常用 `SQL文本实时获取`、`导出、打印` 结果集、可控的 `日志记录`、团队 `数据隔离`、`危险` SQL限制运行、生产环境 `数据` 同步、`OpenAPI`、ETL抽取、元数据查询、SQL生成、定时 `监测数据趋势` 告警功能；众多功能集一身的 `SQL在线执行工具`。

---

## 🗄️ 支持的数据库产品

| 数据库            | 适配度 | 功能描述 |
|:---------------|:-----|:--------|
| MySQL          | ✅ | 支持所有功能 |
| Oracle         | ✅ | 支持所有功能 |

---

## ⚙️ 软件架构

| 技术栈 | 模块 | 描述     |
|:------|:---|:-------|
| Spring Boot | 后端 | 后端框架   |
| JPA | 后端 | 数据层    |
| Druid | 后端 | 连接池    |
| sa-token | 后端 | 权限框架   |
| fastjson | 后端 | JSON工具 |
| easyCaptcha | 后端 | 验证码    |
| langchain4j | 后端 | ai框架   |
| Layui | 前端 | 前端框架   |
| CodeMirror | 前端 | 编辑器    |

---

## 📦 WebSql 功能模块一览

WebSql 主要功能模块：

- **数据源管理** —— 数据源动态配置多种数据库连接进行入池
- **SQL管理** —— SQL窗口执行脚本，功能强大；SQL列表保存常用SQL文本
- **日志管理** —— 执行脚本记录，登录系统会产生详细日志可供查询
- **用户管理** —— 可新增不同用户，赋予不同操作权限登录系统使用
- **团队管理** —— 不同团队之间，数据完全隔离，更细致的权限控制
- **监测管理** —— 不同团队自定义SQL，定时执行数据监测，达到阈值自定义告警通知
- **参数设置** —— 参数设置中可以操作更多细致化控制
- **开箱即用** —— 提供jar、docker镜像，内置H2数据库，一条命令即可启动，真正的开箱即用

---


## 🚀 应用部署

### JAR部署

- **运行环境**：JDK 8
- **数据库**：创建表结构，系统会自动创建
- **默认端口**：38083
- **访问路径**：http://localhost:38083/ftsdata/console
- **指定端口号**：--server.port=38083
- **默认登录账号**：admin/admin

```bash
nohup java -jar ftsdata_console.jar -Duser.timezone=GMT+8 --spring.config.location=/data/ftsdataconsole/config/application.properties ${1}/${2}>/dev/null 2>&1 &
```

### Docker部署

> 运行下面命令,拉取最新镜像并创建容器;参数可自行修改
```bash
docker run -di \
  -name websql \
  -v Your Path:/websql/data \
  -e H2_CONSOLE_ENABLED=true \
  -e DRUID_ENABLED=true \
  -e OPENAI_API_KEY=Your Key\
  -p 80:80 \
  registry.cn-beijing.aliyuncs.com/cgycms/websql:latest
  
  # 查看日志
docker logs websql
```

---
### 忘记管理员密码
> 请求生成重置验证码：http://host/unlockLoginUser?code=
> 查看服务器日志，获取生成的 UUID ,携带 UUID 请求重置：http://host/unlockLoginUser?code=日志中的UUID
> 使用返回的新密码登录，然后修改为复杂密码
> curl --location 'http://127.0.0.1:38083/ftsdata/console/unlockLoginUser?code=5e8d45fa9a824f40b3cbb875d5569976'