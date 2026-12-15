# 基于SpringBoot+Vue的独立音乐人作品发布管理系统

**项目编号** `A-176`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-176，基于SpringBoot+Vue的独立音乐人作品发布管理系统」。具体材料以回复为准。

## 项目简介

音乐人可以便捷地发布和管理自己的音乐作品，包含音频、视频、歌词等多媒体内容。

为管理员提供聊天、Yinlezuopin、Forum、订单、Huodongbaoming、用户等后台管理能力，保证基础数据可维护、业务记录可追溯。

**功能范围覆盖**　作品上传审核、风格语种标签、试听与收藏、乐评互动、歌单创建、作品征集。

#### 适用角色

- **管理员**　系统最高权限，负责全局监管、用户管理、数据维护、统计分析。
- **普通用户**　注册登录后使用系统的核心业务功能。

#### 核心功能

**系统特点**

- **双端分离**　支持音乐人用户端和管理员后台两套独立界面，各端功能专注明确。
- **作品管理完整**　覆盖音乐作品从创建、审核、发布到评论评分的完整生命周期。
- **商业闭环**　整合周边商品购物车、订单管理、充值余额、收入结算等商业功能。
- **单端集中**　Vue 管理后台，所有功能在同一入口内完成，交互路径短。
- **角色划分**　admin / user，权限通过用户表的角色字段控制。
- **状态驱动**　8 个字段使用枚举值表达业务状态（如 chat.type、chat_friend.type、chat_message.format），状态流转在服务层集中处理，前端只做展示。
- **技术要点**　Token 鉴权、文件上传、分页查询、ECharts 图表。

- **操作日志**　查看系统操作记录（用户名、操作、请求方法、参数、时长、IP）。

- **配色方案**　用户端：以音乐主题暖色调为主。管理端：深色侧边栏搭配浅色主内容区。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

展示该模块的核心业务信息，字段与后端返回结构一致。

- **展示列**　创建时间 / 订单编号 / 商品表名 / 商品id / 商品名称 / 图片 / 购买数量 / 单价。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **配色**　主色统一，状态用色区分（成功绿 / 警告橙 / 危险红），避免大面积高饱和色。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

管理员可以创建音乐活动，活动类型包括线上演出、原创音乐征集、线上歌唱比赛、音乐创作培训等。

系统支持对音乐作品、音乐人、音乐活动等多种内容的收藏，使用storeup表统一管理。

论坛支持发帖、回帖、置顶、点赞/踩、匿名发布、封面上传等功能。通过parentid字段实现帖子的树形回复结构。

用户可以举报违规帖子，管理员在后台处理举报信息。

通过自定义@SysLog注解和AOP切面，实现对关键操作的自动日志记录。

- **SQL注入**　MyBatis-Plus参数化查询，使用QueryWrapper构建条件。

前端构建产物部署到Spring Boot的resources目录，一个JAR包同时服务API和前端。

## 界面截图

[![音乐人注册页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-176/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-176/01.jpg)
[![音乐作品列表页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-176/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-176/02.jpg)

[![音乐作品详情页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-176/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-176/03.jpg)
[![管理员音乐活动管理页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-176/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-176/04.jpg)

[![音乐人订单管理页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-176/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-176/05.jpg)
[![论坛交流页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-176/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-176/06.jpg)

[![管理员首页数据看板](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-176/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-176/07.jpg)
[![管理员音乐人管理页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-176/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-176/08.jpg)

[![用户端首页](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-176/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-176/09.jpg)

图片来自项目文档中的界面图。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
