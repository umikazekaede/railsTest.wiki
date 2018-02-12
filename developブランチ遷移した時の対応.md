## 実行すること
1. フォルダが railsTestにいること
1. git fetch  or git pull を実施する。
1. branchを master → 　developに変更する
1. bundle install
1. rails db:migrate 
1. rails s

これにより、削除するまでの動作に戻っていること


> rails db:migrate 

これに失敗した場合は、 rails db:migrate:reset　をすること


