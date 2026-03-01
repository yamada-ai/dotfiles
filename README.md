# dotfiles

個人用のdotfiles設定です。chezmoiを使ってWSL（Ubuntu）とmacOSの両方で動作するように管理しています。

## 機能

- **環境差分の自動吸収**: Linux/macOSで異なる設定を自動で切り替え
- **秘密情報の暗号化**: GH_TOKENなどの機密情報をageで暗号化して管理
- **シンボリックリンク不要**: chezmoiが自動で適用
- **バージョン管理**: gitで履歴管理

## Zsh環境

| 役割 | ツール |
|------|--------|
| プラグイン管理 | [sheldon](https://sheldon.cli.rs/) |
| 補完UI | [fzf-tab](https://github.com/Aloxaf/fzf-tab) |
| 履歴検索 Ctrl+R | [fzf](https://github.com/junegunn/fzf) |
| 予測サジェスト | [zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions) |
| 構文ハイライト | [fast-syntax-highlighting](https://github.com/zdharma-continuum/fast-syntax-highlighting) |
| プロンプト | [starship](https://starship.rs/) |

## 管理しているファイル

- `.zshrc` - Zsh設定（環境別テンプレート対応）
- `.zshenv` - Cargo環境変数
- `.gitconfig` - Git設定
- `.tool-versions` - asdfバージョン管理
- `.config/sheldon/plugins.toml` - sheldonプラグイン定義
- `.config/starship.toml` - Starshipプロンプト設定
- `.config/yazi/` - yazi設定（キーバインド・オープナー・プラグイン）
- `secrets/env.zsh` - 秘密情報（暗号化）

## CLI ツール環境

| ツール | 役割 | コマンド |
|--------|------|---------|
| [lazygit](https://github.com/jesseduffield/lazygit) | git TUI（staging・conflict解消・branch管理） | `lazygit` |
| [yazi](https://github.com/sxyazi/yazi) | ファイルマネージャー / ビューワー | **`y`**（終了時に cd 引き継ぎ） |
| [delta](https://github.com/dandavison/delta) | git diff の表示強化 | `git diff` で自動適用 |
| [bat](https://github.com/sharkdp/bat) | シンタックスハイライト付き cat | `cat`（エイリアス） |
| [eza](https://github.com/eza-community/eza) | モダンな ls | `ls` / `ll` / `la` / `lt` |
| [fd](https://github.com/sharkdp/fd) | 高速ファイル検索 | `fd パターン` |
| [zoxide](https://github.com/ajeetdsouza/zoxide) | 履歴ベースのスマート cd | `cd`（上書き） |

### yazi キーバインド

| キー | 機能 |
|------|------|
| `Alt+P` | ファイル名で fuzzy 検索（fd + fzf）→ yazi 内でカーソル移動 |
| `Alt+F` | ファイル内容で検索（ripgrep + fzf） |
| `Enter` | bat でフルスクリーン表示（`q` で yazi に戻る） |
| `q` | yazi 終了（終了時に cd を引き継ぐ） |

### yazi プラグイン（新規マシンでの手動インストールが必要）

`ya pkg install` は `package.toml` を読んで `fr.yazi` を自動インストールする。
`fg.yazi` は `ya pkg` 非対応のため手動クローンが必要：

```bash
# fr.yazi（ファイル内容検索）
ya pkg install

# fg.yazi（ファイル名検索）※ ya pkg 非対応、手動インストール
git clone https://github.com/DreamMaoMao/fg.yazi.git ~/.config/yazi/plugins/fg.yazi
```

## 必要なツール

- [chezmoi](https://www.chezmoi.io/) - dotfiles管理ツール
- [age](https://github.com/FiloSottile/age) - 暗号化ツール
- [sheldon](https://sheldon.cli.rs/) - Zshプラグインマネージャー（Rust製）
- [fzf](https://github.com/junegunn/fzf) - あいまい検索
- [starship](https://starship.rs/) - プロンプト
- [asdf](https://asdf-vm.com/) - バージョン管理

## 新しいマシンでのセットアップ

### 1. 必要パッケージをインストール

**Linux (WSL):**
```bash
sudo apt-get update && sudo apt-get install -y git curl build-essential zsh-completions
chsh -s /usr/bin/zsh
```

**macOS:**
```bash
brew install git curl
```

### 2. chezmoiをインストール

**Linux (WSL):**
```bash
sh -c "$(curl -fsLS get.chezmoi.io)" -- -b ~/.local/bin
```

**macOS:**
```bash
brew install chezmoi
```

### 3. dotfilesを取得して適用

```bash
chezmoi init --apply https://github.com/YOUR_USERNAME/dotfiles.git
```

### 4. 秘密情報の復号化

age鍵ファイルを安全な方法で新しいマシンに転送してから：

```bash
mkdir -p ~/.config/chezmoi
cp /path/to/key.txt ~/.config/chezmoi/key.txt
chmod 600 ~/.config/chezmoi/key.txt

cat > ~/.config/chezmoi/chezmoi.toml << 'EOF'
encryption = "age"
[age]
    identity = "~/.config/chezmoi/key.txt"
    recipient = "age15c04sjudmk0juzv33fa5uje3uu8j7wsdflz97sy7mu3s4hdxh4pqnxvm27"
EOF

chezmoi apply
```

### 5. 依存ツールをインストール

**Linux (WSL):**
```bash
# apt パッケージ
sudo apt-get install -y unzip build-essential zsh-completions \
  ripgrep file imagemagick

# sheldon
curl --proto '=https' --tlsv1.2 -LsSf \
  https://github.com/rossmacarthur/sheldon/releases/latest/download/sheldon-x86_64-unknown-linux-musl.tar.gz \
  | tar xz -C /tmp && mv /tmp/sheldon ~/.local/bin/sheldon

# fzf
git clone --depth 1 https://github.com/junegunn/fzf.git ~/.fzf
~/.fzf/install --key-bindings --completion --no-update-rc --no-bash --no-fish

# starship
curl -sS https://starship.rs/install.sh | sh -s -- --bin-dir ~/.local/bin --yes

# lazygit
LAZYGIT_VERSION=$(curl -s "https://api.github.com/repos/jesseduffield/lazygit/releases/latest" | grep '"tag_name"' | cut -d'"' -f4 | sed 's/v//')
curl -Lo /tmp/lazygit.tar.gz "https://github.com/jesseduffield/lazygit/releases/latest/download/lazygit_${LAZYGIT_VERSION}_Linux_x86_64.tar.gz"
tar xf /tmp/lazygit.tar.gz -C /tmp lazygit && mv /tmp/lazygit ~/.local/bin/lazygit

# yazi
YAZI_URL=$(curl -s "https://api.github.com/repos/sxyazi/yazi/releases/latest" | grep "browser_download_url" | grep "x86_64-unknown-linux-musl.zip" | cut -d'"' -f4)
curl -Lo /tmp/yazi.zip "$YAZI_URL" && unzip -o /tmp/yazi.zip -d /tmp/yazi-extract
cp /tmp/yazi-extract/yazi-x86_64-unknown-linux-musl/yazi ~/.local/bin/yazi
cp /tmp/yazi-extract/yazi-x86_64-unknown-linux-musl/ya ~/.local/bin/ya
chmod +x ~/.local/bin/yazi ~/.local/bin/ya

# delta
DELTA_URL=$(curl -s "https://api.github.com/repos/dandavison/delta/releases/latest" | grep "browser_download_url" | grep "x86_64-unknown-linux-musl.tar.gz" | cut -d'"' -f4)
curl -Lo /tmp/delta.tar.gz "$DELTA_URL"
DELTA_DIR=$(tar tf /tmp/delta.tar.gz | head -1 | cut -d/ -f1)
tar xf /tmp/delta.tar.gz -C /tmp && cp /tmp/${DELTA_DIR}/delta ~/.local/bin/delta

# bat
BAT_URL=$(curl -s "https://api.github.com/repos/sharkdp/bat/releases/latest" | grep "browser_download_url" | grep "x86_64-unknown-linux-musl.tar.gz" | cut -d'"' -f4)
curl -Lo /tmp/bat.tar.gz "$BAT_URL"
BAT_DIR=$(tar tf /tmp/bat.tar.gz | head -1 | cut -d/ -f1)
tar xf /tmp/bat.tar.gz -C /tmp && cp /tmp/${BAT_DIR}/bat ~/.local/bin/bat

# eza
EZA_URL=$(curl -s "https://api.github.com/repos/eza-community/eza/releases/latest" | grep "browser_download_url" | grep "eza_x86_64-unknown-linux-musl.tar.gz\"" | cut -d'"' -f4)
curl -Lo /tmp/eza.tar.gz "$EZA_URL"
tar xf /tmp/eza.tar.gz -C /tmp --strip-components=1 && cp /tmp/eza ~/.local/bin/eza

# fd
FD_URL=$(curl -s "https://api.github.com/repos/sharkdp/fd/releases/latest" | grep "browser_download_url" | grep "x86_64-unknown-linux-musl.tar.gz" | cut -d'"' -f4)
curl -Lo /tmp/fd.tar.gz "$FD_URL"
FD_DIR=$(tar tf /tmp/fd.tar.gz | head -1 | cut -d/ -f1)
tar xf /tmp/fd.tar.gz -C /tmp && cp /tmp/${FD_DIR}/fd ~/.local/bin/fd

# zoxide
curl -sSfL https://raw.githubusercontent.com/ajeetdsouza/zoxide/main/install.sh | sh

# age
sudo apt install age

# asdf（必要な場合）
git clone https://github.com/asdf-vm/asdf.git ~/.asdf --branch v0.14.0
```

**macOS:**
```bash
brew install sheldon fzf age starship lazygit yazi delta bat eza fd zoxide asdf
$(brew --prefix)/opt/fzf/install --key-bindings --completion --no-update-rc --no-bash --no-fish
```

### 6. sheldonプラグインをダウンロード

```bash
sheldon lock
```

### 7. 動作確認

```bash
exec zsh
# git sta<TAB>  → fzfウィンドウで補完候補が出ればOK
# Ctrl+R        → 履歴をインクリメンタル検索
```

## 日常的な使い方

### 設定を編集

```bash
# chezmoiエディタで編集（推奨）
chezmoi edit ~/.zshrc

# 適用
chezmoi apply
```

### 変更をコミット

```bash
chezmoi cd

git add .
git commit -m "Update zshrc"
git push

exit
```

### 他のマシンで最新版を取得

```bash
chezmoi update
```

### 差分を確認

```bash
chezmoi diff
```

## トラブルシューティング

### yazi: キーバインドが発火しない

**原因1: keymap.toml のセクション名が間違っている**
`[manager]` は古い書き方。現在は `[[mgr.prepend_keymap]]` が正しい。

**原因2: Alt キーの記法が間違っている**
`<Alt-p>` は無効。正しくは `<A-p>`。

**原因3: Windows Terminal にキーが吸われている**
`Ctrl+F`（Find）・`Ctrl+Shift+P`（コマンドパレット）などは Windows Terminal が先に捕捉する。
→ `<A-p>` / `<A-f>` など Alt 系キーを使うと回避できる。

### yazi: `ya pkg add` が認証エラーになる

公開リポジトリでも HTTPS clone が詰まる場合は、リポジトリ名が間違っている可能性が高い。
`ya pkg add` は**リポジトリ名ではなくパッケージ名**を使う（README に記載されたコマンドを参照）。

```bash
# 例: リポジトリ名は fg.yazi だがパッケージ名は fr
ya pkg add lpnh/fr   # ← README に書かれているコマンドが正
```

### yazi: プラグインが `Failed to load plugin` になる

`ya pkg add` 後に `ya pkg install` を実行していない可能性がある。

```bash
ya pkg install   # package.toml に書かれた全プラグインをデプロイ
```

### sheldonプラグインが壊れた

```bash
sheldon lock --update   # 全プラグインを最新版に更新
```

### age復号化エラー

```bash
ls -la ~/.config/chezmoi/key.txt
# -rw------- であることを確認
```

### テンプレート展開を確認

```bash
# 実際に生成される内容を確認（適用せずに）
chezmoi cat ~/.zshrc
```

### 強制的に再適用

```bash
chezmoi apply --force
```

## セキュリティ注意事項

- `~/.config/chezmoi/key.txt` は絶対にGitにコミットしない
- age鍵は安全な方法（パスワードマネージャーなど）で保管
- 公開リポジトリにする場合、秘密情報が含まれていないか確認

## ディレクトリ構成

```
~/.local/share/chezmoi/          # chezmoiソースディレクトリ
├── README.md                     # このファイル
├── dot_zshrc.tmpl               # ~/.zshrc（テンプレート）
├── dot_zshenv                   # ~/.zshenv
├── dot_gitconfig                # ~/.gitconfig
├── dot_tool-versions            # ~/.tool-versions
└── dot_config/
    ├── sheldon/
    │   └── plugins.toml         # ~/.config/sheldon/plugins.toml
    ├── starship.toml            # ~/.config/starship.toml
    ├── yazi/
    │   ├── init.lua             # プラグイン初期化
    │   ├── keymap.toml          # キーバインド（Alt+P / Alt+F）
    │   ├── yazi.toml            # オープナー設定
    │   └── package.toml         # ya pkg 管理プラグイン一覧
    └── private_secrets/
        └── encrypted_private_env.zsh.age  # 暗号化された秘密情報
```

## リンク

- [chezmoi公式ドキュメント](https://www.chezmoi.io/)
- [sheldon](https://sheldon.cli.rs/)
- [fzf](https://github.com/junegunn/fzf)
- [age暗号化ツール](https://github.com/FiloSottile/age)
