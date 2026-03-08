# 基本格式

```html
<link rel="stylesheet" href="CSS/styles.css">
```

```css
/* 选择器 {属性:值; 属性:值 ...} */ 

p {
    color:red;
    text-align:center;
}
```

## CSS重设

去除元素的自带样式

# CSS基础

## **CSS的单位**

~~CSS中的单位是必须要写的，因为它没有默认单位。~~ 

**在 CSS 中，并非所有属性都必须带单位。**实际上，许多属性支持无单位值。如line-height属性属性可以接受无单位值，作为一个相对属性值



- **绝对单位：** 1 `in`=2.54`cm`=25.4`mm`=72`pt`=6`pc`

各种单位的含义：

- `in`：英寸Inches (1 英寸 = 2.54 厘米)
- `cm`：厘米Centimeters
- `mm`：毫米Millimeters
- `pt`：点Points，或者叫英镑 (1点 = 1/72英寸)
- `pc`：皮卡Picas (1 皮卡 = 12 点)

- **相对单位**
    - `px`：像素
    - `em` 
      - 用于 `margin`、`padding`、`width` 等其他属性时，是相对于**当前元素自身**的字体大小
      - 用于 [`font-size`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/font-size) 时，是相对于父元素的字体大小
      - `rem` 是相对于根元素的字体大小
    - `vh` 和 `vw` 分别相对于视口的高度和宽度。`1vh` 等于视口高度的 1%，`1vw` 则为视口宽度的 1%
    - `lh` 和 `rlh` 是类似于 `em` 和 `rem` 的相对长度单位。`lh` 和 `rlh` 的区别在于，前者是相对于元素自身的行高，而后者是相对于根元素（通常是 `<html>`）的行高。
    - `百分比` ：在许多情况下，百分比与长度的处理方法是一样的。百分比的问题在于，它们总是相对于其他值设置的。例如，如果将元素的字体大小设置为百分比，那么它将是元素父元素字体大小的百分比。如果使用百分比作为宽度值，那么它将是父值宽度的百分比。
    - `fr` ：fraction（比例单位） 的缩写，表示网格容器中可分配空间的一部分，是 CSS Grid 独有的单位

## CSS数学函数

CSS 支持[数学函数](https://developer.mozilla.org/zh-CN/docs/Web/CSS/CSS_Values_and_Units/CSS_Value_Functions#%E6%95%B0%E5%AD%A6%E5%87%BD%E6%95%B0)，它允许我们执行计算，而不是依赖于静态值或在 JavaScript 中进行计算。最常见的数学函数之一是 [`calc()`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/calc)，它允许你执行加法、减法、乘法和除法等操作。

例如，假设我们希望将某个元素的宽度设置为其父容器宽度的 20% 加上 100px。我们无法使用静态值指定此宽度 —— 如果父容器使用百分比宽度（或诸如 `em` 或 `rem` 之类的相对单位），则它会根据使用环境以及其他因素（例如用户的设备或浏览器窗口宽度）而变化。但是，我们可以使用 `calc()` 将该元素的宽度设置为其父容器宽度的 20% 加上 100px。20% 基于父容器（`.wrapper`）的宽度，如果该宽度发生变化，计算结果也会随之变化：

```html
<div class="wrapper">
  <div class="box">我的宽度是计算出来的。</div>
</div>
```

```css
.wrapper {
  width: 400px;
}
.box {
  padding: 1em;
  border-radius: 0.5em;
  border: 5px solid rebeccapurple;
  background-color: lightblue;
  width: calc(20% + 100px);
}
```

CSS 中还有许多其他数学函数可供使用，例如 [`min()`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/min)、[`max()`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/max) 和 [`clamp()`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/clamp)；它们分别允许你从一组值中选择最小、最大或中间值。你还可以使用[三角函数](https://developer.mozilla.org/zh-CN/docs/Web/CSS/CSS_Values_and_Units/CSS_Value_Functions#%E4%B8%89%E8%A7%92%E5%87%BD%E6%95%B0)，例如 [`sin()`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/sin)、[`cos()`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/cos) 和 [`tan()`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/tan)，来计算围绕某点旋转元素的角度，或选择以[色相角度](https://developer.mozilla.org/en-US/docs/Web/CSS/hue)作为参数的颜色。当你需要对某物的移动和外观进行非常精细的控制时，[指数函数](https://developer.mozilla.org/zh-CN/docs/Web/CSS/CSS_Values_and_Units/CSS_Value_Functions#%E6%8C%87%E6%95%B0%E5%87%BD%E6%95%B0)也可用于动画和过渡。

## 颜色

现代计算机支持的标准颜色系统是 24 位色，它通过红、绿、蓝三个通道的不同组合来显示约 1670 万种不同的颜色，每个通道有 256 种不同的值（256 x 256 x 256 = 16,777,216）。

[**十六进制 RGB 值**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/Values_and_units#%E5%8D%81%E5%85%AD%E8%BF%9B%E5%88%B6_rgb_%E5%80%BC)

当使用十六进制描述 RGB 值时，每**一对**十六进制字符代表一个通道（红、绿、蓝）的十进制数值，允许我们为每个通道指定 256 个可用值中的任意一个（16 x 16 = 256）

```css
.one {
  background-color: #02798b;
}

.two {
  background-color: #c55da1;
}

.three {
  background-color: #128a7d;
}
```

[**RGB 值**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/Values_and_units#rgb_%E5%80%BC)

[`rgb()`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/color_value/rgb) 函数接受三个参数，分别表示颜色的**红**、**绿**和**蓝**通道值，还可以选择性地添加一个由斜杠（'/'）分隔的第四个参数来表示不透明度，其方式与十六进制值非常相似。

```css
.one {
  background-color: rgb(2 121 139);
}

.two {
  background-color: rgb(197 93 161);
}

.three {
  background-color: rgb(18 138 125 / 0.9);
}
```

其他表示方式

[HWB](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/Values_and_units#hwb)

在 CSS 中使用色相的一个很好的起点是 [`hwb()`](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/hwb) 函数，它指定了一个 `srgb()` 颜色。颜色的三个成分分别是：

- **色相（Hue）**：颜色的基本色调。它接受一个介于 0 到 360 之间的 [`<hue>`](https://developer.mozilla.org/en-US/docs/Web/CSS/hue) 值，表示色轮上的角度。
- **白度（Whiteness）**：颜色中有多少白色？它接受一个从 `0%`（无白色）到 `100%`（完全白色）的值。
- **黑度（Blackness）**：颜色中有多少黑色？它接受一个从 `0%`（无黑色）到 `100%`（完全黑色）的值。

[HSL](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/Values_and_units#hsl)

与 `hwb()` 函数类似的是 [`hsl()`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/color_value/hsl) 函数，它也指定了一个 `srgb()` 颜色。HSL 使用**色相**，以及**饱和度**和**亮度**：

- **色相（Hue）**
- **饱和度（Saturation）**：颜色的饱和度是多少？它接受一个 0–100% 的值，其中 0 表示无颜色（会显示为灰色），100% 表示完全饱和的颜色。
- **亮度（Lightness）**：颜色的亮度或明度是多少？它接受一个 0–100% 的值，其中 0 表示无亮度（会显示为完全黑色），100% 表示完全亮度（会显示为完全白色）。

`hsl()` 颜色值还可以选择性地添加一个第四个值，用斜杠（`/`）与颜色分隔，表示 alpha 透明度。

## 选择器

### **基本选择器**

- **通用选择器**
  
    ```css
    * {
      text-align: center;
      color: blue;
    }
    ```
    
- **元素（类）选择器**
  
    - 存在很多扩展，基于元素的属性和属性值以类似正则的方式匹配对应的元素
    
        ```css
        h1 {
        }
        ```
    
    - **属性选择器**
    
        - 属于类选择器的拓展
        - 选中包含指定属性对（属性名/属性值）的元素
    
    
        ```html
        <input type="radio" name="vote" value="one">
        <input type="radio" name="vote" value="one">
        ```
        
        ```css
        input[type="radio"] {
        	margin:10px;
        }
        ```
    
- **class 选择器**
    - 代码示例
      
        ```css
        .center {text-align:center;}
        ```

- **id 选择器**
    - 代码示例
      
        ```css
        #para1
        {
            text-align:center;
            color:red;
        }
        ```

- **伪类和伪元素选择器**
    - 伪类（Pseudo class)：以状态不同，位置不同进行更加细致的选择
    - 伪元素（Pseudo element）：对于特定部分进行更加细致的选择
    - 代码示例
      
        ```css
        /* 伪类*/
        a:hover { }
        button:hover { }
        input:disabled { }
        
        /* 伪元素*/
        p::first-line { }
        p::first-letter { }
        ```
        
    - 伪类应用实例：
        - `article p:first-child` ：第一个子元素
        - [`:last-child`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/:last-child) [`:only-child`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/:only-child) [`:invalid`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/:invalid)
        - [`:hover`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/:hover) [`:focus`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/:focus)
    - 伪元素应用实例
        - `article p::first-line` ：第一行
        - `.box::before` ：在特定元素之前
        

---

### **关系选择器(combinator)**

是选择器的组合，跟搭乐高积木一样

- **后代选择器(decendant)**
  
    - 包在内部的子元素，允许嵌套
    
    ```css
    .box p {
      color: red;
    }
    ```
    
- **子代关系选择器(child)**
  
    - 内部但是直接的子元素，不包含嵌套的
    
    ```css
    ul > li {
      border-top: 5px solid red;
    }
    ```
    
- **邻接兄弟(adjacent sibling)**
  
    - 在之后紧挨着的（follow）。注意虽然英文是adjacent sibling具有相邻的意思，但是仅有在之后紧接的才有效，之前的邻接的不算。比如下面，h1前的p不算。
    
    ```css
    body {
      font-family: sans-serif;
    }
    
    h1 + p {
      font-weight: bold;
      background-color: #333;
      color: #fff;
      padding: 0.5em;
    }
    ```
    
- **通用兄弟(general sibling)**
  
    - 在之后但是可以不紧挨着的，不包含嵌套
    
    ```css
    body {
      font-family: sans-serif;
    }
    
    h1 ~ p {
      font-weight: bold;
      background-color: #333;
      color: #fff;
      padding: 0.5em;
    }
    ```
    

## 层叠、继承、优先级

样式优先级

- **来源优先级（从高到低）**
1. **内联样式**（如 **`<h3 style="color: blue;">`**，最高优先级）
2. **内部样式表**（HTML 文件中的 **`<style>`** 标签）
3. **外部样式表**（通过 **`<link>`** 引入）
4. **浏览器默认样式**（最低优先级）

元素优先级：#id > .class > 元素

- **层叠（Cascade）**
    - 如果 **相同优先级** 的样式冲突（例如两个外部样式表），**后加载的样式会覆盖先加载的样式**。
    - 比如：如果外部样式放在内部样式的后面，则外部样式将覆盖内部样式
    - 注意：后者覆盖的规则仅适用于两个选择器相同的情况。如果不同的选择器定义了相同范围内的元素，则不会简单的执行层叠。

- 继承：一些设置在父元素上的 CSS 属性是可以被子元素继承的，有些则不能
    - 有5种属性可以控制继承、初始、浏览器默认等，此处不展开
    - `all` 是 CSS 中的一个简写属性，它可以一次性重置（几乎）所有 CSS 属性为指定的值
      
        ```css
        blockquote {
          background-color: orange;
          border: 2px solid blue;
        }
        
        .fix-this {
          all: unset;
        }
        ```
        
        特别适用于：
        
        - 快速重置组件样式
        - 创建样式隔离的区域
        - 调试时清除样式影响

- [**特异性（Specificity）**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/Handling_conflicts#%E4%BC%98%E5%85%88%E7%BA%A7_2)
    - 一个选择器的优先级可以说是由三个不同的值（或分量）相加，可以认为是百（ID）十（类）个（元素）——三位数的三个位数：
        - **ID**：选择器中包含 ID 选择器则百位得一分。
        - **类**：选择器中包含类选择器、属性选择器或者伪类则十位得一分。
        - **元素**：选择器中包含元素、伪元素选择器则个位得一分。
    - 内联样式相当于千位（1xxx），所以那个内联样式优先级最高

- !important字段会让此属性覆盖其他属性，即使是内联样式
    - 不推荐使用

# CSS背景样式

**背景颜色**

[`background-color`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/background-color) 

定义了 CSS 中任何元素的背景颜色

**背景图像**

[`background-image`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/background-image) 

```css
background-image: url("../assets/header.png");
```

属性可以在一个元素的背景中显示一个图像

[`background-repeat`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/background-repeat) 属性用于控制图像的平铺行为。可用的值是：

- `no-repeat`——阻止背景重复平铺。
- `repeat-x`——仅水平方向上重复平铺。
- `repeat-y`——仅垂直方向上重复平铺。
- `repeat`——默认值，在水平和垂直两个方向重复平铺。

 [`background-size`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/background-size) 属性，它可以设置[长度](https://developer.mozilla.org/zh-CN/docs/Web/CSS/length)或[百分比](https://developer.mozilla.org/zh-CN/docs/Web/CSS/percentage)值，来调整图像的大小以适应背景。

也可以使用关键字：

- `cover`：浏览器将使图像足够大，使它完全覆盖了盒子区域，同时仍然保持其宽高比。在这种情况下，图像的部分区域可能会跳出盒子外。
- `contain`：浏览器会将图像调整到适合框内的尺寸。在这种情况下，如果图像的长宽比与盒子的长宽比不同，你可能会在图像的两边或顶部和底部出现空隙。

[`background-position`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/background-position) 属性允许你选择背景图片出现在它所应用的盒子上的位置。这使用了一个坐标系统，其中方框的左上角是 `(0,0)`，方框沿水平（`x`）和垂直（`y`）轴定位。

- 可以使用像 `top` 和 `right` 这样的关键字
- 或者使用[长度](https://developer.mozilla.org/zh-CN/docs/Web/CSS/length)和[百分比](https://developer.mozilla.org/zh-CN/docs/Web/CSS/percentage)值
- 也可以将关键字与长度或百分比混合在一起
- 在这种情况下，第一个值必须指水平位置或偏移，第二个值指垂直位置。

在盒模型中，背景图像覆盖范围是content和padding区域，不包含margin

# CSS图像

- 可以通过max-width等属性限制图片的溢出
- `object-fit` : cover或contain，类似于背景图片中的用法，全包括或者包含一部分填满窗口

# CSS文本样式

> CSS 属性通常可以分为两类：
**字体样式**: 作用于字体的属性，会直接应用到文本中
**文本布局风格**: 作用于文本的间距以及其他布局功能的属性
> 

代码示例

```css
p{
	font-size: 50px; 		/*字体大小*/
	line-height: 30px;      /*行高*/
	font-family: 幼圆,黑体; 	/*字体类型：如果没有幼圆就显示黑体，没有黑体就显示默认*/
	font-style: italic ;		/*italic表示斜体，normal表示不倾斜*/
	font-weight: bold;	/*粗体*/
	font-variant: small-caps;  /*小写变大写*/
	text-decotation: underline; /*增加下划线*/
}
```

## 字体

### 基本属性

[颜色](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Text_styling/Fundamentals#%E9%A2%9C%E8%89%B2)

```css
p {
  color: red;
}
```

[字体大小](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Text_styling/Fundamentals#%E5%AD%97%E4%BD%93%E5%A4%A7%E5%B0%8F)

最常用的单位是：

- px：绝对单位
- em：父元素大小的比例值
- rem：根父元素大小的比例值

当调整你的文本大小时，将文档 (document) 的基础 `font-size` 设置为 10px 往往是个不错的主意

```css
html {
  font-size: 10px;
}
```

[**字体样式、字体粗细、文本转换和文本装饰**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Text_styling/Fundamentals#%E5%AD%97%E4%BD%93%E6%A0%B7%E5%BC%8F%E3%80%81%E5%AD%97%E4%BD%93%E7%B2%97%E7%BB%86%E3%80%81%E6%96%87%E6%9C%AC%E8%BD%AC%E6%8D%A2%E5%92%8C%E6%96%87%E6%9C%AC%E8%A3%85%E9%A5%B0)

- [`font-style`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/font-style): 用来打开和关闭文本 italic (斜体)。可能的值如下 (你很少会用到这个属性，除非你因为一些理由想将斜体文字关闭斜体状态)：
    - `normal`: 将文本设置为普通字体 (将存在的斜体关闭)
    - `italic`: 如果当前字体的斜体版本可用，那么文本设置为斜体版本；如果不可用，那么会利用 oblique 状态来模拟 italics。
    - `oblique`: 将文本设置为斜体字体的模拟版本，也就是将普通文本倾斜的样式应用到文本中。
- [`font-weight`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/font-weight): 设置文字的粗体大小。这里有很多值可选 (比如 *light*, *normal*, *bold*, *extrabold*, *black*, 等等), 不过事实上你很少会用到 `normal` 和 `bold`以外的值：
    - `normal`, `bold`: 普通或者**加粗**的字体粗细
    - `lighter`, `bolder`: 将当前元素的粗体设置为比其父元素粗体更细或更粗一步。`100`–`900`: 数值粗体值，如果需要，可提供比上述关键字更精细的粒度控制。
- [`text-transform`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/text-transform): 允许你设置要转换的字体。值包括：
    - `none`: 防止任何转型。
    - `uppercase`: 将所有文本转为大写。
    - `lowercase`: 将所有文本转为小写。
    - `capitalize`: 转换所有单词让其首字母大写。
    - `full-width`: 将所有字形转换成全角，即固定宽度的正方形，类似于等宽字体，允许拉丁字符和亚洲语言字形（如中文，日文，韩文）对齐。
- [`text-decoration`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/text-decoration): 设置/取消字体上的文本装饰 (你将主要使用此方法在设置链接时取消设置链接上的默认下划线。) 可用值为：
    - `none`: 取消已经存在的任何文本装饰。
    - `underline`: 文本下划线。
    - `overline`: 文本上划线
    - `line-through`: 穿过文本的线。

 [`text-decoration`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/text-decoration) 是一个缩写形式，它由 [`text-decoration-line`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/text-decoration-line), [`text-decoration-style`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/text-decoration-style) 和 [`text-decoration-color`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/text-decoration-color) 构成。

[**文字阴影**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Text_styling/Fundamentals#%E6%96%87%E5%AD%97%E9%98%B4%E5%BD%B1)

```css
text-shadow: 4px 4px 5px red;
```

四个参数是：水平偏移，垂直偏移，模糊半径，基础颜色

可以采用多重阴影

```css
text-shadow:
  -1px -1px 1px #aaa,
  0px 4px 1px rgba(0, 0, 0, 0.5),
  4px 4px 5px rgba(0, 0, 0, 0.7),
  0px 0px 7px rgba(0, 0, 0, 0.4);
```

### 字体栈

- 由于你无法保证你想在你的网页上使用的字体的可用性 (甚至一个网络字体可能由于某些原因而出错), 你可以提供一个**字体栈** (**font stack**)，这样的话，浏览器就有多种字体可以选择了。只需包含一个 `font-family` 属性，其值由几个用逗号分离的字体名称组成。

```css
p {
  font-family: "Trebuchet MS", Verdana, sans-serif;
}
```

- 在这种情况下，浏览器从列表的第一个开始，然后查看在当前机器中，这个字体是否可用。如果可用，就把这个字体应用到选中的元素中。如果不可用，它就移到列表中的下一个字体，然后再检查。
- 推荐**先放英文字体，后放中文字体**
    - 这样所有的中文，就不能匹配英语字体，就自动的变为后面的中文字体
    - 先放中文字体会导致英文采用中文字体显示
- 如果没有其他选项可用，那么段落将被赋予浏览器的默认衬线字体 - 通常是 Time New Roman(对于 sans-serif 字体不利)

### 默认字体

> 也就是**泛型字体族（Generic Font Families）**
> 
- CSS 定义了 5 个常用的字体名称：`serif`, `sans-serif`, `monospace`, `cursive`, 和 `fantasy`. 这些都是非常通用的，当使用这些通用名称时，使用的字体完全取决于每个浏览器，而且它们所运行的每个操作系统也会有所不同。
- 浏览器会尽力提供一个看上去合适的字体。 `serif`, `sans-serif` 和 `monospace` 是比较好预测的，默认的情况应该比较合理
- `cursive` 和 `fantasy` 是不太好预测的，我们建议使用它们的时候应该稍微注意一些，多多测试。

解释如下：

- **serif**
    - 衬线字体，即有衬线的字体（衬线是指字体笔画尾端的小装饰，存在于某些印刷体字体中）。
- **sans-serif**
    - 无衬线字体。
- **monospace**
    - 等宽字体，指包含的全部字符的宽度相同的字体，通常在编辑代码时使用。
- **cursive**
    - 手写字体，对于英文字符而言通常具有顺滑的连接笔画以模拟手写效果。

### 网页安全字体

说到字体可用性，只有某几个字体通常可以应用到所有系统，因此可以毫无顾忌地使用。这些都是所谓的 **网页安全字体**。

- **Arial (sans-serif)**
    - 通常认为最佳做法还是添加 Helvetica 作为 Arial 的首选替代品，尽管它们的字体面几乎相同，但 Helvetica 被认为具有更好的形状，即使 Arial 更广泛地可用。
- **Courier New (monospace)**
    - 某些操作系统有一个 Courier New 字体的替代（可能较旧的）版本叫 Courier。使用 Courier New 作为 Courier 的首选替代方案，被认为是最佳做法。
- **Georgia (serif)**
- **Times New Roman (serif)**
    - 某些操作系统有一个 Times New Roman 字体的替代（可能较旧的）版本叫 Times。使用 Times 作为 Times New Roman 的首选替代方案，被认为是最佳做法。
- **Trebuchet MS (sans-serif)**
    - 你应该小心使用这种字体——它在移动操作系统上并不广泛。
- **Verdana (sans-serif)**

### [**Web 字体**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Text_styling/Web_fonts#web_%E5%AD%97%E4%BD%93)

回到 IE 版本 6。Web 字体是一种 CSS 特性，允许你指定在访问时随你的网站一起下载的字体文件，这意味着任何支持 Web 字体的浏览器都可以使用你指定的字体。

首先，在 CSS 的开始处有一个[`@font-face`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/@font-face)块，它指定要下载的字体文件：

```css
@font-face {
  font-family: "myFont";
  src: url("myFont.ttf");
}
```

在这个下面，你可以使用 @font-face 中指定的字体种类名称来将你的定制字体应用到你喜欢的任何东西上，比如说：

```css
html {
  font-family: "myFont", "Bitstream Vera Serif", serif;
}
```

更复杂的例子：

```css
@font-face {
  font-family: "ciclefina";
  src: url("fonts/cicle_fina-webfont.eot");
  src:
    url("fonts/cicle_fina-webfont.eot?#iefix") format("embedded-opentype"),
    url("fonts/cicle_fina-webfont.woff2") format("woff2"),
    url("fonts/cicle_fina-webfont.woff") format("woff"),
    url("fonts/cicle_fina-webfont.ttf") format("truetype"),
    url("fonts/cicle_fina-webfont.svg#ciclefina") format("svg");
  font-weight: normal;
  font-style: normal;
}

```

- `font-family`：这一行指定了你想要引用的字体的名称。你可以把它作为你喜欢的任何东西，只要你在你的 CSS 中始终如一地使用它。
- `src`：这些行指定要导入到你的 CSS(`url`部分) 的字体文件的路径，以及每种字体文件的格式 (`format`部分)。后面的部分不是必要的，但是声明它是很有用的，因为它允许浏览器更快地找到可以使用的字体。可以列出多个声明，用逗号分隔——浏览器会搜索并使用它能找到的第一个——因此，最好是把新的、更好的格式比如 WOFF2 放在前面，把偏老的，不是那么好的格式像 TTF 这样的放在后面。唯一的例外是 EOT 字体——他们首先在旧版本的 IE 中修复了几个 bug，这样它就会尝试使用它找到的第一件东西，即使它不能真正使用字体。
- [`font-weight`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/font-weight)/[`font-style`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/font-style): 这些行指定字体的粗细，以及它是否斜体。如果你正在导入相同字体的多个粗细，你可以指定它们的粗细/样式，然后使用不同的[`font-weight`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/font-weight)/[`font-style`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/font-style)来选择它们之间的不同值，而不必调用字体种类不同名称的所有不同成员。Roger Johansson 写的 [@font-face tip: define font-weight and font-style to keep your CSS simple](http://www.456bereastreet.com/archive/201012/font-face_tip_define_font-weight_and_font-style_to_keep_your_css_simple/) 更详细地说明了该做些什么。

[查找字体](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Text_styling/Web_fonts#%E6%9F%A5%E6%89%BE%E5%AD%97%E4%BD%93)

对于本例，我们将使用两种 web 字体，一种用于标题，另一种用于正文文本。首先，我们需要找到包含字体的字体文件。字体是由字体铸造厂创建的，并且存储在不同的文件格式中。 通常有三种类型的网站可以获得字体：

- 免费的字体经销商：这是一个可以下载免费字体的网站 (可能还有一些许可条件，比如对字体创建者的信赖)。比如： [Font Squirre](https://www.fontsquirrel.com/)，[dafont](http://www.dafont.com/) 和 [Everything Fonts](https://everythingfonts.com/)。
- 收费的字体经销商：这是一个收费则字体可用的网站，例如[fonts.com](http://www.fonts.com/)或[myfonts.com](http://www.myfonts.com/)。你也可以直接从字体铸造厂中购买字体，例如[Linotype](https://www.linotype.com/)，[Monotype](http://www.monotype.com/) 或 [Exljbris](http://www.exljbris.com/)。
- 在线字体服务：这是一个存储和为你提供字体的网站，它使整个过程更容易。更多细节见[使用在线字体服务](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Text_styling/Web_fonts#%E4%BD%BF%E7%94%A8%E5%9C%A8%E7%BA%BF%E5%AD%97%E4%BD%93%E6%9C%8D%E5%8A%A1)。

## 文本布局

[**文本对齐**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Text_styling/Fundamentals#%E6%96%87%E6%9C%AC%E5%AF%B9%E9%BD%90)

[`text-align`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/text-align) 

- `left`: 左对齐文本。
- `right`: 右对齐文本。
- `center`: 居中文字
- `justify`: 使文本展开，改变单词之间的差距，使所有文本行的宽度相同。你需要仔细使用，它可以看起来很可怕。特别是当应用于其中有很多长单词的段落时。如果你要使用这个，你也应该考虑一起使用别的东西，比如 [`hyphens`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/hyphens)，打破一些更长的词语。

[**行高**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Text_styling/Fundamentals#%E8%A1%8C%E9%AB%98)

可以接受大多数单位，不过也可以设置一个无单位的值，作为乘数，通常这种是比较好的做法

无单位的值乘以 [`font-size`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/font-size) 来获得 `line-height`。当行与行之间拉开空间，正文文本通常看起来更好更容易阅读。推荐的行高大约是 1.5–2 (双倍间距。) 

ps.

- 文字本身的属性基于行高，不管设定padding和margin都是处于文字外围
- 对于单行文字可以使行高 = content box的高度来使其居中

[**字母和单词间距**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Text_styling/Fundamentals#%E5%AD%97%E6%AF%8D%E5%92%8C%E5%8D%95%E8%AF%8D%E9%97%B4%E8%B7%9D)

[`letter-spacing`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/letter-spacing) 和 [`word-spacing`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/word-spacing) 属性允许你设置你的文本中的字母与字母之间的间距、或是单词与单词之间的间距。你不会经常使用它们，但是可能可以通过它们，来获得一个特定的外观，或者让较为密集的文字更加可读。它们可以接受大多数单位 [length and size units](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/Values_and_units#length_and_size).

```css
p::first-line {
  letter-spacing: 2px;
  word-spacing: 4px;
}
```

## [**列表样式**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Text_styling/Styling_lists#%E4%B8%80%E4%B8%AA%E7%AE%80%E5%8D%95%E7%9A%84%E5%88%97%E8%A1%A8%E7%A4%BA%E4%BE%8B)

[**处理列表间距**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Text_styling/Styling_lists#%E5%A4%84%E7%90%86%E5%88%97%E8%A1%A8%E9%97%B4%E8%B7%9D)

- [`<ul>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/ul) 和 [`<ol>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/ol) 元素含有 `16px`（`1em`）的顶部和底部 [`margin`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/margin) 和 `40px`（`2.5em`）的 [`padding-left`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/padding-left)。
- 列表项（[`<li>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/li) 元素）默认是没有设置间距的。
- [`<dl>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/dl) 元素设置含有 `16px`（`1em`）的顶部和底部 [`margin`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/margin)，但不含内边距。
- [`<dd>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/dd) 元素含有 `40px`（`2.5em`）的 [`margin-left`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/margin-left)。
- 在参考中提到的 [`<p>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/p) 元素设置含有 `16px`（`1em`）的顶部和底部 [`margin`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/margin)——与其他的列表类型相同。

当为列表添加样式时，你需要调整样式，使其保持与周围元素相同的垂直间距（例如段落和图片，有时称为垂直节奏）和相互间的水平间距

[列表特定样式](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Text_styling/Styling_lists#%E5%88%97%E8%A1%A8%E7%89%B9%E5%AE%9A%E6%A0%B7%E5%BC%8F)

这三个属性可以在 [`<ul>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/ul) 或 [`<ol>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/ol) 元素上设置：

- [`list-style-type`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/list-style-type)：设置用于列表的项目符号的类型，例如无序列表的方形或圆形项目符号，或有序列表的数字、字母或罗马数字。
- [`list-style-position`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/list-style-position)：设置在每个项目开始之前，项目符号是出现在列表项内，还是出现在其外。
- [`list-style-image`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/list-style-image)：允许为项目符号使用自定义图片，而不是简单的方形或圆形。

[管理列表计数](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Text_styling/Styling_lists#%E7%AE%A1%E7%90%86%E5%88%97%E8%A1%A8%E8%AE%A1%E6%95%B0)

有时，你可能想在有序列表上进行不同的计数方式。例如：从 1 以外的数字开始，或从后面倒数，或者按大于 1 的步长计数。HTML 和 CSS 有一些工具可以帮助你：

[start](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Text_styling/Styling_lists#start)

[`start`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/ol#start) 属性允许你从 1 以外的数字开始计数。以下示例：

```html
<ol start="4">
  <li>Toast pita, leave to cool, then slice down the edge.</li>
  <li>
    Fry the halloumi in a shallow, non-stick pan, until browned on both sides.
  </li>
  <li>Wash and chop the salad.</li>
  <li>Fill pita with salad, hummus, and fried halloumi.</li>
</ol>
```

[reversed](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Text_styling/Styling_lists#reversed)

[`reversed`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/ol#reversed) 属性将使列表反向计数。以下示例：

```html
<ol start="4" reversed>
  <li>Toast pita, leave to cool, then slice down the edge.</li>
  <li>
    Fry the halloumi in a shallow, non-stick pan, until browned on both sides.
  </li>
  <li>Wash and chop the salad.</li>
  <li>Fill pita with salad, hummus, and fried halloumi.</li>
</ol>
```

**备注：** 如果反向计数的列表项数比 `start` 属性的值还要多，计数将继续到零并向负数方向增加。

[value](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Text_styling/Styling_lists#value)

[`value`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/ol#value) 属性允许设置列表项指定数值，以下示例：

```html
<ol>
  <li value="2">Toast pita, leave to cool, then slice down the edge.</li>
  <li value="4">
    Fry the halloumi in a shallow, non-stick pan, until browned on both sides.
  </li>
  <li value="6">Wash and chop the salad.</li>
  <li value="8">Fill pita with salad, hummus, and fried halloumi.</li>
</ol>
```

## [**格式化链接**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Text_styling/Styling_links#%E8%AE%A9%E6%88%91%E4%BB%AC%E6%9D%A5%E7%9C%8B%E4%B8%80%E4%BA%9B%E9%93%BE%E6%8E%A5)

[**链接状态**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Text_styling/Styling_links#%E9%93%BE%E6%8E%A5%E7%8A%B6%E6%80%81)

链接存在时处于不同的状态，每一个状态都可以用对应的[伪类](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/Basic_selectors#%E4%BC%AA%E7%B1%BB)来应用样式：

- **Link**：有目的地的链接（即不只是一个具名锚点），使用 [`:link`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/:link) 伪类来应用样式。
- **Visited**：已访问过（存在于浏览器历史记录中）的链接，使用 [`:visited`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/:visited) 伪类来应用样式。
- **Hover**：被用户鼠标指针悬停的链接，使用 [`:hover`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/:hover) 伪类来应用样式。
- **Focus**：被选中的链接（比如通过键盘的 Tab 移动到这个链接，或者使用像 [`HTMLElement.focus()`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/focus) 这样的方法编程地聚焦链接），使用 [`:focus`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/:focus) 伪类来应用样式。
- **Active**：激活（如点击）的链接，使用 [`:active`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/:active) 伪类来应用样式。

[默认样式](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Text_styling/Styling_links#%E9%BB%98%E8%AE%A4%E6%A0%B7%E5%BC%8F)

默认链接具有以下属性：

- 链接以下划线表示。
- 未访问链接为蓝色。
- 已访问链接为紫色。
- 悬停链接时，鼠标指针会变成一个小手图标。
- 聚焦链接的周围有一个轮廓——按下键盘上的制表符键，就能聚焦本页面上的链接。
- 活动链接为红色。尝试在点击链接时按住鼠标键。

[默认顺序](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Text_styling/Styling_links#%E5%B0%86%E6%A0%B7%E5%BC%8F%E5%BA%94%E7%94%A8%E5%88%B0%E4%B8%80%E4%BA%9B%E9%93%BE%E6%8E%A5)
这几个规则的顺序是有意义的，因为链接的样式是建立在另一个样式之上的，比如，第一个规则的样式也会在后面的规则中生效，一个链接被激活的时候，它也是处于悬停状态的。如果你搞错了顺序，那么就可能不会产生正确的效果。要记住这个顺序，你可以尝试这样帮助记忆：**L**o**V**e **F**ears **HA**te。

```css
a {
}

a:link {
}

a:visited {
}

a:focus {
}

a:hover {
}

a:active {
}

```

[**在链接中包含图标**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Text_styling/Styling_links#%E5%9C%A8%E9%93%BE%E6%8E%A5%E4%B8%AD%E5%8C%85%E5%90%AB%E5%9B%BE%E6%A0%87)

```css
a[href^="http"] {
  background: url("external-link-52.png") no-repeat 100% 0;
  background-size: 16px 16px;
  padding-right: 19px;
}
```

这里，我们在外部链接上插入了一个自定义背景图片，设置 [`padding-right`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/padding-right) ，为背景图片留出空间，这样就不会让它和文本重叠了。

如果你正确编写你的 [HTML 链接](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Structuring_content/Creating_links)，你应该只会在外部链接上使用绝对 URL，如果链接是链接你的站点的其他部分，那么使用相对链接是更加高效的。因此“http”文本应该只出现在外部链接上，为此我们可以使用一个[属性选择器](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/Basic_selectors#%E6%A0%87%E7%AD%BE%E5%B1%9E%E6%80%A7%E9%80%89%E6%8B%A9%E5%99%A8)——`a[href^="http"]`——选中 [`<a>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/a) 元素，但是这样只会选中那些拥有 [`href`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/a#href) 属性，且属性的值以“http”开头的 [`<a>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/a) 元素。

# 盒模型

## [**盒模型的构成**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/Box_model#%E7%9B%92%E6%A8%A1%E5%9E%8B%E7%9A%84%E5%90%84%E4%B8%AA%E9%83%A8%E5%88%86)

其构成包含如下部分

- **内容盒子（content)**：显示内容的区域；使用 [`inline-size`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/inline-size) 和 [`block-size`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/block-size) 或 [`width`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/width) 和 [`height`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/height) 等属性确定其大小。
- **内边距**：填充位于内容周围的空白处；使用 [`padding`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/padding) 和相关属性确定其大小。
- **边框**：边框盒子包住内容和任何填充；使用 [`border`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/border) 和相关属性确定其大小。
- **外边距**：外边距是最外层，其包裹内容、内边距和边框，作为该盒子与其他元素之间的空白；使用 [`margin`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/margin) 和相关属性确定其大小。

---

## [**外边距、内边距和边框**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/Box_model#%E5%A4%96%E8%BE%B9%E8%B7%9D%E3%80%81%E5%86%85%E8%BE%B9%E8%B7%9D%E5%92%8C%E8%BE%B9%E6%A1%86)

[**外边距**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/Box_model#%E5%A4%96%E8%BE%B9%E8%B7%9D)

> 外边距是盒子周围一圈看不到的空间。它会把其他元素退推离盒子。外边距属性值可以为正也可以为负。在盒子一侧设置负值会导致盒子和页面上的其他内容重叠。
> 
- **外边距折叠**
    - 两个正外边距将合并为一个外边距。其大小等于最大的单个外边距。
    - 两个负外边距会折叠，并使用最小（离零最远）的值。
    - 如果其中一个外边距为负值，其值将从总值中*减去*。

[边框](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/Box_model#%E8%BE%B9%E6%A1%86)

边框是在边距和填充盒子之间绘制的。

如果你正在使用标准的盒模型，边框的大小将添加到框的宽度和高度。

如果你使用的是替代盒模型，边框越大会使内容框越小，因为它会占用一些可用的宽度和高度。

[内边距](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/Box_model#%E5%86%85%E8%BE%B9%E8%B7%9D)

内边距位于边框和内容区域之间，用于将内容推离边框。与外边距不同，**内边距不能为负数**。任何应用于元素的背景都会显示在内边距后面。

**PS**

- 使用百分比作为元素外边距（margin）或填充（padding）的单位时，值是以包含块的**内联尺寸**进行计算的，也就是块的的水平宽度（**width**）。无论方向（水平或垂直）。
- 可以指定min-和max-来给出元素固定尺寸限制

---

## [盒子两种显示类型](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/Box_model#%E5%8C%BA%E5%9D%97%E7%9B%92%E5%AD%90%E4%B8%8E%E8%A1%8C%E5%86%85%E7%9B%92%E5%AD%90)

[外部显示类型](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/Box_model#%E5%A4%96%E9%83%A8%E6%98%BE%E7%A4%BA%E7%B1%BB%E5%9E%8B)

1.一个拥有 `block` 外部显示类型的盒子会表现出以下行为：

- 盒子会产生换行。
- [`width`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/width) 和 [`height`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/height) 属性可以发挥作用。
- 内边距、外边距和边框会将其他元素从当前盒子周围“推开”。
- 如果未指定 [`width`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/width)，方框将沿行向扩展，以填充其容器中的可用空间。在大多数情况下，盒子会变得与其容器一样宽，占据可用空间的 100%。
- 纵向方向`height` 会随着内容增加自动拓展，除非指定固定值

某些 HTML 元素，如 `<h1>` 和 `<p>`，默认使用 `block` 作为外部显示类型。

2.一个拥有 `inline` 外部显示类型的盒子会表现出以下行为：

- 盒子不会产生换行。
- [`width`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/width) 和 [`height`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/height) 属性将不起作用。
- 垂直方向的内边距、外边距以及边框会被应用但是不会把其他处于 `inline` 状态的盒子推开。
- 水平方向的内边距、外边距以及边框会被应用且会把其他处于 `inline` 状态的盒子推开。

某些 HTML 元素，如 `<a>`、 `<span>`、 `<em>` 以及 `<strong>`，默认使用 `inline` 作为外部显示类型。

3.[**display: inline-block**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/Box_model#%E4%BD%BF%E7%94%A8_display_inline-block)

`display: inline-block` 是 `display` 的一个特殊值，它提供了介于 `inline` 和 `block` 之间的中间位置。如果不希望项目换行，

使用 `width` 和 `height`值，但是不换行，避免inline的重叠现象

[内部显示类型](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/Box_model#%E5%86%85%E9%83%A8%E6%98%BE%E7%A4%BA%E7%B1%BB%E5%9E%8B)

盒子还有*内部*显示类型，它决定了盒子内元素的布局方式。

区块和行内布局是网络上的默认行为方式。默认情况下，在没有任何其他指令的情况下，方框内的元素也会以[**标准流**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Introduction)的方式布局，并表现为区块或行内盒子。

可以通过设置 `display: flex;` 来更改内部显示类型。该元素仍将使用外部显示类型 `block` 但内部显示类型将变为 `flex`。该方框的任何直接子代都将成为弹性（flex）项，并按照[弹性盒子](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Flexbox)规范执行。

---

## [**CSS的两种基本盒模型**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/Box_model#%E4%BB%80%E4%B9%88%E6%98%AF_css_%E7%9B%92%E6%A8%A1%E5%9E%8B%EF%BC%9F)

[**CSS 标准盒模型**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/Box_model#css_%E6%A0%87%E5%87%86%E7%9B%92%E6%A8%A1%E5%9E%8B)

- Content + padding + border 构成盒子大小
    - 设置的`inline-size` 和 `block-size`（或 `width` 和 `height`）属性值定义的是内容盒子（content）的大小
- 外边距不计入盒子的实际大小，只影响盒子外的空间

[**CSS 替代盒模型**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Styling_basics/Box_model#css_%E6%9B%BF%E4%BB%A3%E7%9B%92%E6%A8%A1%E5%9E%8B)

```css
.box {
  box-sizing: border-box;
}
```

- 任何宽度都是页面上可见方框的宽度。内容区域的宽度是该宽度减去填充和边框的宽度。无需将边框和内边距相加，即可获得盒子的实际大小。
    - 设置的`inline-size` 和 `block-size`（或 `width` 和 `height`）属性值定义的是盒子的实际大小，任何borde，padding都是在可见范围上占用，挤占conten盒子的空间
    - 盒子的大小保持固定

# CSS 布局

CSS的布局技术概一览，对应MDN链接：

- [正常布局流](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Introduction#%E6%AD%A3%E5%B8%B8%E5%B8%83%E5%B1%80%E6%B5%81)
- [display 属性](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Introduction#display_%E5%B1%9E%E6%80%A7)
- [弹性盒子](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Introduction#%E5%BC%B9%E6%80%A7%E7%9B%92%E5%AD%90)
- [Grid 布局](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Introduction#grid_%E5%B8%83%E5%B1%80)
- [浮动](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Introduction#%E6%B5%AE%E5%8A%A8)
- [定位技术](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Introduction#%E5%AE%9A%E4%BD%8D%E6%8A%80%E6%9C%AF)
- [表格布局](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Introduction#%E8%A1%A8%E6%A0%BC%E5%B8%83%E5%B1%80)
- [多列布局](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Introduction#%E5%A4%9A%E5%88%97%E5%B8%83%E5%B1%80)
- [总结](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Introduction#%E6%80%BB%E7%BB%93)

## [**正常布局流**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Introduction#%E6%AD%A3%E5%B8%B8%E5%B8%83%E5%B1%80%E6%B5%81)

正常布局流（normal flow）是指在不对页面进行任何布局控制时，浏览器默认的 HTML 布局方式。

块元素内容的布局方向被描述为**块方向**。块方向在英语等具有水平书写模式(writing mode) 的语言中垂直运行。

**简单来说就是块级元素会自动换行，按照列在源代码中出现的顺序纵向排列**

下列布局技术会覆盖默认的布局行为：

- [**`display`**](https://developer.mozilla.org/zh-CN/docs/Web/CSS/display) 属性 — 标准的 value，比如`block`, `inline` 或者 `inline-block` 元素在正常布局流中的表现形式. 接着是全新的布局方式，通过设置`display`的值，比如 [CSS Grid](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Grids)和 [Flexbox](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Flexbox).
- **浮动**——应用 [**`float`**](https://developer.mozilla.org/zh-CN/docs/Web/CSS/float) 值，诸如 `left` 能够让块级元素互相并排成一行，而不是一个堆叠在另一个上面。
- [**`position`**](https://developer.mozilla.org/zh-CN/docs/Web/CSS/position) 属性 — 允许你精准设置盒子中的盒子的位置，正常布局流中，默认为 `static` ，使用其他值会引起元素不同的布局方式，例如将元素固定到浏览器视口的左上角。
- **表格布局**— 表格的布局方式可以用在非表格内容上，可以使用`display: table`和相关属性在非表元素上使用。
- **多列布局**— 这个 [Multi-column layout](https://developer.mozilla.org/zh-CN/docs/Web/CSS/CSS_multicol_layout) 属性可以让块按列布局，比如报纸的内容就是一列一列排布的。

## Display和**Visibility**

通过设定

```css
display: none;
visibility: hidden;
```

都可以隐藏一个元素，其区别在于：

- `display: none`会将这个元素彻底从文档流（正常布局流）中移除。表现为这一块直接消失，后面的元素会紧跟上填补其原来占有的区域。
- `visibility: hidden;` 仅仅是让这个元素不可见，仍保留其在文档流中的位置。表现为其原有位置上的元素消失，变成空白，但是所有元素还在之前的位置上不变。

## **浮动**

> 最初，引入 [`float`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/float) 属性是为了能让 Web 开发人员实现简单的布局，包括在一列文本中浮动的图像，文字环绕在它的左边或右边，如报纸版面。但 Web 开发人员很快意识到，任何东西都可以浮动，而不仅仅是图像，所以浮动的使用范围扩大了。
> 

> 目前出现了更新更好的页面布局技术，所以使用浮动来进行页面布局应被看作[传统的布局方法](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Legacy_Layout_Methods)。
> 

- float的元素脱离正常的文档布局流
- 文字会自动环绕float元素
- 我们可以在浮动元素上应用 margin，将文字推开，但不能在文字上应用 margin 将浮动元素推走。这是因为浮动的元素脱离了正常文档流，紧随其后的元素排布在它的“后方”



`float`属性有四个可选值：

- `left` - 元素向左浮动
- `right` - 元素向右浮动
- `none` - 默认值，不浮动
- `inherit` - 继承父元素的float值

[**清除浮动**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Floats#%E6%B8%85%E9%99%A4%E6%B5%AE%E5%8A%A8)

一个浮动元素会被移出正常文档流，且其他元素会显示在它的下方。如果我们不想让剩余元素也受到浮动元素的影响，我们需要 *停止* 它；这是通过添加 [`clear`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/clear) 属性实现的。

添加这个属性的元素会停止浮动行为。

`clear` 属性接受下列值：

- `left`：停止任何活动的左浮动
- `right`：停止任何活动的右浮动
- `both`：停止任何活动的左右浮动

一个常见的异常问题是：[**清除浮动元素周围的盒子**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Floats#%E6%B8%85%E9%99%A4%E6%B5%AE%E5%8A%A8%E5%85%83%E7%B4%A0%E5%91%A8%E5%9B%B4%E7%9A%84%E7%9B%92%E5%AD%90)

也就是说包含浮动元素的父容器**的高度可能会“塌陷”**

有以下3中解决方案：

- [clearfix 小技巧](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Floats#clearfix_%E5%B0%8F%E6%8A%80%E5%B7%A7)：兼容性最佳
- [使用 overflow](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Floats#%E4%BD%BF%E7%94%A8_overflow)
- [display: flow-root](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Floats#display_flow-root)：创建新的 BFC (Flow Root)

其中第三种是较为现代的方案，且没有副作用。

**关于BFC（块格式化上下文）**

overflow: hidden 和 display: flow-root方法都通过触发一种叫做**块格式化上下文（BFC，Block Formatting Context）**的机制来工作。

你可以把BFC想象成父元素内部的一个**独立的布局容器**。这个容器有一个特点：它会自动拉伸高度以包裹住其内部的**所有内容，包括浮动元素**。这样就解决了高度塌陷的问题。

## 定位

> 定位 (positioning) 能够让我们把一个元素从它原本在正常布局流 (normal flow) 中应该在的位置移动到另一个位置。定位 (positioning) 并不是一种用来给你做主要页面布局的方式，它更像是让你去管理和微调页面中的一个特殊项的位置。
> 

> 定位的整个想法是允许我们覆基本文档流行为，以产生有趣的效果。

如果你想稍微改变布局中一些盒子的位置，使它们的默认布局流程位置稍微有点古怪，不舒服的感觉呢？那么定位是你的工具

或者，如果你想要创建一个浮动在页面其他部分顶部的 UI 元素，并且/或者始终停留在浏览器窗口内的相同位置，无论页面滚动多少？定位使这种布局工作成为可能。
- 分类
    - [**静态定位**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Positioning#%E9%9D%99%E6%80%81%E5%AE%9A%E4%BD%8D)
    - [**相对定位**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Positioning#%E7%9B%B8%E5%AF%B9%E5%AE%9A%E4%BD%8D)
    - [**绝对定位**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Positioning#%E7%BB%9D%E5%AF%B9%E5%AE%9A%E4%BD%8D)
    - [**固定定位**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Positioning#%E5%9B%BA%E5%AE%9A%E5%AE%9A%E4%BD%8D)
    - [**position: sticky**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Positioning#position_sticky)
- [**介绍 z-index**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Positioning#%E4%BB%8B%E7%BB%8D_z-index)

**1.[静态定位](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Positioning#%E9%9D%99%E6%80%81%E5%AE%9A%E4%BD%8D)**

态定位是每个元素获取的默认值——它只是意味着“将元素放入它在文档布局流中的正常位置——这里没有什么特别的。

**2.[相对定位](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Positioning#%E7%9B%B8%E5%AF%B9%E5%AE%9A%E4%BD%8D)**

它与静态定位非常相似，占据在正常的文档流中。但是可以通过设定距离修改它相对于**原本文档流的位置。**

```css
position: relative;
top: 30px;
left: 30px;
```

**3.[绝对定位](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Positioning#%E7%BB%9D%E5%AF%B9%E5%AE%9A%E4%BD%8D)**

绝对定位的元素不再存在于正常文档布局流中。相反，它坐在它自己的层独立于一切。

这是非常有用的：这意味着我们可以创建不干扰页面上其他元素的位置的隔离的 UI 功能。例如，弹出信息框和控制菜单；翻转面板；可以在页面上的任何地方拖放的 UI 功能……

```css
position: absolute;
```

绝对元素的包含元素

绝对定位中，[`top`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/top)，[`bottom`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/bottom)，[`left`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/left)和[`right`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/right)以不同的方式生效。它们指定元素应距离每个**包含元素**的边的距离

绝对元素的包含元素是一个很特殊的概念，他不是单纯的寻找父元素，参考[**定位上下文](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Positioning#%E5%AE%9A%E4%BD%8D%E4%B8%8A%E4%B8%8B%E6%96%87)。**

**其定位基准是「最近的非 `static`定位的祖先元素」，也就是所谓的包含元素（包含块）。**

那么如果在所有祖先元素中都没有找到这样一个非 `static` 定位的元素，那么这个绝对定位元素的「包含块」就是 `<html>` 元素（或者说初始包含块）其原点位于整个浏览器视口（viewport）的左上角 (0,0) 位置。

4.[**固定定位**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Positioning#%E5%9B%BA%E5%AE%9A%E5%AE%9A%E4%BD%8D)

还有一种类型的定位覆盖——fixed。这与绝对定位的工作方式完全相同，只有一个主要区别：绝对定位将元素固定在相对于其位置最近的祖先。（如果没有，则为初始包含它的块）而固定定位固定元素则是相对于浏览器视口本身。这意味着你可以创建固定的有用的 UI 项目，如持久导航菜单。

```css
h1 {
  position: fixed;
  top: 0;
  width: 500px;
  margin: 0 auto;
  background: white;
  padding: 10px;
}
```

标题会固定在顶部，无论怎么滚动页面

fixed类型不需要将父元素position改为非静态

- **`position: fixed`** 的定位基准**永远是视口（viewport）**（浏览器窗口）。
- 它**完全忽略**所有祖先元素，无论父元素是否设置了 `position: relative`、`absolute` 或其他任何定位方式。

5.[**position: sticky**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Positioning#position_sticky)

它基本上是相对位置和固定位置的混合体，它允许被定位的元素表现得像相对定位一样，直到它滚动到某个阈值点（例如，从视口顶部起 10 像素）为止，此后它就变得固定了。

```css
.positioned {
  position: sticky;
  top: 30px;
  left: 30px;
}
```

 [**z-index**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Positioning#%E4%BB%8B%E7%BB%8D_z-index)

> 当元素开始重叠，什么决定哪些元素出现在其他元素的顶部？
> 

[`z-index`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/z-index)属性是对 z 轴的参考

- 其生效的前提是元素的positon属性不是static
- 具有非static定位属性的元素自动获得z-index= 0，比静态元素高一层
- z-index的默认值为 auto
- z-index 只接受无单位索引值，且需要是整数（负数也包括）

较高的值将高于较低的值，这取决于你使用的值。使用 2 和 3 将产生与 300 和 40000 相同的效果。

建议尽量不用，因为在元素很多的时候会出现需要循环更新z-index值的情况

## 弹性盒子（Flex）

> 长久以来，CSS 布局中唯一可靠且跨浏览器兼容的创建工具只有 [floats](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Floats) 和 [positioning](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Positioning)。这两个工具大部分情况下都很好使，但是在某些方面它们具有一定的局限性，让人难以完成任务。
> 

### [**Flex 模型说明**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Flexbox#flex_%E6%A8%A1%E5%9E%8B%E8%AF%B4%E6%98%8E)

采用Flex布局的元素，称为Flex容器（flex container），简称”容器”。它的所有子元素自动成为容器成员，称为Flex项目（flex item），简称”项目”。

![](https://www.runoob.com/wp-content/uploads/2015/07/3791e575c48b3698be6a94ae1dbff79d.png)

容器默认存在两根轴：

- 水平的主轴（main axis）和垂直的交叉轴（cross axis）。
- 主轴的开始位置（与边框的交叉点）叫做main start，结束位置叫做main end；
- 交叉轴的开始位置叫做cross start，结束位置叫做cross end。

项目默认沿主轴排列。单个项目占据的主轴空间叫做main size，占据的交叉轴空间叫做cross size。

### **布局属性**

- flex-direction
  
    指定主轴的方向（弹性盒子子类放置的方向），它的默认值是 `row` 。这使得它们在按你浏览器的默认语言方向排成一排。
    
    ```css
    .box {
      flex-direction: row | row-reverse | column | column-reverse;
    }
    
    /* row（默认值）：主轴为水平方向，起点在左端。
    row-reverse：主轴为水平方向，起点在右端。
    column：主轴为垂直方向，起点在上沿。
    column-reverse：主轴为垂直方向，起点在下沿。 */
    ```
    
- flex-wrap
  
    当你在布局中使用定宽或者定高的时候，可能会出现问题即处于容器中的弹性盒子子元素会溢出，破坏了布局。此时使用这个属性进行换行。
    
    ```css
    .box{
      flex-wrap: nowrap | wrap | wrap-reverse;
    }
    
    /* nowrap（默认）：不换行。
    wrap：换行，第一行在上方。
    wrap-reverse：换行，第一行在下方。 */
    ```
    
- flex-flow
    - 是flex-direction属性和flex-wrap属性的简写形式，默认值为row nowrap。可以让代码更简洁。
    
    ```css
    .box {
      flex-flow: <flex-direction> <flex-wrap>;
    }
    
    .container {
      display: flex;
      flex-flow: row wrap; /* 水平排列，超出换行 */
    }
    ```
    
- justify-content
    - 在主轴上的对齐方式，也就是说在主轴上item的排列方式
    
    ```css
    .box {
      justify-content: flex-start | flex-end | center | space-between | space-around;
    }
    
    /*
    flex-start（默认值）：左对齐
    flex-end：右对齐
    center： 居中
    space-between：两端对齐，项目之间的间隔都相等。
    space-around：每个项目两侧的间隔相等。所以，项目之间的间隔比项目与边框的间隔大一倍。 
    */
    ```
    
- align-items
    - item在交叉轴上的位置摆放
    
    ```css
    .box {
      align-items: flex-start | flex-end | center | baseline | stretch;
    }
    
    /*
    stretch（默认值）：如果项目未设置高度或设为auto，将占满整个容器的高度。 
    flex-start：交叉轴的起点对齐。
    flex-end：交叉轴的终点对齐。
    center：交叉轴的中点对齐。
    baseline: 项目的第一行文字的基线对齐。
    */
    ```
    
- align-content
    - align-content属性定义了多根轴线的对齐方式（并非上文的属性组合简写）
    - 在处理多行内容在交叉轴上的排列方式时，与align-items有不同的表现
    - **前提条件**：
        - 容器必须允许换行（flex-wrap: wrap 或 wrap-reverse）。
        - 子项确实分成了**多行**。
        - 如果只有一行，align-content **不会生效**（这时用 align-items）。
    
    ```css
    .box {
      align-content: flex-start | flex-end | center | space-between | space-around | stretch;
    }
    
    /* 
    stretch（默认值）：轴线占满整个交叉轴。
    flex-start：与交叉轴的起点对齐。
    flex-end：与交叉轴的终点对齐。
    center：与交叉轴的中点对齐。
    space-between：与交叉轴两端对齐，轴线之间的间隔平均分布。
    space-around：每根轴线两侧的间隔都相等。所以，轴线之间的间隔比轴线与边框的间隔大一倍。
    space-evenly: 任意两个item之间（以及与边缘之间的）间距相等。
    */
    
    ```
    

### **项目属性（item）**

- order
    - order属性定义项目的排列顺序。数值越小，排列越靠前，默认为0
    
    ```css
    .item {
      order: <integer>;
    }
    ```
    
- flex-grow
    - flex-grow属性定义项目的放大比例，默认为0，即如果存在剩余空间，也不放大。
    - 如果所有项目的flex-grow属性都为1，则它们将等分剩余空间（如果有的话）。如果一个项目的flex-grow属性为2，其他项目都为1，则前者占据的剩余空间将比其他项多一倍。
    
    ```css
    .item {
      flex-grow: <number>; /* default 0 */
    }
    ```
    
- flex-shrink
    - flex-shrink属性定义了项目的缩小比例，默认为1，即如果空间不足，该项目将缩小。
    - 如果所有项目的flex-shrink属性都为1，当空间不足时，都将等比例缩小。如果一个项目的flex-shrink属性为0，其他项目都为1，则空间不足时，前者不缩小。
    - 负值对该属性无效。
    
    ```css
    .item {
      flex-shrink: <number>; /* default 1 */
    }
    ```
    
- flex-basis
    - flex-basis属性定义了在分配多余空间之前，项目占据的主轴空间（main size），也就是最小空间。浏览器根据这个属性，计算主轴是否有多余空间。它的默认值为auto，即项目的本来大小。
    - 取值：
        - `auto`: 默认值。项目以其自身的内容大小或设置的 `width`/`height` 属性作为初始大小。
        - `长度值`: 如 `250px`, `10em`, `30%`。直接指定一个明确的初始大小。
        - `content`: 以项目内容的大小为初始大小（忽略设置的 `width`/`height`），浏览器支持略差。

```css
.item {
	flex-basis: <length>
}
```

- flex
    - flex属性是flex-grow, flex-shrink 和 flex-basis的简写，后两个属性可选。
    - 默认值为0 1 auto，代表有剩余空间时不自动扩张，空间不足时自动等比缩小
    - 该属性有两个快捷值：auto (1 1 auto) 和 none (0 0 auto)。
    - 建议优先使用这个属性，而不是单独写三个分离的属性，因为浏览器会推算相关值。
    
    ```css
    .item {
      flex: [flex-grow] [flex-shrink] [flex-basis];
    }
    ```
    
- align-self
    - align-self属性可覆盖align-items属性，允许单个项目有与其他项目不一样的对齐方式。默认值为auto，表示继承父元素的align-items属性，如果没有父元素，则等同于stretch。
    - 该属性可能取6个值，除了auto，其他都与align-items属性完全一致。
    
    ```
    .item {
      align-self: auto | flex-start | flex-end | center | baseline | stretch;
    }
    ```
    

### 小技巧

```css
flex:1; /* 所有项目等分空间*/
```

等价于flex: 1 1 0%

核心是**`flex-basis: 0%`** 这意味着浏览器在分配空间之前，会将这个项目的**初始大小视为 0**。它完全放弃了项目本身内容大小（如 `width`）或 `auto` 时的默认大小。

效果是让一个 Flex 项目忽略其自身内容大小，并与其兄弟姐妹一起，按 `flex-grow` 的比例瓜分 Flex 容器的全部可用空间。

当容器内只有两个元素时，space-between可以让这两个元素紧贴两边

```css
        header {
            display: flex;
            justify-content: space-between; /* 关键 */
            align-items: center;
        }
```

## 网格布局（Grid)

网格是由一系列水平及垂直的线构成的一种布局模式。根据网格，我们能够将设计元素进行排列，帮助我们设计一系列具有固定位置以及宽度的元素的页面，使我们的网站页面更加统一。

一个网格通常具有许多的**列（column）与行（row）**，以及行与行、列与列之间的间隙，这个间隙一般被称为**沟槽（gutter）**。

首先，我们通过把容器的 [`display`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/display) 属性设置为 `grid` ,来定义一个网格。与弹性盒子一样，将父容器改为网格布局后，他的直接子项会变为网格项。

与弹性盒子不同的是，在定义网格后，网页并不会马上发生变化。因为 `display: grid` 的声明只创建了一个只有一列的网格，所以子项还是会像正常布局流那样，自上而下、一个接一个的排布。

[网格间隙](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Grids#%E7%BD%91%E6%A0%BC%E9%97%B4%E9%9A%99)

使用 [`grid-column-gap`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/grid-column-gap) 属性来定义列间隙；使用 [`grid-row-gap`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/grid-row-gap) 来定义行间隙；使用 [`grid-gap`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/grid-gap) 可以同时设定两者。

```css
.container {
    display: grid;
    grid-template-columns: 2fr 1fr 1fr;
    grid-gap: 20px;
}
```

[minmax() 函数](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Grids#minmax_%E5%87%BD%E6%95%B0)

[`minmax()`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/minmax) 函数为一个行/列的尺寸设置了取值范围。比如设定为 `minmax(100px, auto)`，那么尺寸就至少为 100 像素，并且如果内容尺寸大于 100 像素则会根据内容自动调整。

### 显式网格

**Grid布局独有的单位fr**

fraction，它的意义是 **“可用空间的分数”**，用来表示分配剩余空间的比例。

```css
.container {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr; /* 大小相同3列，每列占三分之一空间 */
  grid-template-columns: 2fr 1fr 1fr; /* 第一列占2/4，后两列宽度相同各占1/4 */
  grid-template-columns: 200px 1fr 2fr; /*第一列固定 200px，剩下的空间分成 3 份，第二列 1/3，第三列 2/3 */

}
```

可以使用repeat[**重复构建轨道组](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Grids#%E9%87%8D%E5%A4%8D%E6%9E%84%E5%BB%BA%E8%BD%A8%E9%81%93%E7%BB%84)：**

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr); /* 大小相同3列，每列占三分之一空间 */
  grid-gap: 20px;
}
```

[**自动使用多列填充**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Grids#%E8%87%AA%E5%8A%A8%E4%BD%BF%E7%94%A8%E5%A4%9A%E5%88%97%E5%A1%AB%E5%85%85)

某些情况下，我们需要让网格自动创建很多列来填满整个容器。通过设置`grid-template-columns`属性，我们可以实现这个效果，不过这一次我们会用到 [`repeat()`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/repeat) 函数中的一个关键字`auto-fill`来替代确定的重复次数。而函数的第二个参数，我们使用[`minmax()`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/minmax)函数来设定一个行/列的最小值，以及最大值 `1fr`。

```css
.container {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  grid-auto-rows: minmax(100px, auto);
  grid-gap: 20px;
}
```

### 隐式网格

显式网格是我们用 `grid-template-columns` 或 `grid-template-rows` 属性创建的。而隐式网格则是当有内容被放到网格外时才会生成的。

隐式网格中生成的行/列大小是参数默认是 `auto` ，大小会根据放入的内容自动调整。当然，你也可以使用[`grid-auto-rows`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/grid-auto-rows)和[`grid-auto-columns`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/grid-auto-columns)属性手动设定隐式网格轨道的大小。下面的例子将`grid-auto-rows`设为了`100px`，然后你可以看到那些隐式网格中的行（因为这个例子里没有设定[`grid-template-rows`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/grid-template-rows)，因此，所有行都位于隐式网格内）现在都是 100 像素高了。

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-auto-rows: 100px;
  grid-gap: 20px;
}
```

其本质是不像显式那样明确规定格子的行列，仅仅给出必要参数让浏览器自动排布。

### [**基于线的元素放置**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Grids#%E5%9F%BA%E4%BA%8E%E7%BA%BF%E7%9A%84%E5%85%83%E7%B4%A0%E6%94%BE%E7%BD%AE)

我们的网格有许多分隔线，我们根据这些分隔线来放置元素，通过以下属性来指定从哪条线开始到哪条线结束。

- [`grid-column-start`](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-column-start)
- [`grid-column-end`](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-column-end)
- [`grid-row-start`](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-row-start)
- [`grid-row-end`](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-row-end)

这些属性的值均为分隔线序号，你也可以用以下缩写形式来同时指定开始与结束的线。

- [`grid-column`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/grid-column)
- [`grid-row`](https://developer.mozilla.org/zh-CN/docs/Web/CSS/grid-row)

注意开始与结束的线的序号要使用`/`符号分开

```css
header {
  grid-column: 1 / 3; /* 第一列和第二列 */
  grid-row: 1; /* 等于grid-row-start:1; 从第一行开始 */
}

article {
  grid-column: 2;
  grid-row: 2;
}

aside {
  grid-column: 1;
  grid-row: 2;
}

footer {
  grid-column: 1 / 3;
  grid-row: 3;
}
```

### [**grid-template-areas**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Grids#%E4%BD%BF%E7%94%A8_grid-template-areas_%E5%B1%9E%E6%80%A7%E6%94%BE%E7%BD%AE%E5%85%83%E7%B4%A0)

```css
.container {
  display: grid;
  grid-template-areas:
    "header header"  /* 横跨第一列和第二列 */
    "sidebar content" /* 第二行两个容器 */
    "footer footer"; /* footer在第三行，横跨第一列和第二列 */
  grid-template-columns: 1fr 3fr;
  gap: 20px;
}

header {
  grid-area: header; /* 规定对应的区域名 */
}

article {
  grid-area: content;
}

aside {
  grid-area: sidebar;
}

footer {
  grid-area: footer;
}
```

`grid-template-areas`属性的使用规则如下：

- 你需要填满网格的每个格子
- 对于某个横跨多个格子的元素，重复写上那个元素`grid-area`属性定义的区域名字
- 所有名字只能出现在一个连续的区域，不能在不同的位置出现
- 一个连续的区域必须是一个矩形
- 使用`.`符号，让一个格子留空

## 响应式设计

[**历史上的网站布局**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Responsive_Design#%E5%8E%86%E5%8F%B2%E4%B8%8A%E7%9A%84%E7%BD%91%E7%AB%99%E5%B8%83%E5%B1%80)

历史上的某个时刻，设计网站时，你有两个选择：

- 你可以创建一个“液态”站点，它会拉伸以充满整个浏览器视窗；
- 或者是一个“固定宽度”站点，它有一个以像素计的固定尺寸。

这两种途径会倾向于导致它的表现只有在设计者的屏幕上才是最佳的！液态站点导致了小屏幕上的设计会挤成一团（如下所示），以及大屏幕上难以阅读的很长的行长度。

固定宽度站点的一个可能的后果是，在比站点更窄的屏幕上会出现一个水平滚动条（如下所示），在大屏幕上的设计边缘还会有许多空白。

[**媒介查询**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Responsive_Design#%E5%AA%92%E4%BB%8B%E6%9F%A5%E8%AF%A2)

响应式设计仅仅是因为媒介查询才新兴起来的。媒介查询第三级规范已经在 2009 年成为了候选推荐，这意味着它可视为准备好在浏览器中开始支持了。媒介查询允许我们运行一系列测试，例如用户的屏幕是否大于某个宽度或者某个分辨率，并将 CSS 选择性地适应用户的需要应用在样式化页面上。

例如，下面的媒体查询进行测试，以知晓当前的 Web 页面是否被展示为屏幕媒体（也就是说不是印刷文档），且视口至少有 800 像素宽。用于`.container`选择器的 CSS 将只会在这两件前提存在的情况下应用。

```css
@media screen and (min-width: 800px) {
  .container {
    margin: 1em 2em;
  }
}
```

[**现代布局技术**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Responsive_Design#%E7%8E%B0%E4%BB%A3%E5%B8%83%E5%B1%80%E6%8A%80%E6%9C%AF)

现代布局方式，例如[多栏布局](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Multiple-column_Layout)、[伸缩盒](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Flexbox)和[网格](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Grids)默认是响应式的。它们都假设你在尽力创建一个可伸缩网格，而且给了你更容易这样做的方式。

[响应式图像](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Responsive_Design#%E5%93%8D%E5%BA%94%E5%BC%8F%E5%9B%BE%E5%83%8F)

最简单的处理响应式图像的方式是在 Marcotte 的早年的关于响应式设计的文章上所描述的那样。基本来说，你可以用一张有着所需最大尺寸的图像。然后缩放它。这仍然是今日所使用的一种方式，而且在大多数样式表里面，你在某些地方可以找到下面的 CSS：

```css
img {
  max-width: 100%;
}
```

[响应式排板例子](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Responsive_Design#%E5%93%8D%E5%BA%94%E5%BC%8F%E6%8E%92%E7%89%88)

在早期的工作没有考虑的一个响应式设计的元素是响应式排版的理念。本质上讲，这描述了根据屏幕真实使用范围的多少，在媒体查询的同时改变字体大小。

在本例子中，我们想讲我们的一级标题设置为`4rem`，也就是说它将会有我们的基础字体的四倍大。这真的是个很大的标题！我们只想在大些的屏幕上有这么个超大的标题，那我们先弄个小点的标题，再使用媒体查询，在我们知道用户使用至少`1200px`的屏幕的时候，拿大些的尺寸覆写它。

```css
html {
  font-size: 1em;
}

h1 {
  font-size: 2rem;
}

@media (min-width: 1200px) {
  h1 {
    font-size: 4rem;
  }
}
```

**永远都不要只用 viewport 单位设定文本。**

`1vw`等同于视口宽度的百分之一，即如果你用`vw`来设定字体大小的话，字体的大小将总是随视口的大小进行改变。

```css
h1 {
  font-size: 6vw;
}
```

当做上面的事情的时候，因为文本总是随着视口的大小改变大小，用户失去了放缩任何使用`vw`单位的文本的能力。

### [**视口元标签**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Responsive_Design#%E8%A7%86%E5%8F%A3%E5%85%83%E6%A0%87%E7%AD%BE)

你通常将会在文档的`<head>`看到下面的[`<meta>`](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Reference/Elements/meta)标签。

```html
<meta name="viewport" content="width=device-width,initial-scale=1" />
```

这个元标签告诉移动端浏览器，它们应该将视口宽度设定为设备的宽度，将文档放大到其预期大小的 100%，在移动端以你所希望的为移动优化的大小展示文档。

为何需要这个？因为**移动端浏览器倾向于在它们的视口宽度上说谎。**

这个元标签的存在，是由于原来 iPhone 发布以后，人们开始在小的手机屏幕上阅览网页，而大多数站点未对移动端做优化的缘故。移动端浏览器因此会把视口宽度设为 960 像素，并以这个宽度渲染页面，结果展示的是桌面布局的缩放版本。其他的移动端浏览器（例如谷歌安卓上的）也是这么做的。用户可以在站点中放大、移动，查看他们感兴趣的那部分，但是这看起来很不舒服。如果你不幸遇到了一个没有响应式设计的网站，今天你还会看到这种情况。

麻烦的是，你的带断点和媒介查询的响应式设计不会在移动端浏览器上像预期那样工作。如果你有个窄屏布局，在 480 像素及以下的视口宽度下生效，但是视口是按 960 像素设定的，你将不会在移动端看到你的窄屏布局。通过设定`width=device-width`，你用设备的实际宽度覆写了苹果默认的`width=960px`，然后你的媒介查询就会像预期那样生效。

**所以你应该在你的文档头部*总是*包含上面那行 HTML。**

和视口元标签一起，你可以使用另外几个设定，但大体说来，上面那行就是你想要使用的。

- `initial-scale`：设定了页面的初始缩放，我们设定为 1。
- `height`：特别为视口设定一个高度。
- `minimum-scale`：设定最小缩放级别。
- `maximum-scale`：设定最大缩放级别。
- `user-scalable`：如果设为`no`的话阻止缩放。

### **媒体查询**

[**媒体查询基础**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Media_queries#%E5%AA%92%E4%BD%93%E6%9F%A5%E8%AF%A2%E5%9F%BA%E7%A1%80)

基本语法

```css
@media media-type and (media-feature-rule) {
  /* CSS rules go here */
}
```

它由以下部分组成：

- 一个媒体类型，告诉浏览器这段代码是用在什么类型的媒体上的（例如印刷品或者屏幕）；
- 一个媒体表达式，是一个被包含的 CSS 生效所需的规则或者测试；
- 一组 CSS 规则，会在测试通过且媒体类型正确的时候应用。

推荐将**`@media` 查询写在主要 CSS 之后，最安全、最清晰。**

反之其内容会被后面的CSS内容所覆盖

[媒体类型](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Media_queries#%E5%AA%92%E4%BD%93%E7%B1%BB%E5%9E%8B)

你可以指定的媒体类型为：

- `all` (默认）
- `print`
- `screen`
- `speech`

在第三级媒体查询规范中，定义了其他一些媒体类型，它们已经不被建议使用，而且应该被避免使用。

[**媒体特征规则**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Media_queries#%E5%AA%92%E4%BD%93%E7%89%B9%E5%BE%81%E8%A7%84%E5%88%99)

**viewport宽和高**

在视口正好是 600 像素的时候，让 body 的文本变为红色

```css
@media screen and (width: 600px) {
  body {
    color: red;
  }
}
```

媒体特征可以以数值范围使用，于是就有了`min-`或者`max-`的前缀，指示所给的值是最小值还是最大值。例如，要让颜色在视口窄于 400 像素的时候变成蓝色的话，可以用`max-width`：

```css
@media screen and (max-width: 400px) {
  body {
    color: blue;
  }
}
```

朝向

一个受到良好支持的媒体特征是`orientation`，我们可以用它测得竖放（portrait mode）和横放（landscape mode）模式。要在设备处于横向的时候改变 body 文本颜色的话，可使用下面的媒体查询。

```css
@media (orientation: landscape) {
  body {
    color: rebeccapurple;
  }
}
```

使用指点设备

作为四级规范的一部分，`hover`媒体特征被引入了进来。这种特征意味着你可以测试用户是否能在一个元素上悬浮，这也基本就是说他们正在使用某种指点设备，因为触摸屏和键盘导航是没法实现悬浮的。

```css
@media (hover: hover) {
  body {
    color: rebeccapurple;
  }
}
```

[**更复杂的媒体查询**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Media_queries#%E6%9B%B4%E5%A4%8D%E6%9D%82%E7%9A%84%E5%AA%92%E4%BD%93%E6%9F%A5%E8%AF%A2)

[媒体查询中的“与”逻辑](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Media_queries#%E5%AA%92%E4%BD%93%E6%9F%A5%E8%AF%A2%E4%B8%AD%E7%9A%84%E2%80%9C%E4%B8%8E%E2%80%9D%E9%80%BB%E8%BE%91)

为了混合媒体特征，你可以以与在上面使用`and`很相同的方式，用`and`来混合媒体类型和特征。例如，我们可能会想要测得`min-width`和`orientation`，而 body 的文字只会在视口至少为 400 像素宽，且设备横放时变为蓝色。

```css
@media screen and (min-width: 400px) and (orientation: landscape) {
  body {
    color: blue;
  }
}
```

在浏览器中[打开此示例](https://mdn.github.io/css-examples/learn/media-queries/and.html)，或者[查看源代码](https://github.com/mdn/css-examples/blob/master/learn/media-queries/and.html)。

[媒体查询中的“或”逻辑](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Media_queries#%E5%AA%92%E4%BD%93%E6%9F%A5%E8%AF%A2%E4%B8%AD%E7%9A%84%E2%80%9C%E6%88%96%E2%80%9D%E9%80%BB%E8%BE%91)

如果你有一组查询，且要其中的任何一个都可以匹配的话，那么你可以使用逗号分开这些查询。在下面的示例中，文本会在视口至少为 400 像素宽的时候**或者**设备处于横放状态的时候变为蓝色。如果其中的任何一项成立，那么查询就匹配上了。

```css
@media screen and (min-width: 400px), screen and (orientation: landscape) {
  body {
    color: blue;
  }
}

```

在浏览器中[打开此示例](https://mdn.github.io/css-examples/learn/media-queries/or.html)，或者[查看源代码](https://github.com/mdn/css-examples/blob/master/learn/media-queries/or.html)。

[媒体查询中的“非”逻辑](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Media_queries#%E5%AA%92%E4%BD%93%E6%9F%A5%E8%AF%A2%E4%B8%AD%E7%9A%84%E2%80%9C%E9%9D%9E%E2%80%9D%E9%80%BB%E8%BE%91)

你可以用`not`操作符让整个媒体查询失效。这就直接反转了**整个媒体查询的含义**。

这是与其他编程语言很不一样的一点，它**应用的是整个媒体查询的条件**，不像常见的语言那样是当前条件。所以还是尽量少用

在下面的例子中，文本只会在朝向为竖着的时候变成蓝色。

```css
@media not all and (orientation: landscape) {
  body {
    color: blue;
  }
}
```

[**怎么选择断点**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Media_queries#%E6%80%8E%E4%B9%88%E9%80%89%E6%8B%A9%E6%96%AD%E7%82%B9)

在内容某种程度上开始变得混乱的时候，改变尺寸的设计。也许线太长了，或者盒子状的外侧栏开始挤在一起而难以阅读。那就是你想要使用媒体查询，将设计变得对剩余可用空间更加友好的时候。这种方式意味着，它无关使用的设备的确切大小，每个范围都被照顾到了。引入媒体查询的点就叫做**断点**。

### [**移动优先的响应式设计**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/CSS_layout/Media_queries#%E4%B8%BB%E5%8A%A8%E5%AD%A6%E4%B9%A0%EF%BC%9A%E7%A7%BB%E5%8A%A8%E4%BC%98%E5%85%88%E7%9A%84%E5%93%8D%E5%BA%94%E5%BC%8F%E8%AE%BE%E8%AE%A1)

泛泛地说，你可以采用两种方式实现响应式设计。你可以从桌面或者最宽的视图开始，然后随着视口变得越来越小，加上断点，把物件挪开；**你也可以从最小的视图开始，随着视口变得越来越大，增添布局内容。第二种方式被叫做移动优先的响应式设计，很多时候是最值得仿效的做法。**

用在最小的那个设备上的视图很多时候都是一个简单的单列内容，很像正常文本流显示的那样。这意味着，你很可能不需要为小设备做多少布局设计，合适地安排下你的源代码，默认情况下你就可以得到可读的布局

移动式布局：在浏览器里[打开步骤一](https://mdn.github.io/css-examples/learn/media-queries/step1.html)，或者[查看源代码](https://github.com/mdn/css-examples/blob/master/learn/media-queries/step1.html)。
简单的单列正常文档流

响应式的布局：在浏览器中[打开步骤二](https://mdn.github.io/css-examples/learn/media-queries/step2.html)，或者[查看源代码](https://github.com/mdn/css-examples/blob/master/learn/media-queries/step2.html)。

```css
@media screen and (min-width: 40em) {
  article {
    display: grid;
    grid-template-columns: 3fr 1fr;
    column-gap: 20px;
  }

  nav ul {
    display: flex;
  }

  nav li {
    flex: 1;
  }
}
```

宽度足够时自动放置侧栏