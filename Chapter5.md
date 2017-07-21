# RSpec

`bin/rails g rspec:install`

specディレクトリが作成されるので、試しにexperimentsディレクトリを作成
string_spec.rbファイルを記述
```
require 'spec_helper'
describe String do
	describe '#<<' do
		example '文字追加' do
			s = "ABC"
			s  << "D"
			expect(s.size).to eq(4)
		end
	end
end
```
実行
`bin/rspec spec/experiments/string_spec.rb `
`bin/rspec spec`

原因がわからないとか時間が足りない => pendingできる。
```
require 'spec_helper'
describe String do
        describe '#<<' do
                example 'nilの追加' do
                        pending('調査中')
                        s = "ABC"
                        s  << nil
                        expect(s.size).to eq(4)
                end
        end
end
```