## 背景

第一个Javascript版本是网景公司为其Navigator打造的，仅耗时10天完成，当时对于JS的愿景也与现在的实际应用完全不同。早期的JS有很多粗糙的设计（rough edges），语言特性不完善。

2008年，道格拉斯·克罗克福德出版了《Javascript: The Good Parts》，详细阐述了我们应当使用的JavaScript特性以及应当摒弃的部分。大多数符合惯用风格的JavaScript代码都可以追溯到这本书。克罗克福德本人不仅是这本书的作者，还是最早、最有影响力的 JS linter——**JSLint** 的创造者（早于书的出版，约 2002 年推出）。书中阐述的"好部分/坏部分"原则，正是 JSLint 默认规则背后的设计哲学。

Linting 工具则把这套标准**自动化、程序化**，在开发者写出"坏部分"代码时直接给出报错或警告，不再依赖每个人手动记住规则。



## linting的概念

**lint**这个词最早来自 C 语言的静态分析工具 `lint`（1978年，贝尔实验室），意思是"把代码里的棉绒（细小杂质）挑出来"——一种形象的比喻，指清理代码中琐碎但有害的问题。

linting是一种**静态代码分析**，它不是编译器，不会尝试编译你的代码。这意味着代码**不需要被执行**，linter 只是"读"代码的文本/语法结构来发现问题，这也是它能在开发早期（甚至保存文件的瞬间）就给出反馈的原因



### linting的演进脉络

- JSLint（Crockford，早期，规则固定、不可配置）
- JSHint（社区分支，规则可配置，更灵活）
- **ESLint**（现在的行业标准，插件化、规则可完全自定义）

ESlint是**插件化、可配置**的——不像 JSLint 那样规则写死，可以按团队/项目自定义规则集



### linting的规则

linting主要处理的两个方面是：

- 潜在错误：代码中大概率是 bug 的写法，即使语法合法（如未定义变量、重复的 case、无用的比较等）
- 最佳实践与风格统一：不是错误，但违反团队约定或惯用法（如命名规范、缩进、引号统一）



**配置文件的通用结构**

```javascript
rules: {
  "规则名": "级别",                    // 简单写法，无需额外配置
  "规则名": ["级别", 配置项1, 配置项2], // 数组写法，第一项永远是级别（off/warn/error），后面是该规则专属的配置对象或参数
}
```

ESLint 规则有三个级别：

| 级别  | 值   | 效果                                       |
| ----- | ---- | ------------------------------------------ |
| off   | 0    | 不检查                                     |
| warn  | 1    | 提示，不阻断流程                           |
| error | 2    | 报错，命令返回非零退出码，可阻断 commit/CI |



### 常见的检查规则

**缩进空格数** — `indent`

```javascript
// 不规范：混用缩进
function foo() {
    return 1;
  }

// 规范：统一 2 个空格
function foo() {
  return 1;
}
```

```javascript
// eslint.config.js 配置
rules: {
  indent: ["error", 2], // 2 表示缩进为 2 个空格，也可以传 "tab" 表示用 tab
}
```



**命名规则** - 以驼峰为例

```javascript
// 会被标记
let user_name = "Tom";
function get_data() {}

// 规范写法
let userName = "Tom";
function getData() {}
```

```javascript
// eslint.config.js 配置
rules: {
  camelcase: ["error", { properties: "always" }],
  // properties: "always" 表示对象属性也强制驼峰命名
  // 设为 "never" 则只检查变量名，不检查对象属性
}
```



**无法触及的代码** — `no-unreachable`

经常发生在return之后的代码

```javascript
function foo() {
  return 1;
  console.log("这行代码永远不会执行"); // no-unreachable 报错
}
```

```javascript
// eslint.config.js 配置
rules: {
  "no-unreachable": "error",
  // 这条规则通常没有额外配置项，直接开关即可
}
```



**var 的使用** — `no-var`

```javascript
// var 是函数作用域，容易导致变量"逃逸"
if (true) {
  var x = 1;
}
console.log(x); // 1，符合直觉但容易出 bug

// 推荐 let/const，块级作用域
if (true) {
  let x = 1;
}
console.log(x); // 报错，x 不存在，行为更符合预期
```

```javascript
// eslint.config.js 配置
rules: {
  "no-var": "error",
  // 配合 prefer-const 一起使用效果更好
  "prefer-const": "error",
}
```



**未定义或在定义前使用的变量** — `no-undef` / `no-use-before-define`

```javascript
// no-undef：变量根本没声明
console.log(foo); // foo is not defined

// no-use-before-define：声明了但用在前面（TDZ）
console.log(bar); // Cannot access 'bar' before initialization
let bar = 1;
```

```javascript
// eslint.config.js 配置
rules: {
  "no-undef": "error",
  "no-use-before-define": ["error", { 
    functions: false, // 函数声明允许提升，不检查（因为函数声明本身会被提升）
    classes: true,    // class 声明不允许提前使用
    variables: true,  // 变量不允许提前使用
  }],
}
```



**未使用的变量和函数** — `no-unused-vars`

类似 Rust 的未使用变量警告

```javascript
function add(a, b) {
  let result = a + b;
  let unused = "永远用不到"; // no-unused-vars 报错
  return result;
}
```

```javascript
// eslint.config.js 配置
rules: {
  "no-unused-vars": ["error", { 
    argsIgnorePattern: "^_",           // 参数以 _ 开头则忽略
    caughtErrorsIgnorePattern: "^_",   // catch 的错误变量以 _ 开头则忽略
    vars: "all",        // 检查所有变量（包括未使用的顶层变量）
    args: "after-used", // 只检查最后一个未使用参数之后的部分
  }],
}
```

`argsIgnorePattern`/`caughtErrorsIgnorePattern` 意味着——只要参数或 catch 的错误变量以 `_` 开头，即使未使用也不报错。常用用于占位变量或不需要处理的变量。例如：

```javascript
// 函数只需要第二个参数，第一个占位不用
array.map((_, index) => index);

// catch 到的 error 不需要处理，仅用于占位
try {
  doSomething();
} catch (_err) {
  // 忽略错误
}
```



## ESlint文件示例

```javascript
// eslint.config.js
import js from "@eslint/js";
import react from "eslint-plugin-react";
import reactHooks from "eslint-plugin-react-hooks";
import reactRefresh from "eslint-plugin-react-refresh";
import globals from "globals";

export default [
  { ignores: ["dist", "src/__test__", "**/*config.js"] },  // 排除不需要检查的文件/目录
  {
    files: ["**/*.{js,jsx,ts,tsx}"],
    languageOptions: {  
      // 告诉 ESLint 代码用使用的语法环境（比如允许 JSX、ES 版本、模块类型 sourceType: "module"）
      // linter 需要先"理解"写的是什么语法，才能去检查规则
      ecmaVersion: 2020,
      globals: globals.browser,
      parserOptions: {
        ecmaVersion: "latest",
        ecmaFeatures: { jsx: true },
        sourceType: "module",
      },
    },
    settings: { react: { version: "detect" } },
    plugins: {  // ESLint 本身只提供基础的 JS 规则（@eslint/js），针对特定框架/场景的规则需要装插件才有
      react,
      "react-hooks": reactHooks,
      "react-refresh": reactRefresh,
    },
    rules: {
      ...js.configs.recommended.rules,  // 继承一整套预设规则集,再在下方针对个别规则做覆盖
      ...react.configs.recommended.rules,  // 继承react的规则集
      ...react.configs["jsx-runtime"].rules,
      ...reactHooks.configs.recommended.rules,
      "react-hooks/exhaustive-deps": "off",
      "no-unused-vars": ["error", { 
        "argsIgnorePattern": "^_",
        "caughtErrorsIgnorePattern": "^_"
      }],
      "react/jsx-no-target-blank": ["error", { enforceDynamicLinks: "always" }],
      "react-refresh/only-export-components": [
        "error",
        { allowConstantExport: true },
      ],
      "react/no-unstable-nested-components": ["error", { allowAsProps: true }],
      "prefer-arrow-callback": [
        "error",
        {
          allowNamedFunctions: true,
        },
      ],
      "react/jsx-one-expression-per-line": "off",
      indent: ["error", 2],
      "react/prop-types": "off",
    },
  },
];
```

**特别注意：**

- 第一条规则`ignores`是规则集中独立的第一个对象，没有 files、rules 等字段。这不是随意的写法——在 ESLint 新版的 flat config，即eslint.config.js 这种格式的配置里，一个只包含 ignores 字段、不包含其他字段的配置对象，会被当作全局忽略规则，作用于整个配置文件，而不是某个特定的规则集。如果把 ignores 写在下方包含 files/rules 的对象里，含义就变成"只在检查这些文件时忽略某些子集"，是不同的作用域。

- `files: ["\**/\*.{js,jsx,ts,tsx}"]` 这个字段决定了下面这整个配置对象（`languageOptions`、`plugins`、`rules` 等）**只对哪些文件生效**。flat config 的核心设计思路是"配置是按文件匹配模式分块的"，可以给不同类型的文件（比如 `.ts` 和 `.test.js`）分别写不同的配置块，而不是像旧版 `.eslintrc` 那样全局一份规则套所有文件。这也是新旧配置格式（`.eslintrc` vs `eslint.config.js`）一个本质区别。

- `settings: { react: { version: "detect" } }`既不是规则，也不是插件，而是**给插件传递的额外上下文信息**。`react` 插件里有些规则的行为依赖 React 版本（如新版 JSX transform 不需要显式 `import React`）。`"detect"` 表示让插件自动检测项目里安装的 React 版本，而不是写死版本号。这是 `settings` 字段的典型用途——**传递插件需要但又不属于"规则开关"的配置项**。
- 整个配置导出的是一个**数组**，每一项是一个独立的配置对象。这也是 flat config 命名的由来——多个配置对象是"扁平"并列的，最终会按顺序合并（后面的会覆盖前面同名的配置），不像旧版需要通过 `extends` 做继承链。这个数组结构本身也值得作为一个知识点提一下，因为它直接体现了"flat"这个词的含义。



Last updated: 25/07/2026
