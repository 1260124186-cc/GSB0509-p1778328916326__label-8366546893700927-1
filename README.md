# Work Safety Huatong

基于 Vue 3 + Vite + Element Plus + TypeScript 的前端项目。

## 技术栈

- **框架**: Vue 3.5.x (Composition API, `<script setup>`)
- **构建工具**: Vite 6.x
- **UI 组件库**: Element Plus 2.9.x
- **语言**: TypeScript 5.x
- **包管理器**: yarn

## 快速开始

### 安装依赖

```bash
yarn install
```

### 启动开发服务器

```bash
npm run dev
```

访问 http://localhost:5173 查看应用。

### 构建生产版本

```bash
npm run build
```

### 预览生产构建

```bash
npm run preview
```

## 目录结构

```
work-safety-huatong/
├── public/                 # 静态资源
├── src/
│   ├── assets/            # 资源文件
│   │   └── styles/        # 样式文件
│   ├── components/        # 组件
│   ├── App.vue            # 根组件
│   ├── main.ts            # 入口文件
│   └── vite-env.d.ts      # 类型声明
├── .env.development       # 开发环境变量
├── .env.production        # 生产环境变量
├── index.html             # HTML 入口
├── package.json           # 项目配置
├── tsconfig.json          # TypeScript 配置
├── tsconfig.node.json     # Node TypeScript 配置
└── vite.config.ts         # Vite 配置
```

## Element Plus 引入方式

### 方案一：按需引入（推荐，当前配置）

项目已配置按需自动引入，使用 `unplugin-vue-components` 和 `unplugin-auto-import` 插件。

- 无需手动导入组件，直接在模板中使用即可
- 自动生成类型声明文件 (`auto-imports.d.ts`, `components.d.ts`)
- 打包体积更小，只包含使用到的组件

```vue
<template>
  <!-- 直接使用，无需导入 -->
  <el-button type="primary">按钮</el-button>
</template>
```

### 方案二：全局引入（备选）

如需全局引入所有组件，修改 `src/main.ts`：

```typescript
import { createApp } from "vue";
import ElementPlus from "element-plus";
import "element-plus/dist/index.css";
import zhCn from "element-plus/es/locale/lang/zh-cn";
import App from "./App.vue";

const app = createApp(App);

app.use(ElementPlus, {
  locale: zhCn,
});

app.mount("#app");
```

同时在 `package.json` 中可移除按需引入相关依赖：

- `unplugin-auto-import`
- `unplugin-vue-components`

## 环境变量

- `VITE_APP_TITLE` - 应用标题
- `VITE_APP_ENV` - 环境标识 (development/production)
- `VITE_APP_BASE_API` - API 基础路径

在代码中使用：

```typescript
const title = import.meta.env.VITE_APP_TITLE;
```

## 路径别名

已配置 `@` 指向 `src` 目录：

```typescript
import ExampleComponent from "@/components/ExampleComponent.vue";
```
