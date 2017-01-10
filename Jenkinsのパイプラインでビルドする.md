
ここではSIT-ADで作ったプロジェクトをJenkins 2のパイプラインジョブでビルドする手順を説明します。

* BluemixにWebアプリケーションをデプロイ
* Gitリポジトリの作成
* JenkinsにMavenを設定
* ジョブの作成

パイプラインで定義するステージとステージ内の処理は以下の通りです。

* **Chekoutステージ**　Gitリポジトリからソースコードを取得する
* **Commitステージ** 単体テスト、コード解析を行う
* **Acceptanceステージ** end-to-endテストを行う 
* **Deployステージ** Webアプリケーションをデプロイする



## BluemixにWebアプリケーションをデプロイ

パイプラインジョブ作成の前に予めBluemix上にSIT-ADのWebアプリケーションをデプロイし、MySQLサービスのバインディングを行ってください。手順は[Bluemixを使う](Bluemixを使う)を参照してください。



## Gitリポジトリの作成

Gitリポジトリを作成し、SIT-ADで作成したプロジェクトの資源をリポジトリにコミット、プッシュします。



## JenkinsにMavenを設定

「**Jenkinsの管理**」＞「**Global Tool Configuration**」＞「**Maven**」でインストール済みMavenの名前とパスを設定します。名前は任意ですが、後でパイプラインスクリプト内で使用します。

<img src="https://raw.githubusercontent.com/wiki/sitoolkit/sit-ad-archetype-javaee7-web/img/Jenkinsのパイプラインでビルドする/installed-maven.png" width="700px"/><br/>



## ジョブの作成

「**新規ジョブ作成**」で「**Pipeline**」を選択します。

<img src="https://raw.githubusercontent.com/wiki/sitoolkit/sit-ad-archetype-javaee7-web/img/Jenkinsのパイプラインでビルドする/select-pipeline-job.png" width="700px"/>

「**Pipeline**」＞「**Script**」に以下のスクリプトを入力します。Deployステージの変数appNameは、Bluemixデプロイ時に設定したpom.xmlのcf.appnameプロパティの値です。

<img src="https://raw.githubusercontent.com/wiki/sitoolkit/sit-ad-archetype-javaee7-web/img/Jenkinsのパイプラインでビルドする/pipeline-script.png" width="700px"/>


```groovy
node {
   def mvnHome = tool 'M3' // *1


   stage 'Checkout'
   git url: 'git@host:org/repo.git'


   stage 'Commit'
   bat "${mvnHome}/bin/mvn.cmd clean site -P mysql,db-migrate -Dmpir.skip=true" // *2, *3

    
   stage 'Acceptance'
   bat "${mvnHome}/bin/mvn.cmd -P mysql,was-liberty,it"
    

   stage 'Deploy'
   def appName = 'YOUR APPLICATION NAME'
   bat "${mvnHome}/bin/mvn.cmd cf:push -P mysql,mysql-bluemix,cf -Dmaven.test.skip=true"
   bat "${mvnHome}/bin/mvn.cmd flyway:migrate -P mysql,mysql-bluemix"
   bat "${mvnHome}/bin/mvn.cmd -P mysql,mysql-bluemix,it -DbaseUrl=http://${appName}.mybluemix.net" // *4
}
```

*__1__ 「M3」はJenkinsのGlobal Tool Configurationで設定したインストール済みMavenの名前です。 

*__2__ JenkinsをOS X、Linux上で実行している場合は、bat -> sh mvn.cmd -> mvnと置き換えてください。

*__3__ 「-Dmpir.skip=true」はMavenのDependencyレポートを出力させないパラメータです。Dependencyレポートは出力に時間がかかるため付与しています。レポートが必要な場合は外してください。

*__4__ v0.13ではBluemix上のサンプルWebアプリケーションのテストは失敗します。原因は[Bluemixを使う#プッシュ＆テスト](Bluemixを使う#%E3%83%97%E3%83%83%E3%82%B7%E3%83%A5%E3%83%86%E3%82%B9%E3%83%88)参照



## ジョブの実行

ジョブを作成したら実行します。

ジョブが終了すると、siteレポート、テストエビデンスがJenkinsのワークスペース以下に出力されます。

```
JENKINS_WORKSPACE/myproject-pipeline
  - target
    - site/project-reports.html
    - evidence_yyyyMMddhhmmss
      IntegrationTest.xlsx_001.html
```

Jenkinsのワークスペースの場所を確認するには、例えばジョブのビルド履歴のコンソール出力の開始直後に以下の様に出力されています。

```
[Pipeline] node
Running on master in JENKINS_WORKSPACE/myproject-pipeline    <- Jenkinsのワークスペースが出力されています。
[Pipeline] {
[Pipeline] tool
[Pipeline] stage (Checkout)
```


