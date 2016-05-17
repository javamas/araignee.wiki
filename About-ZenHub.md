### 設定項目の説明
#### Pipeline
label | description | next
--- | --- | ---
New Issue | 登録時にデフォルトで選択される | Backlog or To Do
Backlog | すぐにやる予定がないIssue | To Do
To Do | すぐにやるつもりのIssue | In Progress
In Progress | 手を付けたらここに移す | In Review, Closed
In Review | レビューが必要ならここに移す | To Do, Closed
Closed | 終了 | To Do （Reopenの場合）

#### Estimate
相対評価で、重み付けを行う。下記表を目安とする。

point | example
--- | ---
1 | *TBD*
2 | 設定ファイルの書き換え
3 | *TBD*

#### Epics
Epicに紐付ける場合は選択する。
Epicは「大きなIssue」と割りきって使う。

