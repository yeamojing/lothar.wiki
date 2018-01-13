# 洛萨的守护
> *关于本页面内容，有任何疑问，欢迎来咚 jingzhuo*

## Lothar是什么？

> **Lothar是一个针对任意方法入参进行监控、限流的组件。**

## 解决什么问题？

 **举个例子：**
> 中心系统收到ump接口调用报警，调用量超过阈值好几倍，已经影响服务质量，需要快速定位突发流量来源，并对其进行限制。如果你已经把调用者信息放到了方法入参内，恭喜你，可以用Lothar来解决这个问题。

> 通过使用Lothar，我们知道了是JOS过来的流量。麻烦又来了，这个流量可能是个别商家产生的，如果我限制了JOS过来的请求，就意味着会有一部分商家被误伤。“简单啊，识别出是哪些商家不就结了”。没错，Lothar可以帮你识别出哪些应用下的哪些商家的调用量比较多，并对其访问速度进行控制。当然，前提是商家ID要在方法入参内。


## 有哪些功能，怎么用？

### 先说监控


#### Step 1，引包
```
<dependency>
    <groupId>com.jd.pop.lothar</groupId>
    <artifactId>lothar-core</artifactId>
    <version>1.1-SNAPSHOT</version>
</dependency>
```

#### Step 2，声明监控点
```
@MonitorMethod(monitorArgs = {@MonitorArgs(index = 1, alias = "appId", path = "appId"),@MonitorArgs(index = 1, level = 2, alias = "userAgent", path = "userAgent"),@MonitorArgs(index = 2, level = 2, alias = "venderId",path = "venderId")})
	public boolean updateWare(ClientInfo clientInfo, Ware ware){
```

监控视图会形成一颗树，方法名为树的根节点，入参为其子节点，结构如下
```
| -com.x.x.x.updateWare
| - - appId 111
| - - - venderId 87548
| - - - venderId 98754
| - - appId 222
| - - - venderId 98754
```
**这里用到了两个注解：**<br/>
1) **com.jd.pop.lothar.watcher.annotation.MonitorMethod** 声明在方法上<br/>

*  **alias**  [可选] 方法别名，用“_”下划线拼在方法全路径后面，重载方法可以用此属性来区分
*  **MonitorArgs**  [可选] 作为该方法的一个入参描述，包含在MonitorMethod内

2) **com.jd.pop.lothar.watcher.annotation.MonitorArgs**<br/>

*  **index**  [必须] 指定是第几个入参，从1开始
*  **level**  [可选] 指定参数展示的层级，可以多个参数同一级，**默认1**。举例说明：三级节点指定1个入参，二级指定3个入参，一级指定5个入参，Lothar会把所有的三级分别挂到所有的二级下面，把所有的二级挂到所有的一级下面，**级别必须连续，不连续的级别在计算的时候会被丢弃**。还不明白？那就动手试一试吧。
*  **alias**  [必须] 参数别名，在展示、搜索、限流的时候都会用到，用于标示当前方法下的某个参数，同方法内不可重复
*  **path**  [可选] 如果参数是个对象，则需要指定是对象的那个属性，支持多级，举例：ware.sku.skuId。
*  **topSize**  [可选] Lothar的请求计数都存在jvm内，我们要监控的是特定参数值的调用次数，当值特别多的时候，需要设定一个阈值，避免OOM，topSize指的是你要保留请求量在排在前N位的值，**默认2000**。如果需要自定义，请先了解Guava cache的LRU算法，Lothar的淘汰策略亦是基于它实现的。

#### Step 3，监控注入
```
<bean id="monitorHandler" class="com.jd.pop.lothar.watcher.MonitorHandler" lazy-init="false"/>
    <property name="limitMsg" value="你的请求被限制!"/>
    <property name="packageMapping" value="com.jd.pop.lothar:lo,com.jd.pop.medivh:md"/>
</bean>
```

* **limitMsg**  [可选] 触发限流异常时，LimitException中的message内容，默认“Request is restricted!”。
* **packageMapping**  [可选] 包名缩写，避免路径过长导致页面可读性降低，格式为k1:v1,k2:v2的字符串，建议使用。

Lothar 展示页面是配合Servlet来完成的，如果你用的是Servlet3.0（tomcat7及以上版本），做到这一步已经完成了监控功能的集成。
若不幸没到Servlet3.0，需要麻烦你手动在web.xml里声明下，同时拷贝lothar-core-versionxxx.jar中view.jsp到你webRoot的根目录。

```
    <servlet>
        <servlet-name>lotharServlet</servlet-name>
        <servlet-class>com.jd.pop.lothar.view.MonitViewSetvlet</servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>lotharServlet</servlet-name>
        <url-pattern>/lothar</url-pattern>
    </servlet-mapping>

    <servlet>
        <servlet-name>monitAllSetvlet</servlet-name>
        <servlet-class>com.jd.pop.lothar.view.MonitAllSetvlet</servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>monitAllSetvlet</servlet-name>
        <url-pattern>/lothar/all/get</url-pattern>
    </servlet-mapping>

    <servlet>
        <servlet-name>policyAddSetvlet</servlet-name>
        <servlet-class>com.jd.pop.lothar.view.PolicyAddSetvlet</servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>policyAddSetvlet</servlet-name>
        <url-pattern>/lothar/policy/add</url-pattern>
    </servlet-mapping>

    <servlet>
        <servlet-name>policyGetSetvlet</servlet-name>
        <servlet-class>com.jd.pop.lothar.view.PolicyGetSetvlet</servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>policyGetSetvlet</servlet-name>
        <url-pattern>/lothar/policy/get</url-pattern>
    </servlet-mapping>

    <servlet>
        <servlet-name>stopAllSetvlet</servlet-name>
        <servlet-class>com.jd.pop.lothar.view.StopAllSetvlet</servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>stopAllSetvlet</servlet-name>
        <url-pattern>/lothar/stop/all</url-pattern>
    </servlet-mapping>

    <servlet>
        <servlet-name>stopOneSetvlet</servlet-name>
        <servlet-class>com.jd.pop.lothar.view.StopOneSetvlet</servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>stopOneSetvlet</servlet-name>
        <url-pattern>/lothar/stop/one</url-pattern>
    </servlet-mapping>

    <servlet>
        <servlet-name>zookeeperSetvlet</servlet-name>
        <servlet-class>com.jd.pop.lothar.view.ZookeeperSetvlet</servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>zookeeperSetvlet</servlet-name>
        <url-pattern>/lothar/zk</url-pattern>
    </servlet-mapping>
```

启动后，地址栏访问/lothar，如果看到下页面，恭喜你，已经成功给你系统安置了一元护国大将。<br/>
![TimLine图片20171030193906](/uploads/973f0e566804ef25e0c1741118182fdd/TimLine图片20171030193906.jpg)

### **再看看控制台**
上图其实就是**控制台页面**，只有一个页面，包含了你需要的大部分信息

*  图形化的页面默认展示的是调用量在前20的方法的近一小时的每分钟的调用次数，数据值保存近一小时，支持钻取
*  中间的表格是限流相关的东西，后面会讲到
*  下面的表格是所有方法的列表，如果方法没有被请求到，则不会展示到此列表内

**这里有一排按钮**

*  **一键启停**，紧急情况下使用，比如因为Lothar的bug导致内存膨胀过快，或者其他问题，可以使用这个操作，算是给Lothar上的一个安全阀吧。
*  **上一页/下一页**， 翻的是图形化页面中的数据，最下面的表格展示的是所有方法的数据
*  其他的不一一说明，点两下就清楚了

**重点说下查询操作** <br/>
查询主要是针对图形页面的数据过滤，这里会用到一些特殊符号来增强搜索的功能 <br/>
举个例子： <br/>
> 我想查看updateWare方法下appId 为2345的数据，在框中输入 2345 即可。 <br/>
> 我想查看updateWare方法下appId 为2345 和 4567 的数据，在框中输入 2345|4567 即可。 <br/>
> 我想查看updateWare方法下appId 包含 45 的数据，在框中输入 *45 即可，* 要放在字符的第一位，可以配合 | 使用，如 *45 | *67 | 90 <br/>
> 当统一级别下有多个参数监控时，就用到了（）内的别名，即你在MonitorArgs中指定的alias。这个时候如果我想查看某一个别名下的数据，输入 \^appId 即可。
> 方然也可配合 *  和 | 使用，但是别名不可模糊匹配。

还有一些隐藏在url里的功能，Lothar的所有查询操作都会拼url里，可以直接修改url，修改后的值会被保留用于下次请求。
```
/lothar?page=1&size=20&last=5
```
* page/size 分页参数，第几页，多少条
* last 排序参数，取近几分钟的调用量之和倒序排列，最大60，默认5分钟

### 最后看下限流

#### 限流策略
![TimLine图片20171031114558](/uploads/55ef775ae350f6fd826ad254af01a083/TimLine图片20171031114558.png)
*  这里有一个概念，叫限流策略，中间那个表格中的一条数据，就是一个策略。
*  一个方法下可以有多个策略，满足其中任意一条并达到阈值，就会触发限流异常，并抛出**com.jd.pop.lothar.exception.LimitException**，**被拒绝的请求不会体现在请求计数中**。
*  首页会展示出所有的方法的限流策略，只能查看，想要修改，请点击进入方法调用详情的页面。
*  修改后的策略保存后才会生效， **删除的也需要保存**。
*  一个策略包含多个限流条件，限流条件之间可以是and （默认），也可以是or的关系，扁平结构，这点是和监控不一样的地方。
*  限流条件就是一个k1:v1,k2:v2形式的map，key就是你在MonitorArgs注解中定义的alias，也是你在页面看到的（）内的东西。value可以传多个值用 | 分割，语义为or，例如：appId:2345|6789 的描述的是appId 等于2345或者6789的时候，匹配该限流策略。
*  阈值为大于0的数字，可以为小数，举例：设置阈值为0.001，则表示每一千分钟允许请求一次。

### 分布式或集群环境下的配置同步
Lothar监控到的数据是单机的，如果有多台机器的话，建议加上如下配置，可实现“一键启停”、“保存”限流配置相关操作的同步。
***
    <bean id="commander" class="com.jd.pop.lothar.limiter.Commander" lazy-init="false">
        <constructor-arg index="0" value="zk服务器地址"/>
        <constructor-arg index="1" value="/已经存在的zk目录，不存在会报错"/>
        <constructor-arg index="2" value="/跟业务相关的子目录，是包含在上面那个目录内的相对路径，如果没有，会自动创建"/>
    </bean>
***
加上这段配置后，保存的限流策略会持久化到ZK中，在下次启动的时候会自动加载。

## 核心机制
*  Guava cache
*  LongAdder
*  RateLimiter

## 注意事项
*  Young GC 间隔如果小于5秒，可能会造成监控历史数据被转移到老年代( Tenured)，从而使Full GC变得频繁。
*  JDK6以下不支持

