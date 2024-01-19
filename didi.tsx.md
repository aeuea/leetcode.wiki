
function arrayToTree(arr, parent) {
  var tree = [];
  for (var i = 0; i < arr.length; i++) {
    if (arr[i].pid === parent) {
      var node = {
        id: arr[i].id,
        children: arrayToTree(arr, arr[i].id)
      };
      tree.push(node);
    }
  }
  return tree;
}
var data = [
  { id: 1, name: "办公管理", pid: 0 },
  { id: 2, name: "请假申请", pid: 1 },
  { id: 3, name: "出差申请", pid: 1 },
  { id: 4, name: "请假记录", pid: 2 },
  { id: 5, name: "系统设置", pid: 0 },
  { id: 6, name: "权限管理", pid: 5 },
  { id: 7, name: "用户角色", pid: 6 },
  { id: 8, name: "菜单设置", pid: 6 },
  ];
console.log(arrayToTree(data, 0));

const getParseUrl = (url) => {
  const hasParams = url.search(`/?/`);
  let params = {};
  if (hasParams) {
    const newUrl = url.split('?')[1];
    const arr = newUrl.split('&');
    for (let i = 0; i< arr.length; i++) {
      const value = arr[i].split('=');
      params[value[0]] = value[1];
    }
  }
  const result = JSON.parse(JSON.stringify(params));
  return params;
}
// console.log(getParseUrl('https://www.baidu.com?name=lixue&value=11'));
const hook1 = (params, next) => {
  console.log('1')
  setTimeout(() => {
    console.log('1-1')
    next()
    console.log('1-2')
  }, 1000)
}

const hook2 = (params, next) => {
  console.log('2')
  next(false)
}

const hook3 = (params, next) => {
  console.log('3')
  next(false)
}

const runHooks = (hooks, params, cb) => {
  // 实现
  let index = 0;
  const next = (result) => {
    if (index < hooks.length) {
      hooks[index](params, next);
      index++;
    } else {
      cb(result);
    }
  }
  next();
  for (let i = 0;i< hooks.length;i++) {
    const res = new Promise ((resolve, reject) => {
      hooks[i];
      resolve(hooks[i]);
    })
  }
}

runHooks([hook1, hook2, hook3], {}, (result) => {
  console.log('done', result)
})
/**
runHooks 函数接收一个数组 hooks，一个参数对象 params 和一个回调函数 cb。
runHooks 函数通过 index 变量来记录当前执行的 hook 的索引。
next 函数用于执行下一个 hook，如果还有未执行的 hook，则调用 hooks[index](params, next) 来执行下一个 hook，然后将 index 加 1。
如果所有的 hook 都执行完毕，则调用回调函数 cb，并将结果传递给回调函数。
在每个 hook 中，先输出对应的数字，然后通过 setTimeout 设置一个 1 秒的延迟，然后再执行 next 函数。
在第一个 hook 中，输出 1，然后经过 1 秒的延迟，输出 1-1，然后执行 next 函数。
在第二个 hook 中，输出 2，然后执行 next 函数，并传递 false 作为参数。
在第三个 hook 中，输出 3，然后执行 next 函数，并传递 false 作为参数。
所有的 hook 执行完毕后，调用回调函数 cb，并输出 done, false。
*/

/* 输出顺序：
1
1-1 // 1s之后
2
done, false
1-2
*/