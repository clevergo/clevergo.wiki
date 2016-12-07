The compress middleware transparently compresses response body if the request contains `gzip` or `deflate` in `Accept-Encoding` header, see [`fasthttp.CompressHandlerLevel`](https://godoc.org/github.com/valyala/fasthttp#CompressHandlerLevel)

## Usages
Import middleware package

```
import (
        "github.com/go-gem/gem"
        "github.com/go-gem/gem/middleware"
)
```

Register compress middleware

```
m := middleware.NewCompress(middleware.CompressBestSpeed)
router := gem.NewRouter()
gem.Use(m)
```

## Compress levels

- CompressNoCompression - equal to `fasthttp.CompressNoCompression`
- CompressBestSpeed - equal to `fasthttp.CompressBestSpeed`
- CompressBestCompression - equal to `fasthttp.CompressBestCompression`
- CompressDefaultCompression - equal to `fasthttp.CompressDefaultCompression`