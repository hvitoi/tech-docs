# GNU

```shell
brew install \
  bash \
  coreutils \
  findutils \
  gawk \
  gnu-sed \
  grep \

# Other GNU binaries not shipped with macos
brew install gnupg
```

```shell
# ~/.bashrc
if [ -x /opt/homebrew/bin/brew ]; then
  eval "$(/opt/homebrew/bin/brew shellenv)"
  export PATH=$HOMEBREW_PREFIX/opt/bash/bin:$PATH
  export PATH=$HOMEBREW_PREFIX/opt/coreutils/libexec/gnubin:$PATH
  export PATH=$HOMEBREW_PREFIX/opt/findutils/libexec/gnubin:$PATH
  export PATH=$HOMEBREW_PREFIX/opt/gawk/libexec/gnubin:$PATH
  export PATH=$HOMEBREW_PREFIX/opt/gnu-sed/libexec/gnubin:$PATH
  export PATH=$HOMEBREW_PREFIX/opt/grep/libexec/gnubin:$PATH
fi
```
