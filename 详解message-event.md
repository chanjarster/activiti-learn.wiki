本文的完整java代码在[Github Activiti Learn](https://github.com/chanjarster/activiti-learn)项目的``MessageEventTest.java``文件里。如何运行参考项目的``Readme``。

***

message和signal一样是传播的，但是只能有一个subscriber，这个和JMS里的消息机制类似。message在Activiti里只是一种和外部系统连接的手段，因此需要开发人员在java代码里自行发送message给相应的process。

Message Event就是捕获到Signal的事件，在BPMN里有三种不同的类型：

1. Message Start Event
2. Message Boundary Event
3. Message Intermediate Catching Event

## Message Start Event

![](http://www.chanjar.me/activiti/message-start-event.png)

在这个例子里，process instance的启动不应该使用``runtimeService.startProcessInstanceByKey``而应该使用``runtimeService.startProcessInstanceByMessage``。理由很简单，因为流程是靠message触发的。

```java
@Test
@Deployment(resources = "me/chanjar/message-start-event.bpmn")
public void messageStartEvent() {
  String processDefinitionKey = "message-start-event";
  runtimeService.startProcessInstanceByMessage("msg");
  
  // 完成一个任务
  Task task1 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask1").singleResult();
  taskService.complete(task1.getId());
  
  // 判断process instance已经结束
  assertEquals(0, runtimeService.createProcessInstanceQuery().processDefinitionKey(processDefinitionKey).count());
}
```

## 不能有重复的Message Start Event之跨Process Definition

流程定义一：

![](http://www.chanjar.me/activiti/message-start-event.png)

流程定义二：

![](http://www.chanjar.me/activiti/message-start-event-2.png)

我们有两个流程定义，虽然他们看上去一模一样，但是process definition key是不一样的。Activiti在deploy的时候如果发现有多于一个process definition的message start event监听相同的message，就会抛出异常``ActivitiException``。

```java
@Test(expected=ActivitiException.class)
public void duplicateMessageStartEventCrossProcessDefinitions() {
  repositoryService
    .createDeployment()
    .addClasspathResource("me/chanjar/message-start-event.bpmn")
    .addClasspathResource("me/chanjar/message-start-event-2.bpmn")
    .deploy();
}
```

## 不能有重复的Message Start Event之同一个Process Definition

![](http://www.chanjar.me/activiti/message-start-event-duplicate.png)

在同一个process definition里，也不能有多于一个message start event监听同一个msg。

```java
@Test(expected=ActivitiException.class)
public void duplicateMessageStartEventInSameProcessDefinition() {
  repositoryService
  .createDeployment()
  .addClasspathResource("me/chanjar/message-start-event-3.bpmn")
  .deploy();
}
```

## Message Intermediate Event Catch

![](http://www.chanjar.me/activiti/message-intermediate-event-catch.png)

在这个例子里，我们使用intermediate message catch event，并在java代码里给每一个process instance发送消息。这是因为 “message只能有一个接受者”。

```java
@Test
@Deployment(resources="me/chanjar/message-intermediate-event-catch.bpmn")
public void messageIntermediateCatch() {
  String processDefinitionKey = "message-intermediate-event-catch";
  runtimeService.startProcessInstanceByKey(processDefinitionKey);
  runtimeService.startProcessInstanceByKey(processDefinitionKey);

  assertEquals(2, runtimeService.createProcessInstanceQuery().processDefinitionKey(processDefinitionKey).count());

  sendMessage(processDefinitionKey);
  
  // 判断process instance已经结束
  assertEquals(0, runtimeService.createProcessInstanceQuery().processDefinitionKey(processDefinitionKey).count());
}

private void sendMessage(String processDefinitionKey) {
  List<Execution> executions = runtimeService
      .createExecutionQuery()
      .processDefinitionKey(processDefinitionKey)
      .messageEventSubscriptionName("msg") // 监听msg message的东西，在本例里是一个intermediate message catch event
      .list();
  for(Execution execution : executions) {
    runtimeService.messageEventReceived("msg", execution.getId());
  }
  
}
```

## Message Boundary Catch Event

![](http://www.chanjar.me/activiti/message-boundary-catch.png)


这个例子用来说明在某个User Task的时候抛出message，message必须严格匹配。和signal一样，也有cancle activity的配置（默认为true），这里就不做赘述了。

```java
@Test
@Deployment(resources="me/chanjar/message-boundary-catch.bpmn")
public void messageBoundaryCatch() {
  String processDefinitionKey = "message-boundary-catch";
  runtimeService.startProcessInstanceByKey(processDefinitionKey);
  
  // 只有当当前execution在usertask1的时候才能够发送消息，否则是没用的。
  sendMessage(processDefinitionKey);
  
  Task task1 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask1").singleResult();
  assertNull(task1);
  
  Task task2 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask2").singleResult();
  taskService.complete(task2.getId());
  
  // 判断process instance已经结束
  assertEquals(0, runtimeService.createProcessInstanceQuery().processDefinitionKey(processDefinitionKey).count());
}
```

## 参考文档

 * [Activiti User Guide - Message Event Definitions](http://www.activiti.org/userguide/index.html#bpmnMessageEventDefinition)
 * [Activiti User Guide - Message Start Event](http://www.activiti.org/userguide/index.html#bpmnMessageStartEvent)
 * [Activiti User Guide - Message Boundary Event](http://www.activiti.org/userguide/index.html#bpmnBoundaryMessageEvent)
 * [Activiti User Guide - Message Intermediate Catching Event](http://www.activiti.org/userguide/index.html#bpmnIntermediateMessageEvent)