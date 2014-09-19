本文的完整java代码在[Github Activiti Learn](https://github.com/chanjarster/activiti-learn)项目的``ErrorEventTest.java``文件里。如何运行参考项目的``Readme``。

***

Error Event在BPMN里有三种不同的类型：

1. Error Start Event
2. Error End Event
3. Error Boundary Event

## Error Start Event

![](http://www.chanjar.me/activiti/error-start-event.png)

先讲解一下这个例子：当完成usertask1后，进入error end event(error:abc)，随即这个error被event subprocess里的error start event(catch error:abc)捕获到，然后进入usertask2，当usertask2完成的时候，整个流程结束

1. error start event只能在event sub process里使用
2. error event 不能以数字开头
3. error event 只局限于当前process instance
4. error event 总是会打断整个流程

捕获error的规则：

1. 如果error start event没有指定error，那么就捕获所有error
2. 如果在整个process中没有定义过任何一个可能抛出的error（比如没有error end event，或者error end event没有设定error），那么也是捕获所有error
3. 如果以上两种情况都不是，那么就只捕获匹配的error

 
```java
@Test
@Deployment(resources="me/chanjar/error-start-event.bpmn")
public void errorStartEvent() throws InterruptedException {
  String processDefinitionKey = "error-start-event";
  runtimeService.startProcessInstanceByKey(processDefinitionKey);
  
  // 完成一个任务
  Task task1 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask1").singleResult();
  taskService.complete(task1.getId());

  // 完成一个任务
  Task task2 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask2").singleResult();
  taskService.complete(task2.getId());
  
  // 判断process instance已经结束
  assertEquals(0, runtimeService.createProcessInstanceQuery().processDefinitionKey(processDefinitionKey).count());
}
```
### error end event

在这个例子里使用了error end event，它的作用就是抛出error，需要注意的是在定义error的时候不能以数字开头。error end event抛出的error，可以被event sub process里的error start event捕获，也可以被error boundary event捕获到

如果我们在usertask2后面加上一个error end event，那么就会又进入到event sub process里。

### event sub process

这是一个特殊的子流程，只有当事件发生的时候才会被触发。详细请看[官方文档](http://www.activiti.org/userguide/index.html#bpmnEventSubprocess)。


## Error Boundary Event

![](http://www.chanjar.me/activiti/error-boundary-event.png)

这个例子里，event boundary event捕获sub process抛出的error。

error boundary event只能用在subprocess或者call activity上
捕获error的规则和前面所讲的一样。

```java
@Test
@Deployment(resources="me/chanjar/error-boundary-event.bpmn")
public void errorBoundaryEvent() throws InterruptedException {
  String processDefinitionKey = "error-boundary-event";
  runtimeService.startProcessInstanceByKey(processDefinitionKey);
  
  // 完成一个任务
  Task task1 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask1").singleResult();
  taskService.complete(task1.getId());

  // 完成一个任务
  Task task2 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask2").singleResult();
  taskService.complete(task2.getId());
  
  // 判断process instance已经结束
  assertEquals(0, runtimeService.createProcessInstanceQuery().processDefinitionKey(processDefinitionKey).count());
}
```

## 在java代码里抛出error

![](http://www.chanjar.me/activiti/error-boundary-event-throw-bpmn-error.png)

上面的例子里，我们在流程里就抛出了error，实际上也可以在java代码里抛出error。这个例子就是在java代码里抛出bpmn error，让error boundary event捕获

在这里我们使用了service task，对应的Java代码是``ThrowBPMNErrorTask``。

捕获规则和前两个有些区别：

1. 如果error boundary event没有指定error，那么就捕获所有java代码里抛出的任何error
2. 如果不是，那么指捕获匹配的error

</pre>

```java
public class ThrowBPMNErrorTask implements JavaDelegate {

  protected Logger logger = LoggerFactory.getLogger(this.getClass());
  
  @Override
  public void execute(DelegateExecution execution) throws Exception {
    logger.error("throw BPMN error");
    throw new BpmnError("abc");
  }

}
```

```java
@Test
@Deployment(resources="me/chanjar/error-boundary-event-throw-bpmn-error.bpmn")
public void throwBPMNErrors() {
  String processDefinitionKey = "error-boundary-event-throw-bpmn-error";
  runtimeService.startProcessInstanceByKey(processDefinitionKey);
  
  // 完成一个任务
  Task task2 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask2").singleResult();
  taskService.complete(task2.getId());
  
  // 判断process instance已经结束
  assertEquals(0, runtimeService.createProcessInstanceQuery().processDefinitionKey(processDefinitionKey).count());
}
```

## 参考文档

 * [Activiti User Guide - Error Event Definitions](http://www.activiti.org/userguide/index.html#bpmnErrorEventDefinition)
 * [Activiti User Guide - Error Start Event](http://www.activiti.org/userguide/index.html#bpmnErrorStartEvent)
 * [Activiti User Guide - Error End Event](http://www.activiti.org/userguide/index.html#bpmnErrorEndEvent)
 * [Activiti User Guide - Error Boundary Event](http://www.activiti.org/userguide/index.html#bpmnBoundaryErrorEvent)
