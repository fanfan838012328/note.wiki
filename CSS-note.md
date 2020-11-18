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

