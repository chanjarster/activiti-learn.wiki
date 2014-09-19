本文的完整java代码在[Github Activiti Learn](https://github.com/chanjarster/activiti-learn)项目的``SignalEventTest.java``文件里。如何运行参考项目的``Readme``。

***

Signal有以下几个特点：

1. Signal是会广播到所有process instance的
2. Signal throw的时候不会中断正在执行的流程

Signal Event就是捕获到Signal的事件，在BPMN里有四种不同的类型：

1. Signal Start Event
2. Signal Boundary Event
3. Signal Intermediate Catching Event
4. Signal Intermediate Throwing Event

## signal intermediate catching event

![](http://www.chanjar.me/activiti/signal-intermediate-catch.png)

在这个例子里，当流程进入到intermediate signal catch event的时候会停在那里，直到它所期望的signal被它捕获。

```java
@Test
@Deployment(resources="me/chanjar/signal-intermediate-catch.bpmn")
public void signalIntermediateCatch() {
  String processDefinitionKey = "signal-intermediate-catch";
  runtimeService.startProcessInstanceByKey(processDefinitionKey);
  
  // 完成一个任务
  Task task1 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask1").singleResult();
  taskService.complete(task1.getId());
  
  sendSignal(processDefinitionKey);
  
  Task task2 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask2").singleResult();
  taskService.complete(task2.getId());
  
  // 判断process instance已经结束
  assertEquals(0, runtimeService.createProcessInstanceQuery().processDefinitionKey(processDefinitionKey).count());
}

/**
 * 给特定的process definition的所有process instance发送signal
 */
private void sendSignal(String processDefinitionKey) {
  List<Execution> executions = runtimeService
      .createExecutionQuery()
      .processDefinitionKey(processDefinitionKey)
      .signalEventSubscriptionName("def")   // 监听def signal的东西，在本例里是一个intermediate signal catch event
      .list();
  for(Execution execution : executions) {
    runtimeService.signalEventReceived("def", execution.getId());
  }
}

```

## signal intermediate catching event例2

![](http://www.chanjar.me/activiti/signal-intermediate-catch-2.png)

在这个例子里，我们使用intermediate signal throw event抛出一个signal，然后让一个intermediate signal catch event来捕获，需要注意的是，在signal throw前流程必须走到了intermediate signal catch event上，否则signal是捕获不到的。为了保证这一点，我们在intermediate signal throw event前添加了一个定时器，保证signal throw的时候，流程肯定已经在intermediate signal catch event上了。

值得注意的是，当signal被抛出的时候，我们就立即能够获得usertask3了，这也就说明signal的抛出不会打断流程的进程。

```java
@Test
@Deployment(resources="me/chanjar/signal-intermediate-catch-2.bpmn")
public void signalIntermediateCatch2() throws InterruptedException {
  String processDefinitionKey = "signal-intermediate-catch-2";
  runtimeService.startProcessInstanceByKey(processDefinitionKey);
  // 完成一个任务
  Task task1 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask1").singleResult();
  taskService.complete(task1.getId());
  
  Thread.sleep(10 * 1000);
  Task task2 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask2").singleResult();
  taskService.complete(task2.getId());
  
  Task task3 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask3").singleResult();
  taskService.complete(task3.getId());
  
  // 判断process instance已经结束
  assertEquals(0, runtimeService.createProcessInstanceQuery().processDefinitionKey(processDefinitionKey).count());
}
```

## 错误使用signal intermediate catching event的例子

![](http://www.chanjar.me/activiti/signal-intermediate-catch-bad.png)

这是一个错误的使用intermediate signal catch event的例子。正如前面所讲，throw signal的时机不能在signal catch event之前，否则就会catch不到。

```java
@Test
@Deployment(resources="me/chanjar/signal-intermediate-catch-bad.bpmn")
public void signalIntermediateCatchBad() throws InterruptedException {
  String processDefinitionKey = "signal-intermediate-catch-bad";
  runtimeService.startProcessInstanceByKey(processDefinitionKey);
  // 完成一个任务
  Task task1 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask1").singleResult();
  taskService.complete(task1.getId());
  
  // 没有catch到signal，所以不会有task2
  Task task2 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask2").singleResult();
  assertNull(task2);
  
}
```

## signal boundary event

![](http://www.chanjar.me/activiti/signal-boundary-catch.png)

在这个例子里，我们在sub process里抛出signal，然后被signal boundary event捕获。

需要注意的是，signal必须严格匹配，如果不匹配那么就catch不到，然后就会抛出异常。

```java
@Test
@Deployment(resources="me/chanjar/signal-boundary-catch.bpmn")
public void signalBoundaryCatch() {
  String processDefinitionKey = "signal-boundary-catch";
  runtimeService.startProcessInstanceByKey(processDefinitionKey);
  
  Task task1 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask1").singleResult();
  taskService.complete(task1.getId());
  
  Task task2 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask2").singleResult();
  taskService.complete(task2.getId());
  
  // 判断process instance已经结束
  assertEquals(0, runtimeService.createProcessInstanceQuery().processDefinitionKey(processDefinitionKey).count());
}
```

## signal boundary event捕获来自外部的signal

![](http://www.chanjar.me/activiti/signal-boundary-catch-from-outside.png)

这个例子用来证明signal boundary catch event不仅会捕获来自其所挂载的Activit的signal
也捕获全局的signal（不论是来自于其他process instance，还是来自于java）。

注意，这个例子说明signal boundary catch event不仅能够挂在sub process上，也能够挂在其他activity上，你可以在Acitviti Designer里试试。

```java
@Test
@Deployment(resources="me/chanjar/signal-boundary-catch-from-outside.bpmn")
public void signalBoundaryCatchFromOutside() {
  String processDefinitionKey = "signal-boundary-catch-from-outside";
  runtimeService.startProcessInstanceByKey(processDefinitionKey);

  // 给所有的process instance发送信号
  // 不能在task1完成后调用，因为这个时候execution并不在捕获信息的activity上
  sendSignalToAll();

  Task task1 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask1").singleResult();
  assertNull(task1);
  
  Task task2 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask2").singleResult();
  taskService.complete(task2.getId());
  
  // 判断process instance已经结束
  assertEquals(0, runtimeService.createProcessInstanceQuery().processDefinitionKey(processDefinitionKey).count());
}

private void sendSignalToAll() {
  runtimeService.signalEventReceived("def");
}

```

## singal boundary event捕获来自外部的signal，但是不打断activity

![](http://www.chanjar.me/activiti/signal-boundary-catch-from-outside-not-cancel.png)

和前面的例子差不多，但是在捕获到signal的时候，不会取消task1，在signal event上设置cancel activity为false（默认true）。这样的话，在捕获到signal的时候，就会产生一条usertask2，而usertask1也还存在。

```java
@Test
@Deployment(resources="me/chanjar/signal-boundary-catch-from-outside-not-cancel.bpmn")
public void signalBoundaryCatchFromOutsideAndNotCancelActivity() {
  String processDefinitionKey = "signal-boundary-catch-from-outside-not-cancel";
  runtimeService.startProcessInstanceByKey(processDefinitionKey);

  // 给所有的process instance发送信号
  // 不能在task1完成后调用，因为这个时候execution并不在捕获信息的activity上
  sendSignalToAll();

  Task task1 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask1").singleResult();
  assertNotNull(task1);
  taskService.complete(task1.getId());

  Task task2 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask2").singleResult();
  taskService.complete(task2.getId());
  
  // 判断process instance已经结束
  assertEquals(0, runtimeService.createProcessInstanceQuery().processDefinitionKey(processDefinitionKey).count());
}
```

## 证明signal是传播到所有process instance的例子

![](http://www.chanjar.me/activiti/signal-intermediate-propagate.png)

本例子用来说明signal是会传播到所有的process instance的，只要收到sigal，process instance就会马上结束。

```java
@Test
@Deployment(resources="me/chanjar/signal-intermediate-propagate.bpmn")
public void signalIntermediateCatchPropagate() {
  String processDefinitionKey = "signal-intermediate-propagate";
  // 建立两个process instance
  runtimeService.startProcessInstanceByKey(processDefinitionKey);
  runtimeService.startProcessInstanceByKey(processDefinitionKey);

  // 此时两个process instance都还没有结束
  assertEquals(2, runtimeService.createProcessInstanceQuery().processDefinitionKey(processDefinitionKey).count());

  sendSignalToAll();
  
  // 判断process instance已经结束
  assertEquals(0, runtimeService.createProcessInstanceQuery().processDefinitionKey(processDefinitionKey).count());
}
```

## 参考文档

 * [Activiti User Guide - Signal Event Definitions](http://www.activiti.org/userguide/index.html#bpmnSignalEventDefinition)
 * [Activiti User Guide - Signal Start Event](http://www.activiti.org/userguide/index.html#bpmnSignalStartEvent)
 * [Activiti User Guide - Signal Boundary Event](http://www.activiti.org/userguide/index.html#bpmnBoundarySignalEvent)
 * [Activiti User Guide - Signal Intermediate Catching Event](http://www.activiti.org/userguide/index.html#bpmnIntermediateSignalEvent)
 * [Activiti User Guide - Signal Intermediate Throwing Event](http://www.activiti.org/userguide/index.html#bpmnIntermediateThrowSignalEvent)