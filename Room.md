
    ruby bin/rails generate redmine_plugin_model team10 room name:string description:string author_id:integer owner_id:integer room_status_id:integer create_on:datetime update_on:datetime closed_on:datetime

|No|Columne|Type|Description|Update|
|----|----|----|----|----|
|1|id|integer|自動生成|2015/11/05|
|2|name|string|会議室名|2015/11/05|
|3|description|string|内容|2015/11/05|
|4|author_id|integer|作成者|2015/11/05|
|5|owner_id|integer|所有者|2015/11/05|
|6|room_status_id|integer|会議室ステータスID|2015/11/05|
|7|create_on|datetime|作成日時|2015/11/05|
|8|update_on|datetime|更新日時|2015/11/05|
|9|closed_on|datetime|完了日時|2015/11/05|


Room用Controller

    ruby bin/rails generate redmine_plugin_controller team10 room index new edit show create update destroy
