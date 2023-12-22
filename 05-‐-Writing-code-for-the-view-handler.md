# Sub-Tasks

This is quite a big task, containing the following sub-tasks:

- [x] Run a Web Server by using `net/http` standard package
- [x] Writing a view template file
- [x] Writing a function to render template by using `html/template` standard package
- [x] Writing a view handler

# Error tracking

## runtime error: invalid memory address or nil pointer dereference

What causes this error?

```go
func loadPage(id int64) (*Page, error) {
  var p *Page
  row := db.QueryRow("SELECT id, title, body, author FROM page WHERE id = ?", id)
  err := row.Scan(p.ID, p.Title, p.Body, p.Author) // runtime error: invalid memory address or nil pointer dereference
//err := row.Scan(&p.ID, &p.Title, &p.Body, &p.Author) // same error
  if err != nil {
    if err == sql.ErrNoRows {
      return nil, fmt.Errorf("loadPage: No page with id %d", id)
    }
    return nil, fmt.Errorf("loadPage: id %d: %v", id, err)
  }
  return p, nil
}
```

Error explanation: This error means the variable `p` is a `nil` pointer.

Solution 1 (Preferred)

```go
func loadPage(id int64) (*Page, error) {
  p := &Page{} // before: var p *Page
  row := db.QueryRow("SELECT id, title, body, author FROM page WHERE id = ?", id)
  err := row.Scan(&p.ID, &p.Title, &p.Body, &p.Author) // before: err := row.Scan(p.ID, p.Title, p.Body, p.Author)
  if err != nil {
    if err == sql.ErrNoRows {
      return nil, fmt.Errorf("loadPage: No page with id %d", id)
    }
    return nil, fmt.Errorf("loadPage: id %d: %v", id, err)
  }
  return p, nil
}
```

Solution 2

```go
func loadPage(id int64) (*Page, error) {
  var p Page // before: var p *Page
  row := db.QueryRow("SELECT id, title, body, author FROM page WHERE id = ?", id)
  err := row.Scan(&p.ID, &p.Title, &p.Body, &p.Author) // before: err := row.Scan(p.ID, p.Title, p.Body, p.Author)
  if err != nil {
    if err == sql.ErrNoRows {
      return nil, fmt.Errorf("loadPage: No page with id %d", id)
    }
    return nil, fmt.Errorf("loadPage: id %d: %v", id, err)
  }
  return &p, nil // before: return p, nil
}
```

# Reference

- Database Query Example: https://pkg.go.dev/database/sql#example-DB.QueryRowContext
- Writing Web Application: https://go.dev/doc/articles/wiki/#tmp_2

