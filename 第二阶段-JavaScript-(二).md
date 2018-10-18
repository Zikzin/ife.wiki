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












