## 前言
* 这是一个个人独立编写的写的 JSON的序列化和反序列化的工具 ，基于这个工具又实现了一个REST 服务框架和客户端调用工具，然后又用 Socket 实现了一个 HTTP Server ，可以直接启动。
* 不依赖任何第三方类库。
***
## 指导思想
***
1. 业务编程大部分时候就是数据集处理
1. 数据集在内存中以List<Map>/List<Entity> 的形式处理本类库提供了丰富的处理工具，传输时用JSON 序列化／反序列化。
1. 业务组件就是数据集的转换（Adapter）、过滤（Filter）、组装（Assembler）。
1. 尽可能的使用程序的集合来完成复杂的关系运算，不要依赖数据库复杂的SQL语句和存储过程。
1. 数据（文件、数据库）是业务组件状态的记录，业务组件的状态保存（Persistence）到这里，也这里恢复（Retrieval）。
1. 接口协议可实现系统间的包含和增量兼容，服务间是没有接口依赖的。

## 功能列表
***

1. 内存数据集的SQL查询、统计；支持功能如下：
1. 1.  关系运算：筛选(select)、投影(project)、级联(leftjoin 和 innerjoin)、排序(order)、分组（group）
1. 1.  统计函数：计数（count）、求和（sum）、最大值（max）、 最小值（min）。
1. json path 方式获取数据
1. json 序列化和反序列化（实现早于fastjson、实现方法完全不同、性能相当）；
1. json 反序列化到强类型类时支持注解校验。
1. rest 服务框架；无耦合的客户端接口式调用。
1. 其他小工具：XML解析、JSON/XML优美的缩进格式输出、格式转换、加密转码、缓存、数据库连接池、数据库操作工具等。
1. 方便支持数学归纳法的不可变列表。

## 对JSON格式数据集的SQL查询和统计
***

`import j.m.XList;`
`import j.m.XMap;`
`public class Main `
`{`
    `public static void main(String[] args) `
    `{`
        `String data = "{'students':["`
             `+ "{'id':1,'name':'a','age':22,'money':2000.00},"`
             `+ "{'id':2,'name':'b','age':45,'money':2849.99},"`
             `+ "{'id':3,'name':'c','age':35,'money':2356.50},"`
             `+ "{'id':4,'name':'d','age':55,'money':10000.00},"`
             `+ "{'id':5,'name':'e','age':35,'money':3478.99},"`
             `+ "{'id':6,'name':'f','age':35,'money':3999.99},"`
             `+ "{'id':7,'name':'g','age':35,'money':2400.00},"`
             `+ "{'id':8,'name':'k','age':22,'money':1500.99},"`
             `+ "{'id':8,'name':'h','age':22,'money':1500.99}"`
             `+ "]}";`
        `//这里展现了本工具包提供的最实用的JSON解析功能耗时：10ms，fastjson-1.2.58：90ms （配置 intel core i5-7200 2.5G 内存8G）`
        `XList list = XMap.fromJSON(data).getXList("students"); `
        `System.out.println(list.path("[3]{name}")); // d`
        `System.out.println(list.project("id"));//[1, 2, 3, 4, 5, 6, 7, 8]`
        `System.out.println(list.getXMap(3).getInt("age")==55);//true`
        `//真实项目中list来源于数据库或远程API调用，同样可以执行如下的列表sql查询操作`
        `String s = list.select("(money>1000 and age<30) or (money>3000 and age<40) order by -f:money,i:age,s:name").toPrettyJSON();     `
        `System.out.println(s);`
        `//支持更复杂的统计和排序功能`
        `s = list.select("(money>1000 and age<30) or (money>3000 and age<40) group by age for count,sum money,avg money order by -i:count, +f:sum_money").toPrettyJSON();`
        `System.out.println(s);`
        `//支持两个数据集的innerJoin和leftJoin,例如 xxx 数据集和 yyy 数据集 按 product_id 关联`
        `//s = xxx.innerJoin(yyy).select("status==true and sale_price>0"), "product_id").toPrettyJSON();`
    `}`
`}`