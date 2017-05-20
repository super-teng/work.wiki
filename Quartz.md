> ## 什么是Quartz作业调度库？
> Quartz 具有丰富的特点，开源的作业调度库几乎能够整合到所有的java应用中小到一个最小的独立应用大到一个很大的电商系统。Quartz
能够被用来创 建简单或复杂的调度来处理数十个，数百个，甚至数千个作业。这些作业的任务可以被定义为标准的java组件，你可以通过编程的方式来在任何地方进行> 调用。Quartz调度器包含了许多企业级的特点，比如支持JTA事物处理和聚类。
> Quartz可以被免费的使用，批准许可在[Apache 2.0 license](http://www.apache.org/licenses/LICENSE-2.0)




> ## 启动Quartz
> 需要至少安装一个Quartz的核心库 quartz-x,y,z.jar到classpath下面，Quartz只需要少量的依赖，通常需要sl4j-api.jar，如果你想存储你的数据到数据库中你可能需要c3p0库，如果需要的话这些都可以在Quartz的贡献库中找到。
> 如果你是一个maven项目的话只需要导入这个依赖

`
<dependency>
      <groupId>org.quartz-scheduler</groupId>
      <artifactId>quartz</artifactId>
      <version>2.2.1</version>
  </dependency>
`



> ## 举例并且开启一个调度
> 调度器是通过工厂模式来进行创建的，调度器可以立刻使用并且来调度作业，但是在调用start()方法之前的所有操作都不会被调度启动。

      // Grab the Scheduler instance from the Factory
      Scheduler scheduler = StdSchedulerFactory.getDefaultScheduler();
      // and start it off
      scheduler.start();

> 创建一个具体的作业类去实现JOB并在里面重写execute方法在里面写上具体要做的内容，具体被调度的作业类也就完成了。


      public class MyJob implements org.quartz.Job {
          public MyJob() {
          }

          public void execute(JobExecutionContext context) throws JobExecutionException {
              System.err.println("Hello World!  MyJob is executing.");
          }
     }
> 创建相应的作业让其属于特定的组，并设定具体时间的触发器进行触发，把触发器和作业放到调度中进行具体的调度执行

     // define the job and tie it to our MyJob class
     JobDetail job = newJob(MyJob.class)
        .withIdentity("job1", "group1")
         .build();

     // Trigger the job to run now, and then repeat every 40 seconds
     Trigger trigger = newTrigger()
         .withIdentity("trigger1", "group1")
         .startNow()
         .withSchedule(simpleSchedule()
                .withIntervalInSeconds(40)
                .repeatForever())
         .build();
     // Tell quartz to schedule the job using our trigger
     scheduler.scheduleJob(job, trigger);


