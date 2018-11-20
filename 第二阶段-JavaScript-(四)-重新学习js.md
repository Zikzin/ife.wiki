## 一、引言
- 在1995 年 Netscape 一位名为 Brendan Eich 的工程师创造了 JavaScript，随后在 1996 年初，JavaScript 首先被应用于 Netscape 2 浏览器上。
- 最初的 JavaScript 名为 LiveScript，后来因为 Sun Microsystem 的 Java 语言的兴起和广泛使用，Netscape 出于宣传和推广的考虑，将它的名字从最初的 LiveScript 更改为 JavaScript。
- 几个月后，Microsoft 随着 IE 3 推出了一个与之基本兼容的语言 JScript。又几个月后，Netscape 将 JavaScript 提交至 Ecma International（一个欧洲标准化组织）， ECMAScript 标准第一版便在 1997 年诞生了，随后在 1999 年以 ECMAScript 第三版的形式进行了更新，从那之后这个标准没有发生过大的改动。由于委员会在语言特性的讨论上发生分歧，ECMAScript 第四版尚未推出便被废除，但随后于 2009 年 12 月发布的 ECMAScript 第五版引入了第四版草案加入的许多特性。第六版标准已经于2015年六月发布。
- 与大多数编程语言不同，JavaScript 没有输入或输出的概念。它是一个在主机环境（host environment）下运行的脚本语言，任何与外界沟通的机制都是由主机环境提供的。浏览器是最常见的主机环境，但在非常多的其他程序中也包含 JavaScript 解释器，如 Adobe Acrobat、Photoshop、SVG 图像、Yahoo! 的 Widget 引擎，以及 [Node.js](https://nodejs.org/en/) 之类的服务器端环境。JavaScript 的实际应用远不止这些，除此之外还有 NoSQL 数据库（如开源的 [Apache CouchDB](http://couchdb.apache.org/)）、嵌入式计算机，以及包括 [GNOME ](https://www.gnome.org/)（注：GNU/Linux 上最流行的 GUI 之一）在内的桌面环境等等。
- 是一种面向对象的动态语言，包含类型、运算符、标准内置（ built-in）对象和方法。它的语法来源于 Java 和 C，所以这两种语言的许多语法特性同样适用于 JavaScript。需要注意的一个主要区别是 JavaScript 不支持类，类这一概念在 JavaScript 通过对象原型（object prototype）得到延续（有关 ES6 类的内容参考这里[Classes](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Classes)）。另一个主要区别是 JavaScript 中的函数也是对象，JavaScript 允许函数在包含可执行代码的同时，能像其他对象一样被传递。

## 二、数字
- 根据语言规范，JavaScript 采用“IEEE 754 标准定义的双精度64位格式”（"double-precision 64-bit format IEEE 754 values"）表示数字。据此我们能得到一个有趣的结论，和其他编程语言（如 C 和 Java）不同，JavaScript 不区分整数值和浮点数值，所有数字在 JavaScript 中均用浮点数值表示，所以在进行数字运算的时候要特别注意。看看下面的例子：

`0.1 + 0.2 = 0.30000000000000004`

- 在具体实现时，整数值通常被视为32位整型变量，在个别实现（如某些浏览器）中也以32位整型变量的形式进行存储，直到它被用于执行某些32位整型不支持的操作，这是为了便于进行位操作。
- JavaScript 支持标准的[算术运算符](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Operators/Arithmetic_Operators)，包括加法、减法、取模（或取余）等等。还有一个之前没有提及的内置对象 [Math](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Math)（数学对象），用以处理更多的高级数学函数和常数：

`Math.sin(3.5);`

`var d = Math.PI * (r + r);`

- 你可以使用内置函数 [parseInt()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/parseInt) 将字符串转换为整型。该函数的第二个参数表示字符串所表示数字的基（进制）：

`parseInt("123", 10); // 123`

`parseInt("010", 10); //10`
 
  - 如果调用时没有提供第二个参数（字符串所表示数字的基），2013 年以前的 JavaScript 实现会返回一个意外的结果：

`parseInt("010");  //  8`

`parseInt("0x10"); // 16`

 - 这是因为字符串以数字 0 开头，parseInt()函数会把这样的字符串视作八进制数字；同理，0x开头的字符串则视为十六进制数字。
- 如果想把一个二进制数字字符串转换成整数值，只要把第二个参数设置为 2 就可以了：

`parseInt("11", 2); // 3`
 
- JavaScript 还有一个类似的内置函数 [parseFloat()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/parseFloat)，用以解析浮点数字符串，与parseInt()不同的地方是，parseFloat()只应用于解析十进制数字。
 - 单元运算符 + 也可以把数字字符串转换成数值：

`+ "42";   // 42`

`+ "010";  // 10`

`+ "0x10"; // 16`

 - 如果给定的字符串不存在数值形式，函数会返回一个特殊的值 NaN（Not a Number 的缩写）：

`parseInt("hello", 10); // NaN`

 - 要小心NaN：如果把 NaN 作为参数进行任何数学运算，结果也会是 NaN：

`NaN + 5; //NaN`

- 可以使用内置函数 `isNaN()` 来判断一个变量是否为 NaN：

`isNaN(NaN); // true`

- JavaScript 还有两个特殊值：Infinity（正无穷）和 -Infinity（负无穷）：

`1 / 0; //  Infinity`

`-1 / 0; // -Infinity`

- 可以使用内置函数 `isFinite()` 来判断一个变量是否是一个有穷数， 如果类型为Infinity, -Infinity 或 NaN则返回false：

`isFinite(1/0); // false `

`isFinite(Infinity); // false `

`isFinite(NaN); // false `

`isFinite(-Infinity); // false `

`isFinite(0); // true `

`isFinite(2e64); // true `

`isFinite("0"); // true,如果是纯数值类型的检测，则返回false：Number.isFinite("0");`

- **备注：**
 - [parseInt()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/parseInt) 和 [parseFloat()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/parseFloat) 函数会尝试逐个解析字符串中的字符，直到遇上一个无法被解析成数字的字符，然后返回该字符前所有数字字符组成的数字。
 - 使用运算符 "+" 将字符串转换成数字，只要字符串中含有无法被解析成数字的字符，该字符串都将被转换成 NaN。

`console.log(+'10.2abc');  // NaN`

`console.log(parseInt('10.2abc'));  // 10`

`console.log(parseFloat('10.2abc'));  // 10.2`


## 三、字符串
- JavaScript 中的字符串是一串Unicode 字符序列。这对于那些需要和多语种网页打交道的开发者来说是个好消息。更准确地说，它们是一串UTF-16编码单元的序列，每一个编码单元由一个 16 位二进制数表示。每一个Unicode字符由一个或两个编码单元来表示。
- 如果想表示一个单独的字符，只需使用**长度为 1** 的字符串
- 通过访问字符串的  长度（编码单元的个数）属性可以得到它的长度。`"hello".length; // 5`
- 这是我们第一次碰到 JavaScript 对象。我们有没有提过你可以像 [objects  ](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Object)一样使用字符串？是的，字符串也有[methods](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/String#Methods)（方法）能让你操作字符串和获取字符串的信息。

`"hello".charAt(0); // "h"`

`"hello, world".replace("hello", "goodbye"); // "goodbye, world"`

`"hello".toUpperCase(); // "HELLO"`

## 四、其他类型
- null:表示一个空值（non-value），必须使用null关键字才能访问
- undefined（未定义）:表示一个未初始化的值，也就是还没有被分配的值
- JavaScript 允许声明变量但不对其赋值，一个未被赋值的变量就是 undefined 类型。
- 还有一点需要说明的是，undefined 实际上是一个不允许修改的常量。

- JavaScript 包含布尔类型，这个类型的变量有两个可能的值，分别是 true 和 false（两者都是关键字）。根据具体需要，JavaScript 按照如下规则将变量转换成布尔类型：
 - false、0、空字符串("")、NaN、null 和 undefined 被转换为 false
 - 所有其他值被转换为 true

- 也可以使用 Boolean() 函数进行显式转换：

`Boolean(""); // false`

`Boolean(234); // true`

- 不过一般没必要这么做，因为 JavaScript 会在需要一个布尔变量时隐式完成这个转换操作（比如在 if 条件语句中）。所以，有时我们可以把转换成布尔值后的变量分别称为 真值（true values）——即值为 true  和 假值（false values）——即值为 false；也可以分别称为“真的”（truthy）和“假的”（falsy）。

## 五、变量
- 在 JavaScript 中声明一个新变量的方法是使用关键字 [let](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/let) 、[const ](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/const)和 [var](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Statements/var)：
- let 语句声明一个块级作用域的本地变量，并且可选的将其初始化为一个值。

`let a;`

`let name = 'Simon';`

 - 下面是使用  let 声明变量作用域的例子：

`// myLetVariable is *not* visible out here`

`for (let myLetVariable = 0; myLetVariable < 5; myLetVariable++) {`

  `// myLetVariable is only visible in here`

`}`

`// myLetVariable is *not* visible out here`

- const 允许声明一个不可变的常量。这个常量在定义域内总是可见的。

`const Pi = 3.14; // 设置 Pi 的值  `

`Pi = 1; // 将会抛出一个错误因为你改变了一个常量的值。`

- var 是最常见的声明变量的关键字。它没有其他两个关键字的种种限制。这是因为它是传统上在 JavaScript 声明变量的唯一方法。使用 var 声明的变量在它所声明的整个函数都是可见的。

`var a;`

`var name = "simon";`

- 一个使用  var 声明变量的语句块的例子：

`// myVarVariable *is* visible out here `

`for (var myVarVariable = 0; myVarVariable < 5; myVarVariable++) { `

  `// myVarVariable is visible to the whole function `

`} `

`// myVarVariable *is* visible out here`

- 如果声明了一个变量却没有对其赋值，那么这个变量的类型就是 undefined。
- JavaScript 与其他语言的（如 Java）的重要区别是在 JavaScript 中语句块（blocks）是没有作用域的，只有函数有作用域。因此如果在一个复合语句中（如 if 控制结构中）使用 var 声明一个变量，那么它的作用域是整个函数（复合语句在函数中）。 但是从 ECMAScript Edition 6 开始将有所不同的， let 和 const 关键字允许你创建块作用域的变量。


## 六、运算符
- JavaScript的算术操作符包括 +、-、*、/ 和 % ——求余（[与模运算不同](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Operators/Arithmetic_Operators#%E6%B1%82%E4%BD%99_%28%29)）。赋值使用 = 运算符，此外还有一些复合运算符，如 += 和 -=，它们等价于 x = x op y。

`x += 5; // 等价于 x = x + 5;`

- 可以使用 ++ 和 -- 分别实现变量的自增和自减。两者都可以作为前缀或后缀操作符使用。
- [+操作符](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Operators/Arithmetic_Operators#.E5.8A.A0.E6.B3.95_(.2B))还可以用来连接字符串：

`"hello" + " world"; // hello world`

- 如果你用一个字符串加上一个数字（或其他值），那么操作数都会被首先转换为字符串。如下所示：

`"3" + 4 + 5; // 345`

`3 + 4 + "5"; // 75`

 - 技巧——通过与空字符串相加，可以将某个变量快速转换成字符串类型。

- JavaScript 中的[比较操作](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Operators/Comparison_Operators)使用 <、>、<= 和 >=，这些运算符对于数字和字符串都通用。相等的比较稍微复杂一些。由两个“=（等号）”组成的相等运算符有类型自适应的功能，具体例子如下：

`123 == "123" // true`

`1 == true; // true`

- 如果在比较前不需要自动类型转换，应该使用由三个“=（等号）”组成的相等运算符：

`1 === true; //false`

`123 === "123"; // false`

- JavaScript 还支持 != 和 !== 两种不等运算符，具体区别与两种相等运算符的区别类似
- JavaScript 还提供了 [位操作符](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Bitwise_Operators)。


## 七、控制结构
-JavaScript 的控制结构与其他类 C 语言类似。可以使用 if 和 else 来定义条件语句，还可以连起来使用：

`var name = "kittens";`

`if (name == "puppies") {`

  `name += "!";`

`} else if (name == "kittens") {`

  `name += "!!";`

`} else {`

  `name = "!" + name;`

`}`

`name == "kittens!!"; // true`

- JavaScript 支持 while 循环和 do-while 循环。前者适合常见的基本循环操作，如果需要循环体至少被执行一次则可以使用 do-while：

`while (true) {`

  `// 一个无限循环！`

`}`

`var input;`

`do {`

  `input = get_input();`

`} while (inputIsNotValid(input))`

- JavaScript 的 for 循环与 C 和 Java 中的相同，使用时可以在一行代码中提供控制信息。

`for (var i = 0; i < 5; i++) {`

  `// 将会执行五次`

`}`

- JavaScript 也还包括其他两种重要的 for 循环：
  -  [for...of](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for...of)

`for (let value of array) {`

  `// do something with value`

`}`

 - 和 [for...in](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for...in) ：

`for (let property in object) {`

  `// do something with object property`

`}`

- && 和 || 运算符使用短路逻辑（short-circuit logic），是否会执行第二个语句（操作数）取决于第一个操作数的结果。在需要访问某个对象的属性时，使用这个特性可以事先检测该对象是否为空：

`var name = o && o.getName();`

- 或运算可以用来设置默认值：

`var name = otherName || "default";`

- 用于条件表达式的三元操作符

`var allowed = (age > 18) ? "yes" : "no";`

- 在需要多重分支时可以使用  基于一个数字或字符串的switch 语句：

`switch(action) {`

    `case 'draw':`

        `drawIt();`

        `break;`

    `case 'eat':`

        `eatIt();`

        `break;`

    `default:`

        `doNothing();`

`}`

 - 如果你不使用 break 语句，JavaScript 解释器将会执行之后 case 中的代码。除非是为了调试，一般你并不需要这个特性，所以大多数时候不要忘了加上 break。


`switch(a) {`

    `case 1: // 继续向下`

    `case 2:`

        `eatIt();`

        `break;`

    `default:`

        `doNothing();`

`}`

- default 语句是可选的。switch 和 case 都可以使用需要运算才能得到结果的表达式；在 switch 的表达式和 case 的表达式是使用 === 严格相等运算符进行比较的：

`switch(1 + 3){`

    `case 2 + 2:`

        `yay();`

        `break;`

    `default:`

        `neverhappens();`

`}`



## 八、对象

## 九、数组

## 十、函数

## 十一、自定义对象

## 十二、内部函数

## 十三、闭包

### 1、内存泄露