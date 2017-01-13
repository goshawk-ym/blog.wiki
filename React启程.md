初学React，不免又是网上到处搜索资料，推荐下阮一峰的[React 入门实例教程](http://www.ruanyifeng.com/blog/2015/03/react.html)  比较喜欢阮同学的博客，内容比较全面，成体系。  

### 特点:

1. JSX通过编译技术，实现了js和html的混合编程，比较之前的js中拼接字符串，写法上要简洁优美的多。

2. 通过state的属性变化来处理所有的UI层更新，避免直接操作dom，在处理UI变化时更简单。

3. 通过render统一渲染，虚拟DOM封装了所有的dom操作，为跨平台提供了架构上的支撑，dom diff只渲染变动的部分，性能提升很大，适合复杂的dom场景，例如单页应用。


### 问题:

1. 不同的组件之间如何通信，例如发布订阅的观察者模式怎么实现  http://www.tuicool.com/articles/AzQzEbq

2. 自定义事件如何使用 例如拖动事件onDrag  onDrop


### 才坑:
1. 在解决react组件之间通信时使用了 原生js的dispatchevent方式，测试时发现在IE中，这种触发事件的方式不能重复触发，最后放弃了，使用富组件给子组件传属性或callback函数的方式来代替
