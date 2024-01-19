/**
 * hashHistory路由
 * hash值就是井号及后面的部分
 * hashHistory路由改变：
 * 改变路由：window.location.hash = '...'
 * 改变后通过以下事件监听：
 * window.addEventListener('hashChange', () => {
 * if (location.hash === '')})
 * 
 */
/**
 * browerHistory路由
 * 用户看到的路由url可通过history.go、history.back、history.pushState、history.replaceState进行更改。
 * 但是只有history.go、history.back前进后退事件能触发popState事件
 * window.addEventListener('popState',(event) => {})
 * go的参数是数字，表示前进后退几步，负数就表示后退
 * replaceState不会在栈里面产生新的记录，会替换掉当前的url记录
 */

/** 二者之间的区别 */
/**
 * 1、hash路由向后端发送请求时，只会发送hash前面部分的。hash部分只用于前端单页面位置定位
 * 2、hsitory路由强制刷新会报404错误，因为发送给后端的是整个url。解决方法是：在服务器进行配置，如果是400开头相关
 * 的错误，则返回index首页的内容。hash不会有此问题，只会将hash前面的部分发送给服务器
 * 
 * 优缺点：
 * hash兼容性更好但是如果当前页面有锚点会和hash路由发生冲突，后端得不到完整路由信息
 * history需要后端进行配置
 */
供应链用的browserHistory