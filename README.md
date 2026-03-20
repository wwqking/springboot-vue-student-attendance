# 🔥 基于Springboot+Vue的学生考勤管理系统

🔥 基于Springboot+Vue的学生考勤管理系统，毕设/课设/学习必备项目，基于Spring Boot + Vue前后端分离，Star收藏不迷路！

本项目是一套完整的基于Springboot+Vue的学生考勤管理系统，采用前后端分离架构，基于 Spring Boot + Vue 开发，涵盖了核心业务功能模块。代码结构清晰，注释完善，非常适合作为毕业设计、课程设计、学习参考使用。

## 🎯 项目介绍

基于Springboot+Vue的学生考勤管理系统，系统采用前后端分离架构，支持多角色访问权限控制，功能完整，开箱即用。

## ✨ 功能特性

### 👨‍💼 管理员功能
- ✅ 用户管理：用户信息管理、权限分配
- ✅ 角色管理：角色信息维护、权限分配
- ✅ 系统设置：基础参数设置、菜单管理
- ✅ 数据统计：各类数据统计分析展示
- ✅ 日志管理：操作日志、登录日志记录

### 👤 普通用户功能
- ✅ 个人中心：个人信息管理、密码修改
- ✅ 业务操作：核心业务功能操作
- ✅ 信息查询：各类信息查询展示
- ✅ 数据导出：支持数据导出Excel

## 🛠️ 技术选型

| 技术 | 版本 | 说明 |
|------|------|------|
| Spring Boot | 2.7.x | 后端框架 |
| Spring Security | 5.7.x | 安全框架 |
| JWT | 0.11.x | 身份认证 |
| MyBatis Plus | 3.5.x | ORM框架 |
| MySQL | 8.0.x | 数据库 |
| Redis | 6.x | 缓存 |
| Swagger 3 | 3.0.x | API文档 |

### 前端技术

| 技术 | 版本 | 说明 |
|------|------|------|
| Vue | 3.x | 前端框架 |
| TypeScript | 4.x | 类型系统 |
| Element Plus | 2.x | UI组件库 |
| Pinia | 2.x | 状态管理 |
| Vue Router | 4.x | 路由管理 |
| Vite | 4.x | 构建工具 |
| ECharts | 5.x | 图表库 |
| Axios | 1.x | HTTP客户端 |

## 🏗️ 系统架构

```
 ┌─────────────────────────────────────────────────────────┐
 │                   前端层 (Vue 3)                         │
 └─────────────────────────────────────────────────────────┘
                     ↓
 ┌─────────────────────────────────────────────────────────┐
 │                   网关层 (Nginx)                         │
 └─────────────────────────────────────────────────────────┘
                     ↓
 ┌─────────────────────────────────────────────────────────┐
 │                  后端层 (Spring Boot)                    │
 ├─────────────────┬─────────────────┬─────────────────────┤
 │   认证授权模块   │   业务功能模块   │    系统管理模块      │
 └─────────────────┴─────────────────┴─────────────────────┘
                     ↓
 ┌─────────────────┬─────────────────┬─────────────────────┐
 │   MySQL数据库   │   Redis缓存    │                     │
 └─────────────────┴─────────────────┴─────────────────────┘
```

## 📋 环境要求

- JDK 1.8+
- Node.js 16+
- MySQL 8.0+
- Redis 6.0+

## 🚀 本地运行

### 1. 克隆项目

```bash
git clone https://github.com/wwqking/springboot-vue-student-attendance.git
cd springboot-vue-student-attendance
```

### 2. 导入数据库

```bash
cd springboot-vue-student-attendance/sql
mysql -u root -p < database.sql
```

### 3. 修改配置文件

```bash
cd ../backend/src/main/resources
# 复制 application-dev.yml.example 为 application-dev.yml
# 配置数据库、Redis等信息
```

### 4. 启动后端

```bash
cd ../..
mvn spring-boot:run
```

### 5. 启动前端

```bash
cd frontend
# 安装依赖
npm install
# 启动开发服务器
npm run dev
# 生产环境构建
npm run build
```

## 🔑 测试账号

| 角色 | 账号 | 密码 | 权限说明 |
|------|------|------|----------|
| 超级管理员 | admin | 123456 | 系统最高权限 |
| 普通用户 | user | 123456 | 访问普通功能 |

## 📁 项目结构

```
springboot-vue-student-attendance/
├── backend/                 # 后端代码
│   ├── src/main/java/com/project/
│   │   ├── common/         # 公共模块（工具类、异常处理、常量）
│   │   ├── framework/      # 框架核心（安全、认证、数据源）
│   │   ├── modules/       # 业务模块
│   │   │   ├── system/     # 系统管理模块
│   │   │   └── business/   # 业务功能模块
│   │   └── Application.java  # 启动类
│   └── src/main/resources/
│       ├── mapper/         # MyBatis XML文件
│       ├── application.yml # 主配置文件
│       └── application-dev.yml # 开发环境配置
├── frontend/               # 前端代码
│   ├── src/
│   │   ├── api/            # API接口定义
│   │   ├── assets/         # 静态资源
│   │   ├── components/     # 公共组件
│   │   ├── views/          # 页面视图
│   │   ├── router/         # 路由配置
│   │   ├── store/          # 状态管理
│   │   └── utils/          # 工具函数
│   └── package.json
├── sql/                    # 数据库脚本
│   └── database.sql        # 完整数据库脚本
└── docs/                   # 文档和截图
    └── images/             # 系统截图
```

## 🎯 项目特点

- 🎯 模块齐全：覆盖所有核心业务场景，功能完整
- 🔒 安全可靠：基于Spring Security + JWT的身份认证和权限控制
- 📊 数据可视化：丰富的统计图表展示
- 📝 文档完善：详细的注释和运行说明
- 🎨 界面美观：基于Element Plus的现代化UI设计
- 🔧 易于扩展：模块化设计，便于二次开发和功能扩展

## 🎓 适用场景

- 毕业设计/课程设计：完整的全栈项目架构，轻松应对毕设答辩
- 学习参考：学习Spring Boot + Vue全栈开发的优秀案例
- 实际项目：可直接部署使用，快速上线
- 二次开发：可在此基础上定制开发功能，满足个性化需求

## 📄 许可证

本项目采用 MIT 许可证，可自由使用和修改，请保留作者信息。

## ⭐ 支持一下

如果这个项目对您有帮助，请点个 Star ⭐ 支持一下！

您的支持是我们持续更新的最大动力！

## 📞 联系方式

- GitHub：[https://github.com/wwqking/springboot-vue-student-attendance](https://github.com/wwqking/springboot-vue-student-attendance)
- QQ：2223505639
- 微信：xunmaw001
- 邮箱：your_email@example.com
