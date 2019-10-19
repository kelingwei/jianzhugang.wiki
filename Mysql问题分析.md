### 现象
#### 1、cpu
从CPU监控上看，mysql数据库在2019-10-19 06:00:00 CPU出现毛刺，稍后下降到正常状态，内存比例正常。说明此时，有较大的计算。
![](https://github.com/kelingwei/jianzhugang/blob/master/images/cpu.png)

#### 2、磁盘iops
大概也在2019-10-19 06:01:00左右出现峰值，说明此时有较大的磁盘读取或写入
![](https://github.com/kelingwei/jianzhugang/blob/master/images/iops.png)

#### 3、mysql server
##### 异常一：
大概在2019-10-19 06:01:00左右出现超过7秒的慢查询
![](https://github.com/kelingwei/jianzhugang/blob/master/images/exception1.png)
```
SELECT YEAR(h.publishedTime), COUNT(0) FROM(SELECT publishedTime FROM projecthire GROUP BY phone)h GROUP BY YEAR(h.publishedTime) ORDER BY h.publishedTime ASC
```
上面这个慢查询语句存在如下问题：
- 首先这个写法，性能上是有较大问题的；转join执行，具体需要登录数据库看下建表语句。
- 同一语句，不同客户端执行了3次，是什么原因？
