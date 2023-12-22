# Export environment variables

Our Go code accesses the following environment variables

```bash
export DBUSER="root"
export DBPASS="secret"
```

# Extra information

## What is a Database Handle?

In the code below, `db` is called a Database Handle. So:
- A Database Handle is created/opened by using the `database/sql` standard package and its driver `github.com/go-sql-driver/mysql`.
- We can use a Database Handle to interact with a Database Server.
- A Database Handle represents a Database Connection Pool.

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

## Reference

- Opening a database handle: https://go.dev/doc/database/open-handle
