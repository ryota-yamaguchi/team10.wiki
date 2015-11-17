
    ruby bin/rails generate redmine_plugin_model team10 room project_id:integer name:string description:string author_id:integer owner_id:integer open:boolean use:boolean create_on:datetime update_on:datetime closed_on:datetime

|No|Columne|Type|Description|Update|
|----|----|----|----|----|
|1|id|integer|自動生成|2015/11/05|
|2|project_id|integer|プロジェクトID|2015/11/17|
|3|name|string|会議室名|2015/11/05|
|4|description|string|内容|2015/11/05|
|5|author_id|integer|作成者|2015/11/05|
|6|owner_id|integer|所有者|2015/11/05|
|7|open|boolean|開催中フラグ|2015/11/06|
|8|use|boolean|利用可否フラグ|2015/11/06|
|9|create_on|datetime|作成日時|2015/11/05|
|10|update_on|datetime|更新日時|2015/11/05|
|11|closed_on|datetime|完了日時|2015/11/05|

データ作成

    Room.create( :project_id =>1,  'team10', :name => 'TEST', :description => 'For Test', :author_id => 1, :owner_id => 1, :open => true, :use => true, :create_on => Time.now, :update_on => Time.now )

Room用Controller

    ruby bin/rails generate redmine_plugin_controller team10 room index new edit show create update destroy