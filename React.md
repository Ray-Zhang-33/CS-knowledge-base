# React简介

使用原生Javascript构建网站的时，随着功能和页面变得复杂，代码逐渐增多，其编写难度和复杂程度迅速上升，代码变得冗长难以管理；若多人一起协作将雪上加霜。

React 是 Facebook 开发的一个用于构建用户界面（UI）的 JavaScript 库。允许使用声明式方法，编写独立的组件。这些组件会随着应用状态的变化自动反应（react）。

React既是一个NPM包，也是Javascript库，专注于UI渲染，不是一个完整框架。

与其他两大框架对比：

- Angular：框架
- Vue：渐进式框架→可库可框架

## 声明式渲染

相较于Javascript命令式（imperative）渲染，React采用声明式渲染（declarative）

- 只需描述 UI 应该是什么样子（基于当前 state），React 自动处理如何更新 DOM。
- 核心是通过 state 驱动：
    - 状态变化 → 组件重新执行 → 生成新 UI 描述 → React 接管渲染

## 虚拟DOM

虚拟 DOM（Virtual DOM） 是一个用 JavaScript 对象模拟真实 DOM 结构的轻量级树状数据结构，目的是为了减少真实DOM操作。

```html
<div id="app">
  <h1>Hello</h1>
  <p>Count: <span>0</span></p>
</div>
```

```jsx
{
  type: 'div',
  props: { id: 'app' },
  children: [
    { type: 'h1', props: null, children: ['Hello'] },
    {
      type: 'p',
      props: null,
      children: ['Count: ', { type: 'span', props: null, children: ['0'] }]
    }
  ]
}
```

浏览器的真实DOM在被修改时会触发重排重绘。使用虚拟DOM的优势在于：

- 操作 JS 对象比操作真实 DOM 快数百倍。
- 可以批量处理更新，避免频繁重排/重绘。
  - 跨平台（React Native 用同样的虚拟 DOM 思想渲染原生组件）。



## Diffing算法

在初始渲染的过程中，从根结点开始，递归执行所有函数组件，生成虚拟 DOM 树和Fiber 树，最后提交。

组件的state发生变化时，比较旧DOM树和新DOM树（仅对同层级的节点进行比较），计算出最小的DOM操作使得旧树变成新树。

- 类型比较
  - 不同类型的节点会被直接替换掉，包括它自己的子节点也会被丢弃。重新创建新的节点和子树。
  - 类型相同的但是属性发生变化的复用原DOM元素，仅更新属性
- 节点复用比较 (Key 机制)
  - key 是 React 用于在同级子节点列表中，稳定地标识同一类型组件身份的机制，以便在列表发生增删改序时，最大化地复用组件实例（保留 State）和 DOM 节点。
  - 常见场景是当元素顺序发生变化时，通过key来移动现有DOM而不是重新渲染



## Fiber架构

在 React 15 及之前，React 使用 **Stack Reconciler**（栈协调器），它的更新过程是**同步且递归**的：

- 当状态（State）或属性（Props）发生变化时，React 会立即开始重新渲染整个组件树。
- 这个过程是**不可中断**的。一旦开始，必须一口气完成所有组件的 Diff 和 DOM 更新。
- 使用递归遍历虚拟DOM树，无法中途停止。

这就导致在组件树非常庞大时，这个同步过程可能耗时几百毫秒甚至几秒。在此期间，浏览器的主线程被 React 占用，无法响应用户的点击、输入或动画，导致页面卡顿，用户体验极差。



React 16 版本引入的fiber架构将渲染任务拆分成可以中断，恢复和终止的小单元。使用链表遍历DOM树，可以在遍历一个节点后保存进度，稍后从断点恢复。



**双缓冲机制**

Fiber 架构维护了两棵树：

1. **Current Tree（当前树）**：代表屏幕上正在显示的 UI。
2. **WorkInProgress Tree（工作树）**：代表正在内存中构建的下一帧 UI。

更新流程：

- 当触发更新时，React 基于 Current Tree 克隆（或复用）节点构建 WorkInProgress Tree。
- 所有的 Diff 计算和副作用标记都在 WorkInProgress Tree 上进行。
- 一旦 WorkInProgress Tree 构建完成且没有更高优先级的任务插队，React 会瞬间将 Root 节点的指针指向 WorkInProgress Tree（提交阶段），屏幕瞬间更新。
  - 旧版更新方式也是构建新树然后替换，但是其一旦开始render不可打断，浏览器不能插队。

- 旧的 Current Tree 被丢弃（等待垃圾回收）。

这种机制保证了用户在渲染过程中永远看到的是完整的旧界面，不会出现“渲染了一半”的中间状态。



**两个工作阶段**

第一阶段：Render 阶段（协调阶段）

- **任务**：对比新旧 Virtual DOM，找出差异，生成副作用列表（Effect List）
- **特点**：**可中断、可异步**。
- **流程**：React 遍历 WorkInProgress Tree。每处理完一个 Fiber 节点，就会检查剩余时间。
  - 如果有时间，继续处理下一个节点。
  - 如果时间用完，暂停工作，将控制权交还浏览器（让浏览器处理输入、绘制等）。
  - 当浏览器空闲时，React 再回来继续执行。


第二阶段：Commit 阶段（提交阶段）

- **任务**：将 Render 阶段计算出的变更应用到真实 DOM 上，触发生命周期钩子（如 `componentDidMount`, `useEffect`）。
- **特点**：**同步、不可中断**。
- **原因**：DOM 操作必须是原子性的，否则用户会看到闪烁或不一致的 UI。
- **流程**：
  1. **Before Mutation**：读取 DOM 信息（如获取焦点位置）。
  2. **Mutation**：执行真实的 DOM 增删改操作。
  3. **Layout**：执行布局相关的生命周期和 `useLayoutEffect`。



**优先级调度（Scheduling）**

Fiber 架构引入了**优先级**的概念。不同的更新来源拥有不同的优先级：

- **最高优先级**：用户交互（点击、输入）。
- **高优先级**：网络请求回调、动画。
- **普通优先级**：数据获取后的常规渲染。
- **低优先级**：过渡效果（Transition）、后台数据预加载。

当高优先级任务到来时，React 可以打断当前正在进行的低优先级 Render 阶段。处理完后再回来继续之前的低优先级任务（或丢弃）。



# 生命周期

主要分为Mounting阶段，Updating阶段和Unmounting阶段。通过state的UI渲染发生在副作用执行之前。

挂载和卸载阶段一般发生在组件第一次被渲染到DOM中时和组件从DOM中被移除时。

## 类组件到Hooks的映射

在 React 16.8 之前，类组件通过不同的**生命周期方法**来处理副作用（比如 API 请求、订阅等）。而在 React 18/19 中，几乎只使用 `useEffect`。

可以把 `useEffect` 想象成一个“同步器”，它的作用是让组件的状态与外部系统保持同步。

| **传统类组件方法 (Class)** | **现代 Hooks 等价实现 (useEffect)**             | **发生时机 ⏰**                 |
| -------------------------- | ----------------------------------------------- | ------------------------------ |
| `componentDidMount`        | `useEffect(() => { ... }, [])`                  | **挂载**：组件第一次渲染后     |
| `componentDidUpdate`       | `useEffect(() => { ... }, [deps])`              | **更新**：依赖项 `deps` 变化后 |
| `componentWillUnmount`     | `useEffect(() => { return () => { ... } }, [])` | **卸载**：组件从屏幕消失前     |



## 组件的一生

React18/19中典型的生命周期示例，倒计时组件

```jsx
function Timer() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    // 1. 【挂载阶段】/【更新阶段开始】
    console.log("定时器启动！");
    const id = setInterval(() => {
      setCount(c => c + 1);
    }, 1000);

    // 2. 【卸载阶段】/【下一次更新前】
    return () => {
      console.log("清理定时器...");
      clearInterval(id);
    };
  }, []); // 注意这个空数组

  return <div>计数：{count}</div>;
}
```

生命周期流转：

1. **挂载**：渲染 HTML -> 执行 `useEffect` -> 启动定时器。
2. **更新**：虽然 `count` 在变，但因为依赖数组是 `[]`，`useEffect` **不会**重新运行。
3. **卸载**：用户跳到别的页面 -> 执行 `return` 里的清理函数 -> 定时器停止。



**更新阶段的行为顺序**

为说明更新阶段useffect的行为，如果上面的依赖数组 `[]` 改成了 `[count]`，控制台打印的顺序会变为先打印“清理定时器...”，再打印“定时器启动！”。

也就是说在更新阶段，当依赖项发生变化，useffect会**先执行旧的清理函数**，再执行新的 Effect。

在**开发模式 (Strict Mode)** 下，useEffect会被执行两次（挂载 -> 卸载 -> 挂载），是为了验证清理逻辑完善，强制开发者写好清理函数。

另外，当依赖数组有多个值时，只要数组中的**任何一个值**发生了变化，React 就会认为这个 Effect 与当前的组件状态不同步了。为了确保安全，React 会执行以下“重置”流程：

1. **清理**：运行上一次渲染留下的 Cleanup 函数（打印“取消之前的请求”）。
2. **重新同步**：运行新的 Effect 代码（打印“正在获取用户数据...”）。



# React基础

## 创建一个React app

```bash
npm create vite@latest my-first-app
```

经过一些框架和语言的选择，将会自动创建一个app文件夹包含以下结构：

```bash
➜   ls
/public   # Static assets go here. Served when the page is loaded.
/src      # // Your code goes here
index.html
/node_modules
package.json
package-lock.json    
eslint.config.js
vite.config.js
README.md 

➜   ls src
App.css # Example components CSS file.
App.jsx # An example component.
assets
index.css. # Global styles go here.
main.jsx. # React mounts here.

```

Vite 是当前主流趋势，React 官方文档也推荐使用 Vite。相较于Create React App (CRA)

```bash
npx create-react-app my-first-app
```

Vite速度更快、更轻量级、更灵活

## JSX

> 本质上是 **JavaScript 的语法扩展（syntax extension）**，不是新的语言
> 

允许在js文件中直接编写HTML-like的结构，但最终仍然是被编译器转换成普通js文件后才能被浏览器运行

JSX的标签语法比 HTML 更加严格。

- 必须闭合标签，如 `<br />`
    - 这点与H5标准不同，h5目前规定比无内容标签（如<img …>）闭合时可省略”/”，但是jsx里必须要加。
- html标签必须小写开头，而react组件必须大写开头
    - h5是大小写不敏感的，<Div>, <DIV>, <div>，浏览器都会正确解析为同一个标签。

## 组件语法

react组件是返回标签的 JavaScript 函数：

```jsx
function MyButton() {
  return (
    <button>我是一个按钮</button>
  );
}
```

**嵌套**

将上面的button嵌套到其他组件：

```jsx
export default function MyApp() {
  return (
    <div>
      <h1>欢迎来到我的应用</h1>
      <MyButton />
    </div>
  );
}
```

其中：

- 被嵌套的react组件必须以大写字母开头（html标签必须是小写）
- 不能返回多个标签。如需，用父级标签包裹（如div、空标签）
  
    ```jsx
    function AboutPage() {
      return (
        <>
          <h1>关于</h1>
          <p>你好。<br />最近怎么样？</p>
        </>
      );
    }
    ```
    

## HTML和JS的切换

上面在html标签内，使用html。在大括内可以使用javascript

```jsx
return (
  <h1>
    {user.name}  {/* js的数据 */}
  </h1>
);

{/* 表达式也可以 */}
alt={'Photo of ' + user.name}
```

注意{ }内放置的是表达式，不能放置语句如for和while循环

## 条件语句

React 没有特殊的条件语句语法，使用的就是普通的 JavaScript 代码。

```jsx
let content;
if (isLoggedIn) {
  content = <AdminPanel />;
} else {
  content = <LoginForm />;
}
return (
  <div>
    {content}
  </div>
);
```

Javascript的三元运算符和短路求值同样可用

```jsx
<div>
  {isLoggedIn ? (
    <AdminPanel />
  ) : (
    <LoginForm />
  )}
</div>

{/* 省略else分支 */}
<div>
  {isLoggedIn && <AdminPanel />}
</div>
```

## 循环和map函数

同样，For和while循环与原生js完全一致

不过React推荐使用Array.map() + key的方式渲染列表

```jsx
const products = [
  { title: '卷心菜', isFruit: false, id: 1 },
  { title: '大蒜', isFruit: false, id: 2 },
  { title: '苹果', isFruit: true, id: 3 },
];

export default function ShoppingList() {
  const listItems = products.map(product =>
    <li
      key={product.id}
      style={{
        color: product.isFruit ? 'magenta' : 'darkgreen'
      }}
    >
      {product.title}
    </li>
  );

  return (
    <ul>{listItems}</ul>
  );
}

```

# 在React中引入CSS

React 并没有规定如何添加 CSS 文件，最简单的方式是使用 HTML 的 [`<link>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Element/link) 标签。

如果使用了构建工具或框架，可根据文档使用不同方式。如下：

## inline-styles

JSX中的style是Javascript的**Object**

```jsx
import * as React from 'react';

	function App() {
		const date = new Date(Date.now());
		const style = { color: 'red' };  {/* Object as style */}
		
		return (
			<div style={style}>
				{date.toLocaleString()}
			</div>
		);
}

export default App;

{/* Or use inline style */}

import * as React from 'react';

	function App() {
		const date = new Date(Date.now());
		
		return (
			<div style={{ color: "red" }}>
				{date.toLocaleString()}
			</div>
		);
}

export default App;
```



## Gloal CSS

引入外部样式表：

```jsx
import * as React from 'react';
import "./App.css";

	function App() {
		const date = new Date(Date.now());
		
		return (
			<div className="App">
				{date.toLocaleString()}
			</div>
		);
}

export default App;
```

```css
/* ./App.css */

.App {
	max-width: 400px;
	text-align: center;
	margin: 8px;
	padding: 32px;
	border-radius: 4px;
	background-color: black;
	color: white;
	transition: transform 0.25s ease-in-out;
}
```

**Scope：**注意，外部样式表只要被引入了一个文件，那么其中的属性就是全局可用，所有文件可以调用。

所以这种方式是不推荐使用的，更推荐使用CSS modules、CSS in JS等



## CSS modules

CSS Modules 的思路是“**保留传统的 CSS，但让它具备私有作用域**”

在使用 CSS Modules 时，需要将 CSS 文件命名为 `*.module.css`即可。



## Styled component

Styled Components 是 CSS-in-JS 的一种具体实现（库），避免了传统CSS的全局污染，管理困难的问题。

**基础语法：标签模板字符串** 📝

Styled Components 使用 JavaScript 的**标签模板字符串**（Tagged Template Literals）来定义样式。它的基本结构是：

```jsx
import styled from 'styled-components';

const StyledElement = styled.元素标签名`
  属性: 值;
  属性: 值;
`;

// 使用
function App() {
  return <StyledElement>点击我</StyledElement>;
}
```

**示例**

```jsx
import styled from 'styled-components';

// 1. 定义样式组件
const StyledButton = styled.button`
  background-color: #007bff;
  color: white;
  padding: 10px 20px;
  border: none;
  border-radius: 5px;
  cursor: pointer;

  &:hover {
    background-color: #0056b3;
  }
`;

// 2. 像使用普通 React 组件一样使用它
function App() {
  return <StyledButton>点击我</StyledButton>;
}
```



## CSS in JS的其他实现

**emotion**

```jsx
import { css } from '@emotion/react';

// 对象语法 (Styled Components 原生不支持这种直接用法)
const buttonStyle = css({
  background: 'blue',
  color: 'white',
  padding: '10px'
});

<button css={buttonStyle}>Click</button>
```

**Vanilla Extract (零运行时 CSS-in-JS，写法像 TS 对象)**

```jsx
// button.css.ts
import { style } from '@vanilla-extract/css';

export const button = style({
  backgroundColor: 'blue',
  color: 'white',
  selectors: {
    '&:hover': { backgroundColor: 'darkblue' }
  }
});

// 在组件中
<button className={button}>Click</button>
```



# 响应事件

React 使用的是 合成事件系统（Synthetic Event System），它是对原生 DOM 事件的封装

- onClick 是 **React 的事件属性（prop）**，不是原生 DOM 属性。
- handleClick 是你传入的 **事件处理器函数（event handler）**。
- React 会在组件挂载时，**统一在 document 上绑定原生事件监听器**，然后通过事件委托（event delegation）分发到具体的合成事件。

通过在组件中声明 **事件处理** 函数来响应事件

```jsx
function MyButton() {
  function handleClick() {
    alert('You clicked me!');
  }

  return (
    <button onClick={handleClick}>
      点我
    </button>
  );
}
```

其代码形式类似于原生js中的事件处理器

虽然在js中，不推荐使用事件处理器而是使用事件监听器。但是在React中推荐上述事件处理器（event handler），不推荐手动使用事件监听器。

React事件处理器优点有：

- **自动事件委托**：所有点击事件都在 document 上监听，减少内存开销。
- **跨浏览器兼容**：合成事件抹平了浏览器差异。
- **自动清理**：组件卸载时自动移除事件（无需手动 removeEventListener）。
- **支持事件对象**：handleClick(e) 可以接收标准化的事件对象。

# Hooks

## useState

useState 是React最常用的一个Hook，用于在函数组件中添加和管理“状态”，状态就是组件“记住”的数据。

没有它，组件每次渲染时数据都会重置（就像普通JS变量）。

**基本语法**

```jsx
const [状态值, 更新函数] = React.useState(初始值);
```

- 返回一个**数组**：
    - 第一项：当前状态值（比如 seconds）。
    - 第二项：一个函数，用来更新状态（比如 setSeconds）。
- 调用更新函数（如 setSeconds(newValue)）会**触发组件重新渲染**，让UI显示新值。

**修改state**

React的state是不可修改变量（immutable），如果你直接修改原state变量，并传递给它，react会忽略。
所以更新state的很常用的方式是创建一个新的变量state：

```jsx
const [emails, setEmails] = usestate('J17@unsw.edu')

// 传递新值
const newEmails = [...emails, 'new@example.com'];
setEmails(newEmails);

// 解包语法
setEmails([...emails, newEmail]);
```



## useEffect

useEffect是react的另一个常用Hook，用于处理“**副作用**”（side effects）。

副作用就是“不是渲染UI的事”，比如：

- 设置定时器
- 调用API、监听事件、操作DOM

**基本语法**

```jsx
React.useEffect(() => {  
	*// 副作用代码（比如设置定时器）*  
	return () => { /* 可选：清理函数（比如清除定时器）*/ }
}, [依赖数组]);
```

- **第一个参数**：`setup`函数，里面放副作用代码。渲染后运行
    - **返回清理函数**（可选）：在下次运行前或组件卸载时调用（比如 clearInterval）。

- **第二个参数**：依赖数组
    - [ ]（空数组）：只在**组件初次渲染**时运行一次。
    - [someVar]：当someVar变化时运行。
    - 省略不写：每次渲染都运行（不推荐，常导致bug）。



## useContext

类似于全局变量的概念，可以在不同层级的子组件中读取context而不需要props层层传递

创建Context：

```jsx
const ThemeContext = createContext('light');  // light是初始值，在没有provider时的值
```

使用 Provider ：

```jsx
<ThemeContext.Provider value="dark">
  <DeepChildComponent />
</ThemeContext.Provider>
```

在任何层级子组件的顶部调用 `useContext` ：

```jsx
import { useContext } from 'react';

function MyComponent() {
  const theme = useContext(ThemeContext);
  // theme是传递的value的值
```

theme优先从最近的provider获取值，如果没有找到Provider，则使用初始值。



**useContext的性能问题**

当Provider的value变化时，**所有消费该Context的组件都会重新渲染**，无论它们是否真正使用了变化的部分。



## useMemo

useMemo 是 React 中的一个 性能优化钩子（Hook），用于缓存计算结果，避免在每次渲染时都重复执行昂贵的计算。它只会在依赖项发生变化时重新计算。

```jsx
const cachedValue = useMemo(calculateValue, dependencies)
```

- `calculateValue`：要缓存计算值的函数。
  - 它应该是一个没有任何参数的纯函数，并且可以返回任意类型

- `dependencies`：所有在 `calculateValue` 函数中使用的响应式变量组成的数组。



**返回值**

- 首次渲染时，React调用`calculateValue`计算返回值
- 后续渲染中，如果 `dependencies` 没有发生变化，React 将直接返回相同值。
- 否则，将会再次调用 `calculateValue` 并返回最新结果，然后缓存该结果以便下次重复使用。



## useCallback

如果变量是「函数」，且希望函数引用不随组件重渲染变化，用`useCallback`



## useRef

 `useRef`用于保存一个在组件整个生命周期内保持不变的可变引用， `ref.current`变化**不会触发重新渲染**。适合用于**持久化储存**非状态但需要跨渲染保留的值，比如储存定时器 ID、指向DOM元素和保存上一次的状态/props。

它和`useState`的区别在于，useRef是可变的，而useState不可变。

```jsx
const ref = useRef(initialValue)
```

- `initialValue`：ref 对象的 `current` 属性的初始值。可以是任意类型的值。这个参数在首次渲染后被忽略

- 除了初始化外不要在渲染期间写入或者读取 `ref.current`，否则会使组件行为变得不可预测。



## useLayoutEffect

`useEffect` 是异步执行的，当需要在DOM变更后，浏览器绘制前同步执行代码时用到`useLayoutEffect`。



## useReducer

场景: 当组件状态逻辑非常复杂（多个状态相互依赖、状态转换逻辑繁琐）时，`useState` 会让代码变得难以阅读。`useReducer` 借鉴了 Redux 的思想，将状态逻辑集中管理，更适合复杂表单或状态机。



# Props

组件的参数称之为props（property的缩写），类似于HTML属性

React 组件使用 *props* 来互相通信，它是**组件唯一的参数**

以下是预定义好的组件

```jsx
function Avatar() {
  return (
    <img
      className="avatar"
      src="https://i.imgur.com/1bX5QH6.jpg"
      alt="Lin Lanying"
      width={100}
      height={100}
    />
  );
}

export default function Profile() {
  return (
    <Avatar />
  );
}
```

## props传递

上述代码中，`Profile` 组件没有向它的子组件 `Avatar` 传递任何 props

现在通过profile进行一些props的传递：

```jsx
export default function Profile() {
  return (
    <Avatar
      person={{ name: 'Lin Lanying', imageId: '1bX5QH6' }}
      size={100}
    />
  );
}
```

在子组件中可以读取：

```jsx
function Avatar({ person, size }) {
  // 在这里 person 和 size 是可访问的
    return (
    <img
      className="avatar"
      src={getImageUrl(person)}
      alt={person.name}
      width={size}
      height={size}
    />
  );
}

// 或

function Avatar(props) {
  let person = props.person;
  let size = props.size;
  // ...
}

```

**使用 JSX 展开语法传递 props**

```jsx
function Profile(props) {
  return (
    <div className="card">
      <Avatar {...props} />
    </div>
  );
}

// 在组件定义中省以下获取的代码
function Profile({ person, size, isSepia, thickBorder }) {
  return (
    <div className="card">
      <Avatar
        person={person}
        size={size}
        isSepia={isSepia}
        thickBorder={thickBorder}
      />
    </div>
  );
}
```

在调用组件的代码中，加入展开语法会将 `Profile` 的所有 props 转发到 `Avatar`，而不列出每个名字
这个分散操作的本质是**浅拷贝**一份变量（数组之类），然后将其重组为新的数组（在更新state中常见这个应用）

**给定props默认值**

```jsx
function Avatar({ person, size = 100 }) {
  // ...
}
```

如果在调用Avatar组件时，没有给定size则使用默认值100；若传递了size的值，即使是`size={null}` 或 `size={0}` ，默认值也不再使用

# Routing

基于**React router dom**库的一个页面路由管理

React router有以下几个分支：

| 包名 | 说明 |
| --- | --- |
| **react-router** | 路由的核心逻辑（和平台无关，比如匹配路径、导航机制等）。不会直接操作浏览器。 |
| **react-router-dom** | 专门为“网页端 (DOM 环境)”封装的版本，**依赖于 react-router**，内部已经包含它。 |
| **react-router-native** | 专门为 React Native（移动端）准备的版本。 |

## React router dom示例

在App.jsx中

```jsx
import {BrowserRouter, Routes, Route} from 'react-router-dom';

function App() {
  return (
    <div>
	    <BrowserRouter>
	      <Routes>
	        <Route path='/' element={<LandingPage />} />
	        <Route path='/login' element={<LoginPage />} />
	        <Route path='/register' element={<RegisterPage />} />
	        <Route path='/hosted-listings' element={<HostedListingPage />} />
	        <Route path='/create-listing' element={<CreateListingPage />} />
	        <Route path='/edit-listing/:id' element={<EditListingPage />} />
	        <Route path='/listing-detail/:id' element={<ListingDetailPage />} />
	      </Routes>
      <BrowserRouter>
    </div>
  );
}
```

在Component中调用：

```jsx
import { useNavigate } from 'react-router-dom';

const navigate = useNavigate();
navigate('/hosted-listings');
```

需要使用a标签时，使用Link, NavLink标签来进行跳转：

```jsx
<Link to="/about">关于我们</Link>
<NavItem to="/">首页</NavItem>
```

NavLink自带高亮当前页面的功能，适合用在页面导航上。link适用于普通跳转