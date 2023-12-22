# Error tracking

## ERR01

Error message: `runtime error: invalid memory address or nil pointer dereference`

### What causes this error?

```go
func loadPage(id int64) (*Page, error) {
  var p *Page
  // Query page by id
  row := db.QueryRow("SELECT id, title, body, author FROM page WHERE id = ?", id)
  err := row.Scan(p.ID, p.Title, p.Body, p.Author) // runtime error: invalid memory address or nil pointer dereference
  if err != nil {
    if err == sql.ErrNoRows {
      return nil, fmt.Errorf("loadPage: No page with id %d", id)
    }
    return nil, fmt.Errorf("loadPage: id %d: %v", id, err)
  }
  return p, nil
}
```

### Error explanation

This error means the variable `p` is a `nil` pointer.

### Solution

The following code works:

```go
func loadPage(id int64) (*Page, error) {
  var p Page // before: var p *Page
  // Query page by id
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