/** webpack runtime & manifest***********
 * 
 * runtime是用于管理浏览器运行时代码的拼接和加载（包括懒加载）。runtime会去manifest文件中查找某个模块对应的文件地址，找到后拼接上下文。
 * manifest记录打包后各个chunk模块的hash值。类似于一个目录。
 */

/** DDLPlugin怎么调过编译的 *************
 * DDLPlugin被称为动态链接库。里面有其他模块的变量和函数。
 * webpack.config.dll.js 文件的配置如下
 * module.exports = {
 *  entry: {
 *    name: [], // 表明哪些文件被打包到dll中
 *  },
 *  output: {
 *    path: ...,
 *    filename: [name].dll.js,
 *  },
 *  plugin: [
 *    new DLLPlugin({
 *      name: "dll_[name]", // output输出的文件名，
 *      path: ..., 描述dll文件的manifest文件，
 *  })
 *  ]
 * }
 
/** DDLRefrencePlugin使用 */
/** 
 * 主文件使用dllplugin
 * module.exports = {
 *  ...,
 *  ...,
 *  plugin: [
 *    new DLLReferencePlugin({
 *      manifest: require('./dist/react.manifest.json'); // manifest.json文件的地址， 描述了哪些库使用的是dll
 *    })
 *  ]
 * }
 */

/** 项目是如何通过DLLPlugin避免重复打包的呢 */
/**
 * 当前页面如果引用了react包，首先会通过模块标识符（nodeModules/react名 + 版本号）去manifest文件中查找，如果找到了，则表明打包到dll中了，则不需要从新打包
 */

### DLL & Require
开发环境：使用DLL比require快。因为require每次启动要重新编译，虽然可以按需加载，但是dll如果版本不变，是不会从新编译的。
线上环境：使用require即可，因为生产环境需要最优化的包，且生产环境构建不需要频繁执行。DLL包含整个包，可能导致包过大，也不会有代码分割、剪枝、图片压缩等的优化，所以生产环境不用

### webpack & webpack-cli
webpack-cli用于解析命令和参数，找到对应的配置文件。处理完命令和参数后，调用webpack的compilor执行钩子函数等，对代码进行打包。webpack-cli不是必须有的，webpack可以通过node api直接执行。使用webpack-cli方便用命令启动，执行build时，会去找bin目录对应的文件。

