# Step 1: Export environment variables

To connect to MySQL, we'll need to export the following environment variables

```bash
export DBUSER="root"
export DBPASS="secret"
```

# Step 2: Write code

```go
var db *sql.DB
```

# Extra information

## What is a database handle?

The database/sql package simplifies database access by reducing the need for you to manage database connections.

In many data access APIs, you need to explicitly open a connection, do work, then close the connection.

In database/sql, your code instead:

1. Opens a **database handle** that represents a **connection pool**, then 
2. executes data access operations with the database handle, ...
3. calling a Close() method only when needed to free resource, such as those held by retrieved rows or a prepared statement. For example:

```go
// Open a database handle that represents a connection pool
var db *sql.DB
db, err = sql.Open("mysql", cfg.FormatDSN())

// Execute data access operations with the database handle
rows, err := db.Query("SELECT * FROM album WHERE artist = ?", name)

// Calling a Close() method to free resources
defer rows.Close()
```

## Reference

- Opening a database handle: https://go.dev/doc/database/open-handle
