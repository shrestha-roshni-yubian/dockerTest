# 検証ラボ: portable-demo（別PCでも同じWebを動かす）

## 目的

- **同じ** `docker-compose.yml` と HTML を使って
- PC-A と PC-B の両方で
- `http://localhost:8080` に同じページを出す

このラボは移行方法①（Git + Compose）の実践です。

通し手順（英語・スクリーンショット / Git PAT 含む）:  
[docs/from-zero-to-portable-demo.md](../../docs/from-zero-to-portable-demo.md)

---

## 事前条件（各PC）

1. [PCセットアップ](../../docs/ja/pc-setup-checklist.md) 完了
2. `sudo docker run hello-world` が成功している
3. `sudo docker compose version` が使える

---

## PC-A（今のPC）での手順

### 1. リポジトリを Linux ホームに置く（推奨）

PowerShell から Ubuntu を開き:

```bash
cd ~
# まだ clone していない場合の例
# git clone <リポジトリURL> dockerTest
cd dockerTest/labs/portable-demo   # パスは実際の場所に合わせて変更
pwd
ls -la
```

### 2. 起動前に内容を確認

```bash
cat docker-compose.yml
```

やること:

- イメージ `nginx:1.27-alpine` を取得
- ホストの `./html` をコンテナのドキュメントルートに読み取り専用マウント
- ホスト `8080` → コンテナ `80`

### 3. 起動（承認のうえで実行）

```bash
sudo docker compose up -d
sudo docker compose ps
sudo docker images | head
```

### 4. 確認

- Ubuntu から: `curl -I http://127.0.0.1:8080`
- Windows ブラウザ: `http://localhost:8080`

「portable-demo」のページが見えれば成功です。

### 5. 停止（消さずに止めるだけ）

```bash
sudo docker compose stop
```

完全削除（コンテナ削除。イメージは残る）は **承認後** のみ:

```bash
# 承認後のみ
# sudo docker compose down
```

---

## PC-B（別のPC）での手順

1. 同じ土台を用意（WSL2 + Ubuntu 24.04 + Docker Engine）
2. この Git リポジトリを **同じブランチ / 同じコミット** で取得
3. `labs/portable-demo` で同じコマンド:

```bash
cd labs/portable-demo
sudo docker compose up -d
```

4. ブラウザで `http://localhost:8080`

HTML の文言とバッジ（`nginx:1.27-alpine · port 8080`）が PC-A と同じなら、**別PCでも同じプログラムが動いている**状態です。

---

## オフラインで運ぶ場合（方法②の併用）

PC-A:

```bash
sudo docker pull nginx:1.27-alpine
sudo docker save -o nginx-1.27-alpine.tar nginx:1.27-alpine
```

PC-B:

```bash
sudo docker load -i nginx-1.27-alpine.tar
cd labs/portable-demo
sudo docker compose up -d
```

（Compose ファイルと `html/` も USB または Git で一緒に渡すこと。）

---

## うまくいかないとき

| 症状 | 確認 |
|------|------|
| `docker compose` が無い | `docker-compose-plugin` が入っているか |
| ポート in use | 別プロセスが 8080 を使用 → 一時的に compose の左辺ポートを変更（両PCで揃える） |
| ブラウザで開けない | WSL の `curl` は成功するか。成功なら Windows 側の firewall / 別ソフトウェアを疑う |
| pull 失敗 | ネット / プロキシ / 社内制限 → save/load へ |

出力をチャットに貼れば、DEBUG モードで原因を一緒に切り分けます。

---

## 報告してほしい出力（検証記録用）

PC-A と PC-B のそれぞれで:

```bash
uname -a
docker --version
sudo docker compose version
sudo docker compose ps
curl -s http://127.0.0.1:8080 | head
```
