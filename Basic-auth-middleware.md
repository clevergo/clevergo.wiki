[Basic auth middleware](https://godoc.org/github.com/go-gem/gem/middleware#BasicAuth) provides a HTTP basic authentication.

- For valid credentials it calls the next handler.
- For invalid credentials, it sends “401 - Unauthorized” response.
- For empty or invalid Authorization header, it sends `400 - Bad Request` response.

## Usage

```
import (
        "github.com/go-gem/gem"
        "github.com/go-gem/gem/middleware"
)
```

define an validator

```
func validator (username, password string) bool {
        return username == "foo" && password == "foopsw"
}
```

create a basic auth middleware
```
m := middleware.NewBasicAuth(validator)
```

Register middleware
```
router := gem.NewRouter()
router.Use(m)
```

## Custom

Sometime we need get the username from the middleware, we can custom the `OnValid` method:

```
m.OnValid = func(ctx *gem.Context, username string) {
        ctx.SetUserValue("username", username)
}
```

and then, we can get the username like this:

```
ctx.UserValue("username")
```

