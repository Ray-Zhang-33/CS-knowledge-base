# HTML结构

![HTML_structure](../Assets/HTML_assets/HTML_structure.jpg)

- Body是网页可见范围
- HTML对换行，tab不敏感，只关心嵌套关系。元素间的空行，换行，tab会被折叠为一个空格。
- HTML 中的标签不区分大小写，例如，`<title>`标签可以写成 `<title>、<TITLE>、<TiTlE>` 等，并且都能正常工作。
  - 但是，为了保持一致性和可读性，最佳实践是所有标签都用小写书写。



# HTML元信息

Meta标签内的标签：
- charset：最重要的 meta 标签之一，应尽可能放在 `<head>` 的最前面，以防止出现乱码。

  - 两种常用的中文Charset：`UTF-8`，`GB2312`

- SEO相关标签，帮助搜索引擎理解页面内容

  - description：页面的简短描述，常显示在搜索结果摘要中
  - keyword：页面关键词
  - author：文档作者

- Viewport：控制视口大小和缩放比例，确保页面在移动设备上正确显示。

- robots: 指示搜索引擎爬虫如何索引页面

- Http-Equiv：行为类似于服务器发送的 HTTP 响应头，用途有定义文档的 MIME 类型和字符集，定时刷新页面或重定向到另一个 URL以及强制 IE 浏览器使用最新的渲染引擎。

- Open Graph：用于控制链接在 Facebook、微信、Twitter 等平台分享时的展示效果。

   ```html
    <meta property="og:title" content="页面标题">
    <meta property="og:description" content="页面描述">
    <meta property="og:image" content="https://example.com/image.jpg">
    <meta property="og:url" content="https://example.com/page.html">
    <meta property="og:type" content="website">
   ```

### 为文档设定主语言

值得一提的是，可以（而且有必要）为站点设定语言，这个可以通过添加 lang 属性到 HTML 开始的标签中来实现：

```html
<html lang="zh-CN">
  …
</html>
```

这在很多方面都很有用。如果你的 HTML 文档的语言设置好了，那么你的 HTML 文档就会被搜索引擎更有效地索引，对于那些使用屏幕阅读器的视障人士也很有用。



# 引入CSS和JS

### 在html中添加 CSS

使用 `<link>` 元素，其经常位于文档的头部，它有 2 个属性，rel="stylesheet" 表明这是文档的样式表，而 href 包含了样式表文件的路径：

```html
<link rel="stylesheet" href="my-css-file.css">
```

注意，像这样的空元素（没有闭合标签的元素），在现代HTML比如H5里面不需要在末尾加”/”，即`<link  …  />`其中的的`/`可省略。加`/`的写法（比如MDN Docs）是为了兼容XHTML 或 XML。


### 在html中添加Javascript

```html
<html>
  <head>
  	<!-- 可以放在head里 -->
  </head>
  <body>
    <!-- 可以放在body顶部 -->
    <!-- MOST OF YOUR PAGE -->
    <!-- 可以放在body底部 -->
  </body>
</html>
```

**在头部添加JS script**

- 如需在DOM渲染之前就运行javascript脚本的话，可以将它放到body的开头

- 在文档头部使用非模块脚本时，脚本会在文档解析之前执行。可能会阻塞整个页面的显示，并且可能因为DOM元素还没有解析而出现错误。

- MDN Docs推荐将script放在文档的头部，并辅以`defer`告诉浏览器在解析完成 HTML 后再加载 JavaScript急脚本。这样可以确保在加载脚本之前浏览器已经解析了所有的 HTML 内容，不会因为 JavaScript 试图访问页面上不存在的 HTML 元素而产生错误。

  ```html
  <script src="my-js-file.js" defer></script>
  ```

- 对于内部脚本或需要支持非常老的浏览器，可以将代码封装在 `DOMContextLoaded` 事件监听器中。

**将Javascript延迟到html加载完成后再解析的方式：**

1. 将script放在html的body的最后（内联或者引入）

3. 将代码被视为一个模块，并且浏览器在执行 JavaScript 模块之前会等待所有的 HTML 代码都处理完毕

   ```html
   <script type="module" src="script.js"></script>
   ```

一般来说使用 `<script type="module">` 即可

### Type=”module”

当 `<script>` 标签使用 `type="module"` 时，与普通的脚本加载有几个重要区别：

**1. 模块系统支持**

```jsx
// 在 module 脚本中可以使用 ES6 模块语法
import { myFunction } from './utils.js';
export const myVariable = 'hello';

// 普通脚本中无法使用 import/export
```

**2. 严格模式**

- Module 脚本**自动运行在严格模式**下
- 普通脚本默认不是严格模式（除非显式声明）

**3. 作用域隔离**

```jsx
// type="module" - 每个模块有自己的作用域
const myVar = 'module scope'; // 不会污染全局

// 普通脚本 - 变量直接添加到全局作用域
var myVar = 'global scope'; // 会污染 window 对象
```

具体来说

- **Module**: 在模块中有自己的作用域，变量默认私有。不论使用 `var`、`let` 还是 `const` 声明的变量，都只存在于该模块内部，不会暴露给全局对象，也不会暴露给其他模块，除非你使用 `export` 导出。
- **普通Script**: 所有变量都在全局作用域中,容易造成命名冲突
  - 使用**`var`**的时候还会污染window对象。这意味着它可以在该页面上任何其他脚本中被访问和修改，造成全局命名空间污染。
  - **`let`/`const` 的沙箱化：** 在最外层使用 `let` 或 `const` 声明的变量，虽然在整个脚本中都可以访问，但它们**不会**添加到全局对象 (`window`) 上，它们只存在于这个脚本的**脚本作用域**内。这样可以有效地减少全局污染。

**4. 加载行为**

```html
<!-- Module 脚本默认是 defer 的 -->
<script type="module" src="main.js"></script>

<!-- 普通脚本会阻塞 HTML 解析 -->
<script src="main.js"></script>
```

**5. 跨域限制**

- Module 脚本受到更严格的 CORS 策略限制
- 本地文件系统需要通过服务器访问（文件协议会报错）

**6. 浏览器兼容性**

- 较新的浏览器才支持 ES6 模块

- 可以使用 `nomodule` 作为降级方案：

  ```html
  <script type="module" src="modern.js"></script>
  <script nomodule src="legacy.js"></script>
  ```



# HTML标签

### HTML底层标签

`<html>` ：这个元素包裹了页面上的所有内容。它有时被称为根元素

`<head>` ：这个元素充当一个容器，用于存放你想包含在 HTML 页面中但不向页面浏览者显示的内容。这包括会出现在搜索结果中的关键字和页面描述、用于样式化内容的 CSS、字符集声明等等。

`<title>` 元素。它设置了页面的标题，这个标题会出现在加载该页面的浏览器标签页中。当页面被收藏为书签时，页面标题也用于描述该页面。

`<body>` 元素。它包含了在页面上显示的所有内容，包括文本、图像、视频、游戏、可播放的音轨或其他任何东西。

### 标题和段落

- `<h1>` - `<h6>`：
    - 最好只对每个页面使用一次 `<h1>`——这是顶级标题，所有其他标题位于层次结构中的下方。
    - 在现有的六个标题层次中，除非觉得有必要，否则应该争取每页使用不超过三个。有很多层次的文件（例如，深层次的标题层次）会变得笨重，难以浏览。在这种情况下，如果可能的话，建议将内容分散到多个页面。
- `<p>`：标签自带属性，用于文字排布

### 文段样式标签

- `<em>`
    - 浏览器默认显示为*斜体*，屏幕阅读器会以不同语调读出。
    - 表示语气的重音或强调。如果仅仅为了获得斜体样式而不增加语义辅助，则应该使用 `<span>` 元素和 CSS样式，或者是 `<i>` 元素。
- `<strong>`
    - 浏览器默认显示为**粗体**，屏幕阅读器可识别并调整语音。
    - 表示内容的重要性或严重性。如果仅仅为了获得粗体样式而不增加语义辅助，则应该使用 `<span>` 元素和 CSS样式，或者是 `<b>` 元素。
- `<i>`
    - 表示斜体风格，用于：外来词、学名、技术术语、内心独白等。
    - *无语义，仅视觉。*
- `<b>`
    - 表示粗体风格，用于：关键字、产品名称、引导句等。
    - **无语义，仅视觉**。
- `<u>`
    - 表示下划线风格，用于：专有名词、拼写错误标注等。
    - <u>无语义，仅视觉</u>。

`<b>`、`<i>` 和` <u>` 出现于需要在文本中使用粗体、斜体、下划线但 CSS 不完全支持的时期，属于过时的“表现元素”。只在确无更合适标签时作为备选，**现在不应该再被使用**。

优先使用 `<em>` 或 `<strong>` 来表达语义层面的强调或重要性。若仅需视觉加粗/斜体/下划线且无语义需求时，应使用 `<span>` + CSS。

**上标和下标**

使用日期、化学方程式和数学方程式时会偶尔使用上标和下标，此时使用`<sup>` 和 `<sub>` 元素。例如：

```html
<p>我的生日是在 2021 年 5 月 25 日（译者注：英文原文为 25<sup>th</sup>）</p><p>
  咖啡因的化学方程式是 C<sub>8</sub>H<sub>10</sub>N<sub>4</sub>O<sub>2</sub>。
</p><p>如果 x<sup>2</sup> 的值为 9，那么 x 的值必为 3 或 -3。</p>
```

**标记时间和日期**

将时间和日期标记为可供机器识别的格式的 `<time>` 元素，例如：

```html
<time datetime="2016-01-20">2016 年 1 月 20 日</time>
```

上述基本的例子仅仅提供了一种简单的可被机器识别的日期格式，这里还有许多其他支持的格式，例如：

```html
<!-- 标准简单日期 -->
<time datetime="2016-01-20">20 January 2016</time><!-- 只包含年份和月份-->
<time datetime="2016-01">January 2016</time><!-- 只包含月份和日期 -->
<time datetime="01-20">20 January</time><!-- 只包含时间，小时和分钟数 -->
<time datetime="19:30">19:30</time><!-- 还可包含秒和毫秒 -->
<time datetime="19:30:01.856">19:30:01.856</time><!-- 日期和时间 -->
<time datetime="2016-01-20T19:30">7.30pm, 20 January 2016</time><!-- 含有时区偏移值的日期时间 -->
<time datetime="2016-01-20T19:30+01:00">7.30pm, 20 January 2016 is 8.30pm in France</time
><!-- 提及特定周 -->
<time datetime="2016-W04">The fourth week of 2016</time>
```

**标记联系方式**

用于标记联系方式的元素——`<address>`。例如：

```html
<address>Chris Mills, Manchester, The Grim North, UK</address>
```

其中可以包含更复杂的标记和其他形式的联系方式，如：

```html
<address><p>
    Chris Mills<br />
    Manchester<br />
    The Grim North<br />
    UK
  </p><ul><li>Tel: 01234 567 890</li><li>Email: me@grim-north.co.uk</li></ul></address>
```

**缩略语**

标记缩略语或缩写，并提供完整解释，帮助所有用户（包括屏幕阅读器）理解其含义。首次出现时在文本中写出完整形式，同时用 `<abbr>` 包裹缩略语，使用 `title` 属性提供完整展开内容（鼠标悬停可查看）。

```html
<p>
  第 33 届<abbr title="夏季奥林匹克运动会">奥运会</abbr>已于 2024 年 7
  月在法国巴黎举行。
</p>
```

### H5语义化标签

**使用正确的元素来完成正确的工作**。HTML 提供了明确语义化区段的专用标签，例如：

- **页眉**：`<header>`
- **导航栏**：`<nav>`
- **主内容**：`<main>`，其中还可以有各种子内容区段如 `<article>`、`<section>` 和 `<div>`等元素
- **侧边栏**：`<aside>`，经常放置在 `<main>` 中
- **页脚**：`<footer>`

**HTML 布局元素细节**

主要元素的意义：

- `<main>` 存放本页面独有的内容。每个页面上只能用一次 `<main>`，且直接位于 `<body>` 中。最好不要把它嵌套进其他元素。
- `<article>` 包围的内容即一篇文章，与页面其他部分无关（比如一篇博文）。
- `<section>` 与 `<article>` 类似，但 `<section>` 更适用于组织页面使其按功能（比如迷你地图、一组文章标题和摘要）分块。
  - 一般的最佳用法是：以标题作为开头；也可以把一篇 `<article>` 分成若干部分并分别置于不同的 `<section>` 中，也可以把一个区段 `<section>` 分成若干部分并分别置于不同的 `<article>` 中，取决于上下文。
- `<aside>` 包含的内容与主要内容没有直接关系，但可以提供与主要内容间接相关的附加信息（术语条目、作者简介、相关链接，等等）。
- `<header>` 是简介形式的内容。如果它是 `<body>` 的子元素，那么就是网站的全局页眉。如果它是 `<article>` 或`<section>` 的子元素，那么它是这些部分特有的页眉（此 `<header>` 非彼标题）。
- `<nav>` 包含页面主导航功能。其中不应包含二级链接等内容。
- `<footer>` 包含了页面的页脚部分。

### 无语义布局标签

- `div`是无特定的意义的分隔标签（division）或者说容器。它是块级元素，会强制换行。
- `span`不想增加特定的含义的行内分隔标签。

**换行与水平分割线**

- `hr`：水平分割线
- `br`：换行标签，它的全称是 **Line Break**
    - 其换行后行间距小于`<p>`标签创造的间距
    - 类似于markdown里的shfit + enter换行操作

- `center`将元素在浏览器中居中，**不建议使用**
- `pre`有点像eval，将标签内空格原封不动输出，而不是自动忽略，基本用不到。不过有一个重要用途是：可以取消html默认的压缩和忽略多余空格的这一行为，能够保证标签内的元素保持原有格式


### **超链接**

通过将文本或其他内容包裹在 `<a>` 元素内，并给它一个包含网址的 `href` 属性来创建一个基本链接

```html
<p>
  我创建了一个指向
  <a href="https://www.mozilla.org/zh-CN/">Mozilla 主页</a>的链接。
</p>
```

其可以包裹块级元素和图片：

```html
<a href="https://developer.mozilla.org/zh-CN/">
  <h1>MDN Web 文档</h1>
</a>
<p>自从 2005 年起，就开始记载包括 CSS、HTML、JavaScript 等网络技术。</p>
```

```html
<a href="https://developer.mozilla.org/zh-CN/">
  <img src="mdn_logo.svg" alt="MDN Web 文档" />
</a>
```

**使用 title 属性添加额外提示信息**

`<a>` 标签的 title 属性主要用于提供额外的提示信息。当用户的鼠标悬停在该链接上时，浏览器会显示一个包含该文本的默认提示框（Tooltip）。

```html
<p>
  我创建了一个指向
  <a
    href="https://www.mozilla.org/zh-CN/"
    title="了解 Mozilla 使命以及如何参与贡献的最佳站点。">
    Mozilla 主页</a
  >的超链接。
</p>
```

**页内链接**

超链接除了可以链接到文档外，也可以链接到 HTML 文档的特定部分（被称为**文档片段**）。需要先给要链接到的元素分配一个 `id` 属性。

```html
<h2 id="Mailing_address">邮寄地址</h2>
```

然后将它放在超链接的 URL 的末尾，并在前面包含井号`#`，例如：

```html
<p>
  要提供意见和建议，请将信件邮寄至<a href="contacts.html#Mailing_address"
    >我们的地址</a
  >。
</p>
```

**绝对 URL 和相对 URL**

- 绝对路径：指向由其在 Web 上的绝对位置定义的位置，包括协议和域名

    - 例如，如果 `index.html` 页面上传到了 `projects` 这一个目录。并且 `projects` 目录位于 web 服务站点的根目录，web 站点的域名为 `https://www.example.com`，那么这个页面就可以通过 `https://www.example.com/projects/index.html` 访问
    - 或通过 `https://www.example.com/projects/` 来访问。在没有指定特定的 URL 的情况下，大多数 web 服务器会默认访问加载 `index.html` 
- 相对路径：指向链接的文件目录的位置
    ```html
    <!-- 上一级目录中的图片 -->
    <img src="../2.jpg">
    
    <!-- 上上一级目录，photo下的文件 -->
    <img src="../../photo/1.png" />    <!-- 每一个../可以理解为一次“cd ..”操作 -->
    ```


不建议使用绝对 URL 进行链接，通常网站的图像会保存在与 HTML 相同的服务器上。且从维护的角度来说，使用相对 URL 比绝对 URL 更有效率（当网站迁移到不同的域名时，不需要更新所有 URL）

### 特殊字符

在 HTML 中，字符 `<`、`>`、`"`、`'` 和 `&` 是特殊字符，它们是 HTML 语法本身的一部分，在使用时需要进行转义。

| 字面字符 | 字符引用等效项 |
| --- | --- |
| < | `&lt;` |
| > | `&gt;` |
| " | `&quot;` |
| ' | `&apos;` |
| & | `&amp;` |



# **HTML 中的图片**

使用 `<img>` 元素在网页上放置简单的图像。

这个元素是空元素（即无法包含任何子内容和结束标签），它需要`src` 和 `alt`两个属性才能起作用。`src` 属性包含一个 URL，该 URL 指向要嵌入页面的图像。

`src` 属性可以是相对 URL 或绝对 URL，这与 `<a>` 元素的 `href` 属性类似。如果没有 `src` 属性，`img` 元素就没有图像可加载。

`alt`的值应该是图片的文本描述，用于在图片无法显示或者因为网速慢而加载缓慢的情况下使用。

```html
<img src="images/dinosaur.jpg" alt="恐龙" />
```

可以通过给图片增加 `title` 属性来提供更多的信息。

```html
<img
  src="images/dinosaur.jpg"
  alt="The head and torso of a dinosaur skeleton;
          it has a large head with long sharp teeth"
  width="400"
  height="341"
  title="A T-Rex on display in the Manchester University Museum" />
```

与超链接一样，会增加一个鼠标悬停提示(Tooltip)。不过MDN docs并不推荐其使用，出于很多很多无障碍问题，即屏幕阅读器的支持并不完善。而且大多数浏览器都不会显示它，除非鼠标悬停在上面。

**在HTML中为图片添加宽度和高度**

```html
<img
  src="images/dinosaur.jpg"
  alt="The head and torso of a dinosaur skeleton;
          it has a large head with long sharp teeth"
  width="400"
  height="341" />
```

由于HTML与图片是独立请求的，图片加载完成前浏览器无法确定其尺寸，导致图片渲染时挤占空间，引发页面文本偏移（重排），严重影响阅读体验。

因此，在HTML中为图片显式指定 `width` 和 `height` 属性，能让浏览器在图片下载前预先分配好占位空间，从而避免内容加载时的页面跳动。

**为图片搭配文字解说**

使用默认html元素方式：

```html
<div class="figure">
  <img
    src="images/dinosaur.jpg"
    alt="The head and torso of a dinosaur skeleton;
            it has a large head with long sharp teeth"
    width="400"
    height="341" />

  <p>A T-Rex on display in the Manchester University Museum.</p>
</div>
```

更推荐使用 `<figure>` 和 `<figcaption>` 元素的方式：

```html
<figure>
  <img
    src="images/dinosaur.jpg"
    alt="The head and torso of a dinosaur skeleton;
            it has a large head with long sharp teeth"
    width="400"
    height="341" />

  <figcaption>
    A T-Rex on display in the Manchester University Museum.
  </figcaption>
</figure>
```



# HTML表单

一个基础的表单包含以下三个部分：

- 一个 `<form>` 元素，用于包裹表单的所有内容。所有包含在 `<form></form>` 标签内的表单控件都属于同一个表单，它们的数据会在表单提交时一起发送。
- 一对或多对 `<label>` 元素与表单控件元素（通常是 `<input>` 元素，但也有其他类型，例如 `<select>`）：
  - 表单控件元素允许用户选择或者输入一些数据，这些数据将在表单提交时发送到服务器。
  - `<label>` 元素为表单控件提供一个标识标签，用于描述应在控件中输入的数据内容。
- 一个 `<button>` 元素，用于提交表单。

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

### **`<form>` 元素**

`<form>` 元素作为表单的外层容器，用于将所有的表单控件组织到一起。当点击 `<button>` 按钮时，所有在表单控件中填写的数据将会被提交到服务器。

- `action`：包含一个路径，用于指定提交的表单数据将发送到哪个页面进行处理
- `method`：指定将表单数据发送到服务器时使用的数据传输方法

### `<label>` 元素

`<label>` 元素为表单控件提供了标识性标签，用于描述应该在控件中输入的数据。与控件之间的关联方式是：给表单控件设置一个 `id` 属性，然后给 `<label>` 设置 `for` 属性，其值与该控件的 `id`相同。

```html
<label for="name">姓名（必填）：</label>
<input type="text" name="name" id="name" required />
```

`<label>` 元素有助于视力障碍用户使用屏幕阅读器浏览和操作网页内容。屏幕阅读器在遇到每个控件时，会朗读与之关联的标签文本，让用户更容易理解每个控件需要输入什么内容。更重要的是，它允许用户不仅可以点击控件本身，还可以点击标签文本来聚焦表单控件，也就是**扩大可点击区域**，这对尺寸较小，精准操作较为困难的触摸屏移动设备用户尤其有用。

以上的标签样式被称为**显式表单标签**——控件与标签之间的关联是通过 `id` 和 `for` 属性显式建立的。也可以通过将控件嵌套在标签内的方式实现 **隐式表单标签**：

```html
<label>
  姓名（必填）：
  <input type="text" name="name" required />
</label>
```

### `<input>` 元素

`<input>` 元素表示用户在表单中输入的各种数据项

```html
<input type="text" name="name" id="name" required />
```

属性的含义如下：

- `type`：指定要创建的表单控件类型，从各种简单的文本字段，到单选按钮、复选框等。当值为 `text` 时，会渲染一个可接受任意文本的基本文本框。
  - `type="radio"` ：单选按钮
  - `type="checkbox"` ：多选框（打勾）
  - ...
- `name`：为该数据项指定一个名称。当表单提交时数据会以名值对（name/value pairs）的形式发送。
  - 如当有多个radio类型的输入在同一name下时，实现单选的功能
- `id`：指定一个用于标识该元素的 ID。用于将该表单控件与对应的 `<label>` 标签关联起来。
- `value` ：此输入的默认值（缺省值），常用与radio和checkbox类型的表单。
- `required`：指定该表单控件在提交表单前必须填写，应用于必填字段上。

 `<select>`和 `<option>` ：下拉菜单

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

可以进行分组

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

`<textarea>` ：多行文本输入框，可输入多行文本。`rows` 属性指定文本区域默认显示的行数，而 `cols` 属性指定文本区域默认显示的列数。如果未指定这两个属性，浏览器默认使用 `cols="20"` 和 `rows="2"`。

```html
<label for="comments">其他备注：</label>
<textarea id="comments" name="comments" rows="5" cols="33"></textarea>
```



# HTML表格

html默认的表格样式没有边框

### 基本表格标签

1. **`<table>`**
    - **作用**：定义表格的容器标签。所有其他表格标签都必须放在 `<table>` 和 `</table>` 之间。
    - **说明**：它标志着HTML表格的开始和结束。
2. **`<tr>`**
    - **作用**：代表“表格行”（Table Row）。它用于定义表格中的一行。
    - **说明**：一个 `<tr>` 标签包含一组单元格（`<td>` 或 `<th>`），这些单元格会并排显示形成一行。
3. **`<td>`**
    - **作用**：代表“表格数据”（Table Data）。它用于定义表格中的标准单元格，包含实际的数据内容。
    - **说明**：这是表格的主体细胞，通常显示为常规的左对齐文本。
4. **`<th>`**
    - **作用**：代表“表格标题”（Table Header）。它用于定义表格中的标题单元格。
        - 使用时将标题行td标签替换为th
    - **说明**：通常用于第一行或第一列，作为行或列的表头。浏览器默认会将其内容呈现为**粗体且居中**显示，以区别于 `<td>`。

### **允许单元格跨越多行和列**

`colspan` 和 `rowspan` 属性，可以实现这些效果。这两个属性接受一个没有单位的数字值，数字决定了它们的宽度或高度是几个单元格。比如，`colspan="2"` 会使单元格横跨两列。

```html
<!DOCTYPE html>
<html lang="en-US">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width">
    <title>Animals table</title>
    <link href="minimal-table.css" rel="stylesheet" type="text/css">
  </head>
  <body>
    <h1>Animals table</h1>

    <table>
      <tr>
        <th colspan="2">Animals</th>
      </tr>
      <tr>
        <th colspan="2">Hippopotamus</th>
      </tr>
      <tr>
        <th rowspan="2">Horse</th>
        <td>Mare</td>
      </tr>
      <tr>
        <td>Stallion</td>
      </tr>
      <tr>
        <th colspan="2">Crocodile</th>
      </tr>
      <tr>
        <th rowspan="2">Chicken</th>
        <td>Hen</td>
      </tr>
      <tr>
        <td>Rooster</td>
      </tr>
    </table>
  </body>
</html>
```

### **为表格中的列提供共同的样式**

不使用`<col>`时需要逐个行元素给定样式

```html
<table>
  <tr>
    <th>数据 1</th>
    <th style="background-color: yellow">数据 2</th>
  </tr>
  <tr>
    <td>加尔各答</td>
    <td style="background-color: yellow">橙汁</td>
  </tr>
  <tr>
    <td>机器人</td>
    <td style="background-color: yellow">爵士乐</td>
  </tr>
</table>
```

**使用`<col>`应用样式**

可以在 `<col>` 元素上一次性指定一列的样式。使用`<colgroup>` 容器就标记 `<table>`开始的位置，`<col>` 元素在 `<colgroup>` 容器内指定。

```html
<table>
  <colgroup>
    <col />
    <col style="background-color: yellow" /> /* 位置对应，这里指的是第二列的样式*/
  </colgroup>
  <tr>
    <th>数据 1</th>
    <th>数据 2</th>
  </tr>
  <tr>
    <td>加尔各答</td>
    <td>橙汁</td>
  </tr>
  <tr>
    <td>机器人</td>
    <td>爵士乐</td>
  </tr>
</table>
```

上例定义了两个“样式列”，并为第二列每列指定样式信息，第一列设计样式没有指定，但必须包含这个空白 `<col>` 元素占位。

如果想将样式信息应用于多列，可使用带 `span` 属性的 `<col>` 元素：

```html
<colgroup>
  <col style="background-color: yellow" span="2" />
</colgroup>
```

### 表格进阶

除了以上四个基础标签，还有一些用于增强表格结构和语义的标签。这些标签在样式上不会产生很大的变化，但是对视障人士很有帮助。

1. **`<caption>`**
    - **作用**：为表格定义一个标题。这个标题会显示在表格的上方。
    - **说明**：它必须是 `<table>` 元素的**第一个子元素**。
2. **`<thead>`**
    - **作用**：用于将表格的**表头**部分组合在一起。通常包含一个或多个 `<tr>`，而这些 `<tr>` 里面又包含 `<th>`单元格。
    - **说明**：用于定义表格的列标题行。在打印长表格时，`<thead>` 的内容可能会在每一页顶部都重复。
3. **`<tbody>`**
    - **作用**：用于将表格的**主体**内容分组在一起。包含表格的主要数据。
    - **说明**：如果使用了 `<thead>` 或 `<tfoot>`，则**必须**使用 `<tbody>` 来包含所有非表头/表脚的行。一个表格可以有多个 `<tbody>` 来表示不同的“页”或数据组。
4. **`<tfoot>`**
    - **作用**：用于将表格的**表脚**部分分组在一起。通常包含汇总行（例如总计、平均值）。
    - **说明**：在HTML代码中，`<tfoot>` 可以放在 `<thead>` 之后、`<tbody>` 之前，但浏览器渲染时会将其显示在表格的底部。

**结构示例**

```html
<table>
  <caption>每月储蓄表</caption>
  <thead>
    <tr>
      <th>月份</th>
      <th>储蓄金额</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>一月</td>
      <td>¥1000</td>
    </tr>
    <tr>
      <td>二月</td>
      <td>¥1500</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <td>总计</td>
      <td>¥2500</td>
    </tr>
  </tfoot>
</table>
```

可用于无障碍的特性还有`scope`，`id`和`headers`等。



# HTML按钮

```html
<button>点击这里</button>
```

当一个 `<button>` 元素被放在 `form` 元素中时，它的默认行为是提交表单。**自动提交行为会刷新界面**，有时候需要阻止这一行为。

通过 `<button>` 元素的 `type` 属性可以指定按钮的其他行为：

- `<button type="submit">` 明确声明该按钮是“提交按钮”。一般来说不需要显式声明，除非 `<form>` 中包含了多个按钮，并且需要明确表示哪个按钮是用于提交表单的。
- `<button type="reset">` 是一个重置按钮，点击会立即清空表单中输入的所有内容，将表单恢复到初始状态，早期的网页比较常见，**不建议使用**。许多人曾经经历过填写完长长的表单后，不小心点击了重置按钮而不是提交，只能重新填写表单。
- `<button type="button">` 一个普通按钮，其行为和 `<form>` 之外的按钮一样。默认什么都不做，需要使用 JavaScript 来添加功能。


Last updated: 15/08/2026
