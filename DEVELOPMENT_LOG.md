# 项目搭建思考轨迹

## 1. 需求分析

### 用户需求
在 `work-safety-huatong` 文件夹下搭建一个前端项目，具体要求：

**核心技术栈**
- 框架：Vue 3（Composition API，`<script setup>` 语法）
- 构建工具：Vite（≥5.0）
- UI 组件库：Element Plus
- 语言：TypeScript
- 包管理器：yarn

**配置要求**
- 标准 Vite + Vue3 项目结构
- Element Plus 按需引入（推荐）+ 全局引入备选方案
- Vite 配置：热更新、路径别名（`@` -> `src`）、环境变量
- 包含 Element Plus 组件使用示例

## 2. 环境检查

### 检查结果
```
Node.js: v22.18.0 ✓
yarn: 1.22.22 ✓
工作目录: /Users/syefeng/Desktop/works-6849/ (空目录)
```

## 3. 方案设计

### 3.1 是否需要路由和状态管理？
**决策**: 用户选择仅基础配置，不集成 Vue Router 和 Pinia。

### 3.2 目录结构设计
```
work-safety-huatong/
├── public/
├── src/
│   ├── assets/styles/main.scss
│   ├── components/ExampleComponents.vue
│   ├── App.vue
│   ├── main.ts
│   └── vite-env.d.ts
├── .env.development
├── .env.production
├── .gitignore
├── index.html
├── package.json
├── tsconfig.json
├── tsconfig.node.json
├── vite.config.ts
└── README.md
```

### 3.3 依赖版本选择
选用最新稳定版本：
- vue: ^3.5.13
- vite: ^6.0.7 (超出用户要求的 5.0)
- element-plus: ^2.9.1
- typescript: ~5.7.3
- @vitejs/plugin-vue: ^5.2.1

**Element Plus 按需引入插件**:
- unplugin-auto-import: ^0.18.6
- unplugin-vue-components: ^0.27.5

## 4. 实施过程

### 4.1 创建目录结构
```bash
mkdir -p work-safety-huatong/{public,src/{assets/styles,components}}
```

### 4.2 创建配置文件

#### package.json
- 定义项目名称、版本、脚本命令
- 配置 dependencies 和 devDependencies
- 使用 `"type": "module"` 支持 ES 模块

#### vite.config.ts
```typescript
- 配置 vue() 插件
- 配置 AutoImport 和 Components 插件实现 Element Plus 按需引入
- 配置路径别名: '@' -> 'src'
- 配置开发服务器: port 5173, 自动打开浏览器, HMR 支持
```

#### tsconfig.json
- 目标: ES2020
- 模块解析: bundler
- 严格模式: 开启
- 路径映射: `@/*` -> `src/*`

#### tsconfig.node.json
- 用于 vite.config.ts 的 TypeScript 配置
- 需要 `composite: true` 和 `types: ["node"]`

### 4.3 创建入口文件

#### index.html
- 设置语言为中文 `lang="zh-CN"`
- 挂载点 `<div id="app"></div>`
- 引入 `/src/main.ts`

#### src/main.ts
- 创建 Vue 应用实例
- 导入全局样式
- 挂载到 DOM

### 4.4 创建 Vue 组件

#### App.vue
- 使用 `<script setup lang="ts">`
- 引入示例组件
- 包含基础页面布局

#### ExampleComponents.vue
包含三类 Element Plus 组件示例：
1. **按钮示例**: 不同类型、朴素、圆角、图标、加载、禁用
2. **表格示例**: 带条纹、边框、操作列
3. **表单示例**: 输入框、选择器、日期选择、开关、复选框、文本域

### 4.5 创建其他配置文件

#### 环境变量
- `.env.development`: 开发环境配置
- `.env.production`: 生产环境配置
- 变量前缀: `VITE_APP_`

#### .gitignore
- 忽略 node_modules、dist、日志文件
- 忽略编辑器配置
- 忽略自动生成的类型声明文件

#### README.md
- 项目介绍和技术栈说明
- 快速开始命令
- 目录结构说明
- Element Plus 两种引入方式说明
- 环境变量和路径别名使用说明

## 5. 问题排查与修复

### 5.1 TypeScript 编译错误
**问题**:
```
vite.config.ts(3,25): error TS2307: Cannot find module 'path'
vite.config.ts(24,20): error TS2304: Cannot find name '__dirname'
tsconfig.json(31,18): error TS6306: Referenced project must have "composite": true
```

**原因分析**:
1. 缺少 `@types/node` 类型声明
2. `tsconfig.node.json` 缺少 `composite: true` 配置
3. `noEmit: true` 与 composite 模式冲突

**解决方案**:
1. 添加依赖: `@types/node: ^22.10.5`
2. 修改 `tsconfig.node.json`:
   - 添加 `"composite": true`
   - 添加 `"types": ["node"]`
   - 将 `"noEmit": true` 改为 `"emitDeclarationOnly": true`

## 6. 验证结果

### 6.1 依赖安装
```
yarn install v1.22.22
Done in 77.73s. ✓
```

### 6.2 生产构建
```
$ vue-tsc -b && vite build
vite v6.4.1 building for production...
✓ 1466 modules transformed.
dist/index.html                   0.47 kB │ gzip:   0.31 kB
dist/assets/index-CeHXe-dn.css  115.83 kB │ gzip:  15.87 kB
dist/assets/index-CAZMMTn9.js   479.00 kB │ gzip: 160.06 kB
✓ built in 10.86s ✓
```

### 6.3 自动生成的文件
- `src/auto-imports.d.ts` - API 自动导入类型声明
- `src/components.d.ts` - 组件自动导入类型声明
- `dist/` - 生产构建输出

## 7. 项目交付物清单

| 文件 | 用途 |
|------|------|
| package.json | 项目配置和依赖管理 |
| vite.config.ts | Vite 构建配置 |
| tsconfig.json | TypeScript 主配置 |
| tsconfig.node.json | Node 环境 TS 配置 |
| index.html | HTML 入口 |
| src/main.ts | 应用入口 |
| src/App.vue | 根组件 |
| src/vite-env.d.ts | Vite 类型声明 |
| src/components/ExampleComponents.vue | Element Plus 示例 |
| src/assets/styles/main.scss | 全局样式 |
| .env.development | 开发环境变量 |
| .env.production | 生产环境变量 |
| .gitignore | Git 忽略配置 |
| README.md | 项目文档 |

## 8. 使用说明

```bash
# 进入项目目录
cd /Users/syefeng/Desktop/works-6849/work-safety-huatong

# 安装依赖
yarn install

# 启动开发服务器
yarn dev

# 构建生产版本
yarn build

# 预览生产构建
yarn preview
```
