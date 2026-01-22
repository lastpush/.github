# LastPush

> **Vibe Coding 的最后一步**  
> The last step from vibe coding to a live domain.  
> 🌐 https://lastpush.xyz

---

## 中文版（默认）

### 什么是 LastPush？

**LastPush** 是一个专注于「上线最后一步」的服务。

在 AI 与 Vibe Coding 时代，**写代码、生成页面已经不再是难点**，真正让人停下来的，往往是这些事情：

- 域名在哪里买？
- DNS 怎么配？
- 前端包怎么部署？
- HTTPS / 证书怎么弄？
- 怎么让它真正在互联网上可访问？

**LastPush 只做一件事：**  
👉 把你已经完成的前端 / AI 项目，**一键推到真实域名上上线。**

---

### 核心理念

> **Build anywhere. Ship here.**

- 你可以在任何地方构建项目  
  - Google AI Studio  
  - AI 编程工具  
  - 本地 / IDE / 手写代码  

- **LastPush 负责最后一步**  
  - 域名  
  - 部署  
  - DNS  
  - HTTPS  

你只需要一次 **Last Push**。

---

### 主要功能

#### 1. 域名一体化
- 域名搜索与可用性检测
- 在 LastPush 内直接购买域名
- 支持自带域名（BYOD）
- 自动 DNS 托管与解析
- 无需手动修改记录

#### 2. 多种部署输入方式
支持以下任一方式部署：

- 上传前端构建产物（zip）
- 粘贴 Google AI Studio 项目地址

支持所有**静态前端输出**，包括但不限于：
- Vite (`dist/`)
- Next.js Static Export (`out/`)
- CRA (`build/`)
- 原生 HTML / CSS / JS

---

#### 3. 全自动部署流程

从你点击部署开始，LastPush 会自动完成：

1. 输入校验
2. 构建（如需要）
3. 版本化打包
4. 上传静态资源
5. CDN 分发
6. 绑定域名
7. 自动 HTTPS

**无需任何运维或云平台知识。**

---

#### 4. HTTPS 与安全
- HTTPS 默认开启
- 自动证书签发与续期
- 无需理解 TLS / ACME
- 全流程安全隔离

---

#### 5. 版本管理与回滚
- 每次部署都是一个独立版本
- 一键回滚到任意历史版本
- 零停机切换

---

### 标准使用流程

1. 打开 https://lastpush.xyz
2. 搜索并选择域名（或绑定已有域名）
3. 上传前端 zip  
   **或** 粘贴 AI Studio 项目链接
4. 点击 Deploy
5. 获得一个真实可访问的网站地址

```

[https://yourdomain.xyz](https://yourdomain.xyz)

```

---

### 适合谁使用？

- **AI Builder / Vibe Coder**
- **独立开发者 / Indie Hacker**
- **前端工程师**
- **需要快速交付的团队**
- **不想碰 DevOps 的人**

---

### 技术概览（高层）

- 前端管理面板（Dashboard）
- API 服务（鉴权 / 域名 / 部署编排）
- 隔离构建 Worker
- 静态资源对象存储
- CDN 全球分发
- 自动证书管理

LastPush 是一个 **API-first 的基础设施型产品**，不仅是一个工具。

---

### 安全设计

- 上传内容严格校验
- 构建过程运行在隔离环境
- 域名所有权强验证
- 所有敏感操作均记录审计日志
- 永不在共享环境执行用户代码

---

### 为什么叫 LastPush？

因为在今天：

- AI 已经能写代码  
- 工具已经能生成项目  
- 框架已经足够成熟  

**真正缺失的，是「上线的最后一步」。**

LastPush，就是那一下。

---

## English Version

### What is LastPush?

**LastPush** is a service focused on one thing only:

**turning finished frontend or AI-generated projects into real, live websites with real domains.**

In the age of AI and vibe coding, building is easy.  
Shipping is not.

LastPush removes the final friction:
- Domain
- Deployment
- DNS
- HTTPS

All in one push.

---

### Philosophy

> **Build anywhere. Ship here.**

LastPush does not replace your tools.  
It completes them.

---

### Key Features

- Domain search, purchase, and binding
- Upload static frontend builds
- Deploy from AI-generated projects
- Automatic DNS configuration
- HTTPS by default
- Versioned deployments with rollback

---

### Typical Flow

1. Visit https://lastpush.xyz
2. Choose or bind a domain
3. Upload a build or paste an AI Studio link
4. Deploy
5. Get a live site

---

### Who It’s For

- AI builders
- Indie hackers
- Frontend developers
- Teams shipping fast
- Anyone who wants zero DevOps

---

### Why LastPush?

Because everything before it already exists.

**LastPush is the final step that makes your work real.**

---

## Links

- 🌐 Website: https://lastpush.xyz

---

## License

MIT © LastPush
