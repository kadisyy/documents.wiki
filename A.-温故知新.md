### Mysql

#### mysql大数据分页查询优化方案

数据量越大，偏移越大，查询越慢；
1. 禁止select * 按需查询字段，提高io；
2. 字段加索引，使用覆盖索引特性
3. 条件加上id > pagesize * pageno 

> 如何判断使用了索引覆盖呗？

一般添加联合索引后，explain下，看看是否using index
<img width="800" alt="image" src="https://github.com/kadisyy/documents/assets/22995928/3a980afa-5533-4556-813c-4d576bee6c86">


### Spring  

事务失效的本质原因就是aop代理失效，包括声明式事务和编码式事务 

> Spring同一个请求不同事务是否共用一个连接？  

 取决于怎么设置事务的传播行为，举个🌰：
https://www.jianshu.com/p/4d874a9806f4

>> 事务失效情况举例

* 使用声明式的事务时，调用方法和被调用方法不能在同一个类。比如同在一个service方法中，这样是不会生效的。Spring的事务分为编程式和声明式的注解，我们一般使用声明方式的注解，利用@Transactional注解标记需要使用事务的类，Spring会利用AOP为我们在方法执行前启动事务，接受后提交和关闭事务。而AOP是基于动态代理的实现，生成代理对象，调用代理对象实现事务，而在同一个类中的调用，就会在这个类的对象调用this.method(),没有用到代理，也不会有事务。

* 使用Spring事务的方法需要被Spring所管理。不然Spring无法通过AOP生成事务。

* 确保Spring开启事务支持。@EnableTransactionManagement

>> 事务如何回滚？

spring事务需要捕捉特定的异常才可以会滚，如RuntimeException / Exception； 自定义的异常不可！

事务管理器都实现了spring中提供的PlatformTransactionManager接口，这个接口是spring的事务核心接口。

这个核心接口有以下这几个常用的实现策略：

HibernateTransactionManager、DataSourceTransactionManager、JtaTransactionManager、JpaTransactionManager

<img width="1300" alt="image" src="https://github.com/kadisyy/documents/assets/22995928/834602fe-7035-42f5-b222-1c232abb5601">

手动提交事务的方式：
1. 基于接口的提交 PlatformTransactionManager 
2. spring mybatis开启事务   DataSourceTransactionManager   

![image](https://github.com/kadisyy/documents/assets/22995928/c8f56211-d7a8-4512-b687-de1bd613b5a0)

3. spring data jpa开启事务  JpaTransactionManager

### 分布式

> 分布式事务tcc的实践 

https://developer.aliyun.com/article/1049285 

> 2pc/3pc

2pc只有协调者超时机制；3pc 协调者和参与者都有超时机制；解决2pc中，协调者挂了，参与者一直等待的情况！


### Java

> OOM 内存溢出分析 

内存溢出的原因：

<img width="300" alt="image" src="https://github.com/kadisyy/documents/assets/22995928/e4c7f75c-f472-4080-96eb-b1e8b6d64483">

oom解决方法：

<img width="500" alt="image" src="https://github.com/kadisyy/documents/assets/22995928/62ef10cc-ef0a-46fc-acf3-093f373dbb11">


gcroot: 

<img width="600" alt="image" src="https://github.com/kadisyy/documents/assets/22995928/8af8b5f7-229f-467d-988d-a2cedd8b7d59">


### APM系统

Application Performance Managent
#### skywalking

https://blog.csdn.net/weixin_45340300/article/details/128662377

### rpc

分布式RPC框架dubbo、motan、rpcx、gRPC、thrift简介与性能比较

https://blog.csdn.net/asdcls/article/details/121661651?utm_medium=distribute.pc_relevant.none-task-blog-2~default~baidujs_baidulandingword~default-0-121661651-blog-119213343.235^v36^pc_relevant_default_base3&spm=1001.2101.3001.4242.1&utm_relevant_index=1