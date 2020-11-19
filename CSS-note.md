## 目录
- [CSS简介](#css简介)
  - [语法规范](#语法规范)
  - [代码风格](#代码风格)
- [CSS基础选择器](#css基础选择器)
  - [标签选择器](#标签选择器)
  - [类选择器](#类选择器)
  - [id选择器](#id选择器)
  - [通配符选择器](#通配符选择器)
- [CSS字体属性](#css字体属性)
- [CSS 文本属性](#css-文本属性)
- [CSS引入方式](#css引入方式)
- [Emmet 语法](#emmet-语法)
  - [Emmet语法快速生成HTML标签](#emmet语法快速生成html标签)
  - [Emmet 语法快速生成Css样式](#emmet-语法快速生成css样式)
- [复合选择器](#复合选择器)
  - [后代选择器](#后代选择器)
  - [子选择器](#子选择器)
  - [并集选择器](#并集选择器)
  - [伪类选择器](#伪类选择器)
    - [链接伪类选择器](#链接伪类选择器)
    - [focus伪类选择器](#focus伪类选择器)
- [CSS的元素显示模式](#css的元素显示模式)
  - [块元素](#块元素)
  - [行内元素](#行内元素)
  - [行内块元素](#行内块元素)
  - [元素显示模式的转换](#元素显示模式的转换)
## CSS简介
### 语法规范
```html
<head>
    <style>
        /* 选择器 */
        p {     
            /* 声明 */
            /* 键值对 */
            color: brown;   
            font-size: 20px;
        }
    </style>
</head>
```
1. CSS代码一般写在html文档的`<head>`标签里面,用`<style>`标签包裹  
2. 主要由两部分构成:选择器和声明
   
### 代码风格
1. 所有选择器和属性名,属性值都要用小写   
2. 选择器和属性值前面保留空格
   
## CSS基础选择器
> 作用:选择标签    
> 
> 分类:基础选择其和复合选择器

### 标签选择器
选择一整类标签,如,修改页面中的所有`<p>`标签

### 类选择器
选择一个或者某几个标签
>定义方式:

```html
<style>
        /* 类选择器的口诀:样式点定义,结构类调用.一个或多个,开发最常用 */
        .blue {
            color: aqua;
        }
        .sing {
            font-size: 20px;
            color: brown;
        }
    </style>
```
命名: 使用有意义的命名,可使用中横线

> 多类名的使用: 一个标签可以使用多个class类名,中间用空格隔开   
> 可以将标签元素相同的央视放到同一个类里面,标签可以调用这个公共类,然后再调用属于自己的类
> 
> `<div class="box red">红色的盒子</div>`

### id选择器
> id选择器和类选择器最大的不同就是id选择器只能调用一次

```html
<style>
        /* 样式#定义,结构id调用,只能调用一次,别人切勿使用 */
        #pink {
            color: pink;
        }
        #red {
            color: red;
        }
</style>
    <p id="pink" id="red">id只能使用一次</p>

```
### 通配符选择器
通过 `*` 匹配所有标签,通配符选择器通常用于给页面所有标签设置同样的样式时
`* { color: red;}`

## CSS字体属性
```html
<style>
        .family {
            font-family: Arial,'Microsoft YaHei'
        }
        .size {
            font-size: 18px;
        }
        .weight {
            font-weight: 700;
        }
        .style {
            font-style: normal;
        }
        .font {
            font: normal 700 18px 'Microsoft YaHei';
        }
        .font2 {
            font: 30px Arial
        }
</style>
....
<body>
    <p class="family">font-family更改字体,多个字体用逗号分隔,如果字体名字有空格用引号包裹</p>
    <p class="size">font-size 更改字体大小,数字后面必须要加像素px,18px</p>
    <p class="weight">font-weight 更改字体粗细,粗体变为正常是从700到400</p>
    <p class="style font">font-style  <em class="style">更改字体是否为斜体,</em>从斜体变为正常是从italic变为normal</p>
    <p class="font2">最后一个font综合属性,顺序分别为:font-style font-weight font-size/font-height font-family</p>
</body>
```
> `font`属性可简写为只有`font-size`和`font-family`,但是中间要用空格隔开    
> 斜体和粗体最常用的就是将其变成正常字体


## CSS 文本属性
> 包括文字颜色,文本对齐方式,装饰线,行高,文本缩进
```html
<style>
        .color {
            /* 预设值 */
            /* color: yellow; */
            /* 十六进制 */
            /* color: #000fff */
            /* rgb */
            color: rgb(250,0,250);
        }
        .align {
            text-align: center;
        }
        .decoration {
            text-decoration: line-through;
        }
        a {
            text-decoration: none;
        }
        .indent {
            text-indent: 2em;
        }
        .height {
            line-height: 50px;
        }
</style>
    ...
    <p class="color">文本颜色有三种描述方式,预设值(red,yellow),十六进制(#000fff),rgb代码(255,0,0)</p>
    <p class="align">文本有三种对齐方式,center,left,right</p>
    <p class="decoration">文本修饰主要是下划线,如何加下划线,underline,line-though 删除线</p>
    <p><a href="#">给链接消除下划线,使用none</a></p>
    <p class="indent">文本缩进主要使用text-indent ,em是缩进当前元素一个文字大小单位</p>
    <p class="height">文本的行高主要由三部分构成,上间距+字体高度+下间距,如果行高吧变大,<br />上间距和下间距会增加同样大小的像素单位</p>    
```
## CSS引入方式
```html
<head>
<!-- 外部样式表 -->
    <link rel="stylesheet" href="test.css">
    <style>
        /* 内部样式表 */
    </style>
</head>
<body>
    <p style="font-size: 20px;color: royalblue;">行内样式表</p>
</body>
```

## Emmet 语法
### Emmet语法快速生成HTML标签
1. 使用`标签名+tab`实现快速生成标签
2. 使用`标签+标签`可以快速生成同级标签
3. 使用`标签>标签`可以快速生成父子级标签
4. 使用'标签*数字'可以快速生成多个同样标签
5. 使用`标签.类名`可以快速在标签中实现类名
6. 使用`标签#id名`可以快速在标签中实现id
7. 使用`标签{文字}`可以让文字生成在标签中
8. `$`表示自增,可配合`*`使用
> 以上语法都可嵌套配合使用
### Emmet 语法快速生成Css样式
> 使用缩写就行了

## 复合选择器
> 就是基础选择器的组合

### 后代选择器
> 基本格式    

```css
div ul li {

}
ul li {

}
```

`元素1 元素2 {样式声明}`表示选择元素1里面的所有元素2,不管隔着多少代   
后代选择器写的越详细越好

### 子选择器
> 相比于后代选择器就是只选择自己的下一级元素,下下一级元素不选   
> 也可以叫亲儿子选择器🐶🐶🐶

>基本格式为
```html
<style>
        .nav>a {
            font-weight: 700;
            color: teal;
        }
</style>
...
<div class="nav">
        <a href="#">米挺好的</a>
        <span>
            <a href="#">wobushihenhao </a>
        </span>
</div>
```
> 对于上面的两个a标签,子代选择器只选择第一个,而后代选择器两个都会选择

### 并集选择器
> 可以同时选择多组标签    
> 每组标签用英文逗号`,`隔开 ,每组标签可以是 任何选择器

```css
div,
.pig li {
    color: pink;
}
```
### 伪类选择器
> 伪类选择器用于给链接等添加特殊效果

#### 链接伪类选择器
```css
/* a:link 选择未访问的页面链接 */
a:link {
    color: black;
    text-decoration: none;
}
/* a:visited 选择已经被访问过的页面链接 */
a:visited {
    color: gray;
    text-decoration: none;
}
/* a:hover 选择鼠标放在连接上时的链接 */
a:hover {
    color: orangered;
    text-decoration: underline;
}
/* a:active 选择鼠标点住链接未弹起时的链接 */
a:active {
    color: orchid;
    text-decoration: underline;
}
```
> **注意点**:   
> 1. 链接选择器必须使用`link`,`visited`,`hover`,`active`这样的前后顺序,否则选择无效
> 2. 实际开发时一般使用`a`和`hover`两个选择

#### focus伪类选择器
```css
<style>
    /* input:focus 获取焦点,鼠标点击时的input标签 */
    input:focus {
        background-color: #fff000;
    }
</style>
```
`focus`伪类选择器主要是针对表单元素的

## CSS的元素显示模式
> 元素显示模式就是标签以什么方式进行显示   
> HTML显示模式一般分为块元素和行内元素

### 块元素
1. 常见的块元素有`<h>` `<p>` `<div>` `<ul>` `<li>`等,最常见的是`<div>`标签
2. 特点:   
   * 单独占一行,很霸道
   * 块元素的高度和宽度,外边距以及内边距都可以控制
   * 块级元素的宽度默认是父级宽度的100%
   * 块级元素时一个容器或者说是盒子,里面可以放置块级元素或者行内元素    
3. **注意点**:文字类元素内不能放置块元素,例如:段落元素`<p>`和标题元素`<h>`
   
### 行内元素
1. 常见的行内元素:`<span>` `<strong>` `<em>`,其中`<span>`是最典型的行内元素
2. 特点:
   * 相邻行内元素显示在一行中,一行可以显示多个行内元素
   * 高度和宽度都不能设置
   * 默认宽度就是本身内容的宽度
   * 行内元素只能容纳文本或其他行内元素
3. **注意点**:链接里面不能再放链接,特殊情况下链接里面可以存放块级元素

### 行内块元素
1. 常见的行内块元素有:`<input>` `<td>` `<img>`
2. 特点:
   * 和相邻行内块元素显示在一行内,但是之间会有空白间隙. 一行可以显示多个行内块元素
   * 默认宽度是本身内容的宽度
   * 高度和宽度,外边距以及内边距都可以控制


### 元素显示模式的转换

```css
/* 行内元素转换为块级元素之后可以修改高度和宽度 ,并且独占一行*/
display: block;
/* 转换为行内元素后一行显示,宽度不能更改 */
display: inline;
/* 转换为行内块元素之后可以改变跨度和高度 */
display: inline-block;
```

