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

##### 异常二：
有可疑语句如下，执行耗时也较大，3表 left out join本身性能较低，是业务需求吗？
```
select projecthir0_.id as col_0_0_, area1_.fullTitle as col_1_0_, projecthir0_.salary as col_2_0_, projecthir0_.publishedTime as col_3_0_, projecthir0_.level as col_4_0_, dict2_.text as col_5_0_, projecthir0_.title as col_6_0_, teamtype3_.title as col_7_0_, projecthir0_.peopleNumber as col_8_0_ from ProjectHire projecthir0_ left outer join Area area1_ on projecthir0_.area_id=area1_.id left outer join Dict dict2_ on projecthir0_.status_id=dict2_.id left outer join TeamType teamtype3_ on projecthir0_.teamType_id=teamtype3_.id where projecthir0_.type_id='PROJECT_TYPE_WORKER' and projecthir0_.teamCategory=1 and projecthir0_.provinceId=32 and projecthir0_.status_id='HIRE_TYPE_AUDITED' and projecthir0_.teamType_id=2 order by projecthir0_.isTop desc, projecthir0_.publishedTime desc limit 20
select projecthir0_.id as col_0_0_, area1_.fullTitle as col_1_0_, projecthir0_.salary as col_2_0_, projecthir0_.publishedTime as col_3_0_, projecthir0_.level as col_4_0_, dict2_.text as col_5_0_, projecthir0_.title as col_6_0_, teamtype3_.title as col_7_0_, projecthir0_.peopleNumber as col_8_0_ from ProjectHire projecthir0_ left outer join Area area1_ on projecthir0_.area_id=area1_.id left outer join Dict dict2_ on projecthir0_.status_id=dict2_.id left outer join TeamType teamtype3_ on projecthir0_.teamType_id=teamtype3_.id where projecthir0_.type_id='PROJECT_TYPE_WORKER' and projecthir0_.teamCategory=1 and projecthir0_.cityId=1006 and projecthir0_.status_id='HIRE_TYPE_AUDITED' and projecthir0_.teamType_id=20671 order by projecthir0_.isTop desc, projecthir0_.publishedTime desc limit 20
```
![](https://github.com/kelingwei/jianzhugang/blob/master/images/exception2.png)

##### 异常三： 
大量重复语句下发，172.18.184.69地址10s一次，是什么原因？是否考虑本地cache淘汰（比如30s淘汰，读穿数据库）。

![](https://github.com/kelingwei/jianzhugang/blob/master/images/exception3.png)

#### 数据库还没有权限登陆，需要诊断建表及索引信息，进行分析
