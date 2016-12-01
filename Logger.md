Gem defines a [Logger](https://godoc.org/github.com/go-gem/gem#Logger) interface, so it is easy to custom logger.

AFAIK, the following logging packages are compatible with Gem:

- [gem log](https://github.com/go-gem/log) - a simple and leveled logging package, maintained by Gem.
- [logrus](https://github.com/sirupsen/logrus) - structured, pluggable logging package.

For example:

```
package main

import (
	"log"

	"github.com/go-gem/gem"
	"github.com/Sirupsen/logrus"
)

func main() {
	logger := logrus.New()

	srv := gem.New(":8080", func(ctx *gem.Context) {
		ctx.Logger().Println("1")
		ctx.Logger().Infoln("2")
		ctx.Logger().Warningln("3")
		ctx.Logger().Errorln("4")
		ctx.HTML(200, "Hello world.")
	})

	srv.SetLogger(logger)

	log.Fatal(srv.ListenAndServe())
}
```
