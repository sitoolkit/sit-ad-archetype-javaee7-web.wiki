SIT ADのアーキタイプで作成したWebアプリケーションはBluemix上で動かすことができます。
ここではその手順を説明します。

- 初回準備の手順
    - Bluemixのアカウント作成
- プロジェクトごとの手順
    - Bluemixのデプロイ情報設定
    - MySQLの接続情報取得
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

cf.appnameは**全Bluemix環境で一意である**必要があります。後述のプッシュの際に以下のエラーメッセージで失敗した場合は重複しているので、適宜別の名前に変更してください。

```
[ERROR] Failed to execute goal org.cloudfoundry:cf-maven-plugin:1.1.2:push (default-cli) on project myproject: Error while creating application 'myproject'. Error message: '400 Bad Request'. Description: 'The host is taken: myproject' -> [Help 1]
```

cf.targetはAPIのエンドポイントURLで、使用しているBluemixの地域ごとの値を指定します。

* 米国南部 https://api.ng.bluemix.net
* 英国 https://api.ng.eu-gb.bluemix.net
* e.t.c.



### MySQLの接続情報取得

プロジェクト直下のpom.xmlにmysqlプロファイルを追加します。

```xml
  <profiles>

    <!--ここから追加-->
    <profile>
      <id>mysql</id>
      <activation>
      </activation>
      <properties>
        <db.client.groupId>mysql</db.client.groupId>
        <db.client.artifactId>mysql-connector-java</db.client.artifactId>
        <db.client.version>5.1.38</db.client.version>
        <db.client.lib>${settings.localRepository}/mysql/mysql-connector-java/${db.client.version}</db.client.lib>
        <db.jdbc.driver>com.mysql.jdbc.Driver</db.jdbc.driver>
        <db.jdbc.dsclass>com.mysql.jdbc.jdbc2.optional.MysqlConnectionPoolDataSource</db.jdbc.dsclass>
        <db.name>replace your value</db.name>
        <db.host>replace your value</db.host>
        <db.port>replace your value</db.port>
        <db.username>replace your value</db.username>
        <db.password>replace your value</db.password>
        <db.jdbc.url>jdbc:mysql://${db.host}/${db.name}</db.jdbc.url>
        <db.flyway.comment>--</db.flyway.comment>
        <db.was-liberty.ds-properties>&lt;properties databaseName="${db.name}"
          serverName="${db.host}" portNumber="${db.port}" user="${db.username}"
          password="${db.password}"/&gt;</db.was-liberty.ds-properties>
        <db.was-liberty.fileset>&lt;fileset dir="${db.client.lib}"
          includes="mysql-connector-java-${db.client.version}.jar"/&gt;</db.was-liberty.fileset>
        <cf.service.label>cleardb</cf.service.label>
        <cf.service.plan>spark</cf.service.plan>
      </properties>
    </profile>
    <!--ここまで追加-->

  <profiles>
```

以下のMavenコマンドを実行し、MySQLサービスをWebアプリケーションにバインドさせます。


```
mvn cf:push -P cf,mysql -Dmaven.main.skip=true -Dmaven.test.skip=true
```

BluemixのダッシュボードでMySQLの資格情報を参照し、pom.xmlに設定します。("replace your value"と書いている箇所です)<br/>

<img src="img/Bluemixを使う/bluemix-dashboardSS.png" width="500px"/>


```xml

    <profile>
      <id>mysql</id>
      <properties>
        :
        <db.name>replace your value</db.name>
        <db.host>replace your value</db.host>
        <db.port>replace your value</db.port>
        <db.username>replace your value</db.username>
        <db.password>replace your value</db.password>
        :
      </properties>
    </profile>

```


### パッチ-1 テーブル名のCase Sensitive対応

Bluemix上のMySQLはOSテーブル名等のDBオブジェクト名がCase Sensitiveです。
SIT-ADのアーキタイプではHibernate Toolsのテーブルフィルターがこの影響を受けます。
以下のファイルを開き、table-filter.match-nameの値をUSER_ENTITYからuser_entityに修正します。

<project_root>/tools/hibernate-tools/hibernate.reveng.xml


```xml
<hibernate-reverse-engineering>

  <!--  USER_ENTITYをuser_entityに変更 -->
  <table-filter match-name="user_entity" package="a.b.c.test1.tips.domain.user"></table-filter>

</hibernate-reverse-engineering>

```



### パッチ-2 マルチバイト文字クラス対応

Bluemixでは、マルチバイト文字を含む名前のクラスはclassファイルが文字化けして正しく動作しません。
javaee7-web-tipsアーキタイプでは性別コードを表す以下のクラスがこの影響を受けます。

<project_root>/src/main/java/a/b/c/test1/tips/domain/code/性別Cd.java

これをIDEのリファクタリング機能を使用してクラス名をGenderCdなどに変更します。
リファクタリング機能は、Eclipseではクラスを選択してAlt + Shift + R、NetBeansではCtrl + Rで実行します。



### プッシュ＆テスト

以下のMavenコマンドを実行し、WebアプリケーションをBluemixにプッシュします。


```
mvn compile -P db-migrate,mysql
mvn cf:push -P cf,mysql
```


プッシュが成功したら以下のMavenコマンドを実行し、Bluemix上のWebアプリケーションをテストします。

```
mvn verify -P it -DbaseUrl=http://<your application name>.mybluemix.net
```

※Bluemix上でのテストは以下のエラーで失敗します。


> 予期しないエラーが発生しました ロケーター(link=ログアウト)で指定される要素は画面上で見つかりませんでした。ロケーターが誤っているか、操作のタイミングが早い可能性があります。


このエラーは、Bluemix上でwas-libertyの認証・認可の設定が無効になっているために発生します。
設定箇所は<project-root>/tools/was-liberty/server.xmlです。無効になっている原因は現在調査中です。



## 参考

SIT-ADではBluemixの操作にCloud Foundry Maven Pluginを使用しています。
Cloud Foundry Maven Pluginの詳細な使用方法についてはこちらを参照してください。

https://docs.cloudfoundry.org/buildpacks/java/build-tool-int.html#maven