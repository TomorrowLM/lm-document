# 关系型数据库通用知识

本章介绍关系型数据库中的表、查询、约束、事务、迁移和应用访问，并简要比较其他数据模型。SQL 示例用于说明概念；类型、语法及行为以所用数据库的版本为准。

## 1. 为什么需要数据库

程序运行时可以把数据放在内存里，但程序退出后，内存中的数据通常就消失了；多个应用进程也不会自动共享各自的内存。数据库管理系统（DBMS）是管理数据及访问权限的软件；数据库则是它组织和保存的数据及其结构。应用借助 DBMS 在不同运行期间读取数据，也可以让多个进程访问同一份持久化记录。

应用一般通过客户端、驱动或软件开发工具包（SDK）向数据库发送请求。数据库可以是独立服务，也可以是嵌入应用的本地数据库库。数据库的并发、备份和故障恢复能力随产品而异，选型时要按需求核实。

## 2. 认识关系型数据库与数据表

关系型数据库以表组织数据：列定义字段及类型，行表示一条记录。数据库或 schema 用于组织表，具体层级因产品而异。客户端供用户或程序发出请求；数据库服务端或嵌入式数据库库处理请求并管理数据。

| 数据种类 | 用途示例 | 选择时考虑 |
| --- | --- | --- |
| 整数 | 编号、数量 | 取值范围 |
| 精确小数 | 金额 | 总位数、小数位与舍入规则 |
| 字符串 | 姓名、标题 | 长度及字符编码 |
| 日期时间 | 创建时间 | 精度、时区及产品行为 |
| 二进制 | 字节数据 | 数据大小及存储方式 |

`NULL` 表示值缺失或未知，不等于 0 或空字符串。各产品对类型名称、范围和长度的实现不同，选择时需查对应文档。

创建表会定义列和约束；修改表结构则可增加、修改或删除列。以下例子建立学生表，并显式提供编号，避免依赖各产品不同的自动编号语法：

```sql
CREATE TABLE students (
    id INTEGER PRIMARY KEY,
    name VARCHAR(80) NOT NULL,
    class_id INTEGER,
    score DECIMAL(5, 2)
);
```

执行后得到空表；此时尚无学生记录。结构修改的具体语法和限制因数据库而异，删除列或表会影响已有数据。

## 3. 数据的增删改查

SQL（结构化查询语言）是关系型数据库常用的操作语言。第 2 节创建的 `students` 表供后续例子使用；除明确说明外，各段 SQL 用于分别说明操作，不要把所有修改语句当作一套连续练习。

```sql
-- 显式指定列和值，避免依赖列的顺序。
INSERT INTO students (id, name, class_id, score)
VALUES (1, '林一', 1, 88.50), (2, '周二', 1, 76.00);

-- 筛选及排序不改变表中的数据。
SELECT id, name, score FROM students
WHERE score >= 80 ORDER BY score DESC;

-- WHERE 限定需要修改的行。
UPDATE students SET score = 91.00 WHERE id = 1;
DELETE FROM students WHERE id = 2;
```

- `INSERT` 添加记录，`SELECT` 读取记录，`UPDATE` 修改已有行的值，`DELETE` 删除行。
- `WHERE` 筛选行；更新或删除前应确认条件，省略条件可能影响所有行。查询空值用 `IS NULL` 或 `IS NOT NULL`。
- `ORDER BY` 指定结果顺序；分页用于分批读取结果，具体语法和行为因产品而异。分页时应使用稳定排序。
- 修改某行的 `score` 是修改数据值；新增、重命名或删除 `score` 列是修改表结构，通常需要迁移。

## 4. 约束与表设计

约束由数据库检查数据规则，有助于防止不符合要求的数据进入表：

| 概念 | 作用 |
| --- | --- |
| `NOT NULL` | 不允许列值为空 |
| `DEFAULT` | 插入时省略列值，使用列定义的默认值；应用也可以自行提供默认值 |
| 主键 | 唯一标识一行，不能为空 |
| 唯一约束 | 限制重复值；对 `NULL` 的处理依产品而异 |
| 外键 | 约束引用关系，例如学生的班级编号引用班级表编号；空值及其他规则由列定义和数据库决定 |

一个班级可有多名学生，是一对多关系，通常在学生表保存班级外键；一个人对应一份唯一档案可以设计为一对一；学生与课程可以互相对应多个，通常用中间表保存两侧的键。建立约束前需检查已有数据是否符合规则。

## 5. 分组与统计

聚合函数将多行汇总为一个结果：`COUNT` 计数，`SUM` 求和，`AVG` 求平均，`MIN` 和 `MAX` 求最小、最大值。`COUNT(*)` 统计行数；`COUNT(score)` 只统计 `score` 非空的行。

```sql
-- 先筛选有班级的学生，再按班级统计，并保留至少两人的组。
SELECT class_id, COUNT(*) AS student_count, AVG(score) AS avg_score
FROM students
WHERE class_id IS NOT NULL
GROUP BY class_id
HAVING COUNT(*) >= 2;
```

`WHERE` 在分组前筛选行，`GROUP BY` 将剩余行分组，`HAVING` 在分组后筛选组。若以第 3 节刚插入的两条记录为基础，班级 1 有两名学生，平均成绩为 82.25；若已执行删除示例，则该组不足两人，不会返回。聚合函数对空值的处理和输出类型应结合所用产品确认。

## 6. 多表关系与查询

假设另有 `classes(id, name)` 表，并且学生的 `class_id` 对应班级 `id`。`JOIN` 根据条件组合表中的行：

```sql
-- 只返回能找到对应班级的学生。
SELECT s.name, c.name AS class_name
FROM students AS s JOIN classes AS c ON s.class_id = c.id;

-- 保留所有班级，没有学生的班级对应学生字段为 NULL。
SELECT c.name, s.name AS student_name
FROM classes AS c LEFT JOIN students AS s ON s.class_id = c.id;
```

内连接只保留匹配行；左外连接保留左表全部行，未匹配的右表列为 `NULL`。此处 `classes` 为概念示例，运行前需自行创建并填入班级数据。连接条件和筛选位置会影响结果。

子查询将一个查询的结果用于另一个查询，例如筛选属于某班级的学生；`EXISTS` 可判断是否存在满足条件的行。`UNION` 将多个查询的结果纵向合并并默认去重，`UNION ALL` 保留重复行；各查询的列数和对应类型需要兼容。

## 7. 事务与索引

事务将一组操作作为工作单元。例如转账时，扣款和入账需一起成功：提交（`COMMIT`）使事务中的更改生效；失败时回滚（`ROLLBACK`）撤销尚未提交的可回滚更改。事务边界及哪些操作可回滚取决于数据库、存储引擎和配置。

ACID 概括事务的目标：原子性是一组操作全成或全撤；一致性指操作前后满足数据规则；隔离性涉及并发事务如何彼此可见；持久性指提交结果在故障恢复后保留。具体保证和隔离级别应按产品核实。

索引是为查找数据维护的额外结构。例如经常按用户编号查询时，合适的索引可能减少扫描；但索引占用空间，也增加写入维护成本。是否使用及是否有效应结合查询和执行计划检查，不能仅凭建了索引判断。

## 8. 数据库结构变更与迁移

数据库迁移将表、列和约束等结构变更记录为有顺序的版本，使不同环境能够按相同步骤演进。例如新增邮箱列时，团队通常：

1. 修改应用中的结构定义，并编写或生成迁移脚本。
2. 检查脚本及对已有数据的影响，在测试环境验证。
3. 将脚本与代码纳入版本控制，按发布流程执行迁移并验证结果。

生产环境中，旧版和新版应用可能在发布过程中同时运行。若直接删除旧列或新增必填列，仍在运行的应用可能无法读写。可分阶段操作：先添加可空列，让新旧版本都能运行；再回填已有数据；确认应用已写入新字段后，最后再添加非空等约束。具体步骤需根据应用发布方式和数据库能力设计。

迁移工具可能提供回退操作，但删除或覆盖的数据不一定能通过回退恢复。备份保存可用于恢复的数据副本；迁移用于管理变更，两者不能互相替代。不同团队可使用框架迁移工具或 SQL 脚本。

## 9. 应用如何访问数据库

应用通过客户端或数据库驱动发送请求并接收结果；连接池管理可复用的连接，减少反复建立连接的开销。具体连接方式因数据库和驱动而异。

应用可以直接使用数据库驱动或 SDK，也可以使用 ORM（对象关系映射）把程序对象映射到关系型表。ORM 模型是应用层的映射定义，不是数据库自身的通用接口。下面以 Python 生态中的 SQLAlchemy 和 Alembic 为例；它们可用于多种关系型数据库，具体能力取决于驱动、数据库方言和迁移支持，并非所有数据库项目都必须使用。

- **SQLAlchemy**：Python 数据库工具库，提供数据库连接、SQL 执行和 ORM 等能力；其中 Engine 管理连接，Session 组织一组读写操作。
- **ORM 模型**：可以使用 SQLAlchemy 的 ORM，通过 Python 类描述表和字段，并将对象映射到数据库记录。
- **Alembic**：常与 SQLAlchemy 配合使用的数据库迁移工具；配置模型的表定义后，可以比较数据库当前结构，辅助生成结构变更脚本。生成脚本后需要检查并执行迁移，模型修改不会自动更新已有表。具体配置和命令见 [PG-7：版本化管理表结构](#pg-7-版本化管理表结构alembic-迁移)。

以 `Student` 为例：

| Python / ORM 侧 | 含义 | 数据库侧对应物 |
| --- | --- | --- |
| `class Student(Base)` | ORM 模型类 | `students` 表的结构映射 |
| `id`、`name`、`score` | 用 `mapped_column(...)` 声明的模型属性 | `students` 表中的列 |
| `student = Student(...)` | 内存中的 Python 对象 | 仅创建对象还不会插入数据库 |
| `session.add(student)` | 把对象交给 Session 跟踪 | 尚未提交为持久化记录 |
| 提交 Session | 刷新待写入对象并完成事务 | 成功后产生对应数据库行 |

SQLAlchemy 的 Session 是一组数据库操作的工作单元，不是数据库连接；提交时，它刷新待写入的对象并完成事务。只定义或修改 ORM 模型不会自动创建或变更已有数据库表，仍需执行 DDL 或迁移。

SQLAlchemy 2.x 常用 `DeclarativeBase` 建立声明式基类 `Base`，模型类再继承它。`Base` 不是表，也不负责连接；它关联的 `Base.metadata` 汇集映射表的结构定义。SQLAlchemy 也支持其他映射方式，`DeclarativeBase` 不适用于所有 ORM 或数据库。Alembic 可使用该 metadata 与数据库当前结构比较并生成候选迁移；模型修改不会自动改变已有数据库结构。

## 10. 关系型数据库与其他数据模型的选择

关系型数据库适合结构化记录、约束和多表查询，但不是所有数据系统都使用表和 SQL：

| 模型 | 数据组织方式 | 常见访问场景 | 示例 |
| --- | --- | --- | --- |
| 关系型 | 表、行、列；用键表达关系 | 结构化查询、多表关联 | MySQL、PostgreSQL、SQLite |
| 键值 | 通过键读取或更新值 | 缓存、会话、高频点查 | Redis |
| 文档 | 带字段和值的半结构化文档 | 内容、商品目录、用户配置 | MongoDB |
| 宽列（列族） | 按行键组织稀疏列并可分组 | 大规模稀疏数据、高写入场景 | Cassandra、HBase |
| 图 | 用节点表示实体、用边表示关系 | 社交关系、依赖关系遍历 | Neo4j |

还要把数据库模型与专用工作负载区分开：

- **宽列/列族**是一种数据模型；分析系统所说的**列式**通常指数据布局，两者不是同一概念。
- **时序存储**围绕时间戳保存和查询指标、事件，常见于监控与设备遥测。
- **搜索系统**为全文匹配、相关性排序和过滤建立检索索引。
- **向量检索**按向量相似度找内容；它可能由独立产品提供，也可能由数据库扩展提供。
- **OLAP**（Online Analytical Processing，在线分析处理）面向大规模历史数据汇总，与日常业务读写常用的 **OLTP**（Online Transaction Processing，在线事务处理）侧重点不同。
- **对象存储**适合图片、视频和备份等大型对象，但它不是上述数据库模型之一。

选择数据存储时，先看数据形态和访问方式：是按键精确查找、做多表关联、全文搜索、时间范围聚合，还是相似度搜索？再考虑延迟、吞吐量、一致性、规模、费用、安全和运维。一个应用可以组合多种存储，但每增加一种都要承担同步、备份和监控成本。一个产品也可能同时支持多种模型或专用能力；事务、索引、复制和一致性等具体特性仍要按产品检查。

关系型数据库也可能提供 JSON 类字段，用于保存结构不固定或整体读取的半结构化内容。若数据需要独立约束、经常跨记录筛选或与其他表关联，拆成普通列或关联表通常更合适。JSON 类型、可用操作和索引能力依产品而异；应结合查询方式和数据规则选择。

## 11. 参考资料

- 数据模型分类：[Microsoft Learn：Understand data models](https://learn.microsoft.com/en-us/azure/architecture/data-guide/technology-choices/understand-data-store-models)
- 模型示例：[Redis 键和值](https://redis.io/docs/latest/develop/using-commands/keyspace/)、[MongoDB 文档模型](https://www.mongodb.com/docs/manual/core/document/)、[Neo4j 图数据库概念](https://neo4j.com/docs/getting-started/appendix/graphdb-concepts/)、[InfluxDB 数据元素](https://docs.influxdata.com/influxdb/v2/reference/key-concepts/data-elements/)
- 向量检索：[pgvector](https://github.com/pgvector/pgvector)
- ORM 与迁移：[SQLAlchemy 2.0 Declarative Mapping Styles](https://docs.sqlalchemy.org/en/20/orm/declarative_styles.html)、[Alembic Auto Generating Migrations](https://alembic.sqlalchemy.org/en/latest/autogenerate.html?highlight=target_metadata)。

---

# MySQL 学习笔记

本文面向初学者，以 MySQL 8.0 为参考版本。关系型数据库通用概念见前面的[关系型数据库通用知识](#关系型数据库通用知识)章节；本部分重点介绍 MySQL 的命令和行为。不同小版本、SQL 模式、权限和存储引擎可能影响行为；使用 `SELECT VERSION();` 查看服务器版本。本文示例**未在 MySQL 实例中实测**，预期结果供学习参考，执行前请在测试环境验证。

本章按 MySQL 8.0 说明关键行为，并在文末列出对应官方资料。外键支持范围、数值类型属性、备份对象选项和账户的用户名—主机标识均与版本或配置有关，执行前应按目标服务器核对。

除特别标注的独立示意外，下面按章节顺序在全新测试库 `school` 中执行；不要重复执行建表或插入语句。示例中的 SQL 通常以分号结尾，客户端会显示查询结果或受影响行数；具体提示随客户端而异。

## 1. MySQL 服务端与客户端

数据库系统、关系型表结构和客户端-服务端架构的通用概念见[关系型数据库通用知识](#关系型数据库通用知识)。MySQL 的服务端进程名为 `mysqld`；客户端通过网络连接它发送 SQL，数据由服务端管理并持久化到磁盘。客户端程序本身不保存数据库记录。

```mermaid
flowchart LR
    Client[MySQL 客户端] -->|SQL 请求| Server[MySQL 服务端 mysqld]
    Server --> Storage[(MySQL 数据存储)]
```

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
在 MySQL 中，`SCHEMA` 通常可与 `DATABASE` 互换使用；其他数据库的术语关系不一定相同。已有同名库时创建会失败；请使用独立测试环境。

### 2.3 查看数据库定义与删除数据库

`SHOW CREATE DATABASE school;` 查看库的创建定义。`DROP DATABASE school;` 会删除库和其中对象，确认目标及备份后才使用；不要在本文示例执行中途删除。

## 3. 认识并创建数据表


### 3.1 MySQL 表结构与列类型

表、行、列和数据类型的通用概念见[关系型数据库通用知识](#关系型数据库通用知识)。下面聚焦 MySQL 8.0 的列类型、取值范围和建表写法；其他数据库的类型名称与范围可能不同。

### 3.2 常用数据类型

以下是 MySQL 8.0 的常见列类型及其行为。

#### 整数类型

整数类型用于保存没有小数部分的数值。类型越大，可表示的范围越大；选择时以业务可能达到的范围为准。

| 类型 | 存储空间 | 有符号取值范围 | 常见用途 |
| --- | ---: | --- | --- |
| `TINYINT` | 1 字节 | -128～127 | 小范围状态值 |
| `SMALLINT` | 2 字节 | -32,768～32,767 | 数量较小的整数 |
| `MEDIUMINT` | 3 字节 | -8,388,608～8,388,607 | 介于 `SMALLINT` 和 `INT` 之间的整数 |
| `INT`（`INTEGER`） | 4 字节 | -2,147,483,648～2,147,483,647 | 普通编号、数量 |
| `BIGINT` | 8 字节 | -2⁶³～2⁶³-1 | 可能超过 `INT` 范围的大编号或计数 |

以上是默认有符号范围；指定 `UNSIGNED` 后整数从 0 开始，例如 `TINYINT UNSIGNED` 的范围为 0～255。类型后面的旧式显示宽度不改变取值范围，也不是位数限制。

#### 小数类型

| 类型 | 区别 | 适用场景 |
| --- | --- | --- |
| `DECIMAL(M,D)` | 精确十进制；`M` 是总位数，`D` 是小数位数 | 金额、精确计量，例如 `DECIMAL(5,2)` 可以表示 -999.99～999.99 |
| `FLOAT` | 近似浮点数，通常占 4 字节 | 可接受精度误差、数值范围较大的测量值 |
| `DOUBLE` | 近似浮点数，通常占 8 字节，精度高于 `FLOAT` | 需要更高近似精度的计算 |

浮点数不保证精确表示所有十进制小数；金融金额通常使用 `DECIMAL`，并根据业务定义小数位和舍入规则。

#### 字符串类型

| 类型 | 区别 | 适用场景 |
| --- | --- | --- |
| `CHAR(N)` | 定长字符列，存储时按定义长度填充空格；取出时尾部空格的处理受 SQL 模式等影响 | 长度接近固定的短文本，如固定长度代码 |
| `VARCHAR(N)` | 变长字符列，只保存实际内容及长度信息；`N` 指字符数 | 长度不固定的姓名、标题 |
| `TEXT` | 较长文本，属于 `TEXT` 类型家族 | 文章正文、备注等较长内容 |

`CHAR`、`VARCHAR` 和 `TEXT` 都受字符集和排序规则影响；`VARCHAR` 的实际可用长度还受字符集、其他列和行大小限制。`TEXT` 家族包含 `TINYTEXT`、`TEXT`、`MEDIUMTEXT`、`LONGTEXT`，容量依次增大；其中 `TEXT` 最多约 65,535 字节，可保存的字符数取决于编码。

#### 二进制类型

| 类型 | 区别 | 适用场景 |
| --- | --- | --- |
| `BINARY(N)` | 定长字节串，长度不足时填充 `0x00` | 固定长度的二进制标识 |
| `VARBINARY(N)` | 变长字节串，`N` 以字节计 | 长度变化的二进制数据 |
| `BLOB` | 较大的二进制对象，属于 `BLOB` 类型家族 | 小型文件内容或其他字节数据 |

与文本类型不同，二进制类型按字节处理，`0x00` 填充与 `CHAR` 的空格填充也不同。`BLOB` 家族包括 `TINYBLOB`、`BLOB`、`MEDIUMBLOB`、`LONGBLOB`，容量依次增大；是否直接将文件存入数据库取决于应用需求。

#### 日期与时间类型

| 类型 | 保存内容 | 区别与示例 |
| --- | --- | --- |
| `DATE` | 日期 | 年、月、日，例如 `'2026-05-20'` |
| `TIME` | 时间或时间间隔 | 例如 `'14:30:00'`；也可表示负值或超过 24 小时的间隔 |
| `DATETIME` | 日期和时间 | 例如 `'2026-05-20 14:30:00'`；不进行 `TIMESTAMP` 的会话时区转换 |
| `TIMESTAMP` | 日期和时间 | 写入和读取时在会话时区与 UTC 之间转换；可表示的范围小于 `DATETIME` |
| `YEAR` | 年份 | 以四位年份表示，例如 `2026` |

选择 `DATETIME` 或 `TIMESTAMP` 时，应考虑取值范围、时区和服务器配置。两者都支持指定小数秒精度，例如 `DATETIME(3)` 表示毫秒精度。

#### 预设值类型

| 类型 | 区别 | 示例 |
| --- | --- | --- |
| `ENUM` | 从预设列表中选择一个值 | `ENUM('待处理', '已完成')`：记录一个状态 |
| `SET` | 从预设列表中选择零个或多个值 | `SET('阅读', '运动', '音乐')`：记录多个选项 |

候选值固定在列定义中，调整时需要评估表结构变更；选项变化频繁或需要单独维护时，可以考虑使用关联表。非法值的处理受 SQL 模式影响，应在目标环境验证。

类型参考：[整数](https://docs.oracle.com/cd/E17952_01/mysql-8.0-en/integer-types.html)、[CHAR 和 VARCHAR](https://docs.oracle.com/cd/E17952_01/mysql-8.0-en/char.html)、[日期时间](https://docs.oracle.com/cd/E17952_01/mysql-8.0-en/datetime.html)、[ENUM](https://docs.oracle.com/cd/E17952_01/mysql-8.0-en/enum.html)、[SET](https://docs.oracle.com/cd/E17952_01/mysql-8.0-en/set.html)。本文以 MySQL 8.0 为参考；各类型的具体限制和 SQL 模式兼容性仍应根据实际版本核实。

![原资料：常用列类型分类](img/mysql/sNtUht.png)
旧教材中的整数显示宽度、`ZEROFILL`、`FLOAT(M,D)` 和两位 `YEAR` 存在版本差异或已弃用，不建议作为新设计基础。

### 3.3 创建第一张表

先创建一张简单的 MySQL 学生表，后面再演示 MySQL 约束与表关系。列类型按上节选择；`NULL` 的通用语义见[关系型数据库通用知识](#关系型数据库通用知识)。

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

`ALTER TABLE` 用于修改已有表的结构。以下操作依次演示添加、修改、重命名和删除列；请在前面创建的练习表中按顺序执行。

#### 添加列

使用 `ADD COLUMN` 添加字段；例如，为学生表增加一个允许为空的邮箱字段：

```sql
-- 为已有表添加邮箱列，最多保存 200 个字符。
ALTER TABLE students ADD COLUMN email VARCHAR(200);
```

#### 修改列定义

使用 `MODIFY COLUMN` 调整已有列的类型或其他属性，列名保持不变：

```sql
-- 将邮箱列的最大长度从 200 个字符调整为 255 个字符。
ALTER TABLE students MODIFY COLUMN email VARCHAR(255);
```

#### 重命名列

使用 `CHANGE COLUMN` 指定旧列名、新列名和完整的新列定义：

```sql
-- 将 email 改名为 contact_email，并保留字符类型和长度。
ALTER TABLE students CHANGE COLUMN email contact_email VARCHAR(255);
```

`MODIFY` 和 `CHANGE` 会重写列定义；需要保留的类型、默认值和其他列属性应在新定义中写明。它们操作的是列定义，不应理解为自动删除现有索引或外键。

#### 删除列

使用 `DROP COLUMN` 删除不再需要的字段：

```sql
-- 删除练习用的邮箱列，同时删除该列中保存的数据。
ALTER TABLE students DROP COLUMN contact_email;
```

#### 重命名表

使用 `RENAME TO` 调整表名。下面是独立示例，实际执行后必须改回原名，后续 `students` 示例才能继续使用：

```sql
-- 将学生表改名；需要继续练习时再恢复原名。
ALTER TABLE students RENAME TO students_archive;
ALTER TABLE students_archive RENAME TO students;
```

#### 删除表

使用 `DROP TABLE` 删除整张表及其中的数据。下面仅演示语法，不要在继续本文练习前执行；外键引用等情况可能限制删除操作。

```sql
-- 删除指定表；table_name 需替换为实际表名。
DROP TABLE table_name;
```

修改和删除表结构可能耗时、锁表或导致数据丢失；应先确认目标和备份。上述语句通常在成功时返回操作状态而非查询结果；可用 `DESCRIBE students;` 或 `SHOW CREATE TABLE students;` 检查结构变化。

#### 为后续练习准备字段

为后续练习增加成绩、班级编号和创建时间三个字段。班级编号此时只是普通整数列，第 7 章再介绍它与班级表的关系。

```sql
ALTER TABLE students
    ADD COLUMN score DECIMAL(5, 2),    -- 最多 5 位数字，其中 2 位小数
    ADD COLUMN class_id INT UNSIGNED,  -- 班级编号，允许暂时为空
    ADD COLUMN created_at DATETIME;    -- 记录创建时间
```

后续事务和外键示例需要支持事务与外键的 InnoDB 存储引擎。如果默认引擎不是 InnoDB，应在测试环境确认后执行 `ALTER TABLE students ENGINE = InnoDB;`。第 8 章介绍存储引擎。

## 4. 数据的增删改查

增删改查的概念见[关系型数据库通用知识](#关系型数据库通用知识)。本章沿用前面创建的空 `students` 表，展示 MySQL 8.0 的 SQL 写法和执行结果；按顺序执行练习，每条修改语句后客户端通常显示操作状态和受影响行数。

### 4.1 增：插入数据

#### 4.1.1 INSERT 的基本用法

`INSERT INTO 表名 (列名列表) VALUES (值列表)` 将一条记录写入表。列和值的数量、顺序与类型应相互匹配。

#### 4.1.2 插入一条或多条数据

```sql
-- 插入一条记录；未指定的 created_at 在当前表中为 NULL。
INSERT INTO students (id, name, class_id, age, score)
VALUES (1, '张三', 1, 20, 85.50);

-- 用多组值一次插入两条记录。
INSERT INTO students (id, name, class_id, age, score) VALUES
    (2, '李四', 1, 22, 91.00),
    (3, '王五', 2, NULL, 78.00);
```

![原资料：插入数据及受影响行数](img/mysql/sNUgS0.png)

图片来自旧资料，字段和数据与本例不同。

#### 4.1.3 指定列与省略列名

显式指定列可避免依赖表的列顺序。省略列名时，值必须与表中所有列的顺序和数量匹配；未提供列时，数据库会根据列定义、默认值及 SQL 模式处理，不能一概认为都填入 `NULL`。

#### 4.1.4 使用查询结果插入

`INSERT INTO 目标表 (列列表) SELECT ...` 将查询结果写入已有目标表；目标列与查询结果的数量和类型必须兼容。该语法通常用于复制或整理数据，本练习无需执行额外插入。

#### 4.1.5 唯一键冲突：更新与替换

当主键或唯一键发生冲突时，`INSERT ... ON DUPLICATE KEY UPDATE` 可转为更新；`REPLACE` 则可能删除冲突行再插入，会影响外键和触发器。当前练习表尚无唯一键，第 5 章介绍约束，此处先了解用途。

### 4.2 删：删除数据

#### 4.2.1 DELETE 的基本用法

`DELETE FROM 表名 WHERE 条件` 删除符合条件的行；省略 `WHERE` 会删除整张表的数据。

#### 4.2.2 按条件删除

```sql
-- 删除编号为 3 的练习记录，保留张三和李四。
DELETE FROM students WHERE id = 3;
```

#### 4.2.3 删除前确认影响范围

执行删除前，可以用相同的条件检查目标，例如 `SELECT * FROM students WHERE id = 3;`。该查询应在上面的删除语句之前执行；删除后再查通常不返回该记录。应结合备份和事务评估恢复方式。

#### 4.2.4 清空表：DELETE 与 TRUNCATE

`DELETE FROM students;` 逐行删除所有记录；`TRUNCATE TABLE students;` 清空整表，属于 DDL，涉及隐式提交，并可能受外键限制。两者不应视为同一种可回滚操作；本练习不执行清空。

### 4.3 改：修改数据

#### 4.3.1 UPDATE 的基本用法

`UPDATE 表名 SET 列名 = 值 WHERE 条件` 修改匹配的行；省略 `WHERE` 会影响所有行。

#### 4.3.2 修改一个或多个字段

```sql
-- 将张三的成绩改为 90；逗号还可分隔多个列的赋值。
UPDATE students SET score = 90.00 WHERE id = 1;
```

例如 `SET score = 90.00, age = 20` 可同时修改成绩和年龄；当前练习不重复执行。执行后张三的成绩为 90.00，李四为 91.00。

#### 4.3.3 按条件修改及确认影响范围

修改前先用相同的 `WHERE` 条件查询，例如 `SELECT * FROM students WHERE id = 1;`，确认目标后再执行更新；同时注意编号尚未设置唯一约束，条件可能匹配多行。

### 4.4 查：查询数据

#### 4.4.1 SELECT 的基本用法

`SELECT` 返回结果集，不修改表中数据；`*` 表示所有列。

```sql
SELECT * FROM students; -- 返回当前保留的张三和李四
```

#### 4.4.2 查询指定列与设置别名

```sql
-- 只返回姓名和成绩，并为结果列指定易读的名字。
SELECT name AS student_name, score AS student_score FROM students;
```

`AS` 后的别名仅用于查询结果，不会重命名表中的列。

#### 4.4.3 条件筛选：WHERE

```sql
-- 返回编号为 1 的学生及其成绩 90.00。
SELECT name, score FROM students WHERE id = 1;
```

`WHERE` 对行进行条件筛选，支持 `=`、`<>`、`>`、`<=` 等比较运算符。

#### 4.4.4 多条件、范围与集合

```sql
-- 同时属于班级 1 且成绩不低于 90 分。
SELECT name FROM students WHERE class_id = 1 AND score >= 90;
-- 成绩位于 90 到 100 之间，BETWEEN 包含两端。
SELECT name FROM students WHERE score BETWEEN 90 AND 100;
-- 筛选编号为 1 或 2 的学生。
SELECT name FROM students WHERE id IN (1, 2);
```

`AND` 要求条件同时成立；`OR` 要求至少一个条件成立；`NOT` 用于否定条件。必要时使用括号明确运算顺序。

#### 4.4.5 空值判断：IS NULL

`NULL` 表示未知或缺失，不等于 0 或空字符串；判断时使用 `IS NULL` 或 `IS NOT NULL`，而不是 `= NULL`。

```sql
-- 两条记录均未提供创建时间，故此处返回张三和李四。
SELECT name FROM students WHERE created_at IS NULL;
```

#### 4.4.6 模糊匹配：LIKE

`%` 匹配零个或多个字符，`_` 匹配一个字符；实际比较还受排序规则影响。

```sql
SELECT name FROM students WHERE name LIKE '张%'; -- 返回张三
```

#### 4.4.7 查询结果排序：ORDER BY

`ORDER BY` 对查询结果排序，不修改表中的数据或保证表的存储顺序；未指定排序时，不能依赖返回顺序。

```sql
SELECT id, name, score FROM students
ORDER BY score DESC, id ASC; -- 成绩降序；成绩相同时编号升序
```

`ASC` 表示升序，`DESC` 表示降序。结果先显示李四，再显示张三。

#### 4.4.8 去重：DISTINCT

```sql
-- 按选出的整行去重；当前两人同属班级 1，因此只返回一个 1。
SELECT DISTINCT class_id FROM students;
```

#### 4.4.9 限制数量与分页：LIMIT、OFFSET

`LIMIT count OFFSET offset` 返回最多 `count` 行，跳过前 `offset` 行；偏移从 0 开始。

```sql
-- 按编号排序后返回第一页的第一条记录。
SELECT id, name FROM students ORDER BY id ASC LIMIT 1 OFFSET 0;
```

页码从 1 开始时，偏移量为 `(页码 - 1) × 每页条数`；例如每页 10 行、第 3 页使用 `LIMIT 10 OFFSET 20`。分页应指定稳定排序；数据发生变化时，偏移分页仍可能重复或遗漏记录。

## 5. 约束与表设计


### 5.1 添加约束前检查数据

约束的通用作用和主键、唯一键、外键的区别见[关系型数据库通用知识](#关系型数据库通用知识)。修改表结构前应检查现有数据是否符合新规则；已有数据不符合时，ALTER 操作可能失败。

### 5.2 非空与默认值：NOT NULL、DEFAULT

`NOT NULL` 和 `DEFAULT` 的通用语义见[关系型数据库通用知识](#关系型数据库通用知识)。MySQL 的默认值写法与 SQL 模式会影响实际结果；下面的 `CURRENT_TIMESTAMP` 例子展示 MySQL 时间列的默认值。

### 5.3 唯一标识：主键、唯一键和自增

主键与唯一约束的通用语义见[关系型数据库通用知识](#关系型数据库通用知识)。MySQL 的具体行为包括：

- MySQL 唯一索引允许多个 `NULL`；这与不允许为空的主键不同。
- `AUTO_INCREMENT` 生成整数编号，通常用于主键；编号不保证连续，也不代表业务时间顺序。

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

聚合函数和 `COUNT(*)`、`COUNT(column)` 的区别见[关系型数据库通用知识](#关系型数据库通用知识)。下面的查询示例展示 MySQL 中这些函数的用法。

### 6.2 分组及筛选：GROUP BY、HAVING

`GROUP BY` 和 `HAVING` 的分组阶段见[关系型数据库通用知识](#关系型数据库通用知识)。下面展示 MySQL 的写法；`ONLY_FULL_GROUP_BY` 等 SQL 模式会影响非聚合列的合法性。

```sql
SELECT class_id, COUNT(*) AS student_count, AVG(score) AS avg_score
FROM students
WHERE class_id IS NOT NULL  -- 分组前过滤原始行
GROUP BY class_id
HAVING COUNT(*) >= 2        -- 分组后过滤汇总结果
ORDER BY avg_score DESC;
```

输入是当前学生记录；结果一行：班级 1、人数 2、平均成绩 90.500000（显示精度可能不同）。MySQL 的 `ONLY_FULL_GROUP_BY` 模式还会检查非聚合列是否符合分组规则。

### 6.3 小计和总计：WITH ROLLUP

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

关系基数和外键的通用设计见[关系型数据库通用知识](#关系型数据库通用知识)。下面的章节用 MySQL 建立外键并演示连接查询。

### 7.2 外键：建立并约束表之间的关系

下面用 MySQL 创建班级表并添加外键；已存在的班级编号 1 必须能在父表找到。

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

外键检查非空 `class_id` 是否引用班级；父键更新时 `CASCADE` 级联更新，删除班级时 `SET NULL` 解除关联，所以子列必须允许 `NULL`。`RESTRICT` 可阻止相应操作。MySQL 8.0 的 InnoDB 和 NDB 支持外键；引用列类型需兼容，子列需有索引，缺少时 MySQL 会创建索引。查看约束后可用 `ALTER TABLE students DROP FOREIGN KEY fk_student_class;` 删除；要继续本文应重新执行上面的 `ADD CONSTRAINT`。这些删除和重建语句仅供练习。

### 7.3 内连接与外连接

连接查询的通用概念见[关系型数据库通用知识](#关系型数据库通用知识)。以下示例展示 MySQL 的 JOIN 写法和常见结果差异。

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

子查询和 `EXISTS` 的通用概念见[关系型数据库通用知识](#关系型数据库通用知识)。以下示例展示 MySQL 中的常见用法。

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

`UNION` 的通用用途见[关系型数据库通用知识](#关系型数据库通用知识)。下面展示 MySQL 中 `UNION ALL` 的写法。

```sql
SELECT name FROM classes WHERE id = 1
UNION ALL
SELECT name FROM classes WHERE id = 2;
```

联合查询返回一班、二班；`UNION ALL` 保留重复行，`UNION` 默认去重。各查询列数须相同、对应类型须兼容；需要最终顺序时在整个联合查询后指定 `ORDER BY`。

## 8. 存储引擎与事务


### 8.1 存储引擎：InnoDB 与 MyISAM

存储引擎负责表的存储和操作；`SHOW ENGINES;` 返回服务器可用引擎。InnoDB 是 MySQL 8.0 默认引擎，支持事务和外键；MyISAM 不提供事务和外键支持。物理文件布局依版本和配置变化。

### 8.2 MySQL 中的事务

事务和 ACID 的通用概念见[关系型数据库通用知识](#关系型数据库通用知识)。以下是独立的转账流程示意，`accounts` 未在本文创建，不能直接接着运行；实际事务支持还要求表使用支持事务的存储引擎。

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

事务开始、提交、回滚和保存点的通用语义见[关系型数据库通用知识](#关系型数据库通用知识)。MySQL 使用 `START TRANSACTION`、`COMMIT`、`ROLLBACK`、`SAVEPOINT point_name` 和 `ROLLBACK TO SAVEPOINT point_name`。自动提交下普通单条语句通常各自提交；部分 DDL 会隐式提交，影响回滚范围。表还必须使用支持事务的存储引擎，不能假设所有操作都可撤销。MySQL 中的隔离行为、持久性保障和可回滚操作还受存储引擎、服务器配置及具体语句影响。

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

第一条将库导出到本地文件，第二条将文件输入已存在的目标库。`--single-transaction` 为事务表提供一致性快照，不保证非事务表一致；备份时避免并发执行影响相关表结构的 DDL。触发器默认随表导出；存储过程、函数和事件需分别使用 `--routines`、`--events`。相关对象还要求相应权限；应检查备份内容并定期在隔离环境演练恢复。

### 10.3 表复制和数据导入导出

`SELECT ... INTO OUTFILE` 在服务器端写文件，`LOAD DATA [LOCAL] INFILE` 从服务器或客户端读数据；权限、路径、`secure_file_priv` 和 `LOCAL` 配置会限制操作，分隔符、引号、转义和换行必须一致。`CREATE TABLE new_table LIKE old_table` 可复制定义但有外键等例外；`CREATE TABLE ... SELECT` 根据查询结果创建并填充表，两者都不是完整备份，使用 `SHOW CREATE TABLE` 检查结果。

## 参考资料

- [MySQL 8.0 参考手册](https://dev.mysql.com/doc/refman/8.0/en/)
- [数据类型](https://dev.mysql.com/doc/refman/8.0/en/data-types.html)、[字符集与排序规则](https://dev.mysql.com/doc/refman/8.0/en/charset.html)
- [修改表结构](https://dev.mysql.com/doc/refman/8.0/en/alter-table.html)、[分组汇总](https://dev.mysql.com/doc/refman/8.0/en/group-by-modifiers.html)
- [事务语句](https://dev.mysql.com/doc/refman/8.0/en/commit.html)、[隐式提交](https://dev.mysql.com/doc/refman/8.0/en/implicit-commit.html)、[外键约束](https://dev.mysql.com/doc/refman/8.0/en/constraint-foreign-key.html)
- [视图](https://dev.mysql.com/doc/refman/8.0/en/views.html)、[触发器](https://dev.mysql.com/doc/refman/8.0/en/triggers.html)、[存储程序](https://dev.mysql.com/doc/refman/8.0/en/stored-programs-defining.html)
- [mysqldump 与存储程序导出](https://dev.mysql.com/doc/refman/8.0/en/mysqldump-stored-programs.html)、[账户名与主机](https://dev.mysql.com/doc/refman/8.0/en/account-names.html)、[数值类型属性](https://dev.mysql.com/doc/refman/8.0/en/numeric-type-syntax.html)、[账户管理](https://dev.mysql.com/doc/refman/8.0/en/account-management-sql.html)
- 原文已核对的 Oracle 官方手册：[ALTER TABLE](https://docs.oracle.com/cd/E17952_01/mysql-8.0-en/alter-table.html)、[分组汇总](https://docs.oracle.com/cd/E17952_01/mysql-8.0-en/group-by-modifiers.html)、[隐式提交](https://docs.oracle.com/cd/E17952_01/mysql-8.0-en/implicit-commit.html)、[mysqldump](https://docs.oracle.com/cd/E17952_01/mysql-8.0-en/mysqldump.html)、[日期时间类型](https://docs.oracle.com/cd/E17952_01/mysql-8.0-en/datetime.html)。

---

# PostgreSQL 学习笔记

> 本章先用 `psql` 练习 PostgreSQL 的 SQL，再学习 Python 应用连接、ORM 模型、表关系、事务与索引、JSONB 和迁移，最后用匿名聊天项目串联这些知识。关系型数据库通用概念见前面的[关系型数据库通用知识](#关系型数据库通用知识)；产品行为以 PostgreSQL 17 为参考，应用示例使用 SQLAlchemy 2.x、asyncpg 和 Alembic。

## 学习路线

| 阶段 | 章节 | 学习结果 |
| --- | --- | --- |
| 直接操作数据库 | PG-1 | 用 `psql` 建表、增删改查，并通过外键和 JOIN 组合数据 |
| 接入 Python 应用 | PG-2、PG-3 | 认识驱动、连接池和 Session，再把模型属性映射到表列 |
| 加深数据库设计 | PG-4、PG-5、PG-6 | 处理外键与 ORM 关系，学习事务、索引和 JSONB |
| 管理表结构 | PG-7 | 用 Alembic 创建、检查和执行迁移 |
| 应用项目实践 | PG-8、PG-9、PG-10 | 异步读写、凭证安全存储，并追踪请求到数据库记录的过程 |

---

## PG-1. 用 psql 连接并完成第一次 SQL

### PostgreSQL、服务端与客户端

PostgreSQL 是关系型数据库。服务端进程 `postgres` 管理数据并响应请求；客户端 `psql` 让人直接输入 SQL，应用也可以通过驱动连接服务端。先用 `psql` 做小练习，可以把 SQL 的结果看清楚，再把相同的数据操作接到 Python 应用。

```mermaid
flowchart LR
    Client[psql 命令行] -->|SQL 请求| Server[PostgreSQL 服务端]
    Server --> Disk[(数据库文件)]
```

### 连接本地练习数据库

开始前确认本机 PostgreSQL 服务正在运行，并且已安装 `psql`。以下命令连接本机 `postgres` 数据库：

```bash
psql -h localhost -p 5432 -U postgres -d postgres
```

- `psql`：启动 PostgreSQL 命令行客户端。
- `-h localhost`：连接本机服务端；远端服务器要换成对应主机名。
- `-p 5432`：指定服务端端口；若安装时使用其他端口，应替换它。
- `-U postgres`：使用名为 `postgres` 的数据库角色登录。
- `-d postgres`：先连接名为 `postgres` 的数据库。认证方式不同，可能会提示输入密码。

成功连接后会出现带当前数据库名的 `psql` 提示符，具体样式随角色和客户端配置而变。先检查实际连接到的服务器版本：

```sql
SELECT version();
```

查询返回版本信息表示连接成功。后续操作只在本地练习数据库中进行，不要对生产数据库照抄建表或删除语句。

### 建立练习数据库

在 `psql` 提示符中运行：

```sql
CREATE DATABASE pg_learning;
```

创建数据库需要当前角色有相应权限；如果 `pg_learning` 已存在，就直接连接已有练习库或换一个新名字。本练习只需创建一次。

再切换到练习库：

```text
\c pg_learning
```

`\c` 是 `psql` 客户端命令，用来切换连接目标，不是发送给 PostgreSQL 服务端的 SQL。成功后提示符会显示当前数据库名 `pg_learning`。

### 创建第一张表并练习增删改查

表结构决定能保存什么数据。先建一张学生表；为使练习集中在字段和语句上，编号由 INSERT 明确提供：

```sql
-- id 是主键，name 必须有值；score 留空也是允许的。
CREATE TABLE students (
    id INTEGER PRIMARY KEY,
    name VARCHAR(80) NOT NULL,
    score DECIMAL(5, 2)
);

-- 显式提供 id，暂不依赖自动编号功能。
INSERT INTO students (id, name, score)
VALUES (1, '林一', 88.50), (2, '周二', 76.00);

-- WHERE 筛选记录，ORDER BY 排序结果。
SELECT id, name, score
FROM students
WHERE score >= 80
ORDER BY score DESC;

-- 每条更新都用 WHERE 指定目标行。
UPDATE students
SET score = 91.00
WHERE id = 1;

DELETE FROM students
WHERE id = 2;
```

按顺序执行：建表后得到空表；插入后有两行；查询只显示成绩不低于 80 的学生，并按成绩从高到低排序；更新和删除语句各影响一行。`WHERE` 限定更新或删除目标，省略时可能改动整张表。这是一遍式练习；重做时应使用新的练习库，避免重复建表或误删已有数据。

### 扩展练习：关联两张表并 JOIN

一个班级可以有多名学生。添加 `classes` 表和学生的 `class_id` 外键：

```sql
CREATE TABLE classes (
    id INTEGER PRIMARY KEY,
    name VARCHAR(80) NOT NULL UNIQUE
);

-- 新增外键列，确保 class_id 指向已有班级。
ALTER TABLE students
ADD COLUMN class_id INTEGER REFERENCES classes(id);

INSERT INTO classes (id, name) VALUES (1, '一班'), (2, '二班');
UPDATE students SET class_id = 1 WHERE id = 1;
INSERT INTO students (id, name, score, class_id)
VALUES (3, '王五', 85.00, 2);

-- 按主键和外键连接两张表。
SELECT s.name AS student_name, c.name AS class_name
FROM students AS s
JOIN classes AS c ON c.id = s.class_id
ORDER BY s.id;
```

`students.class_id` 是数据库中的外键列；它必须引用 `classes.id` 中存在的编号。`JOIN` 按两个编号相等的条件组合学生和班级信息。后面会看到，SQLAlchemy 的 `ForeignKey` 描述数据库约束，`relationship` 则方便 Python 代码访问关联对象。

完成这组练习后，已能连接 PostgreSQL、建表、写入和查询记录，并理解一对多关系。接下来先学习 Python 应用的连接和 ORM 映射，再逐步深入关系约束、事务、索引、JSONB 与迁移，最后回到匿名聊天场景做综合实现。

---

## PG-2. Python 应用如何连接：异步 Engine 与 Session

### 先看请求经过哪些层

`psql` 让人直接输入 SQL；Python 应用则通过驱动与 PostgreSQL 通信，SQLAlchemy 在驱动之上管理连接和对象映射：

```mermaid
flowchart LR
    App[Python 应用] --> Session[AsyncSession 工作单元]
    Session --> Engine[AsyncEngine 与连接池]
    Engine --> Driver[asyncpg 驱动]
    Driver --> DB[PostgreSQL 服务端]
```

- **驱动**（本例为 `asyncpg`）负责按 PostgreSQL 协议收发请求和结果。
- **Engine** 管理数据库连接和连接池；需要数据库操作时取得连接，完成后可复用连接。
- **Session** 跟踪本次工作中的 ORM 对象、查询和修改。`commit()` 提交事务；`rollback()` 撤销未提交的修改。Session 不是数据库连接本身。

### 为什么应用使用异步

异步数据库调用等待网络响应时可以让出事件循环，让应用处理其他任务；它不会让单条 SQL 自动变快。SQLAlchemy 的异步模式需要异步驱动，例如 `asyncpg`。

- 同步模式使用 `create_engine` 和 `Session`。
- 异步模式使用 `create_async_engine` 和 `AsyncSession`。
- 需要等待数据库 I/O 的调用使用 `await`，例如 `await session.execute(...)` 和 `await session.commit(...)`；`session.add(...)` 本身不需要 `await`。

### 代码摘录：`src/db/session.py`

```python
from collections.abc import AsyncIterator

from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine

from core.config import settings

# Engine 管理可复用的异步连接池；debug 模式下输出 SQL 日志。
engine = create_async_engine(settings.database_url, echo=settings.debug)

# 工厂每次创建一个绑定到 engine 的 AsyncSession。
async_session_factory = async_sessionmaker(
    engine, class_=AsyncSession, expire_on_commit=False
)

# 向调用方提供一个会话；调用方结束后退出上下文并关闭会话。
async def get_db() -> AsyncIterator[AsyncSession]:
    async with async_session_factory() as session:
        yield session
```

- `create_async_engine(settings.database_url, echo=settings.debug)`：根据配置的 URL 创建可复用 Engine。URL 通常形如 `postgresql+asyncpg://用户名:密码@主机:端口/数据库名`；`postgresql+asyncpg` 表示 PostgreSQL 方言和 `asyncpg` 驱动。`echo=True` 会输出 SQL 日志，适合开发调试；部署时要按日志策略处理，避免记录敏感信息。
- `async_sessionmaker(engine, class_=AsyncSession, expire_on_commit=False)`：创建 Session 工厂。每次调用工厂会创建新的 `AsyncSession`；`expire_on_commit=False` 让已加载对象的属性在提交后仍可访问，但这些值可能已经过时，需要最新值时应重新查询。
- `async with ... as session`：管理会话生命周期。`get_db()` 暂停在 `yield`，调用方使用会话；调用方完成后生成器继续运行并退出上下文，Session 关闭，已借出的连接归还连接池。Engine 和连接池仍可供后续请求复用。

---

## PG-3. 定义表结构：ORM 模型

### 概念

`User` 模型类、Python 对象与数据库列之间的对应关系见前面的[关系型数据库通用知识](#关系型数据库通用知识)。下面用本项目说明 SQLAlchemy 2.x 如何通过 `DeclarativeBase`、`Mapped` 和 `mapped_column` 把 Python 模型映射到 PostgreSQL 表。

### 声明式基类 Base

```python
from sqlalchemy.orm import DeclarativeBase

class Base(DeclarativeBase):
    pass  # 为本项目 ORM 模型提供统一的声明式基类
```

本项目的 `User`、`Conversation` 和 `Message` 等模型都继承此类。具体模型代码见下文；`Base.metadata` 与 Alembic 的关系见[关系型数据库通用知识](#关系型数据库通用知识)。

### 字段类型对照

数据类型选型的通用原则见[关系型数据库通用知识](#关系型数据库通用知识)。下表展示 SQLAlchemy 2.x 类型在本项目 PostgreSQL 模型中的对应关系。

| Python 类型注解 | SQLAlchemy 列类型 | PostgreSQL 列类型 | 项目用途示例 |
|:--|:--|:--|:--|
| `Mapped[str]` + `UUID_TYPE` | `Uuid(as_uuid=False)` | `UUID` | 用户、会话和消息的 ID |
| `Mapped[str]` + `String(16)` | `String` | `VARCHAR(16)` | 消息角色 `role` |
| `Mapped[str]` + `String(64)` | `String` | `VARCHAR(64)` | 匿名凭证哈希 |
| `Mapped[str]` + `Text` | `Text` | `TEXT` | 消息正文 `content` |
| `Mapped[int]` | 根据注解推断为 `Integer` | `INTEGER` | 消息序号 `sequence` |
| `Mapped[datetime]` + `DateTime(timezone=True)` | `DateTime` | `TIMESTAMPTZ` | 带时区的时间戳 |
| `Mapped[dict \| None]` + `JSON_TYPE` | `JSON`，PostgreSQL 方言变体 | `JSONB` | PDF 来源等结构化数据 |

### 代码摘录：`src/db/models/user.py`（User 模型）

```python
import uuid
from datetime import datetime, timezone

from sqlalchemy import DateTime, String
from sqlalchemy.orm import Mapped, mapped_column, relationship

from db.base import Base
from db.types import UUID_TYPE

def _new_uuid() -> str:
    return str(uuid.uuid4())

def _utcnow() -> datetime:
    return datetime.now(timezone.utc)

class User(Base):
    __tablename__ = "users"

    id: Mapped[str] = mapped_column(UUID_TYPE, primary_key=True, default=_new_uuid)
    anonymous_token_hash: Mapped[str] = mapped_column(
        String(64), unique=True, nullable=False, index=True
    )
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), default=_utcnow)
    last_seen_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), default=_utcnow)

    conversations: Mapped[list["Conversation"]] = relationship(
        back_populates="user", cascade="all, delete-orphan"
    )
```

`default=_new_uuid` 和 `default=_utcnow` 是 SQLAlchemy 侧的插入默认值；字段未赋值时，在执行 INSERT 时调用，并不是额外的数据库列。`last_seen_at` 没有配置 `onupdate`，所以用户活动时需由应用主动更新。

> **`UUID_TYPE`、`String(64)` 与 `Text`**：
> - `UUID_TYPE` 是项目封装的 UUID 类型，Python 侧按字符串使用；底层数据库类型由 SQLAlchemy 方言处理。
> - `String(64)` 用于最多 64 个字符的哈希值；`unique=True` 要求值不重复，`nullable=False` 禁止空值，`index=True` 为查询建立索引。
> - `Text` 用于长度变化较大的消息正文，见后面的 `Message.content` 字段。

---

## PG-4. 表之间的关系：外键与级联

### 概念

外键的通用概念见[关系型数据库通用知识](#关系型数据库通用知识)。本项目通过 `conversations.user_id` 和 `messages.conversation_id` 指向父表记录：

```text
conversations.user_id → users.id
messages.conversation_id → conversations.id
```

### 外键 vs relationship

这是初学者最容易混淆的两个概念：

| | `ForeignKey` | `relationship` |
|---|---|---|
| 属于 | **数据库层**（SQL 层面） | **Python 层**（ORM 层面） |
| 作用 | 约束数据完整性：不能插入不存在的 user_id | 让你在 Python 里用 `user.conversations` 直接访问关联对象 |
| 定义位置 | 在从表（多的一方） | 可以在主表和从表两边都定义 |

简单说：`ForeignKey` 让数据库保证数据正确，`relationship` 让你写代码更方便。

### 级联删除

级联处理的通用概念见[关系型数据库通用知识](#关系型数据库通用知识)。本项目希望删除用户时一并删除其会话和消息；数据库通过 `ondelete="CASCADE"` 实现这一规则，SQLAlchemy ORM 另有自己的级联配置：

```text
删除 user → 自动删除该 user 的所有 conversations
删除 conversation → 自动删除该 conversation 的所有 messages
```

级联删除由 PostgreSQL 按外键规则执行，应用不必逐条发送子记录删除语句。实际开销仍取决于子表规模、引用列索引和执行计划；PostgreSQL 不会自动为外键引用列创建索引。

### 代码摘录：`src/db/models/conversation.py` 与 `message.py`

以下省略两个文件中重复定义的 UUID 和 UTC 时间辅助函数：

```python
from datetime import datetime

from sqlalchemy import DateTime, ForeignKey, Index, String, Text, UniqueConstraint
from sqlalchemy.orm import Mapped, mapped_column, relationship
from db.base import Base
from db.types import JSON_TYPE, UUID_TYPE

class Conversation(Base):
    __tablename__ = "conversations"

    id: Mapped[str] = mapped_column(UUID_TYPE, primary_key=True, default=_new_uuid)
    user_id: Mapped[str] = mapped_column(
        UUID_TYPE, ForeignKey("users.id", ondelete="CASCADE"), nullable=False
    )
    title: Mapped[str] = mapped_column(String(512), default="新会话")
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), default=_utcnow)
    updated_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), default=_utcnow)

    user: Mapped["User"] = relationship(back_populates="conversations")
    messages: Mapped[list["Message"]] = relationship(
        back_populates="conversation",
        cascade="all, delete-orphan",
        order_by="Message.sequence",
    )

    __table_args__ = (Index("ix_conversations_user_updated", "user_id", "updated_at"),)


class Message(Base):
    __tablename__ = "messages"

    id: Mapped[str] = mapped_column(UUID_TYPE, primary_key=True, default=_new_uuid)
    conversation_id: Mapped[str] = mapped_column(
        UUID_TYPE, ForeignKey("conversations.id", ondelete="CASCADE"), nullable=False
    )
    role: Mapped[str] = mapped_column(String(16), nullable=False)
    content: Mapped[str] = mapped_column(Text, nullable=False)
    sources: Mapped[dict | None] = mapped_column(JSON_TYPE, nullable=True)
    sequence: Mapped[int] = mapped_column(nullable=False)
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), default=_utcnow)

    conversation: Mapped["Conversation"] = relationship(back_populates="messages")

    __table_args__ = (
        UniqueConstraint("conversation_id", "sequence", name="uq_message_sequence"),
    )
```

> **`cascade="all, delete-orphan"` vs `ondelete="CASCADE"`**：
> - `ondelete="CASCADE"` 在**数据库**层面设置级联删除（DDL 中的 `ON DELETE CASCADE`）。
> - `cascade="all, delete-orphan"` 在 **SQLAlchemy Session** 层面：当你在 Python 中从 `conversation.messages` 列表里移除一个 Message 对象，commit 时 SQLAlchemy 会发出 DELETE 语句。
> - 两者配合使用：数据库层保证直接 SQL 删除也级联；ORM 层保证 Python 操作也级联。

---

## PG-5. 事务与索引：控制一致性并改善查询

### 先看事务：提交或撤销一组操作

事务把多条读写语句作为一个工作单元。下面在 PG-1 创建的练习表中临时修改成绩，再回滚：

```sql
BEGIN;
UPDATE students SET score = 0 WHERE id = 1;
SELECT id, name, score FROM students WHERE id = 1;
ROLLBACK; -- 撤销本事务中的修改
SELECT id, name, score FROM students WHERE id = 1;
```

第一次查询能看到事务内的临时值；`ROLLBACK` 后，最后一次查询会看到原成绩 `91.00`。`COMMIT` 会确认并保存当前事务的修改；未显式开启事务的单条语句通常由 PostgreSQL 自动提交。

### 再看索引：用额外结构换取查找速度

索引的通用作用和存储、写入开销见[关系型数据库通用知识](#关系型数据库通用知识)。PostgreSQL 是否使用某个索引由查询计划器根据统计信息、查询条件和成本估算决定；后文用 `EXPLAIN` 查看具体计划。

### 本项目用到的索引

| 索引 | 类型 | 作用 |
|------|------|------|
| `users.anonymous_token_hash` | 单列唯一索引 | 每次请求都要"按 Cookie 哈希查用户"，这是最高频查询 |
| `ix_conversations_user_updated` | 复合索引 `(user_id, updated_at)` | 会话列表接口按"某个用户的会话，按时间倒序"查询 |
| `uq_message_sequence` | 唯一约束 `(conversation_id, sequence)` | 保证同一个会话里不会有两个序号相同的消息 |

### 代码

```python
# 单列索引：直接在 mapped_column 里设置 index=True
anonymous_token_hash: Mapped[str] = mapped_column(
    String(64), unique=True, nullable=False, index=True
)

# 复合索引：在 __table_args__ 里用 Index 对象
class Conversation(Base):
    __table_args__ = (
        Index("ix_conversations_user_updated", "user_id", "updated_at"),
    )

# 唯一约束：在 __table_args__ 里用 UniqueConstraint
class Message(Base):
    __table_args__ = (
        UniqueConstraint("conversation_id", "sequence", name="uq_message_sequence"),
    )
```

> **唯一约束 vs 唯一索引**：功能上几乎一样（都保证值唯一）。`UniqueConstraint` 更偏"业务规则"语义，`Index(unique=True)` 更偏"性能优化"语义。本项目对 `anonymous_token_hash` 用了 `unique=True`（既是约束也是索引），对 `(conversation_id, sequence)` 用了 `UniqueConstraint`（强调业务规则——同一会话不能有重复序号）。

### 验证索引是否生效

连接 PostgreSQL 后可以用 `EXPLAIN` 查看查询是否使用索引：

```sql
EXPLAIN SELECT * FROM users WHERE anonymous_token_hash = 'abc123';
-- 查看 PostgreSQL 为这条查询选择了什么执行计划
```

计划中出现 `Index Scan` 或 `Index Only Scan` 表示使用了索引；`Seq Scan` 表示顺序扫描，但不一定是错误。表很小或筛选结果很多时，顺序扫描可能更便宜；要结合数据规模和查询目标判断。

---

## PG-6. 存复杂数据：JSONB 字段

### 概念

PostgreSQL 有两种 JSON 类型：

| | `json` | `jsonb` |
|---|---|---|
| 存储方式 | 原始文本，原样保存 | 二进制格式，解析后保存 |
| 查询与索引 | 使用时需解析文本；可针对表达式建索引 | 可建立 GIN 等索引支持特定 JSON 查询；支持 `@>`、`->` 等操作 |
| 写入与处理 | 输入时验证并保留原文本；后续处理仍需解析 | 输入时需转换；查询时通常无需重复解析 |
| 键顺序和空格 | 保留原始格式 | 不保留 |

两种类型在写入、处理和索引上的成本不同，不能脱离具体查询负载简单判断哪种总是更快。项目通过 SQLAlchemy 类型变体，让 `JSON_TYPE` 在 PostgreSQL 上使用 `JSONB`，因为：

- 写入频率低（每次对话只存一次来源），查询频率高。
- 需要存的结构是 `{"items": ["source1.pdf", "source2.pdf"]}`，键和顺序不重要。

### 场景：存 PDF 来源

每条助手消息可能引用多个 PDF 来源。如果用关系型方式，需要额外建一张"消息-来源"关联表。用 JSONB 可以简单地把来源列表存为一个字段：

```python
from db.types import JSON_TYPE

# 模型定义
sources: Mapped[dict | None] = mapped_column(JSON_TYPE, nullable=True)

# 写入（Python dict 自动序列化为 JSONB）
message.sources = {"items": ["chatgpt.pdf", "agents.pdf"]}

# 读取（JSONB 自动反序列化为 Python dict）
print(message.sources["items"])  # ['chatgpt.pdf', 'agents.pdf']
```

> **什么时候用 JSONB，什么时候用关联表？**
> - JSONB 适合：结构简单、不需要跨行查询的数据（如来源列表、配置 JSON）。
> - 关联表适合：需要做 JOIN 查询、需要外键约束的数据（如"消息属于哪个会话"）。
> - 本项目对消息正文和来源的判断：来源只作为附带信息展示，不参与数据库查询，所以 JSONB 就够了。

---

## PG-7. 版本化管理表结构：Alembic 迁移

### 概念

**迁移**（Migration）是对数据库表结构的版本化管理。类比 Git：

| Git | Alembic |
|-----|---------|
| 一个 commit = 一次文件快照 | 一个 migration = 一次表结构变更 |
| `git log` 看变更历史 | `alembic history` 看迁移历史 |
| `git reset` 回退 | `alembic downgrade` 回退 |
| `git diff` 看变更 | `alembic revision --autogenerate` 自动生成迁移 |

为什么需要迁移？手写 SQL 建表也行，但：
- 没有版本历史，不知道当前数据库是哪个状态。
- 多人协作时，无法确定对方的数据库有没有执行你新加的建表语句。
- 生产环境部署时，无法自动、可重复地执行变更。

### 工作原理

```
ORM 模型定义                  数据库 (PostgreSQL)
        │                              │
        │  alembic revision            │
        │  --autogenerate              │
        ▼                              │
  迁移文件 (0001_xxx.py)  ──upgrade()──▶  应用变更
        ▲                              │
        │  alembic downgrade -1        │
        └──────────────────────────────┘
```

- `revision --autogenerate` 比较 ORM metadata 与数据库当前结构，生成描述待改动操作的候选迁移脚本。
- `upgrade head` 把数据库升级到最新版本。
- `downgrade -1` 回退一个版本。

### 代码摘录：`migrations/env.py`（异步配置）

下面只保留连接 URL、`target_metadata` 和在线迁移的关键步骤；完整文件还需要导入、配置和迁移环境初始化代码。

```python
# ① 从项目配置读取数据库连接 URL
from core.config import settings
config.set_main_option("sqlalchemy.url", settings.database_url)

# ② 告诉 Alembic 从哪个 Base 的子类发现所有表
from db.models import Base
target_metadata = Base.metadata

# ③ 在线迁移模式：连接 PostgreSQL，执行 DDL
async def run_migrations_online():
    url = config.get_main_option("sqlalchemy.url")
    connectable = create_async_engine(url, poolclass=pool.NullPool)
    # NullPool：迁移是短期任务，不需要连接池
    async with connectable.connect() as connection:
        await connection.run_sync(do_run_migrations)
    await connectable.dispose()
```

### 示例迁移：把 PG-1 的练习表写成版本

下面沿用 PG-1 的 `classes` 和 `students` 表，只展示迁移文件中负责创建和回退结构的核心函数。实际生成的文件还带有 revision 标识；自动生成的结果要检查后再应用。

```python
import sqlalchemy as sa
from alembic import op


def upgrade() -> None:
    # 先建被引用的父表，再建含外键的学生表。
    op.create_table(
        "classes",
        sa.Column("id", sa.Integer(), primary_key=True),
        sa.Column("name", sa.String(length=80), nullable=False, unique=True),
    )
    op.create_table(
        "students",
        sa.Column("id", sa.Integer(), primary_key=True),
        sa.Column("name", sa.String(length=80), nullable=False),
        sa.Column("score", sa.Numeric(precision=5, scale=2), nullable=True),
        sa.Column("class_id", sa.Integer(), nullable=True),
        sa.ForeignKeyConstraint(["class_id"], ["classes.id"]),
    )


def downgrade() -> None:
    # 先删依赖表，避免外键还引用 classes。
    op.drop_table("students")
    op.drop_table("classes")
```

### 常用命令

项目使用 `uv` 管理 Python 环境时，运行 Alembic 命令时加上 `uv run`。下表按用途列出常见命令及其影响：

| 命令 | 作用 | 运行效果 |
| --- | --- | --- |
| `uv run alembic init migrations` | 首次为项目初始化迁移环境 | 创建迁移目录和配置文件，不修改数据库 |
| `uv run alembic revision -m "描述"` | 创建空迁移脚本，供手动编写变更 | 创建脚本文件，不修改数据库 |
| `uv run alembic revision --autogenerate -m "描述"` | 比较已加载的 SQLAlchemy metadata 与目标数据库结构，生成候选脚本 | 创建脚本文件，不执行迁移 |
| `uv run alembic upgrade head` | 应用迁移，升级到最新版本 | 执行迁移并修改数据库结构或数据 |
| `uv run alembic downgrade -1` | 回退一个迁移版本 | 执行回退脚本；可能删除或改变数据 |
| `uv run alembic current` | 查看目标数据库当前迁移版本 | 只读状态 |
| `uv run alembic history` | 查看迁移版本链 | 只读脚本历史 |
| `uv run alembic heads` | 查看迁移脚本的当前头版本 | 只读脚本状态 |
| `uv run alembic show <revision>` | 查看指定迁移版本的说明和依赖 | 只读脚本内容 |
| `uv run alembic check` | 检查模型与数据库比较后是否有待生成的迁移操作 | 不创建脚本、不应用迁移；需 Alembic 1.9 或更高版本 |
| `uv run alembic stamp head` | 将版本表标记为最新迁移版本 | 只改 Alembic 版本记录，不执行迁移脚本 |
| `uv run alembic upgrade head --sql` | 输出升级 SQL，供离线审查或交给 DBA 执行 | 只输出 SQL，不连接数据库执行；环境需支持离线模式 |

常见开发流程是先生成候选脚本，检查并修订后，再应用到数据库：

```bash
uv run alembic revision --autogenerate -m "add user phone"
uv run alembic upgrade head
```

`--autogenerate` 不能可靠判断字段重命名，可能生成删除旧字段并新增字段的候选操作。执行 `upgrade` 前应检查迁移脚本，尤其核对删除、类型变化和数据保留。`stamp head` 只适用于数据库结构已由其他方式更新、需要同步 Alembic 版本记录的情况；若实际结构与迁移历史不一致，标记会造成状态误报。

---

## 应用项目实践

### PG-8. 异步读写数据

#### 概念

有了引擎和模型之后，实际的增删改查通过 `AsyncSession` 完成。核心流程：

1. 从工厂获取一个 Session
2. 构造查询（`select`、`where`、`order_by` 等）
3. `await session.execute(stmt)` 发送 SQL
4. `.scalars().all()` 或 `.scalar_one_or_none()` 取回结果
5. 修改对象属性后 `await session.commit()` 持久化

#### 查询

本节的代码片段假设调用方已通过 `get_db()` 获得 `session`，并已准备好 `token_hash` 和 `conversation_id` 等请求值；它们展示关键语句，不包含完整路由。

```python
from sqlalchemy import select
from db.models import Conversation, Message, User

# ① 按唯一凭证哈希查找用户；是否使用索引由 PostgreSQL 的执行计划决定。
stmt = select(User).where(User.anonymous_token_hash == token_hash)
result = await session.execute(stmt)
user = result.scalar_one_or_none()  # 有则返回 User 对象，无则 None

# ② 只有找到用户后才能用 user.id 查询会话。
if user is not None:
    stmt = (
        select(Conversation)
        .where(Conversation.user_id == user.id)
        .order_by(Conversation.updated_at.desc())
    )
    result = await session.execute(stmt)
    conversations = result.scalars().all()  # list[Conversation]

# ③ 按序号查询某个会话的消息；conversation_id 来自请求上下文。
stmt = (
    select(Message)
    .where(Message.conversation_id == conversation_id)
    .order_by(Message.sequence)
)
result = await session.execute(stmt)
messages = result.scalars().all()  # list[Message]
```

> **`scalar_one_or_none()` vs `scalars().all()`**：
> - `scalar_one_or_none()`：期望最多一行，返回单个对象或 `None`。如果多于一行则抛异常。
> - `scalars().all()`：返回所有行的列表，可以为空列表。

#### 插入

```python
from db.models import User

# 构造对象并交给 Session；构造对象本身不会执行 INSERT。
new_user = User(anonymous_token_hash="abc123")
session.add(new_user)

# commit 会先 flush 待写入对象，再提交事务。
await session.commit()
print(new_user.id)  # 本模型的 UUID 默认值在 INSERT 时生成
```

#### 更新

```python
from datetime import datetime, timezone

from sqlalchemy import select
from db.models import User

user = (await session.execute(select(User).where(User.id == user_id))).scalar_one()
user.last_seen_at = datetime.now(timezone.utc)  # SQLAlchemy 跟踪属性变化
await session.commit()  # 提交后写入 UPDATE
```

#### 同步代码放进异步：`asyncio.to_thread`

本项目里 PDF 问答链（`service.chat()`）是同步的。在异步路由里调用同步函数时会阻塞事件循环。解决方案：

```python
# 把同步调用放进线程池执行，主线程继续处理其他请求
result = await asyncio.to_thread(
    service.chat,          # 同步函数
    req.message,           # 参数 1
    conversation_id,       # 参数 2
    history_dicts,         # 参数 3
)
```

> **`asyncio.to_thread` 做了两件事**：(1) 在主线程之外的线程运行同步函数；(2) 用 `await` 等待它完成，同时让出控制权给事件循环处理其他请求。

#### 异常与回滚

事务提交和回滚的通用概念见[关系型数据库通用知识](#关系型数据库通用知识)。下面展示 SQLAlchemy `AsyncSession` 的异常处理写法。

```python
try:
    await session.commit()
except Exception:
    await session.rollback()  # 撤销所有未提交的修改
    raise
```

如果用 `async with session.begin()` 上下文管理器，出错时自动回滚：

```python
async with session.begin():
    session.add(new_message)
    # 如果这里抛异常，自动 rollback
    # 正常结束，自动 commit
```

---

### PG-9. 安全存储：凭证哈希

#### 概念

浏览器 Cookie 中的高熵随机凭证可用于识别匿名用户。若数据库直接保存原始凭证，数据库泄露后攻击者可能重放凭证；因此数据库只保存其哈希：

1. **Cookie 里存的是原始凭证**（高熵随机字符串，如 `secrets.token_hex(32)`——64 位十六进制）。
2. **数据库只存凭证的 SHA-256 哈希**。哈希是单向的：从 `abc` 算出哈希很容易，从哈希反推 `abc` 在计算上不可行。

#### 流程

```text
用户请求                        Cookie: anon_id=a1b2c3...
    │
    ▼
get_anonymous_token(request)   → 取出 "a1b2c3..."
    │
    ▼
_hash_token("a1b2c3...")      → SHA-256 → "d4e5f6..."
    │
    ▼
SELECT ... WHERE anonymous_token_hash = "d4e5f6..."
    │
    ▼
找到或创建 User 对象 → 续期 Cookie → 返回 User
```

#### 代码摘录：`src/core/auth.py`

下面摘出凭证生成、哈希和查找流程；请求、响应与数据库 Session 由路由依赖注入，示例中省略了相关导入和路由外壳。

```python
import hashlib
import secrets

def _generate_token() -> str:
    """生成 64 字符十六进制高熵凭证。"""
    return secrets.token_hex(32)  # 32 字节 = 256 位随机

def _hash_token(token: str) -> str:
    """SHA-256 哈希。"""
    return hashlib.sha256(token.encode()).hexdigest()

# 首次访问：生成新凭证
new_token = _generate_token()        # "a1b2c3d4..."
new_hash = _hash_token(new_token)    # "e5f6a7b8..."

# 存入数据库
user = User(anonymous_token_hash=new_hash)

# 签发 Cookie（浏览器保存原始凭证）
response.set_cookie(
    key="anon_id",
    value=new_token,
    httponly=True,   # JavaScript 不可读取
    samesite="lax",  # 限制跨站携带；特定顶层安全导航仍可能发送
    secure=True,     # 仅 HTTPS 发送
)

# 后续请求：Cookie 中的原始凭证 → 哈希 → 查数据库
token = request.cookies.get("anon_id")
token_hash = _hash_token(token)
user = await session.execute(
    select(User).where(User.anonymous_token_hash == token_hash)
)
```

实际请求处理还要先判断 Cookie 是否存在，再计算哈希；缺少凭证时不能直接调用只接受字符串的 `_hash_token()`。`secure=True` 要求通过 HTTPS 发送 Cookie。`SameSite=Lax` 会限制大部分跨站请求携带 Cookie，但部分顶层安全导航仍可能发送；它不能单独替代 CSRF 防护。浏览器行为细节见 [MDN Set-Cookie 文档](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)。

> **为什么用 `secrets` 而不是 `random`？**`random` 模块用于模拟和游戏，其随机性可以被预测。`secrets` 模块专为密码学场景设计，生成的随机数不可预测，适合做安全凭证。

---

### PG-10. 综合实现：从一次请求到数据库记录

前面先用练习表学习了 PostgreSQL，再逐步接触应用连接、ORM、关系、索引、JSONB 和迁移。本节把这些概念放回匿名聊天场景，帮助读者从请求一路追踪到数据库记录。

#### 为什么聊天历史需要数据库

如果聊天记录只保存在 Python 进程内存中，服务重启后数据会丢失；多个服务进程也不会自动共享各自的内存。把记录提交到 PostgreSQL 后，后续请求可以重新查询，多个应用实例也能访问同一份数据。

#### 三张表如何连接

```text
users（用户） 1 ── 多 conversations（会话） 1 ── 多 messages（消息）
```

- `users` 保存匿名用户及凭证哈希。
- `conversations` 保存会话；`user_id` 外键指向所属用户。
- `messages` 保存消息；`conversation_id` 外键指向所属会话，`sequence` 表示会话内顺序，`sources` 可保存附带的 JSONB 数据。

#### 一次请求如何变成持久化记录

1. 浏览器发送 Cookie 中的原始匿名凭证；应用计算哈希，再按 `users.anonymous_token_hash` 查找用户（PG-9）。
2. 如果用户不存在，应用构造 `User` ORM 对象；找到用户后，也可以更新 `last_seen_at`。
3. 应用读取或创建该用户的 `Conversation`，再构造 `Message`。`user_id` 和 `conversation_id` 外键维护表之间的引用（PG-4）。
4. SQLAlchemy `AsyncSession` 跟踪这些对象；提交事务后，PostgreSQL 保存新增或修改的行（PG-2、PG-8）。唯一约束和索引分别保护数据规则、帮助查询（PG-5）；需要查询来源数据时可使用 JSONB（PG-6）。
5. 如果表结构以后改变，使用 Alembic 迁移记录并应用变更（PG-7）。

学完这一流程，应能分清 Python 对象、ORM 模型、数据库列和已经提交的数据库记录，并能解释一次请求经过哪些步骤才保存为聊天历史。

---

## PG-附录：本项目数据库文件地图

| 文件 | 角色 |
|------|------|
| `src/db/__init__.py` | 包的公开入口 |
| `src/db/session.py` | 异步引擎、会话工厂、数据库会话依赖 |
| `src/db/models/` | `user.py`、`conversation.py`、`message.py` 中的 ORM 模型 |
| `src/core/auth.py` | 匿名 Cookie 的签发、解析、哈希和用户查找 |
| `src/core/cleanup.py` | 每天清理超过一年未活动的匿名用户 |
| `src/core/config.py` | `database_url` 等数据库相关配置项 |
| `alembic.ini` | Alembic 迁移工具的主配置 |
| `migrations/env.py` | 迁移环境（异步引擎连接、模型发现） |
| `migrations/versions/` | Alembic 版本脚本目录；每个脚本描述一次表结构变更 |
| `src/api/v1/routes/demo/pdf_search/router.py` | 实际使用上述所有组件的 API 端点 |

## PG-参考资料

- [PostgreSQL 17 官方文档](https://www.postgresql.org/docs/17/index.html)、[psql 交互式终端与命令选项](https://www.postgresql.org/docs/17/app-psql.html)、[CREATE DATABASE](https://www.postgresql.org/docs/17/sql-createdatabase.html)
- [约束与外键](https://www.postgresql.org/docs/17/ddl-constraints.html)、[JSON 类型与索引](https://www.postgresql.org/docs/17/datatype-json.html)、[事务隔离](https://www.postgresql.org/docs/17/transaction-iso.html)
- [SQLAlchemy 2.0 ORM 文档](https://docs.sqlalchemy.org/en/20/orm/)
- [SQLAlchemy asyncio 扩展](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html)、[Session 基础](https://docs.sqlalchemy.org/en/20/orm/session_basics.html)、[Declarative 映射](https://docs.sqlalchemy.org/en/20/orm/declarative_styles.html)、[JSON 类型](https://docs.sqlalchemy.org/en/20/core/type_basics.html#sqlalchemy.types.JSON)
- [Alembic 教程与命令](https://alembic.sqlalchemy.org/en/latest/tutorial.html)、[自动生成迁移及其识别边界](https://alembic.sqlalchemy.org/en/latest/autogenerate.html)
- [asyncpg 驱动文档](https://magicstack.github.io/asyncpg/current/)
