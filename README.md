# async_pg 示例

## 本示例演示了以下技术

- `tokio_postgres`
- 使用 `tokio_pg_mapper` 进行 postgres 数据映射
- `deadpool_postgres` 用于连接池
- `dotenv` + `config` 用于配置管理

## 使用说明

### 注意：

在许多 Linux 发行版上，您可能需要确保使用正确的 SQL 用户运行命令。您可以在 shell 命令前添加 `sudo -u postgres` 前缀。

1. 创建数据库用户

   ```shell
   createuser -P test_user
   ```

   输入您选择的密码。以下说明假设您使用 `testing` 作为密码。

   此步骤是**可选的**，您也可以使用现有的数据库用户。只需确保在后续步骤中将 `test_user` 替换为您选择的数据库用户，并相应地更改包含配置的 `.env` 文件。

   使用 SQL 的替代方法：

   ```sql
   CREATE USER test_user WITH PASSWORD 'testing';
   ```

2. 创建数据库

   ```shell
   createdb -O test_user testing_db
   ```

   使用 SQL 的替代方法：

   ```sql
   CREATE DATABASE testing_db OWNER test_user;
   ```

3. 初始化数据库

   ```shell
   psql -f sql/schema.sql testing_db
   ```

   此步骤可以重复执行，它会清除数据库，因为它会删除并重新创建数据库中使用的模式 `testing`。

4. 向新用户授予权限

   ```sql
   GRANT ALL PRIVILEGES ON SCHEMA testing TO test_user;
   GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA testing TO test_user;
   GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA testing TO test_user;
   ```

5. 创建 `.env` 文件：

   ```ini
   SERVER_ADDR=127.0.0.1:8080
   PG__USER=test_user
   PG__PASSWORD=testing
   PG__HOST=127.0.0.1
   PG__PORT=5432
   PG__DBNAME=testing_db
   PG__POOL_MAX_SIZE=16
   ```

6. 运行服务器：

   ```shell
   cargo run
   ```

7. 使用不同的终端向正在运行的服务器发送 HTTP POST 请求：

   ```shell
   echo '{"email": "ferris@thecrab.com", "first_name": "ferris", "last_name": "crab", "username": "ferreal"}' | http -f --json --print h POST http://127.0.0.1:8080/users
   ```

   **...或者使用 curl...**

   ```shell
   curl -i -d '{"email": "ferris@thecrab.com", "first_name": "ferris", "last_name": "crab", "username": "ferreal"}' -H 'Content-Type: application/json' http://127.0.0.1:8080/users
   ```

   用户名存在唯一约束，因此发送此请求两次将返回内部服务器错误（HTTP 500）。
