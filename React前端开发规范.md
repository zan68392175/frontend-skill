# React 前端开发规范文档

## 1. 技术栈规范

React 项目统一使用以下技术栈：

- 构建工具：Webpack
- 前端框架：React
- 路由管理：React Router
- 状态管理：Zustand 或 Redux Toolkit，按项目复杂度选择
- 服务端状态管理：可使用 TanStack Query
- UI 组件库：移动端建议 Ant Design Mobile，PC 端建议 Ant Design，或使用项目指定 React UI 组件库
- 样式处理：PostCSS
- 原子化 CSS：UnoCSS 或 Tailwind CSS 可按项目需要使用
- 代码规范：ESLint + React Hooks 规则

React 项目必须以 Webpack 作为构建工具，不使用 Vite。构建配置、环境变量、资源处理、样式转换和构建优化应集中维护，避免在业务代码中散落构建逻辑。

## 2. Webpack 构建规范

### 2.1 配置管理

Webpack 配置应集中维护，可根据项目复杂度选择单文件配置或分环境配置。

推荐结构：

```text
build/
  webpack.common.js
  webpack.dev.js
  webpack.prod.js
  paths.js
```

基础要求：

- 开发环境与生产环境配置应清晰区分
- 公共配置应抽离到 common 配置中复用
- 路径、别名、环境变量、构建输出目录应集中维护
- 不允许在页面或组件中硬编码构建相关路径

### 2.2 编译规则

React 项目应通过 Babel 处理 JSX 或 TSX。

推荐 loader：

- `babel-loader`：处理 JSX、TSX、现代 JavaScript 语法
- `css-loader`：处理 CSS 依赖
- `postcss-loader`：接入 PostCSS、px-to-rem、Autoprefixer
- `style-loader` 或 `MiniCssExtractPlugin.loader`：按环境处理样式注入或抽离

要求：

- JSX/TSX 编译规则必须统一配置，不允许业务模块自行绕过构建链路
- PostCSS 必须接入 Webpack 样式处理流程
- 生产环境样式建议抽离为独立 CSS 文件
- 构建产物应保持可追踪、可缓存、可部署

### 2.3 资源处理

图片、字体、媒体等静态资源应统一使用 Webpack asset modules 或项目约定的资源 loader。

要求：

- 图片资源应支持 hash 文件名输出
- 小体积资源可按配置内联
- 字体、图片、视频等资源输出目录应统一
- 不允许在业务代码中手写不稳定的构建产物路径

### 2.4 环境变量

环境变量应通过 Webpack 配置统一注入。

要求：

- 接口域名、构建模式、部署路径等配置应通过环境变量管理
- 不同环境的配置文件应清晰区分
- 不允许在业务代码中硬编码生产环境接口地址
- 敏感信息不得写入前端环境变量

### 2.5 构建命令

建议在 `package.json` 中维护统一命令：

```json
{
  "scripts": {
    "dev": "webpack serve --config build/webpack.dev.js",
    "build": "webpack --config build/webpack.prod.js",
    "lint": "eslint src --ext .js,.jsx,.ts,.tsx"
  }
}
```

具体命令以项目实际配置为准。

## 3. 样式开发规范

### 3.1 PostCSS

项目使用 PostCSS 作为样式处理和转换工具，统一处理单位转换、浏览器适配和样式兼容。

样式开发要求：

- 页面和组件样式优先使用 `className` 管理，避免大量内联样式
- 公共变量、公共 mixin、全局样式应统一放在样式基础目录中维护
- 页面级样式只处理当前页面布局和业务展示
- 组件级样式只处理组件内部结构，不应影响组件外部页面
- 禁止随意覆盖 UI 组件库全局样式；确需覆盖时，应使用明确作用域

### 3.2 双端单位转换

项目需要同时兼容 PC 端和移动端单位转换：

- PC 端设计稿基准宽度：`1920px`
- MO 端设计稿基准宽度：`750px`

单位转换应通过 PostCSS 插件统一配置，不允许在业务代码中手动混用多套换算逻辑。开发时样式中可以按设计稿标注使用 `px`，但项目运行后，`px` 必须自动转换为 `rem`。

要求：

- PC 端样式按 `1920px` 设计稿还原
- MO 端样式按 `750px` 设计稿还原
- 样式中的 `px` 单位必须经过 Webpack + PostCSS 转换链路
- 禁止手动混写一部分 `px`、一部分 `rem` 作为常规方案
- 如有特殊值不参与转换，必须通过配置或约定明确排除
- 双端页面应明确区分 PC 和 MO 样式入口，避免同一份样式中堆叠过多端差异
- 边框、图标尺寸、固定间距等不适合缩放的值，应通过配置忽略或使用统一工具类

### 3.3 原子化 CSS

项目可配置 UnoCSS 或 Tailwind CSS，根据团队习惯和页面复杂度选择使用。

使用要求：

- 原子化 CSS 适合处理常见布局、间距、字体、颜色、对齐等低复杂度样式
- 复杂业务组件、强语义模块、可复用组件仍建议使用语义化 `className`
- 不允许为了追求短写而牺牲可读性
- 同一模块内应保持写法一致，避免原子化类名、普通 class、内联样式混乱混用

### 3.4 设计稿还原要求

前端页面必须以设计稿为基准进行高保真还原，整体视觉还原度要求 `96%` 以上。

要求：

- 页面布局、尺寸比例、颜色、字号、字重、间距、圆角、边框、阴影、图片裁切方式等应尽可能与设计稿一致
- 根据设计稿生成的代码样式，应尽可能还原字号、颜色、底色、按钮状态、图标尺寸、文案层级和视觉细节
- 不允许随意改变设计稿中的信息层级、模块结构和交互位置
- 如遇到组件库默认样式与设计稿不一致，应进行局部定制
- 如 CSS 或组件库难以还原特殊视觉样式，应按设计稿执行切图或导出资源
- 双端页面都必须分别对照对应设计稿验收，不允许用一端视觉效果套用另一端
- 如设计稿存在不明确区域，必须先确认或在实现备注中说明

滚动控制要求：

- 不要出现不必要的滚动条，尤其是大屏页面不允许出现非业务需要的横向滚动条
- 页面出现滚动条前，应优先检查容器宽度、固定定位元素、绝对定位元素、表格/列表最小宽度、图片溢出和外边距叠加问题
- 全局布局应避免因为 `100vw`、超宽元素、未约束图片或错误定位方式导致页面溢出
- 列表、弹窗、抽屉、表格等局部区域如确需滚动，应保证滚动区域边界清晰，且不影响页面整体布局
- 提交前必须检查常见分辨率下是否存在多余滚动条，尤其是 `1920px` 大屏和主流移动端宽度

## 4. ESLint 与代码规范

项目以 ESLint 作为统一代码规范工具，并启用 React 与 React Hooks 相关规则。

建议启用：

- `eslint`
- `eslint-plugin-react`
- `eslint-plugin-react-hooks`
- `eslint-plugin-jsx-a11y`
- TypeScript 项目启用 `@typescript-eslint/eslint-plugin`

开发要求：

- 所有新增代码必须通过 ESLint 检查
- 禁止提交明显违反 ESLint 规则的代码
- 不允许随意关闭 ESLint 规则；如确需关闭，必须说明原因，并将禁用范围控制到最小
- 命名应语义清晰，避免无意义变量名
- 函数职责应单一，避免在一个函数中堆叠过多业务逻辑
- 页面、组件、hooks、工具函数应按职责拆分

建议在开发和提交前执行：

```bash
npm run lint
```

## 5. React 组件开发规范

### 5.1 组件类型

React 组件默认使用函数组件。

要求：

- 新增组件优先使用函数组件
- 不新增 class component，除非维护历史代码或特殊错误边界场景
- 组件名使用 PascalCase
- 文件名应与组件名或业务模块语义一致

### 5.2 组件职责

组件应按职责拆分为页面组件、业务组件和基础展示组件。

页面组件负责：

- 页面布局组织
- 数据请求协调
- 路由跳转
- loading、empty、error、success 状态判断
- 业务模块组合

业务组件负责：

- 接收页面层传入的数据
- 展示业务 UI
- 通过回调通知页面层用户行为

基础展示组件负责：

- 纯展示
- 通用 UI 能力
- 不直接发起业务接口请求

### 5.3 Props 与事件命名

Props 命名要求：

- 数据类 props 使用名词，例如 `items`、`detail`、`loading`
- 布尔值 props 使用 `is`、`has`、`can` 等前缀，例如 `isActive`、`hasError`、`canEdit`
- 回调类 props 使用 `on` 前缀，例如 `onSelect`、`onDownload`、`onClose`
- 不应传入过深、过大的对象结构给低层展示组件

### 5.4 组件渲染

要求：

- 避免在 JSX 中堆叠复杂业务逻辑
- 复杂条件判断应抽离为变量、函数或子组件
- 列表渲染必须提供稳定 `key`
- 不使用数组下标作为 key，除非列表完全静态且无重排
- 避免无意义的 Fragment 嵌套

## 6. Hooks 与业务逻辑管理

### 6.1 Hooks 使用规范

要求：

- Hooks 只能在函数组件或自定义 Hook 顶层调用
- 不允许在条件、循环、嵌套函数中调用 Hooks
- 自定义 Hook 命名必须以 `use` 开头
- 自定义 Hook 应聚焦单一业务能力或复用逻辑

### 6.2 useEffect 使用规范

`useEffect` 应用于处理副作用，不应滥用于派生状态。

适合放入 `useEffect` 的逻辑：

- 数据请求
- 事件监听注册和清理
- 订阅和取消订阅
- 与外部系统同步

不建议放入 `useEffect` 的逻辑：

- 可由 props 或 state 直接计算出的派生数据
- 单纯为了同步两个本地 state
- 可以在事件回调中直接完成的操作

### 6.3 useMemo 与 useCallback

不要默认滥用 `useMemo` 和 `useCallback`。

适合使用的场景：

- 计算成本较高且依赖明确
- 传给 memoized 子组件的稳定引用
- 需要稳定引用作为 Hook 依赖

不适合使用的场景：

- 简单字符串、数字、轻量数组转换
- 为了形式上“优化”而增加理解成本

### 6.4 自定义 Hooks

业务逻辑复杂或可复用时，应抽离为自定义 Hook。

推荐目录：

```text
src/
  hooks/
    useMaterialList.js
    useMaterialDetail.js
```

自定义 Hook 可负责：

- 接口请求
- 页面局部状态
- 复杂交互逻辑
- 数据适配和事件处理

展示组件不应直接承担复杂 Hook 逻辑。

## 7. 路由规范

项目使用 React Router 管理路由，并集中维护路由配置。

要求：

- 路由配置统一放在 `src/router/` 或项目约定目录
- 页面跳转必须使用 React Router，不允许散落手写 URL 拼接跳转逻辑
- 路由元信息如标题、权限、端类型、是否需要登录等，应统一维护
- 双端项目应在路由层或入口层根据设备类型展示 PC 或 MO 页面
- 路由参数和 query 参数解析应封装或集中处理，避免页面中重复散落逻辑

推荐结构：

```text
src/
  router/
    index.jsx
    routes.js
  pages/
    pc/
      material-list/
        index.jsx
    mobile/
      material-list/
        index.jsx
```

## 8. 状态管理规范

### 8.1 状态分类

React 项目状态应区分为：

- 组件本地状态
- 页面局部状态
- 跨页面客户端状态
- 服务端状态

### 8.2 本地状态

适合使用 `useState` 或 `useReducer`：

- 表单临时输入
- 弹窗开关
- 当前选中项
- 页面内临时 UI 状态

### 8.3 全局客户端状态

适合使用 Zustand 或 Redux Toolkit：

- 登录状态
- 用户信息
- 用户权限
- 全局配置
- 跨页面共享的业务状态

不建议放入全局状态：

- 单个组件内部临时状态
- 单个页面独享的表单状态
- 可直接由接口重新获取且不需要跨页面共享的数据

### 8.4 服务端状态

服务端状态可使用 TanStack Query 管理。

适合使用 TanStack Query 的场景：

- 列表查询
- 详情查询
- 缓存复用
- 请求重试
- 请求失效和刷新

要求：

- 服务端状态与客户端状态不要混用
- 接口请求仍应统一封装在 `services`
- 页面层或业务 Hook 负责调用 query，不应让展示组件直接请求接口

## 9. 接口请求与服务端状态规范

所有接口请求或复杂业务逻辑，需要在页面层、业务 Hook 或 `services` 中完成。

推荐结构：

```text
src/
  services/
    http.js
    material.js
  helpers/
    materialAdapter.js
  hooks/
    useMaterialList.js
```

要求：

- 接口请求统一封装，不能散落在多个展示组件中
- 页面层或业务 Hook 负责调用接口并处理状态
- 子组件只接收已经处理好的数据
- 请求 loading、错误状态、空状态应由页面层或业务 Hook 统一维护
- 数据格式化、映射、校验、转换类函数应优先沉淀到 `helpers` 或 `utils`
- 接口枚举、状态枚举、固定配置应放入 `constants`

示例职责划分：

```text
MaterialPage
  - useMaterialList()
  - handleFilterChange()
  - handleDownload()
  - 控制 MaterialFilter、MaterialList、MaterialPreview

MaterialList
  - 接收 items/loading/error
  - 渲染素材列表
  - 点击卡片时调用 onSelect(item)

MaterialPreview
  - 接收 visible/images/currentIndex
  - 展示预览
  - 关闭时调用 onClose()
```

## 10. 双端开发规范

如项目存在 PC 端和 MO 端双端需求，需要生成两份代码，不能强行用一套页面代码兼容所有端差异。

要求：

- 应根据设备类型显示 PC 端或 MO 端页面
- 设备判断逻辑应统一封装，不允许每个页面各自编写一套判断规则
- 默认可通过视口宽度、User Agent 或项目约定的端标识判断端类型
- PC 端和 MO 端页面结构差异明显时，应拆分为独立页面或独立入口
- 双端共用的业务逻辑、接口请求、数据处理、工具函数应抽离复用
- 双端共用的基础组件可以复用，但端差异较大的组件应拆成 PC 组件和 MO 组件
- 不建议在同一个组件中写大量 `isMobile` 或 `isPC` 分支
- 双端路由、入口、构建产物应按项目实际部署要求明确区分

推荐命名：

```text
src/
  pages/
    pc/
    mobile/
  components/
    pc/
    mobile/
    common/
```

## 11. 页面目录与模块化规范

### 11.1 页面目录

每个页面必须单独一个文件夹。

推荐结构：

```text
src/
  pages/
    pc/
      material-list/
        index.jsx
        useMaterialListPage.js
        style.css
    mobile/
      material-list/
        index.jsx
        useMaterialListPage.js
        style.css
```

要求：

- `index.jsx` 或 `index.tsx` 负责页面结构、组件组合和必要的模板绑定
- 页面逻辑优先放入页面 Hook 或 `hooks/` 目录
- 页面内复杂逻辑应继续拆到 hooks、services、utils、helpers 中
- 页面文件夹命名应语义清晰，优先使用业务含义命名
- PC 和 MO 双端页面应分别放在对应目录中

### 11.2 组件模块化

模块化内容必须单独提取为组件，避免页面文件过长、职责混乱。

拆分要求：

- 页面中的头部、筛选区、列表、卡片、弹窗、表单、操作栏等独立模块应拆成组件
- 可复用模块必须组件化
- 单个组件只负责自身展示和必要的交互回调
- 子组件不应直接控制其他子组件
- 子组件不应承担接口请求、复杂业务判断、跨模块状态控制

## 12. 链接与交互规范

所有可点击链接、跳转入口、按钮式链接必须加手势样式。

要求：

- 所有链接元素应设置 `cursor: pointer`
- 使用 UI 组件库按钮承载点击行为时，也需要确保交互态清晰
- 禁止让用户无法判断元素是否可点击
- 点击区域应足够明确，移动端需要保证可点击热区
- 禁用态元素不应展示手势，避免误导用户

示例：

```css
.link,
.clickable {
  cursor: pointer;
}

.is-disabled {
  cursor: not-allowed;
}
```

## 13. 列表、空态、错误态规范

遇到有列表展示的位置，必须提供完整状态展示。

列表至少覆盖：

- 加载中
- 空状态
- 错误状态
- 正常数据状态

要求：

- 空状态应给出明确文案
- 如业务允许，应提供重置筛选或重新加载入口
- 错误状态应提供重试入口
- 子组件可以展示空状态 UI，但空状态判断、接口错误和 loading 状态应由父组件、页面层或业务 Hook 统一维护
- 下载、提交、删除等操作应有处理中、成功、失败反馈

## 14. 开发检查清单

开发完成后需要自检：

- 是否使用 Webpack 作为 React 项目构建工具
- 是否通过 Webpack + PostCSS 完成 PC `1920px`、MO `750px` 的单位转换
- 样式中的 `px` 是否在运行后按规范自动转换为 `rem`
- 是否使用 React Router 统一管理路由
- 是否按项目复杂度选择 Zustand、Redux Toolkit 或 TanStack Query
- 是否通过 ESLint 和 React Hooks 规则检查
- 是否根据设备类型正确展示 PC 或 MO 端页面
- 双端需求是否已拆分为两份代码
- 页面视觉还原度是否达到设计稿 `96%` 以上
- 字号、颜色、底色、按钮、icon、slogan 等视觉细节是否尽可能还原设计稿
- 是否检查并消除了不必要的滚动条，尤其是大屏横向滚动条
- 每个页面是否单独一个文件夹，并按职责拆分页面结构和页面逻辑
- 特殊函数、公共方法、常量是否已统一提取
- 接口请求和复杂逻辑是否由页面层、业务 Hook 或 services 管理
- 子组件是否只负责展示和事件回调，没有直接控制其他子组件
- 有列表展示的位置是否包含空状态、加载状态、错误状态和正常状态
- 所有链接和可点击元素是否具备手势和明确交互态
- Webpack 构建配置、环境变量、资源处理是否集中维护
- 生产构建是否可正常完成
