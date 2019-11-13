
## Install user-local [pyenv](https://github.com/pyenv/pyenv) Python version manager

1. Download and  run the installer found at `pyenv` repository. The installer clones the `pyenv` [repository](https://github.com/pyenv) (and some additional plugins) to `~/.pyenv`, and sets  `PYENV_ROOT=~/.pyenv`. This can also be done manually.

1. Add `pyenv` to system path and a call to `pyenv -init` in shell login script (e.g. .bashrc):

```bash
$ echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bash_profile
$ echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bash_profile
$ echo -e 'if command -v pyenv 1>/dev/null 2>&1; then\n  eval "$(pyenv init -)"\nfi' >> ~/.bash_profile
```
1. Add ~/bin to system path
$ mkdir -p $HOME/bin && echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bash_profile
$ mkdir -p $HOME/local/bin && echo 'export PATH="$HOME/local/bin:$PATH"' >> ~/.bash_profile

## Install relevant python versions



