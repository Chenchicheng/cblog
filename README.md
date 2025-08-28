# CBlog - 个人博客系统

## 项目简介

CBlog 是一个基于 Java Web 技术栈开发的个人博客系统，采用经典的 Spring + Spring MVC + Hibernate 架构，提供完整的博客管理功能。该项目是一个多模块的 Maven 项目，结构清晰，便于学习和扩展。

## 技术栈

### 后端技术
- **Spring Framework 4.1.7** - IOC容器和依赖注入
- **Spring MVC** - Web层框架，处理HTTP请求
- **Hibernate** - ORM框架，数据持久化
- **Apache Shiro** - 安全框架，用户认证和授权
- **Maven** - 项目构建和依赖管理

### 数据库
- **MySQL** - 主数据库

### 前端技术  
- **JSP** - 视图层技术
- **jQuery** - JavaScript库
- **Bootstrap** - CSS框架
- **JSTL** - JSP标准标签库

### 其他组件
- **Jackson** - JSON处理
- **Log4j** - 日志框架
- **JUnit** - 单元测试
- **Commons Lang3** - 工具类库
- **Gson** - Google的JSON库

## 项目结构

```
cblog/
├── cblog-base/          # 基础模块，公共工具类和配置
├── cblog-core/          # 核心模块，包含数据模型、DAO和Service
├── cblog-plugin/        # 插件模块，扩展功能
├── cblog-web/           # Web模块，Controller和视图
└── pom.xml             # 父级POM配置
```

### 模块详细说明

#### cblog-core 核心模块
- **data/**: 数据模型类（User, Group, Menu等）
- **persist/**: 数据持久化层
  - **dao/**: 数据访问对象接口和实现
  - **entity/**: 数据库实体类
  - **service/**: 业务服务层
- **hook/**: 钩子和拦截器

#### cblog-web Web模块
- **controller/**: 控制器层
  - **admin/**: 管理员控制器
  - **desk/**: 前台控制器
- **shrio/**: Shiro安全相关配置
  - **authc/**: 认证相关
  - **filter/**: 过滤器
  - **realm/**: 安全域
- **webapp/**: Web资源
  - **assets/**: 静态资源（CSS、JS、图片）
  - **themes/**: 主题模板
  - **WEB-INF/**: Web配置文件

## 主要功能

### 用户功能
- 用户注册和登录
- 个人资料管理
- 文章发布和编辑
- 评论互动

### 管理功能
- 用户管理
- 文章管理
- 分类管理
- 系统设置

### 安全特性
- 基于Shiro的权限控制
- 用户角色管理
- 安全的登录认证

## 快速开始

### 环境要求
- JDK 1.7+
- Maven 3.0+
- MySQL 5.5+
- Tomcat 7.0+

### 构建步骤

1. 克隆项目
```bash
git clone https://github.com/Chenchicheng/cblog.git
cd cblog
```

2. 配置数据库
- 创建MySQL数据库
- 修改数据库连接配置（位置：各模块的配置文件中）

3. 编译项目
```bash
mvn clean compile
```

4. 打包项目
```bash
mvn package
```

5. 部署到Tomcat
- 将生成的war包部署到Tomcat webapps目录
- 启动Tomcat服务器

## 项目特色

1. **模块化设计**: 采用Maven多模块架构，职责分离清晰
2. **经典SSM架构**: 使用Spring + Spring MVC + Hibernate的经典组合
3. **安全可靠**: 集成Apache Shiro安全框架
4. **前后端分离**: 清晰的MVC架构设计
5. **易于扩展**: 良好的代码结构便于功能扩展

## 学习价值

这个项目非常适合Java Web初学者学习：
- 理解Maven多模块项目结构
- 学习Spring框架的IOC和AOP特性
- 掌握Spring MVC的请求处理流程
- 学习Hibernate ORM框架的使用
- 了解Shiro安全框架的应用
- 实践MVC设计模式

## 贡献

欢迎提交Issue和Pull Request来改进项目！

## 许可证

此项目仅供学习和研究使用。
