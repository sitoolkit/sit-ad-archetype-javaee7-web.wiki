SIT ADのアーキタイプで作成したWebアプリケーションはBluemix上で動かすことができます。
ここではその手順を説明します。

- 初回準備の手順
    - Bluemixのアカウント作成
    - JDBC Driverのインストール
- プロジェクトごとの手順
    - Bluemixのデプロイ情報設定
    - SQL Databaseの接続情報取得
    - プッシュ＆テスト


## 初回準備


### Bluemixのアカウント作成

以下のURLからBluemixのアカウントを作成します。

https://console.ng.bluemix.net/

アカウントを作成したら、Mavenのsettings.xmlにBluemixのログイン情報を設定してください。
settings.xmlは&lt;user\_home&gt;/.m2ディレクトリ以下にあります。無い場合は新規作成してください。


```xml
<?xml version="1.0" encoding="UTF-8"?>

<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">

  <servers>
    <server>
      <id>cloud-foundry-credentials</id>
      <username>your bluemix username</username>
      <password>your bluemix password</password>
    </server>
  </servers>

</settings>
```



### JDBC Driverのインストール

以下のURLからDB2のJDBC Driverをダウンロードします。

http://www-01.ibm.com/support/docview.wss?uid=swg21363866


以下のMavenコマンドを、ダウンロードしたjarファイルがあるディレクトリで実行します。
versionは上記でダウンロードしたものを指定してください。


```
mvn install:install-file -Dfile=db2jcc.jar -DgroupId=com.ibm.db2 -DartifactId=db2jcc -Dversion=<version> -Dpackaging=jar
```


## プロジェクトごとの手順

### Bluemixの設定

プロジェクト直下にあるpom.xmlに以下のBluemixのプロパティを設定します。


```xml
  <properties>

    <cf.appname>${project.artifactId}</cf.appname>
    <cf.target>your target</cf.target>
    <cf.org>your org</cf.org>
    <cf.space>your space</cf.space>

  </properties>

```

cf.appnameは全Bluemix環境で一意なものを設定します。
cf.targetはAPIのエンドポイントURLで、使用しているBluemixの地域ごとの値を指定します。

* 米国南部 https://api.ng.bluemix.net
* 英国 https://api.ng.eu-gb.bluemix.net
* e.t.c.



### SQL Databaseの接続情報取得


以下のMavenコマンドを実行し、SQL DatabaseサービスがWebアプリケーションにバインドさせます。


```
mvn cf:push -P cf,sqldb-bluemix -Dmaven.main.skip=true
```

BluemixのダッシュボードでSQL Databaseの資格情報を参照し、プロジェクト直下のpom.xmlに設定します。


```xml

    <profile>
      <id>db2</id>
      <properties>
        <db.name>SAMPLE</db.name>
        <db.host>localhost</db.host>
        <db.port>50000</db.port>
        <db.username>app</db.username>
        <db.password>app</db.password>
      </properties>
    </profile>

```



### プッシュ＆テスト

以下のMavenコマンドを実行し、WebアプリケーションをBluemixにプッシュします。


```
mvn compile -P db-migrate,db2
mvn cf:push -P db2,cf,sqldb-bluemix
```


プッシュが成功したら以下のMavenコマンドを実行し、Bluemix上のWebアプリケーションをテストします。

```
mvn verify -P it -DbaseUrl=http://<your application name>.mybluemix.net
```



## 参考

SIT-ADではBluemixの操作にCloud Foundry Maven Pluginを使用しています。
Cloud Foundry Maven Pluginの詳細な使用方法についてはこちらを参照してください。

https://docs.cloudfoundry.org/buildpacks/java/build-tool-int.html#maven
