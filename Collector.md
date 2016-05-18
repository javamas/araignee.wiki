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

## Flow
1. http接続をオープン
    1. 接続に失敗した場合の処理
1. 
1. 



## Specification to parse
ex.)  

in | selector | out
--- | --- | ---
line 228~225 | div.section01 > span{受給資格} + div.pageArticleMain01 li* | 受給資格のリスト
