# SQL
## 1. SELECT
* 一些基本概念
> 1. ＂%＂是万用字符，可以用以代表**任何**字符。
> 2. ＂_＂是万用字符，可以用以代表任何**单个**字符。
> 3. **关系型运算符**优先级高到低为：NOT>AND>OR。
> 4. 默认为升序ASC，降序则是DESC。
> 5. 引号字符串中的单引号需要用两个单引号来表示。
> 6. IN语句做真假判断，返回值0或1。
> 7. SELECT DISTINCT 列名称 FROM 表名称：仅仅列出不同（distinct）的值。
> 8. HAVING用于筛选聚合函数的输出值，一般与GROUP BY合用，放在GROUP BY之后。
## 2. 函数
* 核心聚合函数
> AVG( ),COUNT( ),MAX( ),MIN( ),SUM( )
* CONCAT 连接字符串
> CONCAT(s1, s2 ...)
* REPLACE
> REPLACE(f, s1, s2)
## 3.其他
> 1. 元音字母“Ü”输入方法为“alt+0220”即可。