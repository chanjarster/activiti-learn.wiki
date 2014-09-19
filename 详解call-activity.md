本文的完整java代码在[Github Activiti Learn](https://github.com/chanjarster/activiti-learn)项目的``CallActivityTest.java``文件里。如何运行参考项目的``Readme``。

***

之前我们讲到的sub process准确的来讲是embeded sub process，是内嵌在process里的。call activity是另一种启动sub process的方式，当流程走到call activity的时候会启动另一个process instance。

call activity适合用来对复杂流程做重构，比如将非常复杂或者可以重用的sub process单独拿出来，做到流程的复用。

call activity的特性如下：

1. 和embeded sub process不同的是，call activity会产生一个process instance
2. 父process instance和call activity产生的process instance不直接共享变量。通过在call activity上设置：
  1. input parameters，将parent process instance传递给sub process instance
  2. output parameters，将sub process instance传递给parent process instance

## 例子

主流程：

![主流程](http://www.chanjar.me/activiti/call-activity-main.png)

子流程：

![子流程](http://www.chanjar.me/activiti/call-activity-sub.png)

在这个例子里，我们添加用call activity来启动一个sub process。

在call activity的input parameters设置了:

* source 为 ``a_in_main``
* target 为 ``a_in_sub``

这样的话，子流程就能够用变量``a_in_sub``来获得父流程的``a_in_main``变量的值了。

```java
@Test
@Deployment(resources={"me/chanjar/call-activity-main.bpmn", "me/chanjar/call-activity-sub.bpmn"})
public void test() throws InterruptedException {
  String mainProcessDefinitionKey = "call-activity-main";
  String subProcessDefinitionKey = "call-activity-sub";
  Map<String, Object> variables = new HashMap<String, Object>();
  /*
   * 在这里设置了a_in_sub是没用的，因为parent process instance里的变量名
   * 是不共享到sub process instance的
   */
  variables.put("a_in_main", Boolean.TRUE);
  // variables.put("a_in_sub", Boolean.TRUE);

  runtimeService.startProcessInstanceByKey(mainProcessDefinitionKey, variables);
  
  // 当走到call activity的时候，会产生一条新的process instance，而这个process instance是属于call activity的
  assertEquals(2, runtimeService.createProcessInstanceQuery().count());

  // 完成一个任务
  Task task = taskService
        .createTaskQuery()
        // 必须是根据sub process的definition key来查找task
        .processDefinitionKey(subProcessDefinitionKey)
        .taskDefinitionKey("usertask1")
        .singleResult();
  taskService.complete(task.getId());

  // 判断process instance已经结束
  assertEquals(0, runtimeService.createProcessInstanceQuery().processDefinitionKey(mainProcessDefinitionKey).count());
}
```



来共享变量