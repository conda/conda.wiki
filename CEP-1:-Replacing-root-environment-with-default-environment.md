|CEP 1| Conda Enhancement Proposals|
|------|---------------------------|
|Authors| Travis Swicegood |
|Status| WIP |
|Discussion| https://github.com/conda/conda/issues/#TODO |
|Implementation| |

## Goal
Install conda separate from the managed environments.  All dependencies (namely python) would be name spaced in a way to not interact with the system.  This special "system environment" (for lack of a better phrase) would always be on the path and should only ever expose `conda` and the various activation scripts.  During the setup of Anaconda, a default environment should be set that would be automatically activated when starting a shell.  Miniconda would not do this.

## Motivations
Conda has the concept of a root environment which many (most?) of our users simply start using.  That is convenient, but at the expense of hiding some of the functionality of the underlying conda system.  An automatically activated environment remains easy to use while introducing users to the concept of a conda environment.

This simplifies the question of "how do I change my root environment?" (ref: [#1022][]).  Instead of telling users to start over by re-installing, the answer would be something like this (pseudo example):

```bash
$ conda create --name=anaconda3 anaconda python=3.4
$ conda config --set core.default_env=anaconda3
```

### Technical Simplification

At a technical level, conda uses its running process to determine where it is located (ref [#1093][]).  This introduces several issues:

* Conda installed via `pip install conda` generally ends up trying to create package caches and environments inside a virtual environment or at the system level
* We're unable to install conda into a conda environment to use as a library because it can't find where the conda system files (package cache, environments, and so on) live (ref [#1093][])
* Testing conda using `conda build` requires special casing conda installs to allow installation (ref [#1128][])
* Commands like `conda init` are hard to implement correctly because conda's meta data is bound to where its installed
* `conda` and the various activation scripts must be copied or linked into each new environment as the root environment is removed from the PATH to avoid possible bleed-thru
* Activation must include logic for removing the root from the PATH and deactivate must add it back
* Unable to reasonably deactivate "conda" if its on the PATH in or order to revert to system Python (note: I did say reasonably -- you can activate the root path, then deactivate it to remove it, but that's a clever hack not a feature that should be documented)
* Implementation of conda in other languages is more difficult because other languages still require access to `conda` at the command line to know where the root is because of its implicit location

Essentially, this request is that `conda` become a tool that operates on a conda system rather than a bundled as part of it.

## Steps Involved
This can be broken down into several specific steps that are generally independent:

* [ ] Change how conda determines where its system files are from implicit (relying on `sys.prefix`) to convention (relying on known locations when not explicitly provided by environment or configuration) (see [#1093][]).
  * [ ] Display deprecation warning to users who rely on `sys.prefix` and provide configuration command to silence the warning by setting their root directory explicitly.
  * [ ] Eventually (long term, possibly a year or more) remove `sys.prefix` code all together and ask users to run `conda init` to initialize a conda system when unable to find a conda system.
* [ ] Add support for a default environment to the bootstrap scripts and add the appropriate `activate` command to the various shell startup scripts (should be `source activate $(conda config --get core.default_env)` or something similar).
  * [ ] *Possible*: Suggest users clone the "root" environment into their new default environment without the various `conda` packages.
  * [ ] *Possible*: Display warning to users when no `CONDA_DEFAULT_ENV` is set to guide them toward creating a default environment (with accompanying config value to silence the warning).  Note that this is patterned after how `git` manages deprecating old behavior.
* [ ] Replace dependency packages in Miniconda / Anaconda with custom-prefixed versions to avoid PATH pollution.
* [ ] Remove code that removes / adds root environment from PATH on activation / deactivation (put another way: one `conda` is always on the PATH without symlinks).
* [ ] Add `--system` option to `install`, `update`, and `remove` to install conda related packages to the system level.  For example: `conda update --system conda` or `conda install --system conda-env`.
  * [ ] Create a new package `type` using the same meta data that apps do that's called `"type": "system"`.  Packages installed into an environment with that type would display a warning and require an override parameter.  Likewise, packages without that would display a warning and require an override to install to the system level.

[#1022]: https://github.com/conda/conda/pull/1022
[#1093]: https://github.com/conda/conda/pull/1093
[#1128]: https://github.com/conda/conda/pull/1128