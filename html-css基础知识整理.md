### 目录
- html语义化标签
- html元信息类标签
- html链接类标签
- html替换型元素
- html链接型类标签
- html DTD
- html ARIA
- css语法
   - css@规则说明
   - css普通规则
- css选择器
   - 选择器的分类
   - 选择器的优先级
   - css简单选择器 伪元素
- css排版 关于正常流
   - 正常流的行为
   - 正常流的原理
- css flex排版
  - flex的设计
  - flex的应用
- css动画与交互
- css渲染
  - 颜色的原理
## html语义化标签
- em表示重音标签它与strong,b,i标签的区别是
   1. b、i属于修饰类标签；strong、em属于内容类标签（strong和em是逻辑标签，b和i是物理标签）
   2. b、i属于修饰类标签；strong、em属于内容类标签（strong和em是逻辑标签，b和i是物理标签）
   3. strong、em表强调；strong比em语气更强烈；strong在html是页面上的强调，而em是句子中的强调；（物理逻辑就是说告诉浏览器我哪里加粗了，没有别的作用，而逻辑标签是强调语气，它强调语气是通过文本加粗来体现的，也可以通过别的样式来强调语气）
   4. strong和em真正做到了结构与样式分离，而b、i没有做到结构与样式的分离
   5. 在搜索引擎优化strong和em比b和i重要的多。
- header标签 如其名，通常出现在前部，表示导航或者介绍性的内容。
- footer 通常出现在尾部，包含一些作者信息、相关链接、版权信息等。
- aside 表示跟文章主体不那么相关的部分，它可能包含导航、广告等工具性质的内容
- address 不表示给机器阅读的地址，而是表示“文章（作者）的联系方式”，address明确的只关联到article和body
- hgroup 标签用于对网页或区段（section）的标题进行组合。
- abbr 表示缩写 
  ```html
  <abbr title="World Wide Web">WWW</abbr>
  ```
- hr 表示故事走向的转变或者话题的转变，纯视觉效果不用hr标签实现，采用css的border实现
- blockquote,q,cite blockquote表示段落引述内容，q表示行内的引述内容。cite表示引述的作品名
- time 表示日期
- figure,figcaption 表示与主文章相关的图像，照片等流内容，这种插入文章中的内容，不仅限图片，代码、表格等，只要是具有一定自包含性的内容，都可以用figure,在里面用figcaption表示内容的标题。
```html
  <figure>
 <img src="/>
  <figcaption>The NeXT Computer used by Tim      Berners-Lee at CERN.</figcaption>
  </figure>
```
- dfn 需要在要定义的词前后放上dfn标签，用来包裹被定义的名词。
- pre,samp,code http协议的内容描述换行是非常严格的，不需要浏览器做自动换行，使用pre标签，表示这部分内容是预先排版过的，不需要浏览器进行排版，并且如果计算机程序的实例输出可以用samp标签，如果是程序代码使用code标签
```html
<pre><samp>
GET /home.html HTTP/1.1
Host: www.example.org
</samp></pre>

<pre><code>
&lt;html&gt;
  &lt;head&gt;
    &lt;title&gt;Example.org – The World Wide Web&lt;/title&gt;
  &lt;/head&gt;
  &lt;body&gt;
    &lt;p&gt;The World Wide Web, abbreviated as WWW and commonly known ...&lt;/p&gt;
  &lt;/body&gt;
&lt;/html&gt;
</code></pre>

```
- 补充
！[语义化标签补充说明](https://static001.geekbang.org/resource/image/96/9e/9684130e423b6734b23652f4f0b6359e.jpg "语义化标签")

### 语义化标签的使用场景
- 自然语言表达能力的补充
- 文章标题摘要
- 适合机器阅读的整体结构

## html元信息类标签
- head标签 本身并不携带任何信息，主要是作为盛放其他语义类标签的容器使用。head标签必须是html标签中的第一个标签，它的内容必须包含一个title,并且最多只能包含一个base.如果文档作为iframe,或者有其他方式指定了文档标题时，可以运行不包含title标签。
- title标签 作为元信息标签，需要完整的概括整个网页内容，不能省略。
- base标签 base 标签实际上是个历史遗留标签。它的作用是给页面上所有的url相对地址提供一个基础，最多只有一个，它容易造成跟js的配合问题，所以建议使用js来代替base标签
- meta标签 是一组键值对，它是一种通用的元信息表示标签。head中可以出现任意多个meta标签。一般meta标签由name和content两个属性来定义。name表示元信息的名 ，content用来表示元信息的值。
   - 添加了 charset 属性的 meta 标签无需再有name和content
    ```html  
    <meta charset="UTF-8" >
    ```
   - 具有 http-equiv 属性的 meta 标签，表示执行一个命令，下面一段代码，相当于添加了content-type这个http头，并且指定了http编码方式
    ```html
    <meta http-equiv="content-type" content="text/html; charset=UTF-8">
    ```
     - content-language 指定内容的语言；
     - default-style 指定默认样式表
     - refresh刷新
     - set-cookie模拟http头set-cookie,设置cookie
     - x-ua-compatible 模拟http头x-ua-compatible.声明ua兼容性
     - content-security-policy 声明内容安全策略
   - name为viewport的meta meta的name属性为viewport，它的content是一个复杂结构，是用逗号分隔的键值对。
      ```html
      <meta name="viewport" content="width=500, initial-scale=1">
      ```
      - width 页面宽度可以取具体的数字，也可以是device-width，表示跟页面宽度相等
      - height 同上
      - initial-scale 初始缩放比例
      - minimum-scale 最小缩放比例
      - maximum-scale 最大缩放比例
      - user-scalable 是否允许用户缩放
      - 移动端标准meta 
          ```html
            <meta name="viewport" content="width=device-width,initial-scale=1,minimum-scale=1,maximum-scale=1,user-scalable=no">
          ```
    - 其他预定义meta
      - author 页面作者
      - description 页面描述
      - generator 生成页面所使用的工具，主要用于可视化编辑器
      - keywords 页面关键字，利于seo
      - referrer 跳转策略 是一种安全考量
      - theme-color 页面风格颜色 实际不影响页面，但是浏览器可能会据此调整页面之外的ui(如窗口边框或者tab的颜色)

## html链接类标签
在html中链接有两种类型 一种是超链接型标签，一种是外部资源链接
- link标签
也是元信息标签的一种，它不对浏览器产生任何效果。它会生成一个标签，可以是超链接，也可能生成外部资源标签，link生成的超链接标签不产生任何作用，但是它们能够被搜索引擎和一些浏览器插件识别，从而产生关键性作用。 link生成的外部资源链接会把外部的资源链接到文档中，会实际下载这些资源，并且做出一些处理，不如我们用link引入样式表。
   - 超链接类link标签 被动型链接，不会被主动下载，link的ref属性可产生超链接，如ref="canonical" ref="alternate" ref="prev"
   ref="next"
      - canonical型link
          ```html
          <link rel="canonical" href="...">
          ```
      提示页面它的主URL,在网站中常常有多个url指向同一页面的情况，搜索引擎访问这类页面时会去掉重复的页面，这个link提示搜索引擎保留哪一个url
      - alternate型link
      提示页面它的变形形式，这个所谓的变形可能是当前页面内容的不同格式，不同语言或者为不同的设备设计的版本，这种link通常也是提供给搜索引擎来使用的
      - prev型link和next型link
      分页浏览场景或者图片展示的场景，每个网页是序列中的一个项，使用prev和next型的link，来告诉搜索引擎或者浏览器他的前一项或者后一项，有助于页面的批量展示。
      - 其他超链接类的link
      ref="author" 链接到本页面的作者，一般是mailto:协议
      ref="help" 链接到本页面的帮助页
      ref="license" 链接到本页面的版权信息页
      ref="search" 链接到本页面的搜索页面（一般是站内提供搜索时使用）
    - 外部资源类link标签
    会被主动下载，并且根据ref类型做不同的处理，包括icon型的link,预处理类link,modulepreload型的link,stylesheet型的link,pinback型的link
       - icon型link 表示页面的icon。多数浏览器会读取icon型link,并且把页面的icon展示出来。
       它是唯一一个外部资源类的元信息link，其它元信息类link都是超链接，icon型link中的图标地址默认会被浏览器下载使用。icon型link具有sizes属性，指定尺寸。
       - 预处理类link 导航到一个网站需要经过dns查询域名，建立连接，传输数据，加载进内存和渲染的等，预处理类的link标签允许我们控制浏览器，提前针对一些资源去做这些操作，以提高性能。
       dns-prefetch 提前对一个域名做dns查询
       preconnect型link 提前对一个服务器建立tcp连接
       prefetch 提前取href指定的url的内容
       preload 提前加载href指定的url
       prerender 提前渲染href指定的url
  - modulepreload型的link
  预先加载一个javaScript的模块，这可以保证js模块不必等到执行时才加载，需要注意是加载，但并不会执行。
  - stylesheet型link
    ```html
    <link rel="stylesheet" href="xxx.css" type="text/css">
    ```
  从一个css文件创建一个样式表，这里type属性可以没有，如果有必须是“text/css”才会生效
  - pingback型link 表示网页被引用时，应该使用的pingback地址，这个机制是一份独立的标准，遵守pingback协议的网站在引用本页面时，会向这个pingback uel发送一个消息。
- a标签
a标签其实同时充当了链接和目标点的角色，当a标签有href属性时，它是链接，当它有name时它是链接的目标。 具有href的a标签跟一些link一样，会产生超链接，也就是在用户不操作的情况下，他们不会被主动下载的被动型链接
a标签也可以有ref属性 首先跟link相同的一些ref包括
alternate author help license next prev search
a标签独有的ref
tag 表示本网页所属的标签
bookmark 到上级章节的链接
nofollow 此链接不会被搜索引擎索引
noopener 此链接打开的网页无法使用opener来获得当前页面的窗口
noreferrer 打开的网页无法使用referrer来获得当前页面的url
- area标签
与a标签不同的是它不是文本型的链接，而是区域型的链接，它是整个html规则中唯一支持非矩形热区的标签，他的shape属性支持三种类型 圆形：circle circ， 矩形:react或者reactangle， 多边形：poly或者polygon，area必须跟img和map标签配合使用
```html
<p>
 Please select a shape:
 <img src="shapes.png" usemap="#shapes"
      alt="Four shapes are available: a red hollow box, a green circle, a blue triangle, and a yellow four-pointed star.">
 <map name="shapes">
  <area shape=rect coords="50,50,100,100"> <!-- the hole in the red box -->
  <area shape=rect coords="25,25,125,125" href="red.html" alt="Red box.">
  <area shape=circle coords="200,75,50" href="green.html" alt="Green circle.">
  <area shape=poly coords="325,25,262,125,388,125" href="blue.html" alt="Blue triangle.">
  <area shape=poly coords="450,25,435,60,400,75,435,90,450,125,465,90,500,75,465,60"
        href="yellow.html" alt="Yellow star.">
 </map>
</p>
```
## html替换型元素
替换型元素是把文件的内容引入，替换掉自身位置的一类标签。凡是替换型元素都是使用src属性来引用文件的，链接型元素是使用herf标签的。注意style标签并非替换型元素，不能使用src属性。
- script
   既可以作为替换型标签，又可以不作为替换型的标签，可以直接把脚本代码写在script标签之间，也可以用src属性引入。
- img
  必须有src属性才有意义，如果不想要引入独立文件，可以使用data uri
  ```html
   <img src='data:image/svg+xml;charset=utf8,<svg version="1.1" xmlns="http://www.w3.org/2000/svg"><rect width="300" height="100" style="fill:rgb(0,0,255);stroke-width:1;stroke:rgb(0,0,0)"/></svg>'/>
  ```
  img标签可以使用width和height指定宽度和高度，指定后图片就会等比例缩放，这样适用于那种我们既要限制图片尺寸又要保持图片比例的场景。
  img标签还有一组重要的属性，那就是srcset和sizes,这两个属性的作用是在不同的屏幕大小和特性下使用不同的图片源。
  ```html
  <img srcset="elva-fairy-320w.jpg 320w,
             elva-fairy-480w.jpg 480w,
             elva-fairy-800w.jpg 800w"
     sizes="(max-width: 320px) 280px,
            (max-width: 480px) 440px,
            800px"
     src="elva-fairy-800w.jpg" alt="Elva dressed as a fairy">
  ```
  srcset提供了根据屏幕条件选取图片的能力，但是其实更好的做法是使用picture元素。
- picture
  picture元素可以根据屏幕的条件为其中的img元素提供不同的源。基本用法如下：
  ```
  <picture>
  <source srcset="image-wide.png" media="(min-width: 600px)">
  <img src="image-narrow.png">
  </picture>
  ```
  使用source元素来指定图片源，并且支持多个。
- video
  以前使用src，现在video使用source标签来指定接入多个视频源。
  ```
  <video controls="controls" >
  <source src="movie.webm" type="video/webm" >
  <source src="movie.ogg" type="video/ogg" >
  <source src="movie.mp4" type="video/mp4">
  You browser does not support video.
  </video>
  ```
  video中还支持一种标签： track
  track是一种播放时序相关的标签，它最常见的用途就是字幕。track标签中，必须使用srclang来指定语言，此外track具有Kind属性，共有五种
    - subtitles: 就是字幕了，不一定是翻译，也可能是补充性说明。
    - captions: 报幕内容，可能包含演职员表等元信息，适合听障人士或者没有打开声音的人了解音频内容。
    - descriptions: 视频描述信息，适合视障人士或者没有视频播放功能的终端打开视频时了解视频内容。
    - chapters: 用于浏览视频内容
    - metadata； 给代码提供的元信息，对普通用户不可见。
- audio
  跟picture和video两种标签一样，audio也可以使用source元素来指定源文件
  ```html
  <audio controls>
  <source src="song.mp3" type="audio/mpeg">
  <source src="song.ogg" type="audio/ogg">
  <p>You browser does not support audio.</p>
  </audio>
  ```
- iframe
  这个标签能够嵌入一个完整的网页。暂不推荐使用。
  ```html
  <iframe sandbox srcdoc="<p>Yeah, you can see it <a href="/gallery?mode=cover&amp;amp;page=1">in my gallery</a>."></iframe>
  ```
  这个例子中使用srcdoc属性创建了一个新的文档，嵌入在iframe中展示，并且使用了sandbox来隔离。

## html DTD
- html语言与javascript语言的区别
  javascript语言称为“编程语言”，其最大的特点是图灵完备的，我们可以理解为“包含了表达一切逻辑的能力”。像html这样的语言，我们称为“标记语言（markup language）”，它是纯文本的一种升级，“标记”一词的概念来自：编辑审稿时使用不同颜色笔所做的标记。
- html与SGML的关系
  html是基于SGML的子集，SGML是一种古老的标记语言，SGML十分复杂，严格来说html是SGML中规定的一种格式，但是实际的浏览器没有一个是通过SGML引擎来解析html的。
- html基本语法
  - 标签语法
    html中用于描述一个元素的标签分为开始标签，结束标签和自闭合标签。开始标签和自闭合标签中又可以有属性。
    带属性的开始标签： `<tagname attributename="attributevalue">`
    结束标签：`</tagname>`
    自闭合标签：`<tagname />`
    这里需要重点讲一讲属性语法，属性可以使用单引号，双引号或者完全不用引号，这三种情况，需要转义的部分都不一样。
    属性中可以使用文本实体来做转义，属性中，一定需要转义的有下面几种。
    无引号属性：tab LF FF SPACE &五种字符
    单引号属性：' &两种字符
    双引号属性： " &两种字符
  - 文本语法
    html中规定了两种文本语法，一种是普通的文本节点，另一种是CDATA文本节点，文本节点看似是普通的文本，但是，其中有两种字符是必须做转义的：< 和 &。
    CDATA也是一种文本，它存在的意义是语法上的意义：在CDATA节点内，不需要考虑多数的转义情况。
    CDATA内，只有字符组合]]>需要处理，这里不能转义，只能拆成两个CDATA节点。
  - 注释语法
    html注释语法以`<!--开头，以-->结尾`注释的内容非常自由，除了-->都没有问题。
  - DTD语法（文档类型定义）
    SGML的DTD语法十分复杂，但是对HTML来说，其实DTD的选项是有限的，浏览器在解析DTD时，把它当做几种字符串之一。
- DTD
  DTD的全称是Document Type Defination,也就是文档类型定义。SGML用DTD来定义每一种文档类型，html属于SGML，在html5出现之前，html都是使用符合SGML规定的DTD。
  html4.01有三种DTD。分别是严格模式，过渡模式和frameset模式
    - 严格模式的DTD规定了html4.01中需要的标签
      ```html
      <!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">


      ```
    - 过渡模式还包含了一些被贬斥的标签。
      ```html
      <!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">


      ```
    - frameset结构网页已经很少见，它使用frameset标签把几个网页组合到一起。
      ```html
      <!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Frameset//EN" "http://www.w3.org/TR/html4/frameset.dtd">

      ```
  其实复杂的DTD写法并没有什么实际作用（浏览器根本不会用SGML引擎解析它们），因此到了html5，干脆放弃了SGML子集这项坚持，规定了一个简单的，大家都能记住的DTD
  `<!DOCTYPE html>`
## html ARIA
ARIA全称为Accessible Rich Internet Applications,它表现为一组属性，是用于可访问性的一份标准。
  - Widget 角色
    ARIA role 允许许多继承，注意的是这些role可以出现在任何一个html元素之上，这些ARIA属性不会真实的改变任何一个元素的行为，我们需要用javascript编写相应的逻辑。这些widget同时还会带来对应的ARIA属性，比如我们的Checkbox角色，会带来两个属性：
    aria-checked表示复选框是否已经被选中
    aria-labelledby表示复选框对应的文字
    而button会带来另外连个属性
    aria-pressed 按钮是否已经被按下
    aria-expanded 按钮控制的目标是否已经被展开
    除了它们本身的属性之外，可交互组件还有继承来的属性，比如switch角色继承了checkbox，因此它也可以使用aria-checked属性。
    除了简单的widget，还有一些比较复杂的角色，需要多个角色一起配合。Combobox是一个带选项的输入框，Grid是一个表格，它会分成行，列，行列又有行头和列表表示行，列的意义。Tablist是一个可切换的结构，一般被称为选项卡，它包含了tab头和tabpanel，在tab容器中可能包含各种组件。Listbox是一个可选中的列表，它内部具有角色为option的选项。Menu是指菜单。Radiogroup是一组互斥的单选框的容器，它的内部可以由若干个角色为radio的单选框。Tree是树形控件，它的内部含有Treeitem树形控件项，它还有一种升级形式是Treegrid.
  - structure角色
  结构角色其实跟还html5中不少新标签作用重合了，建议使用html5标签。这部分角色的作用类似于语义化标签，内容稍微有些不同。我们需要特别提出Landmark角色这个概念，Landmark角色直接翻译是地标，它是ARIA标准中总结的Web网页中最常见的8个结构，Landmark角色实际上是section的子类，这些角色在生成页面摘要时有很大可能需要被保留。它们是 Banner头图，Commplementarry补充内容，Contentinfo内容说明，Form表单，Main主体内容，Navigation导航，Region区域，Search搜索。
- window角色
在我们的网页中，有些元素表示“新窗口“，这时候会用到windows角色。
window有三个角色
window dialog alertdialog
dialog可能会产生”焦点陷阱“，也就是说，当这样的角色被激活时，焦点无法离开这个区域。

## css语法
### css@规则说明（at规则）

- @charset 用于提示 CSS 文件使用的字符编码方式，它如果被使用，必须出现在最前面。这个规则只在给出语法解析阶段前使用，并不影响页面上的展示效果。
- @import用于引入一个css文件，除了@charset规则不会被引入，@import可以引入另一个文件的全部内容。import支持supports和media query形式。
- @media media query使用规则，能够对设备的类型进行一些判断，在media的区块内，是普通规则列表。
- @page 用于分页媒体访问时的表现设置，页面是一种特殊的盒模型结构，除了页面本身，还可以设置它周围的盒。
  ```css
  @page {
  size: 8.5in 11in;
  margin: 10%;

  @top-left {
    content: "Hamlet";
  }
  @top-right {
    content: "Page " counter(page);
  }
  }

  ```
- @ counter-style 产生一种数据，用于定义列表项的表现
  ```css
  @counter-style triangle {
  system: cyclic;
  symbols: ‣;
  suffix: " ";
  }

  ```
- @ key-frames 产生一种数据，用于定义动画关键帧
  ```css
  @keyframes diagonal-slide {

    from {
      left: 0;
      top: 0;
    }

    to {
      left: 100px;
      top: 100px;
    }

  }
  ```
- @ fontface 用于定义一种字体，iconfont技术就是利用这个特性来实现的
- @ support 检查环境的特性
- @ namespace 用于跟 XML 命名空间配合的一个规则，表示内部的 CSS 选择器全都带上特点命名空间
- @ viewport 用于设置视口的一些特性。
### css普通规则
css选择器 ：见技术总结对css选择器的总结
- css计算型函数
   - calc() 基本的表达式运算，支持加减乘除四则运算。在针对维度进行计算时，calc()函数允许不同单位混合运算。
    ```css
    section {
    float: left;
    margin: 1em; border: solid 1px;
    width: calc(100%/3 - 2*1em - 2*1px);
    }
    ```
- max(),min(),clamp() 比较大小的函数，max()取两数中较大。min()取较小，clamp()则是给一个值限定一个范围，超出范围外则使用范围的最大或者最小值。
- toggle() 在规则选中多于一个元素时生效，它会在几个值之间来回切换。
  ```css
  ul { list-style-type: toggle(circle, square); }
  ```
- attr()函数允许css接收属性值的控制。

## css选择器
选择器的基本意义是根据一些特征，选中元素树上的一批元素

### 选择器的分类
- 简单选择器：针对某一特征判断是否选中元素
   - 类型选择器 根据一个元素的标签名来选中元素
   看上去简单，但必须考虑html和xml元素的命名空间问题。比如svg元素。svg和html中都有a元素，我们要区分svg和html中的a元素，就必须用带命名空间的类选择器
    ```html
   <!DOCTYPE html>
    <html>
    <head>
    <meta charset="utf-8">
    <title>JS Bin</title>
    </head>
    <body>
    <svg width="100" height="28" viewBox="0 0 100 28" version="1.1"
     xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
    <desc>Example link01 - a link on an ellipse
    </desc>
    < a xlink:href="http://www.w3.org">
    <text y="100%">name</text>
      </>
    </svg>
    <br/>
    <a href="javascript:void 0;">name</a>
    </body>
    </html>
    @namespace svg url(http://www.w3.org/2000/svg);
    @namespace html url(http://www.w3.org/1999/xhtml);
    svg|a {
    stroke:blue;
    stroke-width:1;
    }
    html|a {
      font-size:40px
    }
     ```
   - 全体选择器 可以选中任意元素，用法跟类型选择器是完全一致的
   - id选择器 针对特定属性的选择器，“#”号后面跟随id名
   - class选择器 针对属性的选择器，“."后面跟随class名
   - 属性选择器 [att], [att=val],[att~=val],[att|=val]
   [att] 方括号放入属性名，只要元素有这个属性。不论属性是什么值都可以被选中。
   [att=val] 精确匹配，检查一个元素属性的值是否是val。
   [att~=val] 多种匹配，检查一个元素的值是否是若干值之一，这里的val不是一个单一的值了，可以是用空格分隔的一个序列。
   [att|=val] 开头匹配，检查一个元素的值是否是以val开头，它跟精确匹配的区别是只要以val开头即可，后面内容不管。
   - 伪类选择器: 树结构关系伪类选择器（如 :lastchild），链接与行为伪类选择器（如:hover）,逻辑伪类选择器，其他伪类选择器
      - 树结构关系伪类选择器： :root伪类表示树的根元素:empty 伪类表示没有子节点的元素，例外是子节点为空白文本节点的情况，:nth-last-child和:ntn-child 是函数型的伪类 其中:ntn-child(even)选中偶数节点，:ntn-child(4n-1)选中第3，7，11 含4的倍数减一的节点，:ntn-child(3n+1 of li.important) 选中第1，4，7个li.important。:first-child :last-child分别表示都一个和最后一个元素。:only-child 选中唯一一个元素。另外 S:nth-of-type(An+B)=:nth-child(|An+B| of S)
      - 链接与行为伪类选择器：
      :any-link表示任意的链接
      :link 表示未访问过的链接，:visited表示已经访问过的链接
      :hover 表示鼠标悬停在上的元素
      :active 表示用户正在激活这个元素，如果用户按下按钮，鼠标还未抬起，这个按钮就处于激活状态
      :focus 表示焦点落在这个元素之上
      :target 用于选中浏览器URL的hash部分所指示的元素
      - 逻辑伪类选择器
      :not 函数型伪类，选中内部的简单选择器命中的元素
      `*|*:not(:hover)`

- 复合选择器：连续写在一起的的简单选择器，针对元素自身特征选择单个元素
- 复杂选择器：由“（空格）” “>” ”~“ “+” “||”等符号连接的复合选择器，根据父元素或者前序元素检查单个元素
- 选择器列表 由逗号分隔的复杂选择器，表示“或”的关系

### 选择器的优先级 
 见技术总结 对优先级做了深入的探讨
### css简单选择器 伪元素
伪元素的语法跟伪类相似，但是实际产生的效果却是把不存在的元素硬选出来
- ::first-line和::first-letter是比较类似的伪元素，一个表示元素的第一行，一个表示元素的第一个字母，他们表示排版后的第一行，第一个字母，与在html中的换行无关。css标准规定了first-line必须出现在最内层的块级元素之内。
- ::before ::after 他们不是跟上面一样把已有的内容套上一个元素，而是真正的无中生有，造出一个元素。
::before表示在元素内容之前插入一个虚拟的元素，::after则表示在元素内容之后插入，这两个伪元素所在的css规则必须指定content属性才会生效
    ```html
    <p class="special">I'm real element</p>
    p.special::before {
    display: block;
    content: "pseudo! ";
    }
    ```
## css排版 关于正常流
### 正常流的行为
依次排列，排不了换行，使用float规则时相当于使得一些盒占据了正常流需要的空间，类似于文字环绕的效果。vertical-align相关规则规定了如何在垂直方向对齐盒，它规定了文字或者元素对齐时是根据基线还是文字顶/低,行顶/低的对齐方式。
### 正常流的原理
css标准规定了如何排布每一个文字或者盒的算法，这个算法依赖一个排版的“当前状态”，css把这个当前状态称为“格式化上下文”
格式化上下文+盒/文字=位置
我们需要排版的盒分为块级盒和行内级的盒，所以排版为他们规定了块级格式化上下文和行内级格式化上下文。
块级格式化上下文上下依次排列，行内级格式化上下文从左到右依次排列元素。
当我们要把正常流的一个盒或者文字排版时，分三种情况处理
   - 遇到块级盒：排入块级格式化上下文
   - 遇到行内级盒或者文字 首先尝试排入行内级格式化上下文，如果排不了，那么创建一个行盒，先将行盒排版（行盒是块级，到一种情况） 行盒会创建一个行内级格式化上下文。
   - 遇到float盒 把盒的顶部跟当前行内级上下文边缘对齐，然后根据float的方向把盒的对应边缘对到块级格式化上下文的边缘，然后重排当前行盒
   有一些元素会在其内部创建新的块级格式化上下文
   1 浮动元素
   2 绝对定位元素
   3 非块级但仍能包含块级元素的容器（inline-block.table-cells,table-capptions）
   4 块级的能包含块级元素的容器，且属性overflow不为visible。
## css flex排版
### flex的设计
flex排版的核心是display:flex和flex属性，它们配合使用。具有display:flex的元素我们称为flex容器，它的子元素或者盒被称为flex项。
flex项如果有flex属性，会根据flex方向代替宽/高属性，形成“填补剩余尺寸”的特性，这是一种典型的“根据外部容器决定内部尺寸”的思路，也是我们最常用的windows和apple窗口系统的设计思路。
### flex的应用
- 垂直居中
  ```html
  <div id="parent">
  <div id="child">
  </div>
  </div>
  #parent {
  display:flex;
  width:300px;
  height:300px;
  outline:solid 1px;
  justify-content:center;
  align-content:center;
  align-items:center;
  }
  #child {
  width:100px;
  height:100px;
  outline:solid 1px;
  }

  ```
- 两列等高
  ```html
  <div class="parent">
  <div class="child" style="height:300px;">
  </div>
  <div class="child">
  </div>
  </div>
  <br/>
  <div class="parent">
  <div class="child" >
  </div>
  <div class="child" style="height:300px;">
  </div>
  </div>
  .parent {
  display:flex;
  width:300px;
  justify-content:center;
  align-content:center;
  align-items:stretch;
  }
  .child {
  width:100px;
  outline:solid 1px;
  }


  ```
- 自适应宽
  ```html
  <div class="parent">
  <div class="child1">
  </div>
  <div class="child2">
  </div>
  </div>
  .parent {
  display:flex;
  width:300px;
  height:200px;
  background-color:pink;
  }
  .child1 {
  width:100px;
  background-color:lightblue;
  }
  .child2 {
  width:100px;
  flex:1;
  outline:solid 1px;
  }

  ```
## css动画与交互
- animation属性和transition属性
  ```css
  @keyframes mykf
  {
  from {background: red;}
  to {background: yellow;}
  }

  div
  {
    animation:mykf 5s infinite;
  }
  ```
  - animation-name 动画的名称 这是一个keyframes类型的值
  - animation-duration 动画的时长
  - animation-timing-function 动画的时间曲线
  - animation-delay 动画开始前的延迟
  - animation-iteration-count 动画的播放次数
  - animation-direction 动画的方向
  - transition-property 要变换的属性
  - transition-duration 变换的时长
  - transition-timing-function 时间曲线
  - transition-delay 延迟
    实际上有时候我们会把transition和animation组合，抛弃animation的timing-function,以编排不同段用不同的曲线
    ```css
      @keyframes mykf {
    from { top: 0; transition:top ease}
    50% { top: 30px;transition:top ease-in }
    75% { top: 10px;transition:top ease-out }
    to { top: 0; transition:top linear}
    }
    ```

## css渲染

###颜色的原理

- RGB颜色
  最常见的颜色表示法，它符合光谱三原色理论：红，绿，蓝三种颜色的光可以构成所有的颜色。
  现代计算机多用0-255的数字表示每一种颜色，这正好占据了一个字节，每一个颜色就占据三个字节。在RGB表示法中，三色数值最大表示白色，三色数值为0表示黑色。
- CMYK颜色
  品红，黄，青，它用一个四元组来表示颜色。
- HSL颜色
  它用一个值来表示人类认知中的颜色，我们用专业的术语叫做色相（H）。加上颜色的纯度（S）和明度（L），就构成了一种颜色的表示。它是一种语义化的颜色。
- 渐变
  在css中，background-image这样的属性，可以设为渐变。css中支持两种渐变，一种是线性渐变，一种是放射性渐变。
    - 线性渐变
      `linear-gradient(direction, color-stop1, color-stop2, ...);`
      direction可以是方向，也可以是具体的角度。例如to bottom,to top,to top left,120deg,3.14rad。
      color-stop是一个颜色和一个区段，例如 rgba(255,0,0,0),orange,yellow 10%,lime 28px
      例子
      ```html
      <style>
      #grad1 {
        height: 200px;
        background: linear-gradient(45deg, gold 10%, yellow 50%, gold 90%); }
        </style>
        <div id="grad1"></div>
      ```
    - 放射性渐变
      需要一个中心点和若干个颜色
      ```css
      radial-gradient(shape size at position, start-color, ..., last-color);

      ```
      ```html
      <style>
      .button {
      display: inline-block;
      outline: none;
      cursor: pointer;
      text-align: center;
      text-decoration: none;
      font: 14px/100% Arial, Helvetica,         sans-serif;
      padding: .5em 2em .55em;
      text-shadow: 0 1px 1px rgba(0,0,0,.3);
      border-radius: .5em;
      box-shadow: 0 1px 2px rgba(0,0,0,.2);
      color: white;
      border: solid 1px ;
      }
      </style>
      <div class="button orange">123</div>
      var btn = document.querySelector(".button");
        var h = 25;
        setInterval(function(){
          h ++;
          h = h % 360;
          btn.style.borderColor=`hsl(${h}, 95%, 45%)`
          btn.style.background=`linear-gradient(to bottom,  hsl(${h},95%,54.1%),  hsl(${h},95%,84.1%))`
      },100);

      ```
