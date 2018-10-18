**ReactElement** 构建真实DOM的雏形，即所谓的[Virtual Dom]中的基本单元(https://reactjs.org/docs/faq-internals.html)先看一下基本的属性：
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

**ReactComponent** 由ReactElement组成的携带状态与方法的集合体，该方法接受三个参数(props, context, updater)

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

```
ReactDom.render(===ReactMount.render)
  --ReactMount._renderSubertreeIntoContainer //render前先做一些判断，包装一个新的ReactElement(TopLevel顶级的virtualDom)
    --ReactMount._renderNewRootComponent  // render组件到真实Dom，同时也做了一部分其他工作
      --instantiateReactComponent // 将之前的TopLevel ReactElement传入 根据type字段去渲染三种类型的组件:Empty|Host|Composite
        --ReactCompositeComponentWrapper // wrapper容器调用ReactCompositeComponent.constructor
      --ReactUpdates.batchedUpdates //传入batchedMountComponentIntoNode函数作为后续的callback
        --batchingStrategy.batchedUpdates //承接上面传入的函数作为cb
          --callback(arguments) //alreadyBatching为true时执行cb
          --transaction.peform(cb, arguments) // 否则进入transaction
            --perform // run initalial then run callback then run close 
            
            --batchedMountComponentIntoNode
              --transaction.perform // ReactReconclileTransaction 客户端的transaction 传入mountComponentIntoNode
                --mountComponentIntoNode //渲染markup，然后执行insert into dom操作
                  --ReactReconciler.mountComponent // 返回markup
                    --inernalInstance.mountComponent // 根据instantiateReactComponent生成的instance来构造markup
                      --_constructComponent // new Component 此处component是ReactElement.type 
                      --performInitialMount // 传入renderedElment也就是上一步的inst 附带其他实例属性
                        --_renderValidatedComponent // 生成renderedElement
                        --_instantiateReactComponent // 根据renderedElement生成child
                        --ReactReconciler.mountComponent // 传入child递归执行 
                  --ReactMount._mountImageIntoNode
            
```


instantiateReactComponent 方法接收ReactNode作为参数，这里是ReactElement产生的对象
