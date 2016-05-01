## Issue
- [#8 システムが、運用者のコストを抑えるために、設定をもとに自動でバッチを実行できる](https://github.com/javamas/araignee/issues/8)

## ユースケース
- バッチ実行を依頼する
  1. ユーザはバッチ実行依頼をBotにする
  1. Botはメッセージをメッセージキューに送信する
  1. Botはメッセージ送信結果をユーザに通知する

- バッチを実行する
  1. araigneeはキューにメッセージが届くのを監視する
  1. araigneeはメッセージを取得し起動する

## Bot
Slackにバッチコントロール用Botを新規追加

|Category|Tools||
|:--|:--|:--|
|Bot|Slack Botkit|Slack製Bot Framework(Node.js)|
|Server|[IBM Bluemix](https://console.ng.bluemix.net/)|24時間無料可動可能なPaaS|
||自作|もしも使えれば|

### Interface
|Slack Command|Response|
|:--|:--|
|`@{BOT_NAME} araignee fire {PAGE_URL}`|`Success`/`Error:{DETAIL}`|

### Test Case
|No|Test|Condition|Result|
|:--|:--|:--|:--|
|1|slack command|Botが正常に可動していない|コマンドに対する応答がないこと|
|2|slack command(指定外のフォーマット)|Botが正常に可動していること|`(；｀・_・´)??`と応答すること|
|3|slack command|Bot,MQが正常に可動している|Successが通知されること|
|4|slack command|Botが正常に可動,MQが正常に可動していない|Errorが通知されること|

## Message Queue
[メッセージキューについて](https://gist.github.com/disc99/e46b0a76cd3285f9142776a15ce578bf)
#### 環境
- [CloudAMQP](https://www.cloudamqp.com/)

### Interface
- exchange type: `fanout`(Publish/Subscribe Model)
- exchange: `pages`
- message format: JSON
- message example:
```javascript
{
    "url": {PAGE_URL},
    "event": {PAGE_EVENT}
}
```

- message detail

|Name|Summary|Detail|Comment|
|:--|:--|:--|:--|
|PAGE_URL|ページURL|*1|-|
|PAGE_EVENT|ページイベント区分|`new` / `update` / `delete`|現時点では`update`で固定|

\*1: `https?://[\w/:%#\$&\?\(\)~\.=\+\-]+`

## araignee
araigneeを常駐型プロセスにし、メッセージの監視を行う。

### Test Case
|No|Condition|Test|Result|
|:--|:--|:--|:--|
|1|MQサーバ正常に可動している|araigneeを起動|正常に起動し監視状態に移行すること|
|2|MQサーバ正常に可動していない|araigneeを起動|araigneeがエラー終了すること|
|3|araigneeがMQサーバの監視を開始している|メッセージ受信|araignee処理が開始されること|
