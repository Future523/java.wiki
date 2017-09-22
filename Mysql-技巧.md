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
* `select unix_timestamp(now());` 返回 uinx 时间戳单位秒
* `select from_unixtime(1502263510) as time;` 返回 2017-08-09 15:25:10
* `select DATE(now()) as time;` 返回  2017-08-09
### union union all
* union 会对结果集进行去重
* union all 不会对结果集去重比union速度更快
### order by 多个字段
* `order by column1, column2; `
* `order by column1, column2 desc;`
* `order by column1 desc, column2;`
* `order by column1 desc, column2 desc; `
* 多个字段排序规则，先按照第一个字段进行排序，对结果集再按照第二个字段排序
### if 函数
* 格式：IF(Condition,A,B)
* 意义：当Condition为TRUE时，返回A；当Condition为FALSE时，返回B。
* 示例：`update t_tuan_address set isDefault =(if(addressId=352,1,0)) where uid=10042` 根据判断条件同一字段set不同值
### update 结果集
* `update table_a inner join (select * from table_b) as c on table_a.id =c.id  set table_a.name = c.name`