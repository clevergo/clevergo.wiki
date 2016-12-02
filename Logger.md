Gem defines a [Logger](https://godoc.org/github.com/go-gem/gem#Logger) interface, so it is easy to custom logger.

AFAIK, the following logging packages are compatible with Gem:

- [gem log](https://github.com/go-gem/log) - a simple and leveled logging package, maintained by Gem.
- [logrus](https://github.com/sirupsen/logrus) - structured, pluggable logging package.

By default, [gem log](https://github.com/go-gem/log) is used as default logger.

## Custom logger

You can use the API named [Server.SetLogger](https://godoc.org/github.com/go-gem/gem#Server.SetLogger) to custom logger that you like, such as [logrus](https://github.com/sirupsen/logrus).

For example:
```
// Create a server.
srv := gem.New(":8080", func(ctx *gem.Context) {
    ctx.Logger().Infoln("...")
})

// Create logrus's Logger instance.
logger := logrus.New()
// Set Logger
srv.SetLogger(logger)
```

We also provides an [example](https://github.com/go-gem/examples/tree/master/logger).