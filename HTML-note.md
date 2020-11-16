- [HTML 文档的骨架](#html-文档的骨架)
- [文本格式化标签](#文本格式化标签)
- [\<div\> 和\<span\>标签](#div-和span标签)
- [\<img \>图像标签](#img-图像标签)
- [\<a\>超链接标签](#a超链接标签)
- [特殊字符](#特殊字符)
- [表格标签*](#表格标签)
  - [基本结构](#基本结构)
  - [\<th\>表头标签](#th表头标签)
  - [表格结构标签](#表格结构标签)
  - [表格合并](#表格合并)
- [列表标签](#列表标签)
  - [无序列表*](#无序列表)
  - [自定义列表*](#自定义列表)
- [表单标签](#表单标签)
  - [表单域](#表单域)
  - [`<input>`表单控件](#input表单控件)
    - [type属性](#type属性)
    - [其他属性](#其他属性)
    - [`<label>`标签的使用](#label标签的使用)
  - [`<select>`表单控件](#select表单控件)
  - [`<textarea>`文本域](#textarea文本域)
- [综合案例分析](#综合案例分析)


## HTML 文档的骨架

```html
<!DOCTYPE HTML><!---告诉浏览器这是HTML版本--->
<html lang="zh-CN">
    <head>
        <meta charset="UTF-8">
    </head>

    <body>
    </body>
</html>
```
## 文本格式化标签
```html
<strong>这是加粗</strong>
<em>这是倾斜体</em>
<del>加了删除线</del>
<ins>加了下划线</ins>
```
>显示效果为:

><strong>这是加粗</strong>
<em>这是倾斜体</em>
<del>加了删除线</del>
<ins>加了下划线</ins>
## \<div\> 和\<span\>标签
 div[^1]和span[^2]标签都没有实际语义,只是盒子,是来装内容的  
 div独占一行,span可以分布在一行中   

  > ps:h4也是独占一行

## \<img \>图像标签
1. \<img /\>标签是一个单标签   
2. 拥有以下属性:   
    src 是img标签最重要的属性,表明图像的路径
    alt 标签是在图像显示不出来时显示alt标签的内容
    title 标签是当鼠标移动到图像上时现实的内容
    border 是图像的边框
    width和height 是图像的宽和高,两个只用改一个就行了,另一个会按比例更改

> 示例: `<img src = "1.jpg" alt ="壁纸1" height = "300" border = "3" />`

## \<a\>超链接标签    
1. 超链接标签拥有两个重要属性  
   - href: 代表要去往地方的地址
   - target[^3]: 新网页的打开方式,`_self`表示在原网页上打开,`-blank`表示在新网页上打开    
2. 超链接的分类   
   * 外部链接 : `<a href="http://www.baidu.com" target="_self">百度</a>`,外部链接都要加`http://`.
   * 内部链接 : 网站内部页面之间的链接,`<a href="about.html" target="_self">关于</a>`
   * 空连接 : 暂时没有确定链接目标,使用#,`<a href="#" >文章</a>`
   * 下载链接 : 地址是一个文件或者压缩包,会下载这个文件
   * 网页元素的超链接 : 网页中的文本、图像、表格、音频、视频等等都可以添加超链接   `<a href="http://www.bilibili.com" target="_blank"><img src="../../1.jpg" width= "300"/></a>`
   * 锚点链接 : 点击链接,可以快速定位到页面中的某个位置    
     *  在链接文本的属性中定义<strong color ="red">#名字</strong>的形式,`<a href="show">演艺经历</a><br />`    
     *  找到目标位置标签,在属性中添加<strong>id="名字"</strong>,`<h3 id="show">演艺经历</h3>`

## 特殊字符
* 空格字符 &nbsp;这里多了一个空格,`&nbsp;`
* 小于号 &lt; `&lt;`
* 大于号 &gt; `&gt;` 


> 以2综合案例 圣诞老人结束

## 表格标签*
> 表格的主要作用是为了展示数据
### 基本结构   
```html
<body>
    <table><!--构成表格整体-->
    <!--<tr>标签构成表格的一行-->
        <!--<td>(table data)标签构成表格的一个单元格-->
        <tr>  <td>姓名</td> <td>性别</td> <td>年龄</td>  </tr>
        <tr>  <td>fanfan</td> <td>男</td> <td>20</td>  </tr>
        <tr>  <td>wuqi</td> <td>男</td> <td>20</td>  </tr>
    </table>
</body>
```

### \<th\>表头标签
> \<th\>表头标签会对内容进行加粗和居中   

### 表格结构标签
> 使表格结构更加清晰,语义更明确
> 
> \<thead\>:表示表格的头部区域
> 
> \<tbody\>:表示表格的主体区域    

### 表格合并
> 方法
> 
> \<colspan\>表示跨列合并,跨立合并写在要合并单元格最左边的哪一个里面
>
> \<rowspan\>表示跨行合并,跨行合并写在要合并的单元格最上面的哪一个里面

> 合并单元格的步骤   
>
> * 确定是跨行合并还是跨列合并
>
> * 找到目标单元格
>
> * 删除多余的单元格


## 列表标签

### 无序列表*
```html
<ul>
        <li>作用:主要用作页面布局</li>
        <li>&lt;ul&gt;标签里面只能有&lt;li&gt;标签</li>
        <li>&lt;li&gt;标签是一个容器,可以包含其他标签</li>
</ul>
```
>无序标签
<ul>
        <li>作用:主要用作页面布局</li>
        <li>&lt;ul&gt;标签里面只能有&lt;li&gt;标签</li>
        <li>&lt;li&gt;标签是一个容器,可以包含其他标签</li>
</ul>

### 自定义列表*
```html
<dl>
    <dt>帮助中心</dt>
    <dd>账户管理</dd>
    <dd>购物指南</dd>
    <dd>订单操作</dd>
</dl>
```
> 自定义列表主要用于对一个模块进行解释
>
>`<dl>`标签里面只能有`<dt>`标签和 `<dd>`标签,一个`<dt>`可以对应多个`<dd>`

## 表单标签
> 主要是为了收集信息

>由表单域,表单控件,提示信息三部分组成

表单元素分成三大类   
1. `<input>`输入表单元素
2. `<select>`下拉表单元素
3. `<textarea>` 文本域元素

### 表单域
`<form>`标签定义表单域,`<form>`会将其内的表单元素信息提交给服务器    
包含三个属性
1. action  提交服务器的地址
2. method  提交方法 get/post
3. name    表单的名称,用于区分多个表单域
   
### `<input>`表单控件  
> 用于收集用户信息   
> 单标签

#### type属性
> `type` 属性设置input表单元素不同的形态


```html
<!-- form 是表单域标签,所有的表单控件和提示信息都在里面 -->
    <!-- form 是表单域标签,所有的表单控件和提示信息都在里面 -->
    <form action="index.php" method="POST" name="form1">
        <!-- input 是表单控件标签 -->
        <!-- text 类型 用户可以在里面输入文本 -->
        <!-- maxlength 属性表示用户最长能输入字符的长度 -->
        请输入用户名:<input type="text" value="请输入用户名" name="username" maxlength="6"> <br />
        <!-- password 用户在里面输入密码 掩码 不可见 -->
        请输入密码: <input type="password" name="pwd"> <br />
        <!-- radio 单选框 实现多选一 只有在定义相同的名字时单选框才会生效 -->
        <!-- checked属性是表示该选项在页面打开时就是默认选中的 -->
        性别:<input type="radio" name="sex" checked="checked">男 <input type="radio" name="sex">女   <br />
        <!-- checkbox 复选框 可以实现多选的功能 -->
        爱好:足球<input type="checkbox" name="hobby"> 看电影<input type="checkbox" name="hobby">
            跑步<input type="checkbox" name="hobby" checked="checked">    <br />
        <!-- submit 属性将填写好的表单数据发送给后台服务器 -->
        <input type="submit" value="注册">
        <!-- reset 属性将已经填写的表单信息重置,恢复默认状态 -->
        <input type="reset" value="重新填写"><br />
        <!-- 普通按钮,用于与js交互 -->
        <input type="button" value="获取短信验证码">
        <!-- 用户可以上传文件到表单 -->
        <input type="file" value="请上传文件">
        
    </form>
```
#### 其他属性
>`name` he `value` 每个表单元素都有主要是供后台人员使用
>
>要求复选框和单选框是同一组的必须要有相同的`name`
>
>`checked`属性主要是针对单选框和复选框的,表示该选项在页面打开时默认被选中

#### `<label>`标签的使用
> 主要是为了将表单的提示信息和表单相绑定,增强了用户体验
```html
<!-- 使用label标签"请输入用户名"与text文本框绑定 -->
        <label for="username">请输入用户名:</label><input type="text" value="请输入用户名" name="username" id="username" maxlength="6"> <br />
```
> 使用方法    
>1.使用`<label>`标签将要关联的提示信息包裹起来,并使用`for`属性指明表单控件的`id`   
>
> 2.使用同样的`id`定义表单控件

### `<select>`表单控件
> 当有多个选项供用户选择时,使用下拉表单

```html
<form>
        学院:
        <select>
            <option>医药信息工程学院</option>
            <option selected="selected">医药经济管理学院</option>
            <option>药学院</option>
            <option>中医学院</option>
        </select>
    </form>
```
> `<select>`标签中至少要有一对`<option>`标签   
> 提供`selected`默认选项 

### `<textarea>`文本域
> `<textarea>`主要是为了满足用户大量文字输入的需要

```html
    <form>
        留言栏:<br />
        <textarea rows="6" cols="50">请输入你的留言</textarea>
    </form>
```
## 综合案例分析
> 注册页面主题由一个标题和表格结构组成   
> 
> 表格结构里嵌套着表单和无序列表等等

最终页面效果:<a href="HTML-project\html-12(综合案例-注册页面）/index.html" title="注册页面">注册页面</a>



[^1]:division,分割,分区
[^2]:跨度,跨距
[^3]:目标
