# Practical examples
[[HOME](https://github.com/dbdeployer/dbdeployer/wiki)]

Several examples of dbdeployer usages are avaibale with the command `dbdeployer cookbook`


    $ dbdeployer cookbook list
    # ERROR running dbdeployer cookbook list: exec: "dbdeployer": executable file not found in $PATH

Using this command, dbdeployer can produce sample scripts for common operations.

For example `dbdeployer cookbook create single` will create the directory `./recipes` containing the script `single-deployment.sh`, using the versions available in your machine. If no versions are found, the script `prerequisites.sh` will show which steps to take.

`dbdeployer cookbook create ALL` will create all the recipe scripts .

The scripts in the `./recipes` directory show some of the most interesting ways of using dbdeployer.

Each `*deployment*` or `*operations*` script runs with this syntax:

```bash
./recipes/script_name.sh [version]
```

where `version` is `5.7.23`, or `8.0.12`, or `ndb7.6.9`, or any other recent version of MySQL. For this to work, you need to have unpacked the tarball binaries for the corresponding version. 
See `./recipes/prerequisites.sh` for practical steps.

You can run the same command several times, provided that you use a different version at every call.

```bash
./recipes/single-deployment.sh 5.7.24
./recipes/single-deployment.sh 8.0.13
```

`./recipes/upgrade.sh` is a complete example of upgrade operations. It runs an upgrade from 5.5 to 5.6, then the upgraded database is upgraded to 5.7, and finally to 8.0. Along the way, each database writes to the same table, so that you can see the effects of the upgrade.
Here's an example.
```
+----+-----------+------------+----------+---------------------+
| id | server_id | vers       | urole    | ts                  |
+----+-----------+------------+----------+---------------------+
|  1 |      5553 | 5.5.53-log | original | 2019-03-22 07:48:46 |
|  2 |      5641 | 5.6.41-log | upgraded | 2019-03-22 07:48:54 |
|  3 |      5641 | 5.6.41-log | original | 2019-03-22 07:48:59 |
|  4 |      5725 | 5.7.25-log | upgraded | 2019-03-22 07:49:09 |
|  5 |      5725 | 5.7.25-log | original | 2019-03-22 07:49:14 |
|  6 |      8015 | 8.0.15     | upgraded | 2019-03-22 07:49:25 |
+----+-----------+------------+----------+---------------------+
```
dbdeployer will detect the latest versions available in you system. If you don't have all the versions mentioned here, you should edit the script and use only the ones you want (such as 5.7.25 and 8.0.15).

    $ dbdeployer cookbook
    # ERROR running dbdeployer cookbook: exec: "dbdeployer": executable file not found in $PATH

