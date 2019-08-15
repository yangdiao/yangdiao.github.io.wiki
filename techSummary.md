# Axios基础知识整理

**基于promise的HTTP库，浏览器，node.js都可以运行**

### 安装

#### 使用npm
`$ npm install axios`

### 示例

#### 执行get请求
```
  // 为给定 ID 的 user 创建请求
axios.get('/user?ID=12345')
  .then(function (response) {
    console.log(response);
  })
  .catch(function (error) {
    console.log(error);
  });

// 可选地，上面的请求可以这样做
axios.get('/user', {
    params: {
      ID: 12345
    }
  })
  .then(function (response) {
    console.log(response);
  })
  .catch(function (error) {
    console.log(error);
  });
```
#### 执行POST请求

```
axios.post('/user', {
    firstName: 'Fred',
    lastName: 'Flintstone'
  })
  .then(function (response) {
    console.log(response);
  })
  .catch(function (error) {
    console.log(error);
  });
```

#### 执行多个并发请求
```
function getUserAccount() {
  return axios.get('/user/12345');
}

function getUserPermissions() {
  return axios.get('/user/12345/permissions');
}

axios.all([getUserAccount(), getUserPermissions()])
  .then(axios.spread(function (acct, perms) {
    // 两个请求现在都执行完成
  }));
```

### axios API
可以通过**axios**传递相关配置请求
axios(config)
```
/ 发送 POST 请求
axios({
  method: 'post',
  url: '/user/12345',
  data: {
    firstName: 'Fred',
    lastName: 'Flintstone'
  }
});
```
axios(url[, config])
```
// 发送 GET 请求（默认的方法）
axios('/user/12345');
```
**请求配置**
这些是创建请求时可以用的配置选项。只有 url 是必需的。如果没有指定 method，请求将默认使用 get 方法。
```
{
  // `url` 是用于请求的服务器 URL
  url: '/user',

  // `method` 是创建请求时使用的方法
  method: 'get', // 默认是 get

  // `baseURL` 将自动加在 `url` 前面，除非 `url` 是一个绝对 URL。
  // 它可以通过设置一个 `baseURL` 便于为 axios 实例的方法传递相对 URL
  baseURL: 'https://some-domain.com/api/',

  // `transformRequest` 允许在向服务器发送前，修改请求数据
  // 只能用在 'PUT', 'POST' 和 'PATCH' 这几个请求方法
  // 后面数组中的函数必须返回一个字符串，或 ArrayBuffer，或 Stream
  transformRequest: [function (data) {
    // 对 data 进行任意转换处理

    return data;
  }],

  // `transformResponse` 在传递给 then/catch 前，允许修改响应数据
  transformResponse: [function (data) {
    // 对 data 进行任意转换处理

    return data;
  }],

  // `headers` 是即将被发送的自定义请求头
  headers: {'X-Requested-With': 'XMLHttpRequest'},

  // `params` 是即将与请求一起发送的 URL 参数
  // 必须是一个无格式对象(plain object)或 URLSearchParams 对象
  params: {
    ID: 12345
  },

  // `paramsSerializer` 是一个负责 `params` 序列化的函数
  // (e.g. https://www.npmjs.com/package/qs, http://api.jquery.com/jquery.param/)
  paramsSerializer: function(params) {
    return Qs.stringify(params, {arrayFormat: 'brackets'})
  },

  // `data` 是作为请求主体被发送的数据
  // 只适用于这些请求方法 'PUT', 'POST', 和 'PATCH'
  // 在没有设置 `transformRequest` 时，必须是以下类型之一：
  // - string, plain object, ArrayBuffer, ArrayBufferView, URLSearchParams
  // - 浏览器专属：FormData, File, Blob
  // - Node 专属： Stream
  data: {
    firstName: 'Fred'
  },

  // `timeout` 指定请求超时的毫秒数(0 表示无超时时间)
  // 如果请求话费了超过 `timeout` 的时间，请求将被中断
  timeout: 1000,

  // `withCredentials` 表示跨域请求时是否需要使用凭证
  withCredentials: false, // 默认的

  // `adapter` 允许自定义处理请求，以使测试更轻松
  // 返回一个 promise 并应用一个有效的响应 (查阅 [response docs](#response-api)).
  adapter: function (config) {
    /* ... */
  },

  // `auth` 表示应该使用 HTTP 基础验证，并提供凭据
  // 这将设置一个 `Authorization` 头，覆写掉现有的任意使用 `headers` 设置的自定义 `Authorization`头
  auth: {
    username: 'janedoe',
    password: 's00pers3cret'
  },

  // `responseType` 表示服务器响应的数据类型，可以是 'arraybuffer', 'blob', 'document', 'json', 'text', 'stream'
  responseType: 'json', // 默认的

  // `xsrfCookieName` 是用作 xsrf token 的值的cookie的名称
  xsrfCookieName: 'XSRF-TOKEN', // default

  // `xsrfHeaderName` 是承载 xsrf token 的值的 HTTP 头的名称
  xsrfHeaderName: 'X-XSRF-TOKEN', // 默认的

  // `onUploadProgress` 允许为上传处理进度事件
  onUploadProgress: function (progressEvent) {
    // 对原生进度事件的处理
  },

  // `onDownloadProgress` 允许为下载处理进度事件
  onDownloadProgress: function (progressEvent) {
    // 对原生进度事件的处理
  },

  // `maxContentLength` 定义允许的响应内容的最大尺寸
  maxContentLength: 2000,

  // `validateStatus` 定义对于给定的HTTP 响应状态码是 resolve 或 reject  promise 。如果 `validateStatus` 返回 `true` (或者设置为 `null` 或 `undefined`)，promise 将被 resolve; 否则，promise 将被 rejecte
  validateStatus: function (status) {
    return status >= 200 && status < 300; // 默认的
  },

  // `maxRedirects` 定义在 node.js 中 follow 的最大重定向数目
  // 如果设置为0，将不会 follow 任何重定向
  maxRedirects: 5, // 默认的

  // `httpAgent` 和 `httpsAgent` 分别在 node.js 中用于定义在执行 http 和 https 时使用的自定义代理。允许像这样配置选项：
  // `keepAlive` 默认没有启用
  httpAgent: new http.Agent({ keepAlive: true }),
  httpsAgent: new https.Agent({ keepAlive: true }),

  // 'proxy' 定义代理服务器的主机名称和端口
  // `auth` 表示 HTTP 基础验证应当用于连接代理，并提供凭据
  // 这将会设置一个 `Proxy-Authorization` 头，覆写掉已有的通过使用 `header` 设置的自定义 `Proxy-Authorization` 头。
  proxy: {
    host: '127.0.0.1',
    port: 9000,
    auth: : {
      username: 'mikeymike',
      password: 'rapunz3l'
    }
  },

  // `cancelToken` 指定用于取消请求的 cancel token
  // （查看后面的 Cancellation 这节了解更多）
  cancelToken: new CancelToken(function (cancel) {
  })
}
```
##### 全局的axios默认值
```
axios.defaults.baseURL = 'https://api.example.com';
axios.defaults.headers.common['Authorization'] = AUTH_TOKEN;
axios.defaults.headers.post['Content-Type'] = 'application/x-www-form-urlencoded';
```
##### 自定义实例默认值
```
// 创建实例时设置配置的默认值
var instance = axios.create({
  baseURL: 'https://api.example.com'
});

// 在实例已创建后修改默认值
instance.defaults.headers.common['Authorization'] = AUTH_TOKEN;
```
##### 拦截器

在请求或响应被then或catch处理前拦截他们。
```
// 添加请求拦截器
axios.interceptors.request.use(function (config) {
    // 在发送请求之前做些什么
    return config;
  }, function (error) {
    // 对请求错误做些什么
    return Promise.reject(error);
  });

// 添加响应拦截器
axios.interceptors.response.use(function (response) {
    // 对响应数据做点什么
    return response;
  }, function (error) {
    // 对响应错误做点什么
    return Promise.reject(error);
  });
  ```
  移除拦截器
  ```
  var myInterceptor = axios.interceptors.request.use(function () {/*...*/});
axios.interceptors.request.eject(myInterceptor);
```
自定义axios实例添加拦截器
```
var instance = axios.create();
instance.interceptors.request.use(function () {/*...*/});
```




# css选择器权重整理

#### css主要的选择器
1. id选择器 具有唯一性，一旦给某一DOM树指定了其id名称的话，则在同一页面中，不能再出现其同名称的id 在vue中尽量少用id,用ref.
2. 类选择器class
3. 标签选择器
4. 后代选择器
   后代选择器也称为包含选择器，用来选择特定元素或元素组的后代，将父元素的选择放在前面，对需要选择的后代元素的选择放在后面，中间加一个空格分开（可逐级选择，也可跳级选择）。结合之前的类选择、标签选择、ID选择，一层一层的选中特定的元素。 
5. 子选择器
  子选择器仅是指它的直接后代，或者你可以理解为作用于子元素的第一个后代。通过“>”进行选择。必须一层一层选择到需要的地方。
6. 伪类选择器
  有时候还会需要用文档以外的其他条件来应用元素的样式，比如鼠标悬停等。这时候我们就需要用到伪类了。以下是链接应用的伪类定义。
  当触发伪类元素时，伪类元素只能修改自已，或自已的子级元素。不能修改子级的父级，或兄弟元素。
7. 通用选择器
  通用选择器用*来表示。选择HTML中所有的部分。 
 一般用于初始化设定。
8. 群组选择器
  当几个元素样式属性一样时，可以共同调用一个声明，元素之间用逗号分隔。
#### css权重

||类型||权重||
||！important||无穷||
||行间样式||1000||
||id||100||
||class/属性选择器/伪类(如:hover),属性选择器（如[type="text"]）||10||
||标签选择器,伪元素选择器(如::first-line )||1||
||通配符,子选择器（>）、相邻选择器(+)||0||

name | 111 | 222 | 333 | 444
:-: | :-: | :-: | :-: | :-:
aaa | bbb | ccc | ddd | eee| 
fff | ggg| hhh | iii | 000|

补充
 
       “~”的定义和用法

　　p~ul选择器 p之后出现的所有ul。

　　两种元素必须拥有相同的父元素，但是 ul不必直接紧随 p。

       css中“>”是css3特有的选择器，A>B 表示选择A元素的所有子B元素。

　　与A B的区别在于，A B选择所有后代元素，而A>B只选择一代。

       .a，.b｛逗号指相同的css样式｝；

       .a .b｛空格指后代元素｝；

       .a>.b｛大于号指子代元素｝；

       .a+.b｛这个“+”是选择相邻兄弟，叫做“相邻兄弟选择器”

# 平时遇到的技术问题整理

- _.cloneDeep表示对象深度拷贝，平时如果对对象赋值一般是
`const obj1 = obj`
这样一般叫做浅拷贝，这种赋值方式如果当我改变了obj1对象内属性的值的话，obj对象的属性值可能也会被改变，为了避免这种现象的产生，采用深度拷贝的方式
`const obj1 = _.cloneDeep(obj)
- es6取对象属性值的方式 一般采用
`const {key} = obj` 不必采用 `const value = obj.key`的形式
```
const { accessId, accessKey } = this.cloudkeyForm
const data = {
    accessId,
    accessKey
 }
```
- 给对象添加新属性并赋值
  `const obj.key = value`
- 关于css盒模型的理解
   css盒模型主要分为w3c盒模型和ie盒模型，一般情况下chorme主要默认为五w3c盒模型，两者的主要区别是
   ```
   // w3c盒模型的总宽度或者高度
   width/height = margin + padding + boder + content
   // ie盒模型的总宽度或者高度
   width/height = margin + content
   ```
   具体应用场景来说就是对于w3c盒模型，在一个盒子中有content,整个盒子有宽度和高度的话，当你给盒子规定padding值的话，那么不仅content距离盒子的距离会变化，并且整个盒子的宽度或者高度会变化，盒子会被撑开，改变原来规定的宽度或者高度值，而对于ie盒子来说，由于宽度或者高度是content加margin,总的宽度或者高度不会受padding和boder值的影响，所以当你改变padding时，总宽度不会变化，盒子不会被撑开，只有content距离盒子的距离会变化。
- 关于display几个属性值的理解
   - display: inline 将元素作为行内元素显示，具有这一属性的元素前后不会换行，注意此时的元素只会被其中的内容撑起，元素本身不再具有宽度和高度,并且对于元素的margin属性不再有作用，不能使用margin-top，margin-right等，它们规定的值不起作用。
   注意p标签，h1~h6标签其实属于块级元素,他们具有margin属性。
   - display: block 将元素作为块级元素显示，具有这一属性值的元素前后会换行，不会排成一列。具有宽度和高度，并且具有margin属性。
   - display: inline-block 将元素作为行内块级元素显示，元素前后不会换行，会排成一列。并且它与inline不同的是行内块级元素本身具有自己的高度和宽度，不会靠内容撑起来，并且具有margin属性，可以指定其具体的值。
   - display: none 不显示元素，并且元素本身不占据文档空间，没有dom节点，不会占据原来的空间。
   - display:  list-item 将元素作为列表显示
   - display: run-in 如果命令一个元素run-in，这个元素就直接闯入下一行，即此元素会根据上下文作为块级元素或内联元素显示
   - display: table 此元素会作为块级表格来显示，表格前后带有换行符
   - display: inline-table 作为内联表格来显示，表格前后没有换行符
   - display: inherit 规定应该从父元素继承display属性的值。

# 关于BFC的一些总结

- BFC的定义
  BFC全称为块级格式化上下文，是W3C css2.1规范中的一个概念，决定了元素如何对其内容进行定位，以及与其他元素的关系和相互作用。具有BFC特性的元素可以看做是隔离了的独立容器，容器里面的元素不会在布局上影响到外面的元素，并且BFC具有普通容器所没有的一些特性。通俗一点来讲，可以把BFC理解为一个封闭的大箱子，箱子内部的元素无论如何翻江倒海，都不会影响到外部。
- 触发BFC的条件
  - body根元素
  - 浮动元素，float除none以外的值
  - 绝对定位元素：position(absolute,fixed)
  - display为inline-block,table-cells,flex,table-caption,flow-root
  - overflow除了visible以外的值（hidden,auto,scroll）
- BFC的特性以及作用
  - 阻止外边距折叠
    问题案例：margin塌陷问题：在标准文档流中，块级标签之间竖直方向的margin会以大的为准，这就是margin的塌陷现象。可以用overflow：hidden产生bfc来解决。
    ```html
      <head>
      div{
        width: 100px;
        height: 100px;
        background: lightblue;
        margin: 100px;
        }
      </head>
      <body>
          <div></div>
          <div></div>
      </body>
    ```
    [margin塌陷效果地址](https://upload-images.jianshu.io/upload_images/18804385-94e5e9c50a9ad204.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
    从效果上看，因为两个div元素都处于同一个BFC容器下（这里指body元素），所以第一个div的下边距和第二个div的上边距发生了重叠，所以两个盒子之间距离只有100px，而不是200px。首先这不是 CSS 的 bug，我们可以理解为一种规范，如果想要避免外边距的重叠，可以将其放在不同的 BFC 容器中。
    ```html
        <div class="container">
        <p></p>
        </div>
      <div class="container">
          <p></>
      </div>
      .container {
          overflow: hidden;
          }
        p {
          width: 100px;
          height: 100px;
          background: lightblue;
          margin: 100px;
        }
    ```
  - 包含浮动元素
    问题案列：高度塌陷问题，在通常情况下父元素的高度会被子元素撑开，而在这里因为其子元素为浮动元素所以父元素发生了高度坍塌，上下边界重合，这时就可以用BFC来清除浮动了。
    ```html
    <div style="border: 1px solid #000;">
    <div style="width: 100px;height: 100px;background: grey;float: left;"></div>
    </div>
    ```
    由于容器内元素浮动，脱离了文档流，所以容器只剩下2px的边距高度。如果触发容器的BFC，那么容器将会包裹浮动元素。
    ```html
    <div style="border: 1px solid #000;overflow: hidden">
    <div style="width: 100px;height: 100px;background: grey;float: left;"></div>
    </div>
    ```
  - 阻止元素被浮动元素覆盖
    问题案例：div浮动兄弟这该问题：由于左侧块级元素发生了浮动，所以和右侧未发生浮动的块级元素不在同一层内，所以会发生div遮挡问题。可以给右侧元素添加 overflow: hidden，触发BFC来解决遮挡问题。
    ```html
      <div style="height: 100px;width: 100px;float: left;background: lightblue">我是一个左浮动的元素</div>
      <div style="width: 200px; height: 200px;background: grey">我是一个没有设置浮动, 
      也没有触发 BFC 元素, width: 200px; height:200px; background: grey;</div>
    ```
    这时候其实第二个元素有部分被浮动元素所覆盖，但是文本信息不会被浮动元素所覆盖，如果想避免元素被覆盖，可触发第二个元素的BFC特性，在第二个元素中加入overflow：hidden，就会变成：
    ```html
    <div style="height: 100px;width: 100px;float: left;background: lightblue">我是一个左浮动的元素</div>
      <div style="width: 200px; height: 200px;background: grey;overflow:hidden">我是一个没有设置浮动, 
      也没有触发 BFC 元素, width: 200px; height:200px; background: grey;</div>
    ```
    这个方法可以用来实现两列自适应布局，效果不错，这时候左边的宽度固定，右边的内容自适应宽度。