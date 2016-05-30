# Sample

## Connection

key | value
--- | ---
Protocol | http
Host | <省略>
Port | 80


## Data

object | type | field
--- | --- | ---
受給資格 | List\<String> | 資格1, 資格2
所得制限 | Map\<String, String> | 所得制限項目名称, 金額
控除 | Map\<String, String> | 控除名称, 控除額
支給額 | Map\<String, String> | 支給額項目名称, 金額

## Flow
MQの受信、送信用の汎用クラスを作る

1. 起動クラスより実行
1. MQの受信クラスを呼ぶ
1. 以下、MQ受信クラスの処理
 1. MQに接続
    1. 接続に失敗した場合の処理
 1. チャンネルの作成
 1. キューの宣言
 1. 起動メッセージを受信
 1. チャンネルを閉じる？
1. メッセージを受信したら、http接続をオープン
    1. 接続に失敗した場合の処理
1. HTML読み込み
1. 読み込んだHTMLをパースしてクラスに格納
1. クラスを引数にしてMQの送信クラスを呼ぶ
1. 以下、MQ送信クラスの処理
 1. MQに接続
    1. 接続に失敗した場合の処理
 1. チャンネルの作成
 1. キューの宣言
 1. クラスを送信
 1. チャンネルを閉じる


## Specification to parse
ex.)  

in | selector | out
--- | --- | ---
line 228~225 | div.section01 > span{受給資格} + div.pageArticleMain01 li* | 受給資格のリスト
