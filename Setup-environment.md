
## Install [pyenv](https://github.com/pyenv/pyenv) Python version manager

Simply run the automatic installer:

```bash
$ curl https://pyenv.run | bash
```
The installer does the following things:

1. Sets `PYENV_ROOT=~/.pyenv`
1. Clones `pyenv` [repositories](https://github.com/pyenv) (and additional plugins) to `~/.pyenv`

Add `~/.pyenv/bin` to PATH by adding the following line to `.bash_profile`:
```bash
export PATH=\"${PYENV_ROOT}/bin:\$PATH\"
```
Load 


