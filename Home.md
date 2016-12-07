Welcome to the Gem wiki!

## Install

```
go get github.com/go-gem/gem
```

## Quick Start

```
package main

import (
    "log"
    
    "github.com/go-gem/gem"
)

func main() {
    router := gem.NewRouter()
    router.GET("/", func(ctx *gem.Context) {
        ctx.HTML(200, "Hello world.")
    })

	log.Fatal(gem.ListenAndServe(":8080", router.Handler()))
}
```

## Examples

```
go get github.com/go-gem/examples
```

## Support Us

- :star: the project.
- Spread the word.
- [Contribute](#contribute) to the project.


## Contribute

- [Report issues](https://github.com/go-gem/gem/issues/new)
- Send PRs.
- Improve/fix documentation.

**We’re always looking for help, so if you would like to contribute, we’d love to have you!**
