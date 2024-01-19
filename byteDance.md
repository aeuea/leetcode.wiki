// ******** 数组转树形结构 ********** //
const arr = [
  {id: 1, name: '小李', pid: 0},
  {id: 2, name: '小张', pid: 1},
  {id: 3, name: '小王', pid: 1},
  {id: 4, name: '小刘', pid: 2},
  {id: 5, name: '小陈', pid: 0},
  {id: 6, name: '小辉', pid: 3},
]
var tranverseTree = (arr) => {
  // 先使用对象，key存储父节点id，value存储所有的子节点
  // 定义一个数组，遍历arr，如果！pid，则表明是第一层节点，则直接push进数组，如果是非第一层节点，则修改原数组中
  let obj = {};
  for (let i of arr) {
    if (obj.hasOwnProperty(i.pid)) {
      const v = obj[i.pid];
      obj[i.pid] = [...v, i];
    } else {
      obj[i.pid] = [i];
    }
  }
  let res = [];
  for (let i of arr) {
    if (!i.pid) { // 表明是第一层节点
      res.push({
        ...i,
        children: obj[i.id], // children存储的是一个引用对象，如果引用对象值更新，此处的children值也会更新
      })
    } else {
      i.chilren = obj[i.id]; // 因为是引用类型，则会自动到树形结构中去
    }
  }
  return res;
}

// *********** 版本号对比函数 ************** //
const v1 = '7.5.2.4', v2 = '7.5.3';
const comparition = (v1, v2) => {
// 关键点是前导0，字符串比较答案不对。使用parseInt比较大小，paseInt转字符串时会忽略前导0
// 0.001.1 vs 0.1.1
// 对于像1.1.0.0 和1.1.0大小一致，但是位数不一致，不好比较。对位数少的补0操作
  const arr1 = v1.split('.');
  const arr2 = v2.split('.');
  let i = 0;
  const len = arr1.length >= arr2.length ? arr1.length : arr2.length;
  while (i < len) {
    const a = arr1[i] ? parseInt(arr1[i]) : 0;
    const b = arr2[i] ? parseInt(arr2[i]) : 0;
    if (a < b) {
      return -1;
    } else if (a > b) {
      return 1;
    }
    i++;
  }
  return 0;
}

// ************ 实现isEqual函数，尽可能通用 ********** //
var isEqual = (a, b) => {
  // 1、判断a,b的类型，如果类型不同则不等
  // 2、如果是对象，先判断长度，长度相等再判断值是否相等
  // 3、如果是基本类型，直接判断值是否相等
  if (typeof a !== typeof b) {
    return false;
  }
  // 说明是基本数据类型
  if (typeof a !== 'object') {
    return a === b;
  }
  const aKeys = Object.keys(a);
  const bKeys = Object.keys(b);
  if (aKeys.length !== bKeys.length) {
    return false;
  }
  for (let i in a) {
    if (!isEqual(a[i], b[i])) {
      return false;
    }
  }
  return true;
}

// **************** 实现前端并发数控制 ************** // 
/**
 * 实现一个 taskpool类，其至少具有 add 方法和最大并发数 max，该 add 方法接收函数(返回值为 promise)，
 * 当当前执行的任务数小于设定值 max 时，立即执行，大于 max，则等待任务空闲时执行该任务
 */
// class taskPool {
//   // 思路：size存储最大并发数，pending添加任务，表示要执行的数量，running正在运行的数量
//   size: number;
//   pending: [];
//   running: number;
//   constructor(size: number) {
//     this.size = size;
//   }
//   // 取出任务，执行
//   cycleRun() {
//     const { api, resolve, reject } = this.pending.shift();
//     this.request(api).then(resolve, reject);
//   } 
//   request(api: string) {
//     if (this.running >= this.size) {
//       // 如果当前运行的数量大于最大数，则等待。因此pending存的必须是异步promise任务
//       return new Promise((resolve, reject) => {
//         this.pending.push({api, resolve, reject});
//       })
//     } else {
//       this.running++;
//       // 小于则将pending中的任务取出来执行
//       // const task = this.pending.shift(); // 该逻辑会被重复执行，因此得提取出来。
//       // 此处也应该返回一个异步任务，供外部处理，不然会直接执行得到结果
//       return new Promise((resolve, reject) => {
//         fetch(api).then(() => {
//           this.running--;
//           // 执行完该接口后，数量减一,再次重复上述逻辑
//           this.cycleRun();
//         })
//       })
//     }
//   }
// }

// ****************** 实现二叉树构造函数，插入二叉树（BST树），使得能实现先序、中序、后序遍历 *************** //

function BST() {
   this.root = null; // 根节点初始化为null
}
class Node {
  left;
  right;
  val;
  constructor(left, right, val) {
    this.left = left;
    this.right = right;
    this.val = val;
  }
}
BST.prototype.insertNode = function (value) {
  const node = new Node(null, null, value);
  if (!this.root) {
    this.root = node;
  } else {
    let curr = this.root;
    while (true) {
      if (value < curr.val) {
        if (!curr.left) {
          curr.left = node;
          break;
        } else {
          curr = curr.left;
        }
      } else {
        if (!curr.right) {
          curr.right = node;
          break;
        } else {
          curr = curr.right;
        }
      }
    }
  }
}
const a = new BST();
a.insertNode(1);
a.insertNode(2);
