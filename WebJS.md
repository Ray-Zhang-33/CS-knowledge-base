# DOM

Document Object Model，文档对象模型。是一个[跨平台](https://en.wikipedia.org/wiki/Cross-platform)[[ 2 ]](https://en.wikipedia.org/wiki/Document_Object_Model#cite_note-:0-2)且[独立于语言的](https://en.wikipedia.org/wiki/Language-independent_specification) [API](https://en.wikipedia.org/wiki/API)，它将[HTML](https://en.wikipedia.org/wiki/HTML)或[XML](https://en.wikipedia.org/wiki/XML)文档视为[树状结构](https://en.wikipedia.org/wiki/Tree_structure)，其中每个[节点](https://en.wikipedia.org/wiki/Node_(computer_science))都是一个代表文档一部分的[对象](https://en.wikipedia.org/wiki/Object_(computer_science))。

DOM 用逻辑树来表示文档。树的每个分支都以一个节点结尾，每个节点都包含对象。

**DOM数据类型**

- Document
    - The type of the document object. Represents the root of the entire DOM.
- Element
    - A node in the DOM tree. Objects of this type implement an interface that allows interacting with the document.
- NodeList
    - An array of elements, like the kind that is returned by the method.

### 读取DOM元素

```jsx
// 1
// Returns an html element with the given id
document.getElementById(id);

// Returns a DOM HTMLCollection of all matches
document.getElementsByTagName(name);
document.getElementsByClassName(classname);

//2
// Returns the first Element that matches the selector
document.querySelector(query);

// 查找全部匹配元素
document.querySelectorAll(query);

// 在元素上调用
sidebar.querySelector('.button');
```

`document.getElementByxx` 通过单一节点获取元素

`document.querySelector` 可以使用任何有效的**CSS选择器**或取元素

- 通过 ID: `#myId`
- 通过类: `.myClass`
- 通过标签: `div`
- 通过属性: `[type="text"]`
- 复杂的组合:

更推荐使用`document.querySelector` 

P.S. 在**只通过ID查找**这一个特定场景下，`getElementById()` 在性能上**略微优于**`querySelector(‘#id’)`因为它的逻辑非常简单直接。

### 写入DOM元素

```jsx
// Create a new div element
let element = document.createElement("div");

// Create a new text node
let textNode = document.createTextNode("Some text");

// Adding and removing elements
element.appendChild(textNode);
element.removeChild(textNode);

// Making changes to attributes
button.setAttribute("disabled", "");
```

### 改变DOM元素的样式

```jsx
// Changing element.style
element.style.left = "50px"; // Note: don't forget units!

// Adding 5px to the left value
let newLeft = parseInt(element.style.left, 10) + 5 + "px";
element.style.left = newLeft;

element.style.backgroundColor = "red"; // Note: camelCase
```

注意只能修改内联样式表中的属性，外部样式表不行。（也许在tailwind CSS中有用）

### 获取DOM元素的计算样式

```jsx
// Getting computed style
let computedStyle = window.getComputedStyle(element, null);
let bgColor = computedStyle.getPropertyValue("background-color");
```

`window.getComputedStyle()` 返回一个元素**最终计算后的所有CSS属性值**，无论这个样式是通过什么方式设置的。

也就是说他得到的是实际的样式值

### 改变元素的CSS选择器

```jsx
// Changing element.classList
element.classList.add("class");
element.classList.remove("class");

// 切换：如果有就删除，没有就添加
element.classList.toggle("class");

// 是否包含
element.classList.contains("class"); // returns boolean if class exists on element
```

### 滚动状态的设定

```jsx
// Get the current scroll position of the page
console.log(window.scrollX);  // 水平滚动位置
console.log(window.scrollY);  // 垂直滚动位置

// Scroll to a position on the page:
window.scrollTo({
    top: 100,           // 垂直滚动到100px
    left: 0,            // 水平滚动到0px
    behavior: "smooth"  // 平滑滚动效果
});
```

# 事件

事件是发生在你正在编程的系统中的事情——当事件发生时，系统产生（或“触发”）某种信号，并提供一种机制，当事件发生时，可以自动采取某种行动（即运行一些代码）。

### 事件处理器

在谈论事件处理器之前先提一下内联的事件处理器（**不推荐使用）**：

```html
<input
	value="Click me"
	onclick="alert('Clicked!')"
	type="button"
>
```

现在来看事件处理器（不推荐使用）：

```jsx
let element = document.getElementById('btn');

element.onclick = () => {
	alert('Button was clicked!');
};
```

他有很多限制和不足，比如说不支持多个处理函数，重复的处理器会覆盖上一个，只能在冒泡阶段等。不过优势是兼容所有浏览器

仅推荐在简单原型开发、学习演示和极其简单的页面交互时使用

### 事件监听器

**EventTarget.addEventListener()**

语法：

```html
addEventListener(type, listener);
addEventListener(type, listener, options);
addEventListener(type, listener, useCapture);
```

- [`type`](https://developer.mozilla.org/zh-CN/docs/Web/API/EventTarget/addEventListener#type)
    - 表示监听[事件类型](https://developer.mozilla.org/zh-CN/docs/Web/API/Document_Object_Model/Events)的大小写敏感的字符串。
- [`listener`](https://developer.mozilla.org/zh-CN/docs/Web/API/EventTarget/addEventListener#listener)
    - 事件监听器可以被指定为回调函数或一个对象。当所监听的事件类型触发时，会接收到一个事件通知（实现了 [`Event`](https://developer.mozilla.org/zh-CN/docs/Web/API/Event) 接口的对象）对象。`listener` 必须是一个实现了 [`EventListener`](https://developer.mozilla.org/zh-CN/docs/Web/API/EventTarget/addEventListener) 接口的对象，或者是一个[函数](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Guide/Functions)。
- [`options` 可选](https://developer.mozilla.org/zh-CN/docs/Web/API/EventTarget/addEventListener#options)
    - [`capture`](https://developer.mozilla.org/zh-CN/docs/Web/API/EventTarget/addEventListener#capture) ：一个布尔值，表示 `listener` 会在该类型的事件捕获阶段传播到该 `EventTarget` 时触发。
- [`useCapture` 可选](https://developer.mozilla.org/zh-CN/docs/Web/API/EventTarget/addEventListener#usecapture)

[**在单个事件上添加多个监听器**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/Events#%E5%9C%A8%E5%8D%95%E4%B8%AA%E4%BA%8B%E4%BB%B6%E4%B8%8A%E6%B7%BB%E5%8A%A0%E5%A4%9A%E4%B8%AA%E7%9B%91%E5%90%AC%E5%99%A8)

通过对 [`addEventListener()`](https://developer.mozilla.org/zh-CN/docs/Web/API/EventTarget/addEventListener) 的多次调用，每次提供不同的处理器，你可以为一个事件设置多个处理器：

```jsx
myElement.addEventListener("click", functionA);
myElement.addEventListener("click", functionB);
```

当点击按钮时，所有处理器函数都会运行。

[**移除监听器**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/Events#%E7%A7%BB%E9%99%A4%E7%9B%91%E5%90%AC%E5%99%A8)

你可以使用 [`removeEventListener()`](https://developer.mozilla.org/zh-CN/docs/Web/API/EventTarget/removeEventListener) 方法删除事件处理器

```jsx
btn.removeEventListener("click", changeBackground);
```

事件处理器也可以通过传递 [`AbortSignal`](https://developer.mozilla.org/zh-CN/docs/Web/API/AbortSignal) 到 [`addEventListener()`](https://developer.mozilla.org/zh-CN/docs/Web/API/EventTarget/addEventListener)，然后在拥有 `AbortSignal` 的控制器上调用[`abort()`](https://developer.mozilla.org/zh-CN/docs/Web/API/AbortController/abort)，从而删除事件处理器。例如，要添加一个可以使用 `AbortSignal` 来删除的事件处理器，可以这样做：

```jsx
const controller = new AbortController();

btn.addEventListener("click",
  () => {
    const rndCol = `rgb(${random(255)}, ${random(255)}, ${random(255)})`;
    document.body.style.backgroundColor = rndCol;
  },
  { signal: controller.signal } // 向该处理器传递 AbortSignal
);

```

然后可以像这样删除上面代码创建的事件处理器：

```jsx
controller.abort(); // 移除任何/所有与该控制器相关的事件处理器
```

对于简单的小程序，清理旧的、未使用的事件处理器是没有必要的，但对于更大的、更复杂的程序，它可以提高效率。另外，删除事件处理器的能力允许你让同一个按钮在不同的情况下执行不同的动作：你所要做的就是添加或删除处理程序。

### 事件对象

事件处理函数内部，你可能会看到一个固定指定名称的参数，例如 `event`、`evt` 或 `e`。这被称为**事件对象**，它被自动传递给事件处理函数，以提供额外的功能和信息。

```jsx
const btn = document.querySelector("button");

function random(number) {
  return Math.floor(Math.random() * (number + 1));
}

function bgChange(e) {
  const rndCol = `rgb(${random(255)}, ${random(255)}, ${random(255)})`;
  e.target.style.backgroundColor = rndCol;
  console.log(e);
}

btn.addEventListener("click", bgChange);
```

在函数中包括一个事件对象 `e`，并在函数中设置背景颜色样式在 `e.target` 上——它指的是按钮本身。事件对象 `e` 的 `target` 属性始终是事件刚刚发生的元素的引用。所以在这个例子中，我们在按钮上设置一个随机的背景颜色，而不是页面。

[**事件对象的额外属性**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/Events#%E4%BA%8B%E4%BB%B6%E5%AF%B9%E8%B1%A1%E7%9A%84%E9%A2%9D%E5%A4%96%E5%B1%9E%E6%80%A7)

大多数事件对象都有一套标准的属性和方法，参阅 [`Event`](https://developer.mozilla.org/zh-CN/docs/Web/API/Event) 获得完整的列表

一些事件对象添加了与该特定类型的事件相关的额外属性。例如，[`keydown`](https://developer.mozilla.org/zh-CN/docs/Web/API/Element/keydown_event) 事件在用户按下一个键时发生。它的事件对象是 [`KeyboardEvent`](https://developer.mozilla.org/zh-CN/docs/Web/API/KeyboardEvent)，它是一个专门的 `Event` 对象，有一个 `key` 属性，告诉你哪个键被按下：

```jsx
const textBox = document.querySelector("#textBox");
const output = document.querySelector("#output");
textBox.addEventListener("keydown", (event) => {
  output.textContent = `You pressed "${event.key}".`;
});
```

### 阻止默认行为

在事件对象上调用 [`preventDefault()`](https://developer.mozilla.org/zh-CN/docs/Web/API/Event/preventDefault) 函数

比如阻止button的默认提交功能

```jsx
const form = document.querySelector("form");
const fname = document.getElementById("fname");
const lname = document.getElementById("lname");
const para = document.querySelector("p");

form.addEventListener("submit", (e) => {
  if (fname.value === "" || lname.value === "") {
    e.preventDefault();
    para.textContent = "You need to fill in both names!";
  }
});
```

### 事件冒泡

事件从被点击的最里面的元素**冒泡**而出，依次触发每个层级上的监听

```html
<body>
  <div id="container">
    <button>点我！</button>
  </div>
  <pre id="output"></pre>
</body>
```

```jsx
const output = document.querySelector("#output");
function handleClick(e) {
  output.textContent += `你在 ${e.currentTarget.tagName} 元素上进行了点击\n`;
}

const container = document.querySelector("#container");
const button = document.querySelector("button");

document.body.addEventListener("click", handleClick);
container.addEventListener("click", handleClick);
button.addEventListener("click", handleClick);
```

结果：

```jsx
你在 BUTTON 元素上进行了点击
你在 DIV 元素上进行了点击
你在 BODY 元素上进行了点击
```

**阻止事件冒泡**

[`Event`](https://developer.mozilla.org/zh-CN/docs/Web/API/Event) 对象有一个可用的函数，叫做 [`stopPropagation()`](https://developer.mozilla.org/zh-CN/docs/Web/API/Event/stopPropagation)，当在一个事件处理器中调用时，可以防止事件向任何其他元素传递。

```jsx
const btn = document.querySelector("button");
const box = document.querySelector("div");
const video = document.querySelector("video");

btn.addEventListener("click", () => box.classList.remove("hidden"));

video.addEventListener("click", (event) => {
  event.stopPropagation();
  video.play();
});

box.addEventListener("click", () => box.classList.add("hidden"));
```

### 事件捕获

是事件冒泡的相反顺序，事件的触发先在*最小嵌套*元素上发生，然后在连续更多的嵌套元素上发生，直到达到目标。具体来说就是容器或嵌套内有事件发生时，最具有监听器的最外层元素的监听器先被触发。

事件捕获默认是禁用的，你需要在 `addEventListener()` 的 `capture` 选项中启用它。

```html
<body>
  <div id="container">
    <button>点我！</button>
  </div>
  <pre id="output"></pre>
</body>
```

```jsx
const output = document.querySelector("#output");
function handleClick(e) {
  output.textContent += `你在 ${e.currentTarget.tagName} 元素上进行了点击\n`;
}

const container = document.querySelector("#container");
const button = document.querySelector("button");

document.body.addEventListener("click", handleClick, { capture: true });
container.addEventListener("click", handleClick, { capture: true });
button.addEventListener("click", handleClick);
```

```jsx
你在 BODY 元素上进行了点击
你在 DIV 元素上进行了点击
你在 BUTTON 元素上进行了点击
```

为什么要同时使用捕获和冒泡功能？在过去的坏日子里，当浏览器的交叉兼容性远不如现在时，Netscape 只使用事件捕捉，而 Internet Explorer 只使用事件冒泡。当 W3C 决定尝试将行为标准化并达成共识时，他们最终确定了这个包括这两种行为的系统，这也是现代浏览器所实现的。

默认情况下，几乎所有的事件处理程序都是在冒泡阶段注册的，这在大多数情况下更有意义。

### 事件委托

是事件冒泡的的一种实用高效的事件处理模式。

核心思想是：**不在每个子元素上单独绑定事件监听器，而是在它们的共同父元素上绑定一个监听器，通过判断事件的目标元素来处理不同子元素的事件**。

例子：页面被分为 16 个区域，我们想在用户点击每个区域时将其设置为随机颜色

```html
<div id="container">
  <div class="tile"></div>
  <div class="tile"></div>
  <div class="tile"></div>
  <div class="tile"></div>
  <div class="tile"></div>
  <div class="tile"></div>
  <div class="tile"></div>
  <div class="tile"></div>
  <div class="tile"></div>
  <div class="tile"></div>
  <div class="tile"></div>
  <div class="tile"></div>
  <div class="tile"></div>
  <div class="tile"></div>
  <div class="tile"></div>
  <div class="tile"></div>
</div>
```

```css
.tile {
  height: 100px;
  width: 25%;
  float: left;
}
```

```jsx
function random(number) {
  return Math.floor(Math.random() * number);
}

function bgChange() {
  const rndCol = `rgb(${random(255)}, ${random(255)}, ${random(255)})`;
  return rndCol;
}

const container = document.querySelector("#container");

container.addEventListener("click", (event) => {
  event.target.style.backgroundColor = bgChange();
});
```

在这个例子中，我们使用 `event.target` 来获取事件的目标元素（也就是内层嵌套的发生事件的元素即.title）

可以使用 `event.currentTarget`来访问处理这个事件的元素（在这个例子中是容器即#container）

# 表单

一个基础的表单包含以下三个部分：

- 一个 [`<form>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/form) 元素，用于包裹表单的所有内容。所有包含在 `<form></form>` 标签内的表单控件都属于同一个表单，它们的数据会在表单提交时一起发送。
- 一对或多对 [`<label>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/label) 元素与表单控件元素（通常是 [`<input>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/input) 元素，但也有其他类型，例如 [`<select>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/select)）：
    - 表单控件元素允许用户选择或者输入一些数据，这些数据将在表单提交时发送到服务器。
    - `<label>` 元素为表单控件提供一个标识标签，用于描述应在控件中输入的数据内容。
- 一个 [`<button>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/button) 元素，用于提交表单。

```html
<!doctype html>
<html lang="zh-CN">
  <head>
    <meta charset="utf-8" />
    <title>第一个表单</title>
  </head>
  <body>
    <form action="./submit_page" method="get">
      <h2>订阅我们的新闻简报</h2>
      <p>
        <label for="name">姓名（必填）：</label>
        <input type="text" name="name" id="name" required />
      </p>
      <p>
        <label for="email">邮箱（必填）：</label>
        <input type="email" name="email" id="email" required />
      </p>
      <p>
        <button>订阅新闻简报！</button>
      </p>
    </form>
  </body>
</html>
```

### [**`<form>` 元素**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/HTML_forms#form_%E5%85%83%E7%B4%A0)

[`<form>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/form) 元素作为表单的外层容器，用于将所有的表单控件组织到一起。当点击 `<button>` 按钮时，所有在表单控件中填写的数据将会被提交到服务器。

- `action`：包含一个路径，用于指定提交的表单数据将发送到哪个页面进行处理。稍后，当你提交表单时，你会在 URL 中看到 `/submit_page`。你还会收到一个 [`404`](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Status/404) 错误响应，因为处理数据的页面实际上并不存在，但目前这样做是没有问题的。
- `method`：指定将表单数据发送到服务器时使用的数据传输[方法](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Methods)。现在你不必太过担心这个属性；当值为 `get` 时，数据会作为参数附加在 URL 的末尾进行发送。

### [`<label>` 元素](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/HTML_forms#label_%E5%85%83%E7%B4%A0)

[`<label>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/label) 元素为表单控件提供了标识性标签，用于描述应该在控件中输入的数据。你可以在 `<label>` 元素中放置任意文本内容，但这些内容应准确描述关联表单控件所期望的数据类型。标签与控件之间的关联方式是：给表单控件设置一个 `id` 属性，然后给 `<label>` 设置 `for` 属性，其值与该控件的 `id`相同。

例如：

```html
<label for="name">姓名（必填）：</label>
<input type="text" name="name" id="name" required />
```

`<label>` 元素的重要性体现在多个方面，尤其包括以下几点：

- 当视力障碍用户使用屏幕阅读器浏览和操作网页内容时，屏幕阅读器在遇到每个控件时，会朗读与之关联的标签文本。这能让用户更容易理解每个控件需要输入什么内容。
- 它们允许用户不仅可以点击控件本身，还可以点击标签文本来聚焦表单控件。这对移动设备用户尤其有用，因为在触摸屏上用手指精确选择表单控件可能比较困难。在这种情况下，扩大 **可点击区域** 会非常有帮助。

以上的标签样式被称为**显式表单标签**——控件与标签之间的关联是通过 `id` 和 `for` 属性显式建立的。也可以通过将控件嵌套在标签内的方式实现 **隐式表单标签**，

```html
<label>
  姓名（必填）：
  <input type="text" name="name" required />
</label>
```

### [`<input>` 元素](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/HTML_forms#input_%E5%85%83%E7%B4%A0)

[`<input>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/input) 元素表示用户在表单中输入的各种数据项。让我们来看一个基础表单中的例子：

```html
<input type="text" name="name" id="name" required />
```

这些属性的含义如下：

- `type`：指定要创建的表单控件类型。表单控件类型有很多，从各种简单的文本字段，到单选按钮、复选框等。当值为 `text` 时，会渲染一个可接受任意文本的基本文本框。
    - [`<input type="radio">`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/input/radio) ：单选按钮
    - [`<input type="checkbox">`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/input/checkbox) ：多选框（打勾）
    - 更多的输入类型可以参考w3c school
- `name`：为该数据项指定一个名称。当表单提交时，数据会以名值对（name/value pairs）的形式发送。一般来说，`name` 属性的值就是这个数据项的“名称”，而用户在文本框输入的数据就是这个数据项的“值”。
    - 比如当有多个radio类型的输入在同一name下时，才能实现单选的功能
- `id`：指定一个用于标识该元素的 ID。在这里，它用于将该表单控件与对应的 `<label>` 标签关联起来。
- `value` ：此输入的默认值（缺省值），也是用于提交的值。常用与radio和checkbox。
- `required`：指定该表单控件在提交表单前必须填写。这应仅用于必填字段，而不应设置在可选字段上。

 [`<select>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/select)和 [`<option>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/option) ：下拉菜单

```html
<label for="transport">出行方式：</label>
<select name="transport" id="transport">
  <option value="">--请选择一项--</option>
  <option value="plane">乘坐飞机</option>
  <option value="bike">骑自行车</option>
  <option value="walk">徒步</option>
  <option value="bus">乘坐公交</option>
  <option value="train">搭乘火车</option>
  <option value="jetPack">使用喷气背包</option>
</select>
```

 使用option group可以进行分组

```html
<form>
  <ul>
    <li>
      <label for="food">Pick your favorite food:</label>
      <select name="food" id="food">
        <optgroup label="mains">
          <option>Salad</option>
          <option>Curry</option>
          <option>Pizza</option>
          <option>Fajitas</option>
        </optgroup>
        <optgroup label="snacks">
          <option>Biscuits</option>
          <option>Crisps</option>
          <option>Fruit</option>
          <option>Breadsticks</option>
        </optgroup>
      </select>
    </li>
    <li>
      <button>Submit choice</button>
    </li>
  </ul>
</form>
```

`fieldset` 和`legend` 

用于分组多个输入

[`<textarea>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/textarea) ：多行文本输入框

它们的行为与 `<input type="text">` 元素类似，不同之处在于它们允许输入多行文本。`rows` 属性指定文本区域默认显示的行数，而 `cols` 属性指定文本区域默认显示的列数。如果未指定这两个属性，浏览器默认使用 `cols="20"` 和 `rows="2"`。

```html
<label for="comments">其他备注：</label>
<textarea id="comments" name="comments" rows="5" cols="33"></textarea>
```

## 在javascript中操作form

获取form元素很简单。DOM属性中存在一个特殊属性叫：`document.forms` ，它是一个named collection，被命名和排序过了。

```jsx
const form = document.getElementById('myForm');
// 或者如果没有给出id或类选择器的话，直接
const form = document.querySelector("form");
// 在有多个form时，准确选中需要的
document.forms.test // the form with name="test"
document.forms["test"] // also the form with name="test"
document.forms[0] // the first form in the document
```

以下的方法内容是在form元素基础上获取内部的input

### **使用 `FormData` 对象**

最现代的方法

```jsx
// 获取表单元素
const form = document.getElementById('myForm');

// 创建 FormData 对象
const formData = new FormData(form);

// 获取单个字段的值
const username = formData.get('username');
const email = formData.get('email');

// 通过 getAll() 获取所有同名字段的值（如复选框）
console.log(formData.getAll('hobby')); // ["reading"]

// 转换为普通对象（需要额外处理）
const data = Object.fromEntries(formData);
console.log(data);

// 遍历所有数据
for (let [key, value] of formData) {
  console.log(key, value);
}
// 输出：
// username 张三
// email zhang@example.com
// password (空字符串，如果没输入)
// city shanghai
// hobby reading (只输出选中的)
```

### **通过DOM属性**

最方便的方法

```jsx
const form = document.forms[0];
// or
const form = document.getElementById('myForm');

// element with the name "fname"d
form.elements.fname;
// shorter notation:
form.fname;

//get value
const username = form.username.value;
const email = form.email.value;
const city = form.city.value;

// since there are multiple elements with the name "age", this returns a collection
const ages = form.elements.age;
```

### **使用 `querySelector` 选择器**

更麻烦、更灵活准确

```jsx
const form = document.getElementById('myForm');

// 使用 querySelector 获取特定输入
const username = form.querySelector('input[name="username"]').value;
const email = form.querySelector('input[type="email"]').value;
const city = form.querySelector('select[name="city"]').value;

// 获取所有选中的复选框
const checkedHobbies = Array.from(form.querySelectorAll('input[name="hobby"]:checked'))
                          .map(el => el.value);
console.log(checkedHobbies); // ["reading"]
```

# Web API

### setTimeout

```javascript
setTimeout(callback, delay, arg1, arg2, ...)
```

- `callback`: 延迟后要执行的回调函数。
- `delay`: 延迟时间，单位是毫秒（ms）。注意，这是*最小*延迟时间，实际执行时间可能会稍晚。
- `arg1, arg2, ...`: (可选) 传递给 `callback` 函数的参数。

它是一个web API或者说宿主API（在node.js中也有提供，用法相似底层实现不同），用于在指定的毫秒数后执行一次提供的函数或代码片段。

调用 `setTimeout` 时，它不会阻塞后续代码的执行。JavaScript 引擎会将回调函数 `print` 和延迟时间注册到浏览器的计时器系统中，然后立即继续执行 `setTimeout` 之后的代码。当指定的时间过去后，浏览器会将 `print` 函数添加到宏任务队列中，等待 JavaScript 引擎的主线程空闲时再去执行它。



TODO：setinterval，websocket
