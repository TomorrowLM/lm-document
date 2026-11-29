# MySQL 学习笔记

本文面向初学者，以 MySQL 8.0 为参考版本。不同小版本、SQL 模式、权限和存储引擎可能影响行为；使用 `SELECT VERSION();` 查看服务器版本。本文示例**未在 MySQL 实例中实测**，预期结果供学习参考，执行前请在测试环境验证。

已参考 Oracle 官方 MySQL 8.0 手册核对 `ALTER TABLE ... MODIFY`、`GROUPING()` 与 `ROLLUP`、DDL 隐式提交、`mysqldump --single-transaction` 和日期时间类型的基本行为。外键具体限制、数值类型版本差异、备份权限和对象导出选项、账户认证配置尚未逐项核实，请对照实际环境和文末资料检查。

除特别标注的独立示意外，下面按章节顺序在全新测试库 `school` 中执行；不要重复执行建表或插入语句。示例中的 SQL 通常以分号结尾，客户端会显示查询结果或受影响行数；具体提示随客户端而异。

## 1. 数据库与 MySQL 入门


### 1.1 数据库解决什么问题

数据库管理系统（DBMS）用于管理和查询数据；关系型数据库使用表及其关系组织数据。MySQL 是一种数据库管理系统。

### 1.2 数据库、表、行和列

数据库包含表，表由列（字段）定义数据，每一行是一条记录。例如学生表的一行可以记录一名学生的姓名和成绩。数据库与 `SCHEMA` 在 MySQL 中通常可互换使用。

### 1.3 MySQL 服务端与客户端

MySQL 服务端管理数据库，客户端连接服务端并发送操作请求。
```mermaid
flowchart LR
    Client[客户端] --> Server[MySQL 服务端]
    Server --> DB[数据库]
    DB --> Table[数据表]
    Table --> Row[行：一条记录]
    Table --> Column[列：字段定义]
```

### 1.4 SQL 是什么

SQL 是操作数据库的语言：`CREATE`、`ALTER` 等 DDL 定义结构；`INSERT`、`UPDATE`、`DELETE` 修改数据；`SELECT` 查询；`GRANT`、`REVOKE` 管理权限；`COMMIT`、`ROLLBACK` 控制事务。

## 2. 连接 MySQL 与操作数据库


### 2.1 连接 MySQL

在操作系统终端连接已有的 MySQL 服务，账号和地址请替换为实际值：

```bash
# -p 不直接附加密码，客户端会交互式提示输入。
mysql -h 127.0.0.1 -P 3306 -u app_user -p
```

`-h` 是主机，`-P` 是端口，`-u` 是用户；连接成功后进入 MySQL 客户端。连接失败时检查服务、网络和账户权限。以下 SQL 在客户端执行，需要相应权限：

### 2.2 查看、创建和选择数据库

以下 SQL 在客户端执行，需要相应权限：
```sql
SELECT VERSION();                             -- 返回服务器版本
SHOW DATABASES;                               -- 列出有权查看的数据库
CREATE DATABASE school CHARACTER SET utf8mb4; -- 创建练习库
USE school;                                   -- 选择后续操作的数据库
SELECT DATABASE();                            -- 返回当前库名 school
SHOW TABLES;                                  -- 新库中通常没有表
```
已有同名库时创建会失败；请使用独立测试环境。

### 2.3 查看数据库定义与删除数据库

`SHOW CREATE DATABASE school;` 查看库的创建定义。`DROP DATABASE school;` 会删除库和其中对象，确认目标及备份后才使用；不要在本文示例执行中途删除。

## 3. 认识并创建数据表


### 3.1 表结构：字段名、数据类型和记录

表由列和行组成：字段名标识列，数据类型决定列可存储的值和操作方式，每一行是一条记录。

### 3.2 常用数据类型

建表时要为每列指定类型，它决定可存储的值和操作方式。

| 类型 | 用途与限制 |
| --- | --- |
| `TINYINT`、`SMALLINT`、`MEDIUMINT`、`INT`、`BIGINT` | 整数，按范围选择；`UNSIGNED` 表示非负，显示宽度不代表取值范围 |
| `DECIMAL(M,D)` | 精确十进制，例如金额；M 是总位数，D 是小数位数 |
| `FLOAT`、`DOUBLE` | 近似浮点数，可能有精度误差 |
| `CHAR`、`VARCHAR`、`TEXT` | 分别适合定长、变长和较长文本；实际长度限制受字符集等因素影响 |
| `BINARY`、`VARBINARY`、`BLOB` | 二进制字节，比较方式与文本不同 |
| `DATE`、`TIME`、`DATETIME`、`TIMESTAMP`、`YEAR` | 日期时间；`TIMESTAMP` 涉及会话时区转换，范围不同于 `DATETIME` |
| `ENUM`、`SET` | 从预设值选一个或多个；变更候选值需要评估表结构维护成本 |

![原资料：常用列类型分类](img/mysql/sNtUht.png)
旧教材中的整数显示宽度、`ZEROFILL`、`FLOAT(M,D)` 和两位 `YEAR` 存在版本差异或已弃用，不建议作为新设计基础。

### 3.3 创建第一张表

先创建一张简单的学生表，后面再学习约束与表之间的关系。列名后的类型是对输入数据的要求；`NULL` 表示缺失或未知。

```sql
CREATE TABLE students (
    id INT,             -- 学生编号
    name VARCHAR(100),  -- 姓名，最多 100 个字符
    age INT             -- 年龄
);
```

这条语句创建空表，不返回数据行；重复创建同名表会报错。`INT` 存储整数，`VARCHAR(100)` 存储最长 100 个字符的字符串。此时表尚未限制重复编号，也不会自动生成编号；表使用数据库或服务器的默认存储引擎和字符集。

![原资料：创建数据表并查看表列表](img/mysql/sNNtrF.png)

图片来自旧资料，表和字段与本例不同；图中旧写法 `utf8` 不等于本例推荐的 `utf8mb4`。

### 3.4 查看表及表结构

```sql
SHOW TABLES;                           -- 列出当前库中的表
DESCRIBE students;                     -- 查看列、类型及属性
SHOW CREATE TABLE students;            -- 查看完整创建定义
```

### 3.5 修改、重命名和删除表

```sql
ALTER TABLE students ADD COLUMN email VARCHAR(200);
ALTER TABLE students MODIFY COLUMN email VARCHAR(255);
ALTER TABLE students CHANGE COLUMN email contact_email VARCHAR(255);
ALTER TABLE students DROP COLUMN contact_email;
```
`ADD` 增列，`MODIFY` 更改列定义，`CHANGE` 可同时更名，`DROP COLUMN` 删除列及其数据。`MODIFY` 和 `CHANGE` 重写列定义时，要保留需要的类型及属性；改表可能耗时、锁表或丢失数据。表也可用 `ALTER TABLE students RENAME TO students_archive;` 重命名，改回时使用 `ALTER TABLE students_archive RENAME TO students;`。`DROP TABLE table_name;` 删除整张表及其数据，可能受外键影响；这些删除与重命名语句仅作说明，不属于本例执行流程。

为后续练习增加成绩、班级编号和创建时间三个字段。班级编号此时只是普通整数列，第 7 章再介绍它与班级表的关系。

```sql
ALTER TABLE students
    ADD COLUMN score DECIMAL(5, 2),    -- 最多 5 位数字，其中 2 位小数
    ADD COLUMN class_id INT UNSIGNED,  -- 班级编号，允许暂时为空
    ADD COLUMN created_at DATETIME;    -- 记录创建时间
```

后续事务和外键示例需要支持事务与外键的 InnoDB 存储引擎。如果默认引擎不是 InnoDB，应在测试环境确认后执行 `ALTER TABLE students ENGINE = InnoDB;`。第 8 章介绍存储引擎。

## 4. 数据的增删改查


### 4.1 插入数据：INSERT

`INSERT` 接收列名和值，成功后客户端显示受影响行数；显式列名能避免依赖列顺序。未指定的列此处为 `NULL`。

```sql
INSERT INTO students (id, name, class_id, age, score) VALUES
    (1, '张三', 1, 20, 85.50),
    (2, '李四', 1, 22, 91.00),
    (3, '王五', 2, NULL, 78.00);
```

![原资料：插入数据及受影响行数](img/mysql/sNUgS0.png)

图片仅说明插入写法，图中数据与本文无关；省略列名时值须与表列顺序匹配，且可能违反约束。`INSERT ... SELECT` 可把查询结果写入已有表，目标列和查询结果数量、类型须兼容。唯一键冲突时可考虑 `INSERT ... ON DUPLICATE KEY UPDATE`；`REPLACE` 涉及删除冲突行后插入，可能影响外键或触发器，并非普通更新。

### 4.2 查询数据：SELECT

`SELECT` 从指定表中读取需要的列，返回结果集；`*` 表示所有列。

```sql
SELECT * FROM students;          -- 查看全部列和行
SELECT name, score FROM students; -- 查看所有学生的姓名和成绩
```

### 4.3 按条件筛选：WHERE、NULL、LIKE

`WHERE` 逐行筛选，可用比较运算符、`AND`、`OR`、`IN`、`BETWEEN`。`LIKE` 的 `%` 匹配零个或多个字符，`_` 匹配一个字符，比较还受排序规则影响。
`NULL` 与 0、空字符串不同；判断未知值用 `IS NULL` 或 `IS NOT NULL`。

```sql
SELECT name, score FROM students WHERE id = 1; -- 返回张三及 85.50
SELECT name FROM students WHERE age IS NULL;   -- 返回王五
SELECT name FROM students WHERE name LIKE '张%'; -- 返回张三
```

### 4.4 排序、去重和分页

`DISTINCT` 对选出的整行去重。`ORDER BY` 的 `ASC` 是升序、`DESC` 是降序；不指定排序时结果顺序不保证。
`LIMIT count OFFSET offset` 限制数量与偏移，从 0 开始；每页 10 行、第 3 页为 `LIMIT 10 OFFSET 20`。分页应指定稳定排序，数据变化时偏移分页仍可能重复或遗漏。

```sql
SELECT DISTINCT class_id FROM students; -- 返回不重复的班级编号 1、2
SELECT name, score FROM students
ORDER BY score DESC, id ASC              -- 成绩相同时按编号升序
LIMIT 2 OFFSET 0;                        -- 返回成绩最高的两人
```

### 4.5 修改与删除数据：UPDATE、DELETE

```sql
SELECT * FROM students WHERE id = 1; -- 先确认目标
UPDATE students SET score = 90.00 WHERE id = 1;
SELECT * FROM students WHERE id = 3;
DELETE FROM students WHERE id = 3;
```

更新把张三的成绩改为 90.00，删除移除王五；客户端报告受影响行数。省略 `WHERE` 会影响全部行，操作前先用相同条件查询。后续学生表保留张三和李四，均属班级 1，成绩分别为 90.00 和 91.00。

`DELETE FROM students` 会删除所有行；`TRUNCATE TABLE students` 清空整表，属于 DDL，有隐式提交等限制，不能当作可回滚的逐行删除，还可能受外键限制。这两条仅供认识，不在本例中执行。

## 5. 约束与表设计


### 5.1 为什么需要约束

约束让数据库检查数据规则。先检查数据是否符合规则，再添加约束；已有数据不符合时修改可能失败。


### 5.2 非空与默认值：NOT NULL、DEFAULT

- `NOT NULL` 禁止缺失值；`DEFAULT` 为未提供的值指定默认值。未知值不等于 0 或空字符串。

### 5.3 唯一标识：主键、唯一键和自增

- `PRIMARY KEY` 唯一标识记录且不能为 `NULL`；一表最多一个主键，可以包含多列。
- `UNIQUE` 约束唯一性；MySQL 唯一索引允许多个 `NULL`，与主键不同。
- `AUTO_INCREMENT` 生成整数编号，通常用于主键；编号不保证连续，也不代表业务时间顺序。
- 外键约束表间引用，第 7 章介绍。

### 5.4 字符集与排序规则

字符集决定字符编码，排序规则决定字符串比较和排序；`utf8mb4` 支持完整 Unicode。默认配置因环境而异，可用 `SHOW CHARACTER SET;`、`SHOW COLLATION;` 查看；转换已有数据前应评估兼容性并验证备份。

### 5.5 修改已有列和约束

```sql
-- 先补齐已有行，避免将 NULL 列改为 NOT NULL 时失败。
UPDATE students SET created_at = CURRENT_TIMESTAMP WHERE created_at IS NULL;
-- 当前 id 唯一且非空，可将其设为自动生成的主键。
ALTER TABLE students MODIFY COLUMN id INT UNSIGNED NOT NULL AUTO_INCREMENT,
    ADD PRIMARY KEY (id),
    MODIFY COLUMN name VARCHAR(100) NOT NULL,
    MODIFY COLUMN created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP;
```

已有行的 `created_at` 起初为 `NULL`，因此先填充再修改结构，避免受 SQL 模式影响而失败。

`CURRENT_TIMESTAMP` 是当前时间；之后插入时省略 `created_at` 才使用默认值。`SHOW CREATE TABLE students;` 可核对最终定义。修改列时必须重述所需属性，添加非空、唯一约束前也要处理已有数据。

## 6. 分组与统计


### 6.1 聚合函数：COUNT、SUM、AVG、MIN、MAX

聚合函数把多行汇总：`COUNT(*)` 数行，`COUNT(score)` 只数非 `NULL` 成绩，`SUM`、`AVG`、`MIN`、`MAX` 分别求和、平均、最小和最大。

### 6.2 分组：GROUP BY

`GROUP BY` 将满足条件的行按指定列分组，聚合函数分别计算各组；下面的示例同时使用 `HAVING` 筛选分组。
```sql
SELECT class_id, COUNT(*) AS student_count, AVG(score) AS avg_score
FROM students
WHERE class_id IS NOT NULL  -- 分组前过滤原始行
GROUP BY class_id
HAVING COUNT(*) >= 2        -- 分组后过滤汇总结果
ORDER BY avg_score DESC;
```

输入是当前学生记录；结果一行：班级 1、人数 2、平均成绩 90.500000（显示精度可能不同）。`WHERE` 过滤行，`HAVING` 过滤组；非聚合列须满足分组规则，`ONLY_FULL_GROUP_BY` 等模式会影响查询是否合法。

### 6.3 筛选分组：HAVING

`HAVING` 在分组后筛选汇总结果；上例保留人数至少为 2 的班级。`WHERE` 则在分组前筛选原始行。

### 6.4 小计和总计：WITH ROLLUP

`WITH ROLLUP` 添加小计和总计，`GROUPING()` 区分汇总产生的 `NULL` 和数据本身的 `NULL`：

```sql
SELECT class_id, age, COUNT(*) AS student_count,
       GROUPING(class_id) AS is_class_total,
       GROUPING(age) AS is_age_total
FROM students
GROUP BY class_id, age WITH ROLLUP;
```

结果包含按班级和年龄的明细组、班级小计及总计；标记为 1 表示对应列是汇总值，0 表示普通分组值。

## 7. 多表关系与查询


### 7.1 一对一、一对多和多对多

一对一可在一侧的外键上加 `UNIQUE`；一对多通常在多的一侧保存另一侧的键；多对多通常用中间表记录双方的键。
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

### 7.2 外键：建立并约束表之间的关系

下面创建班级表，再给学生表添加外键。已存在的班级编号 1 必须能在父表找到。
```sql
CREATE TABLE classes (
    id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL UNIQUE
) ENGINE = InnoDB DEFAULT CHARSET = utf8mb4;
INSERT INTO classes (id, name) VALUES (1, '一班'), (2, '二班');
ALTER TABLE students ADD CONSTRAINT fk_student_class
    FOREIGN KEY (class_id) REFERENCES classes(id)
    ON UPDATE CASCADE ON DELETE SET NULL;
SHOW CREATE TABLE students;
```

外键检查非空 `class_id` 是否引用班级；父键更新时 `CASCADE` 级联更新，删除班级时 `SET NULL` 解除关联，所以子列必须允许 `NULL`。`RESTRICT` 可阻止相应操作；类型、索引和引擎的具体要求需按版本核实。查看约束后可用 `ALTER TABLE students DROP FOREIGN KEY fk_student_class;` 删除；要继续本文应重新执行上面的 `ADD CONSTRAINT`。这些删除和重建语句仅供练习。

### 7.3 内连接与外连接

```sql
-- 内连接只返回匹配的学生和班级。
SELECT s.name, c.name AS class_name
FROM students AS s JOIN classes AS c ON s.class_id = c.id;

-- 左连接保留每个班级，未匹配的学生列为 NULL。
SELECT c.name AS class_name, s.name AS student_name
FROM classes AS c LEFT JOIN students AS s ON s.class_id = c.id;
```

第一条返回张三、一班和李四、一班；第二条还返回二班及 `NULL` 学生名。`AS` 给表或列起别名。`RIGHT JOIN` 保留右表所有行；遗漏连接条件可能产生笛卡尔积。把右表过滤条件放在 `WHERE` 中可能过滤掉未匹配行，放在 `ON` 中的含义不同。`NATURAL JOIN` 自动使用同名列，结构变化可能改变结果，显式 `ON` 更清楚；内连接也可以使用非等值条件。

### 7.4 子查询与 EXISTS

子查询是嵌入另一语句的查询，可返回单值、候选集合或作为 `FROM` 的派生表；`EXISTS` 检查是否存在行。

```sql
SELECT name FROM students
WHERE class_id IN (SELECT id FROM classes WHERE name = '一班');
-- 返回张三、李四
SELECT c.name FROM classes AS c
WHERE EXISTS (SELECT 1 FROM students AS s WHERE s.class_id = c.id);
-- 返回一班
SELECT class_id, avg_score
FROM (SELECT class_id, AVG(score) AS avg_score
      FROM students GROUP BY class_id) AS summary;
-- 返回班级 1 的平均成绩
```

`NOT IN` 的候选结果含 `NULL` 时可能产生未知值；表达不存在时可考虑 `NOT EXISTS`。`ANY` / `SOME` 表示至少一个比较成立，`ALL` 表示全部成立；空集合和 `NULL` 影响判断。

### 7.5 联合查询：UNION

```sql
SELECT name FROM classes WHERE id = 1
UNION ALL
SELECT name FROM classes WHERE id = 2;
```

联合查询返回一班、二班；`UNION ALL` 保留重复行，`UNION` 默认去重。各查询列数须相同、对应类型须兼容；需要最终顺序时在整个联合查询后指定 `ORDER BY`。

## 8. 存储引擎与事务


### 8.1 存储引擎：InnoDB 与 MyISAM

存储引擎负责表的存储和操作；`SHOW ENGINES;` 返回服务器可用引擎。InnoDB 是 MySQL 8.0 默认引擎，支持事务和外键；MyISAM 不提供事务和外键支持。物理文件布局依版本和配置变化。

### 8.2 事务解决什么问题

事务把多个操作作为工作单元。以下是独立的转账流程示意，`accounts` 未在本文创建，不能直接接着运行：

```sql
START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE id = 1 AND balance >= 100;
-- 应用必须检查受影响行数；失败则回滚，不执行下一步。
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
-- 应用检查收款账户存在且更新成功，才能提交。
COMMIT;
-- 任一步失败时应执行 ROLLBACK，而不是 COMMIT。
```

### 8.3 提交、回滚与保存点

`START TRANSACTION` 开始，`COMMIT` 提交，`ROLLBACK` 撤销可回滚修改；应用须检查每步结果及异常，表也须支持事务。自动提交下普通单条语句通常各自提交。`SAVEPOINT point_name` 设置保存点，`ROLLBACK TO SAVEPOINT point_name` 回退到该点但不结束事务。一些 DDL 会隐式提交，不能假设所有操作均可回滚。

### 8.4 事务的 ACID 特性

ACID 描述事务的四个方面：

- **原子性**：可回滚的扣款和入账整体提交或撤销。
- **一致性**：事务前后满足业务约束；数据库约束和应用检查共同维护。
- **隔离性**：并发事务的可见性受隔离级别、锁和访问方式约束，并非完全互不影响。
- **持久性**：提交后更改应在正常恢复后仍可见，实际保障依赖配置及存储环境。

## 9. 数据库对象与编程


### 9.1 视图

视图保存一个命名查询定义，普通视图不独立保存结果，可简化常用查询；并非所有视图可更新。

```sql
CREATE OR REPLACE VIEW class_scores AS
SELECT class_id, AVG(score) AS avg_score FROM students GROUP BY class_id;
SELECT * FROM class_scores;       -- 返回班级 1 和平均成绩 90.5
SHOW CREATE VIEW class_scores;    -- 返回视图定义
DROP VIEW class_scores;           -- 删除视图，不删除学生表
```

MySQL 可使用 `MERGE` 或 `TEMPTABLE` 等算法，具体可用性取决于定义。

### 9.2 触发器

触发器在表的 `INSERT`、`UPDATE` 或 `DELETE` 前或后，对每个受影响行执行。插入可用 `NEW`，删除可用 `OLD`，更新可用两者。下面只校验插入成绩，更新需要另行设计：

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

输入不在 0 至 100 的非空成绩时触发错误；`NULL` 不会满足此判断。`DELIMITER` 是 mysql 客户端命令，避免过程体内部的分号提前结束输入，不是服务器 SQL。触发器引入隐含写入行为，应记录并测试。

### 9.3 变量与常用函数

```sql
SELECT VERSION(), DATABASE();
SET @threshold = 80;                  -- 当前连接的用户变量
SELECT name, score FROM students WHERE score >= @threshold;
SHOW VARIABLES LIKE 'autocommit';     -- 查看系统变量
SELECT CHAR_LENGTH('数据库'), CONCAT('My', 'SQL'),
       SUBSTRING('MySQL', 3, 3), INSTR('MySQL', 'SQL'),
       DATEDIFF('2026-01-05', '2026-01-01'),
       DATE_ADD('2026-01-01', INTERVAL 7 DAY),
       ABS(-3), CEILING(2.1), FLOOR(2.9), MOD(7, 3);
```

阈值查询返回张三和李四。`CHAR_LENGTH` 返回字符数，`LENGTH` 返回字节数；`CONCAT` 拼接，参数含 `NULL` 时返回 `NULL`；`SUBSTRING` 截取，`INSTR` 返回首次位置，未找到为 0。`DATEDIFF` 返回前一日期减后一日期的天数，`DATE_ADD` 按单位加时间；`ABS` 求绝对值，`CEILING` 向上取整，`FLOOR` 向下取整，`MOD` 求余。`UPPER`、`LOWER`、`TRIM`、`ROUND`、`NOW` 也是常用函数。系统变量可有会话或全局作用域，权限及影响取决于变量。`MD5` 是摘要函数，不适合单独存储密码；应用应使用专门的密码哈希方案。

### 9.4 存储函数与存储过程

存储函数在表达式中调用并用 `RETURN` 返回值；存储过程通过 `CALL` 调用。`IN` 传入，`OUT` 传出，`INOUT` 先传入再传出；后两者通常用变量接收。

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
SELECT score_level(85);              -- 返回及格
CALL count_students(1, @student_count);
SELECT @student_count;               -- 返回 2
DROP PROCEDURE count_students;
DROP FUNCTION score_level;
```

创建函数可能需要额外权限或服务器配置；函数和过程还受数据访问与复制规则约束。`DECLARE` 定义块内局部变量，`IF`、`WHILE` 可用于流程控制，实际限制需结合部署环境核实。

## 10. 数据库管理与维护


### 10.1 用户与权限

MySQL 账户由用户名和主机共同标识。以下需有管理账户的权限；密码是占位符，不要提交真实凭据。

```sql
CREATE USER 'reporter'@'localhost' IDENTIFIED BY '替换为安全密码';
GRANT SELECT ON school.* TO 'reporter'@'localhost';
SHOW GRANTS FOR 'reporter'@'localhost'; -- 查看授权
REVOKE SELECT ON school.* FROM 'reporter'@'localhost';
DROP USER 'reporter'@'localhost';
```

依次创建、授权查询、查看、撤销权限并删除练习账户。只授予所需权限，主机应匹配实际来源；认证插件和设置取决于版本与环境。

### 10.2 备份与恢复

`mysqldump` 生成包含重建数据的 SQL 的逻辑备份，以下在操作系统终端执行，账号需相应权限：

```bash
mysqldump -u backup_user -p --single-transaction school > school.sql
mysql -u restore_user -p school < school.sql
```

第一条将库导出到本地文件，第二条将文件输入已存在的目标库。`--single-transaction` 适用于事务表一致性快照，不保证非事务表一致；备份时避免并发执行影响相关表结构的 DDL。触发器、过程、事件等是否导出取决于选项和版本，应检查备份内容并定期在隔离环境演练恢复。

### 10.3 表复制和数据导入导出

`SELECT ... INTO OUTFILE` 在服务器端写文件，`LOAD DATA [LOCAL] INFILE` 从服务器或客户端读数据；权限、路径、`secure_file_priv` 和 `LOCAL` 配置会限制操作，分隔符、引号、转义和换行必须一致。`CREATE TABLE new_table LIKE old_table` 可复制定义但有外键等例外；`CREATE TABLE ... SELECT` 根据查询结果创建并填充表，两者都不是完整备份，使用 `SHOW CREATE TABLE` 检查结果。

## 参考资料

- [MySQL 8.0 参考手册](https://dev.mysql.com/doc/refman/8.0/en/)
- [数据类型](https://dev.mysql.com/doc/refman/8.0/en/data-types.html)、[字符集与排序规则](https://dev.mysql.com/doc/refman/8.0/en/charset.html)
- [修改表结构](https://dev.mysql.com/doc/refman/8.0/en/alter-table.html)、[分组汇总](https://dev.mysql.com/doc/refman/8.0/en/group-by-modifiers.html)、[外键约束](https://dev.mysql.com/doc/refman/8.0/en/create-table-foreign-keys.html)
- [事务语句](https://dev.mysql.com/doc/refman/8.0/en/commit.html)、[隐式提交](https://dev.mysql.com/doc/refman/8.0/en/implicit-commit.html)
- [视图](https://dev.mysql.com/doc/refman/8.0/en/views.html)、[触发器](https://dev.mysql.com/doc/refman/8.0/en/triggers.html)、[存储程序](https://dev.mysql.com/doc/refman/8.0/en/stored-programs-defining.html)
- [mysqldump](https://dev.mysql.com/doc/refman/8.0/en/mysqldump.html)、[账户管理](https://dev.mysql.com/doc/refman/8.0/en/account-management-sql.html)
- 原文已核对的 Oracle 官方手册：[ALTER TABLE](https://docs.oracle.com/cd/E17952_01/mysql-8.0-en/alter-table.html)、[分组汇总](https://docs.oracle.com/cd/E17952_01/mysql-8.0-en/group-by-modifiers.html)、[隐式提交](https://docs.oracle.com/cd/E17952_01/mysql-8.0-en/implicit-commit.html)、[mysqldump](https://docs.oracle.com/cd/E17952_01/mysql-8.0-en/mysqldump.html)、[日期时间类型](https://docs.oracle.com/cd/E17952_01/mysql-8.0-en/datetime.html)。
