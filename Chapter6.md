# ビジュアルデザイン

routes.rbを変更
```
Rails.application.routes.draw do
  namespace :staff do
    root 'top#index'
  end
  
  namespace :admin do
    root 'top#index'
  end
  
  namespace :customer do
    root 'top#index'
  end
end

```

### スタイルシートの分離

app/assets/stylesheets/staff.css
/*
*= require_tree ./staff
*/

config/initializers/assets.rb
```
Rails.application.config.assets.precompile += %w( staff.css )
```
これでstaff.cssがアセットプリコンパイルの対象になる。

