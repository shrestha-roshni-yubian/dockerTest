# 同じ環境で動かす考え方（別PC対応）

## 1. 問題（なぜ必要か）

会社のPCと自宅のPC、またはチームメンバーのPCで、次のような差が出ます。

- OS のバージョンが違う
- Java / Node / PostgreSQL の入れ方が違う
- 「自分のPCでは動くが、別のPCでは動かない」

**コンテナ**は、アプリとその依存関係を「箱」にまとめ、ホストOSの細かい差を吸収します。

## 2. このコースで目指す共通構成

どの検証用PCでも、次を揃えます。

```
Windows 11
  └── WSL 2（Linux カーネル）
        └── Ubuntu 24.04 LTS
              └── Docker Engine（dockerd + CLI）
                    └── アプリ用コンテナ（例: Nginx / 後で Spring Boot + PostgreSQL）
```

ポイント:

- **移すのは「動いているコンテナそのもの」より「再現手順（定義）」**が基本です。
- 定義の中心は **Dockerfile** と **docker-compose.yml**、そしてそれらを置く **Git リポジトリ**です。

## 3. 「環境が同じ」とは何を揃えるか

| 揃えるもの | 例 | 誰が持つか |
|------------|----|------------|
| ホストの土台 | WSL2 + Ubuntu 24.04 + Docker Engine | 各PCでインストール |
| アプリの定義 | Dockerfile / Compose / 設定ファイル | Git で共有 |
| イメージ | `nginx:1.27` など **タグ固定** | レジストリから pull、または build |
| データ（任意） | DB のボリューム | 別途バックアップ／初回は空でOK |

**イメージタグを `latest` のままにしない**（可能な限りバージョン固定）と、別日・別PCでも挙動が安定します。

## 4. 推奨の再現フロー（職場でよく使う）

```
PC-A（開発）                         PC-B（別マシン）
  │                                    │
  │ 1. Git にプロジェクトを push        │
  │ 2. Dockerfile / compose を確定      │
  │───────────────────────────────────►│ 3. git clone
  │                                    │ 4. 同じ Docker Engine を用意
  │                                    │ 5. docker compose up --build
  │                                    │ 6. 同じ URL / 同じポートで確認
```

これが「別PCでも同じプログラムを動かす」標準解です。

## 5. やってはいけないこと（初心者が迷いやすい点）

| やりがち | なぜ弱いか |
|----------|------------|
| コンテナを USB に丸ごとコピーしようとする | コンテナはホストの Docker 管理下の実行単位。**定義から作り直す**方が正しい |
| Windows に入れた Java と Linux コンテナを混同する | 実行場所が違う。このコースでは **Ubuntu 上の Docker** で揃える |
| 秘密情報（パスワード）を Git に直書き | 漏洩リスク。`.env` は共有せず、各PCで用意（後の課題） |
| 承認なしの `docker system prune` / ボリューム削除 | データ消失。このリポジトリのルールでも禁止 |

## 6. 次に読む文書

- 土台の揃え方 → [pc-setup-checklist.md](pc-setup-checklist.md)
- 移行手段の比較 → [migration-methods.md](migration-methods.md)
- 手を動かす検証 → [labs/portable-demo](../../labs/portable-demo/README.ja.md)
