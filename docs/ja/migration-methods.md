# コンテナ環境の移行・共有方法

「別PCに移す」にはいくつか手段があります。職場では **①が標準**、オフライン時に **②**、チーム配布で **③** を使います。

---

## 方法①（推奨）: Git + Dockerfile / Compose で再構築

### 概念

アプリの「レシピ」をコードとして共有し、各PCでイメージを **build** または **pull** して起動します。

### なぜ必要か

- 再現性が高い
- 差分が Git で追える
- コンテナの中身を USB で運ぶより安全で運用しやすい

### 手順概要

**PC-A**

```bash
cd ~/projects/dockerTest   # 例
git status
git push                   # リモートへ（権限がある場合）
```

**PC-B**

```bash
git clone <このリポジトリのURL>
cd dockerTest/labs/portable-demo
sudo docker compose up -d --build
```

ブラウザで `http://localhost:8080` を開く（WSL2 では Windows 側ブラウザから localhost 転送されることが多いです）。

### 向いているケース

日常開発、チーム共有、長期メンテ。

---

## 方法②: イメージをファイルで運ぶ（`docker save` / `docker load`）

### 概念

すでに手元にあるイメージを tar に書き出し、別PCで読み込みます。

### なぜ必要か

- インターネットや Docker Hub に出せない
- 社内プロキシで pull できない
- オフライン検証

### 手順（例: hello-world やデモ用イメージ）

**PC-A（書き出し）**

```bash
sudo docker images
sudo docker save -o hello-world.tar hello-world:latest
# 必要なら USB / 共有フォルダへコピー
ls -lh hello-world.tar
```

**PC-B（読み込み）**

```bash
sudo docker load -i hello-world.tar
sudo docker images
sudo docker run --rm hello-world
```

Compose 利用時は、先にイメージを load してから `docker compose up` します（Compose が参照するイメージ名・タグと一致させる）。

### 注意

- tar は大きくなりやすい
- **Dockerfile が無いと後から再現・修正しづらい**
- 秘密情報がイメージに焼き付いていないか確認する

---

## 方法③: コンテナレジストリ（Docker Hub / 社内レジストリ）

### 概念

`docker push` でレジストリに置き、別PCで `docker pull` します。

### なぜ必要か

- 複数人・複数PCへの配布
- CI で作ったイメージを開発機で使う

### 手順イメージ

```bash
# PC-A
sudo docker tag myapp:1.0 registry.example.com/team/myapp:1.0
sudo docker push registry.example.com/team/myapp:1.0

# PC-B
sudo docker pull registry.example.com/team/myapp:1.0
sudo docker run --rm -p 8080:80 registry.example.com/team/myapp:1.0
```

会社のレジストリ URL・ログイン方法は IT / チーム手順に従ってください。

---

## 方法④（非推奨・理解用）: `docker export` / `docker import`

動いている／停止した **コンテナのファイルシステム** を tar にする方法です。  
履歴レイヤや Dockerfile の再現性が弱く、通常の移行には使いません。学習以外では ①〜③を使ってください。

---

## データ（ボリューム）の移行

アプリ定義と **データ** は別物です。

| 対象 | 共有方法 |
|------|----------|
| コード・Compose | Git |
| イメージ | build / pull / save-load |
| DBデータ等 | `docker volume` のバックアップ、DB dump、初期化スクリプト |

本番相当のデータを不用意にコピーしないでください（個人情報・機密）。

---

## どれを選ぶか（早見表）

| 状況 | 選ぶ方法 |
|------|----------|
| 普通の開発・別PC再現 | ① Git + Compose |
| オフライン / Hub 不可 | ② save / load（+ 可能なら Dockerfile も同梱） |
| チームへ継続配布 | ③ レジストリ |
| 「今のコンテナを丸ごとUSB」 | やめ、①に戻る |

---

## 次の実践

[labs/portable-demo](../../labs/portable-demo/README.ja.md) で、方法①を実際に検証します。
