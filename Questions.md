# 第二阶段：
## [学习网址](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Guide/Grammar_and_types#Variable_scope)
### 1、变量声明提升、函数提升
### 2、常量
### 3、字面量
### 4、在字符串中使用的特殊字符--转义字符
### 5、循环：break、continue、while、do...while
### 6、innerHTML和textContent的区别
### 7、join()函数
### 8、构建函数跟普通函数的区别



# 常用：
### `querySelector`、`addEventListener`、`textContent`
`<button>Start machine</button>`
`<p>The machine is stopped.</p>`

`var btn = document.querySelector('button');`
`var txt = document.querySelector('p');`

`btn.addEventListener('click', updateBtn);`

`function updateBtn() {`
  `if (btn.textContent === 'Start machine') {`
    `btn.textContent = 'Stop machine';`
    `txt.textContent = 'The machine has started!';`
  `} else {`
    `btn.textContent = 'Start machine';`
    `txt.textContent = 'The machine is stopped.';`
  `}`
`}`