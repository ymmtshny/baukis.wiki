# 開発プロジェクト始動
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
タイムゾーンとロケールの設定
ジェネレーターの設定
config/application.rb
```
module Baukis
  class Application < Rails::Application
    config.time_zone = 'Tokyo'
    config.i18n.load_path += 
        Dir[Rails.root.join('config','locales','**','*.{rb.yml}').to_s]
    config.i18n.default_locale = :ja    
    config.generators do |g|
      g.helper false
      g.assets false
      g.test_framework :rspec
      g.controller_specs false
      g.view_specs false
    end
  end
end
```

hostsファイルの設定
/private/etc/
追加
```
127.0.0.1        example.com     baukis.example.com 
```
http://example.com:4000/  
http://baukis.example.com:4000/
