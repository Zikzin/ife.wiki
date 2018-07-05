## 一、什么是变量
### 从字面上看，变量是可变的量；从编程角度讲，变量是用于存储某种/某些数值的存储器。我们可以把变量看做一个盒子，为了区分盒子，可以用BOX1,BOX2等名称代表不同盒子，BOX1就是盒子的名字（也就是变量的名字）。

### 定义变量使用关键字var: `var 变量名`

- 变量名可以任意取名，但要遵循命名规则:
  - 1.变量必须使用字母、下划线(_)或者美元符($)开始。
  - 2.然后可以使用任意多个英文字母、数字、下划线(_)或者美元符($)组成。  
  - 3.不能使用JavaScript关键词与JavaScript保留字。

- 变量要先声明再赋值(用 var 或 let 语句声明的变量，如果没有赋初始值，则其值为 undefined。)

 ` var mychar;`
  `mychar="javascript";`
  `var mynum = 6;`

- 你可以使用 undefined 来判断变量是否已赋值.( 以下的代码中，变量input未被赋值，因而if条件语句的求值结果是true。)
  `var input;`
  `if(input === undefined){`
     `doThis();`
  `} else {`
     `doThat();`
  }
 
- undefined 值在布尔类型环境中会被当作 false。例如，下面的代码将会执行函数 myFunction，因为数组myArray中的元素未被赋值：
  
    `var myArray = [];`

    `if (!myArray[0]) {`
      `myFunction(); `
    `}`

- 数值类型环境中 undefined 值会被转换为 NaN。
  ` var a;`
   `// 计算为 NaN`
   `a + 2;`
  
- 当你对一个 null 变量求值时，空值 null 在数值类型环境中会被当作0来对待，而布尔类型环境中会被当作 false。例如：  
   
    `var n = null;`
    `typeof(n);`
    `// "object"`
    `// The Null type has exactly one value, called null.`
    `console.log(n * 32); // 0`



- 变量可以重复赋值

` var mychar;`
 `mychar="javascript";`
 `mychar="hello";`

- 注意:
  - 在JS中区分大小写，如变量mychar与myChar是不一样的，表示是两个变量。
  - 变量虽然也可以不声明，直接使用，但不规范，需要先声明，后使用。

### 变量的作用域
  - 在所有函数之外声明的变量，叫做全局变量，因为它可被当前文档中的任何其他代码所访问。在函数内部声明的变量，叫做局部变量，因为它只能在该函数内部访问。
  - ECMAScript 6 之前的JavaScript没有 语句块 作用域；相反，语句块中声明的变量将成为语句块所在代码段的局部变量。例如，如下的代码将在控制台输出 5，因为 x 的作用域是声明了 x 的那个函数（或全局范围），而不是 if 语句块。
  - `if (true) {`
       `var x = 5;`
   `}`
   `console.log(x); // 5`

  - 如果使用 ECMAScript 6 中的 let 声明，上述行为将发生变化。
  - `if (true) {`
      `let y = 5;`
    `}`
    `console.log(y); // ReferenceError: y is not defined`

### 变量的数据类型 
- 1、String: 字符串（文字序列）。 要表示变量的值是字符串，你必须将它们用引号包裹起来。
- 2、Number: 数字。不用引号包围。
- 3、Boolean: 布尔(逻辑)值。一个 True/False （真 / 假）值。 true/false 是 JS 里的特殊关键字，不需要引号。
- 4、Array: 数组，一种允许你存储多个值在一个引用里的结构。
- 5、Object: 对象，基本上 JavaScript 里的任何东西都是对象，而且都可以被储存在变量里。将这个牢记于心。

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

## 九、运算符
### 相等： === 
- 它将测试两个值是否相等，而且会返回一个 true/false （布尔型）值。

### 非，不等：! 、 !=
- 经常与相等运算一起使用，非运算符在JS中表示逻辑非——它也返回一个布尔值。
- 原本的值是 true ，但是返回了 false 因为之后我们做了非运算：

  `var myVariable = 3;`

  `!myVariable === 3;    // false`

- 这里我们测试了" myVariable 是否等于 3"。这里返回了 false ，因为它等于 3。

  `var myVariable = 3;`
  `myVariable !== 3;    // false`   

## 十、字符串
### 1、检索特定字符串字符
- 可以使用方括号符号返回字符串中的任何字符：如： `var browserType = 'mozilla';  browserType[0]; // m`
- 检索任何字符串的最后一个字符: `browserType[browserType.length-1];`

### 2、在字符串中查找子字符串并提取它
- `browserType.indexOf('zilla');  // 2`
- `browserType.indexOf('vanilla');  // -1(在主字符串中找不到子字符串)`
- 使用它来查找不包含子串“mozilla”的所有字符串实例，或者如果使用否定运算符，请执行以下操作
  
   `if(browserType.indexOf('mozilla') !== -1) {`
     `// do stuff with the string`
   `}`

- 当你知道字符串中的子字符串开始的位置，以及想要结束的字符时，slice()可以用来提取它。第一个参数是开始提取的字符位置，第二个参数是提取的最后一个字符后一位置
  
  `browserType.slice(0,3); // moz`

- 在某个字符之后提取字符串中的所有剩余字符，则不必包含第二个参数，而只需要包含要从中提取的字符位置 字符串中的其余字符

  `browserType.slice(2);  // zilla`

### 3、转换大小写
`var radData = 'My NaMe Is MuD';`
`radData.toLowerCase();  // 转换成小写`
`radData.toUpperCase();  // 转换成大写`

### 4、替换字符串的某部分
- 使用replace()方法将字符串中的一个子字符串替换为另一个子字符串
- 需要两个参数 - 要被替换下的字符串和要被替换上的字符串
- 注意，想要真正更新browserType变量的值反应在真实程序里，您需要设置变量的值等于刚才的操作结果；它不会自动更新子串的值。所以事实上你需要这样写：`browserType = browserType.replace('moz','van');`。

## 十一、数组
- 可以将数组中的任何项目存储在数组中 - 字符串，数字，对象，另一个变量，甚至另一个数组，也可以混合和匹配项目类型。
- `var random = ['tree', 795, [0, 1, 2]];`
### 1、访问和修改数组项
- 使用括号表示法访问数组中的各个项目，方式与访问字符串中的字母相同

`var shopping = ['bread', 'milk', 'cheese', 'hummus', 'noodles'];`
`shopping;`
`shopping[0]; // returns "bread"`

- 还可以通过简单地向单个数组项提供新值来修改数组中的项目。

`shopping[0] = 'tahini';`
`shopping;`
`// shopping will now return [ "tahini", "milk", "cheese", "hummus", "noodles" ]`

- 请注意，数组中的数组称为多维数组。 您可以通过将两组方括号链接在一起来访问数组内的另一个数组。
  - 例如，要访问数组中的一个作为随机数组内的第三个项目的内容.
  - `var random = ['tree', 795, [0, 1, 2]];`
     `random[2][2]; // return 2(访问数组中的第三个项目，然后再访问第三个项目中的第三个项目)`

### 2、字符串和数组之间的转换 

- `split()`:会看到一个包含在一个长长的字符串中的原始数据，您可能希望将有用的项目分成更有用的表单,然后对它们进行处理，例如将它们显示在数据表中。在其最简单的形式中，这需要一个参数，您要将字符串分隔的字符，并返回分隔符之间的子串，作为数组中的项
`var myData = 'Manchester,London,Liverpool,Birmingham,Leeds,Carlisle';`
`var myArray = myData.split(','); // 用每个逗号分隔它 return: Manchester,London,Liverpool,Birmingham,Leeds,Carlisle`
`myArray;`
` myArray[0]; // the first item in the array`
`myArray[myArray.length-1]; // the last item in the array`

- 也可以使用`join()`方法进行相反的操作

`var myNewString = myArray.join(','); return: Manchester,London,Liverpool,Birmingham,Leeds,Carlisle`
`myNewString;`

- 数组转换为字符串:`toString()`
  - ` toString（）`可以比`join（）`更简单，因为它不需要一个参数，但更有限制。 使用join（）可以指定不同的分隔符

### 3、添加和删除数组项
- `push（）` ：需要添加一个或多个要添加到数组末尾的项目

`myArray.push('Cardiff');`
`myArray;`
`myArray.push('Bradford', 'Brighton');`
`myArray;`
`var newLength = myArray.push('Bristol');`

- 数组中删除最后一个项目就像在其上运行`pop（）`一样简单
` myArray.pop();`
`var removedItem = myArray.pop();`

- `unshift()`和`shift(`)以完全相同的方式工作，只是它们分别作用于数组的开始处，而不是结尾处。
 - `unshift()`: 在数组的开始增加一个元素
 - `shift()`: 删除数组的第一个元素

`myArray.unshift('Edinburgh');`
`myArray;`

`var removedItem = myArray.shift();`
`myArray;`
`removedItem;`



