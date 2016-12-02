Graceful shutdown and restart is a very useful feature, it allow you to upgrade server or configuration,  and at the same time,
the old server wont be shutdown until all of in-process connections have been finished or reached timeout error.

## Signals

By default, Gem defines two signal actions, `syscall.SIGHUP` and `syscall.SIGTERM`, represent `Restart` and `Shutdown` respectively.

For example, I assume that server's process id as `29744`:

- `kill -HUP 29744` - the process received `syscall.SIGHUP`, and then Gem will fork the new server, and shut down the old server gracefully.
- `kill -TERM 29744` - the process received `syscall.SIGTERM`, and then the server would be shut down gracefully.

## Custom signal actions

[SetSignalAction](https://godoc.org/github.com/go-gem/gem#SetSignalAction) provides the way to custom signal's action.

For example, if you expect that restart the server when received `syscall.SIGUSR1`, you can do this like the following:

```
if err := gem.SetSignalAction(syscall.SIGUSR1,gem.SigRestart) ; err != nil {
    // handle error
}
```

Supported signal actions:

- gem.SigIgnore
- gem.SigRestart
- gem.SigShutdown

**Note: it is no allow to custom syscall.SIGTERM.**

We also provides an [example](https://github.com/go-gem/examples/tree/master/graceful).