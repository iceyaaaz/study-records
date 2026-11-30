# CSS 复习文档

面向零基础复习,重点放在"够用":能看懂样式代码、能写出常见页面布局(尤其是 Flex)、能给自己的小页面做基本美化。

## 1. CSS 是什么

CSS(Cascading Style Sheets,层叠样式表)负责控制 HTML 元素的**外观和布局**:颜色、字体、大小、间距、位置等。

基本写法:**选择器 + 声明块**

```css
h1 {
  color: red;
  font-size: 32px;
}
```

- `h1` 是选择器,决定给谁加样式
- `color: red;` 是一条声明,由 属性名: 属性值; 组成,别忘了分号

## 2. 三种引入方式

```html
<!-- 1. 行内样式:优先级最高,只适合临时用 -->
<p style="color: red;">文字</p>

<!-- 2. 内部样式表:写在 head 的 style 里 -->
<style>
  p { color: red; }
</style>

<!-- 3. 外部样式表:最推荐,便于复用和维护 -->
<link rel="stylesheet" href="style.css">
```

## 3. 选择器

| 选择器 | 写法 | 含义 |
| --- | --- | --- |
| 标签选择器 | `p { }` | 选中所有 p 标签 |
| 类选择器 | `.box { }` | 选中 class="box" 的元素,**最常用** |
| id 选择器 | `#title { }` | 选中 id="title" 的元素 |
| 通配选择器 | `* { }` | 选中所有元素,常用来清除默认边距 |
| 分组选择器 | `h1, h2, p { }` | 同时选中多个 |
| 后代选择器 | `div p { }` | div 里面所有层级的 p |
| 子选择器 | `div > p { }` | div 的直接子元素 p |
| 交集选择器 | `p.red { }` | 既是 p 又带 red 类 |
| 属性选择器 | `input[type=text] { }` | 按属性筛选 |

**伪类**(元素的某种状态):

```css
a:hover { color: red; }        /* 鼠标悬停 */
input:focus { border-color: blue; }  /* 获得焦点 */
li:first-child { }             /* 第一个子元素 */
li:nth-child(2n) { }           /* 偶数个子元素 */
```

**伪元素**(元素的某个部分):`::before`、`::after`(需配合 `content` 使用)、`::first-line`。

## 4. 优先级与继承

**优先级**:当多条规则作用于同一元素且冲突时,谁的优先级高谁生效。

`!important` > 行内样式 > id 选择器 > 类/伪类/属性选择器 > 标签选择器 > 通配符

- 优先级相同时,**后写的覆盖先写的**
- `!important` 能强行提升优先级,但会让代码难维护,尽量少用

**继承**:部分属性会被子元素自动继承,如 `color`、`font-*`、`line-height`、`text-align`;而 `margin`、`padding`、`border`、`background` 等**不会**继承。

## 5. 常用文本和颜色属性

```css
p {
  color: #333;               /* 文字颜色 */
  font-size: 16px;           /* 字号 */
  font-weight: bold;         /* 粗细 */
  font-family: Arial, 'Microsoft YaHei', sans-serif;  /* 字体,依次回退 */
  line-height: 1.6;          /* 行高 */
  text-align: center;        /* 水平对齐 */
  text-decoration: none;     /* 去掉下划线(常用于 a 标签) */
  letter-spacing: 1px;       /* 字间距 */
}
```

**颜色写法**:

- 关键字:`red`
- 十六进制:`#ff0000`、简写 `#f00`
- RGB / RGBA:`rgb(255, 0, 0)`、`rgba(255, 0, 0, 0.5)`(最后是透明度)

## 6. 盒模型(核心)

每个元素都是一个"盒子",由内到外:**内容(content)→ 内边距(padding)→ 边框(border)→ 外边距(margin)**。

```css
.box {
  width: 200px;
  height: 100px;
  padding: 10px;                 /* 内容与边框的距离 */
  border: 2px solid #333;        /* 粗细 样式 颜色 */
  margin: 20px;                  /* 盒子与外面的距离 */
}
```

- 简写顺序:`margin: 上 右 下 左;` 一个值代表四边相同,两个值代表 上下 左右
- `margin: 0 auto;` 可以让**有宽度的块级元素**水平居中
- **`box-sizing: border-box;`**:让 width 包含 padding 和 border,计算尺寸更直观,几乎所有项目都会全局设置:

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
```

- 相邻块级元素的上下 margin 会**合并**(取较大值),这是一个常见的坑

## 7. 显示模式 display

| 值 | 效果 |
| --- | --- |
| `block` | 块级:独占一行,可设置宽高 |
| `inline` | 行内:不换行,**宽高设置无效** |
| `inline-block` | 行内块:不换行,宽高有效 |
| `none` | 隐藏,且不占位置 |
| `flex` | 弹性布局容器(见第 10 节) |
| `grid` | 网格布局容器 |

`visibility: hidden` 也能隐藏元素,但**仍然占位**。

## 8. 背景、边框、圆角、阴影

```css
.card {
  background-color: #f5f5f5;
  background-image: url(bg.png);
  background-size: cover;       /* 铺满 */
  background-repeat: no-repeat;

  border: 1px solid #ddd;
  border-radius: 8px;           /* 圆角,50% 可变成圆形 */
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);  /* 水平 垂直 模糊 颜色 */
}
```

## 9. 定位 position

| 值 | 说明 |
| --- | --- |
| `static` | 默认,正常文档流 |
| `relative` | 相对自己原来的位置偏移,**仍占原位**;常作为子元素绝对定位的参照 |
| `absolute` | 相对最近的**有定位的祖先**偏移,脱离文档流 |
| `fixed` | 相对浏览器窗口固定,滚动不动(如顶部导航、返回顶部按钮) |
| `sticky` | 滚动到阈值前像正常元素,之后像 fixed(吸顶效果) |

```css
.parent { position: relative; }
.child  { position: absolute; top: 10px; right: 10px; }  /* 贴在父元素右上角 */
```

- 配合 `top / right / bottom / left` 偏移,`z-index` 控制层叠顺序(数字大的在上)

## 10. Flex 弹性布局(重点)

现代页面布局最常用的方式,给**父元素**设置 `display: flex`,子元素就能灵活排列。

```css
.container {
  display: flex;
  flex-direction: row;           /* 主轴方向:row(默认)/ column */
  justify-content: space-between; /* 主轴对齐 */
  align-items: center;           /* 交叉轴对齐 */
  flex-wrap: wrap;               /* 放不下时换行 */
  gap: 10px;                     /* 子元素间距 */
}
.item {
  flex: 1;                       /* 按比例分配剩余空间 */
}
```

**两条轴**:主轴(默认水平)和交叉轴(与主轴垂直)。`flex-direction: column` 会让主轴变成垂直方向。

| 属性 | 常用值 |
| --- | --- |
| `justify-content` | `flex-start`、`center`、`flex-end`、`space-between`、`space-around`、`space-evenly` |
| `align-items` | `flex-start`、`center`、`flex-end`、`stretch`(默认) |

**让一个元素水平垂直居中(最常用)**:

```css
.parent {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}
```

**典型聊天页布局**:整体 `flex-direction: column`,消息区域 `flex: 1; overflow-y: auto;` 占满剩余空间并可滚动,底部输入栏固定高度。

## 11. Grid 网格布局(了解)

适合二维布局(同时控制行和列):

```css
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);  /* 三列等宽 */
  gap: 16px;
}
```

简单记忆:**一维排列用 Flex,二维网格用 Grid**。入门阶段熟练 Flex 即可。

## 12. 常用单位

| 单位 | 含义 |
| --- | --- |
| `px` | 固定像素 |
| `%` | 相对父元素 |
| `em` | 相对当前元素(或父元素)字号 |
| `rem` | 相对根元素(html)字号,适合做统一缩放 |
| `vw / vh` | 相对视口宽 / 高的 1% |

## 13. 响应式布局

让页面在手机和电脑上都显示得合理。前提是 HTML 里写了 viewport 的 meta 标签。

```css
.box { width: 50%; }

@media (max-width: 600px) {   /* 屏幕宽度不超过 600px 时 */
  .box { width: 100%; }
}
```

思路:先写**手机端**样式,再用 `min-width` 的媒体查询向大屏扩展(移动优先);图片常用 `max-width: 100%; height: auto;` 防止撑破页面。

## 14. 溢出与过渡

**溢出**:内容超出盒子时的处理

```css
.box { overflow: hidden; }   /* 超出隐藏 */
.box { overflow: auto; }     /* 超出时出现滚动条 */

/* 单行文字超出显示省略号 */
.text {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
```

**过渡**:让属性变化有动画效果

```css
.btn {
  background: blue;
  transition: background 0.3s;
}
.btn:hover { background: darkblue; }
```

## 15. 常见易错点

1. 声明末尾漏了分号,或大括号没闭合,后面的样式全部失效
2. 行内元素(如 span、a)设置 width / height 无效,需要改 `display`
3. 没有设置 `box-sizing: border-box`,加了 padding 后盒子变大、布局错位
4. `margin: 0 auto` 对没有宽度的元素,或对行内元素无效
5. `absolute` 定位没给父元素设置 `position: relative`,结果相对整个页面定位
6. 以为 `margin`、`border` 会被继承
7. 样式不生效时,先检查选择器优先级和拼写,再用浏览器 **F12 开发者工具**查看实际生效的规则
8. `class` 的选择器忘了加点 `.`,`id` 的忘了加 `#`

## 16. 复习自测清单

能不看资料回答出来,就算掌握:

- [ ] 写出三种引入 CSS 的方式,并说出优先级关系
- [ ] 说出标签、类、id 选择器的写法和优先级顺序
- [ ] 画出盒模型,说出 content / padding / border / margin 各自的位置
- [ ] 说明 `box-sizing: border-box` 的作用
- [ ] 区分 block、inline、inline-block
- [ ] 说出 relative、absolute、fixed 的区别
- [ ] 用 Flex 写出水平垂直居中
- [ ] 说明 Flex 的主轴、交叉轴和 `justify-content` / `align-items` 的区别
- [ ] 写出一个简单的媒体查询
- [ ] 会用 F12 开发者工具调试样式

## 17. 建议的练习

1. **给上一份 HTML 练习页面(个人简历页)加样式**:调整字体、颜色、间距、卡片圆角和阴影
2. **导航栏**:用 Flex 做一个左边 logo、右边菜单的横向导航
3. **聊天页面样式**:顶部标题、中间可滚动的消息区、底部输入框和按钮,消息气泡左右分开(用户靠右,AI 靠左)
4. **适配手机**:给聊天页加 viewport 和媒体查询,在手机和电脑上都显示正常

建议边写边用 F12 调试,尝试修改数值观察变化,比只看笔记记得牢。

## 18. 学习建议

- CSS 属性很多,**不需要全背**,重点掌握:选择器、盒模型、display、position、**Flex**,其余用的时候查 MDN
- 系统复习约 **2\~3 天**,之后靠写页面练习巩固
- 对你的 AI 应用方向,CSS 的定位是"能把页面排得整齐、能做出简单聊天界面"即可,不用追求精美
- 想省时间,也可以让 AI 生成样式,你负责看懂并能调整
- 下一步是 **JavaScript**,它负责让页面动起来(点击事件、操作页面、用 fetch 调用你的 FastAPI 接口)
