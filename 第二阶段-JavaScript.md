## 一、什么是变量
- 从字面上看，变量是可变的量；从编程角度讲，变量是用于存储某种/某些数值的存储器。我们可以把变量看做一个盒子，为了区分盒子，可以用BOX1,BOX2等名称代表不同盒子，BOX1就是盒子的名字（也就是变量的名字）。

- 定义变量使用关键字var: `var 变量名`

- 变量名可以任意取名，但要遵循命名规则:
  - 1.变量必须使用字母、下划线(_)或者美元符($)开始。
  - 2.然后可以使用任意多个英文字母、数字、下划线(_)或者美元符($)组成。  
  - 3.不能使用JavaScript关键词与JavaScript保留字。

- 变量要先声明再赋值 

 ` var mychar;`
  `mychar="javascript";`
  `var mynum = 6;`

- 变量可以重复赋值

` var mychar;`
 `mychar="javascript";`
 `mychar="hello";`

- 注意:
  - 在JS中区分大小写，如变量mychar与myChar是不一样的，表示是两个变量。
  - 变量虽然也可以不声明，直接使用，但不规范，需要先声明，后使用。

## 二、什么是函数
- 函数是完成某个特定功能的一组语句。如没有函数，完成任务可能需要五行、十行、甚至更多的代码。这时我们就可以把完成特定功能的代码块放到一个函数里，直接调用这个函数，就省重复输入大量代码的麻烦。

- 基本语法
  - 1. function定义函数的关键字。
  - 2. "函数名"你为函数取的名字。
  - 3. "函数代码"替换为完成特定功能的代码。
`function 函数名()`
`{`
     `函数代码;`
`}`

- 函数调用:只需直接在需要的位置写函数就ok了
  
  `function add2(){`
     `var sum = 3 + 2;`
     `alert(sum);`
  `}`
  `add2();   // 函数调用`

## 三、输出内容（document.write）： 可用于直接向 HTML 输出流写内容。简单的说就是直接在网页中输出内容。

- 第一种:输出内容用""括起，直接输出""号内的内容。

  `<script type="text/javascript">`
     `document.write("I love JavaScript！"); //内容用""括起来，""里的内容直接输出。`
  `</script>`

- 第二种:通过变量，输出内容
  
`  <script type="text/javascript">`
     `var mystr="hello world!";`
     `document.write(mystr);  //直接写变量名，输出变量存储的内容。`
  `</script>`

- 第三种:输出多项内容，内容之间用+号连接。
  
`  <script type="text/javascript">`
     `var mystr="hello";`
     `document.write(mystr+"I love JavaScript"); //多项内容之间用+号连接`
  `</script>`

- 第四种:输出HTML标签，并起作用，标签使用""括起来。

`  <script type="text/javascript">`
     `var mystr="hello";`
     `document.write(mystr+"<br>");//输出hello后，输出一个换行符`
     `document.write("JavaScript");`
  `</script>`

- `alert`输出内容，可以是字符串或变量，与`document.write` 相似。

## 四、确认（confirm 消息对话框）
- 常用于允许用户做选择的动作，如：“你对吗？”等。弹出对话框(包括一个确定按钮和一个取消按钮)。
- `confirm(str);`
  - str：在消息对话框中要显示的文本
  - 返回值: Boolean值：当用户点击"确定"按钮时，返回true；当用户点击"取消"按钮时，返回false
- 通过返回值可以判断用户点击了什么按钮

`<script type="text/javascript">`
    `var mymessage=confirm("你喜欢JavaScript吗?");`
    `if(mymessage==true)`
    `{   document.write("很好,加油!");   }`
    `else`
    `{  document.write("JS功能强大，要学习噢!");   }`
  `</script>`

- 消息对话框是排它的，即用户在点击对话框按钮前，不能进行任何其它操作

## 五、提问（prompt 消息对话框）
- prompt弹出消息对话框,通常用于询问一些需要与用户交互的信息。弹出消息对话框（包含一个确定按钮、取消按钮与一个文本输入框）。
- `prompt(str1, str2);`
  - str1: 要显示在消息对话框中的文本，不可修改
  - str2：文本框中的内容，可以修改
- 返回值:
 - 1. 点击确定按钮，文本框中的内容将作为函数返回值
 - 2. 点击取消按钮，将返回null

`var myname=prompt("请输入你的姓名:");`
`if(myname!=null)`
  `{   alert("你好"+myname); }`
`else`
  `{  alert("你好 my friend.");  }`

- 注:在用户点击对话框的按钮前，不能进行任何其它操作。

## 六、打开新窗口（window.open）
- open() 方法可以查找一个已经存在或者新建的浏览器窗口。
- window.open([URL], [窗口名称], [参数字符串])
  - URL：可选参数，在窗口中要显示网页的网址或路径。如果省略这个参数，或者它的值是空字符串，那么窗口就不显示任何文档。
  - 窗口名称：可选参数，被打开窗口的名称。
    - 1.该名称由字母、数字和下划线字符组成。
    - 2."_top"、"_blank"、"_self"具有特殊意义的名称。_blank：在新窗口显示目标网页。 _self：在当前窗口显示目标网页。 _top：框架网页中在上部窗口中显示目标网页。
    - 3.相同 name 的窗口只能创建一个，要想创建多个窗口则 name 不能相同。
    - 4.name 不能包含有空格。
  - 参数字符串：可选参数，设置窗口参数，各参数用逗号隔开。（top,left,width,height,menubar,toolbar,scrollbars,status）

- 例如:打开http://www.imooc.com网站，大小为300px * 200px，无菜单，无工具栏，无状态栏，有滚动条窗口：

`<script type="text/javascript"> window.open('http://www.imooc.com','_blank','width=300,height=200,menubar=no,toolbar=no, status=no,scrollbars=yes')`
`</script>`

## 七、关闭窗口（window.close）
- `window.close();   //关闭本窗口`
- `<窗口对象>.close();   //关闭指定的窗口`
- 例如:关闭新建的窗口。

`<script type="text/javascript">`
   `var mywin=window.open('http://www.imooc.com'); //将新打的窗口对象，存储在变量mywin中`
   `mywin.close();`
`</script>`

  - 注意:上面代码在打开新窗口的同时，关闭该窗口，看不到被打开的窗口。

## 八、DOM
- 文档对象模型DOM（Document Object Model）定义访问和处理HTML文档的标准方法。DOM 将HTML文档呈现为带有元素、属性和文本的树结构（节点树）。
- HTML文档可以说由节点构成的集合，三种常见的DOM节点:
  - 1. 元素节点：上图中`<html>、<body>、<p>`等都是元素节点，即标签。
  - 2. 文本节点:向用户展示的内容，如<`li>...</li>`中的JavaScript、DOM、CSS等文本.
  - 3. 属性节点:元素属性，如<a>标签的链接属性href="http://www.imooc.com"。

### 1、通过ID获取元素
- `document.getElementById(“id”)`
- 注:获取的元素是一个对象，如想对元素进行操作，我们要通过它的属性或方法。

`<p id="con">JavaScript</p>`
`<script type="text/javascript">`
  `var mychar=document.getElementById("con");`
  `document.write("结果:"+mychar); //输出获取的P标签。 `
`</script>`

   - 结果:null或[object HTMLParagraphElement]

### 2、innerHTML 属性
- innerHTML 属性用于获取或替换 HTML 元素的内容。 
- `Object.innerHTML`
   - 1.Object是获取的元素对象，如通过document.getElementById("ID")获取的元素。
   - 2.注意书写，innerHTML区分大小写。

`<script type="text/javascript">`
  `var mychar=document.getElementById("con")           ;`
  `document.write("原标题:"+mychar.innerHTML+"<br>"); //输出原h2标签内容`
  `mychar.innerHTML = 'Hello World!'`
  `document.write("修改后的标题:"+mychar.innerHTML); //输出修改后h2标签内容`
`</script>`

### 3、改变 HTML 样式
- `Object.style.property=new style;`
- 注意:Object是获取的元素对象，如通过document.getElementById("id")获取的元素。

- `<h2 id="con">I love JavaScript</H2>`
  `<p> JavaScript使网页显示动态效果并实现与用户交互功能。</p>`
  `<script type="text/javascript">`
    `var mychar= document.getElementById("con");`
    `mychar.style.color = "red";`
    `mychar.style.backgroundColor = "#ccc";`
    `mychar.style.width = "300px";`
  `</script>`

### 4、显示和隐藏（display属性）
- `Object.style.display = value`
- 注意:Object是获取的元素对象，如通过document.getElementById("id")获取的元素。

`<script type="text/javascript"> `
        `function hidetext()  `
	`{  `
	     `var mychar = document.getElementById("con");`
             `mychar.style.display="none";`
	`}  `
        `function showtext()  `
	`{  `
             `var mychar = document.getElementById("con");`
             `mychar.style.display="block";`
	`}`
`</script> `

### 5、控制类名（className 属性）
- className 属性设置或返回元素的class 属性。
- `object.className = classname`
  - 1.获取元素的class 属性
  - 2. 为网页内的某个元素指定一个css样式来更改该元素的外观

` <p id="p1" > JavaScript使网页显示动态效果并实现与用户交互功能。</p>`
    `<input type="button" value="添加样式" onclick="add()"/>`
	`<p id="p2" class="one">JavaScript使网页显示动态效果并实现与用户交互功能。</p>`
    `<input type="button" value="更改外观" onclick="modify()"/>`

	`<script type="text/javascript">`
	   `function add(){`
	      `var p1 = document.getElementById("p1");`
	      `p1.className = 'one';`
	   `}`
	   `function modify(){`
	      `var p2 = document.getElementById("p2");`
	      `p2.className = 'two';`
	   `}`
	`</script>`

