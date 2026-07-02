# dotfiles
Store configurations to facilitate the setup of new development stations.

This was created by following the [Atlassian guide](https://www.atlassian.com/git/tutorials/dotfiles).

According to the guide, this is a good script to clone and use this repository:

```
git clone --bare git@github.com:navarrovmn/dotfiles.git $HOME/.cfg
function config {
   /usr/bin/git --git-dir=$HOME/.cfg/ --work-tree=$HOME $@
}
mkdir -p .config-backup
config checkout
if [ $? = 0 ]; then
  echo "Checked out config.";
  else
    echo "Backing up pre-existing dot files.";
    config checkout 2>&1 | egrep "\s+\." | awk {'print $1'} | xargs -I{} mv {} .config-backup/{}
fi;
config checkout
config config status.showUntrackedFiles no
```

# Setting Up the Aliases

```
git init --bare $HOME/.cfg
alias config='/usr/bin/git --git-dir=$HOME/.cfg/ --work-tree=$HOME'
config config --local status.showUntrackedFiles no
echo "alias config='/usr/bin/git --git-dir=$HOME/.cfg/ --work-tree=$HOME'" >> $HOME/.bashrc
```
# References

* [What is a Bare Repository?](https://www.saintsjd.com/2011/01/what-is-a-bare-git-repository/)
* [Git Hooks](https://www.atlassian.com/git/tutorials/git-hooks)
