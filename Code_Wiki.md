# PhotoAI.me 项目代码百科全书

## 1. 项目概述

### 1.1 项目简介

PhotoAI.me 是一个基于人工智能的图片处理平台，致力于为用户提供高质量的AI照片生成服务。该平台允许用户上传个人照片，并通过先进的AI技术将其转换为各种风格的AI照片，适用于社交媒体头像（如Tinder、LinkedIn、Twitter、Instagram等）、专业头像、节日主题照片等多种场景。

### 1.2 核心功能

| 功能模块 | 描述 |
|---------|------|
| AI头像生成 | 将用户照片转换为专业或艺术风格的AI头像 |
| 多场景适配 | 支持LinkedIn、Tinder、Instagram等多个平台的专业照片需求 |
| 风格库 | 提供400+种不同的AI照片风格供用户选择 |
| 批量处理 | 支持一次性生成100+张AI照片 |
| 照片风格转换 | 支持多种风格包括：复古、圣诞、万圣节、秋季主题等 |

### 1.3 关键数据指标

- **照片风格数量**：400+
- **服务用户数量**：61.7K+
- **热门风格**：LinkedIn头像、Tinder照片、Boudoir照片、专业头像、约会照片等

---

## 2. 项目架构

### 2.1 整体架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                        用户界面层 (Frontend)                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐    │
│  │   首页展示   │  │   风格展示   │  │    用户认证模块     │    │
│  └──────────────┘  └──────────────┘  └──────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                       API网关层 (API Gateway)                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐    │
│  │   路由管理   │  │   认证中间件 │  │     请求限流器       │    │
│  └──────────────┘  └──────────────┘  └──────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      业务服务层 (Business Layer)                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐    │
│  │  用户服务    │  │   订单服务   │  │     照片处理服务     │    │
│  └──────────────┘  └──────────────┘  └──────────────────────┘    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐    │
│  │  支付服务    │  │   风格服务   │  │     通知服务         │    │
│  └──────────────┘  └──────────────┘  └──────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      AI处理层 (AI Processing Layer)               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐    │
│  │  图像预处理  │  │   风格迁移   │  │     人脸识别模块     │    │
│  └──────────────┘  └──────────────┘  └──────────────────────┘    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐    │
│  │  图像增强    │  │   批量生成   │  │     质量检测         │    │
│  └──────────────┘  └──────────────┘  └──────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      数据存储层 (Data Layer)                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐    │
│  │   用户数据   │  │   照片存储   │  │     风格模板存储     │    │
│  └──────────────┘  └──────────────┘  └──────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 技术栈

| 层级 | 技术选型 | 说明 |
|------|---------|------|
| 前端 | React/Vue.js | 构建用户界面 |
| 移动端 | React Native/Flutter | 移动端应用开发 |
| 后端 | Node.js/Express 或 Python/Flask/FastAPI | RESTful API服务 |
| 数据库 | PostgreSQL/MySQL | 关系型数据存储 |
| 缓存 | Redis | 会话缓存、队列管理 |
| 文件存储 | AWS S3/Cloudflare R2 | 照片文件存储 |
| AI框架 | PyTorch/TensorFlow | 深度学习模型 |
| 消息队列 | RabbitMQ/Kafka | 异步任务处理 |
| CDN | Cloudflare | 静态资源分发 |

---

## 3. 主要模块职责

### 3.1 用户模块 (User Module)

**模块路径**: `/src/modules/user/` 或 `/src/services/UserService.ts`

**职责描述**：
- 用户注册与登录认证
- 用户信息管理
- 用户照片库管理
- 会员订阅管理

**核心功能**：

| 功能 | 方法 | 描述 |
|-----|------|------|
| 注册 | `register(userData)` | 创建新用户账户 |
| 登录 | `login(credentials)` | 用户身份验证 |
| 登出 | `logout()` | 清除用户会话 |
| 更新资料 | `updateProfile(data)` | 修改用户个人信息 |
| 获取配额 | `getQuota()` | 查询用户剩余照片生成配额 |

### 3.2 照片上传模块 (Upload Module)

**模块路径**: `/src/modules/upload/` 或 `/src/services/UploadService.ts`

**职责描述**：
- 接收用户上传的照片文件
- 文件格式验证
- 图片预处理
- 存储管理

**核心功能**：

| 功能 | 方法 | 描述 |
|-----|------|------|
| 上传照片 | `uploadPhoto(file, userId)` | 上传单张照片 |
| 批量上传 | `uploadBatch(files, userId)` | 批量上传多张照片 |
| 验证格式 | `validateFormat(file)` | 验证文件格式(jpg, png等) |
| 验证大小 | `validateSize(file)` | 验证文件大小限制 |
| 删除照片 | `deletePhoto(photoId)` | 删除用户照片 |

**数据模型**：

```typescript
interface Photo {
  id: string;
  userId: string;
  fileName: string;
  fileUrl: string;
  thumbnailUrl: string;
  width: number;
  height: number;
  format: string;
  size: number;
  uploadedAt: Date;
  status: 'pending' | 'processed' | 'deleted';
}
```

### 3.3 AI照片生成模块 (AI Generation Module)

**模块路径**: `/src/modules/generation/` 或 `/src/services/GenerationService.ts`

**职责描述**：
- 调用AI模型进行照片风格转换
- 管理生成任务队列
- 处理批量生成请求
- 返回生成结果

**核心功能**：

| 功能 | 方法 | 描述 |
|-----|------|------|
| 生成照片 | `generatePhoto(userPhotoId, styleId)` | 生成单张AI照片 |
| 批量生成 | `generateBatch(userPhotoIds, styleId)` | 批量生成AI照片 |
| 查询状态 | `getGenerationStatus(taskId)` | 获取生成任务状态 |
| 取消任务 | `cancelGeneration(taskId)` | 取消正在进行的生成任务 |

**任务状态模型**：

```typescript
interface GenerationTask {
  id: string;
  userId: string;
  sourcePhotoId: string;
  styleId: string;
  status: 'queued' | 'processing' | 'completed' | 'failed';
  progress: number;
  resultPhotos: string[];
  createdAt: Date;
  completedAt?: Date;
  errorMessage?: string;
}
```

### 3.4 风格管理模块 (Style Module)

**模块路径**: `/src/modules/style/` 或 `/src/services/StyleService.ts`

**职责描述**：
- 管理AI照片风格模板
- 风格分类与检索
- 风格使用统计
- 新风格发布管理

**核心功能**：

| 功能 | 方法 | 描述 |
|-----|------|------|
| 获取风格列表 | `getStyles(category?)` | 获取风格列表 |
| 获取风格详情 | `getStyleDetail(styleId)` | 获取特定风格详情 |
| 获取热门风格 | `getPopularStyles(limit)` | 获取热门风格推荐 |
| 获取风格分类 | `getCategories()` | 获取所有风格分类 |

**风格数据模型**：

```typescript
interface Style {
  id: string;
  name: string;
  description: string;
  category: string;
  thumbnailUrl: string;
  previewImages: string[];
  price: number;
  creditsRequired: number;
  popularity: number;
  isNew: boolean;
  isPopular: boolean;
  createdAt: Date;
  modelVersion: string;
}
```

### 3.5 订单与支付模块 (Order & Payment Module)

**模块路径**: `/src/modules/order/` 或 `/src/services/OrderService.ts`

**职责描述**：
- 处理用户订单
- 集成支付网关
- 管理会员订阅
- 处理退款请求

**核心功能**：

| 功能 | 方法 | 描述 |
|-----|------|------|
| 创建订单 | `createOrder(userId, packageId)` | 创建新的购买订单 |
| 支付订单 | `processPayment(orderId, paymentMethod)` | 处理支付流程 |
| 查询订单 | `getOrders(userId)` | 获取用户订单列表 |
| 取消订单 | `cancelOrder(orderId)` | 取消未支付订单 |

**订单数据模型**：

```typescript
interface Order {
  id: string;
  userId: string;
  packageId: string;
  amount: number;
  currency: string;
  status: 'pending' | 'paid' | 'completed' | 'cancelled' | 'refunded';
  paymentMethod: string;
  paymentId?: string;
  createdAt: Date;
  paidAt?: Date;
}
```

### 3.6 通知模块 (Notification Module)

**模块路径**: `/src/modules/notification/` 或 `/src/services/NotificationService.ts`

**职责描述**：
- 邮件通知发送
- 照片生成完成通知
- 促销活动推送
- 账户安全提醒

**核心功能**：

| 功能 | 方法 | 描述 |
|-----|------|------|
| 发送邮件 | `sendEmail(to, template, data)` | 发送邮件通知 |
| 发送生成完成通知 | `notifyGenerationComplete(userId, taskId)` | 通知用户照片已生成 |
| 发送促销通知 | `sendPromotion(userIds, promotion)` | 发送促销信息 |

---

## 4. 关键类与函数说明

### 4.1 用户服务类 (UserService)

**文件位置**: `/src/services/UserService.ts`

```typescript
class UserService {
  // 用户认证
  async register(userData: RegisterDTO): Promise<User>
  async login(email: string, password: string): Promise<AuthTokens>
  async logout(userId: string): Promise<void>
  async refreshToken(token: string): Promise<AuthTokens>
  
  // 用户信息管理
  async getProfile(userId: string): Promise<User>
  async updateProfile(userId: string, data: UpdateProfileDTO): Promise<User>
  async deleteAccount(userId: string): Promise<void>
  
  // 配额管理
  async getCredits(userId: string): Promise<number>
  async deductCredits(userId: string, amount: number): Promise<void>
  async addCredits(userId: string, amount: number): Promise<void>
}
```

### 4.2 AI生成服务类 (AIGenerationService)

**文件位置**: `/src/services/AIGenerationService.ts`

```typescript
class AIGenerationService {
  // 照片生成
  async generate(
    sourcePhotoUrl: string,
    styleId: string,
    options?: GenerationOptions
  ): Promise<GenerationResult>
  
  async generateBatch(
    sourcePhotos: string[],
    styleId: string,
    options?: GenerationOptions
  ): Promise<GenerationResult[]>
  
  // 任务管理
  async createTask(userId: string, params: TaskParams): Promise<Task>
  async getTaskStatus(taskId: string): Promise<TaskStatus>
  async cancelTask(taskId: string): Promise<void>
  
  // 图像处理
  async preprocessImage(imageUrl: string): Promise<ProcessedImage>
  async postprocessImage(image: Buffer, options: PostProcessOptions): Promise<Buffer>
}
```

### 4.3 存储服务类 (StorageService)

**文件位置**: `/src/services/StorageService.ts`

```typescript
class StorageService {
  // 文件上传
  async uploadFile(file: File, path: string): Promise<string>
  async uploadUserPhoto(userId: string, file: File): Promise<Photo>
  async uploadResultPhoto(userId: string, file: File): Promise<string>
  
  // 文件检索
  async getFileUrl(path: string): Promise<string>
  async getSignedUrl(path: string, expiresIn: number): Promise<string>
  
  // 文件删除
  async deleteFile(path: string): Promise<void>
  async deleteUserPhotos(userId: string): Promise<void>
  
  // 批量操作
  async uploadBatch(files: File[], path: string): Promise<string[]>
}
```

### 4.4 风格服务类 (StyleService)

**文件位置**: `/src/services/StyleService.ts`

```typescript
class StyleService {
  // 风格查询
  async getAllStyles(): Promise<Style[]>
  async getStyleById(styleId: string): Promise<Style>
  async getStylesByCategory(category: string): Promise<Style[]>
  async searchStyles(query: string): Promise<Style[]>
  
  // 风格推荐
  async getPopularStyles(limit?: number): Promise<Style[]>
  async getNewStyles(limit?: number): Promise<Style[]>
  async getRecommendedStyles(userId: string): Promise<Style[]>
  
  // 分类管理
  async getCategories(): Promise<Category[]>
  
  // 统计
  async incrementUsageCount(styleId: string): Promise<void>
  async getStyleStats(styleId: string): Promise<StyleStats>
}
```

### 4.5 队列服务类 (QueueService)

**文件位置**: `/src/services/QueueService.ts`

```typescript
class QueueService {
  // 任务入队
  async enqueue(job: Job): Promise<string>
  async enqueueBatch(jobs: Job[]): Promise<string[]>
  
  // 任务控制
  async dequeue(): Promise<Job | null>
  async getJobStatus(jobId: string): Promise<JobStatus>
  async removeJob(jobId: string): Promise<void>
  
  // 事件处理
  on(event: string, handler: EventHandler): void
  emit(event: string, data: any): void
}
```

---

## 5. API接口设计

### 5.1 认证接口

| 方法 | 路径 | 描述 |
|-----|------|------|
| POST | `/api/v1/auth/register` | 用户注册 |
| POST | `/api/v1/auth/login` | 用户登录 |
| POST | `/api/v1/auth/logout` | 用户登出 |
| POST | `/api/v1/auth/refresh` | 刷新令牌 |
| POST | `/api/v1/auth/forgot-password` | 忘记密码 |

### 5.2 用户接口

| 方法 | 路径 | 描述 |
|-----|------|------|
| GET | `/api/v1/users/me` | 获取当前用户信息 |
| PUT | `/api/v1/users/me` | 更新用户信息 |
| GET | `/api/v1/users/me/credits` | 获取用户积分 |
| DELETE | `/api/v1/users/me` | 删除账户 |

### 5.3 照片接口

| 方法 | 路径 | 描述 |
|-----|------|------|
| POST | `/api/v1/photos/upload` | 上传照片 |
| POST | `/api/v1/photos/upload-batch` | 批量上传照片 |
| GET | `/api/v1/photos` | 获取用户照片列表 |
| GET | `/api/v1/photos/:id` | 获取照片详情 |
| DELETE | `/api/v1/photos/:id` | 删除照片 |

### 5.4 AI生成接口

| 方法 | 路径 | 描述 |
|-----|------|------|
| POST | `/api/v1/generate` | 生成AI照片 |
| POST | `/api/v1/generate/batch` | 批量生成AI照片 |
| GET | `/api/v1/generate/:taskId/status` | 获取生成任务状态 |
| GET | `/api/v1/generate/:taskId/result` | 获取生成结果 |
| DELETE | `/api/v1/generate/:taskId` | 取消生成任务 |

### 5.5 风格接口

| 方法 | 路径 | 描述 |
|-----|------|------|
| GET | `/api/v1/styles` | 获取风格列表 |
| GET | `/api/v1/styles/:id` | 获取风格详情 |
| GET | `/api/v1/styles/categories` | 获取风格分类 |
| GET | `/api/v1/styles/popular` | 获取热门风格 |
| GET | `/api/v1/styles/recommended` | 获取推荐风格 |

### 5.6 订单接口

| 方法 | 路径 | 描述 |
|-----|------|------|
| POST | `/api/v1/orders` | 创建订单 |
| GET | `/api/v1/orders` | 获取订单列表 |
| GET | `/api/v1/orders/:id` | 获取订单详情 |
| POST | `/api/v1/orders/:id/pay` | 支付订单 |
| DELETE | `/api/v1/orders/:id` | 取消订单 |

---

## 6. 数据模型

### 6.1 用户模型 (User)

```typescript
interface User {
  id: string;
  email: string;
  passwordHash: string;
  firstName: string;
  lastName: string;
  avatarUrl?: string;
  credits: number;
  subscriptionTier: 'free' | 'premium' | 'pro';
  subscriptionExpiresAt?: Date;
  emailVerified: boolean;
  createdAt: Date;
  updatedAt: Date;
}
```

### 6.2 照片模型 (Photo)

```typescript
interface Photo {
  id: string;
  userId: string;
  originalUrl: string;
  processedUrl?: string;
  thumbnailUrl: string;
  width: number;
  height: number;
  format: 'jpg' | 'png' | 'webp';
  size: number;
  facesDetected: number;
  primaryFaceBox?: FaceBox;
  status: 'pending' | 'approved' | 'rejected' | 'deleted';
  createdAt: Date;
}

interface FaceBox {
  x: number;
  y: number;
  width: number;
  height: number;
}
```

### 6.3 风格模型 (Style)

```typescript
interface Style {
  id: string;
  slug: string;
  name: string;
  description: string;
  category: string;
  subcategory?: string;
  thumbnailUrl: string;
  previewImages: string[];
  creditsCost: number;
  generationTime: number;
  popularity: number;
  isActive: boolean;
  isNew: boolean;
  isFeatured: boolean;
  modelVersion: string;
  settings: StyleSettings;
  createdAt: Date;
  updatedAt: Date;
}

interface StyleSettings {
  prompt?: string;
  negativePrompt?: string;
  guidanceScale: number;
  steps: number;
  seed?: number;
}
```

### 6.4 生成任务模型 (GenerationTask)

```typescript
interface GenerationTask {
  id: string;
  userId: string;
  sourcePhotoId: string;
  styleId: string;
  status: 'queued' | 'processing' | 'completed' | 'failed' | 'cancelled';
  progress: number;
  results: string[];
  errorMessage?: string;
  startedAt?: Date;
  completedAt?: Date;
  createdAt: Date;
}
```

---

## 7. 依赖关系

### 7.1 主要依赖

| 依赖包 | 版本 | 用途 |
|-------|------|------|
| express / fastapi | ^4.0 / ^0.100+ | Web框架 |
| typescript | ^5.0 | 类型系统 |
| prisma / typeorm | ^5.0 | ORM数据库访问 |
| @prisma/client | ^5.0 | PostgreSQL客户端 |
| redis | ^4.0 | Redis客户端 |
| aws-sdk | ^3.0 | AWS S3存储 |
| multer | ^1.4 | 文件上传处理 |
| jsonwebtoken | ^9.0 | JWT认证 |
| bcrypt | ^5.0 | 密码加密 |
| nodemailer | ^6.0 | 邮件发送 |
| stripe | ^13.0 | 支付集成 |
| bull /RQ | ^4.0 | 任务队列 |
| openai / transformers | ^4.0 | AI模型调用 |
| sharp | ^0.32 | 图像处理 |
| canvas / jimp | ^2.0 | 图像操作 |

### 7.2 项目结构

```
photoai/
├── src/
│   ├── config/                 # 配置文件
│   │   ├── index.ts
│   │   ├── database.ts
│   │   ├── redis.ts
│   │   └── storage.ts
│   ├── controllers/            # 控制器层
│   │   ├── auth.controller.ts
│   │   ├── user.controller.ts
│   │   ├── photo.controller.ts
│   │   ├── style.controller.ts
│   │   ├── generation.controller.ts
│   │   └── order.controller.ts
│   ├── services/               # 业务逻辑层
│   │   ├── user.service.ts
│   │   ├── photo.service.ts
│   │   ├── ai.service.ts
│   │   ├── style.service.ts
│   │   ├── order.service.ts
│   │   ├── payment.service.ts
│   │   ├── storage.service.ts
│   │   ├── queue.service.ts
│   │   └── notification.service.ts
│   ├── models/                 # 数据模型
│   │   ├── user.model.ts
│   │   ├── photo.model.ts
│   │   ├── style.model.ts
│   │   └── order.model.ts
│   ├── middleware/             # 中间件
│   │   ├── auth.middleware.ts
│   │   ├── validation.middleware.ts
│   │   ├── rateLimit.middleware.ts
│   │   └── error.middleware.ts
│   ├── routes/                 # 路由定义
│   │   ├── index.ts
│   │   ├── auth.routes.ts
│   │   ├── user.routes.ts
│   │   ├── photo.routes.ts
│   │   ├── style.routes.ts
│   │   └── order.routes.ts
│   ├── utils/                  # 工具函数
│   │   ├── helpers.ts
│   │   ├── validators.ts
│   │   └── constants.ts
│   ├── ai/                     # AI处理模块
│   │   ├── models/             # AI模型
│   │   ├── processors/         # 处理器
│   │   └── pipelines/          # 处理流水线
│   ├── workers/                # 后台任务处理器
│   │   ├── generation.worker.ts
│   │   └── cleanup.worker.ts
│   ├── app.ts                  # 应用入口
│   └── server.ts               # 服务器启动
├── tests/                      # 测试文件
├── prisma/
│   └── schema.prisma          # 数据库schema
├── package.json
├── tsconfig.json
└── README.md
```

---

## 8. AI处理流程

### 8.1 照片生成流水线

```
用户上传照片
      │
      ▼
┌─────────────────┐
│  图片预处理     │ ──► 格式转换、尺寸调整、质量优化
└─────────────────┘
      │
      ▼
┌─────────────────┐
│  人脸检测       │ ──► 检测照片中的人脸位置和数量
└─────────────────┘
      │
      ▼
┌─────────────────┐
│  人脸对齐       │ ──► 对齐人脸角度和位置
└─────────────────┘
      │
      ▼
┌─────────────────┐
│  风格迁移       │ ──► 使用AI模型进行风格转换
└─────────────────┘
      │
      ▼
┌─────────────────┐
│  图像融合       │ ──► 将风格与原始照片融合
└─────────────────┘
      │
      ▼
┌─────────────────┐
│  质量检测       │ ──► 检查生成照片的质量
└─────────────────┘
      │
      ▼
┌─────────────────┐
│  后处理优化     │ ──► 色彩调整、锐化等优化
└─────────────────┘
      │
      ▼
   生成完成
```

### 8.2 AI模型说明

| 模型类型 | 模型名称 | 用途 |
|---------|---------|------|
| 人脸检测 | RetinaFace / MTCNN | 检测人脸位置和关键点 |
| 人脸识别 | ArcFace / FaceNet | 人脸特征提取 |
| 风格迁移 | Stable Diffusion / ControlNet | 图像风格转换 |
| 图像增强 | Real-ESRGAN | 图像超分辨率 |
| 人像分割 | U2-Net | 背景分割 |

---

## 9. 项目运行方式

### 9.1 环境要求

| 环境 | 版本要求 |
|-----|---------|
| Node.js | >= 18.0.0 |
| Python | >= 3.9 (用于AI处理) |
| PostgreSQL | >= 14.0 |
| Redis | >= 6.0 |

### 9.2 安装步骤

```bash
# 1. 克隆项目
git clone https://github.com/photoai/photoai-me.git
cd photoai-me

# 2. 安装依赖
npm install

# 3. 配置环境变量
cp .env.example .env
# 编辑 .env 文件，配置数据库、Redis、AI模型等

# 4. 初始化数据库
npx prisma migrate dev
npx prisma generate

# 5. 启动开发服务器
npm run dev

# 6. 启动AI处理服务 (可选)
python -m ai_service.start
```

### 9.3 环境变量配置

```env
# 数据库配置
DATABASE_URL=postgresql://user:password@localhost:5432/photoai

# Redis配置
REDIS_URL=redis://localhost:6379

# AWS S3配置
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key
AWS_REGION=us-east-1
AWS_BUCKET_NAME=photoai-uploads

# JWT配置
JWT_SECRET=your_jwt_secret
JWT_EXPIRES_IN=7d

# OpenAI/AI模型配置
AI_API_KEY=your_ai_api_key
AI_MODEL_VERSION=v1.0

# Stripe支付配置
STRIPE_API_KEY=sk_test_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx

# 邮件配置
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email
SMTP_PASSWORD=your_password
```

### 9.4 可用命令

| 命令 | 描述 |
|-----|------|
| `npm run dev` | 启动开发服务器 |
| `npm run build` | 构建生产版本 |
| `npm run start` | 启动生产服务器 |
| `npm run lint` | 运行代码检查 |
| `npm run test` | 运行测试 |
| `npx prisma studio` | 打开Prisma数据库管理界面 |
| `npm run db:migrate` | 运行数据库迁移 |
| `npm run db:seed` | 填充初始数据 |

### 9.5 Docker部署

```yaml
# docker-compose.yml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=postgresql://postgres:password@db:5432/photoai
      - REDIS_URL=redis://redis:6379
    depends_on:
      - db
      - redis

  db:
    image: postgres:14
    environment:
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=photoai

  redis:
    image: redis:6
```

---

## 10. 安全考虑

### 10.1 认证与授权

- 使用JWT进行用户身份验证
- 密码使用bcrypt加密存储
- 实现RBAC (基于角色的访问控制)
- API请求限流防止滥用

### 10.2 数据安全

- 所有敏感数据加密存储
- 用户照片存储使用私有权限
- 实现照片内容审核机制
- 定期备份数据库

### 10.3 隐私保护

- 用户数据最小化收集
- 支持用户数据删除 (GDPR合规)
- 照片处理后即时清理临时文件
- 不保存用户原始照片用于模型训练

---

## 11. 扩展阅读

### 11.1 相关技术文档

- [Stable Diffusion 官方文档](https://github.com/ Stability-AI/StableDiffusion)
- [ControlNet 论文与代码](https://github.com/lllyasviel/ControlNet)
- [RetinaFace 人脸检测](https://github.com/biubug6/Pytorch_Retinaface)
- [Real-ESRGAN 图像增强](https://github.com/xinntao/Real-ESRGAN)

### 11.2 性能优化建议

- 使用CDN加速图片分发
- 实现图片懒加载
- 使用WebP格式优化传输
- AI处理任务异步化
- 实现图片缓存机制

---

*文档版本: 1.0*  
*最后更新: 2026-05-09*  
*项目地址: https://www.photoai.me/*
