# gorilla/mux

## Examples

```go
import (
  "net/http"
  "github.com/gorilla/mux"
)

func main() {
  r := mux.NewRouter()
  r.HandleFunc("/", HomeHandler)
  r.HandleFunc("/producs", ProductsHandler)
  r.HandleFunc("/articles", ArticlesHandler)
  http.Handle("/", r)
}
```

Paths can have variables. Variables are defined using the format `{name}` or `{name:regexp}`

```go
func main() {
  r := mux.NewRouter()
  r.HandleFunc("/producs/{key}", ProductsHandler)
  r.HandleFunc("/articles/{category}/", ArticlesCategoryHandler)
  r.HandleFunc("/articles/{category}/{id:[0-9]+}", ArticleHandler)
}
```

The `name` is used to create a map of route variable which can be retrieved by calling `mux.Vars()`:

```go
func ArticlesCategoryHandler(w http.ResponseWriter, r *http.Request) {
  vars := mux.Vars(r)
  w.WriteHeader(http.StatusOK)
  fmt.Fprintf(w, "Category: %v\n", vars["category"])
}
```

This is all you need to know about basic usage.

## Reference

- Main: https://pkg.go.dev/github.com/gorilla/mux#section-readme