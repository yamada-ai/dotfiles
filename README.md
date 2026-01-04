# dotfiles

個人用のdotfiles設定です。chezmoiを使ってWSL（Ubuntu）とmacOSの両方で動作するように管理しています。

## 機能

- **環境差分の自動吸収**: Linux/macOSで異なる設定を自動で切り替え
- **秘密情報の暗号化**: GH_TOKENなどの機密情報をageで暗号化して管理
- **シンボリックリンク不要**: chezmoiが自動で適用
- **バージョン管理**: gitで履歴管理

## 管理しているファイル

- `.zshrc` - Zsh設定（環境別テンプレート対応）
- `.zshenv` - Cargo環境変数
- `.gitconfig` - Git設定
- `.tool-versions` - asdfバージョン管理
- `starship.toml` - Starshipプロンプト設定
- `secrets/env.zsh` - 秘密情報（暗号化）

## 必要なツール

- [chezmoi](https://www.chezmoi.io/) - dotfiles管理ツール
- [age](https://github.com/FiloSottile/age) - 暗号化ツール
- [starship](https://starship.rs/) - プロンプト
- [asdf](https://asdf-vm.com/) - バージョン管理
- [zinit](https://github.com/zdharma-continuum/zinit) - Zshプラグインマネージャー

## 新しいマシンでのセットアップ

### 1. chezmoiをインストール

**Linux (WSL):**
```bash
sh -c "$(curl -fsLS get.chezmoi.io)" -- -b ~/.local/bin
```

**macOS:**
```bash
brew install chezmoi
```

### 2. dotfilesを取得して適用

```bash
# GitHubリポジトリから初期化（リポジトリURLは後で設定）
chezmoi init --apply https://github.com/YOUR_USERNAME/dotfiles.git
```

### 3. 秘密情報の復号化

age鍵ファイルを安全な方法で新しいマシンに転送してから：

```bash
# age鍵を配置
mkdir -p ~/.config/chezmoi
cp /path/to/key.txt ~/.config/chezmoi/key.txt
chmod 600 ~/.config/chezmoi/key.txt

# chezmoi設定ファイルを作成
cat > ~/.config/chezmoi/chezmoi.toml << 'EOF'
encryption = "age"
[age]
    identity = "~/.config/chezmoi/key.txt"
    recipient = "age15c04sjudmk0juzv33fa5uje3uu8j7wsdflz97sy7mu3s4hdxh4pqnxvm27"
EOF

# 秘密情報を復号化して適用
chezmoi apply
```

### 4. 依存ツールをインストール

**Linux (WSL):**
```bash
# age
sudo apt install age

# starship
curl -sS https://starship.rs/install.sh | sh

# asdf
git clone https://github.com/asdf-vm/asdf.git ~/.asdf --branch v0.14.0
```

**macOS:**
```bash
brew install age starship asdf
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
# chezmoi管理ディレクトリに移動
chezmoi cd

# 通常のgit操作
git add .
git commit -m "Update zshrc"
git push

# 元のディレクトリに戻る
exit
```

### 他のマシンで最新版を取得

```bash
# 更新を取得して適用
chezmoi update
```

### 差分を確認

```bash
# 現在の設定とchezmoi管理下の差分を確認
chezmoi diff
```

## トラブルシューティング

### age復号化エラー

鍵ファイルが正しく配置されているか確認：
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
    ├── starship.toml            # ~/.config/starship.toml
    └── private_secrets/
        └── encrypted_private_env.zsh.age  # 暗号化された秘密情報
```

## リンク

- [chezmoi公式ドキュメント](https://www.chezmoi.io/)
- [age暗号化ツール](https://github.com/FiloSottile/age)
