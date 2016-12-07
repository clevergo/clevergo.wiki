[Request body limit middleware](https://godoc.org/github.com/go-gem/gem/middleware#BodyLimit) sets the maximum allowed size for a request body, if the size exceeds the configured limit, it sends `413 - Request Entity Too Large` response. The body limit is determined based on both `Content-Length` request header and actual body read, which makes it super secure.

## Usage

Import packages

```
import (
    "github.com/go-gem/gem"
    "github.com/go-gem/gem/bytes"
    "github.com/go-gem/gem/middleware"
)
```

Register middleware

```
// maximum allowed size as 2Mb
m := middleware.NewBodyLimit(2 * bytes.MB)
router := gem.NewRouter()
gem.Use(m)
```