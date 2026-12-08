# dotfiles

Personal configuration for zsh, tmux, kitty, neovim, visidata and the
Claude Code agent scripts.

Installation **links**, it does not copy. An edit made live is an edit to the
repo, and `git status` tells the truth. Copying is what let four months of
config edits drift out of git unnoticed.

## Layout

| Directory | Holds |
|-----------|-------|
| `zsh/` | `.zshrc`, `.zprofile`, `.p10k.zsh`, an example private overrides file |
| `git/` | `.gitconfig`, global ignore (`~/.config/git/ignore`) |
| `tmux/` | `.tmux.conf`, including the agent status bar |
| `kitty/` | `kitty.conf` |
| `herdr/` | herdr config and the `herdr-nvim` plugin config |
| `nvim/` | `init.lua`, snippets, `after/` syntax |
| `claude/bin/` | The `agent-*` inbox scripts |
| `visidata/` | `.visidatarc` |
| `iterm/` | Old iTerm2 colour schemes, kept for reference |

## Bootstrap a new machine

The repos are cloned over SSH, so authenticate first. No key or token lives in
either repo.

```bash
# 1. Install Homebrew: https://brew.sh/
# 2. Install git and the GitHub CLI
brew install git gh
# 3. Log in. Choose SSH and let gh generate and upload a new key.
gh auth login
# 4. Clone both repos
mkdir -p ~/workspace/personal && cd ~/workspace/personal
git clone git@github.com:olhmr/dotfiles.git
git clone git@github.com:olhmr/dotfiles-private.git
```

If `gh` does not make a key, run `ssh-keygen -t ed25519`, then
`gh ssh-key add ~/.ssh/id_ed25519.pub`.

`~/.ssh/config` is not tracked. Add this so the key loads into the agent
and the macOS keychain:

```
Host github.com
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/id_ed25519
```

Then follow Install and Prerequisites below.

## Install

```bash
make backup   # copies every path the install will touch
make link     # replaces those paths with links into this repo
make doctor   # reports any path that is not the link it should be
```

`make doctor` is how drift gets caught next time. It exits non-zero if any
path is a real file where a link is expected.

`make unlink` removes only the links this Makefile made. It does not restore
the originals, so restore those from `~/dotfiles-backups/<stamp>`.

## The private repo

This repo is public. Anything that names an employer system, a project id, a
ticket or a colleague lives in a separate private repo instead. That is the
rule, so the decision does not need making again each time.

Private config lives in `dotfiles-private`, expected at
`~/workspace/personal/dotfiles-private`. Override the path:

```bash
make link PRIVATE=/some/other/path
```

It holds the agent settings file, the global instructions file, the hooks
directory, the statusline script and `.zshrc_private`.

### Deliberately not tracked anywhere

- `hooks/card.log` records prompts verbatim, including ticket references. It
  also grows with every prompt.
- `nvim/python-env/`, a virtualenv. Recreate it, see below.
- `~/.claude/` itself, apart from the config paths. The agent writes sessions,
  jobs, projects and backups there.

## Prerequisites

Install Homebrew first: https://brew.sh/

```bash
brew bundle --file=Brewfile
```

The `Brewfile` is deliberately small: `bat`, `fd`, `fzf`, `gh`, `fnm`,
`ripgrep`, `zoxide`, `neovim`, plus the Rectangle and font casks. Add tools as they are needed on a
machine.

`make brew-dump` overwrites the `Brewfile` with everything installed on the
current machine. Run it only if you want the file to grow back to that.

### zsh

`.zshrc` uses oh-my-zsh with powerlevel10k and two plugins. None of them are
installed by `brew bundle`, and a new shell errors without them.

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git \
  ~/.oh-my-zsh/custom/themes/powerlevel10k
git clone https://github.com/zsh-users/zsh-autosuggestions \
  ~/.oh-my-zsh/custom/plugins/zsh-autosuggestions
```

The oh-my-zsh installer replaces `~/.zshrc`. Run it before `make link`, not
after. `zoxide` is a bundled oh-my-zsh plugin, and gives `z` and `zi`.
`.zshrc` also calls `pyenv` and `fnm`, which are not in the `Brewfile`. Install
them, or guard those lines, if you see errors.

### kitty

Install with the official installer, not Homebrew, because the cask lags. A
copy in `/Applications/kitty.app` also works. `kitty` and `kitten` only need
to be on the PATH, so the links below are optional in that case.

```bash
curl -L https://sw.kovidgoyal.net/kitty/installer.sh | sh /dev/stdin
ln -sf ~/.local/kitty.app/Contents/MacOS/kitty  ~/.local/bin/kitty
ln -sf ~/.local/kitty.app/Contents/MacOS/kitten ~/.local/bin/kitten
```

**Terminfo.** `xterm-kitty` is not in the system terminfo database. That only
matters over ssh, where `kitten ssh` sends the entry across for you. Use
`kitten ssh <host>`, not `ssh <host>`.

### Fonts

A missing font is the most likely cause of a broken first run. `brew bundle`
installs both patched Fantasque Sans Mono faces, through the
`font-fantasque-sans-mono-nerd-font` cask, which is built from
ryanoasis/nerd-fonts. To install by hand, use that repo and not nerdfonts.com:

1. `FantasqueSansMNerdFontMono-Regular.ttf`, the general font.
2. `FantasqueSansMNerdFont-Regular.ttf`, for icons.

The second is needed because the mono face renders icons too small.

### tmux

Install tmux, then tpm: https://github.com/tmux-plugins/tpm. Press `prefix + I`
to install the plugins `.tmux.conf` declares.

### herdr

`brew bundle` installs the `herdr` binary. `make link` links
`herdr/config.toml` and `herdr/herdr-nvim/config.toml`. The plugins are not
tracked. Install them from GitHub:

```bash
herdr plugin install ChmaraX/herdr-nvim
herdr plugin install persiyanov/herdr-reviewr
```

Check with `herdr plugin list`.

### gh

`~/.config/gh/config.yml` is not tracked, because `gh` rewrites it. Recreate
the one alias:

```bash
gh alias set co 'pr checkout'
```

### neovim

The python provider needs a virtualenv inside the config directory. It is
gitignored, so create it after linking:

```bash
pyenv install 3.14.10
cd nvim && mkdir -p python-env && cd python-env
~/.pyenv/versions/3.14.10/bin/python -m venv env
./env/bin/python3 -m pip install pynvim
```

`pyenv` and `xz` come from the `Brewfile`. `xz` is needed to build Python with
`lzma`. Any current Python 3 works, since pynvim has no version requirement.
Check with `:checkhealth provider`.

Install vim-plug (https://github.com/junegunn/vim-plug), open neovim, run
`:PlugInstall`.

Install ripgrep and fd for telescope performance. Check with
`:checkhealth telescope`.

Treesitter is deliberately unused. Its SQL highlighting was inconsistent, and
it has no jinja2 or dbt support.

Language servers, through Mason:

```
:MasonInstall lua-language-server
:MasonInstall pyright
```

For Scala, see https://github.com/scalameta/nvim-metals

## Other tooling

- [Raycast](https://www.raycast.com/) for search. Bind `cmd + shift + v` to
  the Clipboard History extension.
- [f.lux](https://justgetflux.com/) as a blue-light filter.
