/** 1、函数内部定义和形参同名的参数 */
// 以下var申明的a和形参是一个，修改的a的值会反映到形参上，a是来自父级作用域的值
  function (a: number) {
    var a = 1;
  }
// 使用let声明会报错，一个作用域内的一个变量不能是两种类型
  function (a: number) {
    let a = 1;
  }
/** yarn & npm & pnpm */
/**  yarn 安装速度快，因为是异步下载的，不需要像npm一样同步安装，yarn.lock文件可以锁定版本号，而npm需要执行npm shrinkwrap生成
shrinkwrap.json文件才能锁定版本
    pnpm有前两者的所有有点，速度更快。使用硬链接和符号链接，速度更快。前者是复制的依赖内容
*/
/** constructor，protoType， __proto__*/
  function Person() {};
  Person.prototype.sayName = () => {
    return 'my name is xxx';
  };
  let myPerson1 = new Person();
  let myPerson2 = new Person();
  /** 
   * Person()是构造函数，内部有prototype和constructor属性，Person构造函数的原型是Function，
   * 即Person = new Function()，Function的构造函数是Object，Object的原型是null
   * protoType是指向构造当前对象的原型，原型也是一个对象，该对象存储的有constructor、_proto_、共有方法属性；
   * myPerson是一个实例化对象，其可通过_proto_找到对应的原型对象，通过constructor找到对应的构造函数，
   * 如果没有constructor找不到对应的构造函数，可通过原型对象上的constructor找到
   * */

  /** defineProperty和proxy优劣 */
  /**
   * defineProperty只能监听对象的属性，如果对象结构层级很深，需要深度遍历，影响性能；且无法监听数组；不能代理删除、新增
   * proxy方法多，监听的是整个对象，无需深度遍历，返回一个新对象，能监听数组、删除、新增。
   */

  /** 数组拍平三种方法 */
/** const a = [1, 3, [4, 5, [6, 7]], 7, [0, 9]];
 * 1、join和split:
 *  a.join(',').split(',').map(Number);
 * 2、es6的flat
 *  a.flat(Infinity);
 * 3、reduce
 *  function flatten(arr) => {
 *    return arr.reduce((pre, curr) => {
 *    return Array.isArray(curr) ? flatten(curr) : pre.concat(curr)
 * }, []);
 * }
 *  
 */

/** toFixed精度问题 */
/**
 * 可以将小数部分先乘以10，放大到整数，再做加减乘除。然后再缩小相应的倍数
 */
// 箭头函数
/**
 * 箭头函数没有自己的this
 * 没有arguments参数
 */


/** ********* 动画 ****************/
/**
 * 动画分为js动画和css动画
 * js动画：
 * svg、canvas、改变图形大小等
 * css动画：
 * transform、transition、animation、opacity等属性
 */
// 二者区别
/** js动画 */
/**
 * js动画是逐帧动画，可以控制动画的整个过程，容易引发重排重流；
 * js动画运行在主线程，主线程还会执行别的任务，容易造成卡顿；
 */
/** css动画 */
/**
 * css动画不会导致重绘重排；
 * 可通过transform： translate、opacity等属性开启GPU加速，提高动画渲染性能
 * 运行在合成线程，不会影响主线程的执行
 */

/** 减少重排重绘的方法 */
/**
 * 样式集中改变
 * 一次性批量更新dom操作，如用Document.Fragment，减少重排
 * 使用requestAnimationFrame（该方法发生在重排重绘之前）
 * 使用absolute、fixed方法脱离文档流，会减少重流重绘的影响范围。float不会影响父节点，只会影响到兄弟节点；absolute、fixed只会影响自己的位置
 * 使用display: none，只发生2次重排重绘
 * 修改样式尽量使用className修改，因为className一次性可以修改多个元素的样式，可以样式复用
 * 减少table布局，table布局只要有一个元素重排了，会导致整个table重排
 * 动画使用transform代替left、right等操作
 */

/** JS事件委托 */
/**
 * 事件捕获 - 事件目标 - 事件冒泡
 * 事件委托是基于事件冒泡：获取事件委托的真正触发元素是通过e.target获取实际对象
 * 优点：
 * 减少内存占用，提高性能，
 * 对于动态添加的元素，也可以绑定事件
 * 缺点：
 * 如果冒泡层级太深，事件可能中途被阻断，
 * 对于onFocus，onBlur事件不支持冒烟，无法委托
 * 对于频繁触发的事件如onmouseover等最好不要代理，因为触发太频繁
 */

/** for of, foreach, for in, for 之间的区别 */
// 对象只能使用for in进行遍历

/** opacity、 display: none、 visibility: none三者之间的区别 */
// display会触发重排重绘，visibility触发重绘（隐藏之后位置不变），opacity如果没通过transform变为合成层，也会触发重绘
// opacity和display会影响子元素的展示，而visibility子元素可设置自己的可见属性
// opacity隐藏了也可以触发事件，其余不行
// opacity和visibility都支持transition，display不支持

/** weakMap和map的区别  map和对象有啥区别*/
/**
 * map是可迭代对象，key可以是任意字符，而对象只能是string或symbol
 * weakMap的键只能是对象，null不行。
 * weakMap的键是弱引用，会被垃圾回收机制回收，而map是强引用，需要手动删除。
 * weakMap由于随时可能被回收，因此不可遍历
 * 
 */


/** 如果数组中既有字符，也有对象，数组怎么去重 */
//先将每个数转换为json字符串，然后当做字符串去重，然后再将每个字符串转换为JSON对象
let arr = ['222', '4', 33, {'a': 3, 'b': 'rrr'}, {'a': 3, 'b': 'rrr'}, 33];
const quchong = (arr) => {
  for (let i = 0; i < arr.length; i++){
    arr[i] = JSON.stringify(arr[i]);
  }
  let hash = new Map();
  let v = [];
  for (let i = 0; i < arr.length; i++) {
    if (hash.has(arr[i])) {
      continue;
    } else {
      hash.set(arr[i], true);
      v.push(arr[i]);
    }
  }
  for (let i = 0; i < v.length; i++) {
    v[i] = JSON.parse(v[i]);
  }
  return v;
}
quchong(arr);

/**
 * 
1、如何实现0.5px：1
 1）使用transform: translate(scale(0.5))
 2）使用linear-gradient(0deg, #000, #fff)，从下到上白色到黑色的渐变
 3）box-shadow: 0 0.5px 0 #fff
2、resolve是异步的，放在resolve中的任务才是微任务，resolve函数后面的任务是同步任务
3、var a = [1, 2]; var b = a; a = [3, 4, 5]这时候b依然是[1, 2]，因为a被重新赋值了引用对象，指向了新的地址，b和a已经没关系了，
如果是a.push([3, 4, 5])则b会随之改变
4、图片开启gzip压缩
5、项目中移动端使用的布局方案
6、sessionStorage和localStorage的区别：如果两个网页相同，sessionStorage无法共享，如果两个网页不同，sessionStorage可以共享
7、JSON.stringify转换的对象如果有函数，则需要先调用toString()方法将函数转化为字符串，然后再调用stringify
 */

// ***********************作用域、作用域链******************** //
/** 作用域（scope属性保存了作用域相关属性）分为全局作用域、块级作用域、函数作用域 */
/** 执行上下文分为全局执行上下文、函数执行上下文 */
执行上下文分为 创建阶段-执行阶段-回收阶段
// 全局执行上下文是浏览器不关闭都会存在，存在于栈的最底部
// 函数执行上下文是调用函数时才会创建。创建时会确定变量对象、作用域链和this指向，变量对象在执行之前是不能访问的。
// 作用域链用栈存储，因为符合先进后出原则。
// 作用域连就是不同作用域中的对象按照一定的顺序串联起来就形成了作用域链。

// ********************长任务如何导致的，如何优化********************* //
// 任何执行时间超过50ms的任务都被定义为长任务。主要包括js代码执行，高耗时的重排重绘。长任务会导致渲染卡顿，交互延迟等事件发生
// 可通过将任务分割，避免导致长任务。使用promise异步返回setTimeout，使得下一个函数延迟执行。具体代码如下
const sleep = function(time: number) {
  return new Promise((resolve, reject) => setTimeout(resolve, time));
}

// 宏任务、微任务
async function async1() {
  console.log('async1 start');
  await async2();
  console.log('async1 end') ;
}
async function async2() {
  console.log('async2 start');
  return new Promise((resolve, reject) => {
    resolve() ; // 去掉该行代码结果一样
    console.log('async2 promise') ;
  })
}
console.log('script start');

setTimeout(function() {
  console.log('setTimeout');
  }, 0);

async1();

new Promise(function(resolve) {
  console.log('promise1');
  resolve();
  }).then(function() {
  console.log('promise2');
  }).then(function() {
  console.log('promise3') ;
}).then(function() {
  console.log('promise4')
}).then(function() {
  console.log('promise5')
}).then(function() {
  console.log('promise6')
})
console.log('script end') ;
// 先执行同步任务，再一次性清空本次的微任务队列(微任务会立即执行)，然后执行一次宏任务。
script start,
async1 start,
async2 start,
async2 promise,
promise1,
script end,
promise2,
promise3,
async1 end,
setTimeout,

// async函数是promise + generator函数的语法糖
async async1() => {
  await async2();
  console.log('async1 end');
}
// 等价于
Promise.resolve(async2()).then(() => console.log('async1 end'));
// 等价于
Promise.resolve(new Promise(() => {
  console.log('async2 start');
  return new Promise((resolve, reject) => {
    resolve() ;
    console.log('async2 promise') ;
  })
})).then(() => console.log('async1 end'));

undefined,promise2 , undefined,promise3, async1 end, 
async1 end 之所以会晚于promise2、promise3执行，是因为async2返回的promise对象，会导致async1 end需要等待2次resolve，因此会晚于2次被推入微队列中。
由等价代码可看出，async2内部代码先等待resolve undefined执行，此时先将promise2推入微任务队列，
内部resolve结束后，执行最外层resolve undefined，此时将promise3推入微任务队列。等最外层的resolve undefined执行完毕后，将async1 end推入微任务队列

// then只有前面的promise resolve了才会被加入微任务队列。

// ***********************bfc块*********************** //
// bfc块是一个独立的渲染区域，外部布局不会影响bfc块内部布局，内部布局也不会影响外部。
// 如何触发bfc块：
/**
 * display: flex, table, grid, inline-block
 * overflow: hidden,auto
 * float: left, right
 * html根元素
 */
// bfc块的特性：
/**
 * 1、两个bfc块垂直排列
 * 2、bfc块计算高度时，内部浮动元素的高度也会一起计算。（用于解决开启浮动后，父元素塌陷的问题）
 * 3、bfc块的内部元素的margin和外部元素的左border相邻排列（包括内部浮动元素）（解决：给浮动元素开启bfc块）
 * 4、同一个bfc块的垂直div会发生margin合并。（解决：任意一个元素外层加一个div并开启bfc块，使得不在同一个bfc中）
 */

// *******************遍历数组的方法*********************/ /
// for，while, map, foreach,for of， for in， some, every，reduce， 
// for in，for of， foreach的区别： for in本来是用于遍历对象的，但是数组也属于对象，所以可以遍历。其不能保证索引的顺序每次一致。
// for of是用于遍历可迭代对象的（set, map(键值对)，dom，string，array，arguments），foreach是不能使用break退出遍历（使用try catch可退出）
// 性能for > foreach > map。foreach由于要存储参数和上下文，所以性能比for慢，map是需要返回值需要分配空间所以比foreach慢

/************************数组去重************************* */
// 普通数组使用Set: [...new Set([1, 2, 3, 4, 3])]
// 对象数组使用JSON.stringify将每个数转换为字符串，对字符串进行去重，然后再JSON.parse转回去
[...new Set(arr.map(i => JSON.stringify(i)))].map(item => JSON.parse(item));
// JSON.stringify如果是数组，则会将undefined转换为null，如果是对象，则会忽略undefined、函数、null等值

// *******************如何解决跨域问题********************* // 
/**
 * 1、使用jsonp实现跨域，script带上回调函数，当前页定义回调函数，在跨域的页面获取到实际参数后执行该回调函数。
 * 2、使用accss-control-allow-origin，必须指定跨域网址。如果需要携带cookie则在请求的时候，需要设置withCredentials: true,后端需要设置accss-control-allow-credentials： true.
 * 3、使用iframe跨域
 * 4、使用ngix代理
 * 5、使用postMessage实现跨域数据传递window.postMessage(data, url);
 */

// ******************* typescript面试 *********************/
/**
 * 1、interface & type的区别
 * 相同点：1）都可以实现继承，interface使用extends，type使用 &符号继承；2）都可以定义对象和函数的类型
 * 不同点：1）interface可以进行类型合并，type不行。
 * interface a {
 * name: string};
 * interface a {
 * value: string}; 使用a类型会有2个属性
 * 2）可将对象的实例类型赋值给type定义的类型，type b = keyof MyPerson;
 * 3）type可以声明类型的别名，interface不行
 */

/**
 * 2、interface & class的区别
 * interface是定义对象的类型，用于类型检查，不能实例化。class既能定义生成变量类型也能实现，编译后就是原型对象，可以通过implements实现。
 */

/**
 * 对泛型的理解：
 * 泛型是在定义函数变量时不明确定义函数是哪个类型，等在实际使用这个函数或变量时再指定具体的类型。
 * 可以使用t extends 对泛型做约束
 * // 泛型函数、泛型接口、泛型类
 * 
 * 泛型函数：是一个具体的函数，只不过类型未明确指定，待使用该函数时，通过传入的参数确定类型（主要对类型进行约束）：
 *  function fanxingFunc<T>(arr: T[]) : T { return arr;}
 * 泛型接口，用于定义函数的类型，在实际实现时传入泛型的类型如interface MyPerson<T> {
 *    (arg: T): T; // 接口类里面定义函数传参和返回值
 * }
 * // 对定义的函数接口进行实现
 * let person: MyPerson = (arg: T) => {
 *  return arg;
 * }
 * 泛型类同泛型函数；
 * 泛型类接口：不能具体写实现，只能定义内部函数的类型，然后class进行具体实现
 * interface MyInfo<T> {
 *    getAge: (age: number): T;
 * }
 * 
 * type = IProps {
 *    name: string;
 *    sex: string;
 *    age: number;
 * }
 * class UserInfo<IProps> implements MyInfo<IProps> {
 *    getAge: (age: number) => {
 *        return age;
 *    }
 * }
 */
// 实现Pick函数
function MyPick<T extends object, P extends keyof T>(originObj: T, ...attr: P[]): Pick<T, P> {
  return attr.reduce((pre, next) => {
    pre[next] = originObj[next];
    return pre;
  }, {})
}
const a = MyPick({name: 'string', value: 'string', title: 'string', age: 'number'},  'value', 'title');


/************************** http网络相关知识 **********************/
/**
 * dns、cdn的关系
 * dns是域名解析系统：浏览器发起请求后，需做域名解析。首先查看浏览器是否有缓存的对应ip地址（一般缓存1分钟），如果有则不需要向配置的dns服务器（在联网时，运营商提供）发起域名解析请求，
 * 如果没有，则查找hosts文件下是否有，都没有则发起请求进行解析。本地dns服务器查找本地是否有IP映射缓存，如果有则将本地的ip地址返回给浏览器，
 * 如果没有则向根域名服务器发起请求，根域名不会返回相应的对应关系，而是告诉本地域名服务器发起的请求域名对应的解析服务器的地址。本地域名向解析域名服务器获取相应的IP映射关系。
 * 然后将得到的IP地址返回给浏览器。
 * A属性：存储域名到ip的映射关系；
 * cdn（就近网络分发）是一个负载均衡集群，本地dns服务器有一个CNAME属性，指向cdn调度的域名。再次向cname指向的域名发起请求，根据dns调度解析规则，cdn会返回离客户最近、访问速度最快的
 * 服务器地址，并将该地址发给LDNS服务器，LDNS将其返回给客户端。客户端向该地址请求资源，如果该地址没有缓存的资源，则向源服务器拉取资源。拉取后将资源缓存在本地，并将资源返回给客户端。
 * 
 * dns请求为啥使用udp协议，而不是tcp ？？？
 * 1、udp和tcp的区别：
 *    tcp是面向连接的，建立连接需要3次握手，释放连接需要4次挥手。而udp是无连接的。
 *    tcp是字节流传输，udp是报文传输。tcp会将报文分片传输并组装，udp整个字符一起传输。
 *    tcp首部是20字节，udp是8字节。
 *    由于tcp是可靠传输，因此传输的字节更大，udp传输的字节小。所以udp比tcp快。
 *    udp只保证传输512字节，如果信息超过512字节，则会丢弃。如果是tcp，信息不完整的话，会进行重传。
 * 实际上dns请求时既用到了udp也用到了tcp。
 * 如果客户端知道传输的字节大于512，会直接使用tcp传输。如果不知道，则先使用udp传输，传输的字节大于512字节，使用udp会有信息丢失，会再次使用tcp重传（服务器会通知客户端有信息丢失）。
 * cdn负载均衡使用的传输必须是tcp传输，保证数据的可靠。
 */


// ********************** 如何判断元素是否在视口内 *********************** //
/**
 * 方案一：offSetTop - scrollTop <= clientHeight则在视口内。
 * offSetTop是元素的顶部相对于文档顶部的距离，scrollTop是滚动的距离
 * 方案二：element.getBoundingClientRect().top < clientHeight； 元素距离视口的高度小于视口的距离
 */

// *********************** defer & async 区别 ****************** // 
/**
 * 1、二者都是异步下载，所以下载时不阻止dom的构建。但是执行有区别。
 * defer是按照脚本的顺序执行，async是下载完后就会立刻执行。
 * defer是在所有元素解析完之后，在DomContentLoaded之前执行。async不一定。
 */

// *********************** 如何判断是new调用还是函数调用 *************** //
/** 1、通过this instanceof arguments.callee()判断是否指向原函数，如果指向则是new，没有则不是，这种方法不通用
 * 2、使用es6的new.target， 如果值为true，则是new 调用
*/

//************* domInterActive & domContentLoaded & load的区别 ******************* *//
/**
 * domInterActive是html构建完毕，JavaScript可以开始操纵文档的时间
 * domContentLoaded是dom树和cssom树都构建完毕的时间
 * load是所有资源加载完毕的时间（图片、音视频等）
 */

//*************  js加载执行：async, defer, preload, prefetch的区别？**************//

/** 
async：立即下载（异步，不会阻碍文档解析），异步执行（执行的时候会阻碍文档解析）
defer：立即下载（异步，不会阻碍文档解析），延迟执行，在整个页面都解析完毕后执行
preload：提前下载，需要的时候立即执行，无需再下载
prefetch：提前下载，在未来的某个页面可能会执行，节省下载时间
*/
