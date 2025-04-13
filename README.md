# Raspberry Pi Preboot Provisioner

Raspberry Pi OSのcloud-init設定ファイルを自動生成するためのツールです。Raspberry Piの初期セットアップを自動化し、SSHログイン可能な環境として構築します。

## 機能

- ホスト名の設定
- 静的IPアドレスの設定
- 管理者アカウントとSSHログイン用アカウントの作成
- SSHキー認証の設定
- パスワード認証の無効化（セキュリティ強化）
- 日本語ロケールと東京タイムゾーンの設定

## 必要条件

- Ansible（バージョン2.9以上推奨）
- Raspberry Pi OSイメージがマウントされたブートパーティション

## 使用方法

1. `vars.sample.yml`を`vars.yml`にコピーします：

```bash
cp vars.sample.yml vars.yml
```

2. `vars.yml`ファイルを編集して、必要な設定を行います：

```yaml
# ブートパーティションのマウントポイント
mount_point: /path/to/boot/mount

# ホスト名
hostname: your-pi-hostname

# ネットワーク設定
host_ip: "192.168.1.100"
cidr_prefix: 24
gateway_ip: "192.168.1.1"

# 管理者アカウント
admin_username: admin
admin_password: "パスワードのSHA512ハッシュ"

# ログインユーザー
login_username: youruser
login_password: "パスワードのSHA512ハッシュ"

# SSHの公開鍵
remote_host_pubkey: "ssh-rsa AAAA..."
```

3. パスワードのSHA512ハッシュを生成するには、以下のコマンドを使用します：

```bash
python3 -c 'import crypt; print(crypt.crypt("your-password", crypt.mksalt(crypt.METHOD_SHA512)))'
```

4. Ansible Playbookを実行します：

```bash
ansible-playbook playbook.yml
```

5. 生成されたファイルがRaspberry Piのブートパーティションに書き込まれます：
   - `network-config`
   - `user-data`
   - `meta-data`

6. SDカードをRaspberry Piに挿入して起動すると、設定が自動的に適用されます。

## 注意事項

- ブートパーティションは事前にマウントしておく必要があります
- パスワードは平文ではなく、SHA512ハッシュとして保存してください
- SSHキー認証を使用することを強く推奨します

## カスタマイズ

テンプレートファイル（`templates/`ディレクトリ内）を編集することで、生成される設定をカスタマイズできます：

- `network-config.j2`: ネットワーク設定
- `user-data.j2`: ユーザーアカウント、SSH設定、ロケール等
- `meta-data.j2`: インスタンスIDとホスト名

## ライセンス

個人利用および改変は自由ですが、再配布は禁止します。