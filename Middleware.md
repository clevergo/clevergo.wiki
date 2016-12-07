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

## Usage

```
m := &debugMiddleware{}
router := gem.NewRouter()
router.Use(m)
```

Please refer to https://github.com/go-gem/examples/tree/master/router.

## Skipper

[Skipper](https://godoc.org/github.com/go-gem/gem/middleware#Skipper) defines a function to skip the middleware, most of middlewares contains `Skipper` member.

Let's take a look at Skipper:

```
type Skipper func(ctx *gem.Context) bool
```

As shown in the literal, skip the middleware if `true` has been returned.