1. mkdir web3-red-packet && cd web3-red-packet
2. npm init -y  # -y 表示使用默认配置，无需手动回答问题
3. 配置eslintrc
```json
// 这个 ESLint 配置文件针对使用 TypeScript 的 React 项目，集成了 Airbnb 规范、Prettier 格式化工具和 Jest 测试框架
{
  "extends": [ // "extends" 继承规则集
    "airbnb-typescript", // 继承 Airbnb 团队的 TypeScript 编码规范（最严格的规范之一，包含 React、JSX、导入等最佳实践）
    "plugin:react-hooks/recommended", // 启用 React Hooks 的推荐规则（如依赖项检查、只能在函数组件中使用等）
    "plugin:@typescript-eslint/recommended", // 启用 TypeScript 官方推荐的规则（如类型定义、避免 any 类型等）
    "plugin:jest/recommended", // 启用 Jest 测试框架的推荐规则（如测试命名规范、避免无效断言等）
    "prettier", // 关闭 ESLint 中与 Prettier 格式化冲突的规则（必须放在 Prettier 插件前)
    "plugin:prettier/recommended", // 将 Prettier 作为 ESLint 规则运行（格式化错误会被视为 ESLint 错误）
  ],
  "plugins": ["react", "@typescript-eslint", "jest", "import"], // "plugins" 启用插件  -"react"：提供 React 相关的语法检查（如 JSX 规范、组件生命周期等） -"@typescript-eslint"：提供 TypeScript 语法的解析和检查能力  -"jest"：提供 Jest 测试相关的规则支持 -"import"：检查导入语句的规范性（如路径正确性、循环依赖等）
  "parser": "@typescript-eslint/parser", // 指定 ESLint 的解析器为 TypeScript 专用解析器，用于正确解析 TypeScript 和 TSX 语法（默认解析器只能处理 JavaScript）。
  "env": { // "env" 环境配置 声明代码运行的环境，ESLint 会根据环境启用对应的全局变量：
    "browser": true, // 启用浏览器环境的全局变量（如 window、document）
    "es6": true, // 启用 ES6 语法特性（如 Promise、Set）
    "jest": true, // 启用 Jest 测试环境的全局变量（如 test、expect）
  },
  "parserOptions": { // 解析器选项
    "ecmaFeatures": {
      "jsx": true,
    },// 允许解析 JSX 语法（React 组件的核心语法）
    "ecmaVersion": 2018, // 指定支持的 ECMAScript 版本（2018 包含 async/await 等常用特性）
    "sourceType": "module", // 指定代码使用 ES 模块（import/export 语法）
    "project": "./tsconfig.eslint.json", // 指定 TypeScript 配置文件路径，用于 TypeScript 类型检查（需单独创建此文件，包含 ESLint 需要检查的文件范围）
  },
  "rules": { // 自定义规则 覆盖或补充继承的规则（值说明："off" 关闭规则、"warn" 警告不报错、"error" 报错且中断构建）：
    "@typescript-eslint/lines-between-class-members": "off", // 关闭 “类成员之间必须有空行” 的检查（Airbnb 默认要求，此处禁用）
    "@typescript-eslint/no-throw-literal": "off", // 关闭 “禁止抛出非 Error 类型的字面量”（如 throw 'error'），允许更灵活的抛出方式
    "import/extensions": [ // 配置导入时是否需要带文件扩展名：
      "error", // 违反时报错
      "ignorePackages", // 导入第三方包时忽略扩展名检查
      {
        "tsx": "always",
        "ts": "always",
      }, // 对 .tsx 和 .ts 文件强制要求带扩展名（如 import A from './A.tsx'）
    ],
  },
}

// 这个配置适合使用 TypeScript 的 React 项目，特点是：
// 基于严格的 Airbnb 规范，保证代码质量
// 集成 Prettier 实现自动格式化，避免格式争议
// 支持 React Hooks 和 Jest 测试的语法检查
// 可通过 rules 按需调整规则，平衡规范与项目实际需求
```
4. 配置eslintignore、tsconfig.eslint.json、tsconfig.json
```json
{
  "compilerOptions": { // 编译选项 这部分是 TypeScript 编译器的核心配置，控制代码的转译、类型检查等行为
    "target": "es5", // 指定编译后生成的 JavaScript 版本为 ES5，确保兼容性（可在老浏览器运行）。若项目只需要支持现代浏览器，可改为"es6"或更高。
    "lib": ["dom", "dom.iterable", "esnext"], // 指定代码运行时依赖的库文件："dom"：支持浏览器 DOM API（如window、document）;"dom.iterable"：支持 DOM 可迭代对象（如NodeList的forEach）;"esnext"：支持最新 ES 语法（如Promise、async/await）
    "allowJs": true, // 允许在 TypeScript 项目中引入 JavaScript 文件（便于逐步迁移 JS 项目到 TS）。
    "skipLibCheck": true, // 跳过对第三方库（如node_modules中的.d.ts类型定义文件）的类型检查，加快编译速度。
    "esModuleInterop": true, // 解决 ES 模块（import/export）和 CommonJS 模块（require/module.exports）的互操作性问题，允许用import导入 CommonJS 模块。
    "allowSyntheticDefaultImports": true, // 允许从没有默认导出的模块中 “合成” 一个默认导出（如import React from 'react'，即使 React 没有显式声明默认导出）。
    "strict": true, // 开启所有严格的类型检查选项（如noImplicitAny、strictNullChecks等），强制更严格的类型规范，减少潜在错误。
    "forceConsistentCasingInFileNames": true, // 强制文件名大小写一致（如禁止同时存在MyComponent.tsx和mycomponent.tsx），避免跨系统（如 Windows/Linux）的路径问题。
    "module": "esnext", // 指定生成的模块系统为 ESNext（支持动态import()等最新模块特性）。
    "moduleResolution": "node", // 使用 Node.js 的模块解析策略（按node_modules查找依赖），符合大多数前端项目的依赖查找习惯。
    "resolveJsonModule": true, // 允许导入 JSON 文件（如import config from './config.json'），并自动生成类型定义
    "isolatedModules": true, // 要求每个文件都是独立的模块（禁止依赖未被导入的全局变量），通常配合babel或swc等转译工具使用。
    "noEmit": true, // 只进行类型检查，不生成编译后的 JavaScript 文件（适用于使用 Webpack、Vite 等构建工具的项目，由构建工具负责转译）。
    "jsx": "react-jsx", // 指定 JSX 语法的处理方式：React 17+ 推荐使用"react-jsx"，无需手动导入React即可使用 JSX（自动转换为react/jsx-runtime调用）。旧版本 React 常用"react"，需要显式导入React。
    "rootDir": ".", // 指定项目的根目录（TypeScript 查找源文件的起始点），这里设置为当前目录（tsconfig.json所在目录）。
    "baseUrl": ".", // 设置模块解析的基础路径，配合paths使用时，作为路径别名的基准目录。
    "paths": { // 配置模块路径别名（简化导入语法）：例如"@/*": ["src/*"]表示可用import { utils } from '@/utils'替代import { utils } from './src/utils'
      "@/*": ["src/*"],
      "@layouts/*": ["src/layouts/*"],
      "@routes/*": ["src/routes/*"],
      "@pages/*": ["src/pages/*"],
      "@hooks/*": ["src/hooks/*"],
      "@utils/*": ["src/utils/*"],
      "@components/*": ["src/components/*"],
      "@abis/*": ["src/abis/*"],
      "@connections/*": ["src/connections/*"]
    }
  },

  "include": ["src", "tests"] // 包含文件 指定 TypeScript 需要检查的文件或目录："src"：检查src目录下的所有 TS/TSX 文件 "tests"：检查tests目录下的测试文件 默认不包含的文件（如node_modules）会被自动忽略。
}

```

5. 执行 ESLint 检查的常用命令

在项目根目录下，通过终端运行以下命令：

1）检查指定文件 / 目录
# 检查单个文件
npx eslint src/index.tsx

# 检查整个 src 目录
npx eslint src

# 检查多个目录
npx eslint src tests

2）自动修复可修复的错误
ESLint 可以自动修复一部分格式错误（如缩进、引号、分号等），使用 --fix 参数：
# 自动修复 src 目录下的可修复错误
npx eslint src --fix

3）在 package.json 中配置脚本（推荐）
为了简化命令，可以在 package.json 的 scripts 中添加快捷命令：
```json
{
  "scripts": {
    "lint": "eslint src tests",       // 检查指定目录
    "lint:fix": "eslint src tests --fix"  // 自动修复
  }
}
```
之后直接运行：
# 检查
npm run lint

# 自动修复
npm run lint:fix

6. 常见参数说明
--fix：自动修复可修复的规则错误（如格式问题）
--ext：指定要检查的文件扩展名（默认只检查 .js，TypeScript 项目需显式指定）：
npx eslint src --ext .ts,.tsx  # 检查 .ts 和 .tsx 文件
--quiet：只报告错误（忽略警告）
--format：指定输出格式（如 codeframe、json 等）

7. 集成到开发工具（可选）
为了更便捷，可以在 VS Code 等编辑器中安装 ESLint 插件，实现实时检查和自动修复：
安装 VS Code 插件：ESLint（作者：Microsoft）
在项目设置中开启自动修复（.vscode/settings.json）：
```json
{
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true  // 保存时自动修复 ESLint 错误
  }
}
```
eslint-plugin-jest@29.0.1 需要 @typescript-eslint/eslint-plugin@^8.0.0
eslint-config-airbnb-typescript@18.0.0 明确要求 @typescript-eslint/eslint-plugin 必须是 ^7.0.0 版本
检查项目依赖兼容性
推荐使用 npm ls 查看依赖树，确认各插件的兼容版本范围：

npm ls @typescript-eslint/eslint-plugin
npm ls eslint-plugin-jest

prettier：Prettier 格式化工具的核心包
eslint-config-prettier：提供 "prettier" 配置，用于关闭 ESLint 中与 Prettier 冲突的规则
安装完成后，ESLint 就能正常识别 "extends": ["prettier"] 这条配置了。如果你的配置中还有 "plugin:prettier/recommended"，还需要额外安装：

npm install --save-dev eslint-plugin-prettier

这会将 Prettier 作为 ESLint 插件运行，把格式化问题作为 ESLint 错误提示

8. 配置.swcrc
```json
{
  "$schema": "https://json.schemastore.org/swcrc", // 作用：指定 JSON Schema 地址，让 IDE（如 VS Code）能识别配置项并提供自动补全和校验。 无需修改，保持默认即可。
  "jsc": { // JavaScript Compiler 的缩写，核心编译配置
    "parser": { // / 语法解析器配置
      "syntax": "typescript",  // 解析的语法类型（支持 "ecmascript" 或 "typescript"）
      "tsx": true, // 是否启用 TSX 语法支持（React 的 JSX 扩展）
      "decorators": true, // 是否支持装饰器语法（如类装饰器、方法装饰器）
      "dynamicImport": true // 是否支持动态导入（`import()` 语法）
    },
    "transform": { // 代码转换配置（如 React、装饰器）
      "legacyDecorator": true, // 是否启用旧版装饰器语法（与 TypeScript 兼容）
      "decoratorMetadata": true, // 是否保留装饰器元数据（如反射 API 需要）
      "react": { // React/JSX 转换配置（核心）
        "runtime": "automatic", // JSX 运行时模式："automatic"（自动导入 react/jsx-runtime）或 "classic"（需要显式导入 React）
        "refresh": true, // 是否启用 React Fast Refresh（开发热更新）
        "development": false, // 是否为开发环境（影响错误提示和运行时行为）
        "pragma": "React.createElement", // 旧模式下 JSX 转换的函数（默认即可）
        "pragmaFrag": "React.Fragment" // 旧模式下 Fragment 转换的函数（默认即可）
      }
    },
    "target": "es2022", // 编译目标 ES 版本 指定编译后的代码兼容的 ES 版本（如 "es5"、"es2020"），版本越高，生成的代码越简洁（但兼容性越低）。根据项目目标浏览器调整，现代项目通常用 "es2020" 或更高
    "loose": true, // 是否启用 "loose" 模式（更宽松的转换，提升性能） 启用 "loose" 模式后，SWC 会生成更简洁但可能不完全符合 ES 规范的代码（如 class 转换为普通函数），提升编译速度和代码性能 权衡：性能提升 vs 严格规范兼容性，多数项目可启用
    "externalHelpers": true, // 是否使用外部 helper 函数（如 `Object.assign`）
    "keepClassNames": true // 是否保留类名（避免压缩时被重命名）
  },
  "module": {
    "type": "es6", // 模块类型（"es6" 即 ESM，"commonjs" 即 CJS）
    "strict": true, // 是否严格遵循 ESM 规范（如禁止 `require` 和 `import` 混用）
    "strictMode": true, // 是否强制启用严格模式（代码顶部自动添加 "use strict"）
    "lazy": true, // 是否支持懒加载模块（与 Webpack 等工具配合）
    "noInterop": false // 是否禁用默认导出的自动转换（保持与 Babel 兼容）
  },
  "minify": true, // 是否启用代码压缩（删除空格、缩短变量名等），生产环境建议启用，开发环境可关闭以提升构建速度。
  "sourceMaps": true, // 是否生成 SourceMap（方便调试，开发环境建议启用，生产环境可选）。
  "exclude": ["node_modules", ".git", "dist"] // 指定不需要编译的目录（如 node_modules 中的依赖通常已编译，无需重复处理）。
}

// 关键："runtime": "automatic" 是 React 17+ 推荐配置，无需在 JSX 文件中显式写 import React from 'react'。
// 前端项目通常用 "type": "es6"（配合 Webpack/Rollup 处理 ESM 模块）
// 适用场景
// 这个配置适合 React + TypeScript 项目，尤其是需要：
// 快速编译（SWC 比 Babel 快 10-100 倍）；
// 支持装饰器语法（如使用 NestJS、MobX 等）；
// 兼容 React 17+ 的 JSX 自动导入（无需显式导入 React）。
// 注意事项
// 配置中的 react.development: false 适合生产环境，开发环境建议改为 true（通过环境变量动态切换更佳）；
// loose: true 可能导致极少数兼容性问题，若项目依赖严格的 ES 规范，可设为 false；
// SWC 配置会覆盖 TypeScript 的 tsconfig.json 中与编译相关的选项（如 JSX 转换），需保持两者逻辑一致。
// 通过这个配置，SWC 能高效处理 TypeScript/TSX 代码，并与 React 生态完美配合。
```

9. npm install -D tailwindcss postcss
🚀 在 Tailwind v4 里该怎么用？
1. 配置文件

Tailwind v4 不再用 tailwind.config.js 和 postcss.config.js（除非你要做自定义）。
默认情况下，不需要 init 命令，也不需要配置文件，开箱即用。

如果你要自定义（比如主题色、插件），可以手动创建 tailwind.config.js：
```js
// tailwind.config.js
export default {
  content: ["./index.html", "./src/**/*.{js,ts,jsx,tsx}"],
  theme: {
    extend: {},
  },
  plugins: [],
}

```
2. 引入 Tailwind
在你的全局 CSS（例如 src/index.css）里加：
@import "tailwindcss";

⚠️ 注意：v4 不再分 base/components/utilities，只需要一个 @import "tailwindcss";。

3. PostCSS

Tailwind v4 内置了 PostCSS 处理，不需要手动写 postcss.config.js。
如果要加 autoprefixer 或其他插件，可以建一个 postcss.config.js：

export default {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
}
4. 用法
React/Vue/HTML 里直接用类名：

<div class="bg-blue-500 text-white p-4 rounded-lg shadow">
  Hello Tailwind v4!
</div>

✅ 总结：

你用的是 TailwindCSS v4，所以 没有 CLI，npx tailwindcss init -p 自然报错。

直接在 CSS 里 @import "tailwindcss"; 即可，不需要 init。

如果要自定义，就手动新建 tailwind.config.js。

10. npm i css-loader -D 
    npm i postcss-loader -D 

11. why-did-you-render

why-did-you-render 是一个 React 性能调试库，用来帮助开发者找出 不必要的组件重复渲染。

在 React 项目里，如果组件因为 props 或 state 的浅层比较不同而重复渲染，可能会拖慢性能。
这个库会在控制台打印出“为什么这个组件重新渲染了”，让你快速定位问题。

⚙️ 安装
npm install @welldone-software/why-did-you-render --save-dev

🛠️ 使用方法
1. 在入口文件里引入

在 src/main.jsx 或 src/index.tsx 里写：

import React from "react";

if (process.env.NODE_ENV === "development") {
  // 只在开发环境启用
  const whyDidYouRender = require("@welldone-software/why-did-you-render");
  whyDidYouRender(React, {
    trackAllPureComponents: true, // 追踪所有 React.memo 组件
  });
}

2. 给特定组件开启监控

如果你不想全局追踪，可以单独在组件里启用：

const MyComponent = (props) => {
  return <div>{props.text}</div>;
};

MyComponent.whyDidYouRender = true; // 👈 开启监控

export default React.memo(MyComponent);

🖥️ 控制台输出

当组件重新渲染时，控制台会显示类似：

[why-did-you-render] MyComponent
  Re-rendered because props changed:
    text (value did not change)


意思是：MyComponent 因为 props.text 的 引用变化 触发了重渲染，即使值没变。

🎯 典型使用场景

排查性能问题：页面卡顿时，快速定位哪些组件在频繁无效渲染。

优化 React.memo：有些组件用了 React.memo 但没效果，WDYR 会告诉你原因。

检查对象/函数引用：发现 props 里函数/对象没用 useCallback / useMemo 导致渲染。

✅ 总结：

@welldone-software/why-did-you-render 用来追踪 React 组件不必要的重复渲染。

安装 → 在入口文件配置 → 控制台查看原因。

最适合在开发阶段优化性能时使用。

### husky
🚀 Husky 是什么

作用：管理 Git hooks（钩子），在执行 git commit、git push 等操作前自动触发脚本。

常见场景：

提交前自动运行 ESLint / Prettier 检查，保证代码风格统一。

提交前运行 单元测试，防止破坏代码。

提交信息格式化（配合 commitlint
）。

⚙️ 安装

在项目里安装：

npm install husky --save-dev


初始化 Husky：

npx husky init


这会生成一个 .husky/ 文件夹，里面有一个 pre-commit 文件。

🛠️ 使用方法
1. 添加一个 pre-commit hook

比如让 eslint 在提交前自动检查：

npx husky add .husky/pre-commit "npm run lint"


生成的 .husky/pre-commit 文件会长这样：

#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

npm run lint


这样，每次执行 git commit 时，就会先跑 npm run lint。
如果检查失败，提交会被阻止。

2. 添加 commit-msg hook（校验提交信息）

配合 commitlint 使用：

npx husky add .husky/commit-msg "npx --no -- commitlint --edit $1"


这样提交时，如果 message 不符合规范（例如 feat: xxx、fix: yyy），会报错。

3. package.json 脚本

Husky 7+ 不再用 husky install 放在 postinstall 里，但你可以加上：

"scripts": {
  "prepare": "husky install"
}


这样别人拉代码后执行 npm install，husky 就会自动初始化。

🎯 典型工作流

pre-commit：跑 eslint --fix、prettier --write

commit-msg：跑 commitlint，保证 message 规范

pre-push：跑单元测试

✅ 总结：

Husky = 管理 Git hooks 的工具

常配合 lint-staged、commitlint 使用

好处：强制执行团队规范，避免低质量代码进入仓库

### Cypress

🚀 Cypress 是什么

Cypress 是一个 前端端到端测试（E2E）框架，主要用于测试 Web 应用。
它的特点：

在 真实浏览器环境里运行测试（Chrome、Edge、Electron 等）。

提供强大的 自动化 UI 测试能力，可以模拟用户点击、输入、跳转等操作。

自带可视化测试界面（你能看到测试如何一步步执行）。

适合做 E2E 测试（端到端）、组件测试、集成测试。

⚙️ 安装

在项目里安装：

npm install cypress --save-dev


第一次运行：

npx cypress open


会启动 Cypress 的测试界面，并自动生成 cypress/ 文件夹。

🛠️ 目录结构

运行 npx cypress open 后，项目里会有：

cypress/
  e2e/          # 端到端测试
  fixtures/     # 模拟数据
  support/      # 公共函数、hooks


测试文件写在 cypress/e2e/ 下，比如 spec.cy.js。

✍️ 写一个简单测试

创建 cypress/e2e/example.cy.js：

describe('我的第一个测试', () => {
  it('访问首页并检查标题', () => {
    cy.visit('http://localhost:5173') // 打开本地服务
    cy.contains('Hello World')        // 页面上包含文字
    cy.get('button').click()          // 点击按钮
    cy.url().should('include', '/next') // 断言跳转后的 url
  })
})


运行时，Cypress 会启动浏览器，自动执行这些步骤。

🎯 常见使用场景

登录流程：模拟输入账号密码，点击登录，验证跳转和状态。

表单验证：填写表单，点击提交，检查提示信息。

页面导航：点击菜单，检查是否正确跳转。

API mock：拦截请求并返回假数据，测试前端逻辑。

🔗 对比

Jest：更适合单元测试（测试函数、组件逻辑）。

Cypress：更适合端到端（真实用户行为、浏览器交互）。

实际项目里常常 Jest + React Testing Library 做单元测试，Cypress 做 E2E 测试。

✅ 总结：

Cypress = 浏览器里的前端自动化测试框架

特点：直观、可视化、模拟真实用户操作

适合：E2E 测试、集成测试、回归测试

### scripty
🚀 scripty 是什么

默认情况下我们在 package.json 里写 npm 脚本，比如：

"scripts": {
  "lint": "eslint .",
  "test": "jest",
  "build": "vite build"
}


当脚本越来越复杂时，package.json 会变得非常臃肿。

scripty 的作用就是：把这些脚本抽到单独的文件里管理，保持 package.json 干净整洁。
你可以直接写 Bash/Node 脚本，而不是塞进一行字符串。

⚙️ 安装
npm install --save-dev scripty

🛠️ 使用方法
1. 修改 package.json
"scripts": {
  "lint": "scripty",
  "build": "scripty",
  "test": "scripty"
}

2. 建立脚本目录

在项目根目录新建 scripts/ 文件夹：

scripts/
  lint.sh
  build.sh
  test.sh

3. 写具体脚本

例如 scripts/lint.sh：

#!/bin/sh
echo "Running ESLint..."
eslint .


scripts/build.sh：

#!/bin/sh
echo "Building project..."
vite build


scripts/test.sh：

#!/bin/sh
echo "Running tests..."
jest


别忘了给脚本加执行权限：

chmod +x scripts/*.sh

🎯 优点

package.json 更干净，只保留 "script": "scripty"。

脚本可以写成多行，逻辑更清晰。

支持按操作系统分开写（Linux/Mac/Windows 脚本）。

对团队协作友好，脚本可读性更高。

✅ 总结：

scripty = 用外部脚本文件来管理 npm scripts 的工具

适合脚本逻辑复杂、项目较大时使用

配合 lint-staged、husky 可以把脚本组织得很清晰

### Jest

🚀 Jest 是什么

Jest 是 Facebook 出品的 JavaScript 测试框架，广泛用于前端和 Node.js 项目。

特点：

开箱即用，不需要太多配置

支持 单元测试 (Unit Test)、集成测试 (Integration Test)

内置 断言库、mock 功能

能生成 代码覆盖率报告

兼容 React、Vue、Node.js 等环境

⚙️ 安装
npm install --save-dev jest


React + TypeScript 项目可能还需要：

npm install --save-dev ts-jest @types/jest

🛠️ 配置
1. 在 package.json 配置脚本
"scripts": {
  "test": "jest",
  "test:coverage": "jest --coverage"
}

2. Jest 配置文件（可选）

jest.config.js：

module.exports = {
  testEnvironment: "jsdom", // 浏览器环境（React/Vue 前端）
  moduleFileExtensions: ["js", "ts", "jsx", "tsx"],
  transform: {
    "^.+\\.(ts|tsx)$": "ts-jest"
  },
  setupFilesAfterEnv: ["<rootDir>/jest.setup.js"], // 可选，初始化配置
  collectCoverage: true, // 开启覆盖率
  coverageDirectory: "jest-coverage",
  coverageReporters: ["text", "lcov", "html"]
};

✍️ 写一个简单测试

假设有 sum.ts：

export function sum(a: number, b: number): number {
  return a + b;
}


创建 sum.test.ts：

import { sum } from "./sum";

test("sum of 1 + 2 should be 3", () => {
  expect(sum(1, 2)).toBe(3);
});


运行：

npm run test

🧩 Jest 核心概念
概念	说明
describe	测试套件，组织相关测试
test / it	单个测试用例
expect	断言函数
beforeAll / beforeEach	测试前初始化
afterAll / afterEach	测试后清理
jest.mock	模拟模块、函数或依赖
📈 进阶用法

测试 React 组件

import { render, screen } from "@testing-library/react";
import MyComponent from "./MyComponent";

test("renders Hello World", () => {
  render(<MyComponent />);
  expect(screen.getByText("Hello World")).toBeInTheDocument();
});


覆盖率报告

jest --coverage


会生成 coverage/ 文件夹，里面有 HTML 可视化报告。

与 jest-stare 配合
在 package.json：

"test": "jest --collectCoverage --reporters default jest-stare"


jest-stare 会生成漂亮的 HTML 测试报告。

✅ 总结：

Jest = JavaScript 测试框架

用途：单元测试 + 集成测试 + 覆盖率分析

配合 React Testing Library / jest-stare 可以做 UI 测试和生成可视化报告

### jest.config.js 不是必须的

Jest 默认有一套 内置配置，很多小型或简单项目完全可以直接用 package.json 的 scripts 运行 Jest。

情况 1：不需要 jest.config.js

直接在 package.json 里写：

"scripts": {
  "test": "jest"
}


然后创建测试文件（如 sum.test.js 或 sum.test.ts），命名规则遵循 Jest 默认规则即可：

文件名包含 .test.js、.spec.js

或放在 __tests__/ 文件夹里

运行：

npm run test


Jest 会自动找到测试文件并执行。

情况 2：需要 jest.config.js

只有在你需要自定义行为时才需要，比如：

TypeScript 支持（用 ts-jest 转译）

React / jsdom 环境

自定义测试目录

代码覆盖率目录 / 格式

集成其他 reporter（如 jest-stare）

示例：

module.exports = {
  testEnvironment: "jsdom",
  moduleFileExtensions: ["js", "ts", "jsx", "tsx"],
  transform: { "^.+\\.(ts|tsx)$": "ts-jest" },
  collectCoverage: true,
  coverageDirectory: "jest-coverage",
};

✅ 总结

小项目 / Node 项目：可以不用 jest.config.js，直接运行 Jest。

TypeScript / React / 定制化需求：建议加 jest.config.js，方便管理和扩展。

### Jest 的报告工具 jest-stare
配置项解释
"jest-stare": {
  "coverageLink": "../jest-coverage/lcov-report/index.html",
  "resultDir": "docs/jest-stare"
}

coverageLink

指定测试报告里 “代码覆盖率” 链接跳转到哪里。

这里写的是 ../jest-coverage/lcov-report/index.html，说明你用 Jest 的覆盖率输出到了 jest-coverage/lcov-report/，那 jest-stare 报告会提供一个按钮，点击就能跳转到覆盖率报告。

resultDir

jest-stare 报告生成的目录。

这里是 docs/jest-stare，也就是说每次运行测试后，会在 docs/jest-stare/ 下生成一个 index.html 报告文件。

你可以直接用浏览器打开这个 index.html 来查看结果，也可以托管在 GitHub Pages 上（因为 docs/ 常用作 Pages 目录）。

运行方式

安装依赖：

npm install --save-dev jest-stare


在 jest.config.js 里加：

reporters: [
  "default",
  ["jest-stare", {
    "resultDir": "docs/jest-stare",
    "coverageLink": "../jest-coverage/lcov-report/index.html"
  }]
]


跑测试：

npm run test -- --coverage


这会生成两份报告：

docs/jest-stare/index.html → 测试结果报告

jest-coverage/lcov-report/index.html → 覆盖率报告

✅ 总结：

resultDir → jest-stare HTML 报告存放位置

coverageLink → 报告里“覆盖率”按钮跳转的目标页面

### setupTests.ts

在 Jest 里，setupTests.ts（或者叫 setupTests.js）其实就是一个 测试环境初始化文件。

它的作用是：
在 每个测试文件执行前，Jest 会先运行 setupTests.ts，帮你做一些全局配置或者 mock。

📌 常见用途

引入测试库的扩展

// setupTests.ts
import '@testing-library/jest-dom'; 


👉 这样你在测试里就能写：

expect(element).toBeInTheDocument();
expect(element).toHaveTextContent('hello');


全局 Mock

// mock fetch 或 localStorage
global.fetch = jest.fn();


配置测试工具

import { configure } from '@testing-library/react';
configure({ testIdAttribute: 'data-test-id' });


避免每个测试文件都重复写 setup 逻辑
👉 比如 mock console.error、设置全局变量等。

📖 官方配置方式

在 jest.config.js 里：

module.exports = {
  setupFilesAfterEnv: ['<rootDir>/tests/setupTests.ts'],
};


这样 Jest 在跑任何 *.spec.ts 或 *.test.ts 文件之前，都会先加载这个脚本。

✅ 总结

setupTests.ts 不是必须的，但项目大了就很常用。

如果你不需要全局初始化，可以直接删掉配置；

如果需要全局引入 jest-dom、msw（Mock Service Worker）、或者 Mock API，就放到这里。

### Selenium WebDriver

🚀 Selenium WebDriver 是什么

Selenium WebDriver 是一个 浏览器自动化框架，可以控制浏览器模拟用户操作。

支持多种浏览器：

Chrome（chromedriver）

Firefox（geckodriver）

Edge、Safari 等

主要用途：

端到端 (E2E) 测试

UI 自动化

爬虫/自动化脚本

与 Selenium IDE 不同，WebDriver 是 编程接口，可以用 JavaScript、Python、Java 等语言编写自动化脚本。

⚙️ 安装（Node.js）
npm install selenium-webdriver


如果使用 Firefox，还需要安装 GeckoDriver；Chrome 则需要 Chromedriver。

🛠️ 使用示例（Node.js + Firefox）
const { Builder, By, until } = require('selenium-webdriver');
const firefox = require('selenium-webdriver/firefox');

(async function example() {
  // 启动 Firefox 浏览器
  let driver = await new Builder().forBrowser('firefox').build();

  try {
    // 打开网页
    await driver.get('https://example.com');

    // 获取页面元素
    let heading = await driver.findElement(By.css('h1')).getText();
    console.log('Heading:', heading);

    // 点击按钮
    await driver.findElement(By.id('submit')).click();

    // 等待某个元素出现
    await driver.wait(until.elementLocated(By.id('result')), 5000);

  } finally {
    // 关闭浏览器
    await driver.quit();
  }
})();

🔑 核心概念
概念	说明
Builder()	构建 WebDriver 实例，选择浏览器和驱动
driver.get(url)	打开网页
driver.findElement(By...)	查找元素
By.css, By.id, By.name	查找策略
driver.wait()	等待某个条件满足
driver.quit()	关闭浏览器
💡 高级用法

无头浏览器

let options = new firefox.Options().headless();
let driver = new Builder().forBrowser('firefox').setFirefoxOptions(options).build();


处理输入

await driver.findElement(By.name('username')).sendKeys('myUser');


获取属性 / 文本

let text = await driver.findElement(By.css('p')).getText();
let value = await driver.findElement(By.id('input')).getAttribute('value');


捕获截图

await driver.takeScreenshot().then(data => require('fs').writeFileSync('screenshot.png', data, 'base64'));

🔗 Selenium + GeckoDriver / ChromeDriver 流程

Selenium WebDriver 脚本

调用对应浏览器的 Driver（geckodriver/chromedriver）

Driver 控制浏览器操作

返回执行结果给 WebDriver

✅ 总结：

Selenium WebDriver = 编程接口版浏览器自动化工具

核心作用 = 模拟用户操作，实现 E2E 测试或自动化脚本

配套工具 = GeckoDriver（Firefox）、ChromeDriver（Chrome）、EdgeDriver 等

语言支持 = JavaScript、Python、Java、C# 等




### chmod -R a+x scripts 是一个 Linux/Unix 系统下的命令，用于修改文件或目录的权限：
chmod：是 “change mode” 的缩写，作用是改变文件或目录的访问权限。
-R：表示 “recursive（递归）”，即对 scripts 目录及其下所有的子目录、文件都应用后续的权限变更。
a+x：
a 代表 “all”（所有用户），包括文件 / 目录的所有者、所属组用户，以及其他用户。
+x 表示 “添加执行权限（execute permission）”。
整体来说，这条命令的目的是给 scripts 目录及其内部所有内容，赋予所有用户 “可执行” 的权限，通常用于让脚本（如 .sh 等可执行脚本文件）能被系统或用户执行。