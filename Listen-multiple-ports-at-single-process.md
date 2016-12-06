In order to listen multiple ports at single process, we need `sync.WaitGroup` to wait for all of servers to finish  their work.

For example, we assume that listen on `:8080` and `:8081`.

Firstly, create a pointer which point to `sync.WaitGroup`

```
wg := &sync.WaitGroup{}
wg.Add(2)
```

Secondly, start a server `:8080`

```
go func() {
        s := gem.New(":8080", func(ctx *gem.Context) {
                ctx.SetBodyString("Hello foo.")
        })
        log.Println(s.ListenAndServe())
        wg.Done() // the current server has finished it's work.
}()
```

And then start the other server `:8081`

```
go func() {
        s := gem.New(":8081", func(ctx *gem.Context) {
                ctx.SetBodyString("Hello bar.")
        })
        log.Println(s.ListenAndServe())
        wg.Done() // the current server has finished it's work.
}()
```

Finally, we should wait for all of servers to finish their work

```
wg.Wait()
```

## Example

https://github.com/go-gem/examples/tree/master/multiport
