# Database Bootcamp: PostgreSQL, Redis, and MongoDB

This repository documents a hands-on database exercise completed in Ubuntu running through WSL 2 on Windows. The work demonstrates three different database models: relational data with PostgreSQL, key-value data with Redis, and document data with MongoDB.

## Environment

| Component | Result |
|---|---|
| Operating system | Ubuntu 26.04 LTS on WSL 2 |
| PostgreSQL | 18.4 installed natively in Ubuntu |
| Redis | Installed natively in Ubuntu |
| MongoDB | 7.0.40 running in a Docker container |
| Docker | Docker Desktop integrated with Ubuntu/WSL 2 |

## 1. PostgreSQL: Relational Database

PostgreSQL stores structured data in tables with defined columns and constraints. The installation and verification commands were:

```bash
sudo apt update
sudo apt install -y postgresql postgresql-contrib
sudo systemctl start postgresql
sudo -u postgres psql -c "SELECT version();"
```

The installation completed successfully, a PostgreSQL 18.4 cluster was created, and the version query returned PostgreSQL 18.4.

### Create the database and table

The PostgreSQL shell was opened with:

```bash
sudo -u postgres psql
```

The following SQL created a database, connected to it, created a table, inserted a record, and queried the result:

```sql
CREATE DATABASE bootcamp;
\c bootcamp

CREATE TABLE students (
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  level TEXT
);

INSERT INTO students (name, level)
VALUES ('Alice', 'beginner');

SELECT * FROM students;
```

The query returned:

```text
 id | name  |  level
----+-------+----------
  1 | Alice | beginner
(1 row)
```

The table structure was defined before inserting the data. The `id` column is an automatically generated primary key, and the `name` column cannot be empty because of the `NOT NULL` constraint.

## 2. Redis: Key-Value Database

Redis stores values using keys. It is useful for fast lookups, temporary values, caching, and other use cases where a simple key-value model is appropriate.

Redis was installed and started with:

```bash
sudo apt install -y redis-server
sudo systemctl start redis-server
```

The server was tested with:

```bash
redis-cli ping
```

Result:

```text
PONG
```

The key-value operations were:

```bash
redis-cli SET greeting "Hello from Redis"
redis-cli GET greeting
redis-cli SET temp "expires soon" EX 10
redis-cli TTL temp
```

The first `SET` returned `OK`, and `GET greeting` returned `Hello from Redis`. The temporary key was configured to expire after ten seconds. A later `TTL temp` returned `-2`, which means the key had already expired by the time it was checked.

## 3. MongoDB: Document Database

MongoDB stores records as flexible JSON-like documents. Unlike a relational table, a MongoDB document can contain nested values and arrays.

Docker Desktop was integrated with the Ubuntu WSL 2 distribution. Docker was verified with:

```bash
docker run --rm hello-world
```

MongoDB was started as a separate Docker container:

```bash
docker run --name mongo -p 27017:27017 -d mongo:7
```

The MongoDB shell was opened with:

```bash
docker exec -it mongo mongosh
```

The following commands selected the database, inserted a document, and displayed it:

```javascript
use bootcamp

db.students.insertOne({
  name: "Alice",
  level: "beginner",
  interests: ["sql", "python"]
})

db.students.find().pretty()
```

The inserted document was returned successfully:

```text
{
  _id: ObjectId('...'),
  name: 'Alice',
  level: 'beginner',
  interests: [ 'sql', 'python' ]
}
```

MongoDB reported that the document was acknowledged and assigned an ObjectId. The document contains an array of interests, demonstrating a structure that does not require a separate relational table.

## Comparison

| Database | Data model | Structure | Example from this exercise |
|---|---|---|---|
| PostgreSQL | Relational | Tables, columns, and constraints defined upfront | `students` table with `id`, `name`, and `level` |
| Redis | Key-value | A key points directly to a value | `greeting` points to `Hello from Redis` |
| MongoDB | Document | Flexible JSON-like documents | A student document containing an interests array |

## Reflection

The reflection required for the assignment is available in [`reflection.md`](reflection.md).

## Reproducing the work

The commands in this README can be run again in Ubuntu/WSL 2. PostgreSQL and Redis run as Ubuntu services. MongoDB runs in Docker and can be stopped with `docker stop mongo` and started again with `docker start mongo`.

Do not commit passwords, API keys, private connection strings, or other secrets to this repository. This exercise used local development services only.

## References

1. [PostgreSQL Documentation](https://www.postgresql.org/docs/)
2. [Redis Documentation](https://redis.io/docs/latest/)
3. [MongoDB Documentation](https://www.mongodb.com/docs/)
4. [Docker Desktop WSL 2 Integration](https://docs.docker.com/desktop/features/wsl/)
5. [Ubuntu Documentation](https://documentation.ubuntu.com/)
