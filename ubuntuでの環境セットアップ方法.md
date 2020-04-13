ここでは、nvmやnodeのインストールの手番をまとめる。

## nvm
apt経由で入れようと思ったが、そんな動線はないとのこと。
直接nvmを入れるしかない。
- [NVM を使用してインストールする](https://qiita.com/TsutomuNakamura/items/7a8362efefde6bc3c68b#nvm-%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%97%E3%81%A6%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%99%E3%82%8B)
を参考に実施する。

```
sudo apt-get update
sudo apt-get install build-essential libssl-dev
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.3/install.sh | bash
```
※versionはこの時点で最新のものを選択
