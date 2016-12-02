`Server` embedded `fasthttp.Server`, but it is not exported.

## Simple HTTP server

Let's start a simple HTTP server:

```
log.Println(gem.ListenAndServe(":8080", func(ctx *gem.Context) {
    ctx.HTML(200, "Hello world.")
}))
```

It equal to the following code:

```
srv := gem.New(":8080", func(ctx *gem.Context) {
    ctx.HTML(200, "Hello world.")
})

log.Println(srv.ListenAndServe())
```

## Configuration

Gem provides a API [Server.LoadConfig](https://godoc.org/github.com/go-gem/gem#Server.LoadConfig) to custom server's configuration.

See also [ServerConfig](https://godoc.org/github.com/go-gem/gem#ServerConfig) and [Server.LoadConfig](https://godoc.org/github.com/go-gem/gem#Server.LoadConfig).

## Logger

By default, [Gem logger](https://github.com/go-gem/log) is used.

If you expect to custom logger, please refer to [Logger](https://github.com/go-gem/gem/wiki/Logger).

## APIs

- [ListenAndServe](https://godoc.org/github.com/go-gem/gem#ListenAndServe)
- [ListenAndServeTLS](https://godoc.org/github.com/go-gem/gem#ListenAndServeTLS)
- [ListenAndServeUNIX](https://godoc.org/github.com/go-gem/gem#ListenAndServeUNIX)