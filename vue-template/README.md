# Vue 3 项目模板

一个干净的 Vue 3 + Vite 项目模板，使用 pnpm 作为包管理器。

## 技术栈

- ⚡️ Vite 7.x - 下一代前端构建工具
- 🖖 Vue 3 - 渐进式 JavaScript 框架
- 📦 pnpm - 快速、节省磁盘空间的包管理器
- 🗂 vue-router - 官方路由管理器（已安装，未配置）
- 🍍 pinia - Vue 的状态管理库（已安装，未配置）
- 🎨 ESLint - 代码质量检查
- 💅 Prettier - 代码格式化

## 项目结构

```
src/
├── components/     # 公共组件
├── views/          # 页面视图
├── router/         # 路由配置
├── stores/         # Pinia 状态管理
├── utils/          # 工具函数
├── assets/         # 静态资源
├── styles/         # 全局样式
├── App.vue         # 根组件
└── main.js         # 入口文件
```

## 开始使用

### 安装依赖

```bash
pnpm install
```

### 启动开发服务器

```bash
pnpm dev
```

开发服务器将运行在 http://localhost:3000/

### 构建生产版本

```bash
pnpm build
```

### 预览生产构建

```bash
pnpm preview
```

### 代码检查

```bash
pnpm lint
```

### 代码格式化

```bash
pnpm format
```

## 功能配置

### 路径别名

已配置 `@` 作为 `src` 目录的别名，可以这样使用：

```js
import MyComponent from '@/components/MyComponent.vue'
```

### 代理配置

在 `vite.config.js` 中已提供代理配置模板，根据需要取消注释并修改：

```js
server: {
  proxy: {
    '/api': {
      target: 'http://localhost:8080',
      changeOrigin: true,
      rewrite: (path) => path.replace(/^\/api/, '')
    }
  }
}
```

## 后续开发步骤

### 1. 配置 Vue Router

在 `src/router/` 目录下创建路由配置：

```js
// src/router/index.js
import { createRouter, createWebHistory } from 'vue-router'

const routes = [
  // 在这里定义你的路由
]

const router = createRouter({
  history: createWebHistory(),
  routes
})

export default router
```

然后在 `src/main.js` 中引入：

```js
import router from './router'
app.use(router)
```

### 2. 配置 Pinia

在 `src/stores/` 目录下创建状态管理：

```js
// src/stores/counter.js
import { defineStore } from 'pinia'

export const useCounterStore = defineStore('counter', {
  state: () => ({ count: 0 }),
  actions: {
    increment() {
      this.count++
    }
  }
})
```

然后在 `src/main.js` 中引入：

```js
import { createPinia } from 'pinia'
app.use(createPinia())
```

### 3. 添加全局样式

在 `src/styles/` 目录下创建样式文件，并在 `main.js` 中引入：

```js
import './styles/main.css'
```

### 4. 创建页面和组件

- 在 `src/views/` 目录下创建页面组件
- 在 `src/components/` 目录下创建可复用组件

## 注意事项

- 本模板是一个干净的起始模板，仅包含基础配置
- vue-router 和 pinia 已安装但未配置，请根据项目需求进行配置
- ESLint 和 Prettier 已配置基础规则，可根据团队规范调整

## License

MIT
