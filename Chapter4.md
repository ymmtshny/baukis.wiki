# 開発プロジェクト指導
~/projects/baukis に移動、ゲストOSにログイン
```
> vagrant ssh
```

新規railsアプリケーションの作成
データベースはMySQLを仕様
テストはRSpecを使用 => Test::Unitは使わない
生成されたソースコードを/vagrantに移動(ホストOSとの共有フォルダ)
```
> rails new baukis -d mysql --skip-test-unit
> cp -rT baukis /vagrant
> rm -rf ~/baukis
```

ホスト側でGemfileを編集する  
Gemfile２行目に`ruby '2.1.0'`を追加、バージョンを指定
以下を追加
```
gem 'bcrypt', '~> 3.1.7'
gem 'nokogiri', '~> 1.6.1'
gem 'rails-i18n', '~> 4.0.1'
group :test do
  gem 'rspec-rails', '~> 3.0.0.beta2'
  gem 'spring-commands-rspec', '~> 1.0.1'
  gem 'capybara', '~> 2.2.1'
  gem 'factory_girl_rails', '~> 4.4.1'
  gem 'database_cleaner', '~> 1.2.0'
end
```
ゲストOSにログイン、パッケージをインストール
```
> vagrant ssh
> cd /vagrant
> bin/bundle
```


データベースのセットアップ  
database.ymlのpasswordを設定  
`bin/rake db:create`  
エラーでた => [gem 'mysql2', '~> 0.3.10' に変更](https://stackoverflow.com/questions/34226674/issue-with-rake-dbcreate)  
`bin/rails s`で起動  

## その他準備  

