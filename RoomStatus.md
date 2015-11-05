
    ruby bin/rails generate redmine_plugin_model team10 roomstatus name:string sort_key:integer closed_flg:boolean delete_flg:boolean

|No|Columne|Type|Description|Update|
|----|----|----|----|----|
|1|id|integer|自動生成ID|2015/11/05|
|2|name|string|ステータス名|2015/11/05|
|3|sort|integer|ソートキー|2015/11/05|
|4|closed|boolean|完了フラグ（このフラグがtrueの場合、その会議室は利用できない）|2015/11/05|
|5|deleted|boolean|削除フラグ（このフラグがtrueの場合、その会議室は表示されない)|2015/11/05|

初期データ

ruby bin/rails console で下記を実行
（rake での投入方法を別途調査）

    RoomStatus.create( :name => 'OPEN', :sort => 1, :closed => FALSE, :deleted => FALSE )
    RoomStatus.create( :name => 'CLOSED', :sort => 99, :closed => TRUE, :deleted => FALSE )
    RoomStatus.create( :name => 'DELETED', :sort => 999, :closed => FALSE, :deleted => TRUE )



