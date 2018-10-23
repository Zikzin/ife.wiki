# 面向对象的 JavaScript (OOJS)
- 1、关于面向对象编程(OOP) 理论的基本观点（涉及到 JavaScript  的("万物皆对象"））
- 2、如何通过构造函数模拟对象类（创建构造器）
- 3、如何创建对象实例

## 一、定义一个对象模板
- 对象可以包含相关的数据和代码，这些代表现实世界模型的一些信息或者功能，或者他特有的一些行为。
- 对象数据（也称函数）可以有结构的存储（即**封装**）在对象包内（也可以给一个特殊的名字来表示，有时候也叫**命名空间**），可以使它容易组织和访问。
- 对象也常用于存储数据，这样容易在网络上传输。

- 对于一个人（person）来说，我们能在他们身上获取到很多信息（他们的住址，身高，鞋码，基因图谱，护照信息，显著的性格特征等等），然而，我们仅仅需要他们的名字，年龄，性别，兴趣 这些信息，然后，我们会基于他们的这些信息写一个简短的介绍关于他们自己，在最后我们还需要教会他们打招呼。以上的方式被称为**抽象**-_为了我们编程的目标而利用事物的一些重要特性去把复杂的事物简单化_
- 在一些面向对象的语言中，我们用类（class）的概念去描述一个对象（您在下面就能看到JavaScript使用了一个完全不同的术语）-类并不完全是一个对象，它更像是一个定义对象特质的模板。

## 二、创造一个真正的对象
- 从上面我们创建的class中， 我们能够基于它创建出一些**对象实例** - _一些拥有class中属性及方法的对象_。基于我们的Person类，我们可以创建出许许多多的真实的人：
- 当一个对象实例需要从类中创建出来时，类的构造函数就会运行来创建这个实例。这种创建对象实例的过程我们称之为**实例化**-_实例对象被类实例化_。

## 三、具体的对象
- 在这个例子里，我们不想要泛指的人，我们想要向老师和学生这样类型更为具体的人。在 OOP 里，我们可以创建基于其它类的新类，这些新的子类可以继承它们父类的数据和功能。比起复制来说这样能够使用父对象共有的功能。 
- 这是非常有用的，老师和学生具有一些相同的特征比如姓名、性别、年龄，因此只需要定义这些特征一次就可以了。您可以在不同的类里分开定义这些相同的特征，这样该特征会有一个不同的命名空间。比如，一个学生的 greeting 可以是 "Yo, I'm [firstName]" (例子 Yo, I'm Sam)，老师的可能会正式一些，比如"Hello, my name is [Prefix] [lastName]" (例子 Hello, My name is Mr Griffiths)。
- **多态**——这个高大上的词正是用来描述**多个对象拥有实现共同方法的能力**。

# 构建函数和对象实例
- 有些人认为 JavaScript 不是真正的面向对象的语言，比如它没有像许多面向对象的语言一样有用于创建class类的声明
- JavaScript 用一种称为**构建函数**的特殊函数来定义对象和它们的特征。

## 一个简单的例子
- 1、如何通过一个普通的函数定义一个”人“

`function createNewPerson(name) {`

  `var obj = {};`

  `obj.name = name;`

  `obj.greeting = function () {`

    `alert('Hi! I\'m ' + this.name + '.');`

  `}`

  `return obj;`

`}`

- 2、您现在可以通过调用这个函数创建一个新的叫 salva 的人，在您浏览器的JavaScript console 试试 ：

`var salva = createNewPerson('salva');`

`salva.name;`

`salva.greeting();`

   - 上述代码运行良好，但是有点冗长；如果我们知道如何创建一个对象，就没有必要创建一个新的空对象并且返回它。幸好 JavaScript 通过构建函数提供了一个便捷的方法，方法如下：

`function Person(name) {`

  `this.name = name;`

  `this.greeting = function() {`

    `alert('Hi! I\'m ' + this.name + '.');`

  `};`

`}`

    - 这个构建函数是 JavaScript 版本的类。
    - 它只定义了对象的属性和方法，除了没有明确创建一个对象和返回任何值和之外，它有了您期待的函数所拥有的全部功能。
    - 使用了this关键词，即无论是该对象的哪个实例被这个构建函数创建，它的 name 属性就是传递到构建函数形参name的值，它的 greeting() 方法中也将使用相同的传递到构建函数形参name的值。

- 3、_一个构建函数通常是大写字母开头_，这样便于区分构建函数和普通函数。

- 4、那如何调用构建函数创建新的实例呢？

`var person1 = new Person('Bob');`

`var person2 = new Person('Sarah');`

  - 保存并刷新浏览器，在 console 里输入如下代码：
  
`person1.name`

`person1.greeting()`

`person2.name`

`person2.greeting()`

   - 页面上有两个对象，每一个保存在不同的命名空间里，当您访问它们的属性和方法时，您需要使用person1或者person2来调用它们
   - 尽管它们有着相同的name属性和 greeting()方法它们是各自独立的，所以相互的功能不会冲突。
   - **注意它们使用的是自己的 name 值，这也是使用 this 关键字的原因，它们使用的从实参传入形参的自己的值，而不是其它的什么值。**

- 5、当新的对象被创立, 变量person1与person2有效地包含了以下值：

`{`

  `name : 'Bob',`

  `greeting : function() {`

    `alert('Hi! I\'m ' + this.name + '.');`

  `}`

`}`


`{`

  `name : 'Sarah',`

  `greeting : function() {`

    `alert('Hi! I\'m ' + this.name + '.');`

  `}`

`}`
 
 - 之所以说是“有效”， 是因为实际的方法仍然是定义在类里面， 而不是在对象实例里面, 这与我们之前说的字母意义上的对象还是有所不同的。

## 创建我们最终的构造函数
### 在开始创建Person()构造函数
`function Person(first, last, age, gender, interests) {`

  `this.name = {`

    `first,`

    `last`

  `};`

  `this.age = age;`

  `this.gender = gender;`

  `this.interests = interests;`

  `this.bio = function() {`

    `alert(this.name.first + ' ' + this.name.last + ' is ' + this.age + ' years old. He likes ' + this.interests[0] + ' and ' + this.interests[1] + '.');`

  `};`

  `this.greeting = function() {`

    `alert('Hi! I\'m ' + this.name.first + '.');`

  `};`

`};`

- 接下来加上这样一行代码， 用来创建它的一个对象实例：

`var person1 = new Person('Bob', 'Smith', 32, 'male', ['music', 'skiing']);`

- 这样，您就可以像我们定义第一个对象一样访问它的属性和方法了：

`person1['age']`

`person1.interests[1]`

`person1.bio()`

`// etc.`

### 进一步的练习
- 此外， 我们的bio()方法里仍有一些问题: 
  - (1) 尽管您创建的Person是女性，或者是些别的性别类型，输出里的代词都总是 "He"
  - (2) 纵然您有更多的兴趣列举在interests数组中， bio只会展示您的两个兴趣

`    <script>`

        `function Person(first, last, age, gender, interests){`

            `this.name = {`

                `'first': first,`

                `'last' : last`

            `};`

            `this.age = age;`

            `this.gender = gender;`

            `this.interests = interests;`

            `this.bio = function(){`

                `// 定义变量string存放相同部分`

                `// alert(this.name.first + ' ' + this.name.last + ' is ' + this.age + ' years old.He likes ' + this.interests[0] + ' and ' + this.interests[1] + '.');`

                `var string = this.name.first + ' ' + this.name.last + ' is ' + this.age + ' years old.'`

                `// 判断性别`

                `var sexual;`

                `if( this.gender === 'male' || this.gender === 'Male' || this.gender === 'm' || this.gender === 'M' ){`

                    `sexual = 'She likes ';`

                `} else if( this.gender === 'female' || this.gender === 'Female' || this.gender === 'f' || this.gender === 'F' ){`

                    `sexual = 'He likes ';`

                `} else{`

                    `sexual = 'They likes ';`

                `}`


                `// 展示多个兴趣`

                `string += sexual;  // 将性别加到总句子上`

                `if( this.interests.length === 1 ){`

                    `string += this.interests[0] + '.';`

                `} else if( this.interests.length === 2 ){`

                    `string += this.interests[0] + ' and ' + this.interests[1] + '.';`

                `} else{`

                    `// if there are more than 2 interests, we loop through them`

                    `// all, adding each one to the main string followed by a comma,`

                    `// except for the last one, which needs an and & a full stop`

                    `for( var i = 0; i < interests.length; i++ ){`

                        `if( i === this.interests.length -1 ){   // 最后一个兴趣需要加上add以及句号`

                            `string += 'and ' + this.interests[i] + '.';`

                        `} else {`

                            `string += this.interests[i] + ', ';`

                        `}`

                    `}`

                `}`

            `};`

            `// finally, with the string built, we alert() it`

            `alert(string);`

            `this.greeting = function(){`

                `alert('Hi! I\'m ' + this.name.first + '.');`

            `};`

        `};`


        `// 创建实例`

        `var person1 = new Person('Bob', 'Smith', 32, 'male', ['music', 'skiing', 'kickboxing']);`

    `</script>`

# 创建对象实例的其他方式
- 方式一：声明一个对象的语法
- 方式二：使用构造函数

## 方式三：Object()构造函数
- 首先, 您能使用Object()构造函数来创建一个新对象。 是的， 一般对象都有构造函数，它创建了一个空的对象。
### 1、尝试在您浏览器中的Javascript控制台中输入以下代码：

`var person1 = new Object();`

### 2、这样就在person1变量中存储了一个空对象。然后, 可以根据需要, 使用点或括号表示法向此对象添加属性和方法；试试这个例子：

`person1.name = 'Chris';`

`person1['age'] = 38;`

`person1.greeting = function() {`

  `alert('Hi! I\'m ' + this.name + '.');`

`}`

### 3、还可以将对象文本传递给Object() 构造函数作为参数， 以便用属性/方法填充它。请尝试以下操作：

`var person1 = new Object({`

  `name : 'Chris',`

  `age : 38,`

  `greeting : function() {`

    `alert('Hi! I\'m ' + this.name + '.');`

  `}`

`});`


## 方式四：使用create()方法
- JavaScript有个内嵌的方法create(), 它允许您基于现有对象创建新的对象实例。
### 1、在 JavaScript 控制台中尝试此操作：

`var person2 = Object.create(person1);`

### 2、现在尝试这个：

`person2.name`

`person2.greeting()`

- person2是基于person1创建的，具有相同的属性和方法，这非常有用， 因为它允许您创建新的对象实例而无需定义构造函数。
- 缺点是比起构造函数，浏览器在更晚的时候才支持create()方法（IE9,  IE8 或甚至以前相比）， 加上一些人认为构造函数让您的代码看上去更整洁 —— 您可以在一个地方创建您的构造函数， 然后根据需要创建实例， 这让您能很清楚地知道它们来自哪里。
- 但是, 如果您不太担心对旧浏览器的支持， 并且您只需要一个对象的一些副本， 那么创建一个构造函数可能会让您的代码显得过度繁杂。这取决于您的个人爱好。有些人发现create() 更容易理解和使用。


# 对象原型
- 通过原型这种机制，JavaScript 中的对象从其他对象继承功能特性；这种继承机制与经典的面向对象编程语言的继承机制不同。本文将探讨这些差别，解释原型链如何工作，并了解如何通过 prototype 属性向已有的构造器添加方法。
- 理解 JavaScript 对象原型
- 原型链如何工作
- 如何向 prototype 属性添加新的方法。

## 一、基于原型的语言？
- JavaScript 常被描述为一种**基于原型的语言** (prototype-based language)——每个对象拥有一个**原型对象**，对象以其原型为模板、从原型继承方法和属性。
- 原型对象也可能拥有原型，并从中继承方法和属性，一层一层、以此类推。这种关系常被称为**原型链** (prototype chain)，它解释了为何一个对象会拥有定义在其他对象中的属性和方法。
- 准确地说，这些属性和方法定义在Object的构造器函数(constructor functions)之上的prototype属性上，而非对象实例本身。
- 在传统的 OOP 中，首先定义“类”，此后创建对象实例时，类中定义的所有属性和方法都被复制到实例中。在 JavaScript 中并不如此复制——而是在对象实例和它的构造器之间建立一个链接（它是__proto__属性，是从构造函数的prototype属性派生的），之后通过上溯原型链，在构造器中找到这些属性和方法。
- **注意**: 理解对象的原型（可以通过Object.getPrototypeOf(obj)或者已被弃用的__proto__属性获得）与构造函数的prototype属性之间的区别是很重要的。前者是每个实例上都有的属性，后者是构造函数的属性。也就是说，Object.getPrototypeOf(new Foobar())和Foobar.prototype指向着同一个对象。

## 二、使用Javascript中的原型

- 在javascript中，函数可以有属性。每个函数都有一个特殊的属性叫作原型（prototype）。在控制台，复制粘贴下面的JavaScript代码，然后按回车来运行.。

`function doSomething(){};`

`console.log( doSomething.prototype );`

`// It does not matter how you declare the function, a`

`//  function in javascript will always have a default`

`//  prototype property.`

`var doSomething = function(){};`

`console.log( doSomething.prototype );`

- 正如上面所看到的, doSomething 函数有一个默认的原型属性，它在控制台上面呈现了出来. 运行这段代码之后，控制台上面应该出现了像这样的一个对象.

`{`

    `constructor: ƒ doSomething(),`

    `__proto__: {`

        `constructor: ƒ Object(),`

        `hasOwnProperty: ƒ hasOwnProperty(),`

        `isPrototypeOf: ƒ isPrototypeOf(),`

        `propertyIsEnumerable: ƒ propertyIsEnumerable(),`

        `toLocaleString: ƒ toLocaleString(),`

        `toString: ƒ toString(),`

        `valueOf: ƒ valueOf()`

    `}`

`}`

- 现在，我们可以添加一些属性到 doSomething 的原型上面，如下所示.

`function doSomething(){}`

`doSomething.prototype.foo = "bar";`

`console.log( doSomething.prototype );`


- 结果:

`{`

    `foo: "bar",`

    `constructor: ƒ doSomething(),`

    `__proto__: {`

        `constructor: ƒ Object(),`

        `hasOwnProperty: ƒ hasOwnProperty(),`

        `isPrototypeOf: ƒ isPrototypeOf(),`

        `propertyIsEnumerable: ƒ propertyIsEnumerable(),`

        `toLocaleString: ƒ toLocaleString(),`

        `toString: ƒ toString(),`

        `valueOf: ƒ valueOf()`

    `}`

`}`

- 然后，我们可以使用 new 运算符来在现在的这个原型基础之上，创建一个 doSomething 的实例。正确使用 new 运算符的方法就是在正常调用函数时，在函数名的前面加上一个 new 前缀. 通过这种方法，在调用函数前加一个 new ，它就会返回一个这个函数的实例化对象. 然后，就可以在这个对象上面添加一些属性

`function doSomething(){}`

`doSomething.prototype.foo = "bar"; // add a property onto the prototype`

`var doSomeInstancing = new doSomething();`

`doSomeInstancing.prop = "some value"; // add a property onto the object`

`console.log( doSomeInstancing );`

- 结果：

`{`

    `prop: "some value",`

    `__proto__: {`

        `foo: "bar",`

        `constructor: ƒ doSomething(),`

        `__proto__: {`

            `constructor: ƒ Object(),`

            `hasOwnProperty: ƒ hasOwnProperty(),`

            `isPrototypeOf: ƒ isPrototypeOf(),`

            `propertyIsEnumerable: ƒ propertyIsEnumerable(),`

            `toLocaleString: ƒ toLocaleString(),`

            `toString: ƒ toString(),`

            `valueOf: ƒ valueOf()`

        `}`

    `}`

`}`


- 就像上面看到的, doSomeInstancing 的 __proto__ 属性就是doSomething.prototype.
- 但是这又有什么用呢? 好吧,当你访问 doSomeInstancing 的一个属性, 浏览器首先查找 doSomeInstancing 是否有这个属性.
- 如果 doSomeInstancing 没有这个属性, 然后浏览器就会在 doSomeInstancing 的 __proto__ 中查找这个属性(也就是 doSomething.prototype)
- 如果 doSomeInstancing 的 __proto__ 有这个属性, 那么 doSomeInstancing 的 __proto__ 上的这个属性就会被使用.
- 否则, 如果 doSomeInstancing 的 __proto__ 没有这个属性, 浏览器就会去查找 doSomeInstancing 的 __proto__ 的 __proto__ ，看它是否有这个属性.
- 默认情况下, 所有函数的原型属性的 __proto__ 就是 window.Object.prototype.默认情况下, 所有函数的原型属性的 __proto__ 就是 window.Object.prototype.
-  如果没有在它里面找到这个属性, 然后就会在 doSomeInstancing 的 __proto__ 的 __proto__ 的 __proto__ 里面查找. 
- 然而这有一个问题: doSomeInstancing 的 __proto__ 的 __proto__ 的 __proto__ 不存在.
- 最后, 原型链上面的所有的 __proto__ 都被找完了, 浏览器所有已经声明了的 __proto__ 上都不存在这个属性，然后就得出结论，这个属性是 undefined.

`function doSomething(){}`

`doSomething.prototype.foo = "bar";`

`var doSomeInstancing = new doSomething();`

`doSomeInstancing.prop = "some value";`

`console.log("doSomeInstancing.prop:      " + doSomeInstancing.prop);`

`console.log("doSomeInstancing.foo:       " + doSomeInstancing.foo);`

`console.log("doSomething.prop:           " + doSomething.prop);`

`console.log("doSomething.foo:            " + doSomething.foo);`

`console.log("doSomething.prototype.prop: " + doSomething.prototype.prop);`

`console.log("doSomething.prototype.foo:  " + doSomething.prototype.foo);`

- 结果：

`doSomeInstancing.prop:      some value`

`doSomeInstancing.foo:       bar`

`doSomething.prop:           undefined`

`doSomething.foo:            undefined`

`doSomething.prototype.prop: undefined`

`doSomething.prototype.foo:  bar`


## 三、理解原型对象
- 让我们回到 Person() 构造器的例子。本例中我们将定义一个构造器函数：

`function Person(first, last, age, gender, interests) {`
  
  `// 属性与方法定义`
  
`};`

- 然后创建一个对象实例：

`var person1 = new Person('Bob', 'Smith', 32, 'male', ['music', 'skiing']);`

- 在 JavaScript 控制台输入 "person1."，你会看到，浏览器将根据这个对象的可用的成员名称进行自动补全：
  - 在这个列表中，你可以看到定义在 person1 的原型对象、即 Person() 构造器中的成员—— name、age、gender、interests、bio、greeting。同时也有一些其他成员—— watch、valueOf 等等——这些成员定义在 Person() 构造器的原型对象、即 Object 之上。展示了原型链的运作机制。
  - person1 -> Person -> Object

- 那么，调用 person1 的“实际定义在 Object 上”的方法时，会发生什么？比如：`person1.valueOf()`
  - 这个方法仅仅返回了被调用对象的值。在这个例子中发生了如下过程：
  - 浏览器首先检查，person1 对象是否具有可用的 valueOf() 方法。
  - 如果没有，则浏览器检查 person1 对象的原型对象（即 Person构造函数的prototype属性所指向的对象）是否具有可用的 valueof() 方法。
  - 如果也没有，则浏览器检查 Person() 构造函数的prototype属性所指向的对象的原型对象（即 Object构造函数的prototype属性所指向的对象）是否具有可用的 valueOf() 方法。这里有这个方法，于是该方法被调用。

- **注意**：必须重申，原型链中的方法和属性**没有**被复制到其他对象——它们被访问需要通过前面所说的“原型链”的方式。
- **注意**：没有官方的方法用于直接访问一个对象的原型对象——原型链中的“连接”被定义在一个内部属性中，在 JavaScript 语言标准中用 [[prototype]] 表示（参见 ECMAScript）。然而，大多数现代浏览器还是提供了一个名为 __proto__ （前后各有2个下划线）的属性，其包含了对象的原型。你可以尝试输入 person1.__proto__ 和 person1.__proto__.__proto__，看看代码中的原型链是什么样的！

## 四、prototype 属性：继承成员被定义的地方
- 那么，那些继承的属性和方法在哪儿定义呢？如果你查看 Object 参考页，会发现左侧列出许多属性和方法——大大超过我们在 person1 对象中看到的继承成员的数量。某些属性或方法被继承了，而另一些没有——为什么呢？
- 原因在于，继承的属性和方法是定义在 prototype 属性之上的（你可以称之为子命名空间 (sub namespace) ）——那些以 Object.prototype. 开头的属性，而非仅仅以 Object. 开头的属性。prototype 属性的值是一个对象，我们希望被原型链下游的对象继承的属性和方法，都被储存在其中。
- 于是 Object.prototype.watch()、Object.prototype.valueOf() 等等成员，适用于任何继承自 Object() 的对象类型，包括使用构造器创建的新的对象实例。
- Object.is()、Object.keys()，以及其他不在 prototype 对象内的成员，不会被“对象实例”或“继承自 Object() 的对象类型”所继承。这些方法/属性仅能被 Object() 构造器自身使用。
- **注意**：这看起来很奇怪——构造器本身就是函数，你怎么可能在构造器这个函数中定义一个方法呢？其实函数也是一个对象类型，你可以查阅 Function() 构造器的参考文档以确认这一点。
  - 你可以检查已有的 prototype 属性。回到先前的例子，在 JavaScript 控制台输入：`Person.prototype`
  - 输出并不多，毕竟我们没有为自定义构造器的原型定义任何成员。缺省状态下，构造器的 prototype 属性初始为空白。现在尝试：`Object.prototype`
  - 你会看到 Object 的 prototype 属性上定义了大量的方法；如前所示，继承自 Object 的对象都可以使用这些方法。

- JavaScript 中到处都是通过原型链继承的例子。比如，你可以尝试从 String、Date、Number 和 Array 全局对象的原型中寻找方法和属性。它们都在原型上定义了一些方法，因此当你创建一个字符串时：

`var myString = 'This is my string.';`
  
  - myString 立即具有了一些有用的方法，如 split()、indexOf()、replace() 等。

- **重要**：prototype 属性大概是 JavaScript 中最容易混淆的名称之一。你可能会认为，this 关键字指向当前对象的原型对象，其实不是（还记得么？原型对象是一个内部对象，应当使用 __proto__ 访问）。prototype 属性包含（指向）一个对象，你在这个对象中定义需要被继承的成员。

## 五、create()
- 我们曾经讲过如何用 Object.create() 方法创建新的对象实例。
  - 1.例如，在上个例子的 JavaScript 控制台中输入：

  `var person2 = Object.create(person1);`

  - 2.create() 实际做的是从指定原型对象创建一个新的对象。这里以 person1 为原型对象创建了 person2 对象。在控制台输入：`person2.__proto__`
  - 结果返回对象person1。

## 六、constructor 属性
### 每个实例对象都从原型中继承了一个constructor属性，该属性指向了用于构造此实例对象的构造函数。
- 1、例如，在控制台中尝试下面的指令：

  `person1.constructor`

  `person2.constructor`
 
  - 都将返回 Person() 构造器，因为该构造器包含这些实例的原始定义。
  - 一个小技巧是，你可以在 constructor 属性的末尾添加一对圆括号（括号中包含所需的参数），从而用这个构造器创建另一个对象实例。毕竟构造器是一个函数，故可以通过圆括号调用；只需在前面添加 new 关键字，便能将此函数作为构造器使用。
  - 一个小技巧是，你可以在 constructor 属性的末尾添加一对圆括号（括号中包含所需的参数），从而用这个构造器创建另一个对象实例。毕竟构造器是一个函数，故可以通过圆括号调用；只需在前面添加 new 关键字，便能将此函数作为构造器使用。

- 2、在控制台中输入：

`var person3 = new person1.constructor('Karen', 'Stephenson', 26, 'female', ['playing drums', 'mountain climbing']);`

- 3、现在尝试访问新建对象的属性，例如：

`person3.name.first`

`person3.age`

`person3.bio()`

  - 正常工作。通常你不会去用这种方法创建新的实例；但如果你刚好因为某些原因没有原始构造器的引用，那么这种方法就很有用了。

### 此外，constructor 属性还有其他用途。比如，想要获得某个对象实例的构造器的名字，可以这么用：

`instanceName.constructor.name`

具体地，像这样：

`person1.constructor.name`

## 六、修改原型
- 从我们从下面这个例子来看一下如何修改构造器的 prototype 属性。
  - 1、在已有的 JavaScript 的末尾添加如下代码，这段代码将为构造器的 prototype 属性添加一个新的方法：

  `Person.prototype.farewell = function() {`

     `alert(this.name.first + ' has left the building. Bye for now!');`

  `}`

  - 2、保存代码，在浏览器中加载页面，然后在控制台输入：
  
  `person1.farewell();`
 
- 你会看到一条警告信息，其中还显示了构造器中定义的人名；这很有用。但更关键的是，整条继承链动态地更新了，任何由此构造器创建的对象实例都自动获得了这个方法。
- 再想一想这个过程。我们的代码中定义了构造器，然后用这个构造器创建了一个对象实例，此后向构造器的 prototype 添加了一个新的方法：

`function Person(first, last, age, gender, interests) {`

  `// 属性与方法定义`

`};`

`var person1 = new Person('Tammi', 'Smith', 32, 'neutral', ['music', 'skiing', 'kickboxing']);`

`Person.prototype.farewell = function() {`

  `alert(this.name.first + ' has left the building. Bye for now!');`

`}`

- 但是 farewell() 方法仍然可用于 person1 对象实例——旧有对象实例的可用功能被自动更新了。这证明了先前描述的原型链模型。这种继承模型下，上游对象的方法不会复制到下游的对象实例中；下游对象本身虽然没有定义这些方法，但浏览器会通过上溯原型链、从上游对象中找到它们。这种继承模型提供了一个强大而可扩展的功能系统。

- 你很少看到属性定义在 prototype 属性中，因为如此定义不够灵活。比如，你可以添加一个属性：

`Person.prototype.fullName = 'Bob Smith';`

- 但这不够灵活，因为人们可能不叫这个名字。用 name.first 和 name.last 组成 fullName 会好很多：

`Person.prototype.fullName = this.name.first + ' ' + this.name.last;`

- 然而，这么做是无效的，因为本例中 this 引用全局范围，而非函数范围。访问这个属性只会得到 undefined undefined。但这个语句若放在先前定义的 prototype 的方法中则有效，因为此时语句位于函数范围内，从而能够成功地转换为对象实例范围。你可能会在 prototype 上定义常属性 (constant property) （指那些你永远无需改变的属性），但一般来说，在构造器内定义属性更好。

- 事实上，一种极其常见的对象定义模式是，在构造器（函数体）中定义属性、在 prototype 属性上定义方法。如此，构造器只包含属性定义，而方法则分装在不同的代码块，代码更具可读性。例如：

`// 构造器及其属性定义`

`function Test(a,b,c,d) {`

  `// 属性定义`

`};`

`// 定义第一个方法`

`Test.prototype.x = function () { ... }`

`// 定义第二个方法`

`Test.prototype.y = function () { ... }`

`// 等等……`

# JavaScript 中的继承
- 1、如何创建“子”对象类别（构造器）并从“父”类别中继承功能
- 2、针对何时何处使用 OOJS 给出建议
## 一、原型式的继承



