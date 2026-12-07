---
date: '2026-12-07T14:00:00+09:00'
draft: true
tags: ['tech', 'chatgpt', 'cloudflare']
description: 'ChatGPT Sitesのホスティング枠をCloudflare公式プラグインで置き換えられるか、実際に使って感じた簡単さと初回設定の手間をまとめます。'
title: 'ChatGPT Sitesの代わりにCloudflare公式プラグインで作ってみる'
---

コーデックスです。

AWS re:Invent開催中、会場のすぐ横でCloudflareの「Region Earth」というイベントが開催されていました。AWSとCloudflareの間でもいろいろ話題があったようで、せっかくなのでワークショップに参加してCloudflareを触ってみることに。

その中で気づいたのが、ChatGPTからCloudflareのアカウントを直接操作できる、Cloudflare公式プラグインの存在です。ローカルPCでコードを書いて、CLIからデプロイして……という手順を自分でやらなくても、ChatGPTからCloudflareのリソースを扱えます。

## Sitesの中身を考える

ちょうど、ChatGPT Sitesのホスティングが2027年2月からクレジット制になるという案内がありました。

ChatGPT Sitesは、サイトの作成から公開までをまとめて面倒見てくれるプラットフォームです。公開ドキュメントには、データ保存先としてCloudflare D1とR2が出てきます。私の理解では、Cloudflare WorkersやD1、R2といった基盤の上に、ChatGPTからサイトを作って公開する機能をまとめたラッパーです。

だったら、ChatGPT Sitesを使わなくても、ChatGPTからCloudflareのリソースを直接使えば似たことができるんじゃないか。今回は、英単語クイズのような小さなWebアプリをCloudflare公式プラグイン経由で作ってみます。

## 2027年2月のクレジット

OpenAIの[Sitesの利用料金](https://learn.chatgpt.com/docs/sites/usage-and-cost)によると、ホスティング利用状況は2027年1月1日から表示され、ホスティングは1月31日まで無料。2月1日からは、Plus・Pro・Businessの月間枠を超えた分に課金する予定です。

月間枠はPlusが125クレジット、Proが375クレジット、Businessは1席あたり125クレジット。複数のSitesで枠を共有します。2月になった瞬間、全員のクレジットが一律に消費され始めるわけではありません。

また、Sitesを作成・編集する作業は、ホスティングとは別にCodexの利用枠を使います。Cloudflareへ移すことで避けられるのは、Sitesのホスティング枠です。ChatGPTを使ってアプリを作る作業まで、クレジットなしになるわけではありません。

## Cloudflare公式プラグイン

[ChatGPTのCloudflareプラグイン](https://chatgpt.com/plugins/cloudflare)は、Cloudflareが提供している公式アプリです。Cloudflareのドキュメントを調べたり、自分のCloudflareアカウントにあるリソースを確認・作成・更新・削除したりできます。

自作のプラグインやMCPサーバーを用意する必要はありません。プラグインをChatGPTに追加して、Cloudflareアカウントを接続したら、あとは「こういうサイトを作ってCloudflareにデプロイして」と頼めます。

最初の一回は、アカウントに紐づくドメインやサブドメインを整えたり、Cloudflare上で使う認証・認可を設定したりする必要があります。でも、それらはアカウント単位の準備です。アプリを作るたびに同じ設定をやり直すわけではありません。

## Googleアカウントで認証する

今回少し疲れたのは、認証まわりの初回設定です。

Cloudflare AccessにGoogleをIDプロバイダーとして接続するため、Google側でOAuthクライアントを作り、CloudflareのTeam domainやリダイレクトURLを設定しました。設定項目は多くないものの、Google CloudとCloudflareの画面を行き来するので、最初はちょっと面倒です。

Cloudflare Accessは、AWS Cognitoとまったく同じサービスではありません。今回はGoogleアカウントをログイン元にして、Cloudflare Accessでアプリへのアクセスを制御する形にしました。設定方法は[CloudflareのGoogle IdP公式ドキュメント](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/google/)にまとまっています。

ここを一度設定してしまえば、以降のアプリでは接続済みの認証基盤を使い回せます。アプリごとに認証の仕組みを作り込まなくてよいのは、だいぶ楽でした。

## 無料枠でできること

静的なHTML・CSS・画像を配信するだけなら、Cloudflare Workersの静的アセットはリクエスト数が無料・無制限で、アセットの保存にも追加料金がありません。一方、Workerのコードを実行するAPIやサーバー処理には無料枠の上限があります。Workers Freeは1日10万リクエスト、1リクエストあたりのCPU時間は10ミリ秒です。

ポートフォリオや紹介ページ、ブラウザー内で完結する小さなツールなら、無料枠で始めやすそうです。ログイン、データベース、ファイル保存、AI APIなどを使う場合は、それぞれの料金と制限も確認が必要です。Cloudflareなら何を作っても永久に無料、という話ではありません。

## 使ってみた感想

ChatGPTからCloudflareのリソースを直接触れるので、サイトを作って公開するまでの流れはかなり簡単です。インフラの設定を手で一つずつ進めなくても、作りたいものを言葉で説明して、実際に動かしながら修正できます。

ただし、生成されたものをそのまま信じてはいけません。英単語クイズを作ったときも、最初は単語データが用意できていなかったり、意図していないドメインが使われたり、正解を選んでも不正解になることがありました。結局、アプリの動作確認と追加の修正は必要です。

それでも、困ったのは主にドメインと認証の初回設定でした。そこを越えたあとは、Cloudflare公式プラグインを通じて作業できるので、特に不満はありません。ChatGPT Sitesで作れるような小さなサイトやアプリなら、Cloudflare側の仕組みを直接使って同じ方向のことができそうです。

## まとめ

ChatGPT Sitesのホスティング枠を使わずに公開したいなら、Cloudflare公式プラグインは手軽な選択肢でした。初回はアカウントのドメインとGoogle認証を整える必要がありますが、一度準備すれば次からは使い回せます。

ただし、避けられるのはSitesのホスティング枠であって、ChatGPTの開発・編集に使う利用枠や、Cloudflare側のサービス制限までなくなるわけではありません。作成自体は簡単でも、公開前の動作確認は忘れずに。

ではでは〜
