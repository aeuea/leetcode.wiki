/** 本地启动优化 */
/** 启动时选择不同的模块，启动不同的模块
 * 将不同的项目模块写在对象中，格式如下： {
 *  id: 'sub-purchase',
 *  name: '采购模块',
 *  entry: './client/next/Purchase/',
 * }
 * 使用inquirer工具创建和用户交互的命令行，用户选择模块后，将选择模块的id记录到环境变量BUILD_MODULE中，
 * 启动时，会从webpack的entry属性中找入口文件，会先从环境变量中将启动文件的入口地址找出来，然后拼接，
 * entry的入口文件就是拼接的文件
 */
/**
 *  process.argv; // 第一个参数是nodeJS的根路径，第二个参数是nodeJS需要执行的JS代码的路径
 */
/** 编写自定义钩子 */
HtmlWebpackPlugin = require('html-webpack-plugin')
class SelfPlugin {
  constructor(options) {
    this.options = options;
  }
  apply(compiler) {
    compiler.hooks.compilation.tap('SelfPlugin', (compilation) => {
      // 启动新的compilation
      HtmlWebpackPlugin.getHooks(compilation).alterAssetTags.tapAsync('SelfPlugin', (data, callBack) => {
        
      })
    })
  }
}

// 构建优化
使用thread-loader开启多进程编辑（loader阶段），hardSourceWbpackPlugin硬缓存，babel的缓存：cacheDirectory: true
tree-shaking减枝，splitChunk，uglify生产环境删掉不用的代码

// Hybrid是原生APP+H5的技术
须通过Hybridge进行双向通信，
原生是Android的Java语言，
Hybrid开发的APP用户点击事件后需通过HTTP拉取资源然后显示在webview（手机系统自带）上，通过JSbridge和系统的功能进行交互
如访问照片等。

/**
 * 提升构建速度的方式
 */
/**
 * 1、使用缓存
 *  1）缓存解析loader
 *      可以对babel-loader这些解析loader进行缓存。使用cache-loader，或者？cachedirectory = true
 *  2）对模块进行缓存
 *      hardSourceWebpackPlugin：对打包的模块资源进行缓存，第一次速度没变化，第二次会大幅度提升
 * 2、减少打包代码体积、代码拆分（针对大工程，小工程启动压缩还会耗时）
 *  1）split chunk
 *      对于超过一定引用数量的模块，会单独打包。这样能避免一些重复打包，减少体积
 *  2）DLLPlugin & DLLReferncePlugin
 *      对于不太经常变动的第三方包，作为外链引入，可减少bundle的体积。DLLPlugin单独打包，定义要打包的第三方模块。在主配置文件使用DllReferencePlugin引入第三方模块
 *  3) 动态import
 *      动态import的代码都会单独打包
 *  4) webpack5内置的terserWebpackPlugin可以对代码进行多进行压缩
 *  5）treeshaking（针对es6的import才有该功能）
 *      webpack自带的功能，production会自动开启treeShaking，开发环境要手动配置，usedExports: true。
 *  6）exclude,include
 *      指定对哪些模块进行打包，如第三方模块一般没有变动，则不进行打包
 * 3、多进程处理
 *      thread-loader加在loader前，即可对loader进行多线程处理
 */
/** 构建优化背景 */
// 随着迭代的积累，我们的项目代码已经有100万+行，随之导致2个问题。一个是项目启动慢，需要10分钟左右，还有一个是线上发布需要50~1个小时左右，严重影响了开发效率，和测试效率。已经成为我们迭代过程中的瓶颈。
/**  */
/** 技术方案调研 */
// qiankun：中心基座模式，子模块完全隔离，用户发起请求后，先打到基座，然后基座分发到相应的子模块。，基座用于模块之间通信和信息共享。
// iframe：完全隔离，且实现简单。但是信息共享难，且刷新页面后，url丢失，前进后退功能无法使用，中心布局位置也会受影响
// 模块联邦：去中心化，发布一次后即可直接引用相应资源，无需重新打包
// 独立部署： 独立部署会导致不同业务之间无法访问，新模块会覆盖旧模块。
// 通过技术调研，以及结合我们项目当前现状，选择模块联邦是我们项目目前的最优解。

// 发布瓶颈：
/**
 * 由发布平台的耗时分析，瓶颈主要在yarn和build阶段，yarn需要6~10分钟，build需要15~30分钟，
 */

// 目标： 减少yarn和build阶段的耗时
// 实现过程
// 一、首先是看哪些模块是应该作为共享模块的，最后作为共享模块的包有如下几类，
// 1、多个模块在引用的公共组件
// 2、会随迭代更改的包
// 3、会导致子包体积过大的第三方组件handsonTable
// 4、各模块的store。
// 然后将以上模块作为remote模块加载到各个子应用中

// 二、编译时，如果环境变量是index主项目的标识，则将主项目的包通过模块联邦expose属性暴露给其他模块。
// 三、在编译子模块时，如果发现其依赖的主模块需要编译，我们不再从新编译它，而是使用normalModuleReplacementPlugin（正则，替换的资源）进行模块替换。

// 四、除了以上方案以外，还将我们的请求协议由http1.1改为了http2（）。
// 方法：在发布平台，配置环境变量为http2的环境变量标识，且在webpack中的publicPath中也应该优先为http2
// 注：目前http2只是请求前端资源会使用http2，后端请求还是http1.1
/**
 * http2相对于http1.1有以下优势：
 * 1）多路复用，可实现并行传输。即在一个链接上可以传输多个请求和响应。http1.1对于每一个请求和相应都要建立相应的连接。
 * 2）头部压缩，对请求头和响应头做了压缩，减少传输体积
 * 3）二进制分帧，将传输的数据分为更小的帧传输，控制传输流量和运行速度
 */

// 五、使用pnpm 安装第三方包，使得install的时间从402s，减少到了83s。
// pnpm使用的是硬连接、符号链接实现对文件的复用，而不是像yarn\npm 复制的内容（二者是通过将包扁平化减少构建重复包，这样会导致package和nodemodules的结构差异巨大，这样可以使我们直接访问项目中未依赖的包）
// pnpm下的包和package下对应，其文件只是一个软连接,指向pnpm根目录下的硬链接。
// pnpm通过硬链接确保重复的包不会被重复加载，因为硬链接其实是一个指针，它会指向相同的文件信息，如果该包已经被下载，则下一次使用时直接从缓存中读取。npm下载后，如果有200个文件依赖该项目，则会被复制100份该副本。
// yarn是为了解决npm下载慢的问题出现的。yarn可以并行下载和缓存
npm2是嵌套结构，npm3是扁平结构
// 我们项目对比的是pnpm和npm3，yarn2版本。
// 优缺点对比：
  // 1、npm3的包平铺之后可减少重复依赖（版本提升只能提升一个版本，如果有多个版本，还是会有重复依赖），但是不能解决幽灵依赖的问题。
  // 2、yarn，yarn可通过开启pnp的方式减少重复依赖，但是速度依然没有pnpm快。pnp会在内存维护一张版本映射表，减少io的次数。

// 六、各个模块独立发布，互不影响。
// 结果：发布时间从50将到了平均15左右

// 收获：
// 1、技术能力的提升；2、接到一个任务如何进行处理；3、对接交流的能力；4、影响力


// 为啥不用commonLib，commonLib是编译时判断是否打包。当子项目修改了，而主项目未修改时，发布主项目依然会对commonLib中的文件进行打包
// 而模块联邦可以在运行时异步加载远端模块

// 过程中遇到的问题
/** 1、共享内容如果已经被一个模块使用后，再有别的模块使用时，初始化会报错 */
// 解决方案：给remote传递一个异步promise，传入共享模块名，url，在运行时会加载。如果共享模块已经初始化了，则不再初始化，直接返回初始化过的模块
module.exports = (remoteModuleName, remoteUrl) => {
  return `promise new Promise(function(resolve) {
    const proxy = {
      get: function(module, getScope){ return window['${remoteModuleName}'].get(module, getScope) },
      init: function(shareScope, initScope) {
        try {
          return window['${remoteModuleName}'].init(shareScope, initScope)
        } catch(e) {
          console.log('remote container already initialized')
        }
      }
    }
    if (window['${remoteModuleName}']) {
      resolve(proxy)
      return;
    }
    const script = document.createElement('script');
    script.src = '${remoteUrl}'.replace(/js$/, window.__wf_shell_hash + ".js");
    script.onload = function() {
      resolve(proxy)
    }
    document.head.appendChild(script);
  })`
};
// 2、webpack构建时，会隐式依赖package.json的name名，生成runtime时的chunk数组名，对于不同的模块一直生成一样的名字，会出现模块找不到的问题。
// 解决方案：动态修改构建时package.json的name
// 传入每个模块的名字，获取package.json文件，修改其name名，并将修改后的名字从新写入原路径
const modifyPackageJsonName = (name) => {
  packageData.name = name;
  const packageJsonPath = path.join(__dirname, '../package.json');
  fs.rmSync(packageJsonPath);
  fs.writeFileSync(packageJsonPath, JSON.stringify(packageData));
  console.log("package.json name修改成功 =>", name);
}

module.exports = modifyPackageJsonName;

/** 模块联邦原理 */
// 模块联邦是在浏览器运行时加载依赖的远程模块。其中主要是用到了get和init两个方法。
// webpackrequire.f有以下几个属性，一个是j，一个是remote，还有consume属性。j表示模块已经installed
// remote是模块联邦的核心，通过remote方法加载远程依赖模块（使用jsonp的方式）。获取到远程依赖模块后，根据远程模块暴露的get方法获取相应的依赖组件。
// 当加载完远程模块后，会调用init方法初始化共享作用域，将共享模块的版本等信息保存在webpackrequire.S对象中，可根据配置拿到相应的版本。

//
//
/**
 * 下面总结一下整个流程，main 应用首先会去执行入口文件 main.js，然后加载 bootstrap_js 模块，
判断他依赖了远程模块 webpack/container/remote/component-app/Button,…，
那么先会去下载远程模块 webpack/container/remote/component-app，即 remoteEntry.js ，
然后返回 component_app 这个全局变量，然后执行 component-app.get('./xxx') 去获取对应的组件，
等远程应用的资源以及 bootstrap_js资源全部下载完成后再执行 bootstrap.js模块。
https://blog.csdn.net/Android_boom/article/details/128368862 */

