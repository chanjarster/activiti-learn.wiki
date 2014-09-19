本文的完整java代码在[Github Activiti Learn](https://github.com/chanjarster/activiti-learn)项目的``GatewayTest.java``文件里。如何运行参考项目的``Readme``。

***

gateway也许是BPMN中最常见的组件之一，几乎只要稍带一点业务逻辑的流程都会有gateway，本文将分别例举5种类型的gateway来讲解它们在activiti中的作用。

## 没有gateway

先看下图：

![没有gateway](http://www.chanjar.me/activiti/gateway-none.png)

在这个例子中，usertask1后面直接跟着连个outgoing sequence flow，分别连接了usertask2和usertask3，只有当usertask2和usertask3都完成的时候整个process才算完成。

usertask2和usertask3的完成顺序是无所谓的，因为当usertask1完成的时候这两个task就同时存在了。

实际上这种用法并不合理，应该使用下面提到的parallel gateway来处理，关于这个问题的讨论可以看[Activiti论坛的这篇帖子](http://forums.activiti.org/comment/3900#comment-3900)。

相关java代码：

```java
@Test
@Deployment(resources="me/chanjar/gateway-none.bpmn")
public void gatewayNone() {
  String processDefinitionKey = "gateway-none";
  runtimeService.startProcessInstanceByKey(processDefinitionKey);
  // 完成一个任务
  Task usertask1 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask1").singleResult();
  taskService.complete(usertask1.getId());

  Task usertask2 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask2").singleResult();
  taskService.complete(usertask2.getId());

  Task usertask3 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask3").singleResult();
  taskService.complete(usertask3.getId());

  assertEquals(0, runtimeService.createProcessInstanceQuery().processDefinitionKey(processDefinitionKey).count());

}
```
## exclusive gateway

![exclusive gateway](http://www.chanjar.me/activiti/gateway-exclusive.png)

在这个例子里，usertask1后面跟了一个exclusive gateway，然后是2个usertask。

在Activiti的实现里exclusiave gateway只会选择conditon evaluate为true或者压根就没写condition的outgoing sequence flow去走，如果存在多条这样的sequence flow，那么就在这些sequence flow里选择xml里定义的第一条路径。

在这个例子里，我们没有给sequence flow写condition，因此两条sequence flow都可以走，只不过要看谁在xml里定义的更靠前一些了。

如果要看填写了condition的例子，可以看官方文档的[exclusive gateway部分](http://www.activiti.org/userguide/index.html#bpmnExclusiveGateway)

相关java代码：

```java
@Test
@Deployment(resources="me/chanjar/gateway-exclusive.bpmn")
public void exclusiveGateway() {
  String processDefinitionKey = "gateway-exclusive";
  runtimeService.startProcessInstanceByKey(processDefinitionKey);
  // 完成一个任务
  Task usertask1 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask1").singleResult();
  taskService.complete(usertask1.getId());

  Task usertask2 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask2").singleResult();
  if (usertask2 != null) {
    taskService.complete(usertask2.getId());
  }

  Task usertask3 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask3").singleResult();
  if (usertask3 != null) {
    taskService.complete(usertask3.getId());
  }

  assertEquals(0, runtimeService.createProcessInstanceQuery().processDefinitionKey(processDefinitionKey).count());

}
```
## parallel gateway

![parallel gateway](http://www.chanjar.me/activiti/gateway-parallel.png)

在这个例子里，usertask1后面跟了一个parallel gateway，然后又是两个usertask。parallel gateway的意思是从它之后，两条outgoing sequence flow是并行执行的。

这个例子从效果上看，和“没有gateway”的例子是一样的。

需要注意的是：parallel gateway的outgoing sequence flow设置condition是没用的，引擎会直接忽略。

相关java代码：

```java
@Test
@Deployment(resources="me/chanjar/gateway-parallel.bpmn")
public void parallelGateway() {
  String processDefinitionKey = "gateway-parallel";
  runtimeService.startProcessInstanceByKey(processDefinitionKey);
  // 完成一个任务
  Task usertask1 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask1").singleResult();
  taskService.complete(usertask1.getId());

  Task usertask2 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask2").singleResult();
  taskService.complete(usertask2.getId());

  Task usertask3 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask3").singleResult();
  taskService.complete(usertask3.getId());

  assertEquals(0, runtimeService.createProcessInstanceQuery().processDefinitionKey(processDefinitionKey).count());

}
```
## inclusive gateway

![inclusive gateway](http://www.chanjar.me/activiti/gateway-inclusive.png)

在这个例子里，usertask1后面跟了一个inclusive gateway，然后又是两个usertask。

inclusive gateway和parallel gateway差不多，也是并行执行的，但是inclusive gateway可以识别outgoing sequence flow上的condition。只有condition evaluate为true或者压根没有condition的outgoing sequence flow才会被选择，而且和exclusive gateway不同的是，可以有多条被执行。

在这个例子里，我们没有给sequence flow写condition，因此两条sequence flow都可以走，只不过要看谁在xml里定义的更靠前一些了。

如果要看填写了condition的例子，可以看官方文档的[exclusive gateway部分](http://www.activiti.org/userguide/index.html#bpmnInclusiveGateway)

```java
@Test
@Deployment(resources="me/chanjar/gateway-inclusive.bpmn")
public void inclusivelGateway() {
  String processDefinitionKey = "gateway-inclusive";
  runtimeService.startProcessInstanceByKey(processDefinitionKey);
  // 完成一个任务
  Task usertask1 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask1").singleResult();
  taskService.complete(usertask1.getId());

  Task usertask2 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask2").singleResult();
  taskService.complete(usertask2.getId());

  Task usertask3 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask3").singleResult();
  taskService.complete(usertask3.getId());

  assertEquals(0, runtimeService.createProcessInstanceQuery().processDefinitionKey(processDefinitionKey).count());

}
```
## event gateway

![event gateway](http://www.chanjar.me/activiti/gateway-event.png)

event gateway也许是在所有gateway里最奇特的一种，先看本例：

usertask1后面跟着一个event gateway，后面是两个intermediate catching event，圆圈里是一个时钟的是用来捕捉定时事件的，圆圈里一个三角的是用来捕捉signal消息的。

event gateway和其他gateway不同的地方在于：

1. event gateway的outgoing sequence flow上加condition是没用的
2. 只有当某个outgoing sequence flow所指向的intermediate catching event抓到了event时，event gateway才会决定执行哪条sequence flow。
3. event gateway后面只能连接intermediate catching event


在这个例子里，你可以修改下面java代码的signalIt来确定，等待5秒后执行usertask2呢，还是直接发送一个signal然后直接流程结束。

```java
@Test
@Deployment(resources="me/chanjar/gateway-event.bpmn")
public void eventGateway() throws InterruptedException {
  String processDefinitionKey = "gateway-event";
  runtimeService.startProcessInstanceByKey(processDefinitionKey);
  // 完成一个任务
  Task usertask1 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask1").singleResult();
  taskService.complete(usertask1.getId());
  
  // 你可以在这里触发名为abc的signal event，这样的话就不会有usertask2了
  // 也可以选择不触发signal event，等待10秒钟后，usertask2会出现
  boolean signalIt = true;
  if (signalIt) {
    List<Execution> executions = runtimeService
        .createExecutionQuery()
        .processDefinitionKey(processDefinitionKey)
        .signalEventSubscriptionName("abc")  // 监听abc signal的东西，在本例里是一个intermediate signal catch event
        .list();
    for(Execution execution : executions) {
      runtimeService.signalEventReceived("abc", execution.getId());
    }
    Task usertask2 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask2").singleResult();
    assertNull(usertask2);
  } else {
    Thread.sleep(10 * 1000);
    Task usertask2 = taskService.createTaskQuery().processDefinitionKey(processDefinitionKey).taskDefinitionKey("usertask2").singleResult();
    taskService.complete(usertask2.getId());
  }
  assertEquals(0, runtimeService.createProcessInstanceQuery().processDefinitionKey(processDefinitionKey).count());
 
}
```
## 参考文档

 * [Gateway Types](https://www.lucidchart.com/pages/bpmn/gateways)
 * [Activiti User Guide - Gateway](http://www.activiti.org/userguide/index.html#bpmnGateways)