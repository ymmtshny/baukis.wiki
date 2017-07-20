# Ruby基礎

### attr_accessor
```
class Robot  
    attr_accessor :name
    
    def initialize
        @name = "ROBOT"
    end
end

r = Robot.new
p r.name
```

### 遅延初期化
```
class Robot  
    attr_accessor :name
    
    def name
        @name ||= "ROBOT"
    end
end
```