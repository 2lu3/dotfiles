# dotfiles

task_tracker: linear

## Installation

### macOS / Linux

```bash
sh -c "$(curl -fsLS https://get.chezmoi.io/lb)" -- init --apply 2lu3
```

Homebrew is not installed automatically. Install it before applying this configuration when the selected OS and features require it; installation stops with an error if `brew` is unavailable.

### Sudo権限がない場合の事前Install

#### linuxbrew

```bash
HOMEBREW_NO_SUDO=1 /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)" -- --path "$HOME/.linuxbrew"
```

shell 設定は `$HOME/.linuxbrew/bin/brew` も検出します。

#### base

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl git unzip
```

#### shell

```bash
sudo apt-get install -y zsh
```

#### dev / ai

なし


## Configuration


```toml
[data.features]
shell = false
dev = false
ai = false
gui = false
```

## テスト

このリポジトリではテストは不要であり、テストを維持・実行しません。

## Features

| 機能 | 内容 |
| -- | -- |
| base | Git、ダウンロード・展開に必要な基本ツールと Git 設定。常に有効 |
| shell | zsh、zgen、Starship、lsd と関連設定 |
| dev | Neovim、gh、ghq、peco、direnv、uv、mise と関連設定 |
| ai | OpenCommit、Codex CLI、Claude Code CLI、Paseo CLI、Cage。dev も有効な場合は Neovim の Copilot 設定 |
| gui | WezTerm、AltTab と関連設定。macOS のみ |

機能の選択は独立しています。ai を選択しても dev 全体は有効にならず、OpenCommit に必要な Node.js 24 と mise だけを用意します。

### インストールされるものと sudo 権限

`sudo` 欄は、導入処理の実行時に必要な権限を示します。Ubuntu は `dpkg-query` で導入状態を確認し、必要な場合だけ `sudo` を実行します。

| feature | ソフトウェア | macOS | Ubuntu | sudo |
| -- | -- | -- | -- | -- |
| base | `ca-certificates` | Homebrew formula | apt | macOS: 不要 / Ubuntu: 不足時のみ |
| base | `curl` | Homebrew formula | apt | macOS: 不要 / Ubuntu: 不足時のみ |
| base | `git` | Homebrew formula | apt | macOS: 不要 / Ubuntu: 不足時のみ |
| base | `unzip` | Homebrew formula | apt | macOS: 不要 / Ubuntu: 不足時のみ |
| shell | `lsd` | Homebrew formula | Homebrew formula | 不要 |
| shell | `starship` | Homebrew formula | Homebrew formula | 不要 |
| shell | `zsh` | Homebrew formula | apt | macOS: 不要 / Ubuntu: 不足時のみ |
| shell | `zgen` | `~/.zgen` に git clone | `~/.zgen` に git clone | 不要 |
| dev | `direnv` | Homebrew formula | Homebrew formula | 不要 |
| dev | `fzf` | Homebrew formula | Homebrew formula | 不要 |
| dev | `gh` | Homebrew formula | Homebrew formula | 不要 |
| dev | `ghq` | Homebrew formula | Homebrew formula | 不要 |
| dev / ai | `mise` | Homebrew formula | Homebrew formula | 不要 |
| dev | `neovim` | Homebrew formula | Homebrew formula | 不要 |
| dev | `peco` | Homebrew formula | Homebrew formula | 不要 |
| dev | `ripgrep` | Homebrew formula | Homebrew formula | 不要 |
| dev | `uv` | Homebrew formula | Homebrew formula | 不要 |
| dev / ai | Node.js 24 | mise | mise | 不要 |
| dev / ai | Go 1.25 | mise | mise | 不要 |
| dev | `neovim`（npm パッケージ） | mise npm backend | mise npm backend | 不要 |
| dev | `pynvim` | uv tool | uv tool | 不要 |
| dev | `doq` | uv tool | uv tool | 不要 |
| dev | `ruff` | uv tool | uv tool | 不要 |
| dev | `@fsouza/prettierd` | mise npm backend | mise npm backend | 不要 |
| ai | `opencommit` | mise npm backend | mise npm backend | 不要 |
| ai | `@openai/codex` | mise npm backend | mise npm backend | 不要 |
| ai | `@anthropic-ai/claude-code` | mise npm backend | mise npm backend | 不要 |
| ai | `@getpaseo/cli` | mise npm backend | mise npm backend | 不要 |
| ai | `cage` | mise 管理の Go で `go install` | mise 管理の Go で `go install` | 不要 |
| gui | `alt-tab` | Homebrew cask | 対応なし | 不要 |
| gui | `wezterm` | Homebrew cask | 対応なし | 不要 |

## 設定の変更

```bash
chezmoi edit-config
chezmoi diff
chezmoi apply --dry-run --verbose
chezmoi apply
```

Neovim は絶対行番号を常時表示します。相対行番号を使いたい場合は、`~/.config/nvim/lua/config/options.lua` の `vim.opt.number` に加えて `vim.opt.relativenumber = true` を設定してください。

`chezmoi apply` と `chezmoi update` で導入処理が実行されるのは、導入スクリプト、選択した機能、パッケージ一覧、mise の設定のいずれかが変わったときだけです。導入済みのツールは更新しないので、更新には「アップデート方法」のコマンドを使います。`dot_agents` の rules と skills は、その中身が変わったときに `~/.claude` と `~/.codex` へコピーします。

インストール後は、`.zshenv` に `.zshenv.local` を読み込む行を一度だけ追加します。shell 機能を有効にした場合は、`.zshenv.global` と `.zshrc.global` も同様に読み込みます。この処理は macOS と Linux の両方で動作します。

zsh では `~/.local/bin` を PATH の先頭に置き、そこにある `codex` などのコマンドを優先します。Homebrew や mise の初期化後に加え、プロンプト表示前とディレクトリ移動後にもこの順序を保ちます。

### Claude Code の個人用アカウント

`~/.claude` とは別に、個人用アカウントの設定ディレクトリ `~/.claude-personal` を使えます。このディレクトリがある環境でだけ、`CLAUDE.md`、`dot_agents` の rules と skills、起動スクリプト `~/.local/bin/claude-personal` を配布します。ディレクトリがなければ何も配布しません。`claude-personal` は `CLAUDE_CONFIG_DIR=~/.claude-personal` を設定して `~/.local/bin/claude` を起動するので、ai 機能が必要です。

使い始めるときは、ディレクトリを作ってから配布します。

```bash
mkdir ~/.claude-personal && chezmoi apply
```

次に `claude-personal` を起動して個人アカウントでログインし、`/status` で個人アカウントになっていることを確認します。

## アップデート方法

```bash
chezmoi update
```

```bash
brew update
brew upgrade
```

```bash
uv tool upgrade --all
```

mise のグローバルツールは、指定したバージョンの範囲内で自動更新されます。手動で更新する場合は次のコマンドを実行します。

```bash
mise upgrade --global
```

Cage は mise 管理の Go を使って更新します。

```bash
GOBIN="$HOME/.local/bin" mise exec go@1.25 -- go install github.com/Warashi/cage@latest
```

以前の npm グローバルパッケージや手動配置のバイナリは自動削除しません。

Linux で Cage の書き込み制限を有効にするには、Landlock ABI 2 以降が必要です。Ubuntu 22.04 の標準カーネル（5.15）は対象外で、Ubuntu 24.04 の標準カーネル（6.8）以降を使用してください。

`~/.local/bin` の paseo、oco の起動スクリプトは、`mise which --tool` で取得した本体の絶対パスを `mise exec` で実行します。`mise exec` の中でも `~/.local/bin` が PATH の先頭に残るため、コマンド名で呼ぶと起動スクリプト自身を呼び続けて終わらなくなるのを防ぎます。

Codex と Claude Code の起動スクリプトは、`mise which --tool` で取得した本体の絶対パスを Cage に渡します。`PATH` 上の同じ起動スクリプトを再実行することで、Landlock の制限が繰り返し適用され、上限に達するのを防ぎます。

Cage が書き込みを許可するパスは `~/.config/cage/presets.yaml` で、コマンドごとに設定します。Claude Code には、作業用の `~/ghq`・`/tmp`・`~/.paseo` に加え、設定と認証情報の `~/.claude`・`~/.claude.json`、ログの `~/.cache/claude-cli-nodejs`、セッション間通信のソケットを置く `$XDG_RUNTIME_DIR/cc-socks` への書き込みを許可します。
