# Windows の Docker と Linux の Docker で同じアプリを動かす

以前の同PC検証（`~/dockerTest` と `~/dockerTest-pcb`）は **Git + Compose のレシピ再現** です。  
**別フォルダ ≠ 別OSの Docker 環境** です。

この文書は、本当の **2環境** です。

| 環境 | Docker が動く場所 | 操作する場所 |
|------|-------------------|--------------|
| **Linux** | Ubuntu（WSL2）内の Docker Engine | Ubuntu ターミナル: `sudo docker ...` |
| **Windows** | Docker Desktop（Windows） | PowerShell: `docker ...` |

このラボではどちらも同じ Linux コンテナイメージ（`nginx:1.27-alpine`）を使います。

---

## 重要な前提

- portable-demo は **Linux コンテナ** です。
- Windows の Docker Desktop も、通常は **WSL2 バックエンド** で Linux コンテナを動かします。
- ここでの「Windows Docker」= **Windows から Docker Desktop を使う経路**。
- 「Windows コンテナ」モード（Windows ベースイメージ）は、この Nginx Alpine デモでは使いません。

Engine（apt）と Desktop を同じ WSL に対して同時に使うと混乱しやすいので、**片方ずつ** 検証してください。

---

## 環境 L — Linux 上の Docker（すでに実施済み）

### 確認

```bash
sudo docker version
sudo docker compose version
sudo docker run hello-world
```

### portable-demo 起動

```bash
cd ~/dockerTest/labs/portable-demo
sudo docker compose down
sudo docker compose up -d
sudo docker compose ps
curl -I http://127.0.0.1:8080
```

ブラウザ: `http://localhost:8080` または `http://<WSL-IP>:8080`

Windows 側へ切り替える前に:

```bash
sudo docker compose down
```

必要なら（Desktop と衝突を避けるため、承認後）:

```bash
sudo systemctl stop docker
```

---

## 環境 W — Windows 上の Docker（Docker Desktop）

### なぜ別環境か

- 製品が違う（Desktop vs Engine apt）
- CLI の入口が違う（PowerShell の `docker.exe`）
- 管理方法が違う（Desktop アプリ / Windows サービス）

### インストール（先に明示承認が必要）

1. 公式サイトから Docker Desktop for Windows を入手  
2. **WSL 2 backend** を有効にしてインストール  
3. Desktop が Running になるまで待つ  
4. PowerShell で確認:

```powershell
docker version
docker compose version
docker run hello-world
```

チャットで `approve docker desktop install` と返信してから進めてください。

### プロジェクト配置（Desktop 向け推奨）

Windows ユーザーフォルダに clone して PowerShell から操作:

```powershell
cd $HOME
# git clone https://github.com/shrestha-roshni-yubian/dockerTest.git
cd dockerTest\labs\portable-demo
Get-Content docker-compose.yml
```

### portable-demo 起動（PowerShell）

```powershell
cd $HOME\dockerTest\labs\portable-demo
docker compose down
docker compose up -d
docker compose ps
curl.exe -I http://127.0.0.1:8080
```

ブラウザ: `http://localhost:8080`

終了:

```powershell
docker compose down
```

---

## 比較チェック（合格条件）

| 確認項目 | Linux Engine（Ubuntu） | Windows Docker Desktop（PowerShell） |
|----------|------------------------|--------------------------------------|
| `docker version` に Server | あり | あり |
| `portable-demo-web` 起動 | あり | あり |
| 8080 で HTTP 200 | あり | あり |
| 同じ compose / イメージ | `nginx:1.27-alpine` | `nginx:1.27-alpine` |

両方 ○ なら、**2つの Docker 環境** で同じアプリを確認できたことになります。

---

## よくある問題

| 症状 | 原因 | 対処 |
|------|------|------|
| 8080 使用中 | もう一方の環境が起動中 | 先に `compose down` |
| PowerShell で docker 不明 | Desktop 未導入 / 未起動 | Desktop を起動 |
| Engine と Desktop が混線 | 同時使用 | 片方ずつ検証 |
| WSL Engine へ localhost 拒否 | WSL localhost 転送不調 | WSL IP を使う、または Desktop 側で検証 |

英語版詳細: [../docker-on-windows-and-linux.md](../docker-on-windows-and-linux.md)
