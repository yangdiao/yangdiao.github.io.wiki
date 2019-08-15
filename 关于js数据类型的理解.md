### js数据类型的分类
  - 基本数据类型
    Undefind Null String Number Boolean
  - 引用数据类型
    Object Array Function
    需要注意，其实Array Function其实都属于Object,都是对象，在使用typeof判断Array Function时返回的值都是Object。关于对象类型的判断可以使用instanceof判断。
  - es6新出的数据类型
    Symbol
### js各个数据类型的定义以及特点
  - Undefind
    准确的来说undefind的定义是未被初始化的变量会自动赋值为undefind,这里的未被初始化可能会有两种情况。
    ```js
    // 1 变量声明了，但未赋值，此时变量的值会被默认赋值为undefind
    let a
    alert(a) // undefind
    alert(typeof a) //undefind
    // 2 变量既未被声明，也没被赋值，此时的变量如果alert会报错误信息，但类型依然是undefind
    a
    alert(a) // 产生错误 Uncaught ReferenceError: a is not defind...
    alert(typeof a) // undefind
    ```
    所以建议养成显示初始化变量的习惯，即在声明变量的同时给变量赋值的习惯，这样当typeof操作符返回undefind值时，我们就知道被检测的变量是还没有被声明的，而不是尚未初始化的了。
  - Null
    null表示空对象指针，它跟undefind转换为值都是0，所以``` null == undefind // true```,但是它们类型却是不同的，所以使用全等====时``` null === undefind // false```。当使用typeof判断null类型时，会返回object。对于null的使用跟undefind是不同的，undefind不提倡直接给变量赋值undefind 如```let a = undefind```，这样是不提倡的，因为undefind是默认自动赋值的，而对于null来说，如果定义的变量准备在将来用于保存对象，那么最好将该变量初始化null而不是其他值，这样一来，只要直接检查null值就可以知道相应的变量是否已经保存了一个对象的引用了，换句话说，只要意在保存对象的变量还没有真正的保存对象，就应该明确的让该变量保存null值。这样做，不仅可以体现null作为空对象指针的惯例，而且也有助于进一步区分null和undefind。
  - String
    用于表示文本数据，String表示字符串的UTF6编码，我们字符串的操作chartAt,charCodeAt,length等方法针对的都是UTF6编码。js中的字符串是永远无法变更的，一旦字符串构造出来，无法用任何方式改变字符串的内容，所以字符串具有值类型的特征。
  - Number
    数字类型 有几个特殊的值
    - NaN 不是数字的数字类型 可用isNaN函数判断，返回true false
    - Infinity 无穷大
    - -Infinity 负无穷大
  - Boolean
    布尔值 true或者false
  - Object
    Array 与 Function都属于Object,关于对象，后面会有更加详细的说明。
  - Symbol
    ES5 的对象属性名都是字符串，这容易造成属性名的冲突。比如，你使用了一个他人提供的对象，但又想为这个对象添加新的方法（mixin 模式），新方法的名字就有可能与现有方法产生冲突。如果有一种机制，保证每个属性的名字都是独一无二的就好了，这样就从根本上防止属性名的冲突。这就是 ES6 引入Symbol的原因。
    Symbol 值通过Symbol函数生成。这就是说，对象的属性名现在可以有两种类型，一种是原来就有的字符串，另一种就是新增的 Symbol 类型。凡是属性名属于 Symbol 类型，就都是独一无二的，可以保证不会与其他属性名产生冲突。
    ```js
    let s = Symbol();

    typeof s
    // "symbol"
    ```
    上面代码中，变量s就是一个独一无二的值。typeof运算符的结果，表明变量s是 Symbol 数据类型，而不是字符串之类的其他类型。
    注意，Symbol函数前不能使用new命令，否则会报错。这是因为生成的 Symbol 是一个原始类型的值，不是对象。也就是说，由于 Symbol 值不是对象，所以不能添加属性。基本上，它是一种类似于字符串的数据类型。

    Symbol函数可以接受一个字符串作为参数，表示对 Symbol 实例的描述，主要是为了在控制台显示，或者转为字符串时，比较容易区分。
    ```js
    let s1 = Symbol('foo');
    let s2 = Symbol('bar');

    s1 // Symbol(foo)
    s2 // Symbol(bar)

    s1.toString() // "Symbol(foo)"
    s2.toString() // "Symbol(bar)"
    ```
    上面代码中，s1和s2是两个 Symbol 值。如果不加参数，它们在控制台的输出都是Symbol()，不利于区分。有了参数以后，就等于为它们加上了描述，输出的时候就能够分清，到底是哪一个值。
    如果 Symbol 的参数是一个对象，就会调用该对象的toString方法，将其转为字符串，然后才生成一个 Symbol 值。
    ```js
    const obj = {
      toString() {
    return 'abc';
    }
    };
    const sym = Symbol(obj);
    sym // Symbol(abc)
    ```
    注意，Symbol函数的参数只是表示对当前 Symbol 值的描述，因此相同参数的Symbol函数的返回值是不相等的。

### js数据类型之间的转换
  - 隐式转换
    +和-
    在js中，虽然我们不需要显式地定义变量的类型，但在实际的处理中，会根据不同的类型，会有不同的处理。先看几个例子：
    ```js
    var x = 'The answer is ' + 42;//"The answer is 42" 这里的'+'会理解为字符串拼接
    var y = 42 + ' is the answer';//"42 is the answer" 这里的'+'会理解为字符串拼接
    '37' + 7;//"377" 这里的'+'会理解为字符串拼接
    '37' - 7;//30 这里的'-'会理解为减法运算
    ```
    我们也可以巧用类型转换，去做一些事情，比如想把一个变量num转换为数字类型，非常简单的办法就是减去数字‘0'，如果想把一个变量num变为字符串类型，那么可以加上一个空字符串''。
    ```js
    var num;
    num = num - 0;
    alert(typeof num);//"number"
    num = num + '';
    alert(typeof num);//"string"
    ```
    == 和 ===
    前面只需要判断值是否相等，后面表示全等，即会先进行类型的比较，然后在进行值的比较，必须类和值全相等才行。


### js数据类型的判断
  - 最常见的是用typeof操作符，会返回一个字符串，    适合函数对象和基本类型的判断，遇到null失效，  会返回Object。
    ```js
    typeof 100 //"number" 数值
    typeof NaN; //"number" 数值
    typeof Infinity;//"number" 数值
    typeof true //"Boolean" 布尔值
    typeof(undefined); //"undefined" 表示这个值未定义
    typeof new Object(); //"object" 对象
    typeof [1, 2]; //"object" 数组是对象，没有特殊处理
    typeof null; //"object" null值表示一个空对象指针，所以返回Object
    typeof function //"function" 从技术角度讲，函数在ECMAScript中是对象，不是一种数据类型，
    ```
  - 如果要判断对象类型，常用的是instanceof，适合   自定义对象，也可以用来检测原生对象，在不同     iframe和window间检测时失效，是基于原型链去    判断，instanceof原理： 判断obj对象的原型链    上是否有右边的构造函数的prototype属性。
    obj instanceof Object（obj：必须是对象，如果是基本类型直接会返回false;  Object：必须是函  数对象，或者函数构造器，如果不是，就会抛出TypeError异常。
    ```js
    new Object() instanceof Array === false //true
    [1, 2] instanceof Array === true //true
    [] instanceof Array===true//true
    ```
  - Object.prototype.toString()判断类型，适合     内置对象和基本类型，遇到null和undefined失     效,IE6/IE7/IE8返回'[object Object]'
    ```js
    Object.prototype.toString.apply([]);==='[object Array]';
    Object.prototype.toString.apply(function(){});==='[object Function]';
    Object.prototype.toString.apply(null);==='[object Null]';//IE6/IE7/IE8返回'[object Object]'
    Object.prototype.toString.apply(undefined);==='[object Undefined]';//IE6/IE7/IE8返回'[object Object]'
    Object.prototype.toString.apply('123');==="[object String]";
    Object.prototype.toString.apply(123);==="[object Number]";
    Object.prototype.toString.apply(true);==="[object Boolean]";
    Object.prototype.toString.apply(String);==="[object Function]";
    Object.prototype.toString.apply(Boolean);==="[object Function]"
    ```
  - constructor检测类型
    任何一个对象都有一个constructor属性，继承自原型，会执向构造这个对象的构造函数, constructor可以被改写，使用时要小心。
  - duck type检测类型
    比如我们不知道一个对象是否是数组，我们可以判断这个对象的length是否是数字，是否有join,push等数组的函数方法，通过特征判断对象是否属于某些类型，有时也会用到。