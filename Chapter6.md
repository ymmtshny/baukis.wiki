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