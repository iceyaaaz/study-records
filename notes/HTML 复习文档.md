# HTML 复习文档

面向零基础复习,重点放在"够用":能看懂页面结构、能手写简单页面、能配合 FastAPI 做一个调用接口的前端。

## 1. HTML 是什么

HTML(HyperText Markup Language,超文本标记语言)是用**标签**描述网页**内容和结构**的语言。

- 它不是编程语言,没有变量、判断、循环,只负责"这里是标题、这里是图片、这里是输入框"
- 网页三件套分工:**HTML 管结构,CSS 管样式,JavaScript 管行为**
- 浏览器读取 HTML 文件,按标签渲染出页面

## 2. 基本结构

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>页面标题</title>
</head>
<body>
  <h1>Hello HTML</h1>
</body>
</html>
```

| 部分 | 作用 |
| --- | --- |
| `<!DOCTYPE html>` | 声明这是 HTML5 文档 |
| `<html>` | 根标签,`lang` 指定语言 |
| `<head>` | 页面的"说明信息",不直接显示:编码、标题、引入 CSS 等 |
| `<meta charset="UTF-8">` | 指定编码,不写中文容易乱码 |
| `<meta name="viewport">` | 让手机端正确缩放,做手机页面必写 |
| `<title>` | 浏览器标签页上的标题 |
| `<body>` | 页面可见内容都放这里 |

**标签的写法**:大多数标签成对出现 `<p>内容</p>`;少数是单标签(空元素),如 `<br>`、`<hr>`、`<img>`、`<input>`。标签可以嵌套,但必须正确闭合,不能交叉。

## 3. 常用文本标签

| 标签 | 含义 |
| --- | --- |
| `<h1>`\~`<h6>` | 标题,h1 最大,一个页面一般只用一个 h1 |
| `<p>` | 段落 |
| `<br>` | 换行 |
| `<hr>` | 水平分割线 |
| `<strong>` / `<b>` | 加粗(strong 带"重要"语义) |
| `<em>` / `<i>` | 斜体(em 带"强调"语义) |
| `<del>` / `<u>` | 删除线 / 下划线 |
| `<pre>` | 保留原有空格和换行 |
| `<code>` | 行内代码 |

**注意**:HTML 会把连续的多个空格、换行合并成一个空格。想显示多个空格要用 `&nbsp;`,常见转义字符:`&lt;`(<)、`&gt;`(>)、`&amp;`(&)。

## 4. 链接、图片与媒体

```html
<a href="https://www.example.com" target="_blank">点我跳转</a>
<a href="#section2">页内跳转到 id 为 section2 的位置</a>

<img src="images/cat.jpg" alt="一只猫" width="200">

<video src="a.mp4" controls></video>
<audio src="a.mp3" controls></audio>
```

- `href`:链接地址;`target="_blank"` 表示新标签页打开
- `src`:资源路径;`alt`:图片加载失败时的替代文字(也利于无障碍和 SEO)
- **路径**:绝对路径(完整网址)、相对路径(`./img/a.png` 当前目录,`../` 上一级目录)。路径写错是新手最常见的"图片不显示"原因

## 5. 列表与表格

**列表**

```html
<ul>          <!-- 无序列表 -->
  <li>苹果</li>
  <li>香蕉</li>
</ul>

<ol>          <!-- 有序列表 -->
  <li>第一步</li>
  <li>第二步</li>
</ol>
```

**表格**

```html
<table border="1">
  <thead>
    <tr><th>姓名</th><th>年龄</th></tr>
  </thead>
  <tbody>
    <tr><td>小明</td><td>20</td></tr>
    <tr><td>小红</td><td>22</td></tr>
  </tbody>
</table>
```

- `<tr>` 行,`<th>` 表头单元格,`<td>` 普通单元格
- 合并单元格:`colspan`(跨列)、`rowspan`(跨行)
- 表格只用来展示数据,**不要用表格做页面布局**

## 6. 表单(重点)

表单用来收集用户输入,是前端和后端交互的基础。

```html
<form action="/login" method="post">
  <label for="user">用户名:</label>
  <input type="text" id="user" name="username" placeholder="请输入用户名" required>

  <label for="pwd">密码:</label>
  <input type="password" id="pwd" name="password">

  <input type="radio" name="gender" value="male"> 男
  <input type="radio" name="gender" value="female"> 女

  <input type="checkbox" name="hobby" value="code"> 编程

  <select name="city">
    <option value="sy">沈阳</option>
    <option value="dl">大连</option>
  </select>

  <textarea name="intro" rows="4" cols="30"></textarea>

  <button type="submit">提交</button>
</form>
```

**常用 input 的 type**

| type | 作用 |
| --- | --- |
| `text` | 单行文本 |
| `password` | 密码(输入内容被遮住) |
| `number` | 数字 |
| `email` | 邮箱(自带格式校验) |
| `radio` | 单选(同组 name 相同) |
| `checkbox` | 多选 |
| `file` | 文件上传 |
| `date` | 日期选择 |
| `submit` / `button` | 提交 / 普通按钮 |

**必须记住的点**

- `name`:提交给后端时的**字段名**,没有 name 的控件不会被提交
- `value`:提交的值
- `method`:`get` 数据拼在网址后面,`post` 放在请求体里;`action` 是提交到的接口地址
- `label` 的 `for` 要和 input 的 `id` 对应,点文字也能聚焦输入框
- 常用属性:`placeholder`(提示文字)、`required`(必填)、`disabled`(禁用)、`readonly`(只读)、`maxlength`(最大长度)

## 7. 块级元素与行内元素

| 类型 | 特点 | 例子 |
| --- | --- | --- |
| 块级元素 | 独占一行,可设置宽高 | `div`、`p`、`h1`、`ul`、`li`、`table`、`form` |
| 行内元素 | 不换行,宽高由内容决定 | `span`、`a`、`strong`、`em` |
| 行内块元素 | 不换行,但可以设置宽高 | `img`、`input`、`button` |

- `<div>`:通用块级容器,用来分区、布局
- `<span>`:通用行内容器,用来给一小段文字单独加样式
- 这两个本身没有语义和样式,必须配合 CSS 才有意义

## 8. 语义化标签

HTML5 提供了表达页面区域含义的标签,比满屏 `div` 更清晰,对搜索引擎和无障碍也更友好。

```html
<header>页头:logo、导航</header>
<nav>导航栏</nav>
<main>
  <article>文章内容</article>
  <aside>侧边栏</aside>
</main>
<section>页面中的一个区块</section>
<footer>页脚:版权信息</footer>
```

## 9. 全局属性:id、class、style

- `id`:元素的唯一标识,**一个页面内不能重复**,常用于 JS 获取元素、页内跳转
- `class`:类名,**可以重复,可以多个**(`class="a b"`),用于 CSS 批量设置样式
- `style`:行内样式 `style="color:red;"`,临时用可以,正式项目优先写在 CSS 里
- 还有 `title`(鼠标悬停提示)、`data-*`(自定义数据)、`hidden`(隐藏)

## 10. 与 CSS、JavaScript 的关系

```html
<head>
  <link rel="stylesheet" href="style.css">
  <style> h1 { color: blue; } </style>
</head>
<body>
  <button id="btn">点我</button>
  <script src="app.js"></script>
  <script>
    document.getElementById("btn").onclick = function () {
      alert("你点了按钮");
    };
  </script>
</body>
```

- CSS 通过 `<link>` 引入外部文件,或写在 `<style>` 里
- JS 通过 `<script>` 引入,习惯放在 `</body>` 之前,保证页面元素已经加载
- 复习 HTML 时,**CSS 的选择器、盒模型、Flex 布局**和 **JS 的 DOM 操作、fetch 请求**是紧接着要补的内容

## 11. 和 FastAPI / AI 应用的联系

做 AI 应用时,不一定要学很深的前端,但要能写一个简单页面调用自己的接口。最小示例:

```html
<input id="q" placeholder="输入你的问题">
<button onclick="ask()">发送</button>
<div id="answer"></div>

<script>
async function ask() {
  const q = document.getElementById("q").value;
  const res = await fetch("http://127.0.0.1:8000/chat", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ question: q })
  });
  const data = await res.json();
  document.getElementById("answer").innerText = data.answer;
}
</script>
```

- 页面在浏览器里运行,通过 `fetch` 调后端接口
- 前端页面和后端地址不同源时会遇到**跨域**问题,需要在 FastAPI 里配置 CORS(你学的课程里有这一节)
- 想快速出界面,也可以用 Streamlit、Gradio 这类 Python 工具,不用手写 HTML

## 12. 常见易错点

1. 标签没闭合或嵌套交叉,页面错乱
2. 忘记写 `<meta charset="UTF-8">`,中文乱码
3. 图片/CSS/JS 路径写错,资源加载不出来
4. 表单控件没写 `name`,后端收不到数据
5. `id` 重复,JS 只会找到第一个
6. 用多个 `&nbsp;` 或空 `<br>` 排版,应该用 CSS
7. 用 `<table>` 做布局,应该用 `div` + CSS(Flex/Grid)
8. 单选按钮 `name` 不一致,导致可以同时选中多个

## 13. 复习自测清单

能不看资料回答出来,就算掌握:

- [ ] 手写出一个完整的 HTML 基本结构
- [ ] 说出 `head` 和 `body` 的区别
- [ ] 区分块级、行内、行内块元素,各举三个例子
- [ ] 写出带链接、图片的页面,并说清相对路径写法
- [ ] 写出有表头的表格,并会用 `colspan`/`rowspan`
- [ ] 写出含文本框、单选、多选、下拉框、提交按钮的表单
- [ ] 说出表单里 `name`、`id`、`for` 各自的作用
- [ ] 说出 `id` 和 `class` 的区别
- [ ] 说出什么是语义化标签,举例三个
- [ ] 解释 HTML、CSS、JS 各自的分工

## 14. 建议的练习

1. **个人简历页**:标题、照片、基本信息表格、技能列表、联系方式链接。覆盖文本、图片、列表、表格、链接
2. **注册表单页**:包含用户名、密码、性别、爱好、城市、自我介绍。覆盖全部表单控件
3. **简易聊天页**:一个输入框、一个按钮、一个显示区域,配合 FastAPI 的 `/chat` 接口跑通(第 11 节的示例)

练习的价值大于重复看笔记,建议每个都自己手敲一遍,不要复制粘贴。

## 15. 学习建议

- HTML 本身内容不多,系统复习 **1\~2 天**足够,标签不用死记,用的时候查 MDN 文档即可
- 重点掌握:**基本结构、表单、常用标签、语义化**
- 对你的方向(AI 应用)来说,HTML/CSS/JS 属于"能写简单页面、能看懂"的程度,不需要深入。把主要时间留给 Python、FastAPI 和 AI 应用本身
