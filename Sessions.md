Gem provides support for sessions, it rely on [sessions package](https://github.com/go-gem/sessions) which provides cookie and filesystem sessions and infrastructure for custom session backends.

## Dependencies

```
go get github.com/go-gem/sessions
```

The usage of sessions package may be obtained in https://github.com/go-gem/sessions.

## Usage

```
import (
        "github.com/go-gem/gem"
        "github.com/go-gem/gem/middleware"
        "github.com/go-gem/sessions"
)
```

Create a [sessions store](https://godoc.org/github.com/go-gem/sessions#Store)

```
store := sessions.NewCookieStore([]byte("something-very-secret"))
```

In order to use session, we should register the [sessions store](https://godoc.org/github.com/go-gem/sessions#Store) and [Sessions middleware](https://github.com/go-gem/gem/wiki/Sessions-middleware).

```
m := middleware.NewSessions()

router := gem.NewRouter()
router.Use(m)
router.GET("/", handler)

srv := gem.New(":8080", router.Handler())
// register sessions store
srv.SetSessionsStore(store)
// start server
log.Fatal(srv.ListenAndServe()) 
```

And then, let's use session in the `handler`
```
func handler(ctx *gem.Context) {
	// session is always non-nil, even if an non-nil error was returned,
	// you can ignore the error, but print the error would be useful for
	// debugging.
	session, err := ctx.SessionsStore().Get(ctx.RequestCtx, "_user")
	defer session.Save(ctx.RequestCtx)
	if err != nil {
		ctx.Logger().Debugln(err)
	}

	// set data into session
	session.Values["name"] = "foo"

	// get data from session
	var name string
	if name,ok := session.Values["name"].(string); !ok {
		name = "default name"
	}

	// Note: you don't need to save session manually, because the sessions 
	// middleware will save it automatically.
}
```

We also provides a simple example of sign in and sign out: 

https://github.com/go-gem/examples/tree/master/session
