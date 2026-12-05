---
name: cau-club-website
description: 开发中国农业大学（CAU）校园社团、学生组织或协会网站与管理信息系统（MIS）时使用的全流程技能。覆盖 Vibe Coding 意图驱动开发、五要素提示词、9 步人工审核流水线、社团常用功能清单、Django 5.2 + React + PostgreSQL 技术栈、CAU 视觉规范（#00873C 农大绿）、统一目录结构、Git 迭代纪律、nginx/systemd 部署与 MCP/Skills 智能化扩展。当用户要求创建、改造或迭代中农社团网站、协会综合管理系统、学生组织 MIS 时触发。
agent_created: true
---

# 中农校园社团网站开发（CAU Club Website）

## Overview

把「ClaudeCode 应用开发从入门到精通·第二讲」的 MIS/Vibe Coding 方法，固化为可复用的社团网站开发流水线。核心立场：Vibe Coding 是协同开发范式，不是一键生成魔法。AI 负责实现，人负责业务正确性、数据安全与逻辑漏洞的判断。

适用场景：为中国农业大学校内社团、协会、实验室、学生组织搭建「前台展示 + 后台管理」的浏览器可访问系统。

## 核心原则（不可跳过）

1. 人工审核闭环：每一步核对模型、代码与数据后再进入下一步。
2. 五要素提示词：角色、业务背景、目标用户、核心功能清单、技术约束。
3. 小步迭代：一次只改一个模块。
4. 可定位反馈：报错反馈含四要素——当前报错现象、出错位置、预期业务逻辑、改动范围约束。
5. Git 保险：每轮 AI 迭代前先 commit，写崩可一键回滚。

## 开发流水线（9 步）

1. 需求梳理 2. 业务建模 3. 数据库设计 4. 后端 API 5. 前端页面 6. 联调测试 7. 安全检查 8. 打包部署 9. 迭代优化

每步末尾设置人工审核关卡；上一步未通过，禁止让 AI 直通下一步。

## 启动流程

1. 确认社团名称、宗旨、部门设置、角色层级、前台栏目、后台功能。
2. 基于 references/prompt-templates.md 生成五要素提示词。
3. 按 references/tech-conventions.md 建立统一目录结构：backend/ frontend/ deploy/ .env.example .gitignore docker-compose.yaml README.md
4. 应用 CAU 视觉规范：主题色 #00873C，logo/favicon 取自农大官网，多终端自适应。
5. 迭代与验证：使用四要素反馈模板，每轮迭代前 git commit。
6. 智能化扩展（可选）：MCP 服务端、Skills 能力包、内置智能体。

## 资源使用说明

- references/prompt-templates.md — 五要素模板、课程两个完整提示词原文、四要素反馈模板
- references/vibe-coding-pipeline.md — 9 步流水线细节、三种开发模式对照、审核清单
- references/cau-club-features.md — 社团功能清单与 55 步迭代案例提炼
- references/tech-conventions.md — 技术栈、目录结构、部署文件、视觉规范
- assets/PROJECT_PROMPT.md — 可复制到项目根目录的提示词留档模板

## 交付检查清单

- [ ] 五要素提示词已生成并入库
- [ ] 每个开发步骤经过人工审核
- [ ] 登录、角色权限、验证码已实现并验证
- [ ] 必备部署文件齐全
- [ ] 页面使用 #00873C 主题色，多终端自适应
- [ ] 每轮迭代有 Git commit
- [ ] 测试用例覆盖核心业务流程
