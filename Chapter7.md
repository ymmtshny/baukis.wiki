# エラー

例外処理の書き方
```
begin
    X
rescue E1 => e1
    Y1
rescue E2 => e2
    Y4
ensure
    Z
end
```

rescue_fromが用意されている

```
rescue_from ActiveRecord::RecordNotFound, with: :rescue404
```

これをApplicationControllerクラスの定義の中に記述するとrescue404に処理が移行する

```
private 
def rescue404(e)
    @exception = e
    render template : 'errors/not_found', status:404
end
```

500 Internal Server Error  

__途中__

