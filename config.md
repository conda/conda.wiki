# Configuration

These are the characteristics of `git config`, which we want to emulate in
conda.

## Refernces

`git help config` has all the information.  http://git-scm.com/book/ch1-5.html
is also a good reference.

## Config file location

git has three different locations that a config file can be.  The most local
version take precedence.

- System: writes to `/etc/gitconfig` (`$(prefix)` is generally
  nothing).

- Global: writes to `~/.gitconfig`

- Local: writes to the repository `.git/config`. If no file option is given to
  `git config`, `--local` is the default.

(these locations are a little different on Windows)

There is also a `--file` option which can write to any file.

For conda, these could correspond to

- System: Is it still useful to have a system-wide configuration? It may be,
  so that sysadmins can easily deploy channels.

- Global: This corresponds to `~/.condarc`. I'm not a huge fan of the word
  "global", but maybe there's a good reason for it.

- Local: This might correspond to environment specific configuration.


## Syntax

Git uses its own special syntax.  Conda uses yaml.  We should continue to use
yaml, because it is really easy to read and write from it with the `yaml`
module.
