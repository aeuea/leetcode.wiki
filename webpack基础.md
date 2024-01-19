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


