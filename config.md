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

We also might want separate configuration for the different app types.

Right now, we also allow to configure certain things with environment
variables.

## Syntax

Git uses its own special syntax.  Conda uses yaml.  We should continue to use
yaml, because it is really easy to read and write from it with the `yaml`
module.

## Errors

Git config has the following types of errors (from the `git help config` manpage):

1. The config file is invalid (ret=3),

2. can not write to the config file (ret=4),

3. no section or name was provided (ret=2),

4. the section or key is invalid (ret=1),

5. you try to unset an option which does not exist (ret=5),

6. you try to unset/set an option for which multiple lines match (ret=5), or

7. you try to use an invalid regexp (ret=6).

On success, the command returns the exit code 0.
