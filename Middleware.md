In my opinion, **Middleware** always play important roles in web server, such as **debugger**, **blocker** or **preprocessor**.

## How to write a middleware?

Let's take a look at [Middleware](https://godoc.org/github.com/go-gem/gem#Middleware) interface.

```
type Middleware interface {
    Handle(next Handler) Handler
}
```

It is very simple, we just need implements the `Handle(next Handler) Handler` function.

Let's write the first middleware step by step:

Firstly, defines an empty struct named `debugMiddleware`:

```
type debugMiddleware struct {}
```

Secondly, implements the Middleware's Handle function:

```
func (m *debugMiddleware) Handle(next gem.Handler) gem.Handler {
    return gem.HandlerFunc(func(ctx *gem.Context) {
    		// print the request's method and path.
    		ctx.Logger().Printf("%s: %s\n", ctx.Method(), ctx.Path())

    		// do not forget to invoke the next handler.
    		next.Handle(ctx)
    })
} 
```

## Share data between middlewares

```
// set shared data.
ctx.SetUserValue("name", "foo")
```

```
// get shared data.
ctx.UserValue("name")
```

## Usages

```
router := gem.NewRouter()
router.Use(&debugMiddleware{})
```

Please refer to https://github.com/go-gem/examples/tree/master/router.

## Built-in middlewares

Undetermined