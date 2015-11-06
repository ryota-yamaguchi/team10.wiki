
    ruby bin/rails generate redmine_plugin_model team10 room name:string description:string author_id:integer owner_id:integer open:boolean use:boolean create_on:datetime update_on:datetime closed_on:datetime

|No|Columne|Type|Description|Update|
|----|----|----|----|----|
|1|id|integer|自動生成|2015/11/05|
|2|name|string|会議室名|2015/11/05|
|3|description|string|内容|2015/11/05|
|4|author_id|integer|作成者|2015/11/05|
|5|owner_id|integer|所有者|2015/11/05|
|6|open|boolean|開催中フラグ|2015/11/06|
|7|use|boolean|利用可否フラグ|2015/11/06|
|8|create_on|datetime|作成日時|2015/11/05|
|9|update_on|datetime|更新日時|2015/11/05|
|10|closed_on|datetime|完了日時|2015/11/05|

データ作成

    Room.create( :name => 'TEST', :description => 'For Test', :author_id => 1, :owner_id => 1, :open => true, :use => true, :create_on => Time.now, :update_on => Time.now )

Room用Controller

    ruby bin/rails generate redmine_plugin_controller team10 room index new edit show create update destroy