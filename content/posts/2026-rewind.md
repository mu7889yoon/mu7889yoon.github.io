---
date: '2026-01-01T00:00:00+09:00'
draft: false
tags: ['poem', 'rewind']
description: '登壇やコミュニティ活動、技術アウトプット、結婚と転職、re:Inventなど2026年の出来事を振り返る。'
title: '2026年の振り返り'
---

あけましておめでとうございます。2027年もよろしくお願いします。

よ〜んです。2026年を振り返ります。[2026年の抱負](/posts/2026-goals/)で立てた目標も、どこまでできたのか見てみます。

## まず総括

> 2025年は、2024年からじわじわ育ってきた交流関係が、一気に花開いた年だと感じた。
> [2025年の振り返り](/posts/2025-rewind/) より

**花開かせるための種まきを意識し、その過程で自分の適性を見直した一年だった。**

とにかく人と人を繋げる機会が多かった、個の活動ではなく、周りを巻き込んだ活動も多かった。

私自身も関西に閉じず日本や世界（言い過ぎ）の知り合いやコミュニティに閉じず色々なロールの人と交流することをとにかく意識した。

仕事の中で新たな自分の可能性も知ることができた。（後述）

今年得たもの言語化するとこんな感じ

- 人と人の繋がりを作り大事にする
  - コミュニティの持続など色々な文脈があるが、これに限るなと思った
- いつでも追い風に乗ることは本当に大切
  - 昨年は時間や体力的な文脈で余裕と書いていた
    - 結局、金銭もそうだよね

## 2026年の抱負を振り返る

### 技術系のアウトプット活動

- blog 50本
  - おそらく達成、技術記事とは言ってないのでね
- OSSコントリビュート10件
  - 2件。AIによってコントリビュートが変化する中で、件数を目標にしたことが失敗

- 登壇12回
  -

- TBA（エクササイズ系）
  - アイデアを他の人に渡した、
- stately.aslを公開
- AWS麻雀v2をJAWS DAYS 2026で公開

### 技術以外のアウトプット活動

- 映像屋として2回活動
- DJは11月に考えていたが、モチベーションの関係で実現できず。

### 資格

- AWS Certified DevOps Engineer - Professional
  - 未取得

### 身体

- 平均歩数
  - 7,600歩
- 体重65kg
  - 達成できず。短い期間で区切る必要がある（言い訳）

### 技術

- DB設計は本を読んだものの、設計・実装の業務から外れ、実践する機会がなかった
- エッジコンピューティングは個人でよく触った。WASMに加え、Cloudflare Workersに熱中した

### 個人

- 家の購入
  - 金利と勤続年数を考えて延期、
- 山形の芋煮会
  - とあるカンファレンスと被っていたため持ち越し
- 英語
  - 昨年より会話が成り立つようになった。TOEICで進捗を測りたい
- 結婚や転職など、悔いのない選択ができたと感じる

ここからは振り返りの詳細です、2026年よ〜んが何してたのか気になる方はご覧ください。

## 2026年1月

- 結婚に向けて本腰を入れ始める
- [ECSをALBなしでお得に使いたいやん？](/posts/alb-less-ecs/)がバズる
  - <blockquote class="twitter-tweet"><p lang="ja" dir="ltr">みなさんご存知かもですが、「ALBなしECS」などで検索しても、CloudMapを使う構成に辿り着けなかったため、記事書きました

<https://t.co/3ZHUfYCyYQ></p>&mdash; よ〜ん (@Tesla_yoon) <a href="https://x.com/Tesla_yoon/status/2010012498494403017?ref_src=twsrc%5Etfw">January 10, 2026</a></blockquote>
<script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>
    - 自分の中だけで留めておくのってよくないなと反省

- [AWS CDKにコントリビュートしてみた](https://www.seeds-std.co.jp/blog/creators/contributing-to-aws-cdk/)
- 母校で登壇
- [ec2SumTImeoutEnabledの謎に迫る // よ〜んの雑記](https://mu7889yoon.github.io/posts/approaching-the-mystery-of-ec2sumtimeoutenabled/)
  - これ系のブログもいいよねと気づき始める
- [JAWS-UG大阪 re:Invent re:Cap LT大会 UFOが来たら強制終了](https://jawsugosaka.connpass.com/event/378770/)で登壇
  - [AWS Neuron周辺のre:Cap](https://speakerdeck.com/mu7889yoon/aws-neuronzhou-bian-nore-cap-d61be572-47a9-4974-a3d6-c1b14efee75c)
    - UFOは来なかった😌
  - 登壇慣れをしてきた時期、関西を飛び出してみようと思い始める
  - JAWS DAYS 2026 実行委員にお声がけをいただき、参画した。
- [【関西開催】AWS Community Builders Meetup 2026 Winter](https://kansai-cbs.connpass.com/event/380534/)で登壇
  - [Stately](https://speakerdeck.com/mu7889yoon/stately)
    - もちろんCommunity Buildersではない

## 2026年2月

- claude opus 4.6リリース
  - ゲームチェンジが起きると知覚し、転職に向けて動き出した
- [JAWS-UG 茨城 #11 CDK支部コラボ回](https://jawsug-ibaraki.connpass.com/event/379428/)
  - [~Everything as Codeを諦めない~ 後からCDK](https://speakerdeck.com/mu7889yoon/everything-as-codewodi-menai-hou-karacdk)
  - 関西を飛び出そうということで、茨城支部へ
    - 茨城楽しすぎたし、関東や茨城のメンバーとたくさん話して交流した
      - 色々な出会いがあり、後々助けられたり助かったり...
  - 茨城支部での登壇のついでに、カミナリの聖地を巡った
    - [つくば・潮来・鉾田に行ってきたよ](/posts/tour-de-ibaraki/)
- ジュニチャン任期もあと僅か、後悔しないように関東でもイベントを共催してみたり
- Japan AWS Jr. Champions Tech Igniteや中之島会第4回を開催
- 京都の南の方で有り得ないぐらい雪が降って、車がスリップした
  - 怖すぎた

## 2026年3月

- AWS Community Builders (Dev Tools)になった
- JAWS DAYS 2026に参加
  - [AWS麻雀v2](/tools/aws-mahjong-v2/)を公開
    - こんなに人集まるんだ、レベルでびっくりした。
    - 反響が結構あったため、WEBアプリの作成や作成方法をシェアしていくことを決定
      - [builder(AWS)麻雀の作り方 // よ〜んの雑記](https://mu7889yoon.github.io/posts/how-to-create-a-builder-mahjong/)
        - この記事はある意味、話題になっているようで嬉しい限り
- [『AWSではじめるMCP実践ガイド』の出版記念イベント](https://kinto-technologies.connpass.com/event/386413/)で登壇
  - 登壇したことで後々......（今年はこういうのが多いです）
- [AWS 若手LT大会 #3](https://to-be-jr-champions.connpass.com/event/384067/)
  - 茨城での出会いによりこのイベントに関わることができた
- 初めてジムニー乗った、めっちゃ満足して買うのやめた
- インターネットが無くなって大変だった、私はインターネットがないと何もできない
  - [光回線が切れた日の記事](/posts/the-day-fiber-optic-line-was-cut/)
    - こういうのも記事に残していいよねと思うようになり始めた

## 2026年4月

- JAWS SONIC実行委員になった
  - 深夜帯のネタ出しをめっちゃしていてたら企画班になった
    - 単同番組(？)セッションをもてて幸せ
- Jr. ChampionsのLast Meetupに参加
  - アウトプット頑張ったでしょうでアワード
    - <blockquote class="twitter-tweet"><p lang="ja" dir="ltr">ありがとうございます！！！

 #2025Japan_AWS_Jr_Champions <https://t.co/TwdIp2AeZy></p>&mdash; ふくち (@har1101mony) <a href="https://x.com/har1101mony/status/2045100951737172238?ref_src=twsrc%5Etfw">April 17, 2026</a></blockquote>
<script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>

- 次の日、[JAWS-UG横浜 #100 祝・第100回スペシャル](https://jawsug-yokohama.connpass.com/event/386995/)で朝から走る
  - さらに次の日、JAWS SONICの動画の撮影のため神戸へ
    - [(17) JAWS SONIC 2026 オープニング - YouTube](https://www.youtube.com/watch?v=aLn5Z3K1Azw)
- 新しいスタイルのプロジェクトに就き適性を感じ始める
  - 転職に向けて業界研究スタート
- 初めて[関西PHP勉強会](https://phpkansai.connpass.com/event/388908/)へ潜入、視座が広がった
- [Cloud on the BEACH 2026 AgentCore ハンズオン祭り](https://jawsug-okinawa.connpass.com/event/386616/)で登壇
  - [API Gateway→Lambda→AgentCore を再考する](https://speakerdeck.com/mu7889yoon/reconsider-the-configuration-of-calling-agentcore-via-lambda-from-api-gateway)
  - 沖縄は一軒家を丸々貸し切って楽しい夜（すぐ寝たけど）を過ごした
    - 帰った日にまた[【初心者・玄人歓迎】今年度で攻める技術(抱負) nakanoshima.dev #45](https://nakanoshima-dev.connpass.com/event/389208/)で登壇
      - ベースバイタルが高くなってきた
- カンピロバクター罹患、ゴールデンウィークが潰れる

## 2026年5月

- [【関西開催】AWS Community Builders Meetup 2026 - connpass](https://kansai-cbs.connpass.com/event/390770/)開催
  - CBsになったことで正式に運営メンバーにジョイン
- 母校での登壇
- [[誰でも参加OK] AWS麻雀で 楽しく遊んで 学ぼう!! - connpass](https://jawsugdei.connpass.com/event/392090/)
  - AWS麻雀初の単独イベント
- 中之島会第5回とKyotoLTを開催
- クラウドネイティブ会議やLaravel Live Japanなどへの参加
- 新しいスタイルのプロジェクトにより東京出張がだいぶ増えた
  - ジュニチャンの時より多い
- AWS Jr.Championsの任期が終わった
  - [2025 Japan AWS Jr. Championsとしての活動を振り返る // よ〜んの雑記](https://mu7889yoon.github.io/posts/rewind-aws-jr-champion/)

## 2026年6月

- めちゃくちゃ本を読むようになった
  - プリミティブをより深く知ろうという意図
- AWS麻雀を企業で開催するなど活動が広がった
  - [AWSサービスが牌になる？AWS麻雀を社内で開催しました](https://cx.genech.co.jp/column/20260703)
- AWS Summit Japan 2026
  - Top engineerはなれず😭
  - イベント期間中、様々な出会いがあり転職を後押しされた
    - 色々悔しくて泣いた
    - ひょんなことから関西で爆速re:Capイベントに登壇することに
- [connpassのイベント参加ツイートをブックマークレットで手軽にする](https://mu7889yoon.github.io/posts/bookmarklet-to-tweet-about-attending-an-event/)
- [たぶん日本一早いかも！？AWS Summit Japan 2026 振返り会](https://kinto-technologies.connpass.com/event/395816/)
  - [本当の”仕事”を手放せる未来が見えた](https://speakerdeck.com/mu7889yoon/i-saw-a-future-where-i-wouldnt-have-to-do-real-work)

## 2026年7月

- [JAWS-UG 福井 #3 AWS Summit のおみやげ話LT大会](https://jawsug-fukui.connpass.com/event/391807/)行った
  - 関西(+関東)のメンバーで福井へ、2026のジュニチャンと地元が一緒だったり、北陸のメンバーとめっちゃ交流できた
    - [AWS CodeArtifact だいぶディープ](https://speakerdeck.com/mu7889yoon/aws-codeartifact-dive-deep)
- [IAM Roles AnywhereでIAMアクセスキーを撲滅する](https://mu7889yoon.github.io/posts/eliminating-iam-access-keys-with-iam-roles-anywhere/)
  -　<blockquote class="twitter-tweet"><p lang="ja" dir="ltr">IAM ユーザー、アクセスキーを撲滅しました（今マジでゼロです）

<https://t.co/VJfv8NsmYj></p>&mdash; よ〜ん (@Tesla_yoon) <a href="https://x.com/Tesla_yoon/status/2075601939333833186?ref_src=twsrc%5Etfw">July 10, 2026</a></blockquote>
<script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>

- これもちょいバズ
- [噂の「AWS麻雀」 がコラボスタイルにやってきた！みんなで遊んで学びませんか？](https://collabostyle.connpass.com/event/399915/)
  - AWS麻雀、名古屋進出！初名古屋登壇でもある
- [AWS CDK Conference Japan 2026]((<https://jawsug-cdk.com/cdkconf2026/)で登壇>
  - [Terraform標準の組織で AWS CDKをどう使うか](https://speakerdeck.com/mu7889yoon/how-to-use-aws-cdk-in-an-organization-that-has-standardized-on-terraform)
    - 初めてプロポーザル出して採択
      - しっかりした学びを共有できた
  - <blockquote class="twitter-tweet"><p lang="ja" dir="ltr">Terraformの会社で働いてる人！？

 #cdkconf2026 <https://t.co/VLL7JUC3Fr></p>&mdash; ふくち (@har1101mony) <a href="https://x.com/har1101mony/status/2078430805274382816?ref_src=twsrc%5Etfw">July 18, 2026</a></blockquote>
<script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>
    - CDKクイズで優勝するなど、

- なぜか東京タワーの麓で飲み明かす
- [Raycast Meetup Japan @ Kansai #0](https://raycast-osaka.connpass.com/event/395753/)を開催
  - Raycastという超便利ツールの関西支部を初開催
- 車のバッテリーが上がって初JAF
  - オルタネーターを動かすためにひぃひぃ頑張りながらそのまま車工場へ
- 本格的に選考開始

## 2026年8月

- 転職の関係で落ち着くつもりだったが変わらずフルコミット
- [JAWS-UG京都 AWS 夏のLT大会](https://jawsug-kyoto.connpass.com/event/400803/)
  - なぜか運営側で参加
- [サーカスLT会 #1 @大阪](https://circus-lt.connpass.com/event/400232/)
  - JAWS福井での出会いから登壇、2026 JCが後悔しないTipsを授けれたつもり
-　[第49回 JAWS-UG札幌勉強会 in 旭川](https://jawsug-sapporo.connpass.com/event/401165/)
  - 北海道で初登壇！これで北は北海道、南は沖縄と言える状態に（）
  - 同行していたメンバーとめちゃくちゃ仲良くなって最高の旅だった
- 中之島会第6回を開催

## 2026年9月

-　[JAWS SONIC & MIDNIGHT JAWS 2026 — THE MARATHON](https://jawssonic2026.jaws-ug.jp/)に実行委員として参加

- [AWS版 朝からそれ正解 - YouTube](https://www.youtube.com/watch?v=Jqmdbrgu3Ao)
-　All Builders Welcome Grantの採択
- 転職の関係でre:Inventを諦めていたが、行けることに
- [【関西開催】Amazon Quick & Kiro Festival!!](https://kansai-cbs.connpass.com/event/402868/)運営と登壇
- [ServerlessDays Tokyo 2026](https://serverless.connpass.com/event/371637/)で登壇
  - プロポーザル採択されて登壇
  - [JSONataとAWS Step Functionsで目指すRuntimelessな世界](https://speakerdeck.com/mu7889yoon/envisioning-a-runtime-less-world-with-jsonata-and-aws-step-functions)
    - 反省点の多い登壇となった。
- 次の会社が決まる
  - 転職終了
  - 退職の手続きを開始
- 社外講師として登壇
  - 初のことだったが、これからの潮流を学びとして共有した。
- [JAWS-UG初心者支部#89 よ〜んさんと初心者支部関西で AWS 麻雀大会 - connpass](https://jawsug-bgnr.connpass.com/event/403419/)
  - 久しぶりのAWS麻雀オフライン開催、前日はJAWS 九州でもAWS麻雀が遊ばれていたそう
    - もっと遊んで欲しいという思いから、貸出用の牌の作成や貸出フォームをつくる
-　[【AWS大喜利】こんなアーキテクチャは嫌だ！ 〜コスト編〜](https://champ-connect.connpass.com/event/405081/)
  - 初のオンライン登壇、めちゃくちゃビビっていたが、淡々と喋るスタイルであればやれないことはないなと気づいた。

## 2026年10月

- 一級船舶免許の講習へ行き始める
- ラスト社内登壇
- 退職！
  - 夏休みが始まる
    - 静岡旅行
    - 東京→福岡→札幌限界旅行
  - [転職に向けた準備](/posts/resignation-and-next-challenge/)
- 結婚もした

## 2026年11月

- [JAWS FESTA 2026 in AKITA](https://jawsfesta2026.jaws-ug.jp/)に実行委員として参加し、[AWS麻雀大会](https://jawsfesta2026.jaws-ug.jp/omatsuri)にも関わった
- 松阪市にもいった
- Architecture Conferenceに参加
- re:Inventの事前勉強会や中之島会第7回を開催

## 2026年12月

- AWS Community Builderとして[re:Invent 2026](https://reinvent.awsevents.com/)に参加
- All Builders Welcome Grantで参加できたこと、現地で出会った人やセッションから得た刺激
- Cloudflareのイベントにも参加

## 活動ログの数字

```mermaid
xychart-beta
    title "2026年 場所別宿泊数"
    x-axis ["東京", "北海道", "ラスベガス", "千葉", "鹿児島", "秋田", "静岡", "愛知", "沖縄", "茨城", "神奈川", "福井", "三重", "福岡"]
    y-axis "泊数" 0 --> 15
    bar [14, 6, 5, 3, 3, 2, 2, 2, 2, 1, 1, 1, 1, 1]
```

[output.jsonl](https://github.com/mu7889yoon/mu7889yoon.github.io/blob/main/static/data/output.jsonl)に記録された11月17日までの件数です。同じイベントが複数カテゴリに記録される場合があるため、実際の登壇数や活動数とは分けて扱います。

| 種別 | 記録件数 |
| --- | ---: |
| LT | 26 |
| 運営 | 15 |
| Seedsブログ | 9 |
| その他 | 7 |
| 外部ブログ | 1 |

- 11月18日以降の活動を追加してから、年末時点の数字に更新する

## 2027年に持ち越すこと

- TOEICを受け、英語の進捗を数字で追う
- 体重の目標を短い期間に分けて設定する
- 山形の芋煮会に参加する
- 両親への恩返しを、具体的な行動にする
- OSS貢献は件数より、取り組むテーマやPRの質を目標にする

## まとめ

- 2026年に達成できたことと、できなかったことを整理する
- 来年は目標の数を増やすより、続けるものを選ぶ
