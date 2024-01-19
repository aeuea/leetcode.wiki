/** JavaScript线程和渲染线程互斥
 * 浏览器1s刷新60次，刷新一次需16.6ms。如果在一次刷新时间内，JavaScript占时太长，会导致无法进行重排、重绘
 * react的DOM节点在fiber中都是以链表的方式存储的，return、child、sibling。中断后可找到相应的节点恢复中断
 *  */ 
/** fiber知识点
网址：https://juejin.cn/post/7168443785993519117
     https://juejin.cn/post/7143148651936743438
/**
 * 1：为啥会出现fiber
 * react16之前的更新是同步的，并且diff时使用的递归遍历哪些节点修改了，一旦开始不能中断，如果diff的节点树很大的话，会耗时严重，导致性能问题。
 * fiber是为了解决异步更新和渲染卡顿而出现的。在diff之前增加了调度器scheduler
 * 
 * 2： fiber有哪些特点：
 *  渲染过程可中断：时间切片、优先级调度
 *  中断规则，每一帧渲染时，给js留5ms的时间，一过就将控制权交还给浏览器。更高优先级的任务插入，也会导致中断
 *  1）scheduler（模拟web的requestIdleCallBack API方法，web原生的有兼容问题，且触发频率不稳定））
 * 调度算法使用到了messageChannel方法
 * messageChannel用于消息通信，通过它可以将port1和port2进行消息传递：
 *  通过window.postMessage传递消息，并使用messageChannel实例对象的onMessage方法监听传递过来的消息，
 * 问题：为啥使用messageChannel而不是setTimeOut？：
 *  setTimeOut如果循环5层后，设置的 < 4ms的时间，会默认取4ms，避免浏览器长时间无响应。
 * 因此调度器多次调度后会导致时差为4ms，对于不兼容的浏览器来说，依然使用setTimeOut方法。
 * 3、Reconciler
 *  调和之后，会有一个commit，该过程会将所有的变更提交，不可中断
 *  如果中断怎么解决渲染不完全的问题呢：
 * 调度和调和过程都是在内存中进行的，只有任务执行完之后，才会到render函数
 *
 */

/**
 * 3、diff过程
 * diff过程分为tree diff、component diff、element diff三个过程
 * tree diff只有删除和创建的过程，如果没有该节点或层级不同，直接删除并在新的位置进行创建
 * componet diff 要比较组件type，如果type不同，则会整个删除重新创建
 * element diff：该过程分情况，有移动、删除、插入三个过程
 * diff过程会进行两次遍历，第一次处理复用节点并进行值更新，第二次是处理剩余节点。
 * 如何判断是否可复用呢，得组件key相同且组件type相同才能复用
 * 第二次遍历有如下几种情况：
 * 1、新节点遍历完，老节点还有剩余的。那么删除老节点
 * 2、老节点遍历完，新节点还有剩余的。插入新节点
 * 3、新老节点都有剩余的。则说明出现了节点改变了位置（第一次遍历如果key不同，则会直接跳出循环）。那么需要进行移动操作。
 * 移动原理是：oldIndex表示老节点，maxIndex表示新节点的最大值
 * 如果oldIndex > maxIndex，则不需要进行移动操作，更新maxIndex的值为Math.max(maxIndex， oldIndex)。
 * 如果oldIndx < maxIndex则表明元素需要向后移动，因为向后移动不影响前面元素的位置。
 * 如果oldIndx = maxIndex则不操作
 * 
 */
/** 4、为啥react16的setState自己的事件是批量更新而原生不是批量，为啥react18都是批量更新 */
/** 因为16是通过isBatchingUpdate字段控制是否异步更新的，原生事件不是react能控制的，因而无法再事件触发时将isBatchingUpdate置为true
 * 18是因为开启了并发模式，所以都是异步更新了。其中涉及时间调度、事件中断等。
 * react批量更新是为了避免一些不必要的重复渲染，提升性能。
 */

/************************结尾*************************** */
/**
 * React18三大特性
 * 批量更新：
 * 以前只有react的事件才会批量更新state，现在promise、settimeout等非react事件也会批量更新。即多次渲染合并为1次
 * 
 * 同步更新：
 * flushSync方法，里面的代码是异步的，整体和外部是同步的。即flush之间是同步
 * 
 * startTransition: 该方法包裹的渲染为非紧急渲染，可能被其他渲染占用。和settimeout区别：
 * 比settimeout先执行，属于立即执行。只是更新时会被标记为transition，可被中断。
 * 
 * suspense: 当要渲染的组件还未渲染时，可以用suspense里的组件替代，和17的区别是：
 *   18要suspense包裹的所有组件都resolve了才进行渲染，而17是前一个为resolve，当前组件会渲染，
 * 只是hidden了，只有前一个resolve了才展示
 */

/**
 * React17后无需显示导入React
 * 17将jsx编译为jsx.createElement，jsx通过babel进行转译， 可在babel编译后查看转译结果
 */

17是一个过渡版本，将之前事件代理到document的根节点，改为代理到rootElement，解决了版本不能共用的问题

/** mobx-react */
/**
 * mobx-react原理
 * 初次渲染：
 * react组件在初次渲染的时候会建立reaction，并将render方法传入reaction；通过reaction里的track方法搜集render中用到的依赖，并建立关系。
 * 更新渲染：
 * 当监听到的observable属性更改，会触发onValidate执行更新，onValidate通过执行forceUpdate方法更新视图
 * track如何收集依赖？：通过get方法收集
 */

/** 为什么使用messageChannel实现scheduler */
/** 
 * 因为messageChannel可以创建一个宏任务，宏任务是在下一个任务执行。这时就可以将主线程交还给浏览器执行更新
 * 
 * 为啥不用settimeout、requestIdleCallback、requestAnimationFrame??
 * settimeout在递归执行几次后，会有4s的延时
 * requestIdleCallback有浏览器兼容问题，且1s执行20次，间隔时间太长
 * requestAnimationFrame只会在渲染前执行，如果时间间隔有10秒或更多，那么会造成时间的浪费
 */
