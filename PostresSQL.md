# PostresSQL@17.10-1
```sh
docker run -d --name postgres17 -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=1234 -e POSTGRES_DB=testdb -p 5432:5432 postgres:17
```
* `SELECT version();`
