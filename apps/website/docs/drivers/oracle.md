# Oracle

## 安装

```shell
npm install oracledb
```

默认情况下，[oracledb](https://github.com/oracle/node-oracledb) 使用“thin 模式”进行连接。要启用“thick 模式”，需要按照其[用户指南](https://node-oracledb.readthedocs.io/en/latest/user_guide/installation.html)里的安装说明操作。

## 数据源选项

有关常用数据源选项，请参见[数据源选项](../data-source/2-data-source-options.md)。

- `sid` - 系统标识符 (SID) 用于标识特定的数据库实例。例如，“sales”。
- `serviceName` - 服务名称是数据库服务的标识符。例如，`sales.us.example.com`。

## 列类型

`char`，`nchar`，`nvarchar2`，`varchar2`，`long`，`raw`，`long raw`，`number`，`numeric`，`float`，`dec`，`decimal`，`integer`，`int`，`smallint`，`real`，`double precision`，`date`，`timestamp`，`timestamp with time zone`，`timestamp with local time zone`，`interval year to month`，`interval day to second`，`bfile`，`blob`，`clob`，`nclob`，`rowid`，`urowid`
## Oracle 专有行为

### 自定义 `UPDATE RETURNING` 子句

当更新、软删除或恢复查询使用带输出绑定的 SQL 字符串（例如 `.returning('"version" INTO :version')`）时，`UpdateResult.raw` 包含驱动程序返回的输出绑定值。例如，某一行返回的版本为 `2`，则原始结果是 `[[2]]`。TypeORM 无法将这些绑定值映射到实体列，因此会按主键单独执行 `SELECT` 刷新传入 `whereEntity()` 的实体，除非设置了 `updateEntity(false)`。
