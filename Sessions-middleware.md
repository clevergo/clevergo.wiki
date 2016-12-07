[Sessions middleware](https://godoc.org/github.com/go-gem/gem/middleware#Sessions) provides a convenient way to save session, and then clear it.

**Important note**

Application has to clear session anyway, if you does not use [Sessions middleware](https://godoc.org/github.com/go-gem/gem/middleware#Sessions), you should use [sessions.Clear](https://godoc.org/github.com/go-gem/sessions#Clear) to clear the session manually.

See [sessions](https://github.com/go-gem/gem/wiki/Sessions)

**Example**

https://github.com/go-gem/examples/tree/master/session