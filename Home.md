ReactElement 构建真实DOM的雏形，即所谓的[Virtual Dom]中的基本单元(https://reactjs.org/docs/faq-internals.html)先看一下基本的属性：
```
{
  $$typeof: any,
  type: any, // *****
  key: any,
  ref: any,
  props: any,
  _owner: ReactInstance,

  // __DEV__
  _store: {
    validated: boolean,
  },
  _self: ReactElement,
  _shadowChildren: any,
  _source: Source,
}
```
type 字段是一个关键字段，可以是string也可以是function，string一般是代码中render方法里写的html标签名，function则是代码中自定义的组件，如class App extends React.Component中App就是一个function

ReactComponent 由ReactElement组成的携带状态与方法的集合体，该方法接受三个参数(props, context, updater)

```
function ReactComponent(props, context, updater) {
  this.props = props;
  this.context = context;
  this.refs = emptyObject;
  // We initialize the default updater but the real one gets injected by the
  // renderer.
  this.updater = updater || ReactNoopUpdateQueue;
}
```
其中updater很重要，开发中最常用的setState就是调用updater.enqueueSetState实现batchingStrategy(批处理)更新，updater默认为ReactNoopComponent，真正inject是在render的时候，源码中是在ReactCompositeComponent对象的mountComponent里实例化Component后添加的，updater = updateQueue(===ReactUpdateQueue)


