# Dockerの環境

### docker構築
```
docker compose build
```

### docker起動
```
docker compose up -d
```

### ブラウザ起動確認

http://localhost:8080/

### コンテナ起動
```
docker exec -it laravel_app bash
root@258dcd5a3d42:/var/www/html#
cd laravelapp
```
### dockerのリポジトリ

https://github.com/Hashimoto-Noriaki/laravel-docker-setting

### ディレクトリ名
/Users/hashimotonoriaki/myDocker/laravel-chatwork/laravel-docker-setting/src/laravelapp


# 技術構成
<dl>
<dt>インフラ</dt>

 ```・Docker```
```・phpMyAdmin```(mysqlの管理ツール、DBをプラウザ上で確認)
</dl>

<dl>
<dt>サーバーサイド</dt>

```・PHP 7.4.33```
```・Laravel Framework 6.20.44```
</dl>

<dl>
<dt>フロントエンド</dt>

```・HTML```
```・CSS```
```・Bootstrap```
</dl>

※***ReactかVue.jsにリプレース予定***



