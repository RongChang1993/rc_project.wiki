
剑指offer经历
第一家公司（pass）
面试：笔试+面试流程
笔试 21道题
面试 ： Mybeats实现 ，注解的实现，springboot的原理，mybeats的事务，缓存。jvm的。数据库的优化
Collsect.sort的排序


第二家
3轮面试
技术面试+hr面试+领导面试  （pass）

两个栈实现队列
数据库优化 
数据库隔离级别
数据库特性，原子性等
常用的linx命令
shell的开头
sql的优化总结
redies的实现
找中位数


第三家公司 
一轮面试（pass）
h5前台问题不会。
mvc的实现
redis的搭建
数据库（limit答错）

第四家公司
笔试+机试+面试流程（pass）
笔试问题，很多不会。
软引用四种引用
常量在哪个区
常量在常量池
static在数据区
MAP为啥不能用基础类型
内存溢出
多线程实现wait
比较string的字符

机试：
AB线程读取骰子，然后获得值，3个6退出
生产者与消费者 
sync  wait notifyAll
多线程
线程池使用 shutdown  在调用isTerminated
不使用线程池 


便利目录，然后打印名称
面试 
mvc的实现
a.用户向服务器发送请求，请求被 springMVC 前端控制器 DispatchServlet 捕获；
b.DispatcherServle 对请求 URL 进行解析，得到请求资源标识符（URL），然后根据该 URL 调用 HandlerMapping
将请求映射到处理器 HandlerExcutionChain；
c.DispatchServlet 根据获得 Handler 选择一个合适的 HandlerAdapter 适配器处理；
d.Handler 对数据处理完成以后将返回一个 ModelAndView（）对象给 DisPatchServlet;
e.Handler 返回的 ModelAndView() 只是一个逻辑视图并不是一个正式的视图， DispatcherSevlet 通过
ViewResolver 试图解析器将逻辑视图转化为真正的视图 View;
h. DispatcherServle 通过 model 解析出 ModelAndView()中的参数进行解析最终展现出完整的 view 并返回给客户端;

内存溢出的案例
具体实现了那些模块，该怎么表达
数据库的优化（方向是不是错误）

第五家公司
成绩分组的sql
SELECT  SUM(CASE WHEN Index_data LIKE '%A%' THEN 1
                 ELSE 0
            END) / COUNT(1) AS Aper ,
        SUM(CASE WHEN Index_data LIKE '%B%' THEN 1
                 ELSE 0
            END) / COUNT(1) AS Bper ,
        SUM(CASE WHEN Index_data LIKE '%C%' THEN 1
                 ELSE 0
            END) / COUNT(1) AS Cper ,
        SUM(CASE WHEN Index_data LIKE '%D%' THEN 1
                 ELSE 0
            END) / COUNT(1) AS Dper
FROM    t_index_data

responsebody

第六家公司

调试中可用network先看
ArrayList和LinkedList
mysql的
*变字段
where 条件后 顺序 可优化 

数据库字段类型 
union all  替代 union
exists 代替 in 

java基本类型
创建线程方式
switch的用法，为啥float不行
static在哪个区域
post与get区别
http位于那一层
osi7层
排序
static能用于什么
final能用于什么
线程不安全  讲述
hashmap与hashtab区别






