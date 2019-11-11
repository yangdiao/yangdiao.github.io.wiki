## Promise

Promises 是处理异步操作的一种模式,之前在很多三方库中有实现,比如 jQuery 的 deferred 对象;当你发起一个异步请求,并绑定了.when()或.do ()等事件处理程序时,其实就是在应用 promise 模式

三个对象状态:

1. Pending(进行中,未完成的)
2. Resolved(已完成,又称作 Fulfilled)
3. Rejected(已失败)

### 解决回调地狱

进行一些相互有依赖关系的异步操作时;比如有多个请求,后一个请求需要用到前一个请求的返回结果;老方法就是嵌套 callback,但是过多的嵌套就会产生 callback hell 问题;

如果使用 promise,代码缩进正常变得扁平可读;用法就是将 then 的调用不停地串联起来,其中 then 返回的 promise 装载了由调用返回的值

```js
//callback层层嵌套
firstAsync(function(data1) {
  //处理第一次的数据
  //...
  secondAsync(function(data2) {
    //处理第二次的数据
    //...
    thirdAsync(function(data3) {
      //处理第三次数据
      //...
    })
  })
}

//使用promise之后的解决办法
firstAsync()
.then(function(data1) {
  //处理第一次数据
  return secondAsync();
})
.then(function(data2) {
  //处理第二次数据
  return thirdAsync();
})
.then(function(data3) {
  //处理第三次数据
});
```

### 更好的进行错误捕获

多重嵌套更可怕的问题:可能会造成无法捕获异常或异常捕获不可控

比如下面用 setTimeout 模拟异步操作,在其中抛出了异常;但是由于异步回调的执行栈与原函数分离,导致外部无法抓住异常

如果使用 promise 的话,通过 reject 把 promise 状态设置为 rejected,这样在 then 中就能捕获,然后执行"失败"情况的回调

```js
function fetch(callback) {
  setTimeout( ()=> {
    throw Error(`请求失败!`);
  }, 2000)
}
try {
  fetch( ()=> {
    console.log(`请求处理.`);   //永远不会执行
  })
}catch(error) {
  console.log(`触发异常`, error);   //永远不会执行
}

//使用promise之后的解决办法
function fetcch(callback) {
  return new Promise( (resolve, reject)=> {
    setTimeout( ()=> {
      reject(`请求失败!`);
    }, 2000)
  })
}
fetch()
.then(
  function(data) {
    console.log(`请求处理...`);
    console.log(data);
  }
  function(reason, data) {
    console.log(`触发异常!`);
    console.log(reason);
  }
)
//在catch方法中处理reject回调也是可以的
```

### ES6 中的 promise

#### then()方法

简单来说,then 方法就是把原来的回调写法分离出来,在异步操作执行后,用链式调用的方式执行回调函数;而 promise 的优点就是链式调用,可以在 then 方法中继续写 promise 对象返回,然后继续调用 then 来进行回调操作

下面定义三个有层层依赖关系的方法,下一步操作需要上一步操作的结果;然后用 then 来调用这三个方法

```js
function cook() {
  console.log(`开始做饭.`);
  var p = new Promise((resolve, reject) => {
    setTimeout(() => {
      console.log(`饭做好了.`);
      resolve(`鸡蛋炒饭.`);
    });
  });
  return p;
}
function eat(data) {
  console.log(`开始吃饭:${data}`);
  var p = new Promise((resolve, reject) => {
    setTimeout(() => {
      console.log(`饭吃完了.`);
      resolve(`筷子和碗.`);
    });
  });
  return p;
}
function wash(data) {
  console.log(`开始洗碗:${data}`);
  var p = new Promise((resolve, reject) => {
    setTimeout(() => {
      console.log(`洗完了.`);
      resolve(`干净的碗筷.`);
    });
  });
  return p;
}

//使用then链式调用这三个方法
cook()
  .then(eat)
  .then(wash)
  .then(data => {
    console.log(data);
  });
```

#### reject()方法

把 promise 的状态设置为失败(rejected),此时 then 方法执行"失败"情况的回调(即 then 方法的第二参数)

```js
//上面三个方法中resolve改为reject
//调用时
cook().then(eat, data => {
  console.log(`错误信息...`);
});
//或者是
cook().catch(eat, data => {
  console.log(`错误信息...`);
});
```

#### catch()方法

1. 可以和 then 的第二个参数一样用来指定 reject 的回调
2. 另一个作用就是执行 resolve 是如果报错,js 代码不会卡死,而是会进到这个 catch()方法中;promise 会帮助我们发现错误,如果是使用回调,错误将会被吞噬

```js
cook()
  .then(data => {
    throw new Error(`错误信息...`);
    eat(data);
  })
  //上面的错误信息不会停止代码,代码会进入到下面的catch方法
  .catch(data => {
    console.log(data);
  });
```

#### all()方法

提供了并行执行异步操作的能力,并且在所有异步操作执行完后才执行回调

下面的代码,两个异步操作是并行执行的,等到他们都结束才会进入到 then 里面;并且 all 会把所有异步操作的结果放进一个数组中传给 then

```js
Promise.all([wash(), cook()]).then(data => {
  console.log(`...`);
  console.log(data);
});
```

#### race()方法

race 与 all 用法一致,不过 all 是等所有异步操作都执行完毕后才执行 then 回调;而 race 只要有一个异步操作执行完毕,就立刻执行 then 回调,其他没有执行完毕的异步操作仍然会继续执行

```js
Promise.race([wash(), cook()]).then(data => {
  console.log(`...`);
  console.log(data);
});
```