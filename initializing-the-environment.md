# Initializing the environment
[[HOME](https://github.com/dbdeployer/dbdeployer/wiki)]

Immediately after installing dbdeployer, you can get the environment ready for operations using the command

```
$ dbdeployer init
```

This command creates the necessary directories, then downloads the latest MySQL binaries, and expands them in the right place. It also enables [command line completion](#command-line-completion).

Running the command without options is what most users need. Advanced ones may look at the documentation to fine tune the initialization.

    $ dbdeployer init -h
    # ERROR running dbdeployer init -h: exec: "dbdeployer": executable file not found in $PATH


