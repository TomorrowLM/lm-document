# MySQL 学习笔记

本文整理 MySQL 基础与进阶资料，面向初学者，以 MySQL 8.0 为参考版本。不同小版本、SQL 模式和存储引擎的行为可能不同；操作前可用 `SELECT VERSION();` 查看服务器版本。文末列出官方参考资料；本次环境无法访问官方手册，涉及版本差异、权限和兼容性的细节尚待对照对应版本核实。

## 1. 数据库与 MySQL

### 1.1 基本概念

- **数据库管理系统（DBMS）**：负责存储、查询和管理数据的软件，MySQL 是其中一种。
- **数据库**：用于组织数据表等对象的命名空间。MySQL 中 `DATABASE` 与 `SCHEMA` 通常可互换使用。
- **表**：按照列定义组织记录。列也叫字段；行也叫记录。
- **关系型数据库**：通过表及表之间的关系组织数据。例如，一个班级对应多名学生，可以在学生表中保存班级编号。
- **SQL**：操作关系型数据库的语言。常见类别包括 DDL（定义结构，如 `CREATE`、`ALTER`）、DML（修改数据，如 `INSERT`、`UPDATE`、`DELETE`）、查询（`SELECT`）、权限控制（`GRANT`、`REVOKE`）和事务控制（`COMMIT`、`ROLLBACK`）。

MySQL 服务端可以管理多个数据库，每个数据库可以包含多张表。客户端连接服务端后，选择数据库，再操作其中的对象。以下示意图保留原资料中的层次关系：

```mermaid
flowchart LR
    Client[客户端] --> Server[MySQL 服务端]
    Server --> DB[数据库]
    DB --> Table[数据表]
    Table --> Row[行：一条记录]
    Table --> Column[列：字段定义]
```

### 1.2 连接与数据库操作

在终端中运行：

```bash
# -p 后不直接写密码，客户端会交互式提示输入。
mysql -h 127.0.0.1 -P 3306 -u app_user -p
```

`-h` 指定主机，`-P` 指定端口，`-u` 指定用户；实际连接方式和权限取决于服务器配置。下面的语句在 MySQL 客户端中执行：

```sql
SHOW DATABASES;
CREATE DATABASE school CHARACTER SET utf8mb4;
SHOW CREATE DATABASE school;
USE school;
SELECT DATABASE(); -- 查看当前选择的数据库
SHOW TABLES;
```

`DROP DATABASE school;` 会删除该数据库及其对象；执行前应确认目标并验证备份。通常以分号结束 SQL 语句，客户端命令和服务端 SQL 不是同一类命令。

## 2. 表结构与数据类型

### 2.1 创建表和查看结构

以下示例在 `school` 数据库中创建班级表和学生表，后续查询沿用这两张表：

```sql
CREATE TABLE classes (
    id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL UNIQUE
) ENGINE = InnoDB DEFAULT CHARSET = utf8mb4;

CREATE TABLE students (
    id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
    class_id INT UNSIGNED,
    name VARCHAR(100) NOT NULL,
    age TINYINT UNSIGNED,
    score DECIMAL(5, 2),
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_student_class FOREIGN KEY (class_id)
        REFERENCES classes(id)
        ON UPDATE CASCADE ON DELETE SET NULL
) ENGINE = InnoDB DEFAULT CHARSET = utf8mb4;

SHOW TABLES;
DESCRIBE students;
SHOW CREATE TABLE students;
```

`DESCRIBE` 适合查看列信息；`SHOW CREATE TABLE` 可以查看完整建表定义。外键设置 `ON DELETE SET NULL` 时，子表外键列必须允许 `NULL`。

下图是原资料中的建表和查看表的终端示例，表名和字段与本文示例不同。图中使用旧写法 `utf8`，新应用通常使用上例中的 `utf8mb4`。

![原资料：创建数据表并查看表列表](img/mysql/sNNtrF.png)

删除不再需要的表可使用 `DROP TABLE table_name;`。该操作会删除表结构和表中数据，并可能受外键约束影响；执行前应确认目标并检查备份。

### 2.2 常用类型

| 类别 | 类型与用途 | 需要注意 |
| --- | --- | --- |
| 整数 | `TINYINT`、`SMALLINT`、`MEDIUMINT`、`INT`、`BIGINT`，按范围选择 | `UNSIGNED` 表示非负整数；不要把显示宽度当成数值范围 |
| 精确小数 | `DECIMAL(M,D)`，适合金额等需要精确十进制计算的场景 | `M` 是总位数，`D` 是小数位数 |
| 浮点数 | `FLOAT`、`DOUBLE`，适合可接受近似误差的数值 | 二进制浮点数可能不能精确表示十进制小数 |
| 字符串 | `CHAR` 定长；`VARCHAR` 变长；`TEXT` 适合较长文本 | 长度和行大小限制受字符集等因素影响 |
| 二进制 | `BINARY`、`VARBINARY`、`BLOB` | 用于字节数据，比较规则与文本不同 |
| 日期和时间 | `DATE`、`TIME`、`DATETIME`、`TIMESTAMP`、`YEAR` | `TIMESTAMP` 涉及会话时区转换，取值范围与 `DATETIME` 不同 |
| 预设值 | `ENUM` 选择一个枚举值，`SET` 可表示多个预设值 | 修改候选值涉及表结构变更；应评估维护成本 |

以下原资料图示可帮助记忆常用列类型；`BLOB` 用于二进制数据，详细区别以上表为准。

![原资料：常用列类型分类](img/mysql/sNtUht.png)

旧教材中的整数显示宽度、`ZEROFILL`、`FLOAT(M,D)` 和两位 `YEAR` 写法存在版本差异或已弃用，不建议作为新设计的基础。

### 2.3 字符集和排序规则

字符集决定字符如何编码；排序规则（collation）决定字符串如何比较和排序，包括大小写、重音等比较规则。`utf8mb4` 能表示完整的 Unicode 字符，通常适合新应用。实际默认值由服务器、数据库和表的配置决定，不应从旧教材推断。

```sql
SHOW CHARACTER SET;
SHOW COLLATION;
SHOW CREATE TABLE students;
```

客户端和服务器通信也有字符集设置。修改已有表的字符集前，应先评估数据转换、索引长度和兼容性，并验证备份。

### 2.4 约束与键

- `NOT NULL`：禁止该列为 `NULL`；`DEFAULT` 为未提供值的列指定默认值。默认值应表达业务含义，不应机械地把未知值改成空字符串或 `0`。
- `NULL` 表示缺失或未知，与空字符串和 `0` 不同；判断使用 `IS NULL` 或 `IS NOT NULL`，而不是 `= NULL`。
- `PRIMARY KEY`：唯一标识表中的记录，主键列不能为 `NULL`。一个表最多一个主键，主键可以由多个列组成。
- `UNIQUE`：约束键值的唯一性；MySQL 的唯一索引允许多个 `NULL`，因此不能简单视为主键。
- `AUTO_INCREMENT`：生成整数序列，常用于主键；生成的值不保证连续，也不应作为业务时间顺序的依据。
- `FOREIGN KEY`：约束子表中引用的值与父表键之间的关系。外键不只是列名相同，而是数据库显式维护的约束。

### 2.5 修改表

```sql
ALTER TABLE students ADD COLUMN email VARCHAR(200);
ALTER TABLE students MODIFY COLUMN email VARCHAR(255) NOT NULL;
ALTER TABLE students CHANGE COLUMN email contact_email VARCHAR(255) NOT NULL;
ALTER TABLE students ADD CONSTRAINT uq_student_email UNIQUE (contact_email);
ALTER TABLE students DROP INDEX uq_student_email;
ALTER TABLE students DROP COLUMN contact_email;
-- 将表重命名；需要继续使用原名时可再改回。
ALTER TABLE students RENAME TO students_archive;
ALTER TABLE students_archive RENAME TO students;
```

`MODIFY` 修改列定义，`CHANGE` 可同时改名；重写定义时要保留仍需使用的类型和属性。上述增加 `NOT NULL` 列的示例要求已有数据能满足约束，否则需要先填充或清理。更改表结构可能锁表、耗时或导致数据丢失，应先在测试环境评估。

## 3. 数据增删改查

### 3.1 插入、更新和删除

```sql
INSERT INTO classes (id, name) VALUES (1, '一班'), (2, '二班');
INSERT INTO students (name, class_id, age, score) VALUES
    ('张三', 1, 20, 85.50),
    ('李四', 1, 22, 91.00),
    ('王五', 2, NULL, 78.00);

UPDATE students SET score = 90.00 WHERE name = '张三';
DELETE FROM students WHERE name = '王五';
```

建议显式写出列名。执行 `UPDATE`、`DELETE` 前应先用同一 `WHERE` 条件查询目标；省略条件会影响全部行。

原资料中的插入截图展示了显式指定列和省略列名两种写法，以及客户端返回的受影响行数。省略列名时，值必须按表的列顺序提供；推荐像本文示例一样显式指定列。截图仅用于说明写法，不应假设其中两条记录能在所有表约束下连续插入。

![原资料：插入数据及受影响行数](img/mysql/sNUgS0.png)

`INSERT ... SELECT` 可以把查询结果插入已有表，要求目标列与查询结果的数量、类型相容。发生主键或唯一键冲突时，`INSERT ... ON DUPLICATE KEY UPDATE` 可以改为更新；`REPLACE` 的语义涉及删除冲突行再插入，可能触发外键或触发器行为，不等同于普通更新，应谨慎使用。

`DELETE FROM students` 删除符合条件的行；`TRUNCATE TABLE students` 清空整表，属于 DDL，有隐式提交等限制，不能当作普通可回滚的逐行删除，且可能受到外键引用限制。

### 3.2 查询和条件

```sql
SELECT DISTINCT class_id FROM students;
SELECT name, score FROM students
WHERE score >= 80 AND name LIKE '张%'
ORDER BY score DESC, id ASC
LIMIT 10;
```

- `DISTINCT` 对选出的整行去重。
- `WHERE` 筛选行，可使用比较运算符、`AND`、`OR`、`IN`、`BETWEEN` 和 `IS NULL`。
- `LIKE` 中 `%` 匹配零个或多个字符，`_` 匹配一个字符；实际比较还受排序规则影响。
- `ORDER BY` 指定顺序，`ASC` 为升序，`DESC` 为降序；没有明确排序时，不应依赖返回顺序。
- `LIMIT count OFFSET offset` 控制数量和偏移，偏移从 0 开始。若页码从 1 开始，每页 `page_size` 条，则 `offset = (page - 1) × page_size`；例如每页 10 条的第 3 页使用 `LIMIT 10 OFFSET 20`。分页应使用稳定的排序字段；数据持续变化时，基于偏移的分页仍可能重复或遗漏记录。

### 3.3 分组与聚合

```sql
SELECT class_id, COUNT(*) AS student_count, AVG(score) AS avg_score
FROM students
WHERE class_id IS NOT NULL
GROUP BY class_id
HAVING COUNT(*) >= 2
ORDER BY avg_score DESC;
```

`WHERE` 在分组前筛选行，`HAVING` 筛选分组结果。`COUNT(*)` 统计行数，`COUNT(score)` 只统计 `score` 非 `NULL` 的行；`SUM`、`AVG`、`MIN`、`MAX` 也常用于汇总。非聚合列应满足分组规则；`ONLY_FULL_GROUP_BY` 等 SQL 模式会影响不符合规则的查询是否被接受。

`WITH ROLLUP` 可在分组结果之外增加小计或总计行。例如按班级和年龄分组，再汇总各班及全部学生：

```sql
SELECT class_id, age, COUNT(*) AS student_count,
       GROUPING(class_id) AS is_class_total,
       GROUPING(age) AS is_age_total
FROM students
GROUP BY class_id, age WITH ROLLUP;
```

汇总行中的分组列显示为 `NULL`；数据本身也可能为 `NULL`，因此可用 `GROUPING()` 返回的 `1` 区分汇总列，`0` 表示普通分组值。

## 4. 多表关系与查询

### 4.1 关系和外键

常见的表关系有三种：

- **一对一**：一条记录最多关联另一张表的一条记录。例如人员与其身份证信息；可在身份证表中保存人员 ID，并对该外键添加 `UNIQUE` 约束，避免多条身份证信息指向同一个人。是否允许没有对应记录，还需通过字段约束和业务规则确定。
- **一对多**：一条记录可以关联另一张表的多条记录，例如一个班级有多名学生；通常在“多”的一侧保存另一侧的键。
- **多对多**：双方的一条记录都可能关联对方的多条记录，例如学生选修多门课程，一门课程也有多名学生；通常使用中间表保存双方的键。

外键能阻止无效引用，并通过 `ON UPDATE`、`ON DELETE` 指定父键变化时的行为，例如 `CASCADE`、`SET NULL` 或 `RESTRICT`。类型、索引和引擎等要求应按具体版本检查。

下面的图表示一个班级可以对应多名学生；`class_id` 为空时学生暂未关联班级。

```mermaid
erDiagram
    CLASSES o|--o{ STUDENTS : "包含"
    CLASSES {
        int id PK
        varchar name
    }
    STUDENTS {
        int id PK
        int class_id FK
        varchar name
    }
```

```sql
-- 先查看约束名，再删除约束。
SHOW CREATE TABLE students;
ALTER TABLE students DROP FOREIGN KEY fk_student_class;
ALTER TABLE students ADD CONSTRAINT fk_student_class
    FOREIGN KEY (class_id) REFERENCES classes(id)
    ON UPDATE CASCADE ON DELETE SET NULL;
```

### 4.2 连接查询

```sql
-- 内连接只保留满足连接条件的组合。
SELECT s.name, c.name AS class_name
FROM students AS s
JOIN classes AS c ON s.class_id = c.id;

-- 左连接保留左表中的行；未匹配的右表列为 NULL。
SELECT c.name AS class_name, s.name AS student_name
FROM classes AS c
LEFT JOIN students AS s ON s.class_id = c.id;
```

`INNER JOIN` 保留匹配的组合；`LEFT JOIN` 保留左表的所有行，`RIGHT JOIN` 保留右表的所有行。连接条件遗漏可能产生笛卡尔积。对右表的过滤写在 `WHERE` 中时，可能过滤掉左连接产生的 `NULL` 行；是否应放在 `ON` 中取决于预期结果。

`NATURAL JOIN` 自动使用同名列，表结构变化可能改变连接条件；明确写出 `ON` 通常更易维护。内连接不一定是等值连接，也可以使用其他条件。

### 4.3 子查询和联合查询

子查询是在另一条语句中使用的查询。按结果和位置，可作为单个值、`IN` 的候选集合或 `FROM` 中的派生表；`EXISTS` 则判断子查询是否存在行。

```sql
SELECT name FROM students
WHERE class_id IN (SELECT id FROM classes WHERE name = '一班');

SELECT c.name FROM classes AS c
WHERE EXISTS (SELECT 1 FROM students AS s WHERE s.class_id = c.id);

SELECT class_id, avg_score
FROM (SELECT class_id, AVG(score) AS avg_score
      FROM students GROUP BY class_id) AS summary;
```

`NOT IN` 遇到包含 `NULL` 的结果时可能得到未知值，应特别检查；需要表达“不存在”时，可考虑 `NOT EXISTS`。`ANY` / `SOME` 表示与至少一个结果满足比较，`ALL` 表示与所有结果满足比较；空集合和 `NULL` 会影响结果。

```sql
SELECT name FROM classes WHERE id = 1
UNION ALL
SELECT name FROM classes WHERE id = 2;
```

`UNION ALL` 保留重复行；`UNION` 默认去重。各查询的列数须相同，对应列类型应兼容；需要最终顺序时，在整个联合查询后指定 `ORDER BY`。

## 5. 存储引擎与事务

### 5.1 存储引擎

存储引擎决定表的数据存储和操作方式。`SHOW ENGINES;` 可查看当前服务器支持的引擎。InnoDB 支持事务和外键，是 MySQL 8.0 的默认引擎；MyISAM 不提供事务和外键支持。旧资料对物理文件布局的描述依赖版本和配置，不能用于推断当前 InnoDB 的实际布局。

### 5.2 事务控制

事务把多个操作作为一个工作单元处理。以转账为例，扣款和入账应一起提交或一起回滚：

```sql
START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE id = 1 AND balance >= 100;
-- 应用需要检查上一条语句影响的行数，再确认收款账户存在。
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
-- 出现错误、账户不存在或余额不足时，应用应执行 ROLLBACK。
```

这是事务流程示意，`accounts` 需自行创建；仅依赖上面几条语句不能自动检查业务条件。应用必须检查每一步结果并处理异常，必要时回滚。表须使用支持事务的引擎。

- `START TRANSACTION` 开始事务；`COMMIT` 提交；`ROLLBACK` 撤销当前事务中可回滚的修改。
- 自动提交模式下，普通单条语句通常各自提交；显式事务可以组合多条语句。
- `SAVEPOINT point_name` 设置保存点，`ROLLBACK TO SAVEPOINT point_name` 回退到该点但不结束事务。
- 一些 DDL 会导致隐式提交，不能假设所有操作都能通过 `ROLLBACK` 撤销。

ACID 分别是原子性、一致性、隔离性和持久性。隔离性并不意味着所有并发操作互不影响：具体可见性与并发异常取决于隔离级别、锁和访问方式。

## 6. 视图、触发器与数据库编程

### 6.1 视图

视图为查询保存一个命名定义，使用时可以像表一样查询；普通视图不独立保存一份结果数据。它可简化常用查询，但并非所有视图都可更新。

```sql
CREATE OR REPLACE VIEW class_scores AS
SELECT class_id, AVG(score) AS avg_score
FROM students GROUP BY class_id;
SELECT * FROM class_scores;
SHOW CREATE VIEW class_scores;
DROP VIEW class_scores;
```

MySQL 可使用 `MERGE` 或 `TEMPTABLE` 等算法处理视图；具体可用性受定义影响，不应假定所有视图都采用同一种执行方式。

### 6.2 触发器

触发器在表上的 `INSERT`、`UPDATE` 或 `DELETE` 事件发生前或后，按受影响行执行。可用 `NEW` 和 `OLD` 引用相应的新值、旧值：插入只有 `NEW`，删除只有 `OLD`，更新两者都有。

```sql
DELIMITER //
CREATE TRIGGER students_check_score
BEFORE INSERT ON students FOR EACH ROW
BEGIN
    IF NEW.score < 0 OR NEW.score > 100 THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = '成绩必须在 0 到 100 之间';
    END IF;
END//
DELIMITER ;

SHOW TRIGGERS;
SHOW CREATE TRIGGER students_check_score;
DROP TRIGGER students_check_score;
```

`DELIMITER` 是 mysql 客户端命令，用于避免过程体内部的分号提前结束输入，并非服务器 SQL。触发器使写入产生隐含行为，应记录并测试；上例只校验插入，更新还需要另行设计。

### 6.3 变量和函数

```sql
SELECT VERSION(), DATABASE();
SET @threshold = 80;
SELECT name, score FROM students WHERE score >= @threshold;
SHOW VARIABLES LIKE 'autocommit';
```

`@threshold` 是当前连接的用户变量；系统变量可具有会话或全局作用域，设置权限和对已有连接的影响取决于变量。常用函数包括 `UPPER`、`LOWER`、`TRIM`、`ROUND`、`NOW` 和聚合函数；应根据返回类型与 `NULL` 行为选择。`MD5` 是摘要函数，不适合单独用于密码存储；密码应由应用使用专门的密码哈希方案处理。

常用函数示例：

```sql
SELECT CHAR_LENGTH('数据库'),          -- 字符数；LENGTH 则返回字节数
       CONCAT('My', 'SQL'),           -- 拼接字符串
       SUBSTRING('MySQL', 3, 3),      -- 从第 3 个字符起取 3 个字符
       INSTR('MySQL', 'SQL'),         -- 返回首次出现的位置，未找到返回 0
       DATEDIFF('2026-01-05', '2026-01-01'),
       DATE_ADD('2026-01-01', INTERVAL 7 DAY),
       ABS(-3), CEILING(2.1), FLOOR(2.9), MOD(7, 3);
```

`DATEDIFF` 计算前一个日期减后一个日期的天数；`DATE_ADD` 按指定单位增加时间间隔。`ABS` 求绝对值，`CEILING` 向上取整，`FLOOR` 向下取整，`MOD` 求余数。函数对 `NULL` 的处理各有规定，例如 `CONCAT` 有 `NULL` 参数时结果为 `NULL`。

### 6.4 存储函数和存储过程

存储函数可在表达式中调用并通过 `RETURN` 返回值；存储过程使用 `CALL` 调用。过程参数中，`IN` 把值传入过程，`OUT` 把过程赋的值传出，`INOUT` 先传入初值，再把过程修改后的值传出。`OUT` 和 `INOUT` 通常通过变量接收结果。二者都有权限、数据访问和复制等限制。

```sql
DELIMITER //
CREATE FUNCTION score_level(p_score DECIMAL(5,2))
RETURNS VARCHAR(10) DETERMINISTIC
BEGIN
    IF p_score IS NULL THEN RETURN '未知'; END IF;
    IF p_score >= 60 THEN RETURN '及格'; END IF;
    RETURN '不及格';
END//

CREATE PROCEDURE count_students(IN p_class_id INT, OUT p_count BIGINT)
BEGIN
    SELECT COUNT(*) INTO p_count FROM students WHERE class_id = p_class_id;
END//
DELIMITER ;

SELECT score_level(85);
CALL count_students(1, @student_count);
SELECT @student_count;
DROP PROCEDURE count_students;
DROP FUNCTION score_level;
```

`DECLARE` 定义的局部变量在所在复合语句块内有效；`IF`、`WHILE` 等流程控制用于存储程序中。创建函数可能需要额外权限或服务器配置，生产使用前应结合部署环境核实。

## 7. 管理与维护

### 7.1 用户和权限

```sql
CREATE USER 'reporter'@'localhost' IDENTIFIED BY '替换为安全密码';
GRANT SELECT ON school.* TO 'reporter'@'localhost';
SHOW GRANTS FOR 'reporter'@'localhost';
REVOKE SELECT ON school.* FROM 'reporter'@'localhost';
DROP USER 'reporter'@'localhost';
```

MySQL 账户由用户名和主机部分共同标识。只授予工作所需的权限，并根据实际连接来源配置主机；示例密码仅为占位符，避免将真实凭据提交到脚本或版本库。具体认证插件和账户设置依版本与环境而定。

### 7.2 备份与恢复

`mysqldump` 生成逻辑备份，通常包含重建表和数据的 SQL；下面的命令在操作系统终端执行：

```bash
mysqldump -u backup_user -p --single-transaction school > school.sql
mysql -u restore_user -p school < school.sql
```

`--single-transaction` 适合备份事务表的一致性快照，但不能保证非事务表一致，也应避免备份期间并发执行影响相关表结构的 DDL。是否包含触发器、存储过程、事件等对象取决于选项和版本，应检查备份内容；恢复示例假定目标数据库已存在且账户具有所需权限。定期在隔离环境执行恢复演练，验证备份可用。

`SELECT ... INTO OUTFILE` 在服务器端写文件；`LOAD DATA [LOCAL] INFILE` 从服务器或客户端读取数据，涉及权限、路径、`secure_file_priv` 与 `LOCAL` 配置。导入导出时字段分隔符、引号、转义和换行设置必须一致。

`CREATE TABLE new_table LIKE old_table` 可复制表定义，但有外键等例外；`CREATE TABLE ... SELECT` 根据查询结果创建并填充新表，也不应视为完整备份。实际复制结果可用 `SHOW CREATE TABLE` 验证。

## 参考资料

- [MySQL 8.0 参考手册](https://dev.mysql.com/doc/refman/8.0/en/)
- [数据类型](https://dev.mysql.com/doc/refman/8.0/en/data-types.html)、[字符集与排序规则](https://dev.mysql.com/doc/refman/8.0/en/charset.html)
- [外键约束](https://dev.mysql.com/doc/refman/8.0/en/create-table-foreign-keys.html)、[事务语句](https://dev.mysql.com/doc/refman/8.0/en/commit.html)、[隐式提交](https://dev.mysql.com/doc/refman/8.0/en/implicit-commit.html)
- [视图](https://dev.mysql.com/doc/refman/8.0/en/views.html)、[触发器](https://dev.mysql.com/doc/refman/8.0/en/triggers.html)、[存储程序](https://dev.mysql.com/doc/refman/8.0/en/stored-programs-defining.html)
- [mysqldump](https://dev.mysql.com/doc/refman/8.0/en/mysqldump.html)、[账户管理](https://dev.mysql.com/doc/refman/8.0/en/account-management-sql.html)
