/**
 * *************************useMemo，useCallBack，memo，useEffect，useLayoutEffect ******************
 */
/**
 * useMemo用于缓存函数返回的值，如果依赖项没变化，则返回之前缓存的值；变化或者依赖项为空，则会一直更新
 * 既可以优化当前组件，也可以优化子组件。
 * 优化当前组件一般是计算值的更新，子组件是UseMemo根据依赖项返回子组件。
 * 
 * React.useMemo((count) => {
 * return count + 1;}, [count])
 */

/**
 * useCallBack缓存函数体
 * 使用场景：作为memo高阶函数包裹的组件的props，如果useCallBack的函数体不变，则子组件不会更新，
 * 作为useEffect的依赖项，如请求数据，每次都是返回一个新的函数，如果将其用useCallBack包裹，当useCallBack函数更新时，useEffect里的函数才更新
 */

/**
 * memo
 * 高阶组件，将原组件包裹，如果属性没有更新，则不会触发渲染，接收第二个参数，根据配置的属性来判断是否更新
 * React.memo(Component, props)
 */

/**
 * useEffect  不严格等价于componentDidMount,componentDidUpdate, componentWillUnmount
 * useLayoutEffect 等价于componentDidMount,componentDidUpdate, componentWillUnmount
 * 原因：
 *    reactdom在commitWork时，已经更新了真实DOM节点。但是由于js和渲染进程互斥，没有触发立即渲染。在commit这之后，
 * 立刻执行了useLayoutEffect、componentDidMount、componentDidUpdate方法
 * 当所有的节点都commit完之后，才会停止执行js，然后执行渲染
 * 渲染完毕之后，react才执行useEffect。
 * 因此，useEffect是异步执行的，而useLayoutEffect是同步执行的，会阻塞渲染。对于修改dom的操作，使用useLayoutEffect更好，不会触发二次渲染
 */

/** ********************event loop宏任务&微任务 *************************** /
/**
 * 浏览器事件循环是1个宏任务+多个微任务，而node11之前是多个宏任务+多个微任务，node11之后和浏览器趋同，都是一个宏任务之后执行多个微任务
 * 微任务优先级比宏任务高，微任务nextTick优先级最高，宏任务 setTimeOut > setTimeImmediate
 */

/** ********************** mobx更新原理 *************************** /
/**对于不同的数据类型会调用不同的处理函数做数据劫持，劫持方法默认是proxy，用户可配置为defineProperty。
 * 观察者和被观察者都有彼此的引用，使用get会进行依赖收集，会触发更新。action装饰器是批处理过程，中间的get操作不会触发依赖收集
 */


// ************************** redux ********************** /
 /** redux是一个大的store管理所有状态，数据是单向流的。只能通过action触发state更新，reducer通过action.type判断是更新的哪个state属性，然后返回新的state值
 * action只能是一个对象，没办法处理副作用，需使用中间件扩展action的能力，因此衍生出了很多中间件
 */

// useCallback + useMemo等hooks不是一定能解决性能问题的，他们是闭包实现会占用内存。应考虑实际场景

// ***************************** setState & useState & useReducer对比  &=************************ //
/**
 * 1、setState & useState
 *  1）setState只能用于class组件，一个类的state定义不能重复，18 之前对react生命周期的事件会使用isBatchUpdate进行批处理更新（异步）；
 *  18开始，由于使用fiber链表存储数据，使得更新可中断，因此即使是原生事件也是可以异步更新的。
 *  setState更新的值和当前相同也会触发重新渲染，只有用了shouldComponentUpdate（浅比较）进行比较才会中断渲染；
 *  setState会对值进行浅合并Object.asign({}, preState, partialState)
 * 2）useState可声明多个，不会进行浅合并而是直接覆盖；在更新时会通过Object.is(eagerState, currentState)进行比较，
 * 如果值相同则不进行合并。
 * 此外，二者存储结构不同
 * 
 * 2、useState & useReducer
 *  useState就是一个内置了reducer函数的useReducer。二者只是在更新时调用的reducer函数不同。
 *  当管理的state太多或者结构太复杂时，可使用useReducer。代码可读性更高
 */
// ***************************  hooks使用场景   ************************** //
1、如果传给子组件的props是个函数(useMemo 向子组件传递 引用类型 属性)，那么父组件的渲染可能导致子组件的渲染。解决这个需要useCallback + memo
2、useMemo useCallback 需要作为其他 hooks 的依赖
3、需要进行大量或者复杂运算时，为了提高性能，可以使用 useMemo 进行数据缓存，节约计算成本: 如需要展示计算合sum，那么可以根据依赖的datasource值变更了再触发从新计算和渲染。
function Count () {
  const [count, setCount] = React.useState(0);
  const [name, setName] = React.useState('fruit');
  const changeCount = React.useCallback( () => {
    setCount(count + 1)
  }, [count])
  const changeName = () => {
    setName(name + 1)
  }

  return (
    <div>
      <div>Count is {count}</div>
       <div>Name is {name}</div>
      <br/>
      <div>
        <button onClick={changeName}>Change Name</button>
        <Child changeCount={changeCount} />
      </div>
    </div>
  )
}

const Child = React.memo(({changeCount}) => {
  console.log('Child render')
  return <div>
    <button onClick={changeCount}>Increment Count</button>
  </div>
})

// **************************** 自定义hooks  ************************ //
/** 请求hooks封装 */
import { useEffect, useState, useCallback } from 'react';

const useRequest = (requestFunc: Function) => {
  const [loading, setLoading] = useState(false);
  const [result, setResult] = useState(undefined);
  const [error, setError] = useState('');
  // 请求数据方法
  const getValue = useCallback(async () => {
    setLoading(true);
    try {
      const res = await requestFunc();
      setResult(res);
      setLoading(false);
    } catch (eror) {
      setError(error);
      setLoading(false);
    }
  }, [requestFunc])
  useEffect(() => {
    getValue();
  }, [getValue]);
  return {loading, result, error}
}
export default useRequest

export const useScroll = () => {
  const [position, setPosition] = useState(document.body.scrollTop);
  useEffect(() => {
    const handler = () => {
      setPosition(document.body.scrollTop);
    };
    window.addEventListener('scroll', handler);
    return () => (
      window.removeEventListener('scroll', handler)
    )
  }, [position]);
  return {position};
};
export const ScrollTop = () => {
  const { position } = useScroll();
  const goTop = useCallback(() => {
      document.body.scrollTop = 0
  }, [])
  console.log(position, 'position')
  // y会根据scroll动态改变
  if ( position > 5 ) {
      return (
          <button onClick={goTop}>
              Back to Top
          </button>
      )
  }
  return null
}

// **************************  自己实现useState ************************ //
import * as React from 'react';
import { render } from 'react-dom';
let state;
let curr = 0; // 游标
let memoizedState = []; // 存放每个变量的值
const useState = (initialValue: any) => {
  memoizedState[curr] = memoizedState[curr] || initialValue;
  const memoizedStateCurr = curr;
  function dispatch(newState: any) {
    console.log(newState, 'state');
    memoizedState[memoizedStateCurr] = typeof newState === 'function' ? newState() : newState;
      render(<App />, document.body);
      curr = 0;
  }
  return [memoizedState[curr++], dispatch];
}
const App: React.FC = () => {
  const [count, setCount] = useState(0)
  const [name, setName] = useState('airing')
  const [age, setAge] = useState(18)

  return (
      <>
          <p>You clicked {count} times</p>
          <p>Your age is {age}</p>
          <p>Your name is {name}</p>
          <button onClick={() => {
              setCount(count + 1)
              setAge(age + 1)
          }}>
              Click me
          </button>
      </>
  )
}

export default App