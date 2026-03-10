# Generating additional documentation
[[HOME](https://github.com/dbdeployer/dbdeployer/wiki)]

Between this file and [the API API list](https://github.com/dbdeployer/dbdeployer/blob/master/docs/API/API-1.1.md), you have all the existing documentation for dbdeployer.
Should you need additional formats, though, dbdeployer is able to generate them on-the-fly. Tou will need the docs-enabled binaries: in the distribution list, you will find:

* dbdeployer-1.75.1-docs.linux.tar.gz
* dbdeployer-1.75.1-docs.osx.tar.gz
* dbdeployer-1.75.1.linux.tar.gz
* dbdeployer-1.75.1.osx.tar.gz

The executables containing `-docs` in their name have the same capabilities of the regular ones, but in addition they can run the *hidden* command `tree`, with alias `docs`.

This is the command used to help generating the API documentation.

    $ dbdeployer-docs tree -h
    # ERROR running dbdeployer-docs tree -h: exec: "dbdeployer-docs": executable file not found in $PATH

In addition to the API template, the `tree` command can produce:

* man pages;
* Markdown documentation;
* Restructured Text pages;
* Command line completion script (see next section).

