```bash
git clone --bare git@github.com:vkorenev/dotfiles.git $HOME/.dotfiles
```
or
```bash
git clone --bare https://github.com/vkorenev/dotfiles.git $HOME/.dotfiles
```
then
```bash
alias dotfiles="/usr/bin/git --git-dir=$HOME/.dotfiles/ --work-tree=$HOME"
dotfiles config --local status.showUntrackedFiles no
dotfiles checkout
```
