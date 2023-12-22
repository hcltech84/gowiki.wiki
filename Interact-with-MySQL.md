# Export environment variables

Our Go code accesses the following environment variables

```bash
export DBUSER="root"
export DBPASS="secret"
```

# Extra information

## What is a Database Handle?

Let's take a look at the following code:

```go
import (
  "database/sql"
  "github.com/go-sql-driver/mysql"
)

// Declare `db` variable of type `*sql.DB`. More on this later.
var db *sql.DB

func main() {
  cfg := mysql.Config(
    User: os.Getenv("DBUSER"),
    Passwd: os.Getenv("DBPASS"),
    Net: "tcp",
    Addr: "127.0.0.1:3306",
    DBName: "recordings",
  )

  // Open a database handle which represents a database connection pool
  db, err = sql.Open("mysql", cfg.FormatDSN())

  // Use the database handle to execute data access operations
  rows, err := db.Query("SELECT * FROM album WHERE artist = ?", name)

  // Calling a Close() method to free resources
  defer rows.Close()
}
```

The example uses the standard package [database/sql](https://pkg.go.dev/database/sql) and its driver `github.com/go-sql-driver/mysql` to:

1. Opens a **database handle** that represents a **connection pool**, then 
2. executes data access operations with the database handle, ...
3. calling a Close() method only when needed to free resource, such as those held by retrieved rows or a prepared statement. For example:


## Reference

- Opening a database handle: https://go.dev/doc/database/open-handle
