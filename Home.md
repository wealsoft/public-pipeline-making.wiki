# Seleniumを利用した統合テスト構成

![](https://github.com/wealsoft/public-pipeline-making/blob/feature/pipeline_making/image/github_pages_called_wf.png)

## buildジョブ

- このジョブの目的
  - ビルドを行う
- 処理概要
  - ビルド成果物をGithubArtifactへ一時格納する
  - GithubArtifactへ格納した成果物は統合テスト・デプロイに使用する

## setup_integration_testジョブ

- このジョブの目的
  - integration_testジョブを実行するための準備ジョブ（Jobコンテナー（クライアント側）のビルド）
  - Google Chromeは頻繁にバージョンアップが行われるため、ビルド時に最新のバージョンのものを使用して統合テスト（Seleniumを使用したテスト）を行う必要がある
- 処理概要
  - 以下ミドルウェアをDockerイメージにまとめてビルドする
    - Google Chrome
    - Chrome Driver
    - Selenium
  - ビルドしたJobコンテナーイメージをDockerHubへプッシュする

## setup_integration_test_for_service_containerジョブ

- このジョブの目的
  - integration_testジョブを実行するための準備ジョブ（Serviceコンテナー（サーバー側）のビルド）
- 処理概要
  - 以下を含めたServiceコンテナーイメージをビルドする
    - ベースイメージ：デプロイ先の環境（GithubPagesならjekyll）
    - ビルド成果物
      - GithubArtifact経由で受け取る
  - ビルドしたServiceコンテナーイメージをDockerHubへプッシュする

## integration_testジョブ

- このジョブの目的
  - Seleniumを使用した統合テストを行う
- 処理概要
  - このジョブでは以下のコンテナーが存在している
    - Jobコンテナー（クライアント側）：以下内包
      - Google Chrome
      - ChromeDriver
      - Selenium
    - Serviceコンテナー（サーバー側）：以下内包
      - Deploy先のコンテナーイメージ
      - ビルド成果物
  - Jobコンテナー（クライアント側）からServiceコンテナー（サーバー側）へChromeDriverを介して接続し、Seleniumによる統合テストを実行する