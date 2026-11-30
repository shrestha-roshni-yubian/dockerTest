# PCセットアップ共通手順（Windows 11）

別のPCでも同じコンテナを動かすには、**まず土台を揃える**必要があります。  
あなたが Assignment 01 で構築した内容を、他PCでも繰り返します。

> 変更を入れる前に内容を理解し、会社ポリシーに反しないことを確認してください。  
> Docker Desktop は必須ではありません。この文書は **WSL2 内の Docker Engine** を前提とします。

---

## A. 前提確認（PowerShell）

```powershell
wsl --version
wsl --status
wsl --list --verbose
```

期待:

- WSL 2.x
- 既定バージョンが 2
- `Ubuntu-24.04` がある（なければ次へ）

Ubuntu が無い場合:

```powershell
wsl --list --online
wsl --install -d Ubuntu-24.04
```

初回起動で Linux ユーザーを作成します。

---

## B. Ubuntu の確認

Ubuntu ターミナルで:

```bash
cat /etc/os-release
uname -a
whoami
cd ~
pwd
```

期待: Ubuntu 24.04（`noble`）、カーネルに `WSL2`、ホームは `/home/<ユーザー>`。

作業はできるだけ **Linux 側のホーム**（`/home/...`）で行い、`/mnt/c/...` だけに依存しないでください（性能・権限の差が出やすいため）。

---

## C. Docker Engine のインストール（公式）

公式手順: https://docs.docker.com/engine/install/ubuntu/

要約（実行前に内容を確認）:

1. 競合パッケージが無いことを確認
2. Docker の GPG キーと apt リポジトリを追加（`noble`）
3. パッケージをインストール:

```bash
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

4. 動作確認:

```bash
sudo systemctl status docker --no-pager
sudo docker version
sudo docker run hello-world
```

Compose プラグイン:

```bash
docker compose version
# 権限で失敗する場合
sudo docker compose version
```

---

## D. 別PCでの「同じか」チェックリスト

| 項目 | PC-A | PC-B | 一致? |
|------|------|------|-------|
| OS | Windows 11 | | |
| WSL | 2.x | | |
| Ubuntu | 24.04 | | |
| Docker Engine | 例: 29.x | | |
| `docker compose version` | あり | | |
| プロジェクト Git の同じコミット | | | |
| アプリ起動コマンド | 同じ | | |
| 公開ポート | 同じ（例: 8080） | | |

バージョンが完全一致でなくても、**Compose 定義が同じ**なら多くの場合は同じ挙動になります。問題が出たら Engine の major 差を疑います。

---

## E. 会社PCで注意すること

- プロキシ / SSL 検査があると `apt` や Docker Hub の pull が失敗することがあります
- レジストリや外部通信が制限されている場合は、社内ミラーや `docker save` / `docker load` を使います（[migration-methods.md](migration-methods.md)）
- 管理者権限や WSL の利用可否は IT ポリシーに従ってください
