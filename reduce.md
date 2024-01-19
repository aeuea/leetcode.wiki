/** 计算精度问题 */
// toFixed，toPrecision， round都有精度问题：将number转为string，然后模拟计算过程，判断是否进位解决精度问题
// 数组扁平化
// 数组去重
// 反转字符串
// 统计个数
// 动态规划问题： 排列组合
// 递归问题：计算当前节点子节点个数
/**
 * reduce(callBackFn, initialValue):
 * callBackFn(iterator, currValue, index, array):一共四个参数，
 *  第一个参数是一个回调函数迭代器,当前计算计算结果返回后，作为下一次的输入。
 *  第二个参数是当前迭代值。
 *  第三个参数是当前迭代位置。
 *  第四个参数是原数组
 * initialValue如果不传，则是数组的第一个元素。
 */
var flatten = (arr) => {
  return arr.reduce((pre, curr) => {
    return pre.concat(Array.isArray(curr) ? flatten(curr) : curr);
  }, []);
};
// flatten([1, 2, [3, [4, 5, [6]]]]);

/** 计算当前节点的子节点个数 */
var countChildren = (i) => {
  if (!i.children) {
    return 0;
  }
  return i.children.reduce((pre, curr) => {
    return pre + countChildren(curr);
  }, i.children.length);
};
a = [
  {
    v: 4442,
    b: "4342r243",
    children: [
      { v: 1, b: "n", children: [{ v: 133, b: "43n" }] },
      { v: 323, b: "444n", children: [{ v: 12323233, b: "4dddn", children: [
        {v: 12333323233, b: "4dd33dn"}
      ] }] }
  ],
  },
  { v: 2, b: "433" },
];
console.log(a.map(i => countChildren(i)));

/** 组合 */
const aa = [['m', 'n', 'v'], ['1', '2'], ['3', '4']]; // 有多少种组合
const flat = (arr) => arr.reduce((total, curr) => [...total, ...curr], []); // 将每次迭代得到的组合平铺
const foo = (arr) => arr.reduce((flatted, curr) => flat(flatted.map(i => curr.map(v => `${i + v}`))));
foo(aa);

// 排列
var aaa = (arr) => {
  let result = [];
  const dfs = (res, index, used) => {
    if (res.length === arr.length) {
      result.push([...res]);
      return;
    }
    for (let i = 0; i < arr.legnth; i++) {
      if (used[nums[i]]) continue;
      res.push(arr[i]);
      used[nums[i]] = true;
      dfs(res, index + 1, used);
      res.pop();
      used[nums[i]] = false;
    }
  }
  dfs([], 0, {});
  return result;
}
aaa([1, 2, 3])