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

### ブロック

```
[1,2,3,4,5].each{|n| puts n*2}
```

```
class Robot  
    def job
        puts "start"
        yield
        puts "end"
    end
end

robot = Robot.new
robot.job {puts "Hello World!"}
robot.job do 
    puts "Hello World!"
end
```

```
class Robot  
    def initialize(name)
        @name = name
    end
    def job
        puts "start"
        yield(@name)
        puts "end"
    end
end

robot = Robot.new("Alice")
robot.job{|name| puts "Hi, my name is #{name}."}
```