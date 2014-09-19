本文的完整java代码在[Github Activiti Learn](https://github.com/chanjarster/activiti-learn)项目的``TimerEventTest.java``文件里。如何运行参考项目的``Readme``。

***

Timer Event用一句话来说就是定时器，在BPMN里有三种不同的类型：

1. Timer Start Event
2. Timer Boundary Event
3. Timer Intermediate Catching Event

## Timer Start Event

![Timer Start Event](http://www.chanjar.me/activiti/timer-start-event.png)

在这个例子中，我们使用timer start event来作为流程的开始，定为5秒钟后开始流程。在使用timer start event的时候需要注意以下几点：

1. subprocess不能用timer start event
2. timer start event在部署的时候就自动启动了，不需要``runtimeService.startProcessInstanceByXXX``
3. 如果部署了一个新版本升级了，那么原先的定时器就被删除了

```java
@Test
@Deployment(resources="me/chanjar/timer-start-event.bpmn")
public void timerStartEvent() throws InterruptedException {
  String processDefinitionKey = "timer-start-event";
  
  Thread.sleep(10 * 1000);
  // 完成一个任务
  Task task = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask1").singleResult();
  taskService.complete(task.getId());

  // 判断process instance已经结束
  assertEquals(0, runtimeService.createProcessInstanceQuery().processDefinitionKey(processDefinitionKey).count());
}
```

## Timer Boundary Event

![](http://www.chanjar.me/activiti/timer-boundary-event-cancel.png)

timer boundary event相当于在一个activity上设置了截止时间。这个例子的意思是当流程走到usertask1上的时候，如果在5秒钟内没有完成usertask1那么就会取消usertask1，并进入到usertask2上，完成usertask2才能结束流程相反，如果在5秒钟内完成了usertask1，那么流程就直接结束了。

下面分别举例了按时完成和不按时完成的代码。

### 没有按时完成

这个例子人为制造了超时，没有按时完成usertask1，然后就如图所说，需要执行usertask2

```java
@Test
@Deployment(resources="me/chanjar/timer-boundary-event-cancel.bpmn")
public void timerBoundaryEventTimeoutAndCancelActivity() throws InterruptedException {
  String processDefinitionKey = "timer-boundary-event-cancel";
  runtimeService.startProcessInstanceByKey(processDefinitionKey);
  
  Thread.sleep(10 * 1000);
  // 完成一个任务
  Task task1 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask1").singleResult();
  assertNull(task1);
  
  Task task2 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask2").singleResult();
  taskService.complete(task2.getId());
  
  // 判断process instance已经结束
  assertEquals(0, runtimeService.createProcessInstanceQuery().processDefinitionKey(processDefinitionKey).count());
}
```

### 按时完成

在这个例子里，按时完成了usertask1，这样也就不会有usertask2了。

```java
@Test
@Deployment(resources="me/chanjar/timer-boundary-event-cancel.bpmn")
public void timerBoundaryEventFinishOnTimeAndCancelActivity() throws InterruptedException {
  String processDefinitionKey = "timer-boundary-event-cancel";
  runtimeService.startProcessInstanceByKey(processDefinitionKey);
  
  // 完成一个任务
  Task task1 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask1").singleResult();
  taskService.complete(task1.getId());

  Task task2 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask2").singleResult();
  assertNull(task2);
  
  // 判断process instance已经结束
  assertEquals(0, runtimeService.createProcessInstanceQuery().processDefinitionKey(processDefinitionKey).count());
}
```

## Timer Intermediate Catching Event

![](http://www.chanjar.me/activiti/timer-intermediate-catch-event.png)

timer intermediate catching event相当于在流程里添加了一个定时器，所有流程走到这里的时候都会停止，直到时间到了为止，才会接着走下一步。这个例子里定义的是5秒钟。

```java
@Test
@Deployment(resources="me/chanjar/timer-intermediate-catch-event.bpmn")
public void timerIntermediateCatchEvent() throws InterruptedException {
  String processDefinitionKey = "timer-intermediate-catch-event";
  runtimeService.startProcessInstanceByKey(processDefinitionKey);
  
  // 完成一个任务
  Task task1 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask1").singleResult();
  assertNull(task1);
  
  Thread.sleep(10 * 1000);
  task1 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask1").singleResult();
  assertNotNull(task1);
  taskService.complete(task1.getId());

  // 判断process instance已经结束
  assertEquals(0, runtimeService.createProcessInstanceQuery().processDefinitionKey(processDefinitionKey).count());
}
```

## 不取消当前Activity的用法

![](http://www.chanjar.me/activiti/timer-boundary-event-not-cancel.png)

timer boundary event在触发时间事件的时候默认是会取消当前的activity的，但是可以通过把cancel activity设置为false来改变这个行为。

如此一来，这个例子的意思就变成了如果在规定时间内没有完成任务，那么就会产生一条新的任务需要完成，原来的任务还在，当然，时间还是5秒。

### 没有按时完成

```java
@Test
@Deployment(resources="me/chanjar/timer-boundary-event-not-cancel.bpmn")
public void timerBoundaryEventTimeoutAndNotCancelActivity() throws InterruptedException {
  String processDefinitionKey = "timer-boundary-event-not-cancel";
  runtimeService.startProcessInstanceByKey(processDefinitionKey);
  
  Thread.sleep(10 * 1000);
  // 完成一个任务
  Task task1 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask1").singleResult();
  assertNotNull(task1);
  taskService.complete(task1.getId());

  Task task2 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask2").singleResult();
  taskService.complete(task2.getId());
  
  // 判断process instance已经结束
  assertEquals(0, runtimeService.createProcessInstanceQuery().processDefinitionKey(processDefinitionKey).count());
 
}
```

### 按时完成
 
```java
@Test
@Deployment(resources="me/chanjar/timer-boundary-event-not-cancel.bpmn")
public void timerBoundaryEventFinishOnTimeAndNotCancel() throws InterruptedException {
  String processDefinitionKey = "timer-boundary-event-not-cancel";
  runtimeService.startProcessInstanceByKey(processDefinitionKey);
  
  // 完成一个任务
  Task task1 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask1").singleResult();
  taskService.complete(task1.getId());

  Task task2 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask2").singleResult();
  assertNull(task2);
  
  // 判断process instance已经结束
  assertEquals(0, runtimeService.createProcessInstanceQuery().processDefinitionKey(processDefinitionKey).count());
 
}
```

## 参考文档

 * [Activiti User Guide - Timer Event Definitions](http://www.activiti.org/userguide/index.html#timerEventDefinitions)
 * [Activiti User Guide - Timer Start Event](http://www.activiti.org/userguide/index.html#bpmnTimerStartEvent)
 * [Activiti User Guide - Timer Boundary Event](http://www.activiti.org/userguide/index.html#bpmnTimerBoundaryEvent)
 * [Activiti User Guide - Timer Intermediate Catching Event](http://www.activiti.org/userguide/index.html#bpmnTimerIntermediateEvent)