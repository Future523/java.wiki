### 设置主键初始自增值
`alter table tableName AUTO_INCREMENT = 30000;`
### limit 用法
* limit 关键字必须放在sql语句的最后
* `limit 5,10` 表示从第6行开始取数据，取10行
* limit 没有数据的区间时会返回空数据，不会报错
 ### distinct 去重
* count(distinct name) 计算name去重后总数
* distinct 必须放在查询的首位，例如：`select distinct name, id from A`
### 时间函数
* select unix_timestamp(now()) 返回uinx时间戳单位秒
* `select from_unixtime(1502263510) as time; ` 返回 2017-08-09 15:25:10