SIT-ADのアーキタイプでWebアプリを開発する際に必要なツールの操作方法について説明します。

* [各種ツールの操作](#各種ツールの操作)
* [ディレクトリ構成](#ディレクトリ構成)
* [デバッグ](#デバッグ)
* [ホットデプロイ](＃ホットデプロイ)
* [DBマイグレーション](#DBマイグレーション)
* [継続的インテグレーション](#継続的インテグレーション)



### 各種ツールの操作

SIT-ADのアーキタイプにはDB、APサーバー等の各種開発ツールが組み込まれています。
各種ツールの操作は全てMavenコマンド、またはEclipse起動構成から実行します。
主要な操作を以下に挙げます。


|       操作       |                   Maven                     |     Eclipse (*1)    |
|------------------|--------------------------------------------|---------------------|
| setup            | mvn verify -P mysql,db-migration,was-liberty,it  | 00_build-all        |
| DB migration     | mvn -P db-migrate                                | 01_db-migrate       |
| start DB         | mvn -Dmysql=run                                  | 10_mysql-run        |
| stop DB          | mvn -Dmysql=stop                                 | 11_mysql-stop       |
| start AP Server  | mvn -P was-liberty                         | 20_was-liberty-run  |
| stop AP Server   | mvn -P was-liberty was-liberty:stop-server | 21_was-liberty-stop |
| integration test | mvn verify -P it                           | 30_it               |

*1 Eclipse起動構成の名前の先頭には「プロジェクト名_」が付きます。



### ディレクトリ構成

ディレクトリ構成はMavenに準拠しています。
主なディレクトリの用途は以下の通りです。


|   ディレクトリ  |                            用途                            |
|-----------------|------------------------------------------------------------|
| src/main/java   | Javaソースファイルを配置します。                           |
| src/main/webapp | Webアプリのルートディレクトリです。                        |
| testscript      | SIT−WTのテストスクリプトを配置します。                     |
| tools           | SIT-ATに組み込まれているツールの設定ファイルを配置します。 |



### デバッグ

Eclipseの起動構成「20_was-liberty-run」を「実行」します。  
その後「22_was-liberty-debugger」を「デバッグ実行」します。  
（ツールバーのデバッグボタン横の▼をクリック > 「デバッグ」から「22_was-liberty-debugger」を選択）  
従来のJavaアプリケーションと同様、Javaソースファイルにブレークポイントを設定しておけば、画面操作中にブレークポイント箇所でプログラム処理を一時停止できます。



### ホットデプロイ

初期構成でホットデプロイが有効になっています。
[各種ツールの操作](#各種ツールの操作)に従いEclipseからAPサーバーを実行/デバッグすれば、ソースファイルの変更が実行中のWebアプリケーションに即時反映されます。



### DBマイグレーション

DBマイグレーションとは、DBスキーマの変更断面を復元可能な状態に残しつつ変更する手法です（DBスキーマのバージョン管理）。
SIT-ADではDBマイグレーションツールとして[Flyway](https://flywaydb.org/)を組み込んでいます。
DBスキーマを変更するときの手順は以下の通りです。

* **差分**のDDLスクリプト、およびデータファイルの作成
* DB migration操作の実行

DDLスクリプト、およびデータファイルは以下のディレクトリに配置します。

```
project_root/tools/flyway
  - data                             <- データファイルを置くディレクトリ
    - user_entity.csv
  - migration
    - V1__create_user_and_group.sql  <- DDLスクリプトを置くディレクトリ
```

DDLスクリプトのファイル名は[Flywayの命名規約](http://flywaydb.org/documentation/migration/sql.html)に従います。

```
"V" + [version] + "__" + [description] + ".sql"
```

* version: バージョン番号　区切り文字はドット「.」またはアンダースコア「_」
* description: バージョンの説明　区切り文字はアンダースコアまたはスペース

DDLスクリプト内でデータファイルディレクトリを参照するには「${data}」を使います。
以下はDerbyのデータインポートユーティリティでの使用例です。

```
CALL SYSCS_UTIL.SYSCS_IMPORT_DATA (null, 'USER_ENTITY', null, null, '${data}/user_entity.csv', ',', '"', 'UTF-8', 0);
```



## 継続的インテグレーション

SIT-ADのプロジェクトをCIツールでビルド、テストするための手順は以下の通りです。

* バージョン管理ツールのリポジトリにプロジェクトを格納
* CIツールでジョブを作成
    * リポジトリを指定
    * 以下のMavenコマンドを実行

```
mvn clean verify -P db-migration,was-liberty,it -Devidence.open=false
```
