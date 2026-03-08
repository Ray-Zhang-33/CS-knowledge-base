# HTML结构和元信息

- head标签内的标签
    - meta
        - keyword
        - description
        - Viewport
        - charset
- Body的自带属性，影响全页面
- 两种常用的中文Charset
    - UTF-8
    - GB2312
- HTML对换行，tab不敏感，只关心嵌套关系
- HTML 中的标签不区分大小写，例如，[`<title>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/title) 标签可以写成 `<title>、<TITLE>、<TiTlE>` 等，并且都能正常工作。
    - 但是，为了保持一致性和可读性，最佳实践是所有标签都用小写书写。
- HTML将元素间的空行，换行，tab折叠为一个空格

### 为文档设定主语言

最后，值得一提的是可以（而且有必要）为站点设定语言，这个可以通过添加 [lang 属性](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Global_attributes/lang)到 HTML 开始的标签中来实现（就像 [meta-example.html](https://github.com/mdn/learning-area/blob/main/html/introduction-to-html/the-html-head/meta-example.html) 那样），如下所示：

```html
<html lang="zh-CN">
  …
</html>
```

这在很多方面都很有用。如果你的 HTML 文档的语言设置好了，那么你的 HTML 文档就会被搜索引擎更有效地索引（例如，允许它在特定于语言的结果中正确显示），对于那些使用屏幕阅读器的视障人士也很有用（例如，法语和英语中都有“six”这个单词，但是发音却完全不同）。



### 在html中添加 CSS

使用 [`<link>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/link) 元素，其经常位于文档的头部，它有 2 个属性，`rel="stylesheet"` 表明这是文档的样式表，而 `href` 包含了样式表文件的路径：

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

**将Javascript延迟到html加载完成后再解析的几种方式：**

1. 将script放在html的body的最后（内联或者引入）

2. 也可以将它放到body的开头，如果需要在DOM渲染之前就运行javascript脚本的话

3. 将代码被视为一个[模块](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Guide/Modules)，并且浏览器在执行 JavaScript 模块之前会等待所有的 HTML 代码都处理完毕

   ```html
   <script type="module" src="script.js"></script>
   ```



**在头部添加Javascript script**

- 在文档头部使用非模块脚本，可能阻塞整个页面的显示，并且可能出现错误，因为脚本会在文档解析之前执行。
- 不过，MDN Docs推荐将script放在文档的头部，辅以`defer`告诉浏览器在解析完成 HTML 后再加载 JavaScript。这样可以确保在加载脚本之前浏览器已经解析了所有的 HTML 内容，不会因为 JavaScript 试图访问页面上不存在的 HTML 元素而产生错误。

  ```html
  <script src="my-js-file.js" defer></script>
  ```

- 对于内部脚本或需要支持非常老的浏览器，可以将代码封装在 [`DOMContextLoaded` 事件监听器](https://developer.mozilla.org/zh-CN/docs/Web/API/Document/DOMContentLoaded_event)中。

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

[`<html>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/html) ：这个元素包裹了页面上的所有内容。它有时被称为根元素

[`<head>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/head) ：元素。这个元素充当一个容器，用于存放你想包含在 HTML 页面中但**不向**页面浏览者显示的内容。这包括会出现在搜索结果中的关键字和页面描述、用于样式化内容的 CSS、字符集声明等等。

[`<title>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/title) 元素。它设置了页面的标题，这个标题会出现在加载该页面的浏览器标签页中。当页面被收藏为书签时，页面标题也用于描述该页面。

[`<body>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/body) 元素。它包含了在页面上显示的*所有*内容，包括文本、图像、视频、游戏、可播放的音轨或其他任何东西。

### **标题和段落**

- `<h1>` - `<h6>`：
    - 最好只对每个页面使用一次 `<h1>`——这是顶级标题，所有其他标题位于层次结构中的下方。
    - 在现有的六个标题层次中，除非觉得有必要，否则应该争取每页使用不超过三个。有很多层次的文件（例如，深层次的标题层次）会变得笨重，难以浏览。在这种情况下，如果可能的话，建议将内容分散到多个页面。
- `<p>`：标签自带属性，用于文字排布

### 文段样式标签

- `<em>`
    - 在口语表达中，我们有时会强调某些字，用来改变这句话的意思。同样地，在书面用语中，我们可以使用斜体字来达到同样的效果。
    - 在 HTML 中我们用 [`<em>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/em)（emphasis）元素来标记这样的情况。这样做既可以让文档读起来更有趣，也可以被屏幕阅读器识别，并以不同的语调发出。浏览器默认样式为斜体，但你不应该纯粹为了获得斜体风格而使用这个标签。如果仅仅为了获得斜体样式而不增加语义辅助，你应该使用 [`<span>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/span) 元素和一些 CSS，或者是 [`<i>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/i) 元素。
- `<strong>`
    - 为了强调重要的词，在口语方面我们往往用重音强调，在书面用语中则是用粗体字来达到强调的效果。
    - 在 HTML 中我们用 [`<strong>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/strong)（strong importance）元素来标记这样的情况。除了使文档更有用之外，屏幕阅读器也能识别这些内容，并可将其配置为以不同的语音语调进行朗读。
    - 浏览器默认样式为粗体，但你不应该纯粹为了获得粗体风格而使用这个标签。如果仅仅为了获得粗体样式而不增加语义辅助，你应该使用 [`<span>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/span) 元素和一些 CSS，或者是 [`<b>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/b) 元素。

- [`<i>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/i) 被用来传达传统上用斜体表达的意义：外国文字、分类名称、技术术语、思想……
- [`<b>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/b) 被用来传达传统上用粗体表达的意义：关键字、产品名称、引导句……
- [`<u>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/u) 被用来传达传统上用下划线表达的意义：专有名词、拼写错误……

[`<b>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/b)、[`<i>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/i) 和 [`<u>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/u) 出现于人们要在文本中使用粗体、斜体、下划线但 CSS 仍然不被完全支持的时期。像这样仅仅影响表象而且没有语义的元素，被称为**表现元素**（presentational element）并且不应该再被使用。

最好的经验法则是：只有在没有更合适的元素时，才适合使用 `<b>`、`<i>` 或 `<u>` 来表达传统上用粗体、斜体或下划线表达的意思；而通常情况下是有更合适的元素可供使用的。`<strong>`、`<em>`、`<mark>` 或 `<span>` 可能是更加合适的选择。

[**上标和下标**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/Advanced_text_features#%E4%B8%8A%E6%A0%87%E5%92%8C%E4%B8%8B%E6%A0%87)

当你使用日期、化学方程式和数学方程式时会偶尔使用上标和下标，以确保它们的正确含义。[`<sup>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/sup) 和 [`<sub>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/sub) 元素可以解决这样的问题。例如：

```html
<p>我的生日是在 2021 年 5 月 25 日（译者注：英文原文为 25<sup>th</sup>）</p><p>
  咖啡因的化学方程式是 C<sub>8</sub>H<sub>10</sub>N<sub>4</sub>O<sub>2</sub>。
</p><p>如果 x<sup>2</sup> 的值为 9，那么 x 的值必为 3 或 -3。</p>
```

[标记时间和日期](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/Advanced_text_features#%E6%A0%87%E8%AE%B0%E6%97%B6%E9%97%B4%E5%92%8C%E6%97%A5%E6%9C%9F)

HTML 还支持将时间和日期标记为可供机器识别的格式的 [`<time>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/time) 元素，例如：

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

[标记联系方式](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/Advanced_text_features#%E6%A0%87%E8%AE%B0%E8%81%94%E7%B3%BB%E6%96%B9%E5%BC%8F)

HTML 有个用于标记联系方式的元素——[`<address>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/address)。它仅仅包含联系方式，例如：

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

[**引用**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/Advanced_text_features#%E5%BC%95%E7%94%A8)

[**块引用**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/Advanced_text_features#%E5%9D%97%E5%BC%95%E7%94%A8)

用 [`<blockquote>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/blockquote) 元素包裹起来表示，并且在 [`cite`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/blockquote#cite) 属性里用 URL 来指向引用的资源。

```html
<p>这是块引用：</p>
<blockquote
  cite="https://developer.mozilla.org/zh-CN/docs/Web/HTML/Element/blockquote">
  <p>
    <strong>HTML <code>&lt;blockquote&gt;</code> 元素</strong>（或<em
      >HTML 块级引用元素</em
    >）表示所附文本为扩展引用。
  </p>
</blockquote>
```

浏览器的默认样式会将其渲染为缩进的段落，以表明这是一个引用

[**行内引用**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/Advanced_text_features#%E8%A1%8C%E5%86%85%E5%BC%95%E7%94%A8)

下面的标记包含了从 MDN `<q>` 页面的引用：

```html
<p>
  引用元素 <code>&lt;q&gt;</code> 是<q
    cite="https://developer.mozilla.org/zh-CN/docs/Web/HTML/Element/q"
    >用于不需要段落分隔的短引用。</q
  >
</p>
```

浏览器默认将其作为普通文本放入引号内表示引用

[**缩略语**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/Advanced_text_features#%E7%BC%A9%E7%95%A5%E8%AF%AD)

[`<abbr>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/abbr)——它常被用来包裹一个缩略语或缩写，并且提供缩写的解释。当包括这两种情况时，在第一次使用时提供纯文本的完整扩展，同时用 `<abbr>` 来标记缩写。这为用户代理提供了如何公布/显示内容的提示，同时告知所有用户该缩写的含义。

```html
<p>我们使用 <abbr>HTML</abbr> 超文本标记语言来组织网页文档。</p>

<p>
  第 33 届<abbr title="夏季奥林匹克运动会">奥运会</abbr>已于 2024 年 7
  月在法国巴黎举行。
</p>
```

### 列表标签

- <ul>: unordered list
    - <li>: 列表项
- <li>是块级（容器级）标签，内部可以放的元素类型很多
- <ol>可以更改起其编号的格式（1，a, vi, VI)

- **定义列表`<dl>` ：**definition list。同样是块级容器
  
    > 定义列表的作用非常大。没有属性。dl的子元素只能是dt和dd，dl里面只能有dt、dd。
    > 
- `<dt>`：definition title 列表的标题，这个标签是必须的
- `<dd>`：definition description 列表的列表项，如果不需要它，可以不加

### H5语义化标签

我们需要尊重语义，**使用正确的元素来完成正确的工作**。

为了实现语义化标记，HTML 提供了明确这些区段的专用标签，例如：

- **页眉**：[`<header>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/header)
- **导航栏**：[`<nav>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/nav)
- **主内容**：[`<main>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/main)主内容中还可以有各种子内容区段，可用 [`<article>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/article)、[`<section>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/section) 和 [`<div>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/div)等元素表示
- **侧边栏**：[`<aside>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/aside)。经常放置在 [`<main>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/main) 中
- **页脚**：[`<footer>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/footer)

[**HTML 布局元素细节**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/Structuring_documents#html_%E5%B8%83%E5%B1%80%E5%85%83%E7%B4%A0%E7%BB%86%E8%8A%82)

主要元素的意义：

- [`<main>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/main) 存放*本页面独有*的内容。每个页面上只能用*一次* `<main>`，且直接位于 [`<body>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/body) 中。最好不要把它嵌套进其他元素。
- [`<article>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/article) 包围的内容即一篇文章，与页面其他部分无关（比如一篇博文）。
- [`<section>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/section) 与 `<article>` 类似，但 `<section>` 更适用于组织页面使其按功能（比如迷你地图、一组文章标题和摘要）分块。一般的最佳用法是：以[标题](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/Headings_and_paragraphs)作为开头；也可以把一篇 `<article>` 分成若干部分并分别置于不同的 `<section>` 中，也可以把一个区段 `<section>` 分成若干部分并分别置于不同的 `<article>` 中，取决于上下文。
- [`<aside>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/aside) 包含的内容与主要内容没有直接关系，但可以提供与主要内容间接相关的附加信息（术语条目、作者简介、相关链接，等等）。
- [`<header>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/header) 是简介形式的内容。如果它是 [`<body>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/body) 的子元素，那么就是网站的全局页眉。如果它是 [`<article>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/article) 或[`<section>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/section) 的子元素，那么它是这些部分特有的页眉（此 `<header>` 非彼[标题](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/Webpage_metadata#%E6%B7%BB%E5%8A%A0%E6%A0%87%E9%A2%98)）。
- [`<nav>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/nav) 包含页面主导航功能。其中不应包含二级链接等内容。
- [`<footer>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/footer) 包含了页面的页脚部分。

### 无语义布局标签

- div是块级分隔标签（division），会强制换行
    - 应仅用于找不到更好的块级元素时，或者不想增加特定的意义时。
- span是行级（内）分隔标签
    - 最好只用于无法找到更好的语义元素来包含内容时，或者不想增加特定的含义时

[**换行与水平分割线**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/Structuring_documents#%E6%8D%A2%E8%A1%8C%E4%B8%8E%E6%B0%B4%E5%B9%B3%E5%88%86%E5%89%B2%E7%BA%BF)

- hr：水平分割线
- br：换行标签，它的全称是 **Line Break**
    - 其换行后行间距小于<p>标签创造的间距
    - 类似于markdown里的shfit + enter换行操作

- center将元素在浏览器中居中，不建议使用
- pre有点像eval，将标签内空格原封不动输出，而不是自动忽略，基本用不到
    - 有一个重要用途是：可以取消html默认的压缩和忽略多余空格的这一行为，能够保证标签内的元素保持原有格式

---

### **超链接**

- 通过将文本或其他内容包裹在 [`<a>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/a) 元素内，并给它一个包含网址的 [`href`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/a#href) 属性（也称为**超文本引用**或**目标**，它将包含一个网址）来创建一个基本链接。
  
    ```html
    <p>
      我创建了一个指向
      <a href="https://www.mozilla.org/zh-CN/">Mozilla 主页</a>的链接。
    </p>
    ```
    
    其还可以包裹块级元素和图片：
    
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
    
    [**使用 title 属性添加支持信息**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/Creating_links#%E4%BD%BF%E7%94%A8_title_%E5%B1%9E%E6%80%A7%E6%B7%BB%E5%8A%A0%E6%94%AF%E6%8C%81%E4%BF%A1%E6%81%AF)
    
    你可能要添加到你的链接的另一个属性是 `title`。这旨在包含关于链接的补充信息，例如页面包含什么样的信息或需要注意的事情。
    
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
    

[**页内链接**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/Creating_links#%E6%96%87%E6%A1%A3%E7%89%87%E6%AE%B5)

超链接除了可以链接到文档外，也可以链接到 HTML 文档的特定部分（被称为**文档片段**）。要做到这一点，你必须首先给要链接到的元素分配一个 [`id`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Global_attributes#id) 属性。

```html
<h2 id="Mailing_address">邮寄地址</h2>
```

为了链接到那个特定的 `id`，要将它放在 URL 的末尾，并在前面包含井号（`#`），例如：

```html
<p>
  要提供意见和建议，请将信件邮寄至<a href="contacts.html#Mailing_address"
    >我们的地址</a
  >。
</p>
```

[**绝对 URL 和相对 URL**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/Creating_links#%E7%BB%9D%E5%AF%B9_url_%E5%92%8C%E7%9B%B8%E5%AF%B9_url)

- 绝对路径
    - 指向由其在 Web 上的绝对位置定义的位置，包括[协议](https://developer.mozilla.org/zh-CN/docs/Glossary/Protocol)和[域名](https://developer.mozilla.org/zh-CN/docs/Glossary/Domain_name)。像下面的例子，如果 `index.html` 页面上传到了 `projects` 这一个目录。并且 `projects` 目录位于 web 服务站点的根目录，web 站点的域名为 `https://www.example.com`，那么这个页面就可以通过 `https://www.example.com/projects/index.html` 访问（或者通过 `https://www.example.com/projects/` 来访问，因为在没有指定特定的 URL 的情况下，大多数 web 服务器会默认访问加载 `index.html` 这类页面）
- 相对路径
    - 指向与你链接的文件相关的位置
    
    ```html
    <!-- 上一级目录中的图片 -->
    <img src="../2.jpg">
    
    <!-- 上上一级目录，photo下的文件 -->
    <img src="../../photo/1.png" />    <!-- 每一个../可以理解为一次“cd ..”操作 -->
    ```
    

不建议使用绝对 URL 进行链接。

你需要托管你想要在网站上使用的图像，在比较简单的情况下，通常我们会把网站的图像保存在与 HTML 相同的服务器上。

此外，从维护的角度来说，使用相对 URL 比绝对 URL 更有效率（当你将网站迁移到不同的域名时，你不需要更新所有 URL，使其包含新域名）。在更高级的设置中，你可能会使用[内容分发网络（CDN）](https://developer.mozilla.org/zh-CN/docs/Glossary/CDN)来传递图像。

### 特殊字符

在 HTML 中，字符 `<`、`>`、`"`、`'` 和 `&` 是特殊字符。它们是 HTML 语法本身的一部分。

可用于转义“<” “>” 这样的字符

| 字面字符 | 字符引用等效项 |
| --- | --- |
| < | `&lt;` |
| > | `&gt;` |
| " | `&quot;` |
| ' | `&apos;` |
| & | `&amp;` |

---

# **HTML 中的图片**

要想在网页上放置简单的图像，我们需要使用 [`<img>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/img) 元素。

这个元素是[空元素](https://developer.mozilla.org/zh-CN/docs/Glossary/Void_element)（即无法包含任何子内容和结束标签），它需要两个属性才能起作用：`src` 和 `alt`。`src` 属性包含一个 URL，该 URL 指向要嵌入页面的图像。

`src` 属性可以是相对 URL 或绝对 URL，这与 [`<a>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/a) 元素的 `href` 属性类似。如果没有 `src` 属性，`img` 元素就没有图像可加载。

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

这会给我们一个鼠标悬停提示，和链接标题一样。然而，我们并不推荐它——`title` 有很多无障碍问题，这些问题主要是基于这样一个事实，即屏幕阅读器的支持并不完善，除此之外大多数浏览器都不会显示它，除非你将鼠标悬停在上面。

在HTML中为图片添加[**宽度和高度**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/HTML_images#%E5%AE%BD%E5%BA%A6%E5%92%8C%E9%AB%98%E5%BA%A6)

```html
<img
  src="images/dinosaur.jpg"
  alt="The head and torso of a dinosaur skeleton;
          it has a large head with long sharp teeth"
  width="400"
  height="341" />
```

这样做有一个好处。你页面的 HTML 和图片是分开的资源，由浏览器用相互独立的 HTTP(S) 请求来获取。一旦浏览器接收到 HTML，它就会开始将其显示给用户。如果图片尚未接收到（通常会是这种情况，因为图片文件的大小通常比 HTML 文件大得多），那么浏览器将只渲染 HTML，并在图片接收到后立即更新页面。

当图片加载完成时，浏览器会将图片添加到页面中。由于图片占据空间，浏览器必须将文本向下移动，以适应图片的位置：

这样移动文本对用户来说非常分散注意力，尤其是如果他们已经开始阅读文本的情况下。

如果你在 HTML 中使用 `width` 和 `height` 属性来指定图片的实际大小，那么在下载图片之前，浏览器就知道需要为其留出多少空间。

这样的话，当图片下载完成时，浏览器不需要移动周围的内容。

HTML 的 [`<figure>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/figure) 和 [`<figcaption>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/figcaption) 元素适用于[**通过为图片搭配说明文字的方式来解说图片](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/HTML_images#%E9%80%9A%E8%BF%87%E4%B8%BA%E5%9B%BE%E7%89%87%E6%90%AD%E9%85%8D%E8%AF%B4%E6%98%8E%E6%96%87%E5%AD%97%E7%9A%84%E6%96%B9%E5%BC%8F%E6%9D%A5%E8%A7%A3%E8%AF%B4%E5%9B%BE%E7%89%87)。**

将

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

变为更规范的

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

### 使用 querySelector 选择器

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

# 

# HTML表格

html默认的表格样式没有边框

### 基本表格标签

1. **`<table>`**
    - **作用**：这是定义表格的容器标签。所有其他表格标签都必须放在 `<table>` 和 `</table>` 之间。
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

### [**允许单元格跨越多行和列**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/HTML_table_basics#%E5%85%81%E8%AE%B8%E5%8D%95%E5%85%83%E6%A0%BC%E8%B7%A8%E8%B6%8A%E5%A4%9A%E8%A1%8C%E5%92%8C%E5%88%97)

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

### [**为表格中的列提供共同的样式**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/HTML_table_basics#%E4%B8%BA%E8%A1%A8%E6%A0%BC%E4%B8%AD%E7%9A%84%E5%88%97%E6%8F%90%E4%BE%9B%E5%85%B1%E5%90%8C%E7%9A%84%E6%A0%B7%E5%BC%8F)

不使用<col>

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

[**使用 <col> 应用样式**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/HTML_table_basics#%E4%BD%BF%E7%94%A8_col_%E5%BA%94%E7%94%A8%E6%A0%B7%E5%BC%8F)

可以在 `<col>` 元素上一次性指定信息，而不是像上面这样做。`<colgroup>` 容器就在开始标记 `<table>`下面，`<col>` 元素在 `<colgroup>` 容器内指定。

```html
<table>
  <colgroup>
    <col />
    <col style="background-color: yellow" /> /* 位置对应，这里是第二列*/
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

定义了两个“样式列”，其中一个为第二列每列指定样式信息。没有为第一列设计样式，但仍必须包含一个空白的 `<col>` 元素，否则样式将只应用于第一列。

如果想将样式信息应用于两列，只需包含一个带有 `span` 属性的 `<col>` 元素即可，就像这样：

```html
<colgroup>
  <col style="background-color: yellow" span="2" />
</colgroup>
```

### 表格进阶

这些标签在样式上不会产生很大的变化，但是对视障人士很有帮助。

除了以上四个基础标签，还有一些用于增强表格结构和语义的标签：

1. **`<caption>`**
    - **作用**：为表格定义一个标题。这个标题会显示在表格的上方。
    - **说明**：它必须是 `<table>` 元素的**第一个子元素**。
2. **`<thead>`**
    - **作用**：用于将表格的**表头**部分分组在一起。通常包含一个或多个 `<tr>`，而这些 `<tr>` 里面又包含 `<th>`单元格。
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

其他可用于无障碍的特性

- scope
- id和headers：精准定位每一个单元格

# HTML按钮

```html
<button>点击这里</button>

<!-- 另一种方式 -->
<input type="submit" value="点击这里" />
```

当一个 [`<button>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/button) 元素被放在 `form` 元素中时，它的默认行为是提交表单，只要没有无效数据阻止客户端表单验证。你在之前的基础表单示例中已经见过了这种行为。

注意**自动提交行为会刷新界面**，所以有时候需要阻止这一行为

通过 `<button>` 元素的 `type` 属性可以指定按钮的其他行为：

- `<button type="submit">` 明确声明该按钮是“提交按钮”。一般来说不需要显式声明，除非你的 `<form>` 中包含了多个按钮，并且你想明确表示哪个按钮是用于提交表单的。这种情况非常罕见。
- `<button type="reset">` 创建一个*重置按钮*——这会立即清空表单中输入的所有内容，将表单恢复到初始状态。**不建议使用重置按钮**——在早期的网页中它们比较常见，但通常会造成更多困扰。许多人曾经经历过填写完长长的表单后，不小心点击了“重置”按钮而不是“提交”，结果只能重新填写表单。
- `<button type="button">` 创建一个普通按钮，其行为和 `<form>` 外的按钮一样。正如之前所见，普通按钮默认什么都不做，需要使用 JavaScript 来给它们添加功能。



# HTML5的储存方式

## 本地存储 - localStorage

```jsx
// 根据键名添加数据项
localStorage.setItem(key, value);

// 根据键名从localStorage获取数据
const value = localStorage.getItem(key);

// 根据键名从localStorage移除数据项
localStorage.removeItem(key);

// 清空localStorage中的所有数据
localStorage.clear();
```

**什么时候不应该使用localstorage**

1. 当数据安全性至关重要时
2. 需要存储大量数据时（localstorage存储空间有限，越20MB）
3. 需要存储复杂数据结构时（localstorage仅支持字符串格式）
4. 需要在多设备间同步数据时

**什么时候适合使用localstorage**

1. 没有服务器的情况下
2. 即使丢失也不太重要的数据（例如：用于记住视图选项或用户设置）

本地储存：

- 有可能保存在浏览器内存里，有可能在硬盘里。
- 永久生效，除非手动删除（比如清理垃圾的时候）。
- 可以多窗口共享。


## 会话存储 - sessionStorage

- 保存在内存中。
- **生命周期**为关闭浏览器窗口。也就是说，当窗口关闭时数据销毁。
- 在同一个窗口下数据可以共享。
- sessionStorage空间约5M
