# Main operations
[[HOME](https://github.com/dbdeployer/dbdeployer/wiki)]

(See this ASCIIcast for a demo of its operations.)
[![asciicast](https://asciinema.org/a/165707.png)](https://asciinema.org/a/165707)

## Overview

With dbdeployer, you can deploy a single sandbox, or many sandboxes  at once, with or without replication.

The main command is `deploy` with its subcommands `single`, `replication`, and `multiple`, which work with MySQL tarball that have been unpacked into the _sandbox-binary_ directory (by default, $HOME/opt/mysql.)

To use a tarball, you must first run the `unpack` command, which will unpack the tarball into the right directory.

For example:

    $ dbdeployer unpack mysql-8.0.4-rc-linux-glibc2.12-x86_64.tar.gz
    Unpacking tarball mysql-8.0.4-rc-linux-glibc2.12-x86_64.tar.gz to $HOME/opt/mysql/8.0.4
    .........100.........200.........292

    $ dbdeployer deploy single 8.0.4
    Database installed in $HOME/sandboxes/msb_8_0_4
    . sandbox server started


The program doesn't have any dependencies. Everything is included in the binary. Calling *dbdeployer* without arguments or with `--help` will show the main help screen.

    $ dbdeployer --version
    # ERROR running dbdeployer --version: exec: "dbdeployer": executable file not found in $PATH

    $ dbdeployer -h
    # ERROR running dbdeployer -h: exec: "dbdeployer": executable file not found in $PATH

The flags listed in the main screen can be used with any commands.
The flags `--my-cnf-options` and `--init-options` can be used several times.

## Unpack

If you don't have any tarballs installed in your system, you should first `unpack` it (see an example above).

    $ dbdeployer unpack -h
    # ERROR running dbdeployer unpack -h: exec: "dbdeployer": executable file not found in $PATH

## Deploy single

The easiest command is `deploy single`, which installs a single sandbox.

    $ dbdeployer deploy -h
    # ERROR running dbdeployer deploy -h: exec: "dbdeployer": executable file not found in $PATH

    $ dbdeployer deploy single -h
    # ERROR running dbdeployer deploy single -h: exec: "dbdeployer": executable file not found in $PATH

## Deploy multiple

If you want more than one sandbox of the same version, without any replication relationship, use the `deploy multiple` command with an optional `--nodes` flag (default: 3).

    $ dbdeployer deploy multiple -h
    # ERROR running dbdeployer deploy multiple -h: exec: "dbdeployer": executable file not found in $PATH

## Deploy replication

The `deploy replication` command will install a master and two or more slaves, with replication started. You can change the topology to *group* and get three nodes in peer replication, or compose multi-source topologies with *all-masters* or *fan-in*.

    $ dbdeployer deploy replication -h
    # ERROR running dbdeployer deploy replication -h: exec: "dbdeployer": executable file not found in $PATH

As of version 1.21.0, you can use Percona Xtradb Cluster tarballs to deploy replication of type *pxc*. This deployment only works on Linux.

## Re-deploy a sandbox

If you run a deploy statement a second time, the command will fail, because the sandbox exists already. To overcome the restriction, you can repeat the operation with the option `--force`.

```
$ dbdeployer deploy  single 8.0
# 8.0 => 8.0.22
Database installed in $HOME/sandboxes/msb_8_0_22
run 'dbdeployer usage single' for basic instructions'
. sandbox server started

$ dbdeployer deploy  single 8.0
# 8.0 => 8.0.22
error creating sandbox: 'check directory directory $HOME/sandboxes/msb_8_0_22 already exists. Use --force to override'

$ dbdeployer deploy  single 8.0 --force
# 8.0 => 8.0.22
Overwriting directory $HOME/sandboxes/msb_8_0_22
stop $HOME/sandboxes/msb_8_0_22
Database installed in $HOME/sandboxes/msb_8_0_22
run 'dbdeployer usage single' for basic instructions'
. sandbox server started
```

For a quicker reset, all single sandboxes have a command `wipe_and_restart`. The replication sandboxes (except NDB and PXC) have a command `wipe_and_restart_all`.
Running such command will delete the data directory in all nodes, and re-create them.

```
$ ~/sandboxes/msb_8_0_22/wipe_and_restart
Terminating the server immediately --- kill -9 72889
[...]
Database installed in /home/gmax/sandboxes/msb_8_0_22
. sandbox server started

$ ~/sandboxes/rsandbox_8_0_22/wipe_and_restart_all
# executing 'send_kill' on /home/gmax/sandboxes/rsandbox_8_0_22
[...]
Database installed in /home/gmax/sandboxes/rsandbox_8_0_22/master
[...]
Database installed in /home/gmax/sandboxes/rsandbox_8_0_22/node1
[...]
Database installed in /home/gmax/sandboxes/rsandbox_8_0_22/node2
[...]
# executing 'start' on /home/gmax/sandboxes/rsandbox_8_0_22
executing 'start' on master
. sandbox server started
executing 'start' on slave 1
. sandbox server started
executing 'start' on slave 2
. sandbox server started
initializing slave 1
initializing slave 2
```

