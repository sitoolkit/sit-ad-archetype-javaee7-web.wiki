ここではSIT-ADでDB2、Oracle DBをセットアップする手順を説明します。



# DB2の自動セットアップ

以下のサイトからインストーラの入ったzipファイルをダウンロードします。
(ダウンロードにはIBM IDとパスワードが必要です。)

http://www.ibm.com/analytics/us/en/technology/db2/db2-trials.html

ダウンロードが終了したらproject_root/tools/db2/build.xmlファイルを開き、
db2.installer.pathプロパティにダウンロードしたzipファイルのパスを指定します。

```xml
  <property name="db2.installer.path" value="\\host\path\to\v10.5_win64_expc.exe" />
```

プロジェクトのルートディレクトリで以下のコマンドを実行します。

```
mvn -P db2-install
```

コマンドを実行するとDB2のサイレントインストール、及びDB、スキーマの作成が行われます。
このサイレントインストールで使用される応答ファイルはproject_root/tools/db2/db2expc.rspです。
インストールディレクトリやポート番号はこのファイルに定義されています。
レスポンスファイルの詳細な仕様はDB2のドキュメントを参照してください。

https://www.ibm.com/support/knowledgecenter/ja/SSEPGG_11.1.0/com.ibm.db2.luw.qb.server.doc/doc/c0007502.html


DB作成のDDLスクリプトはproject_root/tools/oracle/create-db.sqlです。
DBユーザーのユーザー名、パスワードはpom.xmlのdbプロファイルのプロパティで定義したものになります。

```xml
    <profile>
      <id>db2</id>
      <properties>
        :
        <db.name>SAMPLE</db.name>
        <db.username>app</db.username>
        <db.password>app</db.password>
        :
      </properties>
    </profile>
```

コマンドが終了するとDB2が起動した状態になります。
以降のDB2の操作は従来と同じです。



# Oracle DBの自動セットアップ

以下のサイトからインストーラの入ったzipファイルをダウンロードします。
(ダウンロードにはOracleプロファイルのユーザー名、パスワードが必要です。)

http://www.oracle.com/technetwork/jp/database/database-technologies/express-edition/downloads/index.html

ダウンロードが終了したらproject_root/tools/oracle/build.xmlファイルを開き、
oracle.installer.pathプロパティにダウンロードしたzipファイルのパスを指定します。

```xml
  <property name="oracle.installer.path" value="\\host\path\to\OracleXE112_Win64.zip" />
```

プロジェクトのルートディレクトリで以下のコマンドを実行します。

```
mvn -P oracle-install
```

コマンドを実行するとOracle DBのサイレントインストール、及びDBユーザー作成が行われます。
このサイレントインストールで使用されるレスポンスファイルはproject_root/tools/oracle/OracleXE-install.issです。
TNSPortやsysユーザーのパスワードはこのファイルに定義されています。
レスポンスファイルの詳細な仕様はOracleのドキュメントを参照してください。

https://docs.oracle.com/cd/E16338_01/install.112/b58878/advance.htm


DBユーザー作成のDDLスクリプトはproject_root/tools/oracle/create-user.sqlです。
DBユーザーのユーザー名、パスワードはpom.xmlのoracleプロファイルのプロパティで定義したものになります。

```xml
    <profile>
      <id>oracle</id>
      <properties>
        :
        <db.username>app</db.username>
        <db.password>app</db.password>
        :
      </properties>
    </profile>
```

コマンドが終了するとOracle DBが起動した状態になります。
以降のOracle DBの操作は従来と同じです。
