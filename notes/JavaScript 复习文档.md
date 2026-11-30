# JavaScript 复习文档

面向零基础复习,你已经在学 Python,所以文中会穿插和 Python 的对照。重点放在“够用”:能看懂脚本、能操作页面、能用 fetch 调用自己的 FastAPI 接口。

## 1. JS 是什么

JavaScript 是运行在**浏览器**里的编程语言(也可以用 Node.js 在服务器端运行),负责让页面“动起来”:响应点击、修改页面内容、向后端请求数据。

- 网页三件套:HTML 管结构,CSS 管样式,JS 管行为
- 和 Java 没有关系,只是名字像

**引入方式**

```html
<!-- 内部脚本 -->
<script>
  console.log('Hello JS');
</script>

<!-- 外部脚本:推荐,放在 body 末尾,保证页面元素已加载 -->
<script src='app.js'></script>
```

`console.log()` 把内容输出到浏览器控制台(按 F12 打开),是最常用的调试方式。

## 2. 变量与常量

```js
let age = 20;        // 可以重新赋值的变量
const name = '小明';  // 常量,不能重新赋值
var x = 1;           // 老写法,有作用域问题,不推荐
```

- **优先用 `const`,需要修改时才用 `let`,不用 `var`**
- 变量名区分大小写,习惯用驼峰命名:`userName`
- 语句末尾的分号建议写上
- `const` 声明的对象和数组,内部内容仍然可以修改,只是不能把变量重新指向别的东西

## 3. 数据类型

| 类型 | 例子 | 说明 |
| --- | --- | --- |
| number | `1`、`3.14` | 整数小数都是 number |
| string | `'abc'`、`"abc"` | 字符串 |
| boolean | `true`、`false` | 布尔值,**小写** |
| undefined | `undefined` | 变量声明了但没赋值 |
| null | `null` | 主动表示“空” |
| object | `{}`、`[]` | 对象、数组、函数等 |

```js
typeof 123;      // 'number'
typeof 'a';      // 'string'
typeof [];       // 'object'(数组也是对象,判断数组用 Array.isArray())
```

**类型转换**:`Number('12')`、`String(12)`、`parseInt('12px')`、`parseFloat('3.14')`。

**假值**(在条件判断中被当作 false 的值):`false`、`0`、`''`、`null`、`undefined`、`NaN`。其余都是真值,包括空数组 `[]` 和空对象 `{}`(这点和 Python 不同)。

## 4. 运算符

```js
// 算术:+ - * / % **
// 比较:> < >= <=
// 逻辑:&& || !

1 == '1';    // true,会做类型转换
1 === '1';   // false,类型也要相同
```

- **始终使用 `===` 和 `!==`**,避免隐式类型转换带来的坑
- `+` 遇到字符串会变成拼接:`'1' + 2` 得到 `'12'`
- 三元运算符:`条件 ? 值1 : 值2`

## 5. 流程控制

```js
// 条件
if (score >= 90) {
  console.log('优秀');
} else if (score >= 60) {
  console.log('及格');
} else {
  console.log('不及格');
}

// for 循环
for (let i = 0; i < 5; i++) {
  console.log(i);
}

// while 循环
while (n > 0) {
  n--;
}

// 遍历数组的值
for (const item of arr) { }

// 遍历对象的键
for (const key in obj) { }

// switch
switch (day) {
  case 1: console.log('周一'); break;
  default: console.log('其他');
}
```

`switch` 的每个 case 后记得写 `break`,否则会继续执行下一个 case。

## 6. 函数

```js
// 函数声明
function add(a, b) {
  return a + b;
}

// 函数表达式
const add2 = function (a, b) { return a + b; };

// 箭头函数(最常用)
const add3 = (a, b) => a + b;
const square = x => x * x;
const greet = () => { console.log('hi'); };

// 默认参数
function hello(name = '同学') { return `你好,${name}`; }
```

- 没有 `return` 的函数返回 `undefined`
- 函数可以作为参数传递(回调函数),这是 JS 的核心特点
- 箭头函数的写法简洁,也有一些和 `this` 相关的差别,入门阶段先会写会用即可

## 7. 数组

```js
const arr = [1, 2, 3];
arr[0];            // 1,下标从 0 开始
arr.length;        // 3

arr.push(4);       // 末尾添加
arr.pop();         // 删除末尾
arr.unshift(0);    // 开头添加
arr.shift();       // 删除开头
arr.slice(1, 3);   // 截取,不改原数组
arr.splice(1, 1);  // 删除或插入,会改原数组
arr.includes(2);   // 是否包含
arr.indexOf(2);    // 位置,没有返回 -1
```

**高阶方法(重点,都不改原数组)**

```js
const nums = [1, 2, 3, 4];

nums.forEach(n => console.log(n));        // 遍历
nums.map(n => n * 2);                     // [2, 4, 6, 8] 映射成新数组
nums.filter(n => n > 2);                  // [3, 4] 过滤
nums.find(n => n > 2);                    // 3 找第一个满足的
nums.reduce((sum, n) => sum + n, 0);      // 10 累计
```

对应 Python:`map` 类似列表推导式,`filter` 类似带 if 的列表推导式。

## 8. 对象与 JSON

```js
const user = {
  name: '小明',
  age: 20,
  skills: ['Python', 'SQL'],
  sayHi() { console.log('hi'); }
};

user.name;            // 点语法
user['age'];          // 方括号语法,键是变量时用它
user.city = '沈阳';   // 新增或修改
delete user.age;      // 删除

Object.keys(user);    // 所有键
Object.values(user);  // 所有值
```

**解构、展开、可选链(ES6 常用写法)**

```js
const { name, age } = user;           // 解构取值
const [a, b] = [1, 2];                // 数组解构
const copy = { ...user, age: 21 };    // 展开,复制并覆盖
user?.address?.city;                  // 可选链,中间为空不报错,返回 undefined
```

**JSON**:前后端传数据最常用的文本格式,长得像对象,但键必须是双引号字符串。

```js
const text = JSON.stringify({ q: '你好' });  // 对象转 JSON 字符串
const obj = JSON.parse(text);               // JSON 字符串转对象
```

对应 Python:对象像字典 dict,`JSON.stringify` / `JSON.parse` 像 `json.dumps` / `json.loads`。

## 9. 字符串与模板字符串

```js
const s = 'Hello JS';
s.length;
s.toUpperCase();
s.includes('JS');
s.split(' ');           // ['Hello', 'JS']
s.trim();               // 去掉首尾空格
s.slice(0, 5);          // 'Hello'
s.replace('JS', 'AI');

// 模板字符串(反引号),可嵌入变量和表达式
const msg = `你好,${name},明年 ${age + 1} 岁`;
```

模板字符串类似 Python 的 f-string。

## 10. DOM 操作

DOM 是浏览器把 HTML 转成的一棵“树”,JS 通过它来读取和修改页面。

```js
// 获取元素
const box = document.getElementById('box');
const btn = document.querySelector('.btn');        // 第一个匹配的元素
const items = document.querySelectorAll('li');     // 所有匹配的元素

// 修改内容
box.innerText = '新文字';      // 纯文本
box.innerHTML = '<b>加粗</b>'; // 会解析 HTML(用于用户输入时有 XSS 风险)

// 修改样式和类
box.style.color = 'red';
box.classList.add('active');
box.classList.remove('active');
box.classList.toggle('active');

// 修改属性
img.setAttribute('src', 'a.png');
input.value;                    // 读取输入框内容

// 创建和添加元素
const li = document.createElement('li');
li.innerText = '新项目';
list.appendChild(li);
li.remove();                    // 删除
```

**注意**:`querySelector` 找不到元素会返回 `null`,对它调用属性会报错,多半是脚本写在了元素前面,或者选择器写错。

## 11. 事件

```html
<button id='btn'>点我</button>
<input id='q'>

<script>
  const btn = document.getElementById('btn');

  btn.addEventListener('click', () => {
    console.log('被点击了');
  });

  document.getElementById('q').addEventListener('keydown', (e) => {
    if (e.key === 'Enter') console.log('按了回车');
  });
</script>
```

| 事件 | 触发时机 |
| --- | --- |
| `click` | 点击 |
| `input` | 输入框内容变化 |
| `change` | 内容改变并失焦、下拉框选择 |
| `keydown` | 按下键盘 |
| `submit` | 表单提交 |
| `mouseover` | 鼠标移入 |
| `DOMContentLoaded` | 页面 HTML 加载完成 |

- 事件回调的参数 `e` 是事件对象,`e.target` 是触发事件的元素
- 表单提交会刷新页面,用 `e.preventDefault()` 阻止
- **事件委托**:把事件绑定在父元素上,用 `e.target` 判断点的是谁,适合动态生成的列表

## 12. 异步编程(重点)

浏览器里很多操作要等待(网络请求、定时器),JS 不会卡住等待,而是先去做别的事,等结果回来再处理,这就是**异步**。

**定时器**

```js
setTimeout(() => console.log('1 秒后执行一次'), 1000);
const id = setInterval(() => console.log('每秒执行'), 1000);
clearInterval(id);
```

**Promise 与 async/await**

```js
// Promise 写法
fetch(url)
  .then(res => res.json())
  .then(data => console.log(data))
  .catch(err => console.error(err));

// async/await 写法(推荐,更像同步代码)
async function load() {
  try {
    const res = await fetch(url);
    const data = await res.json();
    console.log(data);
  } catch (err) {
    console.error(err);
  }
}
```

- `await` 只能在 `async` 函数里用
- 用 `try/catch` 捕获请求失败
- 这和你在 FastAPI 里学的 `async def` / `await` 概念相通

## 13. 用 fetch 调用后端接口

这是和你的 AI 应用方向最相关的部分。

```js
// GET 请求
const res = await fetch('http://127.0.0.1:8000/items?id=1');
const data = await res.json();

// POST 请求,发送 JSON
const res2 = await fetch('http://127.0.0.1:8000/chat', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ question: '你好' })
});
if (!res2.ok) {
  throw new Error('请求失败:' + res2.status);
}
const result = await res2.json();
```

**流式输出(逐字显示 AI 回答)的基本写法**

```js
const res = await fetch('/chat_stream', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ question: '你好' })
});
const reader = res.body.getReader();
const decoder = new TextDecoder();
while (true) {
  const { done, value } = await reader.read();
  if (done) break;
  answerBox.innerText += decoder.decode(value);
}
```

**常见问题**

- **跨域(CORS)**:页面和接口的域名或端口不同,浏览器会拦截,需要在 FastAPI 里配置 CORS 中间件
- 请求体是 JSON 时必须写 `Content-Type` 请求头
- `fetch` 只在网络失败时才会抛错,HTTP 返回 404、500 不会,所以要检查 `res.ok`

## 14. 浏览器存储

```js
localStorage.setItem('token', 'abc123');   // 存
localStorage.getItem('token');             // 取
localStorage.removeItem('token');          // 删

// 存对象要先转成字符串
localStorage.setItem('user', JSON.stringify({ name: '小明' }));
const user = JSON.parse(localStorage.getItem('user'));
```

- `localStorage` 长期保存,关闭浏览器也在;`sessionStorage` 随标签页关闭而清除
- 登录后的 token 常存在这里,请求时放进请求头 `Authorization`
- 不要在里面存密码等敏感信息

## 15. 和 Python 的主要差异

| 对比点 | Python | JavaScript |
| --- | --- | --- |
| 代码块 | 缩进 | 大括号 `{}` |
| 变量声明 | 直接赋值 | `let` / `const` |
| 布尔值 | `True` / `False` | `true` / `false` |
| 空值 | `None` | `null` / `undefined` |
| 字典 / 列表 | `dict` / `list` | 对象 / 数组 |
| 相等判断 | `==` | 用 `===` |
| 逻辑运算 | `and or not` | `&& \|\| !` |
| 空列表的真假 | 假 | 真 |
| 字符串格式化 | f-string | 模板字符串 |
| 打印 | `print()` | `console.log()` |

## 16. 调试方法

1. 按 **F12** 打开开发者工具
2. **Console** 面板看报错和 `console.log` 输出,报错会指出文件和行号
3. **Network** 面板看请求:地址、状态码、请求体、返回内容,调试 fetch 必备
4. **Elements** 面板看页面最终的 HTML 和样式
5. **Sources** 面板可以打断点,单步执行

## 17. 常见易错点

1. 用 `==` 而不是 `===`,产生奇怪的类型转换结果
2. 脚本写在元素前面,`getElementById` 返回 `null`
3. 忘了写 `await`,拿到的是 Promise 对象而不是数据
4. 在没有 `async` 的函数里使用 `await`
5. 把 JSON 字符串当对象用,忘了 `JSON.parse` 或 `res.json()`
6. `forEach` 里使用 `await` 不会按预期等待,需要用 `for...of`
7. 修改数组 / 对象后页面没有变化,因为 JS 不会自动更新页面,需要自己操作 DOM(框架如 Vue 会自动做这件事)
8. `this` 指向混乱,入门阶段尽量用箭头函数和明确的变量
9. 用 `innerHTML` 直接插入用户或 AI 返回的内容,有 XSS 风险,纯文本用 `innerText`

## 18. 复习自测清单

能不看资料回答出来,就算掌握:

- [ ] 说出 `let`、`const`、`var` 的区别
- [ ] 说出 `==` 和 `===` 的区别
- [ ] 列出 JS 的基本数据类型和假值
- [ ] 写出普通函数和箭头函数
- [ ] 用 `map`、`filter` 处理数组
- [ ] 写出对象的增删改查,并会用解构
- [ ] 说明 `JSON.stringify` 和 `JSON.parse` 的作用
- [ ] 用 `querySelector` 获取元素并修改内容和样式
- [ ] 给按钮绑定点击事件
- [ ] 说明什么是异步,会写 `async/await` 和 `try/catch`
- [ ] 写出 fetch 发送 POST JSON 请求并展示返回结果
- [ ] 说出什么是跨域,在哪里解决
- [ ] 会用 F12 的 Console 和 Network 排查问题

## 19. 建议的练习

1. **待办清单**:输入框加按钮,添加事项到列表,点击事项可以删除或标记完成(练 DOM 和事件)
2. **计数器和切换主题**:练习事件、classList 和 localStorage
3. **天气或笑话展示**:用 fetch 请求一个公开 API,把结果渲染到页面(练异步和 JSON)
4. **聊天页对接 FastAPI**:输入问题,调用自己的 `/chat` 接口,把回答显示在消息区,再升级为流式显示。这是最贴合你求职方向的练习,也可以放进简历项目

建议每个练习自己手写,卡住了先看 F12 的报错和 Network,再去查文档。

## 20. 学习建议

- JS 内容较多,系统复习大约 **4\~6 天**;重点是:**函数与数组方法、对象与 JSON、DOM 与事件、async/await 与 fetch**
- 其余内容(原型链、闭包、`this` 的细节等)面试偏前端岗才会深问,你的方向了解即可
- 你的目标是 AI 应用,前端定位是“能做出调用自己后端的简单页面”。想快速出界面,可以让 AI 生成前端页面代码,你负责看懂并能调整
- 如果以后想做更完整的前端,可以再学 Vue 或 React,但不属于当前优先级,主线仍然是 Python、FastAPI、RAG 和 Agent
