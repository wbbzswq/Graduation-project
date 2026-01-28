# 基于语义理解与LBS的校园零工匹配系统

## 项目简介
本项目是一个服务于校园场景的零工任务智能匹配平台，通过语义理解和地理位置服务，实现任务与用户的智能匹配，构建安全、高效的校园零工生态。

## 技术栈

### 后端
- Spring Boot 3.2.0
- Java 17
- MySQL 8.0
- Redis
- Spring Data JPA
- Spring Security
- Stanford CoreNLP（语义分析）
- 高德地图API（LBS服务）

### 前端（微信小程序）
- 微信小程序原生开发
- WXML + WXSS + JavaScript

## 系统架构

### 核心功能模块

1. **用户与认证管理模块**
   - 校园统一身份认证
   - 技能画像管理
   - 信用评分系统

2. **任务全生命周期管理模块**
   - 任务发布与管理
   - 状态流转
   - LBS地理围栏签到验证

3. **智能匹配与推荐引擎模块**
   - 文本向量化
   - 语义相似度计算
   - 多维度综合匹配（语义+距离+信用）

4. **交易与支付结算模块**
   - 担保交易模式
   - 资金托管与结算

5. **交互与风控监管模块**
   - 即时通讯
   - 多层次风控体系
   - 纠纷处理机制

## 项目结构

```
gig-matching-system/
├── backend/                 # 后端Spring Boot项目
│   ├── src/main/java/com/gigmatch/
│   │   ├── entity/          # 实体类
│   │   ├── repository/      # 数据访问层
│   │   ├── service/         # 业务逻辑层
│   │   ├── controller/      # 控制器层
│   │   ├── service/vector/  # 文本向量化服务
│   │   ├── service/matching/# 智能匹配服务
│   │   └── GigMatchingSystemApplication.java  # 主启动类
│   ├── src/main/resources/
│   │   └── application.properties  # 配置文件
│   └── pom.xml              # Maven依赖管理
├── frontend/                # 微信小程序前端
│   ├── pages/               # 页面目录
│   │   ├── index/           # 首页
│   │   ├── task/            # 任务相关页面
│   │   ├── user/            # 用户相关页面
│   │   ├── match/           # 匹配相关页面
│   │   └── pay/             # 支付相关页面
│   ├── app.js               # 小程序入口文件
│   ├── app.json             # 全局配置
│   ├── app.wxss             # 全局样式
│   └── images/              # 图片资源
└── README.md                # 项目说明文档
```

## 快速开始

### 后端运行

1. **配置数据库**
   - 创建MySQL数据库：`gig_match`
   - 修改`application.properties`中的数据库连接信息

2. **配置Redis**
   - 确保Redis服务正在运行
   - 修改`application.properties`中的Redis连接信息

3. **配置高德地图API**
   - 注册高德地图开发者账号，获取API Key
   - 修改`application.properties`中的`amap.key`

4. **运行项目**
   ```bash
   cd backend
   mvn spring-boot:run
   ```

5. **API文档**
   - 访问：`http://localhost:8080/swagger-ui.html`（需添加Swagger依赖）

### 前端运行

1. **配置小程序**
   - 打开微信开发者工具
   - 导入`frontend`目录
   - 配置app.json中的`baseUrl`为后端服务地址

2. **运行小程序**
   - 在微信开发者工具中点击"编译"按钮
   - 使用微信扫码预览

## 核心功能说明

### 1. 用户认证
- 支持校园统一身份认证
- 支持技能标签管理
- 支持项目经历上传

### 2. 任务发布与管理
- 支持任务详情描述
- 支持预算与截止时间设置
- 支持LBS位置关联

### 3. 智能匹配
- 基于TF-IDF的文本向量化
- 余弦相似度计算
- 综合考虑语义匹配度、距离因子和信用历史

### 4. 签到验证
- LBS地理围栏签到
- 时间与位置双重验证
- 电子存证

### 5. 交易结算
- 担保交易模式
- 资金托管
- 满意后付款

## 开发指南

### 代码规范
- 后端遵循Java编码规范
- 前端遵循微信小程序开发规范

### 测试
- 后端使用JUnit进行单元测试
- 前端使用微信开发者工具进行调试

## 注意事项

1. 确保数据库和Redis服务正常运行
2. 确保已获取有效的高德地图API Key
3. 微信小程序需要在开发者工具中配置合法域名
4. 首次运行需要初始化数据库表结构

## 许可证

MIT License
