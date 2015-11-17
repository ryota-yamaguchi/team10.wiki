## テーブルの削除　　update:2015/11/05

各モデルを削除後、下記を実行

ruby bin/rails generate redmine_plugin_model team10 droptable

db/migrateに作成されるクラスに以下のように記述

    class CreateDroptables < ActiveRecord::Migration
      def change
        drop_table :rooms
        drop_table :roomstatuses
      end
    end

以下を実行

    rake redmine:plugins:migrate
    ruby bin/rails destroy redmine_plugin_model team10 droptable

これで処理しないとmigrateのVersionテーブルが狂う
最後は・・「 rake db:migrate:reset 」でリセット可能

## 国際化対応したら・・ update: 2015/11/05

再起動する。（再読み込みが必要な為、Webrickの場合、Internal Serverエラーとなる ）

## 初期データの投入方法 (Update 2015/11/17)
作成したマイグレーションファイルに以下のような形で追記

    #初期データ投入
    RoomStatus.create( :name => 'OPEN', :sort => 1, :closed => FALSE, :deleted => FALSE )
    RoomStatus.create( :name => 'CLOSED', :sort => 99, :closed => TRUE, :deleted => FALSE )
    RoomStatus.create( :name => 'DELETED', :sort => 999, :closed => FALSE, :deleted => TRUE )

上記方法は開発中の暫定的なものなので注意！

## migrateでのカラムの追加 ( Update 2015/11/17 )

db/migrateに　XXX_add_columnname_to_tablename.erbを作成する

内容例：

    class AddProjectidToRoom < ActiveRecord::Migration
      def up
        add_column :rooms, :project_id, :integer
      end
    end



