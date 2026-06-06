# Vue Rabbit 🐰

一个基于 Vue 3 + Vite 构建的现代化电商项目，实现了完整的在线购物流程。

## ✨ 项目特性

- 🚀 **现代技术栈**：Vue 3 + Vite + Pinia + Vue Router
- 🎨 **UI 组件库**：Element Plus + 自动按需导入
- 📱 **响应式设计**：适配不同屏幕尺寸
- 🔐 **用户认证**：完整的登录注册和权限管理
- 🛒 **购物功能**：商品浏览、购物车、下单支付
- 💾 **状态持久化**：Pinia + pinia-plugin-persistedstate
- 🖼️ **图片懒加载**：优化页面加载性能
- 🎯 **代码规范**：ESLint 代码检查

## 📦 技术栈

### 核心依赖
- **Vue 3** - 渐进式 JavaScript 框架
- **Vite** - 下一代前端构建工具
- **Pinia** - Vue 官方状态管理库
- **Vue Router** - 官方路由管理器
- **Element Plus** - Vue 3 组件库
- **Axios** - HTTP 客户端
- **VueUse** - Vue 组合式 API 工具集
- **Day.js** - 轻量级日期处理库

### 开发工具
- **unplugin-auto-import** - API 自动导入
- **unplugin-vue-components** - 组件自动导入
- **Sass** - CSS 预处理器
- **ESLint** - 代码检查工具

## 🎯 核心功能

### 用户模块
- 用户登录/注册
- 个人信息管理
- 订单查询和管理

### 商品模块
- 首页商品展示
- 商品分类浏览
- 商品详情查看
- 商品搜索

### 购物流程
- 购物车管理（增删改查）
- 订单结算
- 在线支付
- 支付回调处理

## 📁 项目结构

```
vue-rabbit/
├── public/                 # 静态资源
├── src/
│   ├── apis/              # API 接口定义
│   │   ├── cart.js        # 购物车接口
│   │   ├── category.js    # 分类接口
│   │   ├── checkout.js    # 结算接口
│   │   ├── detail.js      # 详情接口
│   │   ├── home.js        # 首页接口
│   │   ├── order.js       # 订单接口
│   │   ├── pay.js         # 支付接口
│   │   └── user.js        # 用户接口
│   ├── assets/            # 资源文件
│   ├── components/        # 全局组件
│   │   ├── ImageView/     # 图片预览组件
│   │   └── XtxSku/        # SKU 选择组件
│   ├── composables/       # 组合式 API
│   │   └── useCountDown.js # 倒计时 Hook
│   ├── directives/        # 自定义指令
│   │   └── index.js       # 懒加载指令
│   ├── router/            # 路由配置
│   ├── stores/            # Pinia 状态管理
│   │   ├── cartStore.js   # 购物车状态
│   │   ├── categoryStore.js # 分类状态
│   │   └── userStore.js   # 用户状态
│   ├── styles/            # 样式文件
│   │   ├── element/       # Element Plus 主题定制
│   │   ├── common.scss    # 公共样式
│   │   └── var.scss       # 变量定义
│   ├── utils/             # 工具函数
│   │   └── http.js        # Axios 封装
│   ├── views/             # 页面组件
│   │   ├── Home/          # 首页
│   │   ├── Category/      # 分类页
│   │   ├── SubCategory/   # 子分类页
│   │   ├── Detail/        # 详情页
│   │   ├── CartList/      # 购物车页
│   │   ├── Checkout/      # 结算页
│   │   ├── Pay/           # 支付页
│   │   ├── Member/        # 会员中心
│   │   ├── Login/         # 登录页
│   │   └── Layout/        # 布局组件
│   ├── App.vue            # 根组件
│   └── main.js            # 入口文件
├── index.html             # HTML 模板
├── vite.config.js         # Vite 配置
├── jsconfig.json          # JS 配置
├── package.json           # 项目依赖
└── README.md              # 项目说明
```

## 🚀 快速开始

### 环境要求

- Node.js >= 14.0.0
- npm >= 6.0.0

### 安装依赖

```bash
npm install
```

### 开发模式

```bash
npm run dev
```

访问 [http://localhost:5173](http://localhost:5173) 查看项目

### 生产构建

```bash
npm run build
```

### 预览构建结果

```bash
npm run preview
```

### 代码检查

```bash
npm run lint
```

## 🔧 配置说明

### 路径别名

项目配置了 `@` 别名指向 `src` 目录：

```javascript
import Component from '@/components/Component.vue'
```

### Element Plus 按需导入

项目使用 `unplugin-vue-components` 和 `unplugin-auto-import` 实现 Element Plus 组件和 API 的自动按需导入，无需手动引入。

### Sass 样式

全局自动导入了主题变量和 Element Plus 定制样式：
- `@/styles/element/index.scss` - Element Plus 主题定制
- `@/styles/var.scss` - 全局变量

### API 基础配置

API 请求基础地址配置在 [src/utils/http.js:6](src/utils/http.js#L6)：

```javascript
baseURL: 'http://pcapi-xiaotuxian-front-devtest.itheima.net'
```

### 状态持久化

使用 `pinia-plugin-persistedstate` 插件实现 Pinia 状态持久化，用户信息和购物车数据会自动保存到 localStorage。

## 🎨 开发建议

### 推荐 IDE

- [VS Code](https://code.visualstudio.com/)
- [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar) 插件（需禁用 Vetur）
- [TypeScript Vue Plugin (Volar)](https://marketplace.visualstudio.com/items?itemName=Vue.vscode-typescript-vue-plugin)

### 代码规范

项目使用 ESLint 进行代码检查，配置了 Vue 3 规则。提交代码前请运行 `npm run lint` 确保代码符合规范。

## 📝 主要页面路由

| 路径 | 说明 |
|------|------|
| `/` | 首页 |
| `/login` | 登录页 |
| `/category/:id` | 商品分类页 |
| `/category/sub/:id` | 子分类页 |
| `/detail/:id` | 商品详情页 |
| `/cartlist` | 购物车页 |
| `/checkout` | 订单结算页 |
| `/pay` | 支付页 |
| `/paycallback` | 支付回调页 |
| `/member` | 会员中心 |
| `/member/order` | 我的订单 |

## 🔐 认证机制

项目使用 JWT Token 进行身份认证：
1. 登录成功后，Token 存储在 Pinia 状态中并持久化
2. Axios 请求拦截器自动在请求头添加 `Authorization: Bearer ${token}`
3. 响应拦截器统一处理错误信息

## 📄 许可证

本项目仅供学习交流使用

## 🤝 贡献

欢迎提交 Issue 和 Pull Request

---

Made with ❤️ using Vue 3 + Vite

