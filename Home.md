# Seleniumを利用した統合テスト構成

![](https://github.com/wealsoft/public-pipeline-making/blob/feature/pipeline_making/image/github_pages_called_wf.png)

## buildジョブ

- このジョブの目的
  - ビルドを行う
- 処理概要
  - ビルド成果物をGithubArtifactへ一時格納する
  - GithubArtifactへ格納した成果物は統合テスト・デプロイに使用する

## integration_testジョブ

- このジョブの目的
  - Google Chromeは頻繁にバージョンアップが行われるため、ビルド時に最新のバージョンのものを使用して統合テスト（Seleniumを使用したテスト）を行う必要がある
- 処理概要
  - integration_testジョブを実行するための準備ジョブ（Jobコンテナー（クライアント側）のビルド）
  - 以下ミドルウェアをDockerイメージにまとめてビルドする
    - Google Chrome
    - Chrome Driver
    - Selenium

## setup_integration_test_for_service_containerジョブ

- このジョブの目的
  - ビルド成果物をデプロイ先の環境と統合したコンテナーイメージを作成するため
- 処理概要
  - integration_testジョブを実行するための準備ジョブ（Serviceコンテナー（サーバー側）のビルド）
  - Github Pagesを想定した準備を行う場合
    - Github Pagesの場合は`jekyll`と呼ばれるミドルウェア上でファイルがホストされるため、`jekyll`のベースイメージにbuildジョブでビルド成果物をGithub Artifact経由で受け渡して、サービスコンテナー用のコンテナービルドを行う
    - ビルドしたイメージはDockerHub経由で受け渡しを行う

## integration_testジョブ

- このジョブの目的
  - Seleniumを使用した統合テストを行う
- 処理概要
  - このジョブでは以下のコンテナーが存在している
    - Jobコンテナー（クライアント側）
      - Google Chrome
      - ChromeDriver
      - Selenium
    - Serviceコンテナー（サーバー側）
      - Deploy先のコンテナーイメージ
      - ビルド成果物
  - Jobコンテナー（クライアント側）からServiceコンテナー（サーバー側）へChromeDriverを介して接続し、Seleniumによる統合テストを実行する