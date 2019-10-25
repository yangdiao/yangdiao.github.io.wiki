### 闭包

闭包其实只是一个绑定了执行环境的函数，这个函数并不是印在书本里的一条简单的表达式，闭包与普通函数的区别是，它携带了执行的环境，就像人在外星中需要自带吸氧的装备一样，这个函数也带有在程序中生存的环境。
javaScript 中对应的闭包组成部分。

- 环境部分
  - 环境：函数的词法环境 （执行上下文的一部分）
  - 标识符列表：函数中用到的未声明的变量
- 表达式部分：函数体

### 执行上下文：执行的基础设施

在 javaScript 中，词法环境只是 javaScript 执行上下文的一部分。
javaScript 标准把一段代码（包括函数），执行所需的所有信息定义为： “执行上下文”。

- 执行上下文在 ES2018 中，包含。

  - lexical environment：词法环境，当获取变量或 者 this 值时使用。
  - variable environment：变量环境，当声明变量时使用。
  - code evaluation state：用于恢复代码执行位置。
  - Function：执行的任务是函数时使用，表示正在被执行的函数。
  - ScriptOrModule：执行的任务是脚本或者模块时使用，表示正在被执行的代码。
  - Realm：使用的基础库和内置对象实例。
  - Generator：仅生成器上下文有这个属性，表示当前生成器。

- let 和 var
  let 跟 var 的区别是 let 增加了块级作用域，在 let 出现之前，javaScript 的 if for 等语句皆不产生作用域。
  以下语句会产生 let 使用的作用域：
  - for
  - if
  - switch
  - try/catch/finally
- Realm
  Realm 中包含一组完整的内置对象，而且是复制关系，对不同 Realm 中的对象操作，会有一些需要格外注意的问题，比如 instanceOf 几乎是失效的。
  以下代码展示了在浏览器环境中获取来自两个 Relam 的对象，它们跟本土的 Object 做 instanceOf 时会产生差异。

  ```js
  var iframe = document.createElement("iframe")
  document.documentElement.appendChild(iframe)
  iframe.src = "javascript:var b = {};"

  var b1 = iframe.contentWindow.b
  var b2 = {}

  console.log(typeof b1, typeof b2) //object object

  console.log(b1 instanceof Object, b2 instanceof Object) //false true
  ```
  可以看到，由于b1,b2由同样的代码"{}" 在不同的Realm中执行，所以展现出了不同的行为。
