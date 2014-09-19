本文的完整java代码在[Github Activiti Learn](https://github.com/chanjarster/activiti-learn)项目的``TimerEventLazyTest.java``文件里。如何运行参考项目的``Readme``。

***

在前面我们已经讲解过什么是timer event，并且也提供了一些例子。但是这些例子里，我们都是在定义流程的时候就确定了时间参数。

在复杂的业务系统里，我们往往需要在流程开始运行后才能确定时间参数，所以本文通过几个例子来说明如何做到这一点。

## Timer Start Event

![Timer Start Event Lazy](http://www.chanjar.me/activiti/timer-start-event.png)

在这个例子里，我们给timer start event设置的时间参数是``${duration}``，但很可惜的是，我们在部署的时候就失败了，因为我们没有办法在部署的时候给``duration``变量赋值。

```java
@Test(expected=org.activiti.engine.ActivitiException.class)
public void timerStartEvent() throws InterruptedException {
  repositoryService.createDeployment().addClasspathResource("me/chanjar/timer-start-event-lazy.bpmn").deploy();
}
```

## Timer Intermediate Catching Event

![](http://www.chanjar.me/activiti/timer-intermediate-catch-event.png)

这个例子里，我们在启动流程的时候设置了``duration``变量的值。

```java
@Test
@Deployment(resources="me/chanjar/timer-intermediate-catch-event-lazy.bpmn")
public void timerIntermediateCatchEvent() throws InterruptedException {
  String processDefinitionKey = "timer-intermediate-catch-event-lazy";
  Map<String, Object> variables = new HashMap<String, Object>();
  variables.put("duration", "P0Y0M0DT0H0M5S");
  runtimeService.startProcessInstanceByKey(processDefinitionKey, variables);
  
  Thread.sleep(10 * 1000);
  // 完成一个任务
  Task task = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask1").singleResult();
  taskService.complete(task.getId());

  // 判断process instance已经结束
  assertEquals(0, runtimeService.createProcessInstanceQuery().processDefinitionKey(processDefinitionKey).count());
}
```
## Timer Intermediate Catching Event 另一个例子

![](http://www.chanjar.me/activiti/timer-intermediate-catch-event-lazy-2.png)

这个例子里，我们在完成usertask1的时候在设定``duration``的值。

需要注意的是，无论何时给变量值，必须要在流程走到那个Activity之前设置，否则流程引擎就会报错。

```java
@Test
@Deployment(resources="me/chanjar/timer-intermediate-catch-event-lazy-2.bpmn")
public void timerIntermediateCatchEvent2() throws InterruptedException {
  String processDefinitionKey = "timer-intermediate-catch-event-lazy-2";
  runtimeService.startProcessInstanceByKey(processDefinitionKey);
  
  Map<String, Object> variables = new HashMap<String, Object>();
  variables.put("duration", "P0Y0M0DT0H0M5S");
  
  Task task1 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask1").singleResult();
  taskService.complete(task1.getId(), variables);
  
  Thread.sleep(10 * 1000);
  // 完成一个任务
  Task task2 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask2").singleResult();
  taskService.complete(task2.getId());

  // 判断process instance已经结束
  assertEquals(0, runtimeService.createProcessInstanceQuery().processDefinitionKey(processDefinitionKey).count());
}
```