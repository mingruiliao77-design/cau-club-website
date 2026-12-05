# 技术约定、目录结构与部署规范

来源：PDF 第 11、13、17、19-20 页。搭建项目或部署时加载本文件。

## 一、技术栈

- 后端：Django 5.2（不使用 Django 自带的后台管理模块 /admin）
- 前端：React + Ant Design
- 数据库：PostgreSQL（生产），SQLite（开发/演示）
- 认证：登录 + 角色权限 + 登录验证码
- 部署：nginx + systemd（可选 docker-compose）

课程原文约束示例：

```
技术栈：Django5.2 + React + Ant Design
数据库：PostgreSQL / SQLite
必须包含登录、角色权限（管理员/普通学生），登录验证码
必须包含 .env.example，nginx.conf，systemd.service，README.md
不要使用 Django 自带的后台管理模块
页面美观大方，多终端自适应，主题色 #00873C，logo 和 favicon 采自中国农业大学官网
```

## 二、CAU 视觉规范

- 主题色：#00873C（农大绿），贯穿前后台
- logo / favicon：取自中国农业大学官网，或使用工作目录下提供的社团素材（如 islogo.jpg / islogo-new.png）
- 校徽位与农大绿主色统一
- 前台页面要求高端大气上档次，多终端自适应
- 深色背景块使用主题色替换，不要保留纯黑
- 字号避免过小，保证可读性
- 首页滚动条（ticker）等重复内容去重、居中

## 三、统一目录结构

来源：PDF 第 17 页（germplasm-mis 案例），社团网站沿用该结构。

```
<club>-mis/
├── backend/              # Django 后端
├── frontend/             # React 前端
├── deploy/               # 服务器部署文件
├── .env.example          # 配置文件样例
├── .gitignore            # git 忽略文件
├── docker-compose.yaml   # docker 部署文件（可选）
└── README.md             # 系统说明、部署、启动说明
```

统一目录便于协作交接，也便于 AI 按目录定位文件、按模块迭代，避免文件散落在根目录。

## 四、部署文件要求

### .env.example

- 只包含配置键和占位值，禁止真实密钥
- 覆盖数据库、Django SECRET_KEY、验证码、邮件、企业号推送等配置
- 实际 .env 加入 .gitignore

### nginx.conf

- 静态资源（frontend/dist）与后端 API 分离
- media 上传文件路径正确映射（案例中出现过 media 文件浏览器 404 但服务器存在的情况）
- HTTPS 与域名配置（案例域名：https://is.cau.edu.cn）
- 静态 html 与 backend 可部署在不同主机（案例中静态在一台虚机，backend 在另一台内网机）

### systemd.service

- Gunicorn/uWSGI 启动 Django 服务
- 环境变量加载路径
- 重启与日志配置

### README.md

- 系统说明、功能列表
- 本地启动步骤
- 部署步骤与环境要求
- 测试命令与账号说明

## 五、数据导出与导入

- Excel 导出：全量导出与按筛选条件导出都要支持，文件名带系统名与日期（如 CAUIS成员名单-20261109.xlsx）
- 批量导入：提供模板下载，默认密码可在导入 Excel 中设置
- 分页：成员管理等各种列表都要分页
- 敏感字段：导出内容与私有字段需要单独控制

## 六、安全基线

- 登录验证码（社长、管理员等角色必须）
- 角色权限分级：团支书 / 社长 / 副社长 / 部长 / 副部长 / 社员
- 越权访问拦截：每级权限实测
- 密码重置：随机密码通过邮件和企业号推送，初始密码与新密码都有记录
- 入社申请：前端重复提交提醒，审批通过后自动创建账号，申请表与社员表分开存储
- 密钥管理：APPID、APPSECRET、TOKEN_URL 等放入环境变量，禁止硬编码
- 上传校验：文件类型、路径、media 映射
- 学习中心需要会员登录才能查看和下载

## 七、验证清单

- 后端测试全部通过（案例为 192 项）
- npm run build 通过
- 浏览器实测核心流程
- 导出 xlsx 合法、搜索过滤生效、文件名正确
- 上线后重新部署后端与 frontend/dist，确认无需数据库迁移
